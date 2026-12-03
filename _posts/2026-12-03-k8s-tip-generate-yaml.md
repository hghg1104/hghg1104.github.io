---
title: "쿠버네티스 팁 1 — YAML 을 손으로 쓰지 말자: create --dry-run · explain · diff"
date: 2026-12-03 11:30:00 +0900
categories: [쿠버네티스, 팁]
tags: [kubernetes, kubectl, yaml, dry-run, explain, diff, cka]
toc: true
series: 쿠버네티스 팁
series_order: 1
image:
  path: /assets/img/posts/k8s-tip-generate-yaml.svg
  alt: YAML 을 만드는 다섯 단계. create --dry-run 으로 뼈대를 뽑고, explain 으로 칸을 찾아 채우고, dry-run=server 로 검사하고, diff 로 바뀔 것을 본 뒤 apply 한다
---

쿠버네티스 일은 결국 YAML 을 만들고 `kubectl apply -f` 하는 일이다. 그런데 디플로이먼트 하나를 빈 화면에서 쓰려면 `apiVersion` 이 `apps/v1` 이었나 `v1` 이었나, `selector` 는 어디에 들어가나, 들여쓰기는 몇 칸인가에서 매번 막힌다.
요령은 **손으로 처음부터 쓰지 않는 것**이다. kubectl 에게 뼈대를 받고, 모르는 칸은 kubectl 에게 묻고, 올리기 전에 kubectl 에게 검사받는다. 예시는 모두 K3s 1.32 에서 실제로 돌린 결과다.

![YAML 만드는 순서: ① kubectl create --dry-run=client -o yaml 로 뼈대 ② kubectl explain 으로 칸 찾아 채우기 ③ apply --dry-run=server 로 검사 ④ kubectl diff 로 바뀔 것 보기 ⑤ apply](/assets/img/posts/k8s-tip-generate-yaml.svg){: w="960" h="300" }
_뽑고, 채우고, 검사하고, 비교하고, 올린다_

## 따라 하기 전에

기초 1편에서 만든 K3s 에서 그대로 따라 할 수 있다. 파일이 몇 개 생기니 빈 폴더를 하나 만들어 그 안에서 하고, 클러스터 쪽은 `lab` 네임스페이스 안에서만 한다. 둘 다 끝에서 통째로 지운다.

```bash
mkdir -p ~/yaml-tip && cd ~/yaml-tip
kubectl create namespace lab
kubectl config set-context --current --namespace=lab   # 이제부터 명령은 lab 안에서
```

```text
namespace/lab created
Context "default" modified.
```

3장에서 JSON 을 다루는 도구 **jq** 를 쓴다. 없으면 깐다(Ubuntu 기준: `sudo apt install -y jq`).

## 1. 뼈대 뽑기: `--dry-run=client -o yaml`

`kubectl create` 와 `kubectl run` 에 이 두 옵션을 붙이면, 클러스터에 아무것도 만들지 않고 **만들었을 YAML 만** 출력한다.

```bash
kubectl create deployment web --image=nginx:1.27 --replicas=3 --port=80 \
  --dry-run=client -o yaml > web.yaml
```

화면에는 아무것도 안 나온다. 출력을 `> web.yaml` 로 파일에 담았기 때문이다. `cat web.yaml` 로 열어 보면 이렇다(26줄). 이 `web.yaml` 은 3~5장에서 계속 쓴다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: web
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: web
    spec:
      containers:
      - image: nginx:1.27
        name: nginx
        ports:
        - containerPort: 80
        resources: {}
status: {}
```

`selector` 와 템플릿 라벨이 이미 맞춰져 있다. 손으로 쓸 때 제일 자주 틀리는 곳이다(기초 2편). `creationTimestamp: null`, `strategy: {}`, `resources: {}`, `status: {}` 같은 빈 칸은 지워도 되고 그냥 둬도 된다. 보통은 지우고 `resources` 만 채운다.

매번 치기 길면 셸 변수로 줄인다. CKA 시험장에서도 많이 쓰는 방법이다.

```bash
export do="--dry-run=client -o yaml"
kubectl create deployment web --image=nginx:1.27 $do > web2.yaml
```

`$do` 자리에 `--dry-run=client -o yaml` 이 그대로 들어간다. 여기서는 앞에서 만든 `web.yaml` 을 덮어쓰지 않도록 `web2.yaml` 에 담았다(`--replicas` 를 안 줬으니 이 파일은 `replicas: 1` 이다). `export` 는 지금 연 터미널에서만 유지된다. 창을 새로 열면 다시 친다.

### 이걸로 만들 수 있는 것들

`kubectl create --help` 를 보면 이만큼 된다. 아래 명령은 모두 `$do` 가 붙어 있어서 클러스터에 아무것도 안 만들고 YAML 만 보여 준다. 마음 놓고 하나씩 쳐 봐도 된다.

| 만들 것 | 명령 |
|---|---|
| 파드 | `kubectl run tmp --image=busybox:1.36 --restart=Never $do --command -- sleep 3600` |
| 디플로이먼트 | `kubectl create deployment web --image=nginx:1.27 --replicas=3 --port=80 $do` |
| 서비스 | `kubectl create service clusterip web --tcp=80:80 $do` |
| 컨피그맵 | `kubectl create configmap app-config --from-literal=MODE=prod --from-file=app.conf $do` |
| 시크릿 | `kubectl create secret generic db --from-literal=password=changeme $do` |
| 잡 | `kubectl create job hello --image=busybox:1.36 $do -- echo hi` |
| 크론잡 | `kubectl create cronjob nightly --image=busybox:1.36 --schedule="0 3 * * *" $do -- echo hi` |
| 인그레스 | `kubectl create ingress web --rule="web.example.com/*=web:80" $do` |
| Role · RoleBinding | `kubectl create role pod-reader --verb=get,list,watch --resource=pods,pods/log $do` |
| | `kubectl create rolebinding rb --role=pod-reader --serviceaccount=lab:reader $do` |
| 그 밖에 | namespace, serviceaccount, quota, priorityclass, poddisruptionbudget, clusterrole(binding) |

> 컨피그맵 줄의 `--from-file=app.conf` 는 `app.conf` 파일이 있어야 한다. 없으면 `error: ... no such file or directory` 가 난다. 먼저 `echo 'mode=prod' > app.conf` 로 하나 만들어 두고 쳐 본다.
{: .prompt-tip }

```text
$ echo 'mode=prod' > app.conf
$ kubectl create configmap app-config --from-literal=MODE=prod --from-file=app.conf $do
apiVersion: v1
data:
  MODE: prod
  app.conf: |
    mode=prod
kind: ConfigMap
metadata:
  creationTimestamp: null
  name: app-config
```

몇 개는 결과가 꽤 쓸 만하다.

- **시크릿**은 base64 인코딩을 대신 해 준다. `password: Y2hhbmdlbWU=` 가 바로 나온다. 손으로 `echo -n` · `base64` 하다가 끝에 줄바꿈이 섞이는 실수가 없어진다
- **컨피그맵**은 `--from-file=app.conf` 로 설정 파일을 통째로 넣을 수 있다. 여러 줄 파일을 YAML 안에 `|` 로 들여 쓰는 게 은근히 귀찮은데 그걸 대신 해 준다
- **인그레스**는 `--rule="호스트/경로*=서비스:포트"` 한 줄이 `rules → http → paths → backend → service → port → number` 여섯 단계 중첩이 된다

### 서비스는 `expose` 가 더 편하다

이미 디플로이먼트 YAML 이 있으면, 그 파일을 보고 셀렉터를 맞춘 서비스를 만들어 준다. 클러스터에 디플로이먼트가 없어도 된다.

```bash
kubectl expose -f web.yaml --port=80 --target-port=80 $do > web-svc.yaml
cat web-svc.yaml
```

```yaml
...
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    app: web        # web.yaml 의 라벨을 읽어서 채움
```

`create service` 는 서비스 이름으로 셀렉터를 `app: <이름>` 이라고 짐작할 뿐이라, 디플로이먼트 라벨이 다르면 엔드포인트가 비어 버린다. `expose -f` 는 실제 라벨을 읽는다.

### 걸린 것: `kubectl run` 의 `--` 뒤는 command 가 아니라 args

```bash
kubectl run tmp --image=busybox:1.36 --restart=Never $do -- sleep 3600
```

```yaml
  containers:
  - args:          # ← command 가 아니다
    - sleep
    - "3600"
```

`--` 뒤의 것은 **args** 로 들어간다. 이미지의 ENTRYPOINT 뒤에 붙는 인자라는 뜻이다. busybox 처럼 ENTRYPOINT 가 없는 이미지는 우연히 돌아가지만, ENTRYPOINT 가 있는 이미지에서는 엉뚱하게 동작한다. 명령을 통째로 바꾸고 싶으면 `--command` 를 붙인다.

```bash
kubectl run tmp --image=busybox:1.36 --restart=Never $do --command -- sleep 3600
```

```yaml
  containers:
  - command:       # ← 이제 command
    - sleep
    - "3600"
```

`create job` · `create cronjob` 은 `--` 뒤가 처음부터 `command` 로 들어간다. 명령마다 다르니 출력을 한 번 보고 쓴다.

### `create` 로 안 되는 것

스테이트풀셋 · 데몬셋 · PVC 는 `create` 하위 명령이 없다. 이럴 땐 비슷한 것을 뽑아서 고친다.

- **데몬셋**: 디플로이먼트를 뽑고 `kind: DaemonSet` 으로 바꾼 뒤 `replicas` · `strategy` 를 지운다
- **스테이트풀셋**: 디플로이먼트를 뽑고 `kind: StatefulSet`, `serviceName` 을 넣고 `strategy` 를 지운다. `volumeClaimTemplates` 는 2장의 explain 을 보며 채운다
- **PVC**: 공식 문서 예제를 복사하는 게 제일 빠르다. kubernetes.io 문서는 예제마다 오른쪽 위에 복사 버튼이 있다

## 2. 모르는 칸 찾기: `kubectl explain`

뼈대에 프로브나 리소스를 넣으려는데 칸 이름이 기억 안 날 때, 브라우저보다 `explain` 이 빠르다. **지금 붙어 있는 클러스터 버전 기준**으로 답하니 문서 버전이 안 맞을 걱정도 없다.

```bash
kubectl explain deployment.spec.strategy
```

```text
FIELDS:
  rollingUpdate	<RollingUpdateDeployment>
    Rolling update config params. Present only if DeploymentStrategyType =
    RollingUpdate.

  type	<string>
  enum: Recreate, RollingUpdate
    Type of deployment. Can be "Recreate" or "RollingUpdate". Default is
    RollingUpdate.
```

`--recursive` 를 붙이면 아래 칸을 나무처럼 한 번에 보여 준다. 설명은 빠지고 이름과 형식만 나온다.

```bash
kubectl explain pod.spec.containers.livenessProbe --recursive
```

```text
FIELDS:
  exec	<ExecAction>
    command	<[]string>
  failureThreshold	<integer>
  grpc	<GRPCAction>
    port	<integer> -required-
    service	<string>
  httpGet	<HTTPGetAction>
    host	<string>
    httpHeaders	<[]HTTPHeader>
      name	<string> -required-
      value	<string> -required-
    path	<string>
    port	<IntOrString> -required-
    scheme	<string>
    enum: HTTP, HTTPS
  initialDelaySeconds	<integer>
  ...
```

- `<[]string>` 은 목록이라 `- ` 로 시작한다
- `-required-` 는 빠지면 안 된다
- `enum:` 은 고를 수 있는 값이다

CRD 도 스키마가 있으면 똑같이 된다(기초 10편). 처음 보는 오퍼레이터의 리소스를 쓸 때 특히 쓸모 있다.

## 3. 돌아가는 객체에서 뽑기: `get -o yaml` 은 그대로 쓰면 안 된다

"저 디플로이먼트랑 똑같이 하나 더" 할 때 `kubectl get deploy web -o yaml` 을 떠서 고치고 싶어진다. 해 보려면 먼저 1장의 `web.yaml` 을 클러스터에 실제로 올린다.

```bash
kubectl apply -f web.yaml
kubectl rollout status deploy web      # 파드 3개가 다 뜰 때까지 기다림
```

```text
deployment.apps/web created
Waiting for deployment "web" rollout to finish: 0 of 3 updated replicas are available...
Waiting for deployment "web" rollout to finish: 1 of 3 updated replicas are available...
Waiting for deployment "web" rollout to finish: 2 of 3 updated replicas are available...
deployment "web" successfully rolled out
```

이제 떠 본다.

```bash
kubectl get deploy web -o yaml
```

그런데 뽑아 보면 **내가 적은 적 없는 것**이 잔뜩 붙어 있다. 26줄짜리 `web.yaml` 로 만든 디플로이먼트가 67줄로 나왔다. 줄이고 보면 이렇다.

```yaml
metadata:
  annotations:
    deployment.kubernetes.io/revision: "1"
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apps/v1","kind":"Deployment", ...
  creationTimestamp: "2026-12-03T02:32:16Z"
  generation: 1
  resourceVersion: "269515"
  uid: ba78f9c0-...
spec:
  progressDeadlineSeconds: 600        # ← 여기부터는 API 서버가 채운 기본값
  revisionHistoryLimit: 10
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
  ...
        imagePullPolicy: IfNotPresent
        terminationMessagePath: /dev/termination-log
      schedulerName: default-scheduler
      terminationGracePeriodSeconds: 30
status:
  availableReplicas: 3
  conditions: ...
```

- `uid` · `resourceVersion` · `creationTimestamp` · `status` 는 클러스터가 붙인 것이다. 그대로 다른 곳에 apply 하면 오류가 나거나 이상하게 동작한다
- `imagePullPolicy` · `schedulerName` 같은 건 API 서버가 채운 **기본값**이다. 남겨도 되지만, 내가 정한 값과 기본값이 섞여서 나중에 뭘 일부러 정했는지 알 수 없게 된다

jq(맨 앞 "따라 하기 전에"에서 깐 것)로 클러스터가 붙인 것만 걷어 내면 67줄이 41줄이 된다. 마지막에 `create --dry-run` 을 한 번 더 거치면 JSON 이 YAML 로 바뀐다. 여러 줄이지만 통째로 복사해 붙여 넣으면 된다.

```bash
kubectl get deploy web -o json \
| jq 'del(.status, .metadata.uid, .metadata.resourceVersion, .metadata.generation,
          .metadata.creationTimestamp, .metadata.managedFields,
          .metadata.annotations["deployment.kubernetes.io/revision"],
          .metadata.annotations["kubectl.kubernetes.io/last-applied-configuration"])' \
| kubectl create -f - --dry-run=client -o yaml > web-copy.yaml
wc -l web-copy.yaml        # 41 web-copy.yaml
```

`web-copy.yaml` 에는 `namespace: lab` 이 남아 있다. 다른 네임스페이스에 만들려면 그 줄을 지우거나 고친다.

자주 쓴다면 이걸 대신 해 주는 kubectl 플러그인(`kubectl-neat`)도 있다.

`kubectl apply` 로 만든 객체라면 더 쉬운 길이 있다. 내가 **마지막으로 apply 한 내용**이 어노테이션에 남아 있어서, 그걸 그대로 꺼내 준다.

```bash
kubectl apply view-last-applied deploy web
```

```text
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations: {}
  creationTimestamp: null
  labels:
    app: web
  name: web
  namespace: lab
spec:
  replicas: 3
  ...
```

## 4. 올리기 전에 검사: `--dry-run=server`

일부러 `web.yaml` 을 틀리게 고쳐 본다. 편집기(`nano web.yaml`)로 열어 `replicas: 3` 을 `replicas: "three"` 로 바꾸고 저장한다. 숫자 자리에 글자를 넣은 것이다.

`--dry-run=client` 는 kubectl 이 혼자 YAML 을 만들어 보는 것이라 **값이 맞는지는 거의 안 본다.** 이걸 넣어도 통과한다.

```bash
kubectl apply -f web.yaml --dry-run=client
```

```text
deployment.apps/web configured (dry run)        ← 통과
```

`--dry-run=server` 는 API 서버까지 보내서 **인증 · 권한 · 스키마 · 어드미션을 다 거치고 저장만 안 한다**(기초 2편).

```bash
kubectl apply -f web.yaml --dry-run=server
```

```text
The request is invalid: patch: Invalid value: "map[...생략... spec:map[replicas:three]]": unrecognized type: int32
```

메시지가 길지만 끝을 보면 된다. `replicas` 에 `three` 가 들어왔는데 숫자(int32)여야 한다는 뜻이다(`web` 이 아직 없을 때 보내면 `cannot unmarshal string into Go struct field DeploymentSpec.spec.replicas of type int32` 처럼 조금 다르게 나온다).

다시 `replicas: 3` 으로 되돌린다. 이번에는 칸 이름을 틀려 본다. `replicas: 3` 을 `replica: 3`(s 를 뺌)으로 바꾸고 저장한다.

```bash
kubectl apply -f web.yaml --dry-run=server
```

```text
The request is invalid: patch: ... strict decoding error: unknown field "spec.replica"
```

칸 이름 오타도 잡는다. 확인했으면 **`replicas: 3` 으로 되돌려 둔다.** 되돌렸는지는 다시 검사해 보면 안다.

```bash
kubectl apply -f web.yaml --dry-run=server
```

```text
deployment.apps/web configured (server dry run)
```

`-o yaml` 을 붙이면 API 서버가 기본값을 채운 최종 모습까지 볼 수 있다. LimitRange 가 resources 를 넣었는지(기초 8편) 같은 것도 여기서 보인다.

## 5. 무엇이 바뀌는지 보기: `kubectl diff`

이미 돌고 있는 걸 고칠 때는 apply 전에 `diff` 를 한 번 본다. 지금 클러스터에 있는 것과 내 파일을 서버 쪽에서 합쳐 본 결과를 비교해 준다.

먼저 4장에서 되돌린 그대로(클러스터와 같은 상태) 쳐 본다.

```bash
kubectl diff -f web.yaml
```

아무것도 안 나오면 맞다. **바뀐 게 없으면 아무것도 안 나온다.** 그래서 "다른 사람이 손으로 바꿔 놓은 게 있나?"를 확인하는 데도 쓴다. 생각하지 않은 줄이 나오면 누군가 `kubectl edit` 으로 바꿔 놓은 것이다.

이번에는 `web.yaml` 에서 `replicas: 3` 을 `replicas: 5` 로, `nginx:1.27` 을 `nginx:1.28` 로 고치고 저장한 뒤 다시 친다.

```bash
kubectl diff -f web.yaml
```

```diff
-  generation: 1
+  generation: 2
-  replicas: 3
+  replicas: 5
-      - image: nginx:1.27
+      - image: nginx:1.28
```

(실제 화면에는 위아래로 줄이 더 붙어 나온다. `-` 가 지금 클러스터, `+` 가 apply 하면 바뀔 값이다.) 이대로 좋으면 `kubectl apply -f web.yaml` 하면 된다. 여기서는 apply 하지 않고 바로 정리로 넘어간다.

### 실습 정리

기본 네임스페이스로 돌아가서 `lab` 을 통째로 지우고(안의 `web` 디플로이먼트도 같이 지워진다), 만든 파일이 든 폴더도 지운다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete namespace lab
cd ~ && rm -rf ~/yaml-tip
```

```text
Context "default" modified.
namespace "lab" deleted
```

## 6. 편집기에 맡기기

VS Code 라면 Red Hat 의 **YAML 확장**에 쿠버네티스 스키마가 들어 있다. 설정에 한 줄 넣으면 자동 완성 · 칸 이름 오타 표시 · 마우스를 올리면 설명이 뜬다.

```json
// settings.json
"yaml.schemas": {
  "kubernetes": ["k8s/**/*.yaml", "*.k8s.yaml"]
}
```

모든 `*.yaml` 에 걸면 docker-compose 같은 다른 YAML 에도 쿠버네티스 오류가 떠서 귀찮다. 쿠버네티스 파일을 모아 두는 폴더에만 거는 게 낫다.

## 7. 정리

| 하고 싶은 것 | 쓸 것 |
|---|---|
| 뼈대 만들기 | `kubectl create <종류> ... --dry-run=client -o yaml` (`export do=...`) |
| 셀렉터 맞춘 서비스 | `kubectl expose -f deploy.yaml $do` |
| 파드 명령 바꾸기 | `kubectl run ... --command -- <명령>` (`--command` 없으면 args) |
| 칸 이름 · 형식 찾기 | `kubectl explain <경로> [--recursive]` |
| 돌아가는 것 복사 | `get -o json` + jq 로 uid · status 등 걷어 내기, 또는 `apply view-last-applied` |
| 올리기 전 검사 | `apply --dry-run=server` (client 는 값 검사를 거의 안 함) |
| 바뀔 것 확인 | `kubectl diff -f` |

다음 팁에서는 kubectl 자체를 손에 익히는 것들(줄임말, 자동 완성, 컨텍스트 · 네임스페이스 바꾸기)을 모아 본다.

{% include series.html %}
