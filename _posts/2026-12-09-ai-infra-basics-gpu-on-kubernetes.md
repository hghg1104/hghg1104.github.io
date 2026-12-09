---
title: "AI 인프라 기초 4 — 쿠버네티스에서 GPU 쓰기: 디바이스 플러그인 · 확장 자원 · 컨테이너 툴킷"
date: 2026-12-09 16:30:00 +0900
categories: [개발 도구 · 환경, AI 인프라]
tags: [ai-infra, gpu, kubernetes, device-plugin, extended-resource, nvidia-container-toolkit, runtimeclass, kind, nvkind]
toc: true
series: AI 인프라 기초
series_order: 4
image:
  path: /assets/img/posts/ai-infra-basics-gpu-on-kubernetes.svg
  alt: 쿠버네티스에서 GPU 파드가 뜨기까지 네 층. 맨 아래 GPU 와 드라이버, 그 위에 컨테이너에 GPU 를 꽂아 주는 컨테이너 툴킷, 그 위에 GPU 개수를 kubelet 에 알리는 디바이스 플러그인, 맨 위에 GPU 가 남은 노드를 고르는 스케줄러
---

[3편]({% post_url 2026-12-07-ai-infra-basics-power-energy %})까지는 GPU 한 장을 내 PC 에서 직접 봤다. 이제 그 GPU 를 **쿠버네티스에 붙인다.**

그런데 쿠버네티스는 **원래 GPU 를 모른다.** CPU 와 메모리는 처음부터 알지만, GPU 는 누군가 "이 노드에 GPU 가 1장 있다"고 알려 주고, 파드가 뜰 때 컨테이너 안에 GPU 를 **꽂아 줘야** 쓸 수 있다. 이 글은 그 "누군가"들을 하나씩 직접 설치하면서 본다.

끝까지 하면 이렇게 된다.

- GPU 파드가 **Pending 에 걸리는 이유**를 보고, 디바이스 플러그인을 깔아 풀어 본다
- `nvidia.com/gpu: 0.5` 가 **왜 안 되는지** 직접 확인한다
- `runtimeClassName` 하나 빼먹으면 **GPU 를 받고도 못 쓰는** 상황을 만들어 본다
- GPU 를 요청하지 않은 파드가 **몰래 GPU 를 쓰는 구멍**을 찾고, 막는다

전체 순서는 [0편 공부 지도]({% post_url 2026-12-07-ai-infra-study-roadmap %})에 있다.

## 1. GPU 파드가 뜨기까지 필요한 네 층

![쿠버네티스에서 GPU 파드가 뜨기까지 네 층: 드라이버 → 컨테이너 툴킷 → 디바이스 플러그인 → 스케줄러](/assets/img/posts/ai-infra-basics-gpu-on-kubernetes.svg){: w="960" h="504" }
_아래 층이 없으면 위 층은 아무것도 못 한다_

회사의 **공용 장비 대여**로 비유해 보자. 비싼 장비(GPU)를 직원(파드)들이 빌려 쓴다.

| 층 | 하는 일 | 비유 | 어디에 있나 |
|---|---|---|---|
| ① GPU 드라이버 | 리눅스가 GPU 를 쓸 수 있게 한다 | 장비 자체와 전원 | 노드(서버)에 설치 |
| ② **컨테이너 툴킷** | 컨테이너가 만들어질 때 GPU 장치 파일과 라이브러리를 **안에 넣어 준다** | 장비를 책상에 연결해 주는 기사 | 노드의 컨테이너 런타임(containerd) 옆 |
| ③ **디바이스 플러그인** | "이 노드에 GPU 몇 장" 을 kubelet 에 알리고, 파드에 **어느 GPU 를 줄지** 정한다 | 장비 대장을 관리하는 담당자 | 노드마다 파드 하나(DaemonSet) |
| ④ 스케줄러 · kubelet | GPU 가 남은 노드를 골라 파드를 보낸다 | 빈 장비가 있는 층으로 안내 | 쿠버네티스 기본 부품 |

④는 [기초 7편 스케줄러]({% post_url 2026-11-27-k8s-basics-scheduling %})에서, kubelet 과 컨테이너 런타임은 [심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})에서 봤다. 이번에 새로 보는 건 ②와 ③이다.

### 쿠버네티스에게 GPU 는 "확장 자원"이다

CPU · 메모리처럼 쿠버네티스가 처음부터 아는 자원 말고, 밖에서 이름을 붙여 알려 주는 자원을 **확장 자원**(extended resource)이라고 한다. NVIDIA GPU 의 이름은 `nvidia.com/gpu` 다.

[기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})에서 CPU · 메모리를 요청할 때와 비교하면 규칙이 꽤 다르다.

| | CPU | 메모리 | 확장 자원(GPU) |
|---|---|---|---|
| 쪼개서 요청 | `cpu: 500m`(0.5개) 된다 | `128Mi` 처럼 자유롭게 | **정수만.** `0.5` 는 거부 |
| requests 와 limits | 따로 줄 수 있다 | 따로 줄 수 있다 | **같아야 한다**(보통 limits 만 쓴다) |
| 노드보다 많이 약속(오버커밋) | 된다 | 된다 | **안 된다** |
| 넘게 쓰면 | 느려진다(스로틀) | OOMKilled | 쿠버네티스는 **모른다** |

왜 이렇게 다를까? CPU 는 리눅스 커널이 cgroup 으로 "이 컨테이너는 0.5개만" 하고 **시간을 나눠** 줄 수 있다. GPU 는 커널이 그런 걸 해 주지 않는다. 쿠버네티스 입장에서 GPU 는 **"있다 / 없다"만 셀 수 있는 물건**이다. 그래서 장 단위로만 주고받는다. 한 장을 나누고 싶으면 다른 방법이 필요한데, 그게 [5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %})이다.

## 2. 실습 환경

실습은 **A30 GPU 한 장이 달린 리눅스 서버** 안에 만든 연습용 클러스터에서 했다. 서버 하나 위에 쿠버네티스 노드 4개를 컨테이너로 띄우는 [kind](https://kind.sigs.k8s.io/)(Kubernetes IN Docker)를 쓰고, GPU 를 kind 노드에 넘겨주는 도구인 [nvkind](https://github.com/NVIDIA/nvkind) 를 같이 썼다.

| 노드 | GPU |
|---|---|
| `lab-gpu-control-plane` | 없음(컨트롤 플레인) |
| `lab-gpu-worker` | **A30 1장** |
| `lab-gpu-worker2` · `lab-gpu-worker3` | 없음 |

> GPU 가 있는 리눅스 PC 나 서버가 있으면 똑같이 따라 할 수 있다. GPU 가 없으면 출력만 따라 읽어도 흐름은 다 보인다. 이미 K3s 를 쓰고 있다면 kind 대신 K3s 에서 해도 된다(아래 5장 참고).
{: .prompt-info }

### 클러스터 만들기 (한 번만)

필요한 것: NVIDIA 드라이버, Docker, [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html), [kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation), [nvkind](https://github.com/NVIDIA/nvkind), kubectl.

Docker 가 GPU 를 쓰게 설정한다.

```bash
sudo nvidia-ctk runtime configure --runtime=docker --set-as-default --cdi.enabled
sudo nvidia-ctk config --set accept-nvidia-visible-devices-as-volume-mounts=true --in-place
sudo systemctl restart docker
```

> 같은 서버에서 이미 K3s 같은 쿠버네티스가 돌고 있다면 조심하자. Docker 는 처음 켜질 때 방화벽의 FORWARD 기본 정책을 DROP 으로 바꿀 수 있고, 그러면 기존 클러스터의 파드 통신이 끊길 수 있다. `/etc/docker/daemon.json` 에 `"ip-forward-no-drop": true` 를 넣고 Docker 를 켜면 이걸 막을 수 있다. 설치 전후로 `sudo iptables -S FORWARD | head -1` 이 같은지 확인한다.
{: .prompt-warning }

클러스터 설계도를 만든다. GPU 를 붙일 노드에만 라벨과 `extraMounts` 를 준다. `/dev/null` 을 특정 경로에 붙이는 건 nvkind 가 정한 표시 방법으로, "0번 GPU 를 이 노드에 넘겨라"는 뜻이다.

```bash
mkdir -p ~/lab-gpu && cd ~/lab-gpu
cat > cluster.tmpl.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: lab-gpu
nodes:
- role: control-plane
- role: worker
  labels:
    nvidia.com/gpu.present: "true"
  extraMounts:
  - hostPath: /dev/null
    containerPath: /var/run/nvidia-container-devices/0
- role: worker
- role: worker
EOF
nvkind cluster create --config-template cluster.tmpl.yaml --wait 300s
```

nvkind 는 kind 로 클러스터를 만들고, GPU 노드 안에 컨테이너 툴킷을 깔고, 그 노드의 containerd 에 `nvidia` 라는 런타임을 등록해 준다. 마지막으로 파드가 그 런타임을 고를 수 있게 **RuntimeClass** 를 하나 만든다. 혹시 이 단계가 빠졌으면 직접 만든다.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata:
  name: nvidia
handler: nvidia
EOF
kubectl get nodes
kubectl get runtimeclass
```

```text
NAME                    STATUS   ROLES           AGE   VERSION
lab-gpu-control-plane   Ready    control-plane   28h   v1.37.0
lab-gpu-worker          Ready    <none>          28h   v1.37.0
lab-gpu-worker2         Ready    <none>          28h   v1.37.0
lab-gpu-worker3         Ready    <none>          28h   v1.37.0
NAME     HANDLER   AGE
nvidia   nvidia    28h
```

> **이렇게 나오면 맞다**: 노드 4개가 모두 Ready, RuntimeClass `nvidia` 가 하나 있다. kind 는 만든 클러스터의 접속 정보를 `~/.kube/config` 에 쓴다. 다른 클러스터를 쓰던 `~/.kube/config` 가 있었다면 현재 컨텍스트가 바뀌니 `kubectl config current-context` 로 확인하자.
{: .prompt-info }

이제 실습용 네임스페이스를 만든다. 이 글의 파드는 전부 `lab` 에 만든다.

```bash
kubectl create ns lab
```

## 3. 실습 ① 플러그인 없이 GPU 를 달라고 하면

GPU 1장을 요청하는 파드다. 뜨면 GPU 목록을 찍고 1시간 잔다.

```bash
cat > gpu-pod.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: gpu-pod
  namespace: lab
spec:
  runtimeClassName: nvidia          # GPU 를 넣어 주는 런타임으로 띄워라
  restartPolicy: Never
  containers:
  - name: cuda
    image: nvidia/cuda:13.2.0-base-ubuntu24.04
    command: ["sh", "-c", "nvidia-smi -L; sleep 3600"]
    resources:
      limits:
        nvidia.com/gpu: 1            # GPU 1장
EOF
kubectl get node lab-gpu-worker -o jsonpath='{.status.capacity}'; echo
kubectl apply -f gpu-pod.yaml
kubectl get pod gpu-pod -n lab
kubectl describe pod gpu-pod -n lab | sed -n '/Events:/,$p'
```

```text
{"cpu":"20","ephemeral-storage":"3935709487104","hugepages-1Gi":"0","hugepages-2Mi":"0","memory":"131333384Ki","pods":"110"}
pod/gpu-pod created
NAME      READY   STATUS    RESTARTS   AGE
gpu-pod   0/1     Pending   0          8s
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  8s    default-scheduler  0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 Insufficient nvidia.com/gpu. preemption: 0/4 nodes are available: 4 Preemption is not helpful for scheduling.
```

GPU 가 달린 노드인데도 `capacity` 에 `nvidia.com/gpu` 가 **아예 없다.** 아무도 알려 주지 않았으니 쿠버네티스 입장에선 GPU 가 0장이다. 스케줄러 메시지를 읽어 보면:

- `1 node(s) had untolerated taint(s)`: 컨트롤 플레인 노드는 일반 파드를 안 받는다
- `3 Insufficient nvidia.com/gpu`: 나머지 3개 노드 모두 GPU 가 "부족"(0장)

> 파드는 지우지 말고 그대로 둔다. 다음 단계에서 플러그인을 깔면 이 파드가 저절로 뜬다.
{: .prompt-tip }

## 4. 실습 ② 디바이스 플러그인 깔기

NVIDIA 디바이스 플러그인은 [공식 저장소](https://github.com/NVIDIA/k8s-device-plugin)에 Helm 차트와 YAML 이 있다. 여기서는 안에 무엇이 있는지 보려고 YAML 을 직접 쓴다. 공식 예시 YAML 에 두 줄(`runtimeClassName`, `nodeSelector`)만 더했다.

```bash
cat > device-plugin.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nvidia-device-plugin
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: nvidia-device-plugin
  template:
    metadata:
      labels:
        name: nvidia-device-plugin
    spec:
      runtimeClassName: nvidia                 # 플러그인도 GPU 를 봐야 하니 nvidia 런타임으로
      nodeSelector:
        nvidia.com/gpu.present: "true"         # GPU 노드에만 띄운다
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
      priorityClassName: system-node-critical
      containers:
      - name: nvidia-device-plugin
        image: nvcr.io/nvidia/k8s-device-plugin:v0.20.2
        securityContext:
          allowPrivilegeEscalation: false
          capabilities:
            drop: ["ALL"]
        volumeMounts:
        - name: device-plugins
          mountPath: /var/lib/kubelet/device-plugins   # kubelet 과 대화하는 소켓이 있는 곳
      volumes:
      - name: device-plugins
        hostPath:
          path: /var/lib/kubelet/device-plugins
          type: Directory
EOF
kubectl apply -f device-plugin.yaml
kubectl rollout status ds/nvidia-device-plugin -n kube-system
kubectl logs -n kube-system -l name=nvidia-device-plugin --tail=5
```

```text
daemonset.apps/nvidia-device-plugin created
daemon set "nvidia-device-plugin" successfully rolled out
I1209 07:39:49.170778       1 plugin-manager.go:50] Using device discovery strategy: nvml
I1209 07:39:49.180109       1 server.go:198] Starting GRPC server for 'nvidia.com/gpu'
I1209 07:39:49.180611       1 server.go:142] Starting to serve 'nvidia.com/gpu' on /var/lib/kubelet/device-plugins/nvidia-gpu.sock
I1209 07:39:49.182277       1 server.go:149] Registered device plugin for 'nvidia.com/gpu' with Kubelet
I1209 07:39:49.183821       1 health.go:64] Ignoring the following XIDs for health checks: map[13:true 31:true 43:true 45:true 68:true 109:true]
```

로그가 플러그인이 하는 일을 그대로 말해 준다.

1. **NVML**(NVIDIA 관리 라이브러리, `nvidia-smi` 가 쓰는 것)로 GPU 를 찾는다
2. `nvidia-gpu.sock` 이라는 소켓 파일을 만들고 **gRPC 서버**를 연다
3. kubelet 에게 "`nvidia.com/gpu` 는 내가 맡는다"고 **등록**한다
4. GPU 고장 신호(XID)를 지켜본다. 고장 나면 그 GPU 를 "못 씀"으로 알린다

이후로 kubelet 은 이 소켓으로 플러그인에게 묻는다. "GPU 몇 장 있어?"(`ListAndWatch`), "이 파드에 GPU 하나 줘야 하는데 어떻게 넣어?"(`Allocate`). 이 대화 규칙이 쿠버네티스의 [디바이스 플러그인 API](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)다. NVIDIA 말고 다른 회사 가속기(NPU 등)도 같은 규칙으로 붙는다.

### GPU 가 보이기 시작한다

```bash
kubectl get nodes -o custom-columns='NAME:.metadata.name,GPU:.status.allocatable.nvidia\.com/gpu'
kubectl get pod gpu-pod -n lab -o wide
kubectl describe pod gpu-pod -n lab | sed -n '/Events:/,$p'
kubectl logs gpu-pod -n lab
```

```text
NAME                    GPU
lab-gpu-control-plane   <none>
lab-gpu-worker          1
lab-gpu-worker2         <none>
lab-gpu-worker3         <none>
NAME      READY   STATUS    RESTARTS   AGE   IP           NODE             NOMINATED NODE   READINESS GATES
gpu-pod   1/1     Running   0          41s   <파드 IP>    lab-gpu-worker   <none>           <none>
Events:
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  41s   default-scheduler  0/4 nodes are available: 1 node(s) had untolerated taint(s), 3 Insufficient nvidia.com/gpu. ...
  Normal   Scheduled         17s   default-scheduler  Successfully assigned lab/gpu-pod to lab-gpu-worker
  Normal   Pulling           16s   kubelet            Pulling image "nvidia/cuda:13.2.0-base-ubuntu24.04"
  Normal   Pulled            9s    kubelet            Successfully pulled image "nvidia/cuda:13.2.0-base-ubuntu24.04" in 7.5s (7.5s including waiting). Image size: 184334605 bytes.
  Normal   Created           9s    kubelet            Container created
  Normal   Started           9s    kubelet            Container started
GPU 0: NVIDIA A30 (UUID: GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)
```

> **이렇게 나오면 맞다**: GPU 노드에만 `1`, 파드는 Running, 로그에 GPU 이름이 찍힌다. 이벤트를 보면 Pending 이던 파드가 플러그인이 뜬 뒤 **저절로** Scheduled 됐다. 스케줄러가 계속 다시 시도하고 있었기 때문이다.
{: .prompt-info }

플러그인이 컨테이너에 무엇을 넣었는지 본다.

```bash
kubectl exec gpu-pod -n lab -- sh -c 'env | grep NVIDIA_VISIBLE'
kubectl describe node lab-gpu-worker | grep -A9 'Allocated resources' | grep -E 'Resource|nvidia'
```

```text
NVIDIA_VISIBLE_DEVICES=GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
  Resource           Requests   Limits
  nvidia.com/gpu     1          1
```

플러그인은 `Allocate` 요청을 받으면 **"이 GPU 를 넣어라"는 표시**를 컨테이너에 붙인다. 지금은 `NVIDIA_VISIBLE_DEVICES` 라는 환경 변수에 GPU 고유 번호(UUID)를 적었다. 그러면 ②층 컨테이너 툴킷이 컨테이너를 만들 때 이 표시를 보고 해당 GPU 의 장치 파일과 드라이버 라이브러리를 넣어 준다. **플러그인은 "누구에게 어느 GPU", 툴킷은 "실제로 꽂기"** 로 일이 나뉜다.

## 5. 실습 ③ 규칙 확인하기

### 두 번째 파드는? — 통째로 하나씩

GPU 는 1장인데 하나 더 달라고 해 본다.

```bash
sed 's/name: gpu-pod/name: gpu-pod2/' gpu-pod.yaml | kubectl apply -f -
kubectl get pods -n lab
```

```text
pod/gpu-pod2 created
NAME       READY   STATUS    RESTARTS   AGE
gpu-pod    1/1     Running   0          53s
gpu-pod2   0/1     Pending   0          5s
```

`gpu-pod` 가 GPU 를 거의 안 쓰고 자고 있어도 **한 장을 통째로** 가지고 있다. 두 번째 파드는 첫 번째가 끝날 때까지 기다린다. [0편]({% post_url 2026-12-07-ai-infra-study-roadmap %})에서 "GPU 를 놀리는 시간이 많다"고 한 게 이 상황이다.

### 반 장은? — 정수만

```bash
sed 's/name: gpu-pod/name: gpu-half/; s/nvidia.com\/gpu: 1/nvidia.com\/gpu: 0.5/' gpu-pod.yaml | kubectl apply -f -
```

```text
The Pod "gpu-half" is invalid:
* spec.containers[0].resources.limits[nvidia.com/gpu]: Invalid value: "500m": must be an integer
* spec.containers[0].resources.requests[nvidia.com/gpu]: Invalid value: "500m": must be an integer
```

API 서버가 **만들기 전에** 거절한다. `0.5` 를 `500m` 으로 읽고 "정수여야 한다"고 한다. limits 만 썼는데 requests 오류도 같이 나온 건, limits 만 쓰면 requests 가 같은 값으로 자동으로 채워지기 때문이다.

### requests 와 limits 가 다르면?

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: gpu-req
  namespace: lab
spec:
  runtimeClassName: nvidia
  containers:
  - name: cuda
    image: nvidia/cuda:13.2.0-base-ubuntu24.04
    command: ["sleep", "3600"]
    resources:
      requests:
        nvidia.com/gpu: 1
      limits:
        nvidia.com/gpu: 2
EOF
```

```text
The Pod "gpu-req" is invalid: spec.containers[0].resources.requests: Invalid value: "1": must be equal to nvidia.com/gpu limit of 2
```

확장 자원은 오버커밋이 안 되니 **requests = limits** 여야 한다. 그래서 GPU 는 보통 `limits` 만 적는다.

### runtimeClassName 을 빼먹으면? — 받고도 못 쓴다

자주 하는 실수다. GPU 는 요청하는데 `runtimeClassName` 을 안 쓴 파드를 만든다. 자리가 나야 뜨니 `gpu-pod2` 는 지운다.

```bash
kubectl delete pod gpu-pod2 -n lab
cat > no-rc.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: no-rc
  namespace: lab
spec:
  restartPolicy: Never
  containers:
  - name: cuda
    image: nvidia/cuda:13.2.0-base-ubuntu24.04
    command: ["sh", "-c", "nvidia-smi -L || echo NO_GPU; env | grep NVIDIA_VISIBLE"]
    resources:
      limits:
        nvidia.com/gpu: 1
EOF
kubectl apply -f no-rc.yaml
kubectl delete pod gpu-pod -n lab      # GPU 자리를 비워 준다. 30초쯤 걸린다
kubectl get pods -n lab
kubectl logs no-rc -n lab
```

```text
NAME    READY   STATUS      RESTARTS   AGE
no-rc   0/1     Completed   0          54s
sh: 1: nvidia-smi: not found
NO_GPU
NVIDIA_VISIBLE_DEVICES=GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

쿠버네티스 쪽에서는 **GPU 를 이 파드에 줬다**(환경 변수에 UUID 가 있다). 그런데 컨테이너는 기본 런타임(runc)으로 떠서, 그 표시를 읽고 GPU 를 꽂아 줄 툴킷이 끼어들 틈이 없었다. 결과는 **GPU 한 장을 잡아 놓고 못 쓰는 파드**다. 다른 파드는 이 GPU 를 못 받으니 손해가 두 배다.

> `gpu-pod` 를 지울 때 30초쯤 걸리는 건 `sh -c "…; sleep 3600"` 이 종료 신호(SIGTERM)를 무시하기 때문이다. 30초 기다렸다가 강제로 끈다. [실습 3편]({% post_url 2026-12-08-k8s-lab-break-and-fix %})에서 본 그 현상이다.
{: .prompt-tip }

**K3s 를 쓴다면**: K3s 는 노드에 NVIDIA 컨테이너 런타임이 깔려 있으면 알아서 containerd 에 등록하고 `nvidia` RuntimeClass 도 만들어 준다([K3s 문서](https://docs.k3s.io/advanced#nvidia-container-runtime)). 그래도 파드에 `runtimeClassName: nvidia` 를 적어야 하는 건 같다. 런타임을 아예 기본값으로 바꿔 두는 방법도 있지만, 그러면 GPU 와 상관없는 파드까지 전부 NVIDIA 런타임을 거친다.

## 6. 실습 ④ GPU 를 요청 안 한 파드가 GPU 를 쓴다?

4장에서 플러그인이 쓴 표시가 **환경 변수**(`NVIDIA_VISIBLE_DEVICES`)였다. 그럼 누가 그 환경 변수를 **직접** 적으면 어떻게 될까?

먼저 GPU 를 정상적으로 잡은 파드를 하나 띄워 둔다.

```bash
kubectl delete pod no-rc -n lab
kubectl apply -f gpu-pod.yaml
```

그리고 GPU 를 **요청하지 않고** 환경 변수만 적은 파드를 만든다.

```bash
cat > sneaky.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: sneaky
  namespace: lab
spec:
  runtimeClassName: nvidia
  nodeSelector:
    nvidia.com/gpu.present: "true"
  restartPolicy: Never
  containers:
  - name: cuda
    image: nvidia/cuda:13.2.0-base-ubuntu24.04
    command: ["nvidia-smi", "-L"]
    env:
    - name: NVIDIA_VISIBLE_DEVICES      # GPU 요청(limits) 없이 이것만 적었다
      value: all
EOF
kubectl apply -f sneaky.yaml
kubectl get pods -n lab -o wide
kubectl logs sneaky -n lab
kubectl describe node lab-gpu-worker | grep 'nvidia.com/gpu' | tail -1
```

```text
NAME      READY   STATUS      RESTARTS   AGE   IP          NODE             ...
gpu-pod   1/1     Running     0          32s   <파드 IP>   lab-gpu-worker   ...
sneaky    0/1     Completed   0          12s   <파드 IP>   lab-gpu-worker   ...
GPU 0: NVIDIA A30 (UUID: GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)
  nvidia.com/gpu     1          1
```

**GPU 를 요청하지 않은 `sneaky` 가 GPU 를 봤다.** 그것도 `gpu-pod` 가 이미 통째로 잡고 있는 그 GPU 를. 쿠버네티스 장부에는 여전히 GPU 1장, `gpu-pod` 것으로만 적혀 있다. 툴킷은 "누가 이 환경 변수를 적었나"를 구분하지 않고, 적혀 있으면 넣어 준다.

여러 팀이 같이 쓰는 클러스터라면 이건 **구멍**이다. 장부에 안 잡히는 GPU 사용이 생기고, 남의 GPU 메모리를 빼앗아 그쪽 작업을 죽일 수도 있다.

> 처음 시험할 때는 `nodeSelector` 없이 만들었다. 그랬더니 `sneaky` 가 GPU 없는 `lab-gpu-worker3` 로 가서 `no runtime for "nvidia" is configured` 오류로 멈췄다. GPU 를 요청하지 않으니 스케줄러는 GPU 노드로 보낼 이유가 없다. RuntimeClass 에 `scheduling.nodeSelector` 를 적어 두면 "이 런타임을 쓰는 파드는 이 노드들로만" 을 강제할 수 있다([문서](https://kubernetes.io/docs/concepts/containers/runtime-class/#scheduling)).
{: .prompt-tip }

### 구멍 막기: 환경 변수 대신 "파일로 표시"

막는 방법은 [디바이스 플러그인 문서](https://github.com/NVIDIA/k8s-device-plugin#configuration-option-details)에 있다. 두 군데를 바꾼다.

1. **툴킷**: 일반(비특권) 컨테이너가 환경 변수로 GPU 를 요청하면 **무시**하게 한다
2. **플러그인**: 표시 방법을 환경 변수 대신 **볼륨 마운트**(`volume-mounts`)로 바꾼다. 파드 YAML 로는 흉내 낼 수 없는, 플러그인만 붙일 수 있는 표시다

①은 GPU 노드 안의 툴킷 설정 파일을 고친다. kind 노드는 컨테이너라서 `docker exec` 로 들어간다. 이 설정은 노드 컨테이너 안의 파일이라 **서버 자체의 Docker 설정은 바뀌지 않는다.**

```bash
docker exec lab-gpu-worker nvidia-ctk config --in-place \
  --set accept-nvidia-visible-devices-envvar-when-unprivileged=false \
  --set accept-nvidia-visible-devices-as-volume-mounts=true
docker exec lab-gpu-worker grep -n accept /etc/nvidia-container-runtime/config.toml
```

```text
1:accept-nvidia-visible-devices-as-volume-mounts = true
2:accept-nvidia-visible-devices-envvar-when-unprivileged = false
```

②는 플러그인에 환경 변수 하나를 준다.

```bash
kubectl set env ds/nvidia-device-plugin -n kube-system DEVICE_LIST_STRATEGY=volume-mounts
kubectl rollout status ds/nvidia-device-plugin -n kube-system
kubectl get node lab-gpu-worker -o jsonpath='{.status.allocatable.nvidia\.com/gpu}'; echo
```

```text
0
```

**GPU 가 0장이 됐다.** 플러그인 로그를 보자.

```bash
kubectl logs -n kube-system -l name=nvidia-device-plugin --tail=3
```

```text
E1209 07:43:00.442437       1 factory.go:102] You can learn how to set the runtime at: https://github.com/NVIDIA/k8s-device-plugin#quick-start
E1209 07:43:00.442439       1 factory.go:103] If this is not a GPU node, you should set up a toleration or nodeSelector to only deploy this plugin on GPU nodes
E1209 07:43:00.442509       1 main.go:198] error starting plugins: error getting plugins: unable to create plugins: failed to construct resource managers: nvml init failed: ERROR_LIBRARY_NOT_FOUND
```

구멍을 막았더니 **플러그인 자신이 막혔다.** 플러그인도 GPU 를 세려면 NVML 라이브러리가 필요한데, 그동안은 플러그인 이미지에 들어 있는 `NVIDIA_VISIBLE_DEVICES=all` **환경 변수로** 받아 왔던 것이다. ①에서 그 길을 막았으니 플러그인도 못 받는다.

툴킷 설정 이름이 힌트다. 환경 변수를 무시하는 건 **비특권**(unprivileged) 컨테이너일 때뿐이다. 플러그인은 노드의 장치를 관리하는 **시스템 부품**이니 특권(privileged)으로 돌린다. NVIDIA 공식 YAML 중에도 특권으로 도는 버전이 있다. `device-plugin.yaml` 의 `securityContext` 부분을 이렇게 바꾼다.

```yaml
        env:
        - name: DEVICE_LIST_STRATEGY
          value: volume-mounts
        securityContext:
          privileged: true
```

바꾼 뒤의 `device-plugin.yaml` 전체다.

```bash
cat > device-plugin.yaml <<'EOF'
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: nvidia-device-plugin
  namespace: kube-system
spec:
  selector:
    matchLabels:
      name: nvidia-device-plugin
  template:
    metadata:
      labels:
        name: nvidia-device-plugin
    spec:
      runtimeClassName: nvidia
      nodeSelector:
        nvidia.com/gpu.present: "true"
      tolerations:
      - key: nvidia.com/gpu
        operator: Exists
        effect: NoSchedule
      priorityClassName: system-node-critical
      containers:
      - name: nvidia-device-plugin
        image: nvcr.io/nvidia/k8s-device-plugin:v0.20.2
        env:
        - name: DEVICE_LIST_STRATEGY
          value: volume-mounts
        securityContext:
          privileged: true
        volumeMounts:
        - name: device-plugins
          mountPath: /var/lib/kubelet/device-plugins
      volumes:
      - name: device-plugins
        hostPath:
          path: /var/lib/kubelet/device-plugins
          type: Directory
EOF
kubectl apply -f device-plugin.yaml
kubectl rollout status ds/nvidia-device-plugin -n kube-system
kubectl get node lab-gpu-worker -o jsonpath='{.status.allocatable.nvidia\.com/gpu}'; echo
```

```text
1
```

다시 시험한다. 앞의 파드는 지우고 새로 만든다.

```bash
kubectl delete pod gpu-pod sneaky -n lab
kubectl apply -f gpu-pod.yaml
kubectl apply -f sneaky.yaml
kubectl get pods -n lab
kubectl logs gpu-pod -n lab
kubectl exec gpu-pod -n lab -- sh -c 'env | grep NVIDIA_VISIBLE; ls /var/run/nvidia-container-devices/'
kubectl describe pod sneaky -n lab | grep 'Message:'
```

```text
NAME      READY   STATUS       RESTARTS   AGE
gpu-pod   1/1     Running      0          48s
sneaky    0/1     StartError   0          36s
GPU 0: NVIDIA A30 (UUID: GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx)
NVIDIA_VISIBLE_DEVICES=/var/run/nvidia-container-devices
GPU-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
void
      Message:      failed to create containerd task: ... exec: "nvidia-smi": executable file not found in $PATH
```

> **이렇게 나오면 맞다**: `gpu-pod` 는 GPU 를 그대로 쓰고, `sneaky` 는 GPU 가 안 들어와서 `nvidia-smi` 조차 없다(StartError). `gpu-pod` 의 표시가 환경 변수 값(UUID) 대신 **`/var/run/nvidia-container-devices/` 아래 파일 이름**으로 바뀐 게 보인다.
{: .prompt-info }

정리하면 이렇다.

| | 표시 방법 | 파드가 흉내 낼 수 있나 |
|---|---|---|
| 처음(`envvar`) | 환경 변수 `NVIDIA_VISIBLE_DEVICES=<UUID>` | 있다. YAML 에 env 만 적으면 된다 |
| 바꾼 뒤(`volume-mounts`) | `/var/run/nvidia-container-devices/<UUID>` 파일 | 없다. kubelet 이 플러그인 응답대로만 붙인다 |

> 요즘은 표시 방법으로 **CDI**(Container Device Interface)를 쓰는 쪽으로 옮겨 가고 있다. "이 장치를 쓰려면 이 파일들을 넣어라"를 표준 형식으로 적어 두는 방식이다. 플러그인의 `DEVICE_LIST_STRATEGY` 에 `cdi-annotations` · `cdi-cri` 같은 값이 그것이다. 원리는 같다. **플러그인만 할 수 있는 표시**로 GPU 를 준다.
{: .prompt-tip }

## 7. 끝정리

실습 파드와 네임스페이스를 지운다. 디바이스 플러그인은 [5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %})에서 그대로 쓰니 남겨 둔다.

```bash
kubectl delete ns lab
```

클러스터를 통째로 지우려면:

```bash
kind delete cluster --name lab-gpu
```

## 8. 정리

| 질문 | 답 |
|---|---|
| 쿠버네티스는 GPU 를 아나? | 모른다. **디바이스 플러그인**이 kubelet 에 `nvidia.com/gpu` 개수를 알려 줘야 보인다 |
| 확장 자원 규칙은? | 정수만, requests = limits, 오버커밋 없음. 그래서 GPU 는 **장 단위로 통째로** 준다 |
| 플러그인이 하는 일은? | GPU 세기(`ListAndWatch`), 파드에 줄 GPU 정하고 표시 붙이기(`Allocate`), 고장 감시 |
| 실제로 GPU 를 꽂는 건? | **컨테이너 툴킷**. 표시를 보고 장치 파일 · 라이브러리를 넣는다 |
| `runtimeClassName` 을 빼먹으면? | GPU 는 배정되는데 컨테이너에 안 들어온다. 한 장을 잡고 못 쓴다 |
| 환경 변수 구멍은? | `NVIDIA_VISIBLE_DEVICES` 를 직접 적으면 요청 없이 GPU 를 쓴다. 툴킷은 비특권 환경 변수 무시, 플러그인은 `volume-mounts`(또는 CDI), 플러그인 자신은 특권으로 |

## 다음 편

지금은 GPU 1장을 파드 하나가 통째로 가진다. 자고 있어도 놓지 않는다. [5편]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %})에서는 이 한 장을 **여럿이 나눠 쓰는 방법**(time-slicing · MPS · MIG · HAMi)을 비교하고, time-slicing 으로 4개 파드가 한 장을 같이 쓰면 얼마나 느려지는지, 메모리는 어떻게 되는지 직접 잰다.

## 참고

- [Kubernetes — Device Plugins](https://kubernetes.io/docs/concepts/extend-kubernetes/compute-storage-net/device-plugins/)
- [Kubernetes — Schedule GPUs](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/)
- [Kubernetes — Extended resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/#extended-resources)
- [Kubernetes — RuntimeClass](https://kubernetes.io/docs/concepts/containers/runtime-class/)
- [NVIDIA — k8s-device-plugin (설정 옵션 · deviceListStrategy)](https://github.com/NVIDIA/k8s-device-plugin)
- [NVIDIA — Container Toolkit 설치](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- [NVIDIA — nvkind](https://github.com/NVIDIA/nvkind)
- [kind — Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [K3s — NVIDIA Container Runtime 지원](https://docs.k3s.io/advanced#nvidia-container-runtime)

{% include series.html %}
