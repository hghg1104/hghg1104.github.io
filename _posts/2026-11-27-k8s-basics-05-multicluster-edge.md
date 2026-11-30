---
title: "쿠버네티스 기초 5 — 여러 클러스터와 엣지 · 디바이스 노드"
date: 2026-11-27 16:50:00 +0900
categories: [쿠버네티스, 기초]
tags: [kubernetes, karmada, k3s, kubeedge, edge, multi-cluster, raspberry-pi]
toc: true
series: 쿠버네티스 기초
series_order: 5
image:
  path: /assets/img/posts/k8s-basics-03-edge.svg
  alt: 중앙 클러스터의 Karmada 가 엣지 클러스터 여러 개에 앱을 나눠 보내고, 엣지 클러스터는 KubeEdge 로 로봇 · 라즈베리파이를 노드로 붙인 구조
---

1~4편은 클러스터 **하나** 안의 이야기였다. 실제로 로봇이나 공장 장비처럼 여기저기 흩어진 장치까지 쿠버네티스로 다루려고 하면, 클러스터 하나로는 버티기 어렵다.
이번 편은 그때 쓰는 세 가지 도구를 정리한다.

- **K3s**: 작은 서버 · 라즈베리파이에도 올라가는 가벼운 쿠버네티스
- **Karmada**: 클러스터 **여러 개**를 하나처럼 다루기
- **KubeEdge**: 무선으로 붙는 장치(로봇 등)를 노드로 붙이기

![중앙 클러스터의 Karmada 가 엣지 클러스터 A · B · C 에 앱을 나눠 보내고, 엣지 클러스터는 KubeEdge 로 로봇과 라즈베리파이를 노드로 붙인다. 엣지와 디바이스 사이는 끊길 수 있는 무선이다](/assets/img/posts/k8s-basics-03-edge.svg){: w="960" h="540" }
_중앙 → 엣지 → 디바이스 3층 구조_

## 1. 왜 클러스터를 여러 개로 나누나

장치가 몇 군데에 흩어져 있다고 해 보자. 모든 장치를 큰 클러스터 하나에 넣으면 이런 문제가 생긴다.

- **멀다**: 로봇 바로 옆에서 처리해야 하는 일(장애물 감지 등)을 먼 곳의 서버에서 하면 왕복 시간이 길다
- **끊긴다**: 중앙과 현장 사이 네트워크가 끊기면, 현장의 모든 노드가 "응답 없음"이 되고 파드가 쫓겨날 수 있다
- **크다**: 노드가 많아질수록 컨트롤 플레인 하나가 감당할 일이 늘어난다

그래서 보통 **현장마다 작은 클러스터(엣지)를 두고, 중앙에서 그 클러스터들을 묶어 관리**한다.
현장 클러스터는 네트워크가 끊겨도 혼자 계속 돌고, 중앙은 "어느 현장에 무엇을 보낼지"만 정한다.

## 2. K3s — 가벼운 쿠버네티스

엣지 서버나 라즈베리파이에 일반 쿠버네티스를 올리면 컨트롤 플레인만으로도 자원을 꽤 먹는다. **K3s** 는 쿠버네티스를 작게 만든 배포판이다.

- 실행 파일 **하나**에 다 들어 있다 (API 서버 · 스케줄러 · kubelet · containerd 등)
- 기본 저장소가 etcd 대신 SQLite 라 가볍다
- ARM(라즈베리파이)에서도 잘 돈다
- 쓰는 법은 일반 쿠버네티스와 같다. `kubectl`, YAML 그대로

1편에서 설치한 게 이 K3s 다. 노드를 더 붙이는 것도 간단하다.

```bash
# 서버(컨트롤 플레인)에서 가입용 토큰 확인
sudo cat /var/lib/rancher/k3s/server/node-token

# 붙일 장치에서
curl -sfL https://get.k3s.io | K3S_URL=https://<서버주소>:6443 K3S_TOKEN=<토큰> sh -
```

## 3. Karmada — 클러스터 여러 개를 하나처럼

클러스터가 여러 개가 되면 "이 앱을 A 클러스터에 2개, B 클러스터에 1개" 같은 일을 매번 각 클러스터에 따로 `kubectl apply` 해야 한다. **Karmada** 는 이걸 중앙에서 한 번에 하게 해 준다.

### 구조

- 중앙에 **Karmada 전용 API 서버**가 따로 있다. 여기에 평소처럼 디플로이먼트 · 서비스를 `apply` 한다
- 하지만 Karmada 는 그걸 자기한테 띄우지 않는다. **정책(PropagationPolicy)** 을 보고 어느 클러스터에 보낼지 정한 뒤, 그 클러스터에 복사해 준다
- 각 엣지 클러스터는 받은 대로 4편처럼 자기 스케줄러로 노드를 고른다

즉 스케줄링이 **두 단계**가 된다.

| 단계 | 누가 | 무엇을 고르나 |
|---|---|---|
| 1단계 | Karmada 스케줄러 | 어느 **클러스터** |
| 2단계 | 각 클러스터의 스케줄러 | 그 안의 어느 **노드** |

### 정책 예

```yaml
apiVersion: policy.karmada.io/v1alpha1
kind: PropagationPolicy
metadata:
  name: my-web-policy
spec:
  resourceSelectors:                 # 어떤 리소스를
    - apiVersion: apps/v1
      kind: Deployment
      name: my-web
  placement:                         # 어디로
    clusterAffinity:
      clusterNames: [edge-a, edge-b]
    replicaScheduling:               # 개수를 클러스터에 어떻게 나눌지
      replicaSchedulingType: Divided
      replicaDivisionPreference: Weighted
      weightPreference:
        staticWeightList:
          - {targetCluster: {clusterNames: [edge-a]}, weight: 2}
          - {targetCluster: {clusterNames: [edge-b]}, weight: 1}
```

디플로이먼트 `my-web` 의 `replicas: 3` 을 edge-a 에 2개, edge-b 에 1개로 나눠 보낸다.

### 안에서 일어나는 일

```text
Deployment (Karmada API 에 apply)
   └─ PropagationPolicy 와 짝지음 → ResourceBinding (이 리소스는 어느 클러스터로)
        └─ 클러스터마다 Work (보낼 내용 묶음)
             └─ 각 클러스터에 실제 Deployment 생성
```

문제가 생기면 이 순서대로 따라가며 본다. `ResourceBinding` 에 클러스터가 비어 있으면 1단계(클러스터 고르기)에서 막힌 것이고, 클러스터는 정해졌는데 파드가 없으면 그 클러스터 안(2단계)을 본다.

> **실제로 겪은 함정**: 리소스마다 ResourceBinding 이 **따로** 만들어진다. 그래서 디플로이먼트와 그 앞의 서비스를 정책 하나에 같이 적어도, 스케줄러가 둘을 **다른 클러스터로** 보낼 수 있다. 서비스는 B 에 있는데 파드는 A 에 있는 꼴이 된다.
> 이럴 땐 정책에 `propagateDeps: true` 를 주고, 디플로이먼트가 쓰는 부속 리소스(ConfigMap · Secret · 서비스 등)가 **디플로이먼트를 따라가게** 해야 한다.
{: .prompt-warning }

## 4. KubeEdge — 무선으로 붙는 장치를 노드로

로봇은 엣지 서버와 **무선**으로 이어지고, 이동하다 보면 연결이 자주 끊긴다. 일반 쿠버네티스 노드(kubelet)는 API 서버와 계속 붙어 있다고 가정하기 때문에, 이런 장치에는 잘 안 맞는다.

**KubeEdge** 는 쿠버네티스를 엣지 장치까지 늘려 주는 도구다.

| 쪽 | 프로그램 | 하는 일 |
|---|---|---|
| 클러스터 쪽 | **cloudcore** | API 서버와 장치 사이 중계. 장치마다 연결 하나(WebSocket 등)로 주고받음 |
| 장치 쪽 | **edgecore** | kubelet 대신 돎. 받은 파드 정보를 **장치 안 작은 DB 에 저장**해 둠 |

핵심은 **끊겨도 버티기(오프라인 자율)** 다.

- 연결이 끊겨도 edgecore 가 저장해 둔 정보로 파드를 계속 돌리고, 죽으면 다시 띄운다
- 다시 연결되면 그동안의 상태를 맞춘다
- 장치 쪽에서 보면 쿠버네티스 노드 하나로 보여서, 4편의 `nodeSelector` · `taint` 를 그대로 쓴다

### 장치 노드에서 조심할 것

- **서비스 이름 · ClusterIP 가 기본으로는 안 된다**: 장치에는 일반 노드처럼 kube-proxy · 클러스터 DNS 가 붙지 않는다. 장치 안 파드에서 `http://my-web` 처럼 부르면 실패한다. 별도 구성요소(EdgeMesh 등)를 쓰거나, 파드 IP · 호스트 네트워크로 부른다
- **아무 파드나 오면 곤란하다**: 장치는 작고 배터리로 돈다. 장치 노드에 taint 를 걸고, 그 장치용 파드에만 toleration 과 nodeSelector 를 준다 (4편)
- **상태가 늦게 보인다**: 무선 너머라 파드 상태 · 로그가 늦게 올라오거나 `kubectl logs` 가 안 될 수 있다. 장치에서 직접 보는 방법도 알아 둔다

## 5. 정리: 세 층에서 누가 무엇을 하나

| 층 | 도구 | 하는 일 |
|---|---|---|
| 중앙 | Karmada | 앱을 **어느 클러스터**에 보낼지, 몇 개씩 나눌지 |
| 엣지 | K3s (+ cloudcore) | 클러스터 안 **어느 노드**에 둘지, 끊겨도 현장 혼자 돌기 |
| 디바이스 | KubeEdge edgecore | 무선 너머 장치에서 파드 실행, 끊겨도 버티기 |

- 클러스터를 나누는 이유는 **거리 · 끊김 · 규모**
- 스케줄링이 "클러스터 고르기 → 노드 고르기" 두 단계가 된다. 막히면 단계별로 본다
- Karmada 에서는 리소스마다 따로 배치된다. 같이 가야 하는 것은 **따라가게** 묶는다
- 장치 노드에서는 서비스 이름이 안 될 수 있고, taint · toleration 으로 장치를 지킨다

쿠버네티스 기초 시리즈는 여기까지다. 다음에는 이 구조 위에서 **실시간 작업의 마감을 지키게** 하는 이야기(실행 우선순위, 장애를 일부러 넣어 측정하기)를 써 볼 생각이다.

{% include series.html %}
