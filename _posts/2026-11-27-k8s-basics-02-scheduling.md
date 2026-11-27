---
title: "쿠버네티스 기초 2 — 스케줄러는 파드를 어느 노드에 놓을까"
date: 2026-11-27 16:30:00 +0900
categories: [쿠버네티스 기초]
tags: [kubernetes, scheduler, requests, limits, nodeselector, affinity, taint, toleration]
toc: true
series: 쿠버네티스 기초
series_next:
  - "쿠버네티스 기초 3 — 여러 클러스터와 엣지 · 디바이스 노드"
image:
  path: /assets/img/posts/k8s-basics-02-scheduling.svg
  alt: 스케줄러가 노드를 거르고, 점수를 매기고, 파드를 묶는 과정
---

1편에서 "스케줄러가 파드를 어느 노드에 둘지 정한다"고 한 줄로 넘어갔다.
이번 편은 그 한 줄을 풀어 본다. 실제로 일하다 보면 **"파드가 왜 저 노드로 갔지?"**, **"왜 계속 Pending 이지?"** 를 제일 많이 묻게 되는데, 답은 거의 다 여기 있다.

## 1. 스케줄러가 하는 일은 딱 하나

> 노드가 정해지지 않은 파드를 보면, **노드 하나를 골라 이름을 적어 준다.**

파드를 띄우는 건 스케줄러가 아니다. 스케줄러는 파드에 `nodeName: 노드3` 을 적어 줄 뿐이고, 그 노드의 kubelet 이 그걸 보고 컨테이너를 띄운다.
그래서 스케줄러가 노드를 못 고르면 파드는 아무 데서도 안 뜬 채 **Pending** 으로 남는다.

## 2. 고르는 순서: 거르기 → 점수 → 묶기

![스케줄링 3단계: 새 파드가 들어오면 ① 조건이 안 맞는 노드를 거르고 ② 남은 노드에 점수를 매겨 ③ 가장 높은 노드에 묶는다](/assets/img/posts/k8s-basics-02-scheduling.svg){: w="960" h="470" }
_조건 하나라도 안 맞으면 탈락, 남은 노드 중 점수가 가장 높은 곳으로_

| 단계 | 하는 일 | 예 |
|---|---|---|
| ① 거르기 (Filter) | 이 파드를 **놓을 수 없는** 노드를 뺀다 | 남은 CPU · 메모리가 요청보다 적음, 라벨이 안 맞음, taint 를 못 견딤 |
| ② 점수 (Score) | 남은 노드에 점수를 매긴다 | 자원이 넉넉한 노드, 같은 앱이 덜 몰린 노드, "되도록 여기" 조건을 맞춘 노드 |
| ③ 묶기 (Bind) | 가장 높은 노드 이름을 파드에 적는다 | `nodeName: 노드3` |

①에서 노드가 하나도 안 남으면 그 파드는 Pending 이다. 그래서 Pending 원인을 찾을 때는 **"어떤 조건에서 걸러졌나"** 를 보면 된다.

## 3. 거르기에 쓰이는 조건 4가지

### 3-1. 자원 요청 (requests)

```yaml
resources:
  requests: {cpu: "500m", memory: "256Mi"}   # 이만큼은 꼭 필요함 → 스케줄러가 봄
  limits:   {cpu: "1",    memory: "512Mi"}   # 이 이상은 못 씀   → 노드(kubelet)가 막음
```

- `500m` = 0.5 코어(1000m = 1 코어)
- 스케줄러는 **requests 만** 본다. 노드의 "전체 용량 − 이미 배정된 requests 합" 이 이 파드의 requests 보다 작으면 탈락이다
- 실제로 노드가 한가해도 requests 합이 꽉 차 있으면 못 들어간다. 반대로 requests 를 안 적으면 0 으로 보고 어디든 들어간다
- limits 는 넘으면 CPU 는 느려지고(조절), 메모리는 컨테이너가 죽는다(OOMKilled)

> 처음엔 requests 를 크게 잡고 시작했다가 "노드가 놀고 있는데 왜 Pending?" 을 겪기 쉽다. `kubectl describe node` 의 **Allocated resources** 를 보면 requests 가 얼마나 찼는지 나온다.
{: .prompt-tip }

### 3-2. 노드 라벨로 고르기 (nodeSelector)

노드에도 라벨을 붙일 수 있다.

```bash
kubectl label node 노드3 disktype=ssd
```

```yaml
spec:
  nodeSelector:
    disktype: ssd          # 이 라벨이 있는 노드만
```

가장 간단한 "이 노드에만 놓아라" 방법이다. 맞는 노드가 없으면 Pending.

### 3-3. 더 자세한 조건 (nodeAffinity)

nodeSelector 의 확장판이다. **꼭** 지킬 조건과 **되도록** 지킬 조건을 나눌 수 있다.

```yaml
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:      # 꼭 → ① 거르기
      nodeSelectorTerms:
        - matchExpressions:
            - {key: kubernetes.io/arch, operator: In, values: [arm64]}
    preferredDuringSchedulingIgnoredDuringExecution:     # 되도록 → ② 점수
      - weight: 50
        preference:
          matchExpressions:
            - {key: disktype, operator: In, values: [ssd]}
```

- `required…` 는 거르기 단계에서 쓰인다. 안 맞으면 탈락
- `preferred…` 는 점수 단계에서 쓰인다. 맞으면 점수를 더 받을 뿐, 안 맞아도 놓일 수 있다
- 이름 끝의 `IgnoredDuringExecution` 은 "이미 떠 있는 파드는 나중에 라벨이 바뀌어도 쫓아내지 않는다"는 뜻이다

### 3-4. 노드가 거절하기 (taint) 와 견디기 (toleration)

앞의 셋은 **파드가** 노드를 고르는 방법이다. taint 는 반대로 **노드가** "웬만한 파드는 오지 마"라고 표시하는 방법이다.

```bash
kubectl taint node 노드4 dedicated=robot:NoSchedule
```

이 노드에는 아래처럼 **견디기(toleration)** 를 적은 파드만 들어갈 수 있다.

```yaml
tolerations:
  - {key: dedicated, operator: Equal, value: robot, effect: NoSchedule}
```

- 컨트롤 플레인 노드에 일반 파드가 안 가는 것도 이 방식이다
- 로봇 · 라즈베리파이처럼 아무 파드나 받으면 안 되는 노드에 taint 를 걸고, 그 장치용 파드에만 toleration 을 준다
- toleration 은 "들어갈 수 **있다**"일 뿐 "그 노드로 **가라**"가 아니다. 꼭 그 노드로 보내려면 nodeSelector · affinity 를 같이 쓴다

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| 이 파드를 **저 노드로** 보내기 | nodeSelector, nodeAffinity |
| 저 노드에 **아무 파드나 못 오게** 하기 | taint |
| taint 걸린 노드에 **이 파드는 들어가게** 하기 | toleration |

## 4. 직접 해 보기 (노드 1대짜리 K3s)

1편에서 만든 K3s 로 Pending 을 일부러 만들어 보고 고쳐 본다. 명령은 1편처럼 `sudo k3s kubectl` 기준이다(아래는 줄여서 `kubectl`).

### 4-1. 자원이 모자라서 Pending

```bash
kubectl run big --image=nginx:1.27 --overrides='{"spec":{"containers":[{"name":"big","image":"nginx:1.27","resources":{"requests":{"cpu":"64"}}}]}}'
kubectl get pod big                 # STATUS: Pending
kubectl describe pod big | tail -5  # Events 를 본다
```

Events 에 대략 이런 줄이 나온다.

```text
0/1 nodes are available: 1 Insufficient cpu.
```

"노드 1개 중 0개 가능, 1개가 CPU 부족으로 탈락" 이라는 뜻이다. ① 거르기 단계에서 어떤 조건에 몇 개가 걸렸는지 그대로 알려 준다.

```bash
kubectl delete pod big
```

### 4-2. 라벨이 없어서 Pending → 라벨 붙이면 풀림

```bash
kubectl run picky --image=nginx:1.27 --overrides='{"spec":{"nodeSelector":{"disktype":"ssd"}}}'
kubectl describe pod picky | tail -3      # ... didn't match Pod's node affinity/selector.
kubectl label node $(kubectl get node -o name | head -1 | cut -d/ -f2) disktype=ssd
kubectl get pod picky -w                  # 곧 Running (Ctrl+C)
```

라벨을 붙이는 순간 스케줄러가 다시 시도해서 파드가 뜬다. 파드를 다시 만들 필요가 없다.

```bash
kubectl delete pod picky
kubectl label node $(kubectl get node -o name | head -1 | cut -d/ -f2) disktype-   # 끝에 - = 라벨 지우기
```

### 4-3. taint 걸면 새 파드가 못 들어감

```bash
N=$(kubectl get node -o name | head -1 | cut -d/ -f2)
kubectl taint node $N dedicated=robot:NoSchedule
kubectl run guest --image=nginx:1.27
kubectl describe pod guest | tail -3      # ... had untolerated taint {dedicated: robot}
kubectl taint node $N dedicated-          # taint 지우기 → guest 가 곧 뜸
kubectl delete pod guest
```

> 노드가 1대뿐이라 taint 를 걸어 둔 채 잊으면 이후 파드가 전부 Pending 이 된다. 실습이 끝나면 꼭 지운다.
{: .prompt-warning }

## 5. Pending 일 때 보는 순서

1. `kubectl describe pod <파드>` 맨 아래 **Events** → `0/N nodes are available: …` 줄
2. 줄에 나온 이유별로
   - `Insufficient cpu/memory` → requests 줄이기, 또는 `kubectl describe node` 로 각 노드가 얼마나 찼는지 보기
   - `didn't match Pod's node affinity/selector` → `kubectl get node --show-labels` 로 라벨 확인
   - `had untolerated taint` → `kubectl describe node | grep Taints` 로 taint 확인
3. Events 가 비어 있으면 스케줄러까지 가지도 않은 것이다. 파드가 아니라 디플로이먼트 · 레플리카셋 쪽 Events 를 본다

## 6. 정리

- 스케줄러는 **노드 이름을 적어 줄 뿐**이고, 띄우는 건 그 노드의 kubelet 이다
- 고르는 순서는 **거르기 → 점수 → 묶기**. Pending 은 거르기에서 다 떨어졌다는 뜻이다
- 스케줄러는 **requests** 를 보고, limits 는 실행 중에 노드가 지킨다
- 파드가 노드를 고를 때는 nodeSelector · nodeAffinity, 노드가 파드를 거를 때는 taint, 그걸 통과하게 해 주는 게 toleration

다음 편에서는 클러스터가 여러 개일 때(Karmada), 그리고 로봇처럼 멀리 떨어진 작은 장치를 노드로 붙일 때(K3s · KubeEdge) 스케줄링이 어떻게 달라지는지 본다.

{% include series.html %}
