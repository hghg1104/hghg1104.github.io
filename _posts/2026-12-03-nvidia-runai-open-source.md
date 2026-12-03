---
title: "NVIDIA Run:ai 가 오픈소스가 됐다: 쿠버네티스에서 GPU 를 나눠 쓰는 법"
date: 2026-12-03 11:00:00 +0900
categories: [개발 도구 · 환경, AI 인프라]
tags: [nvidia, runai, kai-scheduler, gpu, kubernetes, gpu-sharing, gang-scheduling, open-source]
toc: true
image:
  path: /assets/img/posts/nvidia-runai-open-source.svg
  alt: Run:ai 의 구조. 웹 UI · CLI · API 가 컨트롤 플레인에 붙고, 컨트롤 플레인이 여러 클러스터를 관리한다. 클러스터 안에는 에이전트, 어드미션, KAI 스케줄러, 워크로드 컨트롤러가 있고, GPU 노드에서 파드들이 GPU 를 나눠 쓴다
---

2026년 10월 13일, NVIDIA 가 GPU 오케스트레이션 플랫폼 **Run:ai 전체를 오픈소스로 공개**했다. 스케줄러 하나만이 아니라 컨트롤 플레인, 클러스터 쪽 컨트롤러, 설치기, 웹 UI 까지 다 열었고 라이선스는 Apache 2.0 이다.
쿠버네티스에서 GPU 를 다뤄 본 사람이라면 "GPU 를 0.5 개씩 나눠 주기", "팀마다 GPU 할당량 주고 놀면 빌려 쓰기", "분산 학습 파드를 한꺼번에 띄우기" 같은 걸 한 번쯤 원했을 것이다. 기본 쿠버네티스로는 다 안 되는 것들이고, Run:ai 가 바로 이걸 하던 상용 제품이다.
이 글은 무엇이 공개됐고, 어떻게 생겼고, 핵심인 **KAI 스케줄러**와 **GPU 나눠 쓰기**가 어떻게 동작하는지 정리한다.

> 우리 클러스터에 직접 설치해 보지는 않았다. 공개 저장소의 README · 문서와 NVIDIA 발표를 바탕으로 정리했다. 버전이 올라가면 이름 · 옵션이 바뀔 수 있으니 실제로 쓸 때는 저장소 문서를 같이 본다.
{: .prompt-info }

## 1. 무슨 일이 있었나

| 때 | 일 |
|---|---|
| 2024-12-30 | NVIDIA 가 이스라엘 스타트업 Run:ai 인수를 마침(약 7억 달러로 보도). 이때 "소프트웨어를 오픈소스로 풀겠다"고 밝힘 |
| 2025 | Run:ai 의 스케줄러를 떼어 **KAI Scheduler** 로 먼저 공개(Apache 2.0). 지금은 CNCF Sandbox 프로젝트 |
| 2026-10-13 | **Run:ai 플랫폼 전체** 공개. "NVIDIA DSX AI Factory" 플랫폼의 일부로 발표 |

공개된 곳과 받는 방법:

- 소스: GitHub `dsx-ai-factory/run-ai` (모노레포)
- 이미지 · 헬름 차트: NGC 의 `runai-oss` 컬렉션. **NGC 계정이나 구독, API 키 없이** 받을 수 있다
- 따로 떼어 쓸 수 있는 부품 넷: KAI Scheduler, GPU Fractioning Operator, KAI Resource Management, Workload Map

무료판은 **커뮤니티 지원**만 된다. NVIDIA 의 기술 지원이 필요하면 NVIDIA AI Enterprise, Mission Control, 단독 Run:ai 같은 유료 상품으로 같은 플랫폼을 산다. "기능은 같고, 지원을 돈 주고 산다"는 모양이다. 상표(NVIDIA · Run:ai 이름과 로고)는 Apache 2.0 에 포함되지 않는다.

## 2. 기본 쿠버네티스로 GPU 를 다루면 생기는 문제

Run:ai 가 왜 필요했는지부터 보면 구조가 쉽게 읽힌다. GPU 노드에 NVIDIA GPU Operator(드라이버 · 디바이스 플러그인)를 깔면 파드에서 이렇게 GPU 를 받는다.

```yaml
resources:
  limits:
    nvidia.com/gpu: 1
```

여기서 막히는 것들:

1. **정수만 된다.** `0.5` 는 안 된다. 메모리 4GB 쓰는 추론 서버도 80GB GPU 를 통째로 가져간다
2. **파드를 하나씩 놓는다.** 기본 스케줄러(기초 7편)는 파드마다 따로 자리를 찾는다. GPU 8개가 필요한 분산 학습에서 파드 5개만 뜨면, 5개는 나머지를 기다리며 GPU 를 쥐고 놀고 나머지 3개는 Pending 이다. 두 작업이 서로 반씩 잡으면 둘 다 영원히 못 돈다
3. **팀 할당량이 딱딱하다.** ResourceQuota(기초 8편)는 상한일 뿐이다. A 팀 GPU 가 놀고 있어도 B 팀은 못 빌리고, 빌려 준 걸 돌려받는 개념도 없다
4. **놀고 있는 GPU 를 모른다.** 주피터 노트북을 열어 놓고 퇴근하면 그 GPU 는 다음 날까지 잡혀 있다

Run:ai 는 이걸 **스케줄러 교체 + GPU 나누기 + 팀 · 프로젝트 단위 관리**로 푼다.

## 3. 구조: 인터페이스 · 컨트롤 플레인 · 클러스터

![Run:ai 구조. 위에는 웹 UI · CLI · REST API · MCP 서버, 가운데 컨트롤 플레인(인증 · 권한, 조직 · 할당량, 워크로드 관리, 지표), 아래는 클러스터마다 깔리는 에이전트와 KAI 스케줄러 · 어드미션 · 워크로드 컨트롤러, 맨 아래 GPU 노드에서 파드들이 GPU 를 나눠 쓴다](/assets/img/posts/nvidia-runai-open-source.svg){: w="960" h="520" }
_컨트롤 플레인 하나가 여러 클러스터를 관리하고, 클러스터 안에서는 KAI 스케줄러가 GPU 를 배분한다_

**컨트롤 플레인**은 여러 클러스터를 한 곳에서 관리하는 쪽이다. 서비스 여럿이 이벤트 버스로 이어져 있다.

| 하는 일 | 서비스(문서상 이름) |
|---|---|
| 들어오는 요청 · 토큰 확인 | gateway-hub, identity-manager |
| 사용자 권한 | authorization |
| 부서 · 프로젝트 나무 구조와 할당량 | org-unit-service |
| 워크로드 제출 검사 · 매니페스트 만들기 | workloads-manager |
| 지표 · 감사 기록 · 알림 | metrics-service, audit-service, notifications-service |
| 웹 화면 | frontend |

**클러스터 쪽**은 오퍼레이터가 설치하고, 이런 것들이 돈다.

| 구성 요소 | 하는 일 |
|---|---|
| agent · cluster-sync | 컨트롤 플레인과 연결. "원하는 상태는 아래로, 실제 상태는 위로". **클러스터에서 밖으로 나가는 연결만** 쓴다 |
| admission-controller | 파드가 만들어질 때 스케줄링 정보를 끼워 넣음(기초 9편의 어드미션 단계) |
| KAI Scheduler | GPU 를 큐 · 할당량에 맞춰 배분. 노드 풀마다 하나 |
| runtime-rules | 너무 오래 놀거나 시간 제한을 넘긴 워크로드를 끝냄 |
| 워크로드 · 접근 규칙 컨트롤러 | 자체 CRD 를 파드 · RoleBinding 등으로 바꿈 |

결국 기초 10편에서 본 **CRD + 컨트롤러** 모양이다. 사용자는 "학습 작업", "추론 서비스" 같은 높은 수준의 객체를 만들고, 컨트롤러들이 그걸 파드 · 서비스 · 권한으로 풀어 낸다.

클러스터 쪽 연결이 밖으로만 나간다는 점은 엣지나 방화벽 안 클러스터에 꽤 편하다. 컨트롤 플레인이 클러스터 API 서버로 들어올 필요가 없다. 인터넷이 막힌 환경(air-gapped)도 지원한다고 적혀 있다.

## 4. KAI 스케줄러: 큐로 GPU 를 나눈다

전체 플랫폼이 부담스러우면 **KAI 스케줄러만** 따로 깔아 쓸 수 있다. 이번 공개 전부터 오픈소스였고, kube-batch 를 바탕으로 만들었다. 필요한 건 쿠버네티스 클러스터, Helm, NVIDIA GPU Operator 다.

```bash
helm upgrade -i kai-scheduler \
  oci://ghcr.io/kai-scheduler/kai-scheduler/kai-scheduler \
  -n kai-scheduler --create-namespace --version <버전>
```

### 기본 스케줄러와 같이 산다

KAI 를 깔아도 기존 파드는 그대로 기본 스케줄러가 맡는다. KAI 에게 맡길 파드만 `schedulerName` 을 바꾸고 **큐 라벨**을 단다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: train
  labels:
    kai.scheduler/queue: default-queue    # 어느 큐에서 GPU 를 받을지
spec:
  schedulerName: kai-scheduler            # 기본 스케줄러 대신 KAI
  containers:
  - name: main
    image: <학습 이미지>
    resources:
      limits:
        nvidia.com/gpu: 1
```

기초 7편에서 "스케줄러는 노드 이름을 적어 줄 뿐"이라고 했다. 그래서 스케줄러를 여러 개 띄워도 되고, 파드마다 누구에게 맡길지 고르면 된다. 처음 설치하면 `default-parent-queue` 와 `default-queue` 가 만들어져 있다.

### 큐: 할당량 + 빌려 쓰기

팀이나 프로젝트마다 큐를 만든다. 큐는 나무 구조(부모 큐 → 자식 큐)로 쌓을 수 있다.

```yaml
apiVersion: scheduling.run.ai/v2
kind: Queue
metadata:
  name: research-team
spec:
  displayName: "Research Team"
  parentQueue: default-parent-queue
  resources:
    cpu:
      quota: 1000      # 보장되는 양
      limit: 2000      # 빌려서라도 쓸 수 있는 최대
    gpu:
      quota: 1
      limit: 2
```

- **quota**: 이 큐에 보장되는 양. 다른 큐가 빌려 갔어도 필요해지면 **돌려받는다**(reclaim)
- **limit**: 남는 자원을 빌려서 쓸 수 있는 최대. 남는 몫을 여러 큐가 원하면 `overQuotaWeight` 비율로 나눈다
- **priority**: 큐 사이의 우선순위

ResourceQuota 가 "넘으면 거절"인 것과 다르다. **놀고 있으면 빌려 주고, 주인이 오면 돌려받는다.** 그래서 GPU 가 비싼 클러스터에서 놀리는 시간이 줄어든다. 돌려받을 때는 빌려 쓰던 쪽 파드가 밀려나므로, 빌려 쓰는 작업은 체크포인트를 남기며 도는 게 좋다.

### 그 밖에 KAI 가 하는 것

README 에 적힌 기능 중 쓸 일이 많은 것들:

- **묶음 스케줄링**(gang / batch scheduling): 한 그룹의 파드를 **전부 띄우거나 하나도 안 띄운다.** 2장의 "5개만 떠서 노는" 문제를 없앤다. PyTorchJob · RayCluster · JobSet 같은 분산 작업에 쓴다
- **빈틈없이 채우기 / 흩어 놓기**(bin packing · spread): GPU 를 노드 몇 개에 몰아서 큰 작업 자리를 남기거나, 반대로 흩어서 장애에 강하게
- **공정 배분**: DRF(자원 종류별 몫을 보는 공정 배분), 시간 기준 공정 배분, 최소 보장 실행 시간
- **토폴로지 인식**: GPU 사이 연결(NVLink, 같은 랙 등)을 보고 분산 작업을 붙여 놓기
- **DRA**(Dynamic Resource Allocation) 지원: 쿠버네티스의 새 장치 할당 방식. NVIDIA · AMD GPU 를 예로 든다

## 5. GPU 나눠 쓰기(fractioning)

가장 눈에 띄는 기능이다. 파드에 **어노테이션**으로 GPU 몫을 적는다.

```yaml
metadata:
  labels:
    kai.scheduler/queue: default-queue
  annotations:
    gpu-fraction: "0.5"          # GPU 반 개
    # 또는 gpu-memory: "4096"    # GPU 메모리 4096MiB 만큼
spec:
  schedulerName: kai-scheduler
```

`nvidia.com/gpu` 를 안 쓰고 어노테이션을 쓰는 이유는, 디바이스 플러그인 방식의 확장 자원은 정수만 되기 때문이다. KAI 는 몫을 스스로 계산해서 "이 파드는 이 GPU 의 반"을 정하고, 실제 장치를 붙이는 건 KAI 의 바인더가 컨테이너에 장치 정보를 적어 넘기는 식이다. GPU 를 잡아 두는 **예약 파드**를 따로 띄워서, 그 GPU 를 다른 일반 파드가 가져가지 못하게 막는다. 큐 할당량에서는 `0.5` 짜리 두 개가 GPU 1 로 계산된다.

### 중요: 기본값은 메모리를 "막지 않는다"

나누는 방식은 설치할 때 헬름 값으로 고른다(`global.gpuSharingMode`, NvFractions 는 `global.nvFractions.set=true`).

| 모드 | 메모리 격리 | 설명 |
|---|---|---|
| `NonMemoryEnforced` (기본) | **없음** | 문서 표현 그대로 "컨테이너가 요청보다 많은 GPU 메모리를 보고 쓸 수 있다" |
| `HamiCore` | 있음 | HAMi-core 로 메모리를 막는다. 별도 구성 요소 필요 |
| NvFractions | 있음 | NVIDIA 의 GPU Fractioning Operator 가 노드에서 메모리 경계를 지킨다. CDI · NRI 설정 필요 |
| `Disabled` | - | 나눠 쓰기 요청을 거절 |

기본 모드에서는 **스케줄러가 "반씩 쓰자"고 약속만 하고, 실제로 넘는 걸 막지는 않는다.** 한 파드가 GPU 메모리를 다 먹으면 같은 GPU 의 다른 파드가 메모리 부족으로 죽는다. 기초 8편으로 치면 requests 만 있고 limits 가 없는 상태다. 서로 믿을 수 있는 작업끼리가 아니면 메모리를 막는 모드를 쓴다.

연산(SM)을 나누는 방식도 따로 있다. 기본은 **시간 나누기**(time-slicing, 번갈아 쓰기)고, MPS 를 설정했다면 동시에 돌리는 방식을 고를 수 있다.

### 문서에 적힌 제약

- 나눈 GPU(`gpu-fraction`)와 통째 GPU(`nvidia.com/gpu`)를 한 파드에서 같이 쓸 수 없다
- `gpu-fraction` 은 0 보다 크고 1 보다 작아야 한다. 여러 장이 필요하면 `gpu-fraction-num-devices` 를 쓴다
- 한 파드에서 나눈 GPU 를 요청하는 컨테이너는 하나만 된다
- 나눈 GPU 를 쓰는 파드는 모두 KAI 스케줄러 + 큐를 써야 한다
- 디바이스 플러그인 자체의 GPU 복제(replicas) 설정과 같이 쓰지 않는다

## 6. 써 볼 때 걸릴 만한 것

문서를 읽으면서 "이건 처음에 막히겠다" 싶은 것들:

- **큐의 `limit` 을 안 적으면 0 이다.** 0 이면 그 자원을 아예 못 받아서 파드가 `OverLimit` 으로 Pending 에 머문다. 무제한은 `quota: -1`
- **KAI 설치 네임스페이스(`kai-scheduler`)에는 워크로드를 넣지 않는다**
- 기본 GPU 나눠 쓰기는 메모리를 막지 않는다(5장)
- OpenShift 에서 GPU Operator 가 v25.10.0 보다 낮으면 `--set-string admission.gpuFractionRuntimeClassName=""` 을 줘야 한다. `null` 이 아니라 빈 문자열이다
- 무료판은 커뮤니티 지원뿐이다. 장애가 나면 이슈 트래커와 소스가 전부다

## 7. 정리

- 2026-10-13, NVIDIA 가 **Run:ai 플랫폼 전체**를 Apache 2.0 으로 공개했다. 스케줄러(KAI)는 그 전부터 공개돼 있었다
- 구조는 **컨트롤 플레인(여러 클러스터 관리) + 클러스터 쪽 컨트롤러(밖으로 나가는 연결만)** 이고, 속은 결국 CRD 와 컨트롤러다
- 기본 쿠버네티스의 GPU 한계(정수만, 하나씩 배치, 딱딱한 할당량)를 **KAI 스케줄러의 큐 · 묶음 스케줄링 · GPU 나눠 쓰기**로 푼다
- 큐는 **quota(보장) + limit(빌려 쓰기 최대)**. 놀면 빌려 주고 주인이 오면 돌려받는다
- GPU 나눠 쓰기의 기본 모드는 **메모리를 막지 않는다.** 격리가 필요하면 HAMi-core 나 NvFractions 모드를 쓴다
- 전부 깔기 부담스러우면 KAI 스케줄러만 기존 클러스터에 얹어 쓸 수 있다. 기존 파드는 기본 스케줄러가 그대로 맡는다

## 참고

- [NVIDIA Technical Blog — NVIDIA Run:ai Is Now Open Source as Part of NVIDIA DSX AI Factory Platform](https://developer.nvidia.com/blog/nvidia-runai-is-now-open-source-as-part-of-nvidia-dsx-ai-factory-platform/)
- [GitHub — dsx-ai-factory/run-ai](https://github.com/dsx-ai-factory/run-ai)
- [NGC — runai-oss 컬렉션](https://catalog.ngc.nvidia.com/orgs/nvidia/runai-oss/collections/runai/-)
- [GitHub — kai-scheduler/KAI-Scheduler](https://github.com/kai-scheduler/KAI-Scheduler) (quickstart · queues · gpu-sharing 문서)
- [NVIDIA Run:ai 문서 — 구조(Architecture)](https://docs.nvidia.com/run-ai/self-hosted/documentation/getting-started/architecture)
- [TechCrunch — Nvidia completes acquisition of AI infrastructure startup Run:ai (2024-12-30)](https://techcrunch.com/2024/12/30/nvidia-completes-acquisition-of-ai-infrastructure-startup-runai/)
