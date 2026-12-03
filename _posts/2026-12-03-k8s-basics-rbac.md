---
title: "쿠버네티스 기초 9 — 권한: kubeconfig · ServiceAccount · RBAC"
date: 2026-12-03 09:20:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, rbac, serviceaccount, kubeconfig, role, rolebinding, clusterrole, authentication, authorization]
toc: true
series: 쿠버네티스 기초
series_order: 9
image:
  path: /assets/img/posts/k8s-basics-rbac.svg
  alt: API 서버에 오는 요청이 인증(누구인가), 권한(해도 되나), 어드미션을 거친다. 사람은 kubeconfig 의 인증서로, 파드는 ServiceAccount 토큰으로 자기를 밝히고, RBAC 은 Role(무엇을)과 RoleBinding(누구에게)을 이어서 허락한다
---

2편에서 API 서버가 요청을 받으면 **인증 → 권한 → 어드미션** 을 거친다고 하고 넘어갔다. 지금까지 우리는 늘 관리자로 kubectl 을 쳐서 이 단계를 느낄 일이 없었다.
이번 편은 그 앞 두 단계, "**누구인가**"와 "**해도 되나**"를 본다. 사람이 쓰는 kubeconfig, 파드 안 프로그램이 쓰는 ServiceAccount, 그리고 둘 다에 쓰이는 RBAC 이다. 예시는 K3s 1.32 클러스터에서 직접 해 본 결과다.

> **따라 하기 전에**: 1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 이번 편 실습은 모두 `lab` 네임스페이스 안에서 하고, 끝에서 통째로 지운다.
{: .prompt-info }

```bash
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

![요청이 API 서버에 들어와 인증, 권한(RBAC), 어드미션을 거쳐 저장되는 흐름. 사람은 kubeconfig 의 인증서, 파드는 ServiceAccount 토큰으로 자기를 밝힌다. RBAC 은 Role 과 주체를 RoleBinding 으로 잇는다](/assets/img/posts/k8s-basics-rbac.svg){: w="960" h="500" }
_누구인지는 인증서 · 토큰이 말하고, 무엇을 해도 되는지는 RBAC 이 정한다_

## 1. 요청 하나가 거치는 문 세 개

| 단계 | 묻는 것 | 실패하면 |
|---|---|---|
| **인증**(Authentication) | 이 요청을 보낸 게 누구인가 | `401 Unauthorized` |
| **권한**(Authorization) | 그 사람이 이 일을 해도 되나 | `403 Forbidden` |
| **어드미션**(Admission) | 내용을 고치거나(기본값 채우기) 규칙으로 거절 | 거절 메시지(8편의 LimitRange · ResourceQuota 가 여기) |

401 이면 "누군지 모르겠다", 403 이면 "누군지는 아는데 안 된다"다. 오류를 보면 어느 문에서 막혔는지부터 구분한다.

## 2. 사람: kubeconfig 와 "사용자"

쿠버네티스에는 **사용자(User) 객체가 없다.** `kubectl get users` 같은 건 없다. API 서버는 요청에 붙어 온 증명서를 보고 이름과 그룹을 읽을 뿐이다.

- **클라이언트 인증서**: 인증서의 CN 이 사용자 이름, O 가 그룹이 된다. K3s · kubeadm 기본 kubeconfig 가 이 방식이다
- **OIDC 토큰**: 회사 로그인(Keycloak, Google 등)과 붙일 때
- **ServiceAccount 토큰**: 3장

### 내 kubeconfig 보기

1편에서 `~/.kube/config` 로 복사해 둔 파일이 kubeconfig 다. 내용은 이렇게 본다. 인증서 같은 비밀 값은 `DATA+OMITTED` 로 가려서 보여 준다.

```bash
kubectl config view
```

```text
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://127.0.0.1:6443
  name: default
contexts:
- context:
    cluster: default
    namespace: lab
    user: default
  name: default
current-context: default
kind: Config
preferences: {}
users:
- name: default
  user:
    client-certificate-data: DATA+OMITTED
    client-key-data: DATA+OMITTED
```

세 덩어리로 되어 있다.

| 덩어리 | 뜻 | 여기서는 |
|---|---|---|
| `clusters` | **어디로**: API 서버 주소 + 그 서버를 믿을 CA 인증서 | 내 컴퓨터의 `127.0.0.1:6443` |
| `users` | **누구로**: 내 인증서와 키 (또는 토큰) | 인증서 |
| `contexts` | 어느 클러스터에 누구로 붙을지 **짝지은 것** + 기본 네임스페이스 | 위에서 `set-context` 로 넣은 `namespace: lab` 이 여기 보인다 |

`kubectl config get-contexts` · `use-context` 로 고르는 게 이 contexts 다. 클러스터가 여러 개면 context 를 여러 개 두고 바꿔 가며 쓴다.

### 지금 나는 누구인가

```bash
kubectl auth whoami
```

```text
ATTRIBUTE                                           VALUE
Username                                            system:admin
Groups                                              [system:masters system:authenticated]
Extra: authentication.kubernetes.io/credential-id   [X509SHA256=…]
```

K3s 가 만들어 준 kubeconfig 는 `system:masters` 그룹이다. 이 그룹은 **RBAC 을 아예 건너뛰는** 특별한 그룹이라, 무엇이든 할 수 있고 RBAC 으로 막을 수도 없다. 이 파일을 남에게 주는 건 클러스터 root 를 주는 것과 같다. 다른 사람에게는 따로 인증서나 토큰을 만들어서 필요한 권한만 준다.

## 3. 파드: ServiceAccount

파드 안의 프로그램도 API 서버를 부를 때가 있다. 오퍼레이터(10편), 모니터링 에이전트, CI 러너 같은 것들이다. 이들의 신분증이 **ServiceAccount**(SA) 다.

- 네임스페이스를 만들면 `default` SA 가 자동으로 생긴다
- 파드에 `serviceAccountName` 을 안 적으면 `default` SA 로 돈다
- kubelet 이 그 SA 의 토큰을 파드 안에 파일로 넣어 준다

### ① SA 만들기

방금 만든 `lab` 에도 `default` SA 가 벌써 있다.

```bash
kubectl get sa
```

```text
NAME      SECRETS   AGE
default   0         10s
```

이번 실습에 쓸 `reader` 라는 SA 를 만든다.

```bash
kubectl create serviceaccount reader
kubectl get sa
```

```text
serviceaccount/reader created
NAME      SECRETS   AGE
default   0         20s
reader    0         1s
```

> 1.24 부터는 SA 를 만들어도 만료 없는 토큰 Secret 을 자동으로 만들지 않는다. `SECRETS` 칸이 0 인 이유다. 꼭 필요하면 Secret 을 직접 만든다.
{: .prompt-tip }

### ② reader 로 도는 파드 띄우기

API 서버를 직접 불러 볼 파드다. `curl` 이 들어 있는 이미지를 쓴다. `client.yaml` 로 저장한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: client
spec:
  serviceAccountName: reader      # 이 파드는 reader 신분으로 돈다
  containers:
  - name: c
    image: curlimages/curl:8.10.1
    command: [sleep, "3600"]      # 아무것도 안 하고 1시간 대기
```

```bash
kubectl apply -f client.yaml
kubectl get pod client
```

```text
pod/client created
NAME     READY   STATUS    RESTARTS   AGE
client   1/1     Running   0          5s
```

처음에는 이미지를 받느라 잠깐 `ContainerCreating` 이다. `Running` 이 될 때까지 몇 번 다시 친다.

### ③ 파드 안의 토큰 파일 보기

kubelet 이 넣어 준 파일이 정해진 자리에 있다.

```bash
kubectl exec client -- ls /var/run/secrets/kubernetes.io/serviceaccount/
```

```text
ca.crt
namespace
token
```

| 파일 | 뜻 |
|---|---|
| `token` | 이 SA 의 신분증(JWT) |
| `ca.crt` | API 서버가 진짜인지 확인할 CA 인증서 |
| `namespace` | 파드가 있는 네임스페이스 이름 |

`token` 은 JWT 라는 형식이다. 점(`.`) 으로 나뉜 세 조각 중 **가운데**에 내용이 base64 로 들어 있다. 풀어 보는 작은 함수를 하나 만든다. 아래 한 줄을 그대로 붙여 넣는다.

```bash
jwt() { P=$(echo "$1" | cut -d. -f2 | tr '_-' '/+'); while [ $(( ${#P} % 4 )) -ne 0 ]; do P="$P="; done; echo "$P" | base64 -d | tr ',' '\n'; echo; }
```

> 왜 이렇게 길까? JWT 는 base64 끝의 `=` 를 떼고 저장한다. 그대로 `base64 -d` 에 넣으면 내용은 나오는데 끝에 `base64: invalid input` 오류가 붙는다. 함수는 `=` 를 다시 채워서 이 오류를 없애고, 보기 좋게 `,` 마다 줄을 바꾼다.
{: .prompt-info }

파드 안 토큰을 풀어 본다.

```bash
jwt "$(kubectl exec client -- cat /var/run/secrets/kubernetes.io/serviceaccount/token)"
```

```text
{"aud":["https://kubernetes.default.svc.cluster.local"
"k3s"]
"exp":1827802147
"iat":1796266147
"iss":"https://kubernetes.default.svc.cluster.local"
"jti":"93df80b2-…"
"kubernetes.io":{"namespace":"lab"
"node":{"name":"my-pc"
…
"pod":{"name":"client"
…
"serviceaccount":{"name":"reader"
…
"sub":"system:serviceaccount:lab:reader"}
```

눈여겨볼 줄:

- `sub`: 이 토큰의 주인. SA 의 사용자 이름은 `system:serviceaccount:<네임스페이스>:<이름>` 이고, RBAC 에서 이 이름으로 권한을 준다
- `iat`: 만든 때, `exp`: 끝나는 때(1970년부터 센 초)
- 숫자 · 아이디는 내 화면과 다르다

### ④ 토큰 유효 기간: 1시간이라더니 1년

파드 정의에는 토큰 기간이 적혀 있다.

```bash
kubectl get pod client -o jsonpath='{.spec.volumes[0].name}{"\n"}{.spec.volumes[0].projected.sources[0].serviceAccountToken}{"\n"}'
```

```text
kube-api-access-qtnjh
{"expirationSeconds":3607,"path":"token"}
```

3607초, 1시간쯤이다(볼륨 이름 끝 5글자는 매번 다르다). 그런데 ③에서 본 토큰의 `exp` 에서 `iat` 를 빼 보면 다르다. 내 화면의 숫자를 넣어서 계산한다.

```bash
echo $(( 1827802147 - 1796266147 ))
```

```text
31536000
```

31536000초는 **1년**이다. 예전 토큰은 만료가 없어서, 갑자기 1시간짜리로 바꾸면 토큰을 한 번만 읽고 계속 쓰던 프로그램이 다 깨진다. 그래서 API 서버가 kubelet 이 받아 가는 토큰을 1년으로 늘려 주고(`--service-account-extend-token-expiration`, 기본 켜짐), 1시간이 지난 토큰이 쓰이면 거절하지 않고 감사 로그(audit)에 "오래된 토큰"이라는 표시만 남긴다.

손으로 만든 토큰은 적은 그대로다.

```bash
jwt "$(kubectl create token reader --duration=10m)"
```

```text
…
"exp":1796266748
"iat":1796266148
…
"sub":"system:serviceaccount:lab:reader"}
```

`exp - iat` 가 600초, 딱 10분이다.

정리하면, 프로그램은 **토큰 파일을 매번(또는 주기적으로) 다시 읽어야** 한다. kubelet 이 파일을 계속 새 토큰으로 바꿔 준다. 공식 클라이언트 라이브러리는 알아서 그렇게 한다.

### ⑤ 토큰을 아예 안 넣기

API 를 쓸 일이 없는 파드라면 토큰을 아예 안 넣는 게 낫다. 파드가 털렸을 때 들고 나갈 게 하나 줄어든다. `nomount.yaml` 로 저장한다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nomount
spec:
  automountServiceAccountToken: false   # 토큰 파일을 넣지 않는다
  containers:
  - name: c
    image: busybox:1.36
    command: [sleep, "3600"]
```

```bash
kubectl apply -f nomount.yaml
kubectl get pod nomount                  # Running 이 될 때까지 기다린다
kubectl exec nomount -- ls /var/run/secrets/kubernetes.io/serviceaccount
```

```text
ls: /var/run/secrets/kubernetes.io/serviceaccount: No such file or directory
command terminated with exit code 1
```

폴더 자체가 없다. 이 오류가 나오면 맞게 한 것이다.

## 4. RBAC: 무엇을(Role) + 누구에게(Binding)

RBAC 은 두 조각으로 되어 있다.

| | 네임스페이스 안에서만 | 클러스터 전체 |
|---|---|---|
| **무엇을 할 수 있나** | Role | ClusterRole |
| **누구에게 주나** | RoleBinding | ClusterRoleBinding |

- Role 의 규칙은 `apiGroups` + `resources` + `verbs` 세 칸이다
- **허락만 있고 금지는 없다.** 아무것도 안 주면 다 안 되고, 주는 것만 된다. 여러 Role 을 묶으면 합집합이다

### ① 권한 없이 API 를 불러 보면

`client` 파드 **안에서** 토큰을 붙여 API 서버를 직접 부르고, 응답 코드만 찍는 함수를 만든다. 아래를 통째로 붙여 넣는다.

```bash
api() {
  kubectl exec client -- sh -c '
    T=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
    curl -s -o /dev/null -w "%{http_code} $1\n" \
      --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
      -H "Authorization: Bearer $T" "https://kubernetes.default.svc$1"' _ "$1"
}
```

- `kubectl exec client -- sh -c '...'`: 따옴표 안의 명령이 `client` 파드 안에서 돈다
- 토큰 파일을 읽어서 `Authorization: Bearer <토큰>` 머리글로 붙인다. 이게 "나는 reader 다"라는 신분증이다
- `https://kubernetes.default.svc` 는 클러스터 안에서 API 서버를 부르는 이름이다(6편의 서비스 DNS)
- `-o /dev/null -w "%{http_code} ..."`: 응답 본문은 버리고 상태 코드만 찍는다

`lab` 의 파드 목록을 달라고 해 본다.

```bash
api /api/v1/namespaces/lab/pods
```

```text
403 /api/v1/namespaces/lab/pods
```

401 이 아니라 403 이다. 토큰으로 "reader 다"까지는 인정받았고(인증 통과), 파드 목록을 볼 권한이 없다(권한 실패).

### ② Role 과 RoleBinding 을 만들면

`role.yaml` 로 저장한다. `---` 위가 "무엇을", 아래가 "누구에게"다.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
rules:
- apiGroups: [""]              # "" = 핵심 그룹(pods, services, configmaps ...)
  resources: [pods, pods/log]  # pods/log 같은 하위 리소스는 따로 적어야 한다
  verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: reader-can-read-pods
subjects:
- kind: ServiceAccount
  name: reader
  namespace: lab               # SA 는 네임스페이스까지 적어야 한다
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
```

```bash
kubectl apply -f role.yaml
```

```text
role.rbac.authorization.k8s.io/pod-reader created
rolebinding.rbac.authorization.k8s.io/reader-can-read-pods created
```

같은 요청을 다시 보내고, 다른 네임스페이스와 시크릿도 같이 물어본다.

```bash
api /api/v1/namespaces/lab/pods
api /api/v1/namespaces/default/pods
api /api/v1/namespaces/lab/secrets
```

```text
200 /api/v1/namespaces/lab/pods          ← 이제 됨
403 /api/v1/namespaces/default/pods      ← 다른 네임스페이스는 여전히 안 됨
403 /api/v1/namespaces/lab/secrets       ← 시크릿은 안 줬으니 안 됨
```

403 응답의 본문을 보면 누가 무엇을 못 했는지 정확히 말해 준다. 이번엔 `-o /dev/null` 없이 본문을 그대로 본다.

```bash
kubectl exec client -- sh -c '
  T=$(cat /var/run/secrets/kubernetes.io/serviceaccount/token)
  curl -s --cacert /var/run/secrets/kubernetes.io/serviceaccount/ca.crt \
    -H "Authorization: Bearer $T" https://kubernetes.default.svc/api/v1/namespaces/lab/secrets'
```

```text
{
  "kind": "Status",
  "apiVersion": "v1",
  "metadata": {},
  "status": "Failure",
  "message": "secrets is forbidden: User \"system:serviceaccount:lab:reader\" cannot list resource \"secrets\" in API group \"\" in the namespace \"lab\"",
  "reason": "Forbidden",
  "details": {
    "kind": "secrets"
  },
  "code": 403
}
```

### ③ 매번 curl 할 필요 없다: auth can-i

관리자는 `--as` 로 남인 척 물어볼 수 있다. 지금 네임스페이스가 `lab` 이니 `-n` 은 안 붙여도 된다.

```bash
kubectl auth can-i list pods   --as=system:serviceaccount:lab:reader
kubectl auth can-i delete pods --as=system:serviceaccount:lab:reader
kubectl auth can-i get secrets --as=system:serviceaccount:lab:reader
kubectl auth can-i list pods -n default --as=system:serviceaccount:lab:reader
```

```text
yes
no
no
no
```

차례로 "파드 보기 된다 · 지우기 안 된다 · 시크릿 안 된다 · default 네임스페이스는 안 된다"이다. `--as` 뒤의 이름은 3장 ③에서 토큰을 풀어 본 `sub` 와 똑같다.

`--list` 를 붙이면 가진 권한을 다 보여 준다.

```bash
kubectl auth can-i --list --as=system:serviceaccount:lab:reader
```

```text
Resources                                       Non-Resource URLs   Resource Names   Verbs
selfsubjectreviews.authentication.k8s.io        []                  []               [create]
selfsubjectaccessreviews.authorization.k8s.io   []                  []               [create]
selfsubjectrulesreviews.authorization.k8s.io    []                  []               [create]
pods/log                                        []                  []               [get list watch]
pods                                            []                  []               [get list watch]
                                                [/api/*]            []               [get]
…
```

`pods` · `pods/log` 가 방금 준 권한이다. 나머지(`selfsubject…`, `/api` 같은 URL)는 로그인한 누구에게나 기본으로 주는 것이다.

> 처음에 스크립트로 여러 개를 한꺼번에 물어보다가 `list pods -n default` 가 `yes` 로 나와서 놀랐다. 명령 뒤에 `-n lab` 을 한 번 더 붙여 놓은 탓이었다. kubectl 은 같은 플래그가 두 번 오면 **뒤의 것**을 쓴다.
>
> `kubectl auth can-i list pods -n default -n lab --as=...` → `yes` (실제로는 lab 을 물어본 것)
>
> 권한 확인 결과가 이상하면 명령부터 다시 본다.
{: .prompt-warning }

### ④ ClusterRole 을 RoleBinding 으로 주기

ClusterRole 을 **RoleBinding** 으로 묶으면 그 네임스페이스 안에서만 효과가 있다. 그래서 공통 권한은 ClusterRole 로 한 번 만들어 두고 네임스페이스마다 RoleBinding 으로 나눠 주는 게 보통이다.

쿠버네티스에는 처음부터 쓸 만한 ClusterRole 이 있다.

| ClusterRole | 할 수 있는 것 |
|---|---|
| `view` | 대부분 읽기. **시크릿은 못 읽는다** |
| `edit` | 대부분 읽고 쓰기. Role · RoleBinding 은 못 바꾼다 |
| `admin` | 네임스페이스 안 거의 전부(권한 주기 포함) |
| `cluster-admin` | 전부 |

`reader` 에게 `view` 를 `lab` 안에서만 준다. 이번엔 YAML 대신 명령 한 줄로 만든다.

```bash
kubectl create rolebinding reader-view --clusterrole=view --serviceaccount=lab:reader
```

```text
rolebinding.rbac.authorization.k8s.io/reader-view created
```

```bash
kubectl auth can-i list configmaps  --as=system:serviceaccount:lab:reader
kubectl auth can-i list deployments --as=system:serviceaccount:lab:reader
kubectl auth can-i list secrets     --as=system:serviceaccount:lab:reader
kubectl auth can-i list configmaps -n default --as=system:serviceaccount:lab:reader
```

```text
yes
yes
no      ← view 에는 시크릿이 없다
no      ← RoleBinding 이라 lab 밖에서는 안 된다
```

## 5. 권한을 줄 때 조심할 것

RBAC 은 "어떤 리소스에 어떤 동사"라서, 겉보기보다 센 권한이 있다.

- **secrets 의 `list` · `watch`** 는 사실상 모든 시크릿 값을 읽는 것이다. `get` 만 막는다고 안전하지 않다
- **파드를 만들 수 있으면**, 그 네임스페이스의 **아무 SA 로나** 파드를 띄워서 그 SA 의 권한을 쓸 수 있다. 시크릿도 볼륨으로 붙여서 읽을 수 있다
- **`pods/exec`** 는 남의 컨테이너 안에서 명령을 치는 것이다. 그 안의 토큰 · 파일을 다 볼 수 있다
- **`escalate` · `bind` · `impersonate`** 는 자기 권한을 넓히는 동사다. 보통은 쓸 일이 없다
- 노드에 붙는 권한(`nodes/proxy`, hostPath 를 쓰는 파드 만들기)은 노드 root 와 가깝다

그래서 원칙은 단순하다. **필요한 리소스 · 동사만, 필요한 네임스페이스에만.** `*` 는 되도록 안 쓴다.

## 6. 실습 정리

`lab` 네임스페이스를 지우면 그 안의 SA · 파드 · Role · RoleBinding 이 한꺼번에 지워진다. 먼저 기본 네임스페이스를 `default` 로 되돌린다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
```

```text
Context "default" modified.
namespace "lab" deleted
```

40초쯤 걸린다. `sleep` 으로 띄운 파드가 종료 신호를 무시해서, 30초를 다 기다렸다가 강제로 끝나기 때문이다(3편 6장). `kubectl get namespace lab` 이 `NotFound` 를 내면 다 지워진 것이다. 만든 파일(`client.yaml` · `nomount.yaml` · `role.yaml`)은 `rm` 으로 지워도 되고 남겨 둬도 된다.

## 7. 정리

- 요청은 **인증(누구) → 권한(해도 되나) → 어드미션** 을 지난다. 401 은 인증, 403 은 권한에서 막힌 것
- 쿠버네티스에 사용자 객체는 없다. 인증서 · 토큰에 적힌 이름과 그룹을 쓴다. **`system:masters` 는 RBAC 을 건너뛴다**
- kubeconfig = clusters(어디로) + users(누구로) + contexts(짝)
- 파드는 ServiceAccount 토큰 파일로 자기를 밝힌다. 토큰은 kubelet 이 계속 바꿔 주므로 **다시 읽어야** 하고, 필요 없으면 `automountServiceAccountToken: false`
- RBAC = Role(무엇을) + RoleBinding(누구에게). 허락만 있고, 합집합이다. `kubectl auth can-i --as` 로 확인
- 시크릿 list, 파드 만들기, `pods/exec` 는 보기보다 센 권한이다

다음 10편에서는 쿠버네티스에 **없는** 종류의 리소스를 직접 만들고(CRD), 그걸 지켜보며 일하는 컨트롤러를 만들어 본다. 그 컨트롤러가 API 서버를 부를 때 쓰는 게 이번 편의 ServiceAccount 와 RBAC 이다.

{% include series.html %}
