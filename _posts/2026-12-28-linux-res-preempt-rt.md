---
title: "리눅스 자원 · 스케줄링 6 — PREEMPT_RT 커널: IRQ 스레드 · sched_rt_runtime_us · RCU stall"
date: 2026-12-28 13:50:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, preempt-rt, realtime, irq-thread, rcu, sched-fifo, nohz-full, qemu]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 6
image:
  path: /assets/img/posts/linux-res-preempt-rt.svg
  alt: PREEMPT_RT 커널의 실시간 우선순위 사다리. 99 에 migration, 50 에 인터럽트 스레드, 1 에 ktimers · rcuc · rcu_preempt 같은 커널 스레드가 있다. 사용자 실시간 작업을 50 에 두면 같은 코어의 인터럽트 처리를 막고, 1 이상에서 오래 바쁘게 돌면 rcuc 가 굶어 RCU stall 이 난다
---

[4편]({% post_url 2026-12-28-linux-res-sched-fifo %})의 실시간 우선순위와 [5편]({% post_url 2026-12-28-linux-res-cpu-isolation %})의 코어 떼어 주기는 보통 커널에서도 된다. 그래도 남는 지연이 있다. 커널 안의 일부 코드(인터럽트 처리, 스핀락으로 잠근 구간)는 **실시간 작업도 끼어들 수 없기** 때문이다.

**PREEMPT_RT** 는 이 구간을 거의 없앤 커널 설정이다. 오래 별도 패치로 있다가 리눅스 6.12 에 본선으로 들어왔다. 바뀌는 것은 크게 셋이다.

- 인터럽트 처리 대부분이 **스레드**가 된다(`irq/번호-이름`, FIFO 50). 그래서 스케줄러가 순서를 정할 수 있다
- 스핀락 대부분이 잠들 수 있는 락으로 바뀐다. 락을 잡은 채로도 더 높은 작업에 밀려날 수 있다
- 타이머 · softirq · RCU 뒷정리 같은 커널 일도 **우선순위 1 짜리 커널 스레드**에서 돈다

마지막 두 줄이 이번 편의 함정이다. 커널 일이 스레드가 됐다는 것은, **사용자 실시간 작업이 그 스레드를 굶길 수도 있다**는 뜻이다.

이번 편에서 볼 것:

- RT 커널의 실시간 스레드 지도(누가 몇 번 우선순위에 있나)
- 사용자 작업을 인터럽트 스레드와 **같은 50** 에 두면 생기는 일
- `sched_rt_runtime_us=-1` 의 뜻과, 요즘 커널에서 실제로 바뀌는 것
- 우선순위 1 짜리 바쁜 루프 하나로 **RCU stall** 을 만들고, `nohz_full` 로 피하기

> 이번 편은 커널 자체를 바꿔야 해서 1 ~ 5편의 컨테이너(호스트 커널을 같이 씀)로는 안 된다. 컨테이너 안에서 **작은 가상 머신**을 띄워 데비안의 RT 커널로 부팅한다. 아래 출력은 그렇게 띄운 VM(코어 2개, 리눅스 6.12 RT)에서 실제로 친 결과다. 일부러 커널을 굶기는 실험이 있어서 VM 이 안전하기도 하다.
{: .prompt-info }

![PREEMPT_RT 커널의 실시간 우선순위 사다리](/assets/img/posts/linux-res-preempt-rt.svg){: w="960" h="540" }
_사용자 실시간 작업은 커널 스레드들 사이 어디에 둘지 정해야 한다_

## 0. 실습 환경: RT 커널 VM

### 컨테이너 만들기

KVM(하드웨어 가상화)이 되는 리눅스가 필요하다. `/dev/kvm` 이 있으면 된다. WSL2 에서도 보통 있다.

```bash
ls -l /dev/kvm
```

```text
crw-rw---- 1 root kvm 10, 232 Dec 14 10:22 /dev/kvm
```

VM 을 띄울 데비안 컨테이너를 만든다. `--device /dev/kvm` 으로 KVM 만 넘겨준다.

```bash
docker run -it --name rtlab --hostname rtlab --device /dev/kvm debian:trixie bash
```

이제부터 0장 끝까지는 `rtlab` 컨테이너 안이다. VM 프로그램(QEMU)과, VM 안에 넣을 작은 도구들을 깐다.

```bash
apt update && apt install -y qemu-system-x86 busybox-static procps util-linux gcc libc6-dev cpio xz-utils
```

### RT 커널 받기

데비안에는 RT 커널 패키지(`linux-image-rt-amd64`)가 있다. 이것은 "지금 최신 RT 커널"을 가리키는 이름표라서, 실제 커널 패키지 이름을 알아낸 뒤 받는다. 설치는 하지 않고 풀기만 한다.

```bash
mkdir -p /lab/k && cd /lab/k
V=$(apt-cache depends linux-image-rt-amd64 | awk '/Depends: linux-image/{print $2}')
echo $V
apt-get download $V
dpkg -x $V*.deb root
ls root/boot
```

```text
linux-image-6.12.122+deb13-rt-amd64
config-6.12.122+deb13-rt-amd64
System.map-6.12.122+deb13-rt-amd64
vmlinuz-6.12.122+deb13-rt-amd64
```

`apt-get download` 이 "unsandboxed as root" 경고를 낼 수 있는데 무시해도 된다. 커널 설정 파일에서 RT 인지 확인한다.

```bash
grep -E '^CONFIG_(PREEMPT_RT|HZ|RCU_BOOST|RCU_CPU_STALL_TIMEOUT)=' root/boot/config-*
```

```text
CONFIG_PREEMPT_RT=y
CONFIG_RCU_BOOST=y
CONFIG_HZ=250
CONFIG_RCU_CPU_STALL_TIMEOUT=21
```

뒤의 둘은 5장에서 다시 나온다.

### VM 안에 넣을 것 만들기

VM 은 디스크 없이 **initramfs**(부팅할 때 메모리에 통째로 올리는 작은 파일 시스템) 하나로 띄운다. 안에는 busybox(작은 명령 모음), `ps` · `chrt` · `taskset`, 그리고 실험 프로그램 둘을 넣는다.

첫째는 [4편 0장]({% post_url 2026-12-28-linux-res-sched-fifo %}#0-준비)의 `spin.c` 다. 그대로 `/lab/spin.c` 로 저장한다. 둘째는 디스크를 캐시 없이 4KB 씩 읽으며 한 번 읽는 데 걸린 시간을 재는 `rd` 다. 디스크 읽기는 끝날 때 **인터럽트**로 알려 오므로, 인터럽트 처리가 늦어지면 이 시간이 늘어난다. `/lab/rd.c` 로 저장한다.

```c
// rd.c: 디스크를 4KB 씩 n 번 직접 읽고(O_DIRECT, 캐시 없이), 한 번 읽는 데 걸린 시간의 평균 · 최대를 찍는다
// 사용법: ./rd 장치 횟수 [먼저_쉴_초]
//   먼저_쉴_초: 장치를 열고 한 번 읽어 둔 뒤 그만큼 쉬었다가 재기 시작한다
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

int main(int argc, char **argv) {
    int n = atoi(argv[2]);
    double wait = argc > 3 ? atof(argv[3]) : 0;
    int fd = open(argv[1], O_RDONLY | O_DIRECT);
    if (fd < 0) { perror("open"); return 1; }
    void *buf;
    posix_memalign(&buf, 4096, 4096);
    pread(fd, buf, 4096, 0);                       /* 한 번 읽어 둔다 */
    if (wait > 0) usleep((useconds_t)(wait * 1e6));
    double sum = 0, max = 0, start = now();
    for (int i = 0; i < n; i++) {
        double t0 = now();
        if (pread(fd, buf, 4096, (off_t)(i % 1000) * 4096) != 4096) { perror("pread"); return 1; }
        double d = (now() - t0) * 1e6;
        sum += d;
        if (d > max) max = d;
    }
    printf("읽기 %d번: 평균 %.0f us, 최대 %.0f us, 모두 %.2fs\n", n, sum / n, max, now() - start);
    return 0;
}
```

initramfs 를 만드는 스크립트다. `/lab/build.sh` 로 저장한다.

```bash
#!/bin/bash
# /lab 에서 VM 용 커널 · initramfs · 디스크를 준비한다
set -e
cd /lab
K=/lab/k/root; V=$(ls $K/usr/lib/modules)
cp $K/boot/vmlinuz-$V /lab/vmlinuz
rm -rf ir && mkdir -p ir/{bin,proc,sys,dev,tmp,etc,usr/bin}
# busybox: 셸과 기본 명령
cp /bin/busybox ir/bin/
for a in sh mount cat grep awk sed sleep date dmesg insmod poweroff ls echo head tail wc cut setsid cttyhack uname; do ln -s busybox ir/bin/$a; done
# ps · chrt · taskset 과 그것들이 쓰는 라이브러리
for b in /usr/bin/ps /usr/bin/chrt /usr/bin/taskset; do
  cp $b ir/usr/bin/
  for l in $(ldd $b | grep -o '/[^ ]*'); do mkdir -p ir$(dirname $l); cp -L $l ir$l; done
done
# 가상 디스크 드라이버(이 커널에서는 모듈이다)
M=$(find $K/usr/lib/modules -name 'virtio_blk.ko*'); cp $M ir/
if [ -f ir/virtio_blk.ko.xz ]; then xz -d ir/virtio_blk.ko.xz; fi
# 실험 프로그램(정적 링크라 라이브러리 없이 돈다)
gcc -O2 -static -o ir/spin spin.c
gcc -O2 -static -o ir/rd rd.c
# busybox 셸은 ps · chrt · taskset 을 자기 것으로 먼저 찾아서, 진짜 것을 쓰게 별칭을 둔다
cat > ir/etc/profile <<'P'
export PATH=/usr/bin:/bin
alias ps=/usr/bin/ps chrt=/usr/bin/chrt taskset=/usr/bin/taskset
P
# 부팅하면 처음 도는 스크립트
cat > ir/init <<'P'
#!/bin/sh
export PATH=/usr/bin:/bin
mount -t proc proc /proc
mount -t sysfs sysfs /sys
mount -t devtmpfs devtmpfs /dev
mount -t debugfs debugfs /sys/kernel/debug
mount -t tmpfs tmpfs /tmp
insmod /virtio_blk.ko
exec setsid cttyhack sh -l
P
chmod +x ir/init
(cd ir && find . | cpio -o -H newc 2>/dev/null | gzip -1 > /lab/initrd.gz)
# 읽기 실험용 64MB 가상 디스크
[ -f /lab/disk.img ] || dd if=/dev/urandom of=/lab/disk.img bs=1M count=64 status=none
ls -l /lab/vmlinuz /lab/initrd.gz /lab/disk.img
```

```bash
bash /lab/build.sh
```

```text
-rw-r--r-- 1 root root 67108864 Dec 28 07:58 /lab/disk.img
-rw-r--r-- 1 root root  4645226 Dec 28 07:58 /lab/initrd.gz
-rw-r--r-- 1 root root 12146624 Dec 28 07:58 /lab/vmlinuz
```

### VM 띄우기

코어 2개, 메모리 768MB, 화면 없이(`-nographic`) 띄운다. 커널 메시지와 셸이 지금 터미널에 바로 나온다.

```bash
cd /lab
qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 768 \
  -kernel vmlinuz -initrd initrd.gz \
  -append "console=ttyS0 loglevel=4" \
  -drive file=disk.img,format=raw,if=virtio,cache=none \
  -nographic -no-reboot -nic none
```

몇 초 뒤 `~ #` 프롬프트가 나오면 VM 안이다. **1 ~ 5장의 명령은 모두 이 VM 안에서 친다.** 끝낼 때는 `poweroff -f` 다.

## 1. RT 커널 확인과 실시간 스레드 지도

```bash
uname -r
cat /sys/kernel/realtime
ps -eLo pid,cls,rtprio,psr,comm --sort=-rtprio | awk '$2!="TS"'
```

```text
6.12.122+deb13-rt-amd64
1
  PID CLS RTPRIO PSR COMMAND
   25  FF     99   0 migration/0
   32  FF     99   1 migration/1
   27  FF     50   0 idle_inject/0
   30  FF     50   1 idle_inject/1
   53  FF     50   1 irq/9-acpi
   74  FF     50   0 irq/12-i8042
   75  FF     50   1 irq/1-i8042
   76  FF     50   0 irq/8-rtc0
  150  FF     50   1 irq/4-ttyS0
  158  FF     50   0 irq/24-virtio0-config
  159  FF     50   0 irq/25-virtio0-req.0
  160  FF     50   1 irq/26-virtio0-req.1
   19  FF      1   0 ktimers/0
   20  FF      1   0 rcu_preempt
   21  FF      1   0 rcub/0
   23  FF      1   0 rcuc/0
   26  FF      1   0 irq_work/0
   31  FF      1   1 irq_work/1
   33  FF      1   1 rcuc/1
   34  FF      1   1 ktimers/1
```

`/sys/kernel/realtime` 이 1 이면 RT 커널이다. 보통 작업(`TS`)을 빼고 실시간 정책인 스레드만 남기면 지도가 이렇다.

| 우선순위 | 스레드 | 하는 일 |
|---|---|---|
| 99 | `migration/N` | 작업을 다른 코어로 옮기는 일. 사실상 무엇보다 앞이다 |
| **50** | `irq/번호-이름` | **장치 인터럽트 처리.** 보통 커널에서는 인터럽트 문맥에서 바로 돌던 것이 스레드가 됐다 |
| 50 | `idle_inject/N` | 과열 · 전력 제한 때 일부러 쉬게 하는 일 |
| **1** | `ktimers/N` | 타이머 처리(보통 커널의 timer softirq) |
| **1** | `rcuc/N` | 그 코어의 RCU 처리(5장) |
| 1 | `rcu_preempt` · `rcub/N` | RCU 의 전체 진행 · 우선순위 올려 주기 |
| 1 | `irq_work/N` | 인터럽트 문맥에서 미뤄 둔 작은 일 |

사용자 실시간 작업은 이 사다리 어딘가에 끼어 들어간다. 50 보다 높이면 인터럽트 처리보다 앞서고, 1 이상이면 이미 타이머 · RCU 스레드와 다툰다. 둘 다 아래에서 직접 본다.

## 2. 인터럽트 스레드와 같은 50 에 두면

VM 의 가상 디스크(`virtio0`)는 큐가 코어마다 하나씩 있고, 큐마다 인터럽트가 따로 있다. 어느 인터럽트가 어느 코어로 가는지 본다.

```bash
for n in $(awk '/virtio0-req/{sub(":","",$1); print $1}' /proc/interrupts); do echo "IRQ $n $(awk -v n=$n: '$1==n{print $NF}' /proc/interrupts) → 코어 $(cat /proc/irq/$n/smp_affinity_list)"; done
ps -eLo pid,cls,rtprio,psr,comm | grep virtio0-req
```

```text
IRQ 25 virtio0-req.0 → 코어 0
IRQ 26 virtio0-req.1 → 코어 1
  159  FF     50   0 irq/25-virtio0-req.0
  160  FF     50   1 irq/26-virtio0-req.1
```

코어 1 에서 낸 읽기는 큐 1 로 가고, 끝났다는 인터럽트는 코어 1 로 오며, 그 처리는 코어 1 에 있는 스레드 `irq/26-virtio0-req.1`(FIFO 50)이 한다.

실험은 이렇다. 코어 1 에서 `rd` 를 FIFO **60** 으로 돌린다(1초 쉬었다가 200번 읽기). 쉬는 사이(0.5초)에 같은 코어 1 에 바쁜 루프 `spin`(3초)을 FIFO **49 · 50 · 51** 로 하나씩 띄운다. 먼저 방해꾼 없이 한 번 잰다.

```bash
chrt -f 60 taskset -c 1 /rd /dev/vda 200 1
for H in 49 50 51; do
  echo "== 방해꾼 FIFO $H"
  chrt -f 60 taskset -c 1 /rd /dev/vda 200 1 &
  sleep 0.5
  chrt -f $H taskset -c 1 /spin 3 hog 0 >/dev/null &
  wait
done
```

```text
읽기 200번: 평균 27 us, 최대 857 us, 모두 0.01s
== 방해꾼 FIFO 49
읽기 200번: 평균 71 us, 최대 9794 us, 모두 0.01s
== 방해꾼 FIFO 50
읽기 200번: 평균 12530 us, 최대 2500389 us, 모두 2.51s
== 방해꾼 FIFO 51
읽기 200번: 평균 12577 us, 최대 2500988 us, 모두 2.52s
```

- **49**: 방해꾼이 있어도 200번이 0.01초에 끝났다. 인터럽트 스레드(50)가 방해꾼(49)을 밀어내고 바로 처리했다
- **50**: 읽기 하나가 **2.5초** 걸렸다. 방해꾼이 끝날 때까지다. 같은 우선순위 FIFO 는 먼저 온 쪽이 비킬 때까지 못 돈다([4편 4장]({% post_url 2026-12-28-linux-res-sched-fifo %}#4-같은-우선순위-fifo-는-먼저-온-순서-rr-은-번갈아)). 인터럽트 스레드가 방해꾼 뒤에 줄을 섰다
- **51**: 당연히 막혔다
- `rd` 자신은 60 이라 방해꾼을 밀어내고 돌았지만 소용없다. 읽기를 끝내 줄 인터럽트 스레드가 못 돌았기 때문이다

여기서 나오는 규칙:

- **사용자 실시간 작업은 보통 50 아래(예: 2 ~ 49)에 둔다.** 50 이상에 두려면 같은 코어의 어떤 인터럽트를 막게 되는지 알고 있어야 한다
- 내 작업이 기다리는 인터럽트(예: 제어 루프가 쓰는 네트워크 카드)가 있으면 **그 인터럽트 스레드만** 내 작업보다 높게 올린다. `chrt -f -p 우선순위 <irq 스레드 PID>` 다. 인터럽트 스레드는 그 인터럽트의 코어(`smp_affinity_list`)에서 돈다

## 3. sched_rt_runtime_us=-1 의 뜻

4편 2장에서 실시간 작업이 폭주해도 보통 작업에 1초에 50ms 가 남는 것을 봤다. 실시간 쪽 설정 두 개와 보통 쪽 몫(fair server)을 본다.

```bash
cat /proc/sys/kernel/sched_rt_runtime_us /proc/sys/kernel/sched_rt_period_us
cat /sys/kernel/debug/sched/fair_server/cpu1/runtime /sys/kernel/debug/sched/fair_server/cpu1/period
```

```text
950000
1000000
50000000
1000000000
```

- `sched_rt_runtime_us` / `sched_rt_period_us` = 1초 중 0.95초까지만 실시간 작업에. [커널 문서](https://docs.kernel.org/scheduler/sched-rt-group.html)에 `-1` 은 "runtime == period, 즉 제한 없음"이라고 되어 있다
- fair server = 보통 작업이 기다릴 때 1초 중 50ms 를 보통 작업에

코어 1 에 보통 작업 하나(`spin` 3초)를 먼저 띄우고, 0.2초 뒤 같은 코어에 FIFO 10 `spin`(3초)을 띄우는 함수를 만들어 세 번 잰다.

```bash
pair() { T=$(date +%s); taskset -c 1 /spin 3 보통 $T & sleep 0.2; chrt -f 10 taskset -c 1 /spin 3 실시간 $T; wait; }
pair
```

```text
보통 시작  0.10s (CPU 1)
실시간 시작  0.31s (CPU 1)
보통 끝    3.26s (실제로 돈 시간 0.31s)
실시간 끝    3.31s (실제로 돈 시간 2.90s)
```

보통 작업은 혼자 돈 0.2초에, 실시간과 다툰 3초 동안 0.1초 남짓을 더 받았다. 이제 `-1` 로 바꾼다.

```bash
echo -1 > /proc/sys/kernel/sched_rt_runtime_us
pair
```

```text
보통 시작  0.31s (CPU 1)
실시간 시작  0.51s (CPU 1)
보통 끝    3.46s (실제로 돈 시간 0.31s)
실시간 끝    3.51s (실제로 돈 시간 2.89s)
```

**달라진 것이 없다.** 6.12 부터는 보통 작업의 몫을 fair server 가 따로 챙기기 때문이다. 문서에도 "fair dl_server 몫을 지키려면 비율이 0.05 보다 커야 한다"는 말이 함께 있다. 보통 작업을 정말 굶기려면 fair server 를 0 으로 해야 한다.

```bash
echo 0 > /sys/kernel/debug/sched/fair_server/cpu1/runtime
pair
echo 50000000 > /sys/kernel/debug/sched/fair_server/cpu1/runtime
echo 950000 > /proc/sys/kernel/sched_rt_runtime_us
```

```text
보통 시작  0.51s (CPU 1)
실시간 시작  0.71s (CPU 1)
실시간 끝    3.71s (실제로 돈 시간 3.00s)
보통 끝    3.71s (실제로 돈 시간 0.20s)
```

보통 작업은 혼자 돈 0.2초 말고는 **한 번도** 못 돌았다. 마지막 두 줄로 원래 값으로 돌려놓았다.

정리하면 이렇다.

- 예전 커널(6.12 전)에서 `-1` 은 "실시간 작업이 폭주하면 그 코어의 보통 작업(커널 일꾼 kworker 등 포함)이 영영 못 돈다"는 뜻이었다. 그래서 위험하다고들 했다
- 6.12 부터는 `-1` 만으로는 보통 작업이 굶지 않는다. 대신 fair server 를 건드리면 같은 위험이 생긴다
- 그리고 둘 다 **실시간 커널 스레드는 지켜 주지 않는다.** 1장의 `ktimers` · `rcuc` 는 우선순위 1 짜리 실시간 작업이라 fair server 몫을 못 쓴다. 이것이 다음 장이다

## 4. 우선순위 1 이라도 오래 돌면: RCU stall

**RCU** 는 커널이 "읽는 쪽은 락 없이 빠르게, 지우는 쪽은 모든 코어가 한 번씩 쉬어 갈 때까지 기다렸다가" 하는 장치다. 각 코어가 "나 한 번 쉬어 갔다(quiescent state)"를 알려야 지우기가 진행된다. RT 커널에서는 이 알림과 뒷정리를 코어마다 있는 `rcuc/N` 스레드(FIFO 1)가 한다. 이 우선순위는 부팅 옵션 `rcutree.kthread_prio` 로 정하고, 기본이 1 이다. RCU 가 "이 코어가 오래 소식이 없다"고 경고하기까지의 시간도 본다.

```bash
cat /sys/module/rcutree/parameters/kthread_prio /sys/module/rcupdate/parameters/rcu_cpu_stall_timeout
```

```text
1
21
```

설정은 **기본값 그대로**(0.95초 · fair server 50ms) 두고, 코어 1 에서 FIFO **1** 바쁜 루프를 30초 돌린다. 21초쯤 지나면 콘솔에 커널 경고가 찍힌다. 끝나면 `dmesg` 로 다시 본다.

```bash
chrt -f 1 taskset -c 1 /spin 30 hog 0 >/dev/null &
sleep 32
dmesg | grep -A2 "stall on CPU"
```

```text
[   42.341122] rcu: INFO: rcu_preempt self-detected stall on CPU
[   42.341637] rcu: 	1-....: (1 GPs behind) idle=658c/1/0x4000000000000000 softirq=0/0 fqs=2624 rcuc=5250 jiffies(starved)
[   42.342580] rcu: 	(t=5250 jiffies g=-999 q=81 ncpus=2)
```

- `self-detected stall on CPU` / `1-....`: 코어 1 이 오래 "쉬어 갔다"를 알리지 못했다
- `t=5250 jiffies`: 5250 틱 = 21초(`HZ=250`). 0장의 `RCU_CPU_STALL_TIMEOUT=21` 이다
- **`rcuc=5250 jiffies(starved)`**: 코어 1 의 `rcuc` 스레드가 21초 동안 한 번도 못 돌았다. 같은 FIFO 1 인 방해꾼이 먼저 와서 비키지 않았기 때문이다. 4편의 "같은 우선순위는 먼저 온 순서"가 그대로 커널 스레드에 일어난 것이다
- fair server 의 50ms 는 보통 작업 몫이라 `rcuc` 에게는 소용이 없다

[RCU stall 문서](https://docs.kernel.org/RCU/stallwarn.html)는 원인 목록에 "RT 커널에서 RCU 스레드보다 높은 우선순위로 CPU 를 붙잡는 실시간 작업"을 적고, 그대로 두면 RCU 뒷정리가 영영 안 돼서 **결국 메모리가 바닥나 멈춘다**고 쓴다. 경고는 고장의 시작일 뿐이다.

## 5. 피하는 법: nohz_full

실시간 작업이 바쁜 루프로 코어를 붙잡아야 하는 경우(폴링하는 제어 루프 · 패킷 처리)가 있다. 그 코어를 [5편 4장]({% post_url 2026-12-28-linux-res-cpu-isolation %}#4-타이머-틱과-nohz_full)의 `nohz_full` 로 지정하면, 그 코어의 RCU 뒷정리가 다른 코어로 넘어가고 사용자 공간에서만 도는 동안은 "쉬어 가는 중"으로 쳐 준다.

`poweroff -f` 로 VM 을 끄고, 부팅 옵션에 `nohz_full=1` 을 더해 다시 띄운다(컨테이너 안에서).

```bash
cd /lab
qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 768 \
  -kernel vmlinuz -initrd initrd.gz \
  -append "console=ttyS0 loglevel=4 nohz_full=1" \
  -drive file=disk.img,format=raw,if=virtio,cache=none \
  -nographic -no-reboot -nic none
```

VM 안에서 4장과 똑같이 30초 돌리고, 경고 줄 수를 센다.

```bash
cat /sys/devices/system/cpu/nohz_full
chrt -f 1 taskset -c 1 /spin 30 hog 0 >/dev/null &
sleep 32
dmesg | grep -c "stall on CPU"
```

```text
1
0
```

코어 1 이 `nohz_full` 이 됐고, 같은 30초 바쁜 루프에서 **경고가 0 줄**이다.

그 코어의 타이머 틱도 세 본다. 5편과 같은 방법으로 4초 동안 센다.

```bash
loc1() { awk '$1=="LOC:"{print $3}' /proc/interrupts; }
rate() { a=$(loc1); sleep 4; b=$(loc1); echo "$1: 코어 1 타이머 인터럽트 $(( (b-a)/4 ))/초"; }
rate 쉴때
taskset -c 1 /spin 6 x 0 >/dev/null & sleep 1; rate 보통작업; wait
chrt -f 1 taskset -c 1 /spin 6 x 0 >/dev/null & sleep 1; rate 실시간작업; wait
```

```text
쉴때: 코어 1 타이머 인터럽트 1/초
보통작업: 코어 1 타이머 인터럽트 3/초
실시간작업: 코어 1 타이머 인터럽트 254/초
```

- 보통 작업 하나가 돌 때는 1초에 3번으로, 5편의 "1초에 한 번쯤"에 가깝게 틱이 꺼졌다
- **실시간 작업이 돌 때는 틱이 꺼지지 않았다**(254/초 ≈ `HZ=250`). 이 커널 · 설정에서는 그랬다는 측정 결과다. 그래도 4장의 RCU stall 은 사라졌다. 틱이 남는 것과 RCU 가 그 코어를 기다리지 않는 것은 별개라서다
- 틱까지 없애야 하는 일이라면 커널 버전과 설정을 바꿔 가며 이렇게 직접 세 봐야 한다

다른 방법으로는 `rcutree.kthread_prio` 로 RCU 스레드 우선순위를 내 작업보다 높이거나, 무엇보다 **실시간 작업이 주기마다 잠들게**(바쁜 루프 대신 `clock_nanosleep` 등) 짜는 것이 있다. 4편의 `lat` 처럼 1ms 마다 잠드는 작업은 아무리 높은 우선순위여도 이런 일을 만들지 않는다.

## 6. 치우기

VM 안에서 `poweroff -f` 로 끄고, 컨테이너에서 `exit` 한다. 컨테이너를 지우려면 바깥에서:

```bash
docker rm -f rtlab
```

## 7. 정리

| 질문 | 답 |
|---|---|
| PREEMPT_RT | 6.12 부터 본선. 인터럽트 · 타이머 · RCU 일을 스레드로 돌려 거의 모든 곳에서 밀어낼 수 있게 한 커널 |
| 확인 | `/sys/kernel/realtime` = 1, `ps -eLo pid,cls,rtprio,comm` 로 스레드 지도 |
| 우선순위 지도 | 99 `migration` / 50 `irq/*` / 1 `ktimers` · `rcuc` · `rcu_preempt` |
| 같은 50 | 같은 코어의 인터럽트 스레드가 내 작업 뒤에 줄 선다. 디스크 읽기 하나가 2.5초 걸렸다. 사용자 작업은 보통 50 아래 |
| `sched_rt_runtime_us=-1` | 실시간 몫 제한을 없앤다. 6.12 부터는 fair server 가 보통 작업 50ms 를 따로 지켜서 이것만으로는 안 굶는다 |
| RCU stall | FIFO 1 이라도 바쁜 루프로 21초 넘게 코어를 붙잡으면 `rcuc` 가 굶어 경고, 오래 가면 메모리 부족으로 멈춤 |
| 피하기 | 주기마다 잠들기, 바쁜 루프 코어는 `nohz_full`, 또는 `rcutree.kthread_prio` 올리기 |

[다음 편]({% post_url 2026-12-28-linux-res-run-delay %})은 지금까지 "늦는다"를 재던 두 가지 눈금, 스레드 하나의 **run_delay**(`/proc/<pid>/schedstat`)와 그룹의 **PSI**(1편)를 나란히 놓고 무엇이 다른지 본다.

{% include series.html %}
