---
title: "쿠버네티스 최신 동향 — 2026.12.17"
date: 2026-12-17 08:00:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-17-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, release, pod-level-resources, dra, scheduling, kubectl]
---

지난 이틀(12.15 ~ 12.17) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 새 마이너 버전 하나로 충분하다.

> 한 줄 요약: **쿠버네티스 v1.38** 이 12월 16일에 나왔다. 개선 69개(Stable 12 · Beta 28 · Alpha 29) 중 **파드 전체에 자원을 주는 기능**, **GPU 를 쪼개 할당하는 DRA 기능**, `kubectl exec` 의 **WebSocket 전환**이 정식이 됐다. 올리기 전에는 **IP 표기 검사 · 스왑 · 사라진 기능 게이트**를 확인한다.
{: .prompt-info }

Alpha 는 기본으로 꺼져 있는 실험 기능, Beta 는 시험을 더 거친 기능, Stable 은 계속 유지되는 정식 기능이다.

## 1. 파드 전체에 자원을 준다 — Pod-level resources (Stable)

**왜 볼 만한가**: [기초 8편 자원]({% post_url 2026-12-03-k8s-basics-resources %})에서 requests · limits 는 **컨테이너마다** 적었다. 본 컨테이너 옆에 보조 컨테이너가 붙으면 "얘는 얼마, 쟤는 얼마"를 일일이 나눠야 했고, 한쪽이 놀아도 다른 쪽이 그 몫을 못 썼다. 이제는 `spec.resources` 에 **파드 몫을 통째로** 적고 컨테이너끼리 나눠 쓰게 할 수 있다.

이 기능은 v1.34 부터 Beta 였다. 그래서 v1.38 이 아니어도 해 볼 수 있다. 아래는 **v1.37 kind 클러스터에서 직접 돌린 결과**다.

```bash
kubectl create namespace trend
cat > shared.yaml <<'YAML'
apiVersion: v1
kind: Pod
metadata:
  name: shared
spec:
  resources:                 # 컨테이너가 아니라 파드에 적는다
    requests: {cpu: 100m, memory: 64Mi}
    limits: {cpu: 200m, memory: 128Mi}
  containers:
  - name: app
    image: busybox:1.36
    command: ["sleep", "3600"]
  - name: helper
    image: busybox:1.36
    command: ["sleep", "3600"]
YAML
kubectl -n trend apply -f shared.yaml
kubectl -n trend wait --for=condition=Ready pod/shared --timeout=90s
kubectl -n trend get pod shared -o jsonpath='{.status.qosClass}{"\n"}{.spec.resources}{"\n"}'
```

```text
Burstable
{"limits":{"cpu":"200m","memory":"128Mi"},"requests":{"cpu":"100m","memory":"64Mi"}}
```

컨테이너에는 아무것도 안 적었는데도 `BestEffort` 가 아니라 `Burstable` 이다. **QoS 등급도 파드 몫을 보고** 정한 것이다.

**돌고 있는 파드의 몫 바꾸기**(in-place pod-level resize)도 이번에 Stable 이 됐다. CPU 상한을 두 배로 올려 본다.

```bash
kubectl -n trend patch pod shared --subresource resize \
  -p '{"spec":{"resources":{"limits":{"cpu":"400m"}}}}'
kubectl -n trend get pod shared
```

```text
NAME     READY   STATUS    RESTARTS   AGE
shared   2/2     Running   0          6s
```

`RESTARTS` 가 0 이면 맞다. 노드에서 이 파드의 cgroup 을 보니 `cpu.max` 가 `20000 100000` 에서 `40000 100000` 으로 바뀌어 있었다. 100ms 마다 20ms 쓰던 것이 40ms 로 늘었다는 뜻이다. 이 파일을 찾아가는 법은 [심화 4편의 파드 층과 컨테이너 층]({% post_url 2026-12-10-k8s-advanced-cgroup-cpu-manager %}#3-파드-층과-컨테이너-층)에 있다.

```bash
kubectl delete namespace trend     # 치우기
```

출처: [KEP-2837](https://github.com/kubernetes/enhancements/issues/2837) · [KEP-5419](https://github.com/kubernetes/enhancements/issues/5419)

## 2. GPU 를 쪼개서 할당한다 — DRA 세 가지 (Stable)

**왜 볼 만한가**: [AI 인프라 기초 4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})의 device plugin 방식은 `nvidia.com/gpu: 1` 처럼 **개수만** 셀 수 있었다. [DRA](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)(Dynamic Resource Allocation)는 장치의 속성과 용량까지 보고 고르는 새 방식이다. v1.38 에서 세 기능이 정식이 됐다.

| 기능 | 무엇을 할 수 있나 |
|---|---|
| Partitionable devices | 드라이버가 장치를 나누는 방법을 알려 주고, 스케줄러는 **서로 겹치는 조각을 동시에 내주지 않는다.** 대표 용도는 NVIDIA MIG 조각을 필요할 때 만들기 |
| Consumable capacity | 서로 관계없는 파드들이 **같은 장치의 용량을 나눠** 가져간다. 합계가 장치 용량을 넘지 않게 스케줄러가 센다 |
| Device binding conditions | 준비에 시간이 걸리는 장치가 **준비됐다고 알릴 때까지** 파드를 노드에 확정하지 않는다 |

[AI 인프라 기초 5편 GPU 나눠 쓰기]({% post_url 2026-12-09-ai-infra-basics-gpu-sharing %})에서 본 나눠 쓰기를 쿠버네티스가 **스케줄링 단계에서 이해하게** 된 셈이다. 단, 쿠버네티스만 올린다고 되지는 않고 그 기능을 지원하는 **DRA 드라이버**가 있어야 한다.

```bash
kubectl api-resources --api-group=resource.k8s.io    # DRA 리소스가 있나
kubectl get deviceclasses,resourceslices             # 드라이버가 알린 장치
```

둘째 줄이 `No resources found` 면 DRA 드라이버가 없는 클러스터다.

출처: [KEP-4815](https://github.com/kubernetes/enhancements/issues/4815) · [KEP-5075](https://github.com/kubernetes/enhancements/issues/5075) · [KEP-5007](https://github.com/kubernetes/enhancements/issues/5007)

## 3. 파드를 묶음으로 스케줄링한다 — Workload-aware scheduling (Beta)

**왜 볼 만한가**: [심화 5편 스케줄러 프레임워크]({% post_url 2026-12-10-k8s-advanced-scheduler-framework %})에서 본 기본 스케줄러는 파드를 **하나씩** 놓는다. 분산 학습처럼 8개가 다 떠야 일을 시작하는 작업이면, 5개만 떠서 GPU 를 붙잡고 노는 일이 생긴다.

- **갱 스케줄링**(함께 놓거나 아예 안 놓기)과 묶음 단위 선점은 v1.37 에서 이미 Beta 가 됐다. [심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %})의 선점을 파드 하나가 아니라 **묶음 전체**에 적용하는 것이다
- v1.38 에서는 네트워크가 가까운 곳에 모으는 **토폴로지 인식 스케줄링**과 **Job 연동**이 Beta 로 올라왔다. Job 의 `spec.scheduling` 칸에 바로 적는다
- Deployment 연동은 이제 Alpha 다. 갱 스케줄링을 쓰려면 배포 전략이 `Recreate` 여야 한다
- 전체가 **직접 켜야 하는(opt-in)** 기능이다

지금까지 [Kueue · KAI 스케줄러]({% post_url chat/2026-12-03-nvidia-runai-open-source %}) 같은 바깥 도구가 맡던 일의 일부가 쿠버네티스 안으로 들어오는 흐름이다.

출처: [KEP-4671](https://github.com/kubernetes/enhancements/issues/4671) · [KEP-5732](https://github.com/kubernetes/enhancements/issues/5732) · [KEP-5547](https://github.com/kubernetes/enhancements/issues/5547)

## 4. 올리기 전에 확인할 것

| 바뀐 것 | 누가 걸리나 | 할 일 |
|---|---|---|
| **IP · CIDR 검사가 엄격해짐**(Stable) | `012.0.0.1` 처럼 앞에 0 이 붙은 IP, `::ffff:` 로 시작하는 주소를 쓰는 매니페스트 | 표준 표기로 고친다. 저장돼 있던 객체는 그 칸을 건드리지 않으면 남지만, **새로 만드는 것은 거부된다.** DaemonSet 템플릿에 들어 있으면 파드를 다시 못 만든다 |
| **스왑 계산이 바뀜** | `LimitedSwap` 노드에서 파드 단위 자원을 쓰는 경우 | 파드의 메모리 requests = limits 면 **스왑을 하나도 못 쓴다** |
| **오래된 기능 게이트 삭제** | `--feature-gates` 에 `DynamicResourceAllocation` · `NodeSwap` · `KubeletTracing` 등을 적어 둔 경우 | 기능은 그대로이고 스위치만 없어졌다. 설정에서 **지우고** 올린다 |
| **WebSocket 끄는 환경 변수 삭제** | `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` · `KUBECTL_PORT_FORWARD_WEBSOCKETS` 를 쓰는 스크립트 | 이제 아무 효과가 없으니 지운다 |

매니페스트 폴더에서 앞에 0 이 붙은 IP 를 찾는 명령이다. 아무것도 안 나오면 된다.

```bash
grep -rnE '\b([0-9]+\.){3}[0-9]+\b' . | grep -E '\b0[0-9]+\.|\.0[0-9]+\b'
grep -rn '::ffff:' .
```

## 짧게

- **kuberc 가 Stable**: kubectl 별칭과 기본 옵션을 kubeconfig 와 따로 적어 두는 개인 설정 파일이다. `kubectl kuberc` 로 보고 고친다. [팁 2편]({% post_url 2026-12-03-k8s-tip-kubectl-habits %})의 셸 별칭과 견줘 볼 만하다. [문서](https://kubernetes.io/docs/reference/kubectl/kuberc/)
- **인포머가 목록을 스트림으로 받음**(Stable): 컨트롤러가 처음에 전체 목록을 읽을 때 API 서버 메모리가 튀던 문제를 줄인다. 인포머가 무엇인지는 [심화 2편]({% post_url 2026-12-03-k8s-advanced-controllers-gc %}). [KEP-3157](https://github.com/kubernetes/enhancements/issues/3157)
- **컨테이너별 ulimit**(Alpha): 열 수 있는 파일 수(`nofile`) 같은 한도를 `securityContext` 에 적는다. [KEP-5758](https://github.com/kubernetes/enhancements/issues/5758)
- **EvictionRequest**(Alpha): 파드를 내보내기 전에 데이터 옮기기 같은 **뒷정리를 먼저 하게** 하는 새 API 다. [KEP-4563](https://github.com/kubernetes/enhancements/issues/4563)

출처: [Kubernetes 블로그 v1.38 발표, 12.16](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/) · [v1.38.0 릴리스](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0) · [CHANGELOG-1.38](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)
