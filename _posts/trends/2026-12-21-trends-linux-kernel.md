---
title: "리눅스 커널 최신 동향 — 2026.12.21"
date: 2026-12-21 08:05:00 +0900
categories: [최신 동향, 커널]
trend: true
permalink: /posts/2026-12-21-trends-linux-kernel/
tags: [최신 동향, linux, kernel, release, scheduler, preemption, sched-ext, virtualization, tracing]
---

지난 사흘(12.18 ~ 12.21) 커널 소식에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 새 정식 버전 하나다. 안정판 업데이트와 보안 공지는 뺐다.

> 한 줄 요약: **리눅스 7.4** 가 12월 20일 나왔다. 여러 면에서 기록을 깬 큰 릴리스다. 스케줄링을 공부한다면 **sched_ext 의 지연 선점(lazy preemption) · 프록시 실행**, 가상 머신의 **steal time 으로 CPU 수를 줄이는 장치**, 지연을 찾는 **추적 도구 개선**을 볼 만하다.
{: .prompt-info }

## 1. 7.4 한눈에

[지난번 동향]({% post_url trends/2026-12-07-trends-linux-kernel %}#2-74-rc6-그리고-연말의-75-merge-window)에서 rc6 까지 본 7.4 가 정식으로 나왔다. LWN 정리로는 **merge 가 아닌 변경 약 24,000개, 기여자 약 3,500명, 그중 처음 기여한 사람이 1,000명 넘게** 들어갔다. merge window(새 기능을 받는 2주) 동안 들어온 변경만 18,591개로, 직전 7.3 개발 주기 전체(18,765개)와 맞먹는다. LWN 은 새 기능보다 **버그 고침이 점점 많아지는 흐름**이라고 짚었다.

이제 7.5 merge window 가 열린다. 리누스가 연말이라 느긋하게 하겠다고 했던 바로 그 차례다.

## 2. 스케줄러: sched_ext 도 지연 선점 · 프록시 실행

**왜 볼 만한가**: [엣지 컴퓨팅 기초 6편]({% post_url 2026-12-17-edge-basics-real-time %})에서 "누가 언제 CPU 를 뺏기나"가 실시간의 핵심이었다. 커널이 **얼마나 자주 끼어드나(선점 모드)** 가 바로 그 이야기다.

### 선점 모드부터

커널에는 실행 중인 작업을 언제 멈추고 다른 작업으로 바꿀지 정하는 모드가 있다.

| 모드 | 언제 끼어드나 |
|---|---|
| `PREEMPT_NONE` | 시간 조각을 다 썼을 때(커널 안 긴 반복문에 박아 둔 `cond_resched()` 지점 포함) |
| `PREEMPT_VOLUNTARY` | 위 + 커널 곳곳에 넣어 둔 "여기서 양보해도 됨" 지점 |
| `PREEMPT_LAZY` | 대부분은 **"나중에 바꿔라"** 표시만 하고 다음 타이머 틱에 바꾼다. 실시간 작업이 깨어나면 **바로** 바꾼다 |
| `PREEMPT_FULL` | 잠금을 쥔 곳 등을 빼고 거의 언제나 |
| `PREEMPT_RT` | 잠금을 쥔 코드까지 대부분 끼어들 수 있게 |

지연 선점은 **처리량(오래 도는 작업은 덜 방해)과 응답성(급한 일은 바로)을 같이 잡으려는** 모드다. 커널 곳곳에 흩어진 수백 개의 `cond_resched()` 호출을 언젠가 없애는 것이 목표다([LWN 해설](https://lwn.net/Articles/994322/)).

### 7.4 에서 바뀐 것

- [sched_ext](https://docs.kernel.org/scheduler/sched-ext.html)(BPF 로 스케줄러를 바꿔 끼우는 틀) 스케줄러도 실행 중인 CPU 를 **지연 방식으로 선점**할 수 있다
- sched_ext 스케줄러가 **프록시 실행(proxy execution)** 을 다룰 수 있는 훅이 생겼다. 프록시 실행은 높은 우선순위 작업이 잠금을 기다릴 때 **그 잠금을 쥔 작업을 대신 돌려** 빨리 풀게 하는 방식이다. 6편 [7장]({% post_url 2026-12-17-edge-basics-real-time %}#7-조심할-것)에서 본 **우선순위 역전**을 커널이 푸는 방법 중 하나다

**직접 확인**:

```bash
uname -v                                  # PREEMPT_DYNAMIC 이면 부팅 때 모드를 고를 수 있는 커널
sudo cat /sys/kernel/debug/sched/preempt  # 괄호로 둘러싼 것이 지금 모드
(zcat /proc/config.gz 2>/dev/null || cat /boot/config-$(uname -r)) | grep -E 'CONFIG_PREEMPT(_NONE|_VOLUNTARY|_LAZY|_RT)?=|SCHED_CLASS_EXT'
```

이 글을 쓴 PC(WSL2, 커널 6.18)는 `PREEMPT_DYNAMIC` 이고, 설정상 기본이 `CONFIG_PREEMPT_NONE=y`, `PREEMPT_LAZY` · `SCHED_CLASS_EXT` 는 꺼져 있었다. 배포판 커널마다 다르니 직접 보는 게 맞다. 모드는 부팅 옵션 `preempt=` 로 바꾼다([부팅 옵션 문서](https://docs.kernel.org/admin-guide/kernel-parameters.html)).

## 3. 가상 머신: steal time 이 높으면 스스로 CPU 를 줄인다

**왜 볼 만한가**: [기초 0편]({% post_url 2026-11-27-k8s-basics-containers-and-vms %}#2-가상-머신-vm-컴퓨터를-통째로-나누기)과 [Proxmox 글]({% post_url chat/2026-12-03-proxmox-ve-basics %})에서 본 것처럼 VM 은 실제 CPU 를 나눠 쓴다. 가상 CPU 를 실제보다 많이 주면(오버커밋) 서로 다툰다. 이때 가상 CPU 가 **실제 CPU 를 못 받고 기다린 시간**이 **steal time** 이다.

다툼이 심하면 더 나쁜 일도 생긴다. 잠금을 쥔 가상 CPU 가 밀려나면, 같은 VM 의 다른 가상 CPU 가 **풀리지 않는 잠금을 붙잡고 헛돈다.**

7.4 에 들어간 **steal governor** 는 이렇게 동작한다(LWN 8월 기사 기준).

- 일정 간격(기본 1초)으로 steal time 을 본다
- **높은 기준(기본 5%)** 을 넘으면 코어 하나만큼의 CPU 를 "선호 CPU" 목록에서 뺀다. **낮은 기준(기본 2%)** 아래로 내려가면 다시 넣는다
- 스케줄러는 작업을 깨울 때 · 틱마다 · 부하 분산할 때 **선호 CPU 쪽으로** 몬다. 빠진 CPU 는 대부분 쉬게 된다. 단, 작업에 정해 둔 CPU 고정(affinity)은 지킨다

결국 다툼 자체는 그대로지만, **누구를 먼저 돌릴지를 VM 안에서 정하게** 된다. VM 이 자기 일의 우선순위와 잠금 사정을 더 잘 안다는 생각이다. 약점도 있다. **모든 VM 이 협조할 때** 잘 되고, 일부만 줄이면 줄인 쪽만 손해다.

**직접 확인**(VM 안에서):

```bash
vmstat 1 5            # 맨 오른쪽 st 칸이 steal time(%)
head -1 /proc/stat    # cpu 줄의 8번째 숫자가 누적 steal time
```

이 글을 쓴 WSL2(이것도 VM 이다)에서는 한가할 때 `st` 가 0, `/proc/stat` 의 8번째 값도 0 이었다. 호스트가 바쁜 클라우드 VM 에서 보면 숫자가 보일 것이다.

## 4. 프로세스 · 컨테이너 쪽 작은 변화

- [`close_range()`](https://man7.org/linux/man-pages/man2/close_range.2.html) 에 `CLOSE_RANGE_EXCEPT` 가 생겼다. **고른 범위 밖의 파일 디스크립터를 모두 닫는다.** 자식 프로세스에게 넘길 fd 만 남기기 쉬워진다. 범위 안에서 close-on-exec 표시가 된 것만 닫는 `CLOSE_RANGE_CLOEXEC_ONLY` 도 생겼다
- `open_tree()` 에 `OPEN_TREE_DROP_MNTNS_MOUNTS` 가 생겼다. 컨테이너 안에서 새 mount namespace 를 만들 때, 이미 다른 mount namespace 의 마운트가 든 호스트 폴더를 보여 주려다 막히던 문제를 피한다(namespace 끼리 고리가 생기는 것을 막는 규칙 때문)
- **Landlock**(프로그램이 스스로 권한을 줄이는 보안 모듈)이 새 훅으로 **capability 와 namespace 사용을 제한**할 수 있다. [Landlock 문서](https://docs.kernel.org/userspace-api/landlock.html)
- sysfs 로 장치를 드라이버에 붙이고 떼면 이제 커널에 **taint 표시**가 남는다. 원래 디버깅용이었다는 이유다

컨테이너를 만드는 쪽 이야기는 [심화 3편 kubelet · 런타임]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})과 이어진다.

## 5. 지연을 찾는 추적 도구

실시간 지연이 어디서 오는지 찾을 때 쓰는 도구들이 좋아졌다.

- [`rtla osnoise top`](https://docs.kernel.org/tools/rtla/rtla-osnoise-top.html) 에 `--ipi` 가 생겼다. 추적하는 동안 본 **CPU 간 인터럽트(IPI)의 출처**를 보여 준다. 격리한 코어에 누가 IPI 를 쏘는지 찾을 때 쓴다
- ftrace 가 함수별 **최대 실행 시간**도 보여 준다(전에는 평균 · 분산만)
- 추적 이벤트를 **특정 함수 실행 중에 생긴 것만**(또는 그 밖에서만) 거를 수 있다. 원문 예는 `vfs_read()` 안에서 생긴 이벤트만 보기다
- `perf` 가 메모리 접근을 **메모리 영역별로**(HBM · CXL 메모리 등) 나눠 볼 수 있다

**직접 확인**(rtla 가 깔려 있으면):

```bash
rtla --help 2>&1 | head -5
sudo rtla osnoise top -d 10s     # 10초 동안 CPU 마다 OS 가 끼어든 양
```

## 짧게

- **TCP ROCCET**: CUBIC 을 바탕으로 **휴대폰망**에서 버퍼가 쌓이는 문제(bufferbloat)를 줄인 혼잡 제어. `sysctl net.ipv4.tcp_available_congestion_control` 로 쓸 수 있는 것을 본다
- **BPF 반복문 검사 개선**: 검증기가 더 많은 반복문을 이해한다. 간접 호출(`callx`)도 생겼다
- **ext4 `buffered_iomap`** 마운트 옵션: 큰 쓰기가 훨씬 빨라진다. 대신 이 옵션을 켜면 온라인 조각 모음 · fscrypt · 데이터 저널링 등을 못 쓴다
- **binder 의 C 구현 삭제**: Rust 구현이 안정됐다고 보고 C 쪽을 뺐다
- 이번 7.4 해설 기사 중 **지연 선점 · steal time · 반복문 검사**는 무료로 읽을 수 있다(아래 출처)

출처: [LWN "The 7.4 kernel has been released", 12.20](https://lwn.net/Articles/1115143/) · [7.4 merge window 1부](https://lwn.net/Articles/1101211/) · [2부](https://lwn.net/Articles/1102739/) · [지연 선점 해설](https://lwn.net/Articles/994322/) · [steal time 해설](https://lwn.net/Articles/1090381/) · [BPF 반복문 검사](https://lwn.net/Articles/1076121/)
