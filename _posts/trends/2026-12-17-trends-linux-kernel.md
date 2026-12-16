---
title: "리눅스 커널 최신 동향 — 2026.12.17"
date: 2026-12-17 08:05:00 +0900
categories: [최신 동향, 커널]
trend: true
permalink: /posts/2026-12-17-trends-linux-kernel/
tags: [최신 동향, linux, kernel, realtime, xenomai, preempt-rt, interrupt, latency]
---

지난 이틀(12.15 ~ 12.17) 커널 소식에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 한 꼭지다.

> 한 줄 요약: 리눅스를 실시간으로 만드는 길은 둘이다. 커널 자체를 고친 **PREEMPT_RT** 와, 리눅스 옆에 작은 실시간 커널을 하나 더 두는 **Xenomai**. LWN 이 소개한 입문 글이 둘의 차이를 잘 정리했다.
{: .prompt-info }

## 1. 실시간 리눅스의 두 갈래 — PREEMPT_RT 와 Xenomai

**왜 볼 만한가**: 로봇 팔이나 모터 제어는 "평균적으로 빠르다"가 아니라 **"아무리 늦어도 이 시간 안에는 반응한다"** 가 필요하다. 이것이 실시간이다. [엣지 컴퓨팅 기초 1편]({% post_url 2026-12-03-edge-basics-what-is-edge %})에서 본 지터(들쭉날쭉함)를 커널 안에서 다루는 이야기다.

실시간 성능은 보통 **깨어나는 지연(wakeup latency)** 으로 잰다. 인터럽트 같은 사건이 생긴 뒤 그 일을 맡은 스레드가 CPU 를 받아 돌기까지 걸린 시간이다. 평균보다 **최악값**이 중요하다.

### 무엇이 다른가

리눅스 커널에는 인터럽트를 잠깐 꺼 두는 구간이 많다. 그동안은 아무리 급한 일도 못 끼어든다. 두 방식은 이 문제를 반대 방향에서 푼다.

| | PREEMPT_RT | Xenomai 3 |
|---|---|---|
| 생각 | 리눅스를 고쳐서 **끄는 구간을 줄인다** | 리눅스는 두고, **인터럽트를 먼저 받는 작은 커널**(Cobalt)을 끼운다 |
| 인터럽트 | 처리기를 커널 스레드로 바꿔 우선순위로 줄 세운다 | 실시간 쪽이 먼저 받고, 할 일이 없을 때 리눅스로 넘긴다 |
| 리눅스가 인터럽트를 끄면 | 실시간 스레드도 기다린다 | **리눅스한테만 꺼진 척**하고, 실시간 쪽은 계속 받는다 |
| 얻는 법 | 메인라인에 있음(v6.12 부터). `CONFIG_PREEMPT_RT` 를 켠다 | 패치한 커널 + 별도 라이브러리 |
| 시스템 콜 | 다 쓸 수 있다. 대신 **무엇이 지연을 망치는지 알려 주지 않는다** | 실시간 스레드가 리눅스 시스템 콜을 부르면 **실시간 자격을 잃는다.** 요청하면 `SIGDEBUG` 신호로 알려 준다 |
| 드라이버 | 리눅스 드라이버 그대로 | 실시간용 드라이버가 따로 있어야 한다 |
| 약점 | 인터럽트를 오래 끄는 드라이버 하나가 전체를 망칠 수 있다 | 드라이버를 옮기고 맞춰 가는 부담이 크다 |

글쓴이의 결론은 **"대부분은 메인라인인 PREEMPT_RT 가 먼저"** 이고, Xenomai 는 값(패치 커널 · 별도 드라이버 · 별도 API)을 치를 이유가 있을 때 고른다는 것이다.

### 자주 하는 오해: SCHED_FIFO 를 쓰면 실시간인가

아니다. [`SCHED_FIFO`](https://man7.org/linux/man-pages/man7/sched.7.html) 는 "이 스레드를 먼저 돌려 달라"는 **우선순위 요청**이다. 글의 표현으로는 기본 설정 커널에서는 **API 일 뿐**이고, 커널이 시간을 보장하지 않으니 잘해야 "소프트 실시간"이다. 커널 쪽 준비(PREEMPT_RT 등)가 함께 있어야 한다.

### 숫자 읽는 법

글쓴이는 ARM64 보드에서 같은 리눅스 7.2.0 으로 둘을 쟀다. 격리한 CPU 하나에서 1억 번 깨운 결과, 최악값은 **PREEMPT_RT 26µs, Xenomai 13µs** 였다. 그런데 바로 이어서 "Xenomai 가 두 배 빠르다는 뜻이 아니다"라고 못을 박는다.

- 다른 부하가 거의 없는 상태였다. **실제 작업과 장치를 붙여 다시 재야** 한다
- Xenomai 는 예상 지연만큼 타이머를 **일찍** 맞춘다(clock gravity). 그래서 대부분의 값이 0 근처로 나온다. 이 보정을 끄면 PREEMPT_RT 에 가까워진다

**같은 도구라도 타이머를 다루는 방식이 다르면 숫자의 뜻이 달라진다.** [GPU 기초 5편]({% post_url 2026-12-14-gpu-basics-streams %})에서 재는 방법에 따라 커널 시간이 전혀 다르게 나온 것과 같은 교훈이다.

둘 다 못 막는 것도 있다. 펌웨어가 CPU 를 가로채는 SMI, 여럿이 나눠 쓰는 CPU 캐시, CPU 절전 상태처럼 **하드웨어에서 오는 지연**이다.

### 쿠버네티스와 이어 보면

[심화 4편 CPU 매니저]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#4-cpu-매니저-코어를-통째로-떼어-주기)로 파드에 코어를 통째로 줘도, 그 코어에 오는 인터럽트와 커널 스레드는 남는다고 했다. 글의 측정 환경이 바로 그 나머지를 치운 예다. 커널 부팅 옵션에 `isolcpus=3 nohz_full=3 rcu_nocbs=3 irqaffinity=0-2` 를 줘서 3번 CPU 를 비웠다. 각 옵션의 뜻은 [커널 부팅 옵션 문서](https://docs.kernel.org/admin-guide/kernel-parameters.html)에 있다.

**직접 확인**(읽기만 하는 명령이라 아무 리눅스에서나 된다):

```bash
uname -v                        # PREEMPT_RT 라는 글자가 있으면 실시간 커널
cat /sys/kernel/realtime        # PREEMPT_RT 커널이면 1. 파일이 없으면 아니다
cat /proc/cmdline               # isolcpus · nohz_full 을 줬는지
chrt -m                         # 정책마다 쓸 수 있는 우선순위 범위
ps -eLo pid,cls,rtprio,comm | awk '$2=="FF"' | head    # SCHED_FIFO 로 도는 스레드
```

일반 데스크톱 · 서버 커널이면 둘째 줄은 `No such file or directory` 가 나온다. 정상이다.

출처: [sigma star 블로그, 12.12](https://sigma-star.at/blog/2026/12/xenomai-intro/) · [LWN 소개, 12.16](https://lwn.net/Articles/1114418/) · [Xenomai](https://xenomai.org/) · [Runtime Verification 문서](https://docs.kernel.org/trace/rv/index.html)
