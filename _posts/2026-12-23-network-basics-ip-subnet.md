---
title: "네트워크 기초 2 — IP 주소와 서브넷: CIDR · 사설 대역 · 내 주소 읽기"
date: 2026-12-23 11:40:00 +0900
categories: [네트워크, 입문]
tags: [network, ip, ipv4, subnet, cidr, netmask, private-address, ipcalc, netns]
toc: true
series: 네트워크 기초
series_order: 2
image:
  path: /assets/img/posts/network-basics-ip-subnet.svg
  alt: 192.168.10.130 을 32비트로 펼쳐 앞 24비트(또는 25비트)는 동네 번호, 나머지는 집 번호로 나눈 그림. 아래에는 a 는 /24, b 는 /25 로 마스크가 다를 때 a 는 .0~.255 를, b 는 .128~.255 를 자기 동네로 생각해서 a 가 묻는 ARP 에 b 가 대답하지 않는 모습
---

[1편]({% post_url 2026-12-23-network-basics-ethernet-arp %}) 끝에서 이상한 일을 봤다. `c` 가 같은 스위치에 꽂혀 있는데도, 주소를 `192.168.20.3` 으로 바꾸자 `a` 는 ARP 조차 보내지 않고 `Network is unreachable` 을 냈다.

```
192.168.10.0/24 dev veth-a proto kernel scope link src 192.168.10.1
```

`a` 가 아는 "동네"는 이 한 줄뿐이었다. 이 편은 이 줄의 **`192.168.10.0/24`** 를 읽는 편이다. IP 주소가 어떻게 생겼는지, `/24` 가 무엇을 정하는지, 컴퓨터가 "같은 동네"를 어떻게 판단하는지 본다. 그리고 판단이 서로 어긋나면 무슨 일이 생기는지 직접 망가뜨려 본다.

## 0. 따라 하기 전에

[0편]({% post_url 2026-12-23-network-basics-study-map %}#4-실습-환경-만들기)의 실습 컨테이너 `netlab` 에 들어간다. 이번 편에서는 계산기 `ipcalc` 를 하나 더 깐다.

```bash
docker start -ai netlab
apt-get install -y ipcalc
```

[1편 3장]({% post_url 2026-12-23-network-basics-ethernet-arp %}#3-세-대를-스위치로)처럼 스위치 `br0` 에 컴퓨터 `a` · `b` · `c` 를 꽂는다. 1편과 같은 명령이다. 다만 이번에는 **주소를 아직 주지 않는다.** 주소를 주는 것이 이번 편의 실습이다.

```bash
ip link add br0 type bridge
ip link set br0 up

for h in a b c; do
  ip netns add $h
  ip link add veth-$h type veth peer name br-$h
  ip link set veth-$h netns $h
  ip link set br-$h master br0
  ip link set br-$h up
  ip -n $h link set veth-$h up
done

ip netns list
```

```
c (id: 3)
a (id: 1)
b (id: 2)
```

세 개가 보이면 된다. 순서와 `id` 는 달라도 된다. 1편 끝정리에서 `a` · `b` · `c` · `br0` 을 지웠으니 지금 새로 만든 것이다.

## 1. IP 주소의 생김새

`192.168.10.130` 같은 IPv4 주소는 **32비트**짜리 숫자 하나다. 사람이 읽기 쉽게 8비트(1바이트)씩 넷으로 끊었다. 그리고 각각을 10진수로 바꿔 점으로 이었다. 그래서 칸마다 0 ~ 255 다.

`ipcalc` 로 비트를 직접 본다.

```bash
ipcalc 192.168.10.130/25
```

```
Address:   192.168.10.130       11000000.10101000.00001010.1 0000010
Netmask:   255.255.255.128 = 25 11111111.11111111.11111111.1 0000000
Wildcard:  0.0.0.127            00000000.00000000.00000000.0 1111111
=>
Network:   192.168.10.128/25    11000000.10101000.00001010.1 0000000
HostMin:   192.168.10.129       11000000.10101000.00001010.1 0000001
HostMax:   192.168.10.254       11000000.10101000.00001010.1 1111110
Broadcast: 192.168.10.255       11000000.10101000.00001010.1 1111111
Hosts/Net: 126                   Class C, Private Internet
```

오른쪽 비트 열에 **띄어 쓴 자리**가 하나 있다. 그 자리가 이 편의 전부다.

## 2. `/` 뒤의 숫자: 동네 번호와 집 번호

![IP 주소 = 동네 번호 + 집 번호](/assets/img/posts/network-basics-ip-subnet.svg){: w="960" h="540" }
_/ 뒤 숫자만큼이 동네 번호다. 아래는 4장에서 직접 만들어 볼 고장_

IP 주소는 두 부분으로 나뉜다.

- **앞부분 = 네트워크 부분(동네 번호)**: 같은 동네 컴퓨터는 이 부분이 모두 같다.
- **뒷부분 = 호스트 부분(집 번호)**: 동네 안에서 컴퓨터마다 다르다.

어디서 끊는지를 정하는 것이 `/` 뒤의 숫자다. **"앞에서부터 몇 비트가 동네 번호인가"** 를 뜻한다. 이렇게 쓰는 법을 [CIDR](https://www.rfc-editor.org/rfc/rfc4632) 표기라고 한다. 위의 `/25` 는 앞 25비트가 동네 번호라는 뜻이다. 그래서 비트 열이 25번째 비트 뒤에서 띄어져 있었다.

같은 것을 **넷마스크**(netmask)로도 쓴다. 동네 번호 자리는 1, 집 번호 자리는 0 으로 채운 32비트다. `/25` 는 1이 25개라서 `255.255.255.128` 이다. 옛날 설정 파일이나 윈도 화면에서 자주 보는 쪽이 이 모양이다.

### `ipcalc` 출력 읽기

이번에는 흔히 쓰는 `/24` 다.

```bash
ipcalc 192.168.10.1/24
```

```
Address:   192.168.10.1         11000000.10101000.00001010. 00000001
Netmask:   255.255.255.0 = 24   11111111.11111111.11111111. 00000000
Wildcard:  0.0.0.255            00000000.00000000.00000000. 11111111
=>
Network:   192.168.10.0/24      11000000.10101000.00001010. 00000000
HostMin:   192.168.10.1         11000000.10101000.00001010. 00000001
HostMax:   192.168.10.254       11000000.10101000.00001010. 11111110
Broadcast: 192.168.10.255       11000000.10101000.00001010. 11111111
Hosts/Net: 254                   Class C, Private Internet
```

| 줄 | 뜻 |
|---|---|
| `Network` | 집 번호를 **전부 0** 으로 만든 주소. 동네 자체의 이름이다. 컴퓨터에 주지 않는다 |
| `Broadcast` | 집 번호를 **전부 1** 로 만든 주소. "이 동네 모두에게"라는 뜻이다. 역시 컴퓨터에 주지 않는다 |
| `HostMin` ~ `HostMax` | 실제로 컴퓨터에 줄 수 있는 주소 |
| `Hosts/Net` | 줄 수 있는 주소 개수. 집 번호가 8비트면 2⁸ = 256개에서 위의 둘을 빼서 254 |
| `Class C` | 옛날 "클래스" 구분이다. 지금은 CIDR 로 아무 데서나 끊으니 무시해도 된다 |

### 자주 보는 크기

집 번호 비트가 하나 늘 때마다 주소 개수가 두 배가 된다. 공식은 **2^(32 − n) − 2** 다.

| 표기 | 넷마스크 | 줄 수 있는 주소 | 흔히 보는 곳 |
|---|---|---|---|
| `/8` | 255.0.0.0 | 16,777,214 | 큰 사설 대역 전체 |
| `/16` | 255.255.0.0 | 65,534 | Docker 기본 망(`172.17.0.0/16`), K3s 파드 대역 전체 |
| `/24` | 255.255.255.0 | 254 | 집 · 사무실 공유기, 노드 하나의 파드 대역 |
| `/25` | 255.255.255.128 | 126 | `/24` 를 반으로 나눈 것 |
| `/26` | 255.255.255.192 | 62 | `/24` 를 넷으로 나눈 것 |
| `/30` | 255.255.255.252 | 2 | 장비 두 대만 잇는 연결 |
| `/32` | 255.255.255.255 | (1) | 주소 딱 하나. 라우팅 표에서 "이 주소 하나만" 가리킬 때 |

`/30` 과 `/32` 를 직접 보면 이렇다.

```bash
ipcalc -n -b 192.168.10.1/30
ipcalc -n -b 192.168.10.1/32
```

```
Network:   192.168.10.0/30
HostMin:   192.168.10.1
HostMax:   192.168.10.2
Broadcast: 192.168.10.3
Hosts/Net: 2                     Class C, Private Internet
...
Hostroute: 192.168.10.1
Hosts/Net: 1                     Class C, Private Internet
```

(`-b` 는 비트 열을 빼고 보여 준다. 위 출력은 앞쪽 줄을 줄였다.) `/32` 는 동네가 아니라 **주소 하나**라서 `Hostroute` 라고 나온다.

### 큰 동네를 작게 나누기

동네 하나를 더 작은 동네 여러 개로 나누는 것을 **서브넷팅**(subnetting)이라고 한다. 나눈 동네 하나하나가 **서브넷**이다. `ipcalc` 에 원래 크기와 나눌 크기를 주면 계산해 준다.

```bash
ipcalc -b 192.168.10.0/24 /26 | grep -E "Network|HostMin|HostMax|Hosts/Net"
```

```
Network:   192.168.10.0/24
HostMin:   192.168.10.1
HostMax:   192.168.10.254
Hosts/Net: 254                   Class C, Private Internet
Network:   192.168.10.0/26
HostMin:   192.168.10.1
HostMax:   192.168.10.62
Hosts/Net: 62                    Class C, Private Internet
Network:   192.168.10.64/26
HostMin:   192.168.10.65
HostMax:   192.168.10.126
Hosts/Net: 62                    Class C, Private Internet
Network:   192.168.10.128/26
HostMin:   192.168.10.129
HostMax:   192.168.10.190
Hosts/Net: 62                    Class C, Private Internet
Network:   192.168.10.192/26
HostMin:   192.168.10.193
HostMax:   192.168.10.254
Hosts/Net: 62                    Class C, Private Internet
```

`/24` 하나가 `/26` 넷이 됐다. 동네가 넷이 되니 동네마다 `Network` · `Broadcast` 를 하나씩 빼야 한다. 그래서 62 × 4 = 248 로, 통째일 때(254)보다 줄었다. 나누면 쓸 수 있는 주소가 조금 준다.

## 3. "같은 동네인가"를 판단하는 법

컴퓨터가 패킷을 보내기 전에 하는 계산은 단순하다.

1. **내 주소**와 **내 마스크**로 내 동네 번호를 구한다. 비트마다 AND 한다.
2. **상대 주소**에 **내 마스크**를 씌워 상대의 동네 번호를 구한다.
3. 둘이 같으면 **같은 동네**다. 1편의 ARP 로 직접 보낸다. 다르면 **다른 동네**다. 게이트웨이에게 맡긴다(3편). 맡길 곳이 없으면 `Network is unreachable` 이다.

중요한 것은 2번이다. 상대의 마스크가 아니라 **내 마스크**를 쓴다. 상대의 마스크는 알 길이 없다. 그래서 각자 **자기 마스크로** 판단한다.

이 계산 결과가 바로 라우팅 표의 그 한 줄이다. 주소를 주면 커널이 자동으로 만든다. 주소를 줘 본다.

```bash
ip -n a addr add 192.168.10.1/24 dev veth-a
ip -n a route
```

```
192.168.10.0/24 dev veth-a proto kernel scope link src 192.168.10.1
```

| 칸 | 뜻 |
|---|---|
| `192.168.10.0/24` | 이 동네로 가는 것은 |
| `dev veth-a` | `veth-a` 로 내보낸다 |
| `proto kernel` | 사람이 아니라 **커널이** 주소를 보고 만든 줄이다 |
| `scope link` | 이 선에 바로 붙어 있다. 게이트웨이를 거치지 않는다 |
| `src 192.168.10.1` | 이 길로 보낼 때 내 주소는 이것으로 쓴다 |

## 4. 실습: 마스크가 서로 다르면

같은 스위치의 `b` 에게 `192.168.10.130` 을 주되, 마스크를 **`/25`** 로 잘못 준다. `a` 는 `/24` 그대로다.

```bash
ip -n b addr add 192.168.10.130/25 dev veth-b
ip -n a route
ip -n b route
```

```
192.168.10.0/24 dev veth-a proto kernel scope link src 192.168.10.1
192.168.10.128/25 dev veth-b proto kernel scope link src 192.168.10.130
```

판단해 보면 이렇다.

- `a` 가 보기에: 내 동네는 `.0 ~ .255`. `.130` 은 **내 동네다.**
- `b` 가 보기에: 내 동네는 `.128 ~ .255`. `.1` 은 **내 동네가 아니다.** 게이트웨이도 없다.

`b` 에서 엿들으면서 `a` → `b` 로 ping 한다.

```bash
timeout 6 ip netns exec b tcpdump -l -n -i veth-b arp or icmp > /tmp/m.txt 2>/dev/null &
sleep 1
ip netns exec a ping -c 2 -W 1 192.168.10.130
sleep 4; cat /tmp/m.txt
```

```
PING 192.168.10.130 (192.168.10.130) 56(84) bytes of data.

--- 192.168.10.130 ping statistics ---
2 packets transmitted, 0 received, 100% packet loss, time 1022ms

ARP, Request who-has 192.168.10.130 tell 192.168.10.1, length 28
ARP, Request who-has 192.168.10.130 tell 192.168.10.1, length 28
ARP, Request who-has 192.168.10.130 tell 192.168.10.1, length 28
```

(앞의 시각 칸은 줄였다.) `a` 는 같은 동네라고 믿고 ARP 로 묻는다. 물음은 `b` 에게 **분명히 도착했다.** 그런데 `b` 가 **대답하지 않는다.** 세 번을 물어도 마찬가지다.

`b` 에게 `.1` 은 동네 밖이고, 돌아갈 길도 없다. 리눅스는 ARP 에 대답하기 전에 물은 쪽(`192.168.10.1`)으로 돌아갈 길을 찾아본다. 이 실습에서는 그 길이 없으니 대답을 안 했다. 반대로 `b` 가 먼저 보내 보면 더 분명하다.

```bash
ip netns exec b ping -c 1 192.168.10.1
```

```
ping: connect: Network is unreachable
```

1편 끝에서 본 것과 같은 오류다. **선은 이어져 있는데, 한쪽의 마스크 하나 때문에 양쪽 다 못 쓴다.** 현장에서 "같은 스위치인데 저 서버만 안 된다"는 말이 나오면 의심해 볼 1순위가 이것이다. 서버 설정에 마스크를 잘못 적어 두는 일은 생각보다 흔하다.

마스크를 고친다.

```bash
ip -n b addr del 192.168.10.130/25 dev veth-b
ip -n b addr add 192.168.10.130/24 dev veth-b
ip -n b route
ip netns exec a ping -c 1 192.168.10.130
```

```
192.168.10.0/24 dev veth-b proto kernel scope link src 192.168.10.130
...
1 packets transmitted, 1 received, 0% packet loss, time 0ms
```

라우팅 표의 줄이 `a` 와 같아지자 바로 통한다.

## 5. 실습: 한 카드에 주소 두 개

1편에서는 `c` 를 `192.168.20.3` 으로 바꾸자 `a` 와 끊겼다. 이번에는 `c` 를 처음부터 그 주소로 둔다.

```bash
ip -n c addr add 192.168.20.3/24 dev veth-c
ip netns exec a ping -c 1 192.168.20.3
```

```
ping: connect: Network is unreachable
```

여기서 `a` 의 같은 카드에 **두 번째 주소**를 준다.

```bash
ip -n a addr add 192.168.20.1/24 dev veth-a
ip -n a -br addr show veth-a
ip -n a route
ip netns exec a ping -c 1 192.168.20.3
```

```
veth-a@if4       UP             192.168.10.1/24 192.168.20.1/24 fe80::1480:31ff:fe7d:1028/64
192.168.10.0/24 dev veth-a proto kernel scope link src 192.168.10.1
192.168.20.0/24 dev veth-a proto kernel scope link src 192.168.20.1
...
1 packets transmitted, 1 received, 0% packet loss, time 0ms
```

카드 하나에 주소가 둘이 되자, 커널이 동네 줄도 두 개 만들었다. 이제 `a` 는 두 동네에 다 속하니 `c` 와 직접 이야기한다.

여기서 알 수 있는 것이 있다. **"동네"는 랜선이 정하지 않는다. 주소와 마스크가 정한다.** 같은 스위치에 두 동네가 함께 있을 수도 있고(지금처럼), 한 컴퓨터가 두 동네에 걸칠 수도 있다. 다만 실제 망에서 두 동네를 잇는 정석은 이렇게 주소를 겹쳐 주는 것이 아니다. **라우터**를 두는 것이다. 그게 3편이다.

## 6. 내 주소로 오는 것: local 표

`ip route` 로 보는 표 말고, 커널이 몰래 쓰는 표가 하나 더 있다. **"이 주소는 나 자신"** 을 적은 `local` 표다. 보기 전에 `a` 의 `lo` 를 켠다. 1편에서 말했듯 새 네임스페이스는 `lo` 까지 꺼져 있다.

```bash
ip -n a link set lo up
ip -n a route show table local
```

```
local 127.0.0.0/8 dev lo proto kernel scope host src 127.0.0.1
local 127.0.0.1 dev lo proto kernel scope host src 127.0.0.1
broadcast 127.255.255.255 dev lo proto kernel scope link src 127.0.0.1
local 192.168.10.1 dev veth-a proto kernel scope host src 192.168.10.1
broadcast 192.168.10.255 dev veth-a proto kernel scope link src 192.168.10.1
local 192.168.20.1 dev veth-a proto kernel scope host src 192.168.20.1
broadcast 192.168.20.255 dev veth-a proto kernel scope link src 192.168.20.1
```

- 내 주소마다 `local` 줄이 있다. 이 주소로 오는 것은 밖으로 보내지 않고 **나에게** 넣는다.
- 동네마다 `broadcast` 줄이 있다. 2장에서 본 "집 번호 전부 1" 주소다.
- 첫 줄을 보면 루프백은 `127.0.0.1` 하나가 아니라 **`127.0.0.0/8` 전체**가 나 자신이다.

마지막 것을 확인해 본다. `b` 는 아직 `lo` 가 꺼져 있으니 둘을 비교할 수 있다.

```bash
ip netns exec b ping -c 1 127.5.5.5
ip netns exec a ping -c 1 127.5.5.5
```

```
ping: connect: Network is unreachable
PING 127.5.5.5 (127.5.5.5) 56(84) bytes of data.
64 bytes from 127.5.5.5: icmp_seq=1 ttl=64 time=0.013 ms
```

`lo` 가 꺼진 `b` 는 갈 곳이 없다고 한다. `lo` 를 켠 `a` 는 `127.5.5.5` 에도 나 자신으로 대답한다. 컨테이너 안에서 `localhost` 로 붙는 프로그램이 이상하게 안 될 때, 아주 드물게 이런 `lo` 문제가 원인일 때가 있다.

## 7. 특별한 주소 대역

모든 주소가 같지는 않다. 용도가 정해진 대역이 있다. 현업에서 꼭 마주치는 것만 추렸다.

| 대역 | 이름 | 뜻 · 어디서 보나 |
|---|---|---|
| `10.0.0.0/8` · `172.16.0.0/12` · `192.168.0.0/16` | **사설 주소** ([RFC 1918](https://www.rfc-editor.org/rfc/rfc1918)) | 회사 · 집 · 컨테이너 안에서 마음대로 쓰는 주소. 인터넷에는 그대로 나갈 수 없다. 0편에서 본 NAT 가 바꿔 준다(7편) |
| `127.0.0.0/8` | 루프백 | 나 자신. 6장에서 봤다 |
| `169.254.0.0/16` | 링크 로컬 | 주소를 못 받았을 때 스스로 붙이는 주소. 클라우드 VM 의 메타데이터 서버(`169.254.169.254`)도 여기에 있다 |
| `100.64.0.0/10` | 통신사 공유 주소(CGNAT, [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598)) | 통신사가 사설 주소처럼 쓰는 대역. 사설 대역과는 **다른 종류**로 취급된다 |
| `0.0.0.0` | "아무 주소" | 서버 프로그램이 "내 모든 주소에서 받겠다"고 할 때 쓴다(4편). 라우팅 표에서는 `default` 와 같다 |
| `255.255.255.255` | 제한 브로드캐스트 | "지금 이 선의 모두에게". 주소를 받기 전 DHCP 가 쓴다 |
| `224.0.0.0/4` | 멀티캐스트 | "구독한 무리에게". 1편에서 tcpdump 필터로 걸러 낸 IPv6 패킷도 상당수가 (IPv6 판) 멀티캐스트였다 |

몇 가지는 이미 본 것이다.

- 0편의 Docker 컨테이너 주소 `172.17.0.2/16` 은 `172.16.0.0/12` 안에 들어가는 **사설 주소**다. `ipcalc -b 172.17.0.2/16` 을 치면 `Private Internet` 이라고 나온다.
- 이 실습의 `192.168.10.x` 도 사설 주소다.
- [containerd 동향 글]({% post_url trends/2026-12-23-trends-dev-tools %})의 "IP 종류 8가지"가 이 표와 거의 같다. 이미지 서버가 공인 주소인지, 사설인지, 링크 로컬(메타데이터)인지 보고 막는다.

> 사설 대역은 누구나 쓰는 만큼 **겹치기 쉽다.** 회사망이 쓰는 대역과 Docker · 쿠버네티스가 쓰는 대역이 겹치면, 그 회사망 주소로 가야 할 패킷이 컨테이너 쪽으로 빠져 버린다. VPN 을 켜면 갑자기 컨테이너 안에서 사내 서버가 안 보이는 일도 이 문제인 경우가 많다.
{: .prompt-warning }

## 8. 쿠버네티스에서는

[쿠버네티스 기초 6편]({% post_url 2026-11-30-k8s-basics-network %}#k3s-의-flannel-은-이렇게-한다)의 K3s 는 이렇게 주소를 나눈다.

- 클러스터 전체 파드 대역은 `10.42.0.0/16`(K3s 기본 `--cluster-cidr`)이다. 이걸 **노드마다 `/24` 로 서브넷팅**해서 나눠 준다. 2장의 "큰 동네를 작게 나누기" 그대로다.
- 서비스 대역은 `10.43.0.0/16`(기본 `--service-cidr`)이다.

내 PC 의 K3s 에서 보면 이렇다.

```bash
kubectl get nodes -o jsonpath='{.items[0].spec.podCIDR}{"\n"}'
kubectl get svc kubernetes -n default -o jsonpath='{.spec.clusterIP}{"\n"}'
```

```
10.42.0.0/24
10.43.0.1
```

노드 하나가 `/24` 를 받았으니 이 노드에는 파드 주소를 254개까지 줄 수 있다. 노드가 256대를 넘으면 `/16` 안의 `/24` 가 바닥난다. 둘 다 클러스터를 처음 만들 때 정하는 값이다. 그래서 회사망과 겹치지 않는지 **설치 전에** 확인해야 한다. 7장의 경고가 여기서 그대로 적용된다.

## 9. IPv6 는 한 줄만

1편과 이 편의 출력에 계속 `fe80::...` 이 섞여 나왔다. IPv6 주소다.

- IPv4 는 32비트, IPv6 는 **128비트**다. 16비트씩 16진수로 `:` 로 이어 쓰고, 0 이 이어지는 구간은 `::` 로 줄인다.
- 동네 번호 · 집 번호로 나누는 원리와 `/` 표기는 똑같다. 보통 동네 하나가 `/64` 다.
- `fe80::/10` 은 IPv4 의 `169.254` 와 같은 **링크 로컬**이다. 카드를 켜면 저절로 붙는다. 1편에서 본 것이 이것이다.

이 시리즈는 IPv4 로 계속 간다. 원리는 IPv6 에도 그대로 통한다.

## 10. 끝정리

```bash
ip netns del a
ip netns del b
ip netns del c
ip link del br0
ip netns list          # 아무것도 안 나오면 끝
exit
```

## 11. 정리

- IPv4 주소는 32비트다. `/n` 은 **앞 n비트가 동네 번호(네트워크 부분)** 라는 뜻이다. 나머지는 집 번호(호스트 부분)다. 넷마스크는 같은 것을 1과 0 으로 쓴 것이다.
- 동네마다 집 번호가 전부 0 인 주소(`Network`)와 전부 1 인 주소(`Broadcast`)는 컴퓨터에 주지 않는다. 그래서 `/24` 는 254개다. `ipcalc` 가 계산해 준다.
- 컴퓨터는 **자기 마스크로** 상대가 같은 동네인지 판단한다. 같으면 ARP 로 직접, 다르면 게이트웨이로 보낸다. 커널은 주소를 받으면 `proto kernel scope link` 줄을 스스로 만든다.
- 한쪽 마스크만 틀려도 **양쪽 다** 못 쓴다. 물음은 도착하는데 대답이 오지 않는다.
- 사설 대역(`10/8` · `172.16/12` · `192.168/16`)은 마음대로 쓰는 대신 **겹치기 쉽다.** 쿠버네티스 파드 · 서비스 대역은 설치 전에 회사망과 겹치지 않는지 본다.

다음 3편에서는 동네 밖으로 나가는 길, **라우팅**을 본다. 이 편 5장에서 주소를 겹쳐 주는 꼼수로 해결한 일을, 라우터 하나로 제대로 푼다.

{% include series.html %}

## 참고

- [RFC 4632 — CIDR](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 1918 — 사설 주소](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 6598 — 통신사 공유 주소(100.64.0.0/10)](https://www.rfc-editor.org/rfc/rfc6598)
- [IANA — IPv4 특수 용도 주소 목록](https://www.iana.org/assignments/iana-ipv4-special-registry/iana-ipv4-special-registry.xhtml)
- [ip-address(8)](https://man7.org/linux/man-pages/man8/ip-address.8.html) · [ip-route(8)](https://man7.org/linux/man-pages/man8/ip-route.8.html)
- [K3s 서버 옵션(`--cluster-cidr` · `--service-cidr`)](https://docs.k3s.io/cli/server)
