---
title: "엣지 컴퓨팅 기초 3 — 엣지가 어려운 이유: 끊기는 네트워크 · 작은 자원 · 섞인 CPU · 원격 관리 · 보안"
date: 2026-12-03 15:10:00 +0900
categories: [엣지 컴퓨팅, 개념]
tags: [edge-computing, kubernetes, k3s, kubeedge, multi-arch, arm64, gitops, ota, security, observability]
toc: true
series: 엣지 컴퓨팅 기초
series_order: 3
image:
  path: /assets/img/posts/edge-basics-challenges.svg
  alt: 엣지가 어려운 여섯 가지 이유. 끊기는 네트워크, 작은 자원, 섞인 CPU, 원격 관리 · 업데이트, 보안, 관측. 각각의 증상과 흔한 해결 방법
---

[1편]({% post_url 2026-12-03-edge-basics-what-is-edge %})에서 엣지 컴퓨팅이 "데이터가 생기는 곳 가까이에서 처리하기"라는 걸 봤고, [2편]({% post_url 2026-12-03-edge-basics-layers-devices %})에서 디바이스 · 게이트웨이 · 엣지 서버 같은 층을 봤다.
그럼 데이터센터에서 잘 돌던 프로그램을 엣지 장비에 그냥 옮기면 될까? 실제로 해 보면 거의 매번 무언가에 걸린다. 데이터센터에서는 **당연하던 것이 엣지에서는 하나씩 빠지기** 때문이다.

이 글은 엣지에서 자주 부딪히는 문제 여섯 가지를 **증상 → 왜 생기나 → 흔히 어떻게 푸나** 순서로 정리한다.

![엣지가 어려운 여섯 가지 이유: 끊기는 네트워크, 작은 자원, 섞인 CPU, 원격 관리 · 업데이트, 보안, 관측](/assets/img/posts/edge-basics-challenges.svg){: w="960" h="504" }
_데이터센터에서 당연하던 것이 엣지에서는 하나씩 빠진다_

| 데이터센터에서는 | 엣지에서는 |
|---|---|
| 네트워크가 늘 붙어 있다 | 무선 · 이동 중이라 자주 끊긴다 |
| 서버가 크고 넉넉하다 | 보드 하나, 메모리 몇 GB |
| CPU 가 다 x86(amd64) | x86 서버 + ARM 보드가 섞인다 |
| 사람이 가서 고칠 수 있다 | 수백 곳에 흩어져 손이 안 닿는다 |
| 잠긴 방 안에 있다 | 누구나 만질 수 있는 곳에 있다 |
| 로그 · 지표를 마음껏 보낸다 | 회선이 좁고 비싸다 |

## 1. 끊기는 네트워크

### 증상

엣지 장비와 중앙(클라우드 · 데이터센터) 사이 연결이 잠깐씩 끊긴다. 로봇이 와이파이 경계를 지나가거나, LTE 신호가 약하거나, 현장 공유기가 재부팅되는 식이다.
쿠버네티스로 엣지 노드를 관리하고 있다면 이런 일이 생긴다.

1. 노드가 `NotReady` 로 바뀐다.
2. 몇 분 뒤 그 노드의 파드들이 **쫓겨난다**(eviction). 디플로이먼트라면 다른 노드에 새 파드가 생긴다.
3. 정작 엣지 장비 위에서는 프로그램이 멀쩡히 돌고 있었다. 장비에 붙은 카메라 · 모터는 그 장비에만 있으니 다른 노드로 옮겨 봐야 소용이 없다.

### 왜 생기나

일반 쿠버네티스는 **"노드와 연락이 안 되면 노드가 죽은 것"**으로 본다. 데이터센터에서는 맞는 판단이다. 연락이 안 되는 서버는 대개 정말 죽은 것이고, 다른 서버로 옮기는 게 낫다.
순서는 이렇다.

1. kubelet 이 API 서버에 주기적으로 "살아 있다"(Lease)를 보낸다.
2. 컨트롤러 매니저의 노드 컨트롤러가 일정 시간(`--node-monitor-grace-period`, 1.32 기준 기본 50초. 그 전에는 40초) 동안 소식을 못 받으면 노드의 Ready 를 `Unknown` 으로 바꾸고, 노드에 `node.kubernetes.io/unreachable` taint 를 붙인다.
3. 파드에는 쿠버네티스가 기본으로 넣어 주는 toleration 이 있다. "unreachable · not-ready taint 를 **300초까지는** 참는다"(`tolerationSeconds: 300`).
4. 300초가 지나도 안 돌아오면 파드를 쫓아낸다.

정리하면 **연결이 끊기고 대략 6분쯤 지나면 파드가 다른 데로 옮겨지기 시작한다.** 엣지에서 6분짜리 끊김은 드문 일이 아니다.

이 기본 toleration 은 파드를 만들 때 쿠버네티스가 알아서 넣는다(DefaultTolerationSeconds 어드미션). 기초 시리즈에서 쓰던 K3s 가 있다면 파드를 하나 만들어 확인해 보자.

```bash
kubectl run tol-test --image=nginx:1.27
kubectl get pod tol-test -o json | jq '.spec.tolerations'
```

내가 적은 적 없는 이런 두 항목이 들어 있으면 맞다. 아래는 쿠버네티스 문서에 나오는 기본값 모양이고, 순서는 다를 수 있다.

```json
[
  {
    "effect": "NoExecute",
    "key": "node.kubernetes.io/not-ready",
    "operator": "Exists",
    "tolerationSeconds": 300
  },
  {
    "effect": "NoExecute",
    "key": "node.kubernetes.io/unreachable",
    "operator": "Exists",
    "tolerationSeconds": 300
  }
]
```

확인했으면 지운다.

```bash
kubectl delete pod tol-test
```

> `jq` 가 없으면 `sudo apt install -y jq` 로 깐다. 데몬셋 파드는 데몬셋 컨트롤러가 `tolerationSeconds` 없는 toleration 을 따로 넣어서 노드가 끊겨도 쫓겨나지 않는다. 그래서 확인은 위처럼 평범한 파드로 한다.
{: .prompt-tip }

### 흔히 어떻게 푸나

| 방법 | 뜻 |
|---|---|
| **혼자 버티기(local autonomy)** | 중앙과 끊겨도 엣지 장비가 마지막으로 받은 설정대로 계속 돈다. 재부팅해도 다시 뜬다 |
| **오프라인 우선(offline-first)** | 프로그램을 "연결은 원래 끊기는 것"으로 놓고 짠다. 중앙 응답을 기다리며 멈추지 않는다 |
| **모았다 보내기(store-and-forward)** | 끊긴 동안 데이터를 로컬 디스크에 쌓아 두고, 붙으면 한꺼번에 보낸다 |
| **메시지 큐** | MQTT 같은 브로커를 엣지에 두고, 재연결 · 재전송을 큐에 맡긴다 |
| **쫓아내기 늦추기** | 파드에 `tolerationSeconds` 를 길게 직접 적어 300초 기본값을 덮어쓴다 |

마지막 방법은 이런 식이다. 파드 스펙에 적으면 기본 toleration 대신 이 값이 쓰인다.

```yaml
tolerations:
  - key: node.kubernetes.io/unreachable
    operator: Exists
    effect: NoExecute
    tolerationSeconds: 3600   # 한 시간까지는 참는다
  - key: node.kubernetes.io/not-ready
    operator: Exists
    effect: NoExecute
    tolerationSeconds: 3600
```

다만 이건 "쫓겨나는 걸 늦출 뿐"이다. 끊긴 동안 엣지 노드의 kubelet 이 재시작하면, 중앙에서 파드 정보를 못 받아와서 아무것도 못 띄운다.
그래서 **KubeEdge** 같은 엣지용 쿠버네티스는 한 걸음 더 간다. 엣지 쪽 에이전트(EdgeCore)가 받은 파드 · 컨피그맵 같은 정보를 **엣지 장비의 로컬 DB(SQLite)에 저장해 두고**, 중앙과 끊겨도 그걸로 파드를 다시 띄운다. 다만 쫓아내기는 중앙의 컨트롤러가 하는 일이라, **KubeEdge 노드에서도 toleration 은 따로 적어야 한다.**
이 차이는 [기초 11편]({% post_url 2026-11-27-k8s-basics-multicluster-edge %})에서 한 번 봤고, [4편]({% post_url 2026-12-17-edge-basics-kubernetes-distros %})에서 K3s · KubeEdge · OpenYurt 를 놓고 직접 끊어 보며 비교한다.

## 2. 작은 자원

### 증상

- 데이터센터에서 잘 돌던 컨테이너가 엣지 보드에서 `OOMKilled` 로 계속 죽는다.
- 쿠버네티스를 올렸더니 그것만으로 메모리 절반이 사라졌다.
- 이미지를 받는 데 몇 분이 걸리고, eMMC · SD 카드가 금방 찬다.

### 왜 생기나

엣지 장비는 전기 · 열 · 크기 · 가격에 묶여 있다. 메모리가 2~8GB, CPU 가 4코어 정도인 보드가 흔하다. 그 안에 OS · 쿠버네티스 · 실제 프로그램이 다 들어가야 한다.
이미지도 문제다. 개발할 때 편하게 쓰던 큰 바탕 이미지는 수백 MB~수 GB 라서 좁은 회선으로 받기도, 작은 저장소에 담기도 버겁다.

### 흔히 어떻게 푸나

**가벼운 쿠버네티스 배포판을 쓴다.** 기초 시리즈에서 쓰는 K3s 가 대표적이다. K3s 문서가 밝힌 최소 사양은 다음과 같다.

| | 최소 CPU | 최소 메모리 |
|---|---|---|
| K3s 서버(컨트롤 플레인) | 2코어 | 2GB |
| K3s 에이전트(일만 하는 노드) | 1코어 | 512MB |

에이전트는 512MB 에서도 돈다는 뜻이다. 컨트롤 플레인을 중앙에 두고 엣지 장비는 에이전트로만 붙이면 엣지 쪽 부담이 훨씬 줄어든다. KubeEdge 는 엣지 쪽 에이전트를 더 줄였다. 자세한 비교는 [4편]({% post_url 2026-12-17-edge-basics-kubernetes-distros %})에서 한다.

**requests · limits 를 꼭 적는다.** 자원이 넉넉한 데이터센터에서는 대충 넘어가도 티가 안 나지만, 엣지에서는 한 파드가 메모리를 다 먹으면 장비 전체가 멈춘다. [기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})에서 본 requests · limits · QoS 가 엣지에서는 선택이 아니라 필수다.

**이미지를 작게 만든다.**

- 바탕 이미지를 `-slim`, `alpine`, distroless 같은 작은 것으로 바꾼다.
- 멀티 스테이지 빌드로, 컴파일러 · 빌드 도구는 앞 단계에만 두고 실행 파일만 마지막 이미지로 옮긴다.
- 여러 이미지가 같은 바탕 이미지를 쓰게 맞추면 레이어를 한 번만 받는다.

```dockerfile
# 1단계: 빌드용(크다)
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /app .

# 2단계: 실행용(작다). 실행 파일만 가져온다
FROM gcr.io/distroless/static-debian12
COPY --from=build /app /app
ENTRYPOINT ["/app"]
```

## 3. 섞인 CPU (amd64 + arm64)

### 증상

x86 서버에서 잘 돌던 이미지를 ARM 보드(라즈베리 파이, NVIDIA Jetson 등)에 올렸더니 파드가 바로 죽는다. 로그를 보면 이런 한 줄만 있다.

```text
exec /docker-entrypoint.sh: exec format error
```

파드는 `CrashLoopBackOff` 로 빠지고, 다른 오류는 하나도 없어서 처음 보면 원인을 찾기 어렵다.

### 왜 생기나

실행 파일은 **특정 CPU 의 기계어**로 되어 있다. x86 용(amd64)으로 만든 실행 파일은 ARM(arm64) CPU 가 읽을 수 없다. 리눅스 커널이 "이건 내가 실행할 수 있는 형식이 아니다"라고 거절하는 게 `exec format error` 다.
컨테이너는 VM 이 아니라서 CPU 를 흉내 내 주지 않는다. 호스트 커널과 CPU 를 그대로 쓴다([기초 0편]({% post_url 2026-11-27-k8s-basics-containers-and-vms %}) 참고). 그래서 이미지 안의 실행 파일이 노드 CPU 와 맞아야 한다.

엣지에서는 이게 자주 터진다. 중앙 서버 · 개발 PC 는 거의 x86 이고, 엣지 보드는 전기를 덜 먹는 ARM 인 경우가 많기 때문이다.

### 따라 해 보기: 이미지가 어떤 CPU 를 지원하는지 보기

먼저 내 PC 의 CPU 종류를 본다.

```bash
uname -m
```

```text
x86_64
```

`x86_64` 면 amd64, `aarch64` 면 arm64 다.

쿠버네티스 노드의 CPU 종류는 노드 라벨 `kubernetes.io/arch` 에 들어 있다. 기초 1편의 K3s 에서 보면 맨 끝 `ARCH` 칸에 `amd64` 가 나온다. 아래는 모양을 보여 주는 예시이고, 노드 이름 · 나이 · 버전은 사람마다 다르다.

```bash
kubectl get nodes -L kubernetes.io/arch
```

```text
NAME    STATUS   ROLES                  AGE   VERSION        ARCH
my-pc   Ready    control-plane,master   7d    v1.32.x+k3s1   amd64
```

이제 이미지 쪽을 본다. 요즘 많이 쓰는 공개 이미지는 **멀티 아키텍처 이미지**다. 태그 하나(`nginx:1.27`) 밑에 CPU 별 이미지 목록(manifest list, OCI image index)이 있고, 노드가 자기 CPU 에 맞는 것을 골라 받는다.
Docker 가 있으면 한 줄로 목록을 볼 수 있다.

```bash
docker buildx imagetools inspect nginx:1.27
```

Docker 가 없어도 `curl` 과 `jq` 로 Docker Hub 에 직접 물어볼 수 있다. 아래를 그대로 붙여 넣는다. 첫 줄은 Docker Hub 에서 익명 읽기용 토큰을 받는 것이고, 둘째 줄이 이미지 목록을 받아서 CPU 종류만 뽑는다.

```bash
TOKEN=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/nginx:pull" | jq -r .token)

curl -s -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  -H "Accept: application/vnd.docker.distribution.manifest.list.v2+json" \
  https://registry-1.docker.io/v2/library/nginx/manifests/1.27 \
  | jq -r '.manifests[] | "\(.platform.os)/\(.platform.architecture)\(if .platform.variant then "/"+.platform.variant else "" end)"'
```

이 글을 쓰며 돌렸을 때 결과다.

```text
linux/amd64
unknown/unknown
linux/arm/v5
unknown/unknown
linux/arm/v7
unknown/unknown
linux/arm64/v8
unknown/unknown
linux/386
unknown/unknown
linux/mips64le
unknown/unknown
linux/ppc64le
unknown/unknown
linux/s390x
unknown/unknown
```

`linux/amd64` 와 `linux/arm64/v8` 이 둘 다 있으니 nginx 는 x86 서버에서도 ARM 보드에서도 그냥 돈다. `unknown/unknown` 은 실행용 이미지가 아니라 이미지에 붙은 증명 정보(attestation, 누가 어떻게 빌드했는지)라서 신경 쓰지 않아도 된다.
**내가 만든 이미지**를 이렇게 봤는데 `linux/amd64` 하나뿐이거나, 아예 목록이 아니라 이미지 하나만 나온다면 ARM 노드에서는 `exec format error` 가 난다.

### 흔히 어떻게 푸나

**1) 멀티 아키텍처로 빌드한다.** Docker 의 buildx 로 여러 CPU 용 이미지를 한 번에 만들어 같은 태그로 올린다.

```bash
docker buildx create --name multi --use
docker buildx build --platform linux/amd64,linux/arm64 \
  -t <레지스트리>/<이미지>:<태그> --push .
```

x86 PC 에서 arm64 이미지를 빌드할 때는 QEMU 가 ARM 기계어를 흉내 내 준다(binfmt). 최근 Docker 는 QEMU 를 함께 들고 있어서 대개 따로 설정할 필요가 없다. 안 되면 Docker 문서가 안내하는 대로 한 번 등록한다.

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

QEMU 흉내는 느리다. 컴파일이 많은 이미지는 x86 에서 arm64 를 빌드하는 데 몇 배 오래 걸린다. 그럴 때는 ARM 장비를 빌드 노드로 붙이거나, Go 처럼 다른 CPU 용으로 바로 컴파일(크로스 컴파일)할 수 있는 언어는 그 기능을 쓴다.

> **겪은 일**: 예전 방식의 `docker build`(buildx 를 안 쓰는 옛 빌더)로 x86 서버에서 arm64 이미지를 만들려다 계속 실패한 적이 있다. 급한 대로 arm64 바탕 이미지로 컨테이너를 만들고(`docker create --platform linux/arm64 ...`), 필요한 파일을 `docker cp` 로 넣은 뒤 `docker commit` 으로 이미지를 떠서 넘어갔다. 일단은 되지만 Dockerfile 로 다시 만들 수 없는 이미지가 되므로, 결국 buildx 로 옮기는 게 맞다.
{: .prompt-info }

**2) 맞는 노드에만 놓는다.** 한쪽 CPU 용 이미지밖에 없다면, 파드가 그 CPU 노드에만 가도록 `nodeSelector` 를 건다. 스케줄러가 엉뚱한 노드에 놓는 것 자체를 막는 방법이다.

```yaml
spec:
  nodeSelector:
    kubernetes.io/arch: arm64
```

## 4. 원격 관리 · 업데이트

### 증상

- 엣지 장비가 수십~수백 곳에 흩어져 있다. 업데이트 하나 하려고 사람이 가서 USB 를 꽂을 수는 없다.
- 업데이트를 한꺼번에 밀었다가 버그가 있으면 전부 같이 멈춘다. 멀리 있어서 되돌리기도 어렵다.
- 장비가 회사 공유기 · 통신사 망 뒤(NAT)에 있어서 중앙에서 장비로 **접속해 들어갈 수가 없다.**

### 왜 생기나

데이터센터는 "중앙에서 서버로 명령을 밀어 넣는(push)" 방식이 편하다. 모든 서버에 바로 닿기 때문이다. 엣지 장비는 바깥에서 들어오는 연결이 막혀 있는 게 보통이고, 언제 연결될지도 모른다.

### 흔히 어떻게 푸나

| 방법 | 뜻 |
|---|---|
| **끌어가기(pull) · GitOps** | 원하는 상태를 Git 에 적어 두고, 엣지 쪽 에이전트가 **스스로 나가서** 가져와 맞춘다. Argo CD · Flux 가 대표적. 바깥에서 들어오는 연결이 필요 없고, 끊겼다 붙으면 그때 따라잡는다 |
| **나눠 올리기(staged rollout · canary)** | 몇 대에만 먼저 올려 보고, 괜찮으면 조금씩 늘린다. 문제가 생겨도 일부만 멈춘다 |
| **A/B 파티션 OTA** | 장비 OS 자체를 바꿀 때. 디스크에 OS 칸을 둘(A · B) 두고, 쓰지 않는 칸에 새 OS 를 쓴 뒤 그쪽으로 부팅한다. 부팅이 실패하면 원래 칸으로 자동으로 돌아온다. Mender · RAUC · SWUpdate 같은 도구가 이 방식을 쓴다 |
| **장비 목록 관리(fleet management)** | 어떤 장비가 어느 버전 · 어느 설정인지 한곳에서 본다. 장비를 그룹으로 묶어 그룹마다 다른 버전을 준다 |

쿠버네티스 쪽에서 보면 컨테이너 업데이트는 GitOps + 나눠 올리기로, 그 밑의 OS · 커널 · 드라이버 업데이트는 A/B OTA 로 맡기는 모양이 흔하다.

## 5. 보안

### 증상 · 왜 생기나

데이터센터 서버는 잠긴 방 안에 있다. 엣지 장비는 공장 바닥, 길가 함, 로봇 몸통 안에 있다. **누가 장비를 들고 가거나 디스크를 빼 갈 수 있다**고 생각해야 한다.
또 장비 수가 많아서, 장비마다 비밀번호 · 키를 손으로 관리하다 보면 같은 비밀번호를 돌려 쓰거나 키가 장비 디스크에 평문으로 남는다.

### 흔히 어떻게 푸나

| 방법 | 뜻 |
|---|---|
| **장비마다 신원(인증서)** | 장비마다 다른 인증서를 주고, 중앙은 인증서로 장비를 알아본다. 한 대가 털리면 그 인증서만 끊는다 |
| **mTLS** | 중앙과 장비가 서로 인증서를 확인하고 통신한다. 가짜 장비 · 가짜 중앙을 막는다 |
| **밖으로만 연결(outbound-only)** | 장비가 중앙으로 나가는 연결만 연다. 장비에 열린 포트가 없으니 바깥에서 두드릴 곳이 없다. 4장의 pull 방식과 잘 맞는다 |
| **TPM · secure boot** | 키를 디스크가 아니라 보안 칩(TPM)에 넣고, 부팅할 때 서명된 OS 만 올라오게 한다. 디스크를 빼 가도 키를 못 꺼낸다 |
| **디스크 암호화** | 장비를 통째로 가져가도 데이터를 못 읽게 한다 |
| **최소 권한** | 엣지 노드가 클러스터 전체를 볼 필요는 없다. 자기 파드 · 자기 시크릿만 보게 한다([기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %})의 RBAC 이야기와 같은 생각) |

## 6. 관측(로그 · 지표)

### 증상

- 엣지 장비 로그를 전부 중앙으로 보냈더니 회선이 차서 정작 서비스 데이터가 늦게 간다.
- LTE 요금이 생각보다 많이 나온다.
- 끊긴 동안의 로그가 사라져서, 문제가 난 바로 그 순간을 볼 수가 없다.

### 왜 생기나

데이터센터에서는 로그 · 지표를 마음껏 모아도 내부망이 감당한다. 엣지 회선은 좁고, 비싸고, 자주 끊긴다. "모두 실시간으로 중앙에" 는 엣지에서 버티기 어렵다.

### 흔히 어떻게 푸나

- **현장에서 먼저 모으고 줄인다.** 엣지 게이트웨이나 엣지 서버에 수집기를 두고, 1초마다 찍힌 값을 1분 평균으로 줄이거나 오류 로그만 골라 보낸다.
- **샘플링**: 정상 요청의 추적(trace)은 100개 중 1개만 보내고, 오류는 전부 보낸다.
- **로컬에 쌓아 두기**: 끊긴 동안은 로컬 디스크에 쌓았다가 붙으면 보낸다(1장의 모았다 보내기와 같다). 디스크가 차지 않게 오래된 것부터 지우는 한도를 꼭 건다.
- **보내는 쪽 우선순위**: 회선이 좁을 때는 서비스 데이터 → 경보 → 지표 → 로그 순으로 보낸다.

## 정리

| 문제 | 왜 | 흔한 해결 |
|---|---|---|
| 끊기는 네트워크 | 쿠버네티스는 "연락 끊김 = 노드 죽음"으로 보고 약 6분 뒤 파드를 쫓아낸다 | 혼자 버티기, 모았다 보내기, toleration 늘리기, KubeEdge 같은 엣지용 배포판 |
| 작은 자원 | 메모리 몇 GB 에 OS · 쿠버네티스 · 프로그램이 다 들어가야 한다 | K3s 같은 가벼운 배포판, requests · limits, 작은 이미지 |
| 섞인 CPU | x86 실행 파일은 ARM 에서 못 돈다(`exec format error`) | 멀티 아키텍처 이미지(buildx), `kubernetes.io/arch` nodeSelector |
| 원격 관리 | 흩어져 있고, NAT 뒤에 있고, 손이 안 닿는다 | GitOps(pull), 나눠 올리기, A/B OTA |
| 보안 | 장비를 누가 만질 수 있다 | 장비별 인증서, mTLS, 밖으로만 연결, TPM · secure boot |
| 관측 | 회선이 좁고 비싸고 끊긴다 | 현장 집계 · 샘플링 · 로컬 버퍼 |

여섯 가지 중 상당수(끊김 · 자원 · 원격 관리)는 "쿠버네티스를 엣지에 맞게 고친 배포판"이 상당 부분 덜어 준다. 다음 [4편]({% post_url 2026-12-17-edge-basics-kubernetes-distros %})에서는 K3s · KubeEdge · OpenYurt 가 각각 이 문제를 어떻게 다르게 푸는지 비교한다.

## 참고

- Kubernetes 문서 — [Taints and Tolerations: Taint based Evictions](https://kubernetes.io/docs/concepts/configuration/taint-and-toleration/)
- Kubernetes 문서 — [kube-controller-manager 옵션(`--node-monitor-grace-period`)](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)
- K3s 문서 — [Requirements](https://docs.k3s.io/installation/requirements), [Resource Profiling](https://docs.k3s.io/reference/resource-profiling)
- Docker 문서 — [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/), [docker buildx imagetools](https://docs.docker.com/reference/cli/docker/buildx/imagetools/)
- KubeEdge — [GitHub 저장소(README: Edge Autonomy)](https://github.com/kubeedge/kubeedge)

{% include series.html %}
