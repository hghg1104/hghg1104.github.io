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

예시는 K3s(flannel) 클러스터에서 직접 확인한 결과다. 주소는 지우고 `<IP>` 로 적었다.

![노드 두 대. 각 노드에 파드가 cni0 브리지로 붙어 있고, 노드 사이는 flannel VXLAN 터널로 이어진다. 서비스 web 은 실제 장치가 없는 주소이고, 각 노드의 iptables 가 이 주소로 가는 패킷을 파드 IP 하나로 바꾼다. CoreDNS 는 web 이라는 이름을 서비스 IP 로 알려 준다](/assets/img/posts/k8s-basics-network.svg){: w="960" h="540" }
_파드 IP 는 CNI 가, 서비스 IP 는 kube-proxy 가, 이름은 CoreDNS 가 맡는다_

## 1. 파드끼리: 세 가지 약속

쿠버네티스는 네트워크를 직접 만들지 않는다. 대신 **이 세 가지만 지켜라**라는 약속만 정해 둔다.

1. 모든 파드는 **자기 IP** 를 하나씩 갖는다
2. 어느 노드에 있든 파드끼리는 **NAT 없이** 그 IP 로 바로 통신한다
3. 노드와 파드도 서로 IP 로 통신한다

이 약속을 실제로 지키게 만드는 건 **CNI 플러그인**이다(flannel, Calico, Cilium 등). 파드가 생길 때 kubelet 이 CNI 를 불러서 IP 를 받고 네트워크를 붙인다.

### "NAT 없이"를 확인해 보기

client 파드에서 nginx 파드 3개로 요청을 보낸 뒤, nginx 접속 기록에서 **요청한 쪽 IP** 를 봤다.

```bash
kubectl exec client -- sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://web >/dev/null; done'
for p in $(kubectl get pod -l app=web -o name); do kubectl logs $p | awk '{print $1}'; done | sort | uniq -c
#   7 <client 파드 IP>
```

nginx 가 본 주소가 **client 파드 IP 그대로**다. 중간에 노드 IP 로 바뀌지(NAT) 않았다. 그래서 파드 IP 로 접근을 제한하는 것(5장의 네트워크 정책)이 가능하다.

### K3s 의 flannel 은 이렇게 한다

- 클러스터 전체 파드 대역(K3s 기본값 `10.42.0.0/16`)에서 **노드마다 `/24` 를 하나씩** 나눠 준다. 노드1은 `10.42.0.x`, 노드2는 `10.42.1.x` 식이다
- 노드 안에서는 파드들이 **`cni0` 브리지**에 붙는다. 같은 노드 파드끼리는 이 브리지로 바로 간다
- 다른 노드 파드로 갈 때는 **`flannel.1`(VXLAN)** 이 패킷을 한 번 감싸서 상대 노드로 보내고, 상대 노드가 풀어서 자기 파드에게 준다

파드 안에서 라우팅 표를 보면 이 구조가 그대로 보인다.

```bash
kubectl exec client -- ip route
# default via <cni0 IP> dev eth0         ← 밖으로 가는 건 노드(cni0)로
# <파드 대역>/24 dev eth0                ← 같은 노드 파드는 바로
# 10.42.0.0/16 via <cni0 IP> dev eth0    ← 다른 노드 파드도 일단 노드로, 거기서 flannel 이 보냄
```

## 2. 서비스: 장치가 없는 IP

서비스를 만들면 ClusterIP(K3s 기본 대역 `10.43.0.0/16`)가 하나 붙는다. 그런데 이 IP 는 **어느 장치(네트워크 카드)에도 붙어 있지 않다.** 그래서 이런 일이 생긴다.

```bash
kubectl exec client -- wget -qO- http://web | grep title
# <title>Welcome to nginx!</title>      ← TCP 80 은 된다

kubectl exec client -- ping -c 2 web
# 2 packets transmitted, 0 packets received, 100% packet loss   ← ping 은 안 된다
```

> **서비스 IP 로 ping 이 안 되는 건 정상이다**(아래의 iptables 방식 기준. ipvs 방식은 IP 를 장치에 붙여서 ping 이 되기도 한다). "서비스가 죽었나?" 하고 ping 으로 확인하면 헛걸음한다. 서비스는 `curl` · `wget` · `nc` 처럼 실제 포트로 확인한다.
{: .prompt-warning }

### 누가 서비스 IP 를 파드 IP 로 바꾸나: kube-proxy

모든 노드에서 **kube-proxy** 가 돈다(K3s 는 `k3s` 프로세스 안에 들어 있다). kube-proxy 는 서비스와 엔드포인트슬라이스를 지켜보다가, 노드의 **iptables 규칙**을 고쳐 둔다. 패킷이 서비스 IP 로 나가려는 순간, 커널이 이 규칙을 보고 목적지를 **파드 IP 하나로 바꿔 치기(DNAT)** 한다.

노드에서 규칙을 직접 따라가 봤다(파드 3개짜리 서비스 `web`).

```bash
# 1단계: 서비스 IP:80 으로 가는 패킷 → 이 서비스 전용 줄로
iptables -t nat -S KUBE-SERVICES | grep "lab/web"
# -A KUBE-SERVICES -d <ClusterIP>/32 -p tcp --dport 80 -j KUBE-SVC-KJ3C7DBTXXNVDJLL

# 2단계: 파드 3개 중 하나를 확률로 고름
iptables -t nat -S KUBE-SVC-KJ3C7DBTXXNVDJLL
# ... -m statistic --mode random --probability 0.33333333349 -j KUBE-SEP-NWUX...   ← 1/3 확률로 첫째
# ... -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-CTCC...   ← 남은 것 중 1/2 로 둘째
# ... -j KUBE-SEP-MLGU...                                                          ← 나머지는 셋째

# 3단계: 고른 파드 IP 로 목적지를 바꿈
iptables -t nat -S KUBE-SEP-NWUXWZ5JAK2BM3UZ
# ... -j DNAT --to-destination <파드 IP>:80
```

1/3, 1/2, 나머지를 이어 붙이면 세 파드가 각각 1/3 씩 고르게 뽑힌다. 파드가 늘거나 줄면 kube-proxy 가 이 규칙을 다시 쓴다.

여기서 알 수 있는 것:

- **서비스에는 "프록시 프로그램"이 없다.** 이름은 kube-proxy 지만, 실제로 패킷을 나르는 건 커널이다. 그래서 서비스를 거쳐도 거의 느려지지 않는다
- **고르게 "돌아가며" 보내지 않는다. 무작위다.** 위에서 요청 7개를 보냈을 때 파드별로 1 · 1 · 5 개로 갈렸다
- **연결 단위로 고른다.** 한 번 연결되면 그 연결은 계속 같은 파드로 간다. HTTP/2 · gRPC 처럼 연결 하나를 오래 쓰는 프로그램은 파드를 늘려도 **새 파드로 요청이 안 간다.** 이럴 때는 클라이언트 쪽에서 연결을 나누거나 서비스 메시 · L7 프록시를 쓴다

> kube-proxy 에는 iptables 말고 `ipvs`, `nftables` 방식도 있고, Cilium 처럼 eBPF 로 kube-proxy 를 아예 대신하는 CNI 도 있다. 서비스가 수천 개로 많아지면 iptables 규칙이 길어져서 다른 방식을 고른다. 하는 일(서비스 IP → 파드 IP)은 같다.
{: .prompt-info }

## 3. 이름: CoreDNS

`http://web` 처럼 이름으로 부를 수 있는 건 클러스터 안 DNS 서버인 **CoreDNS** 덕분이다. CoreDNS 도 서비스를 지켜보다가 `서비스이름.네임스페이스.svc.cluster.local → ClusterIP` 를 답해 준다.

파드 안의 `/etc/resolv.conf` 를 보면 kubelet 이 미리 적어 둔 설정이 있다.

```bash
kubectl exec client -- cat /etc/resolv.conf
# search lab.svc.cluster.local svc.cluster.local cluster.local
# nameserver <CoreDNS 서비스 IP>
# options ndots:5
```

`search` 줄 덕분에 짧은 이름이 다 된다.

| 이렇게 부르면 | 실제로 찾는 이름 | 결과 |
|---|---|---|
| `web` | `web.lab.svc.cluster.local` | 같은 네임스페이스 서비스 |
| `web.lab` | `web.lab.svc.cluster.local` | 네임스페이스를 붙여서 |
| `kubernetes.default` | `kubernetes.default.svc.cluster.local` | 다른 네임스페이스 서비스 |
| `nope-svc` | 어디에도 없음 | `bad address 'nope-svc'` |

### ndots:5 가 하는 일

`ndots:5` 는 **"이름에 점이 5개보다 적으면, 먼저 search 를 붙여 보고 나중에 그 이름 그대로 찾아라"** 는 뜻이다. 클러스터 안 이름에는 편하지만, 바깥 이름에서는 손해가 난다.

`api.github.com`(점 2개)을 찾으면 실제로는 이렇게 묻는다.

1. `api.github.com.lab.svc.cluster.local` → 없음
2. `api.github.com.svc.cluster.local` → 없음
3. `api.github.com.cluster.local` → 없음
4. `api.github.com` → 찾음

바깥 주소를 아주 자주 부르는 프로그램이라면 DNS 질문이 몇 배로 늘어난다. 이름 끝에 점을 찍어(`api.github.com.`) "이게 끝이다"라고 알려 주거나, 파드의 `dnsConfig` 에서 `ndots` 를 낮춘다.

> busybox 의 `nslookup` 은 이 search 규칙을 제대로 따르지 않을 때가 있다. 직접 해 보니 `nslookup web.lab` 은 실패했는데, 같은 파드에서 `ping web.lab` · `wget http://web.lab` 은 이름을 제대로 찾았다. DNS 를 볼 때 busybox `nslookup` 결과만 믿지 말고, 끝까지 쓴 이름(`web.lab.svc.cluster.local`)으로 보거나 다른 도구로 한 번 더 확인한다.
{: .prompt-tip }

## 4. 밖에서 들어오기

ClusterIP 는 클러스터 **안**에서만 된다. 밖에서 들어오는 길은 세 가지다.

| 방법 | 어떻게 들어오나 | 언제 쓰나 |
|---|---|---|
| **NodePort** | 모든 노드의 `30000~32767` 중 한 포트를 열어 둠. `노드IP:포트` 로 오면 서비스로 넘김 | 실습 · 시험용, 앞에 따로 로드밸런서가 있을 때 |
| **LoadBalancer** | 바깥 로드밸런서 IP 를 하나 받아 옴. 안쪽은 NodePort 와 같음 | 클라우드. K3s 는 내장 ServiceLB 가 노드 IP 를 대신 내줌 |
| **인그레스(Ingress)** | 입구 하나(80 · 443)에서 **도메인 · 경로를 보고** 여러 서비스로 나눠 보냄 | 웹 서비스 여러 개를 한 입구로 |

서비스마다 LoadBalancer 를 하나씩 받으면 IP 와 비용이 서비스 수만큼 든다. 웹 서비스라면 보통 **인그레스 하나**를 두고 뒤에서 나눈다.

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

- 인그레스 리소스는 **규칙만 적은 것**이다. 실제로 받아서 나눠 주는 프로그램(**인그레스 컨트롤러**: Traefik, NGINX 등)이 따로 있어야 동작한다
- K3s 는 Traefik 이 기본으로 들어 있다. 설치할 때 `--disable traefik` 으로 뺄 수 있어서, 클러스터마다 있는지 먼저 확인한다(`kubectl get ingressclass`). 이번에 쓴 클러스터도 Traefik 을 빼 둬서 비어 있었다
- 인그레스의 다음 판인 **Gateway API** 도 나와 있다. 새로 시작한다면 같이 살펴볼 만하다

## 5. 막기: 네트워크 정책

기본값은 **모두 열려 있다.** 어느 네임스페이스의 어느 파드든 다른 파드 IP 로 바로 붙을 수 있다. 이걸 막는 게 **네트워크 정책(NetworkPolicy)** 이다.

"web 파드에는 `role=frontend` 라벨이 붙은 파드만 들어올 수 있다"를 적어 봤다.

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
| 서비스 IP → 파드 IP | kube-proxy 가 쓴 iptables 규칙 | 노드에서 `iptables -t nat -S KUBE-SERVICES` |
| 이름 → 서비스 IP | CoreDNS | 파드 안 `/etc/resolv.conf`, 끝까지 쓴 이름으로 찾기 |
| 밖 → 안 | NodePort · LoadBalancer · 인그레스 컨트롤러 | `kubectl get svc,ingress`, `kubectl get ingressclass` |
| 막기 | 네트워크 정책 + 지원하는 CNI | `kubectl get networkpolicy` |

서비스로 안 될 때는 아래에서 위로 본다. **파드 IP 로 직접 되나 → 엔드포인트슬라이스에 파드가 있나(5편) → 서비스 IP:포트로 되나 → 이름으로 되나 → 네트워크 정책이 막고 있나.**

이 구조를 알면 11편의 "엣지 장치 파드에서 서비스 이름이 안 된다"도 바로 이해된다. 장치 노드에는 kube-proxy 도, CoreDNS 로 가는 길도 없어서 2장 · 3장이 통째로 빠져 있는 것이다.

다음 7편에서는 파드가 **어느 노드로 가는지**, 스케줄러를 본다.

{% include series.html %}
