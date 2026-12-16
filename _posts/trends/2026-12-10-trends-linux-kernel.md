---
title: "리눅스 커널 최신 동향 — 2026.12.10"
date: 2026-12-10 13:20:00 +0900
categories: [최신 동향, 커널]
trend: true
permalink: /posts/2026-12-10-trends-linux-kernel/
tags: [최신 동향, linux, kernel, syscall, security, cfi]
---

LWN 에서 12월 2일에 구독자 전용으로 나왔던 기사가 오늘 무료로 풀렸다. 커널이 **시스템 콜을 받아 해당 함수로 넘겨주는 부분**을 더 단단하게 만드는 패치 이야기다. 짧은 패치 묶음이지만, "커널이 시스템 콜을 어떻게 처리하나"와 "요즘 커널 보안이 무엇을 막으려 하나"를 한 번에 볼 수 있어서 골랐다.

> 한 줄 요약: x86 커널이 시스템 콜 번호로 함수를 찾을 때 **함수 포인터 표(점프 테이블)를 쓰지 않도록** 바꾸고, 시스템 콜 함수들을 **간접 호출로는 부를 수 없는 함수**로 표시하는 패치가 나왔다. 아직 linux-next 에는 안 들어갔다.
{: .prompt-info }

## 배경: 시스템 콜 디스패치가 뭔가

프로그램이 파일을 읽거나(`read`) 쓰려면(`write`) 커널에 부탁해야 한다. 이 부탁이 **시스템 콜**이고, 시스템 콜마다 고유한 번호가 있다(x86_64 에서 `read` = 0, `write` = 1). 커널은 번호를 받아서 그 번호에 맞는 커널 함수를 부른다. 이 "번호 → 함수" 연결을 **디스패치**라고 한다.

컨테이너도 결국 이 길을 탄다. [쿠버네티스 기초 0편]({% post_url 2026-11-27-k8s-basics-containers-and-vms %})에서 본 것처럼 컨테이너는 서버의 커널 하나를 같이 쓰는 프로세스다. 그래서 이 길목이 뚫리면 한 컨테이너에서 커널 전체로 번질 수 있고, 공격자가 자주 노리는 곳이 된다.

가장 쉬운 구현은 `switch` 문이다.

```c
switch (sys_call_number) {
  case 0: return sys_read(args);
  case 1: return sys_write(args);
  /* x86_64 에는 이런 줄이 수백 개 */
};
```

컴파일러는 이런 `switch` 를 보면 보통 **함수 주소를 늘어놓은 표**를 만든다. 번호가 범위 안인지 확인한 뒤, 표에서 주소를 꺼내 그 주소로 뛴다(**간접 호출**). 빠르고 작지만 보안에서는 약점이 된다.

## 문제 1: 추측 실행

요즘 CPU 는 범위 검사 결과가 나오기 전에 "아마 통과하겠지" 하고 미리 다음 일을 해 둔다(**추측 실행**, Spectre 계열 취약점의 바탕). 그러면 범위를 벗어난 번호로 표 바깥의 엉뚱한 주소를 잠깐 실행해 볼 수 있다.

그래서 추측 실행 방어를 켠 커널은 이미 `-fno-jump-tables` 컴파일 옵션으로 빌드한다. 표 대신 **번호를 이진 탐색하는 코드**가 만들어진다. 조금 느리고 커지지만 간접 호출이 사라지고, 간접 호출을 안전하게 바꾸는 [retpoline](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html)(이것도 성능 비용이 있다)도 필요 없어진다.

**바뀌는 것**: Peter Zijlstra 의 패치 묶음 첫 패치는 x86 커널을 **설정과 상관없이 항상** `-fno-jump-tables` 로 빌드하게 한다. 커널 설정마다 동작이 달라지던 것이 하나로 맞춰지고, 시스템 콜 경로에서 추측 실행 장벽 일부를 뺄 수 있게 된다.

## 문제 2: 간접 호출을 노리는 공격

요즘 커널은 **제어 흐름 무결성**(forward-edge CFI)으로 간접 호출을 지킨다. 간접 호출로 불려도 되는 함수의 맨 앞에 표시를 붙여 두고, 간접 호출할 때마다 그 표시가 있는지 검사한다. 없으면 trap 을 일으킨다. Intel CPU 의 IBT(Indirect Branch Tracking)가 이런 표시(`ENDBR` 명령)를 하드웨어로 검사하는 기능이다.

점프 테이블이 사라지면 커널 어디에서도 시스템 콜 함수를 간접 호출하지 않는다. 그러면 시스템 콜 함수 **수백 개**를 "간접 호출 대상이 아님"으로 표시할 수 있다. 공격자가 함수 포인터 하나를 망가뜨려도 그 함수들로는 뛸 수 없게 된다.

- 커널은 부팅할 때 이미 비슷한 일을 한다. 주소가 어디에도 저장되지 않은(= 간접 호출될 일이 없는) 함수의 표시를 지운다. 목록은 빌드할 때 `objtool` 이 만든다.
- 이번 패치는 디스패처 같은 함수에 `__noendbr` 를 붙여서 이 보호를 **조건 없이** 건다.

## 문제 3: 디스패치 경로에 kprobe 를 거는 것

시스템 콜 디스패치 경로에는 지금까지 브레이크포인트나 [kprobe](https://docs.kernel.org/trace/kprobes.html)를 걸 수 있었다. 패치는 이것을 "unfortunate" 하다고 본다. 거기서 실행을 가로채면 비공식 시스템 콜을 몰래 추가하는 것 같은 일이 가능하기 때문이다.

커널에는 이미 `noinstr` 표시가 있다. 이 표시가 붙은 함수에는 kprobe · tracepoint 같은 계측을 걸 수 없다. 다만 디스패처는 자기만 보호받고, 실제 시스템 콜 함수(`sys_read` 등)는 계측할 수 있어야 한다. 기존 방법(`instrumentation_begin()` / `instrumentation_end()` 로 구간을 여는 것)은 끝 표시 때문에 **꼬리 호출 최적화**를 망친다. 꼬리 호출은 `return f()` 를 새 스택 프레임 없이 그냥 `f` 로 뛰게 해서 호출 비용을 줄이는 최적화다.

그래서 새 매크로 `instrumentation_weak()` 를 추가한다. 끝 표시 없이 "여기부터 함수 끝까지 계측 허용"이라는 뜻이다. 중첩이 안 되니 조심해서 써야 하고, 리뷰에서는 이름이 별로라는 의견이 가장 컸다고 한다.

## 왜 볼 만한가

- **시스템 콜 → 커널 함수**의 실제 모습을 볼 수 있다. 운영체제 수업에서 말로만 듣던 "시스템 콜 표"가 x86_64 에서는 `switch` 와 매크로로 되어 있다([`arch/x86/entry/syscall_64.c`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/x86/entry/syscall_64.c), 번호표는 [`syscall_64.tbl`](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/tree/arch/x86/entry/syscalls/syscall_64.tbl)).
- 보안과 성능의 줄다리기가 잘 보인다. 점프 테이블은 빠르지만 위험하고, 이진 탐색은 느리지만 간접 호출이 없다. 이번에는 "어차피 방어를 켜면 이진 탐색이니 그냥 항상 그렇게 하자"로 정리된다.
- 아직 linux-next 에도 안 들어간 단계라, 7.5 merge window(→ [버전 읽는 법]({% post_url trends/2026-12-07-trends-linux-kernel %}))에 들어가는지 지켜볼 만하다.

## 내 컴퓨터에서 확인해 보기

이 패치가 바꾸는 방어 기능이 내 커널 · CPU 에서 켜져 있는지 본다(아래는 WSL2, 커널 6.18 에서 실제로 친 결과).

추측 실행(Spectre v2) 방어 상태:

```bash
cat /sys/devices/system/cpu/vulnerabilities/spectre_v2
```

```text
Mitigation: Enhanced / Automatic IBRS; IBPB: conditional; PBRSB-eIBRS: SW sequence; BHI: BHI_DIS_S
```

CPU 가 IBT 를 지원하는지, 커널이 IBT · retpoline 을 켜고 빌드됐는지:

```bash
grep -o -w -m1 ibt /proc/cpuinfo
zcat /proc/config.gz 2>/dev/null | grep -E 'X86_KERNEL_IBT|MITIGATION_RETPOLINE' \
  || grep -E 'X86_KERNEL_IBT|MITIGATION_RETPOLINE' /boot/config-$(uname -r)
```

```text
ibt
CONFIG_X86_KERNEL_IBT=y
CONFIG_MITIGATION_RETPOLINE=y
```

`ibt` 가 나오고 `CONFIG_X86_KERNEL_IBT=y` 면 이 글에서 말한 "간접 호출 대상 표시 검사"가 하드웨어로 돌고 있다는 뜻이다. 커널 설정 파일 위치는 배포판마다 다르다(우분투는 `/boot/config-*`, WSL 은 `/proc/config.gz`).

## 출처

- [LWN, Hardening system-call dispatch](https://lwn.net/Articles/1110591/) (2026.12.02, 12.10 무료 공개)
- [패치 묶음 표지 메일](https://lwn.net/ml/all/20261102112549.714541309@infradead.org) · [첫 패치(-fno-jump-tables)](https://lwn.net/ml/all/20261102114000.436794287@infradead.org)
- [LWN, forward-edge 제어 흐름 무결성](https://lwn.net/Articles/1098670/)
- [커널 문서, Spectre 방어](https://docs.kernel.org/admin-guide/hw-vuln/spectre.html) · [kprobes](https://docs.kernel.org/trace/kprobes.html)
