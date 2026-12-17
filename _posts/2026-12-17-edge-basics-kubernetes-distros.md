---
title: "엣지 컴퓨팅 기초 4 — 엣지용 쿠버네티스: K3s · KubeEdge · OpenYurt 비교"
date: 2026-12-17 14:30:00 +0900
categories: [엣지 컴퓨팅, 개념]
tags: [edge-computing, kubernetes, k3s, kubeedge, openyurt, edge-autonomy, eviction, serviceaccount]
toc: true
series: 엣지 컴퓨팅 기초
series_order: 4
image:
  path: /assets/img/posts/edge-basics-kubernetes-distros.svg
  alt: 엣지 노드가 중앙과 이어지는 세 가지 방식. K3s 에이전트는 중앙에 바로 붙고, KubeEdge 는 EdgeCore 가 SQLite 에 저장하며, OpenYurt 는 kubelet 앞에 YurtHub 캐시를 둔다
---

[3편]({% post_url 2026-12-03-edge-basics-challenges %})에서 엣지의 첫 번째 골칫거리로 **끊기는 네트워크**를 꼽았다. 쿠버네티스는 노드가 늘 중앙과 이어져 있다고 가정하는데, 엣지에서는 그 가정이 깨진다.
이번 편은 이 문제를 서로 다르게 푸는 세 가지, **K3s · KubeEdge · OpenYurt** 를 비교한다. 뒤쪽에서는 K3s 노드와 KubeEdge 노드를 나란히 띄워 놓고 **중앙을 똑같이 끊어 본다.** 결과는 문서만 읽었을 때의 예상과 조금 달랐다.

![엣지 노드가 중앙과 이어지는 세 가지 방식. K3s 는 바로 붙고, KubeEdge 는 EdgeCore 와 SQLite, OpenYurt 는 YurtHub 캐시가 사이에 있다](/assets/img/posts/edge-basics-kubernetes-distros.svg){: w="960" h="520" }
_차이는 하나다. 중앙이 안 보일 때 엣지 노드가 물어볼 곳이 있는가_

## 1. 먼저: 끊기면 정확히 무엇이 문제인가

"끊기면 파드가 죽는다"고 뭉뚱그려 말하기 쉬운데, 실제로는 세 가지 일이 따로 일어난다.

| 일 | 어디서 | 일반 쿠버네티스에서는 |
|---|---|---|
| ① 컨테이너가 죽었다 | 엣지 노드 | kubelet 이 메모리에 파드 정보를 갖고 있어 **끊긴 중에도 다시 띄운다** |
| ② 노드가 재부팅됐다 | 엣지 노드 | 메모리가 비었다. 중앙에 물어봐야 하는데 끊겨 있어서 **못 띄운다** |
| ③ 중앙이 노드를 죽었다고 본다 | 중앙 | 약 5분 뒤 파드를 **쫓아낸다**(eviction) |

①은 원래 된다. 엣지용 쿠버네티스가 채우는 건 주로 ②, 즉 **파드 정보를 노드에 저장해 두기**다. ③은 중앙 쪽 판단이라 ②와 별개로 챙겨야 한다. 이 구분이 이 글의 핵심이다.

> kubelet 이 무슨 일을 하는지는 [심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %}), 퇴출은 [심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %})에서 자세히 봤다.
{: .prompt-tip }

## 2. K3s: 작게 만든 쿠버네티스

[K3s](https://docs.k3s.io/) 는 쿠버네티스를 **실행 파일 하나**로 묶은 배포판이다. API 서버 · 스케줄러 · kubelet · containerd 가 다 들어 있고, 서버가 한 대면 etcd 대신 SQLite 를 쓴다([기초 11편]({% post_url 2026-11-27-k8s-basics-multicluster-edge %}) 참고).

여기서 자주 생기는 오해가 있다. **K3s 는 "가벼운" 쿠버네티스지 "끊겨도 되는" 쿠버네티스가 아니다.** 에이전트 노드의 kubelet 은 일반 쿠버네티스와 똑같이 행동한다. 그래서 어떻게 놓느냐가 중요하다.

- **현장마다 K3s 서버를 통째로 둔다**: 컨트롤 플레인이 현장 안에 있으니 인터넷이 끊겨도 현장은 멀쩡하다. 재부팅해도 바로 옆 서버에 물어본다. 대신 현장 수만큼 클러스터가 생겨서, Karmada 나 GitOps 로 여러 개를 묶어 관리해야 한다
- **서버는 중앙에, 에이전트만 현장에 둔다**: 현장 장비는 가벼워진다. 대신 끊기면 위 표의 ②·③을 그대로 맞는다

K3s 를 엣지에서 쓴다면 보통 **첫 번째**가 맞다.

## 3. KubeEdge: 노드에 작은 DB 를 둔다

[KubeEdge](https://kubeedge.io/docs/) 는 컨트롤 플레인은 중앙에 두고, 엣지 노드에서 kubelet 대신 **EdgeCore** 를 돌린다. 이미 있는 쿠버네티스 클러스터에 얹는 방식이다.

| 조각 | 어디 | 하는 일 |
|---|---|---|
| CloudCore | 중앙 | API 서버를 지켜보다가 바뀐 것을 엣지로 보낸다 |
| EdgeHub | 엣지(EdgeCore 안) | **엣지에서 중앙으로** 웹소켓 연결을 건다. 엣지에 열린 포트가 필요 없다 |
| [MetaManager](https://kubeedge.io/docs/architecture/edge/metamanager) | 엣지(EdgeCore 안) | 받은 파드 정보를 **SQLite** 에 저장한다 |
| Edged | 엣지(EdgeCore 안) | 작게 줄인 kubelet. 파드를 띄우고 되살린다 |

카메라 · 센서 같은 장치를 쿠버네티스 리소스로 다루는 기능(Device)과 MQTT 연결([2편]({% post_url 2026-12-03-edge-basics-layers-devices %})에서 본 그 MQTT)도 들어 있다.

대신 일반 노드와 다른 점을 받아들여야 한다. kube-proxy · 클러스터 DNS 가 기본으로 없어서 서비스 이름으로 부르려면 [EdgeMesh](https://edgemesh.netlify.app/) 같은 것이 따로 필요하다.

## 4. OpenYurt: kubelet 은 그대로, 앞에 캐시를 둔다

[OpenYurt](https://openyurt.io/docs/) 는 생각이 다르다. kubelet 을 바꾸지 않고, 노드마다 **[YurtHub](https://openyurt.io/docs/core-concepts/yurthub)** 라는 프록시를 하나 둔다.

- kubelet · kube-proxy 와 파드는 API 서버 대신 **YurtHub 에 묻는다**
- 이어져 있을 때 YurtHub 는 중앙에 물어봐 주면서 **답을 로컬에 저장**한다
- 끊기면 저장해 둔 답을 준다. kubelet 은 끊긴 줄도 모른다

③(쫓아내기)을 노드 단위로 조절하는 설정도 있다. [공식 문서](https://openyurt.io/docs/user-manuals/node-management/configure-node-autonomy)의 예를 옮기면 이렇다.

```bash
# 이 노드는 24시간 끊겨 있어도 파드를 쫓아내지 않는다 (OpenYurt 를 설치한 클러스터에서만)
kubectl annotate node my-edge-node node.openyurt.io/autonomy-duration="24h"
```

노드를 지역별로 묶는 **노드 풀**, 같은 풀 안에서만 서비스 트래픽이 돌게 하는 기능도 있어서 "여러 지점에 같은 앱을 깔기"에 맞는 쪽이다.

## 5. 한눈에 비교

2026년 12월 17일에 각 프로젝트 문서를 확인한 내용이다.

| | K3s | KubeEdge | OpenYurt |
|---|---|---|---|
| 한 줄로 | 작게 만든 쿠버네티스 | 기존 클러스터에 얹는 엣지 에이전트 | 기존 클러스터에 얹는 캐시 프록시 |
| 엣지 노드에서 도는 것 | K3s(서버 또는 에이전트) | EdgeCore | kubelet + YurtHub |
| 끊긴 채 재부팅 | 에이전트는 안 됨, 현장에 서버가 있으면 됨 | 됨(SQLite). 조건은 6장 | 됨(YurtHub 캐시, 문서 기준) |
| 쫓아내기 막기 | toleration 을 직접 | toleration 을 직접 | 노드 애노테이션 |
| 일반 노드와 얼마나 같나 | 같다 | 다른 점이 있다(DNS · 서비스 등) | 거의 같다 |
| 장치 관리 | 없음 | 있음(Device) | 있음(YurtIoTDock) |
| 문서가 밝힌 쿠버네티스 버전 | K3s 버전 = 쿠버네티스 버전 | v1.23 은 1.30 ~ 1.32 | v1.7 은 1.34 까지 |
| CNCF 단계 | 샌드박스 | 졸업(2024) | 인큐베이팅(2025) |

**버전 줄을 꼭 보자.** KubeEdge 와 OpenYurt 는 쿠버네티스를 한 발 늦게 따라간다. 중앙 클러스터를 최신으로 올리기 전에 [호환 표](https://github.com/kubeedge/kubeedge#kubernetes-compatibility)를 먼저 확인해야 한다.

고르는 순서는 이렇게 잡으면 된다.

1. 현장에 서버 한 대를 둘 수 있다 → **K3s 를 현장마다**
2. 현장에 작은 장치뿐이고, 센서 · 장치까지 쿠버네티스로 다루고 싶다 → **KubeEdge**
3. 일반 쿠버네티스 노드를 여러 지역에 흩어 놓고 싶다 → **OpenYurt**

## 6. 직접 해 보기: 중앙을 끊어 본다

컨테이너 세 개로 작은 클라우드 · 엣지를 만든다. OpenYurt 는 직접 돌려 보지 않았고, 여기서는 K3s 와 KubeEdge 만 비교한다.

| 컨테이너 | 역할 |
|---|---|
| `edge-cloud` | 중앙. K3s 서버 + CloudCore |
| `edge-a` | 엣지 노드. K3s 에이전트(일반 kubelet) |
| `edge-b` | 엣지 노드. KubeEdge 의 EdgeCore |

**준비물**: x86 리눅스와 Docker(설치는 바로 아래 6-0), 빈 메모리 4GB 정도. `--privileged` 컨테이너를 쓰므로 **남들과 같이 쓰는 서버가 아니라 내 장비**에서 한다.
원래 쓰던 클러스터나 `~/.kube/config` 는 건드리지 않는다.

### 6-0. Docker 준비하기

먼저 지금 있는 `docker` 가 진짜 Docker 인지 본다.

```bash
docker --version
```

- `Docker version ...` 이 나오면 6-1 로 넘어간다
- `command not found` 면 아래대로 설치한다
- `Emulate Docker CLI using podman` 이나 `podman version ...` 이 나오면 이름만 `docker` 인 **podman** 이다. 이 실습은 podman 으로 안 된다. 짧은 이미지 이름을 못 찾고(`short-name ... did not resolve`), 이름을 다 적어 줘도 일반 사용자 podman 에서는 K3s 가 `failed to find cpuset cgroup (v2)` 를 내며 죽었다. 역시 아래대로 설치한다

우분투(WSL 의 우분투 포함) 기준이고, [공식 설치 문서](https://docs.docker.com/engine/install/ubuntu/)의 순서를 따른다.

```bash
# 1. 겹치는 패키지 지우기. podman 자체는 그대로 남는다
sudo apt remove $(dpkg --get-selections docker.io docker-compose docker-compose-v2 docker-doc docker-buildx podman-docker containerd runc 2>/dev/null | cut -f1)

# 2. Docker 저장소 등록
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

# 3. 설치
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. sudo 없이 쓰기
sudo usermod -aG docker $USER
newgrp docker
```

1번이 지울 목록을 보여 주며 물으면 읽어 보고 `y` 를 누른다. 지울 것이 없으면 그냥 넘어간다.

```bash
docker run --rm hello-world
```

`Hello from Docker!` 가 나오면 맞다. 권한 오류가 나면 터미널을 닫았다 다시 연다. WSL 에서 `Cannot connect to the Docker daemon` 이 나오면 `/etc/wsl.conf` 에 `[boot]` 와 `systemd=true` 가 있는지 보고, PowerShell 에서 `wsl --shutdown` 한 뒤 다시 연다.

> 이 PC 에 [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s 가 깔려 있다면 **3번 설치 전에** 아래를 먼저 한다. Docker 가 켜지면서 남의 패킷 전달을 막는(FORWARD DROP) 일이 있는데, 그러면 K3s 파드끼리 통신이 끊길 수 있다. `/etc/docker/daemon.json` 이 이미 있으면 덮어쓰지 말고 그 안에 한 줄만 더한다.
>
> ```bash
> sudo mkdir -p /etc/docker
> echo '{ "ip-forward-no-drop": true }' | sudo tee /etc/docker/daemon.json
> ```
{: .prompt-warning }

> `docker` 그룹에 들어간 사용자는 사실상 root 와 같은 권한을 갖는다. 내 PC 가 아니면 그룹에 넣지 말고 `sudo docker` 로 쓴다.
{: .prompt-info }

### 6-1. 중앙 만들기

```bash
mkdir -p ~/edge-lab && cd ~/edge-lab
docker network create --subnet 172.28.0.0/24 lab-edge

docker run -d --name edge-cloud --hostname edge-cloud \
  --network lab-edge --ip 172.28.0.10 --privileged \
  --tmpfs /run --tmpfs /var/run -e K3S_TOKEN=labtoken \
  rancher/k3s:v1.32.9-k3s1 server --disable traefik --disable metrics-server

# 이 실습에서만 쓰는 줄임말. 터미널을 새로 열면 다시 친다
kc() { docker exec -i edge-cloud kubectl "$@"; }
```

IP 를 고정하는 이유가 있다. 처음에 자동으로 받게 두었더니, 끊은 사이 재부팅한 엣지 노드가 **중앙의 옛 IP 를 가져가** 다시 이을 수 없었다.

30초쯤 뒤 확인한다.

```bash
kc get nodes
```

```text
NAME         STATUS   ROLES                  AGE   VERSION
edge-cloud   Ready    control-plane,master   2s    v1.32.9+k3s1
```

### 6-2. CloudCore 설치

설치 도구 `keadm` 을 받아서 **컨테이너 안에서** 돌린다. 내 PC 의 `/etc` 를 건드리지 않으려는 것이다.

```bash
curl -sL https://github.com/kubeedge/kubeedge/releases/download/v1.23.1/keadm-v1.23.1-linux-amd64.tar.gz | tar xz
cp keadm-v1.23.1-linux-amd64/keadm/keadm .

docker cp edge-cloud:/etc/rancher/k3s/k3s.yaml kc.yaml
sed -i "s/127.0.0.1/172.28.0.10/" kc.yaml

docker run --rm --network lab-edge -v $PWD:/w -w /w ubuntu:24.04 sh -c "
  apt-get -qq update && apt-get -qq install -y ca-certificates >/dev/null 2>&1
  ./keadm init --advertise-address=172.28.0.10 --kubeedge-version=v1.23.1 \
    --kube-config=/w/kc.yaml --set cloudCore.hostNetWork=true"

kc -n kubeedge rollout status deploy/cloudcore
```

끝에 `deployment "cloudcore" successfully rolled out` 이 나오면 맞다.

### 6-3. 엣지 노드 두 개 붙이기

먼저 일반 노드인 `edge-a`.

```bash
docker run -d --name edge-a --hostname edge-a \
  --network lab-edge --ip 172.28.0.11 --privileged \
  --tmpfs /run --tmpfs /var/run \
  -e K3S_TOKEN=labtoken -e K3S_URL=https://172.28.0.10:6443 \
  rancher/k3s:v1.32.9-k3s1 agent
```

다음은 KubeEdge 노드 `edge-b`. containerd 와 systemd 가 들어 있는 kind 노드 이미지를 빈 장비 삼아 쓴다.

```bash
docker run -d --name edge-b --hostname edge-b \
  --network lab-edge --ip 172.28.0.12 --privileged \
  --tmpfs /run --tmpfs /tmp --cgroupns private \
  -v /var -v /lib/modules:/lib/modules:ro kindest/node:v1.32.8

# 파드 네트워크 설정(CNI). K3s 는 알아서 하지만 여기는 직접 넣는다
cat > 10-edge.conflist <<'E'
{"cniVersion":"1.0.0","name":"edge","plugins":[
 {"type":"ptp","ipMasq":true,"ipam":{"type":"host-local",
  "ranges":[[{"subnet":"10.88.0.0/16"}]],"routes":[{"dst":"0.0.0.0/0"}]}},
 {"type":"portmap","capabilities":{"portMappings":true}}]}
E
docker cp 10-edge.conflist edge-b:/etc/cni/net.d/10-edge.conflist
docker cp keadm edge-b:/usr/local/bin/keadm

# keadm 이 sudo 를 부르는데 이 이미지에는 없다. 받은 명령을 그대로 실행하는 대역을 둔다
printf '#!/bin/sh\nexec "$@"\n' > sudo-shim && chmod +x sudo-shim
docker cp sudo-shim edge-b:/usr/local/bin/sudo

TOKEN=$(kc -n kubeedge get secret tokensecret -o jsonpath='{.data.tokendata}' | base64 -d)
docker exec edge-b sh -c "
  systemctl disable --now kubelet
  systemctl restart containerd
  keadm join --cloudcore-ipport=172.28.0.10:10000 --token=$TOKEN \
    --kubeedge-version=v1.23.1 --edgenode-name=edge-b --cgroupdriver=systemd"
```

```bash
kc get nodes
```

```text
NAME         STATUS   ROLES                  AGE   VERSION
edge-a       Ready    <none>                 19s   v1.32.9+k3s1
edge-b       Ready    agent,edge             10s   v1.32.10-kubeedge-v1.23.1
edge-cloud   Ready    control-plane,master   63s   v1.32.9+k3s1
```

세 줄 다 `Ready` 면 맞다. `edge-b` 만 버전에 `kubeedge` 가 붙어 있다.

### 6-4. 파드 네 개 띄우기

노드마다 두 개씩 띄운다. 하나는 평범한 파드, 하나는 **서비스 계정 토큰을 붙이지 않은** 파드다. 왜 나눴는지는 결과에서 나온다.

```bash
gen() {   # 이름 / 노드 / 토큰을 붙일지
cat <<Y
apiVersion: apps/v1
kind: Deployment
metadata:
  name: $1
spec:
  replicas: 1
  selector:
    matchLabels: {app: $1}
  template:
    metadata:
      labels: {app: $1}
    spec:
      nodeSelector: {kubernetes.io/hostname: $2}
      automountServiceAccountToken: $3
      containers:
        - name: work
          image: busybox:1.37
          command: ["sh", "-c", "trap exit TERM; while true; do echo alive; sleep 1; done"]
---
Y
}
( gen k3s-token   edge-a true
  gen k3s-notoken edge-a false
  gen ke-token    edge-b true
  gen ke-notoken  edge-b false ) | kc apply -f -

kc get pods -o wide
```

네 개가 모두 `Running` 이 될 때까지 기다린다.

### 6-5. 끊고, 죽이고, 재부팅한다

엣지 노드는 그대로 두고 **중앙만** 네트워크에서 뗀다. 현장 LAN 은 살아 있는데 클라우드가 안 보이는 상황이다.

```bash
docker network disconnect lab-edge edge-cloud
```

**① 컨테이너를 죽여 본다.** 1분쯤 뒤 양쪽에서 컨테이너를 멈춘다.

```bash
for n in edge-a edge-b; do
  docker exec $n sh -c 'crictl stop -t 1 $(crictl ps -q --name work)'
done
sleep 20
for n in edge-a edge-b; do echo "== $n"; docker exec $n crictl ps --name work; done
```

둘 다 새 컨테이너가 `Running` 이고 `ATTEMPT` 가 1 로 올라가 있다. 예상대로 **K3s 쪽도 살아났다.** 컨테이너가 죽은 것 정도는 일반 kubelet 도 혼자 처리한다.

**② 노드를 재부팅해 본다.**

```bash
docker restart edge-a edge-b
sleep 60
for n in edge-a edge-b; do echo "== $n"; docker exec $n crictl ps --name work; done
docker logs --tail 1 edge-a
```

여기서 갈렸다.

- `edge-a`(K3s 에이전트): `crictl` 이 **containerd 에 연결조차 못 한다.** K3s 에이전트는 켜질 때 중앙에서 인증서를 받아야 다음으로 넘어가는데, 로그에 `Failed to validate connection to cluster ... failed to get CA certs` 만 반복된다. 파드는 0개다
- `edge-b`(KubeEdge): 재부팅하고 얼마 안 가 `ke-notoken` 이 **다시 떴다.** 중앙은 여전히 끊겨 있다

그런데 `edge-b` 의 `ke-token` 은 안 떴다. EdgeCore 로그에 이유가 있다.

```bash
docker exec edge-b journalctl -u edgecore --no-pager | grep -o "failed to fetch token.*" | tail -1
```

```text
failed to fetch token: serviceaccount length from meta db is 0
```

### 6-6. 왜 하나만 떴나: 자동으로 붙는 토큰

쿠버네티스는 따로 말하지 않으면 **모든 파드에 API 서버 접속용 토큰**을 붙인다([기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %})). 우리 파드는 쓰지도 않지만, 파드를 띄우려면 그 토큰 볼륨부터 준비돼야 한다.
이번 실험(KubeEdge v1.23.1)에서는 재부팅 뒤 로컬 DB 에서 토큰을 찾지 못했고, 그래서 **파드 정보는 있는데 토큰이 없어서** 못 떴다.

해결은 한 줄이다. API 서버를 부를 일이 없는 파드라면 토큰을 떼면 된다.

```yaml
spec:
  automountServiceAccountToken: false
```

보안에도 좋은 습관이지만, 엣지에서는 **재부팅 뒤에 살아나느냐**가 걸린 줄이다.

> "오프라인에서도 재시작된다"는 문구만 믿지 말고, 내 파드로 **끊고 재부팅하는 시험**을 꼭 해 보자. 시크릿 · 볼륨처럼 파드가 기대는 것 하나만 빠져도 안 뜬다.
{: .prompt-warning }

### 6-7. 5분 뒤: 쫓아내기는 KubeEdge 도 똑같다

끊은 지 6분쯤 되면 중앙에서는 이런 일이 벌어진다. `edge-cloud` 안에서 명령을 치는 것이라 끊겨 있어도 된다.

```bash
kc get nodes
kc get pods
```

직접 잰 시간표다.

| 끊은 뒤 | 중앙에서 본 모습 |
|---|---|
| 46 ~ 51초 | 두 노드가 `NotReady` |
| 약 350 ~ 360초 | **양쪽 노드의 파드가 모두** `Terminating`, 새 파드가 `Pending` |

KubeEdge 라고 안 쫓아내는 게 아니었다. 쫓아내기는 **중앙의** 컨트롤러가 하는 일이라, 엣지 에이전트를 바꿔도 그대로다.
그 순간에도 `edge-b` 안의 `ke-notoken` 은 멀쩡히 돌고 있었다. 중앙은 지우라고 적어 뒀는데 엣지는 아직 못 들은 상태다.

```bash
docker network connect --ip 172.28.0.10 lab-edge edge-cloud
```

다시 이으면 엣지가 밀린 소식을 듣는다. **끊긴 동안 잘 버틴 파드가, 연결이 돌아오자마자 지워지고 새 파드로 바뀐다.** 다시 이은 뒤 20초 안에 네 파드가 모두 새것으로 바뀌어 `Running` 이 됐다. 짧지만 안 겪어도 될 중단이다.

### 6-8. 끝까지 버티는 파드

둘을 합치면 된다. 토큰을 떼고, 쫓아내기를 시간 제한 없이 참게 한다. `tolerationSeconds` 를 **안 적는 것**이 "끝없이"라는 뜻이다.

```bash
kc delete deploy --all
kc apply -f - <<'Y'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ke-keep
spec:
  replicas: 1
  selector:
    matchLabels: {app: ke-keep}
  template:
    metadata:
      labels: {app: ke-keep}
    spec:
      nodeSelector: {kubernetes.io/hostname: edge-b}
      automountServiceAccountToken: false
      tolerations:
        - {key: node.kubernetes.io/unreachable, operator: Exists, effect: NoExecute}
        - {key: node.kubernetes.io/not-ready,   operator: Exists, effect: NoExecute}
      containers:
        - name: work
          image: busybox:1.37
          command: ["sh", "-c", "trap exit TERM; while true; do echo alive; sleep 1; done"]
Y
```

같은 방법으로 중앙을 끊고(`docker network disconnect lab-edge edge-cloud`), `edge-b` 를 재부팅하고, 이번에는 7분 넘게 기다렸다가 다시 이었다.

```bash
kc get pods
```

```text
NAME                       READY   STATUS    RESTARTS     AGE
ke-keep-6dbb8d58cc-xzxm4   1/1     Running   1 (8m ago)   8m32s
```

파드 이름이 끊기 전과 **그대로**고 `RESTARTS` 만 1 이다. 재부팅 때 한 번 다시 뜬 것이 전부고, 쫓겨나지도 바뀌지도 않았다.

> 끝없이 참게 하면, 장비가 **정말로** 고장 났을 때도 중앙이 파드를 옮겨 주지 않는다. 그 장비에 묶인 일(카메라 · 모터)에만 쓰고, 아무 데서나 돌아도 되는 파드에는 쓰지 않는다.
{: .prompt-warning }

### 6-9. 치우기

```bash
docker rm -fv edge-cloud edge-a edge-b
docker network rm lab-edge
rm -rf ~/edge-lab
```

## 7. 정리

| | K3s 에이전트 | KubeEdge |
|---|---|---|
| 끊긴 중 컨테이너가 죽음 | 다시 뜸 | 다시 뜸 |
| 끊긴 중 노드 재부팅 | 못 뜸 | 뜸. 단, 토큰이 붙은 파드는 이번 실험에서 못 떴다 |
| 5분 넘게 끊김 | 쫓겨남 | 쫓겨남. toleration 으로 막는다 |

- "끊겨도 된다"는 한 가지 성질이 아니다. **되살리기 · 재부팅 · 쫓아내기**를 따로 확인한다
- K3s 로 버티게 하려면 **컨트롤 플레인을 현장 안에** 둔다
- KubeEdge · OpenYurt 는 파드 정보를 **노드에 저장**해서 재부팅을 버틴다
- 파드 쪽에서 할 일도 있다. 안 쓰는 토큰은 떼고, 장비에 묶인 파드에는 toleration 을 적는다

다음 편은 이렇게 놓은 엣지 장비 위에서 **AI 모델을 돌리는 이야기**다. 큰 모델을 어떻게 줄이고, 언제 옆 서버에 맡기는지 본다.

## 참고

- K3s — [Architecture](https://docs.k3s.io/architecture), [Requirements](https://docs.k3s.io/installation/requirements)
- KubeEdge — [MetaManager](https://kubeedge.io/docs/architecture/edge/metamanager), [keadm 으로 설치](https://kubeedge.io/docs/setup/install-with-keadm), [버전 호환 표](https://github.com/kubeedge/kubeedge#kubernetes-compatibility)
- OpenYurt — [YurtHub](https://openyurt.io/docs/core-concepts/yurthub), [Configure node autonomy](https://openyurt.io/docs/user-manuals/node-management/configure-node-autonomy)
- Kubernetes — [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/), [Taint based Evictions](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/)
- CNCF — [K3s](https://www.cncf.io/projects/k3s/), [KubeEdge](https://www.cncf.io/projects/kubeedge/), [OpenYurt](https://www.cncf.io/projects/openyurt/) 프로젝트 단계

{% include series.html %}
