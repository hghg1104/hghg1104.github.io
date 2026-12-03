---
title: "쿠버네티스 기초 10 — CRD 와 오퍼레이터: 쿠버네티스를 늘리는 법"
date: 2026-12-03 09:40:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, crd, operator, controller, reconcile, finalizer, ownerreferences, status-subresource]
toc: true
series: 쿠버네티스 기초
series_order: 10
image:
  path: /assets/img/posts/k8s-basics-crd-operator.svg
  alt: CRD 로 Greeting 이라는 새 종류를 API 서버에 등록하고, 컨트롤러가 Greeting 을 지켜보다가 컨피그맵을 만들고 status 를 적는다. 지울 때는 파이널라이저가 뒷정리를 기다리게 하고, 컨피그맵은 주인 관계를 따라 같이 지워진다
---

2편에서 쿠버네티스의 핵심은 "**API 서버에 원하는 상태를 적고, 컨트롤러가 그걸 보고 실제를 맞춘다**"라고 했다. 디플로이먼트도, 잡도, 서비스도 다 이 모양이다.
그렇다면 내가 원하는 **새 종류**도 이렇게 만들 수 있지 않을까? 그게 CRD 와 오퍼레이터다. 이번 편은 `Greeting` 이라는 장난감 리소스를 등록하고, 셸 스크립트 60줄로 컨트롤러를 만들어 실제로 돌려 본다. K3s 1.32 클러스터에서 해 본 결과다.

![사용자가 Greeting 을 apply 하면 API 서버가 CRD 의 스키마로 검사해 저장하고, 컨트롤러가 지켜보다가 컨피그맵을 만들고 status 를 적는다. 지울 때는 파이널라이저 때문에 컨트롤러가 뒷정리를 끝낼 때까지 남아 있다](/assets/img/posts/k8s-basics-crd-operator.svg){: w="960" h="500" }
_CRD 는 "이런 종류가 있다"는 등록, 컨트롤러는 그걸 보고 일하는 프로그램_

## 1. 두 조각: CRD 와 컨트롤러

- **CRD(CustomResourceDefinition)**: API 서버에 "이런 종류의 객체가 있다"고 등록하는 것. 등록하면 kubectl 로 만들고 · 보고 · 지울 수 있고 etcd 에 저장된다. **그게 다다.** 저장만 되고 아무 일도 안 일어난다
- **컨트롤러**: 그 객체를 지켜보다가, 적힌 대로 실제를 맞추는 프로그램. 보통 클러스터 안에 파드로 띄운다

이 둘을 합쳐 특정 소프트웨어의 운영 지식(설치 · 백업 · 장애 복구 · 업그레이드)을 코드로 담은 것을 **오퍼레이터**라고 부른다. 예를 들어:

- cert-manager: `Certificate` 를 적으면 인증서를 받아 시크릿에 넣고, 만료 전에 갱신한다
- Prometheus Operator: `ServiceMonitor` 를 적으면 수집 대상을 설정에 넣는다
- Karmada: `PropagationPolicy` 를 적으면 리소스를 여러 클러스터에 나눠 보낸다(11편)

클러스터에 지금 어떤 CRD 가 있는지는 `kubectl get crd` 로 본다.

## 2. CRD 등록하기

등록 전에는 당연히 모른다.

```text
$ kubectl get greetings
error: the server doesn't have a resource type "greetings"
```

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: greetings.blog.example.com       # <복수형>.<그룹> 이어야 한다
spec:
  group: blog.example.com
  scope: Namespaced                      # 네임스페이스 안에 사는 리소스
  names: {plural: greetings, singular: greeting, kind: Greeting, shortNames: [gr]}
  versions:
  - name: v1
    served: true
    storage: true
    subresources: {status: {}}           # 4장
    additionalPrinterColumns:            # kubectl get 에 보일 칸
    - {name: To,    type: string,  jsonPath: .spec.to}
    - {name: Times, type: integer, jsonPath: .spec.times}
    - {name: Ready, type: string,  jsonPath: .status.ready}
    - {name: Age,   type: date,    jsonPath: .metadata.creationTimestamp}
    schema:
      openAPIV3Schema:                   # 3장
        type: object
        properties:
          spec:
            type: object
            required: [to]
            properties:
              to:    {type: string}
              times: {type: integer, minimum: 1, maximum: 5, default: 1}
          status:
            type: object
            properties:
              ready: {type: string}
              observedGeneration: {type: integer}
```

```text
$ kubectl api-resources --api-group=blog.example.com
NAME        SHORTNAMES   APIVERSION            NAMESPACED   KIND
greetings   gr           blog.example.com/v1   true         Greeting
```

이제 디플로이먼트처럼 다룰 수 있다.

```yaml
apiVersion: blog.example.com/v1
kind: Greeting
metadata: {name: hello}
spec: {to: world}
```

```text
$ kubectl get gr
NAME    TO      TIMES   READY   AGE
hello   world   1               0s
```

`times` 를 안 적었는데 1 이 들어가 있다. 스키마의 `default: 1` 을 API 서버가 저장할 때 채워 넣은 것이다. `READY` 는 아직 비어 있다. 아무도 일을 안 하고 있으니까.

## 3. 스키마가 잘못된 값을 막아 준다

스키마는 장식이 아니다. API 서버가 저장하기 전에 검사한다. 컨트롤러가 이상한 값을 받을 일이 줄어든다.

```text
# spec: {times: 9}
The Greeting "bad" is invalid:
* spec.times: Invalid value: 9: spec.times in body should be less than or equal to 5
* spec.to: Required value
```

```text
# spec: {to: world, color: red}
Error from server (BadRequest): ... strict decoding error: unknown field "spec.color"
```

스키마에 없는 칸은 kubectl 이 기본으로 오류를 낸다(서버 쪽 필드 검사). 검사를 끄고 보내더라도 API 서버는 모르는 칸을 **잘라 내고** 저장한다(pruning). 그래서 오타 난 칸이 조용히 사라지는 일이 생긴다. 스키마를 꼼꼼히 적어 두는 게 쓰는 사람에게도 친절하다.

## 4. spec 은 사람이, status 는 컨트롤러가

2편에서 본 spec · status 나누기가 CRD 에도 그대로 있다. `subresources: {status: {}}` 를 켜면 둘의 쓰는 길이 갈린다.

```text
$ kubectl patch gr hello --type=merge -p '{"status":{"ready":"yes"}}'
greeting.blog.example.com/hello patched (no change)     ← 본체로 status 를 쓰면 무시된다

$ kubectl patch gr hello --subresource=status --type=merge -p '{"status":{"ready":"yes"}}'
greeting.blog.example.com/hello patched                 ← /status 로 써야 들어간다
```

그리고 `generation` 은 **spec 이 바뀔 때만** 올라간다. status 를 고쳤을 땐 1 그대로였고, `spec.times` 를 바꾸자 2 가 됐다.

왜 이렇게 나눌까?

- 사용자는 spec 만, 컨트롤러는 status 만 쓰게 RBAC 을 따로 줄 수 있다(`greetings` 와 `greetings/status`, 9편)
- 컨트롤러가 status 를 적을 때마다 generation 이 올라가면 "spec 이 바뀌었나?"를 구분할 수 없다. 컨트롤러는 처리한 generation 을 `status.observedGeneration` 에 적고, `generation` 과 같으면 "다 따라잡았다"는 뜻이 된다

## 5. 컨트롤러를 직접 만들어 보기

Greeting 하나마다 `greet-<이름>` 컨피그맵을 만들고, 안에 `"hello <to>! "` 를 `times` 번 적는 컨트롤러다. 쓸모는 없지만 진짜 오퍼레이터가 하는 일의 뼈대가 다 들어 있다.

```bash
#!/bin/bash
# 아주 작은 Greeting 컨트롤러: 2초마다 "원하는 상태"와 "실제"를 맞춘다
NS=blog-lab
FIN=blog.example.com/cleanup
while true; do
  for name in $(kubectl -n $NS get greetings -o jsonpath='{.items[*].metadata.name}'); do
    gr=$(kubectl -n $NS get greeting $name -o json) || continue
    uid=$(echo "$gr" | jq -r .metadata.uid)
    gen=$(echo "$gr" | jq -r .metadata.generation)

    # 1) 지우는 중이면: 뒷정리 → 파이널라이저 떼기
    if [ "$(echo "$gr" | jq -r '.metadata.deletionTimestamp // empty')" != "" ]; then
      echo "$(date +%T) $name: 지우는 중 → 뒷정리 후 파이널라이저 뗌"
      kubectl -n $NS patch greeting $name --type=json \
        -p '[{"op":"remove","path":"/metadata/finalizers"}]' >/dev/null
      continue
    fi

    # 2) 파이널라이저 붙이기 (6장)
    if ! echo "$gr" | jq -e --arg f $FIN '.metadata.finalizers // [] | index($f)' >/dev/null; then
      kubectl -n $NS patch greeting $name --type=merge \
        -p "{\"metadata\":{\"finalizers\":[\"$FIN\"]}}" >/dev/null
    fi

    # 3) 원하는 컨피그맵을 계산하고, 다르면 맞춘다 (주인 = 이 Greeting)
    to=$(echo "$gr" | jq -r .spec.to); times=$(echo "$gr" | jq -r .spec.times)
    msg=$(for i in $(seq $times); do printf "hello %s! " "$to"; done)
    have=$(kubectl -n $NS get cm greet-$name -o jsonpath='{.data.message}' 2>/dev/null)
    if [ "$have" != "$msg" ]; then
      jq -n --arg n greet-$name --arg m "$msg" --arg uid $uid --arg g $name '{
        apiVersion:"v1", kind:"ConfigMap",
        metadata:{name:$n, ownerReferences:[{apiVersion:"blog.example.com/v1", kind:"Greeting",
                  name:$g, uid:$uid, controller:true, blockOwnerDeletion:true}]},
        data:{message:$m}}' | kubectl -n $NS apply -f - >/dev/null
      echo "$(date +%T) $name: 컨피그맵 맞춤 (\"$msg\")"
    fi

    # 4) 결과를 status 에 적는다
    kubectl -n $NS patch greeting $name --subresource=status --type=merge \
      -p "{\"status\":{\"ready\":\"yes\",\"observedGeneration\":$gen}}" >/dev/null 2>&1
  done
  sleep 2
done
```

핵심은 3)이다. "**무엇을 했는지**"가 아니라 "**지금 어때야 하는지**"를 매번 계산하고, 실제와 다르면 맞춘다. 이걸 **조정(reconcile)** 이라고 한다. 몇 번을 돌려도 결과가 같다.

### 돌려 보면

컨트롤러를 켜자 몇 초 만에 컨피그맵이 생기고 `READY` 가 찼다.

```text
$ kubectl get gr
NAME    TO      TIMES   READY   AGE
hello   world   2       yes     31s

$ kubectl get cm greet-hello -o jsonpath='{.data.message}'
hello world! hello world!

finalizers=["blog.example.com/cleanup"]  gen=2  observed=2
```

**spec 을 바꾸면** 따라온다.

```text
$ kubectl patch gr hello --type=merge -p '{"spec":{"times":3,"to":"pod"}}'
→ hello pod! hello pod! hello pod!
```

**컨피그맵을 손으로 지우면** 다시 생긴다. 컨트롤러는 "누가 지웠다"를 알 필요가 없다. 다음 바퀴에 "있어야 할 게 없다"만 보면 된다.

```text
$ kubectl delete cm greet-hello
$ kubectl get cm greet-hello        # 4초 뒤
NAME          DATA   AGE
greet-hello   1      3s
```

컨트롤러 로그:

```text
10:46:52 hello: 컨피그맵 맞춤 ("hello world! hello world! ")
10:46:59 hello: 컨피그맵 맞춤 ("hello pod! hello pod! hello pod! ")     ← spec 바꿈
10:47:02 hello: 컨피그맵 맞춤 ("hello pod! hello pod! hello pod! ")     ← 손으로 지운 걸 되살림
10:47:11 hello: 지우는 중 → 뒷정리 후 파이널라이저 뗌                    ← 6장
```

## 6. 지울 때: 파이널라이저와 주인 관계

컨트롤러가 클러스터 **바깥**에 뭔가를 만들었다면(클라우드 디스크, DNS 레코드, 다른 클러스터의 리소스) 객체가 지워질 때 그것도 치워야 한다. 그런데 객체가 그냥 사라져 버리면 컨트롤러는 치울 기회가 없다. 그래서 **파이널라이저**가 있다.

- `metadata.finalizers` 에 값이 하나라도 있으면, `kubectl delete` 를 해도 바로 지워지지 않는다. `deletionTimestamp` 만 찍힌다
- 컨트롤러가 그걸 보고 뒷정리를 한 뒤 파이널라이저를 떼면, 그때 진짜로 지워진다

일부러 **컨트롤러를 끈 채로** 지워 봤다.

```text
$ kubectl delete gr hello --wait=false
greeting.blog.example.com "hello" deleted        ← 이렇게 나오지만

$ kubectl get gr hello -o jsonpath='{.metadata.deletionTimestamp} {.metadata.finalizers}'
2026-12-03T01:47:06Z ["blog.example.com/cleanup"]   ← 아직 있다

$ kubectl get gr,cm
greeting.blog.example.com/hello   pod   3   yes   46s
configmap/greet-hello             1         9s
```

컨트롤러를 다시 켜자 6초 만에 둘 다 사라졌다.

```text
$ kubectl get gr,cm
configmap/kube-root-ca.crt   1      3m29s
```

- Greeting 은 컨트롤러가 파이널라이저를 떼서 지워졌다
- 컨피그맵은 컨트롤러가 지운 게 아니다. `ownerReferences` 로 주인을 Greeting 으로 적어 뒀기 때문에, 주인이 사라지자 **가비지 컬렉터가 따라 지웠다**(2편의 주인 관계와 같다). 클러스터 안의 것은 주인 관계로, 바깥의 것은 파이널라이저로 치운다고 생각하면 된다

> **컨트롤러가 없는데 파이널라이저만 남으면 영원히 안 지워진다.** 오퍼레이터를 먼저 지우고 그 CR 을 지우려 할 때, 네임스페이스가 `Terminating` 에서 안 끝날 때 흔히 보는 원인이다. 파이널라이저를 손으로 떼면(`kubectl patch ... -p '{"metadata":{"finalizers":null}}'`) 지워지지만, 그 뒷정리(바깥 자원)는 안 된 채로 남는다는 걸 알고 해야 한다.
{: .prompt-warning }

## 7. 진짜 오퍼레이터는 이렇게 다르다

셸 컨트롤러는 원리를 보려고 만든 것이고, 실제로는 이렇게 만든다.

| 셸 장난감 | 실제 컨트롤러 |
|---|---|
| 2초마다 전부 다시 읽음(polling) | **watch** 로 바뀐 것만 받고, 메모리 캐시(informer)에서 읽는다. API 서버 부담이 훨씬 적다 |
| 차례로 하나씩 | 작업 큐에 넣고 여러 개를 나눠 처리, 실패하면 점점 늦게 다시 시도 |
| 내 kubeconfig(관리자)로 돎 | 파드로 띄우고, 필요한 권한만 준 ServiceAccount 로 돈다(9편) |
| 하나만 띄움 | 여러 개 띄우고 **리더 선출**로 하나만 일하게 한다 |

이걸 다 직접 짜지 않도록 Go 의 **controller-runtime**, 그 위의 **Kubebuilder** · **Operator SDK** 가 있다. 타입을 Go 구조체로 적으면 CRD YAML · RBAC · 뼈대 코드를 만들어 주고, 개발자는 `Reconcile()` 함수 하나만 채우면 된다. 하는 일은 위 셸 스크립트의 1)~4)와 똑같다.

### CRD 를 쓸 때 조심할 것

- **CRD 를 지우면 그 종류의 객체가 클러스터 전체에서 다 지워진다.** 네임스페이스 하나에서 쓰던 것도 예외가 없다. 오퍼레이터를 지울 때 CRD 까지 지우는 설치 스크립트가 있으니 확인한다
- CRD 는 클러스터 전체에 하나다. 버전이 다른 같은 오퍼레이터를 네임스페이스별로 따로 쓰기 어렵다
- 스키마를 바꾸는 건 API 를 바꾸는 일이다. 버전을 올릴 때는 `v1alpha1` → `v1` 처럼 버전을 나누고, 저장 버전 · 변환(conversion webhook)을 생각해야 한다
- 무엇이든 CRD 로 만들 필요는 없다. 단순한 설정이면 컨피그맵으로 충분하다. **"이걸 보고 계속 맞춰 줄 컨트롤러가 필요한가"** 가 기준이다

## 8. 정리

- **CRD** 는 새 종류를 API 서버에 등록할 뿐이다. 일은 **컨트롤러**가 한다. 둘을 합쳐 운영 지식을 담은 게 오퍼레이터
- 스키마로 기본값 · 필수 · 범위를 API 서버에서 검사한다. 모르는 칸은 잘려 나간다
- status 서브리소스를 켜면 spec(사람) 과 status(컨트롤러)의 쓰는 길이 갈리고, `generation` 은 spec 이 바뀔 때만 오른다
- 컨트롤러는 "무엇을 했나"가 아니라 "**지금 어때야 하나**"를 매번 계산한다(reconcile). 그래서 손으로 지워도 되살아난다
- 지울 때 클러스터 안의 것은 **ownerReferences**, 바깥의 것은 **파이널라이저**로 치운다. 컨트롤러 없이 남은 파이널라이저는 영원히 안 지워진다
- 실제로는 watch · 캐시 · 작업 큐를 쓰는 controller-runtime(Kubebuilder · Operator SDK)으로 만든다

여기까지가 클러스터 **하나** 안의 이야기다. 마지막 11편에서는 클러스터 여러 개와 엣지 장치로 넓혀 본다. 거기 나오는 Karmada · KubeEdge 도 결국 이번 편의 CRD 와 컨트롤러로 만들어져 있다.

{% include series.html %}
