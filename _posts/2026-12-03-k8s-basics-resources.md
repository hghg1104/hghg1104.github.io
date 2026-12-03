---
title: "쿠버네티스 기초 8 — 자원: requests · limits 를 넘으면 (QoS · OOMKilled)"
date: 2026-12-03 09:00:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, requests, limits, qos, oomkilled, cgroup, cpu-throttling, limitrange, resourcequota]
toc: true
series: 쿠버네티스 기초
series_order: 8
image:
  path: /assets/img/posts/k8s-basics-resources.svg
  alt: requests 와 limits 가 노드의 cgroup 파일(cpu.weight, cpu.max, memory.max)로 바뀌고, CPU 를 넘으면 느려지고 메모리를 넘으면 컨테이너가 죽는다. QoS 등급에 따라 노드 메모리가 모자랄 때 먼저 쫓겨나는 순서가 정해진다
---

7편에서 스케줄러는 **requests** 만 보고 노드를 고른다고 했다. 그럼 파드가 노드에 올라간 **뒤**에는 누가, 어떻게 이 숫자를 지키게 할까?
이번 편은 `resources` 에 적은 네 숫자가 실제로 무엇이 되는지, 그리고 넘었을 때 무슨 일이 생기는지 직접 띄워서 본다. 예시는 모두 K3s 1.32 클러스터(cgroup v2)에서 이 글의 명령을 그대로 친 결과다.

![requests · limits 가 cgroup 파일로 바뀌는 그림. requests.cpu 는 cpu.weight, limits.cpu 는 cpu.max, limits.memory 는 memory.max 가 된다. CPU 를 넘으면 스로틀링으로 느려지고, 메모리를 넘으면 OOMKilled 로 죽는다](/assets/img/posts/k8s-basics-resources.svg){: w="960" h="500" }
_네 숫자 중 셋은 cgroup 파일이 되고, requests.memory 는 스케줄러 · 쫓아내기 순서에만 쓰인다_

## 0. 따라 하기 전에

1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 이번 편의 실습은 모두 **`lab` 네임스페이스** 안에서 하고, 끝에서 네임스페이스째 지운다. 6장의 쿼터가 다른 곳에 걸리지 않게 하려는 것이기도 하다.

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서 돈다
```

```text
namespace/lab created
Context "default" modified.
```

이번 편에서 만드는 파일은 7개다. 빈 폴더를 하나 만들어 그 안에서 하면 정리하기 편하다.

```bash
mkdir -p ~/k8s-lab8 && cd ~/k8s-lab8
```

> 파일은 `nano 파일이름` 으로 열어 내용을 붙여 넣고 `Ctrl+O` → `Enter` → `Ctrl+X` 로 저장한다(1편).
{: .prompt-tip }

## 1. 숫자 네 개, 쓰이는 곳은 두 군데

```yaml
resources:
  requests:        # "최소 이만큼은 있어야 해" → 스케줄러가 본다
    cpu: 100m      # 100m = 0.1 코어
    memory: 64Mi
  limits:          # "이 이상은 못 써" → 노드(커널)가 막는다
    cpu: 200m
    memory: 128Mi
```

- **requests**: 스케줄러가 노드를 고를 때 쓴다(7편). 노드의 "남은 자리"는 실제 사용량이 아니라 **이미 올라간 파드들의 requests 합**으로 계산한다
- **limits**: 노드에서 커널이 막는 상한이다. 컨테이너가 실제로 이 이상을 쓰려고 하면 막힌다

requests 를 너무 크게 적으면 실제로는 놀고 있어도 자리가 없어서 다른 파드가 못 들어온다. 노드에 다 못 들어가는 값을 일부러 적어 보자. CPU 를 500개 달라는 파드다.

`huge.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: huge}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
    resources:
      requests: {cpu: "500"}      # CPU 500개
```

```bash
kubectl apply -f huge.yaml
kubectl get pod huge
```

```text
pod/huge created
NAME   READY   STATUS    RESTARTS   AGE
huge   0/1     Pending   0          5s
```

몇 초를 기다려도 `Pending` 이다. 왜 그런지는 `describe` 의 맨 아래 Events 에 나온다.

```bash
kubectl describe pod huge | tail -3
```

```text
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  5s    default-scheduler  0/1 nodes are available: 1 Insufficient cpu. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```

`Insufficient cpu`, 들어갈 노드가 없다는 뜻이다. 확인했으면 지운다(남겨 두면 6장의 쿼터 계산에 끼어든다).

```bash
kubectl delete pod huge
```

노드마다 지금까지 잡힌 requests 합은 `describe node` 의 `Allocated resources` 에서 본다.

```bash
kubectl describe node | grep -A6 "Allocated resources"
```

```text
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests     Limits
  --------           --------     ------
  cpu                1020m (..%)  10 (..%)
  memory             1692Mi (..%) 6026Mi (..%)
  ephemeral-storage  0 (0%)       0 (0%)
```

숫자는 노드 크기와 떠 있는 파드에 따라 다르다(퍼센트는 필자 서버 크기라 가렸다). limits 합은 100% 를 넘어도 된다. 모두가 동시에 상한까지 쓰지는 않는다는 가정이고, 이걸 **오버커밋**이라고 한다. 그 가정이 깨질 때 무슨 일이 생기는지가 5장이다.

## 2. 숫자가 cgroup 파일이 된다

0편에서 컨테이너의 자원 제한은 결국 리눅스 cgroup 이라고 했다. 정말 그런지 컨테이너 안에서 `/sys/fs/cgroup` 을 읽어 본다. 파드 네 개를 서로 다른 설정으로 띄운다.

| 파드 | requests | limits | 하는 일 |
|---|---|---|---|
| `be` | 없음 | 없음 | 가만히 있음(`sleep`) |
| `burst` | cpu 50m, memory 32Mi | memory 64Mi | 가만히 있음 |
| `guar` | cpu 100m, memory 64Mi | cpu 100m, memory 64Mi | 가만히 있음 |
| `spin` | cpu 50m, memory 16Mi | cpu 100m, memory 32Mi | CPU 를 끝없이 씀(3장) |

네 개를 한 파일에 `---` 로 이어 적는다.

`qos.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: be}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
---
apiVersion: v1
kind: Pod
metadata: {name: burst}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
    resources:
      requests: {cpu: 50m, memory: 32Mi}
      limits: {memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata: {name: guar}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
    resources:
      requests: {cpu: 100m, memory: 64Mi}
      limits: {cpu: 100m, memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata: {name: spin}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sh, -c, "while :; do :; done"]   # CPU 를 끝없이 씀
    resources:
      requests: {cpu: 50m, memory: 16Mi}
      limits: {cpu: 100m, memory: 32Mi}
```

```bash
kubectl apply -f qos.yaml
kubectl get pod
```

```text
NAME    READY   STATUS    RESTARTS   AGE
be      1/1     Running   0          10s
burst   1/1     Running   0          10s
guar    1/1     Running   0          10s
spin    1/1     Running   0          10s
```

넷 다 `Running` 이 되면, 파드마다 cgroup 파일 세 개를 읽는다. 같은 명령을 파드 이름만 바꿔 네 번 치는 대신 `for` 로 돌린다. 여러 줄을 한꺼번에 복사해서 붙여 넣으면 된다.

```bash
for p in be burst guar spin; do
  echo "== $p"
  kubectl exec $p -- sh -c 'echo "cpu.max    = $(cat /sys/fs/cgroup/cpu.max)"; echo "cpu.weight = $(cat /sys/fs/cgroup/cpu.weight)"; echo "memory.max = $(cat /sys/fs/cgroup/memory.max)"'
done
```

```text
== be
cpu.max    = max 100000
cpu.weight = 1
memory.max = max
== burst
cpu.max    = max 100000
cpu.weight = 2
memory.max = 67108864
== guar
cpu.max    = 10000 100000
cpu.weight = 4
memory.max = 67108864
== spin
cpu.max    = 10000 100000
cpu.weight = 2
memory.max = 33554432
```

> 한 파드만 보고 싶으면 `kubectl exec guar -- cat /sys/fs/cgroup/memory.max` 처럼 하나씩 쳐도 된다. `67108864` 는 바이트 단위라 64Mi, `33554432` 는 32Mi 다.
{: .prompt-tip }

정리하면 이렇다.

| 적은 값 | cgroup 파일 | 뜻 |
|---|---|---|
| `requests.cpu` | `cpu.weight` | CPU 가 **모자랄 때** 나눠 갖는 비율. 남을 때는 아무 의미 없음 |
| `limits.cpu` | `cpu.max` | 100ms(100000µs) 마다 쓸 수 있는 시간. `10000 100000` = 100ms 중 10ms = 0.1 코어 |
| `limits.memory` | `memory.max` | 넘으면 커널이 프로세스를 죽인다 |
| `requests.memory` | (없음) | cgroup 에는 안 들어간다. 스케줄러와 5장의 쫓아내기 순서에만 쓰인다 |

`cpu.max` 의 `max` 는 "상한 없음"이다. limits.cpu 를 안 적은 `be` · `burst` 는 노드 CPU 가 남는 한 얼마든지 쓴다.

## 3. CPU 를 넘으면: 죽지 않고 느려진다

`spin` 파드는 `while :; do :; done` 으로 CPU 를 끝없이 쓰려고 한다. 상한은 100m(0.1 코어)이다. 띄운 지 20초쯤 지나서 cgroup 통계를 본다.

```bash
kubectl exec spin -- cat /sys/fs/cgroup/cpu.stat
```

```text
usage_usec 2207501
user_usec 2183862
system_usec 23638
core_sched.force_idle_usec 0
nr_periods 221
nr_throttled 221
throttled_usec 3289602
nr_bursts 0
burst_usec 0
```

볼 줄은 네 개다. 숫자는 띄운 뒤 지난 시간에 따라 계속 커진다.

- `nr_periods 221`: 100ms 구간을 221번 지났다(약 22초)
- `usage_usec 2207501`: 그동안 CPU 를 2.2초만 썼다. 22초의 딱 10%, 0.1 코어다
- `nr_throttled 221`: 221번 **모두** 상한에 걸려 멈췄다
- `throttled_usec 3289602`: 멈춰서 기다린 시간이 합쳐서 약 3.3초다

`kubectl top` 으로 봐도 딱 상한에 붙어 있다.

```bash
kubectl top pod spin
```

```text
NAME   CPU(cores)   MEMORY(bytes)
spin   100m         0Mi
```

> `top` 은 K3s 에 기본으로 들어 있는 metrics-server 가 모은 값을 보여 준다. 파드를 띄운 직후에는 `podmetrics ... not found` 가 나온다. 1분쯤 기다렸다 다시 친다.
{: .prompt-info }

컨테이너는 죽지 않는다. 그냥 **느려진다**. 이게 CPU limits 의 함정이다.

- 상한은 100ms 단위로 계산한다. 스레드 여러 개가 동시에 돌면 10ms 몫을 몇 ms 만에 다 쓰고, 그 100ms 의 남은 시간 내내 멈춘다
- 그래서 평균 CPU 사용량이 limit 보다 한참 낮아도 **응답이 가끔 수십 ms 씩 튄다**. 대시보드의 평균 그래프에는 안 보인다
- 의심되면 `cpu.stat` 의 `nr_throttled` 가 늘고 있는지 본다

그래서 응답 시간이 중요한 서비스는 **CPU limits 를 아예 안 적고 requests 만 적는** 경우가 많다. requests 덕분에 바쁠 때도 자기 몫(`cpu.weight`)은 보장받고, 남는 CPU 는 마음껏 쓴다. 반대로 다른 팀과 노드를 같이 쓰는데 한 파드가 CPU 를 다 먹으면 곤란하다면 limits 를 건다. 어느 쪽이 맞는지는 상황마다 다르다.

## 4. 메모리를 넘으면: 컨테이너째 죽는다

메모리는 CPU 처럼 "잠깐 멈췄다 다시 주기"가 안 된다. 이미 준 메모리를 뺏을 방법이 없으니 커널은 프로세스를 **죽인다**. 3편에서 본 `OOMKilled` · 종료 코드 137 이 이것이다.

이번에는 조금 다르게 해 본다. 메인 프로세스는 가만히 있고, 3초 뒤 **자식 프로세스 하나만** 메모리를 200MB 쓰게 한다(limit 64Mi). 메인이 살아남으면 30초 뒤 `main still alive` 를 찍는다.

`child-oom.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: child-oom}
spec:
  restartPolicy: Never            # 죽으면 다시 띄우지 않음 → 결과를 그대로 볼 수 있다
  containers:
  - name: c
    image: busybox:1.36
    command:
    - sh
    - -c
    - |
      echo main start
      (sleep 3; head -c 200m /dev/zero | tail > /dev/null) &
      sleep 30
      echo main still alive
    resources:
      requests: {memory: 64Mi}
      limits: {memory: 64Mi}
```

`restartPolicy: Never` 를 빼면 기본값(`Always`)이라 죽자마자 다시 뜨고, 결국 3편의 `CrashLoopBackOff` 가 된다. 여기서는 한 번 죽은 모습을 보려고 다시 띄우지 않게 했다.

```bash
kubectl apply -f child-oom.yaml
sleep 15                        # 3초 뒤 자식이 메모리를 쓰기 시작하니 넉넉히 기다린다
kubectl get pod child-oom
kubectl logs child-oom
```

```text
NAME        READY   STATUS      RESTARTS   AGE
child-oom   0/1     OOMKilled   0          15s

main start
```

`main still alive` 는 끝내 안 찍혔다. 자식 하나가 넘었는데 **컨테이너 전체가 죽었다.** 노드의 커널 로그를 보면 자식(`head`, `tail`)만이 아니라 메인 `sh` 까지 같이 죽은 게 보인다.

```bash
sudo dmesg | grep "Memory cgroup out of memory" | tail -3
```

```text
Memory cgroup out of memory: Killed process 1349014 (sh) ... oom_score_adj:999
Memory cgroup out of memory: Killed process 1349354 (head) ... oom_score_adj:999
Memory cgroup out of memory: Killed process 1349355 (tail) ... oom_score_adj:999
```

cgroup v2 에서 쿠버네티스(1.28 부터)는 `memory.oom.group` 을 켜서, 한 프로세스가 넘으면 같은 컨테이너의 프로세스를 다 같이 죽인다. 반쯤 죽은 채로 이상하게 도는 것보다 깔끔하게 재시작하는 게 낫다는 판단이다.

> 네 번 돌려서 세 번은 `OOMKilled`, 한 번은 STATUS 가 `Error` 로 나왔다. 종료 코드는 둘 다 137 이다. 커널이 죽인 순서에 따라 런타임이 이유를 다르게 적을 때가 있다. 종료 코드는 `kubectl get pod child-oom -o jsonpath='{.status.containerStatuses[0].state.terminated.exitCode}'` 로 본다.
{: .prompt-info }

메모리 쪽에서 알아 둘 것:

- **페이지 캐시도 컨테이너 메모리로 센다.** 파일을 많이 읽고 쓰면 사용량이 올라간다. 다만 캐시는 커널이 비울 수 있어서, 보통은 OOM 전에 먼저 비워진다
- `emptyDir` 에 `medium: Memory` 를 주면 tmpfs 라서, 거기 쓴 파일이 그대로 메모리 사용량이 된다
- JVM · Node.js 처럼 힙 크기를 스스로 정하는 런타임은 컨테이너 limit 을 보고 힙을 잡는지 확인한다(옛 버전은 노드 전체 메모리를 보고 잡았다가 OOM 이 났다)

## 5. 노드 메모리가 모자랄 때: QoS 등급

limits 합이 노드보다 클 수 있다(오버커밋). 모두가 한꺼번에 메모리를 많이 쓰면 노드 자체가 모자라게 된다. 이때 **누구부터 내보낼지**를 정하는 게 QoS 등급이다. 쿠버네티스가 requests · limits 를 보고 자동으로 붙인다.

| 등급 | 조건 | 예 |
|---|---|---|
| **Guaranteed** | 모든 컨테이너가 CPU · 메모리 둘 다 requests = limits | `guar` |
| **Burstable** | 하나라도 requests 나 limits 를 적었지만 Guaranteed 는 아님 | `burst`, `spin`, `child-oom` |
| **BestEffort** | 아무것도 안 적음 | `be` |

2장에서 띄운 파드의 등급을 본다.

```bash
kubectl get pod -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
```

```text
NAME        QOS
be          BestEffort
burst       Burstable
child-oom   Burstable
guar        Guaranteed
spin        Burstable
```

`spin` 은 CPU · 메모리 limits 를 다 적었는데도 Burstable 이다. requests 와 limits 가 **같아야** Guaranteed 다. `child-oom` 도 메모리만 적고 CPU 를 안 적어서 Burstable 이다.

이 등급은 실제로 커널의 OOM 점수 보정값(`oom_score_adj`)이 된다. 컨테이너의 첫 프로세스(PID 1)에 붙은 값을 읽는다.

```bash
for p in be burst spin guar; do
  echo "$p $(kubectl exec $p -- cat /proc/1/oom_score_adj)"
done
```

```text
be 1000
burst 999
spin 999
guar -997
```

숫자가 클수록 커널 OOM 킬러가 먼저 고른다. BestEffort 는 최대값 1000 이라 1순위, Guaranteed 는 -997 이라 거의 마지막이다. Burstable 은 노드 메모리 대비 requests 가 클수록 숫자가 작아진다. 우리 노드는 메모리가 커서 999 가 나왔지만, 메모리 2GB 짜리 작은 노드라면 `burst` 가 980 대로 조금 작게 나온다.

노드 메모리가 모자라면 두 단계로 일이 생긴다.

1. **kubelet 의 쫓아내기(eviction)**: 노드의 남은 메모리가 기준(기본 `memory.available < 100Mi`)보다 적어지면, kubelet 이 파드를 골라 **지운다**. requests 보다 많이 쓰는 파드부터, 같으면 우선순위(PriorityClass)가 낮고 많이 넘은 순서로 고른다. 파드는 `Evicted` 상태로 남는다
2. **커널 OOM 킬러**: kubelet 이 손쓰기 전에 메모리가 바닥나면 커널이 직접 프로세스를 죽인다. 이때 위의 `oom_score_adj` 가 쓰인다

결국 **requests 만큼만 쓰는 파드는 안전하고, requests 를 넘겨 쓰는 파드부터 위험하다.** 중요한 파드라면 메모리 requests 를 실제 사용량만큼 적고, limits 도 같은 값으로 맞춰 Guaranteed 로 두는 게 무난하다.

> 노드 전체 메모리를 일부러 바닥내는 실험은 하지 않았다. 다른 것이 같이 도는 서버라면 따라 하지 않는 게 좋다. 5장은 설명만 한다.
{: .prompt-info }

### K3s 는 시스템 몫을 따로 안 떼어 둔다

노드의 전체 크기(`capacity`)와 파드에 내줄 수 있는 크기(`allocatable`)를 나란히 본다.

```bash
kubectl get node -o jsonpath='{.items[0].status.capacity}{"\n"}{.items[0].status.allocatable}{"\n"}'
```

```text
{"cpu":"<코어 수>","ephemeral-storage":"...","hugepages-1Gi":"0","hugepages-2Mi":"0","memory":"<메모리>Ki","pods":"110"}
{"cpu":"<코어 수>","ephemeral-storage":"...","hugepages-1Gi":"0","hugepages-2Mi":"0","memory":"<메모리>Ki","pods":"110"}
```

`<코어 수>` · `<메모리>` 자리에는 내 컴퓨터 크기가 나온다(필자 서버 값은 가렸다). 볼 것은 **두 줄의 cpu · memory 가 똑같다**는 점이다. K3s 기본 설정에서는 OS · kubelet · containerd 몫을 따로 떼어 두지 않는다는 뜻이다. 파드 requests 로 노드를 꽉 채우면 시스템 프로세스와 파드가 메모리를 두고 다툰다.

작은 장비(엣지 보드 같은)에서는 이게 꽤 중요하다. kubelet 설정으로 몫을 떼어 둘 수 있다.

> **해 보고 싶을 때만(선택)**: K3s 를 다시 띄워야 해서 그 노드의 파드가 잠깐 흔들린다. 숫자는 내 장비 크기에 맞춰 줄인다(메모리 2GB 장비라면 아래의 절반 이하).
{: .prompt-warning }

```yaml
# /etc/rancher/k3s/config.yaml  (sudo nano 로 연다. 파일이 없으면 새로 만든다)
kubelet-arg:
  - "system-reserved=cpu=500m,memory=1Gi"
  - "kube-reserved=cpu=500m,memory=512Mi"
```

```bash
sudo systemctl restart k3s
kubectl get node -o jsonpath='{.items[0].status.allocatable}{"\n"}'   # cpu · memory 가 capacity 보다 작아졌으면 적용된 것
```

## 6. 네임스페이스 단위로 막기: LimitRange · ResourceQuota

사람이 매번 숫자를 잘 적어 줄 거라고 믿기 어렵다. 네임스페이스 단위로 두 가지를 걸 수 있다.

- **ResourceQuota**: 네임스페이스 **전체 합**의 상한
- **LimitRange**: 컨테이너 **하나**의 기본값 · 최소 · 최대

### 먼저 앞의 파드를 다 지운다

쿼터는 네임스페이스에 이미 있는 파드까지 센다. 깨끗한 상태에서 보려고 2 · 4장의 파드를 먼저 지운다.

```bash
kubectl delete pod --all
```

```text
pod "be" deleted
pod "burst" deleted
pod "child-oom" deleted
pod "guar" deleted
pod "spin" deleted
```

이 명령은 **30초쯤 걸린다.** `sleep` 이 PID 1 로 돌면서 종료 신호(SIGTERM)를 무시해서, 쿠버네티스가 30초를 다 기다린 뒤 강제로 끄기 때문이다(3편 6장). 다른 창에서 `kubectl get pod` 를 쳐 보면 그동안 `Terminating` 으로 남아 있다. 명령이 끝나고 아래처럼 나오면 다음으로 간다.

```bash
kubectl get pod
```

```text
No resources found in lab namespace.
```

> **겪은 것: 지우는 중인 파드도 쿼터를 먹는다.** 처음 해 볼 때는 파드가 아직 `Terminating` 인 채로 쿼터를 걸고 새 파드를 만들었는데, 하나도 못 만들었다.
> `exceeded quota: q, requested: pods=1,requests.cpu=50m, used: pods=4,requests.cpu=200m, limited: pods=3,requests.cpu=200m`
> `used: pods=4` 는 아직 지워지는 중이던 옛 파드 네 개였다. **완전히 사라질 때까지는 쿼터에 잡힌다.** 롤링 업데이트 중에 쿼터가 빡빡하면 새 파드가 안 만들어지는 이유가 이것이다. 쿼터는 `maxSurge` 만큼 여유를 두고 잡는다.
{: .prompt-warning }

### ResourceQuota 를 걸면 requests 없는 파드는 못 만든다

`lab` 네임스페이스 전체에 상한을 건다. CPU requests 합 200m, 파드 3개까지다.

`quota.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: {name: q}
spec:
  hard:
    requests.cpu: 200m
    requests.memory: 256Mi
    limits.memory: 512Mi
    pods: "3"
```

`resources` 를 하나도 안 적은 파드도 하나 준비한다.

`noreq.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: noreq}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
```

```bash
kubectl apply -f quota.yaml
kubectl apply -f noreq.yaml
```

```text
resourcequota/q created
Error from server (Forbidden): error when creating "noreq.yaml": pods "noreq" is forbidden: failed quota: q: must specify limits.memory for: c; requests.cpu for: c; requests.memory for: c
```

API 서버가 바로 거절했다. 쿼터가 `requests.cpu` 를 세고 있으니, 안 적힌 파드는 셀 수가 없어서 막는 것이다. `for: c` 의 `c` 는 컨테이너 이름이다.

### LimitRange 가 빈칸을 채워 준다

`limitrange.yaml`:

```yaml
apiVersion: v1
kind: LimitRange
metadata: {name: lr}
spec:
  limits:
  - type: Container
    defaultRequest: {cpu: 50m, memory: 32Mi}   # requests 기본값
    default: {memory: 64Mi}                     # limits 기본값
    max: {memory: 256Mi}                        # 이보다 큰 limits 는 거절
```

LimitRange 를 건 뒤, **같은 `noreq.yaml` 을 그대로** 다시 apply 한다.

```bash
kubectl apply -f limitrange.yaml
kubectl apply -f noreq.yaml
```

```text
limitrange/lr created
pod/noreq created
```

이번엔 들어간다. 2편의 **어드미션** 단계에서 LimitRange 가 빈칸을 채워 넣었기 때문이다. 실제로 들어간 값을 본다.

```bash
kubectl get pod noreq -o jsonpath='{.spec.containers[0].resources}{"\n"}'
kubectl get pod noreq -o yaml | grep limit-ranger
```

```text
{"limits":{"memory":"64Mi"},"requests":{"cpu":"50m","memory":"32Mi"}}
    kubernetes.io/limit-ranger: 'LimitRanger plugin set: cpu, memory request for container
```

파일에는 없던 `resources` 가 생겼고, 누가 넣었는지 어노테이션에도 남아 있다.

### max 를 넘으면 거절

메모리 limit 을 1Gi 로 적은 파드를 만들어 본다.

`big.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata: {name: big}
spec:
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
    resources:
      limits: {memory: 1Gi}
```

```bash
kubectl apply -f big.yaml
```

```text
Error from server (Forbidden): error when creating "big.yaml": pods "big" is forbidden: maximum memory usage per Container is 256Mi, but limit is 1Gi
```

### 파드 수 상한에 닿으면

지금 `noreq` 하나가 떠 있다. 쿼터는 `pods: "3"` 이니 두 개 더는 되고 세 번째에서 막혀야 한다. 이번엔 파일 없이 `kubectl run` 으로 빠르게 만든다(빈칸은 LimitRange 가 채운다).

```bash
kubectl run more1 --image=busybox:1.36 -- sleep 3600
kubectl run more2 --image=busybox:1.36 -- sleep 3600
kubectl run more3 --image=busybox:1.36 -- sleep 3600
```

```text
pod/more1 created
pod/more2 created
Error from server (Forbidden): pods "more3" is forbidden: exceeded quota: q, requested: pods=1, used: pods=3, limited: pods=3
```

쿼터가 지금 얼마나 찼는지는 이렇게 본다.

```bash
kubectl describe quota q
```

```text
Name:            q
Namespace:       lab
Resource         Used   Hard
--------         ----   ----
limits.memory    192Mi  512Mi
pods             3      3
requests.cpu     150m   200m
requests.memory  96Mi   256Mi
```

파드 3개 × (CPU 50m, 메모리 32Mi · limit 64Mi), LimitRange 가 채운 값이 그대로 더해졌다.

## 7. 숫자는 어떻게 정하나

정답은 없지만, 처음 시작할 때는 이렇게 하면 크게 틀리지 않는다.

1. 일단 넉넉하게 띄우고 `kubectl top pod`(metrics-server, K3s 기본 포함)로 실제 사용량을 며칠 본다
2. **requests = 평소 사용량**(조금 위). 너무 크면 노드가 놀고, 너무 작으면 쫓겨나는 1순위가 된다
3. **메모리 limits = requests 와 같게 또는 조금 위.** 차이가 크면 오버커밋이 커진다
4. **CPU limits 는 필요할 때만.** 걸었다면 `nr_throttled` 를 지켜본다
5. 공용 클러스터라면 네임스페이스에 LimitRange 로 기본값을, ResourceQuota 로 전체 상한을 건다

## 8. 치우기

`lab` 네임스페이스를 지우면 안에 만든 파드 · 쿼터 · LimitRange 가 다 같이 지워진다. 기본 네임스페이스를 `default` 로 되돌리는 것도 잊지 않는다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

`sleep` 파드들 때문에 30초쯤 걸린다. 만든 파일도 필요 없으면 지운다.

```bash
cd ~ && rm -rf ~/k8s-lab8
```

5장에서 `/etc/rancher/k3s/config.yaml` 을 고쳤다면, 그 줄을 지우고 `sudo systemctl restart k3s` 하면 원래대로 돌아간다.

## 9. 정리

- requests 는 **스케줄러가 자리 계산**에, limits 는 **커널이 상한**에 쓴다
- `requests.cpu` → `cpu.weight`, `limits.cpu` → `cpu.max`, `limits.memory` → `memory.max`. `requests.memory` 는 cgroup 에 안 들어간다
- CPU 를 넘으면 **느려지고**(스로틀링, `nr_throttled`), 메모리를 넘으면 **컨테이너째 죽는다**(OOMKilled, 137)
- QoS 등급(Guaranteed · Burstable · BestEffort)은 노드 메모리가 모자랄 때 **누가 먼저 나가는지**를 정한다
- K3s 는 기본으로 시스템 몫을 안 떼어 둔다. 작은 노드라면 `system-reserved` 를 건다
- LimitRange 는 빈칸 채우기 · 최대값, ResourceQuota 는 네임스페이스 합. **지우는 중인 파드도 쿼터에 잡힌다**

지금까지는 늘 관리자 권한으로 kubectl 을 쳤다. 다음 9편에서는 그 "권한"이 어디서 오는지, 파드 안의 프로그램은 어떤 권한으로 API 서버를 부르는지(kubeconfig · ServiceAccount · RBAC) 본다.

{% include series.html %}
