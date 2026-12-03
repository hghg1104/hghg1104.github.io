---
title: "쿠버네티스 실습 1 — 롤링 업데이트 · 롤백, 잡 · 크론잡 직접 돌려 보기"
date: 2026-11-30 10:00:00 +0900
categories: [쿠버네티스, 실습]
tags: [kubernetes, k3s, deployment, rollout, rollback, job, cronjob, kubectl]
toc: true
series: 쿠버네티스 실습
series_order: 1
image:
  path: /assets/img/posts/k8s-lab-rollout.svg
  alt: maxSurge 1, maxUnavailable 0 인 롤링 업데이트가 한 개씩 새 판으로 바뀌는 과정과, 새 이미지가 안 받아질 때 옛 파드 3개가 그대로 남는 모습
---

[기초 4편]({% post_url 2026-11-30-k8s-basics-workloads %})에서 디플로이먼트 · 잡 · 크론잡을 글로 정리했다. 이번에는 실제 클러스터에서 손으로 돌려 본다.
글로 읽을 때는 당연해 보였는데, 직접 해 보니 **롤백하면 기록 번호가 바뀌고**, **손으로 돌린 잡이 몇 분 뒤 사라지는** 일이 있었다. 그런 것 위주로 적는다.

## 0. 준비

- 쿠버네티스 1.32 (K3s), 노드 1대. [기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})의 K3s 설치 그대로면 된다. 명령은 1편 ②처럼 sudo 없이 `kubectl` 이 되는 상태를 기준으로 쓴다
- 아래 YAML 은 각각 적힌 파일 이름(`web.yaml`, `count.yaml` …)으로 저장해 두고 쓴다
- 다른 것과 섞이지 않게 **실습용 네임스페이스**를 하나 만들고, 끝나면 통째로 지운다

```bash
kubectl create ns lab
kubectl config set-context --current --namespace=lab   # 이후 명령은 -n lab 생략
```

> 같이 쓰는 클러스터라면 네임스페이스를 따로 쓰고, 파드마다 `resources.requests` 를 작게 적어 둔다. 실습 파드가 남의 자원을 잡아먹지 않게 하려는 것이다. 아래 예는 모두 작게 잡았다.
{: .prompt-info }

## 1. 롤링 업데이트

### 1-1. 디플로이먼트 띄우기

`web.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels: {app: web}
  strategy:
    type: RollingUpdate
    rollingUpdate: {maxSurge: 1, maxUnavailable: 0}   # 하나 더 띄우고, 하나도 모자라지 않게
  template:
    metadata:
      labels: {app: web}
    spec:
      containers:
        - name: web
          image: nginx:1.26
          resources:
            requests: {cpu: 50m, memory: 32Mi}
          readinessProbe:                # 이게 있어야 "준비됨"을 제대로 판단한다
            httpGet: {path: /, port: 80}
            periodSeconds: 2
```

```bash
kubectl apply -f web.yaml
kubectl rollout status deploy/web
kubectl annotate deploy/web kubernetes.io/change-cause="nginx 1.26 first"
```

`change-cause` 는 롤아웃 기록에 남길 메모다. 예전에는 `kubectl ... --record` 를 썼는데, 이 옵션은 없어지는 중이라 직접 주석(annotation)을 단다.

### 1-2. 이미지 바꾸기

```bash
kubectl set image deploy/web web=nginx:1.27
kubectl annotate deploy/web kubernetes.io/change-cause="nginx 1.27" --overwrite
kubectl rollout status deploy/web
```

```text
Waiting for deployment "web" rollout to finish: 1 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 2 out of 3 new replicas have been updated...
Waiting for deployment "web" rollout to finish: 1 old replicas are pending termination...
deployment "web" successfully rolled out
```

![위: 시작할 때 1.26 파드 3개. 1.27 파드를 하나 더 띄우고, 준비되면 1.26 하나를 내리는 것을 되풀이해 1.27 파드 3개가 된다. 아래: 새 이미지 태그가 없으면 새 파드 하나가 ImagePullBackOff 로 멈추고, 옛 파드 3개는 그대로 일한다](/assets/img/posts/k8s-lab-rollout.svg){: w="960" h="480" }
_maxSurge 1 · maxUnavailable 0: 하나 더 띄우고 → 준비되면 → 하나 내리기_

레플리카셋을 보면 새것이 하나 생기고, 옛것은 **지워지지 않고 0개로** 남아 있다.

```bash
kubectl get rs
# NAME             DESIRED   CURRENT   READY
# web-55bfdf8c67   0         0         0      ← 1.26 (옛 판)
# web-8d4b546cb    3         3         3      ← 1.27 (새 판)
```

## 2. 잘못된 이미지를 넣으면

이번에는 없는 태그를 일부러 넣는다.

```bash
kubectl set image deploy/web web=nginx:9.99-nope
kubectl annotate deploy/web kubernetes.io/change-cause="typo tag" --overwrite
```

25초쯤 뒤:

```bash
kubectl get deploy web
# NAME   READY   UP-TO-DATE   AVAILABLE
# web    3/3     1            3            ← 3개 다 일하는 중
kubectl get pod
# NAME                   READY   STATUS             RESTARTS
# web-54f98cd86d-c82z7   0/1     ImagePullBackOff   0        ← 새 판 1개만 멈춤
# web-8d4b546cb-bh4td    1/1     Running            0
# web-8d4b546cb-nmq82    1/1     Running            0
# web-8d4b546cb-xxxwv    1/1     Running            0
```

`maxUnavailable: 0` 이라 새 파드가 Ready 가 되기 전에는 옛 파드를 하나도 안 내린다. 그래서 **업데이트는 멈췄지만 서비스는 멀쩡하다.** 이게 롤링 업데이트 설정을 신경 써서 적는 이유다.

알아 둘 점:

- `kubectl rollout status` 는 끝날 때까지 기다린다. 스크립트 · CI 에서는 꼭 `--timeout=` 을 준다. 시간 안에 안 끝나면 `exit 1` 로 나와서 실패를 알 수 있다
- 쿠버네티스는 **알아서 되돌리지 않는다.** 10분(`progressDeadlineSeconds` 기본값)이 지나면 디플로이먼트 상태에 `ProgressDeadlineExceeded` 가 찍힐 뿐, 되돌리는 건 사람(또는 CI)의 몫이다

## 3. 롤백, 그리고 바뀌는 기록 번호

```bash
kubectl rollout history deploy/web
# REVISION  CHANGE-CAUSE
# 1         nginx 1.26 first
# 2         nginx 1.27
# 3         typo tag

kubectl rollout undo deploy/web        # 바로 앞 판으로
kubectl rollout history deploy/web
# REVISION  CHANGE-CAUSE
# 1         nginx 1.26 first
# 3         typo tag
# 4         nginx 1.27                 ← 2번이 사라지고 4번이 생겼다
```

롤백은 "예전 판으로 시계를 돌리는 것"이 아니다. **예전 판의 틀을 꺼내 새 판으로 다시 내보내는 것**이다. 그래서 2번 레플리카셋이 다시 쓰이면서 번호가 4번으로 올라간다. 이번에는 새 이미지를 받을 필요가 없으니(그 레플리카셋 파드 틀 그대로라) 아주 빨리 끝난다.

특정 번호로도 돌아갈 수 있다.

```bash
kubectl rollout undo deploy/web --to-revision=1
kubectl rollout history deploy/web
# REVISION  CHANGE-CAUSE
# 3         typo tag
# 4         nginx 1.27
# 5         nginx 1.26 first           ← 1번도 5번으로 올라옴
```

> 그래서 "3번으로 되돌려"처럼 **번호를 기억해 두고 쓰면 위험하다.** 롤백 한 번에 번호가 바뀐다. 되돌리기 전에 꼭 `rollout history` 를 다시 보고, 자세한 틀은 `kubectl rollout history deploy/web --revision=4` 로 확인한다.
{: .prompt-warning }

정리:

```bash
kubectl delete deploy web
```

## 4. 잡: 나눠서 돌리기, 실패하면 다시 하기

### 4-1. 6번을 2개씩

`count.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: count
spec:
  completions: 6
  parallelism: 2
  backoffLimit: 2
  ttlSecondsAfterFinished: 600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: work
          image: busybox:1.36
          command: ["sh", "-c", "echo start $(hostname); sleep 3; echo done"]
          resources:
            requests: {cpu: 10m, memory: 8Mi}
```

```bash
kubectl apply -f count.yaml
kubectl wait --for=condition=complete job/count --timeout=90s
kubectl get pod -l job-name=count
# NAME          READY   STATUS      AGE
# count-j88n4   0/1     Completed   22s   ← 첫 2개
# count-mq5lf   0/1     Completed   22s
# count-sxtzb   0/1     Completed   12s   ← 다음 2개
# count-zfbmq   0/1     Completed   12s
# count-j25fs   0/1     Completed   6s    ← 마지막 2개
# count-lqgfx   0/1     Completed   6s
```

`AGE` 가 2개씩 묶여 있어서 2개씩 세 번 돌았다는 걸 볼 수 있다. 잡이 만든 파드에는 `job-name=<잡 이름>` 라벨이 자동으로 붙어서, 이걸로 골라 본다.

`kubectl logs job/count` 는 파드 하나의 로그만 보여 준다(`Found 6 pods, using pod/...`). 다 보려면 라벨로 본다.

```bash
kubectl logs -l job-name=count --prefix
```

### 4-2. 늘 실패하는 잡

무조건 `exit 1` 로 끝나는 잡이다.

`fail.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: fail
spec:
  backoffLimit: 2            # 실패하면 2번까지 다시
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: work
          image: busybox:1.36
          command: ["sh", "-c", "echo trying; exit 1"]
          resources:
            requests: {cpu: 10m, memory: 8Mi}
```

```bash
kubectl apply -f fail.yaml
kubectl wait --for=condition=failed job/fail --timeout=120s    # 실패로 끝날 때까지 기다림 (30초쯤)
kubectl describe job fail | sed -n '/Events/,$p'
```

```text
job.batch/fail created
job.batch/fail condition met
Events:
  Type     Reason                Age   From            Message
  ----     ------                ----  ----            -------
  Normal   SuccessfulCreate      33s   job-controller  Created pod: fail-z7kb2
  Normal   SuccessfulCreate      23s   job-controller  Created pod: fail-lml4r
  Normal   SuccessfulCreate      3s    job-controller  Created pod: fail-cxzmp
  Warning  BackoffLimitExceeded  0s    job-controller  Job has reached the specified backoff limit
```

파드 이름 끝 5글자는 매번 다르다.

```bash
kubectl get pod -l job-name=fail
kubectl logs -l job-name=fail --prefix
```

```text
NAME         READY   STATUS   RESTARTS   AGE
fail-cxzmp   0/1     Error    0          3s
fail-lml4r   0/1     Error    0          23s
fail-z7kb2   0/1     Error    0          33s
[pod/fail-cxzmp/work] trying
[pod/fail-lml4r/work] trying
[pod/fail-z7kb2/work] trying
```

- 처음 1번 + 다시 2번(`backoffLimit: 2`) = 파드 3개를 만들고 실패로 끝났다
- 만든 시각을 보면 간격이 **약 10초 → 20초** 로 늘어난다. 다시 할수록 더 오래 기다린다
- `restartPolicy: Never` 라 실패한 파드 3개가 `Error` 로 남아 있어서 각각 `kubectl logs` 로 볼 수 있다. `OnFailure` 였다면 파드 하나 안에서 컨테이너만 다시 떴을 것이다

```bash
kubectl delete job count fail
```

## 5. 크론잡: 손으로 돌린 잡이 사라졌다

### 5-1. 매분 도는 크론잡

`tick.yaml`:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: tick
spec:
  schedule: "*/1 * * * *"
  timeZone: "Asia/Seoul"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: tick
              image: busybox:1.36
              command: ["sh", "-c", "date; echo tick"]
              resources:
                requests: {cpu: 10m, memory: 8Mi}
```

만들고 나서, 다음 분까지 기다리기 싫어서 바로 한 번 손으로 돌렸다.

```bash
kubectl apply -f tick.yaml
kubectl create job tick-now --from=cronjob/tick
```

### 5-2. 2분 반 뒤

2분 반쯤 기다렸다가 잡 목록을 본다.

```bash
kubectl get job
# NAME            STATUS     COMPLETIONS   AGE
# tick-29933387   Complete   1/1           103s
# tick-29933388   Complete   1/1           43s
kubectl logs job/tick-now
# error: ... jobs.batch "tick-now" not found
```

손으로 만든 `tick-now` 가 없어졌다. 원인은 주인 표시였다.

확인하려고 `tick-now` 를 다시 만들고 주인을 본다.

```bash
kubectl create job tick-now --from=cronjob/tick
kubectl get job tick-now -o jsonpath='{.metadata.ownerReferences[0].kind}/{.metadata.ownerReferences[0].name}{"\n"}'
# CronJob/tick
```

`--from=cronjob/...` 로 만든 잡은 **그 크론잡이 주인**으로 적힌다. 그래서 크론잡이 "성공한 잡은 2개까지만" 규칙(`successfulJobsHistoryLimit: 2`)을 지킬 때, 손으로 만든 잡도 **오래된 기록으로 쳐서 같이 지운다.** 매분 도는 크론잡이라 2분 만에 밀려났다.

> 손으로 돌린 결과를 남겨 두고 싶으면, 끝나자마자 `kubectl logs job/tick-now` 로 받아 두거나 이 실습처럼 기록 개수를 넉넉히 둔다. 운영 중인 크론잡을 손으로 돌릴 때도 이 동작을 알고 있어야 "방금 돌린 잡이 어디 갔지?" 하고 헤매지 않는다.
{: .prompt-warning }

잡 이름 뒤 숫자(`29933388`)는 **원래 돌기로 한 시각**을 분 단위 숫자로 적은 것이다. 같은 시각 잡이 두 번 생기지 않게 하려는 장치다.

### 5-3. 시계는 여전히 UTC

다시 만든 `tick-now` 도 2분쯤 지나면 또 지워진다. 5-2 의 명령을 친 뒤 **바로** 로그를 본다. 이미 지워졌다면 `kubectl create job tick-now --from=cronjob/tick` 를 한 번 더 치고 10초쯤 뒤에 본다.

```bash
kubectl logs job/tick-now
# Mon Nov 30 01:48:51 UTC 2026
# tick
```

`timeZone: Asia/Seoul` 을 줬는데 컨테이너 안 `date` 는 UTC 로 찍힌다. `timeZone` 은 **언제 돌릴지 계산할 때만** 쓰이고, 컨테이너 시계에는 영향이 없다. 컨테이너 안에서도 한국 시간이 필요하면 컨테이너에 `TZ=Asia/Seoul` 환경 변수를 따로 준다(이미지에 시간대 자료가 있어야 한다).

### 5-4. 멈추기와 정리

```bash
kubectl patch cronjob tick -p '{"spec":{"suspend":true}}'   # 지우지 않고 멈춤
kubectl get cronjob tick
# NAME   SCHEDULE      TIMEZONE     SUSPEND   ACTIVE
# tick   */1 * * * *   Asia/Seoul   True      0
```

실습이 다 끝나면 네임스페이스째 지운다. 안에 만든 것(잡 · 크론잡과 그 파드들)이 한꺼번에 지워진다.

```bash
kubectl config set-context --current --namespace=default
kubectl delete ns lab
```

## 6. 이번 실습에서 얻은 것

| 해 본 것 | 알게 된 것 |
|---|---|
| 롤링 업데이트 | 옛 레플리카셋은 0개로 남는다. 이게 롤백 재료다 |
| 잘못된 이미지 | `maxUnavailable: 0` 이면 업데이트만 멈추고 서비스는 안 끊긴다. 되돌리는 건 사람 몫이다 |
| 롤백 | 예전 틀을 **새 번호로** 다시 내보낸다. 번호를 외워 두고 쓰지 않는다 |
| 잡 | `parallelism` 만큼 묶여 돈다. 실패하면 10초 → 20초 … 기다렸다 다시 한다 |
| 크론잡 | 손으로 돌린 잡도 크론잡 소유라 기록 개수 규칙에 걸려 지워진다. `timeZone` 은 컨테이너 시계를 안 바꾼다 |

{% include series.html %}
