---
title: "리눅스 서버 팁 1 — 자동 업데이트 끄기: unattended-upgrades 와 apt 타이머"
date: 2026-12-28 14:20:00 +0900
categories: [운영체제, 서버 운영]
tags: [linux, ubuntu, apt, unattended-upgrades, systemd-timer, needrestart, dpkg]
toc: true
series: 리눅스 서버 팁
series_order: 1
image:
  path: /assets/img/posts/linux-tip-auto-upgrades.svg
  alt: 우분투 자동 업데이트가 도는 길. apt-daily.timer 가 목록을 받고, apt-daily-upgrade.timer 가 unattended-upgrade 를 불러 보안 업데이트를 깔고, dpkg 가 잠금을 잡고, needrestart 가 서비스를 다시 띄운다. 끄는 곳은 타이머, 20auto-upgrades 설정, 꾸러미 제외 목록 세 군데다
---

우분투 서버는 설치하자마자 **하루에 한 번 보안 업데이트를 스스로 깐다.** 혼자 쓰는 노트북이라면 고마운 기능이다. 그런데 여러 사람이 실험 · 서비스를 돌리는 공용 서버에서는 "아무도 안 건드렸는데 뭔가 바뀌는" 원인이 된다. 흔히 보는 증상은 이렇다.

- 아침에 `apt install` 을 쳤더니 `Could not get lock ... held by process 1234 (unattended-upgr)` 로 실패한다
- 밤새 돌던 서비스가 새벽에 저절로 재시작돼 있다
- GPU 서버에서 드라이버 라이브러리만 새 버전으로 바뀌어, 재부팅 전까지 `nvidia-smi` 가 `Driver/library version mismatch` 를 낸다
- 성능을 재는 중에 갑자기 dpkg 가 CPU · 디스크를 쓴다

이 글은 무엇이 언제 도는지 보고, 일부러 돌려서 무슨 일이 생기는지 확인한 뒤, 끄는 법과 **다 끄지 않고 위험한 꾸러미만 빼는 법**을 다룬다. Ubuntu 24.04 기준이다(Debian 도 구조는 같다).

![우분투 자동 업데이트가 도는 길과 끄는 곳](/assets/img/posts/linux-tip-auto-upgrades.svg){: w="960" h="540" }
_타이머 둘이 서비스를 부르고, 실제로 까는 건 unattended-upgrade 다. 끄는 곳은 세 군데다_

## 0. 실습 환경: systemd 가 도는 컨테이너

진짜 서버에서 따라 하면 진짜로 업데이트가 깔린다. 그래서 컨테이너 안에 systemd 를 띄워 **작은 우분투 서버**를 만든다. 쿠버네티스 연습용 [kind 노드]({% post_url 2026-12-17-edge-basics-kubernetes-distros %}#6-3-엣지-노드-두-개-붙이기)도 이렇게 컨테이너 안에서 systemd 를 1번 프로세스로 띄운다.

Docker 가 있는 리눅스(또는 WSL)에서 친다. 이미지 설명 파일을 만든다.

```bash
mkdir -p ~/aptlab && cd ~/aptlab
cat > Dockerfile <<'EOF'
FROM ubuntu:24.04
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y systemd systemd-sysv unattended-upgrades cron needrestart less
STOPSIGNAL SIGRTMIN+3
CMD ["/sbin/init"]
EOF
```

- `unattended-upgrades` · `needrestart` 는 우분투 서버를 설치하면 보통 이미 깔려 있다. 컨테이너 이미지는 최소 구성이라 직접 깐다
- `cron` 은 "자동 업데이트가 건드리는 평범한 서비스" 역할이다
- `CMD ["/sbin/init"]` 은 컨테이너의 1번 프로세스를 systemd 로 한다

이미지를 만들고 띄운다. `--privileged` · `--cgroupns=private` 는 systemd 가 자기 cgroup 을 다룰 수 있게 하려는 것이다. 실습이 끝나면 지운다.

```bash
docker build -t aptlab .
docker run -d --name aptlab --hostname aptlab --privileged --cgroupns=private \
  --tmpfs /run --tmpfs /run/lock -e container=docker aptlab
docker exec -it aptlab bash
```

이제부터는 **컨테이너 안**(`root@aptlab:/#`)에서 친다. systemd 가 제대로 떴는지 본다.

```bash
systemctl is-system-running
```

```text
running
```

## 1. 켜져 있나 보기

### 타이머

```bash
systemctl list-timers 'apt-daily*'
```

```text
NEXT                        LEFT LAST PASSED UNIT                    ACTIVATES
Tue 2026-12-29 02:16:37 UTC  17h -         - apt-daily.timer         apt-daily.service
Tue 2026-12-29 06:20:36 UTC  21h -         - apt-daily-upgrade.timer apt-daily-upgrade.service
```

타이머 둘이 걸려 있다. `NEXT` 가 다음에 울릴 시각, `LEFT` 가 남은 시간이다(시각은 서버 시간대 기준. 이 컨테이너는 UTC).

### 설정 파일

타이머가 울려도 실제로 무엇을 할지는 설정이 정한다.

```bash
cat /etc/apt/apt.conf.d/20auto-upgrades
```

```text
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

- `Update-Package-Lists "1"`: 꾸러미 목록을 **1일마다** 받는다(`apt update`)
- `Unattended-Upgrade "1"`: 업데이트를 **1일마다** 깐다

`"0"` 이면 안 한다. 그런데 apt 설정은 `/etc/apt/apt.conf.d/` 안 여러 파일이 합쳐져서 정해진다. 파일 하나만 보지 말고 **합쳐진 최종값**을 본다.

```bash
apt-config dump APT::Periodic
```

```text
APT::Periodic "";
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
APT::Periodic::Enable "0";
```

파일에 없던 `Enable "0"` 이 보인다. 어디서 왔는지 찾는다.

```bash
grep -rn 'Periodic' /etc/apt/apt.conf.d/
```

```text
/etc/apt/apt.conf.d/docker-disable-periodic-update:1:APT::Periodic::Enable "0";
/etc/apt/apt.conf.d/20auto-upgrades:1:APT::Periodic::Update-Package-Lists "1";
/etc/apt/apt.conf.d/20auto-upgrades:2:APT::Periodic::Unattended-Upgrade "1";
```

우분투 **도커 이미지**가 이 기능을 꺼 두려고 넣은 파일이다. `APT::Periodic::Enable` 은 위 두 값보다 위에 있는 **전체 스위치**다. 진짜 서버처럼 만들려고 이 파일을 지운다.

```bash
rm /etc/apt/apt.conf.d/docker-disable-periodic-update
apt-config dump APT::Periodic
```

```text
APT::Periodic "";
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

이제 보통 우분투 서버와 같은 상태다.

> **흔한 착각: `unattended-upgrades` 서비스를 끄면 된다?** 아니다. 이름이 같은 서비스가 하나 있는데, 하는 일이 다르다.
>
> ```bash
> systemctl cat unattended-upgrades.service | grep -E 'Description|ExecStart'
> ```
>
> ```text
> Description=Unattended Upgrades Shutdown
> ExecStart=/usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal
> ```
>
> 서버를 끌 때 **깔던 것을 마저 끝내는 도우미**다. 이걸 `disable` 해도 매일 업데이트는 그대로 돈다. 업데이트를 부르는 건 위의 타이머 둘이다.
{: .prompt-warning }

## 2. 언제, 무엇을 하나

타이머 내용을 본다.

```bash
systemctl cat apt-daily.timer apt-daily-upgrade.timer | grep -E '^#|OnCalendar|Randomized|Persistent'
```

```text
# /usr/lib/systemd/system/apt-daily.timer
OnCalendar=*-*-* 6,18:00
RandomizedDelaySec=12h
Persistent=true
# /usr/lib/systemd/system/apt-daily-upgrade.timer
OnCalendar=*-*-* 6:00
RandomizedDelaySec=60m
Persistent=true
```

| 타이머 | 언제 | 하는 일 |
|---|---|---|
| `apt-daily.timer` | 6시 · 18시에 **최대 12시간**을 더한 아무 때 | 목록 받기 + 깔 것 미리 내려받기 |
| `apt-daily-upgrade.timer` | 6시에 **최대 1시간**을 더한 아무 때 | 실제로 깔기 |

- `RandomizedDelaySec`: 전 세계 서버가 같은 시각에 저장소로 몰리지 않게 시각을 흩는다. 그래서 **정확히 언제 돌지 미리 알 수 없다.** 목록 받기는 사실상 하루 중 아무 때나다
- `Persistent=true`: 서버가 꺼져 있어서 놓쳤으면 **켜지자마자** 돈다. 주말 동안 꺼 둔 서버를 월요일 아침에 켜면 곧바로 업데이트가 돌기 시작하는 이유다

각 타이머가 부르는 서비스는 같은 스크립트를 부른다.

```bash
systemctl cat apt-daily.service apt-daily-upgrade.service | grep -E '^#|ExecStart='
```

```text
# /usr/lib/systemd/system/apt-daily.service
ExecStart=/usr/lib/apt/apt.systemd.daily update
# /usr/lib/systemd/system/apt-daily-upgrade.service
ExecStart=/usr/lib/apt/apt.systemd.daily install
```

`apt.systemd.daily` 가 1절의 `APT::Periodic` 값을 읽고, 할 차례면 `unattended-upgrade` 를 부른다. 무엇을 깔지는 따로 정해져 있다.

```bash
grep -A4 'Allowed-Origins {' /etc/apt/apt.conf.d/50unattended-upgrades
```

```text
Unattended-Upgrade::Allowed-Origins {
	"${distro_id}:${distro_codename}";
	"${distro_id}:${distro_codename}-security";
	// Extended Security Maintenance; doesn't necessarily exist for
	// every release and this system may not have it installed, but if
```

기본은 **우분투 보안 저장소(`noble-security`)에 올라온 것**만 깐다. 일반 개선(`noble-updates`)이나 Docker · NVIDIA 같은 외부 저장소는 안 건드린다. 그래도 보안 업데이트 안에는 `libc6` · `openssl` · 커널처럼 모두가 쓰는 꾸러미가 자주 들어 있고, 우분투 저장소에서 깐 GPU 드라이버도 여기로 올라올 수 있다.

## 3. 타이머가 울린 것처럼 돌려 보기

내일 아침을 기다리지 않고 서비스를 직접 불러서, 타이머가 울렸을 때와 똑같이 돌린다.

### 목록 받기

```bash
systemctl start apt-daily.service; echo "exit=$?"
```

```text
exit=0
```

1분쯤 걸린다. 깔 보안 업데이트가 몇 개인지 센다.

```bash
apt list --upgradable 2>/dev/null | grep -c -- -security
```

```text
10
```

이 이미지가 만들어진 뒤 나온 보안 업데이트가 10개다(언제 따라 하느냐에 따라 다르다).

### 깔기: 그 사이 다른 apt 는 실패한다

평범한 서비스 하나(cron)가 지금 어떤 상태인지 적어 둔다.

```bash
systemctl show cron -p MainPID -p ExecMainStartTimestamp
```

```text
MainPID=79
ExecMainStartTimestamp=Mon 2026-12-28 08:26:27 UTC
```

깔기 서비스를 **기다리지 않고(`--no-block`)** 시작한 뒤, 4초 있다가 다른 꾸러미(`jq`)를 깔아 본다. 아침에 출근해서 뭔가 깔려는 사람의 처지다.

```bash
systemctl start --no-block apt-daily-upgrade.service
sleep 4
apt-get install -y jq; echo "exit=$?"
```

```text
E: Could not get lock /var/lib/dpkg/lock-frontend. It is held by process 426 (unattended-upgr)
E: Unable to acquire the dpkg frontend lock (/var/lib/dpkg/lock-frontend), is another process using it?
exit=100
```

꾸러미 설치는 한 번에 하나만 할 수 있어서 **잠금(lock)** 을 잡는다. 426번 프로세스가 누구인지 본다.

```bash
pgrep -af unattended-upgrade
```

```text
90 /usr/bin/python3 /usr/share/unattended-upgrades/unattended-upgrade-shutdown --wait-for-signal
426 /usr/bin/python3 /usr/bin/unattended-upgrade
```

426번이 자동 업데이트다(90번은 1절의 "끌 때 마무리" 도우미). 이럴 때 잠금을 억지로 지우면 꾸러미 데이터베이스가 망가질 수 있다. **기다리는 게 맞다.** `apt-get` 에 기다릴 시간(초)을 주면 잠금이 풀릴 때까지 기다린다.

```bash
time apt-get -o DPkg::Lock::Timeout=300 install -y -qq jq >/dev/null 2>&1; echo "exit=$?"
```

```text
real	0m21.551s
user	0m0.930s
sys	0m0.216s
exit=0
```

21초를 기다린 뒤 깔렸다. 자동 업데이트가 끝날 때까지 기다린다.

```bash
while systemctl is-active -q apt-daily-upgrade.service; do sleep 1; done
```

### 무엇을 깔았나

기록은 `/var/log/unattended-upgrades/` 에 남는다.

```bash
grep -E 'Packages that will|All upgrades' /var/log/unattended-upgrades/unattended-upgrades.log
```

```text
2026-12-28 08:26:44,852 INFO Packages that will be upgraded: dpkg gcc-14-base libc-bin libc6 libgcc-s1 libstdc++6 libzstd1 login passwd tar
2026-12-28 08:27:02,717 INFO All upgrades installed
```

C 라이브러리(`libc6`)까지 바뀌었다. 거의 모든 프로그램이 쓰는 라이브러리다.

### 서비스가 다시 시작됐다

cron 을 다시 본다.

```bash
systemctl show cron -p MainPID -p ExecMainStartTimestamp
journalctl -u cron --no-pager -o short | grep -E 'Stopp|Started' | tail -2
```

```text
MainPID=744
ExecMainStartTimestamp=Mon 2026-12-28 08:26:49 UTC
Dec 28 08:26:49 aptlab systemd[1]: Stopped cron.service - Regular background program processing daemon.
Dec 28 08:26:49 aptlab systemd[1]: Started cron.service - Regular background program processing daemon.
```

PID 가 79 에서 744 로 바뀌었다. **아무도 시키지 않았는데 업데이트 도중에 재시작됐다.** 누가 했는지는 설치 기록에 있다.

```bash
grep -A1 '^Restarting services' /var/log/unattended-upgrades/unattended-upgrades-dpkg.log | grep -E 'systemctl restart|restart.d'
```

```text
 systemctl restart cron.service systemd-journald.service systemd-resolved.service
 /etc/needrestart/restart.d/systemd-manager
```

**needrestart** 다. 라이브러리가 새 버전으로 바뀌어도, 이미 돌고 있는 프로그램은 메모리에 옛 라이브러리를 그대로 물고 있다. 보안 구멍이 막히려면 프로그램을 다시 띄워야 한다. needrestart 는 설치가 끝날 때마다 불려서 이런 프로그램을 찾아 재시작한다. 우분투는 자동으로 재시작하는 쪽이 기본이다.

```bash
grep -n "nrconf{restart}" -B2 /etc/needrestart/needrestart.conf
```

```text
38-# UBUNTU: the default restart mode when running as part of the APT hook is 'a',
39-# unless a specific UI is configured (see below).
40:#$nrconf{restart} = 'i';
```

`'a'` 가 묻지 않고 재시작하는 모드다. 같은 파일의 `override_rc` 에 재시작하면 안 되는 서비스 목록(docker · dbus · 네트워크 관리자 등)이 있지만, **내가 띄운 측정 · 서빙 서비스는 당연히 그 목록에 없다.** libc 가 바뀌는 날이면 그 서비스도 새벽에 재시작된다.

### 재부팅이 필요한 것은 깔리기만 한다

커널과 GPU 드라이버의 커널 모듈은 재부팅해야 바뀐다. 자동 업데이트는 기본으로 재부팅하지 않는다(`Unattended-Upgrade::Automatic-Reboot "false"`). 그래서 새 버전은 **깔리기만 하고, 재부팅 전까지 옛 버전이 돈다.** 커널이면 `/var/run/reboot-required` 파일이 생기는 정도로 끝난다(이번 업데이트에는 커널이 없어서 생기지 않았다).

GPU 드라이버는 더 곤란하다. 드라이버는 커널 모듈과 사용자 라이브러리(`libnvidia-*`)가 한 벌인데, 라이브러리는 업데이트 즉시 새 것으로 바뀌고 커널 모듈은 옛 것이 그대로 올라가 있다. 둘의 버전이 어긋나니 재부팅 전까지 `nvidia-smi` 가 `Failed to initialize NVML: Driver/library version mismatch` 를 내고, GPU 를 새로 쓰려는 프로그램이 실패한다. 드라이버 버전이 어디서 보이는지는 [CUDA 글]({% post_url chat/2026-12-09-what-is-cuda %}#5-숫자-세-개-cuda-버전이-왜-여기저기-다르게-나오나)에 정리했다.

## 4. 다 끄기

공용 서버에서 "업데이트는 사람이 날을 잡아서 한다"로 정했다면 두 군데를 끈다.

### ① 설정을 "0" 으로

```bash
cat > /etc/apt/apt.conf.d/20auto-upgrades <<'EOF'
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
EOF
apt-config dump APT::Periodic
```

```text
APT::Periodic "";
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
```

`dpkg-reconfigure -plow unattended-upgrades` 를 치고 "No" 를 골라도 같은 파일이 만들어진다. 손으로 고친 파일이 나중에 꾸러미 업데이트로 되돌아가지 않을까 걱정되면 확인해 본다. 설치 스크립트는 **이 파일을 기준으로** 설정값(debconf)을 맞춘다.

```bash
dpkg-reconfigure -f noninteractive unattended-upgrades
debconf-show unattended-upgrades
cat /etc/apt/apt.conf.d/20auto-upgrades
```

```text
  unattended-upgrades/enable_auto_updates: false
APT::Periodic::Update-Package-Lists "0";
APT::Periodic::Unattended-Upgrade "0";
```

파일을 읽어 `false` 로 맞췄고, 파일은 그대로다.

### ② 타이머 끄기

```bash
systemctl disable --now apt-daily.timer apt-daily-upgrade.timer
systemctl list-timers --all 'apt-daily*'
```

```text
Removed "/etc/systemd/system/timers.target.wants/apt-daily-upgrade.timer".
Removed "/etc/systemd/system/timers.target.wants/apt-daily.timer".
NEXT LEFT LAST PASSED UNIT ACTIVATES

0 timers listed.
```

둘 다 하는 이유: 설정만 끄면 타이머는 여전히 하루 세 번 울려서 스크립트가 잠깐 돌고 끝난다. 타이머만 끄면 누가 서비스를 직접 부르거나 타이머를 다시 켰을 때 다시 깔린다. 둘 다 꺼 두면 한쪽이 풀려도 버틴다.

### 꺼졌는지 확인하기

서비스를 직접 불러서 정말 아무것도 안 하는지 본다. 그런데 3절에서 이미 오늘 몫을 했기 때문에, 설정과 상관없이 "오늘은 했다"며 건너뛸 수 있다. 스크립트는 마지막으로 한 때를 `/var/lib/apt/periodic/` 의 기록 파일(stamp)로 기억한다. 이걸 지워 **하루가 지난 것처럼** 만든 뒤 부른다.

```bash
L=/var/log/unattended-upgrades/unattended-upgrades.log
rm /var/lib/apt/periodic/*-stamp
wc -l < $L
systemctl start apt-daily.service apt-daily-upgrade.service; echo "exit=$?"
wc -l < $L
ls /var/lib/apt/periodic/
```

```text
13
exit=0
13
```

서비스는 돌았지만(`exit=0`) 기록 줄 수가 13 그대로다. 깔지 않았다. 기록 파일도 다시 생기지 않았다(`ls` 가 빈 줄). 목록 받기도 하지 않았다는 뜻이다.

### 더 세게: mask

`disable` 은 "부팅할 때 켜지 마라"다. 누가 `systemctl start` 나 `enable` 을 치면 다시 켜진다. `mask` 는 유닛을 `/dev/null` 로 가려서 **켜는 것 자체를 막는다.**

```bash
systemctl mask apt-daily.timer apt-daily-upgrade.timer
systemctl start apt-daily-upgrade.timer; echo "exit=$?"
```

```text
Created symlink /etc/systemd/system/apt-daily.timer → /dev/null.
Created symlink /etc/systemd/system/apt-daily-upgrade.timer → /dev/null.
Failed to start apt-daily-upgrade.timer: Unit apt-daily-upgrade.timer is masked.
exit=1
```

대신 나중에 누가 다시 켜려 할 때 왜 안 켜지는지 헷갈린다. mask 했다면 서버 안내문(README · 공지)에 적어 둔다. 실습에서는 되돌려 둔다.

```bash
systemctl unmask apt-daily.timer apt-daily-upgrade.timer
```

```text
Removed "/etc/systemd/system/apt-daily.timer".
Removed "/etc/systemd/system/apt-daily-upgrade.timer".
```

`apt remove unattended-upgrades` 로 아예 지우는 방법도 있지만, 타이머는 `apt` 꾸러미 것이라 남는다(`dpkg -S /usr/lib/systemd/system/apt-daily.timer` → `apt`). 위 두 가지를 하는 편이 깔끔하다.

## 5. 다 끄기 싫으면: 위험한 꾸러미만 빼기

보안 업데이트를 사람이 꼬박꼬박 챙기기 어렵다면, 자동 업데이트는 그대로 두고 **사고가 나기 쉬운 꾸러미만 뺀다.** 연습할 거리를 만들려고 `tar` 를 옛 버전으로 되돌린다.

```bash
apt-get install -y -qq --allow-downgrades tar=1.35+dfsg-3build1 >/dev/null 2>&1
dpkg-query -W tar
```

```text
tar	1.35+dfsg-3build1
```

자동 업데이트가 무엇을 깔지 **깔지 않고 미리 보기만** 한다(`--dry-run`). `unattended-upgrade` 를 손으로 부르면 4절에서 끈 설정과 상관없이 돈다. 4절의 스위치는 타이머 쪽 스크립트가 보는 것이기 때문이다.

```bash
unattended-upgrade --dry-run -v 2>&1 | grep -E 'Initial blacklist|Packages that will be upgraded|No packages'
```

```text
Initial blacklist: 
Packages that will be upgraded: tar
```

### 제외 목록(Package-Blacklist)

제외 목록을 **새 파일**에 적는다. 원래 설정 파일(`50unattended-upgrades`)을 고치면 꾸러미가 업데이트될 때마다 "설정 파일이 바뀌었는데 어떻게 할까" 를 묻는다. 새 파일에 적으면 apt 가 목록을 합쳐 준다.

```bash
cat > /etc/apt/apt.conf.d/51my-blacklist <<'EOF'
Unattended-Upgrade::Package-Blacklist {
    "tar$";
};
EOF
apt-config dump Unattended-Upgrade::Package-Blacklist
```

```text
Unattended-Upgrade::Package-Blacklist "";
Unattended-Upgrade::Package-Blacklist:: "tar$";
```

```bash
unattended-upgrade --dry-run -v 2>&1 | grep -E 'Initial blacklist|Packages that will be upgraded|No packages'
```

```text
Initial blacklist: tar$
No packages found that can be upgraded unattended and no pending auto-removals
```

`tar` 가 빠졌다. 항목은 꾸러미 이름의 **앞에서부터 맞추는 정규식**이다. `"tar$"` 는 딱 `tar` 만, `"linux-"` 는 `linux-` 로 시작하는 꾸러미 전부다. GPU 서버라면 보통 이런 것을 뺀다.

```text
Unattended-Upgrade::Package-Blacklist {
    "linux-";        // 커널 (재부팅이 필요)
    "nvidia-";       // GPU 드라이버
    "libnvidia-";    // GPU 드라이버 라이브러리 (버전 어긋남의 주범)
};
```

### apt-mark hold

다른 방법은 꾸러미를 **붙잡아 두는(hold)** 것이다. 실습용 제외 목록은 지우고 해 본다.

```bash
rm /etc/apt/apt.conf.d/51my-blacklist
apt-mark hold tar
apt-mark showhold
unattended-upgrade --dry-run -v 2>&1 | grep -E 'Initial blacklist|Packages that will be upgraded|No packages'
```

```text
tar set on hold.
tar
Initial blacklist: 
No packages found that can be upgraded unattended and no pending auto-removals
```

자동 업데이트에서 빠지는 건 같다. 다른 점은 hold 는 **사람이 치는 `apt upgrade` 도 막는다**는 것이다.

```bash
apt-get -s upgrade | grep -A1 "kept back"
```

```text
The following packages have been kept back:
  tar
```

| | 자동 업데이트 | 사람의 `apt upgrade` |
|---|---|---|
| Package-Blacklist | 막는다 | 막지 않는다 |
| `apt-mark hold` | 막는다 | 막는다(`kept back`) |

"자동으로만 안 바뀌면 되고, 날 잡아서 사람이 올리는 건 된다"면 제외 목록, "이 버전에서 절대 안 움직인다"면 hold 다. hold 는 풀어 둔다.

```bash
apt-mark unhold tar
```

```text
Canceled hold on tar.
```

## 6. 끈 뒤에 할 일

자동 업데이트를 끄면 **보안 업데이트를 챙기는 일이 사람에게 넘어온다.** 실험이 없는 날을 정해 두고 이 순서로 한다.

```bash
apt update
apt list --upgradable
```

```text
Listing...
gpgv/noble-updates 2.4.4-2ubuntu17.7 amd64 [upgradable from: 2.4.4-2ubuntu17.6]
tar/noble-updates,noble-security 1.35+dfsg-3ubuntu0.5 amd64 [upgradable from: 1.35+dfsg-3build1]
```

`gpgv` 는 `noble-updates` 에만 있어서 3절의 자동 업데이트가 건너뛰었던 것이다. 무엇이 바뀔지 흉내만 내 본다(`-s`).

```bash
apt-get -s upgrade | grep ^Inst
```

```text
Inst tar [1.35+dfsg-3build1] (1.35+dfsg-3ubuntu0.5 Ubuntu:24.04/noble-updates, Ubuntu:24.04/noble-security [amd64])
Inst gpgv [2.4.4-2ubuntu17.6] (2.4.4-2ubuntu17.7 Ubuntu:24.04/noble-updates [amd64])
```

커널 · GPU 드라이버 · Docker 처럼 서비스가 멈출 만한 게 있는지 보고, 괜찮으면 올린다.

```bash
apt upgrade -y
ls /var/run/reboot-required
```

```text
...
2 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.
...
Restarting services...
...
ls: cannot access '/var/run/reboot-required': No such file or directory
```

(출력은 줄였다.) 손으로 올려도 `Restarting services...` 가 보인다. **needrestart 는 사람이 친 `apt` 뒤에도 불린다.** 이번엔 바뀐 게 `tar` · `gpgv` 라 재시작된 서비스가 없었지만, libc 같은 라이브러리가 바뀌면 3절처럼 서비스가 재시작될 수 있다. 실험이 없는 날을 잡아서 하는 이유다. `reboot-required` 가 있으면 재부팅 일정도 잡는다. 이번엔 없다.

공용 서버라면 하나 더: **누가 · 언제 업데이트하는지**를 서버 안내문에 적어 둔다. 자동 업데이트를 끈 서버에서 아무도 안 하면, 끈 것보다 나쁘다.

> 우분투 서버에는 snap 으로 깔린 프로그램도 있는데, snap 은 apt 와 따로 스스로 갱신한다. 이쪽은 `snap refresh --hold` 로 미룬다([snap 공식 문서](https://snapcraft.io/docs/how-to-guides/manage-snaps/manage-updates/)).
{: .prompt-info }

## 7. 치우기

컨테이너에서 나와(`exit`) 지운다.

```bash
docker rm -f aptlab
docker rmi aptlab
rm -r ~/aptlab
```

## 8. 정리

| 질문 | 답 |
|---|---|
| 누가 업데이트를 부르나 | `apt-daily.timer`(목록) · `apt-daily-upgrade.timer`(깔기). `unattended-upgrades.service` 는 끌 때 마무리 도우미일 뿐 |
| 언제 도나 | 6시 + 최대 1시간(깔기). 꺼져 있다 켜지면 바로(`Persistent`) |
| 무엇을 까나 | 기본은 우분투 보안 저장소 것만. libc · openssl · 커널 · 우분투 GPU 드라이버 포함 |
| 공용 서버에서 문제 | dpkg 잠금으로 다른 설치 실패, needrestart 가 서비스 재시작, 드라이버 라이브러리만 새 것 |
| 다 끄기 | `20auto-upgrades` 두 값 `"0"` + `systemctl disable --now` 타이머 둘(더 세게 `mask`) |
| 확인 | `apt-config dump APT::Periodic`, `systemctl list-timers --all 'apt-daily*'` |
| 일부만 빼기 | 새 파일에 `Package-Blacklist`(자동만 막음) 또는 `apt-mark hold`(사람 것도 막음) |
| 끈 뒤 | 날 잡아 `apt update` → `apt list --upgradable` → `apt upgrade` → `reboot-required` 확인. 담당자 정하기 |

## 참고

- [Ubuntu Server 문서: Automatic updates](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
- [unattended-upgrades 저장소(설정 항목 설명)](https://github.com/mvo5/unattended-upgrades)
- [needrestart 저장소](https://github.com/liske/needrestart)

{% include series.html %}
