---
title: "쿠버네티스 최신 동향 — 2026.12.09"
date: 2026-12-09 17:30:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-09-trends-kubernetes/
tags: [최신 동향, kubernetes, kueue, karpenter, capacitybuffer, gpu, batch, autoscaling]
---

지난 이틀(12.07 ~ 12.09) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 한 꼭지다.

> 한 줄 요약: GPU 잡 줄 세우기 도구 **Kueue** 가 노드 자동 증설 도구 **Karpenter** 에게 "자리 먼저 만들어 줘"라고 부탁하고, **노드가 준비된 뒤에** 잡을 들여보낼 수 있게 됐다(alpha). 1.37.4 · 1.36.8 · 1.35.12 패치 릴리스도 나왔다.
{: .prompt-info }

## 1. "쿼터가 있다"와 "노드가 있다"는 다르다 — Kueue CapacityBuffer

**왜 볼 만한가**: [AI 인프라 기초 4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})에서 GPU 가 없는 노드밖에 없으면 파드가 `Insufficient nvidia.com/gpu` 로 Pending 에 걸리는 걸 봤다. 노드를 필요할 때만 늘리는 클러스터에서는 이 Pending 이 **비싼 낭비**로 이어진다. 그 문제를 다룬 글이다.

먼저 등장인물 둘.

| 도구 | 하는 일 | 비유 |
|---|---|---|
| [Kueue](https://kueue.sigs.k8s.io/) | 배치 · AI 잡을 줄 세워 두고, 팀별 **쿼터(예산)** 안에서 "이제 시작해도 된다"를 정한다 | 식당 대기 명단 관리자 |
| [Karpenter](https://karpenter.sh/) | 파드가 들어갈 자리가 없으면 **노드를 새로 띄운다**(클라우드에서 서버 추가) | 손님이 많으면 테이블을 새로 펴는 직원 |

**문제**: 쿼터는 "이 팀은 GPU 16장까지 써도 된다"는 **예산**이지, 지금 GPU 노드가 16장만큼 **있다**는 뜻이 아니다.

- Kueue 가 쿼터만 보고 잡을 들여보낸다 → 파드가 만들어진다 → GPU 노드가 아직 없어서 **Pending**
- 노드가 뜰 때까지 이 잡은 쿼터를 붙잡고 있어서, 줄 뒤의 다른 잡도 못 들어간다
- 분산 학습이면 더 나쁘다. 먼저 뜬 일꾼 파드들이 **비싼 GPU 를 잡고 논다.** 나머지 일꾼이 다 떠야 같이 일을 시작할 수 있기 때문이다

**해결**: Kueue v0.21 의 **CapacityBuffer 입장 검사**(admission check, alpha).

1. Kueue 가 평소처럼 쿼터를 잡아 둔다
2. 그 잡의 파드 모양대로 **CapacityBuffer**("이런 파드 N개 들어갈 자리를 만들어 둬")를 만든다
3. Karpenter 가 그걸 보고 필요하면 노드를 띄운다
4. Karpenter 가 "자리 있다"고 알려 주면 그제야 잡을 **들여보낸다**
5. 정해 둔 시간 안에 자리가 안 생기면 쿼터를 풀어 다른 잡에 넘기고, 이 잡은 다시 줄에 선다

Cluster Autoscaler 쪽에는 같은 일을 하는 ProvisioningRequest 가 이미 있었는데, Karpenter 는 그걸 구현하지 않아서 이번에 CapacityBuffer 로 같은 생각을 옮긴 것이다.

설정은 짧다. 어떤 자원을 먼저 확보할지, 얼마나 기다릴지를 적는다.

```yaml
apiVersion: kueue.x-k8s.io/v1alpha1
kind: CapacityBufferConfig
metadata:
  name: capacity-buffer-config
spec:
  managedResources:
  - nvidia.com/gpu
  timeoutSeconds: 600     # 비워 두면 끝없이 기다린다. 새 노드가 뜨는 시간보다 길게
```

이 설정을 가리키는 AdmissionCheck(컨트롤러 `kueue.x-k8s.io/capacity-buffer`)를 만들고, ClusterQueue 에 그 AdmissionCheck 를 적으면 된다. 쓰려면 **Kueue v0.21 이상**(alpha API 설치 + `CapacityBufferACC` 기능 게이트)과 **Karpenter v1.14 이상**(CapacityBuffer 기능 게이트)이 필요하다.

**아직 alpha 라서 알아 둘 한계**(원문의 "What's next"):

- Karpenter 는 새 노드가 **아직 켜지는 중인데도** "자리 있다"고 보고할 수 있다
- "잠깐 없는 것"과 "아예 만들 수 없는 것"(예: 그 GPU 종류가 클라우드에 없음)을 구분해 주지 않아서, Kueue 는 시간 초과까지 그냥 기다린다

**생각해 볼 점**: [기초 7편 스케줄러]({% post_url 2026-11-27-k8s-basics-scheduling %})는 "**지금 있는** 노드 중 어디에"만 정한다. 노드를 늘리는 것도, 잡을 언제 시작할지도 스케줄러 밖의 일이다. [AI 인프라 기초 0편]({% post_url 2026-12-07-ai-infra-study-roadmap %})에서 "무엇을 얼마나"와 "어디에"를 다른 부품이 맡는다고 했는데, 여기에 "**언제**(Kueue)"와 "**자리 늘리기**(Karpenter)"가 더 붙는 그림이다. 비슷한 줄 세우기 · 나눠 쓰기 이야기는 [Run:ai · KAI 스케줄러 글]({% post_url chat/2026-12-03-nvidia-runai-open-source %})에도 있다.

**직접 확인**(Kueue 가 깔린 클러스터에서):

```bash
kubectl get crd | grep -i kueue                         # Kueue 리소스 종류 보기
kubectl get clusterqueues,admissionchecks               # 큐와 입장 검사 목록
kubectl get workloads -A                                # 줄 서 있는 잡(Workload) 상태
```

출처: [Kubernetes 블로그, 12.08](https://kubernetes.io/blog/2026/12/08/kueue-karpenter-capacitybuffers/) · [Kueue v0.21.0 릴리스](https://github.com/kubernetes-sigs/kueue/releases/tag/v0.21.0) · [KEP-5133](https://github.com/kubernetes-sigs/kueue/tree/main/keps/5133-capacity-buffer-support) · [Karpenter CapacityBuffer 문서](https://karpenter.sh/docs/concepts/capacitybuffers/)

## 짧게

- **패치 릴리스 v1.37.4 · v1.36.8 · v1.35.12**(12.09): 지원 중인 세 버전의 정기 패치. 쓰는 버전이 있으면 해당 CHANGELOG 를 확인한다. 내 클러스터 버전은 `kubectl version` 의 Server Version 으로 본다. [v1.37.4 릴리스](https://github.com/kubernetes/kubernetes/releases/tag/v1.37.4)
