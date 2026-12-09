---
title: "CUDA 가 대체 뭔데 — 'CUDA 코어'랑 'CUDA 버전'은 왜 이름만 같나"
date: 2026-12-09 17:10:00 +0900
categories: [잡담]
tags: [잡담, cuda, gpu, nvcc, cudnn, cublas, driver, compute-capability, pytorch, rocm]
toc: true
image:
  path: /assets/img/posts/what-is-cuda.svg
  alt: CUDA 소프트웨어 층. 맨 위 PyTorch 같은 AI 프로그램, 그 아래 cuBLAS · cuDNN 같은 라이브러리, CUDA 런타임, CUDA 드라이버, 맨 아래 GPU. 옆에는 이름만 같은 하드웨어 CUDA 코어와, 서로 다른 세 가지 버전 숫자가 적혀 있다
---

[GPU 기초 시리즈]({% post_url 2026-12-09-gpu-basics-study-map %})를 쓰다 보니 "CUDA" 라는 말을 너무 당연하게 쓰고 있었다. CUDA 코어, CUDA 드라이버, CUDA 버전, CUDA 프로그래밍 가이드… 다 CUDA 인데 **가리키는 게 제각각**이다. 처음 보는 사람이면 헷갈리는 게 정상이다. 솔직히 나도 한동안 "CUDA 13.2 를 깔았으니 CUDA 코어가 늘어났나?" 수준이었다(안 늘어난다).

그래서 한 번 정리하고 간다. 코드는 거의 없다.

![CUDA 소프트웨어 층과 이름만 같은 것들](/assets/img/posts/what-is-cuda.svg){: w="960" h="504" }
_왼쪽은 소프트웨어 CUDA, 오른쪽 위는 이름만 같은 하드웨어, 오른쪽 아래는 헷갈리는 숫자 세 개_

## 1. 한 줄로: NVIDIA GPU 에 계산을 시키는 도구 한 벌

**CUDA 는 NVIDIA GPU 에 "그림 말고 일반 계산"을 시키기 위한 도구 묶음**이다. 2007년에 나왔다.

그전에는 어땠나. GPU 는 게임 화면 그리는 칩이었고, 말할 줄 아는 언어가 "삼각형 그려", "색 칠해" 같은 그래픽 명령뿐이었다. 그래서 GPU 로 행렬 곱셈을 하고 싶은 연구자들은 숫자를 **텍스처(그림)인 척** 넣고, 계산을 **픽셀 색칠인 척** 시켰다. 행렬 곱을 하는데 화면 해상도를 걱정해야 하는, 꽤 서러운 시절이었다.

이 꼼수를 조금 덜 서럽게 만든 연구가 스탠퍼드의 **BrookGPU** 였고, 그걸 만든 이언 벅이 NVIDIA 로 가서 만든 게 CUDA 다. 이후 C 언어에 몇 가지 문법만 더하면 GPU 에 계산을 직접 시킬 수 있게 됐다.

## 2. "도구 한 벌"의 구성

CUDA 는 프로그램 하나가 아니라 이런 것들의 묶음이다.

| 부품 | 하는 일 | 예 |
|---|---|---|
| **언어 확장** | C/C++ 에 GPU 용 문법을 몇 개 더한다 | `__global__`(GPU 에서 도는 함수 표시), `<<<블록, 스레드>>>` |
| **컴파일러** | 그 코드를 GPU 기계어로 바꾼다 | `nvcc` |
| **런타임 라이브러리** | GPU 메모리 잡기, 복사, 함수 실행 | `cudaMalloc`, `cudaMemcpy` (libcudart) |
| **드라이버 API** | GPU 와 직접 대화하는 가장 아래 층 | `cuInit`, `cuDeviceGetAttribute` (libcuda) |
| **수학 라이브러리** | 자주 쓰는 계산을 NVIDIA 가 미리 아주 잘 짜 둔 것 | cuBLAS(행렬 곱), cuDNN(신경망), NCCL(GPU 끼리 통신) |
| **도구** | 들여다보고 재기 | Nsight Systems · Nsight Compute(프로파일러), `cuda-gdb` |

이 중 내 PC 에 뭐가 깔려 있는지는 경우마다 다르다. 이게 헷갈림의 시작이다.

- **NVIDIA 드라이버**만 깔면 → 맨 아래 **드라이버 API(libcuda)** 가 딸려 온다. 이미 만들어진 CUDA 프로그램은 이것만 있으면 돈다
- **CUDA 툴킷**까지 깔면 → 컴파일러 `nvcc`, 런타임, 라이브러리, 도구가 온다. CUDA 코드를 **직접 짜서 빌드**하려면 이게 필요하다
- **PyTorch** 를 `pip` 로 깔면 → 필요한 CUDA 라이브러리(cuBLAS · cuDNN 등)를 **자기가 챙겨 온다**. 그래서 툴킷 없이도 GPU 로 학습이 된다

[GPU 기초 1편]({% post_url 2026-12-09-gpu-basics-anatomy %})의 `gpuinfo.py` 가 "툴킷 없이 드라이버만 있으면 된다"고 했던 이유, [2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})부터는 컴파일러 때문에 툴킷(또는 툴킷이 든 Docker 이미지)이 필요했던 이유가 이거다.

## 3. 층으로 보면: 대부분은 CUDA 를 "쓰지만 짜지는 않는다"

```text
PyTorch · vLLM · TensorRT 같은 AI 프로그램     ← 대부분의 사람은 여기까지만 본다
        ↓
cuBLAS · cuDNN · NCCL 같은 CUDA 라이브러리      ← 행렬 곱 · 합성곱 같은 무거운 계산
        ↓
CUDA 런타임 (libcudart)                         ← GPU 기초 2편의 cudaMalloc · <<<>>>
        ↓
CUDA 드라이버 (libcuda)                          ← GPU 기초 1편의 gpuinfo.py
        ↓
GPU
```

PyTorch 에서 이런 줄을 본 적이 있을 거다.

```python
model = model.to("cuda")
```

이 한 줄 아래에서 위 그림의 층이 전부 움직인다. 모델 가중치를 GPU 메모리로 복사하고(런타임 → 드라이버), 계산할 때마다 cuBLAS · cuDNN 의 함수를 부르고, 그 함수들이 GPU 에서 수천 개 스레드로 돈다. 쓰는 사람은 CUDA 코드를 한 줄도 안 짰지만 **CUDA 를 쓰고 있는 건 맞다.**

AI 하는 사람 대부분이 이 위치다. CUDA 코드를 직접 짜는 사람은 라이브러리 · 엔진을 만드는 쪽이나, 남이 안 만들어 준 특이한 계산을 빠르게 해야 하는 쪽이다. 요즘은 그 중간으로, 파이썬 비슷한 문법으로 GPU 커널을 짜게 해 주는 OpenAI 의 [Triton](https://triton-lang.org/) 같은 도구도 많이 쓴다.

## 4. 이름만 같은 것: "CUDA 코어"

**CUDA 코어는 소프트웨어가 아니라 하드웨어 이야기**다. GPU 칩 안의 SM(작업장)에 들어 있는 FP32 계산 칸이다([GPU 기초 1편]({% post_url 2026-12-09-gpu-basics-anatomy %})).

| 말 | 소프트웨어? 하드웨어? | 뜻 |
|---|---|---|
| CUDA 툴킷 · 런타임 · 드라이버 | 소프트웨어 | 위 2 · 3장의 그것 |
| **CUDA 코어** | **하드웨어** | SM 안의 FP32 계산 칸. "이 칩에 계산 칸이 몇 개" |
| 텐서 코어 | 하드웨어 | 행렬 곱 전용 회로 |

"CUDA 코어"는 NVIDIA 가 "우리 CUDA 로 쓰는 계산 칸"이라는 뜻으로 붙인 이름이라, 사실상 마케팅 용어다. 그러니 **툴킷을 새 버전으로 올려도 CUDA 코어 수는 안 바뀐다.** 바뀌려면 카드를 새로 사야 한다. 요즘 카드 값을 생각하면 툴킷 업데이트 쪽이 훨씬 싸다.

## 5. 숫자 세 개: CUDA 버전이 왜 여기저기 다르게 나오나

이게 실전에서 제일 많이 헷갈린다. "CUDA 버전"처럼 보이는 숫자가 세 종류다.

| 숫자 | 어디서 보나 | 뜻 |
|---|---|---|
| ① 드라이버가 지원하는 CUDA 버전 | `nvidia-smi` 맨 윗줄 | 이 드라이버로 **최대 몇 버전까지의** CUDA 프로그램을 돌릴 수 있나 |
| ② 툴킷 버전 | `nvcc --version` | 내가 깐 컴파일러 · 라이브러리의 버전 |
| ③ 연산 능력(Compute Capability) | `nvidia-smi --query-gpu=compute_cap --format=csv` | **GPU 칩의 세대 번호**. CUDA 버전과 전혀 다른 숫자 |

직접 보자. A30 이 달린 리눅스 서버의 `nvidia-smi` 맨 윗줄이다.

```text
| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |
```

내 PC(Windows 의 WSL2)의 RTX 5080 은 이렇게 나온다. 표시 방식이 조금 다르지만, `CUDA UMD Version` 이 같은 뜻이다.

```text
| NVIDIA-SMI 610.57.01              KMD Version: 610.88        CUDA UMD Version: 13.3     |
```

연산 능력은 이렇다.

```bash
nvidia-smi --query-gpu=name,compute_cap --format=csv
```

```text
name, compute_cap
NVIDIA A30, 8.0
```

```text
name, compute_cap
NVIDIA GeForce RTX 5080, 12.0
```

**규칙은 딱 두 개만 기억하면 된다.**

1. **② 툴킷 버전 ≤ ① 드라이버의 CUDA 버전**이면 안전하다. 반대로 툴킷이 더 높으면, 앞자리(메이저)가 다를 때(예: 드라이버 13.x 에 14.x 툴킷)는 "드라이버가 너무 오래됐다"는 오류가 난다. 앞자리가 같으면(13.2 드라이버에 13.3 툴킷) 대부분 돌지만, 새 기능을 쓰는 부분은 안 될 수 있다([호환성 문서](https://docs.nvidia.com/deploy/cuda-compatibility/index.html)). 새 드라이버 + 옛 툴킷은 괜찮다. 그래서 "드라이버는 최신, 툴킷은 필요한 버전"이 보통이다. 참고로 `nvidia-smi` 의 CUDA 버전은 **"깔려 있는 툴킷 버전"이 아니다.** 툴킷이 아예 없어도 저 숫자는 나온다
2. **③ 연산 능력은 "이 칩이 어떤 기능을 갖고 있나"다.** 새 툴킷은 옛 칩 지원을 하나씩 끊는다. 그래서 아주 오래된 GPU 는 최신 툴킷으로 빌드가 안 된다. GPU 기초 2편에서 `-gencode arch=compute_80,code=sm_80` 처럼 적은 숫자가 이것이다

PyTorch 를 깔 때 "CUDA 12.x 용", "CUDA 13.x 용"을 고르라고 하는데, 이건 ②에 해당한다. 내 드라이버(①)보다 높지 않은 걸 고르면 된다.

## 6. CUDA 프로그램이 도는 순서

직접 짤 일이 없더라도 흐름은 알아 두면 좋다. 거의 모든 CUDA 프로그램이 이 다섯 단계다.

1. CPU 메모리에 데이터를 준비한다
2. GPU 메모리를 잡는다 (`cudaMalloc`)
3. CPU → GPU 로 데이터를 **복사**한다 (`cudaMemcpy`)
4. GPU 에서 함수(커널)를 돌린다. 스레드 수백만 개가 같은 함수를 동시에 실행한다 (`함수<<<블록, 스레드>>>(…)`)
5. 결과를 GPU → CPU 로 다시 **복사**한다

GPU 는 CPU 메모리를 바로 못 읽어서 3 · 5번 같은 복사가 꼭 끼어든다. 이 복사가 의외로 비싸다. "GPU 로 돌렸더니 오히려 느려졌다"의 단골 원인이 이 복사다. 실제 코드는 [GPU 기초 2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})의 배열 덧셈 예제에 그대로 있다.

## 7. 그럼 왜 다들 NVIDIA 인가

GPU 를 만드는 회사가 NVIDIA 만 있는 건 아니다.

| | GPU 에 계산을 시키는 도구 |
|---|---|
| NVIDIA | CUDA |
| AMD | ROCm (그 안의 HIP 는 CUDA 와 문법이 거의 같다) |
| 여러 회사 공통 표준 | OpenCL, 요즘은 SYCL · Vulkan Compute 등 |
| NPU 회사들 | 회사마다 자기 SDK |

그런데 CUDA 는 2007년부터 거의 20년 동안 라이브러리, 문서, 예제, 질문 답변, 그리고 **쓸 줄 아는 사람**이 쌓였다. PyTorch 같은 도구도 CUDA 를 가장 먼저, 가장 잘 지원한다. 새 모델이 나오면 CUDA 에서 먼저 돌고, 다른 칩은 "곧 지원 예정"이 붙는다.

그래서 업계에서는 NVIDIA 의 진짜 경쟁력이 칩 성능보다 **"CUDA 로 짠 코드가 그대로 돈다"** 는 데 있다고들 한다. 칩은 몇 년이면 따라잡을 수 있어도, 20년치 소프트웨어 생태계는 따라잡기 어렵다. 2012년 AlexNet 이 게임용 GPU 두 장으로 학습할 수 있었던 것도 그 5년 전에 CUDA 가 나와 있었기 때문이다([생성형 AI 역사 글]({% post_url chat/2026-12-09-generative-ai-history %})). [AI 인프라 기초 1편]({% post_url 2026-12-07-ai-infra-basics-accelerators %})의 "소프트웨어가 장치를 고르게 한다"가 같은 이야기다.

그리고 이 생태계 덕에 GPU 값은 오늘도 안 내린다. [H200 한 장이 차 한 대 값]({% post_url chat/2026-12-07-h200-arrived %})인 데에는 칩 값만이 아니라 CUDA 값도 들어 있다고 보면 된다.

## 8. 정리

| 질문 | 답 |
|---|---|
| CUDA 는? | NVIDIA GPU 에 일반 계산을 시키는 도구 한 벌(문법 + 컴파일러 + 런타임 + 드라이버 + 라이브러리) |
| 드라이버만 깔면? | 드라이버 API(libcuda)가 온다. 만들어진 CUDA 프로그램은 돈다 |
| 툴킷은 언제 필요하나? | CUDA 코드를 직접 빌드할 때(`nvcc`) |
| PyTorch 는? | 필요한 CUDA 라이브러리를 스스로 챙겨 온다. 드라이버만 맞으면 된다 |
| CUDA 코어는? | 하드웨어 계산 칸. 소프트웨어 CUDA 와 이름만 같다 |
| 버전 숫자 셋 | ① `nvidia-smi` = 드라이버가 지원하는 최대 버전 ② `nvcc` = 툴킷 버전 ③ compute_cap = 칩 세대. **② ≤ ①** |
| 왜 다들 NVIDIA? | 20년 쌓인 CUDA 생태계. 코드가 그대로 돈다 |

## 참고

- [NVIDIA — CUDA Toolkit](https://developer.nvidia.com/cuda-toolkit)
- [NVIDIA — CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html)
- [NVIDIA — CUDA 호환성(드라이버와 툴킷 버전)](https://docs.nvidia.com/deploy/cuda-compatibility/index.html)
- [NVIDIA — GPU 별 Compute Capability 표](https://developer.nvidia.com/cuda-gpus)
- [PyTorch — 설치(CUDA 버전 고르기)](https://pytorch.org/get-started/locally/)
- [Buck 외 (2004) — Brook for GPUs](https://graphics.stanford.edu/papers/brookgpu/)
- [AMD — ROCm 문서](https://rocm.docs.amd.com/)
- [OpenAI — Triton](https://triton-lang.org/)
