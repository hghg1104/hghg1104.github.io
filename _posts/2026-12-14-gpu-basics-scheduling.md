---
title: "GPU 기초 6 — GPU 안의 스케줄링: 컨텍스트 · 작업 큐 · 블록 배치 · 선점"
date: 2026-12-14 15:25:00 +0900
categories: [개발 도구 · 환경, GPU]
tags: [gpu, cuda, scheduling, occupancy, wave, block-scheduler, stream-priority, context, time-slicing, preemption, a30, rtx-5080]
toc: true
series: GPU 기초
series_order: 6
image:
  path: /assets/img/posts/gpu-basics-scheduling.svg
  alt: 프로그램이 낸 일이 컨텍스트와 스트림을 거쳐, GPU 가 지금 돌릴 컨텍스트를 고르고, 블록 배치기가 SM 에 블록을 올리는 길. 아래 네 칸은 층마다 잰 것. 블록 448개는 1ms, 449개는 2ms. 다른 스트림의 커널 둘은 동시에 돌아 10ms 가 5ms. 우선순위가 높은 스트림은 첫 웨이브가 끝난 2ms 뒤에 끼어들고, 같으면 8ms 를 기다림. 다른 컨텍스트의 짧은 커널은 혼자 0.026ms, 꽉 찬 커널 옆에서 2.4ms
---

[쿠버네티스 심화 5편]({% post_url 2026-12-10-k8s-advanced-scheduler-framework %})에서는 파드를 **어느 노드에** 놓을지 정하는 스케줄러를 봤다. GPU 한 장 안에도 비슷한 일을 하는 부품이 여러 층 있다.

- 커널 하나의 블록 수천 개를 SM 수십 개에 **어떤 순서로** 올리나
- 스트림 두 개의 커널은 **동시에** 도나, 줄을 서나
- 급한 일을 넣으면 **끼어들** 수 있나
- 다른 프로그램이 같은 GPU 를 쓰면 **누가 먼저** 도나

이번 편에서는 이걸 **블록이 언제 어느 SM 에서 돌았는지 직접 기록하는** 커널로 재 본다.

![GPU 안의 스케줄링: 누가 언제 어느 SM 에](/assets/img/posts/gpu-basics-scheduling.svg){: w="960" h="580" }
_일이 SM 까지 가는 길(위)과 층마다 이 글에서 잰 것(아래). 하드웨어를 단순하게 그린 그림이다_

## 1. 큰 그림: 일이 SM 에 닿기까지

| 층 | 무엇 | 비유(쿠버네티스) |
|---|---|---|
| 컨텍스트 | 프로그램(프로세스)마다 하나. [5편]({% post_url 2026-12-14-gpu-basics-streams %})의 "첫 CUDA 호출 170ms" 가 이걸 만드는 시간 | 네임스페이스 하나 |
| 스트림 | 컨텍스트 안의 주문 줄. 같은 줄은 순서대로 | 큐 |
| 하드웨어 작업 큐 | 스트림들의 일을 GPU 가 받는 입구. 여러 줄이 있어서, 스트림이 달라도 한 줄로 엉키지 않는다 | — |
| 컨텍스트 고르기 | 지금 **어느 컨텍스트의 일**을 돌릴지. 여러 컨텍스트가 있으면 시간을 나눠 번갈아 준다 | 리눅스 CPU 스케줄러의 시간 조각 |
| 블록 배치기 | 커널의 블록을 **빈 자리가 있는 SM** 에 올린다 | kube-scheduler |
| SM 안 워프 스케줄러 | 올라온 블록의 워프 중 지금 명령을 줄 워프를 고른다([1편]({% post_url 2026-12-09-gpu-basics-anatomy %})의 "반장") | kubelet · 리눅스 스케줄러 |

하드웨어 작업 큐는 Kepler 세대에 **Hyper-Q** 라는 이름으로 32줄이 됐다([Kepler GK110 백서](https://www.nvidia.com/content/PDF/kepler/NVIDIA-Kepler-GK110-Architecture-Whitepaper.pdf)). 그 전에는 줄이 하나라, 스트림을 여러 개 만들어도 GPU 입구에서 다시 한 줄로 서는 일이 있었다. 지금 GPU 들의 정확한 줄 수 · 블록 배치기의 규칙은 NVIDIA 가 자세히 공개하지 않는다. 그래서 이 글은 **바깥에서 재서 동작을 확인하는** 방식으로 간다.

## 2. 준비

[3편]({% post_url 2026-12-10-gpu-basics-memory %}) 0장의 `cuda` 셸 함수를 쓴다. 터미널을 새로 열었다면 다시 친다.

```bash
mkdir -p ~/cuda-lab && cd ~/cuda-lab
cuda() { docker run --rm --gpus all -v ~/cuda-lab:/w -w /w nvidia/cuda:13.2.0-devel-ubuntu24.04 "$@"; }
```

장비는 앞 편과 같다. A30(서버)과 RTX 5080(내 PC 의 WSL2). 실행 파일은 A30 서버에서 두 GPU 용으로 한 번에 만들고, 5080 에서는 같은 파일을 복사해서 돌렸다.

## 3. 블록이 언제 어느 SM 에서 돌았나

GPU 에는 커널 안에서 읽을 수 있는 특별한 값이 두 개 있다([PTX 문서](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#special-registers-smid)).

| 값 | 뜻 |
|---|---|
| `%smid` | 지금 이 코드가 도는 **SM 번호** |
| `%globaltimer` | GPU 전체가 같이 보는 **시계**(나노초) |

블록마다 이 둘을 적게 하면, 블록이 **어느 SM 에서 언제부터 언제까지** 돌았는지 나온다. 커널은 계산을 하지 않고 시계만 보면서 정해진 시간(예: 1ms) 동안 돈다. 그러면 시간이 "블록이 몇 번에 나눠 올라갔나"만으로 정해져서, 스케줄링이 그대로 드러난다.

다섯 가지를 잰다.

| 번호 | 재는 것 |
|---|---|
| ① | SM 하나에 블록이 몇 개 **동시에** 올라가나(블록 크기 · 공유 메모리에 따라) |
| ② | 블록 수를 늘리면 시간이 어떻게 느나 |
| ③ | 블록이 SM 에 어떤 순서로 퍼지나 |
| ④ | 작은 커널 둘을 같은 스트림 / 다른 스트림에 넣으면 |
| ⑤ | GPU 가 꽉 찬 뒤에 넣은 작은 커널이, 스트림 우선순위에 따라 언제 시작하나 |

```bash
cat > sched.cu <<'EOF'
#include <cstdio>
#include <cstdlib>
#include <thread>
#include <chrono>
#include <vector>
#include <algorithm>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

__device__ unsigned long long now_ns()      // GPU 전체가 같이 보는 시계(나노초)
{
    unsigned long long t; asm volatile("mov.u64 %0, %%globaltimer;" : "=l"(t)); return t;
}
__device__ unsigned int sm_id()             // 이 블록이 올라간 SM 번호
{
    unsigned int s; asm volatile("mov.u32 %0, %%smid;" : "=r"(s)); return s;
}

// 블록마다 dur 나노초 동안 돌고, (SM 번호, 시작, 끝)을 적는다
struct Rec { unsigned long long start, end; unsigned int sm; };
__global__ void spin(unsigned long long dur, Rec *rec)
{
    unsigned long long t0 = now_ns();
    while (now_ns() - t0 < dur) { }
    if (threadIdx.x == 0) {
        rec[blockIdx.x].start = t0;
        rec[blockIdx.x].end = now_ns();
        rec[blockIdx.x].sm = sm_id();
    }
}

int sms;
Rec *rec;                                   // GPU 메모리
std::vector<Rec> h(100000);

// 커널 하나를 띄워 끝날 때까지: 블록 기록을 가져와서 (가장 이른 시작, 가장 늦은 끝)
void fetch(int blocks) { CHECK(cudaMemcpy(h.data(), rec, blocks * sizeof(Rec), cudaMemcpyDeviceToHost)); }
double span_ms(int blocks, unsigned long long *first = nullptr, unsigned long long *last = nullptr)
{
    fetch(blocks);
    unsigned long long a = ~0ull, b = 0;
    for (int i = 0; i < blocks; i++) { a = std::min(a, h[i].start); b = std::max(b, h[i].end); }
    if (first) *first = a; if (last) *last = b;
    return (b - a) / 1e6;
}

int main()
{
    cudaDeviceProp p; CHECK(cudaGetDeviceProperties(&p, 0));
    sms = p.multiProcessorCount;
    printf("%s  SM %d개  SM 당 최대 스레드 %d  SM 당 최대 블록 %d  SM 당 공유 메모리 %zu KiB\n",
           p.name, sms, p.maxThreadsPerMultiProcessor, p.maxBlocksPerMultiProcessor,
           p.sharedMemPerMultiprocessor / 1024);
    CHECK(cudaMalloc(&rec, 100000 * sizeof(Rec)));
    CHECK(cudaFuncSetAttribute(spin, cudaFuncAttributeMaxDynamicSharedMemorySize, 64 * 1024));

    // ① SM 하나에 블록이 몇 개 동시에 올라가나
    printf("\n① SM 하나에 동시에 올라가는 블록 수\n");
    struct { int threads; int smem; } cases[] = { {256, 0}, {1024, 0}, {256, 48 * 1024} };
    for (auto c : cases) {
        int per;
        CHECK(cudaOccupancyMaxActiveBlocksPerMultiprocessor(&per, spin, c.threads, c.smem));
        printf("  블록당 스레드 %4d, 공유 메모리 %2d KiB  ->  SM 당 %d개, 한 번에 %d개(= SM %d x %d)\n",
               c.threads, c.smem / 1024, per, per * sms, sms, per);
    }

    // ② 블록 수를 늘리면 시간이 계단처럼 는다(웨이브)
    int per; CHECK(cudaOccupancyMaxActiveBlocksPerMultiprocessor(&per, spin, 256, 0));
    int wave = per * sms;
    const unsigned long long MS = 1000000;
    spin<<<wave, 256>>>(MS, rec); CHECK(cudaDeviceSynchronize());       // 미리 한 번
    printf("\n② 블록마다 1ms 도는 커널, 블록당 스레드 256(한 번에 %d개)\n", wave);
    int counts[] = {1, wave / 2, wave, wave + 1, wave * 3 / 2, wave * 2, wave * 2 + 1, wave * 3};
    for (int b : counts) {
        spin<<<b, 256>>>(MS, rec); CHECK(cudaDeviceSynchronize());
        printf("  블록 %5d개 (%.2f 웨이브)  ->  %6.2f ms\n", b, (double)b / wave, span_ms(b));
    }

    // ③ 블록이 어느 SM 에 갔나
    printf("\n③ 블록 %d개(SM 수와 같음)를 띄웠을 때 SM 별 블록 수\n", sms);
    spin<<<sms, 256>>>(MS, rec); CHECK(cudaDeviceSynchronize()); fetch(sms);
    {
        std::vector<int> cnt(256, 0);
        for (int i = 0; i < sms; i++) cnt[h[i].sm]++;
        int used = 0, mx = 0; for (int c : cnt) { used += c > 0; mx = std::max(mx, c); }
        printf("  쓴 SM %d개 / %d개, 한 SM 에 가장 많이 간 블록 %d개\n", used, sms, mx);
        printf("  블록 0~7 이 간 SM:");
        for (int i = 0; i < 8; i++) printf(" %u", h[i].sm);
        printf("\n");
    }

    // ④ 작은 커널 둘: 같은 스트림 vs 다른 스트림
    printf("\n④ 블록 %d개짜리 5ms 커널 둘\n", sms / 2);
    cudaStream_t s1, s2; CHECK(cudaStreamCreate(&s1)); CHECK(cudaStreamCreate(&s2));
    int half = sms / 2;
    for (int diff = 0; diff < 2; diff++) {
        spin<<<half, 256, 0, s1>>>(5 * MS, rec);
        spin<<<half, 256, 0, diff ? s2 : s1>>>(5 * MS, rec + half);
        CHECK(cudaDeviceSynchronize());
        unsigned long long a1, b1, a2, b2;
        span_ms(half, &a1, &b1);
        CHECK(cudaMemcpy(h.data(), rec + half, half * sizeof(Rec), cudaMemcpyDeviceToHost));
        a2 = ~0ull; b2 = 0;
        for (int i = 0; i < half; i++) { a2 = std::min(a2, h[i].start); b2 = std::max(b2, h[i].end); }
        printf("  %s  커널1 %.1f~%.1f ms  커널2 %.1f~%.1f ms  전체 %.1f ms\n",
               diff ? "다른 스트림" : "같은 스트림",
               0.0, (b1 - a1) / 1e6, ((long long)a2 - (long long)a1) / 1e6, ((long long)b2 - (long long)a1) / 1e6,
               (std::max(b1, b2) - std::min(a1, a2)) / 1e6);
    }

    // ⑤ 우선순위: 긴 커널이 GPU 를 꽉 채운 뒤에 짧은 커널을 넣는다
    int lo, hi; CHECK(cudaDeviceGetStreamPriorityRange(&lo, &hi));
    printf("\n⑤ 스트림 우선순위 (낮음 %d, 높음 %d). 큰 커널: 블록 %d개 x 2ms(4 웨이브), 작은 커널: 블록 %d개 x 0.2ms\n",
           lo, hi, wave * 4, sms);
    cudaStream_t big, small;
    CHECK(cudaStreamCreateWithPriority(&big, cudaStreamNonBlocking, lo));
    for (int useHi = 0; useHi < 2; useHi++) {
        CHECK(cudaStreamCreateWithPriority(&small, cudaStreamNonBlocking, useHi ? hi : lo));
        Rec *r2 = rec + wave * 4;
        spin<<<wave * 4, 256, 0, big>>>(2 * MS, rec);
        std::this_thread::sleep_for(std::chrono::microseconds(500));   // 큰 커널이 먼저 자리 잡게
        spin<<<sms, 256, 0, small>>>(MS / 5, r2);
        CHECK(cudaDeviceSynchronize());
        unsigned long long a1, b1;
        span_ms(wave * 4, &a1, &b1);
        CHECK(cudaMemcpy(h.data(), r2, sms * sizeof(Rec), cudaMemcpyDeviceToHost));
        unsigned long long a2 = ~0ull, b2 = 0;
        for (int i = 0; i < sms; i++) { a2 = std::min(a2, h[i].start); b2 = std::max(b2, h[i].end); }
        printf("  작은 커널 우선순위 %-4s  큰 커널 0~%.1f ms,  작은 커널 %.1f~%.1f ms\n",
               useHi ? "높음" : "같음", (b1 - a1) / 1e6, (a2 - a1) / 1e6, (b2 - a1) / 1e6);
        cudaStreamDestroy(small);
    }
    cudaFree(rec);
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o sched sched.cu
cuda ./sched
```

전체가 1초 안쪽으로 끝나고, GPU 메모리는 몇 MB 만 쓴다.

코드에서 볼 곳:

| 줄 | 왜 |
|---|---|
| `asm volatile("mov.u64 %0, %%globaltimer;" ...)` | CUDA C++ 에 따로 함수가 없는 특별한 값은 이렇게 PTX(GPU 어셈블리) 한 줄로 읽는다 |
| `while (now_ns() - t0 < dur) { }` | 계산 대신 시계를 보며 돈다. 블록 하나가 **정확히 dur 동안** SM 자리를 차지한다 |
| `cudaOccupancyMaxActiveBlocksPerMultiprocessor` | "이 커널을 이 블록 크기로 띄우면 SM 하나에 몇 개 올라가나"를 드라이버에게 묻는다 |
| `cudaStreamCreateWithPriority` | 우선순위가 있는 스트림. **숫자가 작을수록 높다**(0 이 보통, -5 가 가장 높음) |
| `sleep_for(500us)` | 큰 커널이 GPU 를 다 채운 **뒤에** 작은 커널을 넣으려고 잠깐 쉰다 |

### 결과

A30:

```text
NVIDIA A30  SM 56개  SM 당 최대 스레드 2048  SM 당 최대 블록 32  SM 당 공유 메모리 164 KiB

① SM 하나에 동시에 올라가는 블록 수
  블록당 스레드  256, 공유 메모리  0 KiB  ->  SM 당 8개, 한 번에 448개(= SM 56 x 8)
  블록당 스레드 1024, 공유 메모리  0 KiB  ->  SM 당 2개, 한 번에 112개(= SM 56 x 2)
  블록당 스레드  256, 공유 메모리 48 KiB  ->  SM 당 3개, 한 번에 168개(= SM 56 x 3)

② 블록마다 1ms 도는 커널, 블록당 스레드 256(한 번에 448개)
  블록     1개 (0.00 웨이브)  ->    1.00 ms
  블록   224개 (0.50 웨이브)  ->    1.00 ms
  블록   448개 (1.00 웨이브)  ->    1.00 ms
  블록   449개 (1.00 웨이브)  ->    2.00 ms
  블록   672개 (1.50 웨이브)  ->    2.00 ms
  블록   896개 (2.00 웨이브)  ->    2.00 ms
  블록   897개 (2.00 웨이브)  ->    3.00 ms
  블록  1344개 (3.00 웨이브)  ->    3.00 ms

③ 블록 56개(SM 수와 같음)를 띄웠을 때 SM 별 블록 수
  쓴 SM 56개 / 56개, 한 SM 에 가장 많이 간 블록 1개
  블록 0~7 이 간 SM: 0 2 4 6 8 10 12 14

④ 블록 28개짜리 5ms 커널 둘
  같은 스트림  커널1 0.0~5.0 ms  커널2 5.0~10.0 ms  전체 10.0 ms
  다른 스트림  커널1 0.0~5.0 ms  커널2 0.0~5.0 ms  전체 5.0 ms

⑤ 스트림 우선순위 (낮음 0, 높음 -5). 큰 커널: 블록 1792개 x 2ms(4 웨이브), 작은 커널: 블록 56개 x 0.2ms
  작은 커널 우선순위 같음  큰 커널 0~8.0 ms,  작은 커널 8.0~8.2 ms
  작은 커널 우선순위 높음  큰 커널 0~8.2 ms,  작은 커널 2.0~2.2 ms
```

RTX 5080(WSL2):

```text
NVIDIA GeForce RTX 5080  SM 84개  SM 당 최대 스레드 1536  SM 당 최대 블록 24  SM 당 공유 메모리 100 KiB

① SM 하나에 동시에 올라가는 블록 수
  블록당 스레드  256, 공유 메모리  0 KiB  ->  SM 당 6개, 한 번에 504개(= SM 84 x 6)
  블록당 스레드 1024, 공유 메모리  0 KiB  ->  SM 당 1개, 한 번에 84개(= SM 84 x 1)
  블록당 스레드  256, 공유 메모리 48 KiB  ->  SM 당 2개, 한 번에 168개(= SM 84 x 2)

② 블록마다 1ms 도는 커널, 블록당 스레드 256(한 번에 504개)
  블록     1개 (0.00 웨이브)  ->    1.00 ms
  블록   252개 (0.50 웨이브)  ->    1.00 ms
  블록   504개 (1.00 웨이브)  ->    1.00 ms
  블록   505개 (1.00 웨이브)  ->    2.00 ms
  블록   756개 (1.50 웨이브)  ->    2.00 ms
  블록  1008개 (2.00 웨이브)  ->    2.00 ms
  블록  1009개 (2.00 웨이브)  ->    3.00 ms
  블록  1512개 (3.00 웨이브)  ->    3.00 ms

③ 블록 84개(SM 수와 같음)를 띄웠을 때 SM 별 블록 수
  쓴 SM 84개 / 84개, 한 SM 에 가장 많이 간 블록 1개
  블록 0~7 이 간 SM: 0 1 14 15 28 29 42 43

④ 블록 42개짜리 5ms 커널 둘
  같은 스트림  커널1 0.0~5.0 ms  커널2 5.0~10.0 ms  전체 10.0 ms
  다른 스트림  커널1 0.0~5.0 ms  커널2 0.0~5.0 ms  전체 5.0 ms

⑤ 스트림 우선순위 (낮음 0, 높음 -5). 큰 커널: 블록 2016개 x 2ms(4 웨이브), 작은 커널: 블록 84개 x 0.2ms
  작은 커널 우선순위 같음  큰 커널 0~8.0 ms,  작은 커널 8.0~8.2 ms
  작은 커널 우선순위 높음  큰 커널 0~8.2 ms,  작은 커널 2.0~2.2 ms
```

> **이렇게 나오면 맞다**: ②에서 블록 수가 "한 번에 올라가는 수"를 **하나만 넘어도** 시간이 1ms 씩 뛴다. ④에서 같은 스트림은 10ms, 다른 스트림은 5ms. ⑤에서 우선순위가 높을 때 작은 커널이 훨씬 일찍 시작한다. 시계로 도는 커널이라 숫자는 여러 번 돌려도 거의 같다(필자도 두 GPU 에서 각각 두 번 돌려 같은 값이 나왔다).
{: .prompt-info }

## 4. 읽기

### ① SM 하나에 몇 개 올라가나: 점유율

블록은 SM 에 올라갈 때 자리를 차지한다. SM 하나의 자리는 여러 가지로 정해져 있고, **가장 먼저 바닥나는 것**이 SM 당 블록 수를 정한다.

| 자리 | A30 | RTX 5080 | 블록 256스레드 기준으로 몇 개 들어가나(A30 / 5080) |
|---|---|---|---|
| 스레드 | 2,048 | 1,536 | 8 / 6 |
| 블록 | 32 | 24 | 32 / 24 |
| 공유 메모리 | 164 KiB | 100 KiB | 블록이 48 KiB 를 쓰면 3 / 2 |
| 레지스터 | 64K 개 | 64K 개 | 스레드가 레지스터를 많이 쓰면 줄어든다 |

- 256스레드 블록은 **스레드 수**가 먼저 바닥나서 A30 8개, 5080 6개
- 1024스레드 블록은 A30 은 2개, 5080 은 **1개**. 5080 은 SM 당 1,536 스레드라 1,024 블록 두 개가 안 들어간다. 1024 짜리 블록 하나를 올리면 512 스레드 몫이 빈다
- 공유 메모리를 블록마다 48 KiB 쓰면 **공유 메모리**가 먼저 바닥나서 A30 3개, 5080 2개

SM 이 받을 수 있는 최대 스레드 중 실제로 올라간 비율을 **점유율(occupancy)** 이라고 한다. 5080 에서 1024 블록은 1,024 ÷ 1,536 = 67% 다. [1편]({% post_url 2026-12-09-gpu-basics-anatomy %})에서 본 것처럼 SM 은 워프를 많이 올려 둬야 기다림을 숨길 수 있으니, 점유율이 너무 낮으면 손해다. 다만 점유율이 높을수록 늘 빠른 건 아니다(레지스터 · 공유 메모리를 넉넉히 쓰는 대신 점유율을 낮추는 게 나은 커널도 많다). [Best Practices Guide 의 점유율](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#occupancy) 장이 이 균형을 설명한다.

> 같은 코드라도 **GPU 가 바뀌면 SM 당 블록 수가 바뀐다.** 블록 크기를 숫자로 박아 두기보다 `cudaOccupancyMaxActiveBlocksPerMultiprocessor` 나 `cudaOccupancyMaxPotentialBlockSize` 로 물어보고 정하면 GPU 가 바뀌어도 맞춰진다.
{: .prompt-tip }

### ② 시간은 계단으로 는다: 웨이브

"한 번에 올라가는 블록 수"(A30 448, 5080 504)를 **웨이브**(wave)라고 부른다. 결과를 보면

- 블록 1개도, 448개도 **1ms** 다. 자리가 남으면 일이 적어도 시간은 그대로다
- 블록 **449개**는 **2ms** 다. 448개가 먼저 올라가 1ms 돌고, 남은 1개가 그다음에 혼자 1ms 돈다. 두 번째 1ms 동안 SM 55개는 논다
- 시간이 블록 수에 비례하지 않고 **웨이브 수를 올림한 값**에 비례한다

이 "마지막 웨이브가 조금만 차서 GPU 가 노는" 현상을 **웨이브 꼬리**(tail effect) 또는 웨이브 양자화라고 한다. 블록이 1,000 개쯤 되는 커널에서 1.01 웨이브와 1.0 웨이브는 시간이 거의 두 배 차이 날 수 있다. 블록이 수십 웨이브 넘게 많으면 꼬리의 영향은 작아진다.

실제 커널은 블록마다 시간이 조금씩 달라서 이렇게 깔끔한 계단은 아니다. 하지만 블록 수를 정할 때 **SM 수 × SM 당 블록 수의 배수**를 의식하면 GPU 를 덜 놀린다.

### ③ 블록은 SM 에 퍼져서 올라간다

SM 수만큼(A30 56개, 5080 84개) 블록을 띄웠더니 **SM 마다 정확히 1개씩** 갔다. 앞의 SM 부터 꽉 채우지 않고 **퍼뜨린다.**

블록 0 ~ 7 이 간 SM 번호가 재미있다.

- A30: 0, 2, 4, 6, 8, 10, 12, 14 — 하나씩 건너뛴다
- 5080: 0, 1, 14, 15, 28, 29, 42, 43 — 두 개씩, 14 칸씩 건너뛴다

SM 은 몇 개씩 묶여(TPC, 그 위에 GPC) 배치돼 있다. 번호가 이렇게 뛰는 건 묶음 사이에 고르게 나누려는 것으로 보인다. 다만 정확한 규칙은 공개 문서에 없어서 **추측**이다. 중요한 건 이것이다. **블록이 어느 SM 에 갈지, 어떤 순서로 돌지는 정해져 있지 않다.** 그래서 CUDA 는 블록끼리 서로의 순서에 기대는 코드를 짜지 말라고 한다(블록이 언제 · 어디서 돌든 결과가 같아야 한다).

### ④ 다른 스트림의 커널은 SM 을 나눠 쓴다

블록 28개(A30, SM 의 절반)짜리 5ms 커널 두 개를

- **같은 스트림**에 넣으면 0 ~ 5ms, 5 ~ 10ms. 줄을 선다
- **다른 스트림**에 넣으면 둘 다 0 ~ 5ms. **동시에** 돈다

커널 하나가 GPU 를 다 못 채우면, 다른 스트림의 커널이 남는 SM 에 올라간다. [5편]({% post_url 2026-12-14-gpu-basics-streams %})에서 본 `concurrentKernels 1` 이 이 기능이다. 반대로 커널 하나가 GPU 를 다 채우고 있으면(웨이브 여러 개) 다른 스트림의 커널은 **자리가 날 때까지** 기다린다. 그게 ⑤다.

### ⑤ 우선순위: 끼어들지만, 돌던 블록을 내리지는 않는다

큰 커널(4 웨이브, 블록 하나 2ms)이 GPU 를 다 채운 뒤에 작은 커널을 넣었다.

| 작은 커널의 스트림 | 작은 커널이 시작한 때 | 무슨 일 |
|---|---|---|
| 우선순위 같음 | **8.0ms** | 큰 커널의 블록이 **전부** 올라간 뒤(4 웨이브 다 끝난 뒤)에야 자리를 받았다 |
| 우선순위 높음 | **2.0ms** | 첫 웨이브 블록들이 끝나 자리가 나자마자, 큰 커널의 다음 블록보다 **먼저** 올라갔다 |

우선순위가 높아도 **0ms 에 바로 시작하지는 못했다.** 이미 돌고 있는 큰 커널의 블록(2ms 짜리)을 내리지 않고, 끝나기를 기다렸다. 우선순위는 "다음에 빈 자리에 누구를 올릴까"를 정할 뿐이다. 공식 문서에도 "스트림 우선순위는 **이미 돌고 있는 일을 선점하지 않는다**"고 적혀 있다([Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html#stream-prioritization)).

그래서 우선순위로 얻는 이득은 **큰 커널의 블록 하나가 얼마나 긴가**에 달렸다. 블록이 2ms 면 최대 2ms 기다린다. 블록 하나가 1초 도는 커널 뒤라면 우선순위가 높아도 1초를 기다린다.

> 지연이 중요한 일(예: 사람 요청에 답하는 추론)과 처리량이 중요한 일(예: 배치 작업)을 **한 프로그램 안에서** 같이 돌린다면, 급한 쪽을 높은 우선순위 스트림에 넣는다. 그리고 큰 쪽 커널의 **블록 하나가 오래 걸리지 않게** 쪼개 두면 급한 일이 끼어들 틈이 자주 생긴다.
{: .prompt-tip }

## 5. 다른 프로그램끼리: 시간 조각과 선점

여기까지는 **한 프로그램(한 컨텍스트) 안**의 이야기였다. 프로그램이 둘이면 컨텍스트도 둘이다. 이때는 다르게 움직인다.

두 역할을 하는 프로그램 하나를 만든다.

| 역할 | 하는 일 |
|---|---|
| `hog` | 모든 SM 을 꽉 채우는 커널 하나. 혼자 돌면 약 4초 걸리는 계산을 한다(블록 하나도 약 4초 동안 안 끝난다) |
| `probe` | 블록 1개짜리 20us 커널을 띄우고 끝나기를 기다리는 걸 2초 동안 반복하면서, 한 번에 걸린 시간을 잰다 |

⑤ 처럼 생각하면, `hog` 의 블록이 4초 동안 자리를 안 비우니 `probe` 는 4초를 기다려야 한다. 실제로 그런지 본다.

```bash
cat > preempt.cu <<'EOF'
#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <chrono>
#include <vector>
#include <algorithm>

#define CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
    printf("CUDA 오류 %s:%d: %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

__device__ unsigned long long now_ns()
{
    unsigned long long t; asm volatile("mov.u64 %0, %%globaltimer;" : "=l"(t)); return t;
}
__global__ void spin(unsigned long long dur)
{
    unsigned long long t0 = now_ns();
    while (now_ns() - t0 < dur) { }
}

// 정해진 양의 계산(시계와 상관없이 일의 양이 같다)
__global__ void work(long long iters, float *out)
{
    float a = threadIdx.x;
    for (long long j = 0; j < iters; j++) a = a * 0.999f + 0.001f;
    if (a == 12345.f) out[0] = a;           // 컴파일러가 계산을 지우지 않게
}

using clk = std::chrono::steady_clock;
double ms_since(clk::time_point t) { return std::chrono::duration<double, std::milli>(clk::now() - t).count(); }

int main(int argc, char **argv)
{
    if (argc < 3) { printf("쓰는 법: %s hog 초 | probe 초\n", argv[0]); return 1; }
    double sec = atof(argv[2]);
    CHECK(cudaFree(0));
    if (!strcmp(argv[1], "hog")) {
        // GPU 를 꽉 채우는 커널 하나: 모든 SM 에 블록을 가득 올리고, 혼자 돌면 sec 초 걸릴 만큼 계산한다
        int sms, per;
        CHECK(cudaDeviceGetAttribute(&sms, cudaDevAttrMultiProcessorCount, 0));
        CHECK(cudaOccupancyMaxActiveBlocksPerMultiprocessor(&per, work, 256, 0));
        float *out; CHECK(cudaMalloc(&out, 4));
        // 0.2초짜리 계산량을 찾아서, sec 초 걸릴 만큼으로 늘린다
        long long it = 1 << 20;
        clk::time_point t;
        for (int r = 0; r < 3; r++) {         // 세 번 고쳐 가며 0.2초짜리로 맞춘다(처음엔 GPU 클럭이 낮다)
            t = clk::now();
            work<<<sms * per, 256>>>(it, out); CHECK(cudaDeviceSynchronize());
            it = (long long)(it * 200 / ms_since(t));
        }
        it = (long long)(it * sec * 5);
        t = clk::now();
        work<<<sms * per, 256>>>(it, out);
        CHECK(cudaDeviceSynchronize());
        printf("[hog]   블록 %d개가 GPU 를 꽉 채우는 커널(혼자면 약 %.0f초 분량), 실제로 걸린 시간 %.2f초\n", sms * per, sec, ms_since(t) / 1000);
    } else {
        // 아주 짧은 커널(블록 1개, 20us)을 띄우고 끝나기를 기다리는 데 걸린 시간을 계속 잰다
        spin<<<1, 32>>>(20000); CHECK(cudaDeviceSynchronize());
        std::vector<double> v;
        auto start = clk::now();
        while (ms_since(start) < sec * 1000) {
            auto t = clk::now();
            spin<<<1, 32>>>(20000);
            CHECK(cudaDeviceSynchronize());
            v.push_back(ms_since(t));
        }
        std::sort(v.begin(), v.end());
        printf("[probe] %zu번 잼  p50 %.3f ms  p90 %.3f ms  p99 %.3f ms  최대 %.3f ms\n",
               v.size(), v[v.size() / 2], v[v.size() * 9 / 10], v[v.size() * 99 / 100], v.back());
    }
    return 0;
}
EOF
cuda nvcc -O2 -gencode arch=compute_80,code=sm_80 -gencode arch=compute_120,code=sm_120 -o preempt preempt.cu
cuda ./preempt probe 2                          # probe 혼자
cuda ./preempt hog 4                            # hog 혼자
cuda ./preempt hog 4 &                          # hog 를 뒤에서 돌리고
sleep 2; cuda ./preempt probe 2; wait           # 2초 뒤에 probe 를 같이 돌린다
```

`cuda` 를 두 번 부르면 컨테이너가 두 개 뜬다. 프로세스가 둘이니 **컨텍스트도 둘**이다. `sleep 2` 는 `hog` 컨테이너가 뜨고 계산량을 맞추는(약 1초) 동안 기다리는 것이다.

A30:

```text
[probe] 75345번 잼  p50 0.026 ms  p90 0.027 ms  p99 0.028 ms  최대 2.558 ms
[hog]   블록 448개가 GPU 를 꽉 채우는 커널(혼자면 약 4초 분량), 실제로 걸린 시간 4.31초
[probe] 807번 잼  p50 2.426 ms  p90 2.595 ms  p99 4.668 ms  최대 4.680 ms
[hog]   블록 448개가 GPU 를 꽉 채우는 커널(혼자면 약 4초 분량), 실제로 걸린 시간 4.23초
```

RTX 5080(WSL2):

```text
[probe] 33047번 잼  p50 0.065 ms  p90 0.081 ms  p99 0.102 ms  최대 1.855 ms
[hog]   블록 504개가 GPU 를 꽉 채우는 커널(혼자면 약 4초 분량), 실제로 걸린 시간 4.05초
[probe] 1236번 잼  p50 1.944 ms  p90 2.142 ms  p99 4.054 ms  최대 5.227 ms
[hog]   블록 504개가 GPU 를 꽉 채우는 커널(혼자면 약 4초 분량), 실제로 걸린 시간 4.22초
```

(p50 은 가운데 값, p90 · p99 는 느린 쪽에서 10% · 1% 가 되는 값이다. 줄 순서는 화면에 찍힌 순서다. 같이 돌린 쪽은 `probe` 가 먼저 끝나서 먼저 찍혔다.)

> **이렇게 나오면 맞다**: `probe` 혼자일 때 p50 이 0.1ms 아래, `hog` 와 같이 돌 때 p50 이 **몇 ms** 다. 4초를 기다리지는 않는다.
{: .prompt-info }

### 읽기

- `probe` 혼자: 한 번에 **0.026ms**(A30) · 0.065ms(5080). 커널을 띄우고 기다리는 값([5편]({% post_url 2026-12-14-gpu-basics-streams %}) ⑤)에 20us 를 더한 정도다
- `hog` 와 같이: 한 번에 **2.4ms**(A30) · 1.9ms(5080). 100배쯤 늘었다. 그런데 `hog` 의 블록이 끝나는 4초를 기다리지는 **않았다**

`hog` 의 블록은 4초 동안 안 끝나는데, `probe` 는 2ms 남짓마다 한 번씩 돌았다. GPU 가 `hog` 의 블록을 **도중에 멈추고**, 그 상태(레지스터 · 공유 메모리 등)를 메모리에 저장해 두고, `probe` 의 커널을 돌린 뒤, `hog` 를 다시 이어서 돌렸다는 뜻이다. 이걸 **컴퓨트 선점**(compute preemption)이라고 한다. Pascal 세대부터 명령 하나 단위로 멈출 수 있게 됐다([Pascal 백서](https://images.nvidia.com/content/pdf/tesla/whitepaper/pascal-architecture-whitepaper.pdf)의 Compute Preemption).

GPU 는 컨텍스트가 여럿이면 **시간을 조각내어 번갈아** 준다. p50 이 2ms 대로 일정한 걸 보면, 두 GPU 모두 약 2ms 단위로 컨텍스트를 바꾸는 것으로 보인다. 이 길이는 실측에서 어림한 것이고, 필자는 이걸 정해 둔 공식 문서를 찾지 못했다. p99 가 4ms 대인 건 가끔 조각 두 개를 기다렸다는 뜻으로 보인다.

`hog` 쪽 시간은 같이 돌 때 4.2 ~ 4.3초였다. 그런데 혼자일 때도 4.0 ~ 4.3초 사이로 오갔다(계산량을 0.2초짜리로 재서 20배 늘리는 방식이라, 맞추는 데 오차가 있다). 그래서 이 실험만으로는 **`hog` 가 얼마나 손해를 봤는지 말할 수 없다.** 이건 7편에서 제대로 잰다.

### 같은 컨텍스트 vs 다른 컨텍스트

| | 같은 컨텍스트, 다른 스트림(4장 ⑤) | 다른 컨텍스트(이번 장) |
|---|---|---|
| SM 을 **동시에** 나눠 쓰나 | 쓴다(④). 남는 SM 에 다른 커널이 올라간다 | 기본은 **번갈아** 쓴다. 한 순간에는 한 컨텍스트의 일만 돈다 |
| 급한 일이 끼어드는 방법 | 우선순위. 돌던 블록이 **끝나야** 자리가 난다 | 시간 조각이 끝나면 **돌던 블록을 멈추고** 바꾼다 |
| 기다리는 시간 | 블록 하나의 길이(이 글에서 2ms) | 시간 조각 하나(이 글에서 약 2ms) |
| 바꾸는 값 | 거의 없다 | 상태를 저장 · 복원한다 |

"한 순간에는 한 컨텍스트만"이라서, 작은 일을 하는 프로그램 여러 개가 GPU 를 같이 쓰면 **각자 GPU 를 다 못 채우는데도 번갈아 쓰느라** 손해를 본다. 이걸 풀려고 여러 프로그램의 일을 한 컨텍스트처럼 모아 주는 것이 **MPS**([공식 문서](https://docs.nvidia.com/deploy/mps/index.html))이고, 아예 GPU 를 칸막이로 나누는 것이 **MIG** 다. [AI 인프라 기초 5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %})에서 쿠버네티스 time-slicing 으로 파드 4개가 GPU 하나를 나눠 쓸 때 각자 느려진 것도, 바로 이 시간 조각 번갈아 쓰기다.

## 6. 실전에서 쓰기

| 상황 | 할 것 |
|---|---|
| 블록 수를 정할 때 | SM 수 × SM 당 블록 수(점유율 API 로 묻기)를 의식한다. 1 웨이브를 살짝 넘기면 시간이 두 배가 될 수 있다 |
| 블록 크기를 정할 때 | 점유율 API 에 맡기거나, GPU 마다 SM 당 최대 스레드(2,048 / 1,536)를 확인한다. 5080 에서 1024 블록은 SM 에 1개뿐이다 |
| 작은 커널 여러 개 | 다른 스트림에 넣으면 SM 을 나눠 쓴다 |
| 급한 일과 큰 일을 한 프로그램에서 | 급한 쪽을 높은 우선순위 스트림에. 큰 쪽 블록을 짧게 쪼갠다 |
| 여러 프로그램이 GPU 하나를 쓸 때 | 기본은 약 2ms 시간 조각으로 번갈아 쓴다. 지연이 중요한 프로그램은 다른 프로그램 옆에서 **ms 단위**로 늦어질 수 있다 |

쿠버네티스에 대 보면, [심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %})의 선점은 우선순위 낮은 파드를 **지우고** 자리를 만든다. GPU 의 컴퓨트 선점은 돌던 일을 **잠시 내려 두었다가 이어서** 돌린다. 리눅스 CPU 스케줄러가 프로세스를 시간 조각으로 번갈아 돌리는 것([심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %})의 CPU 몫 나누기 아래에서 도는 그것)에 더 가깝다.

## 7. 끝정리

```bash
cd ~/cuda-lab && rm -f sched preempt
```

`hog` 를 뒤에서 돌리다 멈췄다면 `docker ps` 로 남은 컨테이너가 없는지 본다(`--rm` 이라 끝나면 저절로 지워진다). 다 끝낼 거면 `cd ~ && rm -rf ~/cuda-lab`, 이미지는 `docker rmi nvidia/cuda:13.2.0-devel-ubuntu24.04`.

## 8. 정리

| 질문 | 답 |
|---|---|
| SM 하나에 블록이 몇 개 올라가나? | 스레드 · 블록 · 공유 메모리 · 레지스터 중 먼저 바닥나는 것이 정한다. 256스레드 블록은 A30 8개, 5080 6개 |
| 한 웨이브란? | SM 수 × SM 당 블록 수. A30 448, 5080 504(256스레드 기준) |
| 블록 수와 시간은? | 웨이브 수를 올림한 만큼. 448개 1ms, 449개 2ms |
| 블록은 어느 SM 에? | 퍼져서 올라간다. 순서는 정해져 있지 않다 |
| 다른 스트림의 커널은? | 남는 SM 이 있으면 동시에. 10ms → 5ms |
| 스트림 우선순위는? | 빈 자리에 먼저 올라간다. 돌던 블록은 내리지 않는다(8ms → 2ms) |
| 다른 프로그램끼리는? | 약 2ms 시간 조각으로 번갈아. 돌던 블록을 멈추고 바꾼다(컴퓨트 선점). 짧은 커널 0.026 → 2.4ms |

## 다음 편

5장에서 프로그램 둘이 GPU 를 "번갈아" 쓰는 걸 맛만 봤다. 7편에서는 GPU 를 나눠 쓰는 세 방법 **time-slicing · MPS · MIG** 가 안에서 어떻게 다른지, 같은 일을 셋으로 나눠 돌려 지연과 처리량을 비교한다.

## 참고

- [NVIDIA — CUDA Programming Guide: 비동기 실행(스트림 우선순위)](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/asynchronous-execution.html#stream-prioritization)
- [NVIDIA — CUDA C++ Best Practices Guide: 점유율](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#occupancy)
- [NVIDIA — PTX ISA: 특별 레지스터 %smid · %globaltimer](https://docs.nvidia.com/cuda/parallel-thread-execution/index.html#special-registers-globaltimer)
- [NVIDIA — Kepler GK110 아키텍처 백서(Hyper-Q)](https://www.nvidia.com/content/PDF/kepler/NVIDIA-Kepler-GK110-Architecture-Whitepaper.pdf)
- [NVIDIA — Pascal 아키텍처 백서(Compute Preemption)](https://images.nvidia.com/content/pdf/tesla/whitepaper/pascal-architecture-whitepaper.pdf)
- [NVIDIA — Multi-Process Service(MPS) 문서](https://docs.nvidia.com/deploy/mps/index.html)

{% include series.html %}
