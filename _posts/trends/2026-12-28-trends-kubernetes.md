---
title: "쿠버네티스 최신 동향 — 2026.12.28"
date: 2026-12-28 15:00:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-28-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, pid, cgroup, seccomp, oci, security, sig-node]
---

연휴(12.23 ~ 12.28) 동안 나온 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 둘 다 v1.38 의 Alpha 기능 소개 글이다. CNCF 의 CVE 대응 글과 KubeCon 후기는 뺐다.

> 한 줄 요약: v1.38 에서 **파드마다 PID(프로세스 개수) 한도**를 `spec.resources.limits.pids` 로 걸 수 있게 됐다(Alpha). 노드 전체에 하나뿐이던 한도를 파드별로 **더 좁힐** 수 있다. 또 하나, seccomp 프로파일을 **컨테이너 이미지처럼 레지스트리에서 받아 쓰는** 기능이 들어왔다(Alpha, 지금은 CRI-O 만).
{: .prompt-info }

## 1. 파드마다 PID 한도 — `limits.pids` (Alpha)

**왜 볼 만한가**: [기초 8편]({% post_url 2026-12-03-k8s-basics-resources %})에서 CPU · 메모리 한도가 [cgroup 파일이 되는 것]({% post_url 2026-12-03-k8s-basics-resources %}#2-숫자가-cgroup-파일이-된다)을 봤다. 프로세스 **개수**도 같은 cgroup 이 막는다. `pids.max` 파일이다. 지금까지는 이 값을 노드 단위로만 정할 수 있었다. 이번 기능은 이 값을 파드 YAML 에 적게 해 준다. 파드 안에서 끝없이 프로세스를 낳는 fork bomb 을 그 파드 안에 가두는 장치다.

### 지금까지: 노드에 하나

v1.14 부터 kubelet 설정 `podPidsLimit` 으로 "파드 하나가 쓸 수 있는 PID 수"를 정할 수 있었다. 문제는 **그 노드의 모든 파드에 같은 값**이 걸린다는 점이다. 남이 낸 코드를 돌리는 샌드박스(AI 에이전트, CI 러너)는 좁게 묶고 싶다. 로그 수집기나 서비스 메시 프록시는 넉넉해야 한다. 한 값으로는 둘 다 맞출 수 없다.

### 이렇게 쓴다

`PerPodPIDLimit` 기능 게이트를 **API 서버와 kubelet 양쪽**에서 켜고, 파드 수준 `resources` 에 적는다(공식 글 예).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: agent-sandbox
spec:
  resources:
    limits:
      pids: "512"
  containers:
  - name: agent
    image: sandbox-agent:latest
```

규칙은 이렇다.

- **노드 값보다 낮은 쪽이 이긴다.** 노드 `podPidsLimit` 이 4096 이고 파드가 512 면 `pids.max = 512` 다. 파드가 8192 를 적으면 4096 으로 깎이고, 파드에 `PIDLimitCapped` 경고 이벤트가 남는다. 파드는 한도를 **좁힐** 수만 있고 넓힐 수는 없다.
- **파드 수준에만 적는다.** 컨테이너의 `resources.limits.pids` 와 `requests.pids` 는 API 서버가 거절한다. 파드 안 컨테이너들은 한 PID 통을 같이 쓴다.
- **값은 128 ~ 16384** 사이의 정수다.
- **QoS 등급 · 스케줄링에 안 들어간다.** [기초 8편의 QoS]({% post_url 2026-12-03-k8s-basics-resources %}#5-노드-메모리가-모자랄-때-qos-등급)는 여전히 CPU · 메모리로만 정한다. 스케줄러가 PID 를 빈자리 계산에 쓰지도 않는다.
- **cgroup v2 리눅스 노드만** 된다. 기능을 켠 kubelet 은 노드 상태(`declaredFeatures`)에 이 기능을 알리고, 스케줄러는 `limits.pids` 를 적은 파드를 그런 노드에만 놓는다.

### Alpha 라서 조심할 것

- **LimitRange 로 기본값을 못 준다.** 네임스페이스 단위로 강제하려면 지금은 웹훅이나 ValidatingAdmissionPolicy 를 써야 한다. LimitRange 지원은 Beta 목표다.
- 실제로 걸린 값(깎인 값)이 `status.resources` 에 안 나온다. 확인은 노드에서 `pids.max` 를 직접 읽는다.
- **기능 게이트를 다시 끄면 위험하다.** 끈 뒤 kubelet 을 재시작하면 kubelet 이 돌던 파드를 다시 받아들이는 과정에서 `limits.pids` 를 적은 파드를 **거절하고 Failed** 로 만든다. 운영 클러스터에서 켜기 전에 꼭 알아 둘 점이다.
- Beta 는 v1.39 를 노린다(기본 켜짐 · LimitRange · status 보고).

### 직접 확인: 지금 내 K3s 의 파드 PID 한도

v1.38 이 아니어도 **지금 노드 단위 한도가 어떻게 걸려 있는지**는 볼 수 있다. 파드 UID 로 그 파드의 cgroup 을 찾아 `pids.max` 를 읽는다(노드에서).

```bash
uid=$(kubectl get pod -n kube-system -l k8s-app=kube-dns -o jsonpath='{.items[0].metadata.uid}')
d=$(find /sys/fs/cgroup -type d -name "*pod${uid//-/_}*" | head -1)
echo "$d"
cat "$d/pids.max" "$d/pids.current"
```

K3s v1.37 노드 한 대에서 CoreDNS 파드를 보면 이렇게 나온다.

```text
/sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-podaff86852_f138_41ad_9a09_4a8cca15280a.slice
max
18
```

`max` 는 **한도 없음**이다. kubelet 의 `podPidsLimit` 기본값이 `-1`(제한 없음)이라서다. 지금 프로세스 18개를 쓰고 있다. 노드 전체의 마지막 방어선은 커널의 `/proc/sys/kernel/pid_max` 하나뿐이다. 파드 하나가 fork bomb 을 터뜨리면 노드의 PID 가 바닥날 수 있다는 뜻이다. 노드 한도부터 걸고 싶으면 K3s 에서는 `--kubelet-arg=pod-max-pids=4096` 처럼 kubelet 인자로 준다. cgroup 트리를 찾아가는 법은 [심화 4편]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#1-노드에서-본-cgroup-트리)에 있다.

출처: [Kubernetes v1.38: Per-Pod PID Limits in Alpha](https://kubernetes.io/blog/2026/12/23/kubernetes-v1-38-per-pod-pid-limits/) · [PID 제한 개념 문서](https://kubernetes.io/docs/concepts/policy/pid-limiting/)

## 2. seccomp 프로파일을 레지스트리에서 받기 (Alpha)

**왜 볼 만한가**: seccomp 는 컨테이너가 부를 수 있는 **시스템 콜을 거르는** 리눅스 기능이다. 직접 만든 프로파일(`type: Localhost`)을 쓰려면 그 파일이 **파드가 뜰 수 있는 모든 노드**에 미리 있어야 했다. 노드 이미지에 굽든, 특권 데몬셋으로 복사하든, Security Profiles Operator 로 맞추든 앱과 따로 배포됐다. 그러다 파일이 빠진 노드에 파드가 가면 컨테이너가 안 떴다. 이번 기능은 프로파일을 **이미지처럼 레지스트리에 올려 두고 받게** 한다.

### 이렇게 쓴다

`SecurityProfileOCI` 기능 게이트를 API 서버와 kubelet 에서 켜고 `type: OCI` 를 쓴다.

```yaml
securityContext:
  seccompProfile:
    type: OCI
    oci:
      ref: registry.example.com/profiles/app@sha256:<digest>
```

- `ref` 는 **레지스트리 이름이 들어가고 digest 로 고정**된 주소여야 한다. 태그(`:v1`)는 API 서버가 거절한다. 그래서 YAML 이 가리키는 프로파일은 딱 하나이고, 주소를 바꾸지 않는 한 안 바뀐다.
- kubelet 은 파드 샌드박스를 만들기 **전에** 새 CRI 호출 `PullSecurityProfile` 로 런타임에게 받아 오게 한다. 이미지와 **같은 인증**(imagePullSecrets · 서비스어카운트 · credential provider)을 쓴다. 못 받으면 이미지처럼 `Pending` 에 `SecurityProfilePullFailed` 이벤트가 남고 다시 시도한다.
- **받은 프로파일을 그대로 쓰지 않는다.** 노드의 기본 프로파일(런타임 기본값 또는 관리자가 정한 것)과 **교집합**을 낸다. 둘 다 허락한 것만 허락된다. 그래서 레지스트리에서 받은 프로파일로는 **더 엄격하게만** 할 수 있고 느슨하게는 못 한다. 남이 올린 프로파일이 구멍을 여는 일을 막는 설계다.

### 아직 못 쓰는 이유

- 컨테이너 런타임이 지원해야 한다. **CRI-O 는 v1.38 부터** 되고, **containerd 는 작업 중**이다. K3s 는 containerd 라서 지금은 따라 할 수 없다.
- 특권 컨테이너는 못 쓴다(런타임이 특권 컨테이너에는 seccomp 를 안 건다).
- Pod Security 의 baseline · restricted 를 강제하는 네임스페이스는 `type: OCI` 를 거절한다. 이건 Beta 에서 풀 계획이다.
- **v1.38 보다 옛 kubelet 에 `nodeName` 으로 직접 꽂으면 안 된다.** 옛 kubelet 은 이 타입을 몰라서 seccomp 없이(Unconfined) 돌린다. 스케줄러를 거치면 기능을 알리지 않은 노드는 빠지니 괜찮다. 이 문제 때문에 Beta 는 옛 kubelet 이 다 지원 범위에서 빠지는 **v1.41 이 가장 빠르다**고 한다.

공부 거리로는 "보안 설정도 이미지처럼 **digest 로 고정해서 배포**한다"는 흐름이 볼 만하다. 레지스트리는 이미지 말고도 여러 산출물(OCI artifact)을 나르는 곳이 되어 가고, 노드는 "무엇을 어디서 받아 오나"를 더 엄격하게 따진다. [12.23 동향의 containerd 받기 정책]({% post_url trends/2026-12-23-trends-dev-tools %})도 같은 흐름이다.

출처: [Kubernetes v1.38: Seccomp profiles from OCI registries (alpha)](https://kubernetes.io/blog/2026/12/22/kubernetes-v1-38-seccomp-profiles-from-oci-registries-alpha/) · [seccomp 개념 문서](https://kubernetes.io/docs/tutorials/security/seccomp/)
