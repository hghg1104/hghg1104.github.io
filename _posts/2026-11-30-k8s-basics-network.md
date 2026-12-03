---
title: "쿠버네티스 기초 6 — 네트워크: 파드 IP · kube-proxy · DNS · 인그레스 · 네트워크 정책"
date: 2026-11-30 10:50:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, network, cni, flannel, kube-proxy, iptables, coredns, ingress, networkpolicy]
toc: true
series: 쿠버네티스 기초
series_order: 6
image:
  path: /assets/img/posts/k8s-basics-network.svg
  alt: 노드 두 대에 파드가 각자 IP 를 갖고 cni0 브리지에 붙어 있고, 노드 사이는 flannel VXLAN 터널로 이어진다. 서비스 IP 는 각 노드의 iptables 규칙이 파드 IP 로 바꿔 주고, CoreDNS 가 서비스 이름을 서비스 IP 로 알려 준다
---

5편에서 "서비스는 Ready 인 파드 목록으로 보낸다"고 했다. 이번에는 그 **보내는 일을 실제로 누가, 어떻게 하는지** 본다.
쿠버네티스 네트워크는 층이 여러 개라서 한 번에 보면 복잡하다. 아래 순서로 한 층씩 올라간다.

1. 파드끼리: 파드 IP 와 CNI
2. 서비스: kube-proxy 와 iptables
3. 이름: CoreDNS
4. 밖에서 들어오기: NodePort · LoadBalancer · 인그레스
5. 막기: 네트워크 정책

명령은 전부 그대로 따라 칠 수 있게 적었다. 출력은 K3s 1.32(flannel) 클러스터에서 실제로 나온 것이다. IP · 파드 이름 끝자리는 내 화면과 다르게 나오는 게 정상이다.

![노드 두 대. 각 노드에 파드가 cni0 브리지로 붙어 있고, 노드 사이는 flannel VXLAN 터널로 이어진다. 서비스 web 은 실제 장치가 없는 주소이고, 각 노드의 iptables 가 이 주소로 가는 패킷을 파드 IP 하나로 바꾼다. CoreDNS 는 web 이라는 이름을 서비스 IP 로 알려 준다](/assets/img/posts/k8s-basics-network.svg){: w="960" h="540" }
_파드 IP 는 CNI 가, 서비스 IP 는 kube-proxy 가, 이름은 CoreDNS 가 맡는다_

## 0. 따라 하기 준비

> 1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 이번 편의 실습은 모두 **`lab` 네임스페이스** 안에서 하고, 맨 끝(7장)에서 네임스페이스째 지운다.
{: .prompt-info }

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

이번 편에 쓸 것은 두 가지다.

- `web`: nginx 파드 3개와, 그 앞의 서비스 `web`
- `client`: 요청을 보내 볼 파드 하나. `wget` · `ping` · `ip` 가 들어 있는 busybox 이미지

`web.yaml` 파일을 만들고 그대로 붙여 넣는다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports: [{containerPort: 80}]
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector: {app: web}
  ports: [{port: 80, targetPort: 80}]
```

`client.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  containers:
    - name: client
      image: busybox:1.36
      command: [sleep, "86400"]    # 하루 동안 가만히 있음. 안에 들어가 명령을 칠 용도
```

```bash
kubectl apply -f web.yaml -f client.yaml
kubectl get pod -o wide
```

```text
NAME                  READY   STATUS    RESTARTS   AGE   IP            NODE    ...
client                1/1     Running   0          20s   10.42.0.163   my-pc   ...
web-fd94f9f5b-4gkqc   1/1     Running   0          20s   10.42.0.164   my-pc   ...
web-fd94f9f5b-kvtvm   1/1     Running   0          20s   10.42.0.166   my-pc   ...
web-fd94f9f5b-qxj5t   1/1     Running   0          20s   10.42.0.165   my-pc   ...
```

4개 모두 `Running` 이 될 때까지 기다린다. 처음엔 이미지를 받느라 `ContainerCreating` 이 잠깐 보인다. 다 뜨고 나서 **10초쯤 더 기다린 뒤** 다음으로 간다(서비스 규칙이 깔리는 시간).

## 1. 파드끼리: 세 가지 약속

쿠버네티스는 네트워크를 직접 만들지 않는다. 대신 **이 세 가지만 지켜라**라는 약속만 정해 둔다.

1. 모든 파드는 **자기 IP** 를 하나씩 갖는다
2. 어느 노드에 있든 파드끼리는 **NAT 없이** 그 IP 로 바로 통신한다
3. 노드와 파드도 서로 IP 로 통신한다

이 약속을 실제로 지키게 만드는 건 **CNI 플러그인**이다(flannel, Calico, Cilium 등). 파드가 생길 때 kubelet 이 CNI 를 불러서 IP 를 받고 네트워크를 붙인다.

### "NAT 없이"를 확인해 보기

client 파드에서 `web` 으로 요청을 6번 보낸다.

```bash
kubectl exec client -- sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://web >/dev/null; done'
```

아무것도 안 나오면 정상이다(받은 내용을 버리게 했다). 이제 nginx 파드 3개의 접속 기록에서 **요청한 쪽 IP** 만 뽑아 센다.

```bash
for p in $(kubectl get pod -l app=web -o name); do kubectl logs $p | grep 'GET /' | awk '{print $1}'; done | sort | uniq -c
```

```text
      6 10.42.0.163
```

준비 단계의 `get pod -o wide` 에서 본 **client 파드 IP 그대로**다(내 화면의 client IP 와 비교해 본다). 중간에 노드 IP 로 바뀌지(NAT) 않았다. 그래서 파드 IP 로 접근을 제한하는 것(6장의 네트워크 정책)이 가능하다.

> `grep 'GET /'` 는 nginx 가 처음 켜질 때 찍는 안내 줄을 빼고 요청 줄만 고르는 것이다.
{: .prompt-tip }

### K3s 의 flannel 은 이렇게 한다

- 클러스터 전체 파드 대역(K3s 기본값 `10.42.0.0/16`)에서 **노드마다 `/24` 를 하나씩** 나눠 준다. 노드1은 `10.42.0.x`, 노드2는 `10.42.1.x` 식이다
- 노드 안에서는 파드들이 **`cni0` 브리지**에 붙는다. 같은 노드 파드끼리는 이 브리지로 바로 간다
- 다른 노드 파드로 갈 때는 **`flannel.1`(VXLAN)** 이 패킷을 한 번 감싸서 상대 노드로 보내고, 상대 노드가 풀어서 자기 파드에게 준다

파드 안에서 라우팅 표를 보면 이 구조가 그대로 보인다.

```bash
kubectl exec client -- ip route
```

```text
default via 10.42.0.1 dev eth0                          ← 밖으로 가는 건 노드(cni0)로
10.42.0.0/24 dev eth0 scope link  src 10.42.0.163       ← 같은 노드 파드는 바로
10.42.0.0/16 via 10.42.0.1 dev eth0                     ← 다른 노드 파드도 일단 노드로, 거기서 flannel 이 보냄
```

`10.42.0.1` 이 이 노드의 `cni0` 브리지 주소다. 노드가 1대면 다른 노드로 가는 일은 없지만, 길은 이렇게 미리 깔려 있다.

## 2. 서비스: 장치가 없는 IP

서비스를 만들면 ClusterIP(K3s 기본 대역 `10.43.0.0/16`)가 하나 붙는다.

```bash
kubectl get svc web
```

```text
NAME   TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.43.135.18   <none>        80/TCP    2m
```

그런데 이 IP 는 **어느 장치(네트워크 카드)에도 붙어 있지 않다.** 그래서 이런 일이 생긴다.

```bash
kubectl exec client -- wget -qO- http://web | grep title
```

```text
<title>Welcome to nginx!</title>          ← TCP 80 은 된다
```

```bash
kubectl exec client -- ping -c 2 web
```

```text
PING web (10.43.135.18): 56 data bytes

--- web ping statistics ---
2 packets transmitted, 0 packets received, 100% packet loss    ← ping 은 안 된다
command terminated with exit code 1
```

> **서비스 IP 로 ping 이 안 되는 건 정상이다**(아래의 iptables 방식 기준. ipvs 방식은 IP 를 장치에 붙여서 ping 이 되기도 한다). "서비스가 죽었나?" 하고 ping 으로 확인하면 헛걸음한다. 서비스는 `curl` · `wget` · `nc` 처럼 실제 포트로 확인한다.
{: .prompt-warning }

### 누가 서비스 IP 를 파드 IP 로 바꾸나: kube-proxy

모든 노드에서 **kube-proxy** 가 돈다(K3s 는 `k3s` 프로세스 안에 들어 있다). kube-proxy 는 서비스와 엔드포인트슬라이스를 지켜보다가, 노드의 **iptables 규칙**을 고쳐 둔다. 패킷이 서비스 IP 로 나가려는 순간, 커널이 이 규칙을 보고 목적지를 **파드 IP 하나로 바꿔 치기(DNAT)** 한다.

규칙을 직접 따라가 본다. 이건 파드 안이 아니라 **K3s 가 깔린 컴퓨터(노드)에서** 치는 명령이고, 관리자 권한이 필요해서 `sudo` 를 붙인다.

**1단계**: 서비스 IP:80 으로 가는 패킷이 어느 줄로 가는지 본다. `lab/web` 은 "lab 네임스페이스의 web 서비스"라는 뜻이다.

```bash
sudo iptables -t nat -S KUBE-SERVICES | grep "lab/web"
```

```text
-A KUBE-SERVICES -d 10.43.135.18/32 -p tcp -m comment --comment "lab/web cluster IP" -m tcp --dport 80 -j KUBE-SVC-JVHYC5ZONEZCMFDP
```

맨 끝의 `KUBE-SVC-...` 가 이 서비스 전용 줄 이름이다.

> **`KUBE-SVC-...` · `KUBE-SEP-...` 이름은 클러스터마다 다르다.** 아래 명령은 내 화면에 나온 이름을 복사해서 바꿔 넣는다.
{: .prompt-warning }

**2단계**: 그 줄을 열어 본다.

```bash
sudo iptables -t nat -S KUBE-SVC-JVHYC5ZONEZCMFDP     # ← 내 화면의 KUBE-SVC-... 이름으로
```

```text
-A KUBE-SVC-... --comment "lab/web -> 10.42.0.164:80" -m statistic --mode random --probability 0.33333333349 -j KUBE-SEP-J2TEYGS7OQY5DYA3   ← 1/3 확률로 첫째
-A KUBE-SVC-... --comment "lab/web -> 10.42.0.165:80" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-XYC376D2GCHUH2XR   ← 남은 것 중 1/2 로 둘째
-A KUBE-SVC-... --comment "lab/web -> 10.42.0.166:80" -j KUBE-SEP-4MCQXTHRBJ2XPUQ7                                                          ← 나머지는 셋째
```

(줄이 길어서 앞부분을 줄였다. `KUBE-MARK-MASQ` 로 끝나는 줄이 하나 더 있는데, 클러스터 밖에서 들어온 패킷용이라 여기선 넘어간다.)

**3단계**: 첫째 줄이 가리키는 `KUBE-SEP-...` 를 열어 본다.

```bash
sudo iptables -t nat -S KUBE-SEP-J2TEYGS7OQY5DYA3     # ← 2단계 첫 줄 끝의 KUBE-SEP-... 이름으로
```

```text
-A KUBE-SEP-J2TEYGS7OQY5DYA3 -p tcp -m comment --comment "lab/web" -m tcp -j DNAT --to-destination 10.42.0.164:80
```

`DNAT --to-destination 10.42.0.164:80` 이 "목적지를 이 파드 IP 로 바꿔라"다. 준비 단계에서 본 web 파드 IP 중 하나다.

1/3, 1/2, 나머지를 이어 붙이면 세 파드가 각각 1/3 씩 고르게 뽑힌다. 파드가 늘거나 줄면 kube-proxy 가 이 규칙을 다시 쓴다.

### 정말 무작위인지 보기

1장에서 보낸 요청 6개가 파드별로 몇 개씩 갔는지 센다.

```bash
for p in $(kubectl get pod -l app=web -o name); do echo "$p $(kubectl logs $p | grep -c 'GET /')"; done
```

```text
pod/web-fd94f9f5b-4gkqc 2
pod/web-fd94f9f5b-kvtvm 2
pod/web-fd94f9f5b-qxj5t 2
```

이번엔 2 · 2 · 2 로 고르게 갔지만, **매번 다르다.** 같은 실험을 다른 날 했을 때는 1 · 1 · 5 로 쏠리기도 했다. 차례로 돌아가며 보내는 게 아니라 주사위를 굴리는 것이라 그렇다. 1장 명령을 몇 번 더 치고 다시 세 보면 숫자가 바뀌는 걸 볼 수 있다.

여기서 알 수 있는 것:

- **서비스에는 "프록시 프로그램"이 없다.** 이름은 kube-proxy 지만, 실제로 패킷을 나르는 건 커널이다. 그래서 서비스를 거쳐도 거의 느려지지 않는다
- **고르게 "돌아가며" 보내지 않는다. 무작위다.** 요청이 적으면 한쪽으로 쏠려 보일 수 있다
- **연결 단위로 고른다.** 한 번 연결되면 그 연결은 계속 같은 파드로 간다. HTTP/2 · gRPC 처럼 연결 하나를 오래 쓰는 프로그램은 파드를 늘려도 **새 파드로 요청이 안 간다.** 이럴 때는 클라이언트 쪽에서 연결을 나누거나 서비스 메시 · L7 프록시를 쓴다

> kube-proxy 에는 iptables 말고 `ipvs`, `nftables` 방식도 있고, Cilium 처럼 eBPF 로 kube-proxy 를 아예 대신하는 CNI 도 있다. 서비스가 수천 개로 많아지면 iptables 규칙이 길어져서 다른 방식을 고른다. 하는 일(서비스 IP → 파드 IP)은 같다.
{: .prompt-info }

## 3. 이름: CoreDNS

`http://web` 처럼 이름으로 부를 수 있는 건 클러스터 안 DNS 서버인 **CoreDNS** 덕분이다. CoreDNS 도 서비스를 지켜보다가 `서비스이름.네임스페이스.svc.cluster.local → ClusterIP` 를 답해 준다.

파드 안의 `/etc/resolv.conf` 를 보면 kubelet 이 미리 적어 둔 설정이 있다.

```bash
kubectl exec client -- cat /etc/resolv.conf
```

```text
search lab.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.43.0.10
options ndots:5
```

- `nameserver 10.43.0.10` 이 CoreDNS 서비스 IP 다(K3s 기본값)
- `search` 줄 덕분에 짧은 이름이 다 된다. 맨 앞의 `lab` 은 이 파드가 있는 네임스페이스다

이름이 어느 IP 로 바뀌는지는 `ping` 의 **첫 줄**로 쉽게 볼 수 있다. 서비스 IP 라 응답은 안 오지만(2장), 첫 줄에 찾은 IP 가 찍힌다. `-c 1 -W 1` 은 "한 번만, 1초만 기다려라"다.

```bash
kubectl exec client -- ping -c 1 -W 1 web
kubectl exec client -- ping -c 1 -W 1 web.lab
kubectl exec client -- ping -c 1 -W 1 kubernetes.default
kubectl exec client -- ping -c 1 -W 1 nope-svc
```

```text
PING web (10.43.135.18): 56 data bytes
PING web.lab (10.43.135.18): 56 data bytes
PING kubernetes.default (10.43.0.1): 56 data bytes
ping: bad address 'nope-svc'
```

(각 명령 뒤에 `100% packet loss` 같은 줄이 더 나오는데, 위에서 말한 대로 정상이다. 첫 줄만 보면 된다.)

| 이렇게 부르면 | 실제로 찾는 이름 | 결과 |
|---|---|---|
| `web` | `web.lab.svc.cluster.local` | 같은 네임스페이스 서비스 |
| `web.lab` | `web.lab.svc.cluster.local` | 네임스페이스를 붙여서 |
| `kubernetes.default` | `kubernetes.default.svc.cluster.local` | 다른 네임스페이스(`default`) 서비스 |
| `nope-svc` | 어디에도 없음 | `bad address 'nope-svc'` |

### ndots:5 가 하는 일

`ndots:5` 는 **"이름에 점이 5개보다 적으면, 먼저 search 를 붙여 보고 나중에 그 이름 그대로 찾아라"** 는 뜻이다. 클러스터 안 이름에는 편하지만, 바깥 이름에서는 손해가 난다.

`api.github.com`(점 2개)을 찾으면 실제로는 이렇게 묻는다.

1. `api.github.com.lab.svc.cluster.local` → 없음
2. `api.github.com.svc.cluster.local` → 없음
3. `api.github.com.cluster.local` → 없음
4. `api.github.com` → 찾음

바깥 주소를 아주 자주 부르는 프로그램이라면 DNS 질문이 몇 배로 늘어난다. 이름 끝에 점을 찍어(`api.github.com.`) "이게 끝이다"라고 알려 주거나, 파드의 `dnsConfig` 에서 `ndots` 를 낮춘다.

### busybox nslookup 은 믿지 말 것

DNS 를 볼 때 흔히 `nslookup` 을 쓰는데, busybox 의 `nslookup` 은 search 규칙을 제대로 따르지 않는다. 직접 해 보면:

```bash
kubectl exec client -- nslookup web.lab
```

```text
** server can't find web.lab: NXDOMAIN
```

위에서 `ping web.lab` 은 멀쩡히 찾았는데 `nslookup` 은 없다고 한다. 끝까지 쓴 이름으로 물으면 된다.

```bash
kubectl exec client -- nslookup web.lab.svc.cluster.local
```

```text
Name:	web.lab.svc.cluster.local
Address: 10.43.135.18
```

> DNS 문제를 볼 때 busybox `nslookup` 결과만 보고 "DNS 가 고장났다"고 판단하지 않는다. 끝까지 쓴 이름(`web.lab.svc.cluster.local`)으로 묻거나, `ping` 첫 줄 · `wget` 같은 다른 도구로 한 번 더 확인한다.
{: .prompt-tip }

## 4. 밖에서 들어오기

ClusterIP 는 클러스터 **안**에서만 된다. 밖에서 들어오는 길은 세 가지다.

| 방법 | 어떻게 들어오나 | 언제 쓰나 |
|---|---|---|
| **NodePort** | 모든 노드의 `30000~32767` 중 한 포트를 열어 둠. `노드IP:포트` 로 오면 서비스로 넘김 | 실습 · 시험용, 앞에 따로 로드밸런서가 있을 때 |
| **LoadBalancer** | 바깥 로드밸런서 IP 를 하나 받아 옴. 안쪽은 NodePort 와 같음 | 클라우드. K3s 는 내장 ServiceLB 가 노드 IP 를 대신 내줌 |
| **인그레스(Ingress)** | 입구 하나(80 · 443)에서 **도메인 · 경로를 보고** 여러 서비스로 나눠 보냄 | 웹 서비스 여러 개를 한 입구로 |

> **노드 1대짜리 K3s 에서 LoadBalancer 를 만들 때**: 기본 설치에는 Traefik(아래 인그레스 컨트롤러)이 이미 LoadBalancer 로 노드의 **80 · 443 포트를 쓰고 있다.** 같은 포트로 LoadBalancer 서비스를 하나 더 만들면 자리가 없어서 `EXTERNAL-IP` 가 계속 `<pending>` 으로 남는다. 실습할 때는 8080 같은 다른 포트를 쓴다.
{: .prompt-warning }

서비스마다 LoadBalancer 를 하나씩 받으면 IP 와 비용이 서비스 수만큼 든다. 웹 서비스라면 보통 **인그레스 하나**를 두고 뒤에서 나눈다.

- 인그레스 리소스는 **규칙만 적은 것**이다. 실제로 받아서 나눠 주는 프로그램(**인그레스 컨트롤러**: Traefik, NGINX 등)이 따로 있어야 동작한다
- K3s 는 **Traefik 이 기본으로 들어 있다.** 다만 설치할 때 `--disable traefik` 으로 뺄 수도 있어서, 먼저 있는지 확인한다

```bash
kubectl get ingressclass
```

```text
NAME      CONTROLLER                      PARAMETERS   AGE
traefik   traefik.io/ingress-controller   <none>       1d
```

이렇게 `traefik` 이 보이면 인그레스를 쓸 수 있다. `No resources found` 가 나오면 인그레스 컨트롤러가 없는 것이라, 아래 인그레스를 만들어도 아무 일도 안 일어난다.

> 필자가 이 글에 쓴 클러스터는 Traefik 을 빼 두어서 `No resources found` 였다. 그래서 아래 인그레스는 **기본 K3s 기준으로 쓴 예시**이고, 직접 돌려 본 출력은 없다.
{: .prompt-info }

예를 들어 `shop.example.com` 으로 들어온 요청 중 `/api` 는 `api` 서비스로, 나머지는 `web` 서비스로 보내려면 이렇게 적는다. `site.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: site
spec:
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /api
            pathType: Prefix
            backend: {service: {name: api, port: {number: 80}}}
          - path: /
            pathType: Prefix
            backend: {service: {name: web, port: {number: 80}}}
```

Traefik 이 있는 K3s 라면 만들어서 확인해 볼 수 있다. `shop.example.com` 은 진짜 주소가 아니니, 요청에 `Host` 머리말을 직접 붙여서 "이 도메인으로 왔다"고 흉내 낸다. **K3s 가 깔린 컴퓨터에서** 친다.

```bash
kubectl apply -f site.yaml
curl -H 'Host: shop.example.com' http://localhost/
```

`/` 는 `web` 서비스로 가니까 nginx 첫 화면(`Welcome to nginx!`)이 나와야 한다. `api` 서비스는 만들지 않았으니 `curl -H 'Host: shop.example.com' http://localhost/api` 는 오류가 난다. 이렇게 **같은 입구(80)에서 경로를 보고 다른 서비스로 나눠 보내는 게** 인그레스다.

- 인그레스의 다음 판인 **Gateway API** 도 나와 있다. 새로 시작한다면 같이 살펴볼 만하다

## 5. 막기: 네트워크 정책

기본값은 **모두 열려 있다.** 어느 네임스페이스의 어느 파드든 다른 파드 IP 로 바로 붙을 수 있다. 이걸 막는 게 **네트워크 정책(NetworkPolicy)** 이다.

"web 파드에는 `role=frontend` 라벨이 붙은 파드만 들어올 수 있다"를 적어 본다. 한 단계씩 직접 확인한다. `wget` 의 `-T 3` 은 "3초만 기다리고 포기"다.

**① 정책 넣기 전**: 잘 된다.

```bash
kubectl exec client -- wget -qO- -T 3 http://web | grep title
```

```text
<title>Welcome to nginx!</title>
```

**② 정책 만들기**: `web-policy.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-allow-frontend
spec:
  podSelector: {matchLabels: {app: web}}     # 이 정책이 지키는 파드
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector: {matchLabels: {role: frontend}}   # 들어와도 되는 파드
      ports: [{port: 80}]
```

```bash
kubectl apply -f web-policy.yaml
```

```text
networkpolicy.networking.k8s.io/web-allow-frontend created
```

**③ 정책 넣은 뒤**: client 에는 `role=frontend` 라벨이 없으니 막힌다.

```bash
kubectl exec client -- wget -qO- -T 3 http://web
```

```text
wget: can't connect to remote host (10.43.135.18): Connection refused
command terminated with exit code 1
```

**④ client 에 라벨 붙이기**: 바로 열린다.

```bash
kubectl label pod client role=frontend
kubectl exec client -- wget -qO- -T 3 http://web | grep title
```

```text
pod/client labeled
<title>Welcome to nginx!</title>
```

**⑤ 다른 네임스페이스의 파드**: `default` 네임스페이스에 잠깐 파드(`other`)를 띄워서 `web.lab` 으로 보내 본다. `--rm` 이라 끝나면 알아서 지워진다.

```bash
kubectl run other -n default --rm -it --restart=Never --image=busybox:1.36 -- wget -qO- -T 3 http://web.lab
```

```text
If you don't see a command prompt, try pressing enter.
wget: can't connect to remote host (10.43.135.18): Connection refused
pod "other" deleted
```

첫 줄의 안내 문구는 신경 쓰지 않아도 된다. 다른 네임스페이스에서는 라벨이 없으니 막힌다.

정리하면:

```text
정책 넣기 전                          → OK
정책 넣은 뒤 (client 에 라벨 없음)      → 막힘
client 에 role=frontend 라벨 붙임      → OK
다른 네임스페이스 파드                  → 막힘 (Connection refused)
```

- 정책은 **고른 파드(`podSelector`)에만** 걸린다. 한 번이라도 고르면, 그 파드는 적힌 것만 허용하고 나머지는 다 막힌다
- `from` 의 `podSelector` 는 **같은 네임스페이스** 파드만 뜻한다. 다른 네임스페이스에서 받으려면 `namespaceSelector` 를 같이 쓴다
- 라벨로 허용하는 거라서, 라벨을 붙이면 바로 열린다. 누가 라벨을 붙일 수 있는지(9편의 권한)도 같이 생각해야 한다

> 네트워크 정책도 인그레스처럼 **규칙만 적은 것**이다. 지켜 줄 CNI 가 없으면 만들어도 아무 일도 안 일어난다. flannel 은 혼자서는 정책을 지키지 않는데, K3s 는 정책 컨트롤러(kube-router)를 같이 넣어 둬서 동작한다. 다른 클러스터에서 쓸 때는 CNI 가 지원하는지 먼저 확인한다.
{: .prompt-warning }

## 6. 정리: 층마다 누가 맡나

| 층 | 맡는 것 | 확인하는 법 |
|---|---|---|
| 파드 IP · 파드끼리 | CNI (K3s 는 flannel) | `kubectl get pod -o wide`, 파드 안 `ip route` |
| 서비스 IP → 파드 IP | kube-proxy 가 쓴 iptables 규칙 | 노드에서 `sudo iptables -t nat -S KUBE-SERVICES` |
| 이름 → 서비스 IP | CoreDNS | 파드 안 `/etc/resolv.conf`, `ping` 첫 줄, 끝까지 쓴 이름으로 `nslookup` |
| 밖 → 안 | NodePort · LoadBalancer · 인그레스 컨트롤러 | `kubectl get svc,ingress`, `kubectl get ingressclass` |
| 막기 | 네트워크 정책 + 지원하는 CNI | `kubectl get networkpolicy` |

서비스로 안 될 때는 아래에서 위로 본다. **파드 IP 로 직접 되나 → 엔드포인트슬라이스에 파드가 있나(5편) → 서비스 IP:포트로 되나 → 이름으로 되나 → 네트워크 정책이 막고 있나.**

이 구조를 알면 11편의 "엣지 장치 파드에서 서비스 이름이 안 된다"도 바로 이해된다. 장치 노드에는 kube-proxy 도, CoreDNS 로 가는 길도 없어서 2장 · 3장이 통째로 빠져 있는 것이다.

## 7. 치우기

`lab` 네임스페이스를 지우면 안에 만든 것(web, client, 네트워크 정책, 인그레스)이 한꺼번에 지워진다. 기본 네임스페이스도 `default` 로 되돌려 둔다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

지우는 데 몇십 초 걸릴 수 있다. `kubectl get namespace lab` 이 `NotFound` 를 내면 끝난 것이다. 만든 파일(`web.yaml` · `client.yaml` · `web-policy.yaml` · `site.yaml`)은 그냥 두거나 지워도 된다.

다음 7편에서는 파드가 **어느 노드로 가는지**, 스케줄러를 본다.

{% include series.html %}
