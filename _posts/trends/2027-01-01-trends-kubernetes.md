---
title: "쿠버네티스 최신 동향 — 2027.01.01"
date: 2027-01-01 08:30:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2027-01-01-trends-kubernetes/
tags: [최신 동향, kubernetes, karmada, multi-cluster, preemption, priorityclass, scheduler-estimator, kind]
---

12.31 에 Karmada **v1.20.0** 이 나왔다(같은 날 나온 v1.19.3 · v1.18.6 · v1.17.9 는 고침판이라 뺐다). 가장 볼 만한 것은 **클러스터 단위 선점**이다. 우선순위가 높은 워크로드가 낮은 워크로드를 멤버 클러스터에서 밀어내고 그 자리에 들어간다. kind 클러스터 두 개에 v1.20 을 깔아 직접 일으켜 봤다.

> 한 줄 요약: 지금까지 Karmada 의 우선순위는 **줄 서는 순서만** 바꿨다. 클러스터가 이미 낮은 워크로드로 차 있으면 높은 워크로드도 계속 기다렸다. v1.20 은 Alpha 게이트 `PriorityBasedPreemptiveScheduling` 으로 이 빈틈을 메웠다. 자리가 모자라면 스케줄러가 멤버의 **scheduler-estimator** 에게 "누구를 빼면 들어가나"를 묻고, 낮은 워크로드를 그 클러스터에서 통째로 뺀다(30초 유예). 직접 재 보니 낮은 쪽은 40초 만에 빠졌다. 그런데 높은 쪽이 뜨기까지는 **5분 38초**가 걸렸다. 막힌 바인딩을 다시 시도하는 **5분 타이머** 때문이다.
{: .prompt-info }

## 1. Karmada v1.20: 높은 워크로드가 클러스터 자리를 뺏는다 — 바인딩 선점(Alpha)

**왜 볼 만한가**: [심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %}#2-선점-직접-일으키기)에서는 kube-scheduler 가 **노드 안에서 파드를** 밀어내는 선점을 봤다. Karmada 는 [두 단계 스케줄링]({% post_url 2026-11-27-k8s-basics-multicluster-edge %}#3-karmada--클러스터-여러-개를-하나처럼) 중 앞 단계(어느 **클러스터**)를 맡는다. 같은 생각을 한 층 위에서 어떻게 풀었는지 비교해 보기 좋다. GPU 처럼 귀한 자원을 클러스터 여러 개로 나눠 쓰는 곳이면, 급한 학습 작업이 배치 작업 뒤에서 무한정 기다리는 문제를 바로 겪는다. 이 기능이 그 문제를 겨냥한다.

### 지금까지: 우선순위는 줄 순서만 정했다

- Karmada 는 v1.13 에 `PriorityBasedScheduling` 을 넣었다. PropagationPolicy 에 쿠버네티스 [PriorityClass](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) 이름을 적으면 그 숫자가 **ResourceBinding**(이 리소스를 어느 클러스터로 보낼지 적는 Karmada 객체)의 우선순위가 된다. v1.19 에서 Beta 가 되어 기본으로 켜져 있다.
- 하지만 이 숫자는 **스케줄링 큐에서 먼저 꺼내는 순서**만 바꿨다. 낮은 워크로드가 이미 자리를 차지하고 있으면, 뒤에 온 높은 워크로드는 자리가 날 때까지 계속 기다린다.

### v1.20 이 더한 것

1. 높은 바인딩이 **자리 부족**으로 실패한다. 라벨 · taint 같은 다른 이유로 실패하면 선점하지 않는다.
2. 스케줄러가 그 클러스터에 있는 **더 낮은 바인딩**(같은 네임스페이스, 우선순위가 엄격히 낮은 것)을 후보로 모은다.
3. 후보를 멤버 클러스터의 **karmada-scheduler-estimator** 로 보낸다. estimator 는 그 클러스터의 노드 상태를 그대로 들고 "후보를 다 뺀다 → 우선순위 높은 것부터 하나씩 되살린다"를 흉내 낸다. 그렇게 희생을 최소로 고른다. kube-scheduler 의 노드 단위 선점과 같은 방식이다. **estimator 가 없거나 답을 못 하면 선점하지 않는다.**
4. 희생 바인딩에서 그 클러스터를 지우고 `GracefulEvictionTask`(이유 `BindingPreempted`, 유예 **30초**)를 단다. 그 클러스터를 메모리 안 **선점 claim**(10분)으로 찜해 둔다. 그래서 밀려난 바인딩이 같은 자리로 바로 돌아오지 못한다.
5. 높은 바인딩은 "못 넣은 것" 큐에서 기다린다. 다음 시도 때 비워진 자리를 보고 들어간다.

선점이 일어나려면 아래 조건이 **모두** 맞아야 한다.

| 조건 | 내용 |
|---|---|
| 게이트 | `karmada-scheduler` · `karmada-controller-manager` **둘 다** `--feature-gates=PriorityBasedPreemptiveScheduling=true` |
| estimator | 대상 멤버에 scheduler-estimator 가 돌고, 스케줄러가 `--enable-scheduler-estimator=true` |
| PriorityClass | 높은 쪽 PriorityClass 가 `preemptionPolicy: PreemptLowerPriority` (생략해도 쿠버네티스 기본값이 이것) |
| 한 클러스터 | 정책에 `clusterAffinity`(복수형 `clusterAffinities` 는 안 됨) + `spreadConstraints` 의 `maxGroups: 1` |
| 부품 하나 | 파드 템플릿이 하나인 워크로드. 여러 부품짜리 워크로드는 선점을 걸 수 없음 |
| 개수 나누기 | `Divided` + `Aggregated` 처럼 남은 자리를 세는 방식. `Duplicated` · 고정 가중치는 자리 부족이 안 나서 선점도 안 함 |
| 희생 조건 | 같은 네임스페이스(`--enable-cross-namespace-preemption` 으로 넓힐 수 있음), 우선순위가 엄격히 낮고, 파드를 찾을 수 있는 워크로드 |

### kube-scheduler 선점과 비교

| | kube-scheduler ([심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %}#6-정리-파드가-사라지는-네-길)) | Karmada v1.20 |
|---|---|---|
| 무엇을 고르나 | 노드 | 멤버 클러스터 |
| 밀려나는 단위 | 파드 하나하나 | 바인딩 하나(그 클러스터의 **복제본 전부**) |
| 희생 고르기 | 스케줄러가 노드마다 계산 | 멤버의 estimator 가 노드 상태로 계산 |
| 자리 찜 | 파드에 `nominatedNodeName` | 스케줄러 메모리 안 claim(10분) |
| 우아한 종료 | 파드 `terminationGracePeriodSeconds` | GracefulEviction 30초 |
| PDB | 가능한 만큼 지킴 | 보지 않음 |
| 밀려난 쪽 | 컨트롤러가 파드를 새로 만들어 Pending | 원본 디플로이먼트는 Karmada 에 남고 클러스터 없이 대기 |

PropagationPolicy 의 PriorityClass 는 **바인딩 우선순위만** 정한다. 파드 템플릿의 `priorityClassName` 은 건드리지 않는다. 그래서 멤버 클러스터의 kube-scheduler 눈에는 두 워크로드의 파드가 같은 우선순위다. 자리를 비우는 일은 멤버의 선점이 아니라 Karmada 의 퇴출이 한다.

### 직접 해 보기 (kind 클러스터 두 개)

`docker` · [kind](https://kind.sigs.k8s.io/docs/user/quick-start/) · `kubectl` · `jq` 가 있는 리눅스 기준이다. 클러스터 둘을 쓴다. `kp-host` 에는 Karmada 제어면을 띄우고, `kp-m1` 은 멤버(`member1`)로 붙인다. 글의 숫자는 CPU 20개 · 메모리 약 125GiB 인 서버에서 잰 것이다.

**① 클러스터 두 개 + karmadactl**

```bash
mkdir -p ~/karmada-lab && cd ~/karmada-lab
curl -sL -o kctl.tgz https://github.com/karmada-io/karmada/releases/download/v1.20.0/karmadactl-linux-amd64.tgz
tar -xzf kctl.tgz && ./karmadactl version
KUBECONFIG=$HOME/.kube/kp-host.yaml kind create cluster --name kp-host
KUBECONFIG=$HOME/.kube/kp-m1.yaml kind create cluster --name kp-m1
```

`GitVersion:"v1.20.0"` 이 보이면 맞다.

**② Karmada 깔기**

```bash
./karmadactl init --kubeconfig $HOME/.kube/kp-host.yaml \
  --karmada-data $HOME/karmada-lab/karmada --karmada-pki $HOME/karmada-lab/karmada/pki \
  --karmada-scheduler-extra-args="--enable-scheduler-estimator=true"
```

`--karmada-data` 는 `--help` 에 안 나오지만 받아 준다. 안 주면 `/etc/karmada` 에 써서 root 가 필요하다. 이 단계에서는 선점 게이트를 일부러 켜지 않는다(⑥에서 비교한다). 1 ~ 2분 뒤 이렇게 나오면 맞다.

```bash
kubectl --kubeconfig $HOME/.kube/kp-host.yaml -n karmada-system get pods
```

```text
NAME                                           READY   STATUS    RESTARTS   AGE
etcd-0                                         1/1     Running   0          98s
karmada-aggregated-apiserver-6bb9bb6b8-t4m8r   1/1     Running   0          52s
karmada-apiserver-5c79d5dc69-gz4dq             1/1     Running   0          86s
karmada-controller-manager-c89f79cb7-x5fw7     1/1     Running   0          23s
karmada-scheduler-76b65c48b8-5z7n5             1/1     Running   0          32s
karmada-webhook-5b557d4d66-8tz4w               1/1     Running   0          14s
kube-controller-manager-55845df856-5z8k4       1/1     Running   0          35s
```

이제부터 쓸 kubeconfig 세 개에 짧은 이름을 붙인다. **새 터미널을 열면 이 줄을 다시 친다.**

```bash
export K=$HOME/karmada-lab/karmada/karmada-apiserver.config   # Karmada API
export H=$HOME/.kube/kp-host.yaml                              # Karmada 가 떠 있는 클러스터
export M=$HOME/.kube/kp-m1.yaml                                # 멤버 클러스터
```

**③ 멤버 붙이기 + estimator**

Karmada 컨트롤러는 `kp-host` 안의 **파드**에서 멤버 API 서버로 붙는다. kind 가 만든 kubeconfig 의 `127.0.0.1:포트` 는 파드 안에서 닿지 않는다. 그래서 멤버 노드 컨테이너의 IP 로 kubeconfig 를 하나 따로 만든다.

```bash
IP=$(docker inspect kp-m1-control-plane | jq -r '.[0].NetworkSettings.Networks.kind.IPAddress')
KUBECONFIG=$M kind get kubeconfig --name kp-m1 --internal \
  | sed "s#https://kp-m1-control-plane:6443#https://$IP:6443#" > m1-ip.yaml
./karmadactl join member1 --kubeconfig $K --cluster-kubeconfig m1-ip.yaml --cluster-context kind-kp-m1
./karmadactl addons enable karmada-scheduler-estimator -C member1 \
  --member-kubeconfig m1-ip.yaml --member-context kind-kp-m1 \
  --kubeconfig $H --karmada-kubeconfig $K
kubectl --kubeconfig $K get clusters
kubectl --kubeconfig $H -n karmada-system get pods | grep estimator
```

```text
NAME      VERSION   MODE   READY   AGE
member1   v1.37.0   Push   True    15s
karmada-scheduler-estimator-member1-7f897b9bdb-77kdz   1/1     Running   0          9s
```

**④ 자리 크기 정하기**

이 실습은 디플로이먼트 두 개를 쓴다. 둘 다 파드가 1개이고 CPU 요청이 같다. **하나는 들어가고 둘은 안 들어가는** CPU 요청을 골라야 한다. 멤버 노드가 얼마나 비었는지 본다.

```bash
kubectl --kubeconfig $M describe node kp-m1-control-plane | grep -A6 -E '^Allocatable|Allocated resources' | grep -E 'cpu|memory'
```

```text
  cpu:                20
  memory:             131333384Ki
  cpu                950m (4%)   0 (0%)
  memory             290Mi (0%)  340Mi (0%)
```

CPU 20 중 0.95 를 이미 요청했으니 19.05 가 남는다. 이 글은 **10** 을 쓴다(하나는 10 ≤ 19.05 라 들어가고, 둘은 20 > 19.05 라 안 들어간다). CPU 수가 다르면 "남은 양의 절반보다 크고 남은 양 이하"인 정수를 골라, 아래 YAML 의 `"10"` 을 모두 바꾼다. 자원 요청이 자리를 정하는 원리는 [기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %}#3-1-자원-요청-requests)에 있다.

**⑤ 네임스페이스 · PriorityClass · 정책**

**priorities.yaml**

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-low
value: 100
globalDefault: false
preemptionPolicy: Never
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-high
value: 1000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
```

`Never` 는 "내가 남을 밀어내지 않는다"는 뜻이다. 남에게 밀려나는 것까지 막아 주지는 않는다.

**pp-low.yaml**

```yaml
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: low
  namespace: preempt-lab
spec:
  resourceSelectors:
    - apiVersion: apps/v1
      kind: Deployment
      name: low
  schedulePriority:
    priorityClassSource: KubePriorityClass
    priorityClassName: lab-low
  placement:
    clusterAffinity:
      clusterNames:
        - member1
    spreadConstraints:
      - spreadByField: cluster
        minGroups: 1
        maxGroups: 1
    replicaScheduling:
      replicaSchedulingType: Divided
      replicaDivisionPreference: Aggregated
```

**pp-high.yaml**

```yaml
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: high
  namespace: preempt-lab
spec:
  resourceSelectors:
    - apiVersion: apps/v1
      kind: Deployment
      name: high
  schedulePriority:
    priorityClassSource: KubePriorityClass
    priorityClassName: lab-high
  placement:
    clusterAffinity:
      clusterNames:
        - member1
    spreadConstraints:
      - spreadByField: cluster
        minGroups: 1
        maxGroups: 1
    replicaScheduling:
      replicaSchedulingType: Divided
      replicaDivisionPreference: Aggregated
```

`clusterNames` 에 클러스터를 하나만 적었어도 `maxGroups: 1` 은 **꼭** 적어야 선점 대상이 된다.

```bash
kubectl --kubeconfig $K create namespace preempt-lab
kubectl --kubeconfig $K apply -f priorities.yaml -f pp-low.yaml -f pp-high.yaml
```

네임스페이스는 Karmada API 에만 만들면 멤버에도 저절로 생긴다.

**⑥ 낮은 워크로드: 먼저 등급 함정**

**low.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: low
  namespace: preempt-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: low
  template:
    metadata:
      labels:
        app: low
    spec:
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests:
              cpu: "10"
              memory: 128Mi
```

```bash
kubectl --kubeconfig $K apply -f low.yaml
sleep 20
kubectl --kubeconfig $K -n preempt-lab get events --field-selector=involvedObject.kind=ResourceBinding
```

```text
LAST SEEN   TYPE      REASON                  OBJECT                           MESSAGE
20s         Normal    SyncWorkSucceed         resourcebinding/low-deployment   Sync work of ResourceBinding(preempt-lab/low-deployment) successful.
20s         Warning   ScheduleBindingFailed   resourcebinding/low-deployment   failed to select clusters: no enough resource when selecting 1 clusters
```

CPU 가 19 나 남았는데 10 짜리 하나가 **안 들어갔다**. Karmada 스케줄러는 "몇 개 들어가나"를 여러 방법으로 어림하고 **가장 작은 값**을 쓴다. 그 방법 중 하나가 클러스터 객체의 **자원 등급 모델**(`spec.resourceModels`)이다.

```bash
kubectl --kubeconfig $K get cluster member1 -o jsonpath='{.status.resourceSummary.allocatableModelings}'; echo
```

```text
[{"count":0,"grade":0},{"count":0,"grade":1},{"count":0,"grade":2},{"count":0,"grade":3},{"count":1,"grade":4},{"count":0,"grade":5},{"count":0,"grade":6},{"count":0,"grade":7},{"count":0,"grade":8}]
```

기본 모델은 노드를 남은 양에 따라 등급으로 나눈다. 4등급은 CPU 8 ~ 16 · 메모리 64 ~ 128Gi 이고, 5등급은 CPU 16 ~ 32 · 메모리 128 ~ 256Gi 다. 이 노드는 CPU 만 보면 5등급이지만 남은 메모리(약 125Gi)가 4등급 범위라 **4등급으로 세어졌다.** 등급 모델은 그 등급의 **아래 끝(CPU 8)** 만 믿는다. 그래서 "10 짜리는 0개"가 나왔다. estimator 는 노드의 실제 남은 양으로 세지만, 여러 어림 중 가장 작은 값이 쓰인다([자원 모델 문서](https://karmada.io/docs/next/userguide/scheduling/cluster-resources)).

공식 튜토리얼처럼 등급 경계를 요청 크기에 맞춘다. 원래 모델을 먼저 저장해 둔다.

```bash
kubectl --kubeconfig $K get cluster member1 \
  -o 'jsonpath={"{\"spec\":{\"resourceModels\":"}{.spec.resourceModels}{"}}"}' > model-restore.json
```

**model.yaml**

```yaml
spec:
  resourceModels:
    - grade: 0
      ranges:
        - name: cpu
          min: "0"
          max: "10"
        - name: memory
          min: "0"
          max: 128Mi
    - grade: 1
      ranges:
        - name: cpu
          min: "10"
          max: "9223372036854775807"
        - name: memory
          min: 128Mi
          max: "9223372036854775807"
```

```bash
kubectl --kubeconfig $K patch cluster member1 --type=merge --patch-file=model.yaml
kubectl --kubeconfig $K wait cluster/member1 \
  --for='jsonpath={.status.resourceSummary.allocatableModelings[-1].grade}=1' --timeout=90s
kubectl --kubeconfig $M -n preempt-lab wait --for=create deployment/low --timeout=10m
kubectl --kubeconfig $M -n preempt-lab get deploy
```

```text
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
low    1/1     1            1           22s
```

모델은 곧바로 바뀌었다. 그런데 `low` 바인딩이 배치되기까지 **5분 22초**를 기다렸다(모델을 바꾼 08:21:14 → `ScheduleBindingSucceed` 08:26:36). 한 번 실패한 바인딩은 "못 넣은 것" 큐로 간다. 이 큐는 **5분마다 한꺼번에** 다시 시도된다. 클러스터 상태가 바뀌면 바로 다시 시도하게 하는 고침([PR #7369](https://github.com/karmada-io/karmada/pull/7369))은 아직 열려 있다. 아래 선점에서도 같은 타이머를 만난다.

**⑦ 게이트를 끈 채로 높은 워크로드**

**high.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: high
  namespace: preempt-lab
spec:
  replicas: 1
  selector:
    matchLabels:
      app: high
  template:
    metadata:
      labels:
        app: high
    spec:
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests:
              cpu: "10"
              memory: 128Mi
```

```bash
kubectl --kubeconfig $K apply -f high.yaml
sleep 40
kubectl --kubeconfig $K -n preempt-lab get resourcebindings \
  -o 'custom-columns=NAME:.metadata.name,PRIORITY:.spec.schedulePriority.priority,PREEMPTION:.spec.schedulePriority.preemptionPolicy,CLUSTERS:.spec.clusters'
```

```text
NAME              PRIORITY   PREEMPTION   CLUSTERS
high-deployment   1000       <none>       <none>
low-deployment    100        <none>       [map[name:member1 replicas:1]]
```

우선순위 1000 은 바인딩에 잘 들어갔다. 하지만 `PREEMPTION` 칸이 비어 있고 이벤트는 `no enough resource` 뿐이다. **게이트가 꺼져 있으면 PriorityClass 에 `PreemptLowerPriority` 를 적어도 바인딩에 옮겨 적지 않는다.** 이것이 v1.19 까지의 동작이다. 비교가 끝났으니 지운다.

```bash
kubectl --kubeconfig $K delete -f high.yaml
```

**⑧ 게이트 켜기**

두 부품의 명령줄에 게이트를 붙인다. 그 전에 함정이 하나 있다. `karmadactl init` 이 만든 디플로이먼트는 **같은 부품끼리 같은 노드에 못 오는** anti-affinity 가 필수로 걸려 있다. 노드가 1대인 kind 에서 보통 롤링 업데이트(새 파드 먼저 띄우기)를 하면 새 파드가 **Pending 에 걸린다.** 처음에 그냥 했다가 이렇게 멈췄다.

```text
Warning  FailedScheduling  62s (x2 over 6m4s)  default-scheduler  0/1 nodes are available: 1 node(s) didn't match pod anti-affinity rules.
```

그래서 먼저 "옛 파드부터 내리기"로 바꾸고 게이트를 넣는다. 전략만 바꾸는 것은 파드 템플릿이 그대로라 재시작을 일으키지 않는다.

```bash
for d in karmada-scheduler karmada-controller-manager; do
  kubectl --kubeconfig $H -n karmada-system patch deploy $d \
    -p '{"spec":{"strategy":{"rollingUpdate":{"maxSurge":0,"maxUnavailable":1}}}}'
  kubectl --kubeconfig $H -n karmada-system patch deploy $d --type=json \
    -p '[{"op":"add","path":"/spec/template/spec/containers/0/command/-","value":"--feature-gates=PriorityBasedPreemptiveScheduling=true"}]'
  kubectl --kubeconfig $H -n karmada-system rollout status deploy/$d --timeout=180s
done
```

`successfully rolled out` 이 두 번 나오면 맞다. `PriorityBasedScheduling` 은 v1.19 부터 기본으로 켜져 있어서 따로 안 적었다. 처음부터 켜려면 `init` 의 `--karmada-scheduler-extra-args` · `--karmada-controller-manager-extra-args` 로 줄 수도 있다(이 글에서는 해 보지 않았다). 이 두 옵션은 값을 **쉼표로 갈라** 인자 여러 개로 받는다. 그래서 `A=true,B=true` 처럼 게이트를 여러 개 한 인자에 적으면 깨질 수 있다.

**⑨ 다시 높은 워크로드 → 선점**

바뀌는 순간을 잡으려고 5초마다 바인딩과 멤버 디플로이먼트를 보고, 달라질 때만 한 줄 찍는 스크립트를 쓴다.

**watch.sh**

```bash
#!/bin/bash
K=$HOME/karmada-lab/karmada/karmada-apiserver.config
M=$HOME/.kube/kp-m1.yaml
prev=""
t0=$(date +%s)
for i in $(seq 1 150); do
  rb=$(KUBECONFIG=$K kubectl -n preempt-lab get rb -o "jsonpath={range .items[*]}{.metadata.name}={.spec.clusters[*].name}/{.spec.gracefulEvictionTasks[*].reason} {end}")
  dp=$(KUBECONFIG=$M kubectl -n preempt-lab get deploy -o "jsonpath={range .items[*]}{.metadata.name}:{.status.availableReplicas} {end}")
  cur="RB[$rb] MEMBER[$dp]"
  [ "$cur" != "$prev" ] && { echo "+$(( $(date +%s) - t0 ))s $(date +%T) $cur"; prev="$cur"; }
  echo "$dp" | grep -q "high:1" && echo "$dp" | grep -vq "low:" && break
  sleep 5
done
```

```bash
chmod +x watch.sh
kubectl --kubeconfig $K apply -f high.yaml; ./watch.sh
```

```text
+0s 08:34:14 RB[low-deployment=member1/ ] MEMBER[low:1 ]
+10s 08:34:24 RB[high-deployment=/ low-deployment=/BindingPreempted ] MEMBER[low:1 ]
+41s 08:34:55 RB[high-deployment=/ low-deployment=/ ] MEMBER[]
+337s 08:39:51 RB[high-deployment=member1/ low-deployment=/ ] MEMBER[high: ]
+342s 08:39:56 RB[high-deployment=member1/ low-deployment=/ ] MEMBER[high:1 ]
```

`RB[이름=클러스터/퇴출 이유]` 로 읽는다. 이벤트도 본다(⑥ · ⑦ 때 이벤트도 같이 나온다. 아래는 이번 단계 것만 추리고 칸을 줄였다).

```bash
kubectl --kubeconfig $K -n preempt-lab get events --field-selector=involvedObject.kind=ResourceBinding \
  --sort-by=.metadata.creationTimestamp -o custom-columns=REASON:.reason,OBJECT:.involvedObject.name,MESSAGE:.message
```

```text
REASON                            OBJECT            MESSAGE
PreemptionInitiated               high-deployment   Initiated preemption of 1 binding(s) on cluster member1
Preempted                         low-deployment    Preempted by ResourceBinding preempt-lab/high-deployment (priority=1000) from cluster member1
ScheduleBindingFailed             low-deployment    0/1 clusters are available: 1 cluster(s) is in the process of eviction.
EvictWorkloadFromClusterSucceed   low-deployment    Evict from cluster member1 succeed.
ScheduleBindingFailed             low-deployment    failed to select clusters: no enough resource when selecting 1 clusters
ScheduleBindingSucceed            high-deployment   Binding has been scheduled successfully. Result: {member1:1}
```

시간 순으로 정리하면 이렇다(`apply` 한 때가 0).

| 언제 | 일어난 일 |
|---|---|
| +10초 | `PreemptionInitiated` · `Preempted`. `low` 바인딩에서 member1 이 지워지고 `BindingPreempted` 퇴출 작업이 붙음. 멤버의 `low` 파드는 아직 돎 |
| +40초 | 30초 유예가 끝나 `EvictWorkloadFromClusterSucceed`. 멤버에서 `low` 디플로이먼트가 사라짐 |
| +40초 ~ | `low` 가 다시 자리를 찾지만 `no enough resource`. 자리는 비었어도 높은 쪽 claim 만큼 빼고 세기 때문 |
| **+5분 38초** | `high` 가 member1 에 배치됨(`ScheduleBindingSucceed`). 자리가 빈 뒤 약 5분 = ⑥의 그 타이머 |
| +5분 43초 | 멤버에서 `high` 가 Available |

- 밀어내는 데는 40초면 충분했다. 시간 대부분은 **높은 쪽이 다시 시도되기를 기다린 5분**이다. 문서도 "몇 분 걸릴 수 있다"고 적어 두었다. 급한 작업에 쓸 생각이면 이 지연을 셈에 넣어야 한다.
- 이벤트는 바인딩뿐 아니라 **원본 디플로이먼트에도** 찍힌다. `kubectl --kubeconfig $K -n preempt-lab describe deploy low` 로도 `Preempted` 가 보인다.
- 바인딩 쪽 결과는 이렇다. 높은 쪽 `PREEMPTION` 칸에 `PreemptLowerPriority` 가 생겼다. 높은 쪽에는 v1.20 에 새로 생긴 `spec.podSelector` 도 채워졌다. 선점 때 "이 바인딩의 파드가 어느 것인가"를 estimator 에게 알려 주는 칸이다.

```bash
kubectl --kubeconfig $K -n preempt-lab get resourcebindings \
  -o 'custom-columns=NAME:.metadata.name,PRIORITY:.spec.schedulePriority.priority,PREEMPTION:.spec.schedulePriority.preemptionPolicy,CLUSTERS:.spec.clusters'
kubectl --kubeconfig $K -n preempt-lab get rb high-deployment -o jsonpath='{.spec.podSelector}'; echo
kubectl --kubeconfig $K -n preempt-lab get deploy
```

```text
NAME              PRIORITY   PREEMPTION             CLUSTERS
high-deployment   1000       PreemptLowerPriority   [map[name:member1 replicas:1]]
low-deployment    100        <none>                 <none>
{"matchLabels":{"app":"high"}}
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
high   1/1     1            1           5m49s
low    0/1     0            0           19m
```

`low` 는 지워지지 않았다. Karmada 에 원본이 남아 있고, 갈 클러스터가 없을 뿐이다. 자리가 나면(높은 쪽을 지우거나 노드를 늘리면) 다시 배치된다. 멤버 쪽에서 낮은 우선순위의 파드를 따로 다시 만들지 않는다는 점이 kube-scheduler 선점과 다르다.

**치우기**

클러스터째 지우는 것이 가장 깔끔하다. 클러스터를 남겨 둔다면 ⑥에서 저장한 모델부터 되돌린다.

```bash
kubectl --kubeconfig $K patch cluster member1 --type=merge --patch-file=model-restore.json   # 남겨 둘 때만
KUBECONFIG=$H kind delete cluster --name kp-host
KUBECONFIG=$M kind delete cluster --name kp-m1
rm -f $H $M
rm -rf ~/karmada-lab
```

출처: [Karmada v1.20.0 릴리스(12.31)](https://github.com/karmada-io/karmada/releases/tag/v1.20.0) · [CHANGELOG-1.20](https://github.com/karmada-io/karmada/blob/master/docs/CHANGELOG/CHANGELOG-1.20.md) · [선점 스케줄링 문서](https://karmada.io/docs/next/userguide/scheduling/preemptive-scheduling) · [선점 튜토리얼](https://karmada.io/docs/next/tutorials/preemptive-scheduling) · [설계 문서(binding preemption)](https://github.com/karmada-io/karmada/blob/master/docs/proposals/scheduling/binding-preemption/binding-preemption.md) · [scheduler-estimator 문서](https://karmada.io/docs/next/userguide/scheduling/scheduler-estimator) · [우선순위 스케줄링 문서](https://karmada.io/docs/next/userguide/scheduling/priority-scheduling)

## 2. karmada-search 도 LIST 응답을 흘려 보낸다

**왜 볼 만한가**: [어제 동향]({% post_url trends/2026-12-31-trends-kubernetes %}#1-api-서버의-쓰기-한계는-go-gc-가-정한다--v138-의-할당-줄이기)에서 본 "API 서버가 요청마다 메모리를 얼마나 잡나" 이야기의 LIST 쪽 짝이다. 쿠버네티스가 v1.33 에 넣은 방법을 Karmada 부품이 가져다 썼다.

- 보통 API 서버는 LIST 응답을 **통째로 한 덩어리 메모리에 싼 뒤** 한 번에 쓴다. 응답이 수백 MB 면 다 보낼 때까지 그 메모리를 못 놓는다. 큰 LIST 가 몇 개 겹치면 OOM 으로 갈 수 있다.
- 쿠버네티스 v1.33 은 LIST 의 `items` 를 **하나씩 싸서 흘려 보내는** 인코더를 넣었다. 다 보낸 조각부터 메모리를 놓는다. 공식 벤치마크(1GB 짜리 LIST 10개 동시)에서 메모리가 70 ~ 80GB 에서 3GB 로 줄었다. 응답 내용은 바이트 단위로 같아서 클라이언트는 바꿀 것이 없다.
- `karmada-search`(여러 멤버 클러스터의 객체를 캐시해 한 번에 검색하게 해 주는 부품)의 **캐시 프록시**는 지금까지 이것을 안 쓰고 LIST 를 통째로 쌌다. v1.20 은 그 JSON 인코더에 스트리밍을 켰다. 파드 40만 개에 LIST 5개를 동시에 보낸 측정에서 최고 메모리가 **107 GiB → 82.6 GiB** 로 줄었다.
- 아직 **프록시 경로만**이다. 검색(search) 경로는 따로 고쳐야 한다고 PR 에 적혀 있다.

출처: [PR #8021](https://github.com/karmada-io/karmada/pull/8021) · [CHANGELOG-1.20 Performance](https://github.com/karmada-io/karmada/blob/master/docs/CHANGELOG/CHANGELOG-1.20.md) · [Kubernetes v1.33: Streaming List responses(공식 블로그)](https://kubernetes.io/blog/2025/05/09/kubernetes-v1-33-streaming-list-responses/)

## 3. v1.20 으로 올릴 때 볼 것

CHANGELOG 의 "Other Notable Changes" 중 올리기 전에 확인할 것만 골랐다.

- **`NoExecute` 클러스터 taint 정책이 막힌다**: `ClusterTaintPolicy` 를 검사하는 웹훅이 등록되지 않던 버그를 고쳤다. 이제 `karmada-webhook` 이 `NoExecute` taint 를 거는 `ClusterTaintPolicy` 의 생성 · 수정을 거절한다. 단, `--allow-no-execute-taint-policy=true` 를 주면 받아 준다. 이런 정책을 쓰고 있다면 **올리기 전에** 이 옵션을 넣어야 한다. 넣는 곳은 설치 방법마다 다르다. Helm 은 `webhook.extraCommandArgs`, karmadactl 은 `--karmada-webhook-extra-args`, 오퍼레이터는 `spec.components.karmadaWebhook.extraArgs` 다.
- **이미지 저장소**: 화웨이 클라우드 SWR 로는 1.20 부터 이미지를 올리지 않는다. `docker.io/karmada` 를 쓴다.
- **지표 라벨 삭제**: `create_resource_to_cluster` 지표의 `recreate` 라벨이 없어졌다(v1.19 에 예고, 늘 `false` 였음). 이 라벨로 거르는 PromQL · 알림이 있으면 고친다.
- **여러 부품짜리 워크로드**: FlinkDeployment · 분산 학습 작업처럼 템플릿이 여러 개인 워크로드에서 부품의 복제본 수가 바뀌면, 스케줄러가 배치를 다시 계산한다. 늘릴 때는 이미 놓인 클러스터에 **늘어난 몫만** 들어가는지 본다([#7895](https://github.com/karmada-io/karmada/issues/7895)).

출처: [CHANGELOG-1.20](https://github.com/karmada-io/karmada/blob/master/docs/CHANGELOG/CHANGELOG-1.20.md)
