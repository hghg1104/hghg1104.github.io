---
title: "쿠버네티스 최신 동향 — 2026.12.22"
date: 2026-12-22 08:10:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-22-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, kubectl, kuberc, security]
---

지난 이틀(12.20 ~ 12.22) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 하나다. K3s v1.38 rc 들과 CNCF 소개 글은 뺐다.

> 한 줄 요약: kubectl 개인 설정 파일 **kuberc** 가 v1.38 에서 Stable 이 됐다. 별칭 · 기본 옵션에 더해, kubeconfig 가 시키는 **인증 플러그인 실행을 막는 정책**까지 한 파일에 둔다. 권장 기본값은 `apply --server-side` · `delete --interactive` 다. v1.37 kubectl 로도 따라 해 볼 수 있다(형식만 v1beta1).
{: .prompt-info }

## 1. kubectl 개인 설정 kuberc — Stable

**왜 볼 만한가**: [12.17 동향]({% post_url trends/2026-12-17-trends-kubernetes %})에서 "kuberc 가 Stable" 이라고 한 줄만 적었다. 이번에 공식 블로그가 따로 글을 냈다. 읽어 보니 별칭보다 **안전장치** 쪽이 핵심이다. kubectl 은 하위 호환 약속([버전 차이 정책](https://kubernetes.io/releases/version-skew-policy/))이 엄격하다. 그래서 "delete 는 한 번 묻고 지운다" 같은 동작을 기본으로 바꿀 수가 없다. kuberc 는 이런 동작을 **각자 골라서 켜는** 길이다. 남의 스크립트는 깨지지 않는다.

[팁 2편]({% post_url 2026-12-03-k8s-tip-kubectl-habits %}#3-자주-붙이는-옵션을-변수로)에서는 `$do` 같은 셸 변수 · 별칭으로 손을 덜었다. kuberc 는 같은 일을 kubectl 자체가 읽는 파일로 한다. 셸이 바뀌어도 그대로 따라온다.

### 무엇을 담나

파일은 기본으로 `~/.kube/kuberc` 에 있다. kubectl 은 명령을 칠 때마다 이 파일을 읽는다. [kubeconfig]({% post_url 2026-12-03-k8s-basics-rbac %}#2-사람-kubeconfig-와-사용자)와 달리 클러스터 주소 · 사용자 · 비밀번호는 들어가지 않는다. 담는 것은 세 가지다.

| 칸 | 하는 일 | 예 |
|---|---|---|
| `aliases` | 줄임 명령. 옵션 · 인자를 미리 붙여 둔다 | `kubectl gj` = `kubectl get -o json` |
| `defaults` | 명령마다 옵션 기본값 | `apply` 는 늘 `--server-side` |
| `credentialPluginPolicy` | kubeconfig 의 `exec` 인증 플러그인을 실행해도 되는지 | `AllowAll`(기본) · `DenyAll` · `Allowlist` |

v1.38 kubectl 에서 파일 없이 `kubectl kuberc view` 를 치면 권장 기본값으로 파일을 만들어 줄지 묻는다. `y` 라고 하면 아래 두 가지가 들어간다.

```yaml
apiVersion: kubectl.config.k8s.io/v1
kind: Preference
defaults:
- command: apply
  options:
  - default: "true"
    name: server-side
- command: delete
  options:
  - default: "true"
    name: interactive
```

- **`apply --server-side`**: 바뀐 칸을 계산하는 일을 kubectl 대신 API 서버가 한다([Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)). 칸마다 주인(field manager)이 기록돼서, 다른 도구가 고친 칸을 덮어쓰려 하면 충돌로 알려 준다. [심화 1편]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %})에서 본 API 서버 쪽 처리와 이어진다.
- **`delete --interactive`**: 지우기 전에 "이것들을 지운다, 계속할까" 하고 한 번 묻는다. 네임스페이스나 라벨을 잘못 줘서 엉뚱한 것을 지우는 사고를 막는다.

### 인증 플러그인 정책이 왜 필요한가

kubeconfig 의 `user` 칸에 `exec:` 가 있으면, kubectl 은 토큰을 받으려고 거기 적힌 실행 파일을 그냥 돌린다. 이것이 [credential plugin](https://kubernetes.io/docs/reference/access-authn-authz/authentication/) 이다. 클라우드 쿠버네티스가 로그인에 많이 쓴다. 문제는 **남이 준 kubeconfig 하나로 내 PC 에서 아무 프로그램이나 돌 수 있다**는 점이다. 지금까지는 막을 방법이 없었다.

kuberc 의 `credentialPluginPolicy` 가 이 구멍을 막는다.

- `AllowAll`: 지금까지처럼 다 돌린다. 칸이 비어 있으면 이것과 같다(하위 호환).
- `DenyAll`: 하나도 안 돌린다. 공식 권장이다.
- `Allowlist`: 목록에 있는 것만 돌린다. 이때는 `credentialPluginAllowlist` 칸이 꼭 있어야 한다.

클라우드 쿠버네티스를 쓴다면 `DenyAll` 대신 `Allowlist` 를 쓰라고 문서가 따로 적어 두었다. 로그인 플러그인까지 막히기 때문이다. 우리처럼 K3s 인증서로 붙는 경우에는 kubeconfig 에 `exec:` 가 없다. `grep -c 'exec:' ~/.kube/config` 가 `0` 이면 `DenyAll` 로 둬도 아무것도 안 막힌다.

### 직접 확인 (v1.37 kubectl 로 해 봄)

진짜 `~/.kube/kuberc` 를 건드리지 않게 임시 파일로 했다. 파일을 고르는 방법은 `--kuberc` 옵션과 `KUBERC` 환경 변수 두 가지다. v1.37 의 `kuberc set` 은 파일이 없으면 만들지 않고 오류를 낸다. 그래서 머리 두 줄을 먼저 써 둔다. v1.37 은 아직 `v1beta1` 형식이다.

```bash
F=/tmp/kuberc-test.yaml
printf 'apiVersion: kubectl.config.k8s.io/v1beta1\nkind: Preference\n' > $F

kubectl kuberc set --kuberc $F --section aliases --name gj --command get --option output=json
kubectl kuberc set --kuberc $F --section defaults --command delete --option interactive=true
kubectl kuberc set --kuberc $F --section credentialplugin --policy DenyAll
cat $F
```

```
aliases:
- command: get
  name: gj
  options:
  - default: json
    name: output
apiVersion: kubectl.config.k8s.io/v1beta1
credentialPluginPolicy: DenyAll
defaults:
- command: delete
  options:
  - default: "true"
    name: interactive
kind: Preference
```

별칭을 써 본다. **별칭 앞에 옵션을 두면 안 된다.** `kubectl --kuberc $F gj ...` 는 `flags cannot be placed before plugin name: --kuberc` 오류가 난다. 그래서 환경 변수로 파일을 준다.

```bash
KUBERC=$F kubectl gj ns default | head -3        # JSON 으로 나온다
KUBERC=$F kubectl gj ns default -o name          # 직접 준 옵션이 이긴다
```

```
{
    "apiVersion": "v1",
    "kind": "Namespace",
namespace/default
```

명령줄에 직접 준 옵션이 kuberc 기본값보다 앞선다. 문서에도 그렇게 적혀 있다. 이제 지우기다. 연습용 컨피그맵을 하나 만들고 지워 본다.

```bash
kubectl create cm kuberc-test -n default --from-literal=a=1
KUBERC=$F kubectl delete cm kuberc-test -n default     # n 을 치면 취소, y 면 지움
```

```
You are about to delete the following 1 resource(s):
configmap/kuberc-test
Do you want to continue? (y/N):
```

`n` 이면 `deletion is cancelled` 가 나오고, `y` 면 지워진다. 끝나면 `rm $F` 로 임시 파일을 지운다. 어떤 설정이 먹었는지 헷갈리면 `-v=5` 를 붙인다. 원문에 따르면 kuberc 관련 디버깅 정보가 이 수준에서 다 나온다.

**주의**:

- v1.38 에서 `v1beta1` · `v1alpha1` 형식은 지원 중단(deprecated)이다. `kubectl kuberc set` 을 한 번 치면 `v1` 로 자동으로 옮겨 준다(문서).
- `defaults` 는 **내 손에만** 적용된다. CI · 스크립트가 같은 계정에서 돈다면 `delete --interactive` 때문에 입력을 기다리다 멈출 수 있다. 그런 곳에서는 명령에 `--interactive=false` 를 직접 주거나(직접 준 옵션이 이긴다), `KUBERC` 로 다른 파일을 준다.

출처: [Kubernetes 블로그 — kubectl user preferences (kuberc) are now stable](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/) · [kuberc 문서](https://kubernetes.io/docs/reference/kubectl/kuberc/)
