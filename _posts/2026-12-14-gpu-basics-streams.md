---
title: "GPU 기초 5 — 비동기와 스트림: 일을 겹치는 법, GPU 시간을 제대로 재는 법"
date: 2026-12-14 15:20:00 +0900
categories: [개발 도구 · 환경, GPU]
tags: [gpu, cuda, stream, async, cuda-event, copy-engine, pinned-memory, overlap, launch-overhead, a30, rtx-5080]
toc: true
series: GPU 기초
series_order: 5
image:
  path: /assets/img/posts/gpu-basics-streams.svg
  alt: 스트림 4개로 복사와 계산을 겹친 실측 시간표 세 줄. RTX 5080 은 복사 엔진이 1개라 스트림별로 넣으면 하나도 안 겹쳐 18.4ms, 단계별로 넣으면 계산이 복사 뒤에 숨어 12.8ms. A30 은 복사 엔진이 방향마다 따로라 넣는 순서와 상관없이 세 일이 겹쳐 24.2ms(스트림 1개면 36ms)
---

지금까지는 커널 하나를 띄우고, 끝날 때까지 기다리고, 시간을 쟀다. 그런데 사실 **CPU 와 GPU 는 따로 움직인다.** 커널을 띄우는 줄은 GPU 에 "이거 해 줘"라고 **주문만 넣고** 바로 돌아온다. GPU 가 일하는 동안 CPU 는 다음 줄로 넘어간다.

이걸 모르면 두 가지에서 틀린다.

- **시간을 잘못 잰다.** 커널이 5ms 걸리는데 CPU 시계로 0.003ms 가 나온다
- **GPU 를 놀린다.** [3편]({% post_url 2026-12-10-gpu-basics-memory %})에서 PCIe 복사가 계산보다 훨씬 느렸다. 복사하는 동안 계산 장치는 쉬고, 계산하는 동안 복사 장치는 쉰다

이번 편에서는 주문이 어떻게 줄을 서는지(**스트림**) 보고, 그걸 이용해 복사와 계산을 **겹쳐서** 시간을 줄여 본다. 맨 위 그림이 이 글의 결론이다. 같은 일을 같은 스트림 4개로 했는데, **주문을 넣는 순서**만 바꿨더니 5080 에서 18.3ms 가 12.6ms 가 됐다(5번 평균. 그림은 한 번 돌린 시간표라 조금 다르다).

![스트림 4개로 복사와 계산 겹치기: 실측 시간표](/assets/img/posts/gpu-basics-streams.svg){: w="960" h="600" }
_같은 일, 같은 스트림 4개. 넣는 순서와 복사 엔진 수에 따라 겹치는 정도가 다르다(3장의 시간표 출력을 그림으로 옮김)_

## 0. 준비

[3편]({% post_url 2026-12-10-gpu-basics-memory %}) 0장의 `cuda` 셸 함수를 쓴다. 터미널을 새로 열었다면 다시 친다.

```bash
mkdir -p ~/cuda-lab && cd ~/cuda-lab
cuda() { docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 "$@"; }
```

장비는 앞 편과 같다. A30(서버, PCIe 4세대)과 RTX 5080(내 PC 의 WSL2, PCIe 5세대). 실행 파일은 A30 서버에서 두 GPU 용으로 한 번에 만들고, 5080 에서는 같은 파일을 복사해서 돌렸다.

> 5080 쪽 숫자는 전부 **WSL2 위에서 잰 값**이다. WSL2 에서는 CUDA 호출이 윈도우 드라이버를 한 번 더 거친다. 그래서 아래의 "띄우는 데 걸리는 시간"이나 "복사 엔진 수"는 같은 카드를 리눅스에 바로 꽂았을 때와 다를 수 있다(필자는 리눅스에서 재 보지 않았다).
{: .prompt-warning }

## 1. 커널 띄우기는 "주문 넣기"다

먼저 CPU 와 GPU 가 따로 움직인다는 걸 숫자로 본다. 다섯 가지를 잰다.

| 번호 | 재는 것 |
|---|---|
| ① | 프로그램의 첫 CUDA 호출이 걸리는 시간 |
| ② | 커널을 처음 띄울 때와 두 번째 띄울 때 |
| ③ | 5ms 쯤 걸리는 커널을 CPU 시계로 잴 때, 기다리지 않으면 / 기다리면 |
| ④ | 같은 커널을 GPU 의 **이벤트**로 잴 때 |
| ⑤ | 아무것도 안 하는 커널을 1만 번 띄울 때 한 번에 드는 시간 |

```bash
cat > timing.cu <<'EOF'
#include <cstdio>
#include <cstdlib>
#include <chrono>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

using clk = std::chrono::steady_clock;
double ms_since(clk::time_point t) { return std::chrono::duration<double, std::milli>(clk::now() - t).count(); }

__global__ void empty() {}

// 칸마다 곱하고-더하기를 k 번: 몇 ms 걸리는 커널
__global__ void busy(float *x, int n, int k)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i >= n) return;
    float a = x[i];
    for (int j = 0; j < k; j++) a = a * 0.999f + 0.001f;
    x[i] = a;
}

int main()
{
    // ① 첫 CUDA 호출: 컨텍스트 만들기
    auto t = clk::now();
    CHECK(cudaFree(0));
    printf("① 첫 CUDA 호출(컨텍스트 만들기)      %8.1f ms\n", ms_since(t));

    int n = 1 << 22;
    float *x; CHECK(cudaMalloc(&x, n * 4)); CHECK(cudaMemset(x, 0, n * 4));

    // ② 커널의 첫 실행: 코드를 GPU 에 올리는 시간이 붙는다
    t = clk::now();
    busy<<<n / 256, 256>>>(x, n, 1); CHECK(cudaDeviceSynchronize());
    printf("② busy 첫 실행(k=1, 기다림 포함)     %8.3f ms\n", ms_since(t));
    t = clk::now();
    busy<<<n / 256, 256>>>(x, n, 1); CHECK(cudaDeviceSynchronize());
    printf("   busy 두 번째 실행(같은 일)         %8.3f ms\n", ms_since(t));

    int k = 4000;
    busy<<<n / 256, 256>>>(x, n, k); CHECK(cudaDeviceSynchronize());   // 미리 한 번

    // ③ CPU 시계로 재기: 기다리지 않으면 띄우는 시간만 잰다
    t = clk::now();
    busy<<<n / 256, 256>>>(x, n, k);
    double wrong = ms_since(t);
    CHECK(cudaDeviceSynchronize());
    double right = ms_since(t);
    printf("③ CPU 시계, 기다리지 않음(틀림)      %8.3f ms\n", wrong);
    printf("   CPU 시계, cudaDeviceSynchronize 까지 %6.3f ms\n", right);

    // ④ 이벤트로 재기: GPU 가 직접 시각을 찍는다
    cudaEvent_t e0, e1; cudaEventCreate(&e0); cudaEventCreate(&e1);
    cudaEventRecord(e0);
    busy<<<n / 256, 256>>>(x, n, k);
    cudaEventRecord(e1); cudaEventSynchronize(e1);
    float ev; cudaEventElapsedTime(&ev, e0, e1);
    printf("④ 이벤트(cudaEventElapsedTime)       %8.3f ms\n", ev);

    // ⑤ 빈 커널 1만 번: 띄우기만 vs 매번 기다리기
    const int R = 10000;
    for (int r = 0; r < 100; r++) empty<<<1, 1>>>();
    CHECK(cudaDeviceSynchronize());
    t = clk::now();
    for (int r = 0; r < R; r++) empty<<<1, 1>>>();
    double launch = ms_since(t);
    CHECK(cudaDeviceSynchronize());
    double all = ms_since(t);
    printf("⑤ 빈 커널 1만 번 띄우기만           %8.2f us/번\n", launch * 1000 / R);
    printf("   1만 번 다 끝날 때까지              %8.2f us/번\n", all * 1000 / R);
    t = clk::now();
    for (int r = 0; r < R; r++) { empty<<<1, 1>>>(); cudaDeviceSynchronize(); }
    printf("   매번 기다리기(띄우고 끝 확인)      %8.2f us/번\n", ms_since(t) * 1000 / R);

    cudaFree(x);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o timing timing.cu
cuda ./timing
```

A30:

```text
① 첫 CUDA 호출(컨텍스트 만들기)         169.6 ms
② busy 첫 실행(k=1, 기다림 포함)        0.112 ms
   busy 두 번째 실행(같은 일)            0.053 ms
③ CPU 시계, 기다리지 않음(틀림)         0.003 ms
   CPU 시계, cudaDeviceSynchronize 까지  5.069 ms
④ 이벤트(cudaEventElapsedTime)          5.067 ms
⑤ 빈 커널 1만 번 띄우기만               2.33 us/번
   1만 번 다 끝날 때까지                  2.59 us/번
   매번 기다리기(띄우고 끝 확인)          6.88 us/번
```

RTX 5080(WSL2):

```text
① 첫 CUDA 호출(컨텍스트 만들기)         147.4 ms
② busy 첫 실행(k=1, 기다림 포함)        0.814 ms
   busy 두 번째 실행(같은 일)            0.044 ms
③ CPU 시계, 기다리지 않음(틀림)         0.003 ms
   CPU 시계, cudaDeviceSynchronize 까지  0.689 ms
④ 이벤트(cudaEventElapsedTime)          0.667 ms
⑤ 빈 커널 1만 번 띄우기만              10.25 us/번
   1만 번 다 끝날 때까지                 10.84 us/번
   매번 기다리기(띄우고 끝 확인)         30.58 us/번
```

> **이렇게 나오면 맞다**: ③의 첫 줄(기다리지 않음)이 둘째 줄보다 **수백~수천 배 작다.** ③ 둘째 줄과 ④가 거의 같다. ①은 백 ms 넘게 나온다. 같은 명령을 두 번 돌리면 ①과 ②의 첫 줄은 꽤 흔들린다(5080 의 ①이 213 ms 와 147 ms 로 나왔다).
{: .prompt-info }

### ① 첫 CUDA 호출이 느린 이유: 컨텍스트

프로그램이 GPU 를 처음 쓰면 드라이버가 그 프로그램 몫의 **컨텍스트**를 만든다. GPU 쪽 주소 공간, 주문을 받을 줄, 여러 설정을 준비하는 일이다. CPU 의 프로세스 하나가 운영체제에서 받는 "내 몫"과 비슷하다. 이게 **150 ~ 210ms** 걸렸다.

그래서 프로그램 전체 시간을 `time ./프로그램` 으로 재면 커널과 상관없는 이 시간이 섞여 들어간다. 추론 서버가 뜰 때 첫 요청이 느린 이유 중 하나다([AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})의 콜드 스타트). 컨텍스트는 6편에서 다시 나온다.

### ② 처음 띄우는 커널은 느리다: 지연 로딩

같은 일인데 첫 실행이 두 번째보다 2배(A30) ~ 18배(5080) 느렸다. CUDA 12.2(리눅스) 부터는 커널 코드를 프로그램 시작 때 GPU 에 다 올리지 않고 **처음 쓸 때 올린다.** 이걸 [지연 로딩(lazy loading)](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html)이라고 한다. 시작은 빨라지지만, 각 커널의 **첫 실행**에 올리는 시간이 붙는다. 공식 문서도 [성능 측정에 주는 영향](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html#impact-on-performance-measurements)을 따로 경고한다.

> 지금까지 모든 편에서 "미리 한 번 돌리고 잰다"고 한 이유가 하나 더 생겼다. 클럭(3편)만이 아니라 **코드 올리기**도 첫 실행에 붙는다.
{: .prompt-tip }

### ③ ④ CPU 시계로 재면 틀린다

`busy<<<...>>>(...)` 줄은 GPU 에 주문만 넣고 **0.003ms 만에** 돌아왔다. 실제로 GPU 가 일한 시간은 5ms(A30)다. 기다리지 않고 CPU 시계를 멈추면 "주문 넣는 시간"을 잰 셈이다.

제대로 재는 방법은 둘이다.

| 방법 | 어떻게 | 좋은 점 · 조심할 점 |
|---|---|---|
| CPU 시계 + 기다리기 | 시계 켜기 → 커널 → `cudaDeviceSynchronize()` → 시계 끄기 | 쉽다. 대신 기다리는 함수가 돌아오는 시간까지 섞인다 |
| **이벤트** | `cudaEventRecord(시작)` → 커널 → `cudaEventRecord(끝)` → `cudaEventElapsedTime` | **GPU 가 직접** 그 자리에 왔을 때 시각을 찍는다. CPU 쪽 잡음이 안 섞인다 |

이벤트는 주문 줄 안에 "여기 오면 시각을 적어 둬"라는 표시를 끼워 넣는 것이다. 그래서 커널 앞뒤에 끼우면 정확히 그 사이의 GPU 시간이 나온다. 3 · 4편의 측정이 전부 이 방식이었다. 5080 에서 ③ 둘째 줄(0.689ms)이 ④(0.667ms)보다 0.02ms 긴 게 CPU 쪽에서 섞인 몫이다.

### ⑤ 커널 하나 띄우는 값

| | A30 | RTX 5080(WSL2) |
|---|---|---|
| 띄우기만 (1만 번 평균) | 2.3 us | 10.3 us |
| 띄우고 매번 끝날 때까지 기다리기 | 6.9 us | 30.6 us |

커널 하나를 띄우는 데 **몇 us** 가 든다. 5ms 짜리 커널이면 무시할 만하지만, 일이 아주 작은 커널(수 us)을 수천 개 띄우는 프로그램에서는 **띄우는 값이 계산보다 커진다.** 매번 기다리면 GPU 에 다녀오는 왕복까지 붙어서 2~3배가 된다.

5080 쪽이 4배 넘게 큰 건 WSL2 에서 윈도우 드라이버를 거치기 때문일 가능성이 크다. 다만 같은 카드를 리눅스에서 재 보지 않아서 **확인한 건 아니다.**

작은 커널을 많이 띄우는 일(예: LLM 의 토큰 하나를 만들 때 수백 개의 작은 커널)에서는 이 값을 줄이려고 **커널 여러 개를 한 번에 등록해 두고 통째로 띄우는** 방법(CUDA Graph)을 쓴다. 9편에서 다룬다.

## 2. 스트림: GPU 앞에 선 주문 줄

주문은 **스트림**이라는 줄에 선다.

- **같은 스트림** 안의 주문은 넣은 **순서대로**, 앞 일이 끝나야 다음 일이 시작된다
- **다른 스트림**의 주문끼리는 순서 약속이 없다. GPU 에 남는 장치가 있으면 **동시에** 돌 수 있다
- 스트림을 따로 안 정하면 **기본 스트림**(default stream)에 선다. 지금까지의 모든 코드가 그랬다

기본 스트림은 조심할 게 하나 있다. 옛날 방식의 기본 스트림(legacy default stream)은 **다른 스트림과도 순서를 맞춘다.** 기본 스트림에 넣은 일은 다른 (보통) 스트림의 앞 일이 다 끝나야 시작되고, 그게 끝나야 다른 스트림의 다음 일이 시작된다. 겹치기를 하려면 기본 스트림을 피하고 스트림을 직접 만들어 쓴다. 스레드마다 따로인 기본 스트림을 쓰게 하는 컴파일 옵션(`--default-stream per-thread`)도 있다([공식 문서](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html#per-thread-default-stream)).

### GPU 안의 일꾼: 계산 장치와 복사 엔진

"동시에 돌 수 있다"는 건 GPU 안에 **서로 다른 일을 하는 장치**가 있기 때문이다.

| 장치 | 하는 일 |
|---|---|
| SM 들 | 커널(계산) |
| **복사 엔진**(copy engine) | CPU ↔ GPU 복사. SM 을 쓰지 않는다 |

복사 엔진이 몇 개인지는 `cudaDeviceProp` 의 `asyncEngineCount` 로 본다. 2개 이상이면 CPU→GPU 와 GPU→CPU 를 **동시에** 할 수 있고, 1개면 한 번에 한 방향만 한다.

그리고 겹치기에는 조건이 하나 있다. **CPU 쪽 메모리가 고정(pinned) 메모리**여야 한다([Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#asynchronous-and-overlapping-transfers-with-computation)). [3편]({% post_url 2026-12-10-gpu-basics-memory %})에서 본 것처럼, 보통 메모리는 드라이버가 자기 버퍼로 한 번 옮겨 담으면서 복사하기 때문에 다른 일과 깔끔하게 겹치지 못한다.

## 3. 복사와 계산을 겹쳐 보기

256MiB 를 GPU 로 보내고(복사 ①), 계산하고, 결과를 돌려받는(복사 ②) 일을 여러 방식으로 해 본다.

- 계산 커널은 **복사 한 번과 비슷한 시간**이 걸리게 계산량 `k` 를 프로그램이 알아서 맞춘다. 셋이 비슷해야 겹치는 효과가 잘 보인다
- 스트림 여러 개로 할 때는 데이터를 **조각**으로 나눠, 조각마다 자기 스트림에서 "복사 → 계산 → 복사"를 한다. 앞 조각이 계산하는 동안 다음 조각이 복사될 수 있다

여섯 가지를 잰다.

| 번호 | CPU 메모리 | 스트림 | 넣는 순서 |
|---|---|---|---|
| ① | 보통 | 1개 | — |
| ② | 고정 | 1개 | — |
| ③ | 고정 | 4개 | 스트림별로: (복사 계산 복사) (복사 계산 복사) … |
| ④ | 고정 | 8개 | 스트림별로 |
| ⑤ | 보통 | 4개 | 스트림별로 |
| ⑥ | 고정 | 4개 | **단계별로**: (복사 복사 복사 복사) (계산 ×4) (복사 ×4) |

```bash
cat > stream.cu <<'EOF'
#include <cstdio>
#include <cstdlib>
#include <cstring>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

// 칸마다 곱하고-더하기를 k 번
__global__ void busy(float *x, int n, int k)
{
    int i = blockIdx.x * blockDim.x + threadIdx.x;
    if (i >= n) return;
    float a = x[i];
    for (int j = 0; j < k; j++) a = a * 0.999f + 0.001f;
    x[i] = a;
}

const int N = 1 << 26;            // 6,700만 칸 = 256 MiB
const size_t BYTES = (size_t)N * 4;
int K;                            // 커널 계산량(아래에서 맞춘다)

// 스트림 s 개로 나눠서: 조각마다 복사 -> 계산 -> 복사
// by_stage = false: 스트림 하나씩 (복사 계산 복사) (복사 계산 복사) ... 순서로 넣는다
// by_stage = true : 단계 하나씩 (복사 복사 ...) (계산 계산 ...) (복사 복사 ...) 순서로 넣는다
void run(float *host, float *dev, cudaStream_t *st, int s, bool by_stage, cudaEvent_t (*ev)[4])
{
    int chunk = N / s;
    for (int step = 0; step < (by_stage ? 3 : 1); step++)
    for (int i = 0; i < s; i++) {
        int off = i * chunk;
        if (!by_stage || step == 0) {
            if (ev) cudaEventRecord(ev[i][0], st[i]);
            CHECK(cudaMemcpyAsync(dev + off, host + off, chunk * 4, cudaMemcpyHostToDevice, st[i]));
            if (ev) cudaEventRecord(ev[i][1], st[i]);
        }
        if (!by_stage || step == 1) {
            busy<<<chunk / 256, 256, 0, st[i]>>>(dev + off, chunk, K);
            if (ev) cudaEventRecord(ev[i][2], st[i]);
        }
        if (!by_stage || step == 2) {
            CHECK(cudaMemcpyAsync(host + off, dev + off, chunk * 4, cudaMemcpyDeviceToHost, st[i]));
            if (ev) cudaEventRecord(ev[i][3], st[i]);
        }
    }
    CHECK(cudaDeviceSynchronize());
}

float timeit(float *host, float *dev, cudaStream_t *st, int s, bool by_stage = false)
{
    run(host, dev, st, s, by_stage, nullptr);           // 미리 한 번
    cudaEvent_t t0, t1; cudaEventCreate(&t0); cudaEventCreate(&t1);
    cudaEventRecord(t0);
    for (int r = 0; r < 5; r++) run(host, dev, st, s, by_stage, nullptr);
    cudaEventRecord(t1); cudaEventSynchronize(t1);
    float ms; cudaEventElapsedTime(&ms, t0, t1);
    return ms / 5;
}

int main()
{
    cudaDeviceProp p; CHECK(cudaGetDeviceProperties(&p, 0));
    printf("%s  복사 엔진(asyncEngineCount) %d  커널 동시 실행(concurrentKernels) %d\n",
           p.name, p.asyncEngineCount, p.concurrentKernels);

    float *pinned, *dev;
    float *pageable = (float *)malloc(BYTES);
    CHECK(cudaMallocHost(&pinned, BYTES));
    CHECK(cudaMalloc(&dev, BYTES));
    memset(pageable, 0, BYTES); memset(pinned, 0, BYTES);
    cudaStream_t st[8];
    for (int i = 0; i < 8; i++) CHECK(cudaStreamCreate(&st[i]));
    cudaEvent_t a, b; cudaEventCreate(&a); cudaEventCreate(&b);
    float ms;

    for (int r = 0; r < 30; r++) busy<<<N / 256, 256>>>(dev, N, 100);   // 미리: GPU 클럭 올리기
    CHECK(cudaDeviceSynchronize());

    // 단계별 시간: 복사 한 번에 걸리는 시간을 재고, 커널이 그만큼 걸리게 K 를 맞춘다
    cudaMemcpy(dev, pinned, BYTES, cudaMemcpyHostToDevice);
    cudaEventRecord(a); cudaMemcpy(dev, pinned, BYTES, cudaMemcpyHostToDevice);
    cudaEventRecord(b); cudaEventSynchronize(b); cudaEventElapsedTime(&ms, a, b);
    float h2d = ms;
    K = 1000;
    for (int r = 0; r < 3; r++) {       // 세 번 고쳐 가며 맞춘다(계산량이 적으면 메모리가 시간을 정해서 한 번에 안 맞는다)
        busy<<<N / 256, 256>>>(dev, N, K);
        cudaEventRecord(a); busy<<<N / 256, 256>>>(dev, N, K);
        cudaEventRecord(b); cudaEventSynchronize(b); cudaEventElapsedTime(&ms, a, b);
        if (r < 2) K = (int)(K * h2d / ms);
    }
    float kern = ms;
    cudaEventRecord(a); cudaMemcpy(pinned, dev, BYTES, cudaMemcpyDeviceToHost);
    cudaEventRecord(b); cudaEventSynchronize(b); cudaEventElapsedTime(&ms, a, b);
    float d2h = ms;
    printf("단계별(256 MiB, 고정 메모리)  복사 CPU->GPU %.1f ms  계산(k=%d) %.1f ms  복사 GPU->CPU %.1f ms  합 %.1f ms\n",
           h2d, K, kern, d2h, h2d + kern + d2h);

    printf("%-34s %8.1f ms\n", "① 보통 메모리, 스트림 1개", timeit(pageable, dev, st, 1));
    printf("%-34s %8.1f ms\n", "② 고정 메모리, 스트림 1개", timeit(pinned, dev, st, 1));
    printf("%-34s %8.1f ms\n", "③ 고정 메모리, 스트림 4개", timeit(pinned, dev, st, 4));
    printf("%-34s %8.1f ms\n", "④ 고정 메모리, 스트림 8개", timeit(pinned, dev, st, 8));
    printf("%-34s %8.1f ms\n", "⑤ 보통 메모리, 스트림 4개", timeit(pageable, dev, st, 4));
    printf("%-34s %8.1f ms\n", "⑥ 고정 메모리, 스트림 4개, 단계별로 넣기", timeit(pinned, dev, st, 4, true));

    // 스트림 4개일 때 조각마다 끝난 시각(ms, 첫 복사를 넣은 때 = 0)
    cudaEvent_t ev[4][4];
    for (int i = 0; i < 4; i++) for (int j = 0; j < 4; j++) cudaEventCreate(&ev[i][j]);
    for (int by = 0; by < 2; by++) {
        run(pinned, dev, st, 4, by, ev);
        printf("%s 끝난 시각(ms)   복사 CPU->GPU   계산   복사 GPU->CPU\n", by ? "⑥ 단계별로 넣기" : "③ 스트림별로 넣기");
        for (int i = 0; i < 4; i++) {
            float t[4];
            for (int j = 1; j < 4; j++) cudaEventElapsedTime(&t[j], ev[0][0], ev[i][j]);
            printf("  스트림 %d                     %6.1f      %6.1f   %6.1f\n", i, t[1], t[2], t[3]);
        }
    }
    free(pageable); cudaFreeHost(pinned); cudaFree(dev);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o stream stream.cu
cuda ./stream
```

이 프로그램은 GPU 메모리 256MiB, CPU 메모리 512MiB(보통 + 고정)를 쓴다. 끝나면 다 풀린다.

코드에서 볼 곳:

| 줄 | 왜 |
|---|---|
| `cudaMallocHost` | 고정 메모리. 겹치기의 전제 조건 |
| `cudaMemcpyAsync(..., st[i])` | 기다리지 않는 복사. 마지막 인자가 **어느 스트림에 줄 세울지** |
| `busy<<<블록, 스레드, 0, st[i]>>>` | 꺾쇠 안 네 번째 칸이 스트림. 세 번째 칸(0)은 6편에서 볼 공유 메모리 크기 |
| `by_stage` | 같은 일을 넣는 **순서만** 바꾼다 |
| `cudaEventRecord(ev[i][j], st[i])` | 조각마다 복사 · 계산이 끝난 시각을 GPU 가 찍는다 |

### 결과

A30:

```text
NVIDIA A30  복사 엔진(asyncEngineCount) 3  커널 동시 실행(concurrentKernels) 1
단계별(256 MiB, 고정 메모리)  복사 CPU->GPU 10.6 ms  계산(k=798) 10.6 ms  복사 GPU->CPU 14.8 ms  합 35.9 ms
① 보통 메모리, 스트림 1개     54.5 ms
② 고정 메모리, 스트림 1개     36.2 ms
③ 고정 메모리, 스트림 4개     23.6 ms
④ 고정 메모리, 스트림 8개     22.7 ms
⑤ 보통 메모리, 스트림 4개     53.3 ms
⑥ 고정 메모리, 스트림 4개, 단계별로 넣기     23.8 ms
③ 스트림별로 넣기 끝난 시각(ms)   복사 CPU->GPU   계산   복사 GPU->CPU
  스트림 0                        2.7         5.3     11.1
  스트림 1                        5.4         8.0     16.3
  스트림 2                       10.5        13.2     20.3
  스트림 3                       15.6        18.3     24.2
⑥ 단계별로 넣기 끝난 시각(ms)   복사 CPU->GPU   계산   복사 GPU->CPU
  스트림 0                        2.7         5.3     11.0
  스트림 1                        5.4         8.0     16.3
  스트림 2                       10.5        13.1     20.2
  스트림 3                       15.5        18.2     24.1
```

RTX 5080(WSL2):

```text
NVIDIA GeForce RTX 5080  복사 엔진(asyncEngineCount) 1  커널 동시 실행(concurrentKernels) 1
단계별(256 MiB, 고정 메모리)  복사 CPU->GPU 5.3 ms  계산(k=2007) 5.3 ms  복사 GPU->CPU 7.5 ms  합 18.1 ms
① 보통 메모리, 스트림 1개     67.6 ms
② 고정 메모리, 스트림 1개     18.0 ms
③ 고정 메모리, 스트림 4개     18.3 ms
④ 고정 메모리, 스트림 8개     18.6 ms
⑤ 보통 메모리, 스트림 4개     61.1 ms
⑥ 고정 메모리, 스트림 4개, 단계별로 넣기     12.6 ms
③ 스트림별로 넣기 끝난 시각(ms)   복사 CPU->GPU   계산   복사 GPU->CPU
  스트림 0                        1.3         2.8      4.7
  스트림 1                        6.0         7.3      9.2
  스트림 2                       10.5        11.9     13.9
  스트림 3                       15.2        16.6     18.4
⑥ 단계별로 넣기 끝난 시각(ms)   복사 CPU->GPU   계산   복사 GPU->CPU
  스트림 0                        1.3         2.7      7.2
  스트림 1                        2.6         4.3      9.0
  스트림 2                        4.1         5.6     10.9
  스트림 3                        5.4         7.0     12.8
```

> **이렇게 나오면 맞다**: ②가 "단계별" 줄의 합과 거의 같다. 고정 메모리 + 스트림 여러 개(③ · ④ · ⑥) 중 적어도 하나는 ②보다 확실히 짧다. ①과 ⑤(보통 메모리)는 스트림을 늘려도 안 줄어든다. `k` 는 GPU 클럭에 따라 매번 조금 달리 잡힌다(필자도 A30 에서 563 ~ 836 이 나왔다). 그래도 ① ~ ⑥ 의 크기 관계는 여러 번 돌려도 같았다.
{: .prompt-info }

첫 줄의 `concurrentKernels 1` 은 "커널 여러 개가 동시에 돌 수 있다"는 뜻이다(두 GPU 모두). 이건 6편에서 직접 본다.

### 읽기 ① 스트림 하나로는 아무것도 안 겹친다

② 고정 메모리 + 스트림 1개는 A30 36.2ms, 5080 18.0ms 로, 세 단계의 **합**과 같다. 한 줄에 서 있으니 복사가 끝나야 계산, 계산이 끝나야 복사다. 지금까지의 모든 코드가 이렇게 돌았다.

### 읽기 ② A30: 스트림을 나누면 1/3 이 줄어든다

A30 은 복사 엔진이 **3개**다. CPU→GPU 와 GPU→CPU 를 동시에 할 수 있다. 스트림 4개(③)로 나누자 36.2 → **23.6ms**, 스트림 8개(④)는 22.7ms 가 됐다.

맨 위 그림의 아래 칸이 ③ 의 시간표다. 끝난 시각만 이벤트로 쟀고, 시작 시각은 "같은 일을 하는 앞 조각이 끝난 때"로 그렸다. 세 줄(복사 · 계산 · 복사)이 겹쳐 흐른다. 전체 시간은 세 단계의 합(35.9ms)보다 훨씬 짧고, 가장 오래 걸리는 단계(GPU→CPU 복사 14.8ms)에 가까워졌다. **겹치면 전체 시간은 "합"이 아니라 "가장 느린 단계"를 따라간다.**

시간표를 자세히 보면 조각 하나의 복사가 혼자 할 때(전체의 1/4)보다 길다. 예를 들어 GPU→CPU 0번 조각은 5.3 ~ 11.1ms, 약 5.8ms 가 걸렸다(혼자면 3.7ms). 두 방향 복사가 같이 돌면 서로 느려지는 것으로 보이는데, PCIe 쪽인지 CPU 메모리 쪽인지는 이 실험으로 가려낼 수 없다.

### 읽기 ③ 5080: 스트림을 나눠도 안 줄다가, 순서를 바꾸니 줄었다

5080 은 복사 엔진이 **1개**로 나왔다(WSL2 에서 잰 값). 스트림 4개(③)인데 18.3ms 로 **스트림 1개와 같다.** 시간표를 보면 조각마다 "복사 → 계산 → 복사"가 끝나고 나서야 다음 조각의 복사가 시작됐다. 하나도 안 겹쳤다.

넣는 순서를 단계별로(⑥) 바꾸자 **12.6ms** 가 됐다. 같은 스트림 4개, 같은 일이다.

차이는 복사 엔진 앞의 줄에 있다. 복사 엔진이 하나뿐이면 두 방향의 복사가 **같은 줄**에 선다. 시간표에 나온 순서를 보면, 엔진은 넣은 순서대로 복사를 처리한 것으로 보인다.

| 넣는 순서 | 복사 엔진 줄 | 결과 |
|---|---|---|
| ③ 스트림별로 | 0번 들여오기, **0번 내보내기**, 1번 들여오기, … | 0번 내보내기는 0번 계산이 끝나야 할 수 있다. 그동안 뒤의 1번 들여오기도 같이 기다린다 → 안 겹침 |
| ⑥ 단계별로 | 0 · 1 · 2 · 3번 들여오기, 그다음 내보내기 4개 | 들여오기가 쉬지 않고 흐르고, 그 뒤에서 계산이 돈다 → 계산이 숨음 |

⑥ 의 12.6ms 는 복사 두 방향의 합(5.3 + 7.5 = 12.8ms)과 같다. 복사 엔진이 하나뿐이니 **이보다 더 줄일 수는 없다.** 계산(5.3ms)이 통째로 복사 뒤에 숨었다.

이 "엔진이 하나면 넣는 순서가 중요하다"는 건 NVIDIA 의 오래된 기술 블로그 [How to Overlap Data Transfers in CUDA C/C++](https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/)에도 나오는 이야기다. 그 글에서는 옛 GPU 를 예로 들었는데, WSL2 의 5080 에서 똑같이 재현됐다. 반대로 A30 처럼 방향마다 엔진이 따로 있으면 ③ 과 ⑥ 이 같은 시간(23.6 · 23.8ms)이 나온다. **넣는 순서가 상관없어진다.**

> 내 GPU 의 복사 엔진 수는 `asyncEngineCount` 로 꼭 확인한다. 같은 코드가 어떤 GPU 에서는 겹치고 어떤 GPU 에서는 안 겹친다. 어느 쪽이든 잘 돌게 하려면 ⑥ 처럼 **같은 종류의 일을 몰아서** 넣는 게 안전하다.
{: .prompt-tip }

### 읽기 ④ 보통 메모리는 스트림을 늘려도 소용없다

①(스트림 1개)과 ⑤(스트림 4개)가 두 GPU 모두 비슷하다(A30 54.5 · 53.3ms, 5080 67.6 · 61.1ms). `cudaMemcpyAsync` 라고 써도 CPU 메모리가 보통 메모리면 겹치지 않는다. **겹치기는 고정 메모리부터.**

### 읽기 ⑤ 스트림을 많이 늘린다고 계속 좋아지진 않는다

A30 에서 4개 → 8개는 23.6 → 22.7ms 로 조금 줄었다. 조각이 작아질수록 맨 처음(첫 조각 복사)과 맨 끝(마지막 조각 내보내기)의 "안 겹치는 부분"이 짧아지기 때문이다. 대신 조각이 너무 작으면 주문 하나하나의 값(1장 ⑤)이 커진다. 실제로는 4 ~ 8개 정도에서 시작해 재 보고 정한다.

## 4. 실전에서 쓰기

### 시간을 잴 때

| 할 것 | 이유 |
|---|---|
| 재기 전에 **한 번 미리** 돌린다 | 컨텍스트 만들기(①), 코드 올리기(②), 클럭 올리기(3편) |
| GPU 시간은 **이벤트**로 잰다 | GPU 가 직접 찍는다 |
| CPU 시계를 쓰면 반드시 **기다린 뒤** 멈춘다 | 안 그러면 주문 넣는 시간만 잰다 |
| 여러 번 재서 평균(또는 가운데 값) | 한 번은 흔들린다. 10편에서 꼬리 지연까지 본다 |
| 프로그램 전체 시간(`time`)과 커널 시간을 구분한다 | 전체 시간에는 컨텍스트 · 복사 · 띄우기가 다 들어 있다 |

### 겹칠 때

| 할 것 | 이유 |
|---|---|
| 자주 오가는 버퍼는 고정 메모리 | 겹치기의 전제 조건(3장 읽기 ④) |
| 스트림을 직접 만들어 쓴다 | 옛 기본 스트림은 다른 스트림과 순서를 맞춘다 |
| 같은 종류 일을 몰아서 넣는다 | 복사 엔진이 하나인 GPU 에서도 겹친다(3장 읽기 ③) |
| 결과를 쓰기 전에 그 스트림을 기다린다(`cudaStreamSynchronize`) | 비동기라서, 기다리지 않으면 아직 안 온 결과를 읽는다 |

[AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})의 추론 서버들도 이 원리를 쓴다. 다음 요청의 입력을 올리는 동안 지금 요청을 계산하고, 결과를 내리는 동안 또 다음 계산을 한다.

## 5. 끝정리

```bash
cd ~/cuda-lab && rm -f timing stream
```

소스 파일(`*.cu`)은 6편에서 안 쓰니 지워도 된다. 6편에서도 `cuda` 함수와 `~/cuda-lab` 폴더를 쓴다. 다 끝낼 거면 `cd ~ && rm -rf ~/cuda-lab`, 이미지는 `docker rmi nvidia/cuda:13.2.0-devel-ubuntu24.04`.

## 6. 정리

| 질문 | 답 |
|---|---|
| 커널 줄은 언제 돌아오나? | 주문만 넣고 바로(0.003ms). GPU 는 따로 일한다 |
| 첫 CUDA 호출은 왜 느린가? | 컨텍스트를 만든다. 150 ~ 210ms |
| 커널 첫 실행은 왜 느린가? | 지연 로딩. 처음 쓸 때 코드를 GPU 에 올린다 |
| GPU 시간은 어떻게 재나? | 이벤트. CPU 시계면 기다린 뒤에 멈춘다 |
| 커널 띄우는 값은? | A30 2.3us, 5080(WSL2) 10us. 작은 커널이 많으면 문제가 된다 |
| 스트림이란? | 주문 줄. 같은 줄은 순서대로, 다른 줄끼리는 동시에 돌 수 있다 |
| 겹치기 조건은? | 고정 메모리 + 스트림 여러 개 + 남는 장치(복사 엔진) |
| 얼마나 줄었나? | A30 36 → 23ms. 5080(엔진 1개)은 넣는 순서를 바꿔야 18 → 12.6ms |

## 다음 편

2장에서 "다른 스트림의 일은 **남는 장치가 있으면** 동시에 돈다"고 했다. 그럼 커널 두 개가 동시에 SM 을 나눠 쓸 수도 있을까? 커널 하나의 블록 수천 개는 SM 수십 개에 어떤 순서로 올라갈까? 다른 프로그램(컨텍스트)이 같은 GPU 를 쓰면 누가 먼저 돌까? 6편에서는 GPU 안의 이런 **스케줄링**을 직접 재 본다.

## 참고

- [NVIDIA — CUDA Programming Guide: 비동기 실행(스트림 · 이벤트 · 기본 스트림)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html)
- [NVIDIA — CUDA Programming Guide: 지연 로딩](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/lazy-loading.html)
- [NVIDIA — CUDA C++ Best Practices Guide: 복사와 계산 겹치기](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#asynchronous-and-overlapping-transfers-with-computation)
- [NVIDIA 기술 블로그 — How to Overlap Data Transfers in CUDA C/C++](https://developer.nvidia.com/blog/how-overlap-data-transfers-cuda-cc/)
- [NVIDIA 기술 블로그 — How to Implement Performance Metrics in CUDA C/C++(이벤트로 재기)](https://developer.nvidia.com/blog/how-implement-performance-metrics-cuda-cc/)
- [NVIDIA 기술 블로그 — GPU Pro Tip: CUDA 7 Streams Simplify Concurrency(스레드마다 기본 스트림)](https://developer.nvidia.com/blog/gpu-pro-tip-cuda-7-streams-simplify-concurrency/)

{% include series.html %}
