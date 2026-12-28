---
title: "리눅스 자원 · 스케줄링 3 — nice 와 cpu.weight 는 왜 다르게 듣나: 가중치 1~4 인 작은 파드"
date: 2026-12-28 13:20:00 +0900
categories: [운영체제, 자원 · 스케줄링]
tags: [linux, nice, cpu-weight, cgroup, scheduler, kubernetes, requests]
toc: true
series: 리눅스 자원 · 스케줄링
series_order: 3
image:
  path: /assets/img/posts/linux-res-nice-weight.svg
  alt: CPU 몫은 위에서부터 나눈다. 먼저 그룹 lab/a 와 lab/b 가 cpu.weight 100 대 100 으로 반씩 나누고, 그다음 각 그룹 안에서 nice 로 바뀐 가중치끼리 나눈다. 그래서 nice 19 인 프로세스도 다른 그룹에 있으면 50% 를 받는다
---

`nice` 는 리눅스에서 가장 오래된 "이 프로그램은 덜 중요하다" 표시다. 그런데 컨테이너 시대에는 `nice 19` 를 줘도 그 프로그램이 CPU 를 반이나 가져가는 일이 생긴다. 반대로 쿠버네티스 파드는 `requests.cpu: 100m` 하나로 **가중치 4** 를 받고, 이 4 가 다툴 때 받는 몫을 정한다.

둘 다 같은 장치(스케줄러의 **가중치**) 위에 있는데 왜 다르게 듣는지, 이번 편에서 손으로 확인한다.

- `nice` 값이 가중치로 바뀌는 표
- 같은 그룹 안에서는 `nice` 가 듣고, **다른 그룹끼리는 안 듣는다**
- 그룹끼리는 `cpu.weight` 가 정한다. 프로세스 수는 상관없다
- `nice` 는 **스레드마다** 따로다(`renice PID` 의 함정)
- 쿠버네티스 `requests.cpu` → `cpu.weight` 변환, 그리고 작은 파드의 가중치

> 1 · 2편의 실습 컨테이너 `oslab` 을 그대로 쓴다. 아래 출력은 같은 환경(코어 4개, 리눅스 7.0)에서 실제로 친 결과다.
{: .prompt-info }

![CPU 몫을 위에서부터 나누는 모습](/assets/img/posts/linux-res-nice-weight.svg){: w="960" h="520" }
_먼저 그룹끼리 cpu.weight 로 나누고, 그다음 그룹 안에서 nice 로 나눈다_

## 0. 준비

[2편]({% post_url 2026-12-28-linux-res-cgroup %})에 이어서 하고 있으면 그대로 넘어간다. 컨테이너를 다시 시작했다면 2편 0장을 치고, 아래로 `lab/a` · `lab/b` 를 다시 만든다.

```bash
cd /sys/fs/cgroup
echo "+cpu +memory" > lab/cgroup.subtree_control
mkdir -p lab/a lab/b
```

이번 편은 **코어 하나**에 일을 몰아서 다툼을 만든다. 코어가 넷이면 일꾼 둘이 각자 코어를 차지해서 다투지 않기 때문이다. 컨테이너가 쓸 수 있는 첫 코어 번호를 `C` 에 넣어 둔다.

```bash
C=$(cut -d- -f1 /sys/fs/cgroup/cpuset.cpus.effective)
echo $C
```

```text
4
```

`--cpuset-cpus 0-3` 으로 띄웠다면 `0` 이 나온다. 아래 명령은 모두 `taskset -c $C`(이 코어에서만 돌아라)를 붙여 쓴다. 셸을 새로 열면 `C` 를 다시 넣는다.

## 1. nice 는 가중치로 바뀐다

`nice` 는 -20(가장 앞) ~ 19(가장 뒤) 사이 값이다. 리눅스의 보통 스케줄러는 이 값을 그대로 쓰지 않고 **가중치(weight)** 로 바꾼 뒤, 다투는 작업끼리 **가중치 비율대로** CPU 를 나눈다. [man 7 sched](https://man7.org/linux/man-pages/man7/sched.7.html) 에는 "nice 가 1 차이 나면 1.25배"라고 적혀 있다.

커널이 매긴 가중치는 `/proc/<pid>/sched` 의 `se.load.weight` 에서 볼 수 있다. `nice -n 값 명령` 은 명령을 그 nice 로 띄운다. 띄운 `grep` 이 자기 자신(`/proc/self`)의 가중치를 읽게 했다.

```bash
for n in -20 -10 -5 0 1 5 10 19; do printf "%4s " $n; nice -n $n grep -E '^se.load.weight' /proc/self/sched; done
```

```text
 -20 se.load.weight                               :             90891264
 -10 se.load.weight                               :              9777152
  -5 se.load.weight                               :              3195904
   0 se.load.weight                               :              1048576
   1 se.load.weight                               :               839680
   5 se.load.weight                               :               343040
  10 se.load.weight                               :               112640
  19 se.load.weight                               :                15360
```

64비트 커널은 계산 정밀도를 위해 1024 를 한 번 더 곱해 둔다. 1024 로 나누면 이렇다.

| nice | -20 | -10 | -5 | **0** | 1 | 5 | 10 | 19 |
|---|---|---|---|---|---|---|---|---|
| 가중치 | 88761 | 9548 | 3121 | **1024** | 820 | 335 | 110 | 15 |

nice 0 이 1024 이고, 한 칸 내려갈 때마다 약 1.25 로 나뉜다. nice 0 과 nice 10 이 다투면 1024 : 110 이니 약 **90 : 10** 이 된다. 이 표는 커널 소스의 `sched_prio_to_weight` 배열 그대로다.

> nice -20 처럼 0 보다 작게 주는 것은 root 만 된다. 실습 컨테이너는 root 라서 된다.
{: .prompt-tip }

## 2. 같은 그룹 안: nice 가 듣는다

`lab/a` 한 그룹에 일꾼 둘을 같은 코어에서 돌린다. 하나는 nice 0, 하나는 nice 10 이다.

```bash
cd /sys/fs/cgroup
incg lab/a taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
incg lab/a taskset -c $C nice -n 10 stress-ng --cpu 1 --timeout 20s --quiet &
sleep 15
ps -o pid,ni,psr,pcpu,comm -C stress-ng-cpu
wait
```

```text
    PID  NI PSR %CPU COMMAND
   3600   0   4 90.1 stress-ng-cpu
   3601  10   4  9.6 stress-ng-cpu
```

- `NI` 가 nice, `PSR` 이 돌던 코어다. 둘 다 코어 4 에 있다
- 1024 : 110 의 계산대로 **90 : 10** 으로 나뉘었다
- `%CPU` 는 프로세스가 생긴 뒤 지금까지의 평균이다. 둘이 함께 시작해서 같이 다퉜으니 그대로 몫으로 읽어도 된다

## 3. 다른 그룹끼리: nice 가 안 듣는다

이번엔 nice 0 일꾼을 `lab/a` 에, nice **19** 일꾼을 `lab/b` 에 둔다. 두 그룹의 `cpu.weight` 는 둘 다 기본값 100 이다.

```bash
incg lab/a taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
incg lab/b taskset -c $C nice -n 19 stress-ng --cpu 1 --timeout 20s --quiet &
sleep 15
ps -o pid,ni,psr,pcpu,cgroup:20,comm -C stress-ng-cpu
wait
```

```text
    PID  NI PSR %CPU CGROUP               COMMAND
   3606  19   4 49.8 0::/lab/b            stress-ng-cpu
   3607   0   4 49.9 0::/lab/a            stress-ng-cpu
```

**nice 19 인데 반을 가져갔다.** 스케줄러는 CPU 를 **위에서부터** 나누기 때문이다.

1. 먼저 같은 부모 아래 그룹끼리 `cpu.weight` 로 나눈다. `lab/a` 100, `lab/b` 100 이니 반반이다
2. 그다음 각 그룹 안에서, 그 그룹의 몫을 작업끼리 가중치(nice)로 나눈다. `lab/b` 안에는 nice 19 하나뿐이라 `lab/b` 의 반을 전부 가진다

[man 7 sched](https://man7.org/linux/man-pages/man7/sched.7.html) 도 "nice 는 **같은 작업 그룹 안의** 다른 스레드에 대해서만 효과가 있다"고 적고 있다. 컨테이너 둘이 한 코어를 다툴 때, 한쪽 컨테이너 안에서 프로그램에 nice 19 를 줘 봐야 다른 컨테이너와의 몫은 바뀌지 않는다.

같은 이유로 **프로세스 수도 그룹 몫을 바꾸지 못한다.** `lab/a` 에 일꾼 4개, `lab/b` 에 1개를 같은 코어에 둔다.

```bash
incg lab/a taskset -c $C stress-ng --cpu 4 --timeout 20s --quiet &
incg lab/b taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
sleep 15
ps -o pid,ni,psr,pcpu,cgroup:20,comm -C stress-ng-cpu
wait
```

```text
    PID  NI PSR %CPU CGROUP               COMMAND
   3612   0   4 49.9 0::/lab/b            stress-ng-cpu
   3613   0   4 12.4 0::/lab/a            stress-ng-cpu
   3614   0   4 12.4 0::/lab/a            stress-ng-cpu
   3615   0   4 12.4 0::/lab/a            stress-ng-cpu
   3616   0   4 12.4 0::/lab/a            stress-ng-cpu
```

그룹끼리 반반(50 : 50), `lab/a` 의 반을 넷이 다시 나눠 12.5% 씩이다. 그룹이 없었다면 다섯이 20% 씩 나눴을 것이다. 프로세스(스레드)를 많이 띄워서 CPU 를 더 가져가는 꼼수가 그룹 경계를 넘지 못한다. 쿠버네티스 노드에서 한 파드가 스레드를 수백 개 띄워도 다른 파드 몫을 뺏지 못하는 것이 이 덕이다.

## 4. 그룹끼리는 cpu.weight 로

그룹 사이 몫을 바꾸려면 그룹의 `cpu.weight` 를 바꾼다. `lab/b` 를 10 으로 낮춘다.

```bash
echo 10 > lab/b/cpu.weight
incg lab/a taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
incg lab/b taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
sleep 15
ps -o pid,ni,psr,pcpu,cgroup:20,comm -C stress-ng-cpu
wait
```

```text
    PID  NI PSR %CPU CGROUP               COMMAND
   3621   0   4 90.9 0::/lab/a            stress-ng-cpu
   3622   0   4  9.0 0::/lab/b            stress-ng-cpu
```

100 : 10 이니 약 91 : 9 다. 2장의 nice 0 대 nice 10(1024 : 110)과 거의 같은 몫이다. `cpu.weight` 의 기본 100 이 nice 0 의 1024 에 해당한다고 보면 된다.

그래서 cgroup 에는 nice 처럼 적는 파일 `cpu.weight.nice` 도 있다. 쓰면 같은 비율의 `cpu.weight` 로 바뀐다.

```bash
cat lab/b/cpu.weight.nice
echo 10 > lab/b/cpu.weight.nice; cat lab/b/cpu.weight
echo 0 > lab/b/cpu.weight.nice; cat lab/b/cpu.weight
echo -5 > lab/b/cpu.weight.nice; cat lab/b/cpu.weight
echo 100 > lab/b/cpu.weight; cat lab/b/cpu.weight.nice
```

```text
10
11
100
305
0
```

- weight 10 은 nice 로 치면 10 쯤이다(첫 줄)
- nice 10 → weight 11, nice 0 → 100, nice -5 → 305. 1장 표의 110 · 1024 · 3121 을 1024 분의 100 으로 줄인 값이다
- 마지막 줄에서 weight 를 100 으로 되돌렸다

| | `nice` | `cpu.weight` |
|---|---|---|
| 붙는 곳 | 스레드 하나 | cgroup(묶음) |
| 범위 | -20 ~ 19 (기본 0 = 1024) | 1 ~ 10000 (기본 100) |
| 누구와 나누나 | **같은 그룹 안**의 다른 스레드 | **같은 부모 아래** 다른 그룹 |
| 컨테이너에서 | 그 컨테이너 안에서만 듣는다 | 컨테이너(파드)끼리의 몫을 정한다 |

## 5. nice 는 스레드마다 따로다

POSIX 는 nice 를 프로세스 하나에 하나로 정했지만, 리눅스에서는 **스레드마다** 따로다([man 7 sched](https://man7.org/linux/man-pages/man7/sched.7.html)). 그래서 `renice` 로 이미 돌고 있는 프로그램을 바꿀 때 함정이 있다. 스레드 둘을 더 띄우는 파이썬 프로그램으로 본다.

```bash
python3 -c '
import threading, time
for _ in range(2):
    threading.Thread(target=time.sleep, args=(20,)).start()
time.sleep(20)' &
P=$!
sleep 1
ps -L -o pid,tid,ni,comm -p $P
renice -n 5 -p $P
ps -L -o pid,tid,ni,comm -p $P
```

```text
    PID     TID  NI COMMAND
   3629    3629   0 python3
   3629    3631   0 python3
   3629    3632   0 python3
3629 (process ID) old priority 0, new priority 5
    PID     TID  NI COMMAND
   3629    3629   5 python3
   3629    3631   0 python3
   3629    3632   0 python3
```

`ps -L` 은 스레드마다 한 줄씩 보여 준다(`TID` = 스레드 번호). `renice -p PID` 는 **PID 와 번호가 같은 메인 스레드 하나만** 바꿨다. 일을 실제로 하는 것이 다른 스레드라면 아무 효과가 없다. 스레드 전부를 바꾸려면 `/proc/<pid>/task/` 아래 스레드 번호마다 바꾼다.

```bash
for t in /proc/$P/task/*; do renice -n 7 -p ${t##*/} >/dev/null; done
ps -L -o pid,tid,ni,comm -p $P
kill $P
```

```text
    PID     TID  NI COMMAND
   3629    3629   7 python3
   3629    3631   7 python3
   3629    3632   7 python3
```

- 처음부터 `nice -n 7 프로그램` 으로 띄우면 이런 걱정이 없다. 새 스레드는 만든 스레드의 nice 를 물려받는다
- 반대로, 한 프로그램 안에서 중요한 스레드만 앞에 세우는 것도 이 성질로 된다. 다음 편의 실시간 우선순위(`chrt`)도 스레드마다 따로라서 같은 함정이 있다

> 데스크톱 리눅스에서 "nice 19 를 줬는데 다른 터미널 프로그램과 반반 나눈다"면 **autogroup** 때문일 수 있다. 터미널(세션)마다 자동으로 묶음을 만들어 묶음끼리 나누는 기능이다(`/proc/sys/kernel/sched_autogroup_enabled` 가 1). 3장과 같은 이유로 nice 가 묶음을 못 넘는다. CPU 컨트롤러로 프로세스를 맨 위가 아닌 cgroup 에 넣어 두면(컨테이너가 그렇다) cgroup 이 우선하고 autogroup 은 효과가 없다.
{: .prompt-tip }

## 6. 쿠버네티스: requests.cpu 가 cpu.weight 가 된다

쿠버네티스는 파드의 `requests.cpu` 를 `cpu.weight` 로 바꿔 파드 cgroup 에 적는다([기초 8편]({% post_url 2026-12-03-k8s-basics-resources %}#2-숫자가-cgroup-파일이-된다)). 그런데 변환이 두 단계다. 먼저 cgroup v1 시절의 `cpu.shares`(1코어 = 1024)로 바꾸고, 그걸 다시 v2 의 `cpu.weight`(1 ~ 10000)로 옮긴다.

옮기는 공식이 두 개 있다.

- **옛 공식**(직선): `weight = 1 + (shares − 2) × 9999 ÷ 262142`. 쿠버네티스가 cgroup v2 를 처음 지원할 때 정한 것이다([KEP-2254](https://github.com/kubernetes/enhancements/tree/master/keps/sig-node/2254-cgroup-v2))
- **새 공식**(곡선): 1코어(1024)가 기본값 100 에 오도록 고친 것이다. 컨테이너 런타임 runc 1.3.2 · crun 1.23 부터 쓴다([쿠버네티스 블로그, 2026.01](https://kubernetes.io/blog/2026/01/30/new-cgroup-v1-to-v2-cpu-conversion-formula/))

실습 컨테이너에서 계산해 본다. `/root/weight.py` 로 저장한다.

```python
# requests.cpu(밀리코어) → cpu.shares → cpu.weight (옛 공식 · 새 공식)
import math

def shares(milli):            # 쿠버네티스: 1코어 = 1024, 최소 2 (requests 없으면 2)
    return max(2, milli * 1024 // 1000)

def old(s):                   # 직선 공식
    return 1 + ((s - 2) * 9999) // 262142

def new(s):                   # 곡선 공식 (2 → 1, 1024 → 100, 262144 → 10000 을 지난다)
    l = math.log2(s)
    return math.ceil(10 ** ((l * l + 125 * l) / 612 - 7 / 34))

print("requests  shares  옛공식  새공식")
for m in [0, 10, 50, 100, 250, 500, 1000, 2000]:
    s = shares(m)
    print(f"{m:>7}m  {s:>6}  {old(s):>6}  {new(s):>6}")
```

```bash
python3 /root/weight.py
```

```text
requests  shares  옛공식  새공식
      0m       2       1       1
     10m      10       1       4
     50m      51       2      11
    100m     102       4      17
    250m     256      10      35
    500m     512      20      59
   1000m    1024      39     100
   2000m    2048      79     174
```

옛 공식에서는 **100m 파드가 4, 10m 파드는 1** 이다. 1코어를 달라는 파드도 39 로, 아무 설정 안 한 cgroup 의 기본값 100 보다 작다.

### 실제 노드에서는 둘이 섞여 있다

[기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s(v1.37, 안에 든 runc 1.4)에서 CoreDNS 파드(`requests.cpu: 100m`)의 cgroup 을 읽어 본다. 컨테이너 밖, K3s 가 도는 PC 에서 친다. 읽기만 하니 sudo 는 필요 없다.

```bash
u=$(kubectl -n kube-system get pod -l k8s-app=kube-dns -o jsonpath='{.items[0].metadata.uid}')
d=$(find /sys/fs/cgroup -maxdepth 3 -type d \( -name "*${u//-/_}*" -o -name "*$u" \) | head -1)
echo "$d"
cat $d/cpu.weight
for c in $d/*/; do echo "$(basename $c | cut -c1-28)  $(cat $c/cpu.weight)"; done
kubectl -n kube-system get pod -l k8s-app=kube-dns -o jsonpath='{.items[0].status.containerStatuses[0].containerID}{"\n"}'
```

```text
/sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-podaff86852_f138_41ad_9a09_4a8cca15280a.slice
4
cri-containerd-731902689724a  1
cri-containerd-dfcff0fae1595  17
containerd://dfcff0fae1595dcb09546108d9cfa476d0449f68b3b892d1b7067022bcd4fcbf
```

- 파드 UID 가 cgroup 폴더 이름에 들어 있어서 그걸로 찾았다. 노드 설정에 따라 폴더가 `kubepods.slice/...pod<UID 의 - 를 _ 로>.slice` 이거나 `kubepods/burstable/pod<UID>` 라서 둘 다 찾게 했다
- **파드 폴더는 4**(옛 공식). 파드 단위 cgroup 은 kubelet 이 직접 만들고 적는다
- **CoreDNS 컨테이너(`dfcff0…`)는 17**(새 공식). 컨테이너 cgroup 은 런타임(runc)이 만든다. 다른 하나(`731902…`, 1)는 파드마다 붙는 pause 컨테이너다

이 차이는 [심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#같은-500m-인데-weight-가-20-과-59)에서 500m 파드(파드 20, 컨테이너 59)로도 봤다. 여러 requests 로 파드를 만들어 kind 클러스터(v1.37, runc 1.4)에서 재 본 값도 위 계산과 정확히 같았다. 파드 폴더는 옛 공식(10m → 1, 1코어 → 39), 컨테이너 폴더는 새 공식(10m → 4, 1코어 → 100)이었고, requests 가 없는 BestEffort 파드는 둘 다 1 이었다.

### 그래서 무엇이 중요한가

**파드끼리의 몫은 파드 폴더 값(옛 공식)이 정한다.** 2장 · 3장에서 본 대로 CPU 는 위에서부터 나누니, 파드끼리는 파드 폴더의 `cpu.weight` 로 먼저 나뉜다. 컨테이너 폴더의 17 은 **그 파드 안의** 컨테이너끼리(앱과 사이드카 등) 나눌 때만 쓰인다.

가중치 1 과 4 가 다투면 어떻게 되나. 실습 컨테이너에서 흉내 낸다. `lab/a` 를 10m 파드(1), `lab/b` 를 100m 파드(4)로 둔다.

```bash
cd /sys/fs/cgroup
echo 1 > lab/a/cpu.weight; echo 4 > lab/b/cpu.weight
incg lab/a taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
incg lab/b taskset -c $C stress-ng --cpu 1 --timeout 20s --quiet &
sleep 15
ps -o pid,ni,psr,pcpu,cgroup:20,comm -C stress-ng-cpu
wait
echo 100 > lab/a/cpu.weight; echo 100 > lab/b/cpu.weight
```

```text
    PID  NI PSR %CPU CGROUP               COMMAND
   3645   0   4 80.3 0::/lab/b            stress-ng-cpu
   3646   0   4 19.5 0::/lab/a            stress-ng-cpu
```

1 : 4 = 20 : 80 이다. 이것만 보면 requests 비율(10m : 100m = 1 : 10)과 다르다. 작은 파드 쪽에서 생기는 일을 정리하면 이렇다.

- **작은 값이 뭉개진다.** 10m · 20m 은 둘 다 1, 50m 은 2 다. 정수로 자르다 보니 작은 requests 끼리는 비율이 안 맞는다. 위에서 10m 과 100m 이 1 : 10 이 아니라 1 : 4 로 나뉜 이유다
- **10m 파드 = BestEffort 파드.** requests 를 10m 으로 적어도 가중치는 requests 가 없는 파드와 같은 1 이다. 다툴 때 받는 몫이 같다
- **큰 파드끼리는 비율이 맞는다.** 1코어(39)와 2코어(79)는 거의 1 : 2 다. requests 를 수백 m 이상으로 적는 파드끼리는 걱정할 일이 적다
- **가중치는 다툴 때만 듣는다.** 노드가 한가하면 가중치 1 인 파드도 CPU 를 마음껏 쓴다([2편 4장]({% post_url 2026-12-28-linux-res-cgroup %}#4-cpu-비중-cpuweight)). 문제가 되는 것은 노드가 바쁠 때 작은 파드의 응답이 갑자기 느려지는 경우다
- **파드 안에서 nice 를 줘도 다른 파드와의 몫은 그대로다.** 3장과 같다. 파드끼리의 몫을 바꾸는 길은 `requests.cpu` 뿐이다

> 같은 노드에서 쿠버네티스 밖의 서비스와 비교도 해 볼 만하다. 내 PC 의 K3s 에서는 파드 전체를 담는 `kubepods.slice` 의 `cpu.weight` 가 938(노드의 할당 가능 CPU 24코어를 옛 공식으로 바꾼 값), 시스템 서비스 묶음 `system.slice` 는 100 이었다. 노드가 꽉 차면 파드들 전체가 시스템 서비스보다 9배 넘게 가져간다. `cat /sys/fs/cgroup/kubepods.slice/cpu.weight /sys/fs/cgroup/system.slice/cpu.weight` 로 볼 수 있다.
{: .prompt-tip }

`cpu.weight` 를 읽어서 파드의 requests 를 거꾸로 짐작하는 도구가 있다면, 런타임을 올린 뒤 컨테이너 값이 바뀌어 틀릴 수 있다. 위 블로그 글도 "정확한 requests 가 필요하면 파드 정의에서 읽으라"고 권한다.

## 7. 치우기

```bash
cd /sys/fs/cgroup
cat lab/a/cpu.weight lab/b/cpu.weight
rm -f /root/weight.py
```

```text
100
100
```

두 그룹의 가중치가 100 으로 돌아와 있으면 된다. 실습을 아예 끝내려면 컨테이너 밖에서 `docker rm -f oslab` 이다.

## 8. 정리

| 질문 | 답 |
|---|---|
| nice 는 무엇이 되나 | 가중치. nice 0 = 1024, 한 칸에 약 1.25배(`/proc/<pid>/sched` 의 `se.load.weight`) |
| nice 가 듣는 범위 | **같은 cgroup 안**의 스레드끼리만. 다른 그룹과의 몫은 못 바꾼다 |
| 그룹끼리 몫 | `cpu.weight` 비율. 프로세스 수와 상관없다 |
| `cpu.weight` 100 은 | nice 0 에 해당. `cpu.weight.nice` 로 nice 처럼 적을 수도 있다 |
| `renice -p PID` | 메인 스레드 하나만 바뀐다. 스레드 전부는 `/proc/<pid>/task/*` 마다 |
| 쿠버네티스 파드 | `requests.cpu` → shares → `cpu.weight`. 파드 폴더는 옛 공식(100m → 4, 10m → 1), 컨테이너 폴더는 새 런타임에서 새 공식(100m → 17) |
| 작은 파드 | 작은 requests 끼리 비율이 뭉개지고, 10m 은 BestEffort 와 같은 1 이다. 다툴 때만 문제가 된다 |

[다음 편]({% post_url 2026-12-28-linux-res-sched-fifo %})은 가중치로 나누는 이 스케줄러 바깥, **실시간 스케줄링**(`SCHED_FIFO`)이다. 가중치가 아니라 우선순위로 "먼저 도는 놈이 끝날 때까지 다른 놈은 못 돈다"는 세계다.

{% include series.html %}
