---
title: "쿠버네티스 최신 동향 — 2026.12.07"
date: 2026-12-07 14:30:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-07-trends-kubernetes/
tags: [최신 동향, kubernetes, psi, v1.38, cri-o, k3s, kueue]
---

지난 한 주(11.30 ~ 12.07) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 출처는 각 항목 끝에 있다.

> 한 줄 요약: CPU 사용률만 보지 말고 **PSI(기다린 시간)** 를 같이 보자는 공식 블로그 글이 올라왔고, **v1.38 은 12월 16일** 나올 예정이다(지금 rc.0).
{: .prompt-info }

## 1. CPU 사용률 말고 "기다린 시간"을 보자 — PSI

**왜 볼 만한가**: [자원 · QoS 편]({% post_url 2026-12-03-k8s-basics-resources %})에서 requests · limits 를 배웠다면 바로 이어지는 내용이다. `kubectl top` 으로는 안 보이던 것이 보인다.

- **PSI(Pressure Stall Information)** 는 리눅스 커널이 재는 값으로, "일을 할 준비는 됐는데 CPU(또는 메모리 · I/O)를 못 받아서 **기다린 시간의 비율**"이다.
- 글쓴이는 CPU 2개짜리 노드에서 세 가지를 돌려 봤다.

| 실험 | `kubectl top` 노드 CPU | CPU 압력(PSI) | 뜻 |
|---|---|---|---|
| A. 바쁜 루프 2개 | 2001m(꽉 참) | 0.33% | 바쁘지만 다 들어감. 문제 아님 |
| B. 바쁜 루프 6개 | 2001m(똑같음) | 99.63% | 할 일이 CPU 보다 많음. 줄 서서 기다림 |
| C. 루프 2개 + `limits.cpu: 500m` | 517m(남아돎) | 75.23% | 노드는 한가한데 **자기 limit 에 막힘**(스로틀링) |

- A 와 B 는 `kubectl top` 숫자가 같은데 PSI 는 0% 와 100% 로 갈린다. C 는 노드를 늘려도 안 낫고 limit 을 고쳐야 한다.
- kubelet 이 PSI 를 내보내는 기능은 **v1.36 부터 stable** 이다.

**직접 확인**(v1.36 이상 클러스터에서. `<노드이름>` 은 `kubectl get nodes` 로 본 이름):

```bash
kubectl get --raw "/api/v1/nodes/<노드이름>/proxy/stats/summary" \
  | jq '{cores: (.node.cpu.usageNanoCores / 1e9), psi: .node.cpu.psi}'
```

`psi.some.avg10` 이 "최근 10초 동안 누군가 CPU 를 기다린 시간 비율"이다. 파드별 값은 `.pods[].cpu.psi` 에 있다. 이 블로그 실습 환경(K3s 1.32)은 버전이 낮아 이 칸이 안 나올 수 있다. 노드에서 `cat /proc/pressure/cpu` 로 커널 값을 바로 봐도 같은 뜻이다.

출처: [Kubernetes 블로그, 12.01](https://kubernetes.io/blog/2026/12/01/using-psi-to-diagnose-kubernetes-resource-contention/)

## 2. v1.38 이 곧 나온다 — 12월 16일 예정

12월 4일 `v1.38.0-rc.0` 이 나왔다. 미리 보기 글에서 **알아 둘 변화**만 추리면:

- **kubelet 이 cgroup 드라이버를 런타임에게 물어본다**: 이제 kubelet 설정의 `cgroupDriver` 를 쓰지 않고, 컨테이너 런타임(containerd 등)이 CRI 로 알려 주는 값을 쓴다. 그래서 **런타임이 kubelet 보다 먼저 떠 있어야** 하고, 이 기능이 없는 옛 런타임이면 kubelet 이 시작하지 않는다. → [kubelet · 런타임 심화 편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})의 "kubelet 과 런타임이 CRI 로 대화한다"를 실제로 체감하는 변화다.
- **cgroup v1 은 계속 퇴장 중**: v1.35 부터 cgroup v1 노드에서는 kubelet 이 기본으로 안 뜬다(`failCgroupV1: false` 로 임시로 켤 수 있음). 내 노드가 무엇인지는 `stat -fc %T /sys/fs/cgroup` 으로 본다. `cgroup2fs` 면 v2 다.
- **파드 단위 자원(Pod-level resources) stable 예정**: 컨테이너마다가 아니라 파드 전체에 CPU · 메모리 requests/limits 를 줄 수 있다.
- **DRA 장치 쪼개기(partitionable devices) stable 예정**: GPU 를 통째로도, 조각으로도 광고하고 스케줄러가 물리 장치 안에 맞는 조합만 고른다. GPU 나눠 쓰기를 공부한다면 눈여겨볼 기능이다.
- **EvictionRequest API (alpha)**: 파드를 내보내기 전에 앱이 "잠깐, 정리할게" 하고 끼어들 수 있게 하는 API. PDB 를 대신하지는 않는다.
- kubectl 의 WebSocket 끄는 환경 변수(`KUBECTL_REMOTE_COMMAND_WEBSOCKETS` 등)는 없어진다.

출처: [v1.38 미리 보기, 11.23](https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/) · [v1.38.0-rc.0 릴리스](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.0)

## 3. CRI-O: 컨테이너 하나만 "되살리기"는 지원 중단

- 체크포인트(실행 중인 컨테이너의 메모리 · 상태를 파일로 떠 두기)는 **계속 지원**하지만, 그 파일로 **컨테이너 하나를 되살리는 것(restore)** 은 지원하지 않기로 했다.
- 이유가 공부 거리다. 체크포인트 안에는 프로세스 메모리뿐 아니라 **권한(capabilities) · seccomp 상태**까지 들어 있다. 되살리면 그 권한이 같이 살아나서, 파드 YAML 에는 제한된 것처럼 적혀 있어도 실제로는 더 큰 권한으로 돌 수 있다. "컨테이너 이미지"와 "체크포인트"는 다르다는 이야기다.
- 앞으로는 권한 경계를 갖춘 **파드 단위** 체크포인트 · 복원을 준비 중이다(아직 지원 기능 아님).

출처: [CNCF 블로그, 12.04](https://www.cncf.io/blog/2026/12/04/cri-o-ended-support-for-container-level-restore/)

## 4. 짧게

- **K3s 패치**(12.02): v1.37.3 · v1.36.7 · v1.35.11 이 나왔다. 이 중 **v1.35.11 은 Traefik 차트를 v40 으로 올리면서** ingress-nginx 이전용 provider 이름이 `kubernetesIngressNginx` → `kubernetesIngressNGINX` 로 바뀐다. 그 설정을 쓰는 사람만 해당. [릴리스 노트](https://github.com/k3s-io/k3s/releases/tag/v1.35.11%2Bk3s1)
- **Kueue v0.21.0**(11.30): 배치 잡 줄 세우기 도구. DRA 요청 중 일부 DeviceClass 를 쿼터 계산에서 빼는 설정(alpha), 우선순위 클래스로 선점 대상을 거르는 설정 등이 들어갔다. 올리기 전에 "Actions Required" 절을 꼭 읽으라고 적혀 있다. [릴리스 노트](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.21.0)
