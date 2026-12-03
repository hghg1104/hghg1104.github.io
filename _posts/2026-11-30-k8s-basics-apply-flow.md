---
title: "쿠버네티스 기초 2 — kubectl apply 를 치면 안에서 일어나는 일"
date: 2026-11-30 10:30:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, api-server, etcd, controller, scheduler, kubelet, reconcile, kubectl]
toc: true
series: 쿠버네티스 기초
series_order: 2
image:
  path: /assets/img/posts/k8s-basics-apply-flow.svg
  alt: kubectl 이 API 서버에 디플로이먼트를 보내 etcd 에 저장되고, 컨트롤러 · 스케줄러 · kubelet 이 각자 API 서버를 지켜보다가 레플리카셋 · 파드를 만들고, 노드를 적고, 컨테이너를 띄우는 흐름
---

1편에서 `kubectl apply -f web.yaml` 한 줄로 파드 3개가 떴다. 그런데 그 사이에 **누가 무엇을 했는지**는 건너뛰었다.
이 흐름을 알면 "apply 는 됐다는데 왜 파드가 없지?" 같은 상황에서 **어디부터 볼지**가 정해진다. 이번 편은 그 사이를 한 단계씩 따라가 본다.

> **따라 하기 전에**: [1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 와 kubectl(sudo 없이 쓰는 상태)로 그대로 따라 할 수 있다. 이번 편 실습은 모두 `lab` 네임스페이스 안에서 하고, 끝에서 네임스페이스째 지운다.
{: .prompt-info }

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

> 파드 이름 뒤에 붙는 무작위 글자(`web-c4b45475-5hgbq` 의 `c4b45475-5hgbq`)와 IP 는 내 화면과 다르게 나온다. 그 부분만 다르면 맞게 한 것이다.
{: .prompt-tip }

## 1. 먼저 결론

> `kubectl apply` 가 하는 일은 **"원하는 상태"를 API 서버에 저장하는 것까지**다. 파드를 띄우는 건 kubectl 이 아니다.

저장된 뒤에는 컨트롤러 · 스케줄러 · kubelet 이 **각자 API 서버를 지켜보다가** 자기 일을 한다. 서로 직접 부르지 않는다.

![kubectl 이 ① API 서버에 보내고 ② etcd 에 저장된다. 컨트롤러는 ③ 레플리카셋과 파드를 만들고, 스케줄러는 ④ 파드에 노드 이름을 적고, kubelet 은 ⑤ 컨테이너를 띄우고 상태를 보고한다. 셋 다 API 서버만 바라본다](/assets/img/posts/k8s-basics-apply-flow.svg){: w="960" h="520" }
_모두가 API 서버만 바라본다. 서로 직접 부르는 일은 없다_

## 2. 등장인물

| 구성요소 | 하는 일 | 어디서 도나 |
|---|---|---|
| **API 서버** | 모든 요청의 입구. 확인하고 etcd 에 저장, 바뀐 것을 알려 줌 | 컨트롤 플레인 |
| **etcd** | 클러스터의 모든 상태를 저장하는 곳(키-값 저장소) | 컨트롤 플레인 |
| **컨트롤러 매니저** | 디플로이먼트 · 레플리카셋 · 잡 등 리소스마다 컨트롤러가 하나씩 들어 있음 | 컨트롤 플레인 |
| **스케줄러** | 노드가 안 정해진 파드에 노드를 골라 적음(7편) | 컨트롤 플레인 |
| **kubelet** | 자기 노드에 배정된 파드의 컨테이너를 실제로 띄우고 상태를 보고 | 모든 노드 |

> K3s 에서는 API 서버 · 컨트롤러 매니저 · 스케줄러 · kubelet 이 **`k3s` 프로세스 하나 안에서** 돈다. 그래서 `kubectl get pod -n kube-system` 에 API 서버 파드가 안 보인다. kubeadm 으로 만든 클러스터는 이것들이 파드로 보인다. 또 K3s 서버 한 대짜리는 etcd 대신 **SQLite** 에 저장한다(kine 이라는 중간 층이 etcd 처럼 보이게 해 준다).
{: .prompt-info }

## 3. 한 단계씩 따라가기

1편의 `my-web` 과는 다른, 파드 2개짜리 디플로이먼트 `web` 을 쓴다. 아래 내용을 `web.yaml` 로 저장한다(1편의 `web.yaml` 이 같은 폴더에 있으면 덮어써도 된다).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.27
```

### ① kubectl: HTTP 요청 몇 개

kubectl 은 YAML 을 JSON 으로 바꿔 API 서버에 HTTP 로 보낼 뿐이다. `-v=6` 을 붙이면 실제 요청이 보인다.

```bash
kubectl apply -f web.yaml -v=6 2>&1 | grep -E "GET|POST|PATCH" | grep namespaces
```

실제 출력은 한 줄이 길어서, 주소 앞부분을 `...` 로 줄이고 설명을 붙였다.

```text
GET   .../apis/apps/v1/namespaces/lab/deployments/web   404 Not Found   ← 이미 있나?
GET   .../api/v1/namespaces/lab                           200 OK          ← 네임스페이스는 있나?
POST  .../apis/apps/v1/namespaces/lab/deployments         201 Created     ← 없으니 새로 만듦
```

이 한 줄로 디플로이먼트가 **진짜로 만들어졌다.** 파드가 뜰 때까지 기다렸다가 확인한다.

```bash
kubectl rollout status deploy/web
kubectl get deploy web
```

```text
deployment "web" successfully rolled out
NAME   READY   UP-TO-DATE   AVAILABLE   AGE
web    2/2     2            2           15s
```

- 없으면 `POST`(만들기), 이미 있으면 바뀐 부분만 `PATCH` 로 보낸다. 이게 `apply` 를 여러 번 쳐도 되는 이유다
- **`201 Created` 는 "저장했다"는 뜻이지 "파드가 떴다"는 뜻이 아니다.** kubectl 은 여기서 끝난다

### ② API 서버: 확인하고 저장

API 서버는 받은 요청을 순서대로 거른 뒤 저장한다.

1. **인증**: 누구인가 (kubeconfig 의 인증서 · 토큰, 9편)
2. **권한**: 이 사람이 디플로이먼트를 만들어도 되나 (RBAC, 9편)
3. **어드미션**: 빠진 기본값 채우기(예: `strategy` 기본값), 규칙 검사
4. **etcd 에 저장**, 그리고 이 리소스를 지켜보던 쪽에 "새로 생겼다"고 알림

`--dry-run=server` 를 주면 1~3 을 **다 거치고 저장만 안 한다.** YAML 오타나 권한 문제를 미리 잡을 때 좋다.

```bash
kubectl apply -f web.yaml --dry-run=server
```

```text
deployment.apps/web unchanged (server dry run)
```

방금 만든 것과 파일이 같아서 `unchanged` 가 나온다. 아직 없는 걸 검사하면 `created (server dry run)` 이 나오고, 어느 쪽이든 실제로는 아무것도 안 바뀐다.

### ③ 컨트롤러: 레플리카셋 만들고, 파드 만들고

컨트롤러 매니저 안의 **deployment-controller** 가 새 디플로이먼트를 보고 레플리카셋을 만든다. 그러면 **replicaset-controller** 가 레플리카셋을 보고 파드 2개를 만든다.
이때 만든 파드에는 아직 **노드가 비어 있다.** 파드 "기록"만 API 서버에 생긴 것이다.

### ④ 스케줄러: 노드 이름 적기

스케줄러는 노드가 빈 파드를 보고 노드를 하나 골라 `spec.nodeName` 에 적는다(7편).

### ⑤ kubelet: 진짜로 띄우기

각 노드의 kubelet 은 "내 노드 이름이 적힌 파드"를 지켜보다가, 생기면 이미지를 받고 컨테이너를 띄운다. 그리고 결과를 다시 API 서버의 파드 `status` 에 적는다.

### 실제로 본 순서

파드를 2개에서 **3개로 하나 늘리면서**, 새 파드가 단계를 거치는 걸 지켜본다. 지켜보는 명령을 **먼저** 켜 둬야 처음부터 보인다.

**1) 터미널 창을 하나 더 열어** 아래를 먼저 친다. 이 창은 바뀔 때마다 한 줄씩 계속 찍는다.

```bash
kubectl get pod -w -l app=web \
  -o 'custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,PHASE:.status.phase,READY:.status.containerStatuses[0].ready'
```

**2) 원래 창**에서 개수를 3개로 바꾼다.

```bash
kubectl scale deploy web --replicas=3
```

```text
deployment.apps/web scaled
```

**1)의 창**에 이렇게 찍힌다. 처음 두 줄은 원래 있던 파드고, 그 아래가 새 파드다. 다 봤으면 **Ctrl+C 로 멈춘다.**

```text
NAME                 NODE     PHASE     READY
web-c4b45475-g7f8h   my-pc    Running   true
web-c4b45475-p7dtk   my-pc    Running   true
web-c4b45475-5hgbq   <none>   Pending   <none>    ← ③ 컨트롤러가 기록만 만듦
web-c4b45475-5hgbq   my-pc    Pending   <none>    ← ④ 스케줄러가 노드를 적음
web-c4b45475-5hgbq   my-pc    Pending   false     ← ⑤ kubelet 이 컨테이너 준비 중
web-c4b45475-5hgbq   my-pc    Running   true      ← ⑤ 떴고, 준비됨
```

NODE 칸에는 내 노드(컴퓨터) 이름이 나온다. 이미지를 이미 받아 둔 상태라 1~2초 만에 끝나서, 줄이 한꺼번에 찍힐 수도 있다.

누가 무엇을 했는지는 이벤트에 남는다. `REPORTER` 를 보면 단계마다 다른 구성요소가 적혀 있다.

```bash
kubectl get events -o custom-columns=REPORTER:.reportingComponent,REASON:.reason,OBJECT:.involvedObject.kind
```

```text
REPORTER                REASON              OBJECT
default-scheduler       Scheduled           Pod           ← ④
kubelet                 Pulled              Pod           ← ⑤
kubelet                 Created             Pod
kubelet                 Started             Pod
...                                                       (파드 3개만큼 반복)
replicaset-controller   SuccessfulCreate    ReplicaSet    ← ③
replicaset-controller   SuccessfulCreate    ReplicaSet
replicaset-controller   SuccessfulCreate    ReplicaSet
deployment-controller   ScalingReplicaSet   Deployment    ← ③
deployment-controller   ScalingReplicaSet   Deployment
```

처음 만들 때(2개)와 늘릴 때(1개)의 기록이 다 있어서 줄이 많다. `deployment-controller` · `replicaset-controller` · `default-scheduler` · `kubelet` 네 이름이 다 나오면 된다.

> 이벤트는 같은 초에 여러 개가 생기면 정렬이 뒤섞여 보인다(위에서도 ③이 아래에 있다). 순서가 중요하면 위처럼 `-w` 로 지켜보는 게 정확하다. 그리고 이벤트는 **기본 1시간만** 남는다. 오래된 문제는 이벤트로 못 찾는다.
{: .prompt-tip }

### 막혔을 때 어디서 막혔나

이 흐름을 알면 증상만 보고도 단계를 짚을 수 있다.

| 증상 | 막힌 단계 | 볼 곳 |
|---|---|---|
| apply 가 에러로 끝남 | ② API 서버 (문법 · 권한 · 검사) | 에러 메시지 그대로 |
| 디플로이먼트는 있는데 파드가 하나도 없음 | ③ 컨트롤러 | `kubectl describe rs` 의 Events (자원 상한 초과 등) |
| 파드가 Pending, NODE 가 `<none>` | ④ 스케줄러 | `kubectl describe pod` 의 Events (7편) |
| NODE 는 적혔는데 안 뜸 | ⑤ kubelet | `kubectl describe pod`, 이미지 받기 · 컨테이너 상태 (3편) |

## 4. spec 과 status: 원하는 것과 실제

모든 리소스는 두 칸으로 나뉜다.

- **`spec`**: 사람이 적는 **원하는 상태**
- **`status`**: 컨트롤러 · kubelet 이 적는 **실제 상태**

`jq` 는 JSON 을 보기 좋게 줄 바꿔 주는 도구다. 없으면 `sudo apt install -y jq` 로 깔거나, `| jq` 를 빼고 쳐도 된다(한 줄로 길게 나올 뿐 내용은 같다).

```bash
kubectl get deploy web -o jsonpath='{.status}' | jq
```

```json
{
  "availableReplicas": 3,
  "conditions": [
    {"type": "Progressing", "status": "True", "reason": "NewReplicaSetAvailable", ...},
    {"type": "Available",   "status": "True", "reason": "MinimumReplicasAvailable", ...}
  ],
  "observedGeneration": 2,
  "readyReplicas": 3,
  "replicas": 3,
  "updatedReplicas": 3
}
```

앞에서 3개로 늘렸으니 `replicas` 가 3 이다(실제 출력은 `conditions` 에 시각 · 메시지가 더 붙어서 길다).

여기서 `metadata.generation` 과 `status.observedGeneration` 을 같이 보면 좋다.

- `generation`: `spec` 이 바뀔 때마다 API 서버가 1씩 올린다
- `observedGeneration`: 컨트롤러가 **몇 번째 spec 까지 보고 처리했는지** 적는다

```bash
kubectl get deploy web -o jsonpath='gen={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
```

```text
gen=2 observed=2
```

처음 만들 때 1, 스케일을 한 번 바꿔서 2 가 됐다. 둘이 같으면 컨트롤러가 최신 spec 을 반영했다는 뜻이고, `observed` 가 작으면 아직 따라오는 중이다. CI 에서 "배포가 반영됐나"를 볼 때 쓰는 값이다.

## 5. 조정 루프: 계속 맞춘다

컨트롤러는 한 번 만들고 끝나지 않는다. **원하는 상태와 실제가 다른지 계속 보고, 다르면 맞춘다.** 이걸 조정 루프(reconcile loop)라고 한다. 1편에서 파드를 지우면 다시 생기던 게 이것이다.

한 단계 위인 레플리카셋을 지워 본다. 레플리카셋 이름은 클러스터마다 달라서, 이름 대신 라벨(`app=web`)로 고른다.

```bash
kubectl get rs                      # 지우기 전: 이름과 AGE 를 봐 둔다
kubectl delete rs -l app=web
kubectl get rs,pod                  # 몇 초 뒤
```

```text
NAME           DESIRED   CURRENT   READY   AGE
web-c4b45475   3         3         3       28s

replicaset.apps "web-c4b45475" deleted

NAME                           DESIRED   CURRENT   READY   AGE
replicaset.apps/web-c4b45475   3         3         3       3s     ← 3초 만에 같은 이름으로 다시 생김

NAME                     READY   STATUS    RESTARTS   AGE
pod/web-c4b45475-hwwgj   1/1     Running   0          3s     ← 파드도 전부 새것
pod/web-c4b45475-lknfd   1/1     Running   0          3s
pod/web-c4b45475-tx5ll   1/1     Running   0          3s
```

- 레플리카셋을 지우자 **그 밑의 파드도 같이 지워졌고**(주인이 지워지면 딸린 것도 지워짐), 디플로이먼트가 "레플리카셋이 없네" 하고 다시 만들었다
- 이름이 같은 건 해시가 파드 틀로 만든 값이라서다(4편)

누가 누구의 주인인지는 `ownerReferences` 에 적혀 있다.

```bash
# web 파드 중 첫 번째의 주인
kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
# 레플리카셋의 주인
kubectl get rs -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
```

```text
ReplicaSet/web-c4b45475
Deployment/web
```

파드의 주인은 레플리카셋, 레플리카셋의 주인은 디플로이먼트다.

> 주인을 지우면 딸린 것도 지워진다(cascade). 디플로이먼트를 지우면 레플리카셋 → 파드까지 다 지워진다. 딸린 것을 남기고 싶으면 `kubectl delete ... --cascade=orphan`. 반대로 "지웠는데 자꾸 살아난다"면 **주인이 살아 있는 것**이다. `ownerReferences` 를 따라 올라가서 맨 위를 지운다.
{: .prompt-warning }

## 6. 라벨 · 셀렉터 · 어노테이션

리소스끼리는 이름이 아니라 **라벨**로 서로를 찾는다.

- **라벨**: 찾기 위한 꼬리표. `app=web`, `tier=frontend` 처럼 짧은 키-값
- **셀렉터**: "이 라벨이 붙은 것"을 고르는 조건. 디플로이먼트가 자기 파드를, 서비스가 보낼 파드를 이걸로 고른다
- **어노테이션**: 찾는 데는 안 쓰는 **메모**. 롤아웃 기록(`kubernetes.io/change-cause`), 도구 설정 등 긴 값도 들어간다

```bash
kubectl get pod --show-labels
kubectl get pod -l app=web                  # 라벨로 고르기
kubectl get pod -l 'app in (web, api)'      # 여러 값 중 하나
```

```text
NAME                 READY   STATUS    RESTARTS   AGE   LABELS
web-c4b45475-hwwgj   1/1     Running   0          4s    app=web,pod-template-hash=c4b45475
web-c4b45475-lknfd   1/1     Running   0          4s    app=web,pod-template-hash=c4b45475
web-c4b45475-tx5ll   1/1     Running   0          4s    app=web,pod-template-hash=c4b45475
```

`pod-template-hash` 는 레플리카셋이 붙인 라벨이다(4편).

이번엔 파드 하나에서 `app` 라벨을 떼 본다. 라벨 이름 뒤에 `-` 를 붙이면 뗀다. 파드 이름은 첫 번째 것을 자동으로 고른다.

```bash
P=$(kubectl get pod -l app=web -o name | head -1)   # 첫 번째 web 파드 이름
kubectl label $P app-
kubectl get pod --show-labels                       # 몇 초 뒤
```

```text
pod/web-c4b45475-hwwgj unlabeled

NAME                 READY   STATUS    RESTARTS   AGE   LABELS
web-c4b45475-4q446   1/1     Running   0          3s    app=web,pod-template-hash=c4b45475   ← 새로 생김
web-c4b45475-hwwgj   1/1     Running   0          7s    pod-template-hash=c4b45475            ← 라벨 뗀 파드
web-c4b45475-lknfd   1/1     Running   0          7s    app=web,pod-template-hash=c4b45475
web-c4b45475-tx5ll   1/1     Running   0          7s    app=web,pod-template-hash=c4b45475
```

파드가 4개가 됐다. 디플로이먼트는 `app=web` 라벨로 자기 파드를 세는데, 라벨 뗀 파드는 **자기 것으로 안 세서** 3개를 맞추려고 하나를 더 만들었다. 라벨 뗀 파드는 주인 없이 남는다.

> 문제 있는 파드를 서비스에서 빼서 따로 들여다볼 때 일부러 쓰는 방법이기도 하다. 주인이 없으니 다 본 뒤에는 직접 지워야 한다. `app` 라벨이 없는 파드만 고르려면 `kubectl get pod -l '!app'` 이다.
{: .prompt-tip }

## 7. 이 흐름을 알 때 쓸모 있는 명령

| 하고 싶은 것 | 명령 |
|---|---|
| 저장하지 않고 검사만 | `kubectl apply -f x.yaml --dry-run=server` |
| 지금 클러스터와 무엇이 다른지 | `kubectl diff -f x.yaml` |
| kubectl 이 실제로 보내는 요청 | 아무 명령 뒤에 `-v=6` (더 자세히는 `-v=8`) |
| 단계별로 누가 무엇을 했나 | `kubectl get events --sort-by=.lastTimestamp` |
| 상태가 바뀌는 걸 지켜보기 | `kubectl get pod -w` |

`kubectl diff` 는 apply 하기 전에 꼭 쳐 볼 만하다. `web.yaml` 의 이미지를 `nginx:1.28` 로 고친 뒤(아직 apply 는 하지 않는다) 쳐 보면 이렇게 나온다. `-` 는 지금 클러스터, `+` 는 apply 하면 바뀔 값이다.

```bash
kubectl diff -f web.yaml
```

```diff
-  generation: 2
+  generation: 3
-  replicas: 3
+  replicas: 2
-      - image: nginx:1.27
+      - image: nginx:1.28
```

이미지만 고쳤는데 `replicas: 3 → 2` 도 나온다. 앞에서 `kubectl scale` 로 3개로 늘렸지만 **파일에는 여전히 2 라고 적혀 있기 때문**이다. 이대로 apply 하면 2개로 돌아간다. 손으로 바꾼 것과 파일이 어긋난 걸 apply 전에 잡아 주는 게 diff 의 쓸모다. 확인했으면 이미지를 다시 `nginx:1.27` 로 돌려 둔다.

## 8. 실습 치우기

디플로이먼트를 지우면 레플리카셋 · 파드도 같이 지워진다. 다만 6장에서 라벨을 뗀 파드는 주인이 없어서 남으니 따로 지운다. 마지막으로 네임스페이스를 원래대로 돌리고 `lab` 을 통째로 지운다.

```bash
kubectl delete -f web.yaml
kubectl delete pod -l '!app'                                  # 라벨 뗀 파드
kubectl config set-context --current --namespace=default      # 기본 네임스페이스로 돌아가기
kubectl delete namespace lab
```

```text
deployment.apps "web" deleted
pod "web-c4b45475-hwwgj" deleted
Context "default" modified.
namespace "lab" deleted
```

`kubectl get namespace lab` 을 쳐서 `NotFound` 가 나오면 깨끗이 치운 것이다. 사실 `delete namespace lab` 하나로 그 안의 것은 다 지워지지만, 무엇이 남아 있었는지 알고 지우는 습관을 들이려고 하나씩 지웠다.

## 9. 정리

- `kubectl apply` 는 **API 서버에 원하는 상태를 저장**하는 데서 끝난다. `201 Created` 는 파드가 떴다는 뜻이 아니다
- 그 뒤는 컨트롤러 → 스케줄러 → kubelet 이 **각자 API 서버를 지켜보며** 이어서 한다
- 막혔을 때는 "어느 단계에서 멈췄나"로 본다. NODE 가 비었으면 스케줄러, 적혔는데 안 뜨면 kubelet
- `spec` 은 원하는 것, `status` 는 실제. 컨트롤러는 둘이 같아질 때까지 계속 맞춘다
- 리소스는 라벨로 서로를 찾고, `ownerReferences` 로 주인을 안다

다음 3편에서는 ⑤ 단계를 자세히 본다. kubelet 이 띄운 파드가 **어떤 상태를 거치고, 언제 다시 띄워지고, 어떻게 끝나는지**다.

{% include series.html %}
