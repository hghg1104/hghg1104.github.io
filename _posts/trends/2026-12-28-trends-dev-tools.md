---
title: "개발 도구 최신 동향 — 2026.12.28"
date: 2026-12-28 15:15:00 +0900
categories: [최신 동향, 개발 도구]
trend: true
permalink: /posts/2026-12-28-trends-dev-tools/
tags: [최신 동향, gpu, gpu-sharing, nvidia, cuda, container-toolkit, kai-scheduler, hami, cgroup]
---

연휴(12.23 ~ 12.28) 동안의 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 하나지만 GPU 나눠 쓰기를 공부한다면 꽤 큰 변화다. vLLM v0.36.0 은 새 모델 지원 위주라 뺐고, containerd 2.4.4 · 2.3.9 · 2.0.15 는 [12.23 동향]({% post_url trends/2026-12-23-trends-dev-tools %})에서 다뤘다.

> 한 줄 요약: NVIDIA 드라이버 **R615(CUDA 13.4)** 부터 **cgroup 으로 GPU 메모리 한도**를 걸 수 있게 됐다. 컨테이너에는 환경 변수 `NVIDIA_GPU_MEMORY_REQUEST` · `NVIDIA_GPU_MEMORY_LIMIT` 로 준다(Container Toolkit 1.20.1). **KAI 스케줄러 v0.22.0** 이 이것을 먼저 쓴다. 드라이버가 받쳐 주면 "0.5장" 파드에 HAMi-core 를 끼우지 않고 **드라이버가 메모리를 막는다.**
{: .prompt-info }

## 1. GPU 메모리 한도가 드라이버로 들어왔다

**왜 볼 만한가**: [잡담 — GPU 나눠 쓰기 총정리]({% post_url chat/2026-12-23-gpu-sharing-methods %})에서 아래층(칸을 어디에 치나)을 정리하면서, time-slicing 은 **메모리를 안 나눈다**고 했다. 한 파드가 메모리를 다 잡으면 옆 파드가 죽는다. [AI 인프라 기초 5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %}#6-실습--메모리는-나눠지지-않는다)에서 직접 보기도 했다. MIG 가 없는 GPU 에서 메모리 한도를 걸려면 [HAMi-core]({% post_url chat/2026-12-23-gpu-sharing-methods %}#라이브러리--hami-core) 처럼 **CUDA 호출을 가로채는 라이브러리**를 컨테이너에 끼우는 수밖에 없었다. 이제 그 일을 **드라이버가** 한다.

### 무엇이 생겼나

원문 세 곳을 이어 읽으면 이렇다.

- **CUDA 13.4 릴리스 노트**: "CUDA and NVML add **cgroup-based GPU-memory limits**." 메모리를 잡는 API 와 **남은 메모리를 알려 주는 API 가 정한 한도를 따른다.** NVML 과 `nvidia-smi` 에도 관리 기능이 들어갔다. 같은 릴리스에서 MPS 에도 cgroup 과 엮인 장치 메모리 한도, **컨테이너별 time slicing** 이 들어갔다.
- **NVIDIA Container Toolkit 1.20.1**: 컨테이너가 GPU 마다 **약한(soft) · 강한(hard) CUDA 메모리 한도**를 걸 수 있다. `NVIDIA_GPU_MEMORY_REQUEST` 와 `NVIDIA_GPU_MEMORY_LIMIT` 환경 변수에 **MiB** 로 준다. **R615 이상 드라이버**가 필요하다. 노트에는 어느 변수가 약한 쪽인지까지는 안 적혀 있다. 이름으로 보면 쿠버네티스의 requests · limits 처럼 REQUEST 가 약한 쪽, LIMIT 가 강한 쪽으로 읽힌다.
- **KAI 스케줄러 v0.22.0**(12.22): HAMi-core 모드에서 이 환경 변수로 메모리를 격리하는 기능이 들어갔다(PR #2923).

"남은 메모리를 알려 주는 API 도 한도를 따른다"는 점이 중요하다. 프레임워크는 보통 시작할 때 "GPU 메모리가 얼마 남았나"를 묻고 그만큼 미리 잡는다. 한도만 걸고 남은 양은 GPU 전체로 알려 주면, 프로그램은 크게 잡으려다 실패한다. 둘 다 한도를 따르면 프로그램 눈에는 **작은 GPU 하나**로 보인다.

### KAI 는 어떻게 고르나

KAI 문서(`docs/gpu-sharing/hami/README.md`)와 바인더 코드에 순서가 적혀 있다. 파드가 `gpu-fraction`(예: 0.5장)이나 `gpu-memory` 를 요청해서 노드가 정해지면, 바인더의 `hamicore` 플러그인이 **그 노드의 드라이버 버전**을 본다. 보는 곳은 노드 라벨 `nvidia.com/cuda.driver-version.full` 이다.

| 노드 드라이버 | KAI 가 컨테이너에 넣는 것 | 메모리를 막는 쪽 |
|---|---|---|
| 주 버전 615 이상 | `NVIDIA_GPU_MEMORY_REQUEST` · `NVIDIA_GPU_MEMORY_LIMIT` (같은 값, MiB) | **드라이버**(cgroup) |
| 그보다 낮음 · 라벨 없음 | `CUDA_DEVICE_MEMORY_LIMIT` + `LD_PRELOAD=/usr/local/vgpu/libvgpu.so` | **HAMi-core**(라이브러리 가로채기) |

드라이버 쪽으로 가면 HAMi-core 는 **감시와 연산 쪽 격리에만** 쓰인다고 PR 설명에 적혀 있다. HAMi-core 로 물러나는 게 싫으면 파드에 `kai-resource-isolator.io/cgroup-fallback: "false"` 어노테이션을 단다. 그러면 드라이버가 낮은 노드에서는 **바인딩을 실패시킨다.** "소프트웨어로 대충 막을 바엔 차라리 안 띄운다"를 고를 수 있는 셈이다.

### 아직 조심할 것

- **드라이버가 R615 이상이어야 한다.** 이 블로그 실습 장비는 둘 다 아직 아래라(A30 595.99, RTX 5080 610.88) 직접 확인은 못 했다. 드라이버를 올리면 따로 실습 글로 다룬다.
- 이 한도는 **메모리** 이야기다. 연산(SM) 시간은 여전히 time-slicing 처럼 돌아가며 쓴다. MIG 처럼 하드웨어로 나눈 것과는 다르다. 옆 파드가 연산을 많이 쓰면 내 지연은 흔들린다.
- `NVIDIA_GPU_MEMORY_*` 는 **컨테이너 툴킷이 읽는 환경 변수**다. 파드 YAML 에 손으로 적는 것도 이론상 되지만, 그러면 아무나 자기 한도를 크게 적을 수 있다. KAI 처럼 **스케줄러가 장부대로 넣어 주는** 쪽이 맞는 쓰임이다.

### 직접 확인: 내 드라이버와 툴킷

```bash
nvidia-smi --query-gpu=name,driver_version --format=csv,noheader
nvidia-ctk --version | head -1
```

이 블로그의 두 장비에서는 이렇게 나온다.

```text
NVIDIA A30, 595.99.02
NVIDIA Container Toolkit CLI version 1.20.0
```

```text
NVIDIA GeForce RTX 5080, 610.88
```

드라이버 맨 앞 숫자가 615 이상이고 툴킷이 1.20.1 이상이어야 이 기능을 쓸 수 있다. 쿠버네티스 노드라면 [GPU Feature Discovery](https://github.com/NVIDIA/k8s-device-plugin/tree/main/docs/gpu-feature-discovery)(GFD)가 붙여 둔 라벨로도 본다. KAI 가 보는 것도 이 라벨이라, GFD 가 없으면 칸이 비고 KAI 는 HAMi-core 쪽으로 간다.

```bash
kubectl get nodes -L nvidia.com/cuda.driver-version.full
```

### v0.22.0 의 다른 것

같은 릴리스에서 공부할 만한 것만 짧게 적는다.

- **분수 GPU 계산 고침**: `0.55` 같은 분수 요청이 GPU 메모리 크기에 따라 큐 한도를 셀 때 **올림**되던 버그를 고쳤다(v0.19.4 · v0.18.12 · v0.16.22 · v0.14.17 에도 들어갔다). 장부를 실제보다 많이 써서 큐가 일찍 꽉 차 보이던 문제다.
- **DRA 관리자 접근 claim 은 GPU 사용량으로 안 센다**: 감시용으로 GPU 에 붙는 [DRA]({% post_url chat/2026-12-23-gpu-sharing-methods %}#dra--장치-주문서) `admin` claim 이 큐 사용량을 잡아먹지 않는다.
- **`kai.scheduler/safe-to-disrupt` 어노테이션**: 공평 분배가 아닌 이유(자리 모으기 · consolidation 등)로 파드를 옮기려 할 때 빠질 수 있다.
- **`nodeassignment` 플러그인(Alpha, 기본 꺼짐)**: 노드에 `kai.scheduler/assigned-queue=<큐>` 라벨을 달면 그 큐의 파드는 그 노드를 좋아하고, 다른 큐의 파드는 피한다. 팀마다 노드를 반쯤 떼어 주는 용도다.

출처: [KAI-Scheduler v0.22.0 릴리스](https://github.com/kai-scheduler/KAI-Scheduler/releases/tag/v0.22.0) · [PR #2923](https://github.com/kai-scheduler/KAI-Scheduler/pull/2923) · [NVIDIA Container Toolkit 1.20.1 릴리스 노트](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/1.20.1/release-notes.html) · [CUDA 13.4.1 릴리스 노트](https://docs.nvidia.com/cuda/archive/13.4.1/cuda-toolkit-release-notes/index.html)
