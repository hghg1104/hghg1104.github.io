---
title: "쿠버네티스 팁 4 — 안 될 때 보는 순서: get · describe · events · logs --previous"
date: 2026-12-21 15:00:00 +0900
categories: [쿠버네티스, 팁]
tags: [kubernetes, kubectl, troubleshooting, describe, events, logs, init-container, finalizer, resourcequota]
toc: true
series: 쿠버네티스 팁
series_order: 4
image:
  path: /assets/img/posts/k8s-tip-debug-order.svg
  alt: 고장을 찾는 네 단계. get 으로 STATUS 와 READY 를 보고, describe 로 조건 · 컨테이너 상태 · 이벤트를 보고, events 로 시간순 경고를 보고, logs 로 컨테이너가 남긴 말을 본다. 그런데 파드가 아예 없으면 레플리카셋으로 한 층 올라가고, 컨테이너가 여럿이면 -c 로 고르고, 이미 죽었으면 --previous 를 붙이고, 지웠는데 안 사라지면 finalizers 를 본다
---

[실습 3편]({% post_url 2026-12-08-k8s-lab-break-and-fix %})에서 고장 다섯 가지를 일부러 만들고, 늘 **`get pods` → `describe` → `logs --previous`** 세 줄로 원인을 찾았다. 대부분은 이걸로 된다.

그런데 이 세 줄이 **헛도는** 때가 있다.

- `get pods` 를 쳤는데 **파드가 하나도 없다**
- `logs` 를 쳤는데 **"아직 시작 전"** 이라며 거절당한다
- `logs` 를 쳤는데 **엉뚱한 컨테이너**의 로그가 나온다
- 파드를 지웠는데 **안 사라진다**

이번 팁은 네 도구(`get` · `describe` · `events` · `logs`)를 한 겹씩 더 쓰는 법이다. 위 네 장면을 직접 만들어 본다. 출력은 전부 K3s 1.32 에서 실제로 돌린 결과다.

![고장을 찾는 네 단계와 막혔을 때 돌아가는 길](/assets/img/posts/k8s-tip-debug-order.svg){: w="960" h="520" }
_순서는 늘 같다. 막히면 한 층 위로, 한 컨테이너 옆으로, 한 번 앞으로 간다_

## 따라 하기 전에

[기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 에서 그대로 따라 할 수 있다(`sudo` 없이 `kubectl` 이 되는 상태). 클러스터 쪽은 `lab` 네임스페이스 안에서만 하고, 파일은 빈 폴더 하나에 모은다. 둘 다 끝에서 통째로 지운다.

```bash
mkdir -p ~/debug-tip && cd ~/debug-tip
kubectl create namespace lab
```

```text
namespace/lab created
```

이번에는 명령마다 `-n lab` 을 붙인다. 고장 찾을 때 네임스페이스를 빠뜨려서 "No resources found" 를 보고 헤매는 일이 생각보다 많다. 매번 치기 귀찮으면 [팁 2편]({% post_url 2026-12-03-k8s-tip-kubectl-habits %})의 기본 네임스페이스 바꾸기를 쓴다.

## 1. 한 장 지도: STATUS 를 보고 다음에 갈 곳

| `get` 에서 보이는 것 | 막힌 곳 | 다음에 볼 곳 | 이 글 |
|---|---|---|---|
| 파드가 **아예 없다** | 파드를 만드는 쪽(컨트롤러 · 어드미션) | `get deploy,rs` → `describe rs` | 2장 |
| `Pending` | 스케줄러 | `describe pod` 의 Events | [실습 3편]({% post_url 2026-12-08-k8s-lab-break-and-fix %}#3-고장--자원을-너무-많이-달라고-함--pending) |
| `ContainerCreating` 이 오래감 | kubelet(볼륨 · 네트워크 · 이미지 준비) | `describe pod` 의 Events | 3장 |
| `ImagePullBackOff` | kubelet(이미지 받기) | `describe pod` 의 Events | 실습 3편 |
| `Init:Error` · `Init:CrashLoopBackOff` | init 컨테이너 | `logs -c <init 이름>` | 5장 |
| `CrashLoopBackOff` · `Error` | 컨테이너 안 프로그램 | `logs --previous` | 실습 3편 |
| READY `1/2` | 컨테이너 **둘 중 하나** | 컨테이너별 상태 → `logs -c` | 5장 |
| `Running` 인데 `0/1` | readiness 검사 | `describe pod` 의 Events | 실습 3편 |
| 지웠는데 남아 있다 | finalizer | `.metadata.finalizers` | 6장 |

## 2. `get`: 파드가 없으면 한 층 위로

### 장면 ① 디플로이먼트는 있는데 파드가 없다

네임스페이스에 **"CPU · 메모리 limits 를 꼭 적어라"** 는 쿼터(ResourceQuota)를 건다. 그리고 limits 를 안 적은 디플로이먼트를 올린다. 운영 클러스터에서 흔히 만나는 상황이다.

`nano quota.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: need-limits
  namespace: lab
spec:
  hard:
    limits.cpu: "1"
    limits.memory: 512Mi
```

`nano web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:1.27-alpine
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
```

```bash
kubectl apply -f quota.yaml -f web.yaml
kubectl get pods -n lab
```

```text
resourcequota/need-limits created
deployment.apps/web created
No resources found in lab namespace.
```

파드가 없으니 `describe pod` 도 `logs` 도 칠 대상이 없다. 이럴 땐 **파드를 만드는 쪽으로 한 층 올라간다.** [기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %})에서 본 것처럼 디플로이먼트 → 레플리카셋 → 파드 순서로 만들어진다. 쉼표로 여러 종류를 한 번에 볼 수 있다.

```bash
kubectl get deploy,rs,pod -n lab
```

```text
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   0/2     0            0           8s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-5bbd949cd7   2         0         0       8s
```

레플리카셋이 **2개를 원하는데(DESIRED) 0개만 있다(CURRENT).** 파드를 만들려다 실패했다는 뜻이다. 실패한 쪽은 레플리카셋이니 레플리카셋을 describe 한다.

```bash
kubectl describe rs -n lab -l app=web
```

```text
Events:
  Type     Reason        Age              From                   Message
  ----     ------        ----             ----                   -------
  Warning  FailedCreate  8s               replicaset-controller  Error creating: pods "web-5bbd949cd7-84ppt" is forbidden: failed quota: need-limits: must specify limits.cpu for: web; limits.memory for: web
  ...
  Warning  FailedCreate  3s (x2 over 6s)  replicaset-controller  (combined from similar events): Error creating: pods "web-5bbd949cd7-b7btp" is forbidden: failed quota: need-limits: must specify limits.cpu for: web; limits.memory for: web
```

원인이 그대로 적혀 있다. 쿼터 `need-limits` 때문에 `web` 컨테이너에 `limits.cpu` · `limits.memory` 를 적으라는 것이다. API 서버가 파드 생성을 **거절**했으니 파드는 만들어진 적도 없다.

디플로이먼트를 describe 하면 Conditions 에 같은 신호가 짧게 보인다.

```bash
kubectl describe deploy web -n lab | sed -n '/^Conditions/,/^Events/p'
```

```text
Conditions:
  Type             Status  Reason
  ----             ------  ------
  Progressing      True    NewReplicaSetCreated
  Available        False   MinimumReplicasUnavailable
  ReplicaFailure   True    FailedCreate
OldReplicaSets:    <none>
NewReplicaSet:     web-5bbd949cd7 (0/2 replicas created)
Events:
```

`ReplicaFailure True FailedCreate` 가 보이면 레플리카셋으로 내려가 Events 를 본다. 쿼터 말고도 [Pod Security](https://kubernetes.io/docs/concepts/security/pod-security-admission/) 위반, 없는 서비스 어카운트 같은 **어드미션 거절**이 이렇게 보인다.

고친다. limits 를 넣으면 새 레플리카셋이 생기고 파드가 뜬다.

```bash
kubectl set resources deploy/web -n lab --limits=cpu=100m,memory=64Mi
kubectl get deploy,rs,pod -n lab
```

```text
deployment.apps/web resource requirements updated
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   2/2     2            2           33s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-5bbd949cd7   0         0         0       33s
replicaset.apps/web-74ccf7fdbd   2         2         2       15s

NAME                       READY   STATUS    RESTARTS   AGE
pod/web-74ccf7fdbd-p87sv   1/1     Running   0          15s
pod/web-74ccf7fdbd-xq9rc   1/1     Running   0          10s
```

쿼터를 얼마나 썼는지도 본다. 다음 장면이 복잡해지지 않게 쿼터는 지운다.

```bash
kubectl describe quota need-limits -n lab | tail -4
kubectl delete quota need-limits -n lab
```

```text
Resource       Used   Hard
--------       ----   ----
limits.cpu     200m   1
limits.memory  128Mi  512Mi
resourcequota "need-limits" deleted
```

### `get` 에서 같이 쓰면 좋은 것

| 옵션 | 쓰는 때 |
|---|---|
| `get deploy,rs,pod` | 위 장면처럼 층을 한 번에 본다 |
| `-o wide` | 파드가 **어느 노드**에 있는지, IP 는 무엇인지 |
| `-w` | 상태가 바뀔 때마다 한 줄씩 더 찍는다. 고치는 동안 다른 터미널에 띄워 둔다 |
| `--show-labels` · `-L app` | 라벨이 셀렉터와 맞는지 |

## 3. `describe`: 위에서 아래로 세 군데

`describe pod` 는 길다. 고장 찾을 때는 세 군데만 본다.

1. **Status · Conditions**: `PodScheduled` · `Initialized` · `ContainersReady` · `Ready` 중 어디서 `False` 인지
2. **컨테이너마다 State · Last State · Restart Count**: 지금 상태와 **바로 전에 왜 죽었는지**(종료 코드, `OOMKilled` 등)
3. **Events**: 누가(From) 무슨 이유(Reason)로 막았는지

### 장면 ② `ContainerCreating` 에서 안 넘어간다

없는 시크릿을 볼륨으로 붙이는 파드를 만든다. `nano mount.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: mount
  namespace: lab
spec:
  containers:
  - name: app
    image: nginx:1.27-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
    volumeMounts:
    - name: conf
      mountPath: /etc/app
  volumes:
  - name: conf
    secret:
      secretName: app-conf
```

```bash
kubectl apply -f mount.yaml
kubectl get pod mount -n lab
```

```text
pod/mount created
NAME    READY   STATUS              RESTARTS   AGE
mount   0/1     ContainerCreating   0          50s
```

습관처럼 `logs` 부터 치면 이렇게 거절당한다.

```bash
kubectl logs mount -n lab
```

```text
Error from server (BadRequest): container "app" in pod "mount" is waiting to start: ContainerCreating
```

**컨테이너가 아직 시작도 안 했으니 로그가 있을 리 없다.** `ContainerCreating` 이 오래가면 답은 Events 에 있다.

```bash
kubectl describe pod mount -n lab | sed -n '/^Events/,$p'
```

```text
Events:
  Type     Reason       Age                From               Message
  ----     ------       ----               ----               -------
  Normal   Scheduled    54s                default-scheduler  Successfully assigned lab/mount to <노드>
  Warning  FailedMount  23s (x7 over 54s)  kubelet            MountVolume.SetUp failed for volume "conf" : secret "app-conf" not found
```

스케줄러는 노드를 정해 줬고(Scheduled), 그 노드의 kubelet 이 볼륨을 못 붙이고 있다. `(x7 over 54s)` 는 **54초 동안 7번 같은 일이 있었다**는 뜻이다. 이벤트를 줄여 적은 것이다. kubelet 은 계속 다시 시도하므로, 시크릿 `app-conf` 를 만들면 붙이고 넘어간다. 컨피그맵 · 시크릿을 볼륨으로 붙이는 법은 [기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %})에 있다.

`ContainerCreating` 에서 자주 보는 Events:

| Reason | 뜻 |
|---|---|
| `FailedMount` | 볼륨(시크릿 · 컨피그맵 · PVC)을 못 붙임 |
| `FailedCreatePodSandBox` | 파드 네트워크를 못 만듦(CNI). [심화 7편]({% post_url 2026-12-21-k8s-advanced-network %})에 실제 예가 있다 |
| `Pulling` 만 계속 | 이미지가 커서 받는 중. 고장이 아닐 수 있다 |

### `describe` 는 파드에만 쓰는 게 아니다

| 대상 | 볼 곳 |
|---|---|
| `describe rs` · `describe deploy` | 파드를 못 만들 때(2장) |
| `describe node <이름>` | Conditions(압박 여부), Taints, **Allocated resources**(요청 합계) |
| `describe pvc <이름>` | 왜 `Pending` 인지(스토리지클래스 · 바인딩) |
| `describe svc <이름>` | `Endpoints` 칸이 비었는지(셀렉터가 파드와 맞는지) |

## 4. `events`: 시간순으로 한곳에

describe 의 Events 는 **그 객체 하나**의 것이다. 네임스페이스 전체를 시간순으로 보려면 `kubectl events` 를 쓴다(`kubectl get events` 보다 나중에 생긴 명령으로, 기본으로 시간순 정렬이다).

```bash
kubectl events -n lab --types=Warning      # 경고만
kubectl events -n lab --for pod/two        # 파드 하나만(describe 의 Events 와 같다)
kubectl events -n lab -w                   # 새 이벤트를 계속 받아 보기
```

`--for` 로 뒤에서 만들 `two` 파드를 본 결과다(마지막 6줄).

```text
60s                 Normal    Pulling     Pod/two   Pulling image "busybox:1.37"
55s                 Normal    Pulled      Pod/two   Successfully pulled image "busybox:1.37" in 1.109s (4.517s including waiting). Image size: 2221436 bytes.
16s (x4 over 55s)   Normal    Created     Pod/two   Created container: shipper
16s (x4 over 55s)   Normal    Started     Pod/two   Started container shipper
16s (x3 over 55s)   Normal    Pulled      Pod/two   Container image "busybox:1.37" already present on machine
3s (x6 over 54s)    Warning   BackOff     Pod/two   Back-off restarting failed container shipper in pod two_lab(370d6223-385d-47cc-8c19-826129be8d71)
```

`get events` 로 할 때는 정렬을 직접 줘야 한다. 안 주면 순서가 섞인다.

```bash
kubectl get events -n lab --sort-by=.lastTimestamp
```

기억할 것: 이벤트는 **기본으로 1시간만** 남는다. 어젯밤 고장은 이벤트로 못 찾는다. 그때는 컨테이너 상태의 Last State 와 로그가 남은 단서다. "누가(From)" 칸으로 단계를 가르는 법은 [실습 2편]({% post_url 2026-12-07-k8s-lab-lifecycle-events %})에 있다.

## 5. `logs`: 어느 컨테이너의, 언제 것인가

`logs` 가 엉뚱한 걸 보여 주는 건 대개 **컨테이너를 안 골랐거나**, **지금 것이 아니라 죽기 전 것이 필요해서**다.

### 장면 ③ init 컨테이너에서 멈춘다

본 컨테이너가 뜨기 전에 DB 가 열려 있는지 보는 init 컨테이너다. DB 서비스는 일부러 안 만든다. `nano init.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init
  namespace: lab
spec:
  initContainers:
  - name: wait-db
    image: busybox:1.37
    command: ["sh", "-c", "echo checking db...; nc -z -w 2 db 5432 || { echo db is not reachable; exit 1; }"]
  containers:
  - name: app
    image: nginx:1.27-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
```

```bash
kubectl apply -f init.yaml
kubectl get pod init -n lab
```

```text
pod/init created
NAME   READY   STATUS       RESTARTS      AGE
init   0/1     Init:Error   3 (33s ago)   54s
```

조금 더 지나면 `Init:CrashLoopBackOff` 로 바뀐다. STATUS 앞의 **`Init:`** 이 "init 컨테이너 단계에서 막혔다"는 뜻이다. 그런데 그냥 `logs` 를 치면:

```bash
kubectl logs init -n lab
```

```text
Defaulted container "app" out of: app, wait-db (init)
Error from server (BadRequest): container "app" in pod "init" is waiting to start: PodInitializing
```

첫 줄이 중요하다. 컨테이너를 안 고르면 kubectl 이 **본 컨테이너 `app` 을 골라 준다.** 그런데 `app` 은 init 이 끝나야 시작하니 로그가 없다. **init 컨테이너 이름을 `-c` 로 준다.**

```bash
kubectl logs init -n lab -c wait-db
```

```text
checking db...
nc: bad address 'db'
db is not reachable
```

`db` 라는 이름을 못 찾았다. 서비스가 없다는 뜻이다. `describe` 에서는 init 컨테이너의 상태가 `Init Containers:` 칸에 따로 나온다.

```bash
kubectl describe pod init -n lab | sed -n '/^Init Containers/,/^Containers/p' | grep -E 'State|Reason|Exit Code|Restart Count'
```

```text
    State:          Terminated
      Reason:       Error
      Exit Code:    1
    Last State:     Terminated
      Reason:       Error
      Exit Code:    1
    Restart Count:  3
```

init 컨테이너의 쓰임새는 [기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}#5-init-컨테이너와-사이드카)에 있다.

### 장면 ④ READY 가 `1/2` 다

본 컨테이너(`app`) 옆에 로그를 보내는 보조 컨테이너(`shipper`)를 붙인다. 보조 쪽은 환경 변수 `TARGET` 이 없으면 죽는다. `nano two.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: two
  namespace: lab
spec:
  containers:
  - name: app
    image: nginx:1.27-alpine
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
  - name: shipper
    image: busybox:1.37
    command: ["sh", "-c", "echo shipping logs to $TARGET; [ -n \"$TARGET\" ] || { echo TARGET is empty; exit 2; }"]
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
```

```bash
kubectl apply -f two.yaml
kubectl get pod two -n lab
```

```text
pod/two created
NAME   READY   STATUS   RESTARTS      AGE
two    1/2     Error    3 (29s ago)   50s
```

조금 더 지나면 STATUS 가 `CrashLoopBackOff` 로 바뀐다. READY `1/2` 는 컨테이너 둘 중 하나만 준비됐다는 뜻이고, RESTARTS 는 **두 컨테이너의 재시작을 합친** 숫자다. 누가 죽는지 컨테이너별로 본다([팁 3편]({% post_url 2026-12-03-k8s-tip-output-fields %})의 custom-columns).

```bash
kubectl get pod two -n lab -o custom-columns="NAME:.metadata.name,CONTAINER:.status.containerStatuses[*].name,READY:.status.containerStatuses[*].ready,RESTARTS:.status.containerStatuses[*].restartCount"
```

```text
NAME   CONTAINER     READY        RESTARTS
two    app,shipper   true,false   0,3
```

`shipper` 가 죽고 있다. 그런데 그냥 `logs` 는 또 `app` 을 고른다.

```bash
kubectl logs two -n lab | head -3
```

```text
Defaulted container "app" out of: app, shipper
/docker-entrypoint.sh: /docker-entrypoint.d/ is not empty, will attempt to perform configuration
/docker-entrypoint.sh: Looking for shell scripts in /docker-entrypoint.d/
```

멀쩡한 nginx 로그만 보고 "이상 없네" 하기 쉽다. **`-c` 로 고르고, 죽기 전 것을 보려면 `--previous`** 를 붙인다.

```bash
kubectl logs two -n lab -c shipper --previous
```

```text
shipping logs to
TARGET is empty
```

두 컨테이너를 한꺼번에 보려면 `--all-containers` 에 `--prefix` 를 붙인다. 줄마다 어느 컨테이너 것인지 붙는다.

```bash
kubectl logs two -n lab --all-containers --prefix --tail=2
```

```text
[pod/two/app] 2026/12/21 07:48:40 [notice] 1#1: start worker process 76
[pod/two/app] 2026/12/21 07:48:40 [notice] 1#1: start worker process 77
[pod/two/shipper] shipping logs to
[pod/two/shipper] TARGET is empty
```

> `--previous` 가 가끔 `unable to retrieve container logs` 를 낼 때가 있다. 컨테이너가 막 다시 시작되는 순간이라 그렇다. 몇 초 뒤에 다시 치면 나온다(이번에도 한 번 그랬다).
{: .prompt-tip }

### `logs` 옵션 정리

| 옵션 | 뜻 |
|---|---|
| `-c <이름>` | 컨테이너 고르기(init 컨테이너 포함) |
| `--previous` · `-p` | **바로 전에 죽은** 컨테이너의 로그. `CrashLoopBackOff` 에선 거의 필수 |
| `--all-containers --prefix` | 모든 컨테이너, 줄마다 출처 표시 |
| `-l app=web --prefix` | 라벨로 여러 파드를 한꺼번에 |
| `deploy/web` | 디플로이먼트의 파드 **하나만** 고른다(`Found 2 pods, using pod/...` 라고 알려 준다) |
| `--tail=50` · `--since=10m` | 끝 50줄만 · 최근 10분만 |
| `-f` | 계속 따라 보기 |
| `--timestamps` | 줄마다 시각 붙이기 |

`deploy/web` 이 **하나만** 고른다는 점을 조심한다. 레플리카 중 하나만 고장이면 멀쩡한 쪽 로그를 볼 수 있다. 다 보려면 라벨로 본다.

```bash
kubectl logs deploy/web -n lab --tail=1
kubectl logs -n lab -l app=web --prefix --tail=1
```

```text
Found 2 pods, using pod/web-74ccf7fdbd-p87sv
2026/12/21 07:48:21 [notice] 1#1: start worker process 77
[pod/web-74ccf7fdbd-p87sv/web] 2026/12/21 07:48:21 [notice] 1#1: start worker process 77
[pod/web-74ccf7fdbd-xq9rc/web] 2026/12/21 07:48:22 [notice] 1#1: start worker process 77
```

## 6. 지웠는데 안 사라진다: finalizer

### 장면 ⑤ 지운 파드가 남아 있다

`metadata.finalizers` 에 이름을 하나 적은 파드를 만든다. finalizer 는 "**이 일이 끝나기 전엔 지우지 마라**"는 표시다. 보통은 컨트롤러가 뒷정리를 마치고 스스로 뗀다. 여기서는 떼 줄 컨트롤러가 없다. `nano stuck.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: stuck
  namespace: lab
  finalizers:
  - example.com/backup-done
spec:
  terminationGracePeriodSeconds: 5
  containers:
  - name: app
    image: busybox:1.37
    command: ["sleep", "infinity"]
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
```

```bash
kubectl apply -f stuck.yaml
kubectl wait --for=condition=Ready pod/stuck -n lab --timeout=60s
kubectl delete pod stuck -n lab --wait=false
kubectl get pod stuck -n lab
```

`--wait=false` 는 "지우라고만 하고 기다리지 마라"다. 안 붙이면 터미널이 멈춘 채로 돌아오지 않는다.

```text
pod "stuck" deleted
NAME    READY   STATUS        RESTARTS   AGE
stuck   1/1     Terminating   0          3s
```

"deleted" 라고 했는데 남아 있다. 20초쯤 지나 다시 보면 컨테이너는 멈췄는데 파드는 그대로다.

```bash
kubectl get pod stuck -n lab
kubectl get pod stuck -n lab -o custom-columns="NAME:.metadata.name,DELETING:.metadata.deletionTimestamp,FINALIZERS:.metadata.finalizers"
```

```text
NAME    READY   STATUS   RESTARTS   AGE
stuck   0/1     Error    0          23s
NAME    DELETING               FINALIZERS
stuck   2026-12-21T07:50:19Z   [example.com/backup-done]
```

STATUS 가 `Terminating` 이 아니라 `Error` 로 바뀌어서 더 헷갈린다. **`deletionTimestamp` 가 찍혀 있으면 이미 지우라는 요청을 받은 객체**다. 그런데 `finalizers` 가 비지 않아서 API 서버가 못 지우고 있다. 이 구조는 [심화 2편]({% post_url 2026-12-03-k8s-advanced-controllers-gc %})에서 자세히 다뤘다.

finalizer 를 걸어 둔 컨트롤러가 **이미 없다는 걸 확인한 뒤에만** 손으로 뗀다.

```bash
kubectl patch pod stuck -n lab --type=json -p '[{"op":"remove","path":"/metadata/finalizers"}]'
kubectl get pod stuck -n lab
```

```text
pod/stuck patched
Error from server (NotFound): pods "stuck" not found
```

> finalizer 는 이유가 있어서 붙는다. PVC 의 `kubernetes.io/pvc-protection` 은 "아직 쓰는 파드가 있다"는 뜻이다. 오퍼레이터가 붙인 것은 바깥 자원(클라우드 디스크 등)을 정리하는 중이라는 뜻이다. 컨트롤러가 살아 있는데 억지로 떼면 **바깥에 쓰레기가 남는다.** 먼저 그 컨트롤러의 로그를 본다.
{: .prompt-warning }

네임스페이스가 `Terminating` 에서 안 끝나는 것도 대개 같은 이유다. 안에 남은 객체 중 finalizer 를 가진 것을 찾는다.

## 7. 끝정리

```bash
kubectl delete namespace lab
cd ~ && rm -rf ~/debug-tip
```

```text
namespace "lab" deleted
```

`mount` · `init` · `two` 파드와 `web` 디플로이먼트도 네임스페이스와 같이 지워진다.

## 8. 정리: 순서 카드

1. **`get`**: STATUS · READY · RESTARTS. 파드가 없으면 `get deploy,rs,pod` 로 **한 층 위**
2. **`describe`**: Conditions → 컨테이너별 State · **Last State** → **Events**(From · Reason). 파드가 없으면 `describe rs`
3. **`events`**: 네임스페이스 전체를 시간순으로. `--types=Warning`, `--for`. 1시간 지나면 없다
4. **`logs`**: 컨테이너가 여럿이면 **`-c`**, 이미 죽었으면 **`--previous`**, init 에서 막혔으면 **`-c <init 이름>`**
5. **지웠는데 남으면**: `deletionTimestamp` 와 `finalizers`

`logs` 로도 모르겠으면 이제 **컨테이너 안으로 들어가 볼** 차례다. 다음 팁 5편에서 `exec` · `debug` · `port-forward` · `cp` 를 다룬다.

{% include series.html %}
