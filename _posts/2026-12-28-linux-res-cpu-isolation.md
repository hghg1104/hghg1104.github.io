---
title: "리눅스 자원 · 스케줄링 5 — CPU 격리: isolcpus · nohz_full · taskset 과 affinity mask"
date: 2026-12-28 13:40:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, cpu-isolation, taskset, affinity, cpuset, isolcpus, nohz-full, c-state, irq]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 5
image:
  path: /assets/img/posts/linux-res-cpu-isolation.svg
  alt: 실시간 작업에 코어 하나를 떼어 줄 때 막아야 하는 것 네 가지. 다른 작업은 affinity 와 cpuset 으로, 깊은 잠은 C-state 제한으로, 타이머 틱은 nohz_full 로, 장치 인터럽트는 irqaffinity 와 managed_irq 로 막는다. 앞의 둘은 돌고 있는 중에 바꿀 수 있고, 뒤의 것들은 대부분 부팅 옵션이다
---

[4편]({% post_url 2026-12-28-linux-res-sched-fifo %})에서 실시간 우선순위를 주면 보통 작업이 있어도 µs 안에 깨어나는 것을 봤다. 그런데 실시간 제어를 하는 사람들은 우선순위만으로 끝내지 않고 **코어를 통째로 떼어 준다.** 같은 코어에서 끼어드는 것이 보통 작업만이 아니기 때문이다.

이번 편에서 손으로 볼 것:

- affinity mask 읽고 쓰기(`taskset`, 16진수 mask, `Cpus_allowed`)
- cpuset 으로 한 코어에서 **다른 작업 치우기**
- 치웠더니 오히려 **늦게 깨는** 일과 그 이유(C-state)
- 코어마다 1초에 1000번 오는 **타이머 틱**과 `nohz_full`
- 코어에 꽂히는 **인터럽트**와 `isolcpus=managed_irq`

> 1 ~ 4편의 실습 컨테이너 `oslab` 을 그대로 쓴다. 아래 출력은 같은 환경(코어 4개, 리눅스 7.0)에서 실제로 친 결과다. 3 ~ 5장의 숫자는 기계(특히 CPU 의 절전 기능, 가상 머신인지)에 따라 많이 다르다.
{: .prompt-info }

![코어 하나를 떼어 줄 때 막아야 하는 네 가지](/assets/img/posts/linux-res-cpu-isolation.svg){: w="960" h="520" }
_다른 작업 · 깊은 잠 · 타이머 틱 · 인터럽트. 앞의 둘은 돌고 있는 중에, 뒤의 둘은 대부분 부팅 옵션으로 막는다_

## 0. 준비

첫 코어 번호를 `C` 에 넣고, `lab` 아래 그룹들이 cpuset(코어 나누기)도 쓰게 켠다. 4편에서 만든 `/root/lat` 을 다시 쓴다(없으면 4편 0장).

```bash
C=$(cut -d- -f1 /sys/fs/cgroup/cpuset.cpus.effective)
cd /sys/fs/cgroup
echo +cpuset > lab/cgroup.subtree_control
cat lab/cgroup.subtree_control
ls /root/lat
```

```text
cpuset cpu memory
/root/lat
```

## 1. affinity mask

**affinity** 는 "이 스레드는 이 코어들에서만 돌 수 있다"는 표시다. 커널은 이것을 **비트 mask** 로 들고 있다. 코어 0 이 맨 오른쪽 비트이고, 켜진 비트의 코어에서만 돈다.

```bash
taskset -p $$
grep -E '^Cpus_allowed' /proc/$$/status
```

```text
pid 3923's current affinity mask: f0
Cpus_allowed:	000f0
Cpus_allowed_list:	4-7
```

`f0` 를 2진수로 쓰면 `1111 0000` 이다. 오른쪽부터 코어 0 ~ 3 은 꺼져 있고 4 ~ 7 이 켜져 있다. 컨테이너를 `--cpuset-cpus 4-7` 로 띄웠으니 맞다(0-3 으로 띄웠다면 `f`). 코어 번호 ↔ mask 는 이렇게 바꾼다.

| 코어 | 2진수 | mask(16진수) |
|---|---|---|
| 0 | `0001` | `1` |
| 3 | `1000` | **`8`** |
| 4 | `1 0000` | `10` |
| 4, 6 | `101 0000` | `50` |
| 4 ~ 7 | `1111 0000` | `f0` |

셸에서는 `1 << 코어번호` 를 16진수로 찍으면 된다.

```bash
printf '%x\n' $((1<<3)) $((1<<4)) $(( (1<<4)|(1<<6) ))
```

```text
8
10
50
```

`taskset -p mask PID` 로 바꾼다. mask 대신 코어 목록으로 쓰려면 `-c` 를 붙인다.

```bash
taskset -p 8 $$; echo "끝난 코드 $?"
taskset -p 10 $$
taskset -pc 4-7 $$
```

```text
pid 3923's current affinity mask: f0
taskset: failed to set pid 3923's affinity: Invalid argument
끝난 코드 1
pid 3923's current affinity mask: f0
pid 3923's new affinity mask: 10
pid 3923's current affinity list: 4
pid 3923's new affinity list: 4-7
```

- mask `8`(코어 3)은 **거절**됐다. 이 컨테이너의 cpuset 은 4-7 이라, 그 밖의 코어는 affinity 로도 줄 수 없다. 0-3 으로 띄운 컨테이너라면 반대로 `10`(코어 4)이 거절된다
- mask `10`(코어 4)은 됐다. 마지막 줄에서 원래대로 4-7 로 돌려놓았다
- affinity 도 3 · 4편의 nice · 우선순위처럼 **스레드마다** 따로다. `taskset -p PID` 는 그 스레드 하나만 바꾸고, 전부 바꾸려면 `taskset -a -p` 다. 새 스레드 · 자식 프로세스는 만든 쪽의 affinity 를 물려받는다
- 프로그램 안에서는 `sched_setaffinity()`(스레드 하나) · `pthread_setaffinity_np()` 를 쓴다

## 2. cpuset 으로 코어 비우기

affinity 는 **내 프로그램**을 어디에 둘지 정한다. 코어를 떼어 주려면 반대로 **남의 프로그램**을 그 코어에서 빼야 한다. 프로그램마다 affinity 를 바꾸는 대신, 그룹째 cpuset 을 좁히면 된다. `lab/b` 의 프로세스 하나로 확인한다.

```bash
cd /sys/fs/cgroup
incg lab/b sleep 30 &
S=$!; sleep 0.5; taskset -pc $S
echo 5-7 > lab/b/cpuset.cpus; taskset -pc $S
echo "" > lab/b/cpuset.cpus; taskset -pc $S
kill $S
```

```text
pid 3937's current affinity list: 4-7
pid 3937's current affinity list: 5-7
pid 3937's current affinity list: 4-7
```

- 그룹의 `cpuset.cpus` 를 5-7 로 좁히자, 이미 돌고 있던 프로세스의 affinity 도 **저절로** 5-7 이 됐다
- 빈 값을 쓰면 부모 값을 그대로 쓰는 상태로 돌아가고, affinity 도 원래대로 돌아왔다

이제 `lab/b` 를 5-7 로 묶어 두고 일꾼 4개를 돌린다.

```bash
echo 5-7 > lab/b/cpuset.cpus
incg lab/b stress-ng --cpu 4 --timeout 10s --quiet &
sleep 6
ps -o pid,psr,pcpu,comm -C stress-ng-cpu
wait
```

```text
    PID PSR %CPU COMMAND
   4002   7 84.1 stress-ng-cpu
   4003   6 73.1 stress-ng-cpu
   4004   6 66.1 stress-ng-cpu
   4005   5 75.9 stress-ng-cpu
```

일꾼 4개가 코어 5 ~ 7(`PSR`)에만 앉았다. 코어 3개를 넷이 나눠 쓰니 각자 75% 안팎이다(합이 약 300%). 스케줄러가 넷을 세 코어 사이에서 계속 옮기기 때문에 칸 값이 고르지 않다. 코어 4 는 비었다. 쿠버네티스 CPU 매니저의 `static` 정책이 하는 일이 바로 이것이다. 코어를 받은 파드 말고 나머지 파드들의 cpuset 에서 그 코어를 뺀다([심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#4-cpu-매니저-코어를-통째로-떼어-주기)).

## 3. 비운 코어가 오히려 늦게 깬다

이제 비운 코어 4 에서 4편의 `lat` 을 FIFO 3 으로 돌린다. 다른 코어(5 ~ 7)는 바쁘게 해 둔다. 4편에서는 같은 코어에 보통 작업이 둘이나 있어도 **최대 2µs** 였으니, 비운 코어면 더 좋아야 할 것 같다.

```bash
incg lab/b stress-ng --cpu 3 --timeout 12s --quiet &
sleep 1
incg lab/a taskset -c $C /root/lat 3 3000
```

```text
우선순위 3: 평균 14 us, 최대 179 us
```

**더 나빠졌다.** 평균 14µs, 최대 179µs 다. 같은 코어에 일을 일부러 넣어서 비교해 본다. `chrt -i 0` 은 가장 약한 정책 `SCHED_IDLE` 이다. 다른 작업이 오면 언제든 비켜 주지만, 코어를 쉬지 못하게 붙잡는다.

```bash
incg lab/a chrt -i 0 taskset -c $C stress-ng --cpu 1 --timeout 6s --quiet &
sleep 1
incg lab/a taskset -c $C /root/lat 3 3000
wait
```

```text
우선순위 3: 평균 1 us, 최대 4 us
```

코어가 쉬지 못하게 했더니 최대 4µs 로 돌아왔다. 범인은 CPU 의 **절전 상태(C-state)** 다. 코어는 할 일이 없으면 전기를 아끼려고 잠든다. 깊이 잠들수록 아끼는 전기가 많지만 **깨어나는 데 오래 걸린다.** 이 코어가 고를 수 있는 잠의 깊이와 깨는 시간을 본다.

```bash
for s in /sys/devices/system/cpu/cpu$C/cpuidle/state*; do echo "$(basename $s) $(cat $s/name) $(cat $s/latency)us"; done
```

```text
state0 POLL 0us
state1 C1_ACPI 1us
state2 C2_ACPI 127us
state3 C3_ACPI 1048us
```

- 가장 깊은 `C3` 는 깨는 데 **약 1ms** 다. 커널은 "다음 일이 언제 올지"를 짐작해 깊이를 고르는데, 1ms 마다 깨는 일만 있는 코어는 꽤 깊이 잠든다
- 가상 머신 · WSL 에서는 이 폴더가 없거나 다르게 보일 수 있다. 코어가 쉬는 동작을 가상화 쪽이 대신 하기 때문이다

그래서 코어를 떼어 줄 때는 **얼마나 깊이 잠들 수 있는지**도 같이 정한다.

| 방법 | 범위 | 비고 |
|---|---|---|
| `/dev/cpu_dma_latency` 에 µs 값을 쓰고 파일을 열어 둔다 | 기계 전체 | 열어 둔 동안만 듣는다. 실시간 측정 도구 `cyclictest` 도 재는 동안 0 을 걸어 둔다 |
| `/sys/devices/system/cpu/cpuN/power/pm_qos_resume_latency_us` | 코어 하나 | 그 코어만 얕게 잔다 |
| 부팅 옵션 `intel_idle.max_cstate=` · `processor.max_cstate=` · `idle=poll` | 기계 전체 | 고정. `idle=poll` 은 아예 안 잔다(전기 · 열 많이 듦) |

이 실습에서는 기계 전체에 듣는 설정이라 직접 바꾸지 않았다. 위의 `SCHED_IDLE` 일꾼은 원인을 확인하려는 실험일 뿐, 코어 하나를 계속 100% 로 태우는 것이라 실제로 쓸 방법은 아니다.

## 4. 타이머 틱과 nohz_full

다른 작업을 치우고 깊은 잠을 막아도 아직 끼어드는 것이 있다. 커널은 코어마다 정해진 간격으로 **타이머 인터럽트(틱)** 를 걸어서 "지금 도는 작업이 시간을 얼마나 썼나, 바꿔야 하나"를 확인한다. 일하는 코어에 1초 동안 몇 번 오는지 센다. `/proc/interrupts` 의 `LOC` 줄이 코어별 타이머 인터럽트 누계다(컨테이너 안에서도 기계 전체가 보인다).

```bash
loc() { awk -v f=$((C+2)) '$1=="LOC:"{print $f}' /proc/interrupts; }
taskset -c $C stress-ng --cpu 1 --timeout 7s --quiet &
sleep 1; a=$(loc); sleep 5; b=$(loc); echo "코어 $C 타이머 인터럽트 $(( (b-a)/5 ))/초"
wait
```

```text
코어 4 타이머 인터럽트 1000/초
```

이 커널은 1초에 1000번(`CONFIG_HZ=1000`) 틱을 친다. 틱 한 번은 짧지만, 1ms 마다 실시간 작업을 잠깐씩 멈추고 캐시도 흐린다.

`nohz_full` 부팅 옵션으로 지정한 코어는 **돌 작업이 하나뿐일 때** 틱을 끈다([커널 문서 no_hz](https://docs.kernel.org/timers/no_hz.html)). 완전히 0 은 아니고, 문서 말로는 "1초에 한 번쯤" 남는다. 대신 조건이 있다.

- 그 코어에 돌 작업이 **둘 이상**이면 틱이 다시 켜진다. 그래서 2장처럼 다른 작업을 치운 코어에만 의미가 있다
- 틱을 받는 코어(housekeeping)가 적어도 하나는 남아야 한다. 시간 관리 같은 일을 대신 맡는다
- `nohz_full` 코어의 RCU 콜백(커널 안의 뒷정리 일)은 다른 코어로 넘겨진다

지금 기계에 격리 · nohz_full 이 걸려 있는지는 이렇게 본다. 둘 다 빈 줄이면 없는 것이다.

```bash
cat /sys/devices/system/cpu/isolated
cat /sys/devices/system/cpu/nohz_full
```

```text


```

부팅 옵션 `isolcpus=` 는 이런 것들을 한꺼번에 거는 옵션이다([커널 매개변수 문서](https://docs.kernel.org/admin-guide/kernel-parameters.html)). 형식은 `isolcpus=[플래그,...]코어목록` 이다.

| 플래그 | 하는 일 |
|---|---|
| `domain` (기본) | 스케줄러의 부하 분산 · 배치에서 뺀다. affinity 나 cpuset 으로 직접 넣은 작업만 돈다. 부팅 때 걸면 **되돌릴 수 없다** |
| `nohz` | `nohz_full` 과 같다. 틱 끄기 + RCU 콜백 넘기기 |
| `managed_irq` | 커널이 관리하는 장치 인터럽트를 가능한 한 다른 코어로 보낸다(5장) |

문서는 `domain` 에 대해 "돌고 있는 중에 바꿀 수 있는 설정이 필요하면 cpuset 을 쓰라"고 적고 있다. 2장의 방법이고, cgroup v2 cpuset 에는 그 코어들을 부하 분산에서까지 빼는 `cpuset.cpus.partition=isolated` 도 있다. 무엇을 어디까지 해야 하는지는 [CPU Isolation 문서](https://docs.kernel.org/admin-guide/cpu-isolation.html)에 정리되어 있다.

## 5. 인터럽트

마지막은 **장치 인터럽트**와, 다른 코어가 보내는 **IPI**(코어 사이 인터럽트)다. 5초 동안 코어 C 에서 늘어난 인터럽트를 종류별로 센다.

```bash
snap() { awk -v f=$((C+2)) 'NR>1{print $1, $f}' /proc/interrupts; }
snap > /tmp/i1; sleep 5; snap > /tmp/i2
paste /tmp/i1 /tmp/i2 | awk '$4>$2 {print $1, $4-$2}'
```

```text
165: 10
LOC: 8045
RES: 55
CAL: 302
TLB: 112
```

- 숫자 줄(`165:`)은 **장치 인터럽트**다. 번호와 장치는 기계마다 다르다
- `RES`(다시 골라라) · `CAL`(이 함수를 돌려라) · `TLB`(주소 변환 캐시를 비워라)는 **다른 코어가 보낸 IPI** 다. 같은 프로그램의 다른 스레드가 메모리 배치를 바꾸면 `TLB` 가 날아오는 식이다
- `LOC` 는 4장의 타이머 인터럽트다. 쉬는 코어는 틱을 끄지만, 대신 그 코어에 걸린 타이머(잠깐 자는 프로그램의 깨우기 등)마다 따로 깬다. 그래서 일하는 코어의 1000번과 숫자가 다르다(더 많을 수도 있다)

장치 인터럽트가 누구 것이고 어느 코어로 가게 되어 있는지 본다.

```bash
paste /tmp/i1 /tmp/i2 | awk '$4>$2 && $1 ~ /^[0-9]+:$/ {print $1}' | tr -d : | while read n; do
  echo "$n $(grep -E "^ *$n:" /proc/interrupts | awk '{print $NF}') 갈 코어=$(cat /proc/irq/$n/smp_affinity_list)"
done
```

```text
165 nvme0q2 갈 코어=4
```

NVMe 디스크의 큐 하나가 코어 4 로 가게 되어 있다. NVMe 는 코어마다(코어가 많으면 몇 코어마다) 큐를 하나씩 두고, 그 코어에서 낸 입출력의 완료를 그 코어로 알린다. 이런 것을 **커널이 관리하는(managed) 인터럽트**라고 하는데, 문서에 따르면 `/proc/irq/*` 로 옮길 수 없다. `isolcpus=managed_irq` 가 그래서 따로 있다.

- 관리 대상이 아닌 장치 인터럽트는 `/proc/irq/<번호>/smp_affinity_list` 에 코어 목록을 쓰거나, 부팅 옵션 `irqaffinity=` 로 기본값을 정해 다른 코어로 보낸다. `irqbalance` 서비스가 돌고 있으면 다시 옮겨 놓을 수 있으니 같이 설정한다
- 기계 전체에 듣는 설정이라 이 실습에서는 읽기만 했다
- IPI 는 설정으로 막기 어렵다. 실시간 작업과 같은 프로그램의 다른 스레드가 다른 코어에서 메모리를 크게 바꾸지 않게 짜는 것이 방법이다

## 6. 쿠버네티스에서는

CPU 매니저 `static` 이 해 주는 것은 **2장(다른 파드 치우기)** 까지다. 3 ~ 5장(잠의 깊이, 틱, 인터럽트)은 노드 커널의 설정이라 파드 YAML 로는 못 한다. 실시간 파드를 올릴 노드라면 보통 이렇게 나눈다.

- 부팅 옵션으로 실시간 코어에 `nohz_full` · `isolcpus=managed_irq,...` · `irqaffinity=<나머지 코어>`, 그리고 C-state 제한
- kubelet 의 `reservedSystemCPUs` 로 시스템 · 쿠버네티스 데몬이 쓸 코어를 따로 잡아 둔다
- 실시간 파드는 Guaranteed + 정수 CPU 로 CPU 매니저에게 코어를 받고, 안에서 4편의 실시간 우선순위(`SYS_NICE`)를 쓴다

## 7. 치우기

```bash
cd /sys/fs/cgroup
echo "" > lab/b/cpuset.cpus
cat lab/b/cpuset.cpus.effective
rm -f /tmp/i1 /tmp/i2
```

```text
4-7
```

## 8. 정리

| 질문 | 답 |
|---|---|
| affinity mask | 코어 0 = 맨 오른쪽 비트. `8` = 코어 3, `f0` = 코어 4 ~ 7. 컨테이너 cpuset 밖은 못 준다 |
| 보기 · 바꾸기 | `taskset -p` · `taskset -pc 목록 PID` · `/proc/<pid>/status` 의 `Cpus_allowed_list`. 스레드마다, `-a` 로 전부 |
| 남을 치우기 | 그룹의 `cpuset.cpus` 를 좁힌다. 돌던 프로세스도 저절로 옮겨진다(= CPU 매니저 static) |
| 비운 코어가 늦는 이유 | 깊은 절전 상태(C-state). 깨는 데 최대 ~1ms. PM QoS · 부팅 옵션으로 깊이 제한 |
| 틱 | 일하는 코어에 1초 1000번(`HZ=1000`). `nohz_full` 은 작업이 하나일 때 1초 1번쯤으로 줄인다 |
| `isolcpus=` | `domain`(부하 분산에서 빼기, 되돌릴 수 없음) · `nohz` · `managed_irq`. 바꿀 수 있어야 하면 cpuset |
| 인터럽트 | `/proc/interrupts` 로 코어별로 본다. 장치는 `smp_affinity_list` · `irqaffinity=`, managed 는 `isolcpus=managed_irq` |

여기까지는 "실시간 작업이 늦지 않게 주변을 치우는" 이야기였다. [다음 편]({% post_url 2026-12-28-linux-res-preempt-rt %})은 커널 자체를 바꾸는 **PREEMPT_RT** 다. 인터럽트 처리가 우선순위 50 짜리 스레드가 되고, 4편의 5% 안전장치를 끄면 무슨 일이 생기는지 본다.

{% include series.html %}
