---
title: "쿠버네티스 팁 3 — 원하는 칸만 뽑기: custom-columns · jsonpath · jq · sort-by"
date: 2026-12-03 12:40:00 +0900
categories: [쿠버네티스, 팁]
tags: [kubernetes, kubectl, jsonpath, custom-columns, jq, sort-by, field-selector, cka]
toc: true
series: 쿠버네티스 팁
series_order: 3
image:
  path: /assets/img/posts/k8s-tip-output-fields.svg
  alt: kubectl get 출력에서 원하는 칸만 뽑는 네 가지 방법. -o wide 와 -L 은 기본 표에 칸을 더 붙이고, custom-columns 는 고른 칸으로 표를 새로 짜고, jsonpath 는 글자 그대로 꺼내고, jq 는 거르고 세고 묶는다. 줄 고르기는 -l 과 --field-selector, 줄 세우기는 --sort-by
---

`kubectl get pods` 의 기본 표는 이름 · 상태 · 재시작 · 나이뿐이다. 그런데 실제로 궁금한 건 "이 파드가 **어느 노드**에 있지?", "**무슨 이미지**를 쓰고 있지?", "**제일 많이 재시작한** 파드가 뭐지?" 같은 것이다. 매번 `-o yaml` 을 열어 스크롤하지 말고, 원하는 칸만 뽑아 보자. 예시는 모두 K3s 1.32 에서 실제로 돌린 결과다.

![kubectl get 출력에서 원하는 칸만 뽑는 네 가지 방법: -o wide · -L, custom-columns, jsonpath, jq. 줄 고르기는 -l 과 --field-selector, 줄 세우기는 --sort-by](/assets/img/posts/k8s-tip-output-fields.svg){: w="960" h="504" }
_객체는 JSON 나무다. 경로를 적으면 그 칸만 나온다_

## 따라 하기 전에

[기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})에서 만든 K3s 에서 그대로 따라 할 수 있다(`sudo` 없이 `kubectl` 이 되는 상태). 클러스터 쪽은 `lab` 네임스페이스 안에서만 하고, 파일은 빈 폴더 하나에 모은다. 둘 다 끝에서 통째로 지운다.

```bash
mkdir -p ~/fields-tip && cd ~/fields-tip
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

6장과 8장에서 JSON 을 다루는 도구 **jq** 를 쓴다. `jq --version` 이 안 되면 깐다(Ubuntu 기준: `sudo apt install -y jq`).

### 연습용 객체 만들기

뽑을 거리가 있어야 하니, 성격이 다른 파드 몇 개와 시크릿 하나를 만든다.

- `web` 디플로이먼트: 멀쩡한 nginx 파드 3개
- `crash` 파드: 2초 일하고 죽기를 되풀이한다(재시작 횟수가 계속 오른다)
- `lost` 파드: 없는 노드 라벨을 찾고 있어서 영영 `Pending`
- `db-pass` 시크릿: 8장 끝에서 값을 꺼내 볼 것

`nano lab.yaml` 로 파일을 열어 아래를 통째로 붙여 넣고 저장한다(Ctrl+O, Enter, Ctrl+X).

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
  labels:
    app: web
    tier: front
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
        tier: front
    spec:
      containers:
      - name: nginx
        image: nginx:1.27
        resources:
          requests:
            cpu: 10m
            memory: 16Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: crash
  labels:
    app: crash
    tier: back
spec:
  containers:
  - name: main
    image: busybox:1.36
    command: ["sh", "-c", "echo 잠깐 일하고 죽는다; sleep 2; exit 1"]
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
---
apiVersion: v1
kind: Pod
metadata:
  name: lost
  labels:
    app: lost
    tier: back
spec:
  nodeSelector:
    disk: nowhere          # 이런 라벨을 단 노드는 없다 → 영영 Pending
  containers:
  - name: main
    image: busybox:1.36
    command: ["sleep", "3600"]
    resources:
      requests:
        cpu: 10m
        memory: 16Mi
---
apiVersion: v1
kind: Secret
metadata:
  name: db-pass
type: Opaque
stringData:
  username: admin
  password: s3cret-123
```

```bash
kubectl apply -f lab.yaml
```

```text
deployment.apps/web created
pod/crash created
pod/lost created
secret/db-pass created
```

`--sort-by` 를 볼 때 쓰려고, 30초쯤 뒤에 파드 하나를 더 만든다. 늦게 태어난 파드가 있어야 "만든 순서대로 세우기"가 눈에 보인다.

```bash
kubectl run late --image=busybox:1.36 --labels=app=late -- sleep 3600
```

```text
pod/late created
```

1~2분 기다렸다가 기본 표를 본다. `crash` 의 재시작 횟수와 나이는 기다린 시간만큼 다르게 나온다.

```bash
kubectl get pods
```

```text
NAME                   READY   STATUS             RESTARTS      AGE
crash                  0/1     CrashLoopBackOff   3 (34s ago)   82s
late                   1/1     Running            0             51s
lost                   0/1     Pending            0             82s
web-864648fbc4-clzvl   1/1     Running            0             82s
web-864648fbc4-kghj4   1/1     Running            0             82s
web-864648fbc4-l7qkh   1/1     Running            0             82s
```

파드 6개(`web-` 3개 + `crash` · `late` · `lost`)가 보이면 준비 끝이다. `web-` 뒤의 글자는 사람마다 다르다.

## 1. 기본 표에 칸 더 붙이기: `-o wide` · `--show-labels` · `-L`

제일 먼저 손이 가는 셋이다. 새로 배울 문법이 없다.

`-o wide` 는 IP 와 **노드**를 붙여 준다.

```bash
kubectl get pods -o wide
```

```text
NAME                   READY   STATUS             RESTARTS      AGE   IP           NODE     NOMINATED NODE   READINESS GATES
crash                  0/1     CrashLoopBackOff   3 (34s ago)   82s   10.42.0.20   my-pc    <none>           <none>
late                   1/1     Running            0             51s   10.42.0.23   my-pc    <none>           <none>
lost                   0/1     Pending            0             82s   <none>       <none>   <none>           <none>
web-864648fbc4-clzvl   1/1     Running            0             82s   10.42.0.19   my-pc    <none>           <none>
web-864648fbc4-kghj4   1/1     Running            0             82s   10.42.0.22   my-pc    <none>           <none>
web-864648fbc4-l7qkh   1/1     Running            0             82s   10.42.0.21   my-pc    <none>           <none>
```

`NODE` 칸에는 여러분 컴퓨터 이름이 나온다. `lost` 는 아직 노드를 못 받아서 `<none>` 이다.

`--show-labels` 는 라벨을 몽땅 붙인다.

```bash
kubectl get pods --show-labels
```

```text
NAME                   READY   STATUS             RESTARTS      AGE   LABELS
crash                  0/1     CrashLoopBackOff   3 (34s ago)   82s   app=crash,tier=back
late                   1/1     Running            0             51s   app=late
lost                   0/1     Pending            0             82s   app=lost,tier=back
web-864648fbc4-clzvl   1/1     Running            0             82s   app=web,pod-template-hash=864648fbc4,tier=front
web-864648fbc4-kghj4   1/1     Running            0             82s   app=web,pod-template-hash=864648fbc4,tier=front
web-864648fbc4-l7qkh   1/1     Running            0             82s   app=web,pod-template-hash=864648fbc4,tier=front
```

라벨이 많으면 줄이 금방 길어진다. 보고 싶은 라벨만 **칸으로** 세우려면 `-L`(대문자) 이다. 쉼표로 여러 개를 줄 수 있다.

```bash
kubectl get pods -L app,tier
```

```text
NAME                   READY   STATUS             RESTARTS      AGE   APP     TIER
crash                  0/1     CrashLoopBackOff   3 (34s ago)   82s   crash   back
late                   1/1     Running            0             51s   late
lost                   0/1     Pending            0             82s   lost    back
web-864648fbc4-clzvl   1/1     Running            0             82s   web     front
web-864648fbc4-kghj4   1/1     Running            0             82s   web     front
web-864648fbc4-l7qkh   1/1     Running            0             82s   web     front
```

`late` 는 `tier` 라벨이 없어서 빈칸이다. 소문자 `-l` 은 칸이 아니라 **줄을 고르는** 옵션이다(3장). 헷갈리기 쉽다.

## 2. 이름만 뽑아 다른 명령에 넘기기: `-o name`

`-o name` 은 `종류/이름` 만 한 줄에 하나씩 찍는다. 이 형태는 kubectl 의 다른 명령에 그대로 넣을 수 있어서, `xargs` 와 붙이기 좋다.

```bash
kubectl get pods -l app=web -o name
```

```text
pod/web-864648fbc4-clzvl
pod/web-864648fbc4-kghj4
pod/web-864648fbc4-l7qkh
```

예를 들어 `web` 파드 3개의 로그 마지막 한 줄씩을 한 번에 본다.

```bash
kubectl get pods -l app=web -o name | xargs -I{} kubectl logs {} --tail=1
```

```text
2026/12/03 04:14:21 [notice] 1#1: start worker process 76
2026/12/03 04:14:21 [notice] 1#1: start worker process 76
2026/12/03 04:14:21 [notice] 1#1: start worker process 76
```

`{}` 자리에 `pod/web-...` 이 하나씩 들어가 `kubectl logs pod/web-... --tail=1` 이 3번 돈다. nginx 시작 로그 마지막 줄이 3번 나오면 맞다(시각과 숫자는 다르게 나온다). 지우기 같은 위험한 일에 붙이기 전에는, 앞의 `get ... -o name` 만 먼저 쳐서 목록을 눈으로 확인하는 버릇을 들이자.

## 3. 줄 고르기: `-l` 라벨 셀렉터 · `--field-selector`

칸을 고르기 전에 줄부터 줄이는 법이다.

### 라벨로 고르기: `-l`

| 쓰는 법 | 뜻 |
|---|---|
| `-l app=web` | app 이 web 인 것 |
| `-l 'tier!=front'` | tier 가 front 가 **아닌** 것(tier 라벨이 아예 없는 것도 포함) |
| `-l 'app in (crash,lost)'` | app 이 둘 중 하나 |
| `-l 'tier=back,app!=lost'` | 쉼표 = 그리고(AND) |
| `-l tier` / `-l '!tier'` | tier 라벨이 있는 것 / 없는 것 |

`!` · 괄호 · 공백이 들어가면 셸이 먼저 건드리니 **작은따옴표로 감싼다**.

```bash
kubectl get pods -l 'app in (crash,lost)'
```

```text
NAME    READY   STATUS             RESTARTS      AGE
crash   0/1     CrashLoopBackOff   3 (35s ago)   83s
lost    0/1     Pending            0             83s
```

```bash
kubectl get pods -l 'tier=back,app!=lost'
```

```text
NAME    READY   STATUS             RESTARTS      AGE
crash   0/1     CrashLoopBackOff   3 (35s ago)   83s
```

```bash
kubectl get pods -l '!tier'
```

```text
NAME   READY   STATUS    RESTARTS   AGE
late   1/1     Running   0          53s
```

### 객체 칸으로 고르기: `--field-selector`

라벨이 아닌 칸으로도 고를 수 있다. 다만 **아무 칸이나 되는 건 아니다**. 파드는 `metadata.name`, `metadata.namespace`, `spec.nodeName`, `spec.restartPolicy`, `spec.schedulerName`, `spec.serviceAccountName`, `status.phase`, `status.podIP` 같은 몇 개만 된다.

```bash
kubectl get pods --field-selector status.phase=Pending
```

```text
NAME   READY   STATUS    RESTARTS   AGE
lost   0/1     Pending   0          84s
```

노드를 아직 못 받은 파드(= `spec.nodeName` 이 빈 것)는 이렇게 찾는다. `=` 뒤를 비워 둔다.

```bash
kubectl get pods --field-selector spec.nodeName=
```

```text
NAME   READY   STATUS    RESTARTS   AGE
lost   0/1     Pending   0          84s
```

노드가 여러 대면 `--field-selector spec.nodeName=<노드 이름>` 으로 "이 노드에 있는 파드만" 을 볼 수 있다. 노드 이름은 `kubectl get nodes` 의 `NAME` 칸이다. 안 되는 칸을 주면 이렇게 거절한다.

```bash
kubectl get pods --field-selector metadata.labels.app=web
```

```text
Error from server (BadRequest): Unable to find "/v1, Resource=pods" that match label selector "", field selector "metadata.labels.app=web": field label not supported: metadata.labels.app
```

라벨은 `-l` 로 고르라는 뜻이다.

> **함정: "Running 이 아닌 파드"로는 고장 난 파드를 못 찾는다**
>
> `--field-selector status.phase!=Running` 을 치면 `crash` 가 안 나온다. 표에는 `CrashLoopBackOff` 라고 떠 있는데 왜일까?
>
> ```bash
> kubectl get pods --field-selector status.phase!=Running
> ```
>
> ```text
> NAME   READY   STATUS    RESTARTS   AGE
> lost   0/1     Pending   0          84s
> ```
>
> 표의 `STATUS` 칸은 kubectl 이 여러 칸을 보고 **만들어 낸 글자**이고, 진짜 `status.phase` 는 `Pending · Running · Succeeded · Failed · Unknown` 다섯 가지뿐이다. `restartPolicy: Always` 인 파드는 컨테이너가 죽었다 살아나기를 반복해도 phase 가 계속 `Running` 이다. 고장 난 파드를 찾으려면 "Ready 가 아닌 것"을 봐야 한다(8장 ②).
{: .prompt-warning }

## 4. 내가 고른 칸으로 표 짜기: `custom-columns`

`-o custom-columns=칸제목:경로,칸제목:경로,...` 로 표를 새로 짠다. 경로는 `kubectl get pod crash -o yaml` 에서 보이는 나무 구조를 점으로 이은 것이다. 맨 앞 점은 붙여도 되고 안 붙여도 된다.

어느 경로를 써야 할지 모르겠으면 [팁 1편]({% post_url 2026-12-03-k8s-tip-generate-yaml %})의 `kubectl explain pod.spec --recursive` 로 찾거나, `kubectl get pod crash -o yaml` 을 열어 눈으로 따라간다.

```bash
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName,IMAGE:.spec.containers[0].image,PHASE:.status.phase
```

```text
NAME                   NODE     IMAGE          PHASE
crash                  my-pc    busybox:1.36   Running
late                   my-pc    busybox:1.36   Running
lost                   <none>   busybox:1.36   Pending
web-864648fbc4-clzvl   my-pc    nginx:1.27     Running
web-864648fbc4-kghj4   my-pc    nginx:1.27     Running
web-864648fbc4-l7qkh   my-pc    nginx:1.27     Running
```

여기서도 `crash` 의 PHASE 가 `Running` 인 게 보인다(3장 함정).

목록 칸은 `[0]` 이면 첫 번째, `[*]` 이면 전부(쉼표로 이어 붙음)다. `[*]` 처럼 셸이 건드릴 글자가 있으면 **큰따옴표로 전체를 감싼다**.

```bash
kubectl get pods -o custom-columns="NAME:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount,IMAGES:.spec.containers[*].image"
```

```text
NAME                   RESTARTS   IMAGES
crash                  3          busybox:1.36
late                   0          busybox:1.36
lost                   <none>     busybox:1.36
web-864648fbc4-clzvl   0          nginx:1.27
web-864648fbc4-kghj4   0          nginx:1.27
web-864648fbc4-l7qkh   0          nginx:1.27
```

`lost` 는 컨테이너가 한 번도 안 떠서 `containerStatuses` 자체가 없다. 없는 칸은 `<none>` 으로 나온다.

> 경로를 **잘못 적어도 오류가 안 난다.** `.spec.nodeNam` 처럼 오타를 내면 그 칸이 전부 `<none>` 으로 나올 뿐이다. 한 칸이 통째로 `<none>` 이면 먼저 오타를 의심하자.
{: .prompt-tip }

### 자주 쓰는 표는 파일로: `custom-columns-file`

매번 길게 치기 싫으면 칸 정의를 파일에 둔다. 첫 줄은 칸 제목, 둘째 줄은 경로다(칸 사이는 공백 아무 개수나).

```bash
cat > cols.txt <<'EOF'
NAME          NODE           IP
metadata.name spec.nodeName  status.podIP
EOF
kubectl get pods -o custom-columns-file=cols.txt
```

```text
NAME                   NODE     IP
crash                  my-pc    10.42.0.20
late                   my-pc    10.42.0.23
lost                   <none>   <none>
web-864648fbc4-clzvl   my-pc    10.42.0.19
web-864648fbc4-kghj4   my-pc    10.42.0.22
web-864648fbc4-l7qkh   my-pc    10.42.0.21
```

## 5. 글자 그대로 꺼내기: `jsonpath`

custom-columns 는 표를 만든다. **스크립트 변수에 값 하나를 담거나, 내 마음대로 줄을 짜고 싶을 때**는 `-o jsonpath='...'` 다.

### 값 하나

```bash
kubectl get pod crash -o jsonpath='{.status.phase}'; echo
```

```text
Running
```

jsonpath 는 끝에 줄바꿈을 안 붙인다. 뒤의 `; echo` 는 프롬프트가 같은 줄에 붙지 않게 줄만 바꿔 주는 것이다.

### 여러 개: `.items[*]`

`get pods` 처럼 여러 개를 가져오면 결과는 `items` 라는 목록에 담겨 온다. 그래서 경로가 `.items[*].` 로 시작한다.

```bash
kubectl get pods -o jsonpath='{.items[*].metadata.name}'; echo
```

```text
crash late lost web-864648fbc4-clzvl web-864648fbc4-kghj4 web-864648fbc4-l7qkh
```

### 한 줄에 하나씩: `range` … `end`

공백으로 붙어 나오면 읽기 어렵다. `{range .items[*]}` 와 `{end}` 사이를 파드마다 되풀이하고, 칸 사이에 `{"\t"}`(탭), 줄 끝에 `{"\n"}`(줄바꿈)을 넣는다.

```bash
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.phase}{"\n"}{end}'
```

```text
crash	Running
late	Running
lost	Pending
web-864648fbc4-clzvl	Running
web-864648fbc4-kghj4	Running
web-864648fbc4-l7qkh	Running
```

### 목록 안에서 조건으로 고르기: `?(@.칸=="값")`

파드의 `status.conditions` 는 `PodScheduled`, `Initialized`, `ContainersReady`, `Ready` 같은 여러 항목의 목록이다. 몇 번째에 `Ready` 가 있는지는 정해져 있지 않으니 `[3]` 처럼 번호로 집으면 안 되고, **조건으로** 집는다. `@` 는 "목록의 항목 하나하나"를 뜻한다.

```bash
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].status}{"\n"}{end}'
```

```text
crash	False
late	True
lost	
web-864648fbc4-clzvl	True
web-864648fbc4-kghj4	True
web-864648fbc4-l7qkh	True
```

`lost` 는 노드를 못 받아서 `Ready` 항목 자체가 아직 없다. 그래서 빈칸이다. 노드에도 똑같이 쓴다. 노드가 준비됐는지와 kubelet 버전을 본다.

```bash
kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.conditions[?(@.type=="Ready")].status}{"\t"}{.status.nodeInfo.kubeletVersion}{"\n"}{end}'
```

```text
my-pc	True	v1.32.13+k3s1
```

버전 글자는 깐 K3s 에 따라 다르다.

### 따옴표 규칙: 바깥은 작은따옴표

jsonpath 안에는 `"\n"` 같은 큰따옴표와 `[*]` 같은 셸 특수 문자가 들어간다. **바깥을 작은따옴표 `'...'` 로 감싸면** 셸이 안을 건드리지 않아서 쓴 그대로 kubectl 에 간다. 바깥을 큰따옴표로 감싸면 안쪽 큰따옴표에서 문자열이 끊긴다.

```bash
kubectl get pods -o jsonpath="{range .items[*]}{.metadata.name}{"\n"}{end}"   # 틀린 예
```

```text
error: error executing jsonpath "{range .items[*]}{.metadata.name}{n}{end}": Error executing template: unrecognized identifier n. Printing more information for debugging the template:
	template was:
(아래로 파드 JSON 이 길게 이어진다)
```

셸이 `"\n"` 의 따옴표를 먹고 `\` 까지 지워서, kubectl 에는 `{n}` 이 갔다. 작은따옴표로 바꾸면 된다.

> 오타에는 여기서도 조용하다. `{.items[*].metadata.nme}` 처럼 틀리면 **아무것도 안 나오고 오류도 없다**(종료 코드 0). 빈 줄만 나오면 경로부터 다시 보자.
{: .prompt-tip }

jsonpath 로는 "이 값보다 큰 것", "개수 세기", "묶어서 세기" 같은 건 어렵다. 그건 다음 장의 jq 몫이다.

## 6. 거르고 · 세고 · 묶기: `-o json | jq`

`-o json` 으로 통째로 받아서 jq 로 다룬다. jq 는 쿠버네티스 도구가 아니라 JSON 다루는 범용 도구라서 할 수 있는 게 훨씬 많다. 자주 쓰는 모양 몇 개만 익혀 두면 된다.

| jq 조각 | 뜻 |
|---|---|
| `.items[]` | 목록을 하나씩 풀어서 |
| `select(조건)` | 조건에 맞는 것만 남김 |
| `length` | 개수 |
| `map(...)`, `group_by(...)` | 각각에 적용 · 같은 값끼리 묶음 |
| `// 기본값` | 값이 없으면(null) 대신 쓸 것 |
| `-r` | 따옴표 없이 글자 그대로 출력 |

### 파드가 몇 개?

```bash
kubectl get pods -o json | jq '.items | length'
```

```text
6
```

### 앱별로 몇 개씩?

```bash
kubectl get pods -o json | jq -r '.items | group_by(.metadata.labels.app) | map("\(.[0].metadata.labels.app) \(length)") | .[]'
```

```text
crash 1
late 1
lost 1
web 3
```

`"\(...)"` 는 jq 에서 글자 안에 값을 끼워 넣는 문법이다.

### 재시작이 한 번이라도 있었던 파드

```bash
kubectl get pods -o json | jq -r '.items[] | select(.status.containerStatuses[0].restartCount > 0) | "\(.metadata.name) \(.status.containerStatuses[0].restartCount)"'
```

```text
crash 3
```

이런 "보다 큰 것"이 jsonpath 로는 안 되는 대표적인 일이다.

## 7. 줄 세우기: `--sort-by`

`--sort-by=경로` 로 표를 원하는 칸 기준으로 정렬한다. 경로 문법은 custom-columns 와 같다. **작은 것부터** 세우고, 거꾸로 세우는 옵션은 없다. 큰 게 궁금하면 `tail` 로 끝을 본다.

만든 순서대로:

```bash
kubectl get pods --sort-by=.metadata.creationTimestamp
```

```text
NAME                   READY   STATUS             RESTARTS      AGE
crash                  0/1     CrashLoopBackOff   3 (37s ago)   85s
lost                   0/1     Pending            0             85s
web-864648fbc4-clzvl   1/1     Running            0             85s
web-864648fbc4-kghj4   1/1     Running            0             85s
web-864648fbc4-l7qkh   1/1     Running            0             85s
late                   1/1     Running            0             54s
```

늦게 만든 `late` 가 맨 아래로 갔다. 이름순이었다면 두 번째였을 것이다. 같은 초에 만든 것끼리는 순서가 섞일 수 있다.

재시작 횟수순(많은 게 맨 아래):

```bash
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
```

```text
NAME                   READY   STATUS             RESTARTS      AGE
lost                   0/1     Pending            0             85s
late                   1/1     Running            0             54s
web-864648fbc4-clzvl   1/1     Running            0             85s
web-864648fbc4-kghj4   1/1     Running            0             85s
web-864648fbc4-l7qkh   1/1     Running            0             85s
crash                  0/1     CrashLoopBackOff   3 (37s ago)   85s
```

이벤트를 시간순으로 볼 때도 자주 쓴다: `kubectl get events --sort-by=.lastTimestamp`.

## 8. 바로 쓰는 조합 다섯 개

여기까지를 섞어서 실제로 자주 치는 것들이다. 전부 지금 `lab` 에서 쳐 볼 수 있다. 다른 네임스페이스까지 다 보려면 `get` 뒤에 `-A` 를 붙인다(이때 custom-columns 에 `NAMESPACE:.metadata.namespace` 칸을 하나 더 넣으면 좋다).

### ① 지금 쓰는 이미지 목록(몇 개씩)

```bash
kubectl get pods -o jsonpath='{.items[*].spec.containers[*].image}' | tr ' ' '\n' | sort | uniq -c
```

```text
      3 busybox:1.36
      3 nginx:1.27
```

이미지를 올렸는데 옛 버전이 남은 파드가 있는지 볼 때 좋다.

### ② 준비 안 된 파드(고장 · 대기 모두)

3장 함정 때문에 phase 가 아니라 **Ready 조건**으로 본다.

```bash
kubectl get pods -o json | jq -r '.items[] | select(any(.status.conditions[]?; .type=="Ready" and .status=="True") | not) | .metadata.name'
```

```text
crash
lost
```

이유까지 같이 보려면 컨테이너 상태의 `reason` 을 붙인다.

```bash
kubectl get pods -o json | jq -r '.items[] | [.metadata.name, .status.phase, (.status.containerStatuses[0].state // {} | to_entries[0].value.reason // "-")] | @tsv'
```

```text
crash	Running	CrashLoopBackOff
late	Running	-
lost	Pending	-
web-864648fbc4-clzvl	Running	-
web-864648fbc4-kghj4	Running	-
web-864648fbc4-l7qkh	Running	-
```

`@tsv` 는 목록을 탭으로 이은 한 줄로 만든다.

### ③ 재시작 많은 파드 3개

```bash
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount' | tail -3
```

```text
web-864648fbc4-kghj4   1/1     Running            0             86s
web-864648fbc4-l7qkh   1/1     Running            0             86s
crash                  0/1     CrashLoopBackOff   3 (38s ago)   86s
```

### ④ 파드가 어느 노드에 있나

```bash
kubectl get pods -o custom-columns=NODE:.spec.nodeName,NAME:.metadata.name --sort-by=.spec.nodeName
```

```text
NODE     NAME
<none>   lost
my-pc    crash
my-pc    late
my-pc    web-864648fbc4-clzvl
my-pc    web-864648fbc4-kghj4
my-pc    web-864648fbc4-l7qkh
```

노드 칸을 앞에 두고 노드순으로 세우면 노드별로 모여 보인다. K3s 한 대라면 다 같은 이름이지만, 노드가 여럿이면 "한 노드에 몰렸나"가 바로 보인다.

### ⑤ 시크릿 값 꺼내 보기

시크릿의 `data` 는 base64 로 **감싸 둔 것뿐**이다(암호화가 아니다, [기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %})). jsonpath 로 꺼내 `base64 -d` 로 푼다.

```bash
kubectl get secret db-pass -o jsonpath='{.data.password}'; echo
kubectl get secret db-pass -o jsonpath='{.data.password}' | base64 -d; echo
```

```text
czNjcmV0LTEyMw==
s3cret-123
```

한꺼번에 다 풀어 보려면 jq 의 `@base64d` 를 쓴다.

```bash
kubectl get secret db-pass -o json | jq '.data | map_values(@base64d)'
```

```text
{
  "password": "s3cret-123",
  "username": "admin"
}
```

거꾸로 말하면, 시크릿을 읽을 권한(`get secrets`)이 있는 사람은 누구나 값을 볼 수 있다는 뜻이다. 권한은 [기초 9편]({% post_url 2026-12-03-k8s-basics-rbac %})에서 다뤘다.

## 9. 끝정리

만든 것을 통째로 지우고, 기본 네임스페이스를 `default` 로 되돌린다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
cd ~ && rm -rf ~/fields-tip
```

```text
Context "default" modified.
namespace "lab" deleted
```

`kubectl get namespace lab` 이 `Error from server (NotFound)` 를 내면 다 지워진 것이다. 지우는 데 몇십 초 걸릴 수 있다.

## 10. 정리

| 하고 싶은 것 | 쓸 것 |
|---|---|
| 노드 · IP 같이 보기 | `-o wide` |
| 라벨을 칸으로 | `-L app,tier` (소문자 `-l` 은 줄 고르기) |
| 이름만 뽑아 넘기기 | <code>-o name &#124; xargs -I{} kubectl ... {}</code> |
| 라벨로 줄 고르기 | `-l 'app in (a,b)'`, `-l 'tier!=front'`, `-l '!tier'` |
| 칸으로 줄 고르기 | `--field-selector status.phase=Pending,spec.nodeName=` (되는 칸만) |
| 내 표 짜기 | `-o custom-columns="이름:경로,..."` / `custom-columns-file=` |
| 값 그대로 꺼내기 | `-o jsonpath='{range .items[*]}...{"\n"}{end}'` (바깥은 작은따옴표) |
| 목록에서 조건으로 집기 | `[?(@.type=="Ready")]` |
| 비교 · 세기 · 묶기 | <code>-o json &#124; jq</code> (`select`, `length`, `group_by`) |
| 줄 세우기 | `--sort-by=경로` (작은 것부터, 큰 건 `tail`) |

외워 둘 것은 두 가지다. **표의 STATUS 는 phase 가 아니다**(고장 난 파드는 Ready 로 찾는다). **경로 오타는 오류 없이 빈칸**이다.

다음 [팁 4편]({% post_url 2026-12-21-k8s-tip-debug-order %})에서는 파드가 안 뜰 때 무엇부터 보는지(get · describe · events · logs --previous) 순서를 잡아 본다.

{% include series.html %}
