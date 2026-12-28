---
title: "쿠버네티스 심화 4 — cgroup v2 로 본 파드 자원: cgroup 트리 · CPU 매니저 · 토폴로지 매니저"
date: 2026-12-10 13:00:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, cgroup, cgroup-v2, qos, cpu-manager, topology-manager, kubelet, kind, numa]
toc: true
series: 쿠버네티스 심화
series_order: 4
image:
  path: /assets/img/posts/k8s-advanced-cgroup-cpu-manager.svg
  alt: 노드의 cgroup 트리(kubepods 아래 Guaranteed 파드, burstable · besteffort slice, 그 아래 파드 slice 와 pause · 컨테이너 scope)와 CPU 매니저 static 정책에서 정수 CPU 파드가 코어 2-3 을 따로 받는 모습
---

[기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})에서는 **컨테이너 안**에서 `/sys/fs/cgroup` 을 읽었다. `requests.cpu` 는 `cpu.weight`, `limits.cpu` 는 `cpu.max`, `limits.memory` 는 `memory.max` 가 된다는 것까지 봤다. 이번 편은 같은 값을 **노드 쪽**에서 본다.

- 파드 하나의 cgroup 은 노드의 큰 트리 어디에 매달려 있나
- 그 위층(QoS 등급, 파드 전체)에는 무슨 값이 들어가나
- 코어를 통째로 떼어 주는 **CPU 매니저**와, CPU · 장치를 한 NUMA 노드에 모아 주는 **토폴로지 매니저**는 어떻게 동작하나

[심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})에서 "runc 가 namespace 와 cgroup 을 만들고 끝난다"고 했던 그 cgroup 이다.

![노드의 cgroup 트리와 CPU 매니저 static 정책](/assets/img/posts/k8s-advanced-cgroup-cpu-manager.svg){: w="960" h="540" }
_YAML 의 숫자는 트리의 파일 값이 되고, static 정책이면 정수 CPU 파드는 코어를 따로 받는다_

## 0. 따라 하기 전에: 이번에는 kind 로

이번 편과 다음 5 · 6편은 **kubelet 설정을 바꾸고 노드 여러 대가 필요한** 실습이다. K3s 노드 한 대에서 kubelet 설정을 바꾸면 그 노드의 모든 파드가 흔들린다. 그래서 컴퓨터 안에 버리기 쉬운 연습용 클러스터를 따로 만든다. [kind](https://kind.sigs.k8s.io/)(Kubernetes IN Docker)는 **Docker 컨테이너 하나를 노드 한 대처럼** 써서 클러스터를 만드는 도구다.

> 필요한 것: [Docker](https://docs.docker.com/engine/install/) 가 깔린 리눅스(WSL2 도 된다). 메모리 4GB 정도면 충분하다. 아래 결과는 kind v0.33.0 이 만든 **쿠버네티스 v1.37** 클러스터에서 실제로 친 것이다. 노드 이름 · IP · ID 는 컴퓨터마다 다르다.
{: .prompt-info }

kind 를 받는다.

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
kind version
```

```text
kind v0.33.0 go1.26.7 linux/amd64
```

컨트롤 플레인 1대 + 워커 2대짜리 클러스터 설정을 만든다.

**kind-lab.yaml**

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lab-k8s
nodes:
- role: control-plane
- role: worker
- role: worker
```

```bash
kind create cluster --config kind-lab.yaml
kubectl get nodes
```

```text
NAME                    STATUS   ROLES           AGE     VERSION
lab-k8s-control-plane   Ready    control-plane   3m18s   v1.37.0
lab-k8s-worker          Ready    <none>          3m4s    v1.37.0
lab-k8s-worker2         Ready    <none>          3m4s    v1.37.0
```

처음 만들 때는 노드 이미지를 받느라 몇 분 걸린다. 셋 다 `Ready` 가 될 때까지 기다린다(1분쯤).

> kind 는 `~/.kube/config` 에 `kind-lab-k8s` 라는 컨텍스트를 **추가하고 그쪽으로 바꿔 둔다**. [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s 로 돌아가려면 `kubectl config use-context default`, 다시 kind 로 오려면 `kubectl config use-context kind-lab-k8s`. 지금 어디를 보고 있는지는 `kubectl config current-context` 로 확인한다.
{: .prompt-warning }

실습용 네임스페이스를 만든다.

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab
```

**노드 안에 들어가는 법**: kind 의 노드는 Docker 컨테이너라서 `docker exec 노드이름 명령` 으로 노드 안에서 명령을 친다. 이 글에서 `docker exec lab-k8s-worker ...` 는 "워커 노드에 ssh 로 들어가서 친다"와 같은 뜻이다. JSON 을 고르는 `jq` 도 쓴다(없으면 `sudo apt install -y jq`).

## 1. 노드에서 본 cgroup 트리

[기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})과 같은 세 등급 파드를 `lab-k8s-worker` 에 띄운다. `nodeName` 으로 노드를 직접 정해서 세 파드가 같은 노드에 가게 한다.

**qos.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: guaranteed
spec:
  nodeName: lab-k8s-worker
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 500m, memory: 128Mi}
      limits: {cpu: 500m, memory: 128Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: burstable
spec:
  nodeName: lab-k8s-worker
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 250m, memory: 64Mi}
      limits: {cpu: "1", memory: 256Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: besteffort
spec:
  nodeName: lab-k8s-worker
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
```

```bash
kubectl apply -f qos.yaml
kubectl wait --for=condition=Ready pod --all --timeout=120s
kubectl get pod -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass,UID:.metadata.uid
```

```text
pod/guaranteed created
pod/burstable created
pod/besteffort created
pod/besteffort condition met
pod/burstable condition met
pod/guaranteed condition met
NAME         QOS          UID
besteffort   BestEffort   aef7c8b4-f849-411f-acd7-e759d7d0d3e7
burstable    Burstable    267a4a13-4c83-4473-8f21-e4fdc202055e
guaranteed   Guaranteed   90330bca-37f1-4701-a6c3-df2d834d4e0d
```

이제 노드 안에서 파드들의 cgroup 이 모여 있는 곳을 본다. kind 노드에서는 경로가 `/sys/fs/cgroup/kubelet.slice/kubelet-kubepods.slice` 다. 길어서 변수에 담는다.

```bash
B=/sys/fs/cgroup/kubelet.slice/kubelet-kubepods.slice
docker exec lab-k8s-worker stat -fc %T /sys/fs/cgroup
docker exec lab-k8s-worker sh -c "cd $B; ls -d */; ls -d kubelet-kubepods-burstable.slice/*/ kubelet-kubepods-besteffort.slice/*/"
```

```text
cgroup2fs
kubelet-kubepods-besteffort.slice/
kubelet-kubepods-burstable.slice/
kubelet-kubepods-pod90330bca_37f1_4701_a6c3_df2d834d4e0d.slice/
kubelet-kubepods-besteffort.slice/kubelet-kubepods-besteffort-pod378a36d1_9745_4fc3_9617_24b1a55d3438.slice/
kubelet-kubepods-besteffort.slice/kubelet-kubepods-besteffort-podaef7c8b4_f849_411f_acd7_e759d7d0d3e7.slice/
kubelet-kubepods-burstable.slice/kubelet-kubepods-burstable-pod267a4a13_4c83_4473_8f21_e4fdc202055e.slice/
kubelet-kubepods-burstable.slice/kubelet-kubepods-burstable-pod4bed22dd_c9ee_4632_b722_e186dc07de39.slice/
```

`cgroup2fs` 는 이 노드가 **cgroup v2** 라는 뜻이다(v1 이면 `tmpfs`). 디렉터리 이름 끝의 `pod<UID>` 는 파드 UID 의 `-` 를 `_` 로 바꾼 것이다. 위의 UID 와 맞춰 보면 이렇다.

```text
kubepods                              ← 파드 전체의 뿌리
├── pod90330bca…   (guaranteed)       ← Guaranteed 파드는 QoS 층 없이 바로 아래
├── burstable
│   ├── pod267a4a13…  (burstable)
│   └── pod4bed22dd…  (kindnet, kube-system 의 네트워크 파드)
└── besteffort
    ├── podaef7c8b4…  (besteffort)
    └── pod378a36d1…  (kube-proxy)
```

내가 만들지 않은 파드 두 개는 kind 가 노드마다 띄우는 kube-system 파드다(`kubectl get pod -A -o wide` 로 확인). 노드의 모든 파드가 이 트리 안에 들어간다.

> **K3s · 보통 노드에서는** 앞부분이 다르다. `/sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/...` 처럼 `kubelet.slice/kubelet-` 이 빠진다. kind 는 노드 안에서 kubelet 자체를 `kubelet.slice` 에 넣어 두기 때문에 이름이 한 겹 길다. 모양은 같다. `ls /sys/fs/cgroup/kubepods.slice` 로 내 노드에서 확인해 볼 수 있다.
{: .prompt-tip }

이름에 붙은 `.slice` · `.scope` 는 systemd 단위 이름이다. kubelet 의 `cgroupDriver: systemd` 설정 때문에 kubelet 이 cgroup 을 직접 만들지 않고 systemd 에게 부탁해서 만든다([cgroup 드라이버](https://kubernetes.io/docs/concepts/architecture/cgroups/)).

## 2. 위층에 들어가는 값

컨테이너 안에서는 자기 cgroup 만 보인다. 노드에서는 **위층** 값도 읽을 수 있다. 트리의 위에서부터 `cpu.weight`(CPU 가 모자랄 때 나눠 갖는 비율)와 `memory.max` 를 읽는다.

```bash
docker exec lab-k8s-worker sh -c "cd $B
  echo kubepods: \$(cat cpu.weight) \$(cat memory.max)
  echo burstable: \$(cat kubelet-kubepods-burstable.slice/cpu.weight) \$(cat kubelet-kubepods-burstable.slice/memory.max)
  echo besteffort: \$(cat kubelet-kubepods-besteffort.slice/cpu.weight) \$(cat kubelet-kubepods-besteffort.slice/memory.max)"
kubectl get node lab-k8s-worker -o jsonpath='{.status.allocatable.cpu} {.status.allocatable.memory}{"\n"}'
```

```text
kubepods: 782 134485385216
burstable: 14 max
besteffort: 1 max
20 131333384Ki
```

하나씩 풀어 보면 다 계산이 맞는다.

| 층 | 값 | 어디서 나왔나 |
|---|---|---|
| kubepods `cpu.weight` | 782 | 노드 allocatable CPU 20코어 = 20000m. 이걸 v1 의 shares(20480)로 바꾸고 다시 v2 weight 로 바꾼 값 |
| kubepods `memory.max` | 134485385216 | allocatable 메모리 131333384Ki × 1024. 파드를 다 합쳐도 이 이상은 못 쓴다 |
| burstable `cpu.weight` | 14 | 이 노드 Burstable 파드들의 **requests 합**(250m + kindnet 100m)으로 계산 |
| besteffort `cpu.weight` | 1 | 가장 낮은 값. CPU 가 모자라면 BestEffort 파드 전체가 맨 뒤로 밀린다 |

여기서 읽을 것이 두 가지다.

- **CPU 를 나눠 갖는 것도 트리 모양대로다.** 노드 CPU 가 꽉 차면 먼저 kubepods 안의 형제들(Guaranteed 파드 · burstable · besteffort)끼리 weight 비율로 나누고, 그 안에서 다시 나눈다. BestEffort 파드가 백 개 있어도 besteffort slice 는 통째로 weight 1 이다
- `cpu.weight` 의 바탕은 v1 시절의 **shares** 다. 쿠버네티스는 원래 cgroup v1 기준으로 만들어서, `requests.cpu` 를 먼저 shares(1코어 = 1024)로 바꾸고, v2 에서는 그걸 다시 weight(1~10000)로 바꾼다. 3장에서 이 환산 때문에 생기는 재미있는 차이를 본다

> 이 노드는 `capacity` 와 `allocatable` 이 같다. [기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})에서 본 `system-reserved` · `kube-reserved` 를 주면 allocatable 이 줄고, kubepods 의 값도 같이 줄어든다. 시스템 몫을 cgroup 차원에서 **진짜로 떼어 두는** 방법이 이것이다([Reserve Compute Resources](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/)).
{: .prompt-info }

## 3. 파드 층과 컨테이너 층

이번에는 파드마다 **파드 slice** 와 그 아래 **컨테이너 scope** 를 같이 본다. 아래 스크립트는 파드 UID 로 파드 slice 를 찾고, 그 안의 scope 들을 읽는다. 여러 줄을 한꺼번에 붙여 넣으면 된다.

```bash
for p in guaranteed burstable besteffort; do
  uid=$(kubectl get pod $p -o jsonpath='{.metadata.uid}' | tr - _)
  echo "== $p"
  docker exec lab-k8s-worker sh -c "
    d=\$(find $B -maxdepth 2 -type d -name '*pod${uid}.slice'); cd \$d
    echo \"  pod slice : weight=\$(cat cpu.weight) max=\$(cat cpu.max) mem=\$(cat memory.max)\"
    for s in cri-containerd-*.scope; do
      pid=\$(head -1 \$s/cgroup.procs)
      echo \"  \$(cat /proc/\$pid/comm | cut -c1-6) scope: weight=\$(cat \$s/cpu.weight) max=\$(cat \$s/cpu.max) mem=\$(cat \$s/memory.max) oom=\$(cat /proc/\$pid/oom_score_adj)\"
    done"
done
```

```text
== guaranteed
  pod slice : weight=20 max=50000 100000 mem=134217728
  sleep scope: weight=59 max=50000 100000 mem=134217728 oom=-997
  pause scope: weight=1 max=max 100000 mem=max oom=-998
== burstable
  pod slice : weight=10 max=100000 100000 mem=268435456
  sleep scope: weight=35 max=100000 100000 mem=268435456 oom=999
  pause scope: weight=1 max=max 100000 mem=max oom=-998
== besteffort
  pod slice : weight=1 max=max 100000 mem=max
  sleep scope: weight=1 max=max 100000 mem=max oom=1000
  pause scope: weight=1 max=max 100000 mem=max oom=-998
```

scope 이름(`cri-containerd-<컨테이너 ID>.scope`)은 길어서 프로세스 이름(`sleep` = 내 컨테이너, `pause` = [심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})의 샌드박스)으로 바꿔 찍었다. 줄 순서는 컨테이너 ID 순서라 파드마다 다를 수 있다.

### 파드 slice = 컨테이너들의 합

- 파드 slice 의 `cpu.max` · `memory.max` 는 **컨테이너 limits 의 합**이다. 컨테이너가 하나라 여기서는 같은 값이다. 컨테이너가 여럿이면 각 컨테이너는 자기 limit 에, 파드 전체는 합에 걸린다
- 하나라도 limit 이 없는 컨테이너가 있으면 합을 낼 수 없으니 파드 slice 는 `max`(제한 없음)가 된다
- **pause 는 제한이 없다**(`max`). 하는 일이 없어서 거의 안 쓴다. 대신 `oom_score_adj` 가 -998 로, OOM 킬러가 고르는 순서에서 Guaranteed 컨테이너(-997)보다도 뒤다. pause 가 죽으면 샌드박스가 통째로 다시 만들어지니까(심화 3편 8장) 가장 마지막에 죽게 해 둔 것이다

### 같은 500m 인데 weight 가 20 과 59?

`guaranteed` 의 파드 slice 는 weight 20, 그 안의 컨테이너는 weight 59 다. 둘 다 `requests.cpu: 500m` 에서 나온 값인데 왜 다를까.

**계산하는 쪽이 다르다.** 파드 slice 는 **kubelet** 이 만들고, 컨테이너 scope 는 **runc** 가 만든다. 둘 다 500m → shares 512 까지는 같은데, shares 를 v2 weight 로 바꾸는 식이 다르다.

| 누가 | 식 | 512 shares → |
|---|---|---|
| kubelet (파드 · QoS slice) | 옛 직선 식 `1 + (shares − 2) × 9999 / 262142` | 20 |
| runc 1.3.2 부터 (컨테이너) | 새 식 `⌈10^(L²/612 + 125L/612 − 7/34)⌉`, L = log₂(shares) | 59 |

옛 식은 1코어(1024 shares)를 weight 39 로 바꾼다. cgroup v2 의 기본값은 100 이라서, **1코어를 요청한 컨테이너가 쿠버네티스 밖의 아무 프로세스보다도 CPU 를 덜 받는** 꼴이 됐다. 새 식은 1코어를 기본값과 같은 100 으로 바꿔서 이 문제를 고친다. 이 변경은 쿠버네티스가 아니라 런타임(runc · crun) 쪽에 들어갔다([쿠버네티스 블로그, 2026.01](https://kubernetes.io/blog/2026/01/30/new-cgroup-v1-to-v2-cpu-conversion-formula/)). 이 노드의 runc 는 1.4.3 이다.

```bash
docker exec lab-k8s-worker runc --version | head -1
```

```text
runc version 1.4.3
```

> [기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})의 K3s 1.32 에서는 100m 컨테이너의 weight 가 **4** 였다. 옛 식 값이다(새 식이면 17). 같은 YAML 이라도 **런타임 버전에 따라 cgroup 값이 다르다**. 모니터링 도구가 weight 로 requests 를 거꾸로 계산하고 있다면 런타임을 올릴 때 확인해야 한다.
{: .prompt-warning }

### 스로틀링은 컨테이너 cgroup 에서 일어난다

`burstable` 은 `limits.cpu: 1` 이다. 이 컨테이너 안에서 CPU 를 끝없이 쓰는 루프 **두 개**를 10초 동안 돌리고 `cpu.stat` 을 본다.

```bash
kubectl exec burstable -- sh -c '
  for i in 1 2; do (timeout 10 sh -c "while :; do :; done" &); done
  sleep 11; grep -E "usage_usec|nr_periods|nr_throttled|throttled_usec" /sys/fs/cgroup/cpu.stat'
```

```text
usage_usec 10058517
nr_periods 105
nr_throttled 100
throttled_usec 3935676
```

루프 두 개가 10초 동안 돌았으니 CPU 를 원한 시간은 20초인데, 실제로 쓴 건 **10초**(1코어 × 10초)다. 100ms 구간 105개 중 100개에서 상한에 걸렸다. 루프가 둘이라 매 구간 앞 50ms 동안 둘이 같이 돌아서 100ms 몫을 다 쓰고, 남은 50ms 는 멈춰 있는다. 기초 8편 3장의 "평균은 limit 아래인데 응답이 튄다"가 이 모양이다.

## 4. CPU 매니저: 코어를 통째로 떼어 주기

여기까지는 모든 파드가 **같은 CPU 들을 시간으로 나눠** 썼다. `cpu.weight` 는 비율, `cpu.max` 는 시간 상한일 뿐, 어느 코어에서 도는지는 리눅스 스케줄러 마음이다. 파드가 이 코어 저 코어로 옮겨 다니면 CPU 캐시가 매번 식고, 옆 파드가 같은 코어를 쓰면 지연이 흔들린다. 지연에 민감한 일(실시간 제어, 패킷 처리, 추론 서버)은 이게 문제가 된다.

**CPU 매니저**는 kubelet 안의 기능으로, 정책이 둘이다([문서](https://kubernetes.io/docs/tasks/administer-cluster/cpu-management-policies/)).

| 정책 | 동작 |
|---|---|
| `none` (기본) | 지금까지 본 대로. 모두 같은 CPU 를 시간으로 나눈다 |
| `static` | **Guaranteed 파드 + 정수 CPU** 를 요청한 컨테이너에 코어를 **통째로, 혼자** 준다. 나머지는 남은 코어(공유 풀)를 나눠 쓴다 |

### static 으로 바꾸기

`lab-k8s-worker2` 의 kubelet 설정을 바꾼다. 지금 정책부터 본다. kubelet 은 정책과 배정 내용을 `cpu_manager_state` 파일에 적어 둔다.

```bash
docker exec lab-k8s-worker2 cat /var/lib/kubelet/cpu_manager_state; echo
docker exec lab-k8s-worker2 nproc
```

```text
{"policyName":"none","defaultCpuSet":"","checksum":1353318690,"data":"{\"policyName\":\"none\",\"defaultCpuSet\":\"\"}","dataChecksum":3028111495}
20
```

kind 노드는 컴퓨터의 CPU 를 다 본다(이 컴퓨터는 20개). 설정 파일 끝에 세 줄을 붙이고 kubelet 을 다시 띄운다. **정책을 바꿀 때는 옛 상태 파일을 지워야** kubelet 이 뜬다(옛 정책이 적힌 파일과 새 설정이 다르면 kubelet 이 시작을 거부한다).

```bash
docker exec lab-k8s-worker2 cp /var/lib/kubelet/config.yaml /var/lib/kubelet/config.yaml.bak
docker exec lab-k8s-worker2 sh -c 'cat >> /var/lib/kubelet/config.yaml <<EOF
cpuManagerPolicy: static
reservedSystemCPUs: "0,1"
topologyManagerPolicy: single-numa-node
EOF
systemctl stop kubelet
rm -f /var/lib/kubelet/cpu_manager_state
systemctl start kubelet
sleep 8
systemctl is-active kubelet
cat /var/lib/kubelet/cpu_manager_state'
echo
kubectl get node lab-k8s-worker2 -o jsonpath='{.status.allocatable.cpu}{"\n"}'
```

```text
active
{"policyName":"static","defaultCpuSet":"0-19","checksum":31209605,"data":"{\"policyName\":\"static\",\"defaultCpuSet\":\"0-19\"}","dataChecksum":1045686530}
18
```

- `reservedSystemCPUs: "0,1"`: 코어 0 · 1 은 시스템 몫이라 **아무 파드에게도 통째로 주지 않는다**. static 정책은 시스템 몫이 꼭 있어야 한다(없으면 kubelet 이 안 뜬다)
- allocatable CPU 가 20 → **18** 로 줄었다
- `defaultCpuSet: 0-19` 는 공유 풀이다. 아직 통째로 준 코어가 없어서 전부다
- `topologyManagerPolicy` 는 5장에서 설명한다

> 실제 노드라면 kubelet 설정 파일 위치는 배포마다 다르다. kubeadm 은 `/var/lib/kubelet/config.yaml`, K3s 는 `/etc/rancher/k3s/config.yaml` 의 `kubelet-arg: ["cpu-manager-policy=static", "reserved-cpus=0,1"]` 로 준다. 어느 쪽이든 kubelet(K3s 면 k3s)을 다시 띄우는 동안 그 노드가 잠깐 흔들리니 쓰는 노드에서는 조심한다.
{: .prompt-warning }

### 세 종류 파드로 확인

**pinned.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pinned
spec:
  nodeName: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: "2", memory: 64Mi}
      limits: {cpu: "2", memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: not-integer
spec:
  nodeName: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 1500m, memory: 64Mi}
      limits: {cpu: 1500m, memory: 64Mi}
---
apiVersion: v1
kind: Pod
metadata:
  name: shared
spec:
  nodeName: lab-k8s-worker2
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "infinity"]
    resources:
      requests: {cpu: 500m, memory: 64Mi}
```

```bash
kubectl apply -f pinned.yaml
kubectl wait --for=condition=Ready pod/pinned pod/not-integer pod/shared --timeout=90s
for p in pinned not-integer shared; do
  echo "$p: $(kubectl exec $p -- cat /sys/fs/cgroup/cpuset.cpus.effective)"
done
kubectl exec pinned -- nproc
```

```text
pod/pinned created
pod/not-integer created
pod/shared created
pod/pinned condition met
pod/not-integer condition met
pod/shared condition met
pinned: 2-3
not-integer: 0-1,4-19
shared: 0-1,4-19
2
```

`cpuset.cpus.effective` 는 이 cgroup 의 프로세스가 **돌 수 있는 코어 목록**이다.

| 파드 | QoS | CPU | 받은 코어 |
|---|---|---|---|
| `pinned` | Guaranteed | 정수 2 | **2-3 혼자** |
| `not-integer` | Guaranteed | 1500m(정수 아님) | 공유 풀 |
| `shared` | Burstable | 500m | 공유 풀 |

`pinned` 가 코어 2 · 3 을 가져가자 **다른 모든 파드의 목록에서 2 · 3 이 빠졌다**(`0-1,4-19`). 노드의 kube-system 파드도 마찬가지다. 컨테이너 안에서 `nproc` 도 2 를 낸다. 상태 파일에도 적힌다.

```bash
docker exec lab-k8s-worker2 cat /var/lib/kubelet/cpu_manager_state | jq '{defaultCpuSet, entries}'
```

```text
{
  "defaultCpuSet": "0-1,4-19",
  "entries": {
    "f2d68d12-ac30-455d-be09-5eeaa6b6e929": {
      "app": "2-3"
    }
  }
}
```

`entries` 의 키는 파드 UID, 그 아래는 컨테이너 이름 → 코어다. 0 · 1 은 시스템 몫이라 통째로는 안 주지만 공유 풀에는 들어 있다.

알아 둘 점:

- **조건이 까다롭다.** Guaranteed(모든 컨테이너 requests = limits)이면서 그 컨테이너의 CPU 가 정수여야 한다. `1500m` 처럼 소수가 섞이면 조용히 공유 풀로 간다. 에러가 안 나니 `cpuset.cpus.effective` 로 꼭 확인한다
- **코어를 혼자 쓴다는 건 "다른 파드가 안 온다"는 뜻**이다. 같은 코어에서 도는 커널 스레드 · 인터럽트 · 쿠버네티스 밖 프로세스까지 막지는 않는다. 그것까지 막으려면 리눅스의 `isolcpus` · IRQ 배치 같은 노드 설정이 따로 필요하다
- 코어를 통째로 받은 컨테이너는 **`cpu.max` 가 `max`** 다(`kubectl exec pinned -- cat /sys/fs/cgroup/cpu.max` → `max 100000`). limits 는 2 인데 시간 상한을 안 건다. 코어 2개를 혼자 쓰니 상한이 의미 없고, 오히려 3장의 스로틀링 튐만 생기기 때문이다
- 정책을 바꾸면 **노드의 파드를 다 비우고** 바꾸는 게 원칙이다. 여기서는 빈 노드라 바로 바꿨다

## 5. 토폴로지 매니저: 한 NUMA 노드에 모으기

큰 서버는 CPU 소켓이 둘 이상이고, 소켓마다 가까운 메모리 · PCIe 슬롯이 따로 있다. 이 묶음을 **NUMA 노드**라고 한다. CPU 0번 소켓에서 도는 프로세스가 1번 소켓 쪽 메모리나 GPU 를 쓰면 소켓 사이 연결을 건너야 해서 느리다.

kubelet 안에서 자원을 나눠 주는 매니저는 셋이다.

| 매니저 | 나눠 주는 것 |
|---|---|
| CPU 매니저 | 코어(4장) |
| [메모리 매니저](https://kubernetes.io/docs/tasks/administer-cluster/memory-manager/) | NUMA 노드의 메모리 · hugepages |
| 디바이스 매니저 | GPU 같은 장치([AI 인프라 기초 4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})의 디바이스 플러그인이 알려 주는 것) |

셋이 따로 고르면 "코어는 0번 소켓, GPU 는 1번 소켓"이 될 수 있다. **토폴로지 매니저**는 셋에게 "나는 어느 NUMA 노드에서 줄 수 있다"는 힌트를 받아서 맞춰 준다([문서](https://kubernetes.io/docs/tasks/administer-cluster/topology-manager/)). 정책이 넷이다.

| 정책 | 맞출 수 없을 때 |
|---|---|
| `none` (기본) | 맞추지 않는다 |
| `best-effort` | 되도록 맞추고, 안 되면 그냥 띄운다 |
| `restricted` | 힌트대로 못 맞추면 파드를 **거부**한다 |
| `single-numa-node` | CPU · 메모리 · 장치를 **NUMA 노드 하나**에서 다 못 주면 거부한다 |

거부된 파드는 Pending 이 아니라 `TopologyAffinityError` 로 **실패**한다. 스케줄러는 노드 안의 NUMA 사정을 모르고 노드를 고르기 때문에, 고른 뒤에 kubelet 이 거절하는 것이다.

우리 노드는 NUMA 노드가 하나라 `single-numa-node` 를 켜도 늘 맞는다.

```bash
docker exec lab-k8s-worker2 lscpu | grep -E "^CPU\(s\)|NUMA"
```

```text
CPU(s):                                  20
NUMA node(s):                            1
NUMA node0 CPU(s):                       0-19
```

그래서 이 정책이 실제로 파드를 거부하는 모습은 소켓이 둘인 서버에서나 볼 수 있다. 데스크톱 · 엣지 장비는 대부분 NUMA 노드가 하나다. `lscpu` 로 먼저 확인하고, NUMA 노드가 둘 이상이고 GPU 같은 장치를 쓰는 노드라면 토폴로지 매니저를 검토할 만하다.

## 6. 치우기

worker2 의 kubelet 설정을 원래대로 돌린다. 정책을 바꿨으니 상태 파일도 다시 지운다. 파드부터 지워야 한다.

```bash
kubectl delete pod pinned not-integer shared guaranteed burstable besteffort
docker exec lab-k8s-worker2 sh -c '
  cp /var/lib/kubelet/config.yaml.bak /var/lib/kubelet/config.yaml
  systemctl stop kubelet; rm -f /var/lib/kubelet/cpu_manager_state; systemctl start kubelet
  sleep 8; systemctl is-active kubelet; cat /var/lib/kubelet/cpu_manager_state'
echo
kubectl get node lab-k8s-worker2 -o jsonpath='{.status.allocatable.cpu}{"\n"}'
```

```text
pod "pinned" deleted
pod "not-integer" deleted
pod "shared" deleted
pod "guaranteed" deleted
pod "burstable" deleted
pod "besteffort" deleted
active
{"policyName":"none","defaultCpuSet":"","checksum":1353318690,"data":"{\"policyName\":\"none\",\"defaultCpuSet\":\"\"}","dataChecksum":3028111495}
20
```

`policyName` 이 `none`, allocatable 이 20 으로 돌아왔으면 원래대로다. YAML 도 지운다.

```bash
rm qos.yaml pinned.yaml
```

**클러스터와 `lab` 네임스페이스는 남겨 둔다.** 5 · 6편에서 그대로 쓴다. 여기서 그만할 거면 클러스터째 지운다(노드 컨테이너가 다 지워진다).

```bash
kind delete cluster --name lab-k8s
kubectl config use-context default     # K3s 로 돌아가기
```

## 7. 정리

- 파드의 cgroup 은 노드의 **kubepods 트리**에 매달린다. Guaranteed 파드는 kubepods 바로 아래, 나머지는 burstable · besteffort slice 아래. 파드 slice 아래에 pause 와 컨테이너의 scope 가 있다
- 위층에도 값이 있다. kubepods = allocatable, burstable slice = Burstable requests 합, besteffort = weight 1. CPU 는 **트리 모양대로** 나뉜다
- 파드 slice 의 `cpu.max` · `memory.max` 는 컨테이너 limits 의 합. pause 는 제한 없이 `oom_score_adj` -998
- `cpu.weight` 는 shares 를 거쳐 계산된다. runc 1.3.2 부터 새 환산식이라 **같은 500m 가 파드 slice 20, 컨테이너 59** 처럼 다르게 나온다. 런타임 버전을 올리면 값이 바뀐다
- **CPU 매니저 static**: Guaranteed + 정수 CPU 컨테이너만 코어를 혼자 받는다(`cpuset.cpus.effective`). 소수 CPU 면 조용히 공유 풀. 시스템 몫(`reservedSystemCPUs`)이 꼭 있어야 하고, 바꿀 때는 상태 파일을 지운다
- **토폴로지 매니저**는 CPU · 메모리 · 장치를 한 NUMA 노드에 모은다. 못 맞추면 `TopologyAffinityError`. NUMA 노드가 하나인 장비에서는 의미가 없다

다음 5편에서는 노드를 **고르는** 쪽, 스케줄러 안으로 들어간다. [기초 7편]({% post_url 2026-11-27-k8s-basics-scheduling %})의 "거르기 → 점수"가 실제로는 어떤 플러그인들로 되어 있는지 보고, 설정을 바꾼 **두 번째 스케줄러**를 직접 띄운다.

{% include series.html %}
