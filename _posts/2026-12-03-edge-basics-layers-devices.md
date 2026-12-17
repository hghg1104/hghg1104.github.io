---
title: "엣지 컴퓨팅 기초 2 — 엣지의 층과 장비: 디바이스 · 게이트웨이 · 엣지 서버 · MEC"
date: 2026-12-03 15:05:00 +0900
categories: [엣지 컴퓨팅, 개념]
tags: [edge-computing, mcu, jetson, raspberry-pi, gateway, mec, npu, mqtt, mosquitto]
toc: true
series: 엣지 컴퓨팅 기초
series_order: 2
image:
  path: /assets/img/posts/edge-basics-layers-devices.svg
  alt: 엣지의 여섯 층. 아래부터 센서 · MCU, 디바이스 엣지, 게이트웨이, 엣지 서버, 네트워크 엣지(MEC), 클라우드. 아래로 갈수록 데이터에 가깝고 작고 전기를 적게 쓰며, 위로 갈수록 크고 멀다
---

[1편]({% post_url 2026-12-03-edge-basics-what-is-edge %})에서 "엣지 = 데이터가 생기는 곳 가까이에서 처리하는 것"이라고 했다. 그런데 "가까이"가 한 군데가 아니다. 로봇 몸속의 작은 칩도 엣지이고, 공장 한쪽 랙에 꽂힌 GPU 서버도 엣지이고, 통신사 기지국 옆 서버도 엣지라고 부른다.
이 글은 그 "가까이"를 **여섯 층**으로 나눠, 층마다 어떤 장비가 있고 무엇이 돌고 누가 관리하는지 정리한다. 끝에서는 엣지 장비들이 가장 많이 쓰는 말하기 방식인 **MQTT** 를 내 PC 에서 직접 돌려 본다.

## 1. 한눈에 보기

![엣지의 여섯 층: 센서 · MCU, 디바이스 엣지, 게이트웨이, 엣지 서버, 네트워크 엣지(MEC), 클라우드](/assets/img/posts/edge-basics-layers-devices.svg){: w="960" h="504" }
_아래로 갈수록 데이터와 가깝고 작다. 위로 갈수록 크고 멀다_

| 층 | 예 | CPU | 전력(대략) | OS | 주로 하는 일 |
|---|---|---|---|---|---|
| ① 센서 · MCU | 온도 센서 보드, 모터 드라이버 | ARM Cortex-M 같은 MCU | mW ~ 수 W | 없음 또는 RTOS | 재기, 움직이기, 아주 짧은 제어 |
| ② 디바이스 엣지 | 라즈베리 파이, 젯슨, 로봇 안 컴퓨터 | 주로 ARM(64비트) | 수 W ~ 수십 W | 리눅스 | 카메라 처리, AI 추론, 로봇 소프트웨어 |
| ③ 게이트웨이 | 산업용 게이트웨이, 공유기 같은 상자 | ARM 또는 작은 x86 | 수 W ~ 수십 W | 리눅스 | 현장 통신을 IP 로 바꿔 위로 올리기 |
| ④ 엣지 서버 | 공장 · 매장 · 건물 안 서버 몇 대 | x86 (+ GPU) | 수백 W ~ | 리눅스 | 여러 장비 데이터 모으기, 큰 AI 추론 |
| ⑤ 네트워크 엣지(MEC) | 통신사 기지국 · 국사 옆 서버 | x86 (+ GPU) | 데이터센터급 | 리눅스 | 여러 고객 앱을 통신망 가까이에서 |
| ⑥ 클라우드 | AWS · Azure · 회사 데이터센터 | x86 · ARM 서버 | 데이터센터급 | 리눅스 | 학습, 저장, 전체 관리 |

외울 것은 하나다. **아래로 갈수록 데이터에 가깝고(빠르고), 작고, 전기를 적게 쓰고, 개수가 많다. 위로 갈수록 크고, 멀고, 개수가 적다.** 일을 어느 층에 둘지는 이 둘 사이의 줄다리기다.

> 층 이름은 회사 · 표준마다 조금씩 다르다. "디바이스 엣지 / 니어 엣지 / 파 엣지"처럼 부르기도 하고, 게이트웨이와 엣지 서버를 한 층으로 묶기도 한다. 이 글의 여섯 층은 이해하기 쉽게 나눈 것이다.
{: .prompt-info }

## 2. ① 센서 · 액추에이터 · MCU — 맨 아래

**센서**는 재는 것(온도, 거리, 가속도, 카메라)이고 **액추에이터**는 움직이는 것(모터, 밸브, 릴레이)이다. 이것들을 직접 붙잡고 있는 작은 컴퓨터가 **MCU(마이크로컨트롤러)** 다. 아두이노 보드에 올라간 칩, 로봇 바퀴 모터를 돌리는 보드가 그런 것이다.

- **CPU · 메모리**: ARM Cortex-M 계열 같은 작은 칩. 메모리는 KB ~ 수 MB 수준이라 리눅스가 안 올라간다
- **OS**: 없이 반복문 하나로 돌리거나(베어메탈), **RTOS**(FreeRTOS, Zephyr 같은 실시간 OS)를 쓴다
- **잘하는 것**: "1ms 마다 모터 전류를 재서 고친다" 같은 **짧고 정해진 시간 안에 꼭 끝나야 하는 일**. 일이 단순하고 방해하는 게 없어서 시간이 거의 흔들리지 않는다
- **못 하는 것**: 카메라 영상 AI, 쿠버네티스, 큰 프로그램
- **관리**: 펌웨어를 구워 넣는다. 원격 업데이트(OTA)는 따로 만들어야 한다

여기서 나온 값은 보통 **UART · CAN · I2C · SPI** 같은 선으로 바로 위 층(디바이스 엣지)에 넘어간다. IP 주소가 없는 세계다.

## 3. ② 디바이스 엣지 — 리눅스가 돌기 시작하는 곳

센서 바로 옆에서 리눅스가 도는 작은 컴퓨터들이다. 로봇이라면 로봇 몸속에 들어 있는 메인 컴퓨터가 여기다.

| 장비 | CPU | AI 성능 | 전력 | 메모리 |
|---|---|---|---|---|
| 라즈베리 파이 5 | Arm Cortex-A76 4코어 2.4GHz | 따로 없음(가속기를 붙여 씀) | 공식 전원 27W(5V 5A) | 1 · 2 · 4 · 8 · 16GB |
| 젯슨 오린 나노 슈퍼 개발 키트 | Arm 6코어 + NVIDIA GPU | 67 TOPS(INT8, sparse 기준) | 7W ~ 25W 중 골라 씀 | 8GB |
| 젯슨 AGX 오린 64GB | Arm 12코어 + NVIDIA GPU | 275 TOPS(INT8) | 15W ~ 60W 중 골라 씀 | 64GB |

- **CPU**: 대부분 **ARM 64비트(aarch64)**. 전기를 적게 쓰는 쪽으로 만든 칩이라서다. 우리가 PC · 서버에서 쓰는 x86 용 프로그램과 컨테이너 이미지가 **그대로는 안 돈다**(3편에서 다시 다룬다)
- **OS**: 우분투나 데비안 같은 일반 리눅스. 젯슨은 NVIDIA 가 만든 우분투 기반 JetPack 을 쓴다
- **돌리는 것**: 카메라 영상 처리, AI 추론, ROS 2 로봇 소프트웨어, K3s · KubeEdge 같은 가벼운 쿠버네티스 노드
- **관리**: 한두 대면 SSH 로 들어가지만, 수십 · 수백 대가 되면 원격으로 한꺼번에 관리할 도구가 필요해진다([4편]({% post_url 2026-12-17-edge-basics-kubernetes-distros %})의 주제)

> TOPS 는 "1초에 몇 조 번 계산하나"다. 회사마다 재는 조건(INT8 인지, sparse 인지)이 달라서 숫자끼리 그대로 비교하면 안 된다. 예를 들어 젯슨 오린 나노 슈퍼의 67 TOPS 는 sparse 기준이고, dense 로는 그 절반쯤이다.
{: .prompt-warning }

## 4. ③ 게이트웨이 — 현장 말을 IP 말로 바꿔 주는 통역사

공장 기계, 건물 설비, 차량은 오래전부터 저마다의 통신 방식을 써 왔다. 이걸 클라우드나 엣지 서버가 알아듣는 IP 통신으로 바꿔 주는 상자가 **게이트웨이**다.

| 현장 쪽(아래) | 하는 일 | 위쪽 |
|---|---|---|
| Modbus(RS-485, TCP) | 공장 기계 · 센서의 오래된 표준. 레지스터 번호로 값을 읽는다 | MQTT, HTTP |
| OPC UA | 공장 자동화 표준. 값에 이름 · 단위 같은 뜻이 붙어 있다 | MQTT, HTTP |
| CAN | 자동차 · 로봇 안 부품끼리 쓰는 버스 | MQTT, HTTP |
| BLE, Zigbee | 배터리로 도는 작은 무선 센서 | MQTT, HTTP |

게이트웨이가 하는 일은 대개 셋이다.

1. **바꾸기**: "Modbus 3번 기계의 40001 레지스터 = 245" 를 `factory/line1/machine3/temp = 24.5` 같은 MQTT 메시지로 바꾼다
2. **거르기 · 모으기**: 1초에 100번 오는 값을 10초 평균 하나로 줄여서 올린다. 대역폭을 아낀다
3. **잠깐 들고 있기**: 위쪽 네트워크가 끊기면 데이터를 쌓아 뒀다가 다시 붙으면 보낸다

CPU 는 ARM 이나 작은 x86, OS 는 리눅스가 보통이다. 요즘은 디바이스 엣지 장비가 게이트웨이 일까지 같이 하는 경우도 많다.

## 5. ④ 엣지 서버 — 현장 안의 작은 데이터센터

공장 한쪽, 매장 창고, 건물 전산실에 놓는 **일반 서버 몇 대**다. 랙 하나짜리 "마이크로 데이터센터"라고도 부른다.

- **CPU**: 주로 **x86**. AI 일을 하면 **GPU** 를 꽂는다
- **하는 일**: 여러 장비의 데이터를 모아 분석, 카메라 여러 대의 영상을 한 번에 AI 로 처리, 현장 전체를 보는 관제 화면, 클라우드와 동기화
- **왜 클라우드가 아니라 여기**: 1편에서 본 이유 그대로다. 지연(빠르게 답해야 함), 대역폭(영상을 다 올리면 비쌈), 보안(공장 밖으로 데이터를 내보내기 싫음), 끊김(인터넷이 끊겨도 공장은 돌아야 함)
- **관리**: 현장에 IT 담당자가 없는 경우가 많다. 그래서 **원격으로 설치 · 업데이트 · 복구**할 수 있게 만드는 게 핵심이다. 쿠버네티스가 여기서 많이 쓰인다

## 6. ⑤ 네트워크 엣지 · MEC — 통신사가 갖고 있는 엣지

**MEC(Multi-access Edge Computing)** 는 통신사가 기지국이나 지역 국사(통신 장비가 모인 건물) 가까이에 서버를 두고, 그 위에서 고객 앱을 돌려 주는 것이다. 유럽 통신 표준 기구 **ETSI** 가 이름과 구조를 표준으로 정했다.

쉽게 그리면 이렇다.

- **보통의 5G**: 폰 → 기지국 → (멀리 있는) 통신사 중앙 → 인터넷 → 클라우드. 길이 길다
- **MEC**: 폰 → 기지국 → **바로 옆 MEC 서버**. 데이터가 중앙까지 안 간다

이게 되는 건 5G 코어의 **UPF**(사용자 데이터를 실제로 실어 나르는 부분) 를 기지국 가까이에도 둘 수 있어서다. 가까운 UPF 가 "이 데이터는 옆 MEC 서버로 바로 보내" 하고 빼 주는 것을 **로컬 브레이크아웃(local breakout)** 이라고 한다.

- **좋은 점**: 내 공장에 서버를 안 둬도 수 ms 대 지연을 기대할 수 있다. 장비 관리는 통신사가 한다
- **조건**: 그 통신사 망(5G 등)을 써야 하고, 통신사가 MEC 를 그 지역에 깔아 둬야 한다
- **예**: 클라우드 회사와 통신사가 같이 파는 상품(AWS Wavelength 같은 것), 공장 전용 5G(특화망) + MEC

## 7. ⑥ 클라우드 — 맨 위

엣지가 있어도 클라우드는 없어지지 않는다. 역할이 바뀔 뿐이다.

- **AI 모델 학습**: 큰 GPU 가 많이 필요해서 엣지에서는 하기 어렵다. 클라우드에서 학습하고, 엣지로 내려 보내 추론만 한다
- **오래 저장 · 전체 분석**: 여러 현장의 데이터를 모아 본다
- **관리의 중심**: 엣지 장비 수백 대에 "새 버전 깔아" 하는 명령이 여기서 나간다. 이 블로그의 [기초 11편]({% post_url 2026-11-27-k8s-basics-multicluster-edge %})에서 본 KubeEdge 의 클라우드 쪽(cloudcore)이 바로 이 층에 있다

## 8. 가속기: GPU · NPU · TPU · FPGA 차이

엣지에서 AI 를 돌리려면 CPU 만으로는 느리다. 그래서 계산을 대신 해 주는 **가속기**를 붙인다.

| 가속기 | 쉽게 말하면 | 장점 | 단점 | 엣지에서 보는 예 |
|---|---|---|---|---|
| **GPU** | 작은 계산기 수천 개를 한꺼번에 돌리는 칩 | 뭐든 돌릴 수 있다. 도구(CUDA 등)가 많다 | 전기를 많이 쓴다 | 젯슨의 GPU, 엣지 서버의 GPU 카드 |
| **NPU** | AI 계산(행렬 곱)만 하도록 만든 칩 | 같은 전기로 더 빠르다 | 지원하는 모델 · 연산만 돌아간다. 회사마다 도구가 다르다 | 폰 · 노트북 칩 안의 NPU, 산업용 AI 보드 |
| **TPU (Edge TPU)** | 구글이 만든 NPU 의 한 종류 | 아주 적은 전기(4 TOPS 를 2W) | TensorFlow Lite 로 바꾼 INT8 모델만 | Coral USB · M.2 가속기 |
| **FPGA** | 회로를 나중에 다시 짤 수 있는 칩 | 지연이 아주 짧고 일정하다 | 만들기 어렵다(하드웨어 설계 지식 필요) | 통신 장비, 영상 · 신호 처리 |

고르는 기준은 보통 이 순서다. **모델이 그 칩에서 돌아가나 → 전기는 얼마나 쓸 수 있나 → 개발 도구에 익숙한가.** NPU 는 숫자(TOPS)가 좋아도 내 모델의 연산을 지원하지 않으면 그 부분만 CPU 로 넘어가 오히려 느려질 수 있다.

## 9. 층끼리는 어떻게 말하나: MQTT

엣지 장비는 수가 많고, 네트워크가 약하고, 전기를 아껴야 한다. 그래서 웹에서 쓰는 HTTP 대신 **MQTT** 를 많이 쓴다.

### HTTP 와 무엇이 다른가

| | HTTP | MQTT |
|---|---|---|
| 모양 | 요청 → 응답. 묻는 쪽이 상대 주소를 알아야 한다 | **발행(publish) · 구독(subscribe)**. 가운데 **브로커**만 안다 |
| 연결 | 보통 요청마다 열고 닫는다 | 한 번 연결해 두고 계속 쓴다 |
| 머리 크기 | 큰 편(헤더 수백 바이트) | 아주 작다(최소 2바이트) |
| 1:N | 받을 곳마다 따로 보내야 한다 | 브로커가 구독한 모두에게 나눠 준다 |

용어 넷만 알면 된다.

- **브로커(broker)**: 가운데 우체국. 모두 여기에만 연결한다. 대표 프로그램이 **Mosquitto**
- **토픽(topic)**: 편지 주소. `robot/1/temp` 처럼 `/` 로 층을 나눈다
- **발행(publish)**: "이 토픽으로 이 값을 보낸다"
- **구독(subscribe)**: "이 토픽에 오는 건 나한테도 줘". 와일드카드를 쓸 수 있다
  - `+` : **한 층**만 아무거나. `robot/+/temp` 는 `robot/1/temp`, `robot/2/temp` 는 받지만 `robot/1/arm/temp` 는 못 받는다
  - `#` : **그 아래 전부**. `robot/#` 는 `robot` 밑의 모든 토픽

### QoS: 얼마나 확실하게 보낼까

| QoS | 뜻 | 주고받는 것 | 쓰는 곳 |
|---|---|---|---|
| 0 | 최대 한 번(보내고 끝) | PUBLISH | 자주 오는 센서 값. 하나쯤 빠져도 됨 |
| 1 | 최소 한 번(중복 가능) | PUBLISH → PUBACK | 대부분의 이벤트. 받는 쪽이 중복을 견디면 됨 |
| 2 | 정확히 한 번 | PUBLISH → PUBREC → PUBREL → PUBCOMP | 중복되면 안 되는 명령 · 과금. 대신 느리다 |

### ROS 2 와 DDS 는?

로봇 안에서는 MQTT 보다 **ROS 2** 를 많이 쓴다. ROS 2 는 밑에서 **DDS** 라는 통신 표준을 쓰는데, 브로커 없이 같은 네트워크의 장비끼리 **서로 찾아서 바로** 주고받는다. 로봇 몸 안이나 같은 공간처럼 가깝고 빠른 곳에 맞다. 반대로 멀리 있는 서버나 클라우드로 올릴 때는 MQTT 처럼 브로커를 두는 방식이 다루기 쉽다. 그래서 "로봇 안은 ROS 2, 로봇 밖으로는 MQTT" 로 나누는 경우가 흔하다.

## 10. 따라 하기: 내 PC 의 CPU 와 MQTT 직접 돌려 보기

> 우분투(또는 WSL2 우분투) 터미널 기준이다. 쿠버네티스는 필요 없다. 터미널 창을 **두 개** 연다(이하 "창 A", "창 B").
{: .prompt-tip }

### 10-1. 내 컴퓨터는 무슨 CPU 인가

```bash
uname -m
```

```
x86_64
```

- `x86_64` 면 보통 PC · 서버(인텔 · AMD)다
- 라즈베리 파이나 젯슨에서 치면 `aarch64`(64비트 ARM)가 나온다. 맥의 M 칩(리눅스 VM 안)도 `aarch64` 다

조금 더 자세히 보려면:

```bash
lscpu | head -5
```

```
Architecture:                            x86_64
CPU op-mode(s):                          32-bit, 64-bit
Address sizes:                           46 bits physical, 48 bits virtual
Byte Order:                              Little Endian
CPU(s):                                  24
```

`Architecture` 줄을 보면 된다. 이 값이 다르면 같은 프로그램 파일이 안 돈다는 것만 기억해 두자(3편에서 다룬다).

### 10-2. Mosquitto 설치

창 A 에서:

```bash
sudo apt update
sudo apt install -y mosquitto mosquitto-clients
```

`mosquitto` 는 브로커, `mosquitto-clients` 는 보내고 받는 명령(`mosquitto_pub`, `mosquitto_sub`)이다. 설치하면 브로커가 바로 서비스로 켜진다.

```bash
systemctl status mosquitto --no-pager | head -3
```

`Active: active (running)` 이 보이면 맞다. 브로커는 **1883 포트**에서, 설정을 따로 안 하면 **이 컴퓨터 안(localhost)에서 오는 연결만** 받는다. 연습하기에는 그게 안전하다.

> WSL 에서 `System has not been booted with systemd` 가 나오면 서비스가 안 켜진 것이다. 창을 하나 더 열어 `mosquitto -v` 를 치고 그 창을 켜 둔 채로 따라 하면 된다(끝낼 때 Ctrl+C).
{: .prompt-warning }

### 10-3. 구독하고 발행하기

**창 A** 에서 구독을 걸어 둔다. `-v` 는 토픽 이름도 같이 보여 달라는 뜻이다. 이 창은 켜 둔다.

```bash
mosquitto_sub -t 'robot/+/temp' -v
```

아무것도 안 나오고 기다리면 맞다.

**창 B** 에서 값을 보낸다.

```bash
mosquitto_pub -t robot/1/temp -m 36.5
mosquitto_pub -t robot/2/temp -m 41.2
mosquitto_pub -t robot/1/battery -m 87
mosquitto_pub -t robot/1/arm/temp -m 50.1
```

창 A 에는 이렇게 **두 줄만** 나와야 맞다.

```
robot/1/temp 36.5
robot/2/temp 41.2
```

`robot/1/battery` 는 끝이 `temp` 가 아니라서, `robot/1/arm/temp` 는 층이 하나 더 많아서(`+` 는 한 층만) 안 왔다.

### 10-4. `#` 로 전부 받기

창 A 에서 Ctrl+C 로 멈추고 다시 건다.

```bash
mosquitto_sub -t 'robot/#' -v
```

창 B 에서 아까 네 줄을 다시 보내면, 이번에는 네 줄이 다 온다.

```
robot/1/temp 36.5
robot/2/temp 41.2
robot/1/battery 87
robot/1/arm/temp 50.1
```

### 10-5. QoS 1 · 2 가 주고받는 것 보기

창 B 에서 `-d`(디버그)를 붙여 보낸다.

```bash
mosquitto_pub -t robot/1/temp -m 37.0 -q 1 -d
```

```
Client null sending CONNECT
Client null received CONNACK (0)
Client null sending PUBLISH (d0, q1, r0, m1, 'robot/1/temp', ... (4 bytes))
Client null received PUBACK (Mid: 1, RC:0)
Client null sending DISCONNECT
```

QoS 1 이라 브로커가 **PUBACK**(잘 받았다)을 돌려준다. QoS 2 로 바꾸면:

```bash
mosquitto_pub -t robot/1/temp -m 37.2 -q 2 -d
```

```
Client null sending CONNECT
Client null received CONNACK (0)
Client null sending PUBLISH (d0, q2, r0, m1, 'robot/1/temp', ... (4 bytes))
Client null received PUBREC (Mid: 1)
Client null sending PUBREL (m1)
Client null received PUBCOMP (Mid: 1, RC:0)
Client null sending DISCONNECT
```

메시지 하나에 네 번 주고받는다. "정확히 한 번"의 값이 이만큼이다. 자주 오는 센서 값에 QoS 2 를 쓰면 안 되는 이유다.

### 10-6. 늦게 온 구독자: retained 메시지

보통 메시지는 **그 순간 구독하고 있던 쪽**에만 간다. 나중에 구독한 쪽은 못 받는다. 그런데 "로봇이 지금 온라인인가" 같은 **마지막 상태**는 나중에 온 쪽도 알아야 한다. 이때 `-r`(retain)을 붙이면 브로커가 마지막 값 하나를 들고 있다가, 새 구독자에게 바로 준다.

창 A 는 Ctrl+C 로 멈춰 둔다. 창 B 에서:

```bash
mosquitto_pub -t robot/1/status -m online -r
mosquitto_pub -t robot/1/temp -m 37.5
```

이제 **보낸 뒤에** 구독해 본다. `-W 1` 은 1초 기다리고 끝내라는 뜻이다.

```bash
mosquitto_sub -t robot/1/status -v -W 1
```

```
robot/1/status online
Timed out
```

```bash
mosquitto_sub -t robot/1/temp -v -W 1
```

```
Timed out
```

retain 을 붙인 `status` 는 늦게 구독해도 받았고, 안 붙인 `temp` 는 못 받았다(1초 기다리다 `Timed out`). 들고 있는 값을 지우려면 빈 메시지를 retain 으로 보낸다.

```bash
mosquitto_pub -t robot/1/status -r -n
mosquitto_sub -t robot/1/status -v -W 1
```

```
Timed out
```

### 10-7. 브로커가 없으면

브로커를 잠깐 끄고 보내 본다.

```bash
sudo systemctl stop mosquitto
mosquitto_pub -t robot/1/temp -m 1
```

```
Error: Connection refused
```

모두가 브로커에만 연결하니, **브로커가 죽으면 다 멈춘다.** 그래서 실제 현장에서는 브로커를 엣지 서버나 게이트웨이처럼 잘 안 꺼지는 곳에 두고, 끊겼을 때 다시 붙는 처리를 넣는다. 다시 켠다.

```bash
sudo systemctl start mosquitto
```

## 11. 끝정리

연습이 끝났으면 지운다. 창 A 가 켜져 있으면 Ctrl+C 로 멈추고:

```bash
sudo apt remove --purge -y mosquitto mosquitto-clients
sudo apt autoremove -y
```

```bash
which mosquitto_pub || echo "지워짐"
```

`지워짐` 이 나오면 끝이다.

## 12. 정리

- 엣지는 한 군데가 아니라 **여섯 층**쯤으로 나뉜다: 센서 · MCU → 디바이스 엣지 → 게이트웨이 → 엣지 서버 → 네트워크 엣지(MEC) → 클라우드
- 아래로 갈수록 **가깝고 · 작고 · 전기를 적게 쓰고 · 많다.** 위로 갈수록 **크고 · 멀고 · 적다**
- MCU 는 RTOS 로 짧고 정확한 제어, 디바이스 엣지는 **ARM 리눅스**로 AI · 로봇 소프트웨어, 게이트웨이는 **통역**, 엣지 서버는 **현장 안 데이터센터**, MEC 는 **통신사 망 안의 엣지**
- AI 가속기는 GPU(뭐든 됨) · NPU/TPU(적은 전기, 맞는 모델만) · FPGA(짧고 일정한 지연, 만들기 어려움)
- 층끼리는 **MQTT**(브로커 · 토픽 · QoS · retain)를 많이 쓰고, 로봇 안에서는 **ROS 2 / DDS** 를 쓴다

다음 편은 이렇게 층이 많고 장비가 흩어져 있어서 **엣지가 어려운 이유**를 본다. 끊기는 네트워크, 작은 자원, ARM 과 x86 이 섞인 CPU, 원격 관리, 보안이다.

## 참고

- [Raspberry Pi 5 제품 페이지](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [NVIDIA Jetson Orin Nano 개발 키트 사용 안내](https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/)
- [NVIDIA 블로그: Jetson Orin Nano Super 개발 키트](https://developer.nvidia.com/blog/?p=93942)
- [CNX Software: Jetson Orin Nano Super (sparse · dense TOPS)](https://www.cnx-software.com/2024/12/18/249-nvidia-jetson-orin-nano-super-developer-kit-targets-generative-ai-applications-at-the-edge/)
- [NVIDIA Jetson AGX Orin](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/jetson-agx-orin/)
- [NVIDIA Jetson AGX Orin 기술 문서(PDF)](https://nvidia.com/content/dam/en-zz/Solutions/gtcf21/jetson-orin/nvidia-jetson-agx-orin-technical-brief.pdf)
- [Coral USB Accelerator 데이터시트(PDF)](https://coral.ai/static/files/Coral-USB-Accelerator-datasheet.pdf)
- [ETSI: Multi-access Edge Computing](https://www.etsi.org/technologies/multi-access-edge-computing)
- [MQTT 공식 사이트](https://mqtt.org/)
- [Eclipse Mosquitto](https://mosquitto.org/)

{% include series.html %}
