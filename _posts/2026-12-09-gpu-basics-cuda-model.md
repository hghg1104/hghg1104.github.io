---
title: "GPU 기초 2 — CUDA 프로그래밍 모델: 커널 · 그리드 · 블록 · 스레드 · 워프"
date: 2026-12-09 14:10:00 +0900
categories: [개발 도구 · 환경, GPU]
tags: [gpu, cuda, nvcc, kernel, grid, block, thread, warp, divergence, simt, a30, rtx-5080]
toc: true
series: GPU 기초
series_order: 2
image:
  path: /assets/img/posts/gpu-basics-cuda-model.svg
  alt: CUDA 실행 구조. 커널 하나를 그리드로 띄우면 그리드는 블록 여러 개로, 블록은 스레드 여러 개로 나뉜다. 블록은 SM 하나에 올라가고, 스레드는 32개씩 워프로 묶여 같은 명령을 실행한다
---

[1편]({% post_url 2026-12-09-gpu-basics-anatomy %})에서 GPU 는 **SM 수십 개**로 되어 있고, 스레드는 **32개씩(워프)** 같은 명령을 실행한다는 걸 봤다. 이번에는 그 위에서 돌아가는 프로그램을 **직접 짜 본다.**

C 를 조금 읽을 줄 알면 따라올 수 있다. 끝까지 하면 이렇게 된다.

- GPU 에서 도는 함수(커널)를 만들고, 스레드 8개로 띄워 본다
- 배열 1,600만 칸을 더하는 프로그램을 스레드 1,600만 개로 돌린다
- 블록 크기를 32 ~ 2048 로 바꿔 가며 시간이 어떻게 변하는지 본다
- 워프 안에서 길이 갈리면(`if`) 정말 2배 느려지는지 잰다
- 같은 프로그램을 **A30 과 RTX 5080** 에서 돌려 결과를 비교한다

## 0. 준비: CUDA 컴파일러(nvcc)

CUDA 코드는 `nvcc` 라는 컴파일러로 만든다. 1편은 드라이버만 있으면 됐지만, 이번에는 컴파일러가 필요하다. 방법은 둘이다.

| 방법 | 필요한 것 | 장점 | 단점 |
|---|---|---|---|
| ① Docker 로 쓰기 | Docker + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) | PC 에 아무것도 안 깔린다. 지우면 끝 | 이미지가 크다(약 10.7GB) |
| ② 직접 깔기 | [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) | 그냥 `nvcc` 를 친다 | 수 GB 를 시스템에 깐다 |

이 글은 **①** 로 진행했다. Docker 가 처음이라면 [컨테이너가 무엇인지]({% post_url 2026-11-27-k8s-basics-containers-and-vms %})부터 보자. WSL2 에서 ②로 하려면 NVIDIA 문서의 [CUDA on WSL 사용자 가이드](https://docs.nvidia.com/cuda/wsl-user-guide/index.html)를 따른다. WSL 용 패키지(`wsl-ubuntu`)를 골라야 하고, **WSL 안에 리눅스용 드라이버를 따로 깔면 안 된다**(Windows 드라이버를 그대로 쓴다).

먼저 실습 폴더를 만들고 이미지가 받아지는지 본다.

```bash
mkdir -p ~/cuda-lab && cd ~/cuda-lab
docker run --rm --gpus all nvidia/cuda:13.2.0-devel-ubuntu24.04 nvcc --version
```

```text
...
Cuda compilation tools, release 13.2, V13.2.51
Build cuda_13.2.r13.2/compiler.37434383_0
```

> **이렇게 나오면 맞다**: 마지막 두 줄에 `release 13.2` 가 보인다. 이미지를 처음 받을 때는 몇 분 걸린다. `could not select device driver "" with capabilities: [[gpu]]` 가 나오면 NVIDIA Container Toolkit 이 안 깔린 것이다.
{: .prompt-info }

> 이미지의 CUDA 버전(13.2)은 **드라이버가 지원하는 CUDA 버전 이하**여야 한다. `nvidia-smi` 맨 윗줄의 `CUDA Version`(또는 `CUDA UMD Version`)을 보고 그보다 높지 않은 태그를 고른다. 이 글의 두 장비는 각각 13.2, 13.3 이었다.
{: .prompt-warning }

## 1. 호스트와 장치, 커널

CUDA 프로그램에는 두 세계가 있다.

| 말 | 뜻 |
|---|---|
| **호스트**(host) | CPU 와 CPU 메모리. 보통의 C 프로그램이 도는 곳 |
| **장치**(device) | GPU 와 GPU 메모리(VRAM) |
| **커널**(kernel) | 장치에서 도는 함수. 앞에 `__global__` 을 붙인다 |

호스트가 커널을 부르면, GPU 에서 **스레드 여러 개가 같은 커널을 동시에** 실행한다. 몇 개를 띄울지는 `<<<블록 수, 블록당 스레드 수>>>` 로 정한다.

### 그리드 · 블록은 어디서 나왔나

[1편]({% post_url 2026-12-09-gpu-basics-anatomy %})에서 본 SM · 워프는 **하드웨어의 말**이다. GPU 칩 안에 실제로 있는 것들이다. 그리드 · 블록은 **프로그래머의 말**이다. CUDA 가 "일을 이렇게 묶어서 맡겨라"고 정한 단위다. 둘은 이렇게 짝이 맞는다.

| 프로그래머가 정하는 것 | 뜻 | 하드웨어에서 맡는 곳 |
|---|---|---|
| **그리드** | 커널 한 번에 띄우는 일 전체 | GPU 전체 |
| **블록** | 일을 나눈 한 덩어리(스레드 최대 1024개) | **SM 하나**. 블록은 통째로 한 SM 에 올라간다 |
| (워프) | 프로그래머는 안 정한다 | 하드웨어가 블록 안 스레드를 32개씩 자른다 |
| **스레드** | 일꾼 한 명 | CUDA 코어의 계산 칸 하나 |

그럼 왜 스레드를 바로 띄우지 않고 블록이라는 덩어리를 한 번 더 두었을까? 이유는 두 가지다.

- **GPU 마다 SM 수가 다르다.** A30 은 56개, 5080 은 84개다. 프로그래머가 "SM 3번에서 돌아라"처럼 짜면 다른 GPU 에서 안 돈다. 대신 일을 **블록 여러 개로 잘라서 던져 두면**, 하드웨어가 빈 SM 에 블록을 차례로 채워 넣는다. SM 이 많은 GPU 는 한꺼번에 더 많이 돌 뿐 코드는 그대로다
- **같이 일할 수 있는 범위를 정한다.** 같은 블록의 스레드는 같은 SM 안에 있으니 SM 의 **공유 메모리**를 같이 쓰고, 서로 기다려 줄(동기화) 수 있다. 다른 블록과는 그게 안 된다. 블록 = "서로 협력할 수 있는 팀"이다

1편의 공장 비유로 말하면, 공장장이 작업자 한 명 한 명에게 일을 주는 게 아니라 **팀(블록) 단위로 작업장(SM)에 배정**하는 것이다. 팀 안에서는 같은 선반(공유 메모리)을 쓰고, 반장이 팀을 다시 32명씩 조(워프)로 나눠 구령을 붙인다.

## 2. 첫 커널: 스레드 8개에게 이름 부르게 하기

```bash
cat > hello.cu <<'EOF'
#include <cstdio>

// __global__ = GPU 에서 도는 함수(커널). CPU 가 부르면 GPU 의 스레드 여러 개가 동시에 이 함수를 실행한다
__global__ void hello()
{
    int id = blockIdx.x * blockDim.x + threadIdx.x;   // 전체에서 내 번호
    printf("블록 %d, 스레드 %d -> 전체 번호 %d\n", blockIdx.x, threadIdx.x, id);
}

int main()
{
    hello<<<2, 4>>>();          // 블록 2개 × 블록마다 스레드 4개 = 8개
    cudaDeviceSynchronize();    // GPU 가 끝날 때까지 기다린다(안 기다리면 출력 전에 프로그램이 끝난다)
    return 0;
}
EOF
```

파일이 `~/cuda-lab` 에 생겼는지 먼저 확인한다.

```bash
ls ~/cuda-lab
```

```text
hello.cu
```

컴파일하고 실행한다. Docker 로 `~/cuda-lab` 폴더를 컨테이너 안 `/w` 에 붙여서 쓴다.

```bash
docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 \
  bash -c "nvcc -o hello hello.cu && ./hello"
```

A30 에서 나온 결과다.

```text
블록 1, 스레드 0 -> 전체 번호 4
블록 1, 스레드 1 -> 전체 번호 5
블록 1, 스레드 2 -> 전체 번호 6
블록 1, 스레드 3 -> 전체 번호 7
블록 0, 스레드 0 -> 전체 번호 0
블록 0, 스레드 1 -> 전체 번호 1
블록 0, 스레드 2 -> 전체 번호 2
블록 0, 스레드 3 -> 전체 번호 3
```

> **이렇게 나오면 맞다**: 8줄이 나오고 전체 번호 0~7 이 한 번씩 있다. **순서는 달라도 맞다.** 5080 에서는 블록 0 이 먼저 나왔다.
{: .prompt-info }

> `cc1plus: fatal error: hello.cu: No such file or directory` 가 나오면 `hello.cu` 가 `~/cuda-lab` 이 아닌 다른 폴더에 만들어진 것이다. `cat > hello.cu` 는 **지금 있는 폴더**에 파일을 만든다. `cd ~/cuda-lab` 한 뒤 다시 만들거나, `mv hello.cu ~/cuda-lab/` 로 옮긴다. 참고로 `-v` 에 적은 폴더가 없으면 Docker 가 **빈 폴더를 새로 만들어** 붙이기 때문에, 폴더 이름을 틀려도 오류 없이 넘어가고 컴파일 단계에서야 실패한다.
{: .prompt-warning }

### 여기서 볼 것

- **블록 1 이 블록 0 보다 먼저 찍혔다.** 블록은 서로 다른 SM 에 흩어져서 동시에 돌고, **어느 블록이 먼저 끝날지는 정해져 있지 않다.** CUDA 는 블록 사이의 순서를 보장하지 않는다. 그래서 커널은 "블록이 어떤 순서로 돌아도 답이 같게" 짜야 한다
- 커널 안에서 쓴 이름 세 개가 핵심이다

| 이름 | 뜻 | 이 예에서 |
|---|---|---|
| `blockIdx.x` | 내가 몇 번째 블록인가 | 0 또는 1 |
| `blockDim.x` | 블록 하나에 스레드가 몇 개인가 | 4 |
| `threadIdx.x` | 블록 안에서 내가 몇 번째인가 | 0~3 |

이 셋으로 **전체에서 내 번호**를 만든다. CUDA 코드에서 가장 많이 보는 한 줄이다.

```c
int i = blockIdx.x * blockDim.x + threadIdx.x;
```

아파트로 치면 "동 번호 × 한 동의 세대 수 + 호수"다. 1동 2호는 `1 × 4 + 2 = 6` 번째 세대가 된다.

## 3. 그리드 · 블록 · 스레드 · 워프

![CUDA 실행 구조: 커널 → 그리드 → 블록 → 스레드. 블록은 SM 하나에 올라가고, 스레드는 32개씩 워프로 묶인다](/assets/img/posts/gpu-basics-cuda-model.svg){: w="960" h="504" }
_프로그래머가 정하는 건 그리드 · 블록 크기. 워프는 하드웨어가 알아서 32개씩 자른다_

| 층 | 누가 정하나 | 하드웨어에서는 | 규칙 |
|---|---|---|---|
| **그리드** | 프로그래머(`<<<블록 수, …>>>`) | GPU 전체 | 커널 한 번 = 그리드 하나 |
| **블록** | 프로그래머(`<<<…, 스레드 수>>>`) | **SM 하나**에 통째로 올라간다 | 블록당 스레드 **최대 1024개**. 같은 블록끼리만 공유 메모리를 같이 쓴다 |
| **워프** | 하드웨어 | SM 의 워프 스케줄러가 다룬다 | 블록 안 스레드를 **0~31, 32~63, …** 순서대로 32개씩 자른다 |
| **스레드** | — | CUDA 코어에서 계산된다 | 자기 레지스터를 따로 가진다 |

블록이 SM 하나에 통째로 올라간다는 게 중요하다. 블록이 SM 수보다 훨씬 많으면(예: 블록 6만 개, SM 56개), 하드웨어가 **빈 SM 에 블록을 차례로 채워 넣는다.** 그래서 같은 프로그램이 SM 56개짜리 A30 에서도, 84개짜리 5080 에서도 그대로 돈다. GPU 가 크면 한꺼번에 더 많이 돌 뿐이다.

## 4. 진짜 일 시키기: 배열 1,600만 칸 더하기

`c[i] = a[i] + b[i]` 를 1,600만 칸에 대해 하는 프로그램이다. 칸 하나에 스레드 하나를 붙인다. GPU 프로그램의 기본 순서 다섯 단계가 다 들어 있다.

```bash
cat > vecadd.cu <<'EOF'
#include <cstdio>
#include <cstdlib>

// CUDA 함수가 실패하면 어디서 왜 실패했는지 찍고 끝낸다
#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

__global__ void add(const float *a, const float *b, float *c, int n)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;   // 이 스레드가 맡을 칸
    if (i < n)                                       // 남는 스레드는 아무것도 안 한다
        c[i] = a[i] + b[i];
}

int main(int argc, char **argv)
{
    int n = 1 << 24;                                  // 16,777,216 칸
    int threads = (argc > 1) ? atoi(argv[1]) : 256;   // 블록 하나의 스레드 수
    int blocks = (n + threads - 1) / threads;         // 올림 나눗셈: 칸을 다 덮을 만큼
    size_t bytes = n * sizeof(float);

    // 1) CPU 쪽(호스트) 메모리 준비
    float *a = (float *)malloc(bytes), *b = (float *)malloc(bytes), *c = (float *)malloc(bytes);
    for (int i = 0; i < n; i++) { a[i] = 1.0f; b[i] = 2.0f; }

    // 2) GPU 쪽(장치) 메모리 잡기
    float *da, *db, *dc;
    CHECK(cudaMalloc(&da, bytes)); CHECK(cudaMalloc(&db, bytes)); CHECK(cudaMalloc(&dc, bytes));

    // 3) CPU -> GPU 복사
    CHECK(cudaMemcpy(da, a, bytes, cudaMemcpyHostToDevice));
    CHECK(cudaMemcpy(db, b, bytes, cudaMemcpyHostToDevice));

    // 4) 커널 실행: 한 번 미리 돌리고(준비 시간 빼기), 20번 돌린 평균을 잰다. 시간 재는 법은 5편에서 자세히
    add<<<blocks, threads>>>(da, db, dc, n);
    CHECK(cudaGetLastError());          // 실행 설정이 잘못됐으면 여기서 잡힌다
    CHECK(cudaDeviceSynchronize());
    cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
    cudaEventRecord(t0);
    for (int r = 0; r < 20; r++) add<<<blocks, threads>>>(da, db, dc, n);
    cudaEventRecord(t1);
    CHECK(cudaEventSynchronize(t1));
    float ms; cudaEventElapsedTime(&ms, t0, t1); ms /= 20;

    // 5) GPU -> CPU 복사 후 확인
    CHECK(cudaMemcpy(c, dc, bytes, cudaMemcpyDeviceToHost));
    int bad = 0;
    for (int i = 0; i < n; i++) if (c[i] != 3.0f) bad++;

    printf("칸 %d개, 블록 %d개 x 스레드 %d개, 커널 %.3f ms, 틀린 칸 %d개\n", n, blocks, threads, ms, bad);

    cudaFree(da); cudaFree(db); cudaFree(dc); free(a); free(b); free(c);
    return 0;
}
EOF
```

### 코드에서 볼 곳

| 줄 | 왜 이렇게 쓰나 |
|---|---|
| `blocks = (n + threads - 1) / threads` | **올림 나눗셈**. 칸 수가 블록 크기로 딱 안 나눠떨어져도 모든 칸을 덮을 만큼 블록을 띄운다 |
| `if (i < n)` | 올림 때문에 생긴 **남는 스레드**가 배열 밖을 건드리지 않게 막는다. 빼먹으면 메모리를 망가뜨린다 |
| `cudaMalloc` · `cudaMemcpy` | GPU 는 CPU 메모리를 바로 못 읽는다. **GPU 메모리를 따로 잡고 복사**해야 한다(3편에서 자세히) |
| `CHECK(cudaGetLastError())` | 커널 호출 `<<< >>>` 은 **실패해도 아무 말이 없다.** 직접 물어봐야 오류가 보인다 |
| 미리 한 번 + 20번 평균 | 첫 실행에는 준비 시간이 섞이고, 한 번만 재면 들쭉날쭉하다. 왜 그런지는 5편 · 10편에서 다룬다 |

### 컴파일: 두 GPU 용 기계어를 한 파일에

GPU 는 세대(연산 능력)마다 기계어가 다르다. `-gencode` 로 **A30(8.0)용과 5080(12.0)용을 한 실행 파일에** 같이 넣는다.

```bash
docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 \
  nvcc -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o vecadd vecadd.cu
```

| 옵션 | 뜻 |
|---|---|
| `arch=compute_80` | 이 연산 능력에 맞춰 중간 코드(PTX)를 만든다 |
| `code=sm_80` | 그 중간 코드로 A30 용 실제 기계어(SASS)를 만든다 |
| `sm_120` | 5080 용 기계어 |

> `-gencode` 없이 그냥 `nvcc -o hello hello.cu` 하면 어떻게 될까? 이 CUDA 13.2 는 기본으로 **연산 능력 7.5 용 기계어 + 중간 코드(PTX)** 를 넣는다(`cuobjdump --list-elf hello` 로 확인했다). 더 새 GPU 에서는 드라이버가 실행할 때 PTX 를 그 GPU 용으로 **다시 컴파일**해서 돌린다. 그래서 돌기는 하지만, 첫 실행이 느려지고 새 세대의 기능을 못 쓴다. 쓸 GPU 가 정해져 있으면 그 번호를 적어 주자.
{: .prompt-tip }

`nvcc` 는 CUDA 런타임을 실행 파일에 **같이 넣어서**(정적 링크) 만든다. 그래서 이렇게 만든 `vecadd` 파일은 **드라이버만 있는 PC 에 복사해도 돈다.** 이 글의 5080 결과는 A30 서버에서 만든 파일을 내 PC(WSL2)로 복사해서 돌린 것이다. 내 PC 에는 CUDA 툴킷을 깔지 않았다.

### 블록 크기를 바꿔 가며 돌리기

```bash
docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 \
  bash -c "for t in 32 64 128 256 1024 2048; do ./vecadd \$t; done"
```

A30:

```text
칸 16777216개, 블록 524288개 x 스레드 32개, 커널 1.210 ms, 틀린 칸 0개
칸 16777216개, 블록 262144개 x 스레드 64개, 커널 0.359 ms, 틀린 칸 0개
칸 16777216개, 블록 131072개 x 스레드 128개, 커널 0.251 ms, 틀린 칸 0개
칸 16777216개, 블록 65536개 x 스레드 256개, 커널 0.250 ms, 틀린 칸 0개
칸 16777216개, 블록 16384개 x 스레드 1024개, 커널 0.253 ms, 틀린 칸 0개
CUDA 오류 vecadd.cu:36: invalid argument
```

RTX 5080:

```text
칸 16777216개, 블록 524288개 x 스레드 32개, 커널 0.259 ms, 틀린 칸 0개
칸 16777216개, 블록 262144개 x 스레드 64개, 커널 0.251 ms, 틀린 칸 0개
칸 16777216개, 블록 131072개 x 스레드 128개, 커널 0.236 ms, 틀린 칸 0개
칸 16777216개, 블록 65536개 x 스레드 256개, 커널 0.236 ms, 틀린 칸 0개
칸 16777216개, 블록 16384개 x 스레드 1024개, 커널 0.244 ms, 틀린 칸 0개
CUDA 오류 vecadd.cu:36: invalid argument
```

> **이렇게 나오면 맞다**: 블록 크기 1024 까지는 `틀린 칸 0개`, 2048 에서는 `CUDA 오류 … invalid argument` 가 나온다. 시간은 GPU 마다 다르고, 같은 GPU 에서도 실행할 때마다 10~20% 쯤 흔들린다. 같은 명령을 두 번 돌려 비슷한지 보자.
{: .prompt-info }

결과에서 읽을 것은 네 가지다.

**① 2048 은 아예 안 된다.** 블록 하나의 스레드는 최대 1024개다([1편]({% post_url 2026-12-09-gpu-basics-anatomy %})의 `블록당 최대 스레드 : 1024`). 넘기면 커널이 **조용히 안 돈다.** `CHECK(cudaGetLastError())` 가 없었다면 오류 없이 엉뚱한 결과를 받았을 것이다.

**② A30 은 블록이 작으면(32) 확 느려진다.** 같은 실험을 다시 돌렸을 때 32 는 0.6ms 로 나왔다. 흔들림은 커도, 128 이상(0.25ms)보다 늘 느렸다. 이유 중 하나는 **SM 하나에 올릴 수 있는 블록 수의 한도**다. A30 은 SM 당 블록 32개까지인데, 블록이 32스레드면 SM 하나에 1,024스레드밖에 못 올린다. SM 이 받을 수 있는 2,048 의 **절반**이다. 1편에서 본 "워프를 많이 올려 둬야 기다림을 숨긴다"가 안 되는 상태다. 5080 은 같은 조건에서도 거의 안 느려졌다. 장비마다 이렇게 다르기 때문에, 보통 **128 이나 256 에서 시작**하고 필요하면 재 보고 바꾼다.

**③ 128 이상에서는 블록 크기가 거의 상관없다.** 이 작업은 칸 하나에 덧셈 한 번이다. 계산은 거의 없고, 대부분의 시간이 **메모리에서 숫자를 읽고 쓰는 데** 든다. 얼마나 빨리 퍼 날랐는지 계산해 보자.

```text
한 번에 옮기는 양 = 1,600만 칸 × 4바이트 × 3개 배열(a 읽기, b 읽기, c 쓰기) ≈ 201MB

A30      201MB ÷ 0.250ms ≈ 805GB/s  → 최대 933GB/s 의 약 86%
RTX 5080 201MB ÷ 0.236ms ≈ 853GB/s  → 최대 960GB/s 의 약 89%
```

둘 다 **메모리 대역폭의 거의 끝까지** 쓰고 있다. 더 빨라질 여지가 없다.

**④ 그래서 두 GPU 가 거의 같은 시간이 나왔다.** [1편]({% post_url 2026-12-09-gpu-basics-anatomy %})에서 5080 이 계산은 5.5배 빠르지만 대역폭은 비슷하다고 했다. 이 작업은 대역폭이 정하니 계산이 빨라 봐야 소용이 없다. 그러면 계산이 많은 작업은 어떨까? 다음 장에서 본다.

## 5. 워프: 32명이 같은 명령을 한다는 것

이번에는 워프를 직접 확인하고, **워프 안에서 길이 갈리면** 무슨 일이 생기는지 잰다.

```bash
cat > warp.cu <<'EOF'
#include <cstdio>

// 1) 스레드 번호가 워프 몇 번, 그 안의 몇 번째(lane)인지
__global__ void whoami()
{
    int warp = threadIdx.x / 32, lane = threadIdx.x % 32;
    if (lane == 0 || lane == 31)
        printf("스레드 %2d -> 워프 %d, lane %2d\n", threadIdx.x, warp, lane);
}

// 2) 갈라지기(divergence): 같은 일을 하는데 갈림길을 어디서 나누나만 다르다
__device__ float work(float x, float k)
{
    for (int i = 0; i < 20000; i++) x = x * k + 0.5f;
    return x;
}

__global__ void split_in_warp(float *out)      // 짝수 스레드 / 홀수 스레드: 한 워프 안에서 갈린다
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (threadIdx.x % 2 == 0) out[i] = work(i, 0.9999f);
    else                      out[i] = work(i, 1.0001f);
}

__global__ void split_by_warp(float *out)      // 짝수 워프 / 홀수 워프: 워프끼리는 안 갈린다
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if ((threadIdx.x / 32) % 2 == 0) out[i] = work(i, 0.9999f);
    else                             out[i] = work(i, 1.0001f);
}

int main()
{
    whoami<<<1, 64>>>();
    cudaDeviceSynchronize();

    int blocks = 1024, threads = 256;
    float *out; cudaMalloc(&out, blocks * threads * sizeof(float));
    cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
    float ms;

    split_in_warp<<<blocks, threads>>>(out);   // 한 번씩 미리 돌려 둔다(첫 실행은 준비 시간이 섞임)
    split_by_warp<<<blocks, threads>>>(out);
    cudaDeviceSynchronize();

    cudaEventRecord(t0); split_in_warp<<<blocks, threads>>>(out); cudaEventRecord(t1);
    cudaEventSynchronize(t1); cudaEventElapsedTime(&ms, t0, t1);
    printf("워프 안에서 갈림 : %.2f ms\n", ms);

    cudaEventRecord(t0); split_by_warp<<<blocks, threads>>>(out); cudaEventRecord(t1);
    cudaEventSynchronize(t1); cudaEventElapsedTime(&ms, t0, t1);
    printf("워프 단위로 갈림 : %.2f ms\n", ms);

    cudaFree(out);
    return 0;
}
EOF
docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 \
  bash -c "nvcc -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o warp warp.cu && ./warp"
```

두 커널은 **하는 일의 양이 똑같다.** 스레드 절반은 `work(…, 0.9999)`, 나머지 절반은 `work(…, 1.0001)` 을 한다. 다른 건 **누구를 어느 쪽으로 보내나**뿐이다.

- `split_in_warp`: 짝수 번 스레드 / 홀수 번 스레드로 나눈다 → **모든 워프 안에서** 16명은 이쪽, 16명은 저쪽
- `split_by_warp`: 짝수 번 워프 / 홀수 번 워프로 나눈다 → 한 워프 32명은 **모두 같은 쪽**

A30:

```text
스레드 32 -> 워프 1, lane  0
스레드 63 -> 워프 1, lane 31
스레드  0 -> 워프 0, lane  0
스레드 31 -> 워프 0, lane 31
워프 안에서 갈림 : 2.12 ms
워프 단위로 갈림 : 1.06 ms
```

RTX 5080:

```text
스레드  0 -> 워프 0, lane  0
스레드 31 -> 워프 0, lane 31
스레드 32 -> 워프 1, lane  0
스레드 63 -> 워프 1, lane 31
워프 안에서 갈림 : 0.40 ms
워프 단위로 갈림 : 0.21 ms
```

> **이렇게 나오면 맞다**: 스레드 0~31 이 워프 0, 32~63 이 워프 1 로 나온다(줄 순서는 달라도 된다). 시간은 "워프 안에서 갈림"이 "워프 단위로 갈림"의 **약 2배**로 나온다.
{: .prompt-info }

### 왜 정확히 2배인가

워프 32명은 **같은 명령만** 실행할 수 있다. 그런데 16명은 `if` 쪽, 16명은 `else` 쪽으로 가야 한다면?

1. 먼저 `if` 쪽 16명만 일하고, 나머지 16명은 **손 놓고 기다린다**
2. 그다음 `else` 쪽 16명이 일하고, 앞의 16명이 기다린다
3. 둘 다 끝나면 다시 32명이 같이 간다

양쪽을 **차례로** 하니 시간이 두 배다. 이걸 **워프 갈라짐**(warp divergence)이라고 한다. `split_by_warp` 는 한 워프가 통째로 한쪽만 가니 기다리는 사람이 없다.

> 갈라짐이 문제가 되는 건 **워프 안에서** 길이 갈릴 때뿐이다. 워프끼리 다른 길을 가는 건 아무 손해가 없다. 그래서 GPU 코드에서는 "갈림 조건을 스레드 번호가 아니라 워프 · 블록 단위로 맞출 수 있나"를 따진다.
{: .prompt-tip }

### 계산이 많은 작업에서는 5080 이 5배 빠르다

같은 커널인데 A30 은 1.06ms, 5080 은 0.21ms. **약 5배 차이**다. 4장의 덧셈에서는 거의 같았는데 왜 여기서는 이렇게 차이가 날까?

이 커널은 메모리를 거의 안 쓴다. 스레드마다 숫자 하나를 들고 **곱하고 더하기를 2만 번** 한 뒤 한 번 쓸 뿐이다. 시간을 정하는 건 **계산 속도**이고, 1편에서 계산한 FP32 성능 차이(10.3 vs 56.3 TFLOPS, 약 5.5배)가 거의 그대로 나왔다.

| 작업 | 시간을 정하는 것 | A30 | RTX 5080 | 차이 |
|---|---|---|---|---|
| 배열 덧셈(4장) | 메모리 대역폭 | 0.250ms | 0.236ms | 거의 같음 |
| 곱하고 더하기 2만 번(5장) | 계산 속도 | 1.06ms | 0.21ms | 약 5배 |

**"어느 GPU 가 빠른가"의 답은 작업마다 다르다.** 작업이 계산 쪽인지 메모리 쪽인지 따지는 법이 [4편]({% post_url 2026-12-10-gpu-basics-roofline %})의 루프라인이다.

## 6. 끝정리

```bash
cd ~ && rm -rf ~/cuda-lab
docker rmi nvidia/cuda:13.2.0-devel-ubuntu24.04   # 다음 편에서 또 쓸 거면 남겨 둔다
```

## 7. 정리

| 질문 | 답 |
|---|---|
| 커널이란? | GPU 에서 도는 함수(`__global__`). 스레드 여러 개가 같은 커널을 동시에 실행한다 |
| 몇 개를 띄우나? | `<<<블록 수, 블록당 스레드 수>>>`. 블록당 최대 1024 |
| 내 번호는? | `blockIdx.x * blockDim.x + threadIdx.x` |
| 블록은 어디서 도나? | SM 하나에 통째로. 블록 사이 순서는 보장되지 않는다 |
| 워프는? | 하드웨어가 블록 안 스레드를 32개씩 자른 것. 같은 명령을 동시에 한다 |
| 워프 안에서 `if` 가 갈리면? | 두 길을 차례로 실행해서 느려진다(이번 실험에서 2배) |
| 커널 오류는? | `<<< >>>` 은 실패해도 말이 없다. `cudaGetLastError()` 로 꼭 확인 |
| 블록 크기는? | 128~256 에서 시작. 너무 작으면 SM 을 못 채운다 |
| 두 GPU 비교 | 메모리 쪽 작업은 비슷, 계산 쪽 작업은 5080 이 약 5배 |

## 다음 편

[3편]({% post_url 2026-12-10-gpu-basics-memory %})은 **GPU 메모리**다. 이번에 `cudaMemcpy` 로 그냥 넘긴 복사가 실제로 얼마나 걸리는지, 레지스터 · 공유 메모리 · 전역 메모리가 각각 어떻게 다른지 직접 재 본다.

## 참고

- [NVIDIA — CUDA C++ Programming Guide: Programming Model(커널 · 스레드 계층)](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#programming-model)
- [NVIDIA — CUDA C++ Programming Guide: SIMT 구조와 워프 갈라짐](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#simt-architecture)
- [NVIDIA — CUDA C++ Best Practices Guide: 블록 크기와 점유율](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#thread-and-block-heuristics)
- [NVIDIA — nvcc 문서: GPU 세대별 컴파일(-gencode)](https://docs.nvidia.com/cuda/cuda-compiler-driver-nvcc/index.html#gpu-compilation)
- [NVIDIA — CUDA on WSL 사용자 가이드](https://docs.nvidia.com/cuda/wsl-user-guide/index.html)
- [NVIDIA — Container Toolkit 설치](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- [Docker Hub — nvidia/cuda 이미지](https://hub.docker.com/r/nvidia/cuda)

{% include series.html %}
