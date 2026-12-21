---
title: "쿠버네티스 심화 6 — 우선순위 · 선점 · 노드 압박 퇴출: PriorityClass · eviction"
date: 2026-12-10 13:10:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, priorityclass, preemption, eviction, node-pressure, memorypressure, taint, kubelet, kind]
toc: true
series: 쿠버네티스 심화
series_order: 6
image:
  path: /assets/img/posts/k8s-advanced-preemption-eviction.svg
  alt: 왼쪽은 선점. 자리가 3.9코어 남은 노드에 우선순위 높은 6코어 파드가 오자 스케줄러가 우선순위 낮은 4코어 파드 하나를 밀어낸다. 오른쪽은 노드 압박 퇴출. 남은 메모리가 기준선 아래로 내려가자 kubelet 이 requests 없이 4GiB 를 쓰던 BestEffort 파드를 내보내고, Guaranteed · Burstable 파드는 남는다
---

파드가 **스스로 죽지 않았는데** 사라지는 길이 둘 있다.

- **선점(preemption)**: 스케줄러가 우선순위 높은 파드의 **자리를 만들려고** 낮은 파드를 지운다. [심화 5편]({% post_url 2026-12-10-k8s-advanced-scheduler-framework %})의 `PostFilter` 지점이다
- **노드 압박 퇴출(node-pressure eviction)**: kubelet 이 **노드를 살리려고** 메모리 · 디스크가 모자랄 때 파드를 내보낸다. [기초 8편]({% post_url 2026-12-03-k8s-basics-resources %}) 5장에서 말로만 했던 것이다

기초 8편에서는 "노드 메모리를 일부러 바닥내는 실험은 하지 않았다"고 했다. 이번에는 연습용 kind 노드에서 kubelet 의 **기준선을 올려서**, 노드를 실제로 바닥내지 않고도 퇴출을 일으켜 본다.

![선점과 노드 압박 퇴출 비교](/assets/img/posts/k8s-advanced-preemption-eviction.svg){: w="960" h="500" }
_선점은 스케줄러가 자리를 만들려고, 퇴출은 kubelet 이 노드를 살리려고 한다_

## 0. 따라 하기 전에

> [심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}) 0장의 **kind 클러스터 `lab-k8s`**(컨트롤 플레인 1 + 워커 2, 각 워커는 컴퓨터의 CPU · 메모리를 다 본다)와 **`lab` 네임스페이스**를 그대로 쓴다. 5편 6장까지 치웠으면 `lab` 은 비어 있어야 한다.
{: .prompt-info }

```bash
kubectl config current-context        # kind-lab-k8s
kubectl config set-context --current --namespace=lab
kubectl get all                       # No resources found
```

> 이 편의 숫자(코어 수 · 메모리 기준)는 **필자의 컴퓨터(20코어, 메모리 약 125GiB)에 맞춘 것**이다. 내 컴퓨터에서는 각 장의 "내 컴퓨터에 맞추기"를 따라 숫자를 바꾼다. `kubectl get node lab-k8s-worker -o jsonpath='{.status.allocatable}'` 로 내 노드 크기를 먼저 본다.
{: .prompt-warning }

## 1. PriorityClass: 우선순위에 이름 붙이기

파드의 우선순위는 숫자(`spec.priority`)다. 숫자를 파드마다 직접 쓰지 않고, **PriorityClass** 라는 클러스터 객체에 이름을 붙여 두고 파드에서 이름으로 고른다. 이미 있는 것부터 본다.

```bash
kubectl get priorityclass
```

```text
NAME                      VALUE        GLOBAL-DEFAULT   AGE   PREEMPTIONPOLICY
system-cluster-critical   2000000000   false            11m   PreemptLowerPriority
system-node-critical      2000001000   false            11m   PreemptLowerPriority
```

쿠버네티스가 만들어 두는 두 개다. CoreDNS · kube-proxy · CNI 같은 시스템 파드가 쓴다. 이름이 `system-` 으로 시작하는 PriorityClass 는 사용자가 못 만든다. 사용자 것은 10억(1000000000) 이하의 숫자를 쓴다. 아무 PriorityClass 도 안 적은 파드는 **0** 이다(`globalDefault: true` 인 PriorityClass 를 하나 두면 그 값이 기본이 된다).

실습용으로 세 개를 만든다.

**priorityclasses.yaml**

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-low
value: 100
description: "lab: batch work, can be pushed out"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-high
value: 100000
description: "lab: important service"
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-high-nopreempt
value: 100000
preemptionPolicy: Never
description: "lab: important, but never pushes others out"
```

```bash
kubectl apply -f priorityclasses.yaml
kubectl get priorityclass
```

```text
priorityclass.scheduling.k8s.io/lab-low created
priorityclass.scheduling.k8s.io/lab-high created
priorityclass.scheduling.k8s.io/lab-high-nopreempt created
NAME                      VALUE        GLOBAL-DEFAULT   AGE   PREEMPTIONPOLICY
lab-high                  100000       false            0s    PreemptLowerPriority
lab-high-nopreempt        100000       false            0s    Never
lab-low                   100          false            0s    PreemptLowerPriority
system-cluster-critical   2000000000   false            11m   PreemptLowerPriority
system-node-critical      2000001000   false            11m   PreemptLowerPriority
```

우선순위는 두 군데에 쓰인다.

1. **스케줄링 큐 순서**: 5편의 `QueueSort`(`PrioritySort`)가 높은 파드를 먼저 꺼낸다
2. **선점**: 자리가 없으면 낮은 파드를 밀어낸다(2장). `preemptionPolicy: Never` 면 1번만 하고 2번은 안 한다

## 2. 선점 직접 일으키기

### 노드 하나를 낮은 파드로 채우기

`lab-k8s-worker` 에 4코어짜리 낮은 우선순위 파드 4개를 놓는다. 노드가 20코어이고 kube-system 파드가 100m 를 쓰고 있으니, 남는 건 3.9코어다.

**low-app.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: low-app
spec:
  replicas: 4
  selector:
    matchLabels: {app: low-app}
  template:
    metadata:
      labels: {app: low-app}
    spec:
      priorityClassName: lab-low
      nodeSelector:
        kubernetes.io/hostname: lab-k8s-worker
      terminationGracePeriodSeconds: 5
      containers:
      - name: app
        image: busybox:1.36
        command: ["sleep", "infinity"]
        resources:
          requests: {cpu: "4", memory: 64Mi}
```

> **내 컴퓨터에 맞추기**: 노드 CPU 가 N 코어면, `replicas × cpu` 가 N 보다 조금 작게(남는 자리 < 3장 파드의 6코어) 맞춘다. 예를 들어 8코어 노드라면 `replicas: 3`, `cpu: "2"`(6코어 사용, 2코어 남음)로 하고, 아래 `high` 파드는 `cpu: "3"` 으로 한다.
{: .prompt-tip }

```bash
kubectl apply -f low-app.yaml
kubectl rollout status deploy/low-app --timeout=90s
kubectl get pod -l app=low-app -o custom-columns=NAME:.metadata.name,PRIORITY:.spec.priority,NODE:.spec.nodeName
kubectl describe node lab-k8s-worker | grep -A4 "Allocated resources"
```

```text
deployment.apps/low-app created
...
deployment "low-app" successfully rolled out
NAME                       PRIORITY   NODE
low-app-657d47885f-4tvbs   100        lab-k8s-worker
low-app-657d47885f-dbqjb   100        lab-k8s-worker
low-app-657d47885f-kxdg5   100        lab-k8s-worker
low-app-657d47885f-t4jgl   100        lab-k8s-worker
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests      Limits
  --------           --------      ------
  cpu                16100m (80%)  0 (0%)
```

`PRIORITY` 칸에 PriorityClass 의 값 100 이 들어갔다. 파드를 만들 때 어드미션이 `priorityClassName` 을 보고 숫자를 채워 넣는다.

### 밀어내지 않는 높은 파드

먼저 우선순위는 높지만 `preemptionPolicy: Never` 인 파드를 넣는다. 6코어를 원하는데 자리는 3.9코어뿐이다.

**high-polite.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high-polite
spec:
  priorityClassName: lab-high-nopreempt
  nodeSelector:
    kubernetes.io/hostname: lab-k8s-worker
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: "6", memory: 64Mi}
```

```bash
kubectl apply -f high-polite.yaml
sleep 8
kubectl get pod high-polite
kubectl get events --field-selector involvedObject.name=high-polite -o custom-columns=REASON:.reason,MESSAGE:.message
```

```text
pod/high-polite created
NAME          READY   STATUS    RESTARTS   AGE
high-polite   0/1     Pending   0          8s
REASON             MESSAGE
FailedScheduling   0/3 nodes are available: 1 Insufficient cpu, 1 node(s) didn't match Pod's node affinity/selector, 1 node(s) had untolerated taint(s). preemption: not eligible due to preemptionPolicy=Never.
```

`preemption: not eligible due to preemptionPolicy=Never` — 선점 자격이 없어서 **기다린다**. 그래도 큐에서는 낮은 파드보다 먼저 꺼내지니, 자리가 나면 먼저 들어간다. "중요하지만 남을 죽이면서까지 들어갈 일은 아닌" 배치 작업에 쓴다.

```bash
kubectl delete pod high-polite
```

### 밀어내는 높은 파드

이번에는 같은 크기에 `lab-high`(선점 허용)를 준다.

**high.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: high
spec:
  priorityClassName: lab-high
  nodeSelector:
    kubernetes.io/hostname: lab-k8s-worker
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: "6", memory: 64Mi}
```

```bash
kubectl apply -f high.yaml
sleep 2
kubectl get pod high -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,NOMINATED:.status.nominatedNodeName,NODE:.spec.nodeName
sleep 12
kubectl get pod -o custom-columns=NAME:.metadata.name,PRIORITY:.spec.priority,STATUS:.status.phase,NODE:.spec.nodeName
```

```text
pod/high created
NAME   STATUS    NOMINATED        NODE
high   Pending   lab-k8s-worker   <none>
NAME                       PRIORITY   STATUS    NODE
high                       100000     Running   lab-k8s-worker
low-app-657d47885f-4tvbs   100        Running   lab-k8s-worker
low-app-657d47885f-dbqjb   100        Running   lab-k8s-worker
low-app-657d47885f-kxdg5   100        Running   lab-k8s-worker
low-app-657d47885f-mjrhc   100        Pending   <none>
```

순서대로 일어난 일을 이벤트로 본다.

```bash
kubectl get events --sort-by=.lastTimestamp -o custom-columns=REASON:.reason,OBJECT:.involvedObject.name,BY:.reportingComponent,MESSAGE:.message | grep -E 'REASON|Preempted|high |low-app.*FailedScheduling|FailedScheduling.*high|Scheduled.*high'
```

```text
REASON              OBJECT                              BY                      MESSAGE
FailedScheduling    high                                default-scheduler       0/3 nodes are available: 1 Insufficient cpu, 1 node(s) didn't match Pod's node affinity/selector, 1 node(s) had untolerated taint(s). preemption: found a potential placement for pod on node lab-k8s-worker, preempting 1 victims
Preempted           low-app-657d47885f-t4jgl            default-scheduler       Preempted by pod d67acaff-fc33-497b-941d-3a0e12cbd7c7 on node lab-k8s-worker
Scheduled           high                                default-scheduler       Successfully assigned lab/high to lab-k8s-worker
FailedScheduling    low-app-657d47885f-mjrhc            default-scheduler       0/3 nodes are available: 1 Insufficient cpu, 1 node(s) didn't match Pod's node affinity/selector, 1 node(s) had untolerated taint(s). preemption: 0/3 nodes are available: 1 No preemption victims found for incoming pod, 2 Preemption is not helpful for scheduling.
```

(`grep` 은 줄을 고르는 것이라 내 화면에는 다른 줄이 더 섞일 수 있다.) 한 줄씩:

1. **Filter 에서 탈락**(자리 3.9 < 6) → 노드 0개 → `PostFilter`(선점) 호출. 스케줄러는 노드마다 "우선순위가 더 낮은 파드를 빼면 들어가나"를 계산했고, `lab-k8s-worker` 에서 **희생 파드 1개**면 된다고 찾았다(4코어 빼면 7.9 ≥ 6). 희생은 **되도록 적게, 우선순위 낮은 것부터** 고른다
2. 희생 파드를 지우고(`Preempted`), `high` 에 **`nominatedNodeName`** 을 적었다. 희생 파드가 끝날 때까지(`terminationGracePeriodSeconds`, 여기선 5초) 자리를 "찜"해 두는 표시다. 그 사이 다른 파드가 그 자리를 채가지 않게 스케줄러가 계산에 넣는다
3. 자리가 나자 `high` 를 묶었다(`Scheduled`)
4. Deployment 는 파드가 하나 사라졌으니 **새 파드**(`mjrhc`)를 만들었지만 자리가 없어 Pending 이다. 이 파드도 선점을 시도하지만 `No preemption victims found` — 자기보다 **우선순위가 낮은** 파드가 없어서 밀어낼 수 없다

> 밀려난 파드는 그냥 사라지는 게 아니다. 컨트롤러가 다시 만들고, 그 파드는 **다른 노드에 자리가 있으면** 거기로 간다. 이 실습은 `nodeSelector` 로 노드 하나에 묶어서 Pending 이 됐다. 실제로는 "중요한 파드가 들어가고, 덜 중요한 파드가 다른 노드로 옮겨 간다"가 선점이 노리는 모습이다.
{: .prompt-tip }

선점에서 알아 둘 것([문서](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)):

- [PodDisruptionBudget](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)(PDB)를 **되도록** 지킨다. 지키는 방법이 없으면 PDB 를 어기고라도 밀어낸다
- 희생 파드는 **우아하게 종료**된다(SIGTERM → grace period). 그동안 자리가 비지 않으니 높은 파드가 바로 뜨지는 않는다
- 높은 파드가 어떤 낮은 파드와 "같은 곳에 있고 싶다"(pod affinity)고 적어 두었으면, 그 파드를 밀어내는 선택은 하지 않는다. 밀어내면 친화성 조건이 깨지기 때문이다
- 우선순위를 남발하면 서로 밀어내기가 된다. 보통 "시스템 > 서비스 > 배치" 정도의 몇 단계만 둔다. 한 팀이 높은 PriorityClass 만 쓰지 못하게 [ResourceQuota 의 scopeSelector](https://kubernetes.io/docs/concepts/policy/resource-quotas/) 로 PriorityClass 별 할당량을 거는 방법이 있다

치운다.

```bash
kubectl delete -f high.yaml -f low-app.yaml
```

## 3. 노드 압박 퇴출: kubelet 이 노드를 지키는 법

이번에는 스케줄러가 아니라 **kubelet** 이다. kubelet 은 10초마다 노드의 남은 자원을 재고, 기준선(eviction threshold) 밑으로 내려가면 파드를 내보낸다([문서](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)).

| 신호 | 뜻 | 기본 hard 기준 |
|---|---|---|
| `memory.available` | 노드에서 아직 쓸 수 있는 메모리 | `< 100Mi` |
| `nodefs.available` | kubelet 디렉터리 · 로그가 있는 파일 시스템 | `< 10%` |
| `imagefs.available` | 컨테이너 이미지 · 쓰기 층이 있는 파일 시스템 | `< 15%` |
| `nodefs.inodesFree` | 파일 개수(inode) 여유 | `< 5%` |
| `pid.available` | 프로세스 번호 여유 | (기본 없음) |

기준은 **hard**(넘으면 즉시, grace period 없이 종료)와 **soft**(`evictionSoft` + 유예 시간을 넘게 버티면 종료)가 있다.

### 내 노드가 보는 "남은 메모리"

kubelet 이 계산한 값을 직접 볼 수 있다.

```bash
kubectl get --raw /api/v1/nodes/lab-k8s-worker2/proxy/stats/summary | jq '.node.memory.availableBytes / 1073741824'
```

```text
125.11334609985352
```

약 125.1GiB 다. `memory.available` = 노드 메모리 − 지금 쓰고 있는 메모리(working set)다. kind 노드는 컴퓨터 메모리를 다 보면서 쓰는 건 노드 컨테이너 몫만 세니 거의 전부가 남아 있다.

### 기준선을 올리기

노드 메모리를 진짜로 바닥내면 위험하다. 대신 **기준선을 "지금 남은 양보다 3GiB 아래"로 올린다.** 그러면 파드 하나가 4GiB 만 써도 기준 밑으로 내려간다. 125.1GiB 남았으니 기준을 `122Gi` 로 잡는다.

> **내 컴퓨터에 맞추기**: 위 명령의 숫자에서 3 을 빼고 내림한 값을 쓴다(예: 14.6 → `11Gi`). 4장의 `hog` 가 4GiB 를 잡으니, 컴퓨터 메모리에 4GiB 이상 여유가 있어야 한다.
{: .prompt-tip }

worker2 의 kubelet 설정 `evictionHard` 아래에 한 줄을 넣고 kubelet 을 다시 띄운다. 먼저 지금 값을 본다.

```bash
docker exec lab-k8s-worker2 cp /var/lib/kubelet/config.yaml /var/lib/kubelet/config.yaml.bak
docker exec lab-k8s-worker2 sh -c 'sed -i "s/^evictionHard:/evictionHard:\n  memory.available: 122Gi/" /var/lib/kubelet/config.yaml
  sed -n "/^evictionHard/,/^evictionPressure/p" /var/lib/kubelet/config.yaml
  systemctl restart kubelet; sleep 8; systemctl is-active kubelet'
kubectl wait --for=condition=Ready node/lab-k8s-worker2 --timeout=60s
kubectl get node lab-k8s-worker2 -o jsonpath='{range .status.conditions[*]}{.type}={.status} {end}{"\n"}'
```

```text
evictionHard:
  memory.available: 122Gi
  imagefs.available: 0%
  nodefs.available: 0%
  nodefs.inodesFree: 0%
evictionPressureTransitionPeriod: 0s
active
node/lab-k8s-worker2 condition met
MemoryPressure=False DiskPressure=False PIDPressure=False Ready=True
```

디스크 세 줄이 `0%` 인 건 kind 가 넣어 둔 값이다. 연습용 노드에서 디스크 때문에 파드가 쫓겨나지 않게 디스크 퇴출을 꺼 둔 것이다.

> `evictionHard` 는 **하나라도 적으면 나머지 기본값이 사라진다.** 기본값은 아무것도 안 적었을 때만 들어간다. 실제 노드에서 메모리 기준만 바꾸려다 디스크 기준을 통째로 꺼 버리는 실수가 흔하다. 바꿀 때는 쓰고 싶은 기준을 **전부** 적는다.
{: .prompt-warning }

## 4. 퇴출 직접 일으키기

같은 노드에 세 등급 파드를 하나씩 놓는다. `hog` 는 파이썬으로 4GiB 를 잡고 버틴다(`b"x" * 4GiB` 는 실제로 메모리에 글자를 채워서 RSS 가 4GiB 가 된다).

**pressure.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: keeper
spec:
  nodeName: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 100m, memory: 256Mi}
      limits: {cpu: 100m, memory: 256Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: modest
spec:
  nodeName: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 100m, memory: 512Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: hog
spec:
  nodeName: lab-k8s-worker2
  containers:
  - name: app
    image: python:3.12-slim
    command: ["python", "-c", "import time; a = b\"x\" * (4 * 2**30); print(\"holding 4GiB\", flush=True); time.sleep(3600)"]
```

| 파드 | QoS | 메모리 requests | 실제 사용 |
|---|---|---|---|
| `keeper` | Guaranteed | 256Mi | 거의 0 |
| `modest` | Burstable | 512Mi | 거의 0 |
| `hog` | BestEffort | 없음 | 4GiB |

5초마다 상태를 찍으며 1분 지켜본다.

```bash
kubectl apply -f pressure.yaml
for i in $(seq 1 12); do
  sleep 5; echo "--- $(date +%T)"
  kubectl get pod keeper modest hog -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,STATUS:.status.phase,REASON:.status.reason --no-headers
done
```

```text
pod/keeper created
pod/modest created
pod/hog created
--- 13:49:13
keeper   Guaranteed   Running   <none>
modest   Burstable    Running   <none>
hog      BestEffort   Pending   <none>
--- 13:49:18
keeper   Guaranteed   Running   <none>
modest   Burstable    Running   <none>
hog      BestEffort   Running   <none>
--- 13:49:23
keeper   Guaranteed   Running   <none>
modest   Burstable    Running   <none>
hog      BestEffort   Failed    Evicted
...
```

(뒤의 줄은 같아서 줄였다.) `hog` 가 뜨고 몇 초 만에 **`Failed` / `Evicted`** 가 됐다. 나머지 둘은 그대로다. 이유를 본다.

```bash
kubectl get pod hog -o jsonpath='{.status.message}{"\n"}'
kubectl get events --field-selector involvedObject.name=hog -o custom-columns=REASON:.reason,BY:.reportingComponent,MESSAGE:.message | tail -2
```

```text
The node was low on resource: memory. Threshold quantity: 122Gi, available: 127097416Ki. Container app was using 4206836Ki, request is 0, has larger consumption of memory.
Evicted   kubelet   The node was low on resource: memory. Threshold quantity: 122Gi, available: 127097416Ki. Container app was using 4206836Ki, request is 0, has larger consumption of memory.
Killing   kubelet   Stopping container app
```

- 남은 메모리 127097416Ki(≈ 121.2GiB)가 기준 122Gi 밑으로 내려갔다
- 쫓아낸 쪽은 스케줄러가 아니라 **kubelet** 이다(`BY` 칸)
- `request is 0, has larger consumption` — 고른 이유다. kubelet 은 **① requests 를 넘겨 쓰는가 → ② 우선순위(PriorityClass) → ③ requests 대비 얼마나 넘겼나** 순서로 고른다. `hog` 는 requests 0 에 4GiB 를 쓰니 1순위다. `keeper` · `modest` 는 requests 안에서 쓰고 있어서 대상이 아니다
- 한 번에 하나씩 내보내고, 다음 확인(10초 뒤) 때 아직 기준 밑이면 또 고른다

파드에는 "왜 끝났나"를 적은 조건도 붙는다.

```bash
kubectl get pod hog -o json | jq -c '.status.conditions[] | select(.type=="DisruptionTarget") | {reason, status}'
```

```text
{"reason":"TerminationByKubelet","status":"True"}
```

선점으로 지워진 파드에는 같은 자리에 `PreemptionByScheduler` 가 붙는다([파드 중단 조건](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-conditions)). 잡(Job)의 `podFailurePolicy` 가 이 값을 보고 "내 잘못으로 실패한 게 아니니 재시도 횟수에 세지 마라" 같은 판단을 할 수 있다.

> 퇴출된 파드는 `Failed` 로 **남아 있다**(위에서 `kubectl get pod hog` 가 된 이유). 맨 파드라 다시 안 뜬다. Deployment 의 파드였다면 레플리카셋이 새 파드를 만든다. `Evicted` 파드가 쌓이면 `kubectl delete pod --field-selector=status.phase=Failed` 로 치운다.
{: .prompt-tip }

## 5. 압박 중인 노드: condition 과 taint

퇴출이 일어난 노드는 표시가 붙는다.

```bash
kubectl get node lab-k8s-worker2 -o jsonpath='{range .status.conditions[*]}{.type}={.status} {end}{"\n"}{.spec.taints}{"\n"}'
kubectl get events -A --field-selector involvedObject.kind=Node,involvedObject.name=lab-k8s-worker2 -o custom-columns=TIME:.lastTimestamp,REASON:.reason,MESSAGE:.message --sort-by=.lastTimestamp | tail -2
```

```text
MemoryPressure=True DiskPressure=False PIDPressure=False Ready=True
[{"effect":"NoSchedule","key":"node.kubernetes.io/memory-pressure","timeAdded":"2026-12-10T04:49:21Z"}]
2026-12-10T04:49:20Z   EvictionThresholdMet        Attempting to reclaim memory
2026-12-10T04:49:21Z   NodeHasInsufficientMemory   Node lab-k8s-worker2 status is now: NodeHasInsufficientMemory
```

- 노드 condition `MemoryPressure=True`
- 그걸 보고 노드 컨트롤러가 **taint `node.kubernetes.io/memory-pressure:NoSchedule`** 을 붙였다([조건에 따른 taint](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-nodes-by-condition)). [기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %})의 taint 그대로다

이 상태에서 새 파드를 이 노드에 보내 본다.

**newcomers.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: new-besteffort
spec:
  nodeSelector:
    kubernetes.io/hostname: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Pod
metadata:
  name: new-burstable
spec:
  nodeSelector:
    kubernetes.io/hostname: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 100m, memory: 64Mi}
```

```bash
kubectl apply -f newcomers.yaml
sleep 6
kubectl get pod new-besteffort new-burstable
kubectl get events --field-selector reason=FailedScheduling -o custom-columns=POD:.involvedObject.name,MESSAGE:.message | grep new-
```

```text
pod/new-besteffort created
pod/new-burstable created
NAME             READY   STATUS    RESTARTS   AGE
new-besteffort   0/1     Pending   0          6s
new-burstable    0/1     Pending   0          6s
new-besteffort             0/3 nodes are available: 1 node(s) didn't match Pod's node affinity/selector, 2 node(s) had untolerated taint(s). preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
new-burstable              0/3 nodes are available: 1 node(s) didn't match Pod's node affinity/selector, 2 node(s) had untolerated taint(s). preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
```

둘 다 Pending 이다. `2 node(s) had untolerated taint(s)` 는 컨트롤 플레인 + **압박 중인 worker2** 다. 압박 중인 노드에 새 파드를 더 보내지 않는 것이다. DaemonSet 파드는 이 taint 를 견디는 toleration 을 자동으로 받아서 예외다.

### 언제 풀리나

`hog` 가 사라졌으니 메모리는 이미 넉넉하다. 그런데 condition 은 바로 안 풀린다. 풀릴 때까지 10초마다 확인한다.

```bash
until kubectl get node lab-k8s-worker2 -o jsonpath='{range .status.conditions[?(@.type=="MemoryPressure")]}{.status}{end}' | grep -q False; do sleep 10; done
kubectl get node lab-k8s-worker2 -o jsonpath='{range .status.conditions[?(@.type=="MemoryPressure")]}{.status} {.lastTransitionTime}{end}{"\n"}{.spec.taints}{"\n"}'
kubectl get pod new-besteffort new-burstable -o wide
```

```text
False 2026-12-10T04:54:26Z

NAME             READY   STATUS    RESTARTS   AGE     IP            NODE              NOMINATED NODE   READINESS GATES
new-besteffort   1/1     Running   0          4m11s   10.244.1.19   lab-k8s-worker2   <none>           <none>
new-burstable    1/1     Running   0          4m11s   10.244.1.18   lab-k8s-worker2   <none>           <none>
```

04:49:21 에 `True` 가 됐다가 **04:54:26 에 `False`**. 약 5분이다. taint 도 빠졌고(빈 줄), 기다리던 두 파드가 바로 들어갔다.

이 5분이 `evictionPressureTransitionPeriod` 의 기본값이다. 메모리가 기준 근처에서 오르내릴 때 condition 이 켜졌다 꺼졌다 하며 파드가 들어왔다 쫓겨났다 하는 걸 막는다. kind 설정 파일에는 `0s` 라고 적혀 있지만 이건 "안 적음"과 같아서 기본 5분이 쓰였다.

## 6. 정리: 파드가 사라지는 네 길

| | 선점 | 노드 압박 퇴출 | API 퇴출 | 커널 OOM 킬 |
|---|---|---|---|---|
| 누가 | 스케줄러 | kubelet | 사람 · 도구(`kubectl drain`) | 리눅스 커널 |
| 왜 | 높은 파드의 자리 | 노드 자원 기준선 | 노드 정비 | cgroup · 노드 메모리가 진짜 바닥 |
| 고르는 기준 | 우선순위 낮은 것, 적게 | requests 초과 → 우선순위 → 초과량 | 지정한 파드 | `oom_score_adj`(QoS) |
| PDB | 되도록 지킴 | **안 지킴** | 지킴 | 상관없음 |
| 종료 | grace period 지킴 | hard 면 즉시 | grace period 지킴 | SIGKILL |
| 흔적 | 이벤트 `Preempted` | `Evicted`, 노드 `MemoryPressure` | 이벤트 `Evicted`/`Killing` | `OOMKilled`, 종료 코드 137 |

API 퇴출은 `kubectl drain` 이 쓰는 길로([API-initiated eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/)), PDB 를 지키며 파드를 하나씩 내보낸다. 커널 OOM 킬은 [기초 8편]({% post_url 2026-12-03-k8s-basics-resources %}) 4 · 5장과 [실습 3편]({% post_url 2026-12-08-k8s-lab-break-and-fix %})에서 봤다. kubelet 의 퇴출이 **커널 OOM 킬러보다 먼저** 손을 쓰라고 있는 장치다. 10초마다 재다 보니 메모리가 순식간에 차면 kubelet 이 손쓰기 전에 커널이 먼저 죽인다.

## 7. 치우기

```bash
kubectl delete -f pressure.yaml -f newcomers.yaml
kubectl delete -f priorityclasses.yaml
docker exec lab-k8s-worker2 sh -c 'cp /var/lib/kubelet/config.yaml.bak /var/lib/kubelet/config.yaml
  systemctl restart kubelet; sleep 8; systemctl is-active kubelet; grep -A1 ^evictionHard /var/lib/kubelet/config.yaml'
kubectl get priorityclass
```

```text
pod "keeper" deleted
pod "modest" deleted
pod "hog" deleted
pod "new-besteffort" deleted
pod "new-burstable" deleted
priorityclass.scheduling.k8s.io "lab-low" deleted
priorityclass.scheduling.k8s.io "lab-high" deleted
priorityclass.scheduling.k8s.io "lab-high-nopreempt" deleted
active
evictionHard:
  imagefs.available: 0%
NAME                      VALUE        GLOBAL-DEFAULT   AGE   PREEMPTIONPOLICY
system-cluster-critical   2000000000   false            19m   PreemptLowerPriority
system-node-critical      2000001000   false            19m   PreemptLowerPriority
```

`evictionHard` 바로 아래가 `imagefs` 로 돌아왔으면 원래대로다. 실습 파일도 지운다.

```bash
rm priorityclasses.yaml low-app.yaml high-polite.yaml high.yaml pressure.yaml newcomers.yaml
```

kind 클러스터를 다 썼으면 지운다. 다음 편에서 또 쓸 거면 남겨 둬도 된다(노드 컨테이너 3개가 계속 돈다).

```bash
kind delete cluster --name lab-k8s
kubectl config use-context default     # K3s 로 돌아가기
```

## 8. 정리

- **PriorityClass** 는 우선순위 숫자에 붙인 이름이다. 큐 순서와 선점에 쓰인다. `preemptionPolicy: Never` 면 큐에서만 앞서고 밀어내지는 않는다
- **선점**은 스케줄러의 `PostFilter`. 노드 0개 → 낮은 파드를 빼면 되는 노드를 찾아 **희생을 적게** 고르고, `nominatedNodeName` 으로 자리를 찜한 뒤 묶는다. 밀려난 파드는 컨트롤러가 다시 만든다. 이벤트 `Preempted`
- **노드 압박 퇴출**은 kubelet. 10초마다 `memory.available` 등을 기준선과 비교해서, **requests 를 넘겨 쓰는 파드부터** 내보낸다. hard 기준이면 즉시, PDB 무시. 파드는 `Failed/Evicted` 로 남고 `DisruptionTarget: TerminationByKubelet` 이 붙는다
- 압박 중인 노드는 condition `MemoryPressure` + taint `memory-pressure:NoSchedule` 로 새 파드를 막는다. 풀린 뒤 **5분**(`evictionPressureTransitionPeriod`) 지나야 해제
- `evictionHard` 는 하나만 적어도 나머지 기본값이 사라진다. 바꿀 때는 전부 적는다
- 결국 기초 8편의 결론과 같다. **requests 를 실제 사용량만큼 적은 파드는 퇴출 대상에서 가장 뒤**다

다음 [7편]({% post_url 2026-12-21-k8s-advanced-network %})에서는 [기초 6편]({% post_url 2026-11-30-k8s-basics-network %})의 네트워크를 한 겹 더 들어간다. 파드 IP 가 노드 사이를 어떻게 건너는지(CNI · VXLAN), 서비스 IP 가 iptables · IPVS 에서 어떻게 바뀌는지 본다.

{% include series.html %}
