---
title: "리눅스 자원 · 스케줄링 2 — cgroup v2 로 프로세스 묶음 다루기: freeze · cpu.max · cpu.weight · cpu.stat · memory.current"
date: 2026-12-28 13:10:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, cgroup, cgroup-v2, freeze, cpu-max, cpu-weight, memory, oom]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 2
image:
  path: /assets/img/posts/linux-res-cgroup.svg
  alt: 실습 컨테이너의 cgroup 트리. 맨 위 그룹은 subtree_control 로 cpu · memory 등을 켜 주고 프로세스는 두지 않는다. 그 아래 init 에는 원래 있던 셸을, lab 에는 코어 2개 상한을 둔다. lab 아래 a 와 b 는 cpu.weight 100 과 300 으로 CPU 를 1 대 3 으로 나눈다
---

[1편]({% post_url 2026-12-28-linux-res-psi %})에서 PSI 를 그룹별로 보려고 cgroup 을 따라 치기만 했다. 이번에는 cgroup 자체를 다룬다. cgroup 은 **프로세스 여러 개를 한 묶음으로 보고, 그 묶음 단위로 멈추고 · 막고 · 나누고 · 재는** 리눅스 장치다. 컨테이너와 쿠버네티스 파드의 자원 제한이 모두 이것 위에 있다([기초 8편]({% post_url 2026-12-03-k8s-basics-resources %}#2-숫자가-cgroup-파일이-된다)).

이번 편에서 손으로 해 볼 것:

- 트리 만들기와 **"프로세스가 있는 그룹은 자원을 나눠 줄 수 없다"** 규칙
- 묶음을 통째로 **얼리기**(`cgroup.freeze`)와 **죽이기**(`cgroup.kill`)
- CPU **상한**(`cpu.max`)과 **비중**(`cpu.weight`), 그리고 둘이 다르게 듣는 순간
- 쓴 양 읽기: `cpu.stat`, `memory.current` (파일 캐시도 들어간다는 함정)
- `memory.high` 와 `memory.max` 의 차이: 늦추기와 죽이기

> 1편의 실습 컨테이너 `oslab` 을 그대로 쓴다. 아래 출력은 1편과 같은 환경(코어 4개, 리눅스 7.0)에서 실제로 친 결과다.
{: .prompt-info }

![실습 컨테이너 안의 cgroup 트리](/assets/img/posts/linux-res-cgroup.svg){: w="960" h="520" }
_폴더 하나가 묶음 하나다. 위 그룹이 켜 준 자원만 아래 그룹이 나눠 가진다_

## 0. 준비

1편에 이어서 하고 있으면 그대로 넘어간다. 컨테이너를 새로 띄웠거나 `docker start -ai oslab` 으로 다시 들어왔다면 cgroup 은 처음 상태로 돌아가 있다(컨테이너를 다시 시작하면 Docker 가 cgroup 을 새로 만든다). 아래를 치면 1편 끝 상태가 된다. 여러 번 쳐도 괜찮다.

```bash
cd /sys/fs/cgroup
mkdir -p init lab
for p in $(cat cgroup.procs); do echo $p > init/cgroup.procs; done 2>/dev/null
echo "+cpu +cpuset +memory +io +pids" > cgroup.subtree_control
```

`incg`(명령을 원하는 그룹에서 돌리는 도우미)가 없으면 [1편 5장]({% post_url 2026-12-28-linux-res-psi %}#5-그룹별로-보면-full-이-생긴다)의 것을 다시 만든다. 파일이라 컨테이너를 다시 시작해도 남아 있다.

## 1. cgroup v2 는 폴더 트리다

cgroup v2 는 `/sys/fs/cgroup` 아래 **폴더 하나가 그룹 하나**다. 폴더를 만들면(`mkdir`) 그룹이 생기고, 안에 설정 파일들이 저절로 생긴다. 지우는 것은 `rmdir` 이다(안이 비어 있어야 한다).

```bash
cat /sys/fs/cgroup/cgroup.controllers
cat /sys/fs/cgroup/cgroup.subtree_control
cat /sys/fs/cgroup/lab/cgroup.controllers
```

```text
cpuset cpu io memory hugetlb pids rdma misc dmem
cpuset cpu io memory pids
cpuset cpu io memory pids
```

| 파일 | 뜻 |
|---|---|
| `cgroup.controllers` | 이 그룹이 **쓸 수 있는** 자원(컨트롤러) |
| `cgroup.subtree_control` | 이 그룹이 **아래 그룹들에게 켜 준** 자원 |
| `cgroup.procs` | 이 그룹에 속한 프로세스 번호 |

맨 위가 `cpu memory ...` 를 켜 줬기 때문에 `lab` 의 `cgroup.controllers` 에 그것들이 보인다. 켜 주지 않은 자원(예: `hugetlb`)은 `lab` 에서 쓸 수 없고, 관련 파일도 안 생긴다. **자원은 위에서 아래로 켜 내려간다.**

### 규칙: 프로세스가 있는 그룹은 나눠 줄 수 없다

1편에서 맨 위의 셸을 굳이 `init` 으로 옮긴 이유가 이것이다. 확인해 보자. `lab` 에 프로세스 하나(`sleep`)를 넣고, `lab` 이 아래 그룹에게 메모리를 켜 주게 해 본다.

```bash
cd /sys/fs/cgroup
sleep 300 &
echo $! > lab/cgroup.procs
echo +memory > lab/cgroup.subtree_control
echo +cpu > lab/cgroup.subtree_control
cat lab/cgroup.subtree_control
```

```text
bash: echo: write error: Device or resource busy
cpu
```

메모리는 **거절**(`Device or resource busy`)됐고, CPU 는 됐다. 커널 문서가 **"no internal process" 규칙**이라 부르는 것이다. 메모리 · 입출력처럼 그룹 단위로만 나눌 수 있는 자원(domain 컨트롤러)은, 어떤 그룹이 프로세스를 직접 가지면서 동시에 아래 그룹들에게 나눠 줄 수 없다. 그러면 "그 그룹의 프로세스"와 "아래 그룹들"이 같은 몫을 두고 어떻게 나눌지 정할 수 없기 때문이다. CPU · cpuset · pids 는 스레드 단위로도 나눌 수 있는 컨트롤러라 예외다. 그래도 헷갈리지 않으려면 **프로세스는 맨 아래(잎) 그룹에만 둔다**고 기억하면 된다.

치운다.

```bash
kill $!
echo -cpu > lab/cgroup.subtree_control
```

> systemd 를 쓰는 리눅스에서는 systemd 가 이 트리의 주인이다(`system.slice`, `user.slice` 등). 손으로 `/sys/fs/cgroup` 바로 아래를 고치면 systemd 와 엇갈릴 수 있다. 호스트에서는 `systemd-run --scope -p CPUQuota=50% 명령` 처럼 systemd 를 통하는 게 맞다. 이 실습은 `--cgroupns=private` 로 컨테이너만의 트리를 받아서 마음대로 만진다.
{: .prompt-warning }

## 2. 묶음째 얼리기 · 죽이기

### cgroup.freeze

`cgroup.freeze` 에 `1` 을 쓰면 그 그룹(과 그 아래 전부)의 프로세스가 **그 자리에서 멈춘다.** `0` 을 쓰면 하던 일을 이어 간다. 0.1초마다 숫자를 하나씩 올려 파일에 쓰는 셸을 `lab` 에 띄우고 얼려 보자.

```bash
cd /sys/fs/cgroup
incg lab sh -c 'i=0; while :; do i=$((i+1)); echo $i > /tmp/count; sleep 0.1; done' &
sleep 2
cat /tmp/count
echo 1 > lab/cgroup.freeze
sleep 0.5
cat lab/cgroup.events
a=$(cat /tmp/count); sleep 3; b=$(cat /tmp/count); echo "3초 전 $a, 지금 $b"
ps -o pid,stat,wchan:20,comm -p $(paste -sd, lab/cgroup.procs)
```

```text
20
```

```text
populated 1
frozen 1
```

```text
3초 전 20, 지금 20
```

```text
    PID STAT WCHAN                COMMAND
   3370 S    get_signal           sh
   3391 S    get_signal           sleep
```

- `cgroup.events` 의 `frozen 1` 이 "다 얼었다"는 확인이다. 쓰자마자 얼지 않을 수 있어서(프로세스가 커널 안에서 하던 일을 마쳐야 한다) 이 값을 보고 판단한다
- 3초 동안 숫자가 안 올랐다
- 얼어 있는 프로세스는 `S`(잠듦) 상태이고, 커널 안 `get_signal` 에서 기다린다. 신호를 처리하는 자리에 붙잡아 두는 방식이라서다. **CPU 를 전혀 안 쓴다**

녹인다.

```bash
echo 0 > lab/cgroup.freeze
sleep 1
cat /tmp/count
```

```text
30
```

얼기 전 값(20)에서 이어서 올라간다. 메모리 · 열린 파일 · 소켓은 그대로 둔 채 **시간만 멈췄다가 다시 흐른다.** `docker pause` · `docker unpause` 가 바로 이것이다. 프로세스 하나에 `kill -STOP` 을 보내는 것과 달리, 그룹 안의 **모든 프로세스와 그 자식**을 한 번에, 빠짐없이 멈춘다. 멈춘 사이 새로 생기는 자식도 없다.

### cgroup.kill

그룹을 통째로 끝내려면 `cgroup.kill` 에 `1` 을 쓴다. 그룹 안 모든 프로세스에 `SIGKILL` 을 보낸다.

```bash
echo 1 > lab/cgroup.kill
sleep 0.5
cat lab/cgroup.procs | wc -l
cat lab/cgroup.events
```

```text
0
populated 0
frozen 0
```

프로세스를 하나씩 찾아 `kill` 하면 그 사이 새 자식이 생겨서 빠져나갈 수 있다. `cgroup.kill` 은 그런 틈이 없다. `populated 0` 은 "그룹(과 아래)에 프로세스가 하나도 없다"는 뜻이다. 쿠버네티스가 파드를 지울 때 컨테이너 런타임이 하는 일도 결국 이 그룹을 비우는 것이다.

## 3. CPU 상한: cpu.max

`cpu.max` 에는 숫자 두 개를 쓴다. **"주기(period) 마다 이만큼(quota)까지만"** 이다. 단위는 µs 다.

| 쓰는 값 | 뜻 |
|---|---|
| `max 100000` | 상한 없음(기본) |
| `50000 100000` | 100ms 마다 50ms → 코어 **0.5개** |
| `200000 100000` | 100ms 마다 200ms → 코어 **2개** (여러 코어를 합쳐 200ms) |

쓴 CPU 시간을 재는 도우미를 하나 만든다. 그룹들의 `cpu.stat` 에서 `usage_usec`(지금까지 쓴 CPU 시간, µs)를 5초 간격으로 두 번 읽어서, 그 사이 **코어 몇 개 분량을 썼는지** 찍는다.

```bash
cat > /usr/local/bin/cpuuse <<'EOF'
#!/bin/sh
# 사용법: cpuuse 그룹... (예: cpuuse lab/a lab/b)
# 5초 동안 각 그룹이 쓴 CPU 시간을 재서 "코어 몇 개 분량"으로 찍는다
for g in "$@"; do eval "a_$(echo $g | tr / _)=$(awk '/^usage_usec/{print $2}' /sys/fs/cgroup/$g/cpu.stat)"; done
sleep 5
for g in "$@"; do
  v=$(echo $g | tr / _); eval "a=\$a_$v"
  b=$(awk '/^usage_usec/{print $2}' /sys/fs/cgroup/$g/cpu.stat)
  echo "$g  $(( (b - a) / 50000 ))%  (코어 $(( (b - a) / 5000000 )).$(( (b - a) / 500000 % 10 ))개 분량)"
done
EOF
chmod +x /usr/local/bin/cpuuse
```

`lab` 아래에 그룹 `a` · `b` 를 만들고, `lab` 이 둘에게 CPU · 메모리를 나눠 주게 한다. `lab` 에는 이제 프로세스를 두지 않는다(1장의 규칙).

```bash
cd /sys/fs/cgroup
echo "+cpu +memory" > lab/cgroup.subtree_control
mkdir -p lab/a lab/b
```

`lab` 에 코어 2개 상한을 걸고, `lab/a` 에서 일꾼 4개를 돌린다.

```bash
echo "200000 100000" > lab/cpu.max
incg lab/a stress-ng --cpu 4 --timeout 15s --quiet &
sleep 5
cpuuse lab
ps -o pid,psr,pcpu,comm -C stress-ng-cpu
wait
echo max > lab/cpu.max
```

```text
lab  199%  (코어 1.9개 분량)
```

```text
    PID PSR %CPU COMMAND
   3421   5 50.0 stress-ng-cpu
   3422   7 50.2 stress-ng-cpu
   3423   4 50.1 stress-ng-cpu
   3424   6 49.8 stress-ng-cpu
```

일꾼 넷이 코어 넷에 하나씩 앉았지만, 그룹 전체가 코어 2개 분량에서 **잘렸다.** 그래서 각자 50% 다. 코어가 놀고 있어도 못 쓴다. 이 잘림이 1편 5장의 `full` 압박과 `cpu.stat` 의 `nr_throttled` 로 보인다. 상한은 `lab` 에 걸었는데 `lab/a` 가 잘렸다. **위 그룹의 상한은 아래 그룹 전부에 적용된다.**

> `cpu.max` 의 주기는 기본 100ms 다. 짧은 순간에 몰아 쓰는 프로그램은 주기 앞쪽에서 몫을 다 쓰고 나머지 시간 동안 멈춘다. 평균 사용량이 상한보다 낮아도 응답이 튀는 이유다. 남은 몫을 조금 모아 두게 하는 `cpu.max.burst` 도 있다.
{: .prompt-tip }

## 4. CPU 비중: cpu.weight

`cpu.weight` 는 상한이 아니라 **나눠 갖는 비율**이다. 기본 100, 범위 1 ~ 10000 이다. `a` 는 100, `b` 는 300 으로 두고 둘 다 일꾼 4개씩 돌린다. `b` 는 12초 뒤에 끝나게 한다.

```bash
cd /sys/fs/cgroup
echo 100 > lab/a/cpu.weight
echo 300 > lab/b/cpu.weight
incg lab/a stress-ng --cpu 4 --timeout 25s --quiet &
incg lab/b stress-ng --cpu 4 --timeout 12s --quiet &
sleep 4; cpuuse lab/a lab/b
sleep 5; cpuuse lab/a lab/b
wait
```

```text
lab/a  97%  (코어 0.9개 분량)
lab/b  303%  (코어 3.0개 분량)
```

```text
lab/a  401%  (코어 4.0개 분량)
lab/b  0%  (코어 0.0개 분량)
```

- 둘 다 바쁠 때: 코어 4개를 **100 : 300 = 1 : 3** 으로 나눴다
- `b` 가 끝난 뒤: `a` 가 코어 4개를 **다** 쓴다

이게 상한과 비중의 차이다.

| | `cpu.max` (상한) | `cpu.weight` (비중) |
|---|---|---|
| 언제 듣나 | **늘** | **다툴 때만** |
| 남는 CPU | 있어도 못 쓴다 | 있으면 다 쓴다 |
| 쿠버네티스 | `limits.cpu` | `requests.cpu` |

비중은 다른 그룹이 놀면 아무 제약이 없다. "CPU 를 몇 개 보장한다"가 아니라 "다툴 때 이 비율로 나눈다"다. 쿠버네티스의 `requests.cpu` 가 `cpu.weight` 로 바뀌는데, 이 값이 작은 파드에서 무슨 일이 생기는지는 [3편]({% post_url 2026-12-28-linux-res-nice-weight %}#6-쿠버네티스-requestscpu-가-cpuweight-가-된다)에서 본다.

## 5. 쓴 양 읽기: cpu.stat

`cpu.stat` 는 그룹이 쓴 CPU 의 기록이다.

```bash
head -6 /sys/fs/cgroup/lab/a/cpu.stat
grep -E '^(nr_periods|nr_throttled|throttled_usec)' /sys/fs/cgroup/lab/cpu.stat
```

```text
usage_usec 93196532
user_usec 93145638
system_usec 50894
nice_usec 0
core_sched.force_idle_usec 0
nr_periods 0
```

```text
nr_periods 452
nr_throttled 450
throttled_usec 44942254
```

| 칸 | 뜻 |
|---|---|
| `usage_usec` | 지금까지 쓴 CPU 시간 누계(µs). `user_usec + system_usec` |
| `user_usec` · `system_usec` | 사용자 공간 · 커널 안에서 쓴 시간 |
| `nr_periods` | `cpu.max` 주기가 지나간 횟수(상한이 걸린 그룹에서만 센다) |
| `nr_throttled` | 그중 **몫을 다 써서 잘린** 주기 수 |
| `throttled_usec` | 잘려서 기다린 시간 누계 |

`lab/a` 는 상한이 없어서 `nr_periods 0` 이다. 상한을 건 `lab` 쪽에 잘린 기록이 남아 있다. 누계라서 1편 5장(0.5개, 30초 → 약 300 주기)과 이번 3장(2개, 15초 → 약 150 주기)이 합쳐져 452 다. **"이 파드가 limits 에 걸리고 있나"** 는 `nr_throttled / nr_periods` 로 본다. 거의 1 이면 매 주기 잘리고 있다는 뜻이다.

`usage_usec` 는 누계라서, 사용률은 1편의 PSI `total` 처럼 **두 번 읽은 차이 ÷ 흐른 시간**으로 계산한다. 위의 `cpuuse` 가 그렇게 한다.

## 6. 쓴 메모리 읽기: memory.current 의 함정

`memory.current` 는 그룹이 지금 쓰는 메모리(바이트)다. 그런데 여기에는 프로그램이 잡은 메모리만이 아니라 **그 그룹이 읽고 쓴 파일의 캐시**도 들어간다. 100MB 파일을 하나 써 보자.

```bash
cd /sys/fs/cgroup
cat lab/a/memory.current
incg lab/a dd if=/dev/zero of=/root/f100 bs=1M count=100 status=none
cat lab/a/memory.current
grep -E '^(anon|file) ' lab/a/memory.stat
```

```text
946176
108052480
anon 0
file 104857600
```

`dd` 는 이미 끝났는데 `memory.current` 가 100MB 늘었다. `memory.stat` 을 보면 `anon`(프로그램이 잡은 메모리)은 0 이고 `file`(파일 캐시)이 100MB 다. 파일을 지우면 캐시도 사라진다.

```bash
rm /root/f100
cat lab/a/memory.current
```

```text
532480
```

이번엔 프로그램이 직접 80MB 를 잡게 한다.

```bash
incg lab/a python3 -c 'b = bytearray(80 * 1024 * 1024); import time; time.sleep(3)' &
sleep 2
cat lab/a/memory.current
grep -E '^(anon|file) ' lab/a/memory.stat
wait
cat lab/a/memory.peak
```

```text
87076864
anon 86822912
file 0
```

```text
109203456
```

이번엔 `anon` 이 80MB 남짓이다. `memory.peak` 는 이 그룹이 지금까지 가장 많이 쓴 양이다(100MB 파일을 쓸 때의 약 104MiB).

그래서 **`memory.current` 를 "프로그램이 쓰는 메모리"로 읽으면 틀린다.** 로그를 많이 쓰는 파드는 캐시 때문에 `memory.current` 가 한도 가까이 붙어 있곤 한다. 캐시는 모자라면 커널이 먼저 비우는 것이라 대개 문제가 아니다. 정말 위험한지는 `memory.stat` 의 `anon` 과, 1편의 `memory.pressure` 로 본다. 쿠버네티스가 퇴출 판단에 쓰는 "working set"이 `memory.current` 에서 비활성 파일 캐시를 뺀 값인 것도 같은 이유다([심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %})).

## 7. memory.high 와 memory.max

1편에서 `memory.high` 를 넘기면 **늦춘다**는 것을 봤다. `memory.max` 는 넘기면 **죽인다.** `lab/a` 에 100MB 상한을 걸고 200MB 를 잡으려 해 보자(스왑은 끈다).

```bash
cd /sys/fs/cgroup
echo 100M > lab/a/memory.max
echo 0 > lab/a/memory.swap.max
incg lab/a python3 -c 'b = bytearray(200 * 1024 * 1024); print("살아남음")'; echo "끝난 코드 $?"
grep -E '^(max|oom|oom_kill) ' lab/a/memory.events
echo max > lab/a/memory.max
echo max > lab/a/memory.swap.max
```

```text
Killed
끝난 코드 137
max 18
oom 1
oom_kill 1
```

`살아남음` 은 안 찍혔다. 끝난 코드 137 은 128 + 9(`SIGKILL`)이다. `memory.events` 에서:

- `max`: 상한에 닿은 횟수. 닿을 때마다 커널은 먼저 되찾기를 해 본다
- `oom`: 되찾아도 안 돼서 OOM 이 난 횟수
- `oom_kill`: 그래서 **이 그룹 안에서** 죽인 프로세스 수

기계 전체에는 메모리가 넉넉해도 이 그룹 안에서 OOM 이 난다. 쿠버네티스의 `OOMKilled` 가 바로 이것이다([기초 8편]({% post_url 2026-12-03-k8s-basics-resources %}#4-메모리를-넘으면-컨테이너째-죽는다)).

| | `memory.high` | `memory.max` |
|---|---|---|
| 넘으면 | 되찾기 + **늦추기** | 되찾기 + 안 되면 **OOM kill** |
| 보이는 곳 | `memory.pressure` 상승, `memory.events` 의 `high` | `memory.events` 의 `oom_kill` |
| 쓰임 | 부드러운 한도, 경고선 | 넘으면 안 되는 선 |

## 8. 치우기

```bash
cd /sys/fs/cgroup
echo 100 > lab/a/cpu.weight
echo 100 > lab/b/cpu.weight
rm -f /tmp/count
```

`lab/a` · `lab/b` 는 다음 편에서도 쓴다. 지우려면 `rmdir lab/a lab/b` 다(안에 프로세스가 없어야 한다).

## 9. 정리

| 하고 싶은 것 | 파일 | 확인 |
|---|---|---|
| 그룹에 프로세스 넣기 | `cgroup.procs` 에 PID 쓰기 | `/proc/<pid>/cgroup` |
| 아래 그룹에 자원 켜 주기 | `cgroup.subtree_control` 에 `+cpu` 등 | 아래 그룹의 `cgroup.controllers` |
| 통째로 멈추기 · 이어 가기 | `cgroup.freeze` 에 1 · 0 | `cgroup.events` 의 `frozen` |
| 통째로 끝내기 | `cgroup.kill` 에 1 | `cgroup.events` 의 `populated 0` |
| CPU 상한 | `cpu.max` 에 `quota period` | `cpu.stat` 의 `nr_throttled` |
| CPU 비중 | `cpu.weight` (1 ~ 10000, 기본 100) | 다툴 때 `usage_usec` 차이의 비율 |
| 쓴 CPU | `cpu.stat` 의 `usage_usec` | 두 번 읽은 차이 ÷ 시간 |
| 쓴 메모리 | `memory.current` (파일 캐시 포함) | `memory.stat` 의 `anon` · `file` |
| 메모리 한도 | `memory.high`(늦춤) · `memory.max`(죽임) | `memory.events` |

기억할 것:

1. **프로세스는 잎 그룹에만.** 메모리 · 입출력은 프로세스가 있는 그룹에서 아래로 나눠 줄 수 없다
2. **상한은 늘, 비중은 다툴 때만** 듣는다
3. **`memory.current` 에는 파일 캐시가 들어 있다.** 위험한지는 `anon` 과 `memory.pressure` 로 본다

[다음 편]({% post_url 2026-12-28-linux-res-nice-weight %})에서는 `cpu.weight` 와 옛날부터 있던 `nice` 가 왜 다르게 듣는지 본다. 같은 그룹 안에서는 `nice` 가 듣는데, 그룹이 다르면 `nice` 를 아무리 바꿔도 안 듣는다. 그리고 쿠버네티스의 작은 파드는 가중치가 1 ~ 4 밖에 안 된다.

{% include series.html %}
