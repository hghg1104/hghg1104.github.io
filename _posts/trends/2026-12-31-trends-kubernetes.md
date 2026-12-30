---
title: "쿠버네티스 최신 동향 — 2026.12.31"
date: 2026-12-31 08:00:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-31-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, kube-apiserver, watch, watch-cache, go-gc, managedfields, server-side-apply, kind]
---

12.29 에 공식 블로그에 v1.38 글이 한 편 더 올라왔다. 같은 날 나온 CNCF 글(MCP 기억 서버)은 [어제 동향]({% post_url trends/2026-12-30-trends-kubernetes %}#2-고장-난-파드가-drain-을-막을-때--pdb-의-unhealthypodevictionpolicy)에서 다뤘다. 이번 글은 새 기능 소개가 아니라 **API 서버 속을 고친 이야기**다. 그래서 v1.38 kind 클러스터를 직접 만들어 v1.37 과 나란히 재 봤다.

> 한 줄 요약: 큰 클러스터가 느려지면 etcd 를 먼저 의심하기 쉽다. 그런데 요즘 먼저 막히는 곳은 **kube-apiserver 의 Go 가비지 컬렉터(GC)** 다. 작은 패치 하나에도 API 서버는 **객체 전체**를 풀고 · 합치고 · 다시 싸느라 객체 크기의 수십 ~ 백수십 배 메모리를 새로 잡는다. Go 런타임은 코어 수와 상관없이 **초당 약 8GB 할당** 근처에서 벽에 닿는다. v1.38 은 요청마다 잡는 메모리를 줄여, 같은 벽 아래에서 버틸 수 있는 쓰기를 늘렸다(원문 측정: 파드 쓰기 1,800 → 4,800 QPS, v1.36 → v1.38). kind 클러스터에서 패치 한 번의 할당을 재 보니 v1.37 약 535 KiB, v1.38 약 440 KiB 였다.
{: .prompt-info }

## 1. API 서버의 쓰기 한계는 Go GC 가 정한다 — v1.38 의 할당 줄이기

**왜 볼 만한가**: [심화 1편]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %}#4-watch-바뀐-것만-흘려받기)에서 API 서버가 resourceVersion · watch · 인포머로 변화를 흘려보내는 구조를 봤다. 이 글은 그 구조가 **큰 클러스터에서 어디부터 막히는지**, v1.38 에서 무엇을 고쳤는지를 숫자로 보여 준다. 운영자가 따로 할 일은 없다(올리면 저절로 좋아진다). 대신 "파드 객체가 커지면 왜 컨트롤 플레인이 힘들어지나"를 이해하기에 좋다.

### 작은 변화도 객체 전체로 흐른다

- 돌아가는 클러스터의 일은 대부분 **작은 변화를 퍼뜨리는 일**이다. 스케줄러가 `spec.nodeName` 을 채우고, kubelet 이 컨테이너 상태 한 줄을 바꾼다.
- 쿠버네티스는 "원하는 상태와 관찰한 상태를 맞추는" 구조라 거의 늘 **객체 전체**를 주고받는다. 상태 패치 한 줄에도 API 서버는 두 길 모두에서 객체 전체를 다룬다. 하나는 저장하는 길(etcd 에 쓰기)이고, 다른 하나는 watch 로 알리는 길(지켜보는 쪽에 보내기)이다.
- 단계로 보면 이렇다. 들어온 요청을 풀고(decode) → 패치를 합치고(merge) → 검사하고 → etcd 에 넣을 protobuf 로 싸고 → etcd 가 돌려준 watch 이벤트를 다시 풀어 watch 캐시에 넣고 → 지켜보는 쪽마다 내보낸다. **단계마다 메모리를 새로 잡는다.**
- 맨 파드 매니페스트는 수백 바이트다. 하지만 실제 운영 파드는 사이드카 · 볼륨 · 스케줄링 규칙 · [DRA](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/) · 상태 · server-side apply 기록(`managedFields`)이 붙어 **수십 KB** 가 흔하다([이슈 #138415](https://github.com/kubernetes/kubernetes/issues/138415)). init 컨테이너 · 프로브 · readiness gate 는 파드 하나를 띄우는 데 드는 패치 **횟수**를 늘린다.
- 그래서 업데이트 한 번이 원래 객체 크기의 **최대 150배**를 할당한다고 한다.

### 벽: 초당 약 8GB 할당

- Go 런타임은 코어 수와 상관없이 **계속 할당하는 속도가 약 6 ~ 8 GB/s** 에 이르면 한계에 닿는다. 그 속도에서는 GC 의 sweep 단계 안에서 일어나는 원자적 CAS 경합이 CPU 대부분을 먹는다.
- `GOGC` 를 올리면 힙을 훨씬 크게 쓰는 대가로 잠깐 여유가 생길 뿐이다([Go GC 안내서](https://go.dev/doc/gc-guide)).
- API 서버를 여러 대 띄워도 한계를 미룰 뿐이다. 어느 대든 etcd 를 watch 하고, 모든 쓰기를 자기 watch 캐시에 풀어 넣고, 캐시 전체를 메모리에 따로 들고 있어야 하기 때문이다.
- 원문의 식: **버틸 수 있는 최대 쓰기 QPS ≈ 할당 한계 ÷ 쓰기 한 번에 잡는 양**. 쓰기를 늘리려면 쓰기 한 번에 잡는 바이트를 줄여야 한다.

원문의 쓰기 처리량 벤치마크(96코어 VM, `GOGC=100`, 30KB 파드 1만 개 저장, 클러스터 전체 파드를 지켜보는 protobuf watch 10개, 파드 상태 패치를 계속 넣음)에서 **건강하게 버틴 한계**는 이랬다.

| 버전 | 버틴 쓰기 | 쓰기 한 번 할당 | 그때 할당 속도 | 패치 지연 P50 / P99 |
|---|---|---|---|---|
| v1.36 | 1,800 QPS | 4,472 KiB | 8.23 GB/s | 35 ms / 98 ms |
| v1.37 | 3,000 QPS | 2,724 KiB | 8.41 GB/s | 29 ms / 97 ms |
| v1.38 | 4,800 QPS | 1,586 KiB | 7.77 GB/s | 16 ms / 49 ms |

세 버전 모두 **할당 속도는 약 8 GB/s 로 같다.** 쓰기 한 번에 잡는 양이 줄어든 만큼 버틴 쓰기가 거의 그대로 올랐다. 같은 원문에서 초당 1,000번 쓰기로 고정해 재면 API 서버 CPU 가 15.6 → 7.1 코어(v1.36 → v1.38)로 줄었다.

### 한 번 밀리면 더 밀린다: 비상 경로 셋

평소 처리량의 한계와 별개로 더 고약한 문제가 있다. 할당 한계에 닿으면 Go 런타임 안에서 도는 모든 일이 느려진다. 그러면 시간 초과 · 충돌을 보고 움직이는 **비상 경로**가 켜진다. 그런데 이 길들이 평소보다 **훨씬 많이** 할당한다. 그래서 한계 근처에서 처리량이 반으로 떨어지고, 클라이언트 요청이 2 ~ 3배 줄 때까지 회복되지 않는다(원문 표현은 "sticky degradation").

| 비상 경로 | 언제 켜지나 | 왜 비싼가 |
|---|---|---|
| etcd 에서 바로 list | watch 캐시가 etcd 보다 3초 넘게 뒤처지거나, 페이지 나누기에 쓸 스냅샷이 없을 때 | 쓰기마다 한 번 풀면 될 객체를 **list 요청마다** 전부 다시 푼다 |
| 충돌 재시도 | 캐시가 뒤처져 옛 값을 읽고 고쳤다가 [409 충돌]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %}#3-동시에-고치면-409-conflict) | 원본을 다시 가져와 풀기를 되풀이한다. 깨끗한 쓰기의 2 · 3 · 10배 일 |
| watch 강제 종료 | 느린 watch 의 채널이 차서 정해진 시간을 다 쓰면 | 끊긴 클라이언트와 [인포머]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %}#6-인포머-컨트롤러가-api-서버를-안-두드리는-법)가 다시 watch 하거나 **전체 list** 를 다시 한다 |

### v1.38 에서 바뀐 것

두 갈래다. 평소 길에서 할당을 줄이는 것, 그리고 비상 경로로 빠지지 않게 하는 것.

1. **watch list 가 정식(GA)이 됐다** — [KEP-3157](https://www.kubernetes.dev/resources/keps/3157/). 인포머가 처음 목록을 큰 list 한 번 대신 **watch 스트림**으로 받는다([streaming lists 문서](https://kubernetes.io/docs/reference/using-api/api-concepts/#streaming-lists)). 이번에 그냥 list 보다 빨라져서 GA 가 됐다. 그 과정에서 watch 이벤트를 보낼 때 하던 방어용 DeepCopy 를 빼는 등의 정리가 들어갔다.
2. **server-side apply 의 `managedFields` 를 가볍게** — 필드마다 누가 고쳤는지 적는 [managedFields](https://kubernetes.io/docs/reference/using-api/server-side-apply/#field-management) 처리가 쓰기 경로 할당의 **절반 넘게** 차지했다.
   - 필요 없는 변환을 건너뛰어 update 할당을 약 20%, strategic merge patch 에서 고친 최상위 필드만 변환해 patch 할당을 약 30% 줄였다.
   - managedFields 안의 문자열을 객체끼리 메모리에서 **같이 쓰게**(Go string interning) 했다. 이것만으로 protobuf watch 할당이 30%, 쓰기 요청 할당이 최대 15% 더 줄었다.
   - 클라이언트가 managedFields 를 **아예 안 받겠다고** 할 수 있게 했다([KEP-5958](https://www.kubernetes.dev/resources/keps/5958/), Alpha). 아래에서 직접 해 본다.
3. **검사 · CEL 어드미션** — 선언형 검사에서 복사를 줄여 update · patch 바이트를 10% 줄였다. [어제 본 ValidatingAdmissionPolicy]({% post_url trends/2026-12-30-trends-kubernetes %}#1-rbac-이-못-보는-것-객체-안을-보는-정책)도 CEL 쪽을 고쳐 할당 바이트가 20% 줄었다.
4. **충돌 재시도를 캐시에서** — 쓰기가 충돌하면 etcd 를 다시 읽어 푸는 대신, watch 캐시가 필요한 번호(revision)에 닿을 때까지 기다린다. 그런 다음 캐시의 스냅샷(B-tree)에서 **이미 풀어 둔 객체**를 꺼낸다. 지연은 조금 늘지만 대신 오래 버틴다. 전에는 시험마다 충돌 비율이 5% 에서 100% 까지 튀어 처리량이 반토막 났다. 바꾼 뒤에는 QPS 를 더 올려도 15% 정도로 일정했다.
5. **느린 watch 를 끊지 않고 기다려 준다** — [KEP-6268](https://www.kubernetes.dev/resources/keps/6268/), 기능 게이트 `WatchCacheStallResume`.
   - 전에는 어느 watch 의 버퍼가 차면 잠깐 다른 watch 까지 멈췄다가 늦은 쪽을 끊었다. 끊긴 쪽은 기다리지 않고 바로 다시 붙는다. 그러면서 더 넓은 구간을 다시 받느라 "재접속 · 재list 폭풍"이 났다.
   - v1.38 은 etcd 의 synced / unsynced watcher 방식을 빌렸다. 늦은 쪽은 "뒤처짐"으로 표시만 하고 다른 watch 는 막지 않는다. 늦은 쪽은 뒤에서 watch 캐시 기록으로 따라잡은 뒤 **같은 연결**로 실시간 흐름에 다시 합친다.
   - [410 Gone]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %}#5-번호가-너무-오래되면-410-gone)은 따라잡을 위치가 기록 창 밖으로 밀려났을 때만 준다. watch 강제 종료가 100분의 1로 줄었다.

v1.38 에서 `ConsistentGetFromCache` 가 Beta 가 되어 `WatchCacheStallResume` 과 함께 **기본으로 켜진다**. 올리기만 하면 메모리 · CPU 가 줄고 쓰기 한계가 오른다.

### 아직 남은 것

- 상태 한 칸만 바뀌어도 여전히 객체 전체를 풀고 싼다. 다음 목표는 `status` 나 `spec.nodeName` 처럼 작은 부분만 바뀔 때 **객체 크기에 비례하는 일**을 없애는 것, 그리고 managedFields 를 없애는 것이다([KEP-6404](https://www.kubernetes.dev/resources/keps/6404/) 의 "Potential Future Extensions").
- 30KB 파드로 노드 5,000대 규모 시험을 돌려(파드 객체 합 4.5GB, v1.37 시험의 1.5GB 의 3배) API 서버 쓰기는 더 이상 병목이 아니게 됐다. 다음 병목으로 꼽힌 것은 시험 도구 자체 · etcd 저장 한도(시험용을 20 → 32 GiB 로 올림) · gzip 압축을 켠 클러스터 전체 list 지연 · 복잡한 파드 어피니티 때문에 생기는 스케줄러 할당이다.

운영하는 쪽에서 가져갈 것은 이 정도다. **객체가 클수록, 상태를 자주 고칠수록** API 서버가 쓰기 한 번에 치르는 값이 커진다. 몇 초마다 상태를 고치는 컨트롤러 · 에이전트가 많다면 "횟수 × 객체 크기"를 한 번 따져 볼 만하다. 처리량이 떨어진 채로 안 돌아오는 장면을 봤다면 아래 6단계의 지표를 같이 본다.

### 직접 해 보기: 패치 한 번에 API 서버가 잡는 메모리

노드 1대짜리 kind 클러스터 두 개(v1.37 · v1.38)에서 똑같이 돌렸다. kind 의 v1.38 노드 이미지는 아직 공개되지 않았다([12.20 동향]({% post_url trends/2026-12-20-trends-kubernetes %})에서도 이 때문에 끝까지 못 봤다). 그래서 kind 에 들어 있는 기능으로 **릴리스 바이너리에서 직접 만들었다**([kind 문서: Building Images](https://kind.sigs.k8s.io/docs/user/quick-start/#building-images)). 이름은 아무거나 붙여도 된다.

```bash
kind build node-image v1.38.0 --image kindest/node:v1.38.0-local
kind create cluster --name apiw138 --image kindest/node:v1.38.0-local
```

빌드가 `Image "kindest/node:v1.38.0-local" build completed.` 로 끝나면 이미지가 다 된 것이다. 1 ~ 6단계는 K3s 같은 지금 클러스터에서도 그대로 돈다. 옛 버전이면 v1.38 기능 이름이 안 나올 뿐이다. `jq` 가 필요하다(없으면 [팁 3편]({% post_url 2026-12-03-k8s-tip-output-fields %})처럼 `sudo apt install -y jq`).

**1단계 — 내 API 서버에 켜진 기능 보기**

```bash
kubectl get --raw /metrics | grep -E 'kubernetes_feature_enabled\{name="(WatchList|ConsistentGetFromCache|WatchCacheStallResume|ManagedFieldsOptOut)"'
```

v1.37 에서는 한 줄만 나온다.

```text
kubernetes_feature_enabled{name="WatchList",stage="BETA"} 1
```

v1.38 에서는 네 줄이다.

```text
kubernetes_feature_enabled{name="ConsistentGetFromCache",stage="BETA"} 1
kubernetes_feature_enabled{name="ManagedFieldsOptOut",stage="ALPHA"} 0
kubernetes_feature_enabled{name="WatchCacheStallResume",stage="BETA"} 1
kubernetes_feature_enabled{name="WatchList",stage=""} 1
```

끝의 `1` 은 켜짐, `0` 은 꺼짐이다. `stage=""` 는 정식(GA)이라는 뜻이다. `WatchList` 가 v1.37 의 `BETA` 에서 GA 로 바뀌었고, 두 기능이 Beta 로 켜져 들어왔다. managedFields 빼고 받기는 Alpha 라 꺼져 있다. K3s 1.32 에서 쳐 보면 v1.37 처럼 `WatchList` 한 줄만 나온다.

**2단계 — 시험용 파드 하나**

```bash
kubectl create namespace apiw-lab
cat > pod.yaml <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: web
  namespace: apiw-lab
  labels:
    app: web
spec:
  containers:
  - name: web
    image: registry.k8s.io/pause:3.10
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
EOF
kubectl apply -f pod.yaml
kubectl wait -n apiw-lab --for=condition=Ready pod/web --timeout=120s
```

`pod/web condition met` 이 나오면 된다. 아무 일도 안 하는 `pause` 컨테이너 하나짜리라 이미지가 작다.

**3단계 — 파드가 API 서버에서 실제로 얼마나 큰가**

`kubectl get --raw` 는 kubectl 이 다듬기 전의 API 서버 응답 그대로다([심화 1편]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %}#2-resourceversion-객체마다-붙는-번호)에서 썼다).

```bash
kubectl get --raw /api/v1/namespaces/apiw-lab/pods/web | wc -c
kubectl get --raw /api/v1/namespaces/apiw-lab/pods/web | jq -c '.metadata.managedFields' | wc -c
kubectl get --raw /api/v1/namespaces/apiw-lab/pods/web | jq -r '.metadata.managedFields[].manager'
```

v1.38 에서 나온 값이다(v1.37 은 5361 · 1786 으로 거의 같았다).

```text
5384
1786
kubectl-client-side-apply
kubelet
```

컨테이너 하나짜리 작은 파드도 JSON 으로 약 **5.4KB** 이고, 그중 **3분의 1(1,786 바이트)이 managedFields** 다. 이 파드의 필드 주인은 `kubectl apply` 와 kubelet(상태 칸) 둘이다. `kubectl get -o yaml` 은 이 칸을 기본으로 숨긴다(보려면 `--show-managed-fields`). 그래서 평소에는 이 칸이 이렇게 큰 줄 잘 모른다.

**4단계 — 내장 부품이 쓰는 protobuf 로는 얼마나 되나**

[kubectl proxy](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_proxy/) 는 kubeconfig 의 인증을 대신 붙여 주는 로컬 문이다. 이걸 띄우면 `curl` 로 API 를 바로 부를 수 있다. 같은 객체를 [protobuf 형식](https://kubernetes.io/docs/reference/using-api/api-concepts/#protobuf-encoding)으로 달라고 해 본다.

```bash
kubectl proxy --port 8001 > /dev/null &
sleep 2
curl -s -H 'Accept: application/vnd.kubernetes.protobuf' localhost:8001/api/v1/namespaces/apiw-lab/pods/web | wc -c
```

```text
3384
```

JSON 의 약 63% 다. 스케줄러 · 컨트롤러 매니저는 기본으로 protobuf 로 주고받고, etcd 에도 protobuf 로 저장된다([심화 1편 7장]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %}#7-etcd-안에서는-어떻게-생겼나)).

**5단계 — 패치 한 번에 API 서버가 잡는 메모리 재기**

API 서버의 `/metrics` 에 있는 `go_memstats_alloc_bytes_total` 은 프로세스가 시작한 뒤 **할당한 바이트의 누적 합**이다(GC 가 치워도 줄지 않는다). 이 값을 패치 전후로 읽는다. 가만히 있을 때도 할당은 조금씩 늘어난다. 그래서 그 몫을 먼저 재서 뺀다.

```bash
cat > alloc-per-write.sh <<'EOF'
#!/bin/bash
# kubectl proxy --port 8001 이 떠 있어야 한다
P=localhost:8001
N=300
alloc() { curl -s $P/metrics | awk '/^go_memstats_alloc_bytes_total/ {printf "%.0f", $2}'; }

# 1) 가만히 있을 때 1초에 얼마나 할당하나 (10초 재기)
a=$(alloc); t0=$(date +%s.%N); sleep 10; b=$(alloc); t1=$(date +%s.%N)
idle=$(awk -v a=$a -v b=$b -v t0=$t0 -v t1=$t1 'BEGIN {print (b-a)/(t1-t0)}')

# 2) 어노테이션 하나만 바꾸는 패치를 N번
a=$(alloc); t0=$(date +%s.%N)
for i in $(seq 1 $N); do
  curl -s -o /dev/null -X PATCH -H 'Content-Type: application/merge-patch+json' \
    -d "{\"metadata\":{\"annotations\":{\"try\":\"$i\"}}}" \
    $P/api/v1/namespaces/apiw-lab/pods/web
done
b=$(alloc); t1=$(date +%s.%N)

# 3) 늘어난 양에서 평소 몫을 빼고 N 으로 나눈다
awk -v a=$a -v b=$b -v t0=$t0 -v t1=$t1 -v idle=$idle -v n=$N 'BEGIN {
  dt = t1 - t0
  printf "평소 %.1f MB/s, 패치 %d번 %.1f초, 한 번에 %.0f KiB\n", idle/1e6, n, dt, ((b-a) - idle*dt)/n/1024 }'
EOF
chmod +x alloc-per-write.sh
./alloc-per-write.sh
./alloc-per-write.sh
./alloc-per-write.sh
```

한 번에 15초쯤 걸린다. v1.38 에서 세 번 돌린 결과다.

```text
평소 1.4 MB/s, 패치 300번 2.8초, 한 번에 443 KiB
평소 1.8 MB/s, 패치 300번 2.7초, 한 번에 441 KiB
평소 1.5 MB/s, 패치 300번 2.8초, 한 번에 436 KiB
```

같은 일을 v1.37 클러스터에서 한 결과와 나란히 놓으면 이렇다.

| | v1.37 | v1.38 |
|---|---|---|
| 파드 JSON 크기 | 5,361 바이트 | 5,384 바이트 |
| 패치 한 번 할당 (세 번) | 535 · 539 · 532 KiB | 443 · 441 · 436 KiB |
| 객체 크기의 몇 배 | 약 100배 | 약 84배 |

- 바꾼 것은 어노테이션 `try` 하나다. 그래도 API 서버는 5.4KB 객체 전체를 풀고 싼다. 거기에 이 파드를 지켜보는 kubelet · 스케줄러 · 컨트롤러 매니저에 이벤트를 보내는 일까지 해서 **한 번에 수백 KiB** 를 잡는다.
- v1.38 에서 **약 18% 줄었다.** 원문 벤치마크의 v1.37 → v1.38 감소(쓰기 한 번 2,724 → 1,586 KiB, 약 42%)보다는 작다. 원문은 30KB 파드 · watch 10개 · 큰 VM 이고 우리는 5KB 파드 · 노드 1대다. 파드가 작으면 요청마다 드는 고정 비용(인증 · 응답 쓰기 같은 것)의 몫이 커서 그런 것으로 보인다(추정).
- 클러스터 전체 파드를 지켜보는 protobuf watch 를 `curl` 로 10개 더 붙이고 재 봐도 한 번에 v1.37 531 ~ 579, v1.38 430 ~ 501 KiB 로 **크게 늘지 않았다.** watch 캐시는 이벤트를 형식마다 한 번 직렬화해 두고 여러 watch 가 같이 쓴다(KEP-5958 설명에 나오는 `cachingObject`). 그래서 형식이 같은 watch 는 늘어나도 직렬화를 다시 하지 않는다.
- 한 번 더 확인해 보면 패치 뒤 필드 주인에 `curl` 이 늘어 있다. apply 가 아닌 요청은 HTTP `User-Agent` 헤더에서 주인 이름을 정한다([문서](https://kubernetes.io/docs/reference/using-api/server-side-apply/#managers)).

```bash
kubectl get --raw /api/v1/namespaces/apiw-lab/pods/web | jq -r '.metadata.managedFields[].manager'
```

```text
kubectl-client-side-apply
kubelet
curl
```

> K3s 는 API 서버 · 스케줄러 · 컨트롤러 매니저 · kubelet 이 **한 프로세스**에서 돈다. 그래서 `go_memstats_alloc_bytes_total` 에 다른 부품이 잡은 메모리까지 섞인다. 버전끼리 비교하려면 kind 처럼 API 서버가 따로 도는 클러스터가 깔끔하다.
{: .prompt-tip }

**6단계 — 비상 경로로 빠지고 있나 보는 지표**

```bash
kubectl get --raw /metrics | grep -E '^apiserver_watch_cache_consistent_read_total.*resource="pods"'
kubectl get --raw /metrics | grep -E '^apiserver_watch_cache_watcher_stalls_total.*resource="pods"'
```

v1.38 에서 나온 값이다.

```text
apiserver_watch_cache_consistent_read_total{fallback="false",group="",resource="pods",success="true"} 91
apiserver_watch_cache_watcher_stalls_total{group="",resource="pods"} 0
```

- 첫 줄은 "최신 값으로 읽어 달라"는 요청을 watch 캐시가 처리한 횟수다. `fallback="true"` 인 줄이 생기고 늘어나면, 캐시가 제때 따라잡지 못해 etcd 로 넘긴 것이다. 위 표의 첫 번째 비상 경로다.
- 둘째 줄은 v1.38 에 새로 생긴 지표다. 버퍼가 차서 끊기는 대신 "뒤처짐"으로 넘어간 watch 의 횟수다. 지금 따라잡는 중인 watch 수는 `apiserver_watch_cache_stalled_watchers` 로 본다. v1.37 에는 이 지표가 없어서 둘째 줄은 아무것도 안 나온다. 다른 지표는 [쿠버네티스 지표 목록](https://kubernetes.io/docs/reference/instrumentation/metrics/)에 있다.

**7단계(v1.38, 기능 게이트 켜기) — managedFields 빼고 받기**

KEP-5958 은 요청의 `Accept` 헤더에 `drop=metadata.managedFields` 를 붙이면 API 서버가 **보내기 전에** managedFields 를 떼어 내게 한다. 응답을 짧게 만드는 것만이 아니다. API 서버가 직렬화할 양과 클라이언트가 받아서 메모리에 올렸다 버릴 양을 함께 줄이려는 것이다. Alpha 라서 게이트를 켠 클러스터를 따로 만들었다.

```bash
cat > gate.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
featureGates:
  ManagedFieldsOptOut: true
EOF
kind create cluster --name apiw138g --image kindest/node:v1.38.0-local --config gate.yaml
```

새 클러스터에서 2 ~ 6단계를 그대로 한 뒤(그래서 패치 900번의 흔적이 붙어 있다) 이어서 친다. `curl` 로 받으면 사람이 보기 좋게 들여쓴 JSON 이 온다(`curl -s $P | head -3` 해 보면 줄이 나뉘어 있다). 그래서 크기를 비교할 때는 `jq -c .` 로 한 줄로 편다.

```bash
P=localhost:8001/api/v1/namespaces/apiw-lab/pods/web
curl -s $P | jq -c . | wc -c
curl -s -H 'Accept: application/json; drop=metadata.managedFields' $P | jq -c . | wc -c
curl -s -H 'Accept: application/json; drop=metadata.managedFields' $P | jq '.metadata.managedFields | length'
```

| | 게이트 켠 v1.38 | 게이트 끈 v1.38 |
|---|---|---|
| 그냥 받기 | 5,566 바이트 | 5,565 바이트 |
| `drop=metadata.managedFields` | **3,595 바이트** | 5,565 바이트 |
| managedFields 개수 | **0** (칸이 없음) | 3 |

게이트를 켜면 managedFields 만 빠져 약 35% 가 줄었다. 게이트가 꺼진 서버는 모르는 값을 **그냥 무시하고 다 준다.** KEP 가 정한 대로라서 옛 서버에 이 헤더를 보내도 깨지지 않는다. 스케줄러 · 컨트롤러 매니저가 스스로 이 헤더를 보내게 하는 것은 별도 게이트(`ManagedFieldsOptOutClient`)이고, 이번에는 켜지 않았다.

출처: [Kubernetes v1.38: Scaling API Server Write Throughput by Cutting Allocations (공식 블로그, 12.29)](https://kubernetes.io/blog/2026/12/29/kubernetes-v1-38-api-server-write-throughput/) · [KEP-6404 쓰기 처리량 · 할당 줄이기](https://www.kubernetes.dev/resources/keps/6404/) · [KEP-6268 느린 watch 멈췄다 잇기](https://www.kubernetes.dev/resources/keps/6268/) · [KEP-5958 managedFields 빼고 받기](https://www.kubernetes.dev/resources/keps/5958/) · [벤치마크 도구가 있는 perf-tests 저장소](https://github.com/kubernetes/perf-tests)

## 치우기

`kubectl proxy` 를 띄운 그 터미널에서 친다.

```bash
kill %1
kubectl delete namespace apiw-lab
```

kind 클러스터를 따로 만들었다면 클러스터째 지운다. 이미지까지 지우려면 마지막 줄도 친다.

```bash
kind delete cluster --name apiw138
kind delete cluster --name apiw138g
docker rmi kindest/node:v1.38.0-local
```
