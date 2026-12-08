---
title: "쿠버네티스 기초 3 — 파드 자세히: 상태 · 재시작 · 프로브 · init 컨테이너"
date: 2026-11-30 10:40:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, pod, crashloopbackoff, oomkilled, probe, liveness, readiness, init-container, sidecar, sigterm]
toc: true
series: 쿠버네티스 기초
series_order: 3
image:
  path: /assets/img/posts/k8s-basics-pod-lifecycle.svg
  alt: 파드가 Pending, Init, Running, Terminating 을 거치는 흐름. Running 중에 컨테이너가 죽으면 점점 길게 기다렸다 다시 띄우고(CrashLoopBackOff), readiness 실패는 서비스에서 빠지고 liveness 실패는 재시작된다
---

2편의 마지막 단계에서 kubelet 이 컨테이너를 띄웠다. 실제로 일하다 보면 **그 뒤**에서 제일 많이 막힌다. `CrashLoopBackOff`, `OOMKilled`, `0/1 Running`, 지웠는데 30초씩 걸리는 파드 같은 것들이다.
이번 편은 파드가 어떤 상태를 거치는지, 언제 다시 띄워지는지, 어떻게 끝나는지를 본다. 예시는 모두 일부러 망가뜨린 파드를 실제로 띄워서 본 결과다.

![파드의 흐름: Pending(노드 · 이미지 기다림) → Init(init 컨테이너 차례로) → Running(프로브 검사) → Terminating(SIGTERM, 30초, SIGKILL). Running 에서 컨테이너가 죽으면 10초, 20초, 40초로 늘려 가며 다시 띄운다](/assets/img/posts/k8s-basics-pod-lifecycle.svg){: w="960" h="480" }
_파드 하나가 태어나서 끝날 때까지_

## 0. 따라 하기 전에

> 1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 명령은 sudo 없이 `kubectl` 로 친다(1편 ②).
> 이번 편 실습은 모두 **`lab` 네임스페이스** 안에서 하고, 끝(7장)에서 네임스페이스째 지운다. 다른 편에서 만든 것과 이름이 겹칠 걱정이 없다.
{: .prompt-info }

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

YAML 은 아무 폴더에서나 **제목에 적힌 파일 이름**으로 저장하고 `kubectl apply -f 파일이름` 으로 올린다(1편 ③ 처럼 `nano 파일이름` 으로 열어 붙여 넣으면 된다).

**상태가 바뀌는 걸 지켜보는 법**: `kubectl get pod <이름> -w` 의 `-w` 는 "바뀔 때마다 한 줄씩 더 찍어라"다. 명령이 끝나지 않고 계속 기다리니, 다 봤으면 **Ctrl+C** 로 빠져나온다.

## 1. STATUS 칸이 보여 주는 것

`kubectl get pod` 의 `STATUS` 는 사실 두 가지를 섞어서 보여 준다.

- **파드 단계(phase)**: 파드 전체가 어디쯤인지. `Pending` · `Running` · `Succeeded` · `Failed` · `Unknown` 다섯 개뿐이다
- **컨테이너 상태**: 컨테이너 하나하나가 `Waiting` · `Running` · `Terminated` 중 무엇인지, 그리고 **이유(reason)**

`CrashLoopBackOff` 나 `OOMKilled` 는 파드 단계가 아니라 **컨테이너 상태의 이유**다. kubectl 이 보기 좋게 그걸 STATUS 칸에 띄워 준 것이다.

| STATUS | 뜻 | 먼저 볼 곳 |
|---|---|---|
| `Pending` | 아직 노드가 안 정해짐(또는 정해졌는데 시작 전) | `describe pod` Events, 7편 |
| `ContainerCreating` | 노드는 정해졌고 이미지 받기 · 볼륨 붙이기 중 | `describe pod` Events |
| `ErrImagePull` / `ImagePullBackOff` | 이미지를 못 받음(태그 오타, 권한, 사설 저장소) | Events 의 이미지 이름 |
| `Init:0/2` | init 컨테이너 2개 중 0개 끝남 | `kubectl logs <파드> -c <init 이름>` |
| `PodInitializing` | init 은 끝났고 본 컨테이너 시작 중 | 잠깐 기다리기 |
| `Running` | 컨테이너가 돌고 있음. **준비됐다는 뜻은 아님** | `READY` 칸을 같이 본다 |
| `Error` | 컨테이너가 0 아닌 코드로 끝남 | `logs --previous`, 종료 코드 |
| `OOMKilled` | 메모리 상한을 넘어 커널이 죽임 | `limits.memory`, 8편 |
| `CrashLoopBackOff` | 계속 죽어서, 다시 띄우기 전에 기다리는 중 | `logs --previous`, `describe` 의 Last State |
| `Completed` | 0 으로 정상 종료(잡 파드) | 할 일 없음 |
| `Terminating` | 지우는 중 | 오래 걸리면 6장 |

## 2. 죽으면 다시 띄운다: restartPolicy 와 CrashLoopBackOff

파드의 `restartPolicy` 가 컨테이너가 끝났을 때 어떻게 할지 정한다.

- `Always`(기본): 어떻게 끝나든 다시 띄운다. 디플로이먼트 파드는 이것만 된다
- `OnFailure`: 0 이 아닌 코드로 끝날 때만 다시 띄운다
- `Never`: 다시 안 띄운다(잡에서 씀, 4편)

다시 띄우는 건 **파드가 아니라 같은 파드 안의 컨테이너**다. 파드 이름 · IP 는 그대로이고 `RESTARTS` 숫자만 올라간다.

### 따라 하기: 일부러 계속 죽는 파드

인사 한 줄 찍고 바로 종료 코드 3 으로 끝나는 컨테이너다.

`crash.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: crash
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo hello from $(hostname); exit 3"]
```

```bash
kubectl apply -f crash.yaml
kubectl get pod crash -w        # 2분쯤 지켜보다가 Ctrl+C
```

```text
NAME    READY   STATUS              RESTARTS      AGE
crash   0/1     ContainerCreating   0             0s
crash   1/1     Running             0             0s
crash   0/1     Error               0             1s
crash   0/1     Error               1 (2s ago)    2s
crash   0/1     CrashLoopBackOff    1 (15s ago)   17s     ← 쉬는 중
crash   0/1     Error               2 (16s ago)   18s     ← 약 10초 쉬고 다시 띄움 → 또 죽음
crash   0/1     CrashLoopBackOff    2 (15s ago)   32s
crash   0/1     Error               3 (27s ago)   44s     ← 약 20초 쉬고
crash   0/1     CrashLoopBackOff    3 (15s ago)   58s
crash   0/1     Error               4 (54s ago)   97s     ← 약 40초 쉬고
crash   0/1     CrashLoopBackOff    4 (13s ago)   109s
```

AGE 칸을 보면 다시 띄우는 간격이 점점 길어진다.

- 다시 띄우기 전에 **10초 → 20초 → 40초 → 80초…** 로 기다리는 시간이 늘어난다(최대 5분). 기다리는 동안 STATUS 가 `CrashLoopBackOff` 다
- 즉 `CrashLoopBackOff` 는 원인이 아니라 **"계속 죽어서 쉬는 중"이라는 결과**다. 원인은 앞에서 죽은 컨테이너에 있다
- 컨테이너가 10분 동안 멀쩡히 돌면 기다리는 시간이 처음으로 돌아간다

### 원인 찾기: 앞에서 죽은 컨테이너를 본다

```bash
kubectl logs crash --previous    # 지금 컨테이너가 아니라, 바로 앞에 죽은 컨테이너의 로그
```

```text
hello from crash
```

```bash
kubectl describe pod crash
```

출력이 길다. 가운데쯤 `Containers:` 아래에서 이 부분을 찾는다.

```text
    State:          Waiting
      Reason:       CrashLoopBackOff
    Last State:     Terminated
      Reason:       Error
      Exit Code:    3                 ← 프로그램이 직접 3 으로 끝냄
    ...
    Restart Count:  4
```

`kubectl logs crash` 처럼 `--previous` 없이 치면 **방금 다시 뜬(그래서 아직 아무것도 안 찍은) 컨테이너**의 로그가 나와서 비어 있기 쉽다. CrashLoopBackOff 에서는 `--previous` 가 기본이라고 생각하는 게 좋다.

### 종료 코드 읽기

| 코드 | 뜻 |
|---|---|
| `0` | 정상 종료 |
| `1`, `2`, `3` … | 프로그램이 직접 낸 오류. 로그를 본다 |
| `137` | 128 + 9 = **SIGKILL** 로 죽음. 메모리 초과(OOMKilled)이거나, 끝내라는 신호를 무시해서 강제로 죽음(6장) |
| `143` | 128 + 15 = **SIGTERM** 받고 끝남. 지울 때의 정상적인 끝 |

확인이 끝났으면 지운다.

```bash
kubectl delete pod crash
```

## 3. OOMKilled: 메모리 상한을 넘으면

메모리 상한(`limits.memory`)을 32Mi 로 걸어 놓고, 그 안에서 메모리를 200MB 쓰게 했다. `head -c 200m /dev/zero` 는 0 을 200MB 만들어 내고, `tail` 은 줄바꿈이 나올 때까지 받은 걸 전부 메모리에 쌓아 둔다(0 에는 줄바꿈이 없다).

`oom.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: oom
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "echo eating; head -c 200m /dev/zero | tail"]
      resources:
        requests: {memory: 32Mi}
        limits:   {memory: 32Mi}
```

```bash
kubectl apply -f oom.yaml
kubectl get pod oom           # 15초쯤 뒤에 친다
```

```text
NAME   READY   STATUS      RESTARTS      AGE
oom    0/1     OOMKilled   1 (14s ago)   15s
```

```bash
kubectl describe pod oom
```

```text
    Last State:     Terminated
      Reason:       OOMKilled
      Exit Code:    137
```

- 상한을 넘는 순간 **리눅스 커널(cgroup)이 프로세스를 죽인다.** 쿠버네티스가 "봐주는" 단계가 없다
- 그 뒤는 똑같이 `restartPolicy` 에 따라 다시 띄우고, 계속 넘으면 CrashLoopBackOff 가 된다
- CPU 는 상한을 넘어도 죽지 않고 **느려진다**(스로틀링). 메모리와 CPU 가 다르게 동작하는 이유는 8편에서 본다

```bash
kubectl delete pod oom
```

## 4. 프로브: 쿠버네티스가 컨테이너를 검사하는 법

프로세스가 살아 있다고 **일을 할 수 있는 상태**인 건 아니다. 멈춰 버린(데드락) 프로그램도, 아직 데이터를 읽어 들이는 중인 프로그램도 프로세스는 살아 있다. 그래서 kubelet 이 주기적으로 검사한다. 이게 **프로브**다.

| 프로브 | 실패하면 | 쓰는 곳 |
|---|---|---|
| **readinessProbe** | 서비스에서 **빼기만** 한다. 재시작 안 함 | "지금 요청 받을 수 있나" |
| **livenessProbe** | 컨테이너를 **죽이고 다시 띄운다** | "먹통이 돼서 다시 띄워야 하나" |
| **startupProbe** | 성공할 때까지 위 두 개를 미룬다. 끝내 실패하면 재시작 | 시작이 오래 걸리는 프로그램 |

검사 방법은 `httpGet`(HTTP 200~399 면 성공), `tcpSocket`(포트 연결되면 성공), `exec`(명령이 0 으로 끝나면 성공), `grpc` 네 가지다.

### 따라 하기: readiness — Running 인데 0/1

`/tmp/ready` 파일이 있어야 "준비됨"으로 치는 파드다. 처음엔 파일이 없으니 준비가 안 된 상태로 시작한다.

`ready.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: ready
  labels: {app: probe}
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      readinessProbe:
        exec: {command: ["test", "-f", "/tmp/ready"]}   # /tmp/ready 가 있어야 준비됨
        periodSeconds: 3
```

이 파드로 요청을 보낼 서비스 `probe` 도 같이 만든다. `kubectl create service clusterip probe` 는 `app: probe` 라벨이 붙은 파드를 고르는 서비스를 만들어 준다.

```bash
kubectl apply -f ready.yaml
kubectl create service clusterip probe --tcp=80:80
kubectl get pod ready         # 10초쯤 뒤
```

```text
NAME    READY   STATUS    RESTARTS   AGE
ready   0/1     Running   0          10s     ← 돌지만 준비 안 됨
```

서비스가 이 파드를 어떻게 보고 있는지는 **엔드포인트슬라이스**(서비스가 보낼 파드 목록, 5편)에서 본다.

```bash
kubectl get endpointslice -l kubernetes.io/service-name=probe \
  -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name} ready={.conditions.ready}{"\n"}{end}'
```

```text
ready ready=false        ← 목록에는 있지만 준비 안 됨 → 서비스가 이 파드로 안 보냄
```

이제 파드 안에 `/tmp/ready` 를 만들어 준비 완료로 바꾼다. 5초쯤 기다린 뒤 두 명령을 다시 친다.

```bash
kubectl exec ready -- touch /tmp/ready
kubectl get pod ready
kubectl get endpointslice -l kubernetes.io/service-name=probe \
  -o jsonpath='{range .items[*].endpoints[*]}{.targetRef.name} ready={.conditions.ready}{"\n"}{end}'
```

```text
NAME    READY   STATUS    RESTARTS   AGE
ready   1/1     Running   0          16s

ready ready=true         ← 이제 서비스가 이 파드로 보냄
```

롤링 업데이트가 "새 파드가 준비되면 옛 파드를 내린다"(4편)고 할 때의 **준비**가 바로 이 readiness 다.

```bash
kubectl delete pod ready
kubectl delete service probe
```

### 따라 하기: liveness — 실패하면 재시작, 그런데 30초 늦게

처음엔 `/tmp/alive` 파일을 만들어 두고, 20초 뒤에 지워서 "살아는 있는데 먹통"을 흉내 낸다. liveness 는 5초마다 파일이 있는지 보고, 3번 연달아 없으면 컨테이너를 죽인다.

`live.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: live
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "touch /tmp/alive; sleep 20; rm /tmp/alive; sleep 3600"]
      livenessProbe:
        exec: {command: ["test", "-f", "/tmp/alive"]}
        periodSeconds: 5        # 5초마다 검사
        failureThreshold: 3     # 3번 연달아 실패하면 죽임
```

무슨 일이 언제 일어나는지는 **이벤트**로 본다. 이벤트를 지켜보는 명령을 먼저 띄워 두면 편하니, 터미널 창을 하나 더 열어서 이것부터 친다.

```bash
# 창 ①: 이벤트 지켜보기 (1분 30초쯤 보고 Ctrl+C)
kubectl get events --field-selector involvedObject.name=live -w \
  -o custom-columns=REASON:.reason,MESSAGE:.message
```

```bash
# 창 ②: 파드 만들기
kubectl apply -f live.yaml
```

창 ①에 이렇게 찍힌다. 왼쪽 시간은 파드를 만든 뒤 지난 시간으로, 필자가 붙인 것이다.

```text
 0s   Scheduled   Successfully assigned lab/live to my-pc
 0s   Started     Started container c
24s   Unhealthy   Liveness probe failed:                    ← 20초에 파일이 지워진 뒤 1번째 실패
29s   Unhealthy   Liveness probe failed:                    ← 2번째
34s   Unhealthy   Liveness probe failed:                    ← 3번째
34s   Killing     Container c failed liveness probe, will be restarted
64s   Started     Started container c                       ← 30초 뒤에야 다시 뜸
```

```bash
kubectl describe pod live
```

```text
    Last State:     Terminated
      Reason:       Error
      Exit Code:    137               ← SIGKILL 로 죽음
```

3번 실패(34초)에 바로 죽을 줄 알았는데, 실제로 다시 뜬 건 **30초 뒤**(64초)였다. 이유는 6장의 "끝낼 때"에 있다. kubelet 은 먼저 SIGTERM 을 보내고 30초를 기다리는데, 이 컨테이너는 그 신호를 무시해서 30초를 다 채우고 SIGKILL(137)로 죽었다.

다시 뜬 컨테이너도 20초 뒤 파일을 지우니, 그대로 두면 계속 재시작된다. 봤으면 지운다.

```bash
kubectl delete pod live       # 이것도 30초쯤 걸린다. 이유는 6장
```

### 프로브를 쓸 때 조심할 것

> **liveness 로 바깥 의존성(DB 등)을 검사하지 않는다.** DB 가 잠깐 느려지면 모든 파드의 liveness 가 같이 실패해서 **전부 동시에 재시작**된다. 그러면 DB 는 다시 붙는 요청까지 받느라 더 느려진다. 바깥 의존성은 readiness 에서 보고, liveness 는 "이 프로세스 자체가 먹통인가"만 본다.
{: .prompt-danger }

- 시작이 느린 프로그램에 liveness 만 걸면, 다 뜨기도 전에 죽이고 → 다시 띄우고 → 또 죽이는 반복이 된다. 이럴 때 startupProbe 를 쓴다
- `timeoutSeconds` 기본값은 **1초**다. 무거운 검사 주소를 쓰면 부하가 조금만 높아져도 실패한다
- readiness 와 liveness 를 똑같이 걸면 "잠깐 바쁨"이 곧 "재시작"이 된다. liveness 는 더 느슨하게 둔다

## 5. init 컨테이너와 사이드카

파드 하나에는 컨테이너가 여러 개 들어갈 수 있다. 같은 파드 안 컨테이너끼리는 **IP · 포트를 같이 쓰고(localhost 로 서로 부름), 볼륨을 나눠 쓸 수 있다.**

- **init 컨테이너**: 본 컨테이너보다 **먼저, 하나씩 차례로** 돌고 끝나야 하는 준비 작업. 설정 파일 받아 오기, 의존 서비스 기다리기, 권한 맞추기
- **사이드카**: 본 컨테이너 **옆에서 계속 같이 도는** 보조 컨테이너. 로그 보내기, 프록시

쿠버네티스 1.29 부터는 사이드카를 `initContainers` 안에 **`restartPolicy: Always`** 로 적는다(1.33 에서 정식). 이렇게 적으면 본 컨테이너보다 먼저 뜨고, 본 컨테이너가 끝난 뒤에 끝나서 순서 문제가 없다.

### 따라 하기: db 서비스를 기다렸다가 뜨는 파드

컨테이너 셋이 든 파드다.

1. `wait-db`(init): `db` 라는 서비스 이름이 DNS 에서 찾아질 때까지 2초마다 확인하며 기다린다
2. `log-shipper`(사이드카): 로그 파일을 계속 따라 읽는다
3. `main`(본 컨테이너): 2초마다 로그 파일에 한 줄씩 쓴다

`app.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  initContainers:
    - name: wait-db                   # ① db 서비스가 생길 때까지 기다림
      image: busybox:1.36
      command: ["sh", "-c", "until nslookup db.lab.svc.cluster.local >/dev/null 2>&1; do echo waiting for db; sleep 2; done; echo db found"]
    - name: log-shipper               # ② 사이드카: 계속 돌면서 로그 파일을 따라 읽음
      image: busybox:1.36
      restartPolicy: Always
      command: ["sh", "-c", "touch /logs/app.log; tail -F /logs/app.log"]
      volumeMounts: [{name: logs, mountPath: /logs}]
  containers:
    - name: main                      # ③ 본 컨테이너: 2초마다 로그 한 줄
      image: busybox:1.36
      command: ["sh", "-c", "i=0; while true; do i=$((i+1)); echo line $i >> /logs/app.log; sleep 2; done"]
      volumeMounts: [{name: logs, mountPath: /logs}]
  volumes:
    - name: logs
      emptyDir: {}                    # 같은 파드 안 컨테이너끼리 나눠 쓰는 임시 공간(5편)
```

> `db.lab.svc.cluster.local` 은 "`lab` 네임스페이스의 `db` 서비스"라는 뜻이다(6편). 다른 네임스페이스에서 해 본다면 `lab` 자리를 그 이름으로 바꾼다.
{: .prompt-tip }

아직 `db` 서비스는 없다. 그 상태로 파드를 만들고 지켜본다. 창 두 개를 쓴다.

```bash
# 창 ①
kubectl apply -f app.yaml
kubectl get pod app -w
```

```bash
# 창 ②: 10초쯤 기다렸다가. 먼저 wait-db 가 뭘 하는지 본다
kubectl logs app -c wait-db
```

```text
waiting for db
waiting for db
...
```

```bash
# 창 ②: 이제 db 서비스를 만든다
kubectl create service clusterip db --tcp=80:80
```

창 ①은 이렇게 흘러간다. 다 봤으면 Ctrl+C.

```text
NAME   READY   STATUS            RESTARTS   AGE
app    0/2     Init:0/2          0          1s     ← wait-db 가 기다리는 중
app    0/2     Init:1/2          0          13s    ← db 를 만들자 wait-db 가 끝남
app    1/2     PodInitializing   0          14s    ← 사이드카가 뜸
app    2/2     Running           0          15s    ← 본 컨테이너까지 뜸
```

사이드카가 본 컨테이너의 로그를 읽고 있는지 본다.

```bash
kubectl logs app -c log-shipper --tail=2
```

```text
line 10
line 11
```

숫자는 언제 치느냐에 따라 다르다. 몇 초 뒤 다시 치면 늘어나 있다.

- init 이 끝나지 않으면 본 컨테이너는 **영원히 안 뜬다.** `Init:0/N` 에서 멈춰 있으면 `kubectl logs app -c wait-db` 처럼 **init 컨테이너 이름을 `-c` 로 줘서** 로그부터 본다
- `READY 2/2` 의 2 는 사이드카 + 본 컨테이너다. 끝나고 사라진 init 컨테이너는 세지 않는다

```bash
kubectl delete pod app        # 30초쯤 걸린다(6장)
kubectl delete service db
```

## 6. 끝낼 때: SIGTERM, 30초, SIGKILL

파드를 지우거나, 롤링 업데이트로 옛 파드를 내리거나, liveness 로 재시작할 때 kubelet 은 이렇게 끝낸다.

1. (있으면) `preStop` 훅을 실행
2. 컨테이너의 1번 프로세스(PID 1)에 **SIGTERM** 을 보냄 → "정리하고 끝내라"
3. **`terminationGracePeriodSeconds`(기본 30초)** 동안 기다림
4. 그때까지 안 끝나면 **SIGKILL** → 강제 종료(코드 137)

여기서 자주 걸리는 게 **PID 1 이 SIGTERM 을 무시하는 경우**다. 리눅스에서 PID 1 은 신호 처리기를 직접 달지 않으면 SIGTERM 을 받아도 끝나지 않는다. `sh -c "..."` 로 띄운 컨테이너가 대표적이다.

### 따라 하기: 지우는 데 2초 vs 31초

신호를 처리하지 않는 `deaf` 와, SIGTERM 을 받으면 인사하고 끝내는 `polite` 를 만들어 지우는 시간을 잰다.

`deaf.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: deaf
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]          # 신호 처리 없음
```

`polite.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: polite
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "trap 'echo got SIGTERM, bye; exit 0' TERM; while true; do sleep 1; done"]   # SIGTERM 을 받으면 끝냄
```

```bash
kubectl apply -f deaf.yaml -f polite.yaml
kubectl wait --for=condition=Ready pod/deaf pod/polite --timeout=60s   # 둘 다 뜰 때까지 기다림
```

```text
pod/deaf condition met
pod/polite condition met
```

명령 앞에 `time` 을 붙이면 끝나는 데 걸린 시간이 `real` 줄에 나온다.

```bash
time kubectl delete pod polite
```

```text
pod "polite" deleted

real    0m1.929s
```

```bash
time kubectl delete pod deaf
```

```text
pod "deaf" deleted

real    0m31.131s      ← 30초를 다 기다리고 강제 종료
```

30초가 별것 아닌 것 같지만, 이게 쌓이면 이렇게 된다.

- 롤링 업데이트 때 옛 파드마다 30초씩 걸려서 배포가 느려진다
- 4장의 liveness 재시작도 30초 늦어진다. 이번 편에서 `live` · `app` 을 지울 때 오래 걸린 것도 같은 이유다
- 정리(연결 닫기, 버퍼 쓰기)를 못 하고 SIGKILL 로 죽어서 데이터가 깨질 수 있다

고치는 방법:

- 프로그램이 SIGTERM 을 받으면 정리하고 끝나게 만든다(대부분의 웹 서버 · 런타임은 이미 그렇다)
- 셸 스크립트로 띄운다면 마지막에 `exec 프로그램` 으로 셸을 프로그램으로 바꿔서, 프로그램이 PID 1 이 되게 한다
- 정리에 30초보다 오래 걸리면 `terminationGracePeriodSeconds` 를 늘린다

## 7. 치우기

중간에 지우지 않은 게 있어도, 네임스페이스를 지우면 안에 든 것이 다 같이 지워진다.

```bash
kubectl config set-context --current --namespace=default   # 기본 네임스페이스로 돌아감
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

`sleep` 만 하던 파드가 남아 있었다면 30초쯤 걸린다. `kubectl get namespace lab` 이 `NotFound` 를 내면 다 지워진 것이다. 만든 YAML 파일은 `rm crash.yaml oom.yaml ready.yaml live.yaml app.yaml deaf.yaml polite.yaml` 로 지운다.

## 8. 정리

- STATUS 의 `CrashLoopBackOff` · `OOMKilled` 는 파드 단계가 아니라 **컨테이너 상태의 이유**다
- CrashLoopBackOff 는 "계속 죽어서 쉬는 중"이다. 원인은 `logs --previous` 와 `describe` 의 **Last State · Exit Code** 에 있다
- 137 은 SIGKILL(메모리 초과 또는 강제 종료), 143 은 SIGTERM
- readiness 실패는 서비스에서 빠지기만 하고, liveness 실패는 재시작이다. liveness 로 바깥 의존성을 보지 않는다
- init 은 차례로 돌고 끝나야 하고, 사이드카는 `initContainers` + `restartPolicy: Always`
- 끝낼 때는 SIGTERM → 30초 → SIGKILL. **PID 1 이 SIGTERM 을 무시하면 매번 30초를 버린다**

이번에 본 고장들을 처음부터 끝까지 따라 고쳐 보는 건 [실습 3편]({% post_url 2026-12-08-k8s-lab-break-and-fix %})에서 한다. 다음 4편에서는 이 파드를 대신 만들어 주는 것들(디플로이먼트 · 스테이트풀셋 · 데몬셋 · 잡)을 본다.

{% include series.html %}
