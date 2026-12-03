---
title: "쿠버네티스 기초 7 — 스케줄러는 파드를 어느 노드에 놓을까"
date: 2026-11-27 16:30:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, scheduler, requests, limits, nodeselector, affinity, taint, toleration]
toc: true
series: 쿠버네티스 기초
series_order: 7
image:
  path: /assets/img/posts/k8s-basics-scheduling.svg
  alt: 스케줄러가 노드를 거르고, 점수를 매기고, 파드를 묶는 과정
---

1편에서 "스케줄러가 파드를 어느 노드에 둘지 정한다"고 한 줄로 넘어갔다.
이번 편은 그 한 줄을 풀어 본다. 실제로 일하다 보면 **"파드가 왜 저 노드로 갔지?"**, **"왜 계속 Pending 이지?"** 를 제일 많이 묻게 되는데, 답은 거의 다 여기 있다.

> **따라 하기 전에**: 4장의 실습은 1편에서 만든 K3s(sudo 없이 `kubectl` 이 되는 상태)에서 그대로 따라 할 수 있다. 실습은 `lab` 네임스페이스 안에서 하고 끝에서 통째로 지운다. 노드에 붙인 라벨 · taint 도 마지막에 지운다.
{: .prompt-info }

## 1. 스케줄러가 하는 일은 딱 하나

> 노드가 정해지지 않은 파드를 보면, **노드 하나를 골라 이름을 적어 준다.**

파드를 띄우는 건 스케줄러가 아니다. 스케줄러는 파드에 `nodeName: 노드3` 을 적어 줄 뿐이고, 그 노드의 kubelet 이 그걸 보고 컨테이너를 띄운다.
그래서 스케줄러가 노드를 못 고르면 파드는 아무 데서도 안 뜬 채 **Pending** 으로 남는다.

## 2. 고르는 순서: 거르기 → 점수 → 묶기

![스케줄링 3단계: 새 파드가 들어오면 ① 조건이 안 맞는 노드를 거르고 ② 남은 노드에 점수를 매겨 ③ 가장 높은 노드에 묶는다](/assets/img/posts/k8s-basics-scheduling.svg){: w="960" h="470" }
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

노드에도 라벨을 붙일 수 있다. 예를 들어 노드가 여러 대인 클러스터에서 SSD 가 달린 `노드3` 에 표시를 해 두는 식이다.

```bash
kubectl label node 노드3 disktype=ssd     # 설명용 예. 노드 이름은 kubectl get node 로 본다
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
kubectl taint node 노드4 dedicated=robot:NoSchedule     # 설명용 예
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

> 3장의 `노드3` · `노드4` 명령은 노드가 여러 대인 클러스터를 가정한 설명용 예다. 노드 1대짜리 K3s 에서 그대로 치면 `nodes "노드3" not found` 가 난다. 직접 해 보는 건 4장에서 내 노드 이름으로 한다.
{: .prompt-info }

## 4. 직접 해 보기 (노드 1대짜리 K3s)

1편에서 만든 K3s 로 Pending 을 일부러 만들어 보고 고쳐 본다. 명령은 1편 ②처럼 sudo 없이 `kubectl` 이 되는 상태를 기준으로 한다.

### 4-0. 준비: 실습용 네임스페이스

이번 실습은 `lab` 이라는 네임스페이스 안에서만 하고, 끝에서 통째로 지운다.

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

노드 이름도 한 번 확인해 둔다. 아래에서 노드에 라벨 · taint 를 붙일 때 쓴다.

```bash
kubectl get node
```

```text
NAME    STATUS   ROLES                  AGE   VERSION
my-pc   Ready    control-plane,master   1d    v1.32.x+k3s1
```

`my-pc` 자리에 내 컴퓨터 이름이 나온다. 아래 명령은 이 이름을 `N` 이라는 변수에 담아 쓰니, 이름을 직접 옮겨 적을 필요는 없다.

```bash
N=$(kubectl get node -o jsonpath='{.items[0].metadata.name}')
echo $N        # 내 노드 이름이 나오면 된다
```

> 터미널 창을 새로 열면 변수 `N` 이 사라진다. 그때는 위 `N=...` 줄을 다시 친다.
{: .prompt-tip }

### 4-1. 자원이 모자라서 Pending

CPU 를 64개 달라는 파드를 만든다. 연습용 컴퓨터에 64코어가 있을 리 없으니 들어갈 노드가 없다.

`big.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: big
spec:
  containers:
    - name: web
      image: nginx:1.27
      resources:
        requests:
          cpu: "64"          # CPU 64개를 달라고 함
```

```bash
kubectl apply -f big.yaml
kubectl get pod big
```

```text
NAME   READY   STATUS    RESTARTS   AGE
big    0/1     Pending   0          5s
```

몇 번을 다시 쳐도 계속 `Pending` 이다. 이유는 `describe` 맨 아래 **Events** 에 있다.

```bash
kubectl describe pod big | tail -3
```

```text
  Type     Reason            Age   From               Message
  ----     ------            ----  ----               -------
  Warning  FailedScheduling  4s    default-scheduler  0/1 nodes are available: 1 Insufficient cpu. preemption: 0/1 nodes are available: 1 No preemption victims found for incoming pod.
```

앞부분 `0/1 nodes are available: 1 Insufficient cpu.` 가 핵심이다. "노드 1개 중 들어갈 수 있는 노드 0개, 1개는 CPU 부족으로 탈락"이라는 뜻이다. ① 거르기 단계에서 어떤 조건에 몇 개가 걸렸는지 그대로 알려 준다. 뒤의 `preemption: ...` 은 "다른 파드를 밀어내도 자리가 안 난다"는 뜻이라 지금은 신경 쓰지 않아도 된다.

```bash
kubectl delete pod big
```

### 4-2. 라벨이 없어서 Pending → 라벨 붙이면 풀림

`disktype: ssd` 라벨이 붙은 노드에만 가겠다는 파드다. 내 노드에는 아직 그런 라벨이 없다.

`picky.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: picky
spec:
  nodeSelector:
    disktype: ssd            # 이 라벨이 있는 노드에만
  containers:
    - name: web
      image: nginx:1.27
```

```bash
kubectl apply -f picky.yaml
kubectl describe pod picky | tail -1
```

```text
  Warning  FailedScheduling  4s    default-scheduler  0/1 nodes are available: 1 node(s) didn't match Pod's node affinity/selector. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
```

이번에는 이유가 `didn't match Pod's node affinity/selector` 다. 노드에 라벨을 붙여 준다.

```bash
kubectl label node $N disktype=ssd
```

```text
node/my-pc labeled
```

```bash
kubectl get pod picky -w        # 바뀌는 걸 지켜본다. 다 봤으면 Ctrl+C
```

```text
NAME    READY   STATUS              RESTARTS   AGE
picky   0/1     Pending             0          40s
picky   0/1     ContainerCreating   0          41s
picky   1/1     Running             0          43s
```

라벨을 붙이는 순간 스케줄러가 다시 시도해서 파드가 뜬다. 파드를 지우고 다시 만들 필요가 없다.

파드와 라벨을 치운다. 라벨 이름 끝에 `-` 를 붙이면 그 라벨을 지운다는 뜻이다.

```bash
kubectl delete pod picky
kubectl label node $N disktype-
```

```text
pod "picky" deleted
node/my-pc unlabeled
```

### 4-3. taint 걸면 새 파드가 못 들어감

노드에 "아무 파드나 오지 마" 표시(taint)를 건다.

```bash
kubectl taint node $N dedicated=robot:NoSchedule
```

```text
node/my-pc tainted
```

toleration 이 없는 평범한 파드를 하나 만든다.

```bash
kubectl run guest --image=nginx:1.27
kubectl describe pod guest | tail -1
```

```text
  Warning  FailedScheduling  3s    default-scheduler  0/1 nodes are available: 1 node(s) had untolerated taint {dedicated: robot}. preemption: ...
```

이유가 `had untolerated taint {dedicated: robot}` 다. taint 를 지우면(끝에 `-`) 곧 뜬다.

```bash
kubectl taint node $N dedicated-
kubectl get pod guest -w        # Running 이 되면 Ctrl+C
```

```text
node/my-pc untainted
NAME    READY   STATUS              RESTARTS   AGE
guest   0/1     Pending             0          30s
guest   0/1     ContainerCreating   0          31s
guest   1/1     Running             0          33s
```

> 노드가 1대뿐이라 taint 를 걸어 둔 채 잊으면 이후 파드가 전부 Pending 이 된다. 실습이 끝나면 꼭 지운다. 남아 있는지는 `kubectl describe node $N | grep Taints` 로 본다. `Taints: <none>` 이면 깨끗하다.
{: .prompt-warning }

### 4-4. 정리

네임스페이스를 기본(`default`)으로 되돌리고, 실습용 네임스페이스를 통째로 지운다. 안에 남은 파드(`guest`)도 같이 지워진다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

노드의 라벨과 taint 는 네임스페이스 밖에 있어서 같이 지워지지 않는다. 남아 있지 않은지 확인한다.

```bash
kubectl get node --show-labels | grep -c disktype     # 0 이면 라벨 없음
kubectl describe node | grep Taints                   # Taints: <none> 이면 taint 없음
```

## 5. Pending 일 때 보는 순서

1. Pending 인 파드부터 찾는다. `kubectl get pod -A --field-selector=status.phase=Pending` 을 치면 모든 네임스페이스에서 Pending 인 파드만 나온다
2. `kubectl describe pod <파드 이름> -n <네임스페이스>` 맨 아래 **Events** → `0/N nodes are available: …` 줄
3. 줄에 나온 이유별로
   - `Insufficient cpu/memory` → requests 줄이기, 또는 `kubectl describe node` 로 각 노드가 얼마나 찼는지 보기
   - `didn't match Pod's node affinity/selector` → `kubectl get node --show-labels` 로 라벨 확인
   - `had untolerated taint` → `kubectl describe node | grep Taints` 로 taint 확인
4. 파드는 있는데 Events 가 비어 있으면, 스케줄러가 아직 이 파드를 보지 않은 것이다. 파드의 `schedulerName` 이 잘못 적혔거나(없는 스케줄러 이름) 스케줄러가 멈춘 경우다. `kubectl get pod <이름> -o jsonpath='{.spec.schedulerName}'` 로 확인한다(보통 `default-scheduler`)
5. 파드가 **아예 안 보이면** 스케줄러 문제가 아니다. 파드를 만드는 쪽(레플리카셋 · 잡)이 만들다 막힌 것이니 `kubectl describe rs` 의 Events 를 본다(쿼터 초과, 권한 오류 등. 8 · 9편)

## 6. 정리

- 스케줄러는 **노드 이름을 적어 줄 뿐**이고, 띄우는 건 그 노드의 kubelet 이다
- 고르는 순서는 **거르기 → 점수 → 묶기**. Pending 은 거르기에서 다 떨어졌다는 뜻이다
- 스케줄러는 **requests** 를 보고, limits 는 실행 중에 노드가 지킨다
- 파드가 노드를 고를 때는 nodeSelector · nodeAffinity, 노드가 파드를 거를 때는 taint, 그걸 통과하게 해 주는 게 toleration

다음 8편에서는 파드가 노드에 올라간 **뒤**, requests · limits 를 넘으면 실제로 무슨 일이 생기는지(QoS · OOMKilled · CPU 스로틀링) 본다.

{% include series.html %}
