---
title: "GPU 나눠 쓰기 총정리: time-slicing · MPS · MIG · vGPU, 그리고 DRA 는 어디에 끼나"
date: 2026-12-23 10:00:00 +0900
categories: [잡담]
tags: [gpu, gpu-sharing, time-slicing, mps, mig, vgpu, dra, kubernetes, hami, green-context]
toc: true
image:
  path: /assets/img/posts/gpu-sharing-methods.svg
  alt: GPU 나눠 쓰기를 두 층으로 나눈 그림. 위층은 쿠버네티스에 어떻게 알리나로 device plugin, 스케줄러 확장, DRA 가 있다. 아래층은 GPU 의 어디에 칸을 치나로 바깥부터 VM 단위(vGPU), 하드웨어(MIG), 드라이버 시간(time-slicing), MPS 서버, 라이브러리(HAMi-core), 프로세스 안(Green Context, 멀티 모델 서버)이 있다
---

"GPU 나눠 쓰는 방법이 뭐뭐 있어?" 하고 물으면 대답이 보통 이렇게 나온다. **time-slicing, MPS, MIG, 그리고 DRA.**

틀린 말은 아니다. 그런데 이 넷을 한 줄에 세우면 묘하게 꼬인다. 앞의 셋은 **GPU 를 어떻게 쪼개느냐**의 이야기다. DRA 는 **쿠버네티스에게 "이렇게 쪼갠 걸 주세요"라고 어떻게 주문하느냐**의 이야기다. 짜장 · 짬뽕 · 탕수육 · **배달 앱**을 한 줄에 세운 느낌이다. 배달 앱으로도 짜장면을 시킨다. 그래도 배달 앱이 면 요리는 아니다.

그래서 이 글은 나눠 쓰기를 **두 층**으로 갈라서 정리한다.

> 공식 문서 · 릴리스 노트 · 예제 YAML 을 읽고 정리한 잡담이다. kind 클러스터(v1.37)에서 DRA API 가 보이는지까지만 직접 확인했다. DRA GPU 드라이버는 설치해 보지 않았다. 각 방식을 직접 돌린 결과는 [AI 인프라 기초 5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %})(time-slicing 실측)과 [GPU 기초 6편]({% post_url 2026-12-14-gpu-basics-scheduling %})(시간 조각 · 선점 실측)에 있다.
{: .prompt-info }

## 1. 두 층으로 보기

![GPU 나눠 쓰기의 두 층: 위층은 device plugin · 스케줄러 확장 · DRA, 아래층은 VM 단위 · MIG · time-slicing · MPS · HAMi-core · 프로세스 안](/assets/img/posts/gpu-sharing-methods.svg){: w="960" h="560" }
_위층은 장부, 아래층은 실제 칸막이다_

- **아래층 — 칸을 어디에 치나.** GPU 의 어느 지점에서 나누느냐다. 하드웨어를 자를 수도 있고(MIG), 시간을 쪼갤 수도 있고(time-slicing), 여러 프로세스를 한 덩어리로 묶을 수도 있다(MPS). 서로 **실제로** 얼마나 방해하는지는 여기서 정해진다.
- **위층 — 누가 나눠 주나.** 쿠버네티스 스케줄러가 "이 파드는 이 GPU 의 이만큼"을 어떻게 알고 기록하느냐다. device plugin, 스케줄러 확장(KAI · HAMi), DRA 가 여기 있다. 여기서 정하는 것은 어디까지나 **장부**다.

이 둘을 섞어 생각하면 사고가 난다. 제일 흔한 사고가 이거다. 장부에는 "GPU 메모리 4Gi"라고 적었다. 그런데 아래층에 칸막이가 없다. 그러면 파드는 16Gi 를 다 집어 먹는다. 옆 파드는 `CUDA out of memory` 로 죽는다. 장부를 아무리 예쁘게 써도 GPU 는 장부를 안 읽는다.

## 2. 아래층: 칸을 어디에 치나

바깥(단단한 칸막이)부터 안쪽(잘게, 자유롭게)으로 간다.

### VM 단위 — vGPU · passthrough

GPU 를 **가상 머신**에 나눠 주는 방식이다. 쿠버네티스보다 [Proxmox 같은 하이퍼바이저]({% post_url chat/2026-12-03-proxmox-ve-basics %}) 쪽 이야기다.

- **passthrough**(VFIO): GPU 한 장을 VM 하나에 통째로 넘긴다. 나눠 쓰기라기보다 "주인 바꾸기"다.
- **NVIDIA vGPU**: 한 장을 여러 VM 에 나눠 준다. 안에서는 시간을 쪼개는 방식과 MIG 를 바탕으로 하는 방식이 있다([vGPU 문서](https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/index.html)의 "Time-Sliced vGPUs" · "MIG-Backed vGPUs"). 별도 라이선스가 필요한 상용 소프트웨어다.

VM 끼리는 OS 부터 다르니 격리는 확실하다. 대신 무겁다. 컨테이너 하나 띄우자고 VM 을 세우는 건 라면 하나 끓이자고 부엌을 새로 짓는 일이다.

### 하드웨어 — MIG

GPU 안의 SM · 메모리 · L2 캐시 · 메모리 대역폭을 **하드웨어로 잘라서** 작은 GPU 여러 개로 만든다([MIG 문서](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/)). 한 칸에서 무슨 짓을 해도 옆 칸은 모른다. 나눠 쓰기 중에 칸막이가 가장 단단하다.

- 대신 **정해진 모양(프로필)** 으로만 자른다. A30 이면 `1g.6gb` · `2g.12gb` · `4g.24gb` 같은 식이다([AI 인프라 기초 5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %}#mig-는-어떻게-자르나)에 표가 있다).
- A100 · A30 · H100 이후 같은 **데이터센터 GPU 에서만** 된다. 집에 있는 GeForce 로는 안 된다. 사장님 카드로 산 GPU 만 된다는 뜻이다.
- 모양을 바꾸려면 그 GPU 를 쓰는 작업을 멈춰야 한다. Ampere(A100 · A30)는 MIG 모드를 켜고 끌 때 GPU 리셋이 필요하다.

### 드라이버 · 시간 — time-slicing

아무 설정을 안 해도 일어나는 기본 동작이다. 프로그램(정확히는 CUDA 컨텍스트)이 여럿이면 GPU 는 **짧은 시간 조각씩 번갈아** 돌린다. 한 순간에는 한 컨텍스트만 GPU 를 쓴다. [GPU 기초 6편]({% post_url 2026-12-14-gpu-basics-scheduling %}#5-다른-프로그램끼리-시간-조각과-선점)에서 이 조각이 실제로 얼마인지 재 봤다.

- 메모리 칸막이가 **없다.** 먼저 잡는 쪽이 임자다.
- 연산도 나누는 게 아니라 **번갈아 쓰는** 것이다. 둘이 같이 돌면 각자 대략 그만큼 느려진다.
- 한쪽이 죽어도 다른 쪽은 산다. 컨텍스트가 따로라서다.

쿠버네티스에서 말하는 "time-slicing 설정"은 이 동작을 새로 만드는 게 아니다. **장부에서 GPU 한 장을 여러 장인 척 보이게 하는 설정**이다. 이 차이가 중요해서 4장에서 다시 본다.

### MPS 서버 — 여러 프로세스를 한 덩어리로

[MPS](https://docs.nvidia.com/deploy/mps/index.html)(Multi-Process Service)는 중간에 MPS 서버를 둔다. 여러 프로세스의 일을 **한 컨텍스트의 일처럼** 모아서 GPU 에 넣는다. 그래서 진짜로 **동시에** 돈다. 한 프로세스가 SM 을 다 못 채우면 남는 SM 을 옆 프로세스가 쓴다.

여기에 한도도 걸 수 있다. 환경 변수 두 개가 핵심이다.

| 환경 변수 | 하는 일 |
|---|---|
| `CUDA_MPS_ACTIVE_THREAD_PERCENTAGE` | 이 클라이언트가 쓸 수 있는 스레드(≒ SM) 비율 |
| `CUDA_MPS_PINNED_DEVICE_MEM_LIMIT` | 이 클라이언트가 CUDA API 로 잡을 수 있는 GPU 메모리 한도 |

대신 대가가 있다. 문서 표현 그대로 옮기면 "한 클라이언트의 치명적 오류가 같은 GPU 를 쓰는 **다른 클라이언트까지 쓰러뜨릴 수 있다**." 한 서버를 같이 쓰니 한 배를 탄 셈이다. 그리고 MPS 는 리눅스(와 QNX)에서만 된다.

### 라이브러리 — HAMi-core

[HAMi]({% post_url chat/2026-12-04-hami-gpu-sharing %})의 HAMi-core 는 컨테이너 안에서 **CUDA 호출을 가로챈다.** "메모리 잡아 줘" 요청이 한도를 넘으면 거절한다. 하드웨어 칸막이는 아니다. 그래도 time-slicing 처럼 아무도 안 막는 것보다는 훨씬 낫다. MIG 가 없는 GPU 에서 메모리 한도를 걸고 싶을 때 쓰는 길이다.

### 프로세스 안 — Green Context · 멀티 모델 서버

칸막이를 **한 프로그램 안**에 치는 방법도 있다.

- **[Green Context](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html)**: CUDA 드라이버 API 에 있는 기능이다. GPU 의 SM 일부만 골라 가벼운 컨텍스트를 만들고, 그 위에 스트림을 띄운다. 문서에는 "SM 을 공간적으로 나눠서 골라 쓴다"고 적혀 있다. 그러니까 한 프로그램이 "이 일은 SM 20개로, 저 일은 나머지로" 하고 스스로 나누는 것이다. 쿠버네티스는 전혀 모른다.
- **멀티 모델 서버**: 추론 서버 하나가 모델 여러 개를 올려 같이 서비스한다. GPU 입장에서는 그냥 프로세스 하나다. 나누는 일은 서버 프로그램의 배치 · 큐가 한다([AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})).

가장 잘게, 가장 자유롭게 나눈다. 대신 격리라는 말은 거의 의미가 없다. 한 집에 사는 가족끼리 방을 나눈 것에 가깝다.

### 한눈에

| | 칸을 치는 곳 | 메모리 한도 | 연산 | 한쪽이 죽으면 | 필요한 것 |
|---|---|---|---|---|---|
| vGPU | VM 단위 | VM 마다 | 시간 분할 또는 MIG | 다른 VM 은 산다 | 라이선스 · 하이퍼바이저 |
| MIG | 하드웨어 | **하드웨어로** | 하드웨어로 나뉨 | 다른 칸은 산다 | 데이터센터 GPU |
| time-slicing | 드라이버 · 시간 | **없음** | 번갈아 | 다른 쪽은 산다 | 없음(기본 동작) |
| MPS | MPS 서버 | 걸 수 있음 | 동시에, 비율 제한 | **같이 쓰러질 수 있다** | 리눅스, MPS 데몬 |
| HAMi-core | 라이브러리 | 소프트웨어로 | 느슨한 제한 | 다른 쪽은 산다 | HAMi 설치 |
| Green Context · 멀티 모델 | 프로세스 안 | 프로그램이 알아서 | 프로그램이 알아서 | 프로세스째 같이 | 코드 · 서버 설정 |

## 3. 위층: 쿠버네티스에 어떻게 알리나

### device plugin — 개수만 센다

[AI 인프라 기초 4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})에서 본 기본 방식이다. 노드에 `nvidia.com/gpu: 1` 같은 **정수 개수**를 알린다. 스케줄러는 숫자만 빼고 더한다.

- **time-slicing 설정**: GPU 한 장을 `nvidia.com/gpu: 4` 로 **복제해서** 알린다. 장부에는 4장, 실제로는 1장이다. 아래층은 그냥 기본 time-slicing 이다.
- **MIG**: 잘라 둔 칸을 `nvidia.com/mig-1g.6gb` 같은 **다른 이름의 자원**으로 알린다. 칸 모양은 노드에서 미리 잘라 둬야 한다.
- **MPS**: 플러그인이 MPS 데몬을 같이 띄운다. 복제한 개수만큼 메모리 · 연산을 똑같이 나눠 한도를 건다(플러그인 README 기준 실험 기능, MIG 와 같이는 안 됨).

어떤 경우든 파드가 고를 수 있는 건 "몇 개"뿐이다. "메모리 20GB 이상인 GPU" 같은 주문은 못 한다.

### 스케줄러 확장 — "0.5장"을 장부에 적기

[KAI 스케줄러]({% post_url chat/2026-12-03-nvidia-runai-open-source %})의 `gpu-fraction`, HAMi 스케줄러가 여기 속한다. 기본 스케줄러가 못 세는 "반 장"을 **자기 장부(어노테이션 · 자체 상태)** 로 센다. 아래층이 time-slicing 이면 약속만 하고 안 막는다. 아래층이 HAMi-core 면 실제로 막는다.

### DRA — 장치 주문서

[DRA](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)(Dynamic Resource Allocation)는 쿠버네티스 본체의 새 장치 할당 방식이다. 개수가 아니라 **주문서**를 쓴다.

| 객체 | 누가 만드나 | 비유 |
|---|---|---|
| `ResourceSlice` | 드라이버가 노드마다 | 메뉴판. 이 노드에 이런 장치가, 이런 속성 · 용량으로 있다 |
| `DeviceClass` | 드라이버 · 관리자 | 메뉴 분류. "GPU 통째" · "MIG 칸" 같은 묶음 |
| `ResourceClaim` · `ResourceClaimTemplate` | 사용자 | 주문서. 어떤 분류에서, 어떤 조건으로, 어떤 설정으로 |

스케줄러는 주문서를 읽고 메뉴판에서 맞는 장치를 고른다. 주문서에는 [CEL](https://kubernetes.io/docs/reference/using-api/cel/) 식으로 "메모리 40Gi 이상" 같은 조건을 쓸 수 있다. 장치에 넘길 **설정**도 같이 쓸 수 있다. 여기서 나눠 쓰기가 들어온다.

[12.17 동향]({% post_url trends/2026-12-17-trends-kubernetes %})에서 본 대로, v1.38 에서 나눠 쓰기에 쓰이는 DRA 기능 셋이 Stable 이 됐다.

- **Partitionable devices**: 장치를 어떻게 쪼갤 수 있는지 알린다. 스케줄러는 **물리적으로 겹치는 조각을 동시에 내주지 않는다.**
- **Consumable capacity**: 서로 남인 claim 여럿이 **한 장치의 용량을 나눠** 가진다.
- **Device binding conditions**: 준비에 시간이 걸리는 장치가 준비될 때까지 파드를 노드에 확정하지 않는다.

## 4. DRA 위에서 아래층을 고르는 법 — NVIDIA DRA 드라이버

DRA 는 틀일 뿐이다. 실제로 GPU 를 알리고 쪼개는 건 **DRA 드라이버**가 한다. NVIDIA 의 [DRA Driver for NVIDIA GPUs](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu)(지금은 kubernetes-sigs 아래, 최신 v0.5.1)가 그 드라이버다. 문서를 읽어 보면 앞 장의 아래층이 **주문서의 한 칸**으로 들어와 있다.

DeviceClass 부터 이렇게 나뉜다.

| DeviceClass | 무엇 |
|---|---|
| `gpu.nvidia.com` | GPU 통째(나눠 쓰기 설정을 붙일 수 있다) |
| `mig.nvidia.com` | MIG 칸 |
| `vfio.gpu.nvidia.com` | VFIO passthrough(VM 용) |
| `admin.gpu.nvidia.com` | 모니터링용 관리자 접근 |

### 한 claim 을 같이 쓰기 — time-slicing · MPS

드라이버 문서는 이것을 **user-mediated sharing** 이라 부른다. 사용자가 "이 컨테이너들끼리 같이 쓴다"고 정하는 방식이다. 같은 `ResourceClaim` 을 여러 컨테이너(또는 같은 네임스페이스의 여러 파드)가 가리킨다. 아래층은 claim 의 `config` 칸에 적는다. 아래는 저장소 예제(`demo/specs/quickstart/v1/gpu-test-mps.yaml`)의 claim 부분이다.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  namespace: gpu-test-mps
  name: shared-gpu
spec:
  spec:
    devices:
      requests:
      - name: mps-gpu
        exactly:
          deviceClassName: gpu.nvidia.com
      config:
      - requests: ["mps-gpu"]
        opaque:
          driver: gpu.nvidia.com
          parameters:
            apiVersion: resource.nvidia.com/v1beta1
            kind: GpuConfig
            sharing:
              strategy: MPS
              mpsConfig:
                defaultActiveThreadPercentage: 50
                defaultPinnedDeviceMemoryLimit: 10Gi
```

2장의 MPS 환경 변수 두 개가 그대로 `defaultActiveThreadPercentage` · `defaultPinnedDeviceMemoryLimit` 칸이 됐다. 파드 쪽에서는 컨테이너 둘이 같은 claim 의 같은 request(`mps-gpu`)를 가리킨다.

`strategy: TimeSlicing` 으로 바꾸면 time-slicing 이다. 이때는 `interval` 을 `Default` · `Short` · `Medium` · `Long` 중에 고를 수 있다. 짧을수록 컨텍스트를 자주 바꾼다. device plugin 시절에는 못 하던 일이다. 이 둘은 드라이버의 Beta 기능이고 기본으로 켜져 있다.

여기서 재미있는 점이 하나 있다. 같은 claim 을 가리키기만 하고 아무 설정도 안 하면, 아래층은 그냥 **기본 time-slicing** 이다(문서 표현으로 "By default, CUDA time-slices"). 2장에서 "아무것도 안 해도 일어나는 동작"이라고 한 그것이다.

### 남끼리 한 장치를 나누기 — consumable capacity

두 번째는 **system-mediated sharing** 이다. 서로 모르는 파드(다른 네임스페이스여도 된다)가 각자 claim 을 내면, 스케줄러가 남은 용량을 보고 같은 GPU 에 넣는다. 드라이버의 `ConsumableShares` 기능(Alpha, 기본 꺼짐)을 켜고 셈법을 고른다.

| `consumableShares` | 셈법 |
|---|---|
| `memory` | claim 이 요청한 메모리(MiB 단위)를 뺀다. 요청 안 하면 **전부** 가져간 것으로 친다 |
| `unlimited` | 기본 0 으로 친다. 몇 개든 들어간다 |
| `4` 같은 숫자 | 장치를 4몫으로 나눠 claim 마다 1몫씩 |

`memory` 모드라면 주문서는 이렇게 쓴다.

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: gpu-4gi
spec:
  spec:
    devices:
      requests:
      - name: gpu
        exactly:
          deviceClassName: gpu.nvidia.com
          capacity:
            requests:
              memory: 4Gi
```

그리고 문서에 이 줄이 굵게 적혀 있다. **"Capacity is scheduling accounting, not runtime isolation."** 4Gi 는 스케줄러 장부일 뿐이다. 파드가 실제로 몇 GB 를 쓰는지는 아무도 막지 않는다. 1장에서 말한 "장부 vs 칸막이" 사고가 DRA 에서도 그대로 일어날 수 있다는 뜻이다. 게다가 이 모드를 켜면 **MPS 는 못 쓴다.** 그러니 메모리를 막을 아래층(MPS)과 같이 쓰는 길도 지금은 막혀 있다.

### MIG 를 필요할 때 자르기 — dynamic MIG

device plugin 방식의 MIG 는 노드에서 미리 잘라 둬야 했다(static). DRA 드라이버의 **dynamic MIG**(Beta, 기본 꺼짐)는 순서를 뒤집는다.

1. **가능한 모든 칸을 메뉴판에 올린다.** 아직 하나도 안 잘랐는데도, 프로필마다 놓일 수 있는 자리를 전부 `ResourceSlice` 에 적는다. GPU 마다 SM · 메모리 카운터를 같이 적고, 각 칸이 카운터를 얼마나 먹는지도 적는다.
2. **스케줄러가 고르면 그때 자른다.** 카운터 덕분에 서로 겹치는 칸을 동시에 내주지 않는다. 이게 Partitionable devices 기능이다. 노드의 kubelet 플러그인이 파드를 준비할 때 실제 MIG 칸을 만든다.
3. **claim 이 끝나면 칸을 다시 없앤다.**

편해 보이지만 문서의 주의 사항도 같이 읽어야 한다.

- 드라이버가 만들지 않은 MIG 칸은 플러그인이 뜰 때 **지운다.** 지키고 싶은 칸이 있는 노드에서는 켜지 말 것.
- 돌아가는 중에 `nvidia-smi mig` 나 `mig-parted` 로 손대지 말 것.
- dynamic MIG 에서 MPS 는 GPU 통째에만 된다.

### 지금 어디까지 왔나

드라이버 README 를 보면 GPU 쪽은 "일부 기능을 써 볼 수는 있지만 **아직 공식 지원은 아니다**"라고 적혀 있다. 그래서 Helm 차트에서 GPU kubelet 플러그인이 **기본으로 꺼져 있다**(설치 예시에 `--set gpuResourcesEnabledOverride=true` 가 붙는 이유). 공식 지원이 먼저 된 쪽은 멀티 노드 NVLink 용 `ComputeDomain` 이다. 쿠버네티스 쪽 틀은 Stable 이 됐다. 하지만 GPU 나눠 쓰기를 DRA 로 운영하는 건 아직 "해 볼 만한 단계"라고 보는 게 맞다.

## 5. 직접 확인

DRA 드라이버가 없어도 **쿠버네티스 쪽 틀**은 볼 수 있다. kind 클러스터(v1.37)에서 쳐 봤다.

```bash
kubectl api-resources --api-group=resource.k8s.io
```

```
NAME                     SHORTNAMES   APIVERSION           NAMESPACED   KIND
deviceclasses                         resource.k8s.io/v1   false        DeviceClass
devicetaintrules                      resource.k8s.io/v1   false        DeviceTaintRule
resourceclaims                        resource.k8s.io/v1   true         ResourceClaim
resourceclaimtemplates                resource.k8s.io/v1   true         ResourceClaimTemplate
resourceslices                        resource.k8s.io/v1   false        ResourceSlice
```

```bash
kubectl get deviceclasses,resourceslices
```

```
No resources found
```

틀은 있는데 메뉴판(`ResourceSlice`)은 비어 있다. 드라이버가 아직 아무 장치도 알리지 않았다는 뜻이다. 주문서에 쓸 수 있는 칸은 `kubectl explain` 으로 본다.

```bash
kubectl explain resourceclaim.spec.devices.requests.exactly --recursive | head -30
```

```
FIELDS:
  adminAccess	<boolean>
  allocationMode	<string>
  enum: All, ExactCount
  capacity	<CapacityRequirements>
    requests	<map[string]Quantity>
  count	<integer>
  ...
  deviceClassName	<string> -required-
  selectors	<[]DeviceSelector>
    cel	<CELDeviceSelector>
      expression	<string> -required-
```

4장의 `capacity.requests` 와 CEL `selectors` 가 이미 API 에 들어와 있다.

이미 쓰고 있는 GPU 노드라면 지금 무엇이 어느 층인지도 확인해 볼 만하다.

```bash
# 위층: device plugin 이 장부에 몇 장으로 올렸나 (time-slicing 복제면 실제 장수보다 크다)
kubectl get node <노드> -o jsonpath='{.status.allocatable}' | tr ',' '\n' | grep nvidia

# 아래층: GPU 가 실제로 몇 장이고, MIG 가 켜졌나
nvidia-smi -L
nvidia-smi --query-gpu=name,mig.mode.current --format=csv
```

## 6. 그래서 무엇을 고르나

자세한 추천은 [AI 인프라 기초 5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %}#7-그래서-무엇을-쓰나)에 표로 정리했다. 이 글의 두 층 관점으로 한 번 더 줄이면 이렇다.

1. **먼저 아래층을 고른다.** "옆 작업이 나를 방해하면 안 된다"면 MIG(되는 GPU 라면)나 통째다. "좀 느려져도 되니 많이 올리자"면 time-slicing 이다. "동시에 돌면서 한도도 걸자"면 MPS 나 HAMi 다.
2. **그다음 위층을 고른다.** 지금 운영이라면 device plugin(+ 필요하면 KAI · HAMi)이 무난하다. DRA 는 틀이 Stable 이 됐고 드라이버가 따라오는 중이다. 새로 설계하는 클러스터라면 kind 같은 곳에서 미리 만져 볼 만하다.
3. **장부에 적은 숫자를 아래층이 지키는지 꼭 확인한다.** time-slicing 복제, KAI 기본 fraction, DRA consumable capacity 는 모두 **장부만** 나눈다.

## 7. 정리

- GPU 나눠 쓰기는 **아래층(칸을 어디에 치나)** 과 **위층(쿠버네티스에 어떻게 알리나)** 으로 나눠 보면 덜 헷갈린다.
- 아래층은 바깥부터 vGPU · MIG · time-slicing · MPS · HAMi-core · 프로세스 안(Green Context · 멀티 모델 서버) 순이다. 바깥일수록 단단하고, 안쪽일수록 잘게 나뉜다.
- DRA 는 나눠 쓰는 **방법**이 아니라 **주문서 양식**이다. NVIDIA DRA 드라이버에서는 time-slicing · MPS · MIG 가 주문서의 한 칸으로 들어간다.
- consumable capacity 의 메모리 요청은 **장부**일 뿐 실제 한도가 아니다. GPU 는 장부를 안 읽는다.

배달 앱이 아무리 좋아져도 짜장면은 주방에서 만든다. 이 비유 하나만 기억하면 된다.

## 참고

- [Kubernetes — Dynamic Resource Allocation](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)
- [DRA Driver for NVIDIA GPUs — GitHub](https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu) · [문서 사이트](https://dra-driver-nvidia-gpu.sigs.k8s.io/docs/install/)
- [NVIDIA MPS 문서](https://docs.nvidia.com/deploy/mps/index.html)
- [NVIDIA MIG User Guide](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/)
- [NVIDIA vGPU User Guide](https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/index.html)
- [CUDA Driver API — Green Contexts](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__GREEN__CONTEXTS.html)
- [NVIDIA GPU Operator — GPU Sharing](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
