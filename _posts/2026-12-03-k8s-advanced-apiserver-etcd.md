---
title: "쿠버네티스 심화 1 — API 서버와 etcd: watch · resourceVersion · 인포머 캐시"
date: 2026-12-03 12:00:00 +0900
categories: [쿠버네티스, 심화]
tags: [kubernetes, api-server, etcd, watch, resourceversion, informer, controller, kine]
toc: true
series: 쿠버네티스 심화
series_order: 1
image:
  path: /assets/img/posts/k8s-advanced-apiserver-etcd.svg
  alt: 컨트롤러 안의 인포머가 API 서버에 LIST 를 한 번 하고 WATCH 를 걸어 두면, API 서버가 etcd 에 저장된 변경을 ADDED · MODIFIED · DELETED 이벤트로 흘려 보내 준다. 고칠 때는 resourceVersion 을 같이 보내 409 Conflict 로 충돌을 막는다
---

[기초 2편]({% post_url 2026-11-30-k8s-basics-apply-flow %})에서 "컨트롤러 · 스케줄러 · kubelet 이 **각자 API 서버를 지켜본다**"고 했다. 이번 편은 그 "지켜본다"가 실제로 무엇인지 들여다본다.

- 지켜보는 쪽은 몇 초마다 다시 묻는(폴링) 게 아니다. **연결 하나를 열어 두고 바뀐 것만 흘려받는다**(watch).
- 바뀐 것을 순서대로 세는 번호가 **resourceVersion** 이다.
- 같은 번호로 **동시에 고치는 충돌**도 막는다.
- 컨트롤러는 이 둘을 묶은 **인포머**로 API 서버를 거의 두드리지 않고 일한다.

예시는 모두 K3s 1.32 에서 실제로 돌린 결과다.

> **따라 하기 전에**: [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 와 kubectl(sudo 없이 쓰는 상태)이 있으면 그대로 따라 할 수 있다. [기초 2편]({% post_url 2026-11-30-k8s-basics-apply-flow %})을 먼저 읽으면 훨씬 쉽다. JSON 을 보기 좋게 자르려고 `jq` 를 쓴다. 없으면 `sudo apt install -y jq` 로 깐다.
{: .prompt-info }

이번 편 실습은 모두 `lab` 네임스페이스 안에서 하고, 끝에서 네임스페이스째 지운다.

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

> uid · resourceVersion 숫자 · 시각은 내 화면과 다르게 나온다. **숫자가 어떻게 바뀌는지**만 같으면 맞게 한 것이다.
{: .prompt-tip }

## 1. 먼저 결론

![컨트롤러 안의 인포머: 리플렉터가 LIST 한 번 뒤 WATCH 를 걸고, 받은 것은 로컬 캐시에 넣고, 바뀐 객체 이름은 작업 큐에 쌓아 reconcile 한다. API 서버는 etcd 에 저장하고 바뀐 것을 이벤트로 나눠 준다](/assets/img/posts/k8s-advanced-apiserver-etcd.svg){: w="960" h="504" }
_LIST 한 번, 그다음은 WATCH 로 바뀐 것만_

| 개념 | 한 줄 |
|---|---|
| **resourceVersion** | 객체가 저장될 때마다 붙는 번호. 클러스터 전체가 숫자 하나를 같이 올린다 |
| **낙관적 동시성** | 고칠 때 "내가 본 번호"를 같이 보낸다. 그사이 바뀌었으면 `409 Conflict` |
| **watch** | "이 번호 다음부터 바뀐 것 알려 줘" 하고 연결을 열어 둔다. ADDED · MODIFIED · DELETED 가 흘러온다 |
| **410 Gone** | 너무 오래된 번호로 watch 하면 거절된다. 처음부터 다시 LIST |
| **인포머** | LIST + WATCH + 로컬 캐시 + 작업 큐. 컨트롤러는 대부분 이걸 쓴다 |

## 2. resourceVersion: 객체마다 붙는 번호

간단한 컨피그맵 하나로 시작한다. 아래를 `color.yaml` 로 저장한다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: color
data:
  favorite: blue
```

```bash
kubectl apply -f color.yaml
```

```text
configmap/color created
```

`kubectl get --raw` 는 kubectl 이 보기 좋게 바꾸기 전의 **API 서버 응답 그대로**를 보여 준다. 주소는 `/api/v1/namespaces/<네임스페이스>/<종류>/<이름>` 꼴이다. `jq .metadata` 로 메타데이터만 잘라 본다.

```bash
kubectl get --raw /api/v1/namespaces/lab/configmaps/color | jq .metadata
```

```text
{
  "name": "color",
  "namespace": "lab",
  "uid": "04ece225-e79f-4813-a691-84ff17875159",
  "resourceVersion": "273825",
  "creationTimestamp": "2026-12-03T04:10:16Z",
  "annotations": {
    "kubectl.kubernetes.io/last-applied-configuration": "{\"apiVersion\":\"v1\",\"data\":{\"favorite\":\"blue\"},...}\n"
  },
  "managedFields": [
    {
      "manager": "kubectl-client-side-apply",
      "operation": "Update",
      ...
```

- `uid`: 객체가 처음 만들어질 때 정해지고 **절대 안 바뀐다**. 같은 이름으로 지웠다 다시 만들면 uid 가 달라진다.
- `resourceVersion`: **저장될 때마다 바뀐다**. 지금은 `273825` 다.

값을 바꿔 보면서 번호를 본다. 번호만 뽑으려고 `-o jsonpath` 를 쓴다.

```bash
kubectl get configmap color -o jsonpath='{.metadata.resourceVersion}{"\n"}'
kubectl patch configmap color -p '{"data":{"favorite":"green"}}'
kubectl get configmap color -o jsonpath='{.metadata.resourceVersion}{"\n"}'
kubectl patch configmap color -p '{"data":{"favorite":"green"}}'      # 똑같은 값으로 한 번 더
kubectl get configmap color -o jsonpath='{.metadata.resourceVersion}{"\n"}'
```

```text
273825
configmap/color patched
273864
configmap/color patched (no change)
273864
```

여기서 볼 것은 세 가지다.

1. 값이 바뀌니 번호가 올랐다(`273825 → 273864`).
2. 같은 값으로 다시 patch 하면 `(no change)` 이고 **번호도 그대로**다. API 서버는 바뀐 게 없으면 저장하지 않는다.
3. 번호가 1 이 아니라 **39 나 뛰었다**. resourceVersion 은 객체마다 따로 세는 번호가 아니라 **클러스터 전체가 같이 쓰는 저장 순번**이라서 그렇다. 그사이 다른 객체(노드 상태 · 리스 · 이벤트 등)가 저장될 때마다 번호가 올라간다.

> resourceVersion 은 **크기 비교용이 아니다**. 공식 문서도 "같은지 다른지만 보고, 숫자로 크고 작음을 따지지 말라"고 한다. 저장소에 따라 숫자가 아닐 수도 있기 때문이다. 지금처럼 숫자로 보이는 건 etcd(와 K3s 의 kine)가 그렇게 매기기 때문이다.
{: .prompt-warning }

## 3. 동시에 고치면: 409 Conflict

두 사람(또는 두 컨트롤러)이 같은 객체를 동시에 고치면 어떻게 될까. 쿠버네티스는 잠금(lock)을 걸지 않는다. 대신 **"내가 본 번호"를 같이 보내게** 한다. 이걸 낙관적 동시성(optimistic concurrency)이라고 한다.

① 지금 상태를 파일로 받아 둔다. 이 파일 안에 지금의 resourceVersion 이 들어 있다.

```bash
kubectl get configmap color -o yaml > old.yaml
grep -E 'resourceVersion|favorite: ' old.yaml
```

```text
  favorite: green
  resourceVersion: "273864"
```

② 그사이 **다른 누군가**가 값을 바꿨다고 치자.

```bash
kubectl patch configmap color -p '{"data":{"favorite":"red"}}'
```

```text
configmap/color patched
```

③ 나는 아직 그걸 모르고, 받아 둔 `old.yaml` 을 고쳐서 통째로 올린다(`replace` = 객체 전체를 이 내용으로 바꿔라).

```bash
sed -i 's/favorite: green/favorite: yellow/' old.yaml
kubectl replace -f old.yaml
```

```text
Error from server (Conflict): error when replacing "old.yaml": Operation cannot be fulfilled on configmaps "color": the object has been modified; please apply your changes to the latest version and try again
```

**이렇게 거절되면 맞다**. 내가 보낸 번호(`273864`)가 지금 번호와 달라서, API 서버가 "그사이 누가 바꿨으니 최신 것을 다시 받아서 고쳐라"라고 돌려보낸 것이다. 남이 바꾼 `red` 를 내가 모르고 덮어쓰는 일을 막아 준다.

번호를 아예 빼고 보내면 어떻게 될까.

```bash
grep -v resourceVersion old.yaml > old-norv.yaml
kubectl replace -f old-norv.yaml
kubectl get configmap color -o jsonpath='{.data.favorite}{"\n"}'
```

```text
configmap/color replaced
yellow
```

이번에는 받아 줬다. 번호가 없으면 확인할 게 없으니 **마지막에 쓴 사람이 이긴다**. 남이 바꾼 `red` 는 소리 없이 사라졌다.

| 보낸 것 | 결과 |
|---|---|
| 지금과 같은 resourceVersion | 저장됨 |
| 옛 resourceVersion | `409 Conflict`. 다시 받아서 고쳐야 함 |
| resourceVersion 없음 | 저장됨(덮어쓰기). 남의 변경이 사라질 수 있음 |

> 컨트롤러 로그에서 `the object has been modified; please apply your changes to the latest version` 을 자주 본다. 대부분 **오류가 아니라 정상 동작**이다. 컨트롤러가 들고 있던 캐시가 한 박자 늦어서 충돌이 났고, 다음 reconcile 에서 최신 것을 받아 다시 고친다. 같은 객체에서 끝없이 반복될 때만 의심하면 된다.
{: .prompt-tip }

`kubectl apply` 나 `kubectl patch` 는 보통 이 충돌을 겪지 않는다. 바꿀 칸만 보내는 방식이라 서버가 최신 객체에 그 칸만 합쳐 주기 때문이다. 통째로 바꾸는 `replace` 나 `edit` 를 오래 열어 두었다가 저장할 때 이 메시지를 만난다.

## 4. watch: 바뀐 것만 흘려받기

### 4-1. API 서버에 직접 watch 걸기

창(터미널)을 **두 개** 연다. 첫 번째 창에서 지금 파드 목록의 번호를 받는다. 목록(LIST)에도 resourceVersion 이 붙는데, "이 목록을 만든 시점의 번호"라는 뜻이다.

```bash
# 첫 번째 창
kubectl get --raw /api/v1/namespaces/lab/pods | jq -r .metadata.resourceVersion
```

```text
273987
```

그 번호를 넣어 watch 를 건다. `?watch=1&resourceVersion=273987` 은 "273987 **다음부터** 바뀐 것을 알려 달라"는 뜻이다. `273987` 자리에는 **내 화면에 나온 번호**를 넣는다. 연결이 열린 채로 멈춰 있으면 맞다.

```bash
# 첫 번째 창 (273987 은 바로 위에서 나온 내 번호로 바꾼다)
kubectl get --raw '/api/v1/namespaces/lab/pods?watch=1&resourceVersion=273987' \
  | jq -c '{type, name: .object.metadata.name, rv: .object.metadata.resourceVersion, phase: .object.status.phase, node: (.object.spec.nodeName != null), labels: .object.metadata.labels}'
```

두 번째 창에서 파드를 하나 만들고, 라벨을 붙이고, 지운다. 아래를 `sleeper.yaml` 로 저장한다. `terminationGracePeriodSeconds: 0` 은 지울 때 기다리지 않고 바로 끝내라는 설정이다(실습을 빨리 보려고 넣었다).

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sleeper
spec:
  terminationGracePeriodSeconds: 0
  containers:
    - name: sleeper
      image: busybox:1.36
      command: ["sleep", "3600"]
      resources:
        requests: {cpu: 10m, memory: 16Mi}
        limits: {memory: 32Mi}
```

```bash
# 두 번째 창
kubectl apply -f sleeper.yaml
kubectl wait --for=condition=Ready pod/sleeper --timeout=60s
kubectl label pod sleeper color=blue
kubectl delete pod sleeper
```

```text
pod/sleeper created
pod/sleeper condition met
pod/sleeper labeled
pod "sleeper" deleted
```

첫 번째 창에는 이런 줄이 흘러 들어온다.

```text
{"type":"ADDED","name":"sleeper","rv":"274017","phase":"Pending","node":false,"labels":null}
{"type":"MODIFIED","name":"sleeper","rv":"274018","phase":"Pending","node":true,"labels":null}
{"type":"MODIFIED","name":"sleeper","rv":"274020","phase":"Pending","node":true,"labels":null}
{"type":"MODIFIED","name":"sleeper","rv":"274031","phase":"Running","node":true,"labels":null}
{"type":"MODIFIED","name":"sleeper","rv":"274032","phase":"Running","node":true,"labels":{"color":"blue"}}
{"type":"MODIFIED","name":"sleeper","rv":"274033","phase":"Running","node":true,"labels":{"color":"blue"}}
{"type":"DELETED","name":"sleeper","rv":"274034","phase":"Running","node":true,"labels":{"color":"blue"}}
```

[기초 2편]({% post_url 2026-11-30-k8s-basics-apply-flow %})의 흐름이 이벤트 한 줄씩으로 그대로 보인다.

| 줄 | 누가 저장했나 | 무엇이 바뀌었나 |
|---|---|---|
| ADDED 274017 | kubectl apply | 파드가 생김. 아직 노드 없음(`node:false`) |
| MODIFIED 274018 | 스케줄러 | 노드 이름이 적힘(`node:true`) |
| MODIFIED 274020 | kubelet | 상태 조건(PodScheduled · 컨테이너 만드는 중) 갱신 |
| MODIFIED 274031 | kubelet | 컨테이너가 떠서 `Running` |
| MODIFIED 274032 | kubectl label | 라벨 붙음 |
| MODIFIED 274033 | API 서버 | 지우기 시작: `deletionTimestamp` 가 적힘 |
| DELETED 274034 | kubelet → API 서버 | 컨테이너가 끝나고 객체가 정말 사라짐 |

이벤트마다 **객체 전체**가 같이 온다(위에서는 jq 로 몇 칸만 골라 봤다). 그래서 받는 쪽은 따로 다시 GET 할 필요가 없다.

다 봤으면 첫 번째 창은 Ctrl+C 로 멈춘다.

### 4-2. `kubectl get -w` 도 똑같은 일을 한다

평소 쓰는 `kubectl get pods -w` 도 속은 같다. `-v=6` 을 붙이면 kubectl 이 보내는 HTTP 요청이 보인다.

```bash
kubectl get pods -w -v=6 2>&1 | grep GET
```

```text
I1203 13:10:57.607770 1410973 round_trippers.go:560] GET https://<API 서버 주소>/api/v1/namespaces/lab/pods?limit=500 200 OK in 4 milliseconds
I1203 13:10:57.608856 1410973 round_trippers.go:560] GET https://<API 서버 주소>/api/v1/namespaces/lab/pods?resourceVersion=274360&watch=true 200 OK in 0 milliseconds
```

요청 두 개가 전부다. 확인했으면 Ctrl+C 로 멈춘다.

1. `?limit=500`: 먼저 **LIST** 로 지금 목록을 받는다(500개씩 나눠 받는다).
2. `?resourceVersion=274360&watch=true`: LIST 응답의 번호를 넣어 **WATCH** 를 건다.

LIST 와 WATCH 사이에 바뀐 것도 빠지지 않는다. watch 를 "LIST 받은 시점 다음부터"로 걸기 때문이다. 이 **LIST → 그 번호로 WATCH** 짝이 쿠버네티스에서 무언가를 지켜보는 모든 프로그램의 기본 모양이다.

## 5. 번호가 너무 오래되면: 410 Gone

API 서버는 지나간 변경을 영원히 들고 있지 않는다. watch 캐시에는 **최근 일정 분량**만 남아 있고, etcd 도 옛 기록을 주기적으로 정리(compaction)한다. 그래서 아주 옛 번호로 watch 를 걸면 거절된다. 번호 `1` 로 일부러 해 본다.

```bash
kubectl get --raw '/api/v1/namespaces/lab/pods?watch=1&resourceVersion=1'
```

```text
{"type":"ERROR","object":{"kind":"Status","apiVersion":"v1","metadata":{},"status":"Failure","message":"too old resource version: 1 (273784)","reason":"Expired","code":410}}
```

`410 Expired`(Gone) 이다. 괄호 안 `273784` 는 "내가 들고 있는 가장 오래된 번호가 이것"이라는 뜻이다. 이걸 받은 프로그램은 **처음부터 다시 LIST** 하고 새 번호로 watch 를 걸어야 한다. 인포머는 이걸 알아서 한다.

### 북마크: 조용한 watch 의 번호 갱신

바뀌는 게 없는 네임스페이스를 오래 지켜보면 받은 마지막 번호가 계속 옛것으로 남는다. 그사이 연결이 끊겨 그 번호로 다시 걸면 410 을 받기 쉽다. 그래서 `allowWatchBookmarks=true` 를 주면 API 서버가 가끔 **"지금 번호는 여기까지"라는 빈 이벤트**(BOOKMARK)를 보내 준다. `lab` 이 비어 있는 채로 1분쯤 걸어 둔다.

```bash
RV=$(kubectl get --raw /api/v1/namespaces/lab/pods | jq -r .metadata.resourceVersion)
timeout 70 kubectl get --raw "/api/v1/namespaces/lab/pods?watch=1&allowWatchBookmarks=true&resourceVersion=$RV" \
  | jq -c '{type, rv: .object.metadata.resourceVersion}'
```

```text
{"type":"BOOKMARK","rv":"274535"}
```

70초 동안 파드는 하나도 안 바뀌었는데 BOOKMARK 가 한 번 왔다. 북마크는 API 서버가 알아서 고른 때에 보내므로, 1분 안에 안 올 수도 있다. 그러면 `timeout` 을 늘려 다시 해 본다.

## 6. 인포머: 컨트롤러가 API 서버를 안 두드리는 법

이제 컨트롤러 쪽에서 본다. 디플로이먼트 컨트롤러가 일할 때마다 "파드 목록 줘"라고 API 서버에 물으면 어떻게 될까? 컨트롤러는 수십 개이고 파드는 수천 개일 수 있다. API 서버와 etcd 가 금방 버티지 못한다.

그래서 거의 모든 컨트롤러(kube-controller-manager · 스케줄러 · kubelet · 오퍼레이터)는 **인포머(informer)**를 쓴다. client-go 라이브러리에 들어 있다.

| 부품 | 하는 일 |
|---|---|
| **리플렉터** | 4장의 LIST → WATCH 를 대신 해 준다. 410 을 받으면 다시 LIST |
| **로컬 캐시**(인덱서) | 받은 객체를 메모리에 들고 있는다. 컨트롤러는 **읽을 때 여기서 읽는다**. 라벨 · 네임스페이스로 찾는 색인도 있다 |
| **이벤트 핸들러** | ADDED · MODIFIED · DELETED 가 오면 불린다 |
| **작업 큐** | 핸들러는 객체 자체가 아니라 **이름(`lab/sleeper`)만** 큐에 넣는다. 같은 이름이 여러 번 들어오면 하나로 합쳐진다 |
| **reconcile** | 큐에서 이름을 꺼내 캐시에서 최신 객체를 보고 원하는 상태로 맞춘다([기초 10편]({% post_url 2026-12-03-k8s-basics-crd-operator %})의 조정 루프) |

이 구조에서 나오는 성질이 몇 가지 있다.

- **읽기는 공짜에 가깝다**: 캐시에서 읽으니 API 서버에 요청이 안 간다. API 서버로 가는 건 처음 LIST 한 번, 열어 둔 WATCH, 그리고 **쓰기**뿐이다.
- **캐시는 한 박자 늦을 수 있다**: 내가 방금 쓴 것이 아직 캐시에 안 들어왔을 수 있다. 그래서 3장의 409 가 컨트롤러에서 흔하다. 컨트롤러는 "지금 캐시에 보이는 것 기준으로 맞추고, 틀렸으면 다음에 또 맞춘다"로 짠다.
- **이벤트를 놓쳐도 괜찮게**: 큐가 이름만 들고 있어서, MODIFIED 를 10번 받아도 reconcile 은 마지막 상태로 한두 번만 돈다. 그래서 reconcile 은 "무엇이 바뀌었나"가 아니라 **"지금 어때야 하나"**로 짠다.
- **한 프로세스 안에서는 나눠 쓴다**: 컨트롤러 매니저 안의 여러 컨트롤러가 파드 인포머 하나를 같이 쓴다(SharedInformer). 파드 watch 가 컨트롤러 수만큼 생기지 않는다.

지금 API 서버에 걸려 있는 watch 개수는 메트릭으로 볼 수 있다.

```bash
kubectl get --raw /metrics | grep '^apiserver_longrunning_requests' | grep 'verb="WATCH"' | grep 'resource="pods"'
```

```text
apiserver_longrunning_requests{component="apiserver",group="",resource="pods",scope="cluster",subresource="",verb="WATCH",version="v1"} 7
apiserver_longrunning_requests{component="apiserver",group="",resource="pods",scope="namespace",subresource="",verb="WATCH",version="v1"} 1
apiserver_longrunning_requests{component="apiserver",group="",resource="pods",scope="resource",subresource="",verb="WATCH",version="v1"} 0
```

숫자는 클러스터마다 다르다. 파드가 수십 개 돌고 컨트롤러 · 스케줄러 · kubelet · 다른 도구가 모두 파드를 지켜보는데도, 클러스터 전체 파드 watch(`scope="cluster"`)는 **한 자릿수**다. 프로그램마다 인포머 하나로 묶어 지켜보기 때문이다.

> 오퍼레이터를 짤 때 reconcile 안에서 `client.List` 를 부르면 controller-runtime 은 기본으로 **캐시**에서 읽는다. API 서버에 직접 물어야 할 때(방금 쓴 것을 바로 확인해야 할 때 등)만 캐시를 거치지 않는 클라이언트를 따로 쓴다. 이 차이를 모르면 "방금 만들었는데 List 에 안 나온다"는 일을 겪는다. 심화 10편에서 직접 짜 보며 다시 본다.
{: .prompt-info }

## 7. etcd 안에서는 어떻게 생겼나

API 서버 뒤의 etcd 는 **키-값 저장소**다. 쿠버네티스 객체 하나가 키 하나다.

| 객체 | etcd 키 |
|---|---|
| `lab` 의 파드 `sleeper` | `/registry/pods/lab/sleeper` |
| `lab` 의 컨피그맵 `color` | `/registry/configmaps/lab/color` |
| 디플로이먼트 | `/registry/deployments/<네임스페이스>/<이름>` |
| 네임스페이스 없는 것(노드) | `/registry/minions/<노드 이름>` (노드는 옛 이름 minion 이 남아 있다) |

- 값은 사람이 읽는 JSON 이 아니라 **protobuf** 로 저장된다(CRD 객체는 JSON). 시크릿은 암호화 설정을 켜지 않으면 base64 만 된 채로 들어간다.
- etcd 는 키가 바뀔 때마다 클러스터 전체 번호(revision)를 하나 올린다. **이 번호가 그대로 resourceVersion** 이다. 2장에서 번호가 객체마다가 아니라 클러스터 전체로 오른 이유가 이것이다.
- etcd 자체에도 watch 기능이 있다. API 서버는 etcd 를 watch 해 변경을 받고, 그걸 **자기 watch 캐시**에 쌓아 여러 클라이언트에게 나눠 준다. 클라이언트가 수백이어도 etcd 쪽 watch 는 종류당 하나 정도로 유지된다.

### K3s 는 etcd 가 아닐 수도 있다

[기초 2편]({% post_url 2026-11-30-k8s-basics-apply-flow %})에서 짧게 말했듯이, K3s 를 서버 한 대로 설치하면 etcd 대신 **SQLite** 에 저장한다. 가운데에 **kine** 이라는 층이 있어서 API 서버 쪽에서는 etcd 처럼 보인다.

| 설치 방법 | 저장소 |
|---|---|
| <code>curl -sfL https://get.k3s.io &#124; sh -</code>(기초 1편 방식) | kine + SQLite. 파일 하나(`/var/lib/rancher/k3s/server/db/state.db`) |
| 첫 서버를 `--cluster-init` 으로 설치 | K3s 안에 든 etcd. 서버를 여러 대로 늘릴 수 있음 |
| `--datastore-endpoint=` 로 MySQL · PostgreSQL 지정 | kine + 외부 DB |

kine 도 키를 `/registry/...` 꼴로 저장하고 번호를 매기므로 이번 편에서 본 동작(resourceVersion · watch · 410)은 똑같다.

> etcd(나 SQLite 파일)를 **직접 열어 고치지 않는다**. API 서버를 거치지 않은 변경은 검사 · 어드미션 · watch 를 모두 건너뛰고, 캐시와 저장소가 어긋나 클러스터가 이상해질 수 있다. 보는 것도 운영 중인 클러스터에서는 권하지 않는다. 이번 편 실습도 전부 API 서버를 통해서만 했다. 백업이 필요하면 K3s 는 `k3s etcd-snapshot`(etcd 모드일 때)을, SQLite 모드는 서비스를 멈추고 `state.db` 파일을 복사하는 방법을 쓴다.
{: .prompt-warning }

## 8. 실습 치우기

컨피그맵을 지우고, 만든 파일도 지우고, 네임스페이스를 원래대로 돌린 뒤 `lab` 을 통째로 지운다. `sleeper` 파드는 4장에서 이미 지웠다.

```bash
kubectl delete -f color.yaml
rm -f color.yaml old.yaml old-norv.yaml sleeper.yaml
kubectl config set-context --current --namespace=default      # 기본 네임스페이스로 돌아가기
kubectl delete namespace lab
```

```text
configmap "color" deleted
Context "default" modified.
namespace "lab" deleted
```

`kubectl get namespace lab` 을 쳐서 `NotFound` 가 나오면 깨끗이 치운 것이다.

```text
Error from server (NotFound): namespaces "lab" not found
```

## 9. 정리

- **resourceVersion** 은 저장할 때마다 바뀌는 번호이고, 클러스터 전체가 하나의 순번을 같이 쓴다(etcd revision). 크기 비교에 쓰지 않는다
- 고칠 때 받아 둔 번호를 같이 보내면, 그사이 누가 바꿨을 때 **409 Conflict** 로 막힌다. 번호를 빼면 덮어쓴다
- **watch** 는 "이 번호 다음부터" 바뀐 것을 ADDED · MODIFIED · DELETED 로 흘려 준다. `kubectl get -w` 도 LIST → WATCH 두 요청이다
- 너무 옛 번호면 **410 Gone** 이고 다시 LIST 한다. 북마크는 조용한 watch 의 번호를 앞으로 당겨 준다
- 컨트롤러는 **인포머**(LIST · WATCH · 캐시 · 작업 큐)로 읽기를 캐시에서 하고, reconcile 은 "지금 어때야 하나"로 짠다
- K3s 한 대짜리는 kine + SQLite 지만 API 서버 위에서 보이는 동작은 같다. 저장소는 직접 건드리지 않는다

다음 심화 2편에서는 이 인포머 위에서 도는 **디플로이먼트 컨트롤러**가 레플리카셋을 어떻게 만들고 바꾸는지, 그리고 주인이 지워지면 딸린 것들이 어떻게 같이 지워지는지(가비지 컬렉션) 본다.

{% include series.html %}
