---
title: "쿠버네티스 실습 3 — 일부러 망가뜨리기: 파드가 안 뜨는 다섯 가지를 만들고 고치기"
date: 2026-12-08 11:00:00 +0900
categories: [쿠버네티스, 실습]
tags: [kubernetes, k3s, troubleshooting, pending, imagepullbackoff, crashloopbackoff, oomkilled, readiness, kubectl]
toc: true
series: 쿠버네티스 실습
series_order: 3
image:
  path: /assets/img/posts/k8s-lab-break-and-fix.svg
  alt: 파드가 1/1 Running 이 되기까지 스케줄러, kubelet, 컨테이너, 커널, readiness 다섯 관문을 지나고, 각 관문에서 막히면 Pending, ImagePullBackOff, CrashLoopBackOff, OOMKilled, Running 0/1 로 보인다는 그림. 각 칸 아래에 먼저 볼 명령이 적혀 있다
---

쿠버네티스를 쓰다 보면 파드가 안 뜨는 일이 생긴다. 처음에는 `Pending`, `CrashLoopBackOff` 같은 글자만 보고 어디서부터 봐야 할지 막막하다.

그런데 파드가 안 뜨는 이유는 생각보다 몇 가지 안 된다. 이번 실습에서는 **자주 만나는 고장 다섯 가지를 일부러 만들고**, 매번 같은 순서로 원인을 찾아 고친다. 한 번 직접 망가뜨려 보면 다음에 진짜 고장이 났을 때 덜 당황한다.

> 바탕 글: [실습 2편 이벤트로 따라가기]({% post_url 2026-12-07-k8s-lab-lifecycle-events %}) · [기초 3편 파드 자세히]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}) · [기초 8편 자원 · QoS · OOM]({% post_url 2026-12-03-k8s-basics-resources %}).
> 안 읽었어도 따라 할 수 있게 썼다. 아래 출력은 전부 K3s 1.32 클러스터에서 실제로 돌린 결과다.
{: .prompt-info }

![파드가 지나는 다섯 관문과 막혔을 때의 STATUS](/assets/img/posts/k8s-lab-break-and-fix.svg){: w="960" h="504" }
_막힌 관문마다 STATUS 가 다르게 보인다. 그래서 STATUS 가 첫 번째 단서다_

## 0. 준비

- 쿠버네티스 1.32 (K3s), 노드 1대. [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s 설치 그대로면 되고, sudo 없이 `kubectl` 이 되는 상태를 기준으로 쓴다
- 인터넷이 되어야 한다(이미지 `nginx:1.27-alpine` · `busybox:1.37` · `python:3.12-alpine` 을 받는다)
- 모든 명령에 `-n lab` 을 붙인다. 실습용 네임스페이스 `lab` 안에서만 놀고, 끝에 통째로 지운다

```bash
kubectl create ns lab
```

```
namespace/lab created
```

### 터미널을 두 개 띄운다

[실습 2편]({% post_url 2026-12-07-k8s-lab-lifecycle-events %})처럼 **터미널 B** 에는 파드 상태를 계속 띄워 둔다. 망가지는 모습이 실시간으로 보인다.

```bash
# 터미널 B
kubectl get pods -n lab -w
```

명령은 전부 **터미널 A** 에서 친다.

## 1. 고치는 순서: 세 줄이면 된다

고장이 뭐든 보는 순서는 같다.

| 순서 | 명령 | 여기서 알 수 있는 것 |
|---|---|---|
| ① | `kubectl get pods -n lab` | **STATUS** 칸. 어느 관문에서 막혔는지 대충 안다 |
| ② | `kubectl describe pod -n lab -l app=<이름>` | 맨 아래 **Events** 와 **Last State**. 누가(어느 부품이) 무슨 이유로 막았는지 |
| ③ | `kubectl logs deploy/<이름> -n lab --previous` | 컨테이너 안 프로그램이 **죽기 직전에 남긴 말** |

`-l app=<이름>` 은 "이 라벨이 붙은 파드"라는 뜻이다. 파드 이름 끝의 무작위 글자를 복사할 필요가 없어서 편하다.

[실습 2편]({% post_url 2026-12-07-k8s-lab-lifecycle-events %}) 끝에서 말한 대로, Events 의 **From(누가)** 칸이 핵심이다. `default-scheduler` 가 불평하면 스케줄러 단계에서, `kubelet` 이 불평하면 노드에서 컨테이너를 띄우는 단계에서 막힌 것이다.

이제 하나씩 망가뜨려 보자. 각 고장은 **망가뜨리기 → 증상 → 원인 찾기 → 고치기 → 확인 → 지우기** 순서로 간다.

## 2. 고장 ① 이미지 이름 오타 — ImagePullBackOff

### 망가뜨리기

아래를 `pull.yaml` 로 저장한다. 이미지 태그를 `alpine` 이 아니라 **`alpne`** 로 잘못 적었다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pull
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pull
  template:
    metadata:
      labels:
        app: pull
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpne
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
```

```bash
kubectl apply -f pull.yaml -n lab
```

```
deployment.apps/pull created
```

### 증상

터미널 B(또는 `kubectl get pods -n lab`)에 이렇게 보인다. 5초 간격으로 찍은 것이다.

```
pull-6bcb95d9b8-8jkck   0/1   ErrImagePull       0     5s
pull-6bcb95d9b8-8jkck   0/1   ErrImagePull       0     10s
pull-6bcb95d9b8-8jkck   0/1   ImagePullBackOff   0     15s
pull-6bcb95d9b8-8jkck   0/1   ImagePullBackOff   0     20s
pull-6bcb95d9b8-8jkck   0/1   ImagePullBackOff   0     25s
pull-6bcb95d9b8-8jkck   0/1   ErrImagePull       0     30s
```

- **ErrImagePull**: 이미지를 받다가 실패했다
- **ImagePullBackOff**: "또 실패할 테니 **잠깐 쉬었다가** 다시 받아 볼게"(BackOff = 물러서기). 쉬는 시간은 갈수록 길어진다
- 둘이 번갈아 나오는 게 정상이다. RESTARTS 는 0 이다. 컨테이너를 **만들어 본 적도 없으니** 다시 시작한 적도 없다

### 원인 찾기

```bash
kubectl describe pod -n lab -l app=pull
```

출력이 길다. **맨 아래 Events** 만 보면 된다.

```
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  36s                default-scheduler  Successfully assigned lab/pull-6bcb95d9b8-8jkck to <노드>
  Normal   Pulling    22s (x2 over 36s)  kubelet            Pulling image "nginx:1.27-alpne"
  Warning  Failed     21s (x2 over 35s)  kubelet            Failed to pull image "nginx:1.27-alpne": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/library/nginx:1.27-alpne": failed to resolve reference "docker.io/library/nginx:1.27-alpne": docker.io/library/nginx:1.27-alpne: not found
  Warning  Failed     21s (x2 over 35s)  kubelet            Error: ErrImagePull
  Normal   BackOff    8s (x2 over 34s)   kubelet            Back-off pulling image "nginx:1.27-alpne"
  Warning  Failed     8s (x2 over 34s)   kubelet            Error: ImagePullBackOff
```

위에서부터 읽으면 이야기가 된다.

1. `Scheduled` — 스케줄러는 **통과**했다. 노드는 정해졌다
2. `Pulling` — kubelet 이 이미지를 받으러 갔다
3. `Failed … not found` — **그런 이미지가 없다.** 결정적 단서다
4. `(x2 over 36s)` — 같은 일이 36초 동안 2번 있었다는 뜻이다

`not found` 가 아니라 다른 말이 나오면 원인도 다르다.

| Message 에 보이는 말 | 흔한 원인 |
|---|---|
| `not found` | 이미지 이름 · 태그 오타, 없는 버전 |
| `unauthorized`, `pull access denied` | 비공개 저장소인데 로그인 정보(imagePullSecrets)가 없음 |
| `i/o timeout`, `dial tcp` | 노드에서 저장소로 인터넷이 안 됨 |

### 고치기

파일의 오타를 고치고 다시 apply 한다. 아래 `sed` 는 파일 안의 `1.27-alpne` 를 `1.27-alpine` 으로 바꾼다. 편집기로 직접 고쳐도 된다.

```bash
sed -i 's/1.27-alpne/1.27-alpine/' pull.yaml
grep image: pull.yaml
kubectl apply -f pull.yaml -n lab
```

```
        image: nginx:1.27-alpine
deployment.apps/pull configured
```

### 확인

```bash
kubectl get pods -n lab
kubectl get rs -n lab
```

```
NAME                    READY   STATUS    RESTARTS   AGE
pull-697cbcd45f-jbv8x   1/1     Running   0          9s

NAME              DESIRED   CURRENT   READY   AGE
pull-697cbcd45f   1         1         1       9s
pull-6bcb95d9b8   0         0         0       49s
```

파드 이름의 가운데 글자(`6bcb95d9b8` → `697cbcd45f`)가 바뀌었다. 이미지를 고친 건 **파드 틀(template)이 바뀐 것**이라, [실습 2편 7장]({% post_url 2026-12-07-k8s-lab-lifecycle-events %})의 버전 바꾸기와 똑같이 레플리카셋이 새로 생겼다. 고장 난 옛 레플리카셋은 0개로 줄었다.

### 지우기

```bash
kubectl delete -f pull.yaml -n lab
```

```
deployment.apps "pull" deleted
```

## 3. 고장 ② 자원을 너무 많이 달라고 함 — Pending

### 망가뜨리기

`big.yaml` 로 저장한다. CPU 를 **100개** 예약해 달라고 했다. 실습 노드에는 CPU 가 100개보다 훨씬 적다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: big
spec:
  replicas: 1
  selector:
    matchLabels:
      app: big
  template:
    metadata:
      labels:
        app: big
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        resources:
          requests:
            cpu: "100"
            memory: 16Mi
          limits:
            memory: 64Mi
```

```bash
kubectl apply -f big.yaml -n lab
```

```
deployment.apps/big created
```

### 증상

```bash
kubectl get pods -n lab -o wide
```

```
NAME                   READY   STATUS    RESTARTS   AGE   IP       NODE     NOMINATED NODE   READINESS GATES
big-5b5dd59bbc-69m95   0/1     Pending   0          8s    <none>   <none>   <none>           <none>
```

**NODE 칸이 `<none>`** 이다. 아직 어느 노드에도 배정되지 않았다는 뜻이다. 아무리 기다려도 이대로다.

### 원인 찾기

```bash
kubectl describe pod -n lab -l app=big
```

```
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  8s    default-scheduler  0/1 nodes are available: 1 Insufficient cpu. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```

- From 이 **`default-scheduler`** 다. 스케줄러 관문에서 막혔다
- `0/1 nodes are available` — 노드 1대 중 들어갈 수 있는 노드가 0대
- `1 Insufficient cpu` — 그 1대는 **CPU 가 모자라서** 안 된다
- `No preemption victims found` — 우선순위가 낮은 파드를 쫓아내서 자리를 만드는 방법(preemption)도 안 된다

노드가 내줄 수 있는 CPU 는 이렇게 본다.

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.allocatable.cpu
```

여기 나오는 숫자보다 `requests.cpu` 가 크면 그 파드는 영영 못 뜬다.

> 스케줄러가 보는 건 **실제로 얼마나 쓰는지가 아니라 `requests`(예약) 합계**다. 노드가 한가해 보여도 다른 파드들이 예약을 많이 잡아 두었으면 Pending 이 된다. 자세한 건 [기초 7편 스케줄러]({% post_url 2026-11-27-k8s-basics-scheduling %})와 [기초 8편 1장]({% post_url 2026-12-03-k8s-basics-resources %})에 있다.
{: .prompt-tip }

Pending 의 다른 흔한 원인도 Message 에 그대로 적혀 나온다.

| Message 에 보이는 말 | 흔한 원인 |
|---|---|
| `Insufficient cpu`, `Insufficient memory` | requests 가 노드 여유보다 큼 |
| `didn't match Pod's node affinity/selector` | nodeSelector · affinity 에 맞는 노드가 없음 |
| `had untolerated taint` | 노드에 taint 가 있는데 파드에 toleration 이 없음 |
| `unbound immediate PersistentVolumeClaims` | 붙일 저장소(PVC)가 아직 준비 안 됨 |

### 고치기

CPU 예약을 `10m`(CPU 0.01개)로 줄인다.

```bash
sed -i 's/cpu: "100"/cpu: 10m/' big.yaml
grep cpu: big.yaml
kubectl apply -f big.yaml -n lab
```

```
            cpu: 10m
deployment.apps/big configured
```

### 확인

```bash
kubectl get pods -n lab
```

```
NAME                   READY   STATUS    RESTARTS   AGE
big-865bdc9b6d-tm8sw   1/1     Running   0          6s
```

이벤트를 보면 새 파드는 바로 `Scheduled` 됐고, Pending 이던 옛 파드는 레플리카셋이 치웠다.

```
default-scheduler       Pod          Scheduled           Successfully assigned lab/big-865bdc9b6d-tm8sw to <노드>
replicaset-controller   ReplicaSet   SuccessfulDelete    Deleted pod: big-5b5dd59bbc-69m95
deployment-controller   Deployment   ScalingReplicaSet   Scaled down replica set big-5b5dd59bbc from 1 to 0
```

### 지우기

```bash
kubectl delete -f big.yaml -n lab
```

## 4. 고장 ③ 시작하자마자 죽음 — CrashLoopBackOff

### 망가뜨리기

실제 서비스에서 가장 흔한 고장이다. 프로그램이 **필요한 설정이 없어서** 켜지자마자 에러를 내고 끝나는 경우다.

`crash.yaml` 로 저장한다. 환경 변수 `DB_HOST` 가 없으면 에러를 찍고 `exit 1` 로 끝나는 작은 프로그램이다. 그런데 YAML 에 `DB_HOST` 를 안 넣었다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crash
spec:
  replicas: 1
  selector:
    matchLabels:
      app: crash
  template:
    metadata:
      labels:
        app: crash
    spec:
      containers:
      - name: app
        image: busybox:1.37
        command:
        - sh
        - -c
        - |
          echo "starting app..."
          if [ -z "$DB_HOST" ]; then
            echo "error: DB_HOST is not set"
            exit 1
          fi
          echo "connected to $DB_HOST"
          sleep 3600
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
```

```bash
kubectl apply -f crash.yaml -n lab
```

### 증상

7초 간격으로 찍은 것이다.

```
crash-7fcd6bd755-pd2rw   0/1   CrashLoopBackOff   1 (3s ago)    7s
crash-7fcd6bd755-pd2rw   0/1   CrashLoopBackOff   1 (17s ago)   21s
crash-7fcd6bd755-pd2rw   0/1   Error              2 (24s ago)   28s
crash-7fcd6bd755-pd2rw   0/1   CrashLoopBackOff   2 (15s ago)   36s
crash-7fcd6bd755-pd2rw   0/1   Error              3 (29s ago)   50s
crash-7fcd6bd755-pd2rw   0/1   CrashLoopBackOff   3 (17s ago)   65s
```

- **RESTARTS 가 계속 늘어난다.** 고장 ① 과 다른 점이다. 컨테이너는 **떴다가 죽는다**
- `1 (3s ago)` 는 "1번 다시 시작했고, 마지막 재시작은 3초 전"이라는 뜻
- **Error** 는 방금 죽은 순간, **CrashLoopBackOff** 는 "다시 띄우기 전에 쉬는 중"이다. 쉬는 시간은 10초, 20초, 40초… 로 두 배씩 늘고 최대 5분까지 간다([기초 3편 2장]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}))

### 원인 찾기

먼저 describe 로 **어떻게 죽었는지** 본다.

```bash
kubectl describe pod -n lab -l app=crash
```

Events 보다 위쪽, 컨테이너 칸의 **State · Last State** 를 본다.

```
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Ready:          False
    Restart Count:  3
```

```
Events:
  Type     Reason     Age                From     Message
  ----     ------     ----               ----     -------
  Normal   Created    41s (x4 over 85s)  kubelet  Created container: app
  Normal   Started    41s (x4 over 85s)  kubelet  Started container app
  Warning  BackOff    3s (x8 over 84s)   kubelet  Back-off restarting failed container app in pod crash-7fcd6bd755-pd2rw_lab(…)
```

- `Started (x4)` — kubelet 은 컨테이너를 **4번이나 잘 띄웠다.** 쿠버네티스 쪽 문제가 아니다
- `Exit Code: 1` — 프로그램이 **스스로 "실패"라고 하며 끝났다**

쿠버네티스는 "죽었다"까지만 안다. **왜** 죽었는지는 프로그램만 안다. 그래서 로그를 본다.

```bash
kubectl logs deploy/crash -n lab --previous
```

```
starting app...
error: DB_HOST is not set
```

원인이 나왔다. `--previous` 는 **방금 죽은 컨테이너**의 로그를 보여 준다. 이게 없으면 새로 뜬 컨테이너의 로그를 보는데, 막 떠서 아무것도 없거나 이미 또 죽은 뒤일 수 있다. CrashLoopBackOff 에서는 **`--previous` 를 습관처럼** 붙인다.

### 고치기

`DB_HOST` 를 넣어 준다. 이번에는 파일을 고치는 대신 `kubectl set env` 로 바로 넣어 본다.

```bash
kubectl set env deployment/crash DB_HOST=db.example.com -n lab
```

```
deployment.apps/crash env updated
```

> `kubectl set env` 는 급할 때 쓰는 지름길이다. 이렇게 고치면 **파일(crash.yaml)에는 남지 않는다.** 실제로는 YAML 의 컨테이너 아래에 `env:` 로 적어 두고 apply 하는 게 정석이다. 그래야 다음 사람이 같은 실수를 안 한다. 설정을 넣는 방법(env · 컨피그맵 · 시크릿)은 [기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %})에 있다.
{: .prompt-warning }

### 확인

```bash
kubectl get pods -n lab
kubectl logs deploy/crash -n lab
```

```
NAME                    READY   STATUS    RESTARTS   AGE
crash-b8df4d699-xsg4h   1/1     Running   0          8s

starting app...
connected to db.example.com
```

### 지우기

```bash
kubectl delete -f crash.yaml -n lab
```

지우면 터미널 B 에서 파드가 **30초 가까이 Terminating** 에 머물다가 `Error` 로 끝나는 게 보인다.

```
crash-b8df4d699-xsg4h   1/1   Terminating   0     20s
…
crash-b8df4d699-xsg4h   0/1   Error         0     44s
```

이것도 공부 거리다. 이 컨테이너의 1번 프로세스는 `sh` 인데, 셸은 1번 프로세스로 돌 때 SIGTERM 을 받아도 **무시**한다. 그래서 쿠버네티스는 기본 유예 시간 30초를 꽉 채워 기다린 뒤 SIGKILL 로 강제로 끝낸다. 강제로 죽었으니 상태가 `Error` 다. 고장 ① · ② 의 nginx 는 SIGTERM 을 받자마자 스스로 끝나서 금방 사라졌다. 자세한 건 [기초 3편 6장 SIGTERM, 30초, SIGKILL]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})에 있다.

## 5. 고장 ④ 메모리 상한을 넘음 — OOMKilled

### 망가뜨리기

`oom.yaml` 로 저장한다. 시작하자마자 **100MB** 를 메모리에 올리는 파이썬 프로그램인데, 메모리 상한(limits)은 **64Mi** 로 줬다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: oom
spec:
  replicas: 1
  selector:
    matchLabels:
      app: oom
  template:
    metadata:
      labels:
        app: oom
    spec:
      containers:
      - name: app
        image: python:3.12-alpine
        command:
        - python
        - -c
        - |
          import time
          print("loading 100MB of data...", flush=True)
          data = b"x" * (100 * 1024 * 1024)
          print("loaded", flush=True)
          time.sleep(3600)
        resources:
          requests:
            cpu: 10m
            memory: 64Mi
          limits:
            memory: 64Mi
```

```bash
kubectl apply -f oom.yaml -n lab
```

### 증상

6초 간격으로 찍은 것이다.

```
oom-5b767959dc-jm6t7   0/1   OOMKilled          0             6s
oom-5b767959dc-jm6t7   0/1   CrashLoopBackOff   1 (7s ago)    12s
oom-5b767959dc-jm6t7   0/1   OOMKilled          2 (19s ago)   24s
oom-5b767959dc-jm6t7   0/1   CrashLoopBackOff   2 (14s ago)   36s
oom-5b767959dc-jm6t7   0/1   OOMKilled          3 (33s ago)   55s
```

고장 ③ 과 거의 같은데, 죽은 순간의 글자가 `Error` 가 아니라 **`OOMKilled`** 다. 죽는 이유가 다르다.

### 원인 찾기

```bash
kubectl describe pod -n lab -l app=oom
```

```
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
    Ready:          False
    Restart Count:  3
```

- `Reason: OOMKilled` — 메모리 상한을 넘어서 **커널이 죽였다**
- `Exit Code: 137` — 128 + 9. 9번 신호(SIGKILL)로 죽었다는 뜻이다. 프로그램이 정리할 틈 없이 바로 끊겼다

로그도 보자.

```bash
kubectl logs deploy/oom -n lab --previous
```

```
loading 100MB of data...
```

`loaded` 가 안 찍혔다. 프로그램은 **에러 메시지도 못 남기고** 데이터를 올리던 중에 죽었다. OOM 은 로그에 원인이 안 남는 경우가 많다. 그래서 OOM 은 **로그가 아니라 describe 의 Last State** 에서 찾는다.

> 여기서 죽인 건 kubelet 이 아니라 **리눅스 커널**이다. limits.memory 는 컨테이너의 cgroup 파일 `memory.max` 가 되고, 넘으면 커널의 OOM killer 가 그 안의 프로세스를 죽인다. 그래서 Events 에 따로 "OOM" 이벤트가 안 찍힌다. 이 과정은 [기초 8편 2장 · 4장]({% post_url 2026-12-03-k8s-basics-resources %})에서 직접 cgroup 파일을 열어 확인했다.
{: .prompt-info }

### 고치기

여기서는 메모리 상한을 **192Mi** 로 올린다. 아래 `sed` 는 `memory: 64Mi` 인 두 줄(requests · limits)을 모두 바꾼다.

```bash
sed -i 's/memory: 64Mi/memory: 192Mi/' oom.yaml
grep memory: oom.yaml
kubectl apply -f oom.yaml -n lab
```

```
            memory: 192Mi
            memory: 192Mi
deployment.apps/oom configured
```

> 실제로는 무작정 올리기 전에 **"이 프로그램이 원래 얼마를 써야 정상인가"**를 먼저 따진다. 정상 사용량이 상한보다 크면 상한을 올리고, 쓰면 쓸수록 계속 늘어난다면(메모리 누수) 상한을 올려 봐야 죽는 시점만 늦어진다.
{: .prompt-tip }

### 확인

```bash
kubectl get pods -n lab
kubectl logs deploy/oom -n lab
```

```
NAME                  READY   STATUS    RESTARTS   AGE
oom-5c99d764c-hkq7m   1/1     Running   0          10s

loading 100MB of data...
loaded
```

실제로 얼마를 쓰는지는 `kubectl top` 으로 본다. K3s 에는 이 숫자를 모으는 metrics-server 가 기본으로 들어 있다. 파드가 뜬 직후에는 `error: metrics not available yet` 이 나오니 1분쯤 기다렸다 친다.

```bash
kubectl top pod -n lab
```

```
NAME                  CPU(cores)   MEMORY(bytes)
oom-5c99d764c-hkq7m   0m           103Mi
```

103Mi 를 쓰고 있다. 64Mi 상한으로는 처음부터 살 수 없었던 프로그램이다.

### 지우기

```bash
kubectl delete -f oom.yaml -n lab
```

## 6. 고장 ⑤ Running 인데 손님을 못 받음 — 0/1 Running

마지막은 가장 헷갈리는 고장이다. **STATUS 는 Running 인데 서비스가 안 된다.**

### 망가뜨리기

`ready.yaml` 로 저장한다. 파드 2개짜리 nginx 와 그 앞의 서비스다. [실습 2편]({% post_url 2026-12-07-k8s-lab-lifecycle-events %})의 `web.yaml` 과 거의 같은데, **readiness 검사 주소를 `/healthz`** 로 적었다. nginx 기본 설정에는 그런 주소가 없다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ready
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ready
  template:
    metadata:
      labels:
        app: ready
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        readinessProbe:
          httpGet:
            path: /healthz
            port: 80
          periodSeconds: 2
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
---
apiVersion: v1
kind: Service
metadata:
  name: ready
spec:
  selector:
    app: ready
  ports:
  - port: 80
    targetPort: 80
```

```bash
kubectl apply -f ready.yaml -n lab
```

```
deployment.apps/ready created
service/ready created
```

### 증상

```bash
kubectl get pods -n lab
kubectl get endpoints ready -n lab
```

```
NAME                     READY   STATUS    RESTARTS   AGE
ready-575557d979-568xx   0/1     Running   0          15s
ready-575557d979-lg4t4   0/1     Running   0          15s

NAME    ENDPOINTS   AGE
ready               16s
```

- STATUS 는 **Running**, RESTARTS 는 **0**. 겉보기엔 멀쩡하다
- 그런데 READY 가 **0/1** 이고, 서비스 **ENDPOINTS 가 비어 있다**

진짜로 접속이 안 되는지, 같은 네임스페이스에 임시 파드를 하나 띄워서 서비스 이름으로 접속해 본다(`--rm` 이라 끝나면 알아서 지워진다).

```bash
kubectl run tmp --rm -i --restart=Never --image=busybox:1.37 -n lab -- wget -qO- -T 3 http://ready
```

```
wget: can't connect to remote host (<서비스 IP>): Connection refused
pod "tmp" deleted
```

서비스는 있는데 보낼 파드가 하나도 없어서 거절당했다.

### 원인 찾기

```bash
kubectl describe pod -n lab -l app=ready
```

파드가 2개라 describe 도 2개가 나온다. 첫 번째 것의 Events 만 보면 된다.

```
Events:
  Type     Reason     Age               From     Message
  ----     ------     ----              ----     -------
  Normal   Started    15s               kubelet  Started container nginx
  Warning  Unhealthy  1s (x8 over 14s)  kubelet  Readiness probe failed: HTTP probe failed with statuscode: 404
```

kubelet 이 2초마다 `/healthz` 를 찔러 봤는데 **404(그런 주소 없음)** 가 돌아왔다. 그래서 "아직 손님 받을 준비가 안 됐다"(READY 0/1)고 판단했고, 서비스는 준비 안 된 파드에 트래픽을 보내지 않는다.

nginx 로그에서도 kubelet 이 찌르는 모습이 보인다(`kube-probe` 가 kubelet 이다).

```bash
kubectl logs deploy/ready -n lab --tail=2
```

```
<노드 쪽 IP> - - [08/Dec/2026:02:19:40 +0000] "GET /healthz HTTP/1.1" 404 153 "-" "kube-probe/1.32" "-"
2026/12/08 02:19:40 [error] 37#37: *8 open() "/usr/share/nginx/html/healthz" failed (2: No such file or directory), …
```

> readiness 가 실패하면 **재시작하지 않는다.** 트래픽만 끊는다. 그래서 RESTARTS 가 0 이고 STATUS 가 Running 이라 얼핏 멀쩡해 보인다. 실패하면 재시작하는 건 liveness 검사다. 둘의 차이는 [기초 3편 4장 프로브]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})에 있다.
{: .prompt-warning }

### 고치기

검사 주소를 nginx 에 실제로 있는 `/` 로 바꾼다.

```bash
sed -i 's#path: /healthz#path: /#' ready.yaml
grep path: ready.yaml
kubectl apply -f ready.yaml -n lab
```

```
            path: /
deployment.apps/ready configured
service/ready unchanged
```

### 확인

```bash
kubectl get pods -n lab
kubectl get endpoints ready -n lab
kubectl run tmp --rm -i --restart=Never --image=busybox:1.37 -n lab -- wget -qO- -T 3 http://ready
```

```
NAME                   READY   STATUS    RESTARTS   AGE
ready-6648549c-7dkrv   1/1     Running   0          11s
ready-6648549c-sdrtx   1/1     Running   0          12s

NAME    ENDPOINTS                     AGE
ready   <파드 IP>:80,<파드 IP>:80     37s

<!DOCTYPE html>
…
<title>Welcome to nginx!</title>
…
pod "tmp" deleted
```

READY 1/1, 엔드포인트에 IP 2개, 접속하면 nginx 첫 화면이 온다.

> 비슷한 고장: 파드는 1/1 인데 엔드포인트가 비어 있으면 **서비스의 `selector` 와 파드 라벨이 다른** 경우가 많다(`app: ready` 를 `app: redy` 로 적는 식). `kubectl get pods -n lab --show-labels` 로 라벨을 나란히 비교한다. 서비스가 라벨로 파드를 찾는 원리는 [기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %})에 있다.
{: .prompt-tip }

## 7. 한 번에 모아 보기: 경고 이벤트만

파드가 여러 개일 때 하나하나 describe 하기 귀찮으면, 네임스페이스의 **경고(Warning) 이벤트만** 뽑아 본다. 위 다섯 고장을 다 겪은 뒤에 쳐 보면 이렇게 나온다(같은 이유는 한 줄로 줄였다).

```bash
kubectl get events -n lab --field-selector type=Warning \
  -o custom-columns="누가:.reportingComponent,대상:.involvedObject.name,무엇:.reason"
```

```
누가                  대상                       무엇
kubelet             pull-6bcb95d9b8-8jkck    Failed
default-scheduler   big-5b5dd59bbc-69m95     FailedScheduling
kubelet             crash-7fcd6bd755-pd2rw   BackOff
kubelet             oom-5b767959dc-jm6t7     BackOff
kubelet             ready-575557d979-568xx   Unhealthy
```

"누가" 칸만 봐도 고장 ② 만 스케줄러에서 막혔고 나머지는 노드(kubelet) 쪽이라는 게 보인다. 원하는 칸만 뽑는 `custom-columns` 는 [팁 3편]({% post_url 2026-12-03-k8s-tip-output-fields %})에 있다. 이벤트는 기본으로 **1시간만** 남으니, 오래된 고장은 이벤트로는 못 찾는다.

## 8. 끝정리

```bash
kubectl delete ns lab
rm -f pull.yaml big.yaml crash.yaml oom.yaml ready.yaml
```

터미널 B 는 **Ctrl+C** 로 멈춘다.

## 9. 정리: 한 장으로

| STATUS | 막힌 곳(누가) | 먼저 볼 곳 | 이번 원인 | 다른 흔한 원인 |
|---|---|---|---|---|
| `ErrImagePull` · `ImagePullBackOff` | kubelet(이미지 받기) | describe → Events `Failed` | 태그 오타(`not found`) | 비공개 저장소 인증, 네트워크 |
| `Pending` (NODE `<none>`) | 스케줄러 | describe → Events `FailedScheduling` | CPU requests 과다 | nodeSelector · taint · PVC |
| `CrashLoopBackOff` (Exit 1) | 컨테이너 안 프로그램 | `logs --previous` | 환경 변수 빠짐 | 명령 오타, 설정 파일 없음, 의존 서비스 다운 |
| `OOMKilled` (Exit 137) | 커널(cgroup) | describe → **Last State** | limits 64Mi < 실제 103Mi | 메모리 누수 |
| `Running` 인데 `0/1` | readiness 검사 | describe → Events `Unhealthy`, `get endpoints` | 검사 주소 404 | 포트 틀림, 앱 준비가 느림 |

기억할 것 세 가지:

1. **순서는 늘 같다.** `get pods`(STATUS) → `describe`(Events · Last State) → `logs --previous`.
2. **RESTARTS 를 본다.** 0 이면 컨테이너를 못 만들었거나(이미지 · 스케줄) 재시작할 일이 아닌 것(readiness)이고, 늘어나면 컨테이너는 뜨는데 **안에서 죽는** 것이다.
3. **Running 이 곧 정상은 아니다.** READY 칸과 엔드포인트까지 봐야 손님을 받는지 안다.

다음 실습 4편에서는 스테이트풀셋과 PVC 로 **파드를 지워도 데이터가 남는지** 확인한다. 이 글의 세 줄이 헛돌 때(파드가 아예 없음 · init · 컨테이너 여럿 · 안 지워짐)는 [팁 4편]({% post_url 2026-12-21-k8s-tip-debug-order %})에 있다.

{% include series.html %}
