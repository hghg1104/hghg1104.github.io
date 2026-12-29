---
title: "쿠버네티스 최신 동향 — 2026.12.30"
date: 2026-12-30 08:00:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-30-trends-kubernetes/
tags: [최신 동향, kubernetes, admission, validatingadmissionpolicy, cel, kyverno, gateway-api, pdb, drain, statefulset]
---

12.28 이후 CNCF 블로그에 올라온 글 두 편에서 **공부할 거리만** 골랐다. 둘 다 회원사 글이라 자기 제품 이야기가 섞여 있다. 아래에는 어느 클러스터에서나 통하는 쿠버네티스 부분만 추렸다. 둘 다 kind 클러스터(v1.37)에서 직접 돌려 보고 출력을 붙였다.

> 한 줄 요약: **RBAC 은 "누가 어떤 종류의 객체를 만들 수 있나"까지만 본다.** 객체 **안**에 무엇이 적혔는지(어느 모델로 보내나, 어떤 GPU 를 쓰나, 비용을 누가 내나)는 **어드미션 정책**으로 막는다. 쿠버네티스에 들어 있는 `ValidatingAdmissionPolicy` 만으로도 바로 해 볼 수 있다. 또 하나, **Ready 가 안 되는 파드가 많아 PDB 가 "이미 망가진 앱"으로 보면, 그 고장 난 파드까지 지켜 주느라 `kubectl drain` 이 끝나지 않는다.** PDB 에 `unhealthyPodEvictionPolicy: AlwaysAllow` 한 줄이면 풀린다.
{: .prompt-info }

## 1. RBAC 이 못 보는 것: 객체 "안"을 보는 정책

**왜 볼 만한가**: [기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %}#1-요청-하나가-거치는-문-세-개)에서 요청이 **인증 → 권한(RBAC) → 어드미션** 의 세 문을 지난다고 했다. 그 편은 앞의 두 문을 자세히 봤다. 이 글은 세 번째 문이 왜 따로 있어야 하는지를 장면 셋으로 보여 준다. 무대는 [12.15 동향]({% post_url trends/2026-12-15-trends-kubernetes %}#같은-입구로-llm-요청까지-inference-extension)에서 본 **Gateway API Inference Extension** 이다. HTTPRoute 가 서비스 대신 **InferencePool**(모델 서버 파드 묶음 + 요청마다 알맞은 파드를 고르는 Endpoint Picker)을 가리키는 구조다.

### 무대: 한 클러스터에 세 팀

- `models`: 플랫폼 팀 네임스페이스. 작은 모델(값싼 GPU)과 큰 모델(비싼 GPU)을 돌린다.
- `team-research`: 비싼 등급 팀. 모든 모델을 쓸 수 있고, 내부 데이터로 다듬은 자기 모델도 돌린다.
- `team-assistant`: 기본 등급 팀. **작은 모델만** 쓰기로 돼 있다.

두 팀 모두 자기 네임스페이스에서 HTTPRoute · ReferenceGrant · Deployment · InferencePool 을 만들 수 있는 Role 을 받았다. 쿠버네티스 기본 `edit` 롤에는 Gateway API 리소스가 없어서 따로 만든 것이다. 팀마다 다른 것은 **플랫폼 팀만 고칠 수 있는 데이터**다. 팀별 허용 모델 목록(ConfigMap)과 네임스페이스 라벨 `tier` 가 그것이다.

### 장면 셋: RBAC 은 모두 통과시킨다

| 장면 | RBAC 이 보는 것(통과) | RBAC 이 못 보는 것 | 막는 정책 |
|---|---|---|---|
| ① 남의 모델 빌려 쓰기 | research 가 자기 네임스페이스에 ReferenceGrant 를 만들어도 되나 → 된다 | 그 Grant 가 **InferencePool** 을 내주는지 | InferencePool 을 내주는 Grant 는 **플랫폼 팀만** |
| ② 라우트를 큰 모델로 바꾸기 | assistant 가 자기 HTTPRoute 를 고쳐도 되나 → 된다 | 라우트가 **어느 모델**로 보내는지 | 라우트의 백엔드를 허용 목록과 비교 |
| ③ 큰 모델을 직접 띄우기 | assistant 가 Deployment 를 만들어도 되나 → 된다 | **어떤 GPU** 를 달라는지, **비용 라벨**이 있는지 | `cost-center` 라벨 필수 + 기본 등급은 비싼 GPU 금지 |

①에 나오는 [ReferenceGrant](https://gateway-api.sigs.k8s.io/reference/api-types/referencegrant/)는 Gateway API 의 규칙이다. 다른 네임스페이스의 백엔드를 가리키려면 **가리킴을 당하는 쪽 주인**이 이 객체로 허락해야 한다. 허락이 없으면 라우트는 `RefNotPermitted` 로 막힌다. 그런데 research 팀 개발자가 선의로 Grant 를 만들어 주는 순간, 내부 데이터로 다듬은 모델이 다른 팀 고객에게 답을 하게 된다. 서비스를 내주는 일은 흔하니 Grant 를 만드는 권한 자체를 뺏을 수는 없다. 그래서 "Grant 안의 `to` 에 InferencePool 이 있으면 플랫폼 팀만" 이라는 **내용 규칙**이 필요하다.

②는 YAML 한 줄(`llama-8b` → `llama-70b`)이다. 플랫폼 팀이 모델을 서비스처럼 내주려고 Grant 를 이미 열어 뒀으니 게이트웨이도 막을 이유가 없다. ③은 아예 라우트를 안 거친다. 같은 Helm 차트로 큰 모델을 자기 네임스페이스에 띄우면 그 순간부터 비싼 GPU 를 붙잡는다. 호출이 하나도 없어도 그렇다.

### 정책이 도는 자리는 두 곳

글의 정책은 [Kyverno](https://kyverno.io/docs/introduction/) 로 썼고, 규칙은 모두 [CEL](https://kubernetes.io/docs/reference/using-api/cel/)(쿠버네티스가 검증에 쓰는 짧은 식 언어)이다. 여기서 공부할 점은 **정책이 어디서 도느냐**다.

- **다른 객체를 안 읽는 규칙**(①: 요청한 사람의 그룹만 본다)은 Kyverno 가 쿠버네티스 내장 [ValidatingAdmissionPolicy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) 로 바꿔 줄 수 있다(`spec.autogen.validatingAdmissionPolicy.enabled: true`). 그러면 **API 서버가 직접** 검사한다. Kyverno 가 죽어도 규칙이 지켜진다.
- **클러스터의 다른 객체를 읽는 규칙**(②: 허용 목록 ConfigMap, ③: 네임스페이스 라벨)은 Kyverno 의 `resource.Get` 을 써서 **Kyverno 웹훅**에서 돈다.

②에서 눈여겨볼 디테일이 둘 있다. 모델을 **라벨이 아니라 네임스페이스/이름**으로 비교한다. 라벨은 팀이 자기 InferencePool 에 마음대로 붙일 수 있어서다. 그리고 `RequestMirror` 필터의 대상도 검사한다. 미러는 요청마다 사본을 다른 백엔드로 보내기 때문이다. 백엔드만 막는다고 끝나지도 않는다. 모든 팀의 라우트가 같은 Gateway 리스너에 붙는데, Gateway API 는 네임스페이스가 달라도 **더 긴 경로**를 먼저 고른다. 그래서 research 팀이 assistant 팀 호스트에 더 긴 경로로 라우트를 붙이면 그 팀 고객 요청을 가로챌 수 있다. 이것은 호스트 이름을 허용 목록과 비교하는 정책을 하나 더 둬서 막는다.

### 이미 만들어진 것은 어떻게 하나

어드미션은 **새로 들어오는 변경만** 본다. 정책을 깔기 전에 만든 라우트 · 디플로이먼트는 그대로 돈다. 글이 권하는 순서는 이렇다.

1. 정책을 **Audit**(기록만)으로 깐다. 아무것도 안 깨진다.
2. Kyverno 의 **백그라운드 검사**가 이미 있는 객체를 정책에 대 보고 PolicyReport 에 적는다. 이 목록이 할 일 목록이다. 단 ①처럼 **누가 요청했나**에 따라 갈리는 규칙은 백그라운드에서 못 돈다. 이미 저장된 객체만 봐서는 누가 만들었는지 모르기 때문이다.
3. **Deny** 로 바꾼다. API 서버 안에서 도는 규칙부터 바꾼다.
4. 주인에게 목록을 알린 뒤, 정해진 시간마다 맞는 객체를 지우는 DeletingPolicy 로 남은 것을 치운다.

글쓴이도 한계를 적어 뒀다. 데모의 GPU 는 흉내(라벨 · nodeSelector)일 뿐이다. 실제 클러스터라면 node affinity 와 DRA 의 DeviceClass 까지 봐야 한다. DRA 는 [잡담 GPU 나눠 쓰기 총정리]({% post_url chat/2026-12-23-gpu-sharing-methods %})에서 다뤘다.

### 직접 해 보기: Kyverno 없이 내장 정책으로

③의 "`cost-center` 라벨 없는 Deployment 거절"을 쿠버네티스에 들어 있는 ValidatingAdmissionPolicy 로 만들어 본다. **v1.30 부터 정식(GA)** 이라 설치할 것이 없다. `kubectl version` 의 `Server Version` 이 v1.30 이상이면 된다. 실습용 네임스페이스를 만든다.

```bash
kubectl create namespace policy-lab
```

정책(무엇을 검사하나)과 바인딩(어디에 · 어떻게 적용하나)은 따로 만든다. 바인딩은 `policy-lab` 네임스페이스에만 걸고, 처음엔 **경고만(Warn)** 하게 둔다. `vap.yaml` 로 저장한다.

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-cost-center
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
    - apiGroups: ["apps"]
      apiVersions: ["v1"]
      operations: ["CREATE", "UPDATE"]
      resources: ["deployments"]
  validations:
  - expression: "has(object.metadata.labels) && 'cost-center' in object.metadata.labels"
    messageExpression: "'Deployment ' + object.metadata.name + ' needs a cost-center label'"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-cost-center
spec:
  policyName: require-cost-center
  validationActions: [Warn]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: policy-lab
```

- `expression` 이 **참이면 통과**다. 라벨이 아예 없을 수도 있어서 `has(...)` 로 먼저 확인한다.
- `kubernetes.io/metadata.name` 은 쿠버네티스가 모든 네임스페이스에 자동으로 붙이는 라벨이다. 네임스페이스 이름으로 고를 때 쓴다.

```bash
kubectl apply -f vap.yaml
```

정책이 API 서버에 반영되기까지 1초 남짓 걸린다(재 보니 0.4 ~ 1.1초). 위 줄과 아래 줄을 한꺼번에 붙여 넣으면 정책이 걸리기 전에 그냥 통과될 수 있다. **몇 초 뒤에** 친다.

```bash
kubectl create deployment web --image=nginx -n policy-lab
```

```text
Warning: Validation failed for ValidatingAdmissionPolicy 'require-cost-center' with binding 'require-cost-center': Deployment web needs a cost-center label
deployment.apps/web created
```

경고만 하고 **만들어졌다**. Audit 단계와 같은 상태다. RBAC 쪽에서는 물론 문제가 없다.

```bash
kubectl auth can-i create deployments -n policy-lab
```

```text
yes
```

이제 바인딩을 **Deny** 로 바꾼다.

```bash
kubectl patch validatingadmissionpolicybinding require-cost-center --type=merge -p '{"spec":{"validationActions":["Deny"]}}'
```

이번에도 몇 초 뒤에 하나를 더 만들어 본다.

```bash
kubectl create deployment web2 --image=nginx -n policy-lab
```

```text
error: failed to create deployment: deployments.apps "web2" is forbidden: ValidatingAdmissionPolicy 'require-cost-center' with binding 'require-cost-center' denied request: Deployment web2 needs a cost-center label
```

권한(RBAC)은 `yes` 인데 **내용 때문에** 거절됐다. 라벨을 붙인 YAML 은 통과한다. `web2.yaml` 로 저장한다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web2
  namespace: policy-lab
  labels:
    app: web2
    cost-center: team-a
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web2
  template:
    metadata:
      labels:
        app: web2
    spec:
      containers:
      - name: nginx
        image: nginx
```

```bash
kubectl apply -f web2.yaml
```

```text
deployment.apps/web2 created
```

그럼 경고만 받고 들어온 `web` 은? 계속 돈다. 어드미션은 이미 저장된 객체를 다시 보지 않는다. 대신 **고치려는 순간** 다시 검사를 받는다(`operations` 에 `UPDATE` 를 넣었기 때문이다).

```bash
kubectl set image deployment/web nginx=nginx:1.27 -n policy-lab
kubectl label deployment web cost-center=team-a -n policy-lab
kubectl get deployment -n policy-lab -L cost-center
```

```text
error: failed to patch image update to pod template: deployments.apps "web" is forbidden: ValidatingAdmissionPolicy 'require-cost-center' with binding 'require-cost-center' denied request: Deployment web needs a cost-center label
deployment.apps/web labeled
NAME   READY   UP-TO-DATE   AVAILABLE   AGE   COST-CENTER
web    1/1     1            1           16s   team-a
web2   1/1     1            1           4s    team-a
```

이미지를 바꾸는 수정은 막히고, 라벨을 붙이는 수정은 통과한다. 고친 결과가 규칙에 맞는지를 보기 때문이다. Kyverno 의 백그라운드 검사는 이 "이미 있는데 규칙에 안 맞는 객체"를 미리 찾아 주는 장치다. 정리는 맨 아래 [치우기](#치우기)에 모아 뒀다.

출처: [Policy as code for multi-tenant AI inference with Kyverno and the Gateway API (CNCF 블로그, 12.28)](https://www.cncf.io/blog/2026/12/28/policy-as-code-for-multi-tenant-ai-inference-with-kyverno-and-the-gateway-api/) · [데모 저장소(kind 로 GPU 없이 돎)](https://github.com/nginx/nginx-demos/tree/main/nginx-gateway-fabric/inference-governance-with-kyverno) · [ValidatingAdmissionPolicy 문서](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/) · [InferencePool 문서](https://gateway-api-inference-extension.sigs.k8s.io/api-types/inferencepool/)

## 2. 고장 난 파드가 drain 을 막을 때 — PDB 의 `unhealthyPodEvictionPolicy`

**왜 볼 만한가**: 두 번째 글은 AI 코딩 에이전트들이 같이 쓰는 기억 · 코드 색인 서버([MCP](https://modelcontextprotocol.io/) 서버)를 쿠버네티스에서 돌린 경험담이다. 결론은 "새 도구는 필요 없고, 기본 부품 몇 개의 필드를 제대로 쓰면 된다"이다. 그중 글쓴이가 "사람들이 자주 빠뜨린다"고 짚은 필드 하나를 직접 확인했다.

### drain 은 축출(eviction)을 부른다

`kubectl drain` 은 노드를 cordon(새 파드 안 받기)한 뒤, 그 노드의 파드마다 **축출 API** 를 부른다. [심화 6편의 정리 표]({% post_url 2026-12-10-k8s-advanced-preemption-eviction %}#6-정리-파드가-사라지는-네-길)에서 본 "API 퇴출"이 이것이다. 축출 API 는 [PodDisruptionBudget](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)(PDB)을 지킨다. "이 앱은 동시에 1개까지만 내려가도 된다" 같은 약속이다.

문제는 **Ready 가 아닌 파드**다. 기본 동작(`IfHealthyBudget`)에서는 Running 인데 Ready 가 아닌 파드를 **앱이 이미 망가져 있으면** 내보내지 않는다. "Ready 인 파드 수(`currentHealthy`)가 지켜야 할 수(`desiredHealthy`)보다 적으면 못 내보낸다"는 뜻이다. 다시 살아날 기회를 주려는 설계다. 그런데 설정 실수로 **절대 Ready 가 될 수 없는** 파드라면 drain 이 영원히 끝나지 않는다. 공식 문서도 CrashLoopBackOff 이거나 Ready 를 못 알리는 파드가 drain 을 막을 수 있다고 적어 두었다.

### 직접 해 보기: 막히는 것과 풀리는 것

Ready 가 절대 안 되는 파드 2개와 PDB 를 만든다. readiness 프로브가 없는 파일(`/tmp/ready`)을 읽게 해서 계속 실패한다(프로브는 [기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}#4-프로브-쿠버네티스가-컨테이너를-검사하는-법)). `broken.yaml` 로 저장한다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken
  namespace: pdb-lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: broken
  template:
    metadata:
      labels:
        app: broken
    spec:
      containers:
      - name: app
        image: busybox
        command: ["sleep", "3600"]
        readinessProbe:
          exec:
            command: ["cat", "/tmp/ready"]
          periodSeconds: 5
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: broken
  namespace: pdb-lab
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: broken
```

```bash
kubectl create namespace pdb-lab
kubectl apply -f broken.yaml
```

20초쯤 기다렸다가 본다.

```bash
kubectl get pod -n pdb-lab
kubectl get pdb -n pdb-lab
kubectl get pdb broken -n pdb-lab -o jsonpath='{.status.currentHealthy} {.status.desiredHealthy}{"\n"}'
```

```text
NAME                      READY   STATUS    RESTARTS   AGE
broken-5b9b4fccd9-gjj7w   0/1     Running   0          25s
broken-5b9b4fccd9-qr9s5   0/1     Running   0          25s
NAME     MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
broken   N/A             1                 0                     25s
0 1
```

2개 중 1개는 내려가도 되니 지켜야 할 수는 1, Ready 인 파드는 0 이다. 앱이 "이미 망가진" 상태다. 이제 drain 이 하는 일을 파드 하나에만 해 본다. 노드를 cordon 하지 않고 **축출 API 만** 직접 부르는 방법이다(위 두 파드 중 첫째의 이름이 `$pod` 에 들어간다. 아래에서 다시 쓰니 **같은 터미널**에서 이어 친다).

```bash
pod=$(kubectl get pod -n pdb-lab -l app=broken -o jsonpath='{.items[0].metadata.name}')
kubectl create --raw /api/v1/namespaces/pdb-lab/pods/$pod/eviction -f - <<EOF
{"apiVersion":"policy/v1","kind":"Eviction","metadata":{"name":"$pod","namespace":"pdb-lab"}}
EOF
```

```text
Error from server (TooManyRequests): Cannot evict pod as it would violate the pod's disruption budget.
```

아무 쓸모 없는 파드인데 PDB 가 지켜 준다. 같은 상황에서 이 파드가 있는 노드를 `kubectl drain <노드> --pod-selector=app=broken --timeout=12s` 로 비워 보면, 5초마다 같은 시도를 되풀이하다 시간이 다 돼서 멈췄다. `--timeout` 을 안 주면(기본 0 = 끝없이) **계속 이 줄만 찍는다.** 노드 업그레이드 자동화가 여기서 멈춘다.

```text
evicting pod pdb-lab/broken-5b9b4fccd9-gjj7w
error when evicting pods/"broken-5b9b4fccd9-gjj7w" -n "pdb-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
evicting pod pdb-lab/broken-5b9b4fccd9-gjj7w
error when evicting pods/"broken-5b9b4fccd9-gjj7w" -n "pdb-lab" (will retry after 5s): Cannot evict pod as it would violate the pod's disruption budget.
```

PDB 에 한 줄을 넣고 같은 축출을 다시 부른다.

```bash
kubectl patch pdb broken -n pdb-lab --type=merge -p '{"spec":{"unhealthyPodEvictionPolicy":"AlwaysAllow"}}'
kubectl create --raw /api/v1/namespaces/pdb-lab/pods/$pod/eviction -f - <<EOF
{"apiVersion":"policy/v1","kind":"Eviction","metadata":{"name":"$pod","namespace":"pdb-lab"}}
EOF
echo
kubectl get pod -n pdb-lab
```

```text
poddisruptionbudget.policy/broken patched
{"kind":"Status","apiVersion":"v1","metadata":{},"status":"Success","code":201}
NAME                      READY   STATUS              RESTARTS   AGE
broken-5b9b4fccd9-gjj7w   0/1     Terminating         0          50s
broken-5b9b4fccd9-jk4pb   0/1     ContainerCreating   0          0s
broken-5b9b4fccd9-qr9s5   0/1     Running             0          50s
```

이번엔 나갔다(`Terminating`). 레플리카셋이 새 파드를 바로 하나 띄웠다. 새 파드도 Ready 가 안 되는 건 같다. 고장은 YAML 을 고쳐야 낫는다. drain 이 막히지 않을 뿐이다. 정리하면 이렇다.

| `unhealthyPodEvictionPolicy` | Ready 가 아닌 Running 파드 | Ready 인 파드 |
|---|---|---|
| `IfHealthyBudget`(기본) | 앱이 멀쩡할 때(`currentHealthy ≥ desiredHealthy`)만 내보냄 | PDB 대로 |
| `AlwaysAllow` | PDB 와 상관없이 내보냄 | PDB 대로 |

`AlwaysAllow` 여도 **Ready 인 파드는 여전히 PDB 가 지킨다**(위에서 `ALLOWED DISRUPTIONS` 는 계속 0 이었다). 잃는 것은 "막 뜨는 중이라 아직 Ready 가 아닌 파드도 내보낼 수 있다"는 점 하나다. v1.31 부터 정식 기능이고, Pending · Succeeded · Failed 파드는 원래부터 언제나 내보낼 수 있다. `kubectl explain pdb.spec.unhealthyPodEvictionPolicy` 로 설명을 바로 볼 수 있다.

### 글에 나온 나머지 필드

나머지는 기초 편에서 본 것을 **얼마로 잡느냐**의 이야기다. 숫자는 글쓴이가 쓴 값이다.

| 필드 | 글에서 쓴 값 · 이유 | 바탕 |
|---|---|---|
| 롤링 업데이트 `maxUnavailable: 0` · `maxSurge: 1` + readiness | 새 파드가 Ready 가 돼야 옛 파드를 내린다 | [기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %}#롤링-업데이트와-롤백) |
| `startupProbe` 넉넉히 | `periodSeconds: 10` × `failureThreshold: 90` = **15분**. 첫 파드가 DB 스키마를 바꾸는 동안 다른 파드는 기다리고, git 미러도 받는다. 그사이 재시작 반복(CrashLoop)에 빠지지 않게 한다 | [기초 3편]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}#4-프로브-쿠버네티스가-컨테이너를-검사하는-법) |
| HPA `behavior.scaleDown` | 안정화 창 600초(기본 5분), 120초에 1개씩만 줄임. 뜰 때마다 미러를 데우느라 몇 분씩 드니 자주 줄었다 늘면 손해 | [HPA 문서](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) |
| 스테이트풀셋 `persistentVolumeClaimRetentionPolicy` | `whenScaled` · `whenDeleted` 를 `Delete` 로. 줄이거나 지울 때 PVC 를 같이 지운다(기본 `Retain` 은 남김, v1.32 부터 정식) | [기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %}#지워도-같은-이름-같은-디스크) |
| NetworkPolicy 로 클라우드 메타데이터 주소(`169.254.169.254` 등) 막기 | 에이전트가 받은 입력으로 엉뚱한 주소를 부르게 되면(SSRF) 노드 자격 증명을 긁어 갈 수 있다. 전체 잠금 전에도 이것만은 기본으로 켠다 | [기초 6편]({% post_url 2026-11-30-k8s-basics-network %}#5-막기-네트워크-정책) |

앱 쪽 아이디어도 둘 볼 만하다.

- **한 번만 돌아야 하는 일은 리스(lease)로.** DB 스키마 바꾸기 · 백그라운드 정리처럼 클러스터에 하나만 돌아야 하는 일은, 리스를 잡은 파드만 하게 한다. 그 파드가 죽으면 다른 파드가 이어받는다. 글은 자기 DB 에 리스를 뒀다. 쿠버네티스 자신도 같은 일을 Lease 객체로 한다. `kubectl get lease -n kube-system` 을 치면 `kube-scheduler` · `kube-controller-manager` 리스와, 지금 일을 맡은 쪽(HOLDER)이 보인다. K3s 에서도 나온다.
- **비율 제한(rate limit)을 파드 수로 나누기.** 파드마다 고정 한도를 주면 HPA 가 파드를 늘릴수록 전체 허용량이 같이 커진다. 그래서 레플리카마다 10초마다 생존 신호를 남기고, 전체 한도를 **살아 있는 레플리카 수로 나눠** 쓴다. 단 순간 허용량(burst)은 나누지 않는다. 부하 분산이 고르지 않아서, 나누면 정상 요청까지 거절한다.

출처: [Running shared MCP memory for coding agents on Kubernetes (CNCF 블로그, 12.29)](https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/) · [PDB 설정 문서의 Unhealthy Pod Eviction Policy](https://kubernetes.io/docs/tasks/run-application/configure-pdb/#unhealthy-pod-eviction-policy) · [스테이트풀셋 PVC 보존 정책](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#persistentvolumeclaim-retention)

## 치우기

정책과 바인딩은 **클러스터 전체 객체**라 네임스페이스를 지워도 남는다. 따로 지운다.

```bash
kubectl delete namespace policy-lab pdb-lab
kubectl delete validatingadmissionpolicybinding require-cost-center
kubectl delete validatingadmissionpolicy require-cost-center
kubectl get validatingadmissionpolicy
```

마지막 줄이 `No resources found` 면 깨끗하다.
