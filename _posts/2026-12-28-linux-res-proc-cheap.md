---
title: "리눅스 자원 · 스케줄링 8 — /proc 을 싸게 읽기: /proc/stat 로 CPU 사용률 · MemAvailable · pread"
date: 2026-12-28 14:10:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, procfs, proc-stat, iowait, meminfo, memavailable, pread, monitoring]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 8
image:
  path: /assets/img/posts/linux-res-proc-cheap.svg
  alt: /proc 을 읽는 세 가지 방법의 한 번당 비용. 셸에서 cat 으로 읽으면 약 370µs, 매번 열고 읽고 닫으면 약 1~9µs, 한 번 열어 두고 pread 로 다시 읽으면 약 0.1~8µs 다. /proc/stat 는 코어와 인터럽트 수만큼 커서 어떻게 읽어도 비싸다
---

1 ~ 7편에서 PSI · `cpu.stat` · `schedstat` 같은 숫자를 계속 읽었다. 감시 프로그램(에이전트 · 수집기)은 이런 파일을 **1초에 몇 번씩, 몇 달 동안** 읽는다. 그러면 두 가지가 문제가 된다.

- **제대로 계산하나.** CPU 사용률 하나도 `iowait` 을 어디에 넣느냐에 따라 22% 가 되기도 100% 가 되기도 한다. 남은 메모리도 `MemFree` 를 보면 틀린다
- **싸게 읽나.** 읽는 방법에 따라 한 번에 0.1µs 부터 370µs 까지, 3000배 넘게 차이 난다. 감시하는 쪽이 감시받는 쪽의 CPU 를 먹으면 곤란하다

마지막 편은 이 둘을 다룬다.

> 1 ~ 5 · 7편의 실습 컨테이너 `oslab` 을 그대로 쓴다. 아래 출력은 같은 환경(코어 4개, 리눅스 7.0)에서 실제로 친 결과다.
{: .prompt-info }

![/proc 을 읽는 방법별 비용](/assets/img/posts/linux-res-proc-cheap.svg){: w="960" h="500" }
_같은 파일이라도 프로세스를 띄워 읽느냐, 열어 둔 채 다시 읽느냐에 따라 비용이 크게 다르다_

## 0. 준비

첫 코어 번호를 `C` 에 넣는다.

```bash
C=$(cut -d- -f1 /sys/fs/cgroup/cpuset.cpus.effective)
echo $C
```

```text
4
```

읽는 방법별 비용을 잴 프로그램이다. 파일마다 **"매번 열고 · 읽고 · 닫기"** 와 **"한 번 열어 두고 `pread` 로 처음부터 다시 읽기"** 를 n 번씩 해서 한 번에 걸린 시간을 찍는다. `/root/pr.c` 로 저장한다.

```c
// pr.c: 파일마다 "매번 열고 읽고 닫기" 와 "한 번 열어 두고 pread" 를 n 번씩 해서 한 번에 걸린 시간을 찍는다
// 사용법: ./pr 횟수 파일 [파일...]
#define _GNU_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <unistd.h>

static double now(void) {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec + t.tv_nsec / 1e9;
}

static char buf[1 << 20];                          /* 1MB: 파일 전체가 한 번에 들어가게 */

int main(int argc, char **argv) {
    int n = atoi(argv[1]);
    printf("%-32s %8s %12s %12s\n", "파일", "크기", "열고닫기", "pread");
    for (int f = 2; f < argc; f++) {
        ssize_t size = 0;
        double t0 = now();
        for (int i = 0; i < n; i++) {
            int fd = open(argv[f], O_RDONLY);
            size = read(fd, buf, sizeof buf);
            close(fd);
        }
        double a = (now() - t0) / n * 1e6;
        int fd = open(argv[f], O_RDONLY);
        t0 = now();
        for (int i = 0; i < n; i++)
            if (pread(fd, buf, sizeof buf, 0) < 0) return 1;
        double b = (now() - t0) / n * 1e6;
        close(fd);
        printf("%-32s %7zdB %10.1fus %10.1fus\n", argv[f], size, a, b);
    }
    return 0;
}
```

```bash
cd /root
gcc -O2 -o pr pr.c
ls pr
```

```text
pr
```

## 1. /proc/stat 로 CPU 사용률

`/proc/stat` 의 `cpu` 줄은 부팅 뒤 CPU 가 **어디에 시간을 썼는지**의 누계다. 첫 줄 `cpu` 는 모든 코어의 합, `cpu<N>` 은 코어 하나다.

```bash
getconf CLK_TCK
head -1 /proc/stat
grep "^cpu$C " /proc/stat
```

```text
100
cpu  290507808 115059 42424725 4299413881 5398124 0 10607524 0 78164 0
cpu4 18488873 4694 1785890 211802558 312987 0 363299 0 7476 0
```

단위는 `CLK_TCK`(USER_HZ) 분의 1초, 여기서는 10ms 다. 칸의 뜻은 [커널 문서](https://docs.kernel.org/filesystems/proc.html)에 있다.

| 칸 | 이름 | 뜻 |
|---|---|---|
| 1 | `user` | 사용자 공간에서 돈 시간 |
| 2 | `nice` | nice 가 0 보다 큰 작업이 사용자 공간에서 돈 시간(3편) |
| 3 | `system` | 커널 안에서 돈 시간 |
| 4 | `idle` | 쉰 시간 |
| 5 | `iowait` | 쉬었는데, 그 코어에서 **입출력을 기다리는 작업이 있던** 시간 |
| 6 · 7 | `irq` · `softirq` | 인터럽트 처리 |
| 8 | `steal` | 가상 머신에서, 호스트가 다른 VM 을 돌리느라 못 받은 시간 |
| 9 · 10 | `guest` · `guest_nice` | 이 기계가 VM 을 돌려 준 시간. **이미 `user` · `nice` 에 들어 있다** |

사용률은 1 · 7편처럼 **두 번 읽은 차이**로 낸다. 남은 질문은 "무엇을 일한 시간으로 치나"다.

### iowait 은 쉰 시간이다

코어 C 에서 디스크를 캐시 없이(`iflag=direct`) 4KB 씩 계속 읽게 해 놓고, 5초 동안 그 코어의 칸별 비율을 본다. 마지막 두 줄은 `iowait` 을 쉼으로 쳤을 때와 일로 쳤을 때의 사용률이다.

```bash
dd if=/dev/zero of=/root/big bs=1M count=256 status=none; sync
cpuline() { grep "^cpu$C " /proc/stat; }
taskset -c $C timeout 7 sh -c 'while :; do dd if=/root/big of=/dev/null bs=4k iflag=direct status=none; done' &
sleep 1
a=$(cpuline); sleep 5; b=$(cpuline)
wait
echo "$a $b" | awk '{split("user nice system idle iowait irq softirq steal",k," "); t=0; for(i=1;i<=8;i++){d[i]=$(i+12)-$(i+1); t+=d[i]}; for(i=1;i<=8;i++) printf "%s %d%%  ", k[i], d[i]*100/t; print ""; printf "iowait 을 쉼으로: %d%%\n", (t-d[4]-d[5])*100/t; printf "iowait 을 일로:   %d%%\n", (t-d[4])*100/t}'
rm -f /root/big
```

```text
user 2%  nice 0%  system 19%  idle 0%  iowait 77%  irq 0%  softirq 0%  steal 0%
iowait 을 쉼으로: 22%
iowait 을 일로:   100%
```

`dd` 는 대부분의 시간을 디스크 응답을 기다리며 잤다. 그동안 코어는 놀았고, 그 노는 시간이 `iowait` 으로 잡혔다(77%). 다른 작업이 왔다면 이 77% 동안 얼마든지 돌 수 있었다.

- **CPU 사용률 = (전체 − idle − iowait) ÷ 전체** 로 낸다. `iowait` 을 일로 치면 디스크만 기다리는 기계가 "CPU 100%" 로 보인다
- `iowait` 은 "디스크가 느리다"의 신호로도 믿기 어렵다. 문서도 이 값이 정확하지 않다고 적고 있다. 코어가 놀 때만 쌓이고, 기다리는 작업이 다른 코어로 옮겨 가면 엉뚱한 코어에 쌓인다. 입출력 압박은 1편의 `io.pressure` 가 낫다
- `guest` 를 또 더하면 두 번 센다. 위 계산이 앞 8칸만 쓰는 이유다
- VM 안이라면 `steal` 이 크게 나올 수 있다. 일한 시간은 아니지만 "CPU 를 못 받았다"는 신호다

## 2. 컨테이너 안의 /proc 은 기계 전체다

```bash
grep -c "^cpu" /proc/stat
grep -E "^MemTotal:" /proc/meminfo
cat /sys/fs/cgroup/cpuset.cpus.effective
```

```text
21
MemTotal:       131333384 kB
4-7
```

컨테이너는 코어 4개(4-7)만 쓰는데 `/proc/stat` 에는 코어 20개(+ 합계 줄)가, `/proc/meminfo` 에는 기계 전체 메모리(약 125GiB)가 보인다. `/proc/stat` · `/proc/meminfo` · `/proc/loadavg` · `/proc/pressure/*` 는 **컨테이너 것이 아니다.** 컨테이너 안에서 `top` · `free` 가 엉뚱한 값을 보여 주는 이유다.

컨테이너(또는 파드) 자신의 값은 cgroup 파일에서 읽는다.

| 알고 싶은 것 | 기계 전체 | 이 컨테이너(그룹) |
|---|---|---|
| CPU 쓴 시간 | `/proc/stat` | `cpu.stat` 의 `usage_usec`(2편) |
| 쓸 수 있는 코어 | `nproc` 은 affinity 기준 | `cpuset.cpus.effective`, 상한은 `cpu.max` |
| 메모리 | `/proc/meminfo` | `memory.current` · `memory.max` · `memory.stat`(2편) |
| 압박 | `/proc/pressure/*` | `cpu.pressure` · `memory.pressure` · `io.pressure`(1편) |

## 3. 남은 메모리는 MemAvailable

```bash
grep -E "^(MemFree|MemAvailable|Cached):" /proc/meminfo
dd if=/dev/zero of=/root/big2 bs=1M count=1024 status=none
grep -E "^(MemFree|MemAvailable|Cached):" /proc/meminfo
rm /root/big2
grep -E "^(MemFree|MemAvailable|Cached):" /proc/meminfo
```

```text
MemFree:         3799460 kB
MemAvailable:   116357356 kB
Cached:         104126496 kB
MemFree:         2733312 kB
MemAvailable:   116352660 kB
Cached:         105175072 kB
MemFree:         3781888 kB
MemAvailable:   116340228 kB
Cached:         104126496 kB
```

- 1GB 파일을 쓰자 `MemFree` 가 약 1GB 줄고 `Cached` 가 그만큼 늘었는데, `MemAvailable` 은 거의 그대로다. 쓴 내용이 파일 캐시(`Cached`)에 남았을 뿐이고, 캐시는 필요하면 바로 비울 수 있기 때문이다
- 파일을 지우자 캐시가 사라지고 `MemFree` 가 돌아왔다
- `MemFree` 만 보면 이 기계는 125GiB 중 4GB 도 안 남은 "거의 꽉 찬" 기계다. 실제로는 110GiB 넘게 쓸 수 있다

`MemAvailable` 은 커널이 "**스왑 없이 새 프로그램에 줄 수 있는 메모리**"를 어림한 값이다([커널 문서](https://docs.kernel.org/filesystems/proc.html)). 비울 수 있는 캐시 · 커널 버퍼를 더하고, 커널이 꼭 남겨 둬야 할 몫은 뺀다. "남은 메모리"를 알릴 때는 이것을 쓴다. `free` 의 `available` 칸이 이 값이다.

> 2편 6장의 `memory.current` 에 파일 캐시가 들어가는 것과 같은 이야기다. 그룹에서는 `memory.stat` 의 `anon`(프로그램이 잡은 것)과 `file`(캐시)을 나눠 본다.
{: .prompt-tip }

## 4. 싸게 읽기

### 프로세스를 띄우지 않는다

셸 스크립트로 감시할 때 가장 흔한 실수는 **읽을 때마다 프로그램을 띄우는 것**이다. `/proc/loadavg` 를 1000번 읽는 데 걸린 시간을 `cat` 과 셸 자체 기능(`read`)으로 비교한다.

```bash
time (for i in $(seq 1000); do cat /proc/loadavg > /dev/null; done)
time (for i in $(seq 1000); do read -r l < /proc/loadavg; done)
```

```text

real	0m0.366s
user	0m0.226s
sys	0m0.137s

real	0m0.003s
user	0m0.002s
sys	0m0.001s
```

한 번에 약 **370µs** 대 **3µs**, 100배 넘게 차이 난다. `cat` 은 읽을 때마다 새 프로세스를 만들고(fork) 프로그램을 올린다(exec). 읽는 것 자체보다 이쪽이 훨씬 비싸다. `| grep | awk` 처럼 파이프를 이으면 그 수만큼 더 든다.

### 열어 두고 pread

프로그램 안에서는 파일을 **한 번 열어 두고**, 읽을 때마다 `pread(fd, buf, 크기, 0)`(처음부터 다시 읽기)을 쓴다. 0장의 `pr` 로 2만 번씩 잰다.

```bash
/root/pr 20000 /proc/stat /proc/meminfo /proc/loadavg /proc/self/schedstat /sys/fs/cgroup/cpu.stat /sys/fs/cgroup/cpu.pressure
```

```text
파일                             크기 열고닫기        pread
/proc/stat                          6067B        9.2us        8.5us
/proc/meminfo                       1676B        1.9us        1.2us
/proc/loadavg                         27B        0.9us        0.3us
/proc/self/schedstat                  18B        0.8us        0.1us
/sys/fs/cgroup/cpu.stat              181B        1.9us        0.9us
/sys/fs/cgroup/cpu.pressure          109B        1.8us        0.8us
```

- 작은 파일은 열고 닫는 비용(경로 찾기, 파일 구조 만들기)이 대부분이라, `pread` 로 바꾸면 **2 ~ 8배** 빨라진다
- `/proc/stat` 은 어떻게 읽어도 8 ~ 9µs 다. 읽을 때마다 커널이 **코어 수 · 인터럽트 수만큼** 글자를 새로 만든다. 이 기계는 `intr` 줄 하나에 숫자가 2000개가 넘는다(`awk '/^intr/{print NF}' /proc/stat`). 코어가 수백 개인 서버에서는 더 비싸다
- 그래서 **필요한 것만 담긴 작은 파일을 고른다.** 내 그룹의 CPU 사용량만 필요하면 `/proc/stat` 대신 `cpu.stat`(0.9µs)이다

열어 둔 파일을 다시 읽어도 **새 값**이 나온다. `/proc` · cgroup 파일은 처음(offset 0)부터 읽을 때마다 그 순간의 내용을 새로 만들기 때문이다.

```bash
python3 -c '
import os, time
fd = os.open("/proc/stat", os.O_RDONLY)
for _ in range(2):
    print(os.pread(fd, 65536, 0).split(b"\n")[0].decode())
    time.sleep(1)'
```

```text
cpu  290508780 115059 42425158 4299427990 5398582 0 10607609 0 78164 0
cpu  290508862 115059 42425191 4299429828 5398583 0 10607612 0 78164 0
```

두 가지만 지킨다.

- **버퍼를 파일보다 넉넉히** 잡아 한 번에 다 읽는다. 여러 번에 나눠 읽으면 조각마다 다른 순간의 값이 섞일 수 있다
- 다시 읽을 때는 반드시 **offset 0** 부터다. `read()` 를 이어서 부르면 파일 끝(0바이트)만 돌아온다. `lseek(fd, 0, SEEK_SET)` 후 `read()` 도 된다

### 셸로 짜야 한다면

셸에서도 `read` 로 프로세스 없이 읽을 수 있다. 1초마다 기계 전체 CPU 사용률(1장의 식)을 세 번 찍는 예다.

```bash
unset pt pb
for k in 1 2 3 4; do
  read -r _ u n s i w q sq st _ < /proc/stat
  t=$((u+n+s+i+w+q+sq+st)); b=$((u+n+s+q+sq+st))
  [ -n "$pt" ] && echo "CPU $(( (b-pb)*100/(t-pt) ))%"
  pt=$t; pb=$b; sleep 1
done
```

```text
CPU 9%
CPU 9%
CPU 11%
```

`read` 는 첫 줄(`cpu` 합계)만 읽고, `_` 는 버리는 칸이다. 이렇게 짜면 감시 한 번에 프로세스가 하나도 안 생긴다(`sleep` 만 빼고).

## 5. 치우기

```bash
rm -f /root/pr /root/pr.c
ls /root/big /root/big2 2>&1 | head -2
```

```text
ls: cannot access '/root/big': No such file or directory
ls: cannot access '/root/big2': No such file or directory
```

시리즈 실습을 모두 끝냈으면 컨테이너 밖에서 `docker rm -f oslab` 으로 지운다.

## 6. 정리

| 질문 | 답 |
|---|---|
| `/proc/stat` CPU 사용률 | 두 번 읽은 차이로. (전체 − idle − **iowait**) ÷ 전체. 앞 8칸만 더한다(`guest` 는 이미 `user` 안) |
| `iowait` | 입출력을 기다리며 **논** 시간. 일한 시간이 아니고, 입출력 지표로도 부정확. `io.pressure` 를 본다 |
| 컨테이너의 `/proc` | `/proc/stat` · `meminfo` · `loadavg` 는 기계 전체. 자기 값은 cgroup 파일 |
| 남은 메모리 | `MemFree` 말고 `MemAvailable`(스왑 없이 줄 수 있는 어림값) |
| 싸게 읽기 | 프로세스 안 띄우기(`cat` 370µs vs `read` 3µs). 열어 두고 `pread(…, 0)`. 작은 파일 고르기 |
| `/proc/stat` 비용 | 코어 · 인터럽트 수에 비례(이 기계 약 8µs). 그룹 값만 필요하면 `cpu.stat` |

## 시리즈를 마치며

여덟 편으로 "리눅스가 CPU · 메모리를 어떻게 나누고, 그걸 어떻게 재는가"를 따라왔다.

- 재기: 기다린 시간 PSI(1편) · 스레드별 run_delay(7편) · `/proc` 을 바르게, 싸게(8편)
- 나누기: cgroup 의 상한 · 비중(2편), nice 와 가중치(3편)
- 앞세우기: 실시간 우선순위(4편), 코어 떼어 주기(5편), RT 커널(6편)

쿠버네티스의 `requests` · `limits` · QoS · CPU 매니저가 결국 이 위에 있다. 파드가 이상하게 느릴 때 이 시리즈의 파일들을 직접 열어 보면 대부분 답이 나온다.

{% include series.html %}
