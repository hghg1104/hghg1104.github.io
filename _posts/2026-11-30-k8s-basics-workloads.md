---
title: "쿠버네티스 기초 4 — 디플로이먼트 · 스테이트풀셋 · 데몬셋 · 잡, 언제 무엇을 쓰나"
date: 2026-11-30 09:00:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, deployment, replicaset, statefulset, daemonset, job, cronjob, workload]
toc: true
series: 쿠버네티스 기초
series_order: 4
image:
  path: /assets/img/posts/k8s-basics-workloads.svg
  alt: 디플로이먼트가 레플리카셋을 통해 파드를 만들고, 스테이트풀셋 · 데몬셋 · 잡 · 크론잡은 각자 다른 방식으로 파드를 만든다
---

1편에서 "파드는 직접 만들기보다 디플로이먼트로 만든다"고 했다. 그런데 실제 클러스터를 열어 보면 디플로이먼트만 있지 않다. `kubectl get all -A` 를 치면 스테이트풀셋, 데몬셋, 잡, 크론잡이 섞여 나온다.
이 글은 이것들이 **각자 파드를 어떤 방식으로 만들어 주는지**, 그래서 **언제 무엇을 골라야 하는지** 정리한다. 다섯 가지를 모두 직접 띄워 보면서 간다.

## 0. 따라 하기 전에

> 1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 명령은 sudo 없이 `kubectl` 로 친다(1편 ②).
> 이번 편 실습은 모두 **`lab` 네임스페이스** 안에서 하고, 끝(9장)에서 네임스페이스째 지운다. 앞 편에서 만든 것이 남아 있어도 서로 부딪히지 않는다.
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

YAML 파일은 아무 폴더에 만들면 된다. 실습용 폴더를 하나 만들어 두면 정리할 때 편하다.

```bash
mkdir -p ~/k8s-lab/04 && cd ~/k8s-lab/04
```

> 출력에 나오는 파드 이름 뒤쪽(`55f779d6bc-6dtdl` 같은 것)과 IP 는 무작위라 내 화면과 다르다. 모양만 같으면 된다.
{: .prompt-tip }

## 1. 파드를 직접 만들지 않는 이유

파드 하나를 YAML 로 직접 만들 수도 있다. 문제는 그 파드가 죽거나, 노드가 꺼지거나, 누가 실수로 지웠을 때 **아무도 다시 만들어 주지 않는다**는 것이다.

그래서 쿠버네티스는 "파드를 대신 만들고 지켜보는 것"을 따로 둔다. 이걸 **워크로드 리소스**(또는 컨트롤러)라고 부른다. 모두 하는 일의 뼈대는 같다.

1. 사람이 적은 **원하는 상태**(파드 틀 + 몇 개, 어떻게)를 읽는다
2. 지금 실제로 떠 있는 파드를 센다
3. 다르면 파드를 만들거나 지운다. 이걸 계속 되풀이한다

다른 건 **"원하는 상태"를 무엇으로 적느냐**다. 개수인지, 노드마다 하나인지, 끝날 때까지인지에 따라 종류가 나뉜다.

![왼쪽: 디플로이먼트가 판마다 레플리카셋을 하나씩 만들고, 새 레플리카셋이 파드 3개를 가진다. 옛 레플리카셋은 0개로 남는다. 오른쪽: 스테이트풀셋은 이름과 디스크가 고정된 파드, 데몬셋은 노드마다 하나, 잡은 끝까지 돌고 끝, 크론잡은 시간마다 잡을 만든다](/assets/img/posts/k8s-basics-workloads.svg){: w="960" h="540" }
_파드를 만들어 주는 다섯 가지. 무엇을 "원하는 상태"로 적느냐가 다르다_

> 누가 이 파드를 만들었는지는 파드의 `ownerReferences` 에 적혀 있다. 2장에서 직접 확인해 본다. 지운 파드가 자꾸 다시 생기면 여기부터 본다.
{: .prompt-tip }

## 2. 디플로이먼트 (Deployment): 똑같은 파드 여러 개

가장 많이 쓰는 것. 웹 서버 · API 서버처럼 **어느 파드가 받아도 상관없는**(상태가 없는) 프로그램에 쓴다.

### 만들어 보기

`web.yaml` 로 저장한다. nginx 파드 3개짜리 디플로이먼트다. `strategy` 부분은 바로 아래 "롤링 업데이트"에서 설명한다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # 원하는 개수보다 최대 몇 개 더 띄워도 되나
      maxUnavailable: 0    # 원하는 개수보다 최대 몇 개 모자라도 되나
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests: {cpu: 10m, memory: 16Mi}
```

```bash
kubectl apply -f web.yaml
kubectl rollout status deploy/web      # 다 뜰 때까지 기다렸다가 돌아온다
```

```text
deployment.apps/web created
Waiting for deployment "web" rollout to finish: 0 of 3 updated replicas are available...
...
deployment "web" successfully rolled out
```

### 사실은 레플리카셋이 파드를 만든다

디플로이먼트는 파드를 직접 만들지 않는다. 가운데에 **레플리카셋(ReplicaSet)** 이 하나 더 있다.

- **레플리카셋**: "이 틀로 파드 N개"만 지킨다. 개수 맞추기 담당
- **디플로이먼트**: 판(버전)을 바꿀 때 **레플리카셋을 새로 하나 만들고**, 새것은 늘리고 옛것은 줄인다. 판 바꾸기 담당

세 가지를 한 번에 본다.

```bash
kubectl get deploy,rs,pod
```

```text
NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   3/3     3            3           3s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-55f779d6bc   3         3         3       3s

NAME                       READY   STATUS    RESTARTS   AGE
pod/web-55f779d6bc-6dtdl   1/1     Running   0          2s
pod/web-55f779d6bc-x67m6   1/1     Running   0          2s
pod/web-55f779d6bc-xmznp   1/1     Running   0          2s
```

파드 이름이 `디플로이먼트-레플리카셋해시-임의값` 꼴인 게 이 때문이다. 해시(`55f779d6bc`)는 파드 틀 내용으로 만든 값이라, **이미지 · 환경 변수처럼 틀이 바뀌면 해시가 바뀌고 레플리카셋이 새로 생긴다.** `replicas` 개수만 바꾸면 틀은 그대로라 레플리카셋도 그대로다.

파드의 주인이 정말 레플리카셋인지 확인해 본다. `-l app=web` 으로 web 파드들을 고르고, 그중 첫 번째(`items[0]`)의 주인을 찍는다.

```bash
kubectl get pod -l app=web -o jsonpath='{.items[0].metadata.ownerReferences[0].kind}/{.items[0].metadata.ownerReferences[0].name}{"\n"}'
```

```text
ReplicaSet/web-55f779d6bc
```

### 롤링 업데이트와 롤백

이미지를 바꾸면 새 레플리카셋이 생기고, 파드가 조금씩 옮겨 간다. 얼마나 조금씩인지는 `web.yaml` 에 적어 둔 두 값이 정한다.

```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # 3개 + 1개 = 최대 4개까지 떠 있어도 됨
      maxUnavailable: 0    # 3개 밑으로는 한 번도 안 내려감
```

- `maxUnavailable: 0` 이면 **새 파드가 준비(Ready)돼야 옛 파드를 하나 내린다.** 개수가 한 번도 3 밑으로 안 떨어진다
- 그래서 새 판 이미지가 아예 안 받아져도 옛 파드 3개는 그대로 일한다. 업데이트가 멈출 뿐 서비스는 안 끊긴다
- 안 적으면 기본값은 둘 다 `25%` 다. 파드가 적으면 반올림 때문에 생각과 다르게 움직이니, 중요한 서비스는 직접 적어 두는 게 낫다
- `type: Recreate` 는 옛 파드를 다 내리고 새로 띄운다. 끊기지만, 두 판이 동시에 떠 있으면 안 되는 프로그램에 쓴다

직접 이미지를 바꿔 본다. `web=` 의 `web` 은 컨테이너 이름이다(`web.yaml` 의 `containers` 아래 `name: web`).

```bash
kubectl set image deploy/web web=nginx:1.28
kubectl rollout status deploy/web
```

```text
deployment.apps/web image updated
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

끝나고 레플리카셋을 보면 두 개다.

```bash
kubectl get rs
```

```text
NAME             DESIRED   CURRENT   READY   AGE
web-55f779d6bc   0         0         0       12s     ← 옛 판(nginx:1.27), 0개로 남아 있다
web-6569b55c4    3         3         3       9s      ← 새 판(nginx:1.28)
```

업데이트가 끝나도 **옛 레플리카셋은 지우지 않고 0개로 남겨 둔다**(기본 10개까지, `revisionHistoryLimit`). `kubectl rollout undo` 가 바로 이 옛 레플리카셋을 다시 늘리는 것이다.

> "준비됐다"는 기준은 **readinessProbe** 다(3편). 프로브가 없으면 컨테이너가 시작만 하면 준비된 것으로 본다. 그러면 아직 요청을 못 받는 새 파드로 넘어가 버린다. 롤링 업데이트를 믿으려면 readinessProbe 를 꼭 둔다.
{: .prompt-warning }

> `kubectl set image` 로 바꾼 이미지는 `web.yaml` 에는 반영되지 않는다. 나중에 `kubectl apply -f web.yaml` 을 다시 하면 파일에 적힌 `nginx:1.27` 로 돌아간다. 실제로 쓸 때는 파일의 이미지를 고치고 apply 하는 게 좋다.
{: .prompt-tip }

롤백 · 실패한 업데이트 · 롤아웃 기록까지 실제로 해 본 과정은 [실습 1편]({% post_url 2026-11-30-k8s-lab-rollout-and-jobs %})에 따로 적었다.

## 3. 스테이트풀셋 (StatefulSet): 이름과 디스크가 정해진 파드

DB, 메시지 큐(Kafka), etcd 처럼 **파드마다 자기 데이터가 있고, 서로를 이름으로 찾아야 하는** 프로그램에 쓴다. 디플로이먼트 파드는 이름이 매번 바뀌고 서로 바꿔 써도 되지만, 스테이트풀셋 파드는 그러면 안 된다.

스테이트풀셋이 지켜 주는 것은 이렇다.

| 무엇 | 디플로이먼트 | 스테이트풀셋 |
|---|---|---|
| 파드 이름 | `web-55f779d6bc-6dtdl` (매번 바뀜) | `db-0`, `db-1` (다시 떠도 같음) |
| 뜨는 순서 | 한꺼번에 | `db-0` 이 준비된 뒤 `db-1` (줄일 때는 반대로) |
| 디스크 | 보통 같이 쓰거나 없음 | 파드마다 **자기 PVC** 가 따로 생기고, 다시 떠도 같은 걸 붙임 |
| 주소 | 서비스 이름 하나 | 파드마다 `db-0.db.<네임스페이스>.svc.cluster.local` |

### 만들어 보기

`db.yaml` 로 저장한다. 헤드리스 서비스와 스테이트풀셋 두 개가 한 파일에 들어 있다(`---` 로 나눔).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None          # 헤드리스 서비스: 파드마다 DNS 이름을 만들어 줌
  selector: {app: db}
  ports: [{port: 80}]
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db          # 위의 헤드리스 서비스 이름
  replicas: 2
  selector:
    matchLabels: {app: db}
  template:
    metadata:
      labels: {app: db}
    spec:
      terminationGracePeriodSeconds: 1   # 실습이라 지울 때 바로 끝나게(3편 6장)
      containers:
        - name: db
          image: busybox:1.36
          # 뜰 때마다 /data/boots 에 한 줄씩 쌓고, 몇 번째로 떴는지 찍는다
          command: ["sh", "-c", "hostname >> /data/boots; echo me=$(hostname) boots=$(wc -l < /data/boots); sleep 3600"]
          volumeMounts: [{name: data, mountPath: /data}]
          resources:
            requests: {cpu: 10m, memory: 16Mi}
  volumeClaimTemplates:    # 파드마다 이 틀로 PVC 를 하나씩 만듦
    - metadata:
        name: data
      spec:
        accessModes: [ReadWriteOnce]
        resources:
          requests: {storage: 64Mi}
```

```bash
kubectl apply -f db.yaml
kubectl rollout status sts/db
```

```text
service/db created
statefulset.apps/db created
Waiting for 2 pods to be ready...
Waiting for 1 pods to be ready...
partitioned roll out complete: 2 new pods have been updated...
```

파드와 PVC 를 본다.

```bash
kubectl get pod -l app=db
kubectl get pvc
```

```text
NAME   READY   STATUS    RESTARTS   AGE
db-0   1/1     Running   0          10s
db-1   1/1     Running   0          5s      ← db-0 이 뜬 뒤 5초 늦게 떴다

NAME        STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   ...
data-db-0   Bound    pvc-09e5eec1-d83a-4801-aa98-a0a851fa5e85   64Mi       RWO            local-path     ...
data-db-1   Bound    pvc-f96cb48e-7e8c-4d3d-b11e-f83ed3b4a32f   64Mi       RWO            local-path     ...
```

파드 이름은 무작위가 아니라 `db-0`, `db-1` 이고, PVC 도 파드마다 하나씩(`data-db-0`, `data-db-1`) 생겼다. `local-path` 는 K3s 에 기본으로 들어 있는 저장소로, 노드의 폴더 하나를 디스크처럼 내준다(5편).

### 지워도 같은 이름, 같은 디스크

`db-0` 의 로그를 본다. 처음 떴으니 `boots=1` 이다.

```bash
kubectl logs db-0
```

```text
me=db-0 boots=1
```

이제 `db-0` 을 지운다. 스테이트풀셋이 곧 **같은 이름**으로 다시 만든다. 새 파드가 다 뜰 때까지 `wait` 로 기다린 뒤 로그를 본다(바로 `logs` 를 치면 아직 뜨는 중이라 오류가 날 수 있다).

```bash
kubectl delete pod db-0
kubectl wait --for=condition=Ready pod/db-0 --timeout=60s
kubectl logs db-0
```

```text
pod "db-0" deleted
pod/db-0 condition met
me=db-0 boots=2          ← 새 파드인데 앞 파드가 쓴 줄이 남아 있다
```

`boots=2` 는 `/data/boots` 파일에 줄이 두 개라는 뜻이다. 파드는 새로 만들어졌지만 **같은 PVC(`data-db-0`)를 다시 붙였기 때문에** 앞 파드가 쓴 줄이 그대로 있다.

### 파드 하나하나를 이름으로 부르기

헤드리스 서비스 덕분에 파드마다 DNS 이름이 생긴다. 잠깐 쓸 파드 하나를 띄워서 `db-1` 을 찾아본다(`--rm` 이라 끝나면 알아서 지워진다).

```bash
kubectl run dns --rm -i --restart=Never --image=busybox:1.36 -- \
  nslookup db-1.db.lab.svc.cluster.local
```

```text
Server:		10.43.0.10
Address:	10.43.0.10:53

Name:	db-1.db.lab.svc.cluster.local
Address: 10.42.0.195

pod "dns" deleted
```

주소 모양은 `<파드 이름>.<서비스 이름>.<네임스페이스>.svc.cluster.local` 이다. 다른 네임스페이스에서 따라 하고 있다면 `lab` 자리를 그 이름으로 바꾼다. 나온 IP 가 정말 `db-1` 의 IP 인지 비교해 본다.

```bash
kubectl get pod db-1 -o wide
```

`IP` 칸이 위 `Address` 와 같으면 맞다.

> 스테이트풀셋을 줄이거나 지워도 **PVC 는 남는다**. `replicas: 2 → 1` 로 줄여도 `data-db-1` 은 그대로 있다가, 다시 2로 늘리면 그걸 붙인다. 데이터를 지켜 주려는 동작이지만, 다 쓴 뒤에는 PVC 를 직접 지워야 디스크가 비워진다(이번 실습은 9장에서 네임스페이스째 지우니 같이 지워진다).
{: .prompt-warning }

## 4. 데몬셋 (DaemonSet): 노드마다 하나씩

개수를 적지 않는다. 대신 **"조건에 맞는 노드마다 하나"** 가 원하는 상태다. 노드가 새로 붙으면 그 노드에도 알아서 하나 뜨고, 노드가 빠지면 같이 사라진다.

- 쓰는 곳: 로그 모으기(Fluent Bit), 노드 상태 재기(node-exporter), 네트워크 플러그인(CNI), kube-proxy
- `kubectl scale` 이 안 된다. 개수를 바꾸고 싶으면 `nodeSelector` · affinity 로 **들어갈 노드를 좁힌다**(7편)

`agent.yaml` 로 저장한다. `replicas` 칸이 없다는 점을 본다.

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: agent
spec:
  selector:
    matchLabels: {app: agent}
  template:
    metadata:
      labels: {app: agent}
    spec:
      terminationGracePeriodSeconds: 1
      containers:
        - name: a
          image: busybox:1.36
          command: ["sh", "-c", "sleep 3600"]
          resources:
            requests: {cpu: 10m, memory: 16Mi}
```

```bash
kubectl apply -f agent.yaml
kubectl get ds agent
```

```text
daemonset.apps/agent created
NAME    DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
agent   1         1         1       1            1           <none>          1s
```

1편의 K3s 는 노드가 1대라 `DESIRED` 가 1 이다. 노드가 3대인 클러스터라면 같은 파일로 3개가 뜬다. 처음 띄울 때는 이미지를 받느라 `READY` 가 0 일 수 있다. 몇 초 뒤 다시 친다.

> 데몬셋인데 몇몇 노드에만 안 뜬다면 거의 **taint** 때문이다. 컨트롤 플레인 노드나 엣지 장치 노드에는 taint 가 걸린 경우가 많아서, 거기까지 띄우려면 데몬셋에 toleration 을 넣어야 한다(7편).
{: .prompt-tip }

## 5. 잡 (Job): 끝까지 돌고 끝나는 작업

디플로이먼트 파드는 끝나면 안 되는 프로그램이다. 끝나면 "죽었다"고 보고 다시 띄운다. 반대로 **한 번 돌고 끝나야 하는 일**(데이터 옮기기, 일괄 변환, DB 스키마 바꾸기)은 잡으로 만든다. 잡의 원하는 상태는 **"성공한 파드가 N개"** 다.

`count.yaml` 로 저장한다. 3초 걸리는 일을 6번 성공시키는데, 동시에 2개씩 돌린다.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: count
spec:
  completions: 6                 # 성공해야 하는 횟수
  parallelism: 2                 # 동시에 몇 개씩
  backoffLimit: 2                # 실패를 몇 번까지 다시 해 볼지
  ttlSecondsAfterFinished: 600   # 끝나고 10분 뒤 잡 · 파드 자동 삭제
  template:
    spec:
      restartPolicy: Never       # 잡은 Never 또는 OnFailure 만 된다
      containers:
        - name: work
          image: busybox:1.36
          command: ["sh", "-c", "echo start $(hostname); sleep 3; echo done"]
          resources:
            requests: {cpu: 10m, memory: 16Mi}
```

2개씩 도는 모습을 보고 싶으면 **터미널 창을 하나 더 열고**(거기서도 `cd ~/k8s-lab/04`), 먼저 지켜보기를 켜 둔다. `-w` 는 바뀔 때마다 한 줄씩 찍어 주고, 그만 볼 때는 `Ctrl+C` 다.

```bash
# 창 2: 먼저 켜 둔다
kubectl get pod -l job-name=count -w
```

```bash
# 창 1: 잡을 만들고 끝날 때까지 기다린다
kubectl apply -f count.yaml
kubectl wait --for=condition=complete job/count --timeout=120s
```

창 2 에는 이렇게 2개씩 짝을 지어 지나간다.

```text
NAME          READY   STATUS    RESTARTS   AGE
count-zktwt   0/1     Pending   0          0s
count-kfmbl   0/1     Pending   0          0s
count-zktwt   0/1     ContainerCreating   0          0s
count-kfmbl   0/1     ContainerCreating   0          0s
count-zktwt   1/1     Running             0          2s
count-kfmbl   1/1     Running             0          2s
count-kfmbl   0/1     Completed           0          5s
count-zktwt   0/1     Completed           0          5s
count-k6f8g   0/1     Pending             0          0s     ← 둘이 끝나자 다음 2개 시작
...
```

창 1 의 `wait` 가 `job.batch/count condition met` 을 찍으면 끝난 것이다. 결과를 본다.

```bash
kubectl get job count
kubectl get pod -l job-name=count
```

```text
NAME    STATUS     COMPLETIONS   DURATION   AGE
count   Complete   6/6           19s        19s      ← 2개씩 3번에 나눠 돌았다

NAME          READY   STATUS      RESTARTS   AGE
count-4pzqd   0/1     Completed   0          6s
count-k6f8g   0/1     Completed   0          12s
count-kfmbl   0/1     Completed   0          19s
count-pbsv7   0/1     Completed   0          6s
count-rrdlm   0/1     Completed   0          12s
count-zktwt   0/1     Completed   0          19s
```

AGE 가 19초 · 12초 · 6초로 2개씩 묶여 있다. 파드 6개의 로그를 한꺼번에 보려면 라벨로 고른다. `--prefix` 는 줄마다 어느 파드인지 붙여 준다.

```bash
kubectl logs -l job-name=count --prefix
```

```text
[pod/count-4pzqd/work] start count-4pzqd
[pod/count-4pzqd/work] done
[pod/count-k6f8g/work] start count-k6f8g
[pod/count-k6f8g/work] done
...
```

알아 둘 값:

- **`restartPolicy`**: `Never` 면 실패할 때마다 **새 파드**를 만든다(실패한 파드가 남아서 로그를 볼 수 있다). `OnFailure` 면 같은 파드 안에서 컨테이너만 다시 띄운다
- **`backoffLimit`**: 기본 6. 다시 할 때마다 10초 → 20초 → 40초… 식으로 기다리는 시간이 늘어난다(최대 6분)
- **`activeDeadlineSeconds`**: 전체 시간 제한. 다시 하는 횟수와 상관없이 이 시간이 지나면 실패로 끝낸다
- **`ttlSecondsAfterFinished`**: 이걸 안 두면 끝난 잡과 파드가 계속 쌓인다

실패하는 잡이 어떻게 보이는지는 [실습 1편]({% post_url 2026-11-30-k8s-lab-rollout-and-jobs %})에서 해 봤다.

## 6. 크론잡 (CronJob): 정해진 시간마다 잡을 만든다

크론잡은 파드를 만들지 않는다. **시간이 되면 잡을 하나 만들고**, 그 잡이 파드를 만든다. 리눅스 `cron` 과 같은 시간 표기를 쓴다.

`tick.yaml` 로 저장한다. 1분마다 시각을 찍는 크론잡이다.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: tick
spec:
  schedule: "*/1 * * * *"        # 매분 (분 시 일 월 요일)
  timeZone: "Asia/Seoul"         # 안 적으면 컨트롤러가 도는 곳 기준(보통 UTC)
  concurrencyPolicy: Forbid      # 앞 잡이 아직 돌면 이번 건 건너뜀
  successfulJobsHistoryLimit: 2  # 성공한 잡은 2개까지만 남김
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: tick
              image: busybox:1.36
              command: ["sh", "-c", "date; echo tick"]
              resources:
                requests: {cpu: 10m, memory: 16Mi}
```

```bash
kubectl apply -f tick.yaml
```

만들자마자 보면 아직 아무 잡도 없다. **2분쯤 기다린 뒤** 본다.

```bash
kubectl get cronjob,job
```

```text
NAME                 SCHEDULE      TIMEZONE     SUSPEND   ACTIVE   LAST SCHEDULE   AGE
cronjob.batch/tick   */1 * * * *   Asia/Seoul   False     0        58s             2m10s

NAME                      STATUS     COMPLETIONS   DURATION   AGE
job.batch/count           Complete   6/6           19s        2m30s
job.batch/tick-29937770   Complete   1/1           3s         119s
job.batch/tick-29937771   Complete   1/1           3s         59s
```

매분 `tick-숫자` 잡이 하나씩 생겼다. 숫자는 예정 시각을 분 단위로 센 값이라 내 화면과 다르다. 몇 분이 지나도 `tick-` 잡은 **2개까지만** 보인다(`successfulJobsHistoryLimit: 2`). 오래된 것은 크론잡이 지운다.

가장 최근 잡의 로그를 본다. 잡 이름은 위 목록에서 **맨 아래 `tick-` 이름을 복사해서** 넣는다.

```bash
kubectl logs job/tick-29937771     # ← 내 화면의 잡 이름으로 바꾼다
```

```text
Thu Dec  3 02:51:00 UTC 2026
tick
```

한국 시간으로 11시 51분에 돈 잡인데, 찍힌 시각은 `02:51 UTC` 다. `timeZone` 은 **언제 돌릴지**만 바꾸고, 컨테이너 안 시계는 그대로 UTC 이기 때문이다.

1분을 기다리지 않고 지금 바로 한 번 돌려 볼 수도 있다. 크론잡의 틀을 그대로 써서 잡을 하나 만든다.

```bash
kubectl create job tick-now --from=cronjob/tick
kubectl wait --for=condition=complete job/tick-now --timeout=60s
kubectl logs job/tick-now
```

```text
job.batch/tick-now created
job.batch/tick-now condition met
Thu Dec  3 02:52:00 UTC 2026
tick
```

알아 둘 값:

- **`concurrencyPolicy`**: `Allow`(기본, 겹쳐도 또 만듦) · `Forbid`(건너뜀) · `Replace`(앞 잡을 지우고 새로). 백업처럼 겹치면 안 되는 일은 `Forbid`
- **`timeZone`**: **언제 돌릴지**만 바꾼다. 컨테이너 안 시계는 여전히 UTC 일 수 있다(위 `date` 처럼)
- **`suspend: true`**: 지우지 않고 잠깐 멈추기

> 크론잡은 지우기 전까지 **매분 잡을 계속 만든다.** 따라 하다가 중간에 멈춘다면 `kubectl delete cronjob tick` 만이라도 해 둔다. 9장처럼 네임스페이스째 지우면 같이 사라진다.
{: .prompt-warning }

## 7. 무엇을 고를까

| 하고 싶은 것 | 고를 것 |
|---|---|
| 웹 · API 서버처럼 똑같은 파드 여러 개, 아무거나 받아도 됨 | 디플로이먼트 |
| 파드마다 자기 데이터 · 고정 이름이 필요(DB, 큐, 합의 알고리즘) | 스테이트풀셋 |
| 노드마다 하나씩 꼭 있어야 함(로그 · 모니터링 · 네트워크) | 데몬셋 |
| 한 번 돌고 끝나는 일 | 잡 |
| 그 일을 정해진 시간마다 | 크론잡 |

## 8. 처음에 헷갈렸던 것

- **레플리카셋을 직접 고쳤더니 되돌아가요** → 레플리카셋은 디플로이먼트가 관리한다. 고칠 것은 늘 디플로이먼트다.
- **`kubectl edit deploy` 로 replicas 만 바꿨는데 롤아웃 기록이 안 늘어요** → 개수는 파드 틀이 아니라서 새 레플리카셋을 만들지 않는다. 기록이 느는 건 틀(`spec.template`)이 바뀔 때뿐이다.
- **스테이트풀셋을 지웠는데 디스크가 그대로예요** → 정상이다. PVC 는 따로 지운다.
- **잡이 성공했는데 파드가 `Completed` 로 계속 남아요** → `ttlSecondsAfterFinished` 를 주거나, 잡을 지우면 파드도 같이 지워진다.
- **크론잡이 정각에 안 돌아요** → `timeZone` 을 안 적었으면 UTC 기준일 수 있다. 한국 시간 9시면 UTC 0시다.

## 9. 정리

먼저 기본 네임스페이스로 돌아온 뒤, `lab` 네임스페이스를 통째로 지운다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

지우는 데 몇십 초 걸릴 수 있다. 안에 만든 디플로이먼트 · 스테이트풀셋 · 데몬셋 · 잡 · 크론잡이 모두 같이 지워진다. 3장에서 "따로 지워야 한다"고 한 **PVC(`data-db-0`, `data-db-1`)도 네임스페이스에 속한 것이라 함께 지워지고**, `local-path` 가 노드에 만든 폴더도 비워진다.

```bash
kubectl get namespace lab
```

```text
Error from server (NotFound): namespaces "lab" not found
```

이렇게 나오면 깨끗이 정리된 것이다. 만들어 둔 YAML 파일은 다시 쓸 일이 없으면 `rm -r ~/k8s-lab/04` 로 지운다.

다음 5편에서는 파드 **바깥에** 두는 것들을 본다. 파드를 부를 고정 주소(서비스), 설정(컨피그맵 · 시크릿), 파드가 죽어도 남아야 하는 데이터(볼륨 · PVC)다.

{% include series.html %}
