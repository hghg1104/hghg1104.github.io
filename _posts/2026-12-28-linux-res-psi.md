---
title: "리눅스 자원 · 스케줄링 1 — PSI: 기다린 시간으로 보는 압박 (some · full · avg · total)"
date: 2026-12-28 13:00:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, psi, pressure, cgroup, cgroup-v2, cpu, memory, scheduler]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 1
image:
  path: /assets/img/posts/linux-res-psi.svg
  alt: 한 그룹에 작업 A 와 B 가 있을 때 열 칸의 시간 동안 각자 돌거나, 기다리거나, 쉰다. 하나라도 기다린 칸은 some 으로 여섯 칸, 일하려는 작업이 전부 기다린 칸은 full 로 네 칸이 세어진다. 둘 다 쉬는 칸은 아무것도 아니다
---

서버가 느리다는 말을 들으면 먼저 `top` 을 연다. CPU 사용률이 100% 면 "꽉 찼다", 30% 면 "여유 있다"고 읽는다. 그런데 사용률은 **자원이 얼마나 일했나**만 알려 준다. 정작 궁금한 것은 **일을 맡긴 쪽이 얼마나 기다렸나**다. CPU 가 100% 일해도 아무도 안 기다릴 수 있고, 사용률이 낮아도 누군가는 한참 기다릴 수 있다.

리눅스는 이 "기다린 시간"을 따로 잰다. **PSI(Pressure Stall Information)** 다. 이번 편에서 볼 것은 이렇다.

- PSI 파일 읽는 법: `some` 과 `full`, `avg10/60/300` 과 `total`
- **CPU 가 100% 인데 압박은 0%** 인 경우와, 압박이 100% 인 경우
- `avg` 는 **지수 평균이라 늦게 따라온다.** `total` 로 지금 값을 직접 계산하는 법
- 시스템 전체(`/proc/pressure`)와 **그룹별(cgroup 의 `cpu.pressure`)** 의 차이
- 값이 기준을 넘으면 커널이 알려 주는 **trigger**

> 이 시리즈는 공부하다 생긴 리눅스 질문을 직접 돌려 보며 정리한다. 실습은 Docker 컨테이너 하나를 실습용 리눅스로 쓴다. 아래 출력은 리눅스 7.0 커널 위의 Ubuntu 24.04 컨테이너에서 실제로 친 결과다.
{: .prompt-info }

![some 과 full 을 세는 법](/assets/img/posts/linux-res-psi.svg){: w="960" h="500" }
_하나라도 기다리면 some, 일하려는 작업이 전부 기다리면 full. 쉬는 작업은 세지 않는다_

## 0. 실습 준비

리눅스(WSL2 도 된다)에 [Docker](https://docs.docker.com/engine/install/) 가 있으면 된다. 실습용 컨테이너를 하나 띄운다.

```bash
docker run -it --name oslab --hostname oslab --privileged --cgroupns=private --cpuset-cpus 4-7 ubuntu:24.04 bash
```

옵션마다 이유가 있다.

| 옵션 | 왜 |
|---|---|
| `--privileged` | 컨테이너 안에서 cgroup 파일을 쓰고, 나중 편에서 실시간 우선순위(`chrt`)를 주려면 권한이 필요하다 |
| `--cgroupns=private` | 컨테이너가 **자기 cgroup 을 맨 위(/)로** 보게 한다. 안에서 무엇을 만들고 고쳐도 내 PC 의 다른 프로그램 cgroup 은 건드리지 않는다 |
| `--cpuset-cpus 4-7` | 코어 4개(4 · 5 · 6 · 7번)만 쓰게 묶는다. 일부러 CPU 를 꽉 채우는 실습이 많아서, 내 PC 의 나머지 코어는 비워 둔다 |

> 코어가 8개보다 적은 PC 라면 `--cpuset-cpus 0-3` 으로 바꾼다. 그러면 아래 출력의 코어 번호 4 · 5 · 6 · 7 을 0 · 1 · 2 · 3 으로 읽으면 된다. `--privileged` 는 컨테이너에 큰 권한을 주는 옵션이라, 이 실습처럼 **버려도 되는 컨테이너**에만 쓴다.
{: .prompt-warning }

이제부터 명령은 전부 **컨테이너 안**(`root@oslab:/#`)에서 친다. 도구를 깐다.

```bash
apt update && DEBIAN_FRONTEND=noninteractive apt install -y procps stress-ng python3 gcc libc6-dev
```

- `procps`: `ps` · `top` · `free`
- `stress-ng`: 일부러 CPU · 메모리를 바쁘게 만드는 도구
- `python3` · `gcc`: 짧은 확인 프로그램을 돌릴 때 쓴다
- `DEBIAN_FRONTEND=noninteractive`: `python3` 와 함께 시간대 꾸러미(`tzdata`)가 깔리는데, 이게 없으면 "Geographic area:" 를 물으며 멈춘다. 묻지 않고 기본값(UTC)으로 넘어가게 한다

> **`Hash Sum mismatch` 로 실패하면.** 받은 파일이 저장소가 알려 준 내용과 다르다는 뜻이다. 우분투 기본 저장소(`archive.ubuntu.com`)는 영국 · 미국에 있고 암호화 없는 http 로 받아서, 오는 길에 가끔 파일이 깨지거나 저장소가 목록을 갱신하는 사이에 걸린다. 다시 쳐도 되지만, 가까운 국내 미러로 바꾸면 빠르고 잘 안 난다. 받아 둔 목록을 지우고 미러를 바꾼 뒤 같은 줄을 다시 친다.
>
> ```bash
> rm -rf /var/lib/apt/lists/*
> sed -i -e 's|http://archive.ubuntu.com/ubuntu|http://mirror.kakao.com/ubuntu|' \
>        -e 's|http://security.ubuntu.com/ubuntu|http://mirror.kakao.com/ubuntu|' /etc/apt/sources.list.d/ubuntu.sources
> grep ^URIs /etc/apt/sources.list.d/ubuntu.sources
> apt update && DEBIAN_FRONTEND=noninteractive apt install -y procps stress-ng python3 gcc libc6-dev
> ```
>
> `grep` 결과가 `URIs: http://mirror.kakao.com/ubuntu/` 두 줄이면 바뀐 것이다. 이 컨테이너 안에서만 바뀌므로 내 PC 의 설정과는 상관없다.
{: .prompt-tip }

코어가 4개로 보이는지 확인한다.

```bash
nproc
cat /sys/fs/cgroup/cpuset.cpus.effective
```

```text
4
4-7
```

> 이 컨테이너는 다음 편들에서도 계속 쓴다. 나갈 때는 `exit`, 다시 들어올 때는 `docker start -ai oslab` 이다.
{: .prompt-tip }

## 1. PSI 가 세는 것

PSI 는 자원 세 가지(CPU · 메모리 · 입출력)에 대해 **"하고 싶은 일이 있는데 그 자원이 모자라서 멈춰 있던 시간"** 을 센다.

- **CPU**: 돌 준비가 됐는데(runnable) 빈 CPU 가 없어서 차례를 기다린 시간
- **메모리**: 메모리를 되찾는 일(reclaim) · 쫓겨난 페이지 다시 읽기 · 일부러 늦춘 할당 때문에 멈춘 시간
- **입출력**: 디스크 같은 장치를 기다린 시간

그리고 같은 시간을 두 가지로 나눠 센다. 맨 위 그림이 그 예다.

| 줄 | 세는 조건 | 뜻 |
|---|---|---|
| `some` | 작업 중 **하나라도** 기다리는 시간 | 누군가는 늦어지고 있다. 처리량은 아직 나올 수 있다 |
| `full` | **일하려는 작업이 전부** 동시에 기다리는 시간 | 아무도 진도를 못 나간다. 자원을 놀리고 있는 셈이라 더 심각하다 |

**쉬는 작업은 세지 않는다**는 점이 중요하다. 할 일이 없어서 잠든 작업은 "기다림"이 아니다. 그림의 7칸처럼 A 는 쉬고 B 만 기다리면, 일하려는 작업(B)이 전부 기다리는 것이니 `full` 이다. 8칸처럼 둘 다 쉬면 어느 쪽에도 안 들어간다.

## 2. 파일 읽기

시스템 전체 값은 `/proc/pressure/` 에 자원별 파일로 있다.

```bash
cat /proc/pressure/cpu
cat /proc/pressure/memory
cat /proc/pressure/io
```

```text
some avg10=1.43 avg60=2.97 avg300=8.23 total=68841017729
full avg10=0.00 avg60=0.00 avg300=0.00 total=0
```

```text
some avg10=0.00 avg60=0.00 avg300=0.02 total=20708702
full avg10=0.00 avg60=0.00 avg300=0.02 total=19841664
```

```text
some avg10=2.82 avg60=0.68 avg300=0.17 total=3262788649
full avg10=2.67 avg60=0.64 avg300=0.16 total=2987450754
```

칸의 뜻은 이렇다.

| 칸 | 뜻 | 단위 |
|---|---|---|
| `avg10` | 최근 10초 동안 기다린 시간 비율 | % |
| `avg60` | 최근 60초 | % |
| `avg300` | 최근 300초(5분) | % |
| `total` | 지금까지 기다린 시간의 **누계** | 마이크로초(µs) |

`avg10=1.43` 는 "최근 10초 중 약 1.43% 동안, 적어도 한 작업이 CPU 를 기다렸다"는 뜻이다.

**CPU 의 `full` 은 시스템 전체에서 늘 0 이다.** [커널 문서](https://docs.kernel.org/accounting/psi.html)에 "CPU full 은 시스템 단위에서는 정의되지 않는다. 5.13 부터 줄만 보여 주고 값은 0 으로 둔다"고 적혀 있다. CPU 가 여러 개인 기계에서 "모든 작업이 CPU 를 기다림"이 되려면 놀고 있는 CPU 가 없어야 하는데, 그건 그냥 CPU 가 꽉 찬 것이라 따로 셀 의미가 없다는 뜻이다. 그룹 단위에서는 다르다(5장).

### 이 파일은 컨테이너 것이 아니다

`/proc/pressure/` 는 **기계 전체**의 값이다. 컨테이너 안에서 읽어도 호스트 전체 값이 보인다. 위의 숫자도 실습 컨테이너가 아니라 그 기계 전체의 압박이다.

**이 컨테이너만의 값**은 cgroup 쪽에 있다. `--cgroupns=private` 로 띄웠으니 `/sys/fs/cgroup` 의 맨 위가 곧 이 컨테이너의 cgroup 이다.

```bash
cat /sys/fs/cgroup/cpu.pressure
```

```text
some avg10=0.00 avg60=0.00 avg300=0.00 total=38327
full avg10=0.00 avg60=0.00 avg300=0.00 total=35362
```

모양은 같고, 세는 범위가 **이 그룹 안의 작업**으로 좁혀진다. `memory.pressure` · `io.pressure` 도 옆에 있다. 쿠버네티스 노드라면 파드마다 이런 파일이 있다([심화 4편의 cgroup 트리]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#1-노드에서-본-cgroup-트리) 아래 파드 폴더마다).

## 3. 사용률 100% 와 압박 100% 는 다르다

코어 4개에 **바쁜 작업 4개**를 돌린다. `stress-ng --cpu 4` 는 계산만 하는 일꾼 4개를 띄운다. 30초 뒤 저절로 끝난다.

```bash
stress-ng --cpu 4 --timeout 30s --quiet &
sleep 25
ps -o pid,psr,pcpu,comm -C stress-ng-cpu
cat /sys/fs/cgroup/cpu.pressure
wait
```

```text
    PID PSR %CPU COMMAND
   3156   5 99.9 stress-ng-cpu
   3157   4 99.9 stress-ng-cpu
   3158   7 99.9 stress-ng-cpu
   3159   6 99.9 stress-ng-cpu
```

```text
some avg10=0.00 avg60=0.00 avg300=0.00 total=44535
full avg10=0.00 avg60=0.00 avg300=0.00 total=38445
```

`PSR` 은 지금 도는 코어 번호다. 일꾼 넷이 코어 4 · 5 · 6 · 7 에 하나씩 앉아서 각자 99.9% 를 쓴다. CPU 사용률은 100% 다. 그런데 **압박은 0** 이다. 모두 자기 코어가 있으니 **아무도 기다리지 않았다.**

이번엔 일꾼을 **8개** 띄운다. 앞의 것이 식도록 1분 쉬고 친다.

```bash
sleep 60
stress-ng --cpu 8 --timeout 30s --quiet &
sleep 25
cat /sys/fs/cgroup/cpu.pressure
wait
```

```text
some avg10=90.18 avg60=32.88 avg300=7.92 total=24103388
full avg10=0.00 avg60=0.00 avg300=0.00 total=46746
```

CPU 사용률은 아까와 똑같이 100% 다(코어 4개가 다 일한다). 하지만 이번엔 일꾼 8개가 코어 4개를 나눠 써야 해서, **언제나 누군가는 줄을 서 있다.** 그래서 `some` 이 크게 올랐다. 반면 `full` 은 그대로 0 이다. 언제나 4개는 돌고 있어서 "전부 기다림"은 한 번도 없었다.

| | CPU 사용률 | `some` | `full` |
|---|---|---|---|
| 일꾼 4개 / 코어 4개 | 100% | 0 | 0 |
| 일꾼 8개 / 코어 4개 | 100% | 높음 | 0 |

사용률만 보면 두 경우가 똑같다. **PSI 를 봐야 둘이 구별된다.** "CPU 를 더 달아야 하나"에 답하는 숫자는 사용률이 아니라 `some` 이다.

## 4. avg 는 늦게 따라온다

그런데 이상하다. 일꾼 8개면 줄은 **처음부터 끝까지** 섰을 텐데 `avg10` 이 100 이 아니라 90 쯤이고, `avg60` 은 33 쯤밖에 안 된다.

`avg` 는 "최근 10초를 잘라서 낸 평균"이 아니라 **지수 이동 평균**이다. 커널은 2초마다 새 값을 조금씩 섞어 평균을 고친다. 그래서 갑자기 바뀐 상황을 **천천히 따라간다.** 계속 100% 인 상황이 t초 이어지면 `avg10` 은 대략 `100 × (1 − e^(−t/10))` 까지 오른다. 25초면 약 92, `avg60` 은 약 34 다. 위 출력과 거의 맞는다.

직접 보자. 아래 스크립트는 2초마다 `avg10` 과, `total` 이 늘어난 양으로 **직접 계산한 지난 2초의 압박**을 나란히 찍는다. `/root/psi-watch.sh` 로 저장한다.

```bash
cat > /root/psi-watch.sh <<'EOF'
#!/bin/bash
# 2초마다 cpu.pressure 의 some 줄을 읽어서
# 커널이 낸 avg10 과, total 로 직접 계산한 "지난 2초 동안의 압박"을 나란히 찍는다
f=${2:-/sys/fs/cgroup/cpu.pressure}
read_total() { grep ^some "$f" | sed 's/.*total=//'; }
read_avg10() { grep ^some "$f" | sed 's/.*avg10=\([0-9.]*\).*/\1/'; }
prev=$(read_total); prev_t=${EPOCHREALTIME/./}
for i in $(seq 1 "${1:-20}"); do
  sleep 2
  total=$(read_total); t=${EPOCHREALTIME/./}
  pct=$(( (total - prev) * 100 / (t - prev_t) ))
  printf "%3ds  avg10=%6s  지난2초=%3d%%\n" $((i*2)) "$(read_avg10)" "$pct"
  prev=$total; prev_t=$t
done
EOF
chmod +x /root/psi-watch.sh
```

- `total` 은 µs 단위 누계라서, 두 번 읽은 **차이 ÷ 그 사이 흐른 시간(µs)** 이 곧 그 구간의 압박 비율이다
- `EPOCHREALTIME` 은 bash 가 주는 "지금 시각(초.마이크로초)"이다. 점을 빼면 µs 정수가 된다. `sleep 2` 가 정확히 2초가 아니라서 실제 흐른 시간으로 나눈다

일꾼 8개를 20초 돌리면서 40초 동안 지켜본다. 이번에도 1분 쉬고 시작한다. `avg10` 이 0 근처에서 출발해야 오르는 모습이 보인다.

```bash
sleep 60
stress-ng --cpu 8 --timeout 20s --quiet & /root/psi-watch.sh 20; wait
```

```text
  2s  avg10= 14.53  지난2초= 79%
  4s  avg10= 29.83  지난2초=100%
  6s  avg10= 42.36  지난2초= 99%
  8s  avg10= 52.80  지난2초= 99%
 10s  avg10= 68.17  지난2초=100%
 12s  avg10= 73.75  지난2초= 99%
 14s  avg10= 78.51  지난2초= 99%
 16s  avg10= 82.40  지난2초=100%
 18s  avg10= 85.59  지난2초=100%
 20s  avg10= 86.75  지난2초= 89%
 22s  avg10= 71.03  지난2초=  0%
 24s  avg10= 58.16  지난2초=  0%
 26s  avg10= 47.63  지난2초=  0%
 28s  avg10= 39.00  지난2초=  0%
 30s  avg10= 31.93  지난2초=  0%
 32s  avg10= 26.15  지난2초=  0%
 34s  avg10= 21.41  지난2초=  0%
 36s  avg10= 17.53  지난2초=  0%
 38s  avg10= 14.35  지난2초=  0%
 40s  avg10= 11.75  지난2초=  0%
```

- **올라갈 때**: 실제로는 4초쯤부터 100% 인데, `avg10` 은 20초가 지나도 87 이다
- **내려갈 때**: 일꾼이 끝난 22초부터 실제는 0% 인데, `avg10` 은 20초가 지나도 12 가 남아 있다

그래서 PSI 를 쓰는 프로그램을 짤 때 고를 것이 생긴다.

| 쓰는 값 | 좋은 점 | 나쁜 점 |
|---|---|---|
| `avg10` 등 | 읽기만 하면 된다. 출렁임이 걸러진다 | 수십 초 늦다. "방금 끝났다"를 못 본다 |
| `total` 두 번 읽은 차이 | 내가 정한 구간의 **정확한 값**이다 | 두 번 읽고 시간을 재야 한다. 구간이 짧으면 출렁인다 |

"지금 이 순간 압박이 있나"를 판단해야 한다면 `total` 차이를 쓴다. 대시보드에 추세를 그린다면 `avg` 가 편하다.

## 5. 그룹별로 보면 full 이 생긴다

PSI 는 cgroup 마다 따로 센다. 실습용 그룹을 하나 만든다. 자세한 cgroup 다루기는 [다음 편]({% post_url 2026-12-28-linux-res-cgroup %})에서 하고, 여기서는 따라 치기만 한다.

```bash
cd /sys/fs/cgroup
mkdir init
for p in $(cat cgroup.procs); do echo $p > init/cgroup.procs; done 2>/dev/null
cat cgroup.procs
echo "+cpu +cpuset +memory +io +pids" > cgroup.subtree_control
mkdir lab
```

- 맨 위 그룹에 있던 프로세스(지금 셸)를 `init` 이라는 하위 그룹으로 옮긴다. `cat cgroup.procs` 가 아무것도 안 찍으면 다 옮겨진 것이다
- 목록을 읽는 `cat` 자신도 목록에 끼어 있다가 바로 끝나서 "No such process" 가 한 번 나온다. 그래서 `2>/dev/null` 로 가렸다
- 그다음 하위 그룹들이 CPU · 메모리 등을 나눠 쓰게 켜고, 실습용 그룹 `lab` 을 만든다
- 순서가 이런 이유("프로세스가 있는 그룹은 하위에 자원을 나눠 줄 수 없다")는 다음 편에서 설명한다

명령을 원하는 그룹 안에서 돌리는 작은 도우미 `incg` 를 만든다. 이 시리즈 내내 쓴다.

```bash
cat > /usr/local/bin/incg <<'EOF'
#!/bin/sh
# 사용법: incg 그룹 명령 [인자...]   (그룹은 /sys/fs/cgroup 아래 경로, 예: lab 또는 lab/a)
# 이 셸을 그 그룹에 넣은 뒤 명령으로 바뀐다. 그래서 명령과 그 자식이 모두 그 그룹 안에서 돈다
g=$1; shift
echo $$ > /sys/fs/cgroup/$g/cgroup.procs
exec "$@"
EOF
chmod +x /usr/local/bin/incg
incg lab cat /proc/self/cgroup
```

```text
0::/lab
```

`/proc/self/cgroup` 은 "이 프로세스가 어느 그룹에 있나"다. `cat` 이 `/lab` 안에서 돌았다.

### CPU 상한에 걸리면: some = full

`lab` 에 **CPU 0.5개** 상한을 건다. `cpu.max` 에 "100ms 마다 50ms 까지만"이라고 적는 것이다(다음 편에서 자세히). 그리고 일꾼 **하나**만 돌린다.

```bash
echo "50000 100000" > lab/cpu.max
incg lab stress-ng --cpu 1 --timeout 30s --quiet &
sleep 25
cat lab/cpu.pressure
grep -E '^(usage_usec|nr_periods|nr_throttled|throttled_usec)' lab/cpu.stat
wait
echo max > lab/cpu.max
```

```text
some avg10=43.01 avg60=15.77 avg300=3.80 total=12159282
full avg10=43.01 avg60=15.77 avg300=3.80 total=12159282
```

```text
usage_usec 12517894
nr_periods 250
nr_throttled 249
throttled_usec 12438814
```

일꾼 하나가 100ms 중 50ms 돌고, 나머지 50ms 는 **상한에 막혀(throttled) 기다린다.** 이 그룹에서 일하려는 작업은 그 하나뿐이니, 그게 기다리는 동안은 "전부 기다림"이다. 그래서 **`some` 과 `full` 이 같다.** 실제 값은 50% 이고, `avg10` 은 지수 평균이라 아직 거기까지 못 따라왔다. `cpu.stat` 의 `nr_throttled`(막힌 횟수)와 `throttled_usec`(막힌 시간)가 그 기다림의 기록이다.

시스템 전체에서는 0 이던 CPU `full` 이 그룹에서는 의미가 있다. **놀고 있는 코어가 있어도 이 그룹은 상한 때문에 못 쓴다.** 쿠버네티스에서 CPU `limits` 가 걸린 파드가 바로 이 모양이다([기초 8편의 스로틀링]({% post_url 2026-12-03-k8s-basics-resources %}#3-cpu-를-넘으면-죽지-않고-느려진다)). 노드는 한가한데 그 파드만 느릴 때, 그 파드의 `cpu.pressure` 에 `full` 이 찍힌다.

### 메모리: 할당을 일부러 늦추면

메모리 압박도 만들어 본다. `lab` 의 메모리를 200MB 근처로 묶고(`memory.high`), 300MB 를 쓰려는 일꾼을 돌린다. 스왑은 끈다(`memory.swap.max=0`). 내 PC 의 스왑을 건드리지 않게 하려는 것이다.

```bash
echo 0 > lab/memory.swap.max
echo 200M > lab/memory.high
incg lab stress-ng --vm 1 --vm-bytes 300M --timeout 30s --quiet &
sleep 25
cat lab/memory.pressure
cat lab/memory.current
grep ^high lab/memory.events
wait
echo max > lab/memory.high
echo max > lab/memory.swap.max
```

```text
some avg10=69.10 avg60=21.92 avg300=5.14 total=16645031
full avg10=69.10 avg60=21.92 avg300=5.14 total=16645031
```

```text
221130752
```

```text
high 3138
```

`memory.high` 는 넘으면 죽이는 선(`memory.max`)이 아니라 **넘으면 늦추는 선**이다. 그룹이 이 선을 넘으면 커널은 메모리를 되찾으려 애쓰고, 그래도 안 되면 그 그룹의 할당을 **일부러 잠깐씩 재운다.** 스왑이 없으니 되찾을 것도 없어서, 일꾼은 대부분의 시간을 멈춰 있다. 그 멈춤이 `memory.pressure` 로 잡혔다. `memory.current`(지금 쓰는 양)는 200MB 언저리(약 210MiB)에 붙잡혀 있고, `memory.events` 의 `high` 는 선을 넘은 횟수다.

> 끝날 때 `stress-ng: warn: ... metrics-check: all bogo-op counters are zero` 같은 경고가 한 줄 나올 수 있다. 너무 막혀서 일한 양을 못 셌다는 뜻이라 무시해도 된다.
{: .prompt-tip }

## 6. 기준을 넘으면 알려 달라: trigger

`avg` 가 늦고, `total` 을 자주 읽기는 번거롭다. 그래서 커널은 **"이 기준을 넘으면 깨워 달라"** 를 등록하는 길도 준다. PSI 파일을 열어 `some 150000 1000000` 처럼 쓰면 "1초(1,000,000µs) 창 안에서 기다린 시간이 150ms(150,000µs)를 넘으면 알려 달라"는 뜻이다. 그다음 `poll()` 로 기다린다.

`/root/psi-trigger.py` 로 저장한다.

```python
# lab 그룹의 CPU 압박(some)이 1초 동안 150ms(15%)를 넘으면 알려 달라고 커널에 등록하고 기다린다
import os, select, time

fd = os.open("/sys/fs/cgroup/lab/cpu.pressure", os.O_RDWR | os.O_NONBLOCK)
os.write(fd, b"some 150000 1000000")       # 기준 150000us, 창 1000000us
p = select.poll()
p.register(fd, select.POLLPRI)

start = time.time()
for _ in range(3):
    if not p.poll(30_000):                 # 최대 30초 기다림
        print("30초 동안 신호 없음")
        break
    print(f"{time.time() - start:5.1f}s  압박 신호")
```

이것을 띄워 두고, 3초 뒤 `lab` 에서 일꾼 8개를 5초 돌린다.

```bash
python3 /root/psi-trigger.py &
sleep 3
incg lab stress-ng --cpu 8 --timeout 5s --quiet
wait
```

```text
  3.3s  압박 신호
  4.4s  압박 신호
  5.4s  압박 신호
```

일꾼이 뜬 3초 직후부터 신호가 왔다. `avg10` 처럼 몇십 초 늦지 않다. 커널은 압박이 있는 동안 창의 1/10 마다(여기선 100ms) 값을 확인하고, 알림은 **창 하나에 한 번**으로 묶어 보낸다. 그래서 1초 간격으로 왔다.

알아 둘 규칙([커널 문서](https://docs.kernel.org/accounting/psi.html)):

- 창은 **0.5초 ~ 10초** 사이다
- root 가 아니어도 등록할 수 있다. 다만 그때는 창이 **2초의 배수**여야 한다
- 파일을 닫으면 등록이 풀린다

이 장치를 쓰는 대표가 **메모리가 바닥나기 전에 프로세스를 정리하는 데몬**이다. systemd 의 [systemd-oomd](https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html) 나 안드로이드의 메모리 관리자(lmkd)가 메모리 PSI 를 보고 움직인다. 호스트에서 `ps -eLo cls,rtprio,comm | grep psimon` 을 쳐서 `psimon` 이라는 커널 스레드가 보이면, 누군가 trigger 를 걸어 둔 것이다(이 스레드가 압박을 지켜본다).

## 7. 쿠버네티스에서

kubelet 도 PSI 를 읽는다. [쿠버네티스 문서](https://kubernetes.io/docs/reference/instrumentation/understand-psi-metrics/)에 따르면 v1.33 에 들어와 **v1.36 에 Stable** 이 됐고(`KubeletPSI`), 노드 · 파드 · 컨테이너 단위 값을 두 곳으로 내보낸다.

- kubelet Summary API: `kubectl get --raw "/api/v1/nodes/<노드>/proxy/stats/summary"` 의 `cpu.psi` · `memory.psi` · `io.psi`
- `/metrics/cadvisor`: `container_pressure_cpu_stalled_seconds_total` 같은 Prometheus 지표

[기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s(v1.37)에서 노드 값을 뽑아 보면 이렇다(컨테이너 밖, 내 PC 에서).

```bash
node=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
kubectl get --raw "/api/v1/nodes/$node/proxy/stats/summary" | python3 -c 'import sys,json; print(json.load(sys.stdin)["node"]["cpu"]["psi"])'
```

```text
{'full': {'total': 589128629, 'avg10': 0, 'avg60': 0, 'avg300': 0}, 'some': {'total': 600504384, 'avg10': 0, 'avg60': 0, 'avg300': 0}}
```

파드가 limits 때문에 느린지(그 파드의 CPU `full`), 노드에 일이 몰려 줄을 서는지(노드의 CPU `some`)를 사용률 그래프보다 정확히 가를 수 있다.

## 8. 치우기

이번 편에서 만든 그룹 설정은 다음 편에서도 쓴다. 상한은 이미 다 풀었다(`max`). 파일만 지우고 싶으면:

```bash
rm -f /root/psi-watch.sh /root/psi-trigger.py
```

실습을 아예 끝내려면 컨테이너 밖에서 `docker rm -f oslab` 이다. 다음 편에서 다시 만들면 된다.

## 9. 정리

| 질문 | 답 |
|---|---|
| PSI 가 세는 것 | 자원이 모자라 **기다린 시간**(CPU · 메모리 · 입출력) |
| `some` | 작업 중 **하나라도** 기다린 시간. "누군가 늦어진다" |
| `full` | **일하려는 작업이 전부** 기다린 시간. "아무도 진도를 못 나간다". CPU 는 그룹에서만 의미 있다 |
| `avg10/60/300` | 지수 이동 평균(%), 2초마다 갱신. **늦게 따라온다** |
| `total` | 기다린 시간 누계(µs). 두 번 읽어 차이 ÷ 시간 = 그 구간의 정확한 값 |
| `/proc/pressure/*` | 기계 전체. 컨테이너 안에서도 전체가 보인다 |
| `<cgroup>/cpu.pressure` 등 | 그 그룹 안의 작업만 |
| trigger | 파일에 `some 150000 1000000` 을 쓰고 `poll()`. 기준을 넘으면 바로 알려 준다 |

기억할 것:

1. **사용률이 아니라 기다린 시간을 본다.** 100% 사용률이어도 압박은 0 일 수 있다
2. **`avg` 는 수십 초 늦다.** 지금 값이 필요하면 `total` 차이나 trigger 를 쓴다
3. **CPU `full` 은 그룹에서 본다.** 상한(limits)에 막힌 그룹은 놀고 있는 코어가 있어도 `full` 이 찍힌다

[다음 편]({% post_url 2026-12-28-linux-res-cgroup %})에서는 오늘 따라 친 cgroup 을 제대로 다룬다. 그룹을 통째로 **얼리고**(`cgroup.freeze`), CPU 를 **상한**(`cpu.max`)과 **비중**(`cpu.weight`)으로 나누고, 쓴 양을 `cpu.stat` · `memory.current` 로 읽는다.

{% include series.html %}
