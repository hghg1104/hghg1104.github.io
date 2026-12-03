---
title: "쿠버네티스 기초 1 — 쿠버네티스가 뭐고, 왜 쓰나"
date: 2026-11-27 15:00:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, k3s, container, pod, deployment, service, kubectl]
toc: true
series: 쿠버네티스 기초
series_order: 1
image:
  path: /assets/img/posts/k8s-basics-what-is-k8s.svg
  alt: 클러스터 · 노드 · 파드 구조
---

쿠버네티스를 처음 만졌을 때 가장 헷갈렸던 건 **용어**였다. 클러스터, 노드, 파드, 디플로이먼트, 서비스…
이 글은 그 용어들을 "무엇을 하는 것인지" 기준으로 하나씩 정리한 첫 편이다.

## 1. 한 줄로 말하면

> 쿠버네티스(Kubernetes, 줄여서 k8s)는 **여러 대의 컴퓨터에 컨테이너를 나눠 띄우고, 죽으면 다시 살려 주는 관리 프로그램**이다.

컨테이너 하나를 내 PC 에서 띄우는 건 `docker run` 이면 된다. 그런데 실제로는 이런 일이 생긴다.

- 서버가 여러 대인데, 어느 서버에 띄울지 사람이 정해야 한다
- 컨테이너가 죽으면 누가 다시 띄워 주나
- 같은 프로그램을 3개 띄워서 나눠 받게 하고 싶다
- 새 버전으로 바꿀 때 서비스가 끊기지 않게 하고 싶다

쿠버네티스는 이걸 사람 대신 한다. 사람은 **"이런 상태였으면 좋겠다"**(예: 이 이미지로 3개 떠 있어야 함)를 적어 주고, 쿠버네티스는 실제 상태를 계속 보면서 그 상태에 맞춘다.
이 "원하는 상태를 적어 두면 알아서 맞춘다"가 쿠버네티스를 이해하는 가장 중요한 생각이다.

## 2. 큰 그림: 클러스터와 노드

![쿠버네티스 클러스터 구조: kubectl 명령이 컨트롤 플레인(API 서버 · etcd · 스케줄러 · 컨트롤러)으로 들어가고, 노드 3대의 kubelet 이 파드를 띄운다](/assets/img/posts/k8s-basics-cluster.svg){: w="960" h="560" }
_클러스터 한 개 = 컨트롤 플레인(두뇌) + 노드 여러 대(일꾼)_

- **클러스터**: 쿠버네티스가 관리하는 컴퓨터 묶음 전체
- **노드**: 그 안의 컴퓨터 한 대(서버, VM, 라즈베리파이도 됨)
- **컨트롤 플레인**: 클러스터의 두뇌. 우리가 내리는 명령은 전부 **API 서버**로 들어간다
- **kubelet**: 노드마다 하나씩 도는 일꾼. "이 노드에 이 파드를 띄워라"를 받아 실제로 컨테이너를 띄운다

## 3. 꼭 알아야 할 오브젝트 4개

쿠버네티스에서는 관리하는 대상을 **오브젝트(리소스)**라고 부르고, 보통 YAML 파일로 적는다.

### 파드 (Pod)

- 쿠버네티스가 띄우는 **가장 작은 단위**. 컨테이너 1개(가끔 여러 개)를 감싼 것
- 파드마다 IP 가 하나씩 붙는다
- 파드는 **언제든 죽고 새로 생길 수 있다**. 새로 생기면 이름도 IP 도 바뀐다 ← 이게 중요하다

### 디플로이먼트 (Deployment)

- "이 파드를 **몇 개** 띄워 둬라"를 적는 것
- 파드가 죽으면 디플로이먼트가 알아서 새로 만든다
- 이미지 버전을 바꾸면 하나씩 바꿔 가며 끊김 없이 교체한다(롤링 업데이트)
- 실제로는 파드를 직접 만들기보다 디플로이먼트로 만드는 경우가 대부분이다

### 서비스 (Service)

- 파드는 IP 가 계속 바뀌니까, 다른 프로그램이 부를 **고정 주소**가 필요하다
- 서비스는 "이 라벨이 붙은 파드들" 앞에 고정 이름 · 주소를 하나 만들어 주고, 요청을 그 파드들에 나눠 준다
- 예: `http://my-web:80` 으로 부르면 지금 살아 있는 `my-web` 파드 중 하나로 간다

### 네임스페이스 (Namespace)

- 클러스터 안을 칸막이로 나누는 것. 시험용 · 운영용 · 팀별로 나눌 때 쓴다
- 이름은 네임스페이스 안에서만 겹치지 않으면 된다

> **라벨(label)** 이 이 오브젝트들을 이어 주는 끈이다. 디플로이먼트가 "내 파드"를 찾을 때도, 서비스가 "보낼 파드"를 찾을 때도 라벨로 찾는다.
{: .prompt-tip }

## 4. 직접 해 보기

연습용으로는 가벼운 쿠버네티스인 **K3s** 가 편하다. 리눅스 한 대에 명령 한 줄로 깔리고, 그 한 대가 바로 클러스터가 된다. 이 시리즈의 실습은 모두 여기서 만드는 K3s 를 기준으로 한다.

> **준비물**: 리눅스 한 대(Ubuntu 22.04 · 24.04 를 권함, CPU 2개 · 메모리 2GB 이상). 가상 머신이나 클라우드 VM 도 된다.
> Windows 의 **WSL2** 에서도 되지만 systemd 가 켜져 있어야 한다. `/etc/wsl.conf` 에 `[boot]` 아래 `systemd=true` 가 있는지 보고, 없으면 넣은 뒤 PowerShell 에서 `wsl --shutdown` 으로 껐다 켠다.
{: .prompt-info }

### ① K3s 설치

```bash
curl -sfL https://get.k3s.io | sh -
```

1분 안팎이면 끝난다. 잘 깔렸는지 본다.

```bash
sudo k3s kubectl get nodes
```

이렇게 **Ready** 가 나오면 성공이다. NAME 에는 내 컴퓨터 이름이 나온다.

```text
NAME      STATUS   ROLES                  AGE   VERSION
my-pc     Ready    control-plane,master   1m    v1.32.x+k3s1
```

### ② sudo 없이 kubectl 쓰게 하기

K3s 는 `kubectl` 도 같이 깔아 준다. 그런데 그냥 `kubectl get nodes` 를 치면 이런 오류가 난다.

```text
error: error loading config file "/etc/rancher/k3s/k3s.yaml": open /etc/rancher/k3s/k3s.yaml: permission denied
```

kubectl 은 **kubeconfig** 라는 파일에서 "어느 클러스터에 누구로 붙을지"를 읽는다(9편에서 자세히 본다). K3s 는 이 파일을 root 만 읽을 수 있는 곳에 두기 때문에, 내 계정용으로 한 부 복사해 둔다.

```bash
mkdir -p ~/.kube
sudo k3s kubectl config view --raw > ~/.kube/config
chmod 600 ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

이제 sudo 없이 된다.

```bash
kubectl get nodes
```

①과 같은 결과가 나오면 된다. **이 시리즈의 명령은 모두 이 상태(그냥 `kubectl`)를 기준으로 쓴다.**

> 이 파일은 클러스터 관리자 열쇠다. 남에게 주거나 공개 저장소에 올리지 않는다.
{: .prompt-warning }

### ③ 디플로이먼트와 서비스 만들기

아무 폴더에서나 `web.yaml` 파일을 만들고 아래 내용을 그대로 붙여 넣는다(`nano web.yaml` 로 열어서 붙여 넣고 `Ctrl+O`, `Enter`, `Ctrl+X`).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-web
spec:
  replicas: 3                 # 파드 3개를 원함
  selector:
    matchLabels: {app: my-web}
  template:                   # 이 틀로 파드를 찍어 냄
    metadata:
      labels: {app: my-web}   # 파드에 붙는 라벨
    spec:
      containers:
        - name: web
          image: nginx:1.27
          ports: [{containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata:
  name: my-web
spec:
  selector: {app: my-web}     # 이 라벨이 붙은 파드로 보냄
  ports: [{port: 80, targetPort: 80}]
```

```bash
kubectl apply -f web.yaml
```

```text
deployment.apps/my-web created
service/my-web created
```

만든 것을 본다.

```bash
kubectl get deploy,pod,svc
```

```text
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-web   3/3     3            3           20s

NAME                         READY   STATUS    RESTARTS   AGE
pod/my-web-796665c9-fmcd2    1/1     Running   0          20s
pod/my-web-796665c9-hxsjb    1/1     Running   0          20s
pod/my-web-796665c9-jsx8q    1/1     Running   0          20s

NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.43.0.1       <none>        443/TCP   5m
service/my-web       ClusterIP   10.43.188.253   <none>        80/TCP    20s
```

- 파드 이름 뒤쪽(`796665c9-fmcd2`)은 무작위라 내 화면과 다르다
- 처음에는 이미지를 받느라 STATUS 가 잠깐 `ContainerCreating` 이다. 몇십 초 뒤 다시 치면 `Running` 이 된다
- `service/kubernetes` 는 원래 있는 것이다(API 서버 주소)

### ④ "알아서 맞춘다" 확인하기

파드 하나를 일부러 지워 본다. 이름은 바로 위 `get` 결과에서 **아무거나 하나** 복사해서 넣는다.

```bash
kubectl delete pod my-web-796665c9-fmcd2     # ← 내 화면의 파드 이름으로 바꾼다
kubectl get pod
```

```text
NAME                    READY   STATUS    RESTARTS   AGE
my-web-796665c9-fhvnx   1/1     Running   0          1s     ← 방금 새로 생김
my-web-796665c9-hxsjb   1/1     Running   0          3m
my-web-796665c9-jsx8q   1/1     Running   0          3m
```

지운 파드는 사라지고, AGE 가 몇 초인 새 파드가 생겨서 다시 3개다. 3개를 원한다고 적어 뒀으니 디플로이먼트가 곧바로 하나를 새로 만든 것이다.

개수를 바꾸는 것도 "원하는 개수"만 고치면 된다.

```bash
kubectl scale deploy my-web --replicas=5
kubectl get pod
```

```text
NAME                    READY   STATUS    RESTARTS   AGE
my-web-796665c9-fhvnx   1/1     Running   0          9s
my-web-796665c9-hxsjb   1/1     Running   0          3m
my-web-796665c9-jsx8q   1/1     Running   0          3m
my-web-796665c9-mxz97   1/1     Running   0          5s     ← 새로 2개
my-web-796665c9-t4hc6   1/1     Running   0          5s
```

> `scale` 로 바꾼 개수는 `web.yaml` 에는 반영되지 않는다. 나중에 `kubectl apply -f web.yaml` 을 다시 하면 파일에 적힌 3개로 돌아간다. 파일과 클러스터가 다르면 헷갈리니, 실제로 쓸 때는 파일의 `replicas` 를 고치고 apply 하는 게 좋다.
{: .prompt-tip }

### ⑤ 서비스 이름으로 불러 보기

클러스터 안에 잠깐 쓸 파드 하나(`tmp`)를 띄워서, `my-web` 이라는 이름으로 접속해 본다.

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

nginx 첫 화면의 HTML 이 나오면 성공이다. 파드 IP 를 몰라도 `my-web` 이라는 이름으로 부를 수 있다. `--rm` 을 줬으니 `tmp` 파드는 끝나면 알아서 지워진다.

### ⑥ 정리

```bash
kubectl delete -f web.yaml
```

```text
deployment.apps "my-web" deleted
service "my-web" deleted
```

`kubectl get pod` 를 쳐서 `No resources found` 가 나오면 깨끗이 정리된 것이다. K3s 자체는 다음 편에서도 계속 쓰니 그대로 둔다.

> K3s 를 아예 지우고 싶으면 `/usr/local/bin/k3s-uninstall.sh` 를 실행한다.
{: .prompt-tip }

## 5. 자주 쓰는 kubectl 명령

| 하고 싶은 것 | 명령 |
|---|---|
| 목록 보기 | `kubectl get pod` (모든 네임스페이스는 `-A`, 노드까지 보려면 `-o wide`) |
| 자세히 보기(왜 안 뜨는지 볼 때) | `kubectl describe pod <이름>` |
| 로그 보기 | `kubectl logs <파드>` (이전에 죽은 것은 `--previous`) |
| 파드 안에 들어가기 | `kubectl exec -it <파드> -- sh` |
| 파일로 적용 · 삭제 | `kubectl apply -f x.yaml` / `kubectl delete -f x.yaml` |
| 네임스페이스 지정 | 아무 명령 뒤에 `-n <네임스페이스>` |

파드가 안 뜰 때는 거의 항상 `describe` 맨 아래 **Events** 에 이유가 있다(이미지를 못 받음, 자원 부족, 들어갈 노드 없음 등).

## 6. 처음에 헷갈렸던 것

- **파드를 지웠는데 다시 생겨요** → 디플로이먼트가 살려 낸 것이다. 정말 없애려면 디플로이먼트를 지운다.
- **파드 IP 로 불렀더니 다음 날 안 돼요** → 파드가 새로 생기면 IP 가 바뀐다. 서비스 이름으로 부른다.
- **`kubectl apply` 와 `create` 차이** → `create` 는 처음 만들 때만, `apply` 는 "이 파일 내용이 원하는 상태"라서 고친 뒤 다시 써도 된다. 보통 `apply` 를 쓴다.

다음 2편에서는 `kubectl apply` 한 줄이 클러스터 안에서 어떤 순서로 처리되는지(API 서버 → etcd → 컨트롤러 → 스케줄러 → kubelet) 본다.

{% include series.html %}
