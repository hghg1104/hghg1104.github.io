---
title: "쿠버네티스 심화 2 — 컨트롤러 안쪽: 디플로이먼트가 레플리카셋을 다루는 법 · ownerReference · 가비지 컬렉션"
date: 2026-12-03 12:10:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, controller, deployment, replicaset, ownerreference, garbage-collection, rollout]
toc: true
series: 쿠버네티스 심화
series_order: 2
image:
  path: /assets/img/posts/k8s-advanced-controllers-gc.svg
  alt: 디플로이먼트가 판마다 레플리카셋을 만들고, 레플리카셋이 파드를 만든다. 파드와 레플리카셋은 ownerReferences 로 주인을 가리키고, 주인을 지우면 가비지 컬렉터가 background · foreground · orphan 세 방식 중 하나로 아래를 정리한다
---

[기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %})에서 "디플로이먼트는 레플리카셋을 만들고, 레플리카셋이 파드를 만든다"고 했다. 이번 편은 그 한 줄을 뜯어 본다.

- 레플리카셋 이름 끝의 `5b4c4dd9` 같은 글자는 어디서 오나
- 컨트롤러는 "이 파드가 내 것"이라는 걸 무엇으로 아나
- 롤링 업데이트 중에 두 레플리카셋의 숫자는 정확히 어떤 순서로 바뀌나
- 디플로이먼트를 지우면 아래 파드는 누가, 어떤 순서로 지우나

모두 K3s 1.32 에서 직접 돌려 본 결과다.

## 0. 따라 하기 전에

> [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 에서 그대로 따라 할 수 있다. 명령은 sudo 없이 `kubectl` 로 친다(1편 ②).
> 디플로이먼트 · 레플리카셋이 무엇인지는 [기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %}), 롤아웃 · 롤백 명령은 [실습 1편]({% post_url 2026-11-30-k8s-lab-rollout-and-jobs %})을 먼저 보면 좋다.
> 이번 편 실습은 모두 **`lab` 네임스페이스** 안에서 하고, 끝(10장)에서 네임스페이스째 지운다.
{: .prompt-info }

실습용 네임스페이스를 만들고, 앞으로 치는 명령이 모두 그 안에서 돌게 한다.

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab
```

```text
namespace/lab created
Context "default" modified.
```

YAML 파일을 둘 폴더도 만든다.

```bash
mkdir -p ~/k8s-lab/adv02 && cd ~/k8s-lab/adv02
```

> 파드 · 레플리카셋 이름 끝의 글자(`5b4c4dd9`, `8njzz` 같은 것)와 `uid` 는 내 화면과 다르다. 모양만 같으면 된다.
{: .prompt-tip }

## 1. 컨트롤러는 무엇을 되풀이하나

![왼쪽: 디플로이먼트 web 아래 새 레플리카셋(파드 3개)과 옛 레플리카셋(0개)이 있고, 파드와 레플리카셋은 ownerReferences 로 위를 가리킨다. 오른쪽: 주인을 지울 때 background 는 주인을 먼저 지우고 아래를 나중에, foreground 는 아래를 먼저 지우고 주인을 나중에, orphan 은 아래를 남겨 둔다](/assets/img/posts/k8s-advanced-controllers-gc.svg){: w="960" h="504" }
_위로는 ownerReferences 로 주인을 가리키고, 주인이 지워지면 가비지 컬렉터가 아래를 정리한다_

컨트롤러는 모두 같은 일을 끝없이 되풀이한다. 이걸 **조정(reconcile) 루프**라고 부른다.

1. **원하는 상태**를 읽는다. 레플리카셋이면 `spec.replicas: 3` 이다
2. **지금 상태**를 센다. 내 셀렉터(`app=web`)에 맞고 **내가 주인인** 파드가 몇 개인지 센다
3. 다르면 만들거나 지운다. 그리고 1로 돌아간다

여기서 짚을 점이 셋 있다.

- **API 서버에 매번 묻지 않는다.** 컨트롤러는 시작할 때 목록을 한 번 받고, 그 뒤로는 바뀐 것만 watch 로 받아 자기 메모리(인포머 캐시)에 들고 있다. 2번의 "센다"는 이 캐시를 세는 것이다. watch 와 캐시는 [심화 1편]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %})에서 자세히 본다.
- **캐시는 조금 늦는다.** 레플리카셋이 파드 2개를 만들라고 API 서버에 보낸 직후에는 캐시에 아직 새 파드가 없다. 그대로 다시 세면 "아직 1개뿐이네" 하고 2개를 또 만든다. 그래서 컨트롤러는 "방금 2개 만들라고 했으니 2개가 들어올 때까지 기다린다"는 메모를 따로 둔다. 코드에서는 이걸 **expectations** 라고 부른다.
- **"내 것"은 셀렉터만으로 정하지 않는다.** 파드의 `metadata.ownerReferences` 에 주인 이름과 `uid` 가 적혀 있어야 내 것이다. 셀렉터에는 맞지만 주인이 없는 파드는 **입양**하고, 내 것이었는데 셀렉터에서 빠진 파드는 **놓아준다**. 6장과 7장에서 직접 해 본다.

## 2. 디플로이먼트를 만들고 세 층을 본다

롤링 업데이트를 천천히 보기 위해 `maxSurge: 1`, `maxUnavailable: 0` 을 적는다. 옛 레플리카셋을 몇 개까지 남길지(`revisionHistoryLimit`)도 2로 줄여 둔다. 기본값은 10이다.

`web.yaml` 을 만든다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  revisionHistoryLimit: 2
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
```

```bash
kubectl apply -f web.yaml
kubectl rollout status deploy/web
```

```text
deployment.apps/web created
Waiting for deployment "web" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "web" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "web" rollout to finish: 2 of 3 updated replicas are available...
deployment "web" successfully rolled out
```

이제 세 층을 라벨과 함께 본다.

```bash
kubectl get deploy,rs,pod --show-labels
```

```text
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE   LABELS
deployment.apps/web   3/3     3            3           2s    <none>

NAME                           DESIRED   CURRENT   READY   AGE   LABELS
replicaset.apps/web-5b4c4dd9   3         3         3       2s    app=web,pod-template-hash=5b4c4dd9

NAME                     READY   STATUS    RESTARTS   AGE   LABELS
pod/web-5b4c4dd9-8njzz   1/1     Running   0          3s    app=web,pod-template-hash=5b4c4dd9
pod/web-5b4c4dd9-nbnwq   1/1     Running   0          3s    app=web,pod-template-hash=5b4c4dd9
pod/web-5b4c4dd9-q49ks   1/1     Running   0          3s    app=web,pod-template-hash=5b4c4dd9
```

이렇게 디플로이먼트 1개, 레플리카셋 1개, 파드 3개가 나오면 맞다. 내가 적지 않은 라벨 `pod-template-hash` 가 레플리카셋과 파드에 붙어 있다.

### 이름은 이렇게 만들어진다

- **레플리카셋 이름** = 디플로이먼트 이름 + `-` + **파드 틀(template)의 해시**. 디플로이먼트 컨트롤러가 `spec.template` 내용으로 해시를 계산해서 붙인다. 그래서 **틀이 같으면 해시도 같다.** 5장에서 이게 쓸모 있다.
- **파드 이름** = 레플리카셋 이름 + `-` + 무작위 5글자. 이건 API 서버가 `generateName` 으로 붙인다.

디플로이먼트는 같은 해시를 레플리카셋의 셀렉터에도 넣는다. 레플리카셋 셀렉터를 보면 확인할 수 있다.

```bash
kubectl get rs -l app=web -o jsonpath='{.items[0].spec.selector.matchLabels}'; echo
```

```text
{"app":"web","pod-template-hash":"5b4c4dd9"}
```

내가 적은 셀렉터는 `app=web` 하나다. 그런데 레플리카셋은 `app=web` **이면서** 해시가 같은 파드만 센다. 그래서 롤링 업데이트 중에 옛 판과 새 판 레플리카셋이 서로의 파드를 세지 않는다.

> 레플리카셋 이름의 해시 길이는 8글자일 때도, 10글자일 때도 있다. 숫자를 글자로 바꾸는 방식 때문에 길이가 달라질 뿐 뜻은 같다.
{: .prompt-tip }

## 3. ownerReferences 를 따라 올라간다

파드 하나를 골라 주인을 본다. 이름 대신 라벨로 고르면 그대로 따라 칠 수 있다.

```bash
kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.ownerReferences}'; echo
```

```text
[{"apiVersion":"apps/v1","blockOwnerDeletion":true,"controller":true,"kind":"ReplicaSet","name":"web-5b4c4dd9","uid":"1f7cf2d7-ab55-427c-9c8b-4045a70d2cc9"}]
```

한 층 위, 레플리카셋의 주인을 본다.

```bash
kubectl get rs -l app=web -o jsonpath='{.items[0].metadata.ownerReferences}'; echo
```

```text
[{"apiVersion":"apps/v1","blockOwnerDeletion":true,"controller":true,"kind":"Deployment","name":"web","uid":"39315941-0a0f-4677-97ed-a8f92da6b2ce"}]
```

마지막으로 디플로이먼트의 `uid` 가 위 값과 같은지 본다.

```bash
kubectl get deploy web -o jsonpath='{.metadata.uid}'; echo
```

```text
39315941-0a0f-4677-97ed-a8f92da6b2ce
```

두 값이 같으면 맞다. 파드 → 레플리카셋 → 디플로이먼트로 줄이 이어져 있다. 각 칸의 뜻은 이렇다.

| 칸 | 뜻 |
|---|---|
| `kind` · `name` | 주인이 누구인지(사람이 읽기 좋게) |
| `uid` | 주인을 진짜로 가리키는 값. **이름이 같아도 uid 가 다르면 다른 주인이다** |
| `controller: true` | 이 주인이 나를 **관리하는** 컨트롤러다. 주인은 여럿일 수 있지만 `controller: true` 는 하나만 |
| `blockOwnerDeletion: true` | foreground 로 주인을 지울 때, 내가 먼저 지워질 때까지 주인이 지워지지 않게 막는다(8장) |

> 지운 파드가 자꾸 되살아나면 이 줄을 따라 올라가면 된다. 맨 위에 있는 것을 지우거나 고쳐야 멈춘다.
{: .prompt-tip }

## 4. 롤링 업데이트를 레플리카셋 눈으로 본다

**창(터미널)을 하나 더 열어** 레플리카셋을 먼저 지켜본다. 새 창도 같은 kubeconfig 를 쓰니 `lab` 네임스페이스로 그대로 잡혀 있다.

```bash
# 두 번째 창
kubectl get rs -l app=web -w
```

`-w` 는 바뀔 때마다 한 줄씩 새로 찍는다. 나중에 Ctrl+C 로 멈춘다.

**첫 번째 창**에서 이미지를 바꾼다.

```bash
kubectl set image deploy/web nginx=nginx:1.28
kubectl rollout status deploy/web
```

```text
deployment.apps/web image updated
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

두 번째 창에는 이렇게 찍힌다. 같은 줄이 두 번씩 찍힌 것은 빼고, 읽기 쉽게 번호를 붙였다.

```text
NAME             DESIRED   CURRENT   READY   AGE
web-5b4c4dd9     3         3         3       9s     ① 처음 상태
web-6f69546cbd   1         0         0       0s     ② 새 판 레플리카셋을 1개로 만든다 (3+1=4, maxSurge 1)
web-6f69546cbd   1         1         1       1s     ③ 새 파드 1개가 Ready
web-5b4c4dd9     2         3         3       12s    ④ 그제야 옛 판을 2개로 줄인다 (maxUnavailable 0)
web-6f69546cbd   2         1         1       1s     ⑤ 새 판을 2개로
web-5b4c4dd9     2         2         2       12s
web-6f69546cbd   2         2         2       2s     ⑥ 새 파드 2개째 Ready
web-5b4c4dd9     1         2         2       13s    ⑦ 옛 판 1개로
web-6f69546cbd   3         2         2       2s     ⑧ 새 판 3개로
web-5b4c4dd9     1         1         1       13s
web-6f69546cbd   3         3         3       3s     ⑨ 새 파드 3개 Ready
web-5b4c4dd9     0         1         1       14s    ⑩ 옛 판 0개로
web-5b4c4dd9     0         0         0       14s
```

`DESIRED` 가 바뀌는 쪽을 보면 된다. 디플로이먼트 컨트롤러가 하는 일은 **두 레플리카셋의 `replicas` 숫자를 바꾸는 것뿐**이다. 파드를 직접 만들거나 지우는 건 각 레플리카셋이 한다.

규칙은 두 줄이다.

- **전체 파드 수는 `replicas + maxSurge` = 4 를 넘지 않는다.** 그래서 ②에서 새 판을 1개만 늘린다
- **Ready 파드 수는 `replicas - maxUnavailable` = 3 아래로 내려가지 않는다.** 그래서 ③에서 새 파드가 Ready 가 된 **다음에야** ④에서 옛 판을 줄인다

> `maxUnavailable: 0` 인데 readinessProbe 가 없으면, 컨테이너가 뜨자마자 Ready 로 친다. 앱이 아직 요청을 못 받아도 옛 파드가 지워진다. 실제 서비스에는 readinessProbe 를 꼭 넣자([기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})).
{: .prompt-warning }

두 번째 창은 Ctrl+C 로 멈춘다.

## 5. 옛 레플리카셋은 왜 0개로 남아 있나

옛 판 레플리카셋 `web-5b4c4dd9` 는 지워지지 않고 `DESIRED 0` 으로 남는다. **롤백할 때 다시 쓰려고** 남겨 두는 것이다. 몇 개까지 남길지는 `revisionHistoryLimit` 이 정한다. 2로 해 뒀으니 이미지를 두 번 더 바꿔 본다.

```bash
kubectl set image deploy/web nginx=nginx:1.27-alpine
kubectl rollout status deploy/web
kubectl set image deploy/web nginx=nginx:1.28-alpine
kubectl rollout status deploy/web
kubectl get rs -l app=web
```

```text
NAME             DESIRED   CURRENT   READY   AGE
web-6f69546cbd   0         0         0       26s
web-85db975789   0         0         0       15s
web-f77d779d     3         3         3       7s
```

판은 4개를 만들었는데 레플리카셋은 3개다. 지금 쓰는 것 1개와 옛 판 2개만 남고, **가장 오래된 1판(`web-5b4c4dd9`)은 지워졌다.** 기록에서도 사라진다.

```bash
kubectl rollout history deploy/web
```

```text
deployment.apps/web
REVISION  CHANGE-CAUSE
2         <none>
3         <none>
4         <none>
```

이제 2판(nginx:1.28)으로 돌아가 본다.

```bash
kubectl rollout undo deploy/web --to-revision=2
kubectl rollout status deploy/web
kubectl get rs -l app=web -o custom-columns='NAME:.metadata.name,DESIRED:.spec.replicas,REVISION:.metadata.annotations.deployment\.kubernetes\.io/revision,IMAGE:.spec.template.spec.containers[0].image'
```

```text
NAME             DESIRED   REVISION   IMAGE
web-6f69546cbd   3         5          nginx:1.28
web-85db975789   0         3          nginx:1.27-alpine
web-f77d779d     0         4          nginx:1.28-alpine
```

두 가지를 보면 된다.

- **새 레플리카셋을 만들지 않았다.** 2판 때 쓰던 `web-6f69546cbd` 를 다시 3개로 키웠다. 2장에서 본 대로 틀이 같으면 해시가 같고, 이름이 같은 레플리카셋이 이미 있으니 그걸 다시 쓴 것이다.
- **판 번호는 2가 아니라 5가 됐다.** 롤백도 "새 판"으로 친다. 그래서 `rollout history` 에서 2는 사라지고 5가 생긴다.

```bash
kubectl rollout history deploy/web
```

```text
deployment.apps/web
REVISION  CHANGE-CAUSE
3         <none>
4         <none>
5         <none>
```

> `revisionHistoryLimit: 0` 으로 두면 옛 레플리카셋이 바로 지워져서 `rollout undo` 를 쓸 수 없다. 레플리카셋이 너무 많이 쌓여 거슬리면 0이 아니라 3~5 정도로 줄이자.
{: .prompt-warning }

## 6. 라벨을 바꾸면 파드가 풀려난다

레플리카셋은 "셀렉터에 맞는 파드"를 센다. 그러면 파드의 라벨을 바꿔 셀렉터에서 빼면 어떻게 될까. 문제가 생긴 파드를 **지우지 않고 따로 떼어 들여다볼 때** 쓰는 방법이다.

파드 이름 하나를 변수에 담아 둔다.

```bash
P=$(kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.name}')
echo $P
```

```text
web-6f69546cbd-q5dhb
```

이 파드의 `app` 라벨을 `debug` 로 바꾼다.

```bash
kubectl label pod $P app=debug --overwrite
kubectl get pod -L app
```

```text
pod/web-6f69546cbd-q5dhb labeled
NAME                   READY   STATUS    RESTARTS   AGE   APP
web-6f69546cbd-q5dhb   1/1     Running   0          13s   debug
web-6f69546cbd-s5h2f   1/1     Running   0          12s   web
web-6f69546cbd-sdfqx   1/1     Running   0          3s    web
web-6f69546cbd-vbj9r   1/1     Running   0          11s   web
```

파드가 4개가 됐다. `app=web` 인 파드가 2개로 줄자 레플리카셋이 새 파드(`sdfqx`, 3초)를 하나 더 만들었다. 라벨을 바꾼 파드는 지워지지 않고 그대로 돈다. 주인도 확인해 본다.

```bash
kubectl get pod $P -o jsonpath='{.metadata.ownerReferences}'; echo
```

아무것도 안 나오고 빈 줄만 찍히면 맞다. 레플리카셋이 이 파드의 `ownerReferences` 에서 자기를 지우고 **놓아줬다.** 이제 이 파드는 아무도 관리하지 않는다. 서비스 셀렉터(`app=web`)에서도 빠지니 손님 요청도 안 온다. 마음껏 `exec` 로 들어가 보면 된다.

다시 `app=web` 으로 돌려놓으면 어떻게 될까.

```bash
kubectl label pod $P app=web --overwrite
kubectl get pod -L app
```

```text
pod/web-6f69546cbd-q5dhb labeled
NAME                   READY   STATUS    RESTARTS   AGE   APP
web-6f69546cbd-q5dhb   1/1     Running   0          16s   web
web-6f69546cbd-s5h2f   1/1     Running   0          15s   web
web-6f69546cbd-vbj9r   1/1     Running   0          14s   web
```

다시 3개다. 레플리카셋이 돌아온 파드를 **입양**했고, 4개가 되자 하나(방금 만든 `sdfqx`)를 지웠다. 레플리카셋이 넘치는 파드를 지울 때는 대체로 **가장 최근에 만든 것**부터 지운다.

```bash
kubectl get pod $P -o jsonpath='{.metadata.ownerReferences[0].name}'; echo
```

```text
web-6f69546cbd
```

주인이 다시 적혔으면 맞다.

## 7. 고아 만들기와 입양

이번에는 반대로 **주인만 지우고 파드는 남겨** 본다. 디플로이먼트 아래 레플리카셋으로 하면 디플로이먼트가 레플리카셋을 바로 다시 만들어 버린다. 그래서 디플로이먼트 없이 레플리카셋만 하나 따로 만든다.

이 파드는 일부러 `sleep` 만 하는 busybox 로 만든다. `sleep` 은 종료 신호를 무시해서, 지울 때 `terminationGracePeriodSeconds`(15초)를 꽉 채우고 꺼진다. 8장에서 지우는 순서를 눈으로 보기 위해서다.

`cache.yaml` 을 만든다.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: cache
spec:
  replicas: 2
  selector:
    matchLabels:
      app: cache
  template:
    metadata:
      labels:
        app: cache
    spec:
      terminationGracePeriodSeconds: 15
      containers:
      - name: sleeper
        image: busybox:1.36
        command: ["sleep", "3600"]
        resources:
          requests:
            cpu: 10m
            memory: 8Mi
```

```bash
kubectl apply -f cache.yaml
kubectl get pod -l app=cache
```

```text
replicaset.apps/cache created
NAME          READY   STATUS    RESTARTS   AGE
cache-rzk6f   1/1     Running   0          1s
cache-vrjmg   1/1     Running   0          1s
```

두 파드가 `Running` 이 될 때까지 몇 초 기다린다. 이제 레플리카셋만 지운다. `--cascade=orphan` 이 "아래는 남겨 두라"는 뜻이다.

```bash
kubectl delete rs cache --cascade=orphan
kubectl get rs cache
kubectl get pod -l app=cache
kubectl get pod -l app=cache -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name
```

```text
replicaset.apps "cache" deleted
Error from server (NotFound): replicasets.apps "cache" not found
NAME          READY   STATUS    RESTARTS   AGE
cache-rzk6f   1/1     Running   0          2s
cache-vrjmg   1/1     Running   0          2s
NAME          OWNER
cache-rzk6f   <none>
cache-vrjmg   <none>
```

레플리카셋은 없는데 파드는 `Running` 그대로이고 주인이 `<none>` 이다. 이런 파드를 **고아(orphan)**라고 부른다. 가비지 컬렉터가 파드의 `ownerReferences` 에서 지워진 주인을 빼 주고 끝낸다.

같은 파일로 레플리카셋을 다시 만든다.

```bash
kubectl apply -f cache.yaml
kubectl get pod -l app=cache -o custom-columns=NAME:.metadata.name,KIND:.metadata.ownerReferences[0].kind,OWNER:.metadata.ownerReferences[0].name
```

```text
replicaset.apps/cache created
NAME          KIND         OWNER
cache-rzk6f   ReplicaSet   cache
cache-vrjmg   ReplicaSet   cache
```

**파드 이름이 그대로**이면 맞다. 새 레플리카셋은 파드를 새로 만들지 않았다. 셀렉터(`app=cache`)에 맞고 주인 없는 파드 2개를 찾아 입양했고, 이미 2개라 할 일이 없다.

> 이름이 같은 `cache` 지만 새로 만든 레플리카셋은 `uid` 가 다른 **다른 객체**다. 그래서 고아가 된 파드의 `ownerReferences` 에 옛 uid 를 남겨 두면 안 되고, 가비지 컬렉터가 지워 주는 것이다.
{: .prompt-info }

> 실제로 쓰는 곳: 레플리카셋 · 스테이트풀셋의 셀렉터처럼 **바꿀 수 없는 칸**을 고쳐야 할 때 쓴다. `--cascade=orphan` 으로 주인만 지우고 고친 YAML 로 다시 만들면, 파드를 끄지 않고 새 주인에게 넘길 수 있다. 다만 새 셀렉터에도 맞는 파드여야 입양된다.
{: .prompt-tip }

## 8. 지우는 순서: background 와 foreground

주인을 지울 때 아래(자식)를 어떻게 할지는 세 가지다. `kubectl delete` 의 `--cascade` 로 고른다.

| `--cascade=` | 순서 | 주인이 사라지는 때 |
|---|---|---|
| `background` (기본값) | 주인을 바로 지우고, 자식은 가비지 컬렉터가 뒤에서 지운다 | 바로 |
| `foreground` | 자식부터 지우고, 다 지워진 뒤에 주인을 지운다 | 자식이 다 사라진 뒤 |
| `orphan` | 주인만 지우고 자식은 남긴다(7장) | 바로 |

### foreground

7장의 `cache` 가 아직 파드 2개를 들고 있다. foreground 로 지운다. `--wait=false` 는 kubectl 이 다 지워질 때까지 기다리지 말고 바로 돌아오라는 뜻이다. 중간 모습을 보려고 붙인다.

```bash
kubectl delete rs cache --cascade=foreground --wait=false
kubectl get rs cache -o jsonpath='{.metadata.deletionTimestamp}{"  "}{.metadata.finalizers}{"\n"}'
kubectl get rs cache
kubectl get pod -l app=cache
```

```text
replicaset.apps "cache" deleted
2026-12-03T04:11:27Z  ["foregroundDeletion"]
NAME    DESIRED   CURRENT   READY   AGE
cache   2         0         0       10s
NAME          READY   STATUS        RESTARTS   AGE
cache-rzk6f   1/1     Terminating   0          13s
cache-vrjmg   1/1     Terminating   0          13s
```

"deleted" 라고 나왔는데 레플리카셋이 **아직 있다.** 두 가지가 붙어 있기 때문이다.

- `deletionTimestamp`: "지우는 중"이라는 표시. 이게 붙으면 새로 고칠 수 없고 사라지기만 기다린다
- `finalizers: ["foregroundDeletion"]`: 이 표시가 남아 있는 동안 API 서버는 객체를 정말로 지우지 않는다. 가비지 컬렉터가 자식(`blockOwnerDeletion: true` 인 것)을 다 지운 뒤에 이 표시를 떼어 준다

파드가 15초 동안 `Terminating` 으로 있다가 사라지면, 그때 레플리카셋도 사라진다. 15초쯤 뒤에 다시 본다.

```bash
kubectl get rs cache
```

```text
Error from server (NotFound): replicasets.apps "cache" not found
```

직접 재 보니 약 14초 뒤에 사라졌다. 파드가 꺼지는 시간과 같다.

### background

다시 만들고, 파드 2개가 `Running` 이 될 때까지 몇 초 기다린 뒤 이번에는 그냥 지운다.

```bash
kubectl apply -f cache.yaml
kubectl get pod -l app=cache
```

```bash
kubectl delete rs cache --wait=false
kubectl get rs cache
kubectl get pod -l app=cache -o custom-columns=NAME:.metadata.name,OWNER:.metadata.ownerReferences[0].name
kubectl get pod -l app=cache
```

```text
replicaset.apps "cache" deleted
Error from server (NotFound): replicasets.apps "cache" not found
NAME          OWNER
cache-28n5g   cache
cache-pl499   cache
NAME          READY   STATUS        RESTARTS   AGE
cache-28n5g   1/1     Terminating   0          4s
cache-pl499   1/1     Terminating   0          4s
```

이번에는 레플리카셋이 **바로 없다.** 파드는 아직 `Terminating` 이고, 주인 칸에는 이미 없는 `cache` 가 적혀 있다. 가비지 컬렉터가 "주인이 사라진 자식"을 찾아 지우는 중이다. 15초쯤 지나면 파드도 사라진다.

> 어느 쪽이든 결국 다 지워진다. 차이는 **"주인이 사라졌다 = 아래도 다 정리됐다"고 믿어도 되느냐**다. 스크립트에서 디플로이먼트를 지우고 바로 같은 이름으로 다시 만들 때, background 면 옛 파드가 잠깐 같이 떠 있을 수 있다. 다 정리된 뒤에 넘어가야 하면 `--cascade=foreground` 를 쓰고, `--wait=false` 없이 kubectl 이 기다리게 둔다.
{: .prompt-tip }

## 9. 처음에 헷갈렸던 것

- **"디플로이먼트가 파드를 만든다"는 반만 맞다.** 디플로이먼트 컨트롤러는 레플리카셋의 숫자만 바꾼다. 파드를 만드는 건 레플리카셋 컨트롤러다. 그래서 파드가 안 생기면 `kubectl describe rs` 의 이벤트를 봐야 한다. `describe deploy` 에는 "레플리카셋을 몇 개로 바꿨다"만 나온다.
- **롤백하면 판 번호가 거꾸로 가지 않는다.** 옛 레플리카셋을 다시 쓰지만 판 번호는 새로 붙는다(5장의 2 → 5).
- **"deleted" 가 찍혔다고 사라진 게 아니다.** finalizer 가 남아 있으면 `deletionTimestamp` 만 붙은 채로 계속 보인다. 네임스페이스가 `Terminating` 에서 안 끝날 때도 대부분 이 때문이다. CRD 의 finalizer 는 [기초 10편]({% post_url 2026-12-03-k8s-basics-crd-operator %})에서 다뤘다.
- **셀렉터에 맞는다고 다 내 것이 아니다.** 다른 컨트롤러가 이미 주인(`controller: true`)인 파드는 입양하지 않는다. 입양은 주인 없는 파드만 한다.

## 10. 정리

먼저 기본 네임스페이스로 돌아온 뒤, `lab` 네임스페이스를 통째로 지운다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

네임스페이스를 지우는 것도 결국 같은 가비지 컬렉션이다. 안의 디플로이먼트 → 레플리카셋 → 파드가 줄줄이 지워진다. 몇십 초 걸릴 수 있다.

```bash
kubectl get namespace lab
```

```text
Error from server (NotFound): namespaces "lab" not found
```

이렇게 나오면 깨끗이 정리된 것이다. YAML 파일은 다시 쓸 일이 없으면 `rm -r ~/k8s-lab/adv02` 로 지운다.

정리하면 이렇다.

- 컨트롤러는 **셀렉터 + ownerReferences** 로 "내 파드"를 세고, 모자라면 만들고 넘치면 지운다
- 디플로이먼트는 **파드 틀 해시**로 판마다 레플리카셋을 따로 두고, 롤링 업데이트는 두 레플리카셋의 숫자를 `maxSurge` · `maxUnavailable` 안에서 번갈아 바꾸는 일이다
- 주인을 지우면 가비지 컬렉터가 `ownerReferences` 를 거꾸로 따라 자식을 지운다. 순서는 background · foreground · orphan 중에서 고른다

다음 3편에서는 레플리카셋이 만든 파드가 **노드 위에서 실제로 컨테이너가 되는 과정**을 본다. kubelet · CRI · containerd · pause 컨테이너 이야기다.

{% include series.html %}
