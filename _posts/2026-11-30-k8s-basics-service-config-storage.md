---
title: "쿠버네티스 기초 5 — 서비스 · 컨피그맵 · 시크릿 · 볼륨, 파드 바깥에 두는 것들"
date: 2026-11-30 09:30:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, service, configmap, secret, volume, pvc, pv, storageclass]
toc: true
series: 쿠버네티스 기초
series_order: 5
image:
  path: /assets/img/posts/k8s-basics-outside-pod.svg
  alt: 파드 하나를 가운데 두고, 앞에는 서비스, 위에는 컨피그맵 · 시크릿, 아래에는 PVC · PV · 스토리지클래스가 붙어 있는 그림
---

1~4편을 지나면 한 가지가 계속 눈에 밟힌다. **파드는 언제든 죽고 새로 생긴다.** 새로 생기면 이름도 IP 도 바뀌고, 컨테이너 안에 써 둔 파일도 사라진다.
그래서 파드가 바뀌어도 **남아 있어야 하는 것**은 파드 바깥에 따로 둔다. 이 글은 그 네 가지를 직접 만들어 보면서 본다.

| 남아야 하는 것 | 파드 바깥에 두는 곳 |
|---|---|
| 파드를 부르는 주소 | 서비스 (Service) |
| 설정 값 | 컨피그맵 (ConfigMap) |
| 비밀번호 · 키 | 시크릿 (Secret) |
| 데이터 | 볼륨 · PVC · PV |

![가운데 파드. 왼쪽의 서비스가 고정 이름으로 요청을 받아 라벨이 맞는 파드로 보낸다. 위쪽의 컨피그맵과 시크릿은 환경 변수나 파일로 파드에 들어간다. 아래쪽의 PVC 는 PV 와 묶이고, PV 는 스토리지클래스가 만들어 준다](/assets/img/posts/k8s-basics-outside-pod.svg){: w="960" h="520" }
_파드는 바뀌어도, 바깥에 둔 것은 그대로 남는다_

## 따라 하기 전에

> 1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 이번 편 실습은 모두 `lab` 이라는 네임스페이스 안에서 하고, 맨 끝에서 통째로 지운다. 아래 출력은 K3s 1.32 에서 실제로 돌린 결과다. 파드 이름 뒤쪽의 무작위 글자와 IP 는 내 화면과 다르다.
{: .prompt-info }

실습용 칸막이(네임스페이스)를 만들고, 앞으로 치는 명령이 모두 그 안에서 돌게 한다.

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab
```

```text
namespace/lab created
Context "default" modified.
```

YAML 파일은 아무 폴더에서나 만들면 된다. 1편처럼 `nano 파일이름.yaml` 로 열어서 붙여 넣고 `Ctrl+O`, `Enter`, `Ctrl+X` 로 저장한다.

## 1. 서비스: 바뀌는 파드 앞의 고정 주소

1편에서 본 것처럼 서비스는 **라벨이 맞는 파드들** 앞에 이름 하나와 IP 하나를 고정으로 만들어 준다. 여기서는 서비스가 요청을 실제로 어느 파드로 보내는지를 본다.

### 웹 서버 3개와 서비스 만들기

`my-web.yaml` 로 저장한다. 1편의 파일과 거의 같은데, 파드가 **준비됐는지 검사하는 readinessProbe** 를 하나 넣었다(3편에서 자세히 본다). nginx 첫 페이지(`/index.html`)를 2초마다 열어 보고, 열리면 "준비됨"으로 친다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-web
spec:
  replicas: 3
  selector:
    matchLabels: {app: my-web}
  template:
    metadata:
      labels: {app: my-web}
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports: [{containerPort: 80}]
          readinessProbe:               # 이 주소가 열리면 "준비됨"
            httpGet: {path: /index.html, port: 80}
            periodSeconds: 2
---
apiVersion: v1
kind: Service
metadata:
  name: my-web
spec:
  selector: {app: my-web}             # 이 라벨이 붙은 파드로 보냄
  ports: [{port: 80, targetPort: 80}]
```

```bash
kubectl apply -f my-web.yaml
kubectl rollout status deploy/my-web      # 3개가 다 뜰 때까지 기다린다
```

```text
deployment.apps/my-web created
service/my-web created
Waiting for deployment "my-web" rollout to finish: 0 of 3 updated replicas are available...
...
deployment "my-web" successfully rolled out
```

```bash
kubectl get pod -o wide
```

```text
NAME                      READY   STATUS    RESTARTS   AGE   IP            NODE
my-web-57c9fd466c-brhtv   1/1     Running   0          2s    10.42.0.173   my-pc
my-web-57c9fd466c-l6h6t   1/1     Running   0          2s    10.42.0.175   my-pc
my-web-57c9fd466c-x88wg   1/1     Running   0          2s    10.42.0.174   my-pc
```

### 서비스는 "보낼 파드 목록"을 들고 있다

서비스를 만들면 쿠버네티스가 라벨이 맞는 파드들의 IP 를 모아 목록을 만든다. 이게 **엔드포인트슬라이스(EndpointSlice)** 다.

```bash
kubectl get endpointslice -l kubernetes.io/service-name=my-web
```

```text
NAME           ADDRESSTYPE   PORTS   ENDPOINTS                             AGE
my-web-g24cb   IPv4          80      10.42.0.175,10.42.0.173,10.42.0.174   2s
```

바로 위 `get pod -o wide` 의 IP 3개가 그대로 들어 있다.

### 준비 안 된 파드는 어떻게 되나

일부러 파드 하나를 "준비 안 됨"으로 만들어 본다. 첫 번째 파드의 이름을 변수 `P` 에 담고, 그 파드에서 첫 페이지 파일을 지운다. 그러면 readinessProbe 가 실패한다.

```bash
P=$(kubectl get pod -l app=my-web -o name | head -1)
echo $P
kubectl exec $P -- rm /usr/share/nginx/html/index.html
```

```text
pod/my-web-57c9fd466c-brhtv
```

10초쯤 기다렸다가 본다.

```bash
kubectl get pod
```

```text
NAME                      READY   STATUS    RESTARTS   AGE
my-web-57c9fd466c-brhtv   0/1     Running   0          11s     ← 돌고는 있지만 준비 안 됨
my-web-57c9fd466c-l6h6t   1/1     Running   0          11s
my-web-57c9fd466c-x88wg   1/1     Running   0          11s
```

엔드포인트슬라이스를 다시 보면, 그런데 **IP 가 여전히 3개**다.

```bash
kubectl get endpointslice -l kubernetes.io/service-name=my-web
```

```text
NAME           ADDRESSTYPE   PORTS   ENDPOINTS                             AGE
my-web-g24cb   IPv4          80      10.42.0.175,10.42.0.173,10.42.0.174   11s
```

엔드포인트슬라이스에는 준비 안 된 파드도 **`ready: false` 표시를 달고** 남아 있다. 표시까지 보려면 이렇게 친다.

```bash
kubectl get endpointslice -l kubernetes.io/service-name=my-web \
  -o jsonpath='{range .items[*].endpoints[*]}{.addresses[0]}  ready={.conditions.ready}{"\n"}{end}'
```

```text
10.42.0.175  ready=true
10.42.0.173  ready=false     ← 망가뜨린 파드
10.42.0.174  ready=true
```

서비스는 `ready=true` 인 파드에만 요청을 보낸다. "준비된 것만" 한눈에 보고 싶으면 옛 방식인 `endpoints` 가 더 편하다. 여기에는 준비된 파드만 나온다.

```bash
kubectl get endpoints my-web
```

```text
NAME     ENDPOINTS                       AGE
my-web   10.42.0.174:80,10.42.0.175:80   12s
```

> 쿠버네티스 1.33 부터는 `get endpoints` 를 치면 "곧 없어질 API"라는 경고가 같이 나온다. 아직 동작은 한다.
{: .prompt-info }

서비스를 불렀는데 응답이 없으면 이렇게 본다.

- **목록이 아예 비어 있다** → 서비스의 `selector` 와 파드 라벨이 안 맞는다. `kubectl get pod --show-labels` 로 라벨을 확인한다
- **IP 는 있는데 다 `ready=false`** → 파드가 아직 준비가 안 됐다. readinessProbe 가 실패하는 이유를 본다(`kubectl describe pod`)

망가뜨린 파드는 지우면 된다. 디플로이먼트가 새 파드를 만들어서 다시 3개가 준비된다.

```bash
kubectl delete $P
kubectl rollout status deploy/my-web
```

### 이름으로 부르기

클러스터 안에서는 서비스 이름이 곧 주소다. 잠깐 쓸 파드(`tmp`)를 띄워서 불러 본다.

```bash
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- http://my-web
```

```text
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
...
pod "tmp" deleted
```

- 같은 네임스페이스: `http://my-web`
- 다른 네임스페이스에서: `http://my-web.lab`, 끝까지 쓰면 `my-web.lab.svc.cluster.local`

### 네 가지 종류

지금 만든 서비스는 기본 종류인 `ClusterIP` 다.

| 종류 | 어디서 부를 수 있나 | 쓰는 곳 |
|---|---|---|
| `ClusterIP` (기본) | 클러스터 **안**에서만 | 파드끼리 부를 때. 대부분 이것 |
| `NodePort` | 클러스터 밖에서 `노드IP:30000~32767` | 실습 · 시험용으로 밖에서 빨리 붙어 볼 때 |
| `LoadBalancer` | 밖에서 전용 IP 로 | 클라우드에서는 클라우드 로드밸런서가 붙는다. K3s 는 기본으로 들어 있는 ServiceLB 가 노드 IP 를 내준다 |
| 헤드리스 (`clusterIP: None`) | 안에서, **파드마다** 이름으로 | 스테이트풀셋. `db-0.db` 처럼 파드 하나를 콕 집어 부를 때(4편) |

> **K3s 한 대에서 LoadBalancer 를 80 번 포트로 만들면 `EXTERNAL-IP` 가 `<pending>` 에서 안 바뀐다.** 기본으로 깔린 Traefik(인그레스 컨트롤러)이 이미 노드의 80 · 443 번 포트를 LoadBalancer 로 쓰고 있어서다. 연습할 때는 `port: 8080` 처럼 다른 포트를 쓴다.
{: .prompt-warning }

웹 서비스를 도메인 · 경로별로 나눠 밖에 내놓을 때는 서비스 앞에 **인그레스(Ingress)** 를 하나 더 둔다(6편). K3s 에는 Traefik 이 인그레스 컨트롤러로 기본 들어 있다.

## 2. 컨피그맵: 설정을 이미지 밖으로

설정 값(로그 수준, 접속할 주소, 설정 파일)을 이미지 안에 넣으면 값 하나 바꿀 때마다 이미지를 다시 만들어야 한다. 컨피그맵에 따로 두고 파드에 넣어 준다.

```bash
kubectl create configmap app-conf --from-literal=LEVEL=info
```

```text
configmap/app-conf created
```

`LEVEL=info` 라는 값 하나를 가진 컨피그맵이다. 설정 파일을 통째로 넣을 때는 `--from-file=app.yaml` 처럼 쓴다.

넣는 방법은 둘이다. **환경 변수**로 넣거나, **파일**로 붙이거나. 둘을 한 파드에 다 해 본다. `conf.yaml` 로 저장한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: conf
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      env:
        - name: LEVEL                         # ① 환경 변수로
          valueFrom: {configMapKeyRef: {name: app-conf, key: LEVEL}}
      volumeMounts: [{name: conf, mountPath: /etc/app}]
  volumes:
    - name: conf                              # ② 파일로: 키 이름이 파일 이름
      configMap: {name: app-conf}
```

```bash
kubectl apply -f conf.yaml
kubectl wait --for=condition=Ready pod/conf      # 뜰 때까지 기다린다
kubectl exec conf -- sh -c 'echo env=$LEVEL file=$(cat /etc/app/LEVEL)'
```

```text
pod/conf created
pod/conf condition met
env=info file=info
```

환경 변수 `$LEVEL` 도, 파일 `/etc/app/LEVEL` 도 `info` 다.

### 값을 바꾸면 파드에 언제 들어가나

둘의 차이는 **값을 바꿨을 때** 드러난다. 컨피그맵을 `debug` 로 바꾼다.

```bash
kubectl patch configmap app-conf -p '{"data":{"LEVEL":"debug"}}'
```

```text
configmap/app-conf patched
```

10초마다 한 번씩 90초 동안 다시 본다. 아래 줄을 그대로 붙여 넣으면 된다(끝날 때까지 1분 반쯤 걸린다).

```bash
for i in 1 2 3 4 5 6 7 8 9; do sleep 10; echo -n "${i}0s "; kubectl exec conf -- sh -c 'echo env=$LEVEL file=$(cat /etc/app/LEVEL)'; done
```

```text
10s env=info file=info
20s env=info file=info
30s env=info file=info
40s env=info file=info
50s env=info file=info
60s env=info file=info
70s env=info file=debug     ← 파일은 1분쯤 뒤에 바뀜
80s env=info file=debug
90s env=info file=debug     ← 환경 변수는 끝까지 info
```

- **환경 변수**: 컨테이너가 시작할 때 한 번 읽고 끝이다. **절대 안 바뀐다.** 파드를 다시 띄워야 한다
- **파일(볼륨)**: kubelet 이 주기적으로 맞춰 주어서 **조금 늦게(보통 1분 안팎) 바뀐다.** 바뀌는 시점은 매번 조금씩 다르다. 단, `subPath` 로 파일 하나만 붙였으면 안 바뀐다
- 파일이 바뀌어도 **프로그램이 다시 읽어야** 반영된다. 대부분의 프로그램은 시작할 때 한 번만 읽는다

그래서 실무에서는 설정을 바꾼 뒤 그냥 파드를 다시 띄우는 경우가 많다. `conf` 는 파드 하나만 만든 것이라, 지우고 다시 만든다.

```bash
kubectl delete pod conf
kubectl apply -f conf.yaml
kubectl wait --for=condition=Ready pod/conf
kubectl exec conf -- sh -c 'echo env=$LEVEL file=$(cat /etc/app/LEVEL)'
```

```text
pod "conf" deleted
pod/conf created
pod/conf condition met
env=debug file=debug
```

다시 띄우자 환경 변수도 `debug` 가 됐다. `delete pod conf` 는 30초쯤 걸린다. `sleep` 이 끝내라는 신호(SIGTERM)를 무시해서다(3편).

> 디플로이먼트로 띄운 파드라면 하나씩 지울 필요 없이 `kubectl rollout restart deploy/<이름>` 한 줄로 롤링 업데이트처럼 차례로 다시 띄운다(4편). 지금 `my-web` 은 이 컨피그맵을 안 쓰니 해 볼 필요는 없다.
{: .prompt-tip }

## 3. 시크릿: 비밀 값. 그런데 암호화는 아니다

비밀번호 · 토큰 · 인증서는 시크릿에 둔다. 파드에 넣는 방법은 컨피그맵과 똑같다(`secretKeyRef`, `secret` 볼륨).

```bash
kubectl create secret generic app-sec --from-literal=PASSWORD=hello123
kubectl get secret app-sec -o jsonpath='{.data.PASSWORD}'; echo
```

```text
secret/app-sec created
aGVsbG8xMjM=
```

알아볼 수 없는 글자로 바뀌어 있다. 그런데 이건 base64 라는 단순한 변환이라 바로 되돌릴 수 있다.

```bash
echo aGVsbG8xMjM= | base64 -d; echo
```

```text
hello123
```

> 시크릿 값은 **base64 로 바꿔 둔 것일 뿐 암호화가 아니다.** 시크릿을 읽을 권한이 있으면 누구나 원래 값을 본다. 지켜 주는 건 "권한(RBAC)으로 읽을 사람을 줄인다", "etcd 에 저장할 때 암호화를 켠다(따로 설정해야 함)" 정도다.
{: .prompt-danger }

- 시크릿 YAML 을 그대로 git 에 올리면 비밀번호를 올린 것과 같다. git 에는 Sealed Secrets · SOPS 같은 도구로 암호화한 것을 두거나, 아예 바깥 보관소(Vault 등)에서 가져온다
- 컨피그맵과 시크릿을 나누는 진짜 이유는 **권한을 따로 줄 수 있어서**다. 설정은 다 보게 하고 시크릿은 막는 식이다(9편)

## 4. 볼륨: 파드가 죽어도 데이터를 남기려면

컨테이너 안에 쓴 파일은 컨테이너가 바뀌면 사라진다. 남겨야 하는 데이터는 **볼륨**에 쓴다. 볼륨은 얼마나 오래 남느냐로 고른다.

| 볼륨 | 얼마나 남나 | 쓰는 곳 |
|---|---|---|
| `emptyDir` | 파드가 있는 동안(컨테이너가 다시 떠도 남음, 파드가 지워지면 사라짐) | 같은 파드 안 컨테이너끼리 파일 나누기, 임시 공간 |
| `hostPath` | 노드 디스크에 그대로 | 노드의 로그 · 장치 파일을 봐야 하는 데몬셋. 그 외에는 피한다 |
| PVC (아래) | 파드와 상관없이 따로 | DB 데이터처럼 진짜 남아야 하는 것 |

### PVC · PV · 스토리지클래스

남아야 하는 데이터는 세 단계로 나눠서 생각한다.

- **PV (PersistentVolume)**: 실제 디스크 한 덩어리. NFS, 클라우드 디스크, 노드의 디렉터리 등
- **PVC (PersistentVolumeClaim)**: "64Mi 짜리 디스크 하나 주세요"라는 **요청서**. 파드는 PV 가 아니라 PVC 를 붙인다
- **스토리지클래스 (StorageClass)**: PVC 가 들어오면 거기 맞는 PV 를 **자동으로 만들어 주는** 것

```bash
kubectl get storageclass
```

```text
NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  10d
```

K3s 는 `local-path` 가 기본으로 들어 있다. PVC 를 만들면 노드 디스크에 디렉터리를 하나 만들어 PV 로 쓴다.

### PVC 가 Pending 인데 고장이 아니다

PVC 만 먼저 만들어 본다. `lonely.yaml` 로 저장한다.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lonely
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: {storage: 64Mi}      # 64Mi 짜리 디스크 하나 주세요
```

```bash
kubectl apply -f lonely.yaml
kubectl get pvc lonely
```

```text
persistentvolumeclaim/lonely created
NAME     STATUS    VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
lonely   Pending                                      local-path     <unset>                 3s
```

`Pending` 에서 안 넘어간다. 이유를 본다.

```bash
kubectl describe pvc lonely
```

맨 아래 Events 에 이렇게 나온다.

```text
  Type    Reason                Age   From                         Message
  ----    ------                ----  ----                         -------
  Normal  WaitForFirstConsumer  3s    persistentvolume-controller  waiting for first consumer to be created before binding
```

`WaitForFirstConsumer` 는 **이 PVC 를 쓰는 파드가 생기고, 그 파드가 어느 노드로 갈지 정해진 뒤에** 디스크를 만든다는 뜻이다. 노드 디스크를 쓰는 방식이라 파드가 갈 노드를 먼저 알아야 하기 때문이다. 고장이 아니라 기다리는 중이다.

### 파드를 붙이면 Bound

이 PVC 를 `/data` 에 붙이는 파드를 만든다. `pvc-user.yaml` 로 저장한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-user
spec:
  containers:
    - name: c
      image: busybox:1.36
      command: ["sh", "-c", "sleep 3600"]
      volumeMounts: [{name: data, mountPath: /data}]   # PVC 를 /data 에 붙임
  volumes:
    - name: data
      persistentVolumeClaim: {claimName: lonely}
```

```bash
kubectl apply -f pvc-user.yaml
kubectl wait --for=condition=Ready pod/pvc-user
kubectl get pvc lonely
```

```text
pod/pvc-user created
pod/pvc-user condition met
NAME     STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
lonely   Bound    pvc-9a460165-f67a-4fb6-95a6-3992e2fdc730   64Mi       RWO            local-path     <unset>                 7s
```

파드가 생기자 바로 `Bound` 가 됐다. `VOLUME` 칸의 `pvc-…` 가 스토리지클래스가 자동으로 만들어 준 PV 다.

### 파드를 지워도 데이터가 남는지 확인

`/data` 에 파일을 하나 쓴다.

```bash
kubectl exec pvc-user -- sh -c 'echo hello > /data/note.txt; cat /data/note.txt'
```

```text
hello
```

파드를 지우고(30초쯤 걸린다), 같은 파일로 다시 만든 다음 파일을 읽어 본다.

```bash
kubectl delete pod pvc-user
kubectl apply -f pvc-user.yaml
kubectl wait --for=condition=Ready pod/pvc-user
kubectl exec pvc-user -- cat /data/note.txt
```

```text
pod "pvc-user" deleted
pod/pvc-user created
pod/pvc-user condition met
hello
```

완전히 새 파드인데 `hello` 가 그대로 있다. 데이터가 파드가 아니라 PVC 에 있기 때문이다.

### 꼭 알아 둘 것

- **accessModes**: `ReadWriteOnce`(노드 한 대에서만 붙임) 가 대부분이다. 여러 노드의 파드가 같이 쓰려면 `ReadWriteMany` 를 지원하는 스토리지(NFS 등)가 필요하다
- **reclaimPolicy: Delete**: PVC 를 지우면 PV 와 **실제 데이터도 지워진다.** 지키고 싶으면 `Retain` 인 스토리지클래스를 쓴다
- **local-path 는 파드를 노드에 묶는다**: PV 가 특정 노드 디렉터리라서, 그 PVC 를 쓰는 파드는 그 노드로만 갈 수 있다. 그 노드가 꺼지면 파드는 다른 노드로 못 가고 Pending 이 된다(7편의 "거르기"에서 떨어진다)

## 5. 정리(실습 지우기)

기본 네임스페이스로 돌아온 뒤, `lab` 네임스페이스를 통째로 지운다. 안에 만든 디플로이먼트 · 서비스 · 파드 · 컨피그맵 · 시크릿 · PVC 가 다 같이 지워진다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

지우는 데 30초~1분쯤 걸린다. PVC 를 지우면 `Delete` 정책이라 PV 와 노드의 디렉터리도 같이 지워진다. 확인해 본다.

```bash
kubectl get pv
```

```text
No resources found
```

(다른 실습에서 만든 PV 가 있으면 그것만 나온다.) 만든 YAML 파일들(`my-web.yaml`, `conf.yaml`, `lonely.yaml`, `pvc-user.yaml`)은 필요 없으면 `rm` 으로 지운다.

## 6. 요약

- 파드는 바뀌는 것이고, **남아야 하는 것은 바깥에** 둔다
- 서비스는 엔드포인트슬라이스의 **`ready=true` 인 파드에만** 보낸다. 안 될 때는 목록이 비었는지, 다 `ready=false` 인지부터 본다
- 컨피그맵 · 시크릿을 **환경 변수로 넣으면 안 바뀌고, 파일로 넣으면 늦게 바뀐다.** 확실히 하려면 파드를 다시 띄운다(`rollout restart`)
- 시크릿은 base64 일 뿐이다. 지키는 건 권한과 저장 암호화다
- PVC 는 요청서, PV 는 실제 디스크, 스토리지클래스는 자동 발급기. `WaitForFirstConsumer` 의 Pending 은 정상이고, 파드를 붙이면 Bound 가 된다

다음 6편에서는 서비스가 실제로 어떻게 요청을 파드까지 보내는지, 파드 IP · kube-proxy · DNS 같은 네트워크 이야기를 본다.

{% include series.html %}
