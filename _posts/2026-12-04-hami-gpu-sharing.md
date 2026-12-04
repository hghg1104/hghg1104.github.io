---
title: "HAMi: GPU 한 장을 나눠 쓰면서 메모리는 진짜로 막기"
date: 2026-12-04 13:20:00 +0900
categories: [개발 도구 · 환경, AI 인프라]
tags: [hami, gpu, gpu-sharing, kubernetes, vgpu, cncf, mig, time-slicing, k3s]
toc: true
image:
  path: /assets/img/posts/hami-gpu-sharing.svg
  alt: HAMi 의 구조. 파드가 들어오면 웹훅이 HAMi 스케줄러로 보내고, 스케줄러 익스텐더가 어느 GPU 에 얼마를 줄지 정해 어노테이션에 적는다. 디바이스 플러그인이 컨테이너에 HAMi-core 를 넣고, HAMi-core 가 CUDA 호출을 가로채 메모리와 연산 한도를 지킨다
---

[지난 Run:ai 글]({% post_url 2026-12-03-nvidia-runai-open-source %})에서 걸리는 점이 하나 있었다. KAI 스케줄러의 GPU 나눠 쓰기는 기본값이 **메모리를 막지 않는다**는 것이다. "이 파드는 GPU 의 반"이라고 스케줄러가 약속만 하고, 파드가 그보다 많이 써도 아무도 말리지 않는다. 그리고 메모리를 막고 싶으면 고르라던 모드 이름이 `HamiCore` 였다.

이 글은 그 **HAMi** 를 정리한다. 무엇이고, 어떻게 메모리를 막고, 어떻게 설치해서 쓰고, 어디까지 믿으면 되는지.

> 아직 GPU 서버에서 직접 돌려 보지 않았다. 공식 문서 · README · CNCF 글을 바탕으로 정리했고, 명령 결과 화면은 지어내지 않고 "이렇게 보이면 맞다"는 설명으로 적었다. GPU 서버 실습을 하면 실제 출력으로 덧붙인다.
{: .prompt-info }

![HAMi 구조: 웹훅 → HAMi 스케줄러(익스텐더) → 디바이스 플러그인 → 컨테이너 안 HAMi-core 가 CUDA 호출을 가로채 한도를 지킴](/assets/img/posts/hami-gpu-sharing.svg){: w="960" h="504" }
_파드가 들어와서 GPU 조각을 받기까지_

## 1. HAMi 가 뭔가

HAMi(Heterogeneous AI Computing Virtualization Middleware)는 **쿠버네티스에서 GPU 같은 AI 가속기를 쪼개 쓰게 해 주는 오픈소스**다.

- 원래 이름은 k8s-vGPU-scheduler 였다
- 2024-08 CNCF Sandbox 에 들어갔고, 2026 년 7월 **Incubating** 으로 올라갔다
- 2026년 12월 공식 Helm 차트 저장소 기준 최신 버전은 **2.11.1** 이다(`helm search repo hami-charts/hami` 로 확인). 2.9 무렵부터 쿠버네티스 DRA 쪽 지원도 넣고 있다
- NVIDIA 말고도 화웨이 Ascend, Cambricon MLU, Hygon DCU 등 여러 회사 가속기를 같은 방식으로 다룬다. 이름의 "Heterogeneous(여러 종류)"가 이 뜻이다

한 줄로 말하면 이렇다.

> 파드가 **"GPU 메모리 3000MiB, 연산 30%"** 처럼 조각을 요청하면, 스케줄러가 그 조각이 남은 GPU 를 골라 주고, 컨테이너 안에서는 **정말로 3000MiB 넘게 못 쓰게** 막는다.

## 2. 왜 필요한가: 기본 방식들의 빈칸

GPU 한 장을 여럿이 쓰는 방법은 이미 몇 가지 있다. 문제는 각자 빈칸이 있다는 것이다.

| 방식 | 나누는 단위 | 메모리 한도 | 연산 한도 | 필요한 GPU |
|---|---|---|---|---|
| 기본 디바이스 플러그인 | 장 단위(정수) | 해당 없음(통째로 줌) | 해당 없음 | 아무거나 |
| time-slicing | "4개인 척" 복제 | **없음** | 없음(번갈아 쓰기) | 아무거나 |
| MPS | 프로세스 동시 실행 | 설정으로 가능 | 비율 설정 가능 | Volta 이후 |
| MIG | 하드웨어로 칸막이 | **있음(하드웨어)** | 있음(하드웨어) | A100 · A30 · H100 급만, 정해진 크기만 |
| KAI `gpu-fraction` 기본 모드 | 0.5 같은 비율 | **없음**(약속만) | 없음 | 아무거나 |
| **HAMi** | MiB · % 단위로 자유롭게 | **있음(소프트웨어)** | 있음(느슨함) | 아무거나 |

- time-slicing 이나 KAI 기본 모드는 **스케줄러 장부에서만** 나눈다. 파드 하나가 메모리를 다 잡으면 같은 GPU 의 다른 파드가 `CUDA out of memory` 로 죽는다
- MIG 는 확실하지만 비싼 GPU 에서만 되고, 크기가 정해져 있다(예: A30 은 6GB 짜리 4칸 같은 식)
- HAMi 는 그 사이를 메운다. **어떤 GPU 든 원하는 크기로 나누고, 메모리는 실제로 막는다**

## 3. 어떻게 동작하나

부품은 넷이다.

| 부품 | 하는 일 |
|---|---|
| 뮤테이팅 웹훅 | 파드가 `nvidia.com/gpumem` 같은 HAMi 자원을 요청하면 `schedulerName` 을 HAMi 스케줄러로 바꿔 놓는다 |
| HAMi 스케줄러 | 기본 kube-scheduler 에 **스케줄러 익스텐더**를 붙인 것. 노드 · GPU 별로 남은 메모리 · 연산을 세고, 어느 GPU 를 줄지 정해 파드 어노테이션에 적는다 |
| HAMi 디바이스 플러그인 | 노드에서 GPU 를 쪼갠 개수로 보고하고, 파드가 뜰 때 정해진 GPU 와 한도 정보(환경 변수)를 컨테이너에 넣는다 |
| HAMi-core (`libvgpu.so`) | 컨테이너 안에 미리 실리는(preload) 라이브러리. **CUDA 호출을 가로채** 한도를 지킨다 |

핵심은 마지막 HAMi-core 다. 프로그램이 GPU 메모리를 달라고 하면(cudaMalloc 등) 그 요청이 드라이버(`libcuda.so`)에 닿기 전에 HAMi-core 가 먼저 받는다.

- 지금까지 쓴 양 + 이번 요청이 한도를 넘으면 **드라이버에 넘기지 않고 바로 "메모리 부족" 오류를 돌려준다**
- 메모리 크기를 물어보면 실제 GPU 크기가 아니라 **한도를 대답한다.** 그래서 컨테이너 안 `nvidia-smi` 에 24GB 가 아니라 요청한 크기가 보인다(NVML 호출도 가로챔)
- 연산(SM) 한도는 커널을 내보내는 빈도를 시간 단위로 조절해서 평균 사용률을 맞춘다. 칸막이가 아니라 **속도 조절**이다

리눅스로 비유하면, cgroup 처럼 커널이 막는 게 아니라 **프로그램 안에 끼워 넣은 대리인이 막는 것**이다. 이 차이가 6장의 한계로 이어진다.

## 4. 설치하고 써 보기 (K3s 기준)

[기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 에 **NVIDIA GPU 가 달린 노드**가 있다고 보고 진행한다. 헬름이 필요하다.

### 4-1. 준비: 드라이버와 컨테이너 툴킷

1. 노드에 NVIDIA 드라이버가 깔려 있어야 한다. 노드에서 `nvidia-smi` 를 쳐서 GPU 이름과 메모리가 나오면 된다
2. NVIDIA Container Toolkit 을 깐다(NVIDIA 공식 설치 문서대로 저장소를 추가하고 `nvidia-container-toolkit` 패키지를 설치)
3. K3s 를 재시작한다. K3s 는 시작할 때 nvidia 런타임을 찾으면 containerd 설정에 자동으로 넣는다

```bash
sudo systemctl restart k3s
kubectl get runtimeclass
```

이렇게 나오면 맞다: 목록에 `nvidia` 가 있다.

4. **HAMi 는 nvidia 런타임이 "기본" 런타임이길 요구한다.** K3s 는 nvidia 런타임을 추가만 하고 기본값은 바꾸지 않으므로, 설정 파일에 한 줄 넣고 재시작한다.

```bash
echo 'default-runtime: nvidia' | sudo tee -a /etc/rancher/k3s/config.yaml
sudo systemctl restart k3s
```

> 이미 NVIDIA 디바이스 플러그인(또는 GPU Operator 의 디바이스 플러그인)을 쓰고 있다면 HAMi 를 깔기 전에 끈다. 둘 다 `nvidia.com/gpu` 를 보고해서 서로 덮어쓴다.
{: .prompt-warning }

### 4-2. 노드 표시하고 설치

HAMi 는 `gpu=on` 라벨이 붙은 노드만 관리한다. 노드 이름은 `kubectl get nodes` 로 확인한다(아래 `my-pc` 는 예시).

```bash
kubectl label nodes my-pc gpu=on

helm repo add hami-charts https://project-hami.github.io/HAMi/
helm repo update
helm install hami hami-charts/hami -n kube-system
```

확인:

```bash
kubectl get pods -n kube-system | grep hami
```

이렇게 나오면 맞다: `hami-device-plugin-...` 와 `hami-scheduler-...` 가 `Running` 이다.

노드가 보고하는 GPU 개수도 본다.

```bash
kubectl describe node my-pc | grep nvidia.com/gpu
```

이렇게 나오면 맞다: GPU 가 1장인데 `nvidia.com/gpu: 10` 처럼 **10배**로 보인다. 헬름 값 `devicePlugin.deviceSplitCount`(기본 10)만큼 한 GPU 에 파드를 올릴 수 있다는 뜻이다.

> 예전 문서에는 "HAMi 스케줄러 이미지 버전을 클러스터의 쿠버네티스 버전과 맞추라"(`kubectl version` 으로 확인)는 안내가 있었다. 설치 뒤 `hami-scheduler` 파드가 뜨지 않으면 이 부분부터 본다. 지금 차트에서 자동으로 맞춰 주는지는 확인하지 못했다.
{: .prompt-tip }

### 4-3. 조각을 요청하는 파드

```bash
kubectl create namespace lab
```

`gpu-small.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: gpu-small
  namespace: lab
spec:
  restartPolicy: Never
  containers:
    - name: cuda
      image: nvidia/cuda:12.4.1-base-ubuntu22.04
      command: ["sleep", "infinity"]
      resources:
        limits:
          nvidia.com/gpu: 1        # vGPU 1개(= 물리 GPU 한 장 안의 조각 1개)
          nvidia.com/gpumem: 3000  # GPU 메모리 3000MiB 까지
          nvidia.com/gpucores: 30  # 연산은 GPU 전체의 30% 까지
```

```bash
kubectl apply -f gpu-small.yaml
kubectl get pod gpu-small -n lab
```

이렇게 나오면 맞다: `Running`. 이제 안에서 `nvidia-smi` 를 본다.

```bash
kubectl exec -n lab gpu-small -- nvidia-smi
```

이렇게 나오면 맞다: GPU 이름은 진짜 GPU 그대로인데, **메모리 전체(Total)가 실제 크기가 아니라 3000MiB 로** 보인다. HAMi-core 가 "이 컨테이너의 GPU 는 3000MiB 짜리"라고 대답하기 때문이다.

자원 이름 정리:

| 자원 | 뜻 | 단위 |
|---|---|---|
| `nvidia.com/gpu` | vGPU 개수. 2 면 **서로 다른 물리 GPU** 두 장에서 하나씩 | 개 |
| `nvidia.com/gpumem` | vGPU 하나당 메모리 | MiB |
| `nvidia.com/gpumem-percentage` | 메모리를 비율로(`gpumem` 과 둘 중 하나만) | % |
| `nvidia.com/gpucores` | vGPU 하나당 연산 비율 | % |

### 4-4. 한도를 넘기면

컨테이너 안에서 PyTorch 같은 걸로 3000MiB 보다 큰 텐서를 잡으면 `CUDA out of memory` 오류가 **그 컨테이너 안에서** 난다. 같은 GPU 의 다른 파드는 영향을 받지 않는다. 이게 time-slicing · KAI 기본 모드와의 차이다. 그쪽에서는 넘친 메모리를 실제로 가져가 버려서, 남이 OOM 으로 죽는다.

### 4-5. 끝정리

```bash
kubectl delete namespace lab
# HAMi 까지 지우려면
helm uninstall hami -n kube-system
kubectl label nodes my-pc gpu-
```

`default-runtime: nvidia` 줄은 다른 GPU 작업에 필요할 수 있으니 상황에 맞춰 남기거나 지운다.

## 5. 더 쓸 만한 설정

**어느 노드 · 어느 GPU 에 놓을지(binpack / spread)**

| 정책 | 기본값 | 뜻 |
|---|---|---|
| 노드 고르기 `nodeSchedulerPolicy` | `binpack` | 이미 쓰는 노드에 몰아 넣기(빈 노드를 남김) |
| GPU 고르기 `gpuSchedulerPolicy` | `spread` | 노드 안에서는 GPU 들에 흩어 놓기(서로 덜 부딪힘) |

헬름 값 `scheduler.defaultSchedulerPolicy.*` 로 전체 기본을 바꾸고, 파드 어노테이션(`hami.io/node-scheduler-policy`, `hami.io/gpu-scheduler-policy`)으로 파드마다 다르게 줄 수 있다.

**메모리 부풀리기(`deviceMemoryScaling`)**: 기본 1. 1 보다 크게 주면 실제보다 큰 메모리가 있는 것처럼 나눈다(실험 기능). 넘친 만큼은 시스템 메모리를 쓰므로 느려진다.

**MIG 와 같이 쓰기(Dynamic MIG)**: MIG 가 되는 GPU 에서는 노드를 MIG 모드로 두고, HAMi 가 요청 크기에 맞는 MIG 칸을 nvidia-mig-parted 로 만들어 준다. 파드 어노테이션 `nvidia.com/vgpu-mode: "mig"` 로 MIG 칸을 고집할 수 있다. 문서에서도 실험 기능으로 다룬다.

**모니터링**: HAMi 스케줄러가 31993 포트(NodePort)로 프로메테우스 지표를 낸다. GPU 별로 얼마가 할당됐고 실제로 얼마나 쓰는지 볼 수 있다.

## 6. 어디까지 믿으면 되나 (한계)

- **메모리 한도는 "실수 방지"용이지 보안 경계가 아니다.** 막는 쪽이 컨테이너 안의 라이브러리라서, 그 라이브러리를 거치지 않는 프로그램(LD_PRELOAD 를 빼거나 CUDA 를 정적으로 묶은 경우 등)은 한도를 벗어날 수 있다. 서로 믿을 수 없는 사용자끼리 나눠야 하면 MIG 같은 하드웨어 칸막이를 쓴다
- **연산 한도는 느슨하다.** 시간 단위 속도 조절이라 순간적으로는 한도를 넘기도 하고, 한 파드의 무거운 커널이 다른 파드의 지연을 늘리는 것도 막지 못한다. 지연에 민감한 추론을 섞어 둘 때 주의한다
- **장애도 같이 겪는다.** 한 GPU 를 나눈 파드들은 결국 같은 GPU 다. GPU 가 이상해지면 다 같이 영향을 받는다
- **CUDA 버전을 탄다.** HAMi-core 는 CUDA 호출을 가로채는 방식이라 아주 새 CUDA 버전에서는 지원이 늦을 수 있다. 버전을 올리기 전에 지원 목록을 본다
- 한도를 바꾼 뒤 예전 값이 남아 있으면 컨테이너의 `/tmp/cudevshr.cache` 캐시가 원인일 수 있다(HAMi-core 문서)

## 7. Run:ai(KAI) 와는 어떤 관계인가

경쟁 관계라기보다 **층이 다르다.**

- KAI 스케줄러: 큐 · 할당량 · 빌려 쓰기 · 묶음(갱) 스케줄링 같은 **누구에게 언제 줄지**를 잘한다. 나눠 쓰기의 기본 모드는 장부상의 약속이다
- HAMi: **받은 조각을 실제로 지키는 것**을 잘한다. 스케줄러는 단순한 편이다
- 그래서 KAI 는 `gpuSharingMode: HamiCore` 로 HAMi-core 를 가져다 메모리를 막는다. Volcano 같은 배치 스케줄러도 HAMi 를 붙여 쓴다

정리하면, 팀별 할당량과 공정한 분배가 중요하면 KAI 위에 HAMi-core 를, 단순히 "GPU 한 장에 여러 파드를 안전하게"가 목적이면 HAMi 하나로 충분하다.

## 8. 정리

- 기본 GPU 나눠 쓰기(time-slicing, KAI 기본 모드)는 **메모리를 막지 않는다.** 한 파드가 다 먹으면 남이 죽는다
- HAMi 는 `nvidia.com/gpumem` · `gpucores` 로 **MiB · % 단위 조각**을 주고, 컨테이너 안 **HAMi-core 가 CUDA 호출을 가로채 메모리를 실제로 막는다**
- 구성은 웹훅 + 스케줄러 익스텐더 + 디바이스 플러그인 + HAMi-core. 노드에 `gpu=on`, nvidia 가 기본 런타임이어야 한다
- 메모리 한도는 실수 방지용, 연산 한도는 느슨한 속도 조절이다. 보안 칸막이가 필요하면 MIG
- 2026 년 CNCF Incubating, 여러 회사 가속기 지원. KAI 의 `HamiCore` 모드도 이걸 쓴다

## 참고

- [HAMi GitHub (Project-HAMi/HAMi)](https://github.com/Project-HAMi/HAMi)
- [HAMi 문서 — project-hami.io](https://project-hami.io/)
- [CNCF — HAMi becomes a CNCF incubating project (2026-07)](https://www.cncf.io/blog/2026/07/15/hami-becomes-a-cncf-incubating-project/)
- [CNCF — Does Kubernetes DRA replace HAMi?](https://www.cncf.io/blog/2026/08/07/does-kubernetes-dra-replace-hami/)
- [CNCF 프로젝트 페이지 — HAMi](https://www.cncf.io/projects/hami/)
- [HAMi-core GitHub](https://github.com/Project-HAMi/HAMi-core)
- [Kueue — Using HAMi](https://kueue.sigs.k8s.io/docs/tasks/run/using_hami/)
- [K3s 문서 — Advanced Options (NVIDIA 컨테이너 런타임)](https://docs.k3s.io/advanced)
- [HAMi on a T4: Hard Memory Limits, Soft Compute (ITNEXT)](https://itnext.io/hami-on-a-t4-hard-memory-limits-soft-compute-5660c4691515)
