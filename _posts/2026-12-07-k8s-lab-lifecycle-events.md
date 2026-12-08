---
title: "쿠버네티스 실습 2 — apply 부터 delete 까지: 누가 무엇을 하는지 이벤트로 따라가기"
date: 2026-12-07 16:45:00 +0900
categories: [쿠버네티스, 실습]
tags: [kubernetes, k3s, deployment, replicaset, scheduler, kubelet, events, lifecycle, kubectl]
toc: true
series: 쿠버네티스 실습
series_order: 2
image:
  path: /assets/img/posts/k8s-lab-lifecycle-events.svg
  alt: kubectl 이 보낸 YAML 을 API 서버가 장부에 적고, 디플로이먼트 컨트롤러가 레플리카셋을, 레플리카셋 컨트롤러가 파드를 만들고, 스케줄러가 노드를 고르고, kubelet 이 컨테이너를 띄운 뒤, readiness 를 통과하면 서비스가 트래픽을 보내는 순서. 각 단계 아래에 이벤트 이름이 적혀 있다
---

디플로이먼트를 하나 만들면 파드가 뜬다. 그 사이에 실제로는 **부품 다섯 개가 차례로 일**을 한다. 글로 읽으면 그럴듯한데 눈에 안 보여서 잘 안 남는다.

그런데 쿠버네티스는 부품이 일할 때마다 **"누가, 무엇을 했다"를 이벤트로 남긴다.** 이번 실습은 이 이벤트 하나만 보면서 디플로이먼트의 한평생(만들기 → 고장 → 버전 바꾸기 → 지우기)을 따라간다.

> 바탕 글: [기초 2편 apply 하면 일어나는 일]({% post_url 2026-11-30-k8s-basics-apply-flow %}) · [기초 4편 워크로드]({% post_url 2026-11-30-k8s-basics-workloads %}) · [심화 2편 컨트롤러]({% post_url 2026-12-03-k8s-advanced-controllers-gc %}).
> 안 읽었어도 따라 할 수 있게 썼다. 아래 출력은 전부 K3s 1.32 클러스터에서 실제로 돌린 결과다.
{: .prompt-info }

![apply 부터 Running 까지 누가 무엇을 하는지와 이벤트 이름](/assets/img/posts/k8s-lab-lifecycle-events.svg){: w="960" h="504" }
_이벤트의 "누가" 칸을 순서대로 읽으면 이 그림이 된다_

## 0. 준비

- 쿠버네티스 1.32 (K3s), 노드 1대. [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s 설치 그대로면 되고, sudo 없이 `kubectl` 이 되는 상태를 기준으로 쓴다
- 모든 명령에 `-n lab` 을 붙인다. 실습용 네임스페이스 `lab` 안에서만 놀고, 끝에 통째로 지운다

### 네임스페이스 만들기

```bash
kubectl create ns lab
```

```
namespace/lab created
```

### YAML 저장

아래를 `web.yaml` 로 저장한다. 파드 3개짜리 디플로이먼트 `web` 과, 그 앞에 서는 서비스 `web` 이다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: nginx
        image: nginx:1.27-alpine
        ports:
        - containerPort: 80
        readinessProbe:          # "손님 받을 준비 됐나" 검사. 2초마다 / 를 열어 본다
          httpGet:
            path: /
            port: 80
          periodSeconds: 2
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
          limits:
            memory: 64Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 80
```

### 터미널을 두 개 띄운다

**터미널 B** 에 아래를 켜 두고 실습 내내 그대로 둔다. 파드가 바뀔 때마다 한 줄씩 찍힌다. 명령은 전부 **터미널 A** 에서 친다.

```bash
# 터미널 B
kubectl get pods -n lab -w --output-watch-events
```

`-w` 는 "계속 지켜보기", `--output-watch-events` 는 줄 앞에 무슨 일인지(ADDED 생김 · MODIFIED 바뀜 · DELETED 사라짐)를 붙여 준다.

## 1. 등장인물

이번 실습에서 볼 것은 이벤트의 **"누가" 칸 하나**다. 거기 찍히는 이름과 하는 일은 이렇다.

| 이벤트에 찍히는 이름 | 정체 | 하는 일 |
|---|---|---|
| (안 찍힘) | API 서버 · etcd | 요청을 검사하고 장부에 적는다 |
| `deployment-controller` | 디플로이먼트 컨트롤러 | 레플리카셋을 만들고 숫자를 조절한다 |
| `replicaset-controller` | 레플리카셋 컨트롤러 | 파드 개수를 맞춘다 |
| `default-scheduler` | 스케줄러 | 파드를 둘 노드를 고른다 |
| `kubelet` | 노드의 kubelet | 컨테이너를 실제로 띄우고 내린다 |

앞의 넷은 컨트롤 플레인에서 돌고, kubelet 만 노드에서 돈다. 이들은 **서로 직접 말하지 않는다.** 모두 API 서버를 지켜보다가(watch) 자기 할 일이 보이면 하고, 결과를 다시 API 서버에 적는다.

## 2. 주문 넣기: apply 는 "POST 한 번"이 전부다

터미널 A 에서 apply 한다. `-v=6` 은 kubectl 이 API 서버에 보내는 요청을 보여 달라는 뜻이다. 그중 `POST` 줄과 결과 줄만 골라 본다.

```bash
kubectl apply -f web.yaml -n lab -v=6 2>&1 | grep -E "POST|created"
```

```
POST https://127.0.0.1:6443/apis/apps/v1/namespaces/lab/deployments?fieldManager=kubectl-client-side-apply&fieldValidation=Strict 201 Created in 2 milliseconds
deployment.apps/web created
POST https://127.0.0.1:6443/api/v1/namespaces/lab/services?fieldManager=kubectl-client-side-apply&fieldValidation=Strict 201 Created in 3 milliseconds
service/web created
```

(실제 줄 앞에는 시각 · 파일 이름 같은 로그 머리가 붙는다. 읽기 쉽게 뺐다.)

**이렇게 나오면 맞다:**

- 디플로이먼트 하나, 서비스 하나에 **POST 가 한 번씩**이다. `201 Created` 는 "장부(etcd)에 적었다"는 뜻이다. 인증 · 권한 · 검사([기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %}))도 이 2밀리초 안에 다 끝났다.
- **kubectl 이 하는 일은 여기서 끝이다.** 파드를 만들라는 요청은 한 번도 안 보냈다. 디플로이먼트는 "이런 파드 3개를 유지해 줘"라는 **요청서**일 뿐이고, 파드는 아래 부품들이 만든다.

## 3. 누가 무엇을 했나: 이벤트 보기

apply 하고 몇 초 뒤, 이벤트를 "누가 · 대상 · 무엇 · 내용" 칸만 뽑아서 본다. 칸을 골라 뽑는 법은 [팁 3편]({% post_url 2026-12-03-k8s-tip-output-fields %})에 있다.

```bash
kubectl get events -n lab --sort-by=.metadata.creationTimestamp \
  -o custom-columns="누가:.reportingComponent,대상:.involvedObject.kind,무엇:.reason,내용:.message"
```

```
누가                    대상         무엇                내용
deployment-controller   Deployment   ScalingReplicaSet   Scaled up replica set web-7d7bf674fd from 0 to 3
replicaset-controller   ReplicaSet   SuccessfulCreate    Created pod: web-7d7bf674fd-965j6
replicaset-controller   ReplicaSet   SuccessfulCreate    Created pod: web-7d7bf674fd-rhflw
replicaset-controller   ReplicaSet   SuccessfulCreate    Created pod: web-7d7bf674fd-zj52n
default-scheduler       Pod          Scheduled           Successfully assigned lab/web-7d7bf674fd-965j6 to <노드>
default-scheduler       Pod          Scheduled           Successfully assigned lab/web-7d7bf674fd-rhflw to <노드>
default-scheduler       Pod          Scheduled           Successfully assigned lab/web-7d7bf674fd-zj52n to <노드>
kubelet                 Pod          Pulled              Container image "nginx:1.27-alpine" already present on machine
kubelet                 Pod          Created             Created container: nginx
kubelet                 Pod          Started             Started container nginx
(kubelet 세 줄이 파드마다 한 번씩, 모두 9줄)
```

> 이 일이 전부 **1초 안에** 일어나서, 실제 화면에서는 같은 초에 생긴 줄끼리 순서가 섞여 나온다. 위는 일이 일어난 순서대로 줄만 맞춘 것이다. `<노드>` 자리에는 내 노드 이름이 나온다.
{: .prompt-tip }

**위에서부터 읽으면 그대로 흐름이다.**

1. **deployment-controller**: "web 디플로이먼트가 새로 생겼네" → 레플리카셋 `web-7d7bf674fd` 를 만들고 숫자를 **0 → 3** 으로 올린다.
2. **replicaset-controller**: "3개여야 하는데 0개네" → 파드 3개를 만든다(`SuccessfulCreate` 세 번). 이때 파드는 **어느 노드에 갈지 아직 모른다.**
3. **default-scheduler**: 노드가 비어 있는 파드를 보고 노드를 골라 적는다(`Scheduled`). 고르는 방법은 [기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %}).
4. **kubelet**: "내 노드에 파드가 배정됐네" → 이미지 확인(`Pulled`) → 컨테이너 만들기(`Created`) → 시작(`Started`). kubelet 이 런타임과 주고받는 속사정은 [심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %}).

`Pulled` 줄에 `already present on machine` 이 나온 건 노드에 이미지가 이미 있어서다. 처음이면 `Pulling` → `Pulled` 두 줄이 나오고 몇 초 더 걸린다.

### 주인 관계도 확인

파드의 주인은 레플리카셋, 레플리카셋의 주인은 디플로이먼트다.

```bash
kubectl get pod -n lab -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
kubectl get rs  -n lab -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
```

```
ReplicaSet/web-7d7bf674fd
Deployment/web
```

이 주인 관계가 7장에서 "지우면 줄줄이 지워지는" 이유가 된다.

## 4. 파드 상태가 바뀌는 순서: 터미널 B

이제 터미널 B 를 보면, apply 한 순간 이렇게 찍혀 있다. 한 파드(`zj52n`)만 골라 보면:

```
EVENT      NAME                   READY   STATUS              RESTARTS   AGE
ADDED      web-7d7bf674fd-zj52n   0/1     Pending             0          0s
MODIFIED   web-7d7bf674fd-zj52n   0/1     Pending             0          0s
MODIFIED   web-7d7bf674fd-zj52n   0/1     ContainerCreating   0          0s
MODIFIED   web-7d7bf674fd-zj52n   0/1     Running             0          1s
MODIFIED   web-7d7bf674fd-zj52n   1/1     Running             0          1s
```

한 줄씩 3장의 이벤트와 짝을 맞추면:

| 터미널 B | 무슨 일 | 3장의 누가 |
|---|---|---|
| `ADDED` Pending | 파드가 장부에 생김. 노드 미정 | replicaset-controller |
| `MODIFIED` Pending | 노드 이름이 적힘. 아직 컨테이너 없음 | default-scheduler |
| `ContainerCreating` | 노드에서 컨테이너 만드는 중 | kubelet |
| `0/1 Running` | 프로세스는 떴지만 **아직 손님은 못 받음** | kubelet |
| `1/1 Running` | readiness 검사 통과. **이제 손님 받음** | kubelet |

`Running` 인데 `0/1` 인 순간이 있다는 게 포인트다. **떠 있는 것과 준비된 것은 다르다.** 이 차이를 가르는 게 YAML 에 넣은 readinessProbe 다([기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})).

## 5. 손님 받기: 서비스 엔드포인트

readiness 를 통과한 파드만 서비스의 엔드포인트 목록에 들어간다.

```bash
kubectl get endpoints web -n lab
```

```
NAME   ENDPOINTS                                   AGE
web    10.42.0.25:80,10.42.0.26:80,10.42.0.27:80   15s
```

**이렇게 나오면 맞다:** 파드 IP 3개가 보인다. 서비스 `web` 으로 들어온 요청은 이 셋 중 하나로 간다([기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %})). 숫자는 클러스터마다 다르다.

여기까지가 **"만들기"** 다. 다음부터는 운영 중에 생기는 일이다.

## 6. 파드 하나를 지워 보기: 레플리카셋이 메운다

일부러 파드 하나를 지운다. 이름은 내 화면의 것으로 바꿔 친다.

```bash
kubectl get pods -n lab                                 # 이름 확인
kubectl delete pod web-7d7bf674fd-965j6 -n lab          # 그중 하나
```

```
pod "web-7d7bf674fd-965j6" deleted
```

4초 뒤:

```bash
kubectl get pods -n lab
```

```
NAME                   READY   STATUS    RESTARTS   AGE
web-7d7bf674fd-lqld9   1/1     Running   0          4s
web-7d7bf674fd-rhflw   1/1     Running   0          2m20s
web-7d7bf674fd-zj52n   1/1     Running   0          2m20s
```

**이렇게 나오면 맞다:** 지운 `965j6` 대신 `lqld9` 가 새로 생겨서(AGE 4s) 다시 3개다. 이벤트를 다시 보면(3장 명령 그대로) 맨 아래에 이 네 부품이 또 한 번 줄지어 있다.

```
kubelet                 Pod          Killing            Stopping container nginx
replicaset-controller   ReplicaSet   SuccessfulCreate   Created pod: web-7d7bf674fd-lqld9
default-scheduler       Pod          Scheduled          Successfully assigned lab/web-7d7bf674fd-lqld9 to <노드>
kubelet                 Pod          Started            Started container nginx
```

나는 "지워"라고만 했고 "새로 만들어"라고는 안 했다. 레플리카셋 컨트롤러가 **"3개여야 하는데 2개네"를 보고 알아서** 메운 것이다. 쿠버네티스가 "스스로 고친다"는 말의 정체가 이것, 장부와 현실의 차이 메우기다.

## 7. 버전 바꾸기: 레플리카셋이 새로 생긴다

이미지를 1.27 → 1.28 로 바꾼다.

```bash
kubectl set image deployment/web nginx=nginx:1.28-alpine -n lab
```

```
deployment.apps/web image updated
```

바로 레플리카셋을 보면 두 개가 숫자를 주고받는다. 1초 간격으로 찍어 본 결과(이름 · 원하는 개수 · 준비된 개수):

```
16:51:21  새 web-66c8d5bf95  1 <none>   옛 web-7d7bf674fd  3 3
16:51:22  새 web-66c8d5bf95  2 1        옛 web-7d7bf674fd  2 2
16:51:23  새 web-66c8d5bf95  3 3        옛 web-7d7bf674fd  0 <none>
```

이벤트에서 `deployment-controller` 줄만 보면 무엇을 했는지 그대로 나온다.

```
deployment-controller   Deployment   ScalingReplicaSet   Scaled up replica set web-66c8d5bf95 from 0 to 1
deployment-controller   Deployment   ScalingReplicaSet   Scaled down replica set web-7d7bf674fd from 3 to 2
deployment-controller   Deployment   ScalingReplicaSet   Scaled up replica set web-66c8d5bf95 from 1 to 2
deployment-controller   Deployment   ScalingReplicaSet   Scaled up replica set web-66c8d5bf95 from 2 to 3
deployment-controller   Deployment   ScalingReplicaSet   Scaled down replica set web-7d7bf674fd from 2 to 1
deployment-controller   Deployment   ScalingReplicaSet   Scaled down replica set web-7d7bf674fd from 1 to 0
```

- **디플로이먼트 컨트롤러는 파드를 건드리지 않는다.** 레플리카셋 두 개의 **숫자만** 올리고 내린다. 실제로 파드를 만들고 지우는 건 각 레플리카셋 컨트롤러다.
- 하나 재미있는 점: 옛 레플리카셋이 3 → 2 로 줄 때 지운 파드가 **6장에서 방금 새로 생긴 `lqld9`** 였다. 레플리카셋은 줄일 때 **가장 최근에 뜬 파드부터** 지운다. 오래 잘 돌고 있는 파드를 남기는 쪽이 안전하기 때문이다.

다 끝난 뒤:

```bash
kubectl get rs -n lab
kubectl rollout history deployment/web -n lab
```

```
NAME             DESIRED   CURRENT   READY   AGE
web-66c8d5bf95   3         3         3       29s
web-7d7bf674fd   0         0         0       2m54s

deployment.apps/web
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

**이렇게 나오면 맞다:** 옛 레플리카셋이 **지워지지 않고 0개로 남아 있다.** 이게 1판으로 롤백할 때 쓰인다. 롤백은 [실습 1편]({% post_url 2026-11-30-k8s-lab-rollout-and-jobs %})에서 직접 해 봤다.

`replicas` 개수만 바꾸면(`kubectl scale deployment/web --replicas=5 -n lab`) 레플리카셋은 새로 안 생기고 숫자만 바뀐다. 파드 **틀**이 바뀔 때만 새 레플리카셋이 생긴다.

## 8. 지우기: 줄줄이 정리된다

디플로이먼트를 지우고, 1초마다 무엇이 남았는지 본다.

```bash
kubectl delete deployment web -n lab
kubectl get deploy,rs,pods -n lab
```

```
deployment.apps "web" deleted
NAME                       READY   STATUS        RESTARTS   AGE
pod/web-66c8d5bf95-d8kvr   1/1     Terminating   0          34s
pod/web-66c8d5bf95-mxsbf   1/1     Terminating   0          33s
pod/web-66c8d5bf95-xp5nm   1/1     Terminating   0          34s
```

1~2초 뒤 다시 치면:

```
No resources found in lab namespace.
```

순서는 이렇다.

1. 디플로이먼트가 장부에서 지워진다.
2. **가비지 컬렉터**가 "주인(디플로이먼트)이 사라진 레플리카셋"을 찾아 지운다. 3장에서 본 주인 관계를 따라간다.
3. 같은 방식으로 레플리카셋이 사라지자 파드들도 지워지기 시작한다(`Terminating`).
4. 파드마다 kubelet 이 컨테이너에 **SIGTERM**("정리하고 나가세요")을 보낸다. 이벤트의 `Killing` 이 이것이다.

```
kubelet   Pod   Killing     Stopping container nginx
kubelet   Pod   Unhealthy   Readiness probe failed: Get "http://10.42.0.31:80/": dial tcp 10.42.0.31:80: connect: connection refused
```

`Unhealthy` 줄은 놀랄 것 없다. 내려가는 중인 nginx 에 readiness 검사가 한 번 더 들어갔다가 문이 닫혀 있었다는 뜻이다. nginx 는 SIGTERM 을 받고 1초 안에 나갔다. 안 나가면 kubelet 이 **30초**(기본 유예 시간)를 기다렸다가 SIGKILL 로 끈다([기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})).

서비스는 남아 있지만 갈 곳이 없다.

```bash
kubectl get endpoints web -n lab
```

```
NAME   ENDPOINTS   AGE
web    <none>      3m7s
```

## 9. 끝정리

```bash
kubectl delete ns lab
rm web.yaml
```

터미널 B 는 **Ctrl+C** 로 멈춘다. 네임스페이스를 지우면 남은 서비스 · 이벤트도 같이 사라진다.

## 10. 정리: 한 장으로

| 단계 | 누가 | 이벤트 / 확인 |
|---|---|---|
| ① 주문 | kubectl → API 서버 | `POST … 201 Created` (`-v=6`) |
| ② 레플리카셋 만들기 | deployment-controller | `ScalingReplicaSet` |
| ③ 파드 만들기 | replicaset-controller | `SuccessfulCreate` |
| ④ 노드 고르기 | default-scheduler | `Scheduled` |
| ⑤ 컨테이너 띄우기 | kubelet | `Pulled` · `Created` · `Started` |
| ⑥ 손님 받기 | kubelet(readiness) → 서비스 | `0/1 → 1/1`, `get endpoints` |
| 고장 메우기 | replicaset-controller | 지우면 바로 `SuccessfulCreate` |
| 버전 바꾸기 | deployment-controller | 두 레플리카셋 `Scaled up / down` |
| 지우기 | 가비지 컬렉터 · kubelet | `Terminating`, `Killing` |

기억할 것 두 가지:

1. **디플로이먼트는 요청서다.** 직접 움직이는 건 그걸 읽는 컨트롤러 · 스케줄러 · kubelet 이다.
2. **안 될 때는 이벤트의 "누가" 칸부터 본다.** 어느 부품에서 줄이 끊겼는지가 바로 보인다. `SuccessfulCreate` 까지만 있고 `Scheduled` 가 없으면 스케줄러 단계(자원 · 노드 조건)에서 막힌 것이고, `Scheduled` 는 있는데 `Started` 가 없으면 kubelet 단계(이미지 · 설정)에서 막힌 것이다.

다음 [실습 3편]({% post_url 2026-12-08-k8s-lab-break-and-fix %})에서는 이 두 번째를 제대로 써먹는다. 일부러 Pending · CrashLoopBackOff · OOMKilled 를 만들고, 이벤트에서 어디서 끊겼는지 찾아 고친다.

{% include series.html %}
