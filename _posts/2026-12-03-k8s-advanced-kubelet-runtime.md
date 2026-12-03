---
title: "쿠버네티스 심화 3 — kubelet 과 컨테이너 런타임: CRI · containerd · pause 컨테이너"
date: 2026-12-03 12:20:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, kubelet, cri, containerd, crictl, pause, sandbox, runc, namespace, k3s]
toc: true
series: 쿠버네티스 심화
series_order: 3
image:
  path: /assets/img/posts/k8s-advanced-kubelet-runtime.svg
  alt: kubelet 이 CRI 로 containerd 에 부탁하고, containerd 가 파드마다 shim 을 띄우고, shim 이 runc 로 컨테이너를 만든다. 파드 안에서는 pause 컨테이너가 net · ipc · uts namespace 를 붙들고, 나머지 컨테이너가 거기에 들어간다
---

[기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})에서는 파드를 **쿠버네티스 쪽**에서 봤다. STATUS, 재시작 횟수, 프로브 같은 것들이다. 이번 편은 같은 파드를 **노드 쪽**에서 본다.
kubelet 이 "컨테이너를 띄운다"고 할 때 실제로 누가 무엇을 하는지, `kubectl get pod` 에 안 나오는 **pause 컨테이너**는 왜 있는지, 컨테이너만 다시 뜨는 것과 파드 통째로 다시 뜨는 것은 어떻게 다른지를 K3s 노드에서 직접 들여다본다. 예시는 모두 K3s 1.32 에서 실제로 돌린 결과다.

![kubelet → CRI(gRPC) → containerd → containerd-shim-runc-v2 → runc. 파드 안에는 pause 컨테이너가 net · ipc · uts 를 붙들고, web · shell 컨테이너가 그걸 같이 쓴다](/assets/img/posts/k8s-advanced-kubelet-runtime.svg){: w="960" h="504" }
_kubelet 은 부탁만 하고, 실제로 만드는 건 런타임이다_

## 0. 따라 하기 전에

> [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 에서 그대로 따라 할 수 있다. `kubectl` 은 sudo 없이(1편 ②), **노드를 들여다보는 명령(`crictl`, `/proc`)은 sudo 로** 친다. 이번 편은 쿠버네티스가 깔린 **그 컴퓨터 안**에서 쳐야 한다.
> 실습은 **`lab` 네임스페이스** 안에서 하고, 끝(9장)에서 네임스페이스째 지운다.
> 여기서는 **보기만** 한다. `k3s` 나 containerd 를 재시작하는 명령은 쓰지 않는다. 컨테이너를 멈추는 명령(8장)도 이번에 만든 파드에만 쓴다.
{: .prompt-info }

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 kubectl 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

JSON 을 골라 보는 데 `jq` 를 쓴다. 없으면 먼저 깐다.

```bash
sudo apt install -y jq
```

YAML 은 **제목에 적힌 파일 이름**으로 저장하고 `kubectl apply -f 파일이름` 으로 올린다(1편 ③ 처럼 `nano 파일이름` 으로 열어 붙여 넣으면 된다).

## 1. kubelet 은 컨테이너를 직접 띄우지 않는다

[기초 2편]({% post_url 2026-11-30-k8s-basics-apply-flow %})의 마지막 단계는 "kubelet 이 컨테이너를 띄운다"였다. 더 정확히 말하면 kubelet 은 **컨테이너 런타임에게 부탁**한다. 둘 사이의 약속이 **CRI(Container Runtime Interface)** 다.

- CRI 는 gRPC 로 된 API 다. 함수 이름만 봐도 하는 일이 보인다: `RunPodSandbox`(파드 자리 만들기), `PullImage`, `CreateContainer`, `StartContainer`, `StopContainer`, `StopPodSandbox` …
- 이 API 를 알아듣는 런타임이면 무엇이든 끼울 수 있다. containerd 와 CRI-O 가 대표다. 예전에는 kubelet 안에 Docker 전용 코드(dockershim)가 있었는데 1.24 에서 빠졌다
- K3s 는 **containerd 를 안에 넣어서** 같이 띄운다. 그래서 따로 깔 필요가 없다

내 노드의 kubelet 이 어느 런타임에 붙어 있는지 확인해 보자. 노드 이름을 변수에 담고, kubelet 설정을 읽는다.

```bash
NODE=$(kubectl get node -o name | head -1 | cut -d/ -f2)
kubectl get --raw /api/v1/nodes/$NODE/proxy/configz | jq '.kubeletconfig | {containerRuntimeEndpoint, cgroupDriver}'
kubectl get node $NODE -o jsonpath='{.status.nodeInfo.containerRuntimeVersion}'; echo
```

```text
{
  "containerRuntimeEndpoint": "unix:///run/k3s/containerd/containerd.sock",
  "cgroupDriver": "systemd"
}
containerd://2.1.5-k3s1.32
```

kubelet 은 `/run/k3s/containerd/containerd.sock` 이라는 유닉스 소켓으로 containerd 에 말을 건다. `kubectl get node -o wide` 의 `CONTAINER-RUNTIME` 칸에 보이는 것도 이 값이다.

### crictl: kubelet 과 같은 눈으로 보기

`crictl` 은 **CRI 를 사람이 직접 부르는 도구**다. kubelet 이 containerd 에 묻는 것과 똑같은 API 로 묻기 때문에, kubelet 이 보는 그대로를 볼 수 있다. K3s 는 `k3s crictl` 로 같이 들어 있고, 소켓 위치도 알아서 맞춰 준다.

```bash
sudo k3s crictl version
```

```text
Version:  0.1.0
RuntimeName:  containerd
RuntimeVersion:  v2.1.5-k3s1.32
RuntimeApiVersion:  v1
```

> `docker ps` 로는 쿠버네티스 파드가 안 보인다. 같은 컴퓨터에 Docker 가 깔려 있어도 Docker 는 **자기 containerd** 를 따로 쓰고, K3s 는 자기 것을 쓴다. 이미지 저장소도 따로라서 `docker pull` 로 받은 이미지를 K3s 가 바로 쓰지 못한다.
{: .prompt-warning }

## 2. 파드 하나 띄우고 런타임 쪽에서 보기

컨테이너가 두 개인 파드를 만든다. `web` 은 nginx, `shell` 은 잠만 자는 busybox 다.

**duo.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: duo
  labels:
    app: duo
spec:
  containers:
  - name: web
    image: nginx:1.27
    resources:
      requests: {cpu: 10m, memory: 16Mi}
  - name: shell
    image: busybox:1.36
    command: ["sleep", "3600"]
    resources:
      requests: {cpu: 10m, memory: 8Mi}
```

```bash
kubectl apply -f duo.yaml
kubectl wait --for=condition=Ready pod/duo --timeout=120s
kubectl get pod duo -o wide
```

```text
pod/duo created
pod/duo condition met
NAME   READY   STATUS    RESTARTS   AGE   IP            NODE     NOMINATED NODE   READINESS GATES
duo    2/2     Running   0          2s    10.42.0.244   my-pc    <none>           <none>
```

IP 와 노드 이름은 컴퓨터마다 다르다. 이제 같은 파드를 런타임 쪽에서 본다. `crictl pods` 는 **파드 샌드박스**를, `crictl ps` 는 **컨테이너**를 보여 준다.

```bash
sudo k3s crictl pods --namespace lab
sudo k3s crictl ps --label io.kubernetes.pod.namespace=lab
```

```text
POD ID              CREATED             STATE               NAME                NAMESPACE           ATTEMPT             RUNTIME
20efe9ba15aa3       4 seconds ago       Ready               duo                 lab                 0                   (default)
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD
0e57ac28992da       b116e15507444       4 seconds ago       Running             shell               0                   20efe9ba15aa3       duo
e5c1af4474fcf       1e5f3c5b981a9       4 seconds ago       Running             web                 0                   20efe9ba15aa3       duo
```

ID 는 매번 다르다. 여기서 볼 것:

- 두 컨테이너의 `POD ID` 가 같다. 둘 다 샌드박스 `20efe9ba15aa3` 에 들어 있다
- `ATTEMPT` 칸이 있다. 이 샌드박스 · 컨테이너가 몇 번째로 다시 만들어진 것인지다(8장에서 바뀌는 걸 본다)
- `crictl` 은 쿠버네티스 네임스페이스를 **라벨**로 안다. 컨테이너마다 `io.kubernetes.pod.namespace`, `io.kubernetes.pod.name`, `io.kubernetes.container.name` 라벨이 붙어 있어서 `--label` 로 고를 수 있다

## 3. 샌드박스와 pause 컨테이너

**샌드박스(sandbox)** 는 "파드가 들어갈 자리"다. 컨테이너보다 먼저 만들어지고, 파드의 네트워크(IP)가 여기에 붙는다. 샌드박스를 자세히 보자. 아래 명령의 `POD=$(...)` 는 이름이 `duo` 인 샌드박스의 ID 를 변수에 담는다.

```bash
POD=$(sudo k3s crictl pods --namespace lab --name duo -q)
sudo k3s crictl inspectp $POD | jq '{state: .status.state, ip: .status.network.ip, pid: .info.pid, image: .info.image, ns: .info.runtimeSpec.linux.namespaces}'
```

```text
{
  "state": "SANDBOX_READY",
  "ip": "10.42.0.244",
  "pid": 1395994,
  "image": "docker.io/rancher/mirrored-pause:3.6",
  "ns": [
    {
      "type": "pid"
    },
    {
      "type": "ipc"
    },
    {
      "type": "uts"
    },
    {
      "type": "mount"
    },
    {
      "path": "/var/run/netns/cni-3c700edd-25c3-1499-069b-b3a401420047",
      "type": "network"
    }
  ]
}
```

샌드박스에도 **이미지**와 **프로세스 번호(pid)** 가 있다. 그 정체가 **pause 컨테이너**다.

```bash
ps -o pid,user,cmd -p $(sudo k3s crictl inspectp $POD | jq .info.pid)
```

```text
    PID USER     CMD
1395994 65535    /pause
```

`/pause` 는 정말로 **아무 일도 안 하고 잠만 자는** 아주 작은 프로그램이다(이미지 크기 300kB 쯤). 이게 하는 일은 하나다.

- 파드의 **network · ipc · uts namespace 를 만들어서 붙들고 있는다**
- 진짜 컨테이너(`web`, `shell`)는 새 namespace 를 만들지 않고 **pause 의 namespace 에 들어간다**

왜 이렇게 할까. 컨테이너는 죽었다 다시 뜰 수 있다. 만약 `web` 이 namespace 를 직접 만들었다면, `web` 이 죽는 순간 파드의 IP 도 같이 사라지고, 같은 파드의 `shell` 은 네트워크를 잃는다. 잠만 자서 **죽을 일이 없는 pause 가 namespace 를 맡고**, 나머지는 거기 들어가 쓰기 때문에 컨테이너가 다시 떠도 파드 IP 가 그대로다.

K3s 가 어떤 pause 이미지를 쓰는지는 containerd 설정에 적혀 있다. K3s 가 만들어 주는 파일이라 **읽기만** 한다(고치려면 `config.toml.tmpl` 을 따로 만든다).

```bash
sudo grep -A1 pinned_images /var/lib/rancher/k3s/agent/etc/containerd/config.toml
```

```text
[plugins.'io.containerd.cri.v1.images'.pinned_images]
  sandbox = "rancher/mirrored-pause:3.6"
```

`pinned` 는 "이미지 정리(GC) 때 지우지 마라"는 뜻이다. pause 이미지가 없으면 파드를 하나도 못 만들기 때문이다. 인터넷이 막힌 곳에 K3s 를 깔 때 이 이미지를 미리 넣어 둬야 하는 이유이기도 하다.

## 4. 파드 안에서 무엇을 같이 쓰나

정말 pause 의 namespace 를 같이 쓰는지, 리눅스가 알려 주는 namespace 번호로 확인한다. `/proc/<PID>/ns/` 안의 링크는 그 프로세스가 들어 있는 namespace 를 `net:[번호]` 꼴로 보여 준다. 아래 출력은 왼쪽이 종류, 오른쪽이 번호다. 번호가 같으면 같은 namespace 다.

세 프로세스(pause, nginx, sleep)의 PID 를 차례로 구한다. 컨테이너의 PID 는 `crictl inspect` 의 `.info.pid` 에 있다.

```bash
PAUSE=$(sudo k3s crictl inspectp $POD | jq .info.pid)
WEB=$(sudo k3s crictl inspect $(sudo k3s crictl ps --pod $POD --name web -q) | jq .info.pid)
SHELL_PID=$(sudo k3s crictl inspect $(sudo k3s crictl ps --pod $POD --name shell -q) | jq .info.pid)
for p in $PAUSE $WEB $SHELL_PID; do
  echo "== $(cat /proc/$p/comm)"
  sudo ls -l /proc/$p/ns | awk 'NR>1 {print $9, $11}' | grep -E '^(net|ipc|uts|pid|mnt) '
done
```

```text
== pause
ipc ipc:[4026534390]
mnt mnt:[4026534388]
net net:[4026534200]
pid pid:[4026534391]
uts uts:[4026534389]
== nginx
ipc ipc:[4026534390]
mnt mnt:[4026534412]
net net:[4026534200]
pid pid:[4026534413]
uts uts:[4026534389]
== sleep
ipc ipc:[4026534390]
mnt mnt:[4026534415]
net net:[4026534200]
pid pid:[4026534416]
uts uts:[4026534389]
```

번호는 컴퓨터마다 다르지만 **어느 줄이 같은지**는 똑같이 나와야 한다.

| namespace | 세 프로세스가 | 뜻 |
|---|---|---|
| `net` | **같다** | IP · 포트 · `localhost` 를 같이 쓴다 |
| `ipc` | **같다** | 공유 메모리 · 세마포어를 같이 쓴다 |
| `uts` | **같다** | hostname 이 같다 |
| `mnt` | 다르다 | 파일 시스템은 컨테이너마다 따로(이미지가 다르니까) |
| `pid` | 다르다 | 서로의 프로세스가 안 보인다(5장에서 바꿔 본다) |

컨테이너 설정에서도 확인할 수 있다. `shell` 컨테이너의 namespace 설정을 보면, 같이 쓰는 것들은 **pause 의 `/proc/<PID>/ns/...` 경로**를 가리킨다. "새로 만들지 말고 여기 들어가라"는 뜻이다.

```bash
sudo k3s crictl inspect $(sudo k3s crictl ps --pod $POD --name shell -q) | jq -c '.info.runtimeSpec.linux.namespaces[]'
```

```text
{"type":"pid"}
{"path":"/proc/1395994/ns/ipc","type":"ipc"}
{"path":"/proc/1395994/ns/uts","type":"uts"}
{"type":"mount"}
{"path":"/proc/1395994/ns/net","type":"network"}
{"type":"cgroup"}
```

`path` 의 숫자(1395994)가 위에서 본 pause 의 PID 와 같다. `path` 가 없는 `pid` · `mount` 는 새로 만든다는 뜻이다.

이제 컨테이너 안에서 직접 확인한다.

```bash
kubectl exec duo -c shell -- ip -4 addr show eth0          # IP: 파드 IP 와 같다
kubectl exec duo -c shell -- wget -qO- http://localhost:80 | head -4   # 옆 컨테이너 nginx 에 localhost 로
kubectl exec duo -c shell -- hostname                       # hostname: 파드 이름
kubectl exec duo -c shell -- ps                             # 프로세스: 자기 것만
```

```text
2: eth0@if128: <BROADCAST,MULTICAST,UP,LOWER_UP,M-DOWN> mtu 1450 qdisc noqueue qlen 1000
    inet 10.42.0.244/24 brd 10.42.0.255 scope global eth0
       valid_lft forever preferred_lft forever
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
duo
PID   USER     TIME  COMMAND
    1 root      0:00 sleep 3600
   25 root      0:00 ps
```

- `shell` 컨테이너에는 nginx 가 없는데 `localhost:80` 에서 nginx 첫 화면이 나온다. 네트워크가 하나라서다
- 그래서 **한 파드 안의 두 컨테이너는 같은 포트를 열 수 없다**. 둘 다 80 을 열면 뒤에 뜬 쪽이 `address already in use` 로 죽는다
- `ps` 에는 `sleep` 하나만 보인다. pid namespace 는 따로이고, 자기 namespace 안에서 `sleep` 이 PID 1 이다

## 5. shareProcessNamespace: pid 까지 같이 쓰기

`spec.shareProcessNamespace: true` 를 주면 pid namespace 도 pause 것을 같이 쓴다. 디버깅 사이드카가 옆 컨테이너의 프로세스를 봐야 할 때 쓴다.

**shared.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared
spec:
  shareProcessNamespace: true
  containers:
  - name: web
    image: nginx:1.27
    resources:
      requests: {cpu: 10m, memory: 16Mi}
  - name: shell
    image: busybox:1.36
    command: ["sleep", "3600"]
    resources:
      requests: {cpu: 10m, memory: 8Mi}
```

```bash
kubectl apply -f shared.yaml
kubectl wait --for=condition=Ready pod/shared --timeout=120s
kubectl exec shared -c shell -- ps
```

```text
pod/shared created
pod/shared condition met
PID   USER     TIME  COMMAND
    1 65535     0:00 /pause
    7 root      0:00 nginx: master process nginx -g daemon off;
   35 101       0:00 nginx: worker process
   36 101       0:00 nginx: worker process
  ...
   83 root      0:00 sleep 3600
   95 root      0:00 ps
```

nginx 워커는 CPU 코어 수만큼 떠서 줄 수가 컴퓨터마다 다르다(가운데를 줄였다).

- **PID 1 이 `/pause`** 다. pause 가 namespace 를 만든 첫 프로세스이기 때문이다. 숨어 있던 pause 가 여기서 처음 눈에 보인다
- `shell` 컨테이너에서 nginx 프로세스가 보인다. 같은 사용자 권한이면 `kill` 도 보낼 수 있다
- pause 는 PID 1 로서 **고아가 된 프로세스를 거둬 주는(좀비 정리)** 일도 한다

> 이걸 켜면 컨테이너의 1번 프로세스가 더 이상 PID 1 이 아니다. [기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}) 6장에서 본 "PID 1 은 SIGTERM 을 무시한다"는 이야기가 달라지고, `/proc/<PID>/root` 로 옆 컨테이너의 파일까지 보인다. 필요할 때만 켠다.
{: .prompt-warning }

## 6. 프로세스 사슬: kubelet → containerd → shim → runc

이번에는 노드의 프로세스 트리에서 이 파드를 찾아본다. pause 의 부모 프로세스부터 시작한다.

```bash
POD=$(sudo k3s crictl pods --namespace lab --name duo -q)
PAUSE=$(sudo k3s crictl inspectp $POD | jq .info.pid)
SHIM=$(ps -o ppid= -p $PAUSE | tr -d ' ')
ps -o pid,ppid,cmd -p $SHIM | cut -c1-120
pstree -a -p $SHIM | grep -v '{containerd-shim}' | cut -c1-60
```

```text
    PID    PPID CMD
1395875       1 /var/lib/rancher/k3s/data/<해시>/bin/containerd-shim-runc-v2 -namespace k8s.io -id 20efe9ba15aa3...
containerd-shim,1395875 -namespacek8
  |-nginx,1396173
  |   |-nginx,1396350
  |   |-nginx,1396352
  |   ...
  |-pause,1395994
  |-sleep,1396518 3600
```

(`<해시>` 는 K3s 버전마다 다른 긴 글자다.) 여기서 볼 것이 셋이다.

**① 파드 하나에 shim 하나.** `containerd-shim-runc-v2` 하나 밑에 pause · nginx · sleep 이 다 있다. 실행 인자의 `-id` 가 샌드박스 ID 와 같다. shim 은 컨테이너의 표준 입출력을 붙들고, 컨테이너가 끝나면 종료 코드를 받아 containerd 에 알려 준다.

**② shim 의 부모는 PID 1(systemd)이다.** containerd 의 자식이 아니다. shim 은 뜨자마자 containerd 에서 떨어져 나온다. 그래서 **containerd(또는 K3s)를 재시작해도 돌던 컨테이너는 죽지 않는다**. K3s 를 업그레이드할 때 파드가 그대로 살아 있는 이유가 이것이다.

**③ runc 는 안 보인다.** runc 는 shim 이 부르는 작은 프로그램으로, 리눅스 namespace 와 cgroup 을 만들고 그 안에서 컨테이너 프로세스를 시작한 뒤 **바로 끝난다**. 일을 마치고 사라지니 트리에 남지 않는다.

containerd 와 kubelet 은 어디 있을까. K3s 는 kubelet · API 서버 · 스케줄러를 `k3s server` 한 프로그램 안에 넣었고, containerd 는 그 자식으로 띄운다.

```bash
pstree -p $(pgrep -f 'k3s server' | head -1) | grep -o 'containerd([0-9]*)' | head -1
```

```text
containerd(2076)
```

정리하면 사슬은 이렇다.

| 단계 | 누구 | K3s 에서 |
|---|---|---|
| 부탁하는 쪽 | kubelet | `k3s server` 프로세스 안 |
| CRI 서버 | containerd | `k3s server` 의 자식, 소켓 `/run/k3s/containerd/containerd.sock` |
| 파드 관리 | containerd-shim-runc-v2 | 파드마다 하나, 부모는 PID 1 |
| 실제 생성 | runc | 만들고 바로 끝남 |
| 결과 | pause + 컨테이너들 | shim 의 자식 |

> 일반 쿠버네티스(kubeadm)에서는 kubelet 과 containerd 가 각각 systemd 서비스로 따로 돈다. 소켓도 보통 `/run/containerd/containerd.sock` 이다. 사슬 모양은 같다.
{: .prompt-tip }

## 7. 이미지: 누가 받고 어디 두나

이미지를 받는 것도 kubelet 이 CRI 의 `PullImage` 로 containerd 에 부탁하는 일이다. 노드에 있는 이미지는 `crictl images` 로 본다.

```bash
sudo k3s crictl images | grep -E 'IMAGE|pause|library/busybox|library/nginx'
```

```text
IMAGE                                            TAG                 IMAGE ID            SIZE
docker.io/library/busybox                        1.36                b116e15507444       2.22MB
docker.io/library/nginx                          1.27                1e5f3c5b981a9       72.4MB
docker.io/rancher/mirrored-pause                 3.6                 6270bb605e12e       301kB
```

`crictl ps` 의 `IMAGE` 칸(`b116e15507444`)이 여기 `IMAGE ID` 와 같다. YAML 에 `busybox:1.36` 이라고만 써도 앞에 `docker.io/library/` 가 붙는다. 짧은 이름은 Docker Hub 공식 이미지로 해석되기 때문이다.

노드에 **없는** 이미지를 쓰면 받는 과정이 이벤트에 남는다. busybox 의 다른 태그로 한 번만 돌고 끝나는 파드를 띄워 본다.

**pull-test.yaml**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pull-test
spec:
  restartPolicy: Never
  containers:
  - name: pull-test
    image: busybox:1.37
    command: ["true"]
    resources:
      requests: {cpu: 10m, memory: 8Mi}
```

```bash
kubectl apply -f pull-test.yaml
sleep 15
kubectl get events --field-selector involvedObject.name=pull-test --sort-by=.lastTimestamp
```

```text
pod/pull-test created
LAST SEEN   TYPE     REASON      OBJECT          MESSAGE
12s         Normal   Scheduled   pod/pull-test   Successfully assigned lab/pull-test to my-pc
12s         Normal   Pulling     pod/pull-test   Pulling image "busybox:1.37"
8s          Normal   Pulled      pod/pull-test   Successfully pulled image "busybox:1.37" in 3.541s (3.541s including waiting). Image size: 2222118 bytes.
8s          Normal   Created     pod/pull-test   Created container: pull-test
8s          Normal   Started     pod/pull-test   Started container pull-test
```

이미 받아 둔 이미지였다면 `Pulling` 대신 `Container image "busybox:1.37" already present on machine` 이 나온다. 태그가 `latest` 가 아니면 기본 `imagePullPolicy` 가 `IfNotPresent`("없을 때만 받기")이기 때문이다.

> 이미지는 **노드마다** 따로 받는다. 노드가 여러 대면 파드가 처음 가는 노드에서 또 받는다. 엣지처럼 회선이 느린 곳에서 파드가 한참 `ContainerCreating` 에 머무는 흔한 이유다.
{: .prompt-tip }

## 8. 다시 띄우기: 컨테이너만 vs 샌드박스째

[기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})에서 "컨테이너가 죽으면 kubelet 이 다시 띄운다"고 했다. 런타임 쪽에서 보면 다시 띄우는 방법이 **두 가지**다.

### 컨테이너 하나만 죽을 때

`duo` 의 `shell` 컨테이너를 런타임에서 직접 멈춰 본다. kubelet 몰래 컨테이너가 죽은 상황을 흉내 내는 것이다.

```bash
POD=$(sudo k3s crictl pods --namespace lab --name duo -q)
sudo k3s crictl stop $(sudo k3s crictl ps --pod $POD --name shell -q)
sleep 8
sudo k3s crictl ps -a --pod $POD
kubectl get pod duo -o wide
```

```text
0e57ac28992da89b2fa89010b635e8211be8835e0392cb15a2a3e7a3b17a4faf
CONTAINER           IMAGE               CREATED             STATE               NAME                ATTEMPT             POD ID              POD
17c7a2cf5e601       b116e15507444       7 seconds ago       Running             shell               1                   20efe9ba15aa3       duo
0e57ac28992da       b116e15507444       56 seconds ago      Exited              shell               0                   20efe9ba15aa3       duo
e5c1af4474fcf       1e5f3c5b981a9       56 seconds ago      Running             web                 0                   20efe9ba15aa3       duo
NAME   READY   STATUS    RESTARTS     AGE   IP            NODE     NOMINATED NODE   READINESS GATES
duo    2/2     Running   1 (8s ago)   57s   10.42.0.244   my-pc    <none>           <none>
```

- `shell` 은 **새 컨테이너**(`17c7a2cf5e601`, `ATTEMPT 1`)로 다시 떴다. 컨테이너를 "되살리는" 게 아니라 **새로 만든다**. 옛 컨테이너는 `Exited` 로 남는다(그래서 `kubectl logs --previous` 가 된다)
- `POD ID` 는 그대로다. 샌드박스는 안 건드렸다
- `web` 은 아무 일 없다. IP 도 그대로다
- `RESTARTS` 가 1 이 됐다

종료 이유도 보자.

```bash
kubectl get pod duo -o json | jq -r '.status.containerStatuses[] | "\(.name) restarts=\(.restartCount) last=\(.lastState.terminated.reason // "-")/\(.lastState.terminated.exitCode // "-")"'
```

```text
shell restarts=1 last=Error/137
web restarts=0 last=-/-
```

137 은 SIGKILL 이다. `crictl stop` 은 기다리는 시간(`--timeout`)을 안 주면 바로 SIGKILL 을 보낸다.

### 샌드박스가 죽을 때

이번에는 샌드박스(pause)째 멈춘다. 노드 재부팅이나 네트워크 설정 문제로 샌드박스가 망가진 상황과 같다.

```bash
POD=$(sudo k3s crictl pods --namespace lab --name duo -q)
sudo k3s crictl stopp $POD
sleep 15
sudo k3s crictl pods --namespace lab --name duo
kubectl get pod duo -o wide
kubectl get events --field-selector involvedObject.name=duo --sort-by=.lastTimestamp | tail -3
```

```text
Stopped sandbox 20efe9ba15aa3768f5642d89886f83873c26186f4b86e3893827db088fab42c2
POD ID              CREATED              STATE               NAME                NAMESPACE           ATTEMPT             RUNTIME
e620da08120bf       14 seconds ago       Ready               duo                 lab                 1                   (default)
20efe9ba15aa3       About a minute ago   NotReady            duo                 lab                 0                   (default)
NAME   READY   STATUS             RESTARTS      AGE   IP           NODE     NOMINATED NODE   READINESS GATES
duo    1/2     CrashLoopBackOff   2 (16s ago)   78s   10.42.0.15   my-pc    <none>           <none>
LAST SEEN   TYPE      REASON           OBJECT    MESSAGE
15s         Normal    SandboxChanged   pod/duo   Pod sandbox changed, it will be killed and re-created.
14s         Warning   BackOff          pod/duo   Back-off restarting failed container shell in pod duo_lab(179b26cd-...)
```

- 이벤트 `SandboxChanged`: kubelet 이 샌드박스가 죽은 걸 보고 **새 샌드박스**(`e620da08120bf`, `ATTEMPT 1`)를 만들었다
- 샌드박스가 새로 생겼으니 그 안의 **컨테이너도 전부** 다시 만든다. 아무 문제 없던 `web` 도 다시 떴다
- **IP 가 바뀌었다**(10.42.0.244 → 10.42.0.15). 파드 IP 는 샌드박스의 network namespace 에 붙어 있으니, 샌드박스가 바뀌면 IP 도 바뀐다
- `shell` 은 방금 한 번 죽었던 터라 다시 띄우기 전에 잠깐 기다린다(`CrashLoopBackOff`). [기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})의 10초 · 20초 · 40초 기다림이 여기서도 적용된다

20초쯤 더 기다렸다 다시 보면 둘 다 돌고 있다.

```bash
sleep 20
kubectl get pod duo
kubectl get pod duo -o json | jq -r '.status.containerStatuses[] | "\(.name) restarts=\(.restartCount)"'
```

```text
NAME   READY   STATUS    RESTARTS      AGE    IP           NODE     NOMINATED NODE   READINESS GATES
duo    2/2     Running   3 (39s ago)   101s   10.42.0.15   my-pc    <none>           <none>
shell restarts=2
web restarts=1
```

`RESTARTS` 3 은 두 컨테이너의 재시작 횟수를 더한 값이다. 그런데 **파드 자체는 같은 파드**다. 이름도, `AGE` 도 이어진다. 쿠버네티스 쪽에서 파드는 하나지만, 노드 쪽에서는 샌드박스가 두 번 만들어졌다.

| | 컨테이너만 죽음 | 샌드박스가 죽음 |
|---|---|---|
| 새로 만드는 것 | 그 컨테이너 하나 | pause + 컨테이너 전부 |
| 파드 IP | 그대로 | **바뀜** |
| 같은 파드의 다른 컨테이너 | 영향 없음 | 같이 다시 뜸 |
| 보이는 신호 | RESTARTS +1 | 이벤트 `SandboxChanged`, RESTARTS 가 컨테이너 수만큼 늘어남 |
| 흔한 원인 | 프로그램 종료 · OOM · liveness 실패 | 노드 재부팅, 런타임 · CNI 문제 |

> "파드를 지우지도 않았는데 IP 가 바뀌었다"면 샌드박스가 다시 만들어진 것이다. `kubectl get events` 에서 `SandboxChanged` 를 찾아본다. 파드 IP 를 어디 적어 두고 쓰면 안 되고 [서비스]({% post_url 2026-11-30-k8s-basics-service-config-storage %})를 거쳐야 하는 이유가 이것이다.
{: .prompt-tip }

## 9. 치우기

```bash
kubectl config set-context --current --namespace=default   # 기본 네임스페이스로 돌아감
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

`kubectl get namespace lab` 이 `NotFound` 를 내면 다 지워진 것이다.

런타임 쪽도 보자. 파드를 지운 직후에는 멈춘 샌드박스가 `NotReady` 로 잠깐 남아 있다가, **1분쯤 뒤 kubelet 이 알아서 치운다**(가비지 컬렉션).

```bash
sudo k3s crictl pods --namespace lab      # 바로: NotReady 가 남아 있을 수 있음
sleep 70
sudo k3s crictl pods --namespace lab -q | wc -l   # 1분 뒤: 0
```

```text
POD ID              CREATED             STATE               NAME                NAMESPACE           ATTEMPT             RUNTIME
e620da08120bf       2 minutes ago       NotReady            duo                 lab                 1                   (default)
20efe9ba15aa3       3 minutes ago       NotReady            duo                 lab                 0                   (default)
0
```

7장에서 받은 이미지는 노드에 남는다. 지우고 싶으면 이렇게 지운다. 마지막으로 YAML 파일도 지운다.

```bash
sudo k3s crictl rmi docker.io/library/busybox:1.37
rm duo.yaml shared.yaml pull-test.yaml
```

```text
Deleted: docker.io/library/busybox:1.37
```

## 10. 정리

- kubelet 은 컨테이너를 직접 띄우지 않고 **CRI(gRPC)** 로 런타임에게 부탁한다. K3s 의 런타임은 내장 containerd, 소켓은 `/run/k3s/containerd/containerd.sock`
- `sudo k3s crictl` 은 kubelet 과 같은 API 로 보는 도구다. `pods` = 샌드박스, `ps` = 컨테이너, `inspectp` · `inspect` 로 자세히
- 파드 = **샌드박스(pause) + 컨테이너들**. pause 가 net · ipc · uts namespace 를 붙들고, 컨테이너들은 거기 들어간다. 그래서 한 파드 안은 IP · `localhost` · 포트 · hostname 을 같이 쓰고, 파일 시스템과 프로세스는 따로다
- `shareProcessNamespace: true` 면 pid 도 같이 써서 pause 가 PID 1 로 보인다
- 사슬은 kubelet → containerd → **파드마다 shim 하나** → runc. shim 의 부모가 PID 1 이라 containerd 를 재시작해도 컨테이너는 산다
- 컨테이너가 죽으면 **새 컨테이너**를 만들고(샌드박스 · IP 그대로), 샌드박스가 죽으면 **전부 다시** 만든다(IP 바뀜, 이벤트 `SandboxChanged`)

다음 4편에서는 runc 가 만든 **cgroup** 쪽을 본다. `requests` · `limits` 가 노드의 cgroup 트리에서 어떤 파일 값이 되는지, 코어를 통째로 주는 CPU 매니저는 어떻게 동작하는지를 들여다본다.

{% include series.html %}
