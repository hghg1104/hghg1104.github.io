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
이번 편은 `resources` 에 적은 네 숫자가 실제로 무엇이 되는지, 그리고 넘었을 때 무슨 일이 생기는지 본다. 예시는 모두 K3s 1.32 클러스터(cgroup v2)에서 직접 돌려 본 결과다.

![requests · limits 가 cgroup 파일로 바뀌는 그림. requests.cpu 는 cpu.weight, limits.cpu 는 cpu.max, limits.memory 는 memory.max 가 된다. CPU 를 넘으면 스로틀링으로 느려지고, 메모리를 넘으면 OOMKilled 로 죽는다](/assets/img/posts/k8s-basics-resources.svg){: w="960" h="500" }
_네 숫자 중 셋은 cgroup 파일이 되고, requests.memory 는 스케줄러 · 쫓아내기 순서에만 쓰인다_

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

requests 를 너무 크게 적으면 실제로는 놀고 있어도 자리가 없어서 다른 파드가 못 들어온다. 노드에 다 못 들어가는 값을 적으면 이렇게 된다.

```text
$ kubectl get pod huge          # requests.cpu: "500"
NAME   READY   STATUS    RESTARTS   AGE
huge   0/1     Pending   0          6s

FailedScheduling   0/1 nodes are available: 1 Insufficient cpu.
```

노드마다 지금까지 잡힌 requests 합은 `kubectl describe node` 의 `Allocated resources` 에서 본다.

```text
Allocated resources:
  (Total limits may be over 100 percent, i.e., overcommitted.)
  Resource           Requests     Limits
  cpu                1120m (2%)   10200m (21%)
  memory             1620Mi (1%)  6154Mi (4%)
```

limits 합은 100% 를 넘어도 된다. 모두가 동시에 상한까지 쓰지는 않는다는 가정이고, 이걸 **오버커밋**이라고 한다. 그 가정이 깨질 때 무슨 일이 생기는지가 5장이다.

## 2. 숫자가 cgroup 파일이 된다

0편에서 컨테이너의 자원 제한은 결국 리눅스 cgroup 이라고 했다. 정말 그런지 컨테이너 안에서 `/sys/fs/cgroup` 을 읽어 봤다. 파드 네 개를 서로 다른 설정으로 띄웠다.

| 파드 | requests | limits |
|---|---|---|
| `be` | 없음 | 없음 |
| `burst` | cpu 50m, memory 32Mi | memory 64Mi |
| `guar` | cpu 100m, memory 64Mi | cpu 100m, memory 64Mi |
| `spin` | cpu 50m, memory 16Mi | cpu 100m, memory 32Mi |

```bash
kubectl exec <파드> -- sh -c 'cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/cpu.weight /sys/fs/cgroup/memory.max'
```

```text
be     cpu.max=max 100000    cpu.weight=1  memory.max=max
burst  cpu.max=max 100000    cpu.weight=2  memory.max=67108864   (64Mi)
guar   cpu.max=10000 100000  cpu.weight=4  memory.max=67108864   (64Mi)
spin   cpu.max=10000 100000  cpu.weight=2  memory.max=33554432   (32Mi)
```

정리하면 이렇다.

| 적은 값 | cgroup 파일 | 뜻 |
|---|---|---|
| `requests.cpu` | `cpu.weight` | CPU 가 **모자랄 때** 나눠 갖는 비율. 남을 때는 아무 의미 없음 |
| `limits.cpu` | `cpu.max` | 100ms(100000µs) 마다 쓸 수 있는 시간. `10000 100000` = 100ms 중 10ms = 0.1 코어 |
| `limits.memory` | `memory.max` | 넘으면 커널이 프로세스를 죽인다 |
| `requests.memory` | (없음) | cgroup 에는 안 들어간다. 스케줄러와 5장의 쫓아내기 순서에만 쓰인다 |

`cpu.max` 의 `max` 는 "상한 없음"이다. limits.cpu 를 안 적은 `be` · `burst` 는 노드 CPU 가 남는 한 얼마든지 쓴다.

## 3. CPU 를 넘으면: 죽지 않고 느려진다

`spin` 파드는 `while :; do :; done` 으로 CPU 를 끝없이 쓰려고 한다. 상한은 100m 이다. 20초쯤 뒤 cgroup 통계를 봤다.

```text
$ kubectl exec spin -- cat /sys/fs/cgroup/cpu.stat
usage_usec 2210194
nr_periods 221
nr_throttled 221
throttled_usec 9241604

$ kubectl top pod spin
NAME   CPU(cores)   MEMORY(bytes)
spin   100m         0Mi
```

- 22초 동안 CPU 를 2.2초만 썼다. 딱 0.1 코어다
- 100ms 구간 221번 중 **221번 모두** 상한에 걸려 멈췄다(`nr_throttled`)
- 멈춰서 기다린 시간이 합쳐서 9.2초다

컨테이너는 죽지 않는다. 그냥 **느려진다**. 이게 CPU limits 의 함정이다.

- 상한은 100ms 단위로 계산한다. 스레드 여러 개가 동시에 돌면 10ms 몫을 몇 ms 만에 다 쓰고, 그 100ms 의 남은 시간 내내 멈춘다
- 그래서 평균 CPU 사용량이 limit 보다 한참 낮아도 **응답이 가끔 수십 ms 씩 튄다**. 대시보드의 평균 그래프에는 안 보인다
- 의심되면 `cpu.stat` 의 `nr_throttled` 가 늘고 있는지 본다

그래서 응답 시간이 중요한 서비스는 **CPU limits 를 아예 안 적고 requests 만 적는** 경우가 많다. requests 덕분에 바쁠 때도 자기 몫(`cpu.weight`)은 보장받고, 남는 CPU 는 마음껏 쓴다. 반대로 다른 팀과 노드를 같이 쓰는데 한 파드가 CPU 를 다 먹으면 곤란하다면 limits 를 건다. 어느 쪽이 맞는지는 상황마다 다르다.

## 4. 메모리를 넘으면: 컨테이너째 죽는다

메모리는 CPU 처럼 "잠깐 멈췄다 다시 주기"가 안 된다. 이미 준 메모리를 뺏을 방법이 없으니 커널은 프로세스를 **죽인다**. 3편에서 본 `OOMKilled` · 종료 코드 137 이 이것이다.

이번에는 조금 다르게 해 봤다. 메인 프로세스는 가만히 있고, **자식 프로세스 하나만** 메모리를 200MB 쓰게 했다(limit 64Mi).

```yaml
command: [sh, -c, "echo main start; (sleep 3; head -c 200m /dev/zero | tail > /dev/null) & sleep 30; echo main still alive"]
resources: {requests: {memory: 64Mi}, limits: {memory: 64Mi}}
```

```text
$ kubectl get pod child-oom
NAME        READY   STATUS      RESTARTS   AGE
child-oom   0/1     OOMKilled   0          14s

$ kubectl logs child-oom
main start
```

`main still alive` 는 끝내 안 찍혔다. 자식 하나가 넘었는데 **컨테이너 전체가 죽었다.** cgroup v2 에서 쿠버네티스(1.28 부터)는 `memory.oom.group` 을 켜서, 한 프로세스가 넘으면 같은 컨테이너의 프로세스를 다 같이 죽인다. 반쯤 죽은 채로 이상하게 도는 것보다 깔끔하게 재시작하는 게 낫다는 판단이다.

메모리 쪽에서 알아 둘 것:

- **페이지 캐시도 컨테이너 메모리로 센다.** 파일을 많이 읽고 쓰면 사용량이 올라간다. 다만 캐시는 커널이 비울 수 있어서, 보통은 OOM 전에 먼저 비워진다
- `emptyDir` 에 `medium: Memory` 를 주면 tmpfs 라서, 거기 쓴 파일이 그대로 메모리 사용량이 된다
- JVM · Node.js 처럼 힙 크기를 스스로 정하는 런타임은 컨테이너 limit 을 보고 힙을 잡는지 확인한다(옛 버전은 노드 전체 메모리를 보고 잡았다가 OOM 이 났다)

## 5. 노드 메모리가 모자랄 때: QoS 등급

limits 합이 노드보다 클 수 있다(오버커밋). 모두가 한꺼번에 메모리를 많이 쓰면 노드 자체가 모자라게 된다. 이때 **누구부터 내보낼지**를 정하는 게 QoS 등급이다. 쿠버네티스가 requests · limits 를 보고 자동으로 붙인다.

| 등급 | 조건 | 예 |
|---|---|---|
| **Guaranteed** | 모든 컨테이너가 CPU · 메모리 둘 다 requests = limits | `guar` |
| **Burstable** | 하나라도 requests 나 limits 를 적었지만 Guaranteed 는 아님 | `burst`, `spin` |
| **BestEffort** | 아무것도 안 적음 | `be` |

`spin` 은 CPU · 메모리 limits 를 다 적었는데도 Burstable 이다. requests 와 limits 가 **같아야** Guaranteed 다.

등급은 `kubectl get pod -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass` 로 보고, 실제로는 커널의 OOM 점수 보정값(`oom_score_adj`)이 된다.

```text
be     BestEffort   oom_score_adj=1000
burst  Burstable    oom_score_adj=999
spin   Burstable    oom_score_adj=999
guar   Guaranteed   oom_score_adj=-997
```

숫자가 클수록 커널 OOM 킬러가 먼저 고른다. BestEffort 는 최대값 1000 이라 1순위, Guaranteed 는 -997 이라 거의 마지막이다. Burstable 은 노드 메모리 대비 requests 가 클수록 숫자가 작아지는데, 큰 노드에서 requests 가 작으면 999 로 BestEffort 와 거의 같다.

노드 메모리가 모자라면 두 단계로 일이 생긴다.

1. **kubelet 의 쫓아내기(eviction)**: 노드의 남은 메모리가 기준(기본 `memory.available < 100Mi`)보다 적어지면, kubelet 이 파드를 골라 **지운다**. requests 보다 많이 쓰는 파드부터, 같으면 우선순위(PriorityClass)가 낮고 많이 넘은 순서로 고른다. 파드는 `Evicted` 상태로 남는다
2. **커널 OOM 킬러**: kubelet 이 손쓰기 전에 메모리가 바닥나면 커널이 직접 프로세스를 죽인다. 이때 위의 `oom_score_adj` 가 쓰인다

결국 **requests 만큼만 쓰는 파드는 안전하고, requests 를 넘겨 쓰는 파드부터 위험하다.** 중요한 파드라면 메모리 requests 를 실제 사용량만큼 적고, limits 도 같은 값으로 맞춰 Guaranteed 로 두는 게 무난하다.

> 다른 실험이 도는 공용 서버라서 노드 전체 메모리를 일부러 바닥내는 실험은 하지 않았다. 5장은 설명만 한다.
{: .prompt-info }

### K3s 는 시스템 몫을 따로 안 떼어 둔다

`kubectl get node -o jsonpath='{.items[*].status.capacity}'` 와 `allocatable` 를 비교해 보면, 우리 K3s 노드는 **두 값이 똑같았다.** 기본 설정에서는 OS · kubelet · containerd 몫을 따로 떼어 두지 않는다는 뜻이다. 파드 requests 로 노드를 꽉 채우면 시스템 프로세스와 파드가 메모리를 두고 다툰다.

작은 장비(엣지 보드 같은)에서는 이게 꽤 중요하다. kubelet 설정으로 몫을 떼어 둘 수 있다.

```yaml
# /etc/rancher/k3s/config.yaml
kubelet-arg:
  - "system-reserved=cpu=500m,memory=1Gi"
  - "kube-reserved=cpu=500m,memory=512Mi"
```

## 6. 네임스페이스 단위로 막기: LimitRange · ResourceQuota

사람이 매번 숫자를 잘 적어 줄 거라고 믿기 어렵다. 네임스페이스 단위로 두 가지를 걸 수 있다.

- **ResourceQuota**: 네임스페이스 **전체 합**의 상한
- **LimitRange**: 컨테이너 **하나**의 기본값 · 최소 · 최대

### ResourceQuota 를 걸면 requests 없는 파드는 못 만든다

```yaml
apiVersion: v1
kind: ResourceQuota
metadata: {name: q}
spec:
  hard: {requests.cpu: 200m, requests.memory: 256Mi, limits.memory: 512Mi, pods: "3"}
```

이 상태에서 `resources` 를 안 적은 파드를 만들면 API 서버가 바로 거절한다.

```text
Error from server (Forbidden): pods "noreq" is forbidden: failed quota: q:
  must specify limits.memory for: c; requests.cpu for: c; requests.memory for: c
```

쿼터가 `requests.cpu` 를 세고 있으니, 안 적힌 파드는 셀 수가 없어서 막는 것이다.

### LimitRange 가 빈칸을 채워 준다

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

같은 파드를 다시 만들면 이번엔 들어간다. 2편의 **어드미션** 단계에서 LimitRange 가 값을 채워 넣었기 때문이다.

```text
$ kubectl get pod noreq -o jsonpath='{.spec.containers[0].resources}'
{"limits":{"memory":"64Mi"},"requests":{"cpu":"50m","memory":"32Mi"}}

annotations: kubernetes.io/limit-ranger: LimitRanger plugin set: cpu, memory request for container c; memory limit for container c
```

`max` 를 넘는 값은 거절된다.

```text
pods "big" is forbidden: maximum memory usage per Container is 256Mi, but limit is 1Gi
```

파드 수 상한(`pods: "3"`)에 닿으면:

```text
pods "more3" is forbidden: exceeded quota: q, requested: pods=1, used: pods=3, limited: pods=3
```

### 겪은 것: 지우는 중인 파드도 쿼터를 먹는다

처음 해 볼 때는 앞 실험의 파드 네 개를 지운 직후에 쿼터를 걸었는데, 파드를 하나도 못 만들었다.

```text
exceeded quota: q, requested: pods=1,requests.cpu=50m, used: pods=4,requests.cpu=200m, limited: pods=3,requests.cpu=200m
```

`used: pods=4` 는 아직 `Terminating` 이던 옛 파드들이었다. `sleep` 이 SIGTERM 을 무시해서 30초씩 걸리고 있었다(3편 6장). **완전히 사라질 때까지는 쿼터에 잡힌다.** 롤링 업데이트 중에 쿼터가 빡빡하면 새 파드가 안 만들어지는 이유가 이것이다. 쿼터는 `maxSurge` 만큼 여유를 두고 잡는다.

## 7. 숫자는 어떻게 정하나

정답은 없지만, 처음 시작할 때는 이렇게 하면 크게 틀리지 않는다.

1. 일단 넉넉하게 띄우고 `kubectl top pod`(metrics-server, K3s 기본 포함)로 실제 사용량을 며칠 본다
2. **requests = 평소 사용량**(조금 위). 너무 크면 노드가 놀고, 너무 작으면 쫓겨나는 1순위가 된다
3. **메모리 limits = requests 와 같게 또는 조금 위.** 차이가 크면 오버커밋이 커진다
4. **CPU limits 는 필요할 때만.** 걸었다면 `nr_throttled` 를 지켜본다
5. 공용 클러스터라면 네임스페이스에 LimitRange 로 기본값을, ResourceQuota 로 전체 상한을 건다

## 8. 정리

- requests 는 **스케줄러가 자리 계산**에, limits 는 **커널이 상한**에 쓴다
- `requests.cpu` → `cpu.weight`, `limits.cpu` → `cpu.max`, `limits.memory` → `memory.max`. `requests.memory` 는 cgroup 에 안 들어간다
- CPU 를 넘으면 **느려지고**(스로틀링, `nr_throttled`), 메모리를 넘으면 **컨테이너째 죽는다**(OOMKilled, 137)
- QoS 등급(Guaranteed · Burstable · BestEffort)은 노드 메모리가 모자랄 때 **누가 먼저 나가는지**를 정한다
- K3s 는 기본으로 시스템 몫을 안 떼어 둔다. 작은 노드라면 `system-reserved` 를 건다
- LimitRange 는 빈칸 채우기 · 최대값, ResourceQuota 는 네임스페이스 합. **지우는 중인 파드도 쿼터에 잡힌다**

지금까지는 늘 관리자 권한으로 kubectl 을 쳤다. 다음 9편에서는 그 "권한"이 어디서 오는지, 파드 안의 프로그램은 어떤 권한으로 API 서버를 부르는지(kubeconfig · ServiceAccount · RBAC) 본다.

{% include series.html %}
