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
그래서 파드가 바뀌어도 **남아 있어야 하는 것**은 파드 바깥에 따로 둔다. 이 글은 그 네 가지를 본다.

| 남아야 하는 것 | 파드 바깥에 두는 곳 |
|---|---|
| 파드를 부르는 주소 | 서비스 (Service) |
| 설정 값 | 컨피그맵 (ConfigMap) |
| 비밀번호 · 키 | 시크릿 (Secret) |
| 데이터 | 볼륨 · PVC · PV |

![가운데 파드. 왼쪽의 서비스가 고정 이름으로 요청을 받아 라벨이 맞는 파드로 보낸다. 위쪽의 컨피그맵과 시크릿은 환경 변수나 파일로 파드에 들어간다. 아래쪽의 PVC 는 PV 와 묶이고, PV 는 스토리지클래스가 만들어 준다](/assets/img/posts/k8s-basics-outside-pod.svg){: w="960" h="520" }
_파드는 바뀌어도, 바깥에 둔 것은 그대로 남는다_

## 1. 서비스: 바뀌는 파드 앞의 고정 주소

1편에서 본 것처럼 서비스는 **라벨이 맞는 파드들** 앞에 이름 하나와 IP 하나를 고정으로 만들어 준다. 여기서는 종류와, 실제로 요청이 어디로 가는지를 본다.

### 서비스는 "지금 준비된 파드 목록"을 들고 있다

서비스를 만들면 쿠버네티스는 라벨이 맞는 파드 중 **준비(Ready)된 것만** 골라 목록을 만든다. 이게 **엔드포인트슬라이스(EndpointSlice)** 다.

```bash
kubectl get endpointslice -l kubernetes.io/service-name=my-web
# NAME           ADDRESSTYPE   PORTS   ENDPOINTS
# my-web-x7k2p   IPv4          80      <파드 IP 3개>
```

- 파드가 죽거나 readinessProbe 에 떨어지면 목록에서 빠지고, 서비스는 그 파드로 보내지 않는다
- 서비스를 불렀는데 응답이 없으면 **이 목록이 비어 있는지**부터 본다. 비어 있으면 대개 서비스의 `selector` 와 파드 라벨이 안 맞거나, 파드가 아직 Ready 가 아니다

### 이름으로 부르기

클러스터 안에서는 DNS 이름으로 부른다.

- 같은 네임스페이스: `http://my-web`
- 다른 네임스페이스: `http://my-web.<네임스페이스>` 또는 끝까지 `my-web.<네임스페이스>.svc.cluster.local`

### 네 가지 종류

| 종류 | 어디서 부를 수 있나 | 쓰는 곳 |
|---|---|---|
| `ClusterIP` (기본) | 클러스터 **안**에서만 | 파드끼리 부를 때. 대부분 이것 |
| `NodePort` | 클러스터 밖에서 `노드IP:30000~32767` | 실습 · 시험용으로 밖에서 빨리 붙어 볼 때 |
| `LoadBalancer` | 밖에서 전용 IP 로 | 클라우드에서는 클라우드 로드밸런서가 붙는다. K3s 는 기본으로 들어 있는 ServiceLB 가 노드 IP 를 내준다 |
| 헤드리스 (`clusterIP: None`) | 안에서, **파드마다** 이름으로 | 스테이트풀셋. `db-0.db` 처럼 파드 하나를 콕 집어 부를 때(4편) |

웹 서비스를 도메인 · 경로별로 나눠 밖에 내놓을 때는 서비스 앞에 **인그레스(Ingress)** 를 하나 더 둔다. K3s 에는 Traefik 이 인그레스 컨트롤러로 기본 들어 있다.

## 2. 컨피그맵: 설정을 이미지 밖으로

설정 값(로그 수준, 접속할 주소, 설정 파일)을 이미지 안에 넣으면 값 하나 바꿀 때마다 이미지를 다시 만들어야 한다. 컨피그맵에 따로 두고 파드에 넣어 준다.

```bash
kubectl create configmap app-conf --from-literal=LEVEL=info
# 파일째로 넣을 때: --from-file=app.yaml
```

넣는 방법은 둘이다. **환경 변수**로 넣거나, **파일**로 붙이거나.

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
kubectl exec conf -- sh -c 'echo env=$LEVEL file=$(cat /etc/app/LEVEL)'
# env=info file=info
```

### 값을 바꾸면 파드에 언제 들어가나

둘의 차이는 **값을 바꿨을 때** 드러난다. 컨피그맵을 `debug` 로 바꾸고 10초마다 다시 봤다.

```bash
kubectl patch configmap app-conf -p '{"data":{"LEVEL":"debug"}}'
```

```text
10s env=info file=info
...
60s env=info file=info
70s env=info file=debug     ← 파일은 1분쯤 뒤에 바뀜
                            ← 환경 변수는 끝까지 info
```

- **환경 변수**: 컨테이너가 시작할 때 한 번 읽고 끝이다. **절대 안 바뀐다.** 파드를 다시 띄워야 한다
- **파일(볼륨)**: kubelet 이 주기적으로 맞춰 주어서 **조금 늦게(보통 1분 안팎) 바뀐다.** 단, `subPath` 로 파일 하나만 붙였으면 안 바뀐다
- 파일이 바뀌어도 **프로그램이 다시 읽어야** 반영된다. 대부분의 프로그램은 시작할 때 한 번만 읽는다

그래서 실무에서는 설정을 바꾼 뒤 그냥 파드를 다시 띄우는 경우가 많다.

```bash
kubectl rollout restart deploy/my-web     # 롤링 업데이트처럼 하나씩 다시 띄움
```

## 3. 시크릿: 비밀 값. 그런데 암호화는 아니다

비밀번호 · 토큰 · 인증서는 시크릿에 둔다. 넣는 방법은 컨피그맵과 똑같다(`secretKeyRef`, `secret` 볼륨).

```bash
kubectl create secret generic app-sec --from-literal=PASSWORD=hello123
kubectl get secret app-sec -o jsonpath='{.data.PASSWORD}'
# aGVsbG8xMjM=
echo aGVsbG8xMjM= | base64 -d
# hello123
```

> 시크릿 값은 **base64 로 바꿔 둔 것일 뿐 암호화가 아니다.** 시크릿을 읽을 권한이 있으면 누구나 원래 값을 본다. 지켜 주는 건 "권한(RBAC)으로 읽을 사람을 줄인다", "etcd 에 저장할 때 암호화를 켠다(따로 설정해야 함)" 정도다.
{: .prompt-danger }

- 시크릿 YAML 을 그대로 git 에 올리면 비밀번호를 올린 것과 같다. git 에는 Sealed Secrets · SOPS 같은 도구로 암호화한 것을 두거나, 아예 바깥 보관소(Vault 등)에서 가져온다
- 컨피그맵과 시크릿을 나누는 진짜 이유는 **권한을 따로 줄 수 있어서**다. 설정은 다 보게 하고 시크릿은 막는 식이다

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
# NAME                   PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
# local-path (default)   rancher.io/local-path   Delete          WaitForFirstConsumer
```

K3s 는 `local-path` 가 기본으로 들어 있다. PVC 를 만들면 노드 디스크에 디렉터리를 하나 만들어 PV 로 쓴다.

### PVC 가 Pending 인데 고장이 아니다

PVC 만 만들어 두면 이렇게 나온다.

```bash
kubectl get pvc lonely
# NAME     STATUS    VOLUME   CAPACITY   STORAGECLASS
# lonely   Pending                       local-path
kubectl describe pvc lonely | tail -2
#   Normal  WaitForFirstConsumer  ...  waiting for first consumer to be created before binding
```

`WaitForFirstConsumer` 는 **이 PVC 를 쓰는 파드가 생기고, 그 파드가 어느 노드로 갈지 정해진 뒤에** 디스크를 만든다는 뜻이다. 노드 디스크를 쓰는 방식이라 파드가 갈 노드를 먼저 알아야 하기 때문이다. 파드를 만들면 바로 `Bound` 가 된다.

### 꼭 알아 둘 것

- **accessModes**: `ReadWriteOnce`(노드 한 대에서만 붙임) 가 대부분이다. 여러 노드의 파드가 같이 쓰려면 `ReadWriteMany` 를 지원하는 스토리지(NFS 등)가 필요하다
- **reclaimPolicy: Delete**: PVC 를 지우면 PV 와 **실제 데이터도 지워진다.** 지키고 싶으면 `Retain` 인 스토리지클래스를 쓴다
- **local-path 는 파드를 노드에 묶는다**: PV 가 특정 노드 디렉터리라서, 그 PVC 를 쓰는 파드는 그 노드로만 갈 수 있다. 그 노드가 꺼지면 파드는 다른 노드로 못 가고 Pending 이 된다(7편의 "거르기"에서 떨어진다)

## 5. 정리

- 파드는 바뀌는 것이고, **남아야 하는 것은 바깥에** 둔다
- 서비스는 Ready 인 파드 목록(엔드포인트슬라이스)으로 보낸다. 안 될 때는 목록이 비었는지부터 본다
- 컨피그맵 · 시크릿을 **환경 변수로 넣으면 안 바뀌고, 파일로 넣으면 늦게 바뀐다.** 확실히 하려면 `rollout restart`
- 시크릿은 base64 일 뿐이다. 지키는 건 권한과 저장 암호화다
- PVC 는 요청서, PV 는 실제 디스크, 스토리지클래스는 자동 발급기. `WaitForFirstConsumer` 의 Pending 은 정상이다

다음 6편에서는 서비스가 실제로 어떻게 요청을 파드까지 보내는지, 파드 IP · kube-proxy · DNS 같은 네트워크 이야기를 본다.

{% include series.html %}
