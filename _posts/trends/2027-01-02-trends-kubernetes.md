---
title: "쿠버네티스 최신 동향 — 2027.01.02"
date: 2027-01-02 08:20:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2027-01-02-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, kubectl, drain, node-conditions, pdb, rbac, kind]
---

12.31 에 공식 블로그에 v1.38 글이 하나 더 올라왔다. `kubectl drain` 이 **진행 상황을 노드 condition 에 적는** 기능이다. 같은 날 나온 Karmada v1.20 은 [어제 동향]({% post_url trends/2027-01-01-trends-kubernetes %})에서 다뤘다. kind 클러스터에서 성공 · 실패 · 중단 · 권한 없음 네 경우를 다 일으켜 봤다.

> 한 줄 요약: 지금까지는 노드가 drain 중인지, drain 이 끝났는지를 다른 도구가 알 길이 없었다. cordon 표시 · 파드 상태 · 축출 결과를 보고 짐작해야 했다. v1.38 의 kubectl 은 환경 변수 `KUBECTL_DRAIN_NODE_CONDITIONS=true` 를 주면 노드에 **`DrainInProgress` · `Drained`** 두 condition 을 적는다. 서버 쪽은 바꿀 것이 없어서 **v1.37 클러스터에서도 그대로 됐다.** 다만 두 가지가 글과 달랐다. 블로그의 확인 명령(`||` 가 든 jsonpath)은 kubectl 에서 **오류**가 났다. 또 Ctrl-C 로 끊으면 `DrainInProgress=True` 가 **그대로 남았다**(문서에는 "중단도 처리한다"는 줄이 있다).
{: .prompt-info }

## 1. drain 이 어디까지 왔나를 노드에 적는다 — `DrainInProgress` · `Drained`

**왜 볼 만한가**: [12.30 동향]({% post_url trends/2026-12-30-trends-kubernetes %}#2-고장-난-파드가-drain-을-막을-때--pdb-의-unhealthypodevictionpolicy)에서 PDB 에 막혀 drain 이 끝나지 않는 경우를 봤다. 노드 업그레이드 자동화 · 대시보드 · 알림이 "이 노드 drain 이 지금 도는 중인가, 끝났나, 실패했나"를 알아야 그런 멈춤을 잡을 수 있다. 이 기능은 그 답을 **노드 객체 한 곳**에 두는 첫걸음이다. 노드 condition 이 무엇인지는 [심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %}#5-압박-중인-노드-condition-과-taint)에서 `MemoryPressure` 로 봤다.

### 배경: v1.37 이 예약해 둔 다섯 이름

v1.37 은 노드 생명주기를 알리는 condition 이름 다섯 개를 **well-known** 으로 정했다.

| condition | 뜻 |
|---|---|
| `DrainInProgress` | 관리자가 고른 기준으로 drain 하는 중 |
| `Drained` | 관리자가 고른 drain 기준을 다 채움 |
| `MaintenancePlanned` | 앞으로 바뀔 일(점검)이 잡혀 있음 |
| `MaintenanceInProgress` | 지금 점검 중(하드웨어 · 소프트웨어 교체, 복구, 폐기, 디버깅) |
| `GracefulNodeShutdownInProgress` | 노드가 우아한 종료 중 |

- 함께 생긴 `NodeLifecycleConditions` 게이트(Alpha, 기본 끔)는 v1.37 블로그 말로 **"사실상 아무것도 하지 않는다"**. 나중에 이 값을 읽는 컨트롤러가 생기면 켜고 끄는 데 쓰려고 미리 만든 것이다. 그래서 게이트를 켜지 않아도 지금 바로 이 condition 을 쓸 수 있다. 실제로 게이트를 끈 v1.38 에서도 켠 v1.38 과 똑같이 적혔다.
- **쿠버네티스 안의 어떤 컨트롤러도 아직 이 값을 읽지 않는다.** `Drained=True` 를 적는다고 스케줄러가 파드를 안 보내는 것이 아니다. 파드를 막는 일은 여전히 cordon(`spec.unschedulable`) · taint 가 한다. condition 은 사람 · 대시보드 · 자동화가 보라고 거는 **표지판**이다.
- 누가 쓰고 지우는지는 쿠버네티스가 정하지 않는다. 잠금도 주인도 없으니, 여러 도구가 같은 condition 을 건드리면 어느 도구가 맡을지 관리자가 정해야 한다.

### v1.38: kubectl 이 적어 준다

kubectl v1.38 이상에서 환경 변수를 켜면 `drain` · `uncordon` 이 두 condition 을 **같이** 바꾼다.

| 언제 | `DrainInProgress` | `Drained` | reason |
|---|---|---|---|
| drain 시작 | True | False | `KubectlDrainStarted` |
| 기준을 다 채움 | False | True | `KubectlDrainCompleted` |
| 실패 · 시간 초과 | False | False | `KubectlDrainFailed` |
| uncordon | False | False | `KubectlUncordoned` |

- `Drained=True` 의 뜻은 좁다. **그 kubectl 명령이 고른 기준**을 채웠다는 것뿐이다. 노드에 파드가 하나도 없다는 뜻도, 다른 drain 도구가 같은 파드를 골랐을 것이라는 뜻도, 꺼도 된다는 뜻도 아니다. 예를 들어 `--ignore-daemonsets` 를 주면 DaemonSet 파드는 남아도 `Drained=True` 다.
- 적는 곳은 노드의 **status 하위 리소스**다. 그래서 `nodes/status` 에 `patch` 권한이 따로 있어야 한다. cordon 에 쓰는 `nodes` 권한과는 별개다. 적기에 실패하면 kubectl 은 **경고만 찍고 drain 결과는 그대로** 둔다.
- `--dry-run=server` 면 condition 변경도 서버 dry-run 으로만 보내서 남지 않는다. `--dry-run=client` 면 아예 보내지 않는다.
- kubectl 의 drain 라이브러리를 가져다 쓰는 프로그램(노드 업그레이드 도구 등)은 저절로 적지 않는다. drain helper 의 `ConditionReporter` 를 직접 설정해야 한다.

### 직접 해 보기 (kind 노드 2대 + kubectl v1.38)

서버는 바꿀 것이 없다. 그래서 공개 kind 이미지(v1.37)로 만든 클러스터에 **kubectl 만 v1.38** 을 받아 쓴다. 게이트를 켠 v1.38 클러스터에서도 같은 순서로 돌려 봤고 결과가 같았다. 아래 출력은 v1.37 클러스터 것이다. 클러스터 이름은 `dr-137` 로 한다.

**① 클러스터와 kubectl v1.38**

**kind-2nodes.yaml**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
- role: worker
```

```bash
mkdir -p ~/drain-lab && cd ~/drain-lab
curl -sLO https://dl.k8s.io/release/v1.38.0/bin/linux/amd64/kubectl && chmod +x kubectl
./kubectl version --client
KUBECONFIG=$HOME/.kube/dr-137.yaml kind create cluster --name dr-137 --config kind-2nodes.yaml
export KUBECONFIG=$HOME/.kube/dr-137.yaml
./kubectl get nodes
```

`Client Version: v1.38.0` 이 나오고 노드 두 대(`dr-137-control-plane` · `dr-137-worker`)가 Ready 면 맞다. 아래 명령은 모두 **이 터미널에서** 이어 친다(`KUBECONFIG` 와 아래에서 만드는 `N` · `cond` 가 이 터미널에만 있다). 이 글의 `./kubectl` 은 방금 받은 v1.38 이다.

**② 두 condition 만 보는 함수**

블로그에는 이런 확인 명령이 나온다.

```bash
./kubectl get node dr-137-worker \
  -o jsonpath='{range .status.conditions[?(@.type=="DrainInProgress" || @.type=="Drained")]}{.type}={.status} reason={.reason}{"\n"}{end}'
```

그런데 v1.38.0 kubectl 에서 쳐 보면 이렇게 실패한다.

```text
error: error parsing jsonpath {range .status.conditions[?(@.type=="DrainInProgress" || @.type=="Drained")]}{.type}={.status} reason={.reason}{"\n"}{end}, unrecognized character in action: U+007C '|'
```

kubectl 의 jsonpath 필터는 `||`(또는)를 모른다([팁 3편의 조건 고르기]({% post_url 2026-12-03-k8s-tip-output-fields %}#목록-안에서-조건으로-고르기-칸값)도 비교 하나짜리다). 그래서 condition 을 다 뽑은 뒤 `grep` 으로 두 줄만 남긴다. 변화를 잘 보려고 바뀐 시각(`lastTransitionTime`)도 붙인다.

```bash
N=dr-137-worker
cond() { ./kubectl get node $N -o jsonpath='{range .status.conditions[*]}{.type}={.status} reason={.reason} at={.lastTransitionTime}{"\n"}{end}' | grep -E '^(DrainInProgress|Drained)='; }
```

**③ 비울 파드**

파드가 SIGTERM 을 받고 **8초 뒤에** 끝나게 했다. drain 이 그 사이 "하는 중"으로 머물러서 `DrainInProgress=True` 를 볼 수 있다.

**web.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: drain-lab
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
      terminationGracePeriodSeconds: 30
      containers:
      - name: app
        image: busybox:1.36
        command: ["sh", "-c", "trap \"sleep 8; exit 0\" TERM; while true; do sleep 1; done"]
        resources:
          requests: {cpu: 10m, memory: 16Mi}
```

```bash
./kubectl create namespace drain-lab
./kubectl apply -f web.yaml
./kubectl -n drain-lab rollout status deploy/web --timeout=120s
```

control-plane 노드에는 taint 가 있으니 파드 두 개는 모두 `dr-137-worker` 에 뜬다.

**④ 그냥 drain: 아무것도 안 적힌다**

```bash
./kubectl drain $N --ignore-daemonsets --delete-emptydir-data
cond
./kubectl uncordon $N
./kubectl -n drain-lab rollout status deploy/web --timeout=120s
```

drain 은 `node/dr-137-worker drained` 로 끝나지만 `cond` 는 **아무것도 찍지 않는다.** 기능이 기본으로 꺼져 있어서다.

**⑤ 환경 변수를 켜고 drain: 도는 동안 · 끝난 뒤**

drain 은 뒤에서 돌리고, 1초마다 `cond` 를 찍되 바뀔 때만 남긴다(`uniq -f1` 은 맨 앞 `t=` 칸을 빼고 비교한다).

```bash
(KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl drain $N --ignore-daemonsets 2>&1; echo "exit=$?") > drain.log &
for i in $(seq 1 25); do echo "t=$i $(cond | tr '\n' ' ')"; sleep 1; done | uniq -f1
wait; tail -4 drain.log
cond
./kubectl describe node $N | sed -n '/^Conditions:/,/^Addresses:/p'
```

```text
t=1 
t=2 DrainInProgress=True reason=KubectlDrainStarted at=2027-01-01T23:25:27Z Drained=False reason=KubectlDrainStarted at=2027-01-01T23:25:27Z 
t=11 DrainInProgress=False reason=KubectlDrainCompleted at=2027-01-01T23:25:37Z Drained=True reason=KubectlDrainCompleted at=2027-01-01T23:25:37Z 
pod/web-84b474f765-lrnmk evicted
pod/web-84b474f765-vskmk evicted
node/dr-137-worker drained
exit=0
DrainInProgress=False reason=KubectlDrainCompleted at=2027-01-01T23:25:37Z
Drained=True reason=KubectlDrainCompleted at=2027-01-01T23:25:37Z
Conditions:
  Type              Status  LastHeartbeatTime                 LastTransitionTime                Reason                       Message
  ----              ------  -----------------                 ------------------                ------                       -------
  DrainInProgress   False   Sat, 02 Jan 2027 08:25:37 +0900   Sat, 02 Jan 2027 08:25:37 +0900   KubectlDrainCompleted        Kubectl drain exited 0
  Drained           True    Sat, 02 Jan 2027 08:25:37 +0900   Sat, 02 Jan 2027 08:25:37 +0900   KubectlDrainCompleted        Kubectl drain exited 0
  MemoryPressure    False   Sat, 02 Jan 2027 08:25:29 +0900   Sat, 02 Jan 2027 08:24:58 +0900   KubeletHasSufficientMemory   kubelet has sufficient memory available
  DiskPressure      False   Sat, 02 Jan 2027 08:25:29 +0900   Sat, 02 Jan 2027 08:24:58 +0900   KubeletHasNoDiskPressure     kubelet has no disk pressure
  PIDPressure       False   Sat, 02 Jan 2027 08:25:29 +0900   Sat, 02 Jan 2027 08:24:58 +0900   KubeletHasSufficientPID      kubelet has sufficient PID available
  Ready             True    Sat, 02 Jan 2027 08:25:29 +0900   Sat, 02 Jan 2027 08:25:10 +0900   KubeletReady                 kubelet is posting ready status
Addresses:
```

- 시작 1초 안에 `DrainInProgress=True` 가 섰고, 파드 두 개가 8초씩 정리하고 나간 **10초 뒤** 에 `Drained=True` 로 바뀌었다(jsonpath 시각은 UTC, `describe` 는 지역 시각이다).
- kubelet 이 적는 네 줄(`MemoryPressure` …)과 나란히 놓인다. kubelet 은 자기 condition 만 고치므로 **70초를 더 기다려도 그대로 남아 있었다.** 지우는 것은 적은 쪽의 몫이다.

**⑥ uncordon 으로 되돌리기**

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl uncordon $N
cond
./kubectl -n drain-lab rollout status deploy/web --timeout=120s
```

```text
node/dr-137-worker uncordoned
DrainInProgress=False reason=KubectlUncordoned at=2027-01-01T23:25:37Z
Drained=False reason=KubectlUncordoned at=2027-01-01T23:27:02Z
```

둘 다 False · `KubectlUncordoned` 가 됐다. `DrainInProgress` 의 시각은 그대로다. `lastTransitionTime` 은 **status 가 바뀔 때만** 바뀌고(False → False 는 안 바뀜), reason 만 바뀐 것은 시각에 남지 않는다. uncordon 에도 환경 변수를 줘야 한다. 환경 변수가 없으면 kubectl 은 condition 을 아예 건드리지 않으니 `Drained=True` 가 그대로 남는다.

**⑦ PDB 로 막아서 실패시키기**

파드 2개 중 2개가 늘 살아 있어야 한다는 PDB 를 건다. drain 은 하나도 내보낼 수 없다.

**pdb.yaml**

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web
  namespace: drain-lab
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
```

```bash
./kubectl apply -f pdb.yaml
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl drain $N --ignore-daemonsets --timeout=15s; echo "exit=$?"
cond
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl uncordon $N
```

```text
error when evicting pods/"web-84b474f765-zqwnc" -n "drain-lab": global timeout reached: 15s
error when evicting pods/"web-84b474f765-7xtwh" -n "drain-lab": global timeout reached: 15s
exit=1
DrainInProgress=False reason=KubectlDrainFailed at=2027-01-01T23:27:21Z
Drained=False reason=KubectlDrainFailed at=2027-01-01T23:27:02Z
```

(drain 출력은 끝 두 줄만 옮겼다.) 시간 초과로 끝나면 `KubectlDrainFailed` 가 남는다. `Drained` 는 False → False 라 시각이 ⑥ 때 그대로다.

**⑧ 중간에 끊기(Ctrl-C)**

PDB 를 그대로 두고, `--timeout` 없이 drain 을 돌리다 7초 뒤에 SIGINT 를 보낸다. 터미널에서 Ctrl-C 를 누르는 것과 같은 신호다.

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true timeout -s INT 7 ./kubectl drain $N --ignore-daemonsets > int.log 2>&1; echo "exit=$?"
tail -2 int.log
cond
```

```text
exit=124
error when evicting pods/"web-84b474f765-zqwnc" -n "drain-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
error when evicting pods/"web-84b474f765-7xtwh" -n "drain-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
DrainInProgress=True reason=KubectlDrainStarted at=2027-01-01T23:27:21Z
Drained=False reason=KubectlDrainStarted at=2027-01-01T23:27:02Z
```

(`exit=124` 는 `timeout` 이 신호를 보냈다는 표시다.) kubectl 은 끝났는데 **`DrainInProgress=True` 가 남았다.** 노드도 cordon 된 채다.

- 공식 문서의 표에는 "kubectl 이 인터럽트를 처리하면 `KubectlDrainInterrupted`" 라는 줄이 있다. 하지만 블로그의 표에는 그 줄이 없다. v1.38.0 소스의 reason 목록([conditions.go](https://github.com/kubernetes/kubernetes/blob/v1.38.0/staging/src/k8s.io/kubectl/pkg/drain/conditions.go))에도 Started · Completed · Failed · Uncordoned 넷뿐이다. kubectl 은 신호를 받으면 drain 을 취소하고 바로 끝난다. 그래서 condition 을 고칠 틈이 없다.
- 블로그가 말한 "프로세스가 죽으면 `DrainInProgress=True` 가 낡은 채 남을 수 있다"가 Ctrl-C 한 번으로도 생긴다. 이 condition 을 보고 움직이는 자동화를 만든다면 "True 인데 시각이 오래됐다"를 따로 걸러야 한다.
- 치우는 방법은 ⑥과 같다. 환경 변수를 주고 uncordon 하면 둘 다 False 로 바뀐다.

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl uncordon $N
./kubectl -n drain-lab delete pdb web
./kubectl -n drain-lab rollout status deploy/web --timeout=120s
```

**⑨ `nodes/status` 권한이 없으면**

cordon · 축출은 할 수 있고 `nodes/status` 만 없는 ServiceAccount 를 만든다. RBAC 의 기본은 [기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %}#4-rbac-무엇을role--누구에게binding)에 있다.

**rbac.yaml**

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: drainer
  namespace: drain-lab
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: drainer
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "patch", "update"]
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "delete"]
- apiGroups: [""]
  resources: ["pods/eviction"]
  verbs: ["create"]
- apiGroups: ["apps"]
  resources: ["daemonsets"]
  verbs: ["get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: drainer
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: drainer
subjects:
- kind: ServiceAccount
  name: drainer
  namespace: drain-lab
```

```bash
./kubectl apply -f rbac.yaml
./kubectl auth can-i patch nodes/status --as=system:serviceaccount:drain-lab:drainer
./kubectl auth can-i patch nodes --subresource=status --as=system:serviceaccount:drain-lab:drainer
```

```text
Warning: resource 'nodes' is not namespace scoped

yes
Warning: resource 'nodes' is not namespace scoped

no
```

권한 확인에도 함정이 있다. `auth can-i` 는 `nodes/status` 를 "**`status` 라는 이름의** 노드"로 읽는다. 그래서 `nodes` 에 patch 가 있으면 `yes` 가 나온다. 하위 리소스는 `--subresource=status` 로 물어야 제대로 `no` 가 나온다.

이제 이 SA 로 drain 한다(`--as` 는 관리자가 남인 척 요청하는 옵션이다).

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl --as=system:serviceaccount:drain-lab:drainer drain $N --ignore-daemonsets; echo "exit=$?"
cond
```

```text
pod/web-84b474f765-zqwnc evicted
pod/web-84b474f765-7xtwh evicted
Warning: failed to update drain conditions on node "dr-137-worker": nodes "dr-137-worker" is forbidden: User "system:serviceaccount:drain-lab:drainer" cannot patch resource "nodes/status" in API group "" at the cluster scope
node/dr-137-worker drained
exit=0
DrainInProgress=False reason=KubectlUncordoned at=2027-01-01T23:27:28Z
Drained=False reason=KubectlUncordoned at=2027-01-01T23:27:02Z
```

(drain 출력은 끝 네 줄만 옮겼다.) drain 자체는 성공(`exit=0`)했다. condition 은 **경고 한 줄과 함께 안 바뀌었다**(⑧ 뒤 uncordon 때 값 그대로). 기존 drain 스크립트에 환경 변수만 켜도 권한 때문에 drain 이 깨지지는 않는다. 대신 경고를 안 보면 condition 이 안 적힌 줄 모른다.

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl uncordon $N
```

**⑩ `--dry-run=server`**

```bash
KUBECTL_DRAIN_NODE_CONDITIONS=true ./kubectl drain $N --ignore-daemonsets --dry-run=server
cond
```

`drained (server dry run)` 로 끝나고 condition 은 ⑨ 뒤 값 그대로였다. 연습 삼아 돌려도 노드에 흔적이 남지 않는다.

**치우기**

```bash
kind delete cluster --name dr-137
rm -f $HOME/.kube/dr-137.yaml
unset KUBECONFIG
cd ~ && rm -rf ~/drain-lab
```

`kind delete` 는 위에서 `export` 한 `KUBECONFIG` 를 보고 그 파일에서 클러스터 항목을 지운다. 그래서 파일을 지우기 **전에** 친다.

출처: [Kubernetes v1.38: Reporting Node Drain Progress (공식 블로그, 12.31)](https://kubernetes.io/blog/2026/12/31/kubernetes-v1-38-kubectl-drain-node-conditions/) · [Node lifecycle conditions 문서](https://kubernetes.io/docs/reference/node/node-lifecycle-conditions/) · [Kubernetes v1.37: Introducing Node Lifecycle Conditions (공식 블로그, 09.09)](https://kubernetes.io/blog/2026/09/09/kubernetes-v1-37-node-lifecycle-conditions/) · [KEP-5683 Node Lifecycle Conditions](https://www.kubernetes.dev/resources/keps/5683/) · [kubectl drain 문서](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/)
