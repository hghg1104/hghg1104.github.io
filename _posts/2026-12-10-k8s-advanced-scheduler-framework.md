---
title: "쿠버네티스 심화 5 — 스케줄러 프레임워크: 필터 · 스코어 플러그인 · 프로파일 · 두 번째 스케줄러"
date: 2026-12-10 13:05:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, scheduler, kube-scheduler, scheduling-framework, plugin, profile, bin-packing, kind]
toc: true
series: 쿠버네티스 심화
series_order: 5
image:
  path: /assets/img/posts/k8s-advanced-scheduler-framework.svg
  alt: 스케줄링 큐에서 나온 파드가 거르기(PreFilter · Filter) → 점수(PreScore · Score) → 자리 잡기(Reserve · Permit)를 거치고, 따로 도는 바인딩 사이클에서 nodeName 이 적힌다. 노드가 0개 남으면 PostFilter(선점)로 간다. 아래는 같은 파드 4개를 기본 스케줄러는 두 노드에 나눠 놓고, MostAllocated 설정의 packer 스케줄러는 한 노드에 몰아 놓는 비교
---

[기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %})에서 스케줄러가 하는 일을 **거르기 → 점수 → 묶기** 세 단계로 봤다. 이번 편은 그 세 단계가 실제로 어떻게 짜여 있는지 들어간다.

- kube-scheduler 안은 **확장 지점(extension point)** 들이 줄지어 있고, 지점마다 **플러그인**이 꽂혀 있다
- 어떤 플러그인을 켜고, 점수에 얼마나 무게를 둘지는 **설정 파일(프로필)** 로 바꾼다
- 설정을 바꾼 스케줄러를 **하나 더** 띄우고, 파드마다 어느 스케줄러에게 맡길지 고를 수 있다

직접 두 번째 스케줄러를 띄워서, 같은 파드 4개가 기본 스케줄러와 다른 곳에 놓이는 것을 본다.

![스케줄러 프레임워크의 확장 지점과, 같은 파드 4개를 두 스케줄러가 다르게 놓는 모습](/assets/img/posts/k8s-advanced-scheduler-framework.svg){: w="960" h="500" }
_지점마다 플러그인이 꽂혀 있고, 설정으로 바꿀 수 있다(아래 그림은 개념만 줄여 그렸다. 실제 결과는 4장)_

## 0. 따라 하기 전에

> [심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}) 0장에서 만든 **kind 클러스터 `lab-k8s`**(컨트롤 플레인 1 + 워커 2, 쿠버네티스 v1.37)와 **`lab` 네임스페이스**를 그대로 쓴다. 4편 6장에서 worker2 의 kubelet 설정을 원래대로 돌려 놓았어야 한다. 클러스터를 지웠다면 4편 0장대로 다시 만든다.
{: .prompt-info }

```bash
kubectl config current-context        # kind-lab-k8s 여야 한다
kubectl config set-context --current --namespace=lab
kubectl get nodes
```

```text
kind-lab-k8s
Context "kind-lab-k8s" modified.
NAME                    STATUS   ROLES           AGE   VERSION
lab-k8s-control-plane   Ready    control-plane   25m   v1.37.0
lab-k8s-worker          Ready    <none>          25m   v1.37.0
lab-k8s-worker2         Ready    <none>          25m   v1.37.0
```

> 두 번째 스케줄러는 클러스터 전체를 보는 권한(ClusterRoleBinding)을 받는다. 연습용 클러스터에서 하고, 끝(6장)에서 꼭 지운다. 다른 사람이 같이 쓰는 클러스터라면 따라 하지 않는다.
{: .prompt-warning }

## 1. 스케줄러 안: 확장 지점과 플러그인

kube-scheduler 는 파드를 **하나씩** 꺼내서 정해진 지점들을 차례로 지나가게 한다. 이 틀을 [스케줄링 프레임워크](https://kubernetes.io/docs/concepts/scheduling-eviction/scheduling-framework/)라고 한다. 지점은 크게 셋으로 묶인다.

| 묶음 | 지점 | 하는 일 |
|---|---|---|
| 큐 | `PreEnqueue` · `QueueSort` | 큐에 넣어도 되나(예: [스케줄링 게이트](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-scheduling-readiness/)) · 누구부터 꺼내나(우선순위 순) |
| 스케줄링 사이클 | `PreFilter` · `Filter` | **거르기**. 노드마다 "놓을 수 있나"를 묻는다 |
| | `PostFilter` | 남은 노드가 **0개**일 때만 불린다. 기본은 **선점**(6편) |
| | `PreScore` · `Score` · `NormalizeScore` | **점수**. 남은 노드마다 0~100 점을 매기고 가중치를 곱해 더한다 |
| | `Reserve` · `Permit` | 고른 노드에 자리를 미리 잡는다 · 묶기 전에 기다리게 하거나 거절할 수 있다 |
| 바인딩 사이클 | `PreBind` · `Bind` · `PostBind` | **묶기**. 볼륨 준비 등을 하고 파드에 `nodeName` 을 적는다 |

**스케줄링 사이클은 한 번에 파드 하나**씩 돈다. 앞 파드의 결정이 다음 파드의 계산에 바로 들어가야 하기 때문이다. **바인딩 사이클은 따로** 돈다. 볼륨을 붙이느라 오래 걸려도 다음 파드의 스케줄링을 막지 않게 하려는 것이다. 그래서 `Reserve` 로 "이 노드의 이만큼은 이 파드 몫"이라고 먼저 적어 두고 넘어간다.

[기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %})의 조건들은 모두 이 지점들에 꽂힌 **플러그인**이다.

| 기초 7편의 조건 | 플러그인 | 꽂힌 지점 |
|---|---|---|
| 남은 CPU · 메모리 | `NodeResourcesFit` | Filter, Score |
| nodeSelector · nodeAffinity | `NodeAffinity` | Filter, Score |
| taint · toleration | `TaintToleration` | Filter, Score |
| 파드끼리 붙이기 · 떨어뜨리기 | `InterPodAffinity` | Filter, Score |
| 고르게 퍼뜨리기 | `PodTopologySpread` | Filter, Score |
| 이미지가 이미 있는 노드 | `ImageLocality` | Score |

하나의 플러그인이 여러 지점에 꽂힐 수 있다. `NodeResourcesFit` 은 Filter 에서 "자리가 있나"를 보고, Score 에서 "얼마나 찼나"로 점수를 준다.

## 2. 두 번째 스케줄러 띄우기

kube-scheduler 는 **설정 파일 하나**(`KubeSchedulerConfiguration`)로 동작을 바꾼다. 설정 안의 **프로필(profile)** 마다 이름(`schedulerName`)과 플러그인 구성이 있다. 파드는 `spec.schedulerName` 으로 어느 프로필에게 맡길지 고른다. 안 적으면 `default-scheduler` 다.

방법은 둘이다.

| 방법 | 언제 |
|---|---|
| 기존 스케줄러 설정에 **프로필을 추가** | 내가 컨트롤 플레인 설정을 고칠 수 있을 때. 프로필끼리 같은 캐시를 써서 충돌이 없다 |
| 스케줄러를 **하나 더** 띄우기 | 컨트롤 플레인을 못 건드릴 때(매니지드 클러스터, K3s 같은 내장형), 아예 다른 스케줄러를 쓸 때 |

여기서는 두 번째 방법을 쓴다. 컨트롤 플레인을 안 건드리고 파드로 띄우니 지우기도 쉽다. 쿠버네티스 문서의 [여러 스케줄러 설정하기](https://kubernetes.io/docs/tasks/extend-kubernetes/configure-multiple-schedulers/)와 같은 방식이다.

바꿀 것은 **점수 방식 하나**다. `NodeResourcesFit` 의 점수 기본값은 `LeastAllocated` — **덜 찬 노드에 높은 점수**를 줘서 파드를 고르게 퍼뜨린다. 이걸 `MostAllocated` — **더 찬 노드에 높은 점수**로 바꾸면 파드를 한 노드에 몰아 담는다([bin packing](https://kubernetes.io/docs/concepts/scheduling-eviction/resource-bin-packing/)). 빈 노드를 만들어서 끄거나(클라우드 비용), 큰 파드가 들어갈 자리를 남겨 두고 싶을 때 쓴다.

**packer-scheduler.yaml** — 계정 · 권한 · 설정 · 스케줄러 본체를 한 파일에 담았다.

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: packer-scheduler
  namespace: lab
---
# 기본 스케줄러와 같은 권한(파드 · 노드 보기, 바인딩 쓰기)
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: packer-scheduler-as-kube-scheduler
subjects:
- kind: ServiceAccount
  name: packer-scheduler
  namespace: lab
roleRef:
  kind: ClusterRole
  name: system:kube-scheduler
  apiGroup: rbac.authorization.k8s.io
---
# 볼륨(PVC) 붙은 파드를 다룰 권한
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: packer-scheduler-as-volume-scheduler
subjects:
- kind: ServiceAccount
  name: packer-scheduler
  namespace: lab
roleRef:
  kind: ClusterRole
  name: system:volume-scheduler
  apiGroup: rbac.authorization.k8s.io
---
# 요청한 쪽이 누군지 확인하는 데 필요한 설정 읽기
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: packer-scheduler-auth-reader
  namespace: kube-system
subjects:
- kind: ServiceAccount
  name: packer-scheduler
  namespace: lab
roleRef:
  kind: Role
  name: extension-apiserver-authentication-reader
  apiGroup: rbac.authorization.k8s.io
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: packer-scheduler-config
  namespace: lab
data:
  config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    leaderElection:
      leaderElect: false
    profiles:
    - schedulerName: packer
      pluginConfig:
      - name: NodeResourcesFit
        args:
          scoringStrategy:
            type: MostAllocated
            resources:
            - {name: cpu, weight: 1}
            - {name: memory, weight: 1}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: packer-scheduler
  namespace: lab
spec:
  replicas: 1
  selector:
    matchLabels: {app: packer-scheduler}
  template:
    metadata:
      labels: {app: packer-scheduler}
    spec:
      serviceAccountName: packer-scheduler
      containers:
      - name: kube-scheduler
        image: registry.k8s.io/kube-scheduler:v1.37.0
        command:
        - kube-scheduler
        - --config=/etc/packer/config.yaml
        - --v=2
        resources:
          requests: {cpu: 100m, memory: 64Mi}
        volumeMounts:
        - {name: config, mountPath: /etc/packer}
      volumes:
      - name: config
        configMap: {name: packer-scheduler-config}
```

설정에서 볼 곳:

- `schedulerName: packer` — 파드가 `schedulerName: packer` 라고 적으면 이 스케줄러가 맡는다
- `pluginConfig` — 플러그인 **인자**를 바꾼다. 여기서는 `NodeResourcesFit` 의 점수 방식만 바꿨다. 나머지 플러그인 구성은 기본값 그대로다
- `leaderElection: false` — 하나만 띄우니 리더 선출이 필요 없다. 기본 스케줄러처럼 여러 개 띄워 고가용성으로 쓸 거면 켜고, 기본 스케줄러와 겹치지 않는 lease 이름을 준다
- 이미지 버전은 **클러스터 버전과 맞춘다**(`kubectl version` 의 Server Version)

```bash
kubectl apply -f packer-scheduler.yaml
kubectl rollout status deploy/packer-scheduler --timeout=120s
kubectl get pod -l app=packer-scheduler -o wide
```

```text
serviceaccount/packer-scheduler created
clusterrolebinding.rbac.authorization.k8s.io/packer-scheduler-as-kube-scheduler created
clusterrolebinding.rbac.authorization.k8s.io/packer-scheduler-as-volume-scheduler created
rolebinding.rbac.authorization.k8s.io/packer-scheduler-auth-reader created
configmap/packer-scheduler-config created
deployment.apps/packer-scheduler created
Waiting for deployment "packer-scheduler" rollout to finish: 0 of 1 updated replicas are available...
deployment "packer-scheduler" successfully rolled out
NAME                                READY   STATUS    RESTARTS   AGE   IP           NODE              NOMINATED NODE   READINESS GATES
packer-scheduler-6b75fbb847-n8zzf   1/1     Running   0          1s    10.244.1.5   lab-k8s-worker2   <none>           <none>
```

재미있는 점: **이 스케줄러 파드 자신은 기본 스케줄러가 놓았다.** `schedulerName` 을 안 적었기 때문이다.

## 3. 플러그인 목록을 눈으로 보기

스케줄러는 시작할 때 "이 플러그인들로 일한다"를 로그에 한 줄로 남긴다(`--v=2` 이상). JSON 이라 `jq` 로 지점별로 펼친다. 괄호 안 숫자는 Score 가중치다.

```bash
kubectl logs deploy/packer-scheduler | grep -o 'Plugins=.*' | sed 's/^Plugins=//' \
  | jq -r 'to_entries[] | select(.value.Enabled) | "\(.key): \([.value.Enabled[] | .Name + (if .Weight > 0 then "(\(.Weight))" else "" end)] | join(", "))"'
```

```text
PreEnqueue: SchedulingGates, DynamicResources, DefaultPreemption
QueueSort: PrioritySort
PreFilter: NodeName, NodeUnschedulable, TaintToleration, NodeAffinity, NodePorts, NodeResourcesFit, VolumeRestrictions, NodeVolumeLimits, VolumeBinding, VolumeZone, PodTopologySpread, InterPodAffinity, DynamicResources, NodeDeclaredFeatures
Filter: NodeName, NodeUnschedulable, TaintToleration, NodeAffinity, NodePorts, NodeResourcesFit, VolumeRestrictions, NodeVolumeLimits, VolumeBinding, VolumeZone, PodTopologySpread, InterPodAffinity, DynamicResources, NodeDeclaredFeatures
PostFilter: DynamicResources, DefaultPreemption
PreScore: TaintToleration, NodeAffinity, NodeResourcesFit, VolumeBinding, PodTopologySpread, InterPodAffinity, NodeResourcesBalancedAllocation
Score: TaintToleration(3), NodeAffinity(2), NodeResourcesFit(1), VolumeBinding(1), PodTopologySpread(2), InterPodAffinity(2), DynamicResources(2), NodeResourcesBalancedAllocation(1), ImageLocality(1)
Reserve: VolumeBinding, DynamicResources
PreBind: VolumeBinding, DynamicResources
Bind: DefaultBinder
PlacementScore: NodeResourcesFit(1)
PodGroupPostFilter: DynamicResources, DefaultPreemption
```

이게 **v1.37 기본 스케줄러의 실제 구성**이다(우리는 인자만 바꿨으니 목록은 같다). 읽을 것:

- **Filter 는 순서대로, 하나라도 "안 됨"이면 탈락**이다. `NodeName`(nodeName 을 적었나), `NodeUnschedulable`(cordon 됐나), `TaintToleration`, `NodePorts`(hostPort 충돌), `NodeResourcesFit`, 볼륨 관련 넷, 퍼뜨리기 · 친화성
- **Score 는 가중치 합**이다. taint 를 얼마나 견디나(3)와 친화성 · 퍼뜨리기(2)가 자원 점수(1)보다 무겁다
- `PostFilter` 의 `DefaultPreemption` 이 6편에서 볼 **선점**이다
- `DynamicResources` 는 GPU 같은 장치를 새 방식([DRA](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/))으로 나눠 주는 플러그인이다. [AI 인프라 기초 4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})의 디바이스 플러그인 방식과 다른 길이다
- `Placement…` · `PodGroup…` 은 최근 버전에 생긴 지점이다. 이번 글에서는 다루지 않는다

> 기본 스케줄러 로그(`kubectl logs -n kube-system kube-scheduler-lab-k8s-control-plane`)에는 이 줄이 없다. 로그 수준(`--v`)을 따로 안 줘서다. 두 번째 스케줄러를 `--v=2` 로 띄운 덕에 볼 수 있었다.
{: .prompt-tip }

## 4. 같은 파드 4개, 두 스케줄러

CPU 2코어 · 메모리 1Gi 를 요청하는 파드 4개를 두 벌 만든다. 한 벌은 기본 스케줄러, 한 벌은 `packer`. 파드 YAML 한 장을 틀로 두고 이름만 바꿔 찍는다.

**pod-template.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: NAME
  labels: {test: TEST}
spec:
  schedulerName: SCHED
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: "2", memory: 1Gi}
```

아래 `for` 는 `NAME` · `TEST` · `SCHED` 를 바꾼 YAML 4장을 `---` 로 이어서 `kubectl apply` 에 넘긴다. 기본 스케줄러 쪽을 먼저 다 띄우고, 그다음 `packer` 쪽을 띄운다.

```bash
for i in 1 2 3 4; do echo "---"; sed "s/NAME/default-$i/; s/TEST/default/; s/SCHED/default-scheduler/" pod-template.yaml; done | kubectl apply -f -
kubectl wait --for=condition=Ready pod -l test=default --timeout=90s
for i in 1 2 3 4; do echo "---"; sed "s/NAME/packed-$i/; s/TEST/packed/; s/SCHED/packer/" pod-template.yaml; done | kubectl apply -f -
kubectl wait --for=condition=Ready pod -l test=packed --timeout=90s
kubectl get pod -l 'test in (default,packed)' -o custom-columns=NAME:.metadata.name,SCHEDULER:.spec.schedulerName,NODE:.spec.nodeName
```

```text
NAME        SCHEDULER           NODE
default-1   default-scheduler   lab-k8s-worker
default-2   default-scheduler   lab-k8s-worker2
default-3   default-scheduler   lab-k8s-worker2
default-4   default-scheduler   lab-k8s-worker
packed-1    packer              lab-k8s-worker2
packed-2    packer              lab-k8s-worker2
packed-3    packer              lab-k8s-worker2
packed-4    packer              lab-k8s-worker2
```

(`created` · `condition met` 줄은 줄였다.)

- **기본 스케줄러**는 두 워커에 2개씩 나눴다. 한 노드에 놓으면 그 노드가 더 차니까 다음 파드는 덜 찬 쪽이 점수가 높다(`LeastAllocated`)
- **packer** 는 4개를 **전부 한 노드**(여기서는 worker2)에 놓았다. 첫 파드를 놓을 때는 두 워커가 2개씩 들고 있어서 점수가 사실상 같다. 그래서 첫 파드는 어느 쪽으로든 갈 수 있다(같은 순서로 다시 해 보니 이번에는 4개 다 worker 로 갔다). 하지만 한 번 기울면 그 노드가 더 찼으니 점수가 높아지고(`MostAllocated`), 나머지도 계속 그쪽으로 간다
- 컨트롤 플레인 노드에는 둘 다 안 놓았다. taint 가 있어서 Filter 에서 탈락이다

누가 놓았는지는 이벤트의 `reportingComponent` 에 남는다([실습 2편]({% post_url 2026-12-07-k8s-lab-lifecycle-events %})에서 쓴 칸이다).

```bash
kubectl get events --field-selector reason=Scheduled -o custom-columns=POD:.involvedObject.name,BY:.reportingComponent,MESSAGE:.message | grep -E 'POD|default-1|packed-1'
```

```text
POD                                 BY                  MESSAGE
packed-1                            packer              Successfully assigned lab/packed-1 to lab-k8s-worker2
default-1                           default-scheduler   Successfully assigned lab/default-1 to lab-k8s-worker
```

> 두 스케줄러가 **같은 노드**에 동시에 파드를 놓으면, 서로 상대가 잡은 자리를 모른 채 계산할 수 있다(각자 자기 캐시로 계산한다). 그러면 kubelet 이 자리가 없다며 파드를 거절한다(`OutOfcpu`). 프로필을 한 스케줄러 안에 두는 방법이 더 안전한 이유다. 두 번째 스케줄러를 쓸 거면 노드를 나눠 맡기는 편이 낫다.
{: .prompt-warning }

## 5. 스케줄러가 없거나, 노드가 없을 때

### 없는 스케줄러 이름

**nobody.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nobody
spec:
  schedulerName: no-such-scheduler
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
```

### 아무 노드에도 안 맞는 파드

**too-big.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: too-big
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: "30"}
```

```bash
kubectl apply -f nobody.yaml -f too-big.yaml
sleep 10
kubectl get pod nobody too-big
kubectl get events --field-selector involvedObject.name=nobody
kubectl get events --field-selector involvedObject.name=too-big -o custom-columns=REASON:.reason,BY:.reportingComponent,MESSAGE:.message
```

```text
pod/nobody created
pod/too-big created
NAME      READY   STATUS    RESTARTS   AGE
nobody    0/1     Pending   0          10s
too-big   0/1     Pending   0          10s
No resources found in lab namespace.
REASON             BY                  MESSAGE
FailedScheduling   default-scheduler   0/3 nodes are available: 1 node(s) had untolerated taint(s), 2 Insufficient cpu. preemption: 0/3 nodes are available: 3 Preemption is not helpful for scheduling.
```

둘 다 Pending 인데 속은 전혀 다르다.

- **`nobody`** 는 이벤트가 **하나도 없다**. `no-such-scheduler` 라는 스케줄러가 없으니 아무도 이 파드를 안 본다. 기본 스케줄러는 자기 이름이 아닌 파드를 건드리지 않는다. "Pending 인데 이벤트가 비어 있다"면 `schedulerName` 부터 의심한다
- **`too-big`** 은 기본 스케줄러가 보고 거절했다. 메시지가 Filter 플러그인별 탈락 사유다
  - `1 node(s) had untolerated taint(s)` — `TaintToleration`. 컨트롤 플레인 노드
  - `2 Insufficient cpu` — `NodeResourcesFit`. 워커 둘(각 20코어)
  - `preemption: ... not helpful` — 노드가 0개 남아서 `PostFilter`(선점)를 불렀지만, 파드를 밀어내도 30코어 자리는 안 생긴다는 뜻이다. 6편에서 선점이 **도움이 되는** 경우를 본다

## 6. 치우기

파드와 두 번째 스케줄러를 지운다. ClusterRoleBinding 은 네임스페이스를 지워도 안 지워지니 꼭 파일로 지운다.

```bash
kubectl delete pod -l 'test in (default,packed)'
kubectl delete pod nobody too-big
kubectl delete -f packer-scheduler.yaml
kubectl get clusterrolebinding | grep packer     # 아무것도 안 나오면 된다
rm packer-scheduler.yaml pod-template.yaml nobody.yaml too-big.yaml
```

클러스터와 `lab` 네임스페이스는 6편에서 그대로 쓴다.

## 7. 정리

- kube-scheduler 는 **확장 지점**의 줄이다. 큐(PreEnqueue · QueueSort) → 스케줄링 사이클(Filter → PostFilter → Score → Reserve · Permit, 한 번에 파드 하나) → 바인딩 사이클(PreBind · Bind, 따로 돈다)
- 기초 7편의 조건은 모두 **플러그인**이다. Filter 는 하나라도 안 되면 탈락, Score 는 가중치 합. 시작 로그(`--v=2`)의 `Plugins=` 줄로 실제 구성을 볼 수 있다
- 설정 파일의 **프로필** = 스케줄러 이름 + 플러그인 구성 · 인자. 파드는 `spec.schedulerName` 으로 고른다
- `NodeResourcesFit` 의 점수를 `MostAllocated` 로 바꾸면 **몰아 담기**(bin packing), 기본 `LeastAllocated` 는 **퍼뜨리기**
- 스케줄러를 하나 더 띄울 때는 RBAC 세 가지(`system:kube-scheduler`, `system:volume-scheduler`, `extension-apiserver-authentication-reader`)가 필요하다. 같은 노드를 두 스케줄러가 같이 맡으면 충돌할 수 있다
- Pending 인데 **이벤트가 없으면** 스케줄러 이름을, `FailedScheduling` 이면 메시지의 **플러그인별 사유**를 본다

[Run:ai 오픈소스 글]({% post_url chat/2026-12-03-nvidia-runai-open-source %})의 **KAI 스케줄러**도 이런 "두 번째 스케줄러"다. GPU 작업 파드에 `schedulerName` 을 적어 맡기고, 큐 · 할당량 · GPU 나눠 쓰기처럼 기본 스케줄러에 없는 판단을 한다.

다음 6편에서는 `PostFilter` 의 **선점**과, 스케줄러가 아니라 kubelet 이 파드를 내보내는 **노드 압박 퇴출(eviction)** 을 직접 일으켜 본다.

{% include series.html %}
