---
title: "AI 인프라 기초 3 — 전력과 에너지: W 와 Wh, 장치 전력과 서버 전력, 직접 재 보기"
date: 2026-12-07 14:15:00 +0900
categories: [개발 도구 · 환경, AI 인프라]
tags: [power, energy, watt, watt-hour, nvidia-smi, nvml, ipmi, rapl, gpu, ai-infra]
toc: true
series: AI 인프라 기초
series_order: 3
image:
  path: /assets/img/posts/ai-infra-basics-power-energy.svg
  alt: 왼쪽은 1초마다 잰 전력 그래프 아래 넓이가 에너지라는 그림, 오른쪽은 서버 전체 전력 안에 GPU · CPU · 메모리 · 팬 · 전원 손실이 들어 있어서 서버 전력과 GPU 전력을 더하면 안 된다는 그림
---

"이 AI 작업을 돌리는 데 전기가 얼마나 들었나?"를 물으려면 먼저 **W(와트)** 와 **Wh(와트시)** 를 구분해야 합니다. 둘을 섞어 쓰면 숫자는 그럴듯한데 뜻은 틀린 결론이 나옵니다.
이번 편에서는 단위부터 차근차근 짚고, 내 PC 의 GPU 전력을 직접 재서 에너지로 바꿔 봅니다.

> 앞 편: [0편 공부 지도]({% post_url 2026-12-07-ai-infra-study-roadmap %}) · [1편 가속기]({% post_url 2026-12-07-ai-infra-basics-accelerators %}) · [2편 학습과 추론]({% post_url 2026-12-07-ai-infra-basics-inference-llm %}).
> 아래 출력은 내가 사용하고 있는 RTX 5080 PC(WSL2 우분투)에서 실제로 돌린 결과입니다.
{: .prompt-info }

![전력 그래프 아래 넓이가 에너지이고, 서버 전체 전력에는 GPU 가 이미 들어 있다](/assets/img/posts/ai-infra-basics-power-energy.svg){: w="960" h="504" }
_W 는 지금의 세기, 그 아래 넓이가 에너지. 어디서 쟀느냐에 따라 숫자의 뜻이 다르다_

## 1. W 와 Wh: 수도꼭지와 양동이

수도꼭지로 비유하면 쉽습니다.

| | 비유 | 단위 | 질문 |
|---|---|---|---|
| **전력** | 수도꼭지에서 **지금** 나오는 물의 세기 | W (와트) | "지금 얼마나 세게 쓰고 있나?" |
| **에너지** | 양동이에 **모인** 물의 양 | Wh (와트시), J (줄) | "지금까지 얼마나 썼나?" |

- 물을 세게 틀어도 1초만 틀면 양동이에 조금밖에 안 모입니다. 약하게 틀어도 하루 종일 틀면 많이 모입니다.
- 전기 요금은 양동이 쪽, 즉 **에너지(kWh)** 로 매깁니다. 고지서에 적힌 "사용량 350 kWh" 가 그것입니다.

### 단위 바꾸기

```
에너지(J)  = 전력(W) × 시간(초)
에너지(Wh) = 전력(W) × 시간(시간)
1 Wh  = 3,600 J          (1시간 = 3,600초)
1 kWh = 1,000 Wh
```

**예시 1:** GPU 가 300 W 로 2시간 돌았다면

- 300 W × 2 h = **600 Wh** = 0.6 kWh
- J 로 바꾸면 600 × 3,600 = **2,160,000 J**

**예시 2:** 전기 요금으로 바꾸기. kWh 단가를 **예시로** 150원이라 하면(실제 단가는 요금제 · 시간대마다 다릅니다)

- 0.6 kWh × 150원 = **90원**

J 와 Wh 는 같은 양을 다른 눈금으로 잰 것일 뿐입니다. 작은 양(요청 하나, 몇 초)은 J 로, 큰 양(몇 시간, 하루)은 Wh · kWh 로 쓰면 읽기 편합니다.

## 2. 전력은 계속 바뀐다: 재서 더하기

GPU 는 일을 시작하면 W 가 올라가고, 쉬면 내려갑니다. 그래서 "평균 300 W × 2시간"처럼 한 번에 곱할 수 있는 경우는 드뭅니다. 실제로는 **짧은 간격(예: 1초)마다 W 를 재서 더합니다.**

그래프로 보면 **W 선 아래의 넓이가 에너지**입니다(위 그림 왼쪽). 넓이는 이웃한 두 점을 이은 사다리꼴로 잘라 더하면 됩니다.

```
한 칸의 에너지(J) = (앞 점 W + 뒤 점 W) ÷ 2 × 두 점 사이 초
```

**예시 3:** 1초마다 잰 값이 100, 120, 180, 160 W 라면

| 구간 | 계산 | 에너지 |
|---|---|---|
| 0→1초 | (100 + 120) ÷ 2 × 1 | 110 J |
| 1→2초 | (120 + 180) ÷ 2 × 1 | 150 J |
| 2→3초 | (180 + 160) ÷ 2 × 1 | 170 J |
| **합** | | **430 J ≈ 0.12 Wh** |

재는 간격이 길면 그 사이에 잠깐 튄 전력을 놓칩니다. 몇 초 만에 끝나는 짧은 작업일수록 간격을 촘촘하게 잡아야 합니다.

## 3. 어디서 쟀나: 장치 전력과 서버 전력

같은 "전력"이라도 **어디에 계측기를 댔느냐**에 따라 숫자의 뜻이 다릅니다.

### 장치 전력: GPU 자체

- GPU 는 자기 전력을 스스로 재서 알려 줍니다. NVIDIA 는 **NVML** 이라는 라이브러리로 이 값을 내주고, `nvidia-smi` 가 그것을 보여 줍니다.
- 이 값은 **GPU 보드 하나**의 전력입니다. CPU, 메모리, 팬은 들어 있지 않습니다.
- 다른 가속기도 비슷하게 자기 전력을 알려 주는 도구가 있습니다(종류는 [1편]({% post_url 2026-12-07-ai-infra-basics-accelerators %}) 참고).
- CPU 는 인텔 · AMD 의 **RAPL** 이라는 기능으로 패키지 전력을 잽니다. 리눅스에서는 `/sys/class/powercap/intel-rapl:0/energy_uj` 같은 파일에 마이크로줄(µJ) 단위 누적값이 쌓입니다.

### 서버 전력: 콘센트 쪽에서 본 전체

- 서버가 벽에서 끌어 쓰는 **전체 입력 전력**입니다. GPU · CPU · 메모리 · 디스크 · 팬 · 메인보드에 **전원 장치(PSU) 손실**까지 다 들어 있습니다.
- 재는 방법은 세 가지가 흔합니다.
  - **스마트 PDU**: 랙에 꽂는 멀티탭인데, 콘센트마다 전력을 재서 네트워크로 알려 줍니다.
  - **IPMI(BMC)**: 서버 메인보드의 관리 칩이 전원 장치 값을 읽어 줍니다. `ipmitool dcmi power reading` 을 치면 지금 값(Instantaneous)과 최소 · 최대 · 평균이 W 로 나옵니다. 서버 기종에 따라 지원하지 않는 경우도 있습니다.
  - **콘센트 전력계**: 집에서 PC 하나를 재려면 이것이 가장 쉽습니다.

### 둘을 더하면 안 되는 이유

서버 전력 안에 GPU 전력이 **이미 들어 있습니다.** 서버 계측기가 520 W, GPU 가 300 W 를 보일 때 "합쳐서 820 W" 라고 하면 GPU 를 두 번 센 것입니다.

| 묻는 것 | 쓸 값 |
|---|---|
| "전기 요금이 얼마나 나오나", "서버를 몇 대 둘 수 있나" | **서버 전력** (콘센트 쪽) |
| "이 GPU 가 얼마나 바쁘게 일하나", "장치끼리 효율 비교" | **장치 전력** (NVML 등) |
| 둘 다 보고 싶다 | **따로 적는다.** 서버 − GPU 로 "나머지"를 어림할 수는 있지만 더하지는 않는다 |

## 4. 놀 때도 전기는 나간다

일을 하나도 안 해도 서버는 전기를 씁니다. 팬이 돌고, 메모리를 붙잡고 있고, GPU 도 깨어 있습니다. 이것을 **놀 때 전력(idle power)** 이라고 합니다. 바로 아래 실습에서도 아무 일 안 하는 GPU 가 약 29 W 를 썼습니다.

그래서 "빨리 끝내고 쉬기"와 "천천히 적게 쓰기" 중 어느 쪽이 나은지는 **놀 때 전력까지 넣어서** 따져야 합니다.

**예시 4:** 같은 일을 두 방식으로 끝낸다고 하자(숫자는 설명용 예시)

| | GPU 전력 | 걸린 시간 | GPU 에너지 | 서버 나머지 200 W 포함 |
|---|---|---|---|---|
| A: 세게, 빨리 | 300 W | 10분 | 50 Wh | (300 + 200) W × 10분 = **83 Wh** |
| B: 약하게, 오래 | 150 W | 25분 | 62.5 Wh | (150 + 200) W × 25분 = **146 Wh** |

- GPU 만 보면 B 가 W 는 절반인데 에너지는 더 많습니다. 시간이 2.5배 걸렸기 때문입니다.
- 서버 전체로 보면 차이가 더 커집니다. 기다리는 동안 나머지 부품이 계속 200 W 를 쓰기 때문입니다.
- 반대로 A 처럼 빨리 끝내도 서버를 **계속 켜 둔다면**, 남은 15분 동안의 놀 때 전력도 결국 나갑니다. "일을 몇 대에 몰아 담고 나머지 서버를 쉬게 할 수 있나"가 그래서 중요한 질문이 됩니다. 쿠버네티스 스케줄러가 노드에 점수를 매기는 방식([기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %}))이 전기와 이어지는 지점입니다.

## 5. 요청당 에너지: J/request, J/token

전체 Wh 만 보면 "일을 더 많이 해서 많이 쓴 것"인지 "비효율이라 많이 쓴 것"인지 알 수 없습니다. 그래서 **한 일의 양으로 나눈** 값도 함께 봅니다.

- **J/request:** 요청 하나를 처리하는 데 든 에너지
- **J/token:** LLM 이 토큰 하나를 만드는 데 든 에너지(토큰은 [2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %}) 참고)

**예시 5:** 50 Wh 를 써서 요청 1,000개를 처리했다면

- 50 Wh × 3,600 = 180,000 J
- 180,000 J ÷ 1,000 = **요청 하나당 180 J**

주의할 점이 두 가지 있습니다.

- **응답이 너무 느려졌다면 J/request 가 낮아도 소용없습니다.** 정해 둔 응답 시간 목표(SLO, 2편)를 지킨 경우끼리만 에너지를 비교해야 공정합니다.
- **나누는 에너지가 장치 전력인지 서버 전력인지 꼭 적습니다.** 같은 "180 J" 라도 뜻이 전혀 다릅니다.

## 6. 직접 재 보기: 내 GPU 의 전력

NVIDIA GPU 와 드라이버가 깔린 PC 면 따라 할 수 있습니다. WSL2 에서도 됩니다. 아래 명령은 **값을 읽기만** 하고 아무것도 바꾸지 않습니다.

### ① 어떤 전력 값을 읽을 수 있나

```bash
nvidia-smi --help-query-gpu | grep -i -A2 '"power.draw'
```

드라이버가 알려 주는 설명을 요약하면 이렇습니다.

- `power.draw`: 보드 전체 전력. **Ampere 이후 GPU 는 1초 평균**이고, 그 전 GPU 는 순간값입니다. 정확도는 **±5 W** 입니다.
- `power.draw.average` / `power.draw.instant`: 평균값과 순간값을 따로 고를 수 있습니다.
- `power.limit`: 지금 걸려 있는 상한(이 W 를 넘지 않게 GPU 가 스스로 속도를 줄임).

### ② 10초 동안 1초마다 보기

```bash
nvidia-smi --query-gpu=power.draw,power.limit,temperature.gpu,utilization.gpu --format=csv -l 1
```

`-l 1` 은 1초마다 다시 찍으라는 뜻입니다. 멈추려면 **Ctrl+C**. 아무 일도 안 시킨 상태에서 제 PC 의 결과입니다.

```
power.draw [W], power.limit [W], temperature.gpu, utilization.gpu [%]
29.33 W, 360.00 W, 30, 1 %
29.41 W, 360.00 W, 30, 1 %
29.44 W, 360.00 W, 30, 1 %
29.44 W, 360.00 W, 30, 1 %
29.64 W, 360.00 W, 30, 1 %
29.57 W, 360.00 W, 30, 1 %
29.57 W, 360.00 W, 30, 1 %
29.50 W, 360.00 W, 30, 1 %
29.46 W, 360.00 W, 30, 1 %
29.56 W, 360.00 W, 30, 1 %
29.57 W, 360.00 W, 30, 1 %
```

**이렇게 나오면 맞다:**

- `power.draw` 가 수십 W 언저리에서 조금씩 흔들립니다. 노는 GPU 도 이만큼 씁니다.
- `power.limit` 은 카드마다 다릅니다. RTX 5080 은 NVIDIA 사양의 전력(Total Graphics Power) 360 W 와 같은 값이 나왔습니다.
- `[N/A]` 가 나오면 그 GPU · 드라이버가 해당 값을 지원하지 않는 것입니다. 노트북 GPU 나 일부 가상 환경에서 볼 수 있습니다.

상한값들을 한 번에 보려면:

```bash
nvidia-smi --query-gpu=name,power.draw.average,power.draw.instant,power.limit,power.default_limit,power.min_limit,power.max_limit --format=csv
```

```
name, power.draw.average [W], power.draw.instant [W], power.limit [W], power.default_limit [W], power.min_limit [W], power.max_limit [W]
NVIDIA GeForce RTX 5080, 29.73 W, 29.55 W, 360.00 W, 360.00 W, 250.00 W, 360.00 W
```

이 카드는 상한을 250~360 W 사이에서 바꿀 수 있다는 뜻입니다(바꾸는 건 관리자 권한이 필요하고, 이번 글에서는 하지 않습니다).

### ③ W 를 모아서 에너지(J, Wh)로 바꾸기

2장의 사다리꼴 계산을 그대로 코드로 옮깁니다. 파이썬 기본 기능만 써서 따로 설치할 것은 없습니다. `nano gpu_energy.py` 로 파일을 열고 아래를 붙여 넣은 뒤 **Ctrl+O, Enter, Ctrl+X** 로 저장합니다.

```python
# gpu_energy.py — 1초마다 GPU 전력을 재서 에너지(J, Wh)로 더한다
import subprocess, sys, time

seconds = int(sys.argv[1]) if len(sys.argv) > 1 else 20

def read_watt():
    out = subprocess.run(
        ["nvidia-smi", "--query-gpu=power.draw", "--format=csv,noheader,nounits"],
        capture_output=True, text=True, check=True).stdout
    return float(out.strip().splitlines()[0])   # GPU 가 여러 장이면 첫 장만

samples = []                       # (시각, W) 목록
start = time.time()
while time.time() - start < seconds:
    samples.append((time.time(), read_watt()))
    time.sleep(1)

joule = 0.0
for (t0, w0), (t1, w1) in zip(samples, samples[1:]):
    joule += (w0 + w1) / 2 * (t1 - t0)      # 사다리꼴: 두 점 평균 W × 걸린 초

span = samples[-1][0] - samples[0][0]
watts = [w for _, w in samples]
print(f"표본 {len(samples)}개, {span:.1f}초")
print(f"평균 {sum(watts)/len(watts):.2f} W (최저 {min(watts):.2f}, 최고 {max(watts):.2f})")
print(f"에너지 {joule:.1f} J = {joule/3600:.4f} Wh")
```

20초 동안 재 봅니다.

```bash
python3 gpu_energy.py 20
```

```
표본 19개, 19.0초
평균 29.42 W (최저 28.72, 최고 31.36)
에너지 559.6 J = 0.1555 Wh
```

**이렇게 나오면 맞다:**

- 평균 W × 초 ≈ J 가 됩니다. 29.42 W × 19.0초 ≈ 559 J 로 맞습니다.
- 표본이 20개가 아니라 19개인 것은 `nvidia-smi` 를 부르는 데도 시간이 조금 걸려서입니다. 그래서 코드는 "1초"라고 가정하지 않고 **실제로 잰 시각 차이**로 곱합니다.

GPU 에 일을 시키는 프로그램(게임, AI 추론 등)을 켠 채로 다시 돌려 보면 W 와 J 가 얼마나 뛰는지 바로 보입니다.

> 이 스크립트가 재는 것은 **GPU 한 장의 장치 전력**뿐입니다. PC 전체가 쓴 에너지는 콘센트 전력계로 따로 재야 하고, 그 값에 이 값을 더하면 안 됩니다(3장).
{: .prompt-warning }

### WSL2 에서 알아 둘 것

- GPU 전력은 WSL2 에서도 위처럼 잘 읽힙니다.
- CPU 쪽 RAPL 파일(`/sys/class/powercap/`)은 제 WSL2 에는 **없었습니다.** WSL2 는 가상 머신이라 CPU 전력 계측이 리눅스 쪽에 드러나지 않습니다. 일반 리눅스 서버에서는 보통 보입니다.

### 끝정리

```bash
rm gpu_energy.py
```

`nvidia-smi` 로 읽기만 했으니 그 밖에 되돌릴 것은 없습니다.

## 7. 정리

| 개념 | 한 줄 |
|---|---|
| W | 지금 쓰는 세기. 수도꼭지 |
| Wh · J | 쌓인 양. 양동이. 1 Wh = 3,600 J, 요금은 kWh |
| 재서 더하기 | 짧은 간격으로 W 를 재고, 두 점 평균 × 시간을 더한다 |
| 장치 전력 | GPU(NVML · `nvidia-smi`) · CPU(RAPL) 각자의 값 |
| 서버 전력 | 콘센트 쪽 전체(PDU · IPMI · 전력계). 장치 전력이 이미 들어 있어 더하지 않는다 |
| 놀 때 전력 | 일 안 해도 나간다. 빨리 끝내기 vs 오래 걸리기 비교에 꼭 넣는다 |
| J/request · J/token | 한 일의 양으로 나눈 효율. 품질 목표를 지킨 경우끼리, 어느 전력인지 적고 비교 |

다음 편에서는 쿠버네티스가 GPU 를 어떻게 "자원"으로 알아보고 파드에 나눠 주는지 봅니다. 파드에 CPU · 메모리 상한을 거는 방식([기초 8편]({% post_url 2026-12-03-k8s-basics-resources %}))과 비교하면서, GPU 는 왜 다르게 다뤄지는지가 핵심입니다.

## 참고

- [nvidia-smi 문서 (NVIDIA)](https://docs.nvidia.com/deploy/nvidia-smi/index.html): `power.draw` 등 조회 항목. 같은 설명은 `nvidia-smi --help-query-gpu` 로도 볼 수 있다
- [NVML API 문서 (NVIDIA)](https://docs.nvidia.com/deploy/nvml-api/index.html)
- [GeForce RTX 5080 사양 (NVIDIA)](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5080/): Total Graphics Power 360 W
- [Power Capping Framework (리눅스 커널 문서)](https://docs.kernel.org/power/powercap/powercap.html): `intel-rapl`, `energy_uj`
- [Supermicro FAQ — ipmitool 로 전력 보기](https://www.supermicro.com/support/faqs/faq.cfm?faq=20807): `ipmitool dcmi power reading` 예

{% include series.html %}
