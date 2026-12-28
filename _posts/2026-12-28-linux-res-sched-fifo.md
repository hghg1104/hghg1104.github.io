---
title: "리눅스 자원 · 스케줄링 4 — 실시간 스케줄링 SCHED_FIFO: 우선순위 · 선점 · 먼저 온 순서 · 스레드마다"
date: 2026-12-28 13:30:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, sched-fifo, sched-rr, realtime, chrt, sched-setattr, scheduler]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 4
image:
  path: /assets/img/posts/linux-res-sched-fifo.svg
  alt: 코어 하나의 시간 띠 네 줄. 같은 우선순위 FIFO 는 A 가 끝나야 B 가 돈다. RR 은 100ms 씩 번갈아 돈다. 우선순위 3 인 C 가 오면 우선순위 2 인 A 는 바로 밀려났다가 C 가 끝나면 이어 돈다. 실시간 작업이 보통 작업과 다투면 1초 중 50ms 만 보통 작업에 넘어간다
---

[3편]({% post_url 2026-12-28-linux-res-nice-weight %})까지는 **가중치로 나누는** 보통 스케줄러였다. 다투면 비율대로 나누고, 가중치가 작아도 조금은 돈다.

실시간 스케줄링(`SCHED_FIFO` · `SCHED_RR`)은 규칙이 전혀 다르다. **우선순위가 높은 작업이 돌 수 있으면 무조건 그것부터 돈다.** 낮은 쪽은 높은 쪽이 스스로 쉬기(잠들기 · 끝나기) 전까지 한 번도 못 돈다. 로봇 제어 루프처럼 "늦으면 안 되는" 일을 위한 장치다.

이번 편에서 손으로 확인할 것:

- 정책 · 우선순위 보기와 바꾸기(`chrt`)
- 실시간 작업이 보통 작업을 밀어내는 모습과, 그래도 남겨 두는 5%
- 깨어나는 속도 차이(보통 vs 실시간)
- 같은 우선순위: FIFO 는 **먼저 온 순서**, RR 은 번갈아
- 높은 우선순위는 **바로** 끼어든다(선점)
- 우선순위는 **스레드마다** 따로(`chrt -a`, `sched_setattr`)
- 권한, 그리고 `cpu.max` 가 실시간 작업을 **못 막는다**는 것

> 1 ~ 3편의 실습 컨테이너 `oslab` 을 그대로 쓴다. 아래 출력은 같은 환경(코어 4개, 리눅스 7.0)에서 실제로 친 결과다. 실시간 작업이 CPU 를 오래 붙잡으면 그 코어의 다른 일(커널 일 포함)이 밀리므로, **실습은 몇 초짜리만**, 우선순위는 **낮은 숫자(1 ~ 3)** 만 쓴다.
{: .prompt-warning }

![코어 하나에서 실시간 작업이 도는 순서](/assets/img/posts/linux-res-sched-fifo.svg){: w="960" h="540" }
_같은 우선순위면 먼저 온 쪽이 끝날 때까지, 높은 우선순위는 오는 즉시_

## 0. 준비

3편처럼 코어 하나에 몰아서 다툼을 만든다. 첫 코어 번호를 `C` 에 넣는다.

```bash
C=$(cut -d- -f1 /sys/fs/cgroup/cpuset.cpus.effective)
echo $C
```

```text
4
```

실험에 쓸 작은 C 프로그램 두 개를 만든다. 첫째는 정한 시간 동안 CPU 를 쓰며 도는 `spin` 이다. 언제 처음 CPU 를 받았는지(시작), 언제 끝났는지, 그동안 **실제로 CPU 를 쓴 시간**이 얼마인지 찍는다. 밀려나 있던 시간이 있으면 "끝 시각 − 시작 시각"보다 "실제로 돈 시간"이 짧아진다. `/root/spin.c` 로 저장한다.

```c
// spin.c: 정한 시간(초) 동안 CPU 를 쓰며 돈다. 시작 · 끝 시각과 실제로 CPU 를 쓴 시간을 찍는다
// 사용법: ./spin 초 이름 기준시각
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <sched.h>

static double now(clockid_t c) {
    struct timespec t;
    clock_gettime(c, &t);
    return t.tv_sec + t.tv_nsec / 1e9;
}

int main(int argc, char **argv) {
    double sec = atof(argv[1]);
    const char *name = argv[2];
    double t0 = atof(argv[3]);
    double start = now(CLOCK_REALTIME);
    printf("%s 시작 %5.2fs (CPU %d)\n", name, start - t0, sched_getcpu());
    fflush(stdout);
    while (now(CLOCK_REALTIME) - start < sec)
        ;                                       /* 바쁘게 돈다 */
    printf("%s 끝   %5.2fs (실제로 돈 시간 %.2fs)\n", name,
           now(CLOCK_REALTIME) - t0, now(CLOCK_THREAD_CPUTIME_ID));
    return 0;
}
```

- 세 번째 인자 "기준시각"은 셸에서 `date +%s.%N` 으로 넘긴다. 여러 개를 띄울 때 같은 기준으로 시각을 비교하려는 것이다
- `CLOCK_THREAD_CPUTIME_ID` 는 이 스레드가 실제로 CPU 위에서 보낸 시간이다

둘째는 1ms 마다 깨어나면서 **얼마나 늦게 깼는지**를 재는 `lat` 이다. 우선순위를 주면 스스로 실시간으로 바꾼다(6장에서 다시 본다). `/root/lat.c` 로 저장한다.

```c
// lat.c: 1ms 마다 깨어나기를 n 번 하고, 늦게 깬 정도(µs)의 평균 · 최대를 찍는다
// 사용법: ./lat 우선순위 횟수   (0 = 보통 스케줄러, 1~99 = SCHED_FIFO)
#define _GNU_SOURCE
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>
#include <sys/syscall.h>
#include <linux/sched.h>          /* SCHED_FIFO */
#include <linux/sched/types.h>    /* struct sched_attr */

int main(int argc, char **argv) {
    int prio = atoi(argv[1]), n = atoi(argv[2]);
    if (prio > 0) {
        struct sched_attr a;
        memset(&a, 0, sizeof a);
        a.size = sizeof a;
        a.sched_policy = SCHED_FIFO;
        a.sched_priority = prio;
        /* 첫 인자 0 = 이 함수를 부른 스레드 자신 */
        if (syscall(SYS_sched_setattr, 0, &a, 0) != 0) {
            perror("sched_setattr");
            return 1;
        }
    }
    struct timespec next, now;
    long sum = 0, max = 0;
    clock_gettime(CLOCK_MONOTONIC, &next);
    for (int i = 0; i < n; i++) {
        next.tv_nsec += 1000000;                       /* 1ms 뒤 */
        if (next.tv_nsec >= 1000000000) { next.tv_sec++; next.tv_nsec -= 1000000000; }
        clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next, NULL);
        clock_gettime(CLOCK_MONOTONIC, &now);
        long late = (now.tv_sec - next.tv_sec) * 1000000 + (now.tv_nsec - next.tv_nsec) / 1000;
        sum += late;
        if (late > max) max = late;
    }
    printf("우선순위 %d: 평균 %ld us, 최대 %ld us\n", prio, sum / n, max);
    return 0;
}
```

컴파일한다(1편에서 `gcc` 를 깔아 두었다).

```bash
cd /root
gcc -O2 -o spin spin.c
gcc -O2 -o lat lat.c
ls spin lat
```

```text
lat
spin
```

## 1. 정책과 우선순위

리눅스 스레드에는 **스케줄링 정책**이 하나씩 붙는다.

| 정책 | 우선순위 | 나누는 방식 |
|---|---|---|
| `SCHED_OTHER` (보통) | 0 (대신 nice) | 가중치 비율(3편) |
| `SCHED_BATCH` · `SCHED_IDLE` | 0 | 보통의 변형. 덜 급한 일 |
| `SCHED_FIFO` | **1 ~ 99** | 높은 것부터. 같으면 먼저 온 순서, 스스로 쉴 때까지 |
| `SCHED_RR` | **1 ~ 99** | FIFO 와 같되, 같은 우선순위끼리는 시간 조각씩 번갈아 |
| `SCHED_DEADLINE` | (없음) | "주기마다 얼마를 언제까지" 로 예약 |

실시간 정책(FIFO · RR)의 작업은 **우선순위 1 이라도 모든 보통 작업보다 앞선다.** 숫자가 클수록 먼저다. `chrt` 로 범위와 지금 셸의 정책을 본다.

```bash
chrt -m
chrt -p $$
```

```text
SCHED_OTHER min/max priority	: 0/0
SCHED_FIFO min/max priority	: 1/99
SCHED_RR min/max priority	: 1/99
SCHED_BATCH min/max priority	: 0/0
SCHED_IDLE min/max priority	: 0/0
SCHED_DEADLINE min/max priority	: 0/0
pid 3735's current scheduling policy: SCHED_OTHER
pid 3735's current scheduling priority: 0
```

`chrt` 쓰는 법은 셋이면 된다.

| 하는 일 | 명령 |
|---|---|
| 명령을 FIFO 우선순위 2 로 띄우기 | `chrt -f 2 명령` |
| 돌고 있는 것 바꾸기 | `chrt -f -p 2 PID` |
| 보기 | `chrt -p PID`, 또는 `ps -o pid,cls,rtprio,comm` |

`ps` 의 `CLS` 칸은 정책(`TS` = 보통, `FF` = FIFO, `RR` = RR), `RTPRIO` 는 실시간 우선순위다. `top` 의 `PR` 칸에서는 실시간 작업이 음수(FIFO 1 = -2, …)나 `rt`(99)로 보인다.

## 2. 실시간 작업은 보통 작업을 밀어낸다

같은 코어에 보통 작업(`stress-ng`)을 하나 돌려 놓고, 1초 뒤 FIFO 우선순위 2 로 `spin` 을 3초 돌린다.

```bash
taskset -c $C stress-ng --cpu 1 --timeout 6s --quiet &
sleep 1
T0=$(date +%s.%N); chrt -f 2 taskset -c $C ./spin 3 A $T0
wait
```

```text
A 시작  0.00s (CPU 4)
A 끝    3.00s (실제로 돈 시간 2.85s)
```

3편이었다면 둘이 반씩 나눴을 것이다. 여기서는 `A` 가 3초 중 **2.85초**를 썼다. 보통 작업은 나머지 0.15초, 1초에 50ms 꼴로만 돌았다.

이 5% 는 실시간 작업이 폭주해도 코어가 완전히 먹통이 되지 않게 커널이 남겨 두는 몫이다. 리눅스 6.12 부터는 **fair server** 라는 장치가 "보통 작업 몫으로 1초에 50ms" 를 챙긴다. 커널 디버그 파일에서 값이 보인다(컨테이너 안에서 디버그 파일 시스템을 붙여 읽기만 한다).

```bash
mount -t debugfs debugfs /sys/kernel/debug
cat /sys/kernel/debug/sched/fair_server/cpu$C/runtime /sys/kernel/debug/sched/fair_server/cpu$C/period
umount /sys/kernel/debug
```

```text
50000000
1000000000
```

1,000,000,000ns(1초)마다 50,000,000ns(50ms)다. 보통 작업이 **기다리고 있을 때만** 쓰이는 몫이라, 같은 코어에 보통 작업이 없으면 실시간 작업이 100% 를 쓴다.

```bash
T0=$(date +%s.%N); chrt -f 2 taskset -c $C ./spin 3 A $T0
```

```text
A 시작  0.00s (CPU 4)
A 끝    3.00s (실제로 돈 시간 3.00s)
```

> 오래된 설정 `/proc/sys/kernel/sched_rt_runtime_us`(기본 950000, 1초 중 0.95초)도 같은 취지의 안전장치다. 이 값을 `-1` 로 바꿔 안전장치를 끄는 이야기는 6편에서 한다.
{: .prompt-info }

## 3. 깨어나는 속도

실시간이 필요한 진짜 이유는 "많이 돈다"가 아니라 **"깨어나야 할 때 바로 돈다"** 다. 같은 코어에 보통 작업 둘을 돌려 놓고, `lat` 을 보통 스케줄러(0)와 FIFO 3 으로 각각 3000번(3초) 돌린다.

```bash
taskset -c $C stress-ng --cpu 2 --timeout 10s --quiet &
sleep 1
taskset -c $C ./lat 0 3000
taskset -c $C ./lat 3 3000
wait
```

```text
우선순위 0: 평균 55 us, 최대 4649 us
우선순위 3: 평균 0 us, 최대 2 us
```

- **보통 스케줄러**: 깨어날 시각이 되어도 앞 작업의 시간 조각이 끝날 때까지 기다릴 수 있다. 그래서 최대 4ms 넘게 늦었다. 실습 기계의 보통 작업 기본 시간 조각은 2.8ms 였다(2장처럼 디버그 파일 시스템을 붙이고 `/sys/kernel/debug/sched/base_slice_ns` 를 읽으면 나온다)
- **FIFO 3**: 깨는 즉시 보통 작업을 밀어내고 돈다. 최대 2µs

보통 스케줄러 쪽 평균 55µs 중 50µs 가량은 **타이머 여유**(timer slack) 때문이다. 커널은 보통 작업의 잠 깨우기를 최대 50µs 늦춰 다른 타이머와 몰아서 처리한다(전기를 아끼려는 것이다). 실시간 작업에는 이 여유를 두지 않는다.

```bash
cat /proc/self/timerslack_ns
```

```text
50000
```

## 4. 같은 우선순위: FIFO 는 먼저 온 순서, RR 은 번갈아

같은 FIFO 우선순위 2 로 `A` 를 먼저, 0.1초 뒤 `B` 를 같은 코어에 띄운다. 각각 2초짜리다.

```bash
T0=$(date +%s.%N)
chrt -f 2 taskset -c $C ./spin 2 A $T0 &
sleep 0.1
chrt -f 2 taskset -c $C ./spin 2 B $T0 &
wait
```

```text
A 시작  0.00s (CPU 4)
A 끝    2.00s (실제로 돈 시간 2.00s)
B 시작  2.00s (CPU 4)
B 끝    4.00s (실제로 돈 시간 2.00s)
```

`B` 는 0.1초에 왔지만 **`A` 가 끝난 2.00초에야 처음 돌았다.** FIFO 는 같은 우선순위면 줄을 선 순서대로이고, 앞 작업이 스스로 비키기 전에는(잠들거나 끝나거나 `sched_yield()`) 끼어들 수 없다.

- 이 "스스로 비킬 때까지"가 실시간 프로그램을 짤 때 가장 위험한 성질이다. `A` 가 **바쁘게 기다리는**(busy-wait) 코드를 갖고 있고, 기다리는 대상이 같은 코어의 같은 우선순위 `B` 라면 `B` 는 영영 못 돌아서 둘 다 멈춘다. 6편에서 이런 일이 커널 스레드와 겹치면 어떻게 되는지 본다
- 깨어난 작업은 같은 우선순위 줄의 **맨 뒤**에 선다. 여러 주기 작업을 같은 우선순위에 두면 "먼저 깬 놈이 끝날 때까지" 나머지가 늦는다. 그래서 주기 작업이 여럿이면 **주기가 짧은 작업에 더 높은 우선순위**를 주는 것이 기본이다(rate-monotonic 규칙)

정책만 `SCHED_RR`(`chrt -r`)로 바꿔 본다.

```bash
T0=$(date +%s.%N)
chrt -r 2 taskset -c $C ./spin 2 A $T0 &
sleep 0.1
chrt -r 2 taskset -c $C ./spin 2 B $T0 &
wait
cat /proc/sys/kernel/sched_rr_timeslice_ms
```

```text
A 시작  0.00s (CPU 4)
B 시작  0.20s (CPU 4)
A 끝    2.00s (실제로 돈 시간 1.10s)
B 끝    2.20s (실제로 돈 시간 1.10s)
100
```

RR 은 같은 우선순위끼리 **100ms**(`sched_rr_timeslice_ms`)씩 번갈아 돈다. 둘 다 실제로는 1.1초씩만 돌았다. `spin` 은 "시작 후 2초가 지나면 끝"이라 반씩 나눠 쓰고 끝났다.

## 5. 높은 우선순위는 바로 끼어든다

`A`(FIFO 2, 3초)가 도는 중에, 1초 뒤 `C`(FIFO **3**, 1초)를 같은 코어에 띄운다.

```bash
T0=$(date +%s.%N)
chrt -f 2 taskset -c $C ./spin 3 A $T0 &
sleep 1
chrt -f 3 taskset -c $C ./spin 1 C $T0 &
wait
```

```text
A 시작  0.00s (CPU 4)
C 시작  1.00s (CPU 4)
C 끝    2.00s (실제로 돈 시간 1.00s)
A 끝    3.00s (실제로 돈 시간 2.00s)
```

`C` 는 오자마자(1.00초) 돌았다. `A` 는 그동안 밀려나 있다가 `C` 가 끝나자 이어서 돌았고, 실제로 돈 시간은 2초다. 이것이 **선점**(preemption)이다. 4장과 달리 높은 우선순위는 줄을 서지 않는다.

## 6. 우선순위는 스레드마다 따로다

3편의 nice 처럼 실시간 정책 · 우선순위도 **스레드마다** 붙는다. 스레드 셋인 파이썬 프로그램에 `chrt -p` 를 해 본다.

```bash
python3 -c '
import threading, time
for _ in range(2):
    threading.Thread(target=time.sleep, args=(20,)).start()
time.sleep(20)' &
P=$!
sleep 1
chrt -f -p 3 $P
ps -L -o pid,tid,cls,rtprio,comm -p $P
```

```text
    PID     TID CLS RTPRIO COMMAND
   3787    3787  FF      3 python3
   3787    3789  TS      - python3
   3787    3790  TS      - python3
```

`chrt -p PID` 도 `renice` 처럼 **메인 스레드 하나만** 바꿨다. 실제 제어 루프가 다른 스레드에 있으면 그 스레드는 여전히 보통(`TS`)이다. 모든 스레드를 바꾸려면 `-a` 를 붙인다.

```bash
chrt -a -f -p 3 $P
ps -L -o pid,tid,cls,rtprio,comm -p $P
kill $P
```

```text
    PID     TID CLS RTPRIO COMMAND
   3787    3787  FF      3 python3
   3787    3789  FF      3 python3
   3787    3790  FF      3 python3
```

프로그램 안에서 정할 때는 0장의 `lat.c` 처럼 `sched_setattr()` 를 쓴다.

- 첫 인자 `0` 은 **부른 스레드 자신**이다. 그래서 제어 루프 스레드 안에서 부르면 그 스레드만 실시간이 되고, 로그 · 통신 스레드는 보통으로 남는다. 보통 이렇게 나누는 것이 맞다
- 같은 일을 하는 POSIX 함수 `pthread_setschedparam()` 도 있다. `sched_setattr()` 는 리눅스 전용이지만 `SCHED_DEADLINE` 까지 다룬다
- 새로 만든 스레드는 기본으로 만든 스레드의 정책을 물려받는다. 실시간 스레드가 만든 로그 스레드도 실시간이 되므로, 필요하면 로그 스레드에서 다시 보통으로 내린다

## 7. 권한, 그리고 cpu.max 가 못 막는 것

실시간 우선순위는 아무나 못 준다. root(정확히는 `CAP_SYS_NICE`)가 아니면 `RLIMIT_RTPRIO`(`ulimit -r`) 만큼만 줄 수 있고, 기본은 0 이다. 아무 권한 없는 사용자(nobody)로 해 본다.

```bash
ulimit -r
setpriv --reuid=65534 --regid=65534 --clear-groups chrt -f 1 true; echo "끝난 코드 $?"
```

```text
0
chrt: failed to set pid 0's policy: Operation not permitted
끝난 코드 1
```

- 사용자에게 열어 주려면 `/etc/security/limits.conf` 에 `rtprio` 를 적거나, 프로그램 파일에 `setcap cap_sys_nice+ep` 를 준다
- 컨테이너 안에서 실시간 우선순위를 쓰려면 그 컨테이너에 `CAP_SYS_NICE` 가 있어야 한다. 쿠버네티스에서는 `securityContext.capabilities.add: ["SYS_NICE"]` 다

권한보다 더 조심할 것이 있다. **cgroup v2 의 `cpu.max` 는 실시간 작업을 막지 못한다.** `lab/a` 에 코어 0.2개 상한을 걸고, 같은 `spin` 을 보통으로 한 번, FIFO 로 한 번 돌린다.

```bash
cd /sys/fs/cgroup
echo "20000 100000" > lab/a/cpu.max
T0=$(date +%s.%N); incg lab/a taskset -c $C /root/spin 2 보통 $T0
T0=$(date +%s.%N); incg lab/a chrt -f 2 taskset -c $C /root/spin 2 FIFO $T0
echo max > lab/a/cpu.max
```

```text
보통 시작  0.01s (CPU 4)
보통 끝    2.08s (실제로 돈 시간 0.42s)
FIFO 시작  0.02s (CPU 4)
FIFO 끝    2.02s (실제로 돈 시간 2.00s)
```

보통 작업은 상한대로 20%(0.42초)만 돌았는데, FIFO 는 상한을 무시하고 **100%** 를 썼다. `cpu.max` · `cpu.weight` 는 보통 스케줄러의 몫을 나누는 장치이고, 실시간 작업을 그룹별로 묶는 기능(`CONFIG_RT_GROUP_SCHED`)은 대부분의 배포판 커널에서 꺼져 있다. 쿠버네티스의 CPU `limits` 도 같다. `SYS_NICE` 를 준 파드 안의 실시간 스레드가 폭주하면 limits 로는 못 막고, 막는 것은 2장의 5% 안전장치뿐이다.

## 8. 치우기

```bash
cd /sys/fs/cgroup
cat lab/a/cpu.max
```

```text
max 100000
```

상한이 `max` 로 풀려 있으면 된다. `/root` 의 `spin` · `lat` 은 다음 편에서도 쓰니 남겨 둔다.

## 9. 정리

| 질문 | 답 |
|---|---|
| 실시간 정책 | `SCHED_FIFO` · `SCHED_RR`, 우선순위 1 ~ 99(클수록 먼저). 1 이라도 모든 보통 작업보다 앞 |
| 보통 작업에 남는 몫 | 보통 작업이 기다릴 때 1초에 50ms(fair server). 아무도 안 기다리면 실시간이 100% |
| 왜 쓰나 | 깨어날 때 바로 돈다. 보통은 최대 수 ms, FIFO 는 µs 단위 |
| 같은 우선순위 FIFO | 먼저 온 순서. 앞 작업이 스스로 비킬 때까지 못 돈다 |
| 같은 우선순위 RR | 100ms(`sched_rr_timeslice_ms`)씩 번갈아 |
| 높은 우선순위 | 오는 즉시 끼어든다(선점) |
| 스레드 | 우선순위는 스레드마다. `chrt -p` 는 메인 스레드만, `-a` 로 전부. 코드에서는 `sched_setattr(0, …)` = 부른 스레드 |
| 권한 | `CAP_SYS_NICE` 또는 `ulimit -r`. 쿠버네티스는 `SYS_NICE` capability |
| cgroup 상한 | `cpu.max`(= CPU limits)는 실시간 작업을 못 막는다 |

실시간 작업이 늦지 않으려면 "높은 우선순위" 만으로는 부족하다. 같은 코어에서 커널 일이나 다른 프로그램이 끼어들 수 있기 때문이다. [다음 편]({% post_url 2026-12-28-linux-res-cpu-isolation %})에서는 **코어 자체를 떼어 주는 방법**(`isolcpus` · `nohz_full` · `taskset` 과 affinity mask)을 본다.

{% include series.html %}
