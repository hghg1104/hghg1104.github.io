---
title: "AI 인프라 기초 5 — GPU 나눠 쓰기: 통째 할당 · time-slicing · MPS · MIG · HAMi"
date: 2026-12-09 16:35:00 +0900
categories: [개발 도구 · 환경, AI 인프라]
tags: [ai-infra, gpu, kubernetes, gpu-sharing, time-slicing, mps, mig, hami, device-plugin]
toc: true
series: AI 인프라 기초
series_order: 5
image:
  path: /assets/img/posts/ai-infra-basics-gpu-sharing.svg
  alt: GPU 한 장을 나눠 쓰는 다섯 가지. 통째 할당은 회의실 한 팀 독점, time-slicing 은 시간을 쪼개 교대로, MPS 는 큰 책상에 여러 팀이 동시에, MIG 는 벽을 세워 작은 방 여러 개, HAMi 는 관리인이 메모리 한도를 지킨다
---

[4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})에서 쿠버네티스는 GPU 를 **장 단위로 통째로**만 준다는 걸 봤다. 파드가 자고 있어도 GPU 를 놓지 않는다. 비싼 GPU([H200 은 한 장에 차 한 대 값]({% post_url chat/2026-12-07-h200-arrived %})이다)가 하루 종일 놀 수 있다는 뜻이다.

그래서 **한 장을 여럿이 나눠 쓰는** 방법들이 나왔다. 이 글은 그 방법들을 비교하고, 그중 가장 쉬운 **time-slicing** 을 직접 켜서 잰다.

끝까지 읽으면 이런 질문에 답할 수 있다.

- 나눠 쓰는 방법은 몇 가지고, 무엇이 다른가?
- time-slicing 으로 4개 파드가 한 장을 쓰면 **각자 얼마나 느려지나?**
- "GPU 1/4 을 받았다"는 파드가 **메모리는 얼마나 쓸 수 있나?**
- 내 작업에는 어느 방법이 맞나?

## 1. 다섯 가지 방법 한눈에

![GPU 한 장을 나눠 쓰는 다섯 가지: 통째 · time-slicing · MPS · MIG · HAMi](/assets/img/posts/ai-infra-basics-gpu-sharing.svg){: w="960" h="504" }
_칸막이가 단단할수록 서로 덜 방해하지만, 나누는 방식이 덜 자유롭다_

GPU 를 **회의실**로 비유해 보자.

| 방법 | 회의실 비유 | 한 줄 설명 |
|---|---|---|
| **통째 할당** | 한 팀이 하루 종일 예약 | 4편의 기본. 한 파드가 한 장을 다 가진다 |
| **time-slicing** | 시간을 쪼개 여러 팀이 **교대로** 들어감 | GPU 가 작업들을 아주 짧게 번갈아 돌린다. 한 순간에는 한 팀만 있다 |
| **MPS** | 큰 책상 하나에 여러 팀이 **동시에** 앉음 | 여러 프로그램의 일을 한 GPU 에서 진짜로 **동시에** 돌린다 |
| **MIG** | 벽을 세워 **작은 방 여러 개**로 | GPU 를 하드웨어로 잘라 독립된 작은 GPU 여러 개로 만든다 |
| **HAMi** | 관리인이 돌며 "이 팀은 이만큼만" 감시 | 소프트웨어로 메모리 · 계산 한도를 걸어 준다(쿠버네티스 추가 부품) |

조금 더 자세히 나란히 놓으면 이렇다.

| | 통째 | time-slicing | MPS | MIG | HAMi |
|---|---|---|---|---|---|
| 나누는 곳 | — | GPU 의 **시간** | GPU 의 **계산 칸(SM)** | GPU **하드웨어 자체** | 소프트웨어(라이브러리 가로채기) |
| 동시에 도나 | — | 아니다. 번갈아 | 그렇다 | 그렇다(각자 다른 방) | 아래 방식에 따름 |
| 메모리 한도 | 한 장 전부 | **없다** | 걸 수 있다 | **하드웨어로 딱** 나뉨 | 걸 수 있다 |
| 서로 느려지게 하나 | — | 그렇다 | 그렇다(덜함) | 거의 안 한다 | 그렇다 |
| 한쪽이 죽으면 | — | 다른 쪽은 산다 | 같은 MPS 서버의 **다른 쪽도 멈출 수 있다** | 다른 쪽은 산다 | 다른 쪽은 산다 |
| 되는 GPU | 전부 | 전부 | 대부분(리눅스. WSL 은 안 됨) | A100 · H100 · A30 같은 **데이터센터 GPU만** | 대부분 |
| 쪼개는 크기 | — | 자유(복제 수) | 자유 | 정해진 몇 가지 모양 | 자유 |
| 설정 | — | 디바이스 플러그인 설정만 | 플러그인 설정 + MPS 데몬 | GPU 재설정(작업 멈추고) | 별도 설치 |

> "time-slicing 은 메모리 한도가 없다"가 이 글에서 가장 중요한 줄이다. 아래 실습에서 직접 확인한다.
{: .prompt-warning }

### MIG 는 어떻게 자르나

MIG 는 정해진 **모양(프로필)** 으로만 자를 수 있다. 실습에 쓰는 A30(24GB)은 이렇다.

| 프로필 | 계산(SM) | 메모리 | 한 장에서 몇 개 |
|---|---|---|---|
| `1g.6gb` | 1/4 | 6GB | 4개 |
| `2g.12gb` | 2/4 | 12GB | 2개 |
| `4g.24gb` | 전부 | 24GB | 1개 |

`2g.12gb` 1개 + `1g.6gb` 2개처럼 섞을 수도 있다. 쿠버네티스에는 `nvidia.com/mig-1g.6gb` 같은 **이름의 확장 자원**으로 보인다. 자르는 모양을 바꾸려면 그 GPU 를 쓰는 작업을 다 멈춰야 한다. 이번 A30 은 다른 일에도 같이 쓰는 GPU 라서, MIG 는 이 글에서 문서로만 다루고 따로 기회를 잡아 실습한다.

### MPS 는 왜 "동시에"가 되나

GPU 는 원래 프로그램(정확히는 CUDA 컨텍스트)마다 **따로 시간을 받아** 번갈아 돈다. MPS(Multi-Process Service)는 중간에 **MPS 서버** 하나를 두고, 여러 프로그램의 일을 그 서버 하나의 일처럼 모아서 GPU 에 넣는다. 그래서 한 프로그램이 SM 을 다 못 채울 때 남는 SM 을 다른 프로그램이 같이 쓸 수 있다. 대신 한 서버를 같이 쓰니 **한 프로그램의 심각한 오류가 다른 프로그램까지 멈출 수 있다.**

이 "안에서 어떻게 다른가"는 [GPU 기초 시리즈]({% post_url 2026-12-09-gpu-basics-study-map %}) 7편에서 깊게 본다. HAMi 는 [HAMi 글]({% post_url chat/2026-12-04-hami-gpu-sharing %})에 따로 정리했다.

## 2. 실습 준비

[4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})에서 만든 클러스터를 그대로 쓴다. 상태는 이렇다.

- kind 클러스터 `lab-gpu`, A30 1장이 붙은 노드 `lab-gpu-worker`
- 디바이스 플러그인(`kube-system` 의 `nvidia-device-plugin`)이 `volume-mounts` 방식 · 특권으로 돌고 있다
- 노드의 `nvidia.com/gpu` 는 **1**

실습용 네임스페이스를 다시 만든다.

```bash
kubectl create ns lab
```

### 부하를 줄 프로그램: nbody

NVIDIA 가 GPU 시험용으로 공개한 CUDA 예제 이미지를 쓴다. **nbody** 는 별(점) 수십만 개가 서로 끌어당기는 계산을 하는 프로그램으로, GPU 계산을 꽉 채운다. 끝나면 걸린 시간과 성능(GFLOP/s)을 찍는다.

```bash
cat > nbody.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: nbody-1
  namespace: lab
spec:
  runtimeClassName: nvidia
  restartPolicy: Never
  containers:
  - name: nbody
    image: nvcr.io/nvidia/k8s/cuda-sample:nbody-cuda11.7.1-ubuntu18.04
    args: ["nbody", "-benchmark", "-numbodies=524288"]
    resources:
      limits:
        nvidia.com/gpu: 1
EOF
```

## 3. 실습 ① 혼자 돌 때

먼저 나눠 쓰기 **없이** 혼자 돌려 기준을 잰다.

```bash
kubectl apply -f nbody.yaml
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod/nbody-1 -n lab --timeout=300s
kubectl logs nbody-1 -n lab | tail -3
kubectl delete pod nbody-1 -n lab
```

```text
524288 bodies, total time for 10 iterations: 7880.697 ms
= 348.799 billion interactions per second
= 6975.980 single-precision GFLOP/s at 20 flops per interaction
```

> **이렇게 나오면 맞다**: 마지막 세 줄이 나온다. 숫자는 GPU 마다 다르다. A30 에서 약 **7.9초**, **약 7,000 GFLOP/s** 가 나왔다. 처음에는 이미지를 받느라 몇십 초 더 걸린다.
{: .prompt-info }

## 4. 실습 ② time-slicing 켜기

time-slicing 은 디바이스 플러그인 **설정 파일** 몇 줄로 켠다. "GPU 1장을 4장인 것처럼 알려라"(복제 4개)다.

```bash
cat > time-slicing.yaml <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: nvidia-device-plugin-config
  namespace: kube-system
data:
  config.yaml: |
    version: v1
    sharing:
      timeSlicing:
        resources:
        - name: nvidia.com/gpu
          replicas: 4
EOF
kubectl apply -f time-slicing.yaml
```

플러그인이 이 파일을 읽게 한다. 4편의 `device-plugin.yaml` 에 **환경 변수 `CONFIG_FILE` 하나와 ConfigMap 을 붙이는 볼륨**을 더한 것이다.

```bash
cat > device-plugin-ts.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nvidia-device-plugin
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: nvidia-device-plugin
  template:
    metadata:
      labels:
        name: nvidia-device-plugin
    spec:
      runtimeClassName: nvidia
      nodeSelector:
        nvidia.com/gpu.present: "true"
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
      priorityClassName: system-node-critical
      containers:
      - name: nvidia-device-plugin
        image: nvcr.io/nvidia/k8s-device-plugin:v0.20.2
        env:
        - name: DEVICE_LIST_STRATEGY
          value: volume-mounts
        - name: CONFIG_FILE                  # 추가: 이 설정 파일을 읽어라
          value: /config/config.yaml
        securityContext:
          privileged: true
        volumeMounts:
        - name: device-plugins
          mountPath: /var/lib/kubelet/device-plugins
        - name: config                       # 추가: ConfigMap 을 /config 에
          mountPath: /config
      volumes:
      - name: device-plugins
        hostPath:
          path: /var/lib/kubelet/device-plugins
          type: Directory
      - name: config                         # 추가
        configMap:
          name: nvidia-device-plugin-config
EOF
kubectl apply -f device-plugin-ts.yaml
kubectl rollout status ds/nvidia-device-plugin -n kube-system
kubectl get node lab-gpu-worker -o jsonpath='{.status.capacity.nvidia\.com/gpu} {.status.allocatable.nvidia\.com/gpu}'; echo
```

```text
daemonset.apps/nvidia-device-plugin configured
daemon set "nvidia-device-plugin" successfully rolled out
4 4
```

> **이렇게 나오면 맞다**: GPU 가 `1` 에서 **`4`** 로 바뀐다. 실제 GPU 는 그대로 1장이다. 플러그인이 "4장 있다"고 **장부만** 바꿔 알린 것이다.
{: .prompt-info }

## 5. 실습 ③ 4개를 동시에 돌리면

같은 nbody 파드를 이름만 바꿔 4개 만든다.

```bash
for n in 1 2 3 4; do sed "s/name: nbody-1/name: nbody-$n/" nbody.yaml; echo ---; done > nbody-4.yaml
kubectl apply -f nbody-4.yaml
kubectl get pods -n lab -o wide
```

```text
pod/nbody-1 created
pod/nbody-2 created
pod/nbody-3 created
pod/nbody-4 created
NAME      READY   STATUS    RESTARTS   AGE   IP          NODE             ...
nbody-1   1/1     Running   0          8s    <파드 IP>   lab-gpu-worker   ...
nbody-2   1/1     Running   0          8s    <파드 IP>   lab-gpu-worker   ...
nbody-3   1/1     Running   0          8s    <파드 IP>   lab-gpu-worker   ...
nbody-4   1/1     Running   0          8s    <파드 IP>   lab-gpu-worker   ...
```

GPU 1장짜리 노드에 GPU 를 요청한 파드 4개가 **모두 Running** 이다. 4편에서는 두 번째부터 Pending 이었다. 다 끝나면 결과를 본다.

```bash
kubectl wait --for=jsonpath='{.status.phase}'=Succeeded pod --all -n lab --timeout=600s
for n in 1 2 3 4; do kubectl logs nbody-$n -n lab | grep -E 'total time|GFLOP'; done
```

```text
524288 bodies, total time for 10 iterations: 35262.516 ms
= 1559.037 single-precision GFLOP/s at 20 flops per interaction
524288 bodies, total time for 10 iterations: 35336.961 ms
= 1555.753 single-precision GFLOP/s at 20 flops per interaction
524288 bodies, total time for 10 iterations: 35326.164 ms
= 1556.228 single-precision GFLOP/s at 20 flops per interaction
524288 bodies, total time for 10 iterations: 35335.734 ms
= 1555.807 single-precision GFLOP/s at 20 flops per interaction
```

### 숫자 읽기

| | 혼자 | 4개 동시(각자) | 4개 합계 |
|---|---|---|---|
| 걸린 시간 | 7.9초 | **35.3초** | — |
| 성능 | 6,976 GFLOP/s | 1,556 GFLOP/s | 6,224 GFLOP/s |

여기서 읽을 것은 세 가지다.

**① 각자는 4배가 아니라 4.5배 느려졌다.** 넷이 시간을 똑같이 나눴다면 4배(31.5초)여야 한다. 실제로는 35.3초다.

**② 합계 성능이 혼자일 때의 약 89% 다.** GPU 가 작업을 번갈아 돌릴 때마다 **바꾸는 비용**(컨텍스트 전환)이 든다. 앞 작업의 상태를 치우고 다음 작업의 상태를 올리는 시간이다. 그 사이 GPU 는 계산을 못 한다. 4개가 나눠 쓴 대가로 전체 일의 약 11% 가 그렇게 사라졌다.

**③ 공평하긴 하다.** 4개가 거의 같은 시간(35.26~35.34초)에 끝났다. CUDA 는 time-slicing 때 시간을 **똑같이** 나눈다. 다르게 말하면 **급한 작업을 먼저 해 주는 기능이 없다.**

이게 실제로 뜻하는 바는 이렇다.

- 학습처럼 **오래 걸리고 급하지 않은** 작업 여러 개라면 나쁘지 않다. 4장을 살 돈으로 1장을 사서 89% 의 일을 했다
- **빨리 답해야 하는** 추론(예: 사용자가 기다리는 챗봇)이라면 곤란하다. 옆 파드가 일을 시작하는 순간 내 응답이 몇 배 느려진다. [2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})에서 본 p99 가 크게 튄다

> nbody 는 GPU 를 혼자서도 꽉 채우는 프로그램이다. GPU 를 조금씩만 쓰는 작업(예: 요청이 띄엄띄엄 오는 작은 추론 서버)끼리 나눠 쓰면 서로 방해가 훨씬 적다. 놀던 시간을 다른 파드가 쓰는 것이니, 그런 경우가 time-slicing 이 가장 득을 보는 경우다.
{: .prompt-tip }

## 6. 실습 ④ 메모리는 나눠지지 않는다

time-slicing 으로 받은 "GPU 1/4" 이 메모리도 1/4 일까? 직접 잡아 본다.

GPU 메모리를 원하는 만큼 잡고 버티는 작은 파이썬 프로그램이다. [GPU 기초 1편]({% post_url 2026-12-09-gpu-basics-anatomy %})처럼 드라이버 라이브러리(`libcuda`)만 쓴다. 컨테이너 툴킷이 GPU 와 함께 이 라이브러리도 넣어 주기 때문에, CUDA 가 안 깔린 보통 파이썬 이미지에서도 돈다.

```bash
cat > memhog.py <<'EOF'
# memhog.py — GPU 메모리를 N GiB 잡고 버틴다. CUDA 드라이버(libcuda)만 쓴다
import ctypes, sys, time
gib = int(sys.argv[1])
cuda = ctypes.CDLL("libcuda.so.1")
cuda.cuInit(0)
dev = ctypes.c_int(); cuda.cuDeviceGet(ctypes.byref(dev), 0)
ctx = ctypes.c_void_p(); cuda.cuDevicePrimaryCtxRetain(ctypes.byref(ctx), dev); cuda.cuCtxSetCurrent(ctx)
free, total = ctypes.c_size_t(), ctypes.c_size_t()
cuda.cuMemGetInfo_v2(ctypes.byref(free), ctypes.byref(total))
print(f"GPU 메모리 전체 {total.value / 2**30:.1f} GiB, 남은 것 {free.value / 2**30:.1f} GiB", flush=True)
ptr = ctypes.c_uint64()
r = cuda.cuMemAlloc_v2(ctypes.byref(ptr), ctypes.c_size_t(gib << 30))
if r != 0:
    print(f"{gib} GiB 잡기 실패: 오류 번호 {r}", flush=True)
    sys.exit(1)
print(f"{gib} GiB 잡음. 버티는 중", flush=True)
time.sleep(3600)
EOF
kubectl create configmap memhog -n lab --from-file=memhog.py
```

파드 `hog-a` 는 **14GiB** 를 잡는다.

```bash
cat > memhog.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: hog-a
  namespace: lab
spec:
  runtimeClassName: nvidia
  restartPolicy: Never
  containers:
  - name: hog
    image: python:3.12-slim
    command: ["python3", "/app/memhog.py", "14"]
    env:
    - name: NVIDIA_DRIVER_CAPABILITIES      # 컨테이너에 넣을 드라이버 기능(계산 + 관리 도구)
      value: compute,utility
    resources:
      limits:
        nvidia.com/gpu: 1                   # time-slicing 의 "1/4 장"
    volumeMounts:
    - name: app
      mountPath: /app
  volumes:
  - name: app
    configMap:
      name: memhog
EOF
kubectl delete -f nbody-4.yaml
kubectl apply -f memhog.yaml
kubectl logs hog-a -n lab
```

```text
GPU 메모리 전체 23.6 GiB, 남은 것 23.0 GiB
14 GiB 잡음. 버티는 중
```

"1/4 장"을 받은 파드가 **14GiB, 전체의 절반 넘게** 잡았다. 아무도 막지 않았다. 이번엔 `hog-b` 가 12GiB 를 잡아 본다.

```bash
sed 's/name: hog-a/name: hog-b/; s/"14"/"12"/' memhog.yaml | kubectl apply -f -
kubectl get pods -n lab
kubectl logs hog-b -n lab
```

```text
NAME    READY   STATUS    RESTARTS   AGE
hog-a   1/1     Running   0          32s
hog-b   0/1     Error     0          12s
GPU 메모리 전체 23.6 GiB, 남은 것 8.8 GiB
12 GiB 잡기 실패: 오류 번호 2
```

> **이렇게 나오면 맞다**: `hog-a` 는 Running, `hog-b` 는 Error. 오류 번호 2 는 `CUDA_ERROR_OUT_OF_MEMORY`(메모리 부족)다. GPU 메모리가 24GB 보다 작다면 숫자를 줄여서(예: 8 과 6) 해 본다. 두 수의 합이 GPU 메모리보다 크면 된다.
{: .prompt-info }

`hog-b` 도 똑같이 "1/4 장"을 받았지만 **먼저 온 `hog-a` 가 메모리를 다 가져가서** 시작도 못 했다. 쿠버네티스 장부로는 둘 다 GPU 를 정상적으로 받았다. 실제 서비스라면 `hog-b` 자리에 있던 추론 서버가 **메모리 부족으로 죽는** 장면이다.

time-slicing 의 복제 수는 **"몇 명이 들어갈 수 있나"일 뿐, "각자 얼마나 쓸 수 있나"가 아니다.** 그래서 time-slicing 을 쓸 때는 각 파드가 쓸 메모리를 사람이 미리 맞춰야 한다(예: PyTorch 의 메모리 비율 설정, vLLM 의 `--gpu-memory-utilization`). 이걸 시스템이 강제해 주는 게 MPS 의 메모리 한도, MIG 의 하드웨어 분할, HAMi 의 소프트웨어 한도다.

> 플러그인 설정에 `failRequestsGreaterThanOne: true` 를 넣는 것이 [공식 문서](https://github.com/NVIDIA/k8s-device-plugin#with-cuda-time-slicing)의 권장이다. time-slicing 에서 `nvidia.com/gpu: 2` 를 요청해도 계산을 2배 받는 게 아니라서, 오해하지 않게 1 넘는 요청을 아예 거절하는 옵션이다.
{: .prompt-tip }

## 7. 그래서 무엇을 쓰나

| 상황 | 추천 | 이유 |
|---|---|---|
| 큰 학습 · 큰 모델 서빙 | **통째** | 한 장을 다 쓴다. 나눌 이유가 없다 |
| 개발 · 실습 · 노트북처럼 띄엄띄엄 쓰는 작업 여러 개 | **time-slicing** | 설정이 가장 쉽다. 메모리는 각자 조심 |
| 작은 추론 서버 여러 개를 같이 빠르게 | **MPS** 또는 **MIG** | 동시에 돈다. 메모리 한도도 걸 수 있다 |
| 서로 모르는 팀끼리, 확실한 격리가 필요 | **MIG** | 하드웨어 칸막이. 대신 데이터센터 GPU 만, 모양이 정해져 있다 |
| GeForce 등 MIG 가 없는 GPU 에서 메모리 한도가 필요 | **HAMi** | 소프트웨어로 한도를 건다 |

정답은 하나가 아니다. 같은 클러스터 안에서도 노드마다 다르게 설정하는 경우가 많다(디바이스 플러그인은 노드 라벨로 노드마다 다른 설정을 고를 수 있다).

## 8. 끝정리

실습 네임스페이스를 지우고, 플러그인을 4편 상태(나눠 쓰기 없음)로 되돌린다.

```bash
kubectl delete ns lab
kubectl apply -f device-plugin.yaml                     # 4편 마지막의 YAML
kubectl delete configmap nvidia-device-plugin-config -n kube-system
kubectl rollout status ds/nvidia-device-plugin -n kube-system
kubectl get node lab-gpu-worker -o jsonpath='{.status.allocatable.nvidia\.com/gpu}'; echo
```

```text
1
```

> **이렇게 나오면 맞다**: GPU 가 다시 `1` 이다.
{: .prompt-info }

## 9. 정리

| 질문 | 답 |
|---|---|
| 왜 나눠 쓰나? | 통째 할당은 GPU 가 놀아도 못 빌려준다. 비싼 GPU 를 아끼려고 |
| time-slicing 은? | 시간을 쪼개 번갈아 돈다. 설정이 쉽다. **메모리 한도 없음** |
| 4개가 나눠 쓰면? | 이번 실험에서 각자 4.5배 느려지고, 전체 일은 혼자일 때의 89%. 바꾸는 비용 때문 |
| "1/4 장"의 메모리는? | 정해져 있지 않다. 먼저 잡는 쪽이 다 가져간다(14GiB 잡음, 다음 파드 실패) |
| MPS 는? | 동시에 돈다. 메모리 · 계산 한도 가능. 한쪽 오류가 같은 서버의 다른 쪽에 번질 수 있다 |
| MIG 는? | 하드웨어로 자른다. 격리가 가장 확실. 데이터센터 GPU 만, 모양이 정해져 있다 |
| HAMi 는? | 쿠버네티스용 추가 부품. 소프트웨어로 메모리 · 계산 한도를 건다 |

## 다음 편

지금까지는 파드가 "GPU 1장", "1/4 장"을 **직접 적어서** 요청했다. 그런데 이 작업에 GPU 가 얼마나 필요한지, NPU 로 보내도 되는지는 누가 정할까? 6편에서는 파드가 만들어지기 **전에** 이걸 정하는 부품(웹훅 · 오퍼레이터)과 스케줄러가 일을 어떻게 나누는지 본다.

## 참고

- [NVIDIA — k8s-device-plugin: Shared Access to GPUs (time-slicing · MPS)](https://github.com/NVIDIA/k8s-device-plugin#shared-access-to-gpus)
- [NVIDIA — GPU Operator: Time-Slicing GPUs in Kubernetes](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/gpu-sharing.html)
- [NVIDIA — Multi-Process Service(MPS) 문서](https://docs.nvidia.com/deploy/mps/index.html)
- [NVIDIA — Multi-Instance GPU(MIG) 사용자 가이드: 지원 프로필](https://docs.nvidia.com/datacenter/tesla/mig-user-guide/index.html)
- [NVIDIA — CUDA Samples: nbody](https://github.com/NVIDIA/cuda-samples)
- [CUDA Driver API — 오류 코드(CUresult)](https://docs.nvidia.com/cuda/cuda-driver-api/group__CUDA__TYPES.html)
- [HAMi 프로젝트](https://github.com/Project-HAMi/HAMi)

{% include series.html %}
