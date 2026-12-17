---
title: "엣지 컴퓨팅 기초 5 — 엣지 AI: 모델 줄이기 · NPU · 추론 나눠 맡기기(오프로딩)"
date: 2026-12-17 14:40:00 +0900
categories: [엣지 컴퓨팅, 개념]
tags: [edge-computing, edge-ai, quantization, int8, onnx, onnxruntime, npu, offloading, inference]
toc: true
series: 엣지 컴퓨팅 기초
series_order: 5
image:
  path: /assets/img/posts/edge-basics-edge-ai.svg
  alt: 엣지에서 AI 를 돌리는 세 갈래. 모델을 줄이고, 맞는 칩에서 돌리고, 옆 서버에 맡긴다. 아래는 FP32 와 INT8 의 크기와 시간을 잰 결과
---

[1편]({% post_url 2026-12-03-edge-basics-what-is-edge %})에서 카메라 영상을 통째로 올리지 말고 **현장에서 보고 결과만 올리자**고 했다. 그러려면 현장 장비에서 AI 모델이 돌아야 한다.
문제는 모델이 대개 큰 서버에서 만들어진다는 것이다. 이번 편은 그 모델을 작은 장비에서 돌리는 세 가지 길을 본다. 뒤에서는 모델 두 개를 **INT8 로 줄인 것과 안 줄인 것**으로 돌려 크기 · 시간 · 답을 비교한다.

![엣지에서 AI 를 돌리는 세 갈래: 모델 줄이기, 맞는 칩 쓰기, 나눠 맡기기. 아래는 FP32 와 INT8 을 잰 결과](/assets/img/posts/edge-basics-edge-ai.svg){: w="960" h="540" }
_줄이고, 맞는 칩에 올리고, 그래도 안 되면 맡긴다_

## 1. 학습은 멀리서, 추론은 가까이서

AI 일은 둘로 나뉜다([AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})).

- **학습**: 데이터를 보고 모델을 만든다. 크고 오래 걸리지만 급하지 않다 → 클라우드 · 데이터센터
- **추론**: 만든 모델에 사진 한 장을 넣고 답을 받는다. 작지만 자주, 빨리 → **엣지**

엣지 AI 는 거의 다 **추론** 이야기다. 장비에서 걸리는 벽은 셋이다.

| 벽 | 뜻 |
|---|---|
| 메모리 | 모델이 통째로 올라가야 돈다 |
| 시간 | 30 fps 카메라라면 한 장에 약 33 ms 안에 끝나야 한다 |
| 전기 · 열 | 배터리로 돌거나, 팬 없는 상자 안에 있다 |

## 2. 길 하나: 모델을 줄인다

### 양자화: 숫자를 작게 적는다

모델은 숫자(가중치) 수백만 개의 모음이다. 보통 숫자 하나를 **32비트 실수(FP32, 4바이트)** 로 적는다. **양자화(quantization)** 는 이것을 **8비트 정수(INT8, 1바이트)** 로 바꿔 적는다([숫자 정밀도 설명]({% post_url 2026-12-07-ai-infra-basics-accelerators %}#5-숫자-정밀도-fp32--fp16--bf16--int8)).

원리는 눈금자다. 값이 −1 ~ 1 사이라면 이 구간을 127칸으로 나눠, 실수 대신 **몇 번째 칸인지**를 적는다. 한 칸의 크기는 1 ÷ 127 ≈ 0.00787 이다.

| 원래 값 | 칸 번호(저장하는 값) | 되돌린 값 | 오차 |
|---|---|---|---|
| 0.3 | 38 | 0.2992 | 0.0008 |
| −0.81 | −103 | −0.8110 | 0.0010 |
| 1.0 | 127 | 1.0 | 0 |

조금씩 어긋나지만, 신경망은 작은 오차 몇 개로 답이 잘 바뀌지 않는다. 얻는 건 크다.

- **크기가 약 1/4**: 메모리와 전송 시간이 줄어든다
- **계산이 빨라진다**: 같은 폭의 회로에 8비트 숫자를 더 많이 넣을 수 있다. 메모리에서 읽어 올 양도 준다
- 작은 NPU 중에는 **INT8 만 받는** 것도 있다. 이때 양자화는 선택이 아니라 입장권이다

방법은 둘이다.

| | 언제 | 정확도 |
|---|---|---|
| 학습 후 양자화(PTQ) | 다 만든 모델을 바꾼다. 실제와 비슷한 사진 몇백 장으로 눈금 범위를 정한다 | 조금 떨어질 수 있다 |
| 양자화를 고려한 학습(QAT) | 학습할 때부터 INT8 오차를 흉내 내며 배운다 | 더 잘 지킨다. 대신 다시 학습해야 한다 |

보통 **PTQ 를 먼저** 해 보고, 정확도가 모자라면 QAT 로 간다.

### 그 밖의 방법

- **처음부터 작은 모델 고르기**: MobileNet 처럼 작은 장비용으로 설계된 모델. 가장 먼저 볼 것
- **증류(distillation)**: 큰 모델(선생)의 답을 작은 모델(학생)이 따라 하게 [가르친다](https://arxiv.org/abs/1503.02531)
- **가지치기(pruning)**: 별 영향 없는 가중치를 잘라 낸다. 듬성듬성 0 으로만 만들면 크기 말고 속도는 그대로일 수 있다. 채널째 들어내야 일반 하드웨어에서도 빨라진다
- **입력 줄이기**: 해상도를 가로세로 절반으로 하면 화소가 1/4 이다. 의외로 효과가 크다

## 3. 길 둘: 맞는 칩에서 돌린다

[2편의 가속기 표]({% post_url 2026-12-03-edge-basics-layers-devices %}#8-가속기-gpu--npu--tpu--fpga-차이)에서 칩 종류를 봤다. 엣지에서 고를 때 챙길 점만 더한다.

**NPU 는 "맞는 모델만" 빠르다.** NPU 는 정해진 계산(합성곱 · 행렬 곱)만 하는 회로다. 모델 안에 NPU 가 모르는 계산이 하나 끼어 있으면 그 부분은 CPU 로 넘어간다.

```text
[NPU] 합성곱 → 합성곱 → [CPU] 모르는 계산 → [NPU] 합성곱 → 답
                       ↑ 데이터 옮기기     ↑ 다시 옮기기
```

CPU 로 갔다 오는 복사가 붙어서, 심하면 처음부터 CPU 로 돌린 것보다 느리다. 그래서 칩의 TOPS 숫자보다 **"내 모델이 통째로 올라가나"** 를 먼저 본다.

모델 파일을 칩에 맞게 돌려 주는 프로그램이 **런타임**이다.

| 런타임 | 쓰는 곳 |
|---|---|
| [ONNX Runtime](https://onnxruntime.ai/docs/execution-providers/) | CPU · GPU · 여러 NPU. 실행 장치(Execution Provider)를 바꿔 끼운다 |
| [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/index.html) | NVIDIA GPU · Jetson |
| [LiteRT](https://ai.google.dev/edge/litert)(옛 이름 TensorFlow Lite) | 휴대폰 · 작은 보드 |

[ONNX](https://onnx.ai/) 는 모델을 담는 **공통 파일 형식**이다. PyTorch 로 만든 모델을 ONNX 로 내보내면 여러 런타임에서 쓸 수 있다. 아래 실습도 ONNX 파일을 쓴다.

## 4. 직접 해 보기: INT8 로 줄이면 얼마나 빨라지나

ONNX 가 공개해 둔 [모델 모음](https://github.com/onnx/models)에는 같은 모델의 FP32 판과 INT8 판이 둘 다 있다. 양자화를 직접 하지 않고 바로 비교할 수 있다.

- **MobileNet V2**: 작은 장비용으로 만든 가벼운 모델
- **ResNet-50**: 오래 쓰인 표준 모델. 더 무겁다

둘 다 사진을 보고 1,000가지 중 무엇인지 맞힌다. **GPU 는 필요 없다.** CPU 만 쓴다.

### 4-1. 준비

Docker 가 있는 리눅스 · WSL 기준이다. 없으면 [4편의 6-0]({% post_url 2026-12-17-edge-basics-kubernetes-distros %}#6-0-docker-준비하기)대로 먼저 설치한다. 모두 합쳐 150MB 쯤 받는다.

```bash
mkdir -p ~/edge-ai && cd ~/edge-ai
B=https://github.com/onnx/models/raw/main/validated/vision/classification
curl -LO $B/mobilenet/model/mobilenetv2-12.onnx
curl -LO $B/mobilenet/model/mobilenetv2-12-int8.onnx
curl -LO $B/resnet/model/resnet50-v1-12.onnx
curl -LO $B/resnet/model/resnet50-v1-12-int8.onnx
curl -LO https://github.com/pytorch/hub/raw/master/images/dog.jpg
curl -L -o classes.txt https://raw.githubusercontent.com/pytorch/hub/master/imagenet_classes.txt
ls -l *.onnx
```

```text
  3655033  mobilenetv2-12-int8.onnx
 13964571  mobilenetv2-12.onnx
 25816052  resnet50-v1-12-int8.onnx
102576593  resnet50-v1-12.onnx
```

(크기와 이름만 옮겼다.) 파일 크기부터 **약 1/4** 이다. 4바이트를 1바이트로 바꿨으니 계산대로다. 몇백 바이트짜리 파일이 있으면 받다가 실패한 것이니 다시 받는다.

### 4-2. 재는 코드

`bench.py` 로 저장한다.

```python
import sys, time
import numpy as np
import onnxruntime as ort
from PIL import Image

THREADS = int(sys.argv[1]) if len(sys.argv) > 1 else 1
MODELS = ["mobilenetv2-12", "mobilenetv2-12-int8", "resnet50-v1-12", "resnet50-v1-12-int8"]
names = [line.strip() for line in open("classes.txt")]

# 사진을 모델이 배운 모양으로 맞춘다: 짧은 쪽 256 → 가운데 224x224 → 정규화
img = Image.open("dog.jpg").convert("RGB")
s = 256 / min(img.size)
img = img.resize((round(img.width * s), round(img.height * s)))
left, top = (img.width - 224) // 2, (img.height - 224) // 2
x = np.asarray(img.crop((left, top, left + 224, top + 224)), dtype=np.float32) / 255
x = (x - [0.485, 0.456, 0.406]) / [0.229, 0.224, 0.225]
x = x.transpose(2, 0, 1)[None].astype(np.float32)

print(f"스레드 {THREADS}개")
for m in MODELS:
    opt = ort.SessionOptions()
    opt.intra_op_num_threads = THREADS
    sess = ort.InferenceSession(m + ".onnx", opt, providers=["CPUExecutionProvider"])
    feed = {sess.get_inputs()[0].name: x}
    for _ in range(20):                  # 처음 몇 번은 느리므로 버린다
        sess.run(None, feed)
    t = []
    for _ in range(300):
        a = time.perf_counter()
        out = sess.run(None, feed)[0]
        t.append((time.perf_counter() - a) * 1000)
    p = np.exp(out[0] - out[0].max()); p /= p.sum()
    k = int(p.argmax())
    print(f"{m:22s} 중앙값 {np.median(t):6.2f} ms  p99 {np.percentile(t, 99):6.2f} ms  답 {names[k]} ({p[k]:.2f})")
```

사진을 224×224 로 맞추는 앞부분은 모델이 배울 때 쓴 모양 그대로 넣어 주는 과정이다. 처음 20번을 버리는 이유는 [GPU 기초 5편]({% post_url 2026-12-14-gpu-basics-streams %})에서 본 것과 같다. 처음 몇 번은 메모리를 잡느라 느리다.

### 4-3. 돌리기

```bash
printf 'FROM docker.io/library/python:3.12-slim\nRUN pip install -q onnxruntime numpy pillow\n' | docker build -t lab-ort -

docker run --rm -v $PWD:/w -w /w lab-ort python bench.py 1   # 스레드 1개
docker run --rm -v $PWD:/w -w /w lab-ort python bench.py 4   # 스레드 4개
```

인텔 Core Ultra 7 265K 의 코어 4개에 묶어 돌린 결과다(`--cpuset-cpus 4-7` 추가, ONNX Runtime 1.32.0).

```text
스레드 1개
mobilenetv2-12         중앙값   5.07 ms  p99   5.37 ms  답 Samoyed (0.78)
mobilenetv2-12-int8    중앙값   2.25 ms  p99   2.50 ms  답 Samoyed (0.76)
resnet50-v1-12         중앙값  52.86 ms  p99  53.90 ms  답 Samoyed (0.95)
resnet50-v1-12-int8    중앙값  15.49 ms  p99  15.96 ms  답 Samoyed (0.94)
스레드 4개
mobilenetv2-12         중앙값   1.59 ms  p99   1.71 ms  답 Samoyed (0.78)
mobilenetv2-12-int8    중앙값   0.90 ms  p99   0.97 ms  답 Samoyed (0.76)
resnet50-v1-12         중앙값  14.14 ms  p99  14.41 ms  답 Samoyed (0.95)
resnet50-v1-12-int8    중앙값   5.43 ms  p99   5.78 ms  답 Samoyed (0.94)
```

시간은 장비마다 다르다. 네 모델이 모두 `Samoyed`(사모예드, 흰 개)라고 답하면 맞다.

### 4-4. 읽기

| 모델 | 크기 | 시간(스레드 1개) | 정확도(모델 모음 문서의 Top-1) |
|---|---|---|---|
| MobileNet V2 FP32 → INT8 | 14.0 → 3.7 MB | 5.07 → 2.25 ms (**2.3배**) | 69.48 → 68.30 % |
| ResNet-50 FP32 → INT8 | 102.6 → 25.8 MB | 52.86 → 15.49 ms (**3.4배**) | 74.97 → 74.77 % |

- **ResNet-50 은 줄여서 예산 안에 들어왔다.** 코어 하나로 53 ms 면 30 fps(33 ms)를 못 맞추지만 15 ms 면 맞춘다. 양자화가 "조금 빨라짐"이 아니라 **되고 안 되고**를 가른 예다
- **모델을 바꾸는 게 더 클 때도 있다.** 줄이지도 않은 MobileNet(5 ms)이 INT8 ResNet-50(15 ms)보다 빠르다. 대신 정확도가 낮다
- **사진 한 장으로 정확도를 말할 수 없다.** 위의 답은 "망가지지 않았다"는 확인일 뿐이다. 정확도는 문서 값을 옮겼고, 실제로는 **내 데이터**로 재야 한다

> INT8 이 **항상** 빠른 건 아니다. [ONNX Runtime 문서](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html)는 INT8 전용 명령이 없는 옛 장비에서는 오히려 느려질 수 있다고 적는다. x86 의 VNNI, ARM 의 내적(dot product) 명령이 있는지가 관건이다. 위 CPU 에는 `avx_vnni` 가 있다. 내 것은 `grep -oE -m1 'avx[0-9a-z]*_vnni|asimddp' /proc/cpuinfo | sort -u` 로 본다.
{: .prompt-warning }

서버 CPU 로 잰 값이라 작은 보드에서는 훨씬 느리다. 배율도 달라진다. **쓸 장비에서 다시 재는 것**이 원칙이다.

## 5. 길 셋: 나눠 맡긴다(오프로딩)

줄여도 안 되면 옆의 큰 장비에 맡긴다. 이것이 **오프로딩(offloading)** 이다. 맡기는 게 이득인지는 식 하나로 본다.

```text
맡길 때 걸리는 시간 = 보내기(크기 ÷ 대역폭) + 왕복 지연 + 서버 계산
이것이 "장비에서 직접 계산하는 시간"보다 작으면 이득
```

앞의 개 사진으로 계산해 보자. 원본 JPEG 은 661 KB, 모델 입력에 맞게 짧은 쪽을 256 으로 줄여 저장하면 28 KB 다. 올리는 속도 20 Mbps, 왕복 5 ms, 서버 계산 2 ms 라고 **가정**한다.

| 무엇을 보내나 | 보내기 | + 왕복 + 계산 | 합계 |
|---|---|---|---|
| 원본 661 KB | 약 265 ms | 7 ms | **약 272 ms** |
| 줄인 사진 28 KB | 약 11 ms | 7 ms | **약 18 ms** |

서버가 아무리 빨라도 **보내는 시간**이 대부분이다. 서버 GPU 를 좋은 것으로 바꾸기 전에 보낼 것부터 줄이는 게 맞다. 위 표에서 서버 계산을 0 으로 만들어도 원본은 270 ms 다.

맡기는 방식은 세 가지가 흔하다.

| 방식 | 어떻게 | 맞는 때 |
|---|---|---|
| 전부 맡기기 | 사진을 보내고 답을 받는다 | 장비가 너무 작고, 망이 좋다 |
| 쉬운 건 직접, 어려운 것만 | 작은 모델이 먼저 보고, **자신 없을 때만** 큰 모델에 묻는다 | 대부분이 쉬운 입력일 때 |
| 모델을 잘라서 | 앞쪽 층은 장비, 뒤쪽 층은 서버. 사이에 중간 결과를 보낸다 | 원본을 밖으로 못 보낼 때. 중간 결과가 사진보다 **클 수도** 있으니 재 보고 정한다 |

실전에서는 두 번째가 다루기 쉽다. 위 실습 결과의 괄호 안 숫자(0.76 같은 값)가 그 "자신" 이다. 예를 들어 0.6 아래면 서버에 묻는 식이다. 다만 이 값이 실제 맞힐 확률과 같지는 않아서, 기준은 내 데이터로 정해야 한다.

### 끊기면 어떻게 하나

맡기기로 한 순간 [3편]({% post_url 2026-12-03-edge-basics-challenges %})의 문제가 따라온다. 그래서 오프로딩에는 **대비책**이 한 쌍으로 붙는다.

1. 시간 제한을 건다. 예: 30 ms 안에 답이 안 오면 기다리지 않는다
2. 장비에 작은 모델을 늘 올려 두고, 그때는 그 답을 쓴다
3. 안전에 걸린 판단(멈추기)은 **처음부터 맡기지 않는다**

## 6. 배포: 모델도 업데이트된다

모델은 한 번 깔고 끝이 아니다. 조명이 바뀌고 새 제품이 들어오면 다시 학습해 내려보내야 한다.

- 모델 파일을 컨테이너 이미지에 넣으면 버전 관리가 쉽다. 대신 모델만 바꿔도 이미지를 다시 받는다
- 칩마다 모델 파일이 다를 수 있다. 장비 종류별로 노드에 라벨을 붙여 맞는 것을 보낸다
- 몇 대에만 먼저 올려 보고 늘린다([3편 4장]({% post_url 2026-12-03-edge-basics-challenges %}#4-원격-관리--업데이트)). 모델은 **오류 없이 틀린 답을** 내기 때문에, 프로그램이 잘 떠 있는지만 봐서는 모른다

## 7. 치우기

```bash
docker rmi lab-ort
rm -rf ~/edge-ai
```

## 8. 정리

- 엣지 AI 는 거의 **추론**이다. 벽은 메모리 · 시간 · 전기
- **줄인다**: 작은 모델 고르기 → INT8 양자화(PTQ) 순서로. 이번 실험에서 크기는 1/4, 시간은 2.3 ~ 3.4배 빨라졌다
- **맞는 칩에 올린다**: TOPS 보다 내 모델이 통째로 올라가는지
- **맡긴다**: 보내는 시간이 대부분이다. 보낼 것부터 줄이고, 끊길 때의 대비책을 같이 만든다

다음 편은 마지막으로 **시간**을 본다. 평균 15 ms 인 것과 **늘 33 ms 안에 끝나는 것**은 다른 이야기다.

## 참고

- B. Jacob 외, [Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference](https://arxiv.org/abs/1712.05877) (2017)
- G. Hinton 외, [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531) (2015)
- ONNX Runtime — [Quantize ONNX Models](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html), [Execution Providers](https://onnxruntime.ai/docs/execution-providers/)
- ONNX 모델 모음 — [MobileNet](https://github.com/onnx/models/tree/main/validated/vision/classification/mobilenet), [ResNet](https://github.com/onnx/models/tree/main/validated/vision/classification/resnet) (정확도 표)

{% include series.html %}
