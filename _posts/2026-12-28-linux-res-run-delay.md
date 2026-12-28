---
title: "리눅스 자원 · 스케줄링 7 — 줄 선 시간 재기: run_delay(schedstat) 와 PSI, 스레드 증거와 그룹 증거"
date: 2026-12-28 14:00:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, schedstat, run-delay, psi, cgroup, scheduler, observability]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 7
image:
  path: /assets/img/posts/linux-res-run-delay.svg
  alt: 같은 상황을 세 눈금으로 본 그림. 코어 4 에 스레드 둘, 코어 5 에 하나가 바쁘게 돈다. 스레드 눈금 run_delay 는 코어 4 의 두 스레드가 각각 50% 기다렸다고 말하고, 코어 눈금 /proc/schedstat 는 코어 4 에서 기다림 합이 100% 라고 말하고, 그룹 눈금 PSI 는 그룹 전체가 놓친 몫이 50% 라고 말한다
---

"이 프로그램이 CPU 를 못 받아서 느린가?"를 숫자로 답하는 방법은 크게 둘이다.

- **스레드 하나**가 CPU 를 기다린 시간: `/proc/<pid>/task/<tid>/schedstat` 의 **run_delay**(흔히 run queue 대기, rq wait 라고도 부른다)
- **그룹 하나**가 기다림 때문에 놓친 몫: [1편]({% post_url 2026-12-28-linux-res-psi %})의 **PSI**(`cpu.pressure`)

둘 다 "기다린 시간"인데 같은 상황에서 다른 숫자가 나온다. 이번 편에서는 같은 상황을 두 눈금(그리고 코어 단위 눈금 하나 더)으로 재서, 각각 무엇의 증거인지 정리한다.

> 1 ~ 5편의 실습 컨테이너 `oslab` 을 그대로 쓴다(6편의 VM 말고). 아래 출력은 같은 환경(코어 4개, 리눅스 7.0)에서 실제로 친 결과다.
{: .prompt-info }

![같은 상황을 세 눈금으로 보기](/assets/img/posts/linux-res-run-delay.svg){: w="960" h="520" }
_스레드 눈금은 "누가", 코어 눈금은 "어디서", 그룹 눈금은 "그룹이 얼마나 손해 봤나"를 말한다_

## 0. 준비

스레드 수와 앉을 코어를 마음대로 정할 수 있는 작은 프로그램을 만든다. 인자로 준 코어마다 바쁜 스레드를 하나씩 만들어 그 코어에 묶는다. 스레드 이름은 `work-core<번호>` 로 붙여서 `/proc` 에서 알아보기 쉽게 했다. `/root/thr.c` 로 저장한다.

```c
// thr.c: 인자로 준 코어마다 바쁜 스레드를 하나씩 만들어 그 코어에 묶는다. 초 동안 돌고 끝난다
// 사용법: ./thr 초 코어 [코어...]    예) ./thr 20 4 4 5  → 코어 4 에 둘, 코어 5 에 하나
#define _GNU_SOURCE
#include <pthread.h>
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <unistd.h>
#include <sys/prctl.h>

static double sec;

static void *work(void *arg) {
    long core = (long)arg;
    char name[16];
    snprintf(name, sizeof name, "work-core%ld", core);
    prctl(PR_SET_NAME, name);                      /* ps · /proc 에 보일 스레드 이름 */
    cpu_set_t set;
    CPU_ZERO(&set);
    CPU_SET(core, &set);
    pthread_setaffinity_np(pthread_self(), sizeof set, &set);
    time_t end = time(NULL) + (time_t)sec;
    while (time(NULL) < end)
        ;                                          /* 바쁘게 돈다 */
    return NULL;
}

int main(int argc, char **argv) {
    sec = atof(argv[1]);
    int n = argc - 2;
    pthread_t t[64];
    for (int i = 0; i < n; i++)
        pthread_create(&t[i], NULL, work, (void *)atol(argv[i + 2]));
    for (int i = 0; i < n; i++)
        pthread_join(t[i], NULL);
    return 0;
}
```

```bash
cd /root
gcc -O2 -o thr thr.c -lpthread
ls thr
```

```text
thr
```

> 코어 번호 4 · 5 는 내 컨테이너(`--cpuset-cpus 4-7`) 기준이다. 0-3 으로 띄웠다면 아래 명령의 4 · 5 를 0 · 1 로 바꾼다.
{: .prompt-tip }

## 1. schedstat 의 세 숫자

```bash
cat /proc/$$/schedstat
```

```text
3585367 0 14
```

[커널 문서](https://docs.kernel.org/scheduler/sched-stats.html)에 따르면 세 숫자는 이렇다.

| 순서 | 뜻 | 단위 |
|---|---|---|
| 1 | CPU 위에서 **돈** 시간 누계 | ns |
| 2 | 돌 준비가 됐는데 **줄 서서 기다린** 시간 누계 = **run_delay** | ns |
| 3 | CPU 를 받은 횟수 | 번 |

- **잠든 시간은 안 들어간다.** 입출력이나 `sleep` 으로 쉬는 동안은 "기다림"이 아니다. CPU 를 원했는데 못 받은 시간만 센다
- 이 파일은 **스레드마다** 있다. `/proc/<pid>/task/<tid>/schedstat` 이다. `/proc/<pid>/schedstat` 는 그중 **메인 스레드 하나**의 값이다(2장에서 함정으로 본다)

두 번 읽은 차이를 흐른 시간으로 나누면 "그동안 몇 % 를 돌았고 몇 % 를 기다렸나"가 된다. 프로세스의 스레드마다 이것을 찍는 도우미 `rdelay` 를 만든다.

```bash
cat > /usr/local/bin/rdelay <<'EOF'
#!/bin/bash
# 사용법: rdelay PID [초]
# 그 프로세스의 스레드마다, 초 동안 CPU 위에서 돈 비율과 CPU 를 기다린 비율(run_delay)을 찍는다
p=$1; s=${2:-5}
snap() { for t in /proc/$p/task/*; do echo "${t##*/} $(cat $t/comm) $(cat $t/schedstat)"; done | sort; }
a=$(snap); sleep $s; b=$(snap)
join <(echo "$a") <(echo "$b") | awk -v s=$s '{printf "%7s %-14s 돈 %5.1f%%  기다림 %5.1f%%\n", $1, $2, ($7-$3)/s/1e7, ($8-$4)/s/1e7}'
EOF
chmod +x /usr/local/bin/rdelay
```

그룹 쪽은 1편 4장처럼 `cpu.pressure` 의 `total` 을 두 번 읽어 같은 구간의 `some` · `full` 을 찍는 `psid` 를 만든다.

```bash
cat > /usr/local/bin/psid <<'EOF'
#!/bin/bash
# 사용법: psid 그룹 [초]
# 그 그룹의 cpu.pressure total 을 두 번 읽어 초 동안의 some · full 비율을 찍는다
f=/sys/fs/cgroup/$1/cpu.pressure; s=${2:-5}
t() { awk -v k=$1 '$1==k{sub("total=","",$5); print $5}' $f; }
s1=$(t some); f1=$(t full); sleep $s; s2=$(t some); f2=$(t full)
echo "$1 some $(( (s2-s1)/s/10000 ))%  full $(( (f2-f1)/s/10000 ))%"
EOF
chmod +x /usr/local/bin/psid
```

## 2. 같은 상황, 두 눈금

`lab/a` 에서 `thr` 를 돌린다. 스레드 셋 중 **둘은 코어 4 에**, 하나는 코어 5 에 묶는다. 코어 4 에서는 둘이 다투고, 코어 5 의 스레드는 혼자다. 2초 뒤부터 5초 동안 두 눈금을 **동시에** 잰다.

```bash
cd /sys/fs/cgroup
incg lab/a /root/thr 12 4 4 5 &
P=$!; sleep 2
rdelay $P 5 > /tmp/rd.txt & psid lab/a 5; wait $!; cat /tmp/rd.txt
cat /proc/$P/schedstat
wait
```

```text
lab/a some 50%  full 0%
   4164 thr            돈   0.0%  기다림   0.0%
   4166 work-core4     돈  50.0%  기다림  50.0%
   4167 work-core4     돈  50.0%  기다림  50.0%
   4168 work-core5     돈 100.1%  기다림   0.0%
722894 3144 3
```

**스레드 눈금(run_delay)** 은 정확히 짚는다.

- 코어 4 의 두 스레드가 **각각** 절반을 기다렸다. 혼자인 코어 5 스레드는 0 이다
- 메인 스레드(`thr`, 4164)는 `pthread_join` 에서 잠들어 있으니 둘 다 0 이다
- 마지막 줄: `/proc/<pid>/schedstat` 는 이 메인 스레드 값이다. 스레드가 여럿인 프로그램을 이것만 보면 "하나도 안 기다린다"로 잘못 읽는다. **스레드 증거는 `task/` 아래에서** 본다

**그룹 눈금(PSI)** 은 `some 50%` 다. "코어 4 에서는 늘 누군가 기다렸으니 100% 아닌가?" 싶지만 PSI 는 그렇게 세지 않는다. 커널 소스(`kernel/sched/psi.c`)의 설명은 이렇다.

- PSI 가 재는 것은 "누군가 기다린 시간"이 아니라 **기다림 때문에 놓친 실행 능력의 몫**이다
- 그래서 코어마다 따로 센 뒤, 그 그룹이 **일하던 코어들의 평균**을 낸다. 코어 4 는 100%(늘 하나가 기다림), 코어 5 는 0% → 평균 50%
- 소스의 예: 코어 256개에 작업 257개면 "누군가는 늘 기다리지만" 놓친 몫은 256개 중 1개, `some` 0.4% 다

`full` 은 0% 다. 어느 순간에도 이 그룹의 스레드 중 누군가는 돌고 있었기 때문이다.

## 3. 코어 눈금: /proc/schedstat

"어느 코어에서 줄이 섰나"는 `/proc/schedstat` 의 코어별 줄로 본다. `cpu<N>` 줄의 아홉 번째 칸(awk 로는 `$9`)이 그 코어에서 기다린 시간의 **모든 작업 합**(ns)이다.

```bash
incg lab/a /root/thr 8 4 4 5 &
sleep 2
a=$(awk '/^cpu[45] /{print $1, $9}' /proc/schedstat); sleep 5; b=$(awk '/^cpu[45] /{print $1, $9}' /proc/schedstat)
join <(echo "$a") <(echo "$b") | awk '{printf "%s 기다림 합 %.0f%%\n", $1, ($3-$2)/5/1e7}'
wait
```

```text
cpu4 기다림 합 100%
cpu5 기다림 합 0%
```

- 코어 4 에서 두 스레드가 50% 씩 기다렸으니 합이 100% 다. 합이라서 100% 를 넘을 수도 있다(셋이 다투면 200%)
- 이 파일은 **기계 전체** 것이다. 그 코어의 기다림이 누구 때문인지(우리 그룹인지 남인지)는 가르지 않는다. 컨테이너 안에서도 기계 전체가 보인다

## 4. 상한에 막힌 것도 기다림이다

이번엔 `lab/a` 에 코어 **1개** 상한(`cpu.max`)을 걸고, 스레드 둘을 코어 4 · 5 에 하나씩 둔다. 코어끼리는 다툼이 없지만 그룹 상한에 막힌다.

```bash
echo "100000 100000" > lab/a/cpu.max
incg lab/a /root/thr 12 4 5 &
P=$!; sleep 2
rdelay $P 5 > /tmp/rd.txt & psid lab/a 5; wait $!; cat /tmp/rd.txt
wait
echo max > lab/a/cpu.max
grep -E "nr_throttled|throttled_usec" lab/a/cpu.stat
```

```text
lab/a some 50%  full 50%
   4217 thr            돈   0.0%  기다림   0.0%
   4219 work-core4     돈  49.9%  기다림  50.1%
   4220 work-core5     돈  50.1%  기다림  49.9%
nr_throttled 281
throttled_usec 27144256
```

- **run_delay 도 상한에 막힌 시간을 기다림으로 센다.** 두 스레드가 각각 절반을 기다렸다. 2장과 숫자만 보면 구별이 안 된다
- PSI 는 이번엔 `some` 과 `full` 이 **같다**(1편 5장과 같은 모양). 막힐 때는 그룹 전체가 함께 막히기 때문이다. 2장의 "some 50 / full 0"(다툼)과 여기의 "some 50 / full 50"(상한)으로 원인이 갈린다
- 확실히 하려면 [2편 5장]({% post_url 2026-12-28-linux-res-cgroup %}#5-쓴-양-읽기-cpustat)의 `nr_throttled` 를 같이 본다. 늘고 있으면 상한 탓이다

## 5. 무엇을 언제 쓰나

| 눈금 | 어디서 | 답하는 질문 | 주의 |
|---|---|---|---|
| run_delay | `/proc/<pid>/task/<tid>/schedstat` | **어느 스레드가** 얼마나 기다렸나 | 메인 스레드 하나만 보지 말 것. 다툼인지 상한인지는 안 가른다 |
| 코어별 run_delay 합 | `/proc/schedstat` | **어느 코어에서** 줄이 섰나 | 기계 전체, 주인 안 가림. 합이라 100% 를 넘을 수 있다 |
| PSI | `<cgroup>/cpu.pressure` · `/proc/pressure/cpu` | 이 **그룹이** 기다림 때문에 놓친 몫 | 코어 평균이라 "한 코어만 꽉 막힘"이 작게 보인다. 대신 싸고, trigger(1편 6장)로 알림을 받을 수 있다 |

실제로 쓸 때의 순서는 보통 이렇다.

1. **PSI 로 알아챈다.** 파드 · 서비스 단위로 늘 켜 두기 좋다. 쿠버네티스에서는 컨테이너별 `container_pressure_cpu_waiting_seconds_total` 같은 지표로 나온다(1편 7장)
2. `full` 이 `some` 과 비슷하면 **상한**(`nr_throttled` 확인), `full` 이 작으면 **다툼**
3. 다툼이면 **run_delay 로 누가 기다리는지** 짚는다. 지연에 민감한 스레드 하나만 기다리고 있다면, 그 스레드에 우선순위(4편)를 주거나 다른 코어로 옮기는(5편) 식으로 정확히 고칠 수 있다
4. 순간순간의 분포(최대 대기 등)가 필요하면 `perf sched latency` 나 BPF 도구 `runqlat` 처럼 스케줄러 이벤트를 따라가는 도구를 쓴다. 위 숫자들은 모두 **누계의 차이**라 평균만 나온다

## 6. 치우기

```bash
cd /sys/fs/cgroup
cat lab/a/cpu.max
rm -f /tmp/rd.txt
```

```text
max 100000
```

`thr` 와 도우미 `rdelay` · `psid` 는 남겨 둬도 된다.

## 7. 정리

| 질문 | 답 |
|---|---|
| run_delay | 돌 준비가 됐는데 CPU 를 못 받아 기다린 시간(ns). 잠든 시간은 안 셈 |
| 어디서 | 스레드마다 `/proc/<pid>/task/<tid>/schedstat` 의 둘째 칸. `/proc/<pid>/schedstat` 는 메인 스레드뿐 |
| PSI 와 다른 점 | PSI 는 그룹이 놓친 몫(코어 평균). 한 코어에서 둘이 다투고 다른 코어는 한가하면 `some` 50% |
| 상한 | run_delay 도 막힌 시간을 센다. PSI 는 `some` = `full` 로 보이고, `cpu.stat` 의 `nr_throttled` 가 는다 |
| 코어 단위 | `/proc/schedstat` 의 `cpu<N>` 줄 9번째 칸 = 그 코어의 기다림 합 |
| 쓰는 순서 | PSI 로 알아채고 → some · full 로 원인 가르고 → run_delay 로 누가인지 짚기 |

[마지막 편]({% post_url 2026-12-28-linux-res-proc-cheap %})은 이런 `/proc` 숫자들을 **자주, 싸게** 읽는 법이다. 감시 프로그램이 1초마다 `/proc` 을 읽다가 그 자체가 부담이 되는 일을 피하는 이야기다.

{% include series.html %}
