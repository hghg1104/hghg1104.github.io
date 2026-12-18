---
title: "쿠버네티스 최신 동향 — 2026.12.19"
date: 2026-12-19 08:05:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-19-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, scheduling, gang-scheduling, podgroup, preemption, topology]
---

지난 이틀(12.17 ~ 12.19) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 한 꼭지다. k3s · Kueue 는 패치 릴리스뿐이라 뺐다.

> 한 줄 요약: v1.38 에서 **파드를 묶음으로 스케줄링하는 기능 전체(WAS 핵심)가 Beta** 가 됐다. [어제 v1.38 정리]({% post_url trends/2026-12-17-trends-kubernetes %}#3-파드를-묶음으로-스케줄링한다--workload-aware-scheduling-beta)에서 한 단락으로 넘긴 것을 공식 해설 글이 자세히 풀었다. **묶음이 왜 안 놓였는지 보이는 곳**, **선점이 덜 아픈 노드를 고르는 순서**, **Job 에 적는 법**이 볼거리다.
{: .prompt-info }

## 1. 파드 묶음 스케줄링(Workload-Aware Scheduling) 자세히

**왜 볼 만한가**: [심화 5편]({% post_url 2026-12-10-k8s-advanced-scheduler-framework %}#1-스케줄러-안-확장-지점과-플러그인)에서 본 스케줄러는 파드를 **하나씩** 놓는다. 분산 학습처럼 8개가 다 떠야 시작하는 일이면, 5개만 떠서 GPU 를 붙잡고 노는 일이 생긴다. 이것을 스케줄러 안에서 푸는 기능이 이번에 처음으로 **전부 Beta** 가 됐다. 그래도 기본은 꺼져 있다.

### 무엇이 어디까지 왔나

| 기능 | v1.38 단계 | 기능 게이트 |
|---|---|---|
| [갱 스케줄링](https://kubernetes.io/docs/concepts/scheduling-eviction/gang-scheduling/) · Workload · PodGroup API | Beta(그대로) | `GenericWorkload` |
| [묶음 단위 선점](https://kubernetes.io/docs/concepts/scheduling-eviction/workload-aware-preemption/) | Beta(그대로) | `GenericWorkload` |
| [토폴로지 인식 배치](https://kubernetes.io/docs/concepts/workloads/workload-api/topology-aware-scheduling/) | **Beta 로 올라옴** | `TopologyAwareWorkloadScheduling` |
| [CompositePodGroup](https://kubernetes.io/docs/concepts/workloads/compositepodgroup-api/)(묶음의 묶음) | **Beta 로 올라옴** | `CompositePodGroup` |
| [Job 연동](https://kubernetes.io/docs/concepts/workloads/controllers/job/#integrate-with-workload-apis) | **Beta 로 올라옴** | `WorkloadWithJob` |
| [Deployment 연동](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#automatic-podgroup-management) | Alpha 로 새로 들어옴 | `WorkloadWithDeployment` |

원래는 이번에 갱 스케줄링과 묶음 선점을 GA 로 올릴 계획이었다. 선점 쪽 작업이 남아 **v1.39 로 미뤘다.**

말 정리:

- **PodGroup**: 파드 묶음. `minCount: 8` 이면 "8개를 다 놓을 수 있을 때만 놓는다"
- **CompositePodGroup**: PodGroup 들을 다시 묶은 나무 모양 구조. 이번에 깊이가 4단에서 **5단**으로 늘었다
- **Workload**: 묶음의 틀(템플릿). 컨트롤러가 이것으로 실제 PodGroup 을 찍어 낸다

### 1-1. 묶음이 안 놓이면 어디를 보나

예전에는 묶음이 실패하면 **파드마다 같은 실패 내용이 반복**됐다. 이제 파드의 `PodScheduled` 조건은 그룹만 가리킨다(`parent pod group "training-workers" is unschedulable`). 자세한 이유는 **PodGroup 의 `PodGroupInitiallyScheduled` 조건에 한 번만** 적힌다. `minCount` 를 못 채운 경우엔 **몇 개를 놓았고, 몇 개가 안 됐고, 몇 개는 아직 보지도 않았는지**까지 나온다.

설정이 잘못된 경우는 자리 부족과 따로 `PodGroupError` 로 알린다. 그룹 안 파드들의 `schedulerName` 이 다르거나, 우선순위 · `preemptionPolicy` 가 그룹과 다른 경우다. 이때는 스케줄링을 시도하지도 않는다.

### 1-2. 스케줄러 안에서 바뀐 것

- **`PlacementFeasible` 확장 지점**: 묶음을 놓을 때 스케줄러는 같은 클러스터 스냅샷에서 파드를 하나씩 대 보고, 하나 댈 때마다 "이 묶음이 아직 조건을 채울 수 있나"를 확인한다. 안 되면 일찍 포기한다. 이제 이 지점을 `KubeSchedulerConfiguration` 에서 **다른 확장 지점처럼 설정**할 수 있다
- 그래서 갱 스케줄링 플러그인은 더 이상 **Permit 을 쓰지 않는다**(`PreEnqueue` · `PlacementFeasible` 만). 심화 5편에서 본 확장 지점 그림에서 갱 스케줄링이 붙는 자리가 바뀐 것이다

> 올리기 전에: 직접 만든 스케줄러 설정에서 `plugins.permit.enabled` 에 `GangScheduling` 을 적어 두었다면 **지워야 한다.** 안 지우면 kube-scheduler 가 뜨지 않는다.
{: .prompt-warning }

### 1-3. 선점: 덜 아픈 노드부터

묶음을 위해 자리를 비울 때, 스케줄러는 쫓아낼 후보를 일단 다 뺐다고 가정하고 한 번 배치해 본 뒤 **살려 줄 수 있는 만큼 살린다.** 그런데 지금까지는 이 가정 배치에서 모든 노드가 똑같이 비어 보여서, 비싼 희생이 있는 노드로 흩어지기도 했다. v1.38 은 노드에 **순위**를 매긴다.

1. **더 쫓아낼 게 없는 노드**: 원래 빈 노드, 또는 같은 묶음 때문에 이미 비우기로 한 노드
2. 그다음은 비용 순서: PodDisruptionBudget 을 덜 어기는 쪽 → 희생 우선순위가 낮은 쪽 → 같은 우선순위면 수가 적은 쪽 → 덜 중요한 종류(낱개 파드 → 묶음 → 묶음의 묶음, 작은 묶음 먼저)

점수(Score) 플러그인은 **같은 순위 안에서만** 동점을 가른다. [심화 6편]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %}#2-선점-직접-일으키기)에서 파드 하나로 본 선점을 **여러 노드에 걸쳐 묶음으로** 하는 셈이다.

`preemptionPolicy` 도 이제 **그룹 단위**로 정식이다. 그룹의 PriorityClass 에서 채워지고, 그룹 안 파드는 모두 같은 값이어야 한다.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: high-priority-nonpreempting
value: 1000000
preemptionPolicy: Never
---
apiVersion: scheduling.k8s.io/v1beta1
kind: PodGroup
metadata:
  name: analytics-workers
spec:
  priorityClassName: high-priority-nonpreempting
  # preemptionPolicy: Never 는 PriorityClass 에서 채워진다
  schedulingPolicy:
    gang:
      minCount: 8
```

### 1-4. 토폴로지: 한 랙 안에 모으기

분산 학습은 파드끼리 주고받는 양이 많아서 **같은 랙 · 같은 존**에 모이는 게 좋다. PodGroup 에 토폴로지 조건을 적으면 스케줄러가 **랙 라벨 값마다 후보 배치**를 만들어 맞는지 보고 가장 좋은 것을 고른다.

큰 클러스터에서는 후보가 너무 많아서 새 설정 `percentageOfPlacementsToScore` 로 **맞는 배치를 몇 개 찾으면 멈출지** 정한다. 원문의 예로는 후보 500개에 30 이면 맞는 배치 150개를 찾은 뒤 멈춘다. 비워 두면 문제 크기에 따라 100% 에서 시작해 줄여 간다(노드 5,000개면 10%, 가장 낮게는 5%). v1.37 처럼 다 보려면 `100` 을 적는다.

### 1-5. Job 에 적는 법

대부분은 PodGroup 을 손으로 만들지 않고, **Job 같은 컨트롤러가 만들어 준다.** Job 의 `spec.scheduling` 에 적으면 Job 컨트롤러가 Workload 와 PodGroup 으로 바꾼다. 아래는 8개 파드를 **한 랙에 모두 놓거나, 하나도 안 놓는** Job 이다(원문 예).

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: training
spec:
  parallelism: 8
  completions: 8
  scheduling:
    schedulingPolicy:
      gang:
        minCount: 8
    schedulingConstraints:
      topology:
      - key: topology.example.com/rack
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: worker
        image: registry.example/training:latest
```

v1.37 에서 바뀐 점:

- CronJob 이 만든 Job 처럼 **주인이 있는 Job** 은 `spec.scheduling` 이 없으면 PodGroup 을 안 만든다
- Job 을 멈추면(suspend) PodGroup 은 지우고 Workload 는 남긴다. 다시 켜면 새로 만든다
- 참조한 스케줄링 객체가 없거나 잘못되면 Job 을 실패시키지 않고 **`SchedulingBlocked` 조건**을 걸고 파드 만들기를 멈춘다
- Deployment 는 Alpha 이고, 갱 스케줄링을 쓰려면 배포 전략이 **`Recreate`** 여야 한다

조심할 것: 기능 게이트가 꺼져 있으면 API 서버가 해당 칸을 **오류 없이 조용히 버린다.** 예를 들어 `TopologyAwareWorkloadScheduling` 이 꺼져 있으면 `schedulingConstraints` 가 사라진다. **만들기가 성공했다고 다 저장된 게 아니다.** 적용한 뒤 `kubectl get -o yaml` 로 다시 확인하는 습관이 필요하다. Job · Deployment 기본은 [기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %})에 있다.

### 바깥 도구와의 관계

JobSet · LeaderWorkerSet · Kubeflow Trainer 가 이미 이 틀(workloadbuilder)을 쓰기 시작했다. 앞으로 Kueue 같은 큐 시스템도 여기에 맞춰 **갱 스케줄링 · 토폴로지 배치를 각자 따로 만들지 않게** 하는 것이 다음 목표다. [Kueue · KAI 이야기]({% post_url chat/2026-12-03-nvidia-runai-open-source %})와 견줘 보면 흐름이 보인다.

**직접 확인**:

```bash
kubectl version                                       # 서버가 v1.38 인지
kubectl api-versions | grep scheduling                # scheduling.k8s.io/v1beta1 이 보이면 API 가 켜진 것
kubectl api-resources --api-group=scheduling.k8s.io   # podgroups · workloads 가 보이는지
kubectl get podgroups -A                              # 켜진 클러스터에서 묶음 목록
kubectl describe podgroup <이름> -n <네임스페이스>       # PodGroupInitiallyScheduled 조건을 본다
```

아무것도 켜지 않은 v1.37 kind 클러스터에서 둘째 줄은 `scheduling.k8s.io/v1` 하나, 셋째 줄은 `priorityclasses` 하나만 나왔다. 기본으로는 꺼져 있다는 뜻이다.

켜려면 테스트 클러스터에서 kube-apiserver 에 `--runtime-config=scheduling.k8s.io/v1beta1=true` 를 주고, 원하는 기능 게이트를 **kube-apiserver · kube-controller-manager · kube-scheduler** 에 맞춰 켠다(게이트마다 켜야 하는 곳이 다르다. 원문의 Getting started 참고). 이 글에서는 v1.38 클러스터로 직접 돌려 보지 않았다.

출처: [공식 블로그 "Workload-Aware Scheduling Core Is Now Beta", 12.17](https://kubernetes.io/blog/2026/12/17/kubernetes-v1-38-workload-aware-scheduling/) · [PodGroup 스케줄링 문서](https://kubernetes.io/docs/concepts/scheduling-eviction/podgroup-scheduling/) · [묶음 설계 권장 사항](https://kubernetes.io/docs/concepts/scheduling-eviction/podgroup-scheduling/#workload-design-recommendations) · [스케줄러 확장 지점](https://kubernetes.io/docs/reference/scheduling/config/#extension-points) · [KEP-4671](https://github.com/kubernetes/enhancements/issues/4671) · [KEP-5710](https://github.com/kubernetes/enhancements/issues/5710) · [KEP-5732](https://github.com/kubernetes/enhancements/issues/5732)
