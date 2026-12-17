---
title: "엣지 컴퓨팅 기초 6 — 엣지와 실시간: 지연 예산 · 결정성 · 실시간 스케줄링"
date: 2026-12-17 14:50:00 +0900
categories: [엣지 컴퓨팅, 개념]
tags: [edge-computing, realtime, latency, jitter, sched-fifo, rate-monotonic, preempt-rt, linux]
toc: true
series: 엣지 컴퓨팅 기초
series_order: 6
image:
  path: /assets/img/posts/edge-basics-real-time.svg
  alt: 한 코어에서 10ms 주기 작업 A 와 40ms 주기 작업 B 를 돌린 시간표. 주기가 짧은 A 를 높이면 마감을 모두 지키고, B 를 높이면 A 가 절반을 놓친다
---

[1편]({% post_url 2026-12-03-edge-basics-what-is-edge %})에서 로봇이 1초에 20번 판단하면 한 번에 쓸 시간이 50 ms 라고 했다. 엣지로 계산을 내려서 왕복 시간은 줄였다. 그럼 이제 **50 ms 안에 항상 끝날까?**
그렇지 않다. 장비 안에서도 시간은 흔들린다. 시리즈 마지막 편은 그 흔들림을 다룬다. 프로그램 두 개로 흔들림을 직접 재고, 우선순위 하나로 마감을 **다 지키거나 절반을 놓치는** 것을 본다.

![한 코어에서 두 주기 작업을 돌린 시간표. A 를 높이면 모두 지키고, B 를 높이면 A 가 절반을 놓친다](/assets/img/posts/edge-basics-real-time.svg){: w="960" h="540" }
_CPU 사용률은 둘 다 80% 로 같다. 다른 것은 순서뿐이다_

## 1. 실시간은 "빠르다"가 아니다

> **실시간 = 정해진 시간(마감, deadline) 안에 끝난다는 것을 믿을 수 있음.**

평균 5 ms 인데 가끔 200 ms 가 걸리는 시스템보다, 늘 20 ms 걸리는 시스템이 실시간에는 낫다. 이렇게 **예측할 수 있는 성질**을 결정성(determinism)이라고 한다.

마감을 놓쳤을 때 무슨 일이 생기느냐로 나눈다.

| 종류 | 놓치면 | 예 |
|---|---|---|
| 하드(hard) | 사고. 한 번도 안 된다 | 에어백, 모터 전류 제어 |
| 펌(firm) | 늦은 결과는 쓸모없다. 버린다 | 컨베이어 위 제품 검사(이미 지나갔다) |
| 소프트(soft) | 품질이 떨어진다 | 영상 통화, 화면 표시 |

[2편]({% post_url 2026-12-03-edge-basics-layers-devices %})의 층과도 맞물린다. 하드한 일은 맨 아래 **MCU** 에, 펌 · 소프트한 일은 그 위 **리눅스 장비**에 두는 게 보통이다.

## 2. 지연 예산: 마감을 나눠 준다

마감이 50 ms 라면 한 프로그램이 50 ms 를 다 쓸 수 있는 게 아니다. 보고 → 판단하고 → 움직이는 모든 단계가 나눠 쓴다. 이 배분표가 **지연 예산(latency budget)** 이다. 아래 숫자는 설명하려고 만든 예시다.

| 단계 | 평소 | 최악 |
|---|---|---|
| 카메라에서 한 장 받기 | 8 ms | 12 ms |
| 모델 추론 | 15 ms | 22 ms |
| 길 정하기 | 4 ms | 8 ms |
| 모터에 명령 보내기 | 1 ms | 3 ms |
| **합계** | **28 ms** | **45 ms** |
| 50 ms 까지 남은 여유 | 22 ms | **5 ms** |

규칙은 셋이다.

1. **최악 칸을 더한다.** 평소 칸만 보면 22 ms 나 남아 보이지만, 실제 여유는 5 ms 다
2. **여유를 남긴다.** 여유가 0 이면 단계 하나만 흔들려도 놓친다
3. **어디서 줄일지 표에서 정한다.** 추론이 절반이니 [5편]({% post_url 2026-12-17-edge-basics-edge-ai %})의 양자화부터 해 볼 만하다. 1 ms 짜리 단계를 다듬는 건 나중이다

왜 이렇게까지 하느냐면 늦음이 곧 거리이기 때문이다. 초속 1 m 로 가는 로봇은 **100 ms 늦을 때마다 10 cm** 를 더 간다.

> "최악"은 한두 번 재서 안 나온다. [AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})의 p99 는 100번 중 1번은 더 느리다는 뜻이다. 1초에 20번 도는 작업이면 **5초에 한 번꼴**로 p99 를 넘는다.
{: .prompt-tip }

## 3. 시간은 어디서 흔들리나

네트워크를 떼어 냈는데도 흔들리는 이유는 장비 안에 많다.

| 어디서 | 무슨 일 |
|---|---|
| 스케줄러 | 다른 프로그램이 CPU 를 쓰고 있어서 **차례를 기다린다** |
| 커널 | 인터럽트를 처리하는 동안 못 끼어든다 |
| CPU 상한 | 보통 프로그램이 컨테이너 limits 를 다 써서 남은 시간 동안 멈춘다([기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})의 스로틀링) |
| 메모리 | 처음 만지는 메모리, 밀려난 캐시 |
| 하드웨어 | 절전 상태에서 깨기, 뜨거워서 클럭 낮추기 |
| GPU · NPU | 다른 작업이 먼저 들어가 있다([GPU 기초 6편]({% post_url 2026-12-14-gpu-basics-scheduling %})) |

이 중 가장 크고, 가장 먼저 손댈 수 있는 것이 **스케줄러**다.

## 4. 직접 재 보기 1: 10 ms 마다 깨우면 정말 10 ms 마다 깨나

리눅스와 `gcc` 만 있으면 된다(`sudo apt install -y build-essential`). 실시간 우선순위를 쓰려면 `sudo` 가 필요하다.

```bash
mkdir -p ~/rt-lab && cd ~/rt-lab
```

`period.c` 로 저장한다. 10 ms 마다 깨워 달라고 하고, 약속한 시각보다 **얼마나 늦게 깼는지**를 잰다.

```c
// 10ms 마다 깨어나서, 약속한 시각보다 얼마나 늦게 깼는지 잰다
// 사용: ./period <0=보통 | 1~49=SCHED_FIFO 우선순위> <횟수>
#define _GNU_SOURCE
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define PERIOD_NS 10000000L
static int cmp(const void *a, const void *b) {
    double x = *(double *)a, y = *(double *)b;
    return (x > y) - (x < y);
}
int main(int argc, char **argv) {
    int prio = argc > 1 ? atoi(argv[1]) : 0;
    int n = argc > 2 ? atoi(argv[2]) : 2000;
    if (prio > 0) {
        struct sched_param p = {.sched_priority = prio};
        if (sched_setscheduler(0, SCHED_FIFO, &p)) { perror("sched_setscheduler"); return 1; }
    }
    double *late = malloc(sizeof(double) * n);
    struct timespec next, now;
    int over = 0;
    clock_gettime(CLOCK_MONOTONIC, &next);
    for (int i = 0; i < n; i++) {
        next.tv_nsec += PERIOD_NS;
        if (next.tv_nsec >= 1000000000L) { next.tv_nsec -= 1000000000L; next.tv_sec++; }
        clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &next, NULL);
        clock_gettime(CLOCK_MONOTONIC, &now);
        late[i] = (now.tv_sec - next.tv_sec) * 1e6 + (now.tv_nsec - next.tv_nsec) / 1e3;
        if (late[i] > 1000) over++;
    }
    qsort(late, n, sizeof(double), cmp);
    printf("%s  중앙값 %.0f us  p99 %.0f us  최대 %.0f us  1ms 넘게 늦음 %d/%d\n",
           prio ? "FIFO" : "보통", late[n / 2], late[n * 99 / 100], late[n - 1], over, n);
}
```

```bash
gcc -O2 -o period period.c
```

### 한가할 때와 바쁠 때

`taskset -c 1` 은 1번 코어에서만 돌리라는 뜻이다. 먼저 그냥 돌리고, 다음에는 같은 코어에 `yes` 네 개를 붙여 바쁘게 만든다. 한 번에 20초쯤 걸린다.

```bash
taskset -c 1 ./period 0 2000                       # 한가할 때

for i in 1 2 3 4; do taskset -c 1 yes > /dev/null & done
taskset -c 1 ./period 0 2000                       # 바쁠 때
sudo taskset -c 1 ./period 40 2000                 # 바쁘지만 실시간 우선순위로
kill $(jobs -p)                                    # yes 를 꼭 끈다
```

일반 우분투 커널(PREEMPT_RT 아님)인 서버에서 세 번씩 잰 결과다. 코어 하나에 묶은 컨테이너 안에서 돌렸고, 서버에는 다른 프로그램도 조금 돌고 있었다.

| 상황 | 중앙값 | p99 | 최대 | 1 ms 넘게 늦음(2,000번 중) |
|---|---|---|---|---|
| 한가할 때 | 59 ~ 60 µs | 759 ~ 1,652 µs | 2,228 ~ 3,758 µs | 3 ~ 96번 |
| `yes` 4개와 같이 | 51 µs | 2,492 ~ 2,901 µs | 3,697 ~ 5,902 µs | 56 ~ 473번 |
| `yes` 4개 + `SCHED_FIFO` 40 | **1 µs** | **2 µs** | 3 · **1,154** · 3 µs | 0 · 1 · 0번 |

세 가지를 읽는다.

- **중앙값은 거짓말을 한다.** 바쁠 때의 중앙값(51 µs)이 한가할 때보다 오히려 좋다. 문제는 p99 와 최대에만 나타난다
- **우선순위 하나로 p99 가 천 배 넘게 줄었다.** `SCHED_FIFO` 는 "깨어나면 보통 프로그램을 **바로 밀어내고** 돌려 달라"는 뜻이다
- **그래도 한 번은 1,154 µs 늦었다.** 6,000번 중 한 번이다. 이유는 이 측정만으로는 모른다. 일반 커널에서 `SCHED_FIFO` 는 "거의 항상"이지 **보장이 아니다**

마지막 줄이 소프트 실시간과 하드 실시간의 차이다. 커널 쪽까지 손보는 방법(PREEMPT_RT · Xenomai)은 [12.17 커널 동향]({% post_url trends/2026-12-17-trends-linux-kernel %})에서 다뤘다.

## 5. 우선순위는 어떻게 정하나: 주기가 짧을수록 높게

실시간 작업이 하나면 간단하다. 둘 이상이면 **누구를 높일지** 정해야 한다.
흔한 실수는 "중요한 일을 높게"다. 답은 **주기가 짧은 일을 높게**다. 이것을 **rate-monotonic(RM)** 이라고 한다.

이유는 기다려 줄 수 있는 시간이 다르기 때문이다. 40 ms 마다 하는 일은 3 ms 쯤 끼어들어도 괜찮지만, 10 ms 마다 하는 일은 20 ms 를 기다릴 수가 없다.

### 다 들어가는지 미리 계산하기

1973년 Liu 와 Layland 의 논문이 보인 조건이 있다. 주기 작업 n 개의 CPU 사용률 합이 아래 값 이하면, RM 으로 **모든 마감을 지킨다**(마감 = 다음 주기, 서로 기다리지 않는다는 조건에서).

```text
사용률 합 ≤ n × (2^(1/n) − 1)      n=2 → 약 82.8%,  n=3 → 약 78.0%,  n 이 아주 크면 → 약 69.3%
```

넘는다고 반드시 실패하는 건 아니다. 그때는 더 자세히 계산해 봐야 한다는 뜻이다.

| 작업 | 주기(= 마감) | 하는 일 | 사용률 |
|---|---|---|---|
| A | 10 ms | 3 ms | 30% |
| B | 40 ms | 20 ms | 50% |
| 합계 | | | **80%** ≤ 82.8% ✔ |

## 6. 직접 재 보기 2: 같은 일, 다른 순서

이 A 와 B 를 정말로 한 코어에서 돌린다. `rm.c` 로 저장한다.

```c
// 한 코어에서 주기 작업 둘을 돌리고 마감을 몇 번 놓치는지 센다
// A: 10ms 마다 3ms 일, B: 40ms 마다 20ms 일 (마감 = 다음 주기)
// 사용: ./rm <A 우선순위> <B 우선순위>
#define _GNU_SOURCE
#include <pthread.h>
#include <sched.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

struct task { const char *name; long period_ms, work_ms; int prio, n, miss; double worst; };
static struct timespec start;

static double ms(struct timespec t) { return t.tv_sec * 1e3 + t.tv_nsec / 1e6; }
static void work(long need) {              // CPU 를 실제로 need ms 쓸 때까지 돈다
    struct timespec a, b;
    clock_gettime(CLOCK_THREAD_CPUTIME_ID, &a);
    do clock_gettime(CLOCK_THREAD_CPUTIME_ID, &b); while (ms(b) - ms(a) < need);
}
static void *run(void *arg) {
    struct task *t = arg;
    struct sched_param p = {.sched_priority = t->prio};
    if (pthread_setschedparam(pthread_self(), SCHED_FIFO, &p)) { puts("권한 없음: sudo 로 실행"); exit(1); }
    for (int i = 0; i < t->n; i++) {
        struct timespec rel = start, end;
        long add = i * t->period_ms;
        rel.tv_sec += add / 1000; rel.tv_nsec += (add % 1000) * 1000000L;
        if (rel.tv_nsec >= 1000000000L) { rel.tv_nsec -= 1000000000L; rel.tv_sec++; }
        clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &rel, NULL);
        work(t->work_ms);
        clock_gettime(CLOCK_MONOTONIC, &end);
        double r = ms(end) - ms(rel);      // 깨어날 시각부터 끝날 때까지
        if (r > t->worst) t->worst = r;
        if (r > t->period_ms) t->miss++;
    }
    return NULL;
}
int main(int argc, char **argv) {
    if (argc < 3) { puts("사용: ./rm <A 우선순위> <B 우선순위>"); return 1; }
    struct task t[2] = { {"A", 10, 3, atoi(argv[1]), 1000}, {"B", 40, 20, atoi(argv[2]), 250}};
    pthread_t th[2];
    clock_gettime(CLOCK_MONOTONIC, &start);
    start.tv_sec++;                        // 1초 뒤 둘이 동시에 출발
    for (int i = 0; i < 2; i++) pthread_create(&th[i], NULL, run, &t[i]);
    for (int i = 0; i < 2; i++) pthread_join(th[i], NULL);
    for (int i = 0; i < 2; i++)
        printf("%s(우선순위 %d)  가장 오래 걸림 %.1f ms / 마감 %ld ms  놓침 %d/%d\n",
               t[i].name, t[i].prio, t[i].worst, t[i].period_ms, t[i].miss, t[i].n);
}
```

```bash
gcc -O2 -pthread -o rm rm.c
sudo taskset -c 1 ./rm 40 30      # 주기 짧은 A 를 높게 (RM)
sudo taskset -c 1 ./rm 30 40      # 거꾸로: B 를 높게
sudo taskset -c 1 ./rm 40 40      # 둘이 같게
```

하나에 11초쯤 걸린다. 결과다.

```text
A(우선순위 40)  가장 오래 걸림 3.2 ms / 마감 10 ms  놓침 0/1000
B(우선순위 30)  가장 오래 걸림 29.2 ms / 마감 40 ms  놓침 0/250

A(우선순위 30)  가장 오래 걸림 23.2 ms / 마감 10 ms  놓침 500/1000
B(우선순위 40)  가장 오래 걸림 20.2 ms / 마감 40 ms  놓침 0/250

A(우선순위 40)  가장 오래 걸림 23.2 ms / 마감 10 ms  놓침 499/1000
B(우선순위 40)  가장 오래 걸림 23.1 ms / 마감 40 ms  놓침 0/250
```

첫 줄 묶음은 `놓침 0` 이 둘, 나머지 둘은 A 가 절반 안팎을 놓치면 맞다.

- **RM**: B 는 20 ms 일하는 동안 A 에게 세 번(3 ms 씩) 밀린다. 20 + 9 = **29 ms**. 잰 값 29.2 ms 와 맞아떨어진다. **최악값을 미리 계산할 수 있다**는 게 이 방식의 힘이다
- **거꾸로**: B 가 20 ms 를 쉬지 않고 쓴다. 그동안 A 는 두 번의 차례를 놓친다. 40 ms 마다 A 네 번 중 두 번, 즉 절반이다
- **같게**: 해결이 안 된다. `SCHED_FIFO` 에서 우선순위가 같으면 **먼저 잡은 쪽이 스스로 놓을 때까지** 간다. 여기서도 A 는 B 가 끝나기를 기다렸다

세 경우 모두 CPU 는 80% 만 썼다. **CPU 가 남아도는데도 마감을 놓칠 수 있다.** 그래서 사용률 그래프만 봐서는 실시간 문제가 안 보인다.

## 7. 조심할 것

- **너무 높이지 않는다.** 인터럽트를 처리하는 커널 스레드는 보통 `SCHED_FIFO` 50 이다(`ps -eLo cls,rtprio,comm | grep irq/` 로 보인다). 내 프로그램을 그보다 높이면 네트워크 · 디스크 처리가 밀려서, 내가 기다리는 데이터가 안 올 수 있다. 실습에서 40 을 쓴 이유다
- **무한 루프는 코어를 삼킨다.** `SCHED_FIFO` 프로그램이 쉬지 않고 돌면 같은 코어의 보통 프로그램은 거의 못 돈다. 리눅스는 기본으로 1초 중 0.95초까지만 실시간에 주는 안전장치를 둔다(`cat /proc/sys/kernel/sched_rt_runtime_us` → `950000`). 끄지 않는 게 좋다
- **잠금을 조심한다.** 급한 일이, 느긋한 일이 쥔 잠금을 기다리면 우선순위가 뒤집힌다(우선순위 역전). 우선순위 상속(`PTHREAD_PRIO_INHERIT`) 잠금을 쓴다
- **코어를 나눈다.** 가장 확실한 건 실시간 작업에 코어를 따로 주는 것이다

다른 방식으로, 우선순위 대신 "주기 40 ms 마다 20 ms 를 달라"고 직접 적는 [`SCHED_DEADLINE`](https://docs.kernel.org/scheduler/sched-deadline.html) 도 있다.

## 8. 쿠버네티스에서는

**쿠버네티스의 우선순위와 리눅스의 우선순위는 이름만 같다.**

| | 정하는 것 |
|---|---|
| [PriorityClass]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %}) | 자리가 모자랄 때 **어느 파드를 먼저 놓나**. 뜬 다음의 CPU 순서가 아니다 |
| `SCHED_FIFO` 우선순위 | 이미 떠 있는 프로그램 중 **지금 누가 CPU 를 쓰나** |

PriorityClass 를 아무리 높여도 4장의 흔들림은 그대로다. 파드 안에서 실시간을 쓰려면 따로 챙긴다.

1. **권한**: 컨테이너는 기본으로 실시간 우선순위를 못 쓴다. 위 프로그램도 권한 없는 컨테이너에서는 `Operation not permitted` 로 멈췄다. `SYS_NICE` 를 준다

   ```yaml
   securityContext:
     capabilities:
       add: ["SYS_NICE"]
   ```

2. **코어**: [CPU 매니저]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %})의 `static` 정책으로 코어를 통째로 받는다. 다른 파드와 섞이지 않는다
3. **CPU 상한은 안 먹는다**: CPU limits 는 보통 프로그램용이다. 0.2코어로 묶은 컨테이너(`docker run --cpus 0.2`)에서 위의 `./rm 40 30` 을 돌려 보니, 막히지 않고 **0.8코어를 그대로 썼다.** 실시간 파드는 limits 를 적어도 이웃의 CPU 를 빼앗을 수 있다는 뜻이다. 그래서 더더욱 2번처럼 코어를 나눈다
4. **배치**: 정말 하드한 일은 파드에 넣지 않고 MCU 나 전용 장비에 둔다. 컨테이너 재시작 한 번이 몇 초다

## 9. 치우기

```bash
pkill -x yes        # 혹시 남아 있으면. 내가 따로 돌리는 yes 가 없을 때만
rm -rf ~/rt-lab
```

## 10. 정리

- 실시간은 **빠름이 아니라 늦지 않음**이다. 평균 · 중앙값이 아니라 최악을 본다
- 마감을 단계별로 나눠 **지연 예산**을 짜고, 최악 칸을 더한다
- 같은 코어에 다른 일이 있으면 보통 프로그램은 몇 ms 씩 늦게 깬다. `SCHED_FIFO` 로 크게 줄지만 보장은 아니다
- 우선순위는 **주기가 짧을수록 높게**. 순서 하나로 놓침이 0 과 절반으로 갈렸다
- 쿠버네티스의 PriorityClass 는 이 일을 해 주지 않는다

## 시리즈를 마치며

| 편 | 한 줄 |
|---|---|
| [1]({% post_url 2026-12-03-edge-basics-what-is-edge %}) | 데이터가 생기는 곳 가까이에서 계산한다 |
| [2]({% post_url 2026-12-03-edge-basics-layers-devices %}) | 센서부터 클라우드까지 층이 있고, 층마다 장비가 다르다 |
| [3]({% post_url 2026-12-03-edge-basics-challenges %}) | 데이터센터에서 당연하던 것이 빠진다 |
| [4]({% post_url 2026-12-17-edge-basics-kubernetes-distros %}) | 끊겨도 버티려면 노드가 파드 정보를 기억해야 한다 |
| [5]({% post_url 2026-12-17-edge-basics-edge-ai %}) | 모델을 줄이고, 맞는 칩에 올리고, 안 되면 맡긴다 |
| 6 | 평균이 아니라 마감을 지킨다 |

## 참고

- C. L. Liu, J. W. Layland, [Scheduling Algorithms for Multiprogramming in a Hard-Real-Time Environment](https://doi.org/10.1145/321738.321743), JACM 1973 — RM 과 사용률 조건
- 리눅스 매뉴얼 — [sched(7)](https://man7.org/linux/man-pages/man7/sched.7.html)
- 커널 문서 — [Real-Time group scheduling](https://docs.kernel.org/scheduler/sched-rt-group.html), [Deadline Task Scheduling](https://docs.kernel.org/scheduler/sched-deadline.html)

{% include series.html %}
