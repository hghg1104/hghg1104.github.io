---
title: "GPU 기초 1 — GPU 한 장 뜯어보기: SM · CUDA 코어 · 텐서 코어 · 메모리, A30 과 RTX 5080 비교"
date: 2026-12-09 14:05:00 +0900
categories: [개발 도구 · 환경, GPU]
tags: [gpu, sm, cuda-core, tensor-core, warp, l2-cache, hbm, gddr7, a30, rtx-5080, compute-capability]
toc: true
series: GPU 기초
series_order: 1
image:
  path: /assets/img/posts/gpu-basics-anatomy.svg
  alt: GPU 한 장의 구조. GPU 는 SM 수십 개의 묶음이고, SM 하나 안에는 워프 스케줄러 4개와 CUDA 코어 · 텐서 코어 · 레지스터 · 공유 메모리가 있다. SM 들은 L2 캐시를 같이 쓰고, 그 바깥에 VRAM 이 있다
---

"RTX 5080 은 CUDA 코어가 10,752개다." [AI 인프라 기초 1편]({% post_url 2026-12-07-ai-infra-basics-accelerators %})에서 이 숫자를 "박사 24명 vs 학생 1만 명"으로 비유했다. 그런데 학생 1만 명이 정말 각자 따로 움직일까?

**아니다.** CUDA 코어는 혼자 움직이는 일꾼이 아니라, 32개씩 한 줄로 서서 **같은 구령에 맞춰** 움직이는 계산 칸이다. 그 줄들을 지휘하는 작업장이 따로 있다. 이 글은 그 구조를 하나씩 뜯어본다.

끝까지 읽으면 이런 질문에 답할 수 있다.

- SM 이 뭐고, CUDA 코어 · 텐서 코어와는 어떤 관계인가?
- GPU 안의 메모리는 왜 여러 층(레지스터 · 공유 메모리 · L2 · VRAM)인가?
- 데이터센터용 A30 과 게임용 RTX 5080 은 구조가 어떻게 다른가?
- 사양표 숫자(TFLOPS · GB/s)는 구조 숫자에서 어떻게 나오나?

전체 순서는 [0편 공부 지도]({% post_url 2026-12-09-gpu-basics-study-map %})에 있다.

> 이 글에는 "CUDA 코어"(하드웨어)와 "CUDA 드라이버"(소프트웨어)가 같이 나온다. 이름만 같고 다른 것이다. CUDA 가 처음이라면 [CUDA 가 대체 뭔데]({% post_url chat/2026-12-09-what-is-cuda %}) 에 정리해 두었다.
{: .prompt-tip }

## 1. 큰 그림: GPU 는 작업장(SM) 수십 개의 묶음

GPU 를 **큰 공장**이라고 하자.

![GPU 한 장의 구조: SM 수십 개 → SM 하나 안의 워프 스케줄러 · CUDA 코어 · 텐서 코어 · 레지스터 · 공유 메모리 → 모두가 같이 쓰는 L2 캐시 → 바깥의 VRAM](/assets/img/posts/gpu-basics-anatomy.svg){: w="960" h="504" }
_GPU = SM 여러 개 + 같이 쓰는 L2 + 바깥의 VRAM_

| 부품 | 공장 비유 | 하는 일 |
|---|---|---|
| **SM**(Streaming Multiprocessor) | 작업장 한 칸 | 계산을 실제로 하는 단위. GPU 성능은 대략 "SM 개수 × SM 하나의 힘"이다 |
| **워프 스케줄러** | 작업장의 반장 | 매 순간 "어느 32명 조(워프)에게 다음 명령을 줄까"를 고른다. SM 하나에 보통 4명 |
| **CUDA 코어** | 계산기 한 대 | 소수(FP32) 덧셈 · 곱셈 한 번씩을 한다 |
| **텐서 코어** | 행렬 곱 전용 기계 | 작은 행렬 곱셈을 한 번에 끝낸다. AI 계산은 대부분 여기서 한다 |
| **레지스터** | 작업자 개인 책상 | 가장 빠른 저장소. 스레드마다 따로 쓴다 |
| **공유 메모리 · L1** | 작업장 공용 선반 | 같은 작업장 안의 일꾼끼리 나눠 쓰는 빠른 저장소 |
| **L2 캐시** | 공장 안 창고 | 모든 SM 이 같이 쓰는 중간 크기 저장소 |
| **VRAM**(전역 메모리) | 공장 밖 큰 창고 | 가장 크지만 가장 멀다. 모델 가중치가 여기 있다 |

SM 이 몇 개 모여 **GPC**(Graphics Processing Cluster)라는 더 큰 묶음을 이루지만, 프로그램을 짤 때는 거의 신경 쓰지 않는다. 기억할 것은 **SM 이 기본 단위**라는 것 하나다.

### CUDA 코어는 왜 "혼자" 움직이지 않나

CPU 코어는 각자 자기 명령을 읽고 실행한다. GPU 는 다르다.

- 반장(워프 스케줄러)이 **명령 하나**를 고른다
- 그 명령을 **스레드 32개(워프)가 동시에** 실행한다. 각자 다른 숫자를 들고 같은 계산을 한다
- CUDA 코어는 그 32개 계산을 받아 처리하는 **계산 칸**이다

명령을 읽고 해석하는 비싼 회로를 32명이 같이 쓰니, 그만큼 칩 면적을 계산 칸에 더 쓸 수 있다. 이게 GPU 가 계산 칸을 1만 개씩 넣을 수 있는 이유다. 대신 **32명이 서로 다른 일을 하고 싶으면 손해**를 본다. 이건 [2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})에서 직접 재 본다.

> NVIDIA 는 이 방식을 **SIMT**(Single Instruction, Multiple Threads, 명령 하나를 스레드 여럿이)라고 부른다. "CUDA 코어"는 마케팅에 가까운 말이고, CPU 의 "코어"와 같은 뜻이 아니다.
{: .prompt-tip }

### 반장은 왜 기다리지 않나: 워프를 많이 올려 두는 이유

VRAM 에서 숫자를 가져오는 데는 수백 클럭이 걸린다. CPU 는 이 기다림을 큰 캐시와 똑똑한 예측으로 줄인다. GPU 는 다른 방법을 쓴다.

- SM 하나에 워프를 **수십 개** 올려 둔다(A30 은 SM 당 최대 64개)
- 한 워프가 메모리를 기다리면, 반장은 **바로 다른 워프**에게 명령을 준다
- 워프를 바꾸는 데 드는 비용이 거의 0이다. 워프마다 레지스터를 **미리 따로** 잡아 두기 때문이다

그래서 GPU 는 "일꾼을 아주 많이 띄워 놓고, 기다리는 애는 두고 다른 애를 돌린다." 일꾼이 너무 적으면 반장이 줄 일이 없어 SM 이 논다. 이 "얼마나 꽉 채웠나"를 **점유율(occupancy)** 이라고 하는데, 2편 실험에서 처음 맛보고 4편 · [6편]({% post_url 2026-12-14-gpu-basics-scheduling %})에서 다시 본다.

## 2. 메모리는 왜 여러 층인가

가까울수록 빠르고 작고, 멀수록 크고 느리다. 대략 이런 순서다.

| 층 | 누가 쓰나 | 크기(A30 기준) | 속도 감 |
|---|---|---|---|
| 레지스터 | 스레드 하나 | SM 당 256KiB | 가장 빠름 |
| 공유 메모리 · L1 | 블록 하나(같은 SM 안) | SM 당 최대 164KiB | 레지스터 다음 |
| L2 캐시 | GPU 전체 | 24MiB | 중간 |
| VRAM | GPU 전체 | 24GB | 가장 느림(그래도 초당 약 0.9TB) |
| CPU 메모리 | CPU · GPU 사이 PCIe 로 | 수백 GB | GPU 입장에선 아주 멂 |

여기서 짚을 점 두 가지.

- **레지스터 전체 크기가 L1 보다 크다.** 워프 수십 개를 동시에 올려 두려면 책상이 그만큼 많아야 하기 때문이다
- **공유 메모리는 프로그래머가 직접 쓰는 캐시**다. CPU 캐시는 알아서 채워지지만, 공유 메모리는 "이 숫자들을 선반에 올려 두자"를 코드로 쓴다. 3편에서 다룬다

## 3. 직접 해 보기: 내 GPU 의 구조 숫자 꺼내기

**필요한 것: NVIDIA 드라이버와 파이썬 3.** CUDA 툴킷은 필요 없다. 드라이버에 딸려 오는 `libcuda` 라이브러리에게 직접 물어본다. 아무것도 바꾸지 않는 읽기 전용 명령이다.

### ① nvidia-smi 로 볼 수 있는 것

```bash
nvidia-smi --query-gpu=name,compute_cap,clocks.max.sm,clocks.max.mem,memory.total,power.limit,ecc.mode.current,mig.mode.current --format=csv
```

A30 이 달린 서버에서는 이렇게 나왔다.

```text
name, compute_cap, clocks.max.sm [MHz], clocks.max.memory [MHz], memory.total [MiB], power.limit [W], ecc.mode.current, mig.mode.current
NVIDIA A30, 8.0, 1440 MHz, 1215 MHz, 24576 MiB, 165.00 W, Enabled, Disabled
```

내 PC(WSL2)의 RTX 5080 에서는 이렇다.

```text
name, compute_cap, clocks.max.sm [MHz], clocks.max.memory [MHz], memory.total [MiB], power.limit [W], ecc.mode.current, mig.mode.current
NVIDIA GeForce RTX 5080, 12.0, 3090 MHz, 15001 MHz, 16303 MiB, 360.00 W, [N/A], [N/A]
```

| 칸 | 뜻 |
|---|---|
| `compute_cap` | **연산 능력**(Compute Capability). GPU 세대 번호다. 8.0 = Ampere 데이터센터, 12.0 = Blackwell 게임용. 어떤 기능을 쓸 수 있는지가 이 번호로 정해진다(2편에서 컴파일할 때 쓴다) |
| `ecc.mode` | 메모리 오류 정정. 데이터센터 GPU 는 켜져 있고, 게임용은 없다(`N/A`) |
| `mig.mode` | GPU 를 하드웨어로 쪼개는 MIG. A30 은 지원하지만 꺼져 있고, 5080 은 지원하지 않는다 |

> **이렇게 나오면 맞다**: 내 GPU 이름과 숫자가 나온다. `[N/A]` 는 "그 기능이 없다"는 뜻이라 오류가 아니다. 드라이버 버전에 따라 고를 수 있는 칸 이름이 조금 다를 수 있다. 모르는 칸이라고 나오면 그 칸만 빼고 다시 친다.
{: .prompt-info }

그런데 **SM 개수**나 **공유 메모리 크기**는 nvidia-smi 에 안 나온다. 그건 드라이버에게 직접 물어야 한다.

### ② 드라이버에게 SM 개수 물어보기

아래 파일을 만든다.

```bash
cat > gpuinfo.py <<'EOF'
# gpuinfo.py — 드라이버(libcuda)에게 GPU 속 구조를 물어본다. CUDA 툴킷 없이 드라이버만 있으면 된다
import ctypes, ctypes.util

name = ctypes.util.find_library("cuda") or "libcuda.so.1"
cuda = ctypes.CDLL(name)

def check(r):
    if r != 0:
        raise SystemExit(f"CUDA 드라이버 호출 실패: 오류 번호 {r}")

check(cuda.cuInit(0))
dev = ctypes.c_int()
check(cuda.cuDeviceGet(ctypes.byref(dev), 0))

buf = ctypes.create_string_buffer(100)
check(cuda.cuDeviceGetName(buf, 100, dev))
mem = ctypes.c_size_t()
check(cuda.cuDeviceTotalMem_v2(ctypes.byref(mem), dev))

def attr(num):
    v = ctypes.c_int()
    check(cuda.cuDeviceGetAttribute(ctypes.byref(v), num, dev))
    return v.value

# 번호는 CUDA 드라이버 API 의 CUdevice_attribute 값
cc     = f"{attr(75)}.{attr(76)}"   # 연산 능력(compute capability)
sm     = attr(16)                   # SM 개수
warp   = attr(10)                   # 워프 크기
tpb    = attr(1)                    # 블록 하나의 최대 스레드
tpsm   = attr(39)                   # SM 하나에 동시에 올라가는 최대 스레드
regsm  = attr(82)                   # SM 하나의 레지스터 개수(32비트)
shmsm  = attr(81)                   # SM 하나의 공유 메모리(바이트)
l2     = attr(38)                   # L2 캐시(바이트)
clk    = attr(13)                   # 최대 코어 클럭(kHz)
mclk   = attr(36)                   # 메모리 클럭(kHz)
bus    = attr(37)                   # 메모리 버스 폭(비트)

print(f"이름                 : {buf.value.decode()}")
print(f"연산 능력(CC)        : {cc}")
print(f"SM 개수              : {sm}")
print(f"워프 크기            : {warp}")
print(f"블록당 최대 스레드   : {tpb}")
print(f"SM당 최대 스레드     : {tpsm}  (워프 {tpsm // warp}개)")
print(f"GPU 전체 동시 스레드 : {sm * tpsm:,}")
print(f"SM당 레지스터        : {regsm:,}개 ({regsm * 4 // 1024} KiB)")
print(f"SM당 공유 메모리     : {shmsm // 1024} KiB")
print(f"L2 캐시              : {l2 // 1024 // 1024} MiB")
print(f"최대 코어 클럭       : {clk // 1000} MHz")
print(f"메모리               : {mem.value / 1024**3:.1f} GiB, 버스 {bus}비트")
EOF
python3 gpuinfo.py
```

A30 서버:

```text
이름                 : NVIDIA A30
연산 능력(CC)        : 8.0
SM 개수              : 56
워프 크기            : 32
블록당 최대 스레드   : 1024
SM당 최대 스레드     : 2048  (워프 64개)
GPU 전체 동시 스레드 : 114,688
SM당 레지스터        : 65,536개 (256 KiB)
SM당 공유 메모리     : 164 KiB
L2 캐시              : 24 MiB
최대 코어 클럭       : 1440 MHz
메모리               : 23.6 GiB, 버스 3072비트
```

RTX 5080 (WSL2):

```text
이름                 : NVIDIA GeForce RTX 5080
연산 능력(CC)        : 12.0
SM 개수              : 84
워프 크기            : 32
블록당 최대 스레드   : 1024
SM당 최대 스레드     : 1536  (워프 48개)
GPU 전체 동시 스레드 : 129,024
SM당 레지스터        : 65,536개 (256 KiB)
SM당 공유 메모리     : 100 KiB
L2 캐시              : 64 MiB
최대 코어 클럭       : 2617 MHz
메모리               : 15.9 GiB, 버스 256비트
```

> **이렇게 나오면 맞다**: 내 GPU 이름 아래로 숫자 12줄이 나온다. `CUDA 드라이버 호출 실패: 오류 번호 100` 이 나오면 GPU 를 못 찾은 것이다(번호 100 = `CUDA_ERROR_NO_DEVICE`). `OSError: libcuda.so.1` 이 나오면 NVIDIA 드라이버가 없는 것이다. WSL2 에서는 Windows 쪽 드라이버가 `/usr/lib/wsl/lib/` 에 이 파일을 넣어 준다.
{: .prompt-info }

> 같은 5080 인데 nvidia-smi 의 `clocks.max.sm` 은 3090MHz, 드라이버가 알려 준 최대 클럭은 2617MHz 다. nvidia-smi 쪽은 **이 칩이 낼 수 있는 한계**, 드라이버 쪽은 **정해 둔 부스트 클럭**에 가깝다. 실제 클럭은 온도 · 전력에 따라 계속 바뀐다. 이게 시간을 잴 때 문제가 되는데, 10편에서 다룬다.
{: .prompt-tip }

### 끝정리

```bash
rm gpuinfo.py
```

## 4. 숫자로 나란히 놓기: A30 vs RTX 5080

위에서 꺼낸 숫자(실측)에 공식 사양(†)을 붙였다.

| | A30 | RTX 5080 |
|---|---|---|
| 세대 · 칩 | Ampere · GA100 † | Blackwell · GB203 † |
| 연산 능력 | 8.0 | 12.0 |
| SM 개수 | **56** | **84** |
| SM 당 FP32 CUDA 코어 | 64 † | 128 † |
| CUDA 코어 합계 | 3,584 | 10,752 |
| 텐서 코어 | 224개, 3세대 † | 336개, 5세대 † |
| 최대 코어 클럭 | 1,440MHz | 2,617MHz |
| SM 당 최대 스레드 | 2,048 (워프 64) | 1,536 (워프 48) |
| SM 당 공유 메모리 | 164KiB | 100KiB |
| L2 캐시 | 24MiB | **64MiB** |
| 메모리 | 24GB **HBM2**, 버스 3,072비트 | 16GB **GDDR7**, 버스 256비트 |
| 메모리 대역폭 | 933GB/s † | 960GB/s † |
| FP64(배정밀도) | FP32 의 절반 † | FP32 의 1/64 † |
| ECC · MIG | 있음 · 있음 | 없음 · 없음 |
| 전력 | 165W | 360W |

SM 당 CUDA 코어 수와 텐서 코어 수는 드라이버에게 물어볼 수 없다. 세대(연산 능력)마다 정해진 값이라 [CUDA 프로그래밍 가이드](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#arithmetic-instructions)의 표나 제품 백서에서 찾는다. 텐서 코어는 두 칩 다 SM 당 4개다(56 × 4 = 224, 84 × 4 = 336).

### 사양표 숫자는 구조 숫자에서 나온다

**FP32 계산 성능(TFLOPS)** 은 이렇게 계산한다. CUDA 코어 하나가 한 클럭에 곱하고 더하기(FMA)를 한 번 하고, 이걸 계산 2번으로 친다.

```text
코어 수 × 2 × 클럭

A30      3,584 × 2 × 1.440GHz ≈ 10.3 TFLOPS
RTX 5080 10,752 × 2 × 2.617GHz ≈ 56.3 TFLOPS   → A30 의 약 5.5배
```

**메모리 대역폭(GB/s)** 은 "버스 폭 × 1초에 보내는 횟수"다.

```text
A30      HBM2: 3,072비트 ÷ 8 × (1,215MHz × 2)  ≈ 933GB/s
RTX 5080 GDDR7: 256비트 ÷ 8 × 30Gbps(핀 하나당) = 960GB/s
```

HBM 은 **아주 넓은 길을 천천히**, GDDR7 은 **좁은 길을 아주 빠르게** 달려서 비슷한 대역폭을 낸다. HBM 은 칩 바로 옆에 메모리를 층층이 쌓아 붙이는 방식이라 비싸지만 넓은 버스를 만들 수 있다.

### 그래서 어느 쪽이 빠른가

**계산만 놓고 보면 5080 이 5배 넘게 빠르다. 메모리 대역폭은 거의 같다.** 그러면 실제로는 어떨까?

- 계산을 많이 하는 작업 → 5080 이 훨씬 빠를 것이다
- 메모리에서 숫자를 읽어 조금만 계산하는 작업 → 둘이 비슷할 것이다

[2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})에서 실제로 두 종류의 작업을 돌려 보면 **정말 이렇게 나온다**. 어떤 작업이 어느 쪽인지 판단하는 법(루프라인)은 4편에서 본다.

그럼 A30 은 왜 쓰나? 데이터센터 GPU 는 **속도 말고 다른 것**을 산다.

| A30 이 가진 것 | 왜 중요한가 |
|---|---|
| 24GB HBM, ECC | 큰 모델이 들어가고, 오래 돌려도 메모리 오류를 잡아 준다 |
| FP64 가 빠름 | 과학 계산(시뮬레이션)에 필요하다. AI 에는 거의 안 쓴다 |
| MIG | 한 장을 하드웨어로 최대 4조각 내서 여럿에게 **서로 간섭 없이** 줄 수 있다(7편) |
| 165W, 서버용 냉각 | 서버 한 대에 여러 장 꽂아 24시간 돌리게 만들어졌다 |
| 서버 드라이버 · 지원 | 데이터센터에서 쓰는 관리 기능(MPS 등)이 다 된다 |

5080 은 **한 사람이 빠르게 쓰기**에, A30 은 **여럿이 오래 안정적으로 쓰기**에 맞춰져 있다. 전력이 같은 일을 하는 데 얼마나 드는지는 [AI 인프라 기초 3편]({% post_url 2026-12-07-ai-infra-basics-power-energy %})에서 재는 법을 봤다.

## 5. 정리

| 질문 | 답 |
|---|---|
| GPU 의 기본 단위는? | **SM**. GPU = SM 수십 개 + 같이 쓰는 L2 + 바깥 VRAM |
| CUDA 코어는? | SM 안의 FP32 계산 칸. 혼자 움직이지 않고 32개(워프) 단위로 같은 명령을 한다 |
| 텐서 코어는? | 작은 행렬 곱 전용 회로. SM 당 4개. AI 계산의 대부분을 맡는다 |
| 워프를 왜 많이 올려 두나? | 메모리를 기다리는 워프 대신 다른 워프를 돌려서 SM 을 놀리지 않으려고 |
| 메모리가 왜 여러 층인가? | 가까울수록 빠르고 작다. 레지스터 → 공유 메모리 · L1 → L2 → VRAM |
| TFLOPS 는 어디서 나오나? | 코어 수 × 2 × 클럭 |
| 대역폭은? | 버스 폭 ÷ 8 × 전송 속도. HBM = 넓고 느리게, GDDR = 좁고 빠르게 |
| A30 vs 5080 | 계산은 5080 이 5배 넘게, 대역폭은 비슷. A30 은 메모리 · ECC · MIG · 안정성을 산다 |

## 다음 편

[2편]({% post_url 2026-12-09-gpu-basics-cuda-model %})에서는 이 구조 위에서 프로그램이 어떻게 도는지 본다. 여기서 본 SM · 워프는 하드웨어의 단위인데, 2편에서는 프로그래머가 일을 나누는 단위인 **그리드 · 블록**이 새로 나온다. 둘이 어떻게 짝이 맞는지 보고, CUDA 로 직접 커널을 짜서 스레드 1,600만 개를 띄우고, 블록 크기를 바꿔 보고, 워프 안에서 길이 갈리면 얼마나 느려지는지 두 GPU 에서 잰다.

## 참고

- [NVIDIA — CUDA C++ Programming Guide: Hardware Implementation(SIMT 구조)](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#hardware-implementation)
- [NVIDIA — CUDA C++ Programming Guide: 연산 능력별 사양표](https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#compute-capabilities)
- [NVIDIA — CUDA Driver API: cuDeviceGetAttribute](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__DEVICE.html)
- [NVIDIA — A30 Tensor Core GPU 제품 페이지 · 사양](https://www.nvidia.com/en-us/data-center/products/a30-gpu/)
- [NVIDIA — Ampere 아키텍처(A100) 백서](https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf)
- [NVIDIA — GeForce RTX 5080 사양](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5080/)
- [NVIDIA — nvidia-smi 문서](https://docs.nvidia.com/deploy/nvidia-smi/index.html)

{% include series.html %}
