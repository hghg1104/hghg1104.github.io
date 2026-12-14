---
title: "GPU 기초 3 — GPU 메모리: 레지스터 · 공유 메모리 · 전역 메모리, 호스트와 오가는 복사"
date: 2026-12-10 14:20:00 +0900
categories: [개발 도구 · 환경, GPU]
tags: [gpu, cuda, memory, pcie, pinned-memory, coalescing, shared-memory, bank-conflict, l2-cache, a30, rtx-5080]
toc: true
series: GPU 기초
series_order: 3
image:
  path: /assets/img/posts/gpu-basics-memory.svg
  alt: 데이터가 SM 까지 오는 길. 바깥부터 CPU 메모리에서 PCIe 로 GPU 에 들어오고(실측 25 / 50 GB/s), VRAM(약 0.8 TB/s), L2 캐시(약 7.7 / 19 TB/s), SM 안의 공유 메모리 · L1, 가장 안쪽의 레지스터 순으로 작고 빨라진다
---

[2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})에서 배열 1,600만 칸 더하기는 **메모리 대역폭이 시간을 정한다**는 걸 봤다. 계산이 5.5배 빠른 5080 도 A30 과 거의 같은 시간이 나왔다. 그렇다면 GPU 프로그램을 빠르게 하는 일의 절반은 **메모리를 잘 쓰는 것**이다.

이번 편에서는 데이터가 CPU 메모리에서 출발해 SM 안의 레지스터까지 오는 길을 따라가며, 단계마다 **직접 속도를 잰다.**

- CPU ↔ GPU 복사는 얼마나 느린가, 왜 "고정 메모리"를 쓰면 두 배가 되나
- 같은 양을 읽어도 **읽는 모양**에 따라 속도가 8배 차이 나는 이유(합쳐 읽기)
- 공유 메모리로 행렬 전치를 6배 빠르게 만들기, 그리고 한 칸 띄우기의 마법(뱅크 충돌)
- 데이터가 **L2 캐시**에 들어가면 얼마나 빨라지나

![데이터가 SM 까지 오는 길과 실측 속도](/assets/img/posts/gpu-basics-memory.svg){: w="960" h="520" }
_안쪽으로 갈수록 작고 빠르다_

## 0. 준비

[2편]({% post_url 2026-12-09-gpu-basics-cuda-model %}) 0장처럼 Docker 로 `nvcc` 를 쓴다. 명령이 길어서 **셸 함수**로 줄여 둔다. 터미널을 새로 열면 다시 쳐야 한다.

```bash
mkdir -p ~/cuda-lab && cd ~/cuda-lab
cuda() { docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 "$@"; }
cuda nvcc --version | tail -2
```

```text
Cuda compilation tools, release 13.2, V13.2.51
Build cuda_13.2.r13.2/compiler.37434383_0
```

이제 `cuda 명령` 은 "CUDA 컨테이너 안에서, 지금 폴더(`~/cuda-lab`)를 열어 놓고 명령을 친다"는 뜻이다. 컨테이너가 뜰 때마다 `== CUDA ==` 로 시작하는 안내문이 몇 줄 찍히는데, 이 글의 출력에서는 뺐다.

> 모든 측정은 **한 번 미리 돌리고 여러 번 잰 평균**이다. GPU 는 쉬고 있으면 클럭을 낮춰 두기 때문에, 첫 프로그램의 첫 숫자는 낮게 나올 수 있다(필자도 A30 에서 첫 실행만 10~20% 낮았다). 같은 명령을 **두 번 돌려 두 번째 값을 보자.** 왜 그런지는 10편에서 다룬다.
{: .prompt-info }

장비는 2편과 같다. A30(서버, HBM2 933GB/s, PCIe 4세대)과 RTX 5080(내 PC의 WSL2, GDDR7 960GB/s, PCIe 5세대). 실행 파일은 A30 서버에서 두 GPU 용으로 한 번에 만들고, 5080 에서는 같은 파일을 복사해서 돌렸다.

## 1. 가장 바깥: CPU ↔ GPU 복사

[2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})의 `vecadd` 는 `cudaMemcpy` 로 배열을 GPU 에 넘겼다. 이 복사가 지나는 길이 **PCIe** 다. 메인보드의 그래픽카드 슬롯이 이것이다.

### 보통 메모리 vs 고정 메모리

CPU 쪽 메모리를 잡는 방법이 둘 있다.

| | 잡는 법 | 특징 |
|---|---|---|
| **보통(pageable)** 메모리 | `malloc` | 운영체제가 필요하면 디스크로 내보내거나(스왑) 물리 위치를 옮길 수 있다 |
| **고정(pinned)** 메모리 | `cudaMallocHost` | 물리 위치가 **고정**된다. 그래서 GPU 가 CPU 를 거치지 않고 직접 가져갈 수 있다(DMA) |

GPU 의 복사 장치는 "물리 주소 X 부터 Y 바이트"를 직접 읽는다. 그런데 보통 메모리는 복사하는 도중에 위치가 바뀔 수 있다. 그래서 드라이버는 보통 메모리를 받으면 **먼저 자기 고정 버퍼로 한 번 옮기고, 거기서 GPU 로** 보낸다. 복사가 두 번이다.

256MiB 를 오가며 재 보자.

```bash
cat > copy.cu <<'EOF'
#include <cstdio>
#include <cstdlib>
#include <cstring>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

// 같은 크기를 미리 1번 + 10번 복사하고 평균 속도(GB/s)를 낸다
float measure(void *dst, const void *src, size_t bytes, cudaMemcpyKind kind)
{
    CHECK(cudaMemcpy(dst, src, bytes, kind));
    cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
    cudaEventRecord(t0);
    for (int r = 0; r < 10; r++) CHECK(cudaMemcpy(dst, src, bytes, kind));
    cudaEventRecord(t1); cudaEventSynchronize(t1);
    float ms; cudaEventElapsedTime(&ms, t0, t1); ms /= 10;
    return bytes / ms / 1e6;   // 바이트/ms -> GB/s
}

int main()
{
    size_t bytes = 256u << 20;                        // 256MiB
    float *dev; CHECK(cudaMalloc(&dev, bytes));

    float *pageable = (float *)malloc(bytes);          // 보통 malloc: 운영체제가 언제든 옮길 수 있는 메모리
    memset(pageable, 1, bytes);
    float *pinned; CHECK(cudaMallocHost(&pinned, bytes));  // 고정(pinned) 메모리: 물리 주소가 안 바뀐다
    memset(pinned, 1, bytes);

    printf("크기 %zu MiB\n", bytes >> 20);
    printf("보통 메모리  CPU->GPU %6.1f GB/s   GPU->CPU %6.1f GB/s\n",
           measure(dev, pageable, bytes, cudaMemcpyHostToDevice), measure(pageable, dev, bytes, cudaMemcpyDeviceToHost));
    printf("고정 메모리  CPU->GPU %6.1f GB/s   GPU->CPU %6.1f GB/s\n",
           measure(dev, pinned, bytes, cudaMemcpyHostToDevice), measure(pinned, dev, bytes, cudaMemcpyDeviceToHost));

    float *dev2; CHECK(cudaMalloc(&dev2, bytes));
    float g = measure(dev2, dev, bytes, cudaMemcpyDeviceToDevice);
    printf("GPU 안에서  GPU->GPU %6.1f GB/s (읽기+쓰기 합치면 %.1f GB/s)\n", g, 2 * g);

    cudaFree(dev); cudaFree(dev2); cudaFreeHost(pinned); free(pageable);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o copy copy.cu
cuda ./copy
```

> 내 GPU 가 하나뿐이면 `-gencode` 를 그 GPU 것 하나만 남겨도 된다(연산 능력은 [1편]({% post_url 2026-12-09-gpu-basics-anatomy %})의 `nvidia-smi --query-gpu=compute_cap` 으로 본다). 이 글의 다른 프로그램도 컴파일 명령은 이름만 바꿔 똑같이 친다.
{: .prompt-tip }

A30:

```text
크기 256 MiB
보통 메모리  CPU->GPU   13.1 GB/s   GPU->CPU   13.1 GB/s
고정 메모리  CPU->GPU   25.4 GB/s   GPU->CPU   18.2 GB/s
GPU 안에서  GPU->GPU  416.4 GB/s (읽기+쓰기 합치면 832.7 GB/s)
```

RTX 5080:

```text
크기 256 MiB
보통 메모리  CPU->GPU    9.0 GB/s   GPU->CPU    8.6 GB/s
고정 메모리  CPU->GPU   50.3 GB/s   GPU->CPU   37.1 GB/s
GPU 안에서  GPU->GPU  399.0 GB/s (읽기+쓰기 합치면 798.0 GB/s)
```

읽을 것:

- **고정 메모리가 2~5배 빠르다.** A30 은 13 → 25GB/s, 5080 은 9 → 50GB/s. 5080 쪽 보통 메모리가 유난히 느린 건 WSL2 위라서 한 겹 더 거치기 때문으로 보인다(같은 PC 의 리눅스에서는 재 보지 않았다)
- **PCIe 세대가 그대로 보인다.** 내 슬롯은 `nvidia-smi --query-gpu=pcie.link.gen.max,pcie.link.width.max --format=csv` 로 본다. A30 은 4세대 x16(이론 약 32GB/s), 5080 은 5세대 x16(이론 약 64GB/s)이다. 고정 메모리 CPU→GPU 가 각각 그 80% 쯤 나왔다
- **GPU 안의 복사와 비교하면 PCIe 는 16~30배 느리다.** GPU 안에서는 832GB/s(읽기+쓰기), PCIe 는 25~50GB/s

2편의 `vecadd` 에 대 보면 더 실감 난다. 배열 두 개(128MiB)를 GPU 로 보내는 데 고정 메모리라도 A30 에서 약 5ms 가 든다. 정작 덧셈 커널은 **0.25ms** 였다. **복사가 계산보다 20배 오래 걸린다.** 그래서 GPU 프로그램의 첫 번째 원칙은 이것이다.

> **데이터는 GPU 에 한 번 올려 두고 거기서 최대한 많이 일한다.** 커널 하나 돌리고 결과를 CPU 로 가져왔다가 다시 올리는 식으로 짜면 PCIe 가 전부 잡아먹는다. 추론 서버가 모델 가중치를 처음에 한 번만 GPU 에 올려 두고 쓰는 것도 같은 이유다([AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})의 콜드 스타트).
{: .prompt-tip }

고정 메모리는 운영체제가 손댈 수 없는 메모리라 너무 많이 잡으면 시스템 전체가 메모리 부족에 빠진다. 자주 오가는 버퍼만 고정으로 잡는다. 복사와 계산을 **겹쳐서** PCIe 시간을 숨기는 방법은 [5편(스트림)]({% post_url 2026-12-14-gpu-basics-streams %})에서 본다.

## 2. VRAM: 이웃한 스레드가 이웃한 칸을

GPU 에 올라온 데이터는 **VRAM**(전역 메모리, `cudaMalloc` 이 잡는 곳)에 있다. 여기서 중요한 규칙이 하나 있다.

**워프의 32스레드가 메모리를 읽을 때, 하드웨어는 32개의 요청을 모아서 "덩어리" 단위로 가져온다.** 이 덩어리를 **섹터**라고 하고 크기는 32바이트다(float 8개). 32스레드가 이웃한 float 32개(128바이트)를 읽으면 섹터 4개로 끝난다. 이걸 **합쳐 읽기(coalescing)** 라고 한다. 스레드마다 멀리 떨어진 곳을 읽으면 섹터를 32개 가져와야 하고, 가져온 것의 대부분은 버린다.

정말 그런지 본다. 스레드 `i` 가 `in[i × 간격]` 을 읽게 하고, 간격만 1 · 2 · 4 · 8 · 16 으로 바꾼다. **읽는 칸 수는 언제나 같다.** 다른 건 읽는 모양뿐이다.

```bash
cat > stride.cu <<'EOF'
#include <cstdio>
#include <cstdlib>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

// 스레드 i 가 in[i * stride] 하나를 읽어 out[i] 에 쓴다. 읽는 칸 수는 간격과 상관없이 n 개로 같다
__global__ void gather(const float *in, float *out, size_t n, int stride)
{
    size_t i = blockIdx.x * (size_t)blockDim.x + threadIdx.x;
    if (i < n) out[i] = in[i * stride];
}

int main()
{
    size_t n = 1 << 24;                        // 16,777,216 칸을 읽고 쓴다(64MiB씩, L2 보다 크게)
    int maxStride = 16;
    float *in, *out;
    CHECK(cudaMalloc(&in, n * maxStride * 4));  // 간격 16 까지 겹치지 않게 1GiB 를 잡는다
    CHECK(cudaMalloc(&out, n * 4));
    CHECK(cudaMemset(in, 0, n * maxStride * 4));
    for (int s = 1; s <= maxStride; s *= 2) {
        gather<<<n / 256, 256>>>(in, out, n, s);
        CHECK(cudaGetLastError()); CHECK(cudaDeviceSynchronize());
        cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
        cudaEventRecord(t0);
        for (int r = 0; r < 20; r++) gather<<<n / 256, 256>>>(in, out, n, s);
        cudaEventRecord(t1); cudaEventSynchronize(t1);
        float ms; cudaEventElapsedTime(&ms, t0, t1); ms /= 20;
        // 쓸모 있는 양: 읽은 칸 + 쓴 칸 = n * 4바이트 * 2
        printf("간격 %2d칸: %.3f ms, 쓸모 있는 속도 %6.1f GB/s\n", s, ms, n * 4.0 * 2 / ms / 1e6);
    }
    cudaFree(in); cudaFree(out);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o stride stride.cu
cuda ./stride
```

> 배열 크기를 64MiB 로 잡은 데는 이유가 있다. 처음에 32MiB 로 했더니 5080 에서 간격 1칸이 **1,524GB/s** 가 나왔다. 최대 대역폭(960GB/s)보다 높다. 읽고 쓰는 데이터가 5080 의 큰 L2 캐시(64MiB)에 통째로 들어가서 VRAM 까지 안 간 것이다(4장). **메모리 속도를 잴 때는 데이터를 L2 보다 크게** 잡아야 한다.
{: .prompt-warning }

| 간격 | A30 (GB/s) | 5080 (GB/s) | 한 섹터(32바이트)에 쓸모 있는 float |
|---|---|---|---|
| 1칸 | 786.0 | 818.0 | 8개 중 8개 |
| 2칸 | 534.8 | 563.9 | 8개 중 4개 |
| 4칸 | 329.9 | 308.1 | 8개 중 2개 |
| 8칸 | 187.3 | 183.7 | 8개 중 1개 |
| 16칸 | 98.8 | 187.2 | 8개 중 1개(섹터 하나 건너) |

(두 번째 실행 값이다. 출력 줄을 표로 옮겼다.)

- 간격이 두 배가 될 때마다 **쓸모 있는 속도가 거의 반**이 된다. 메모리는 늘 같은 속도로 일하는데, 가져온 섹터 중 쓰는 부분이 반씩 줄기 때문이다
- **5080 은 8칸에서 바닥**이다. 8칸(32바이트)이면 섹터 하나에 하나씩만 쓰고, 그보다 더 벌어져도 가져오는 양(섹터 하나)은 같다
- **A30 은 16칸에서 또 반으로** 줄었다. 메모리에서 한 번에 가져오는 단위가 섹터보다 큰 것으로 보이지만(HBM2 메모리의 특성으로 추정), 이 글에서는 더 확인하지 않았다
- 결국 같은 일을 해도 **읽는 모양 하나로 4~8배** 차이가 난다

배열을 "구조체의 배열"로 짜면(`struct {float x, y, z, w;} p[N]` 에서 스레드마다 `p[i].x` 만 읽기) 바로 간격 4칸이 된다. GPU 코드에서 **배열의 구조체**(`float x[N], y[N], ...`)를 쓰는 이유다.

## 3. 공유 메모리: 블록이 같이 쓰는 작업대

2편에서 "같은 블록의 스레드는 같은 SM 에 있어서 **공유 메모리**를 같이 쓴다"고 했다. 공유 메모리는 SM 안에 있는 작은(A30 은 SM 당 최대 164KiB, 5080 은 100KiB) 메모리로, 프로그래머가 **직접 넣고 꺼낸다**(`__shared__`). 캐시처럼 알아서 채워지지 않는 대신 원하는 모양으로 쓸 수 있다.

가장 유명한 예가 **행렬 전치**다. `out[x][y] = in[y][x]`.

- 가로로 읽으면(합쳐 읽기 ✔) 세로로 써야 하고(합쳐 쓰기 ✘)
- 세로로 쓰려면 세로로 읽어야 한다

2장의 규칙으로는 어느 쪽이든 한쪽이 띄엄띄엄이다. 공유 메모리를 끼우면 둘 다 가로로 할 수 있다.

1. 블록이 32×32 조각을 **가로로 읽어서** 공유 메모리에 담는다
2. 모두 담을 때까지 기다린다(`__syncthreads()`)
3. 공유 메모리 **안에서 뒤집어** 꺼내며, 출력 쪽에서도 **가로로 쓴다**

공유 메모리는 SM 안이라 띄엄띄엄 읽어도 VRAM 처럼 비싸지 않다. 대신 다른 함정이 하나 있다(뒤에서).

```bash
cat > transpose.cu <<'EOF'
#include <cstdio>
#include <cstdlib>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

#define N 8192      // 8192 x 8192 행렬, float 이라 256MiB
#define TILE 32     // 블록 하나가 맡는 32x32 조각
#define ROWS 8      // 블록 = 32 x 8 스레드, 스레드 하나가 4줄씩

// 비교 기준: 전치 없이 그대로 복사(읽기 · 쓰기 둘 다 가로로 이어짐)
__global__ void copy(const float *in, float *out)
{
    int x = blockIdx.x * TILE + threadIdx.x, y = blockIdx.y * TILE + threadIdx.y;
    for (int j = 0; j < TILE; j += ROWS) out[(y + j) * N + x] = in[(y + j) * N + x];
}

// 그냥 전치: 읽기는 가로로 이어지지만, 쓰기는 세로로 N 칸씩 띄엄띄엄
__global__ void naive(const float *in, float *out)
{
    int x = blockIdx.x * TILE + threadIdx.x, y = blockIdx.y * TILE + threadIdx.y;
    for (int j = 0; j < TILE; j += ROWS) out[x * N + (y + j)] = in[(y + j) * N + x];
}

// 공유 메모리로 전치: 가로로 읽어 조각에 담고, 조각 안에서 뒤집어 다시 가로로 쓴다
template <int PAD>
__global__ void tiled(const float *in, float *out)
{
    __shared__ float tile[TILE][TILE + PAD];   // PAD=1 이면 한 줄을 33칸으로(뱅크 충돌 피하기)
    int x = blockIdx.x * TILE + threadIdx.x, y = blockIdx.y * TILE + threadIdx.y;
    for (int j = 0; j < TILE; j += ROWS) tile[threadIdx.y + j][threadIdx.x] = in[(y + j) * N + x];
    __syncthreads();                           // 블록 안 모두가 조각을 다 채울 때까지 기다린다
    x = blockIdx.y * TILE + threadIdx.x; y = blockIdx.x * TILE + threadIdx.y;
    for (int j = 0; j < TILE; j += ROWS) out[(y + j) * N + x] = tile[threadIdx.x][threadIdx.y + j];
}

template <typename K>
void run(const char *name, K kernel, const float *in, float *out, float *host)
{
    dim3 grid(N / TILE, N / TILE), block(TILE, ROWS);
    kernel<<<grid, block>>>(in, out);
    CHECK(cudaGetLastError()); CHECK(cudaDeviceSynchronize());
    cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
    cudaEventRecord(t0);
    for (int r = 0; r < 20; r++) kernel<<<grid, block>>>(in, out);
    cudaEventRecord(t1); cudaEventSynchronize(t1);
    float ms; cudaEventElapsedTime(&ms, t0, t1); ms /= 20;
    CHECK(cudaMemcpy(host, out, (size_t)N * N * 4, cudaMemcpyDeviceToHost));
    bool transposed = (kernel != (K)copy);
    int bad = 0;   // in[y][x] = y*N+x 로 채웠으니 out[y][x] 는 x*N+y 여야 한다(복사는 y*N+x)
    for (int y = 0; y < N; y += 97) for (int x = 0; x < N; x += 89) {
        float want = transposed ? (float)x * N + y : (float)y * N + x;
        if (host[(size_t)y * N + x] != want) bad++;
    }
    printf("%-22s %.3f ms, %6.1f GB/s, 틀린 칸 %d\n", name, ms, 2.0 * N * N * 4 / ms / 1e6, bad);
}

int main()
{
    size_t bytes = (size_t)N * N * 4;
    float *host = (float *)malloc(bytes);
    for (size_t i = 0; i < (size_t)N * N; i++) host[i] = (float)i;
    float *in, *out;
    CHECK(cudaMalloc(&in, bytes)); CHECK(cudaMalloc(&out, bytes));
    CHECK(cudaMemcpy(in, host, bytes, cudaMemcpyHostToDevice));
    run("복사(기준)", copy, in, out, host);
    run("그냥 전치", naive, in, out, host);
    run("공유 메모리 전치", tiled<0>, in, out, host);
    run("공유 메모리 + 한 칸 띄움", tiled<1>, in, out, host);
    cudaFree(in); cudaFree(out); free(host);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o transpose transpose.cu
cuda ./transpose
```

A30:

```text
복사(기준)         0.704 ms,  762.9 GB/s, 틀린 칸 0
그냥 전치          4.520 ms,  118.8 GB/s, 틀린 칸 0
공유 메모리 전치 1.051 ms,  510.8 GB/s, 틀린 칸 0
공유 메모리 + 한 칸 띄움 0.700 ms,  766.5 GB/s, 틀린 칸 0
```

RTX 5080:

```text
복사(기준)         0.690 ms,  778.2 GB/s, 틀린 칸 0
그냥 전치          0.945 ms,  568.3 GB/s, 틀린 칸 0
공유 메모리 전치 0.729 ms,  736.4 GB/s, 틀린 칸 0
공유 메모리 + 한 칸 띄움 0.727 ms,  739.0 GB/s, 틀린 칸 0
```

(한글 폭 때문에 칸이 조금 어긋나 보인다.) **"그냥 복사"가 이 GPU 에서 낼 수 있는 기준 속도**다. 전치도 결국 같은 양을 읽고 쓰니 이만큼 나오면 다 한 것이다.

**A30 에서**

- 그냥 전치는 118GB/s 로, 복사의 **6분의 1** 이다. 쓰기가 띄엄띄엄이라서다(2장)
- 공유 메모리로 바꾸자 511GB/s 로 4배 넘게 빨라졌다
- 그리고 **선언 한 줄**(`tile[32][32]` → `tile[32][33]`)만 바꿨는데 766GB/s, 복사와 같은 속도가 됐다

**5080 에서는** 그냥 전치도 568GB/s 로 덜 느렸다. 64MiB 의 큰 L2 가 흩어진 쓰기를 모아서 VRAM 에 한꺼번에 내보내 주는 것으로 보인다(추정). 그래도 공유 메모리 쪽이 30% 빠르다. 한 칸 띄우기 효과는 5080 에서는 보이지 않았다.

### 한 칸 띄우기: 뱅크 충돌

공유 메모리는 **뱅크 32개**로 나뉘어 있다. 4바이트 칸이 차례로 뱅크 0, 1, 2, … 31, 다시 0 … 에 들어간다. 한 워프의 32스레드가 **서로 다른 뱅크**를 읽으면 한 번에 끝나고, **같은 뱅크의 다른 칸**을 읽으면 줄을 서서 하나씩 읽는다(**뱅크 충돌**).

전치의 마지막 단계에서 워프의 32스레드는 `tile[0][c], tile[1][c], … tile[31][c]` — **같은 열(세로)** 을 읽는다.

| 조각 한 줄 | 세로로 32칸 읽을 때 뱅크 | 결과 |
|---|---|---|
| 32칸 `[32][32]` | 한 줄이 정확히 32칸이라 **세로 칸이 전부 같은 뱅크** | 32번 줄 서기 |
| 33칸 `[32][33]` | 한 줄마다 뱅크가 하나씩 밀려 **32개 뱅크에 골고루** | 한 번에 |

쓰지도 않는 칸 하나(줄마다 4바이트)를 낭비해서 줄 서기를 없앤 것이다. 공유 메모리 크기도 컴파일러에게 물어볼 수 있다.

```bash
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 --resource-usage -c -o /dev/null transpose.cu 2>&1 | grep -E "Compiling|Used"
```

```text
ptxas info    : Compiling entry function '_Z5tiledILi1EEvPKfPf' for 'sm_80'
ptxas info    : Used 20 registers, used 1 barriers, 4224 bytes smem, 368 bytes cmem[0]
ptxas info    : Compiling entry function '_Z5tiledILi0EEvPKfPf' for 'sm_80'
ptxas info    : Used 20 registers, used 1 barriers, 4096 bytes smem, 368 bytes cmem[0]
ptxas info    : Compiling entry function '_Z5naivePKfPf' for 'sm_80'
ptxas info    : Used 16 registers, used 0 barriers, 368 bytes cmem[0]
ptxas info    : Compiling entry function '_Z4copyPKfPf' for 'sm_80'
ptxas info    : Used 16 registers, used 0 barriers, 368 bytes cmem[0]
```

- `smem` 이 블록 하나의 공유 메모리다. 32×32×4 = **4096바이트**, 한 칸 띄우면 32×33×4 = **4224바이트**
- `registers` 는 **스레드 하나가 쓰는 레지스터 수**다. 레지스터는 SM 에 64K 개(256KiB) 있고 그 안에 올라간 스레드들이 나눠 쓴다. 스레드가 레지스터를 많이 쓰면 SM 에 올릴 수 있는 스레드 수가 줄고([1편]({% post_url 2026-12-09-gpu-basics-anatomy %})의 점유율), 모자라면 **느린 local 메모리(사실은 VRAM)로 넘친다**(`spill stores`). 이 출력에는 안 보이지만 `--resource-usage` 에 `0 bytes spill` 줄도 같이 나온다
- 이름이 `_Z5tiledILi1EEvPKfPf` 처럼 깨져 보이는 건 C++ 함수 이름을 컴파일러가 바꾼 것이다(`tiled<1>(const float*, float*)`)

## 4. L2 캐시: GPU 전체가 같이 쓰는 캐시

VRAM 과 SM 사이에는 **L2 캐시**가 있다. GPU 전체가 같이 쓰고, [1편]({% post_url 2026-12-09-gpu-basics-anatomy %})에서 본 것처럼 A30 은 24MiB, 5080 은 64MiB 다. 같은 데이터를 다시 읽을 때 L2 에 남아 있으면 VRAM 까지 안 간다.

배열 크기를 1MiB 부터 1GiB 까지 늘리며 **같은 배열을 계속 다시 읽는** 속도를 잰다. 어느 크기든 합쳐서 4GiB 를 읽게 맞췄다.

```bash
cat > cache.cu <<'EOF'
#include <cstdio>
#include <cstdlib>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

// 크기 n 짜리 배열을 처음부터 끝까지 reps 번 읽어서 더한다. 배열이 작으면 L2 캐시에 들어간다
__global__ void reread(const float4 *in, size_t n, int reps, float *sink)
{
    size_t i = blockIdx.x * (size_t)blockDim.x + threadIdx.x, step = (size_t)gridDim.x * blockDim.x;
    float s = 0;
    for (int r = 0; r < reps; r++)
        for (size_t k = i; k < n; k += step) { float4 v = in[k]; s += v.x + v.y + v.z + v.w; }
    if (s == 12345.0f) *sink = s;   // 컴파일러가 계산을 통째로 지우지 못하게
}

int main()
{
    int sms; cudaDeviceGetAttribute(&sms, cudaDevAttrMultiProcessorCount, 0);
    size_t maxBytes = 1024u << 20;
    float4 *in; float *sink;
    CHECK(cudaMalloc(&in, maxBytes)); CHECK(cudaMalloc(&sink, 4));
    CHECK(cudaMemset(in, 0, maxBytes));
    for (size_t mb = 1; mb <= 1024; mb *= 2) {
        size_t bytes = mb << 20, n = bytes / 16;
        int reps = (int)((4096ull << 20) / bytes);   // 어느 크기든 합쳐서 4GiB 를 읽게
        int blocks = sms * 8;
        reread<<<blocks, 256>>>(in, n, reps, sink);
        CHECK(cudaGetLastError()); CHECK(cudaDeviceSynchronize());
        cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
        cudaEventRecord(t0);
        for (int r = 0; r < 5; r++) reread<<<blocks, 256>>>(in, n, reps, sink);
        cudaEventRecord(t1); cudaEventSynchronize(t1);
        float ms; cudaEventElapsedTime(&ms, t0, t1); ms /= 5;
        printf("배열 %5zu MiB: 읽기 속도 %7.1f GB/s\n", mb, (double)bytes * reps / ms / 1e6);
    }
    cudaFree(in); cudaFree(sink);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o cache cache.cu
cuda ./cache
```

`float4` 는 float 4개(16바이트)를 한 번에 읽는 자료형이다. 스레드 수는 SM 수 × 8 블록으로 고정하고, 스레드마다 배열을 큰 걸음(`step`)으로 훑게 했다(grid-stride 루프).

| 배열 크기 | A30 (GB/s) | 5080 (GB/s) |
|---|---|---|
| 1 MiB | 4,143.8 | 9,317.7 |
| 2 MiB | 5,877.7 | 12,004.7 |
| 4 MiB | 7,299.5 | 19,186.0 |
| 8 MiB | **7,767.2** | 16,432.9 |
| 16 MiB | 3,231.9 | 15,222.3 |
| 32 MiB | 888.2 | 4,829.3 |
| 64 MiB | 742.8 | 3,863.7 |
| 128 MiB | 870.6 | 1,093.5 |
| 256 MiB | 868.9 | 1,040.3 |
| 512 MiB | 775.7 | 898.3 |
| 1024 MiB | 854.2 | 897.7 |

(출력 줄을 표로 옮겼다. 같은 명령을 세 번 돌려 크기마다 몇 % 안에서 같았다. 1MiB 가 낮은 건 데이터가 너무 작아 스레드마다 할 일이 적어서다.)

- **배열이 L2 에 들어가면 VRAM 의 9~20배**다. A30 은 8MiB 에서 7.8TB/s(VRAM 의 약 9배), 5080 은 4MiB 에서 19TB/s(약 20배)
- **어디서 떨어지나.** A30 은 16MiB 부터 줄고 32MiB 에서 VRAM 속도가 됐다. L2 가 24MiB 인데 그보다 일찍 떨어진다. A30 과 같은 계열(A100)의 L2 는 **두 쪽으로 나뉘어** 있고 SM 마다 가까운 쪽이 따로 있다([A100 백서](https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf)). 일찍 떨어지는 건 이 구조 때문으로 보인다(추정). 5080 은 16MiB 까지 15TB/s 를 넘고, 32~64MiB 에서도 4~5TB/s 로 VRAM 보다 빠르다가 128MiB 에서 VRAM 속도가 됐다
- **L2 가 크면 득을 보는 작업이 많다.** 3장의 그냥 전치가 5080 에서 덜 느렸던 것, 2장에서 32MiB 배열이 VRAM 보다 빠르게 나왔던 것이 다 이 L2 덕이다

> 실제 작업에서 L2 를 의식하는 방법: 같은 데이터를 여러 번 쓰는 계산이라면 **한 번에 다루는 조각을 L2 에 들어갈 크기로** 잘라서 처리한다. 큰 행렬 곱셈 라이브러리들이 하는 일이 이것이다(3장의 공유 메모리 조각을 L2 단위로 한 번 더 한 것).
{: .prompt-tip }

## 5. 끝정리

```bash
cd ~/cuda-lab && rm -f copy stride transpose cache
```

소스 파일(`*.cu`)은 4편에서 안 쓰니 지워도 된다. 4편에서도 `cuda` 함수와 `~/cuda-lab` 폴더를 쓴다. 다 끝낼 거면 `cd ~ && rm -rf ~/cuda-lab`, 이미지는 `docker rmi nvidia/cuda:13.2.0-devel-ubuntu24.04`.

## 6. 정리

| 층 | 크기(A30 / 5080) | 잰 속도(A30 / 5080) | 잘 쓰는 법 |
|---|---|---|---|
| PCIe (CPU ↔ GPU) | — | 25 / 50 GB/s (고정 메모리) | 한 번 올리고 오래 쓴다. 자주 오가는 버퍼는 `cudaMallocHost` |
| VRAM | 24GB / 16GB | 약 0.8 TB/s | **이웃한 스레드가 이웃한 칸**을 읽게(합쳐 읽기). 간격이 생기면 4~8배 느려진다 |
| L2 | 24MiB / 64MiB | 7.8 / 19 TB/s | 다시 쓸 데이터를 L2 크기 조각으로 |
| 공유 메모리 | SM당 164 / 100KiB | (VRAM 보다 훨씬 빠름) | 블록이 같이 쓰는 작업대. 띄엄띄엄 접근을 여기서 해결. 뱅크 충돌은 한 칸 띄워 피한다 |
| 레지스터 | SM당 256KiB | 가장 빠름 | 많이 쓰면 올릴 스레드가 줄고, 넘치면 spill |

## 다음 편

2편과 이번 편에서 "이 작업은 메모리가 정한다", "계산이 많은 작업은 5080 이 5배"라는 말이 계속 나왔다. 4편에서는 이걸 **그림 하나**로 판단하는 법, **루프라인**을 본다. 계산량을 조금씩 늘리는 커널을 두 GPU 에서 돌려, 메모리가 정하던 속도가 어디서 계산이 정하는 속도로 바뀌는지 직접 찍어 본다.

## 참고

- [NVIDIA — CUDA C++ Best Practices Guide: 메모리 최적화(고정 메모리 · 합쳐 읽기 · 공유 메모리)](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#memory-optimizations)
- [NVIDIA — CUDA C++ Programming Guide: 공유 메모리](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html)
- [NVIDIA 기술 블로그 — An Efficient Matrix Transpose in CUDA C/C++](https://developer.nvidia.com/blog/efficient-matrix-transpose-cuda-cc/)
- [NVIDIA 기술 블로그 — How to Optimize Data Transfers in CUDA C/C++](https://developer.nvidia.com/blog/how-optimize-data-transfers-cuda-cc/)
- [NVIDIA — A100 Tensor Core GPU 아키텍처 백서(L2 캐시 구조)](https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf)

{% include series.html %}
