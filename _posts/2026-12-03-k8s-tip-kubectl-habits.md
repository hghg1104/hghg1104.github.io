---
title: "쿠버네티스 팁 2 — kubectl 손에 익히기: 줄임말 · 자동 완성 · 컨텍스트와 네임스페이스 바꾸기"
date: 2026-12-03 12:30:00 +0900
categories: [쿠버네티스, 팁]
tags: [kubernetes, kubectl, kubeconfig, context, namespace, bash, completion, cka]
toc: true
series: 쿠버네티스 팁
series_order: 2
image:
  path: /assets/img/posts/k8s-tip-kubectl-habits.svg
  alt: kubectl 을 빨리 치는 네 가지. 줄임말(po · deploy · svc), 자동 완성(Tab), 네임스페이스 고정(set-context --current), 컨텍스트 바꾸기(use-context). 그리고 지금 어느 클러스터 · 네임스페이스인지 프롬프트에 띄우기
---

kubectl 은 하루에 수백 번 치는 명령이다. `kubectl get deployments --namespace lab` 를 매번 다 치면 손도 느리고 오타도 난다. 이번 팁은 **덜 치는 법**(줄임말 · 자동 완성 · 짧은 변수)과 **엉뚱한 곳에 치지 않는 법**(네임스페이스 · 컨텍스트 바꾸기, 프롬프트에 띄우기)을 모았다. 예시는 모두 K3s 1.32 에서 실제로 돌린 결과다.

![kubectl 손에 익히기: 줄임말, 자동 완성, 네임스페이스 고정, 컨텍스트 바꾸기, 프롬프트에 지금 위치 띄우기](/assets/img/posts/k8s-tip-kubectl-habits.svg){: w="960" h="504" }
_덜 치고, 엉뚱한 곳에 치지 않기_

## 따라 하기 전에

[기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 에서 그대로 따라 할 수 있다. 1편에서 `~/.kube/config` 를 만들고 `~/.bashrc` 에 `export KUBECONFIG=~/.kube/config` 를 넣어 `sudo` 없이 `kubectl` 을 쓰게 해 두었다는 것을 바탕으로 한다.

이번 글은 **`~/.bashrc` 와 `~/.kube/config` 를 고친다.** 잘못 고쳐도 되돌릴 수 있게 먼저 복사본을 만들어 둔다.

```bash
cp ~/.bashrc ~/.bashrc.bak
cp ~/.kube/config ~/.kube/config.bak
ls ~/.bashrc.bak ~/.kube/config.bak
```

```text
/home/<내 계정>/.bashrc.bak  /home/<내 계정>/.kube/config.bak
```

두 파일 이름이 나오면 맞다. 실습용 객체는 5장에서 만드는 `lab` 네임스페이스 안에만 만들고, 끝에서 통째로 지운다.

## 1. 줄임말: `kubectl api-resources`

`pods` 는 `po`, `deployments` 는 `deploy` 처럼 리소스마다 줄임말이 있다. 외울 필요 없이 kubectl 에게 물으면 된다.

```bash
kubectl api-resources
```

출력이 길어서 자주 쓰는 것만 추렸다(실제 출력에서 줄만 골랐다).

```text
NAME                       SHORTNAMES   APIVERSION             NAMESPACED   KIND
configmaps                 cm           v1                     true         ConfigMap
endpoints                  ep           v1                     true         Endpoints
events                     ev           v1                     true         Event
namespaces                 ns           v1                     false        Namespace
nodes                      no           v1                     false        Node
persistentvolumeclaims     pvc          v1                     true         PersistentVolumeClaim
persistentvolumes          pv           v1                     false        PersistentVolume
pods                       po           v1                     true         Pod
secrets                                 v1                     true         Secret
serviceaccounts            sa           v1                     true         ServiceAccount
services                   svc          v1                     true         Service
daemonsets                 ds           apps/v1                true         DaemonSet
deployments                deploy       apps/v1                true         Deployment
replicasets                rs           apps/v1                true         ReplicaSet
statefulsets               sts          apps/v1                true         StatefulSet
horizontalpodautoscalers   hpa          autoscaling/v2         true         HorizontalPodAutoscaler
cronjobs                   cj           batch/v1               true         CronJob
jobs                                    batch/v1               true         Job
ingresses                  ing          networking.k8s.io/v1   true         Ingress
networkpolicies            netpol       networking.k8s.io/v1   true         NetworkPolicy
storageclasses             sc           storage.k8s.io/v1      false        StorageClass
```

읽는 법:

- **SHORTNAMES** 칸이 줄임말이다. `kubectl get po`, `kubectl get deploy`, `kubectl get svc` 처럼 쓴다.
- `secrets` 와 `jobs` 는 줄임말이 **없다**. 그냥 `secret`, `job` 으로 친다(단수형도 된다).
- **NAMESPACED** 가 `false` 인 것(노드 · 네임스페이스 · PV · 스토리지클래스)은 네임스페이스에 속하지 않는다. 이것들에 `-n` 을 붙여도 아무 뜻이 없다.
- 여러 종류를 쉼표로 한 번에 볼 수 있다: `kubectl get deploy,rs,po`.

> 줄임말 목록만 보고 싶으면 `kubectl api-resources | grep -i deploy` 처럼 걸러 본다. CRD(기초 10편)를 깔면 그 종류도 이 목록에 같이 나온다.
{: .prompt-tip }

## 2. 자동 완성과 `k`

kubectl 은 bash 자동 완성을 스스로 만들어 준다. 켜 두면 `kubectl get po <Tab>` 에서 **파드 이름까지** 채워 준다. 이름에 붙는 해시(`web-796cf5c97c-mncdd`)를 손으로 칠 일이 없어진다.

### ① bash-completion 이 있는지 확인

Ubuntu 에는 보통 깔려 있다.

```bash
dpkg -l bash-completion | tail -1
```

```text
ii  bash-completion 1:2.11-8     all          programmable completion for the bash shell
```

맨 앞이 `ii` 면 깔려 있는 것이다. 아무것도 안 나오거나 `no packages found` 가 나오면 깐다.

```bash
sudo apt install -y bash-completion
```

### ② `~/.bashrc` 에 네 줄 넣기

```bash
cat >> ~/.bashrc <<'EOF'
# kubectl 자동 완성 + k 줄임
source <(kubectl completion bash)
alias k=kubectl
complete -o default -F __start_kubectl k
EOF
source ~/.bashrc
```

- `source <(kubectl completion bash)`: kubectl 이 만든 자동 완성 스크립트를 불러온다. K3s 의 `kubectl` 도 그대로 된다.
- `alias k=kubectl`: 이제 `k get po` 로 친다. CKA 시험장에서도 미리 걸려 있는 줄임이다.
- `complete -o default -F __start_kubectl k`: `alias` 만 걸면 `k` 에는 자동 완성이 안 붙는다. 이 줄이 `k` 에도 같은 자동 완성을 붙인다.

### ③ 되는지 확인

```bash
type k
complete -p k
```

```text
k is aliased to `kubectl'
complete -o default -F __start_kubectl k
```

두 줄이 이렇게 나오면 맞다. 이제 직접 쳐 본다(`<Tab>` 은 Tab 키를 누르라는 뜻이다).

```text
k get de<Tab>          → k get deployments.apps
k -n kube-system get po <Tab><Tab>   → kube-system 의 파드 이름 목록이 뜬다
```

> 자동 완성이 안 되면 거의 둘 중 하나다. ① `source ~/.bashrc` 를 안 했다(새 터미널을 열어도 된다). ② bash 가 아니라 zsh 를 쓴다. zsh 면 `source <(kubectl completion zsh)` 를 `~/.zshrc` 에 넣는다.
{: .prompt-warning }

## 3. 자주 붙이는 옵션을 변수로

### `$do`: YAML 뼈대 뽑기

[팁 1편]({% post_url 2026-12-03-k8s-tip-generate-yaml %})에서 쓴 것이다. `--dry-run=client -o yaml` 을 매번 치지 않게 변수로 둔다.

```bash
echo 'export do="--dry-run=client -o yaml"' >> ~/.bashrc
source ~/.bashrc
k create deploy web --image=nginx:1.27 $do | head -5
```

```text
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
```

### `$now`: 파드 바로 지우기 (조심)

파드를 지우면 기본으로 30초까지 정리할 시간을 준다(기초 3편). 실습 중 기다리기 싫을 때 쓰는 변수다.

```bash
echo 'export now="--force --grace-period 0"' >> ~/.bashrc
source ~/.bashrc
```

쓰는 법은 `k delete po <파드 이름> $now`. 5장에서 직접 써 본다.

> `$now` 는 **실습용**이다. 쿠버네티스가 "정말 멈췄는지 확인하지 않고" 기록부터 지운다. 운영 클러스터의 스테이트풀셋 파드에 쓰면 같은 이름의 파드가 잠깐 둘이 되어 데이터가 꼬일 수 있다.
{: .prompt-danger }

## 4. kubeconfig 는 세 칸짜리 주소록

이제 "어느 클러스터, 어느 네임스페이스에 치고 있나"를 다룬다. 그 정보는 kubeconfig(`~/.kube/config`)에 있다.

```bash
k config view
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

세 목록과 한 줄로 되어 있다(자세한 것은 [기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %})).

| 칸 | 뜻 | K3s 에서 |
|---|---|---|
| `clusters` | API 서버 주소와 그 서버의 인증서 | `default` 하나 |
| `users` | 나를 증명하는 것(인증서 · 토큰) | `default` 하나 |
| `contexts` | **클러스터 + 사용자 + 기본 네임스페이스** 묶음에 붙인 이름 | `default` 하나 |
| `current-context` | 지금 쓰는 컨텍스트 | `default` |

`kubectl` 은 명령마다 `current-context` 를 보고 → 그 컨텍스트의 클러스터 · 사용자 · 네임스페이스로 요청을 보낸다. 그러니 **컨텍스트를 바꾸면 클러스터가 바뀌고, 컨텍스트의 네임스페이스를 바꾸면 `-n` 없이 치는 곳이 바뀐다.**

> `config view` 는 인증서를 `DATA+OMITTED` 로 가려서 보여 준다. `--raw` 를 붙이면 진짜 키가 그대로 나온다. 화면 공유 · 블로그 · 이슈에 붙일 때는 `--raw` 출력을 절대 쓰지 않는다.
{: .prompt-warning }

## 5. 네임스페이스 고정: `set-context --current --namespace`

실습할 네임스페이스를 만들고, 지금 컨텍스트의 기본 네임스페이스를 거기로 바꾼다.

```bash
k create namespace lab
k config set-context --current --namespace=lab
k config get-contexts
```

```text
namespace/lab created
Context "default" modified.
CURRENT   NAME      CLUSTER   AUTHINFO   NAMESPACE
*         default   default   default    lab
```

`NAMESPACE` 칸에 `lab` 이 나오면 맞다. 이제 `-n lab` 없이 친 명령이 모두 `lab` 으로 간다.

```bash
k create deployment web --image=nginx:1.27 --replicas=2
k rollout status deploy web
k get po
```

```text
deployment.apps/web created
Waiting for deployment "web" rollout to finish: 0 of 2 updated replicas are available...
Waiting for deployment "web" rollout to finish: 1 of 2 updated replicas are available...
deployment "web" successfully rolled out
NAME                   READY   STATUS    RESTARTS   AGE
web-796cf5c97c-54cg8   1/1     Running   0          2s
web-796cf5c97c-mncdd   1/1     Running   0          2s
```

파드 이름 뒤쪽 글자는 사람마다 다르다. `Running` 2개면 맞다.

여기서 3장의 `$now` 를 써 본다. 파드 하나를 자동 완성으로 골라 바로 지운다(`k delete po web<Tab>` 을 누르면 이름이 채워진다).

```bash
k delete po web-796cf5c97c-54cg8 $now
k get po
```

```text
Warning: Immediate deletion does not wait for confirmation that the running resource has been terminated. The resource may continue to run on the cluster indefinitely.
pod "web-796cf5c97c-54cg8" force deleted
NAME                   READY   STATUS              RESTARTS   AGE
web-796cf5c97c-lkmws   0/1     ContainerCreating   0          0s
web-796cf5c97c-mncdd   1/1     Running             0          3s
```

경고가 한 줄 뜨고 바로 지워진다. 디플로이먼트가 곧바로 새 파드(`lkmws`)를 만든 것도 보인다.

지금 기본 네임스페이스만 짧게 보고 싶으면:

```bash
k config view --minify -o jsonpath='{..namespace}'; echo
```

```text
lab
```

`--minify` 는 "지금 컨텍스트에 쓰이는 부분만" 보여 준다는 뜻이다. 8장의 프롬프트가 이 명령을 쓴다.

> 한 명령 안에서 `-n` 을 두 번 쓰면 **뒤의 것**이 이긴다. `k get po -n default -n lab` 은 `lab` 을 본다. 스크립트에서 옵션을 이어 붙일 때 헷갈리기 쉽다([기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %})에서 겪은 일).
{: .prompt-tip }

## 6. 컨텍스트 여러 개 두고 바꾸기: `use-context`

클러스터가 하나여도 컨텍스트는 여러 개 만들 수 있다. 같은 클러스터 · 같은 사용자에 **기본 네임스페이스만 다른** 컨텍스트를 하나 더 만들어 본다.

```bash
k config set-context lab --cluster=default --user=default --namespace=lab
k config use-context lab
k config get-contexts
```

```text
Context "lab" created.
Switched to context "lab".
CURRENT   NAME      CLUSTER   AUTHINFO   NAMESPACE
          default   default   default    lab
*         lab       default   default    lab
```

`*` 가 `lab` 줄로 옮겨 갔으면 맞다. 되돌아갈 때:

```bash
k config use-context default
k config current-context
```

```text
Switched to context "default".
default
```

명령 둘의 차이를 정리하면:

| 명령 | 바뀌는 것 |
|---|---|
| `set-context --current --namespace=X` | **지금 컨텍스트**의 기본 네임스페이스만 |
| `set-context 이름 --cluster=.. --user=.. --namespace=..` | 컨텍스트를 새로 만들거나 고침(지금 컨텍스트는 그대로) |
| `use-context 이름` | 지금 쓰는 컨텍스트(= 클러스터까지 바뀔 수 있음) |

## 7. 클러스터가 둘이 되면: kubeconfig 합치기

집 PC 의 K3s 와 회사 클러스터처럼 kubeconfig 파일이 두 개 생기면, `KUBECONFIG` 에 **콜론(`:`)으로 이어** 적어 한꺼번에 쓸 수 있다. 여기서는 두 번째 클러스터가 없으니, 지금 파일을 복사해 "두 번째 클러스터 파일"인 척 만들어 본다.

```bash
mkdir -p ~/kc-tip && cd ~/kc-tip
k config view --minify --flatten > b.yaml   # 지금 컨텍스트 하나를 독립 파일로 (--flatten: 인증서까지 파일 안에)
KUBECONFIG=~/.kube/config:b.yaml kubectl config get-contexts
```

```text
CURRENT   NAME      CLUSTER   AUTHINFO   NAMESPACE
*         default   default   default    lab
          lab       default   default    lab
```

`b.yaml` 의 컨텍스트가 **안 보인다.** K3s 가 만든 kubeconfig 는 클러스터 · 사용자 · 컨텍스트 이름이 전부 `default` 다. 이름이 같으면 **앞 파일 것이 이기고 뒤 파일 것은 버려진다.** K3s 를 두 대 쓰는 사람이 가장 먼저 겪는 일이다.

그래서 합치기 전에 뒤 파일의 이름을 바꾼다. 여기서는 `other` 로 바꾼다.

```bash
sed -i -e 's/name: default/name: other/' \
       -e 's/cluster: default/cluster: other/' \
       -e 's/user: default/user: other/' \
       -e 's/current-context: default/current-context: other/' b.yaml
grep -E "name:|cluster:|user:|current-context" b.yaml | grep -v data
```

```text
  name: other
    cluster: other
    user: other
  name: other
current-context: other
- name: other
```

`default` 가 하나도 안 남았으면 맞다. 다시 이어 본다.

```bash
KUBECONFIG=~/.kube/config:b.yaml kubectl config get-contexts
```

```text
CURRENT   NAME      CLUSTER   AUTHINFO   NAMESPACE
*         default   default   default    lab
          lab       default   default    lab
          other     other     other      lab
```

`other` 가 보이면 맞다(`b.yaml` 을 뽑을 때 네임스페이스가 `lab` 이었으니 그것도 따라왔다). 매번 `KUBECONFIG=a:b` 를 붙이기 싫으면 **한 파일로 합쳐** 저장한다. `--flatten` 은 인증서까지 파일 안에 넣어 준다.

```bash
KUBECONFIG=~/.kube/config:b.yaml kubectl config view --flatten > merged.yaml
KUBECONFIG=merged.yaml kubectl config use-context other
KUBECONFIG=merged.yaml kubectl get ns lab
```

```text
Switched to context "other".
NAME   STATUS   AGE
lab    Active   2m
```

`other` 로 바꿔도 `lab` 이 보인다(사실은 같은 클러스터라서). 진짜로 쓸 때는 `merged.yaml` 을 확인한 뒤 `~/.kube/config` 로 옮기면 된다. 이번에는 연습이라 옮기지 않고 끝에서 지운다.

> `merged.yaml` · `b.yaml` 에는 **진짜 인증서와 키**가 들어 있다. 아무 데나 두지 말고, 남에게 보내지 말고, 다 쓰면 지운다. `chmod 600` 으로 나만 읽게 해 둔다.
{: .prompt-danger }

## 8. 프롬프트에 지금 위치 띄우기

컨텍스트 · 네임스페이스를 자유롭게 바꾸게 되면 사고가 하나 생긴다. **테스트 클러스터인 줄 알고 운영 클러스터에 `delete` 를 친다.** 가장 싸게 막는 법은 셸 프롬프트에 지금 컨텍스트와 네임스페이스를 늘 보여 주는 것이다.

```bash
cat >> ~/.bashrc <<'EOF'
# 프롬프트 앞에 (컨텍스트:네임스페이스)
kube_ps1_lite() {
  local ctx ns
  ctx=$(kubectl config current-context 2>/dev/null) || return
  ns=$(kubectl config view --minify -o jsonpath='{..namespace}' 2>/dev/null)
  echo "(${ctx}:${ns:-default})"
}
PS1='$(kube_ps1_lite) '"$PS1"
EOF
source ~/.bashrc
```

프롬프트 맨 앞이 이렇게 바뀌면 맞다(뒤쪽은 원래 쓰던 프롬프트 그대로).

```text
(default:lab) 내계정@내PC:~/kc-tip$
```

- `ns` 가 비어 있으면(네임스페이스를 정한 적 없으면) `default` 로 보여 준다.
- 프롬프트가 뜰 때마다 `kubectl` 을 두 번 부른다. 로컬 파일만 읽어서 빠르지만, 거슬리면 더 다듬어진 [kube-ps1](https://github.com/jonmosco/kube-ps1) 을 쓴다.

> `source ~/.bashrc` 를 여러 번 하면 `PS1` 앞에 `(…)` 가 겹쳐 붙을 수 있다. 그럴 때는 새 터미널을 열면 깨끗해진다.
{: .prompt-tip }

## 9. 더 편하게: kubectx · kubens

컨텍스트 · 네임스페이스 바꾸기만 하는 작은 도구가 있다. 꼭 깔 필요는 없고, 위 명령과 하는 일은 같다.

| 도구 | 하는 일 | 같은 kubectl 명령 |
|---|---|---|
| `kubectx` | 컨텍스트 목록 / `kubectx other` 로 바꾸기 / `kubectx -` 로 직전으로 | `config get-contexts` / `config use-context` |
| `kubens` | 네임스페이스 목록 / `kubens lab` 로 고정 | `config set-context --current --namespace` |

Ubuntu 에서는 `sudo apt install -y kubectx` 로 깔린다. 이 글에서는 깔지 않았다.

> CKA 시험 문제는 보통 "이 컨텍스트로 바꾸고 풀어라"(`kubectl config use-context ...`)로 시작한다. 시험장에는 kubectx 가 없으니 kubectl 명령 쪽을 손에 익혀 두는 편이 좋다.
{: .prompt-info }

## 10. 끝정리

만든 것을 지운다. 먼저 기본 네임스페이스를 `default` 로 되돌리고, 6장에서 만든 `lab` 컨텍스트를 지우고, `lab` 네임스페이스와 연습 폴더를 지운다.

```bash
cd ~
k config use-context default
k config set-context --current --namespace=default
k config delete-context lab
k delete namespace lab
rm -rf ~/kc-tip
k config get-contexts
```

```text
Switched to context "default".
Context "default" modified.
deleted context lab from /home/<내 계정>/.kube/config
namespace "lab" deleted
CURRENT   NAME      CLUSTER   AUTHINFO   NAMESPACE
*         default   default   default    default
```

컨텍스트가 `default` 하나, `NAMESPACE` 가 `default` 면 맞다(`namespace "lab" deleted` 는 몇 초 걸린다).

`~/.bashrc` 에 넣은 것(자동 완성 · `k` · `$do` · `$now` · 프롬프트)은 **계속 쓰라고 넣은 것이라 그대로 둬도 된다.** 다 되돌리고 싶으면 처음에 만든 복사본으로 덮는다.

```bash
cp ~/.bashrc.bak ~/.bashrc          # 되돌리고 싶을 때만
cp ~/.kube/config.bak ~/.kube/config  # kubeconfig 가 꼬였을 때만
```

새 터미널을 열면 적용된다.

## 정리

| 하고 싶은 것 | 쓸 것 |
|---|---|
| 줄임말 찾기 | `kubectl api-resources` 의 SHORTNAMES (`po` · `deploy` · `svc` · `cm` · `ns` · `no` · `sts` · `ds`) |
| 파드 이름까지 자동 완성 | `source <(kubectl completion bash)` |
| `k` 에도 자동 완성 | `alias k=kubectl` + `complete -o default -F __start_kubectl k` |
| YAML 뼈대 / 바로 지우기 | `$do` = `--dry-run=client -o yaml` / `$now` = `--force --grace-period 0`(실습용) |
| `-n` 없이 칠 곳 고정 | `kubectl config set-context --current --namespace=X` |
| 클러스터 바꾸기 | `kubectl config get-contexts` → `use-context 이름` |
| 파일 두 개 같이 쓰기 | `KUBECONFIG=a:b` (K3s 끼리는 이름 `default` 가 겹치니 먼저 바꾸기) → `config view --flatten` |
| 사고 막기 | 프롬프트에 `(컨텍스트:네임스페이스)` 띄우기 |

다음 팁에서는 `kubectl get` 출력에서 **원하는 칸만 뽑는** 법(custom-columns · jsonpath · jq · sort-by)을 모아 본다.

{% include series.html %}
