---
title: "쿠버네티스 심화 7 — 네트워크 깊이: CNI · VXLAN · iptables · IPVS · conntrack"
date: 2026-12-21 16:00:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, cni, veth, network-namespace, flannel, vxlan, kindnet, kube-proxy, iptables, ipvs, nftables, conntrack, kind]
toc: true
series: 쿠버네티스 심화
series_order: 7
image:
  path: /assets/img/posts/k8s-advanced-network.svg
  alt: 노드 두 대 사이를 파드 패킷이 지나가는 길. 파드의 eth0 은 veth 짝으로 노드에 이어지고, flannel 은 cni0 브리지와 flannel.1 VXLAN 장치를 거쳐 파드 패킷을 노드 IP 의 UDP 8472 패킷으로 감싸 보낸다. kindnet 은 감싸지 않고 노드 IP 로 바로 라우팅한다. 아래에는 kube-proxy 가 서비스 IP 를 파드 IP 로 바꾸는 세 방식 iptables · IPVS · nftables 와, 바꾼 기록을 들고 있는 conntrack 이 있다
---

[기초 6편]({% post_url 2026-11-30-k8s-basics-network %})에서 쿠버네티스 네트워크의 약속 세 가지(파드마다 IP, NAT 없이 통신, 노드와 파드도 통신)와, kube-proxy 가 iptables 로 서비스 IP 를 파드 IP 로 바꾸는 규칙을 따라갔다. 그때 "다른 노드로 갈 때는 flannel.1(VXLAN)이 한 번 감싸서 보낸다"고 **말로만** 했다. 노드가 한 대뿐이라 볼 수 없었다.

이번에는 노드 3대짜리 kind 클러스터 둘을 나란히 놓고 직접 본다.

- **CNI 가 파드에 무엇을 만들어 주나**: network namespace, veth 짝, 브리지
- **노드 사이를 어떻게 건너가나**: 감싸지 않고 라우팅(kindnet) vs 감싸서 보내기(flannel VXLAN). 패킷을 잡아서 비교한다
- **서비스 IP 를 누가 어떻게 바꾸나**: kube-proxy 의 세 모드 iptables · IPVS · nftables
- **바꾼 기록은 어디 남나**: conntrack

![노드 사이 파드 패킷의 길과 서비스 IP 를 바꾸는 세 방식](/assets/img/posts/k8s-advanced-network.svg){: w="960" h="540" }
_파드 패킷은 veth → (브리지) → 노드로 나온다. 노드 사이는 라우팅하거나 감싸서 건너고, 서비스 IP 는 kube-proxy 규칙이 파드 IP 로 바꾼다_

## 0. 따라 하기 전에

> [심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#0-따라-하기-전에-이번에는-kind-로) 0장의 **kind 클러스터 `lab-k8s`**(컨트롤 플레인 1 + 워커 2)와 **`lab` 네임스페이스**를 그대로 쓴다. 여기에 **flannel 을 올린 클러스터 `lab-net`** 을 하나 더 만든다. 결과는 kind v0.33.0 · 쿠버네티스 v1.37 에서 실제로 친 것이다. 파드 IP · 노드 IP · 체인 이름은 컴퓨터마다 다르니 **내 화면의 값으로 바꿔 넣는다.**
{: .prompt-info }

### 두 클러스터를 부르기 쉽게

클러스터 둘을 오가므로, 명령마다 컨텍스트를 붙이는 줄임말을 만든다. 이 터미널에서만 유효하다.

```bash
alias k1='kubectl --context kind-lab-k8s -n lab'    # kindnet 클러스터
alias k2='kubectl --context kind-lab-net -n lab'    # flannel 클러스터
k1 get pods
```

`lab-k8s` 의 `lab` 이 비어 있으면 `No resources found in lab namespace.` 가 나온다. 앞 편에서 치우지 않은 게 남아 있으면 `k1 delete all --all` 로 비운다.

### flannel 클러스터 `lab-net` 만들기

kind 는 기본으로 **kindnet** 이라는 CNI 를 깐다. 이번엔 그걸 끄고(`disableDefaultCNI`) flannel 을 직접 올린다. kube-proxy 는 처음엔 **IPVS** 모드로 둔다(5장에서 nftables 로 바꾼다). 실습 파일은 폴더 하나에 모은다.

```bash
mkdir -p ~/lab-net && cd ~/lab-net
```

**kind-net.yaml**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lab-net
networking:
  disableDefaultCNI: true      # kindnet 을 깔지 않는다
  podSubnet: 10.244.0.0/16     # flannel 기본값과 맞춘다
  kubeProxyMode: ipvs
nodes:
- role: control-plane
- role: worker
- role: worker
```

```bash
kind create cluster --config kind-net.yaml
kubectl --context kind-lab-net get nodes
```

```text
NAME                    STATUS     ROLES           AGE   VERSION
lab-net-control-plane   NotReady   control-plane   32s   v1.37.0
lab-net-worker          NotReady   <none>          18s   v1.37.0
lab-net-worker2         NotReady   <none>          18s   v1.37.0
```

**NotReady 가 정상이다.** CNI 가 없으면 kubelet 이 노드를 Ready 로 올리지 않는다.

flannel 은 노드에 **`bridge` 플러그인 실행 파일**이 있어야 한다. kind 노드 이미지에는 kindnet 이 쓰는 `ptp` · `host-local` · `loopback` · `portmap` 만 들어 있다. [CNI 공식 플러그인 묶음](https://github.com/containernetworking/plugins/releases)을 받아 각 노드의 `/opt/cni/bin` 에 `bridge` 만 넣는다.

```bash
curl -sLo cni-plugins.tgz https://github.com/containernetworking/plugins/releases/download/v1.10.0/cni-plugins-linux-amd64-v1.10.0.tgz
for n in lab-net-control-plane lab-net-worker lab-net-worker2; do
  docker cp cni-plugins.tgz $n:/opt/cni-plugins.tgz
  docker exec $n sh -c 'tar -xzf /opt/cni-plugins.tgz -C /opt/cni/bin ./bridge && rm /opt/cni-plugins.tgz'
done
docker exec lab-net-worker ls /opt/cni/bin
```

```text
bridge
host-local
loopback
portmap
ptp
```

> 처음에 노드의 `/tmp` 로 복사했더니 압축 풀기에서 `Cannot open: No such file or directory` 가 났다. kind 노드의 `/tmp` 는 따로 붙인 메모리 파일 시스템(tmpfs)이라 `docker cp` 가 그 안에 못 넣는다. 그래서 `/opt` 로 복사한다.
{: .prompt-tip }

[flannel](https://github.com/flannel-io/flannel) 을 올린다.

```bash
kubectl --context kind-lab-net apply -f https://github.com/flannel-io/flannel/releases/download/v0.29.0/kube-flannel.yml
kubectl --context kind-lab-net -n kube-flannel rollout status ds/kube-flannel-ds
kubectl --context kind-lab-net get nodes
```

```text
daemon set "kube-flannel-ds" successfully rolled out
NAME                    STATUS   ROLES           AGE   VERSION
lab-net-control-plane   Ready    control-plane   43s   v1.37.0
lab-net-worker          Ready    <none>          29s   v1.37.0
lab-net-worker2         Ready    <none>          29s   v1.37.0
```

flannel 이 뜨기 직전에 CoreDNS 파드의 이벤트를 보면 이런 줄이 남아 있다.

```text
Warning  FailedCreatePodSandBox  10s   kubelet  Failed to create pod sandbox: rpc error: code = Unknown desc = failed to setup network for sandbox "f2530de0...": plugin type="flannel" failed (add): failed to load flannel 'subnet.env' file: open /run/flannel/subnet.env: no such file or directory. Check the flannel pod log for this node.
```

kubelet → 런타임 → **CNI 플러그인 `flannel` 의 `add`** 를 불렀는데, flannel 데몬이 아직 이 노드의 대역 파일(`subnet.env`)을 안 써서 실패했다는 뜻이다. **CNI 는 파드를 만들 때마다 불리는 실행 파일**이라는 것이 이 한 줄에 다 들어 있다. 데몬이 뜨자 CoreDNS 는 저절로 `Running` 이 됐다. 이런 `ContainerCreating` 고장을 읽는 법은 [팁 4편]({% post_url 2026-12-21-k8s-tip-debug-order %}#장면--containercreating-에서-안-넘어간다)에 있다.

새 클러스터에도 `lab` 네임스페이스를 만든다.

```bash
kubectl --context kind-lab-net create namespace lab
```

### 두 클러스터에 같은 앱 올리기

- `web`: 자기 파드 이름을 돌려주는 작은 서버([agnhost](https://github.com/kubernetes/kubernetes/tree/master/test/images/agnhost) `netexec`) 3개
- `web` 서비스: 80 → 8080
- `client`: 요청을 보낼 busybox. **worker 노드에 고정**한다(`nodeName`)

**app.yaml** (`NODE` 자리는 아래 명령이 바꿔 넣는다)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  namespace: lab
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
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: ScheduleAnyway
        labelSelector:
          matchLabels:
            app: web
      containers:
      - name: web
        image: registry.k8s.io/e2e-test-images/agnhost:2.53
        args: ["netexec", "--http-port=8080"]
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
---
apiVersion: v1
kind: Service
metadata:
  name: web
  namespace: lab
spec:
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
---
apiVersion: v1
kind: Pod
metadata:
  name: client
  namespace: lab
spec:
  nodeName: NODE
  containers:
  - name: client
    image: busybox:1.37
    command: ["sleep", "infinity"]
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
```

```bash
sed 's/NODE/lab-k8s-worker/' app.yaml | kubectl --context kind-lab-k8s apply -f -
sed 's/NODE/lab-net-worker/' app.yaml | kubectl --context kind-lab-net apply -f -
k1 get pods -o wide
k2 get pods -o wide
```

```text
NAME                   READY   STATUS    RESTARTS   AGE   IP            NODE              ...
client                 1/1     Running   0          40s   10.244.2.18   lab-k8s-worker
web-695f7fc98c-4dvcf   1/1     Running   0          40s   10.244.1.21   lab-k8s-worker2
web-695f7fc98c-9z2zc   1/1     Running   0          40s   10.244.2.19   lab-k8s-worker
web-695f7fc98c-ql9vz   1/1     Running   0          40s   10.244.1.22   lab-k8s-worker2
NAME                   READY   STATUS    RESTARTS   AGE   IP            NODE              ...
client                 1/1     Running   0          40s   10.244.1.2    lab-net-worker
web-695f7fc98c-2gllb   1/1     Running   0          40s   10.244.2.2    lab-net-worker2
web-695f7fc98c-6hnvr   1/1     Running   0          40s   10.244.1.3    lab-net-worker
web-695f7fc98c-8bxmb   1/1     Running   0          40s   10.244.2.3    lab-net-worker2
```

두 클러스터 모두 **worker 에 client 와 web 1개, worker2 에 web 2개**가 놓였다. web 이 컨트롤 플레인에 안 간 건 컨트롤 플레인의 taint 때문이다([기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %})).

노드마다 받은 파드 대역(podCIDR)도 본다. **노드 하나에 `/24` 하나**다.

```bash
kubectl --context kind-lab-net get nodes -o custom-columns=NAME:.metadata.name,PODCIDR:.spec.podCIDR
```

```text
NAME                    PODCIDR
lab-net-control-plane   10.244.0.0/24
lab-net-worker          10.244.1.0/24
lab-net-worker2         10.244.2.0/24
```

## 1. CNI 가 파드에 만들어 주는 것

### 설정은 파일, 플러그인은 실행 파일

kubelet 이 파드를 만들면 런타임(containerd)이 **`/etc/cni/net.d` 의 설정 파일**을 읽고, 거기 적힌 이름의 **실행 파일을 `/opt/cni/bin` 에서 찾아 실행**한다. 이 약속이 [CNI 명세](https://www.cni.dev/docs/spec/)다. kindnet 노드의 설정을 본다.

```bash
docker exec lab-k8s-worker cat /etc/cni/net.d/10-kindnet.conflist
```

```json
{
	"cniVersion": "0.3.1",
	"name": "kindnet",
	"plugins": [
	{
		"type": "ptp",
		"ipMasq": false,
		"ipam": {
			"type": "host-local",
			"dataDir": "/run/cni-ipam-state",
			"routes": [
				{ "dst": "0.0.0.0/0" }
			],
			"ranges": [
				[ { "subnet": "10.244.2.0/24" } ]
			]
		}
		,
		"mtu": 1500
	},
	{
		"type": "portmap",
		"capabilities": {
			"portMappings": true
		}
	}
	]
}
```

(빈 줄은 줄였다.) 플러그인이 **사슬(chain)** 로 이어져 있다.

| 플러그인 | 하는 일 |
|---|---|
| `ptp` | 파드와 노드를 **veth 짝 하나로 1:1 연결**한다(point-to-point) |
| `host-local`(IPAM) | 이 노드의 대역 `10.244.2.0/24` 에서 **IP 하나를 골라** 준다. 고른 기록은 `dataDir` 에 파일로 남긴다 |
| `portmap` | `hostPort` 를 쓰는 파드에 노드 포트를 연결한다 |

flannel 노드는 이렇다.

```bash
docker exec lab-net-worker cat /etc/cni/net.d/10-flannel.conflist
```

```json
{
  "name": "cbr0",
  "cniVersion": "1.0.0",
  "plugins": [
    {
      "type": "flannel",
      "delegate": {
        "hairpinMode": true,
        "isDefaultGateway": true
      }
    },
    {
      "type": "portmap",
      "capabilities": {
        "portMappings": true
      }
    }
  ]
}
```

`flannel` 플러그인은 스스로 다 하지 않고 `/run/flannel/subnet.env` 를 읽어 **`bridge` 플러그인에게 넘긴다**(delegate). 0장에서 `bridge` 실행 파일을 넣어야 했던 이유다.

```bash
docker exec lab-net-worker cat /run/flannel/subnet.env
```

```text
FLANNEL_NETWORK=10.244.0.0/16
FLANNEL_SUBNET=10.244.1.1/24
FLANNEL_MTU=1450
FLANNEL_IPMASQ=true
```

`FLANNEL_MTU=1450` 은 3장에서 다시 본다.

### 파드의 eth0 은 노드의 veth 와 짝이다

파드 안에서 인터페이스를 본다.

```bash
k1 exec client -- ip addr show eth0
```

```text
2: eth0@if19: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue qlen 1000
    link/ether 7e:67:c6:c3:fa:f8 brd ff:ff:ff:ff:ff:ff
    inet 10.244.2.18/24 brd 10.244.2.255 scope global eth0
```

`eth0@if19` 는 "**반대쪽 끝이 19번 인터페이스**"라는 뜻이다. 그 19번은 노드에 있다.

```bash
docker exec lab-k8s-worker ip -o link | grep '^19:'
```

```text
19: veth7ee038a2@if2: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mo...
```

[veth](https://man7.org/linux/man-pages/man4/veth.4.html) 는 **양 끝이 이어진 가상 랜선**이다. 한쪽(`eth0`)은 파드의 network namespace 안에, 다른 쪽(`veth7ee038a2`)은 노드에 있다. 노드 쪽 이름 뒤의 `@if2` 는 파드 안의 2번(`eth0`)을 가리킨다.

그 namespace 는 [심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})에서 본 **파드 샌드박스(pause)** 가 들고 있다. 런타임에게 물어보면 경로가 나온다.

```bash
docker exec lab-k8s-worker sh -c '
P=$(crictl pods --name client -q)
N=$(crictl inspectp $P | grep -o "cni-[a-z0-9-]*" | head -1)
echo $N
ip netns exec $N ip -br addr'
```

```text
cni-69aba15e-6263-241c-2c24-7307a2528dee
lo               UNKNOWN        127.0.0.1/8 ::1/128
eth0@if19        UP             10.244.2.18/24 fe80::7c67:c6ff:fec3:faf8/64
```

노드에서 `ip netns exec` 로 들어가도 파드 안에서 본 것과 같다. **파드의 네트워크 = 노드의 network namespace 하나 + veth 짝 하나**다. 파드 안 컨테이너가 여럿이어도 이 namespace 하나를 같이 쓴다. 그래서 같은 파드의 컨테이너끼리는 `localhost` 로 통한다.

### ptp 와 bridge: 노드 쪽 모양이 다르다

노드에서 본 인터페이스와 라우팅이다. 먼저 kindnet(ptp).

```bash
docker exec lab-k8s-worker ip route
```

```text
default via 172.18.0.1 dev eth0
10.244.0.0/24 via 172.18.0.6 dev eth0
10.244.1.0/24 via 172.18.0.7 dev eth0
10.244.2.18 dev veth7ee038a2 scope host
10.244.2.19 dev veth115582d9 scope host
172.18.0.0/16 dev eth0 proto kernel scope link src 172.18.0.8
```

**파드마다 `/32` 경로가 하나씩** 있다(`10.244.2.18 dev veth7ee038a2`). 브리지 없이 veth 로 바로 보낸다. 다른 노드의 대역은 그 노드 IP 로 보낸다(2장).

flannel(bridge)은 이렇다.

```bash
docker exec lab-net-worker ip -br link
docker exec lab-net-worker bridge link
docker exec lab-net-worker ip route
```

```text
eth0@if1057      UP             1a:05:ba:9e:53:b5 <BROADCAST,MULTICAST,UP,LOWER_UP>
kube-ipvs0       DOWN           e6:55:fc:9f:f3:08 <BROADCAST,NOARP>
flannel.1        UNKNOWN        6a:54:e0:da:da:6d <BROADCAST,MULTICAST,UP,LOWER_UP>
cni0             UP             7e:1b:eb:11:bc:29 <BROADCAST,MULTICAST,UP,LOWER_UP>
vethbeffced9@if2 UP             6e:f4:b1:85:b4:df <BROADCAST,MULTICAST,UP,LOWER_UP>
veth720be580@if2 UP             ca:3b:2d:4d:8a:b7 <BROADCAST,MULTICAST,UP,LOWER_UP>

6: vethbeffced9@eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 master cni0 state forwarding priority 32 cost 2
7: veth720be580@eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 master cni0 state forwarding priority 32 cost 2

default via 172.18.0.1 dev eth0
10.244.0.0/24 via 10.244.0.0 dev flannel.1 proto 77 onlink
10.244.1.0/24 dev cni0 proto kernel scope link src 10.244.1.1
10.244.2.0/24 via 10.244.2.0 dev flannel.1 proto 77 onlink
172.18.0.0/16 dev eth0 proto kernel scope link src 172.18.0.11
```

(출력 사이 빈 줄은 명령 구분이다.)

- veth 들이 **`master cni0`**, 즉 `cni0` 브리지에 꽂혀 있다. 같은 노드 파드끼리는 이 브리지(스위치)로 오간다
- 내 대역 `10.244.1.0/24` 는 `cni0` 으로, **다른 노드 대역은 `flannel.1`** 로 간다
- `kube-ipvs0` 는 5장의 IPVS 모드가 만든 장치다

| | kindnet (`ptp`) | flannel (`bridge`) |
|---|---|---|
| 노드 안 연결 | 파드마다 veth + `/32` 경로 | veth 를 `cni0` 브리지에 꽂음 |
| 다른 노드로 | 노드 IP 로 **그냥 라우팅** | `flannel.1` 이 **감싸서** 보냄 |
| MTU | 1500 | 1450 |

참고로 kind 노드의 `eth0@if1057` 도 veth 다. kind 노드 자체가 Docker 컨테이너라서, **Docker 가 만든 veth 안에 쿠버네티스가 만든 veth 가 또 있는** 구조다.

## 2. 노드 사이: 그냥 보내기 vs 감싸서 보내기

client(worker)에서 **worker2 에 있는 web 파드**로 ping 을 보내고, 그동안 **client 쪽 노드의 eth0** 에서 패킷을 잡는다.

kind 노드 이미지에는 `tcpdump` 가 없다. 그래서 네트워크 도구가 다 든 [netshoot](https://github.com/nicolaka/netshoot) 컨테이너를 **노드 컨테이너의 네트워크에 붙여서**(`--net container:노드이름`) 띄운다. 노드 안에서 친 것과 같다.

### kindnet: 파드 IP 가 그대로 지나간다

터미널 A:

```bash
docker run --rm --net container:lab-k8s-worker nicolaka/netshoot tcpdump -nn -i eth0 -c 2 icmp
```

터미널 B(web 파드 IP 는 `k1 get pods -o wide` 에서 worker2 에 있는 것으로):

```bash
k1 exec client -- ping -c 1 10.244.1.21
```

터미널 A:

```text
listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
07:46:43.013545 IP 10.244.2.18 > 10.244.1.21: ICMP echo request, id 32, seq 0, length 64
07:46:43.013620 IP 10.244.1.21 > 10.244.2.18: ICMP echo reply, id 32, seq 0, length 64
2 packets captured
```

노드의 바깥 랜(`eth0`)에 **파드 IP 가 그대로** 실려 나간다. 1장의 라우팅 표에 있던 `10.244.1.0/24 via 172.18.0.7` 덕분이다. 상대 노드 IP 를 다음 목적지로 삼아 그냥 넘긴다.

이 방식은 **노드들이 같은 L2 네트워크**(같은 스위치 아래)에 있어야 된다. 중간에 라우터가 있으면, 그 라우터는 `10.244.x.x` 가 어디 있는지 모르니 버린다. 클라우드나 여러 망에 걸친 클러스터에서 그대로 쓰기 어려운 이유다.

### flannel VXLAN: 노드 IP 의 UDP 로 감싼다

터미널 A:

```bash
docker run --rm --net container:lab-net-worker nicolaka/netshoot tcpdump -nn -v -i eth0 -c 2 udp port 8472
```

터미널 B:

```bash
k2 exec client -- ping -c 1 10.244.2.2
```

터미널 A:

```text
07:46:42.948014 IP (tos 0x0, ttl 64, id 45275, offset 0, flags [none], proto UDP (17), length 134)
    172.18.0.11.56109 > 172.18.0.9.8472: VXLAN, flags [I] (0x08), vni 1
IP (tos 0x0, ttl 63, id 23306, offset 0, flags [DF], proto ICMP (1), length 84)
    10.244.1.2 > 10.244.2.2: ICMP echo request, id 32, seq 0, length 64
07:46:42.948107 IP (tos 0x0, ttl 64, id 42971, offset 0, flags [none], proto UDP (17), length 134)
    172.18.0.9.56109 > 172.18.0.11.8472: VXLAN, flags [I] (0x08), vni 1
IP (tos 0x0, ttl 63, id 51845, offset 0, flags [none], proto ICMP (1), length 84)
    10.244.2.2 > 10.244.1.2: ICMP echo reply, id 32, seq 0, length 64
```

한 패킷이 **두 겹**이다.

- 바깥: `172.18.0.11 → 172.18.0.9`, UDP 포트 **8472**, `VXLAN ... vni 1`. **노드 IP 끼리** 주고받는 평범한 UDP 다
- 안쪽: `10.244.1.2 → 10.244.2.2` ICMP. **원래 파드 패킷이 통째로** 들어 있다

바깥 길이 134, 안쪽 길이 84. **50바이트가 더 붙었다**(바깥 IP 20 + UDP 8 + VXLAN 8 + 안쪽 이더넷 14). 중간 네트워크는 노드 IP 만 알면 되니 라우터를 건너도 된다. [VXLAN](https://datatracker.ietf.org/doc/html/rfc7348) 은 원래 데이터센터에서 **L2 망을 L3 위에 펼치려고** 만든 방식이다.

### 누가 감싸나: `flannel.1`

```bash
docker exec lab-net-worker ip -d link show flannel.1
```

```text
4: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN mode DEFAULT group default
    link/ether 6a:54:e0:da:da:6d brd ff:ff:ff:ff:ff:ff promiscuity 0 allmulti 0 minmtu 68 maxmtu 65535
    vxlan id 1 local 172.18.0.11 dev eth0 srcport 0 0 dstport 8472 ttl auto ageing 300 ... nolearning ...
```

커널의 **VXLAN 장치**다. `vxlan id 1`(= 위의 `vni 1`), 내 노드 IP `local 172.18.0.11`, 목적지 포트 `8472`. flannel 데몬은 장치를 만들고 표를 채울 뿐이고, **감싸고 푸는 건 커널**이 한다.

그 표가 두 개다.

```bash
docker exec lab-net-worker ip neigh show dev flannel.1
docker exec lab-net-worker bridge fdb show dev flannel.1
docker exec lab-net-worker2 ip -br addr show eth0
```

```text
10.244.2.0 lladdr 02:77:b8:d3:88:ba PERMANENT
10.244.0.0 lladdr 9a:5d:9c:90:a2:ca PERMANENT
02:77:b8:d3:88:ba dst 172.18.0.9 self permanent
9a:5d:9c:90:a2:ca dst 172.18.0.10 self permanent
eth0@if1055      UP             172.18.0.9/16
```

1. 라우팅: `10.244.2.0/24 via 10.244.2.0 dev flannel.1` (1장)
2. **neigh(ARP)**: `10.244.2.0` 의 MAC 은 `02:77:b8:d3:88:ba` → 안쪽 이더넷 헤더의 목적지
3. **fdb(전달 표)**: 그 MAC 은 `dst 172.18.0.9` → 바깥 IP 헤더의 목적지. worker2 의 eth0 IP 와 같다

`nolearning` · `PERMANENT` 는 "**배우지 말고, 데몬이 적어 준 대로만 보내라**"는 뜻이다. 노드가 늘면 flannel 이 API 서버에서 노드 목록을 보고(노드마다 `flannel.alpha.coreos.com/backend-data` · `public-ip` annotation 에 VXLAN 장치 정보와 노드 IP 가 적혀 있다) 이 표에 줄을 더한다.

### MTU 1450 의 이유

감싸면 50바이트가 붙는다. 노드 랜 MTU 가 1500 이면, 파드가 1500 짜리를 보내는 순간 1550 이 되어 넘친다. 그래서 flannel 은 파드 쪽 MTU 를 **1500 − 50 = 1450** 으로 줄여 둔다. 파드 안에서도 그렇게 보인다.

```bash
k2 exec client -- ip addr show eth0 | head -1
k1 exec client -- ip addr show eth0 | head -1
```

```text
2: eth0@if6: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1450 qdisc noqueue qlen 1000
2: eth0@if19: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1500 qdisc noqueue qlen 1000
```

> **"작은 요청은 되는데 큰 응답만 멈춘다"** 는 MTU 문제의 전형적인 증상이다. 노드 랜이 이미 1500 보다 작은 곳(VPN · 일부 클라우드)에 VXLAN 을 얹으면 생긴다. CNI 의 MTU 를 노드 랜 MTU − 오버헤드로 맞춘다. 엣지에서 노드가 VPN 너머에 있으면 특히 확인한다([엣지 컴퓨팅 기초 3편]({% post_url 2026-12-03-edge-basics-challenges %}#1-끊기는-네트워크)).
{: .prompt-warning }

### 정리: 노드 사이를 건너는 방법

| 방식 | 예 | 장점 | 조건 · 비용 |
|---|---|---|---|
| 그냥 라우팅 | kindnet, flannel `host-gw`, Calico BGP | 감싸지 않아 빠르고 MTU 그대로 | 노드끼리 L2 로 붙어 있거나, 라우터가 파드 대역을 알아야(BGP) |
| 감싸기(오버레이) | flannel `vxlan`(K3s 기본), Calico VXLAN · IPIP | 노드 IP 만 통하면 어디서든 | 50바이트 · 감싸고 푸는 CPU, 패킷 잡을 때 두 겹 |

[K3s 의 flannel 기본 백엔드](https://docs.k3s.io/networking/basic-network-options)가 vxlan 이다. 기초 6편의 K3s 도 노드를 늘리면 위와 같은 UDP 8472 패킷이 오간다. 노드 사이 방화벽에서 **UDP 8472 를 열어야** 하는 이유다.

## 3. 서비스 IP 를 바꾸는 세 방식

이제 파드 → **서비스 IP** 로 가는 길이다. 기초 6편에서 본 대로 서비스 IP 는 장치에 없는 IP 이고, 노드의 kube-proxy 가 깔아 둔 규칙이 파드 IP 로 바꾼다(DNAT). 그 규칙의 **모양**이 모드마다 다르다.

### iptables 모드 (`lab-k8s`)

```bash
k1 get svc web
```

```text
NAME   TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.96.236.131   <none>        80/TCP    40s
```

기초 6편처럼 체인을 따라간다. 이번엔 한 번에 펼친다.

```bash
docker exec lab-k8s-worker sh -c '
C=$(iptables -t nat -S KUBE-SERVICES | grep "lab/web" | grep -o "KUBE-SVC-[A-Z0-9]*" | head -1)
iptables -t nat -S $C
for s in $(iptables -t nat -S $C | grep -o "KUBE-SEP-[A-Z0-9]*" | sort -u); do iptables -t nat -S $s | grep DNAT; done'
```

```text
-N KUBE-SVC-JVHYC5ZONEZCMFDP
-A KUBE-SVC-JVHYC5ZONEZCMFDP ! -s 10.244.0.0/16 -d 10.96.236.131/32 -p tcp -m comment --comment "lab/web cluster IP" -m tcp --dport 80 -j KUBE-MARK-MASQ
-A KUBE-SVC-JVHYC5ZONEZCMFDP -m comment --comment "lab/web -> 10.244.1.21:8080" -m statistic --mode random --probability 0.33333333349 -j KUBE-SEP-WYNLPVYTONW5VABG
-A KUBE-SVC-JVHYC5ZONEZCMFDP -m comment --comment "lab/web -> 10.244.1.22:8080" -m statistic --mode random --probability 0.50000000000 -j KUBE-SEP-TP4SN6XDDE4ZDQCB
-A KUBE-SVC-JVHYC5ZONEZCMFDP -m comment --comment "lab/web -> 10.244.2.19:8080" -j KUBE-SEP-HMTH4IVQZTKUITRA
-A KUBE-SEP-HMTH4IVQZTKUITRA -p tcp -m comment --comment "lab/web" -m tcp -j DNAT --to-destination 10.244.2.19:8080
-A KUBE-SEP-TP4SN6XDDE4ZDQCB -p tcp -m comment --comment "lab/web" -m tcp -j DNAT --to-destination 10.244.1.22:8080
-A KUBE-SEP-WYNLPVYTONW5VABG -p tcp -m comment --comment "lab/web" -m tcp -j DNAT --to-destination 10.244.1.21:8080
```

- 고르는 법: **확률 사슬**(1/3 → 남은 것의 1/2 → 나머지). 패킷이 규칙을 **위에서부터 하나씩** 지나간다
- 첫 줄의 `! -s 10.244.0.0/16 ... KUBE-MARK-MASQ`: 파드 대역 **밖**에서 서비스로 온 패킷에 표시를 해 두었다가, 나갈 때 출발지를 노드 IP 로 바꾼다(SNAT). 응답이 같은 길로 돌아오게 하려는 것이다

이 노드의 nat 표에는 서비스 몇 개뿐인데도 규칙이 58줄이다.

```bash
docker exec lab-k8s-worker sh -c 'iptables-save -t nat | grep -c "^-A"'
```

```text
58
```

서비스 · 엔드포인트가 수천 개가 되면 규칙이 수만 줄이 된다. 첫 패킷마다 줄을 차례로 훑고, 하나만 바뀌어도 표를 통째로 다시 쓴다. 큰 클러스터에서 iptables 모드가 느려지는 이유다.

### IPVS 모드 (`lab-net`, 처음 상태)

[IPVS](https://kubernetes.io/docs/reference/networking/virtual-ips/#proxy-mode-ipvs) 는 커널 안의 **L4 부하 분산기**다. 규칙을 줄줄이 훑지 않고 **해시 표에서 서비스를 바로 찾는다.**

```bash
k2 get svc web
docker exec lab-net-worker ip -br addr show kube-ipvs0
```

```text
NAME   TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)   AGE
web    ClusterIP   10.96.27.55   <none>        80/TCP    40s
kube-ipvs0       DOWN           10.96.0.10/32 10.96.0.1/32 10.96.27.55/32
```

IPVS 모드는 **서비스 IP 를 `kube-ipvs0` 라는 가짜 장치에 실제로 붙인다.** 노드 커널이 "이 IP 는 내 것"이라고 받아야 IPVS 가 가로챌 수 있기 때문이다(기초 6편 경고 상자에서 "ipvs 방식은 ping 이 되기도 한다"고 한 이유다). 표는 `ipvsadm` 으로 본다. kind 노드에 없으니 netshoot 으로 본다.

```bash
docker run --rm --net container:lab-net-worker --privileged nicolaka/netshoot ipvsadm -Ln -t 10.96.27.55:80
```

```text
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
TCP  10.96.27.55:80 rr
  -> 10.244.1.3:8080              Masq    1      0          0
  -> 10.244.2.2:8080              Masq    1      0          0
  -> 10.244.2.3:8080              Masq    1      0          0
```

서비스 하나에 파드 셋. 고르는 법은 `rr`(round robin, 차례대로)이다. 6번 불러 본다.

```bash
for i in 1 2 3 4 5 6; do k2 exec client -- wget -qO- http://web/hostname; echo; done
```

```text
web-695f7fc98c-6hnvr
web-695f7fc98c-8bxmb
web-695f7fc98c-2gllb
web-695f7fc98c-6hnvr
web-695f7fc98c-8bxmb
web-695f7fc98c-2gllb
```

**정확히 차례대로** 돈다. iptables 모드(무작위)에서 같은 걸 하면 순서가 들쭉날쭉하다(4장 첫 출력).

> **IPVS 모드는 v1.35 부터 지원 중단 예고(deprecated) 상태다.** [공식 문서](https://kubernetes.io/docs/reference/networking/virtual-ips/#proxy-mode-ipvs)에 따르면 v1.40 부터 기본으로 꺼지고(기능 게이트 `KubeProxyIPVS` 로 다시 켤 수 있음), v1.43 에서 빠진다. 새로 쓴다면 아래 nftables 다.
{: .prompt-warning }

### nftables 모드 (`lab-net` 을 바꿔서)

[nftables](https://kubernetes.io/docs/reference/networking/virtual-ips/#proxy-mode-nftables) 는 iptables 의 뒤를 잇는 커널 패킷 필터다(커널 5.13 이상 필요). kube-proxy 설정을 바꾸고 다시 띄운다.

```bash
kubectl --context kind-lab-net -n kube-system get cm kube-proxy -o yaml \
  | sed 's/mode: ipvs/mode: nftables/' \
  | kubectl --context kind-lab-net apply -f -
kubectl --context kind-lab-net -n kube-system rollout restart ds/kube-proxy
kubectl --context kind-lab-net -n kube-system rollout status ds/kube-proxy
```

```text
configmap/kube-proxy configured
daemonset.apps/kube-proxy restarted
...
daemon set "kube-proxy" successfully rolled out
```

새 kube-proxy 는 **앞 모드가 남긴 것부터 치운다.**

```bash
docker exec lab-net-worker ip -br addr show kube-ipvs0
docker run --rm --net container:lab-net-worker --privileged nicolaka/netshoot ipvsadm -Ln
docker exec lab-net-worker nft list tables
```

```text
Device "kube-ipvs0" does not exist.
IP Virtual Server version 1.2.1 (size=4096)
Prot LocalAddress:Port Scheduler Flags
  -> RemoteAddress:Port           Forward Weight ActiveConn InActConn
table ip nat
table ip mangle
table ip filter
table ip6 mangle
table ip6 nat
table ip6 filter
table ip kube-proxy
table ip6 kube-proxy
```

`kube-ipvs0` 와 IPVS 표가 비었고, **`kube-proxy` 라는 nftables 표**가 새로 생겼다. kube-proxy 로그에는 `"Failed to execute iptables-restore" ... CHAIN_DEL failed (Device or resource busy): chain KUBE-MARK-MASQ` 같은 오류가 몇 줄 찍혔다. 옛 iptables 체인을 지우려는데 아직 다른 규칙이 그 체인을 가리키고 있어서 못 지웠다는 뜻이고, 이어서 `"Using nftables Proxier"` 로 정상 동작했다.

nftables 모드의 입구다.

```bash
docker exec lab-net-worker nft list chain ip kube-proxy services
docker exec lab-net-worker nft list map ip kube-proxy service-ips
```

```text
table ip kube-proxy {
	chain services {
		ip daddr @cluster-ips ip saddr != 10.244.0.0/16 meta mark set meta mark | 0x00004000 comment "masquerade clusterIP traffic from outside cluster"
		ip daddr . meta l4proto . th dport vmap @service-ips
		ip daddr @nodeport-ips meta l4proto . th dport vmap @service-nodeports
	}
}
table ip kube-proxy {
	map service-ips {
		type ipv4_addr . inet_proto . inet_service : verdict
		comment "ClusterIP, ExternalIP and LoadBalancer IP traffic"
		elements = { 10.96.0.10 . tcp . 53 : goto service-NWBZK7IH-kube-system/kube-dns/tcp/dns-tcp,
			     10.96.0.10 . udp . 53 : goto service-FY5PMXPG-kube-system/kube-dns/udp/dns,
			     10.96.27.55 . tcp . 80 : goto service-3Z2W35HT-lab/web/tcp/,
			     10.96.0.1 . tcp . 443 : goto service-2QRHZV4L-default/kubernetes/tcp/https,
			     10.96.0.10 . tcp . 9153 : goto service-AS2KJYAD-kube-system/kube-dns/tcp/metrics }
	}
}
```

`services` 체인의 둘째 줄이 핵심이다. **(목적지 IP, 프로토콜, 포트) 세 개를 열쇠로 `service-ips` 지도(map)에서 한 번에 찾아** 그 서비스의 체인으로 간다. iptables 처럼 서비스마다 한 줄씩 훑지 않는다. web 서비스의 체인을 본다.

```bash
docker exec lab-net-worker sh -c 'nft list table ip kube-proxy | grep -A2 "chain service-.*lab/web/tcp/ {"'
```

```text
	chain service-3Z2W35HT-lab/web/tcp/ {
		meta l4proto tcp dnat ip to numgen random mod 3 map { 0 : 10.244.1.3 . 8080, 1 : 10.244.2.2 . 8080, 2 : 10.244.2.3 . 8080 }
	}
```

**0~2 중 무작위 수를 하나 뽑아서(`numgen random mod 3`) 그 번호의 파드로 DNAT** 한다. iptables 의 확률 사슬과 같은 결과를 줄 하나로 낸다.

| | iptables | IPVS | nftables |
|---|---|---|---|
| 서비스 찾기 | 규칙을 위에서부터 훑음 | 해시 표 | 지도(map) 한 번 |
| 파드 고르기 | 확률 사슬(무작위) | `rr` 등 여러 알고리즘 | `numgen random` |
| 바뀔 때 | 표를 통째로 다시 씀 | 바뀐 것만 | 바뀐 것만 |
| 서비스 IP | 장치에 없음 | `kube-ipvs0` 에 붙음 | 장치에 없음 |
| 지금 | 기본값 | 지원 중단 예고 | 권장(커널 5.13+) |

어느 모드든 **실제 DNAT 는 커널(netfilter)이 한다.** kube-proxy 는 규칙을 적는 쪽이지, 패킷이 kube-proxy 프로세스를 지나가지 않는다. 그래서 kube-proxy 가 잠깐 죽어도 **이미 적힌 규칙대로는 계속 통한다.** 새 서비스 · 바뀐 엔드포인트만 반영이 안 된다.

> 모드를 바꾸기 전, 쓰는 기능이 nftables 에서 다르게 동작하는지 [옮길 때 주의할 점](https://kubernetes.io/docs/reference/networking/virtual-ips/#migrating-from-iptables-mode-to-nftables)을 본다. 예를 들어 NodePort 가 기본으로 **노드의 주 IP 에서만** 열린다(iptables 모드는 노드의 모든 IP).
{: .prompt-tip }

## 4. conntrack: 바꾼 기록

DNAT 는 **연결의 첫 패킷**에서만 규칙을 본다. 그다음 패킷과 응답은 커널의 연결 추적 표 [conntrack](https://conntrack-tools.netfilter.org/) 을 보고 같은 파드로 보낸다. 응답이 돌아올 때 출발지를 다시 서비스 IP 로 되돌려 주는 것도 이 표다.

`lab-k8s` 에서 서비스를 6번 부르고, client 가 있는 노드의 표를 본다.

```bash
for i in 1 2 3 4 5 6; do k1 exec client -- wget -qO- http://web/hostname; echo; done
docker exec lab-k8s-worker conntrack -L -d 10.96.236.131
```

```text
web-695f7fc98c-ql9vz
web-695f7fc98c-9z2zc
web-695f7fc98c-ql9vz
web-695f7fc98c-9z2zc
web-695f7fc98c-ql9vz
web-695f7fc98c-4dvcf
tcp      6 119 TIME_WAIT src=10.244.2.18 dst=10.96.236.131 sport=59206 dport=80 src=10.244.1.22 dst=10.244.2.18 sport=8080 dport=59206 [ASSURED] mark=0 use=1
tcp      6 119 TIME_WAIT src=10.244.2.18 dst=10.96.236.131 sport=59180 dport=80 src=10.244.1.22 dst=10.244.2.18 sport=8080 dport=59180 [ASSURED] mark=0 use=1
tcp      6 119 TIME_WAIT src=10.244.2.18 dst=10.96.236.131 sport=59200 dport=80 src=10.244.2.19 dst=10.244.2.18 sport=8080 dport=59200 [ASSURED] mark=0 use=1
tcp      6 119 TIME_WAIT src=10.244.2.18 dst=10.96.236.131 sport=59194 dport=80 src=10.244.2.19 dst=10.244.2.18 sport=8080 dport=59194 [ASSURED] mark=0 use=1
tcp      6 119 TIME_WAIT src=10.244.2.18 dst=10.96.236.131 sport=59196 dport=80 src=10.244.1.22 dst=10.244.2.18 sport=8080 dport=59196 [ASSURED] mark=0 use=1
tcp      6 119 TIME_WAIT src=10.244.2.18 dst=10.96.236.131 sport=59218 dport=80 src=10.244.1.21 dst=10.244.2.18 sport=8080 dport=59218 [ASSURED] mark=0 use=1
conntrack v1.4.8 (conntrack-tools): 6 flow entries have been shown.
```

한 줄이 연결 하나다. 앞쪽 `src · dst` 와 뒤쪽 `src · dst` 를 나눠 읽는다.

| 부분 | 값 | 뜻 |
|---|---|---|
| 보낸 그대로 | `src=10.244.2.18 dst=10.96.236.131 dport=80` | client 는 **서비스 IP:80** 으로 보냈다 |
| 돌아올 모양 | `src=10.244.1.22 ... sport=8080` | 실제 답은 **파드 IP:8080** 에서 온다 = DNAT 결과 |
| `TIME_WAIT` · `119` | | 연결은 끝났고, 119초 뒤에 줄이 지워진다 |
| `[ASSURED]` | | 양쪽에서 패킷이 오간 확실한 연결 |

iptables 모드라 고르는 순서가 무작위다(`ql9vz` 3번, `9z2zc` 2번, `4dvcf` 1번). 6번이면 이렇게 치우칠 수 있다. 3장의 IPVS `rr` 과 견줘 본다. nftables 로 바꾼 `lab-net` 에서도 표 모양은 같다. **어느 모드든 DNAT 기록은 conntrack 이 들고 있다.**

### conntrack 때문에 생기는 문제

- **표가 꽉 찬다**: 연결이 아주 많은 노드에서 표가 차면 새 연결의 패킷이 **버려진다.** 커널 로그(`dmesg`)에 `nf_conntrack: table full, dropping packet` 이 찍힌다. 크기와 지금 개수는 아래로 본다. kube-proxy 는 CPU 수에 맞춰 최대값을 올려 둔다(`conntrack.maxPerCore` 설정)

  ```bash
  docker exec lab-k8s-worker sh -c 'cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max'
  ```

  ```text
  43
  655360
  ```

- **UDP 의 낡은 줄**: UDP 는 "연결 끝"이 없어서 줄이 시간으로만 사라진다. 파드가 바뀌었는데 옛 파드로 가는 줄이 남아 있으면 그쪽으로 계속 보낸다. 그래서 kube-proxy 는 엔드포인트가 빠지면 **그 UDP 줄을 직접 지운다.** DNS(UDP 53)가 대표적인 피해자다. kube-proxy 가 일을 못 하는 상황이면 `conntrack -D` 로 손으로 지운다
- **통계**: `conntrack -S` 의 `insert_failed` · `drop` 이 늘어나면 표 충돌이나 꽉 참을 의심한다

```bash
docker exec lab-k8s-worker conntrack -S | head -3
```

```text
cpu=0   	found=0 invalid=0 insert=0 insert_failed=0 drop=0 early_drop=0 error=0 search_restart=0 clash_resolve=0 chaintoolong=0
cpu=1   	found=0 invalid=0 insert=0 insert_failed=0 drop=0 early_drop=0 error=0 search_restart=0 clash_resolve=0 chaintoolong=0
cpu=2   	found=0 invalid=0 insert=0 insert_failed=0 drop=0 early_drop=0 error=0 search_restart=0 clash_resolve=0 chaintoolong=0
```

## 5. 처음부터 끝까지: client → `web` 서비스

지금까지 본 것을 한 번에 잇는다(`lab-net`, client 는 worker, 고른 파드는 worker2).

1. client 가 `web` 을 부른다 → CoreDNS 가 `10.96.27.55` 를 알려 준다([기초 6편]({% post_url 2026-11-30-k8s-basics-network %}#3-이름-coredns))
2. 패킷 `10.244.1.2 → 10.96.27.55:80` 이 파드의 `eth0` → **veth** → 노드의 `cni0` 로 나온다
3. 노드 netfilter 에서 **kube-proxy 규칙**(nftables 지도)이 목적지를 `10.244.2.2:8080` 으로 바꾸고, **conntrack** 에 기록한다
4. 라우팅 표: `10.244.2.0/24` 는 `flannel.1` 로 → 커널 VXLAN 이 **노드 IP 의 UDP 8472** 로 감싼다(neigh · fdb 표로 상대 노드 IP 를 찾음)
5. worker2 의 `eth0` 에 도착 → 커널이 풀고 → `cni0` → veth → web 파드
6. 응답은 거꾸로 오고, client 쪽 노드의 conntrack 이 출발지를 `10.96.27.55:80` 으로 되돌린다

## 6. 치우기

`lab-k8s` 는 다음 편에서도 쓰니 `lab` 안만 비운다. `lab-net` 은 이번 편 전용이라 통째로 지운다.

```bash
k1 delete deploy web
k1 delete svc web
k1 delete pod client
kind delete cluster --name lab-net
cd ~ && rm -rf ~/lab-net
unalias k1 k2
kubectl config current-context
```

```text
deployment.apps "web" deleted
service "web" deleted
pod "client" deleted
Deleting cluster "lab-net" ...
Deleted nodes: ["lab-net-control-plane" "lab-net-worker" "lab-net-worker2"]
kind-lab-k8s
```

kind 는 클러스터를 지우면 컨텍스트도 지운다. 마지막 줄이 `kind-lab-k8s` 가 아니면 `kubectl config use-context kind-lab-k8s` 로 돌아온다. netshoot 은 `--rm` 으로 띄워서 남은 컨테이너가 없다. 이미지까지 지우려면 `docker rmi nicolaka/netshoot`.

## 7. 정리

| 층 | 누가 | 무엇을 | 볼 명령 |
|---|---|---|---|
| 파드 안 | CNI(`ptp` · `bridge`) | network namespace + veth 짝, IP | `ip addr`(`eth0@ifN`), `crictl inspectp` |
| 노드 안 | CNI | `/32` 경로(ptp) 또는 `cni0` 브리지 | `ip route`, `bridge link` |
| 노드 사이 | CNI 데몬 + 커널 | 라우팅 또는 VXLAN 감싸기(UDP 8472, +50바이트) | `ip -d link`, `bridge fdb`, `tcpdump` |
| 서비스 IP | kube-proxy 가 적고 커널이 실행 | DNAT(iptables 사슬 · IPVS 표 · nftables 지도) | `iptables -t nat -S`, `ipvsadm -Ln`, `nft list table ip kube-proxy` |
| 연결 기억 | 커널 conntrack | DNAT 결과를 연결마다 기록 | `conntrack -L`, `conntrack -S` |

기억할 것 세 가지:

1. **CNI 는 파드가 생길 때 불리는 실행 파일이고, 실제 일은 커널 장치(veth · 브리지 · VXLAN)가 한다.** CNI 데몬이 잠깐 죽어도 이미 만든 길은 그대로다
2. **오버레이는 MTU 를 깎는다.** 큰 패킷만 안 가면 MTU 부터 본다
3. **kube-proxy 도 패킷을 직접 나르지 않는다.** 규칙을 적을 뿐이고, 바꾼 기록은 conntrack 에 남는다

다음 심화 8편은 스토리지다. PVC 를 만들면 CSI 드라이버가 어떤 순서로 디스크를 만들고 노드에 붙이는지 따라간다.

{% include series.html %}
