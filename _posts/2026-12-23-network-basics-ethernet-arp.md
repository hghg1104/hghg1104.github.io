---
title: "네트워크 기초 1 — 같은 선 위의 컴퓨터: 이더넷 · MAC 주소 · ARP · 스위치"
date: 2026-12-23 10:40:00 +0900
categories: [네트워크, 입문]
tags: [network, ethernet, mac, arp, switch, bridge, veth, netns, tcpdump]
toc: true
series: 네트워크 기초
series_order: 1
image:
  path: /assets/img/posts/network-basics-ethernet-arp.svg
  alt: 컴퓨터 a, b, c 가 스위치(리눅스 브리지 br0)에 붙어 있다. a 가 c 에게 ping 할 때 ARP 물음은 모두에게 퍼지고, ARP 대답과 ping 은 a 와 c 사이에만 오간다. 스위치는 MAC 표에 a 와 c 의 MAC 을 배워 적어 두고, b 는 아직 말한 적이 없어 표에 없다
---

[0편]({% post_url 2026-12-23-network-basics-study-map %})에서 요청 한 번을 따라가 봤다. 맨 처음 일어난 일은 DNS 도 TCP 도 아니고 **ARP** 였다.

```
ARP, Request who-has 172.17.0.1 tell 172.17.0.2, length 28
ARP, Reply 172.17.0.1 is-at 9e:cf:30:cf:b2:2d, length 28
```

이 편은 이 두 줄을 이해하는 편이다. 맨 바깥 봉투인 **링크 층**(이더넷)을 본다. 같은 선(같은 동네)에 붙은 컴퓨터끼리 어떻게 서로를 찾고 데이터를 건네는지 알아본다.

실습 컨테이너 안에 **컴퓨터 두 대를 랜선 하나로** 이어 보고, 다음에는 **세 대를 스위치로** 이어 본다. 가짜 컴퓨터와 가짜 랜선이지만 리눅스 커널이 진짜 이더넷처럼 다룬다. 그래서 tcpdump 로 보이는 것도 진짜와 같다.

## 0. 따라 하기 전에

0편에서 만든 실습 컨테이너 `netlab` 에 들어간다.

```bash
docker start -ai netlab
```

프롬프트가 `root@netlab:/#` 이면 된다. 아직 안 만들었으면 [0편 4장]({% post_url 2026-12-23-network-basics-study-map %}#4-실습-환경-만들기)대로 먼저 만든다. 이 편의 명령은 **전부 컨테이너 안에서** 친다.

## 1. MAC 주소: 네트워크 카드의 이름표

네트워크 카드(인터페이스)마다 **MAC 주소**라는 고유 번호가 붙어 있다. 컨테이너의 카드를 본다.

```bash
ip -br link
```

```
lo               UNKNOWN        00:00:00:00:00:00 <LOOPBACK,UP,LOWER_UP>
eth0@if1076      UP             46:08:22:42:b8:3c <BROADCAST,MULTICAST,UP,LOWER_UP>
```

`46:08:22:42:b8:3c` 가 `eth0` 의 MAC 주소다.

- **6바이트**(48비트)를 16진수 두 자리씩 `:` 로 이어 쓴다.
- 진짜 카드는 공장에서 정한 번호를 갖고 나온다. 앞 3바이트가 만든 회사 번호다. 가상 카드는 리눅스가 무작위로 만든다. 그래서 여러분 화면의 값은 다를 것이다.
- 특별한 주소가 하나 있다. **`ff:ff:ff:ff:ff:ff`** 는 "이 동네 **모두**에게"라는 뜻이다(브로드캐스트). 곧 ARP 에서 쓰인다.

> IP 주소와 MAC 주소는 왜 둘 다 있나? **IP 주소는 목적지**(최종 주소), **MAC 주소는 바로 다음 장비**(이번 구간의 받는 사람)다. 택배로 치면 IP 는 송장에 적힌 최종 주소, MAC 은 "이번에 이 트럭 기사에게 넘긴다"는 인수인계 표다. 송장은 끝까지 그대로지만, 인수인계 표는 구간마다 새로 쓴다.
{: .prompt-info }

## 2. 컴퓨터 두 대를 랜선 하나로

### 재료: 네트워크 네임스페이스와 veth

- **네트워크 네임스페이스(netns)**: 리눅스 안에 **따로 노는 네트워크 공간**을 만든다. 자기만의 카드 · 주소 · 라우팅 표를 가진다. 네트워크만 보면 컴퓨터 한 대와 같다. 쿠버네티스 파드 하나가 바로 이것 하나를 쓴다([심화 7편]({% post_url 2026-12-21-k8s-advanced-network %}#파드의-eth0-은-노드의-veth-와-짝이다)).
- **veth**: **양 끝이 달린 가상 랜선**이다. 한쪽 끝에 넣은 것이 반대쪽 끝으로 나온다.

컴퓨터 `a` 와 `b` 를 만들고 랜선으로 잇는다.

```bash
ip netns add a                                   # 컴퓨터 a
ip netns add b                                   # 컴퓨터 b
ip link add veth-a type veth peer name veth-b    # 양 끝이 veth-a, veth-b 인 랜선
ip link set veth-a netns a                       # 한쪽 끝을 a 에 꽂는다
ip link set veth-b netns b                       # 다른 끝을 b 에 꽂는다
```

각 끝에 IP 주소를 주고 켠다. `ip -n a ...` 는 "컴퓨터 a 안에서 `ip ...` 를 쳐라"는 뜻이다.

```bash
ip -n a addr add 192.168.10.1/24 dev veth-a
ip -n b addr add 192.168.10.2/24 dev veth-b
ip -n a link set veth-a up
ip -n b link set veth-b up
```

확인한다.

```bash
ip -n a -br addr
ip -n b -br addr
ip -n a -br link show veth-a
ip -n b -br link show veth-b
```

```
lo               DOWN
veth-a@if19      UP             192.168.10.1/24 fe80::f02c:39ff:fe67:d362/64
lo               DOWN
veth-b@if20      UP             192.168.10.2/24 fe80::ec8f:1eff:feb8:6266/64
veth-a@if19      UP             f2:2c:39:67:d3:62 <BROADCAST,MULTICAST,UP,LOWER_UP>
veth-b@if20      UP             ee:8f:1e:b8:62:66 <BROADCAST,MULTICAST,UP,LOWER_UP>
```

| 컴퓨터 | 카드 | IP | MAC |
|---|---|---|---|
| a | `veth-a` | 192.168.10.1 | f2:2c:39:67:d3:62 |
| b | `veth-b` | 192.168.10.2 | ee:8f:1e:b8:62:66 |

- 새 네임스페이스에는 아무것도 없다. 그래서 `lo` 까지 꺼져(`DOWN`) 있다. 이번 실습에는 필요 없다.
- `fe80::` 로 시작하는 것은 카드를 켜면 저절로 붙는 IPv6 주소다. 이 시리즈는 IPv4 위주로 본다.
- `@if19` · `@if20` 은 "내 짝은 저쪽의 몇 번 카드"라는 뜻이다. 0편의 `eth0@if1076` 도 똑같이 veth 였다.

### ping 해 보기 — ARP 가 먼저 간다

`a` 의 **ARP 표**(이웃 표)를 먼저 본다. IP 주소 → MAC 주소 짝을 적어 두는 표다.

```bash
ip -n a neigh
```

아무것도 안 나온다. `a` 는 아직 `b` 의 MAC 주소를 모른다.

이제 `b` 쪽에서 패킷을 잡으면서 `a` 에서 `b` 로 ping 을 보낸다. tcpdump 를 뒤에서 4초 동안 돌린다.

```bash
timeout 4 ip netns exec b tcpdump -l -n -e -i veth-b arp or icmp > /tmp/p1.txt 2>/dev/null &
sleep 1
ip netns exec a ping -c 2 192.168.10.2
sleep 3; cat /tmp/p1.txt
```

| 옵션 | 뜻 |
|---|---|
| `-n` | 주소를 이름으로 바꾸지 않고 숫자로 |
| `-e` | **이더넷 머리(MAC 주소)까지** 보여 준다. 이 편의 핵심 옵션 |
| `-l` | 한 줄씩 바로 써서 파일에 남게 한다 |
| `arp or icmp` | ARP 와 ping 만 잡는다. 안 주면 IPv6 가 혼자 떠드는 패킷까지 섞인다 |

```
PING 192.168.10.2 (192.168.10.2) 56(84) bytes of data.
64 bytes from 192.168.10.2: icmp_seq=1 ttl=64 time=0.102 ms
64 bytes from 192.168.10.2: icmp_seq=2 ttl=64 time=0.038 ms

--- 192.168.10.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1020ms
```

```
f2:2c:39:67:d3:62 > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.10.2 tell 192.168.10.1, length 28
ee:8f:1e:b8:62:66 > f2:2c:39:67:d3:62, ethertype ARP (0x0806), length 42: Reply 192.168.10.2 is-at ee:8f:1e:b8:62:66, length 28
f2:2c:39:67:d3:62 > ee:8f:1e:b8:62:66, ethertype IPv4 (0x0800), length 98: 192.168.10.1 > 192.168.10.2: ICMP echo request, id 2546, seq 1, length 64
ee:8f:1e:b8:62:66 > f2:2c:39:67:d3:62, ethertype IPv4 (0x0800), length 98: 192.168.10.2 > 192.168.10.1: ICMP echo reply, id 2546, seq 1, length 64
f2:2c:39:67:d3:62 > ee:8f:1e:b8:62:66, ethertype IPv4 (0x0800), length 98: 192.168.10.1 > 192.168.10.2: ICMP echo request, id 2546, seq 2, length 64
ee:8f:1e:b8:62:66 > f2:2c:39:67:d3:62, ethertype IPv4 (0x0800), length 98: 192.168.10.2 > 192.168.10.1: ICMP echo reply, id 2546, seq 2, length 64
```

(앞의 시각 칸은 줄였다.) 줄마다 맨 앞이 **보낸 MAC > 받는 MAC** 이다.

1. **ARP 물음**: `a` 가 받는 MAC 을 `ff:ff:ff:ff:ff:ff`(모두에게)로 적고 묻는다. "`192.168.10.2` 가 누구냐? `192.168.10.1` 에게 알려 줘."
2. **ARP 대답**: `b` 가 `a` 에게만 답한다. "`192.168.10.2` 는 `ee:8f:1e:b8:62:66` 이다."
3. **ping**: 이제 `a` 는 받는 MAC 을 `b` 의 MAC 으로 정확히 적어 보낸다. 대답도 마찬가지다.
4. **두 번째 ping 앞에는 ARP 가 없다.** 이미 알아서다.

`ethertype` 은 이더넷 봉투 안에 **무엇이 들었는지** 적은 칸이다. `0x0806` 이면 ARP, `0x0800` 이면 IPv4 다. ARP 는 IP 봉투에 들지 않고 이더넷 봉투에 **바로** 들어간다. 그래서 ARP 는 링크 층의 도구다.

`length 98` 은 [0편]({% post_url 2026-12-23-network-basics-study-map %}#2-봉투-네-겹-층layer)에서 본 대로 ping 56 + ICMP 머리 8 + IP 머리 20 + 이더넷 머리 14 다. ARP 는 `length 42` 다. ARP 내용 28 + 이더넷 머리 14 다.

ARP 표를 다시 본다.

```bash
ip -n a neigh
```

```
192.168.10.2 dev veth-a lladdr ee:8f:1e:b8:62:66 REACHABLE
```

`a` 가 `b` 의 MAC 을 배워서 적어 뒀다. `lladdr` 는 link-layer address, 곧 MAC 주소다.

## 3. 세 대를 스위치로

랜선 하나로는 두 대밖에 못 잇는다. 여러 대를 이으려면 **스위치**가 필요하다. 리눅스에서는 **브리지**(bridge)가 스위치 노릇을 한다. 쿠버네티스 노드의 `cni0` 도 브리지다([심화 7편]({% post_url 2026-12-21-k8s-advanced-network %}#ptp-와-bridge-노드-쪽-모양이-다르다)).

앞의 두 대를 치우고 새로 만든다.

```bash
ip netns del a
ip netns del b
```

네임스페이스를 지우면 그 안의 veth 도 같이 사라진다. 이제 스위치 `br0` 을 만들고, 컴퓨터 `a` · `b` · `c` 를 하나씩 랜선으로 스위치에 꽂는다. 랜선의 컴퓨터 쪽 끝은 `veth-a`, 스위치 쪽 끝은 `br-a` 라고 이름 붙인다.

```bash
ip link add br0 type bridge          # 스위치
ip link set br0 up

for h in a b c; do
  ip netns add $h                                      # 컴퓨터
  ip link add veth-$h type veth peer name br-$h        # 랜선
  ip link set veth-$h netns $h                         # 한쪽 끝은 컴퓨터에
  ip link set br-$h master br0                         # 다른 끝은 스위치에
  ip link set br-$h up
  ip -n $h link set veth-$h up
done

ip -n a addr add 192.168.10.1/24 dev veth-a
ip -n b addr add 192.168.10.2/24 dev veth-b
ip -n c addr add 192.168.10.3/24 dev veth-c
```

확인한다.

```bash
for h in a b c; do ip -n $h -br link show veth-$h; done
bridge link
```

```
veth-a@if22      UP             2a:2f:29:dd:ae:fc <BROADCAST,MULTICAST,UP,LOWER_UP>
veth-b@if24      UP             aa:23:76:eb:42:49 <BROADCAST,MULTICAST,UP,LOWER_UP>
veth-c@if26      UP             96:85:20:88:42:7f <BROADCAST,MULTICAST,UP,LOWER_UP>
22: br-a@if23: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
24: br-b@if25: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
26: br-c@if27: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 master br0 state forwarding priority 32 cost 2
```

`bridge link` 는 스위치에 꽂힌 **구멍(포트)** 목록이다. `br-a` · `br-b` · `br-c` 세 구멍이 `master br0`(스위치 br0 에 꽂힘), `state forwarding`(전달 중)이다.

| 컴퓨터 | IP | MAC | 스위치 구멍 |
|---|---|---|---|
| a | 192.168.10.1 | 2a:2f:29:dd:ae:fc | br-a |
| b | 192.168.10.2 | aa:23:76:eb:42:49 | br-b |
| c | 192.168.10.3 | 96:85:20:88:42:7f | br-c |

### 스위치는 MAC 주소를 배운다

![같은 선 위의 컴퓨터: ARP 와 스위치](/assets/img/posts/network-basics-ethernet-arp.svg){: w="960" h="540" }
_a 가 c 에게 ping 할 때. 물음은 모두에게, 대답과 ping 은 당사자에게만_

스위치는 **MAC 표**(fdb, forwarding database)를 갖고 있다. "이 MAC 은 몇 번 구멍 쪽에 있다"는 표다. 처음에는 비어 있고, 들어오는 패킷을 보며 **스스로 배운다.**

보기 좋게 표를 한 번 비우고 시작한다. 카드를 켤 때 IPv6 가 보낸 패킷 때문에 이미 몇 줄 배워 둔 상태여서다.

```bash
bridge fdb flush dev br0 dynamic
bridge fdb show br br0 | grep -v permanent
```

아무것도 안 나온다. `permanent` 줄은 스위치 자신의 구멍 주소라서 뺐다. 이제 `a` 에서 `c` 로 ping 을 한 번 보내고 표를 다시 본다.

```bash
ip netns exec a ping -c 1 192.168.10.3
bridge fdb show br br0 | grep -v permanent
```

```
2a:2f:29:dd:ae:fc dev br-a master br0
96:85:20:88:42:7f dev br-c master br0
```

스위치가 배운 것은 두 줄이다.

- `a` 의 MAC 은 `br-a` 쪽에 있다. ARP 물음이 `br-a` 로 들어오면서 배웠다.
- `c` 의 MAC 은 `br-c` 쪽에 있다. ARP 대답이 `br-c` 로 들어오면서 배웠다.
- **`b` 는 없다.** `b` 는 아무 말도 안 했기 때문이다. 스위치는 **보낸 쪽 MAC** 만 보고 배운다.

이렇게 배운 줄은 한동안 안 쓰면 지워진다. 리눅스 브리지는 기본 300초다(`/sys/class/net/br0/bridge/ageing_time` 이 `30000`, 단위가 1/100초).

### b 는 무엇을 봤나

같은 ping 을 이번에는 `b` 와 `c` 에서 **동시에** 엿들으면서 한다. 앞에서 `a` 가 이미 `c` 의 MAC 을 배웠으니, ARP 부터 다시 보이도록 `a` 의 ARP 표를 먼저 비운다.

```bash
ip -n a neigh flush all
timeout 5 ip netns exec b tcpdump -l -n -e -i veth-b arp or icmp > /tmp/b.txt 2>/dev/null &
timeout 5 ip netns exec c tcpdump -l -n -e -i veth-c arp or icmp > /tmp/c.txt 2>/dev/null &
sleep 1
ip netns exec a ping -c 2 192.168.10.3
sleep 4; echo "== b"; cat /tmp/b.txt; echo "== c"; cat /tmp/c.txt
```

```
== b
2a:2f:29:dd:ae:fc > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.10.3 tell 192.168.10.1, length 28
== c
2a:2f:29:dd:ae:fc > ff:ff:ff:ff:ff:ff, ethertype ARP (0x0806), length 42: Request who-has 192.168.10.3 tell 192.168.10.1, length 28
96:85:20:88:42:7f > 2a:2f:29:dd:ae:fc, ethertype ARP (0x0806), length 42: Reply 192.168.10.3 is-at 96:85:20:88:42:7f, length 28
2a:2f:29:dd:ae:fc > 96:85:20:88:42:7f, ethertype IPv4 (0x0800), length 98: 192.168.10.1 > 192.168.10.3: ICMP echo request, id 2588, seq 1, length 64
96:85:20:88:42:7f > 2a:2f:29:dd:ae:fc, ethertype IPv4 (0x0800), length 98: 192.168.10.3 > 192.168.10.1: ICMP echo reply, id 2588, seq 1, length 64
2a:2f:29:dd:ae:fc > 96:85:20:88:42:7f, ethertype IPv4 (0x0800), length 98: 192.168.10.1 > 192.168.10.3: ICMP echo request, id 2588, seq 2, length 64
96:85:20:88:42:7f > 2a:2f:29:dd:ae:fc, ethertype IPv4 (0x0800), length 98: 192.168.10.3 > 192.168.10.1: ICMP echo reply, id 2588, seq 2, length 64
```

- **ARP 물음**은 받는 MAC 이 `ff:ff:ff:ff:ff:ff` 다. 그래서 스위치가 **모든 구멍**으로 뿌렸고, `b` 도 받았다. `b` 는 자기 IP 가 아니니 대답하지 않는다.
- **ARP 대답과 ping** 은 받는 MAC 이 정해져 있다. 스위치는 MAC 표를 보고 그 구멍(`br-c` 또는 `br-a`)으로만 보냈다. 그래서 `b` 는 **못 봤다.**

이게 스위치가 하는 일의 전부다. **배우고, 아는 곳은 그쪽으로만 보내고, 모르는 곳이나 "모두에게"는 전부에게 뿌린다.** (옛날 장비인 허브는 배우지 않고 늘 전부에게 뿌렸다.)

같은 스위치에 붙은 장비들, 곧 브로드캐스트가 닿는 범위를 **브로드캐스트 도메인**이라고 한다. 흔히 "같은 L2", "같은 동네"라고 부르는 범위가 이것이다.

## 4. ARP 표 읽기 — 상태와 실패

### 상태가 변한다

ARP 표의 줄 끝에는 상태가 붙는다. 실제로 변하는 걸 본다. `a` 의 표를 비우고, 있는 컴퓨터(`.3`)와 **없는 컴퓨터(`.9`)** 에 ping 을 보낸다.

```bash
ip -n a neigh flush all
ip netns exec a ping -c 1 192.168.10.3
ip netns exec a ping -c 4 -W 1 192.168.10.9
ip -n a neigh
```

```
--- 192.168.10.9 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3062ms

192.168.10.3 dev veth-a lladdr 96:85:20:88:42:7f REACHABLE
192.168.10.9 dev veth-a INCOMPLETE
```

50초쯤 기다렸다 다시 본다.

```bash
sleep 50; ip -n a neigh
```

```
192.168.10.3 dev veth-a lladdr 96:85:20:88:42:7f STALE
192.168.10.9 dev veth-a FAILED
```

| 상태 | 뜻 |
|---|---|
| `REACHABLE` | 방금 확인했다. 믿고 쓴다 |
| `STALE` | 확인한 지 좀 됐다. 쓰기는 하는데, 다음에 보낼 때 한 번 더 확인한다 |
| `INCOMPLETE` | 물어봤는데 아직 대답이 없다 |
| `FAILED` | 여러 번 물었는데 끝내 대답이 없다 |

`REACHABLE` 이 얼마나 유지되는지는 `base_reachable_time_ms` 로 정한다. 여기서는 30000(30초)이다. 실제로는 그 근처에서 조금씩 흔들리게 정해진다.

```bash
ip netns exec a sysctl net.ipv4.neigh.veth-a.base_reachable_time_ms
```

```
net.ipv4.neigh.veth-a.base_reachable_time_ms = 30000
```

### 없는 주소에 보내면

없는 `.9` 로 보낸 ping 은 대답 없이 100% 손실로 끝났다. 환경에 따라서는 이런 줄이 찍히기도 한다(같은 실습을 처음 했을 때 이게 나왔다).

```
From 192.168.10.1 icmp_seq=1 Destination Host Unreachable
```

**내 주소(`.1`)가 "못 찾겠다"고 알려 주는 것**이다. 목적지까지 가서 거절당한 게 아니다. ARP 에 대답이 없으니 **보내지도 못한 것**이다. 같은 동네 장비에 ping 이 안 될 때 이 줄이 보이면, `ip neigh` 에서 그 주소가 `FAILED` 인지 확인한다. 그러면 "상대가 꺼져 있거나 다른 선에 붙어 있다"로 범위가 좁혀진다.

### 다른 동네면 ARP 조차 안 한다

`c` 의 주소를 `192.168.20.3` 으로 바꿔 본다. 선은 그대로 같은 스위치에 꽂혀 있다.

```bash
ip -n c addr flush dev veth-c
ip -n c addr add 192.168.20.3/24 dev veth-c
ip netns exec a ping -c 1 192.168.20.3
```

```
ping: connect: Network is unreachable
```

이번에는 ARP 물음조차 나가지 않는다. `a` 의 라우팅 표를 보면 이유가 보인다.

```bash
ip -n a route
```

```
192.168.10.0/24 dev veth-a proto kernel scope link src 192.168.10.1
```

`a` 가 아는 길은 "`192.168.10.x` 는 `veth-a` 로 바로"뿐이다. `192.168.20.3` 은 내 동네가 아니고, 맡길 게이트웨이도 없다. 그래서 보낼 곳이 없다고 바로 포기했다. **같은 선에 붙어 있어도 IP 로 정한 동네가 다르면 직접 이야기하지 않는다.** `/24` 가 정하는 "동네"가 2편, 동네 밖으로 나가는 길(게이트웨이)이 3편의 주제다.

주소를 원래대로 돌려 둔다.

```bash
ip -n c addr flush dev veth-c
ip -n c addr add 192.168.10.3/24 dev veth-c
```

## 5. 쿠버네티스에서는

이 편에서 만든 것을 쿠버네티스에 대 보면 이렇다.

| 이 편 | 쿠버네티스 노드 |
|---|---|
| 네임스페이스 `a` · `b` · `c` | 파드마다 하나씩 생기는 네트워크 네임스페이스 |
| veth `veth-a` ↔ `br-a` | 파드의 `eth0` ↔ 노드의 `vethXXXX` |
| 브리지 `br0` | flannel 같은 CNI 가 만드는 `cni0` |
| ARP 표 · MAC 표 | 노드의 `ip neigh` · `bridge fdb` |

[심화 7편]({% post_url 2026-12-21-k8s-advanced-network %})에서 flannel 이 노드 사이를 이을 때도 `ip neigh` 와 `bridge fdb` 에 줄을 써넣었다. 거기서는 커널이 배우는 대신 flannel 이 **미리 적어 넣는다**는 점만 다르다.

## 6. 끝정리

```bash
ip netns del a
ip netns del b
ip netns del c
ip link del br0
ip netns list          # 아무것도 안 나오면 끝
exit
```

컨테이너 `netlab` 은 다음 편에서도 쓰니 지우지 않는다.

## 7. 정리

- **MAC 주소**는 카드의 이름표이고, **바로 다음 장비**에게 건넬 때 쓴다. IP 는 최종 목적지다.
- 같은 동네 상대의 MAC 을 모르면 **ARP** 로 모두에게 묻는다(`ff:ff:ff:ff:ff:ff`). 대답은 묻는 쪽에게만 온다. 배운 것은 `ip neigh` 에 남는다.
- **스위치(브리지)** 는 보낸 MAC 을 보고 "어느 구멍 쪽인지" 배운다(`bridge fdb`). 아는 곳은 그 구멍으로만, 모르는 곳과 브로드캐스트는 전부에게 보낸다.
- `Destination Host Unreachable` 이 자기 주소에서 오면 ARP 에 대답이 없는 것이다. `Network is unreachable` 이면 갈 길 자체가 없는 것이다.
- 컨테이너 안에서 `ip netns` · `veth` · `bridge` 로 컴퓨터 여러 대를 흉내 낼 수 있다. 쿠버네티스 파드 네트워크가 바로 이 재료로 만들어진다.

다음 [2편]({% post_url 2026-12-23-network-basics-ip-subnet %})에서는 이 편 끝에서 본 **"동네"** 를 정하는 IP 주소와 서브넷(`/24`)을 본다.

{% include series.html %}

## 참고

- [ip-neighbour(8)](https://man7.org/linux/man-pages/man8/ip-neighbour.8.html) — ARP 표와 상태
- [ip-netns(8)](https://man7.org/linux/man-pages/man8/ip-netns.8.html) — 네트워크 네임스페이스
- [veth(4)](https://man7.org/linux/man-pages/man4/veth.4.html) — 가상 랜선
- [bridge(8)](https://man7.org/linux/man-pages/man8/bridge.8.html) — 브리지 포트 · MAC 표
- [arp(7)](https://man7.org/linux/man-pages/man7/arp.7.html) — 커널 ARP 설정 값
- [RFC 826 — ARP](https://www.rfc-editor.org/rfc/rfc826)
