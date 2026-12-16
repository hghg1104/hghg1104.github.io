---
title: "쿠버네티스 최신 동향 — 2026.12.15"
date: 2026-12-15 08:00:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-15-trends-kubernetes/
tags: [최신 동향, kubernetes, gateway-api, ingress, nginx, inference]
---

지난 이틀(12.13 ~ 12.15) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 한 꼭지다.

> 한 줄 요약: 인그레스(Ingress)에서 **Gateway API** 로 옮겨 가는 흐름을 NGINX 쪽에서 정리한 CNCF 글이 나왔다. 이름이 비슷한 NGINX 프로젝트 셋 중 **은퇴한 것은 커뮤니티의 ingress-nginx 하나**라는 점, Gateway API 가 **역할(플랫폼 팀 · 앱 팀)을 나눠** 적게 만든 구조, 그리고 같은 입구로 **LLM 추론 요청**까지 나눠 보내는 Inference Extension 이 핵심이다.
{: .prompt-info }

## 1. 인그레스 다음은 Gateway API — 무엇이 남고 무엇이 바뀌나

**왜 볼 만한가**: [기초 6편 네트워크]({% post_url 2026-11-30-k8s-basics-network %}#4-밖에서-들어오기)에서 인그레스를 다루고 끝에 "다음 판인 Gateway API 도 나와 있다"고만 적어 두었다. 이 글은 그 다음 판으로 옮길 때 실제로 무엇이 달라지는지를 예제 YAML 과 함께 보여 준다. NGINX 회사(F5) 쪽 사람이 쓴 글이라 자기 제품(NGINX Gateway Fabric) 이야기가 섞여 있는데, 아래에서는 **어느 구현에서나 통하는 Gateway API 부분**만 추렸다.

### 먼저 이름 정리: NGINX 프로젝트가 셋이다

| 프로젝트 | 저장소 | 만드는 곳 | 쓰는 API | 상태 |
|---|---|---|---|---|
| Ingress-NGINX | kubernetes/ingress-nginx | 쿠버네티스 커뮤니티(SIG Network) | Ingress | **2026년 3월 은퇴** |
| NGINX Ingress Controller | nginx/kubernetes-ingress | NGINX 팀 | Ingress + 자체 CRD | 유지 중 |
| NGINX Gateway Fabric | nginx/nginx-gateway-fabric | NGINX 팀 | Gateway API | 유지 중 |

원문이 강조하는 점은 두 가지다.

- **은퇴한 건 커뮤니티의 Ingress-NGINX 뿐**이다. NGINX 팀의 NGINX Ingress Controller 는 이름만 비슷한 **다른 코드**이고, Ingress-NGINX 의 후속도 아니다
- 셋 다 안에서 트래픽을 나르는 건 같은 NGINX 다

내 클러스터에 어느 게 깔렸는지는 이미지 이름으로 바로 알 수 있다.

```bash
kubectl get ingressclass                                  # 어떤 인그레스 컨트롤러가 있나
kubectl get pods -A -o jsonpath='{range .items[*]}{.spec.containers[*].image}{"\n"}{end}' \
  | grep -iE 'ingress-nginx|nginx-ingress|gateway'        # registry.k8s.io/ingress-nginx/... 면 은퇴한 쪽
```

K3s 기본 설치라면 인그레스 컨트롤러는 Traefik 이라 해당하지 않는다([기초 6편]({% post_url 2026-11-30-k8s-basics-network %}#4-밖에서-들어오기) 참고). 출력에서 jsonpath 를 읽는 법은 [팁 3편]({% post_url 2026-12-03-k8s-tip-output-fields %})에 있다.

### Gateway API 는 무엇이 다른가: 역할을 나눠 적는다

인그레스는 **리소스 하나**에 입구(호스트 · TLS)와 규칙(경로 → 서비스)을 함께 적었고, 모자란 기능은 컨트롤러마다 다른 **annotation** 으로 채웠다. [Gateway API](https://gateway-api.sigs.k8s.io/) 는 이것을 **누가 관리하느냐에 따라** 여러 리소스로 나눈다.

| 리소스 | 누가 | 무엇을 |
|---|---|---|
| GatewayClass | 클러스터 운영자 | 어떤 구현(컨트롤러)을 쓸지 |
| **Gateway** | 플랫폼 팀 | 입구: 포트 · 프로토콜 · TLS, **어느 네임스페이스의 규칙을 받을지** |
| **HTTPRoute** | 앱 팀 | 규칙: 경로 · 헤더 → 서비스, 가중치 |

원문의 예: 플랫폼 팀은 `infra` 네임스페이스에 Gateway 를 두고, 라벨 `gateway-access: "true"` 가 붙은 네임스페이스만 규칙을 붙일 수 있게 막는다.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: shop-gateway
  namespace: infra
spec:
  gatewayClassName: nginx
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    allowedRoutes:
      namespaces:
        from: Selector
        selector:
          matchLabels:
            gateway-access: "true"
```

앱 팀은 자기 네임스페이스(`shop`)에서 HTTPRoute 만 고친다. 아래는 `/checkout` 요청의 10% 만 새 버전으로 보내는 **카나리** 예다.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: checkout
  namespace: shop
spec:
  parentRefs:
  - name: shop-gateway
    namespace: infra
  hostnames: ["shop.example.com"]
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /checkout
    backendRefs:
    - name: checkout-v1
      port: 80
      weight: 90
    - name: checkout-v2
      port: 80
      weight: 10
```

- 이 YAML 은 **표준 Gateway API** 라 규격을 통과한(conformant) 구현이면 어디서나 같은 뜻이다. 인그레스 시절처럼 컨트롤러마다 annotation 을 다시 배울 필요가 줄어든다
- [실습 1편 롤링 업데이트]({% post_url 2026-11-30-k8s-lab-rollout-and-jobs %})는 파드를 **차례로 갈아 끼우는** 방식이었다. 가중치는 두 버전을 **동시에 띄워 두고 요청 비율로** 나눈다는 점이 다르다
- 권한 측면에서는 [기초 9편 RBAC]({% post_url 2026-12-03-k8s-basics-rbac %})과 이어진다. 앱 팀에게 Gateway 는 못 건드리고 HTTPRoute 만 고치게 Role 을 줄 수 있다

**옮길 때 조심할 점**(원문):

- annotation 은 **1:1 로 옮겨지지 않는다.** 그 역할은 Gateway API 의 필드 · 필터나 구현별 정책 리소스로 간다
- 날 NGINX 설정을 끼워 넣는 기능(SnippetsFilter)은 기본으로 꺼져 있고, 검증이 안 되므로 운영자만 아껴 쓴다
- NGINX 기반 구현은 파드가 늘거나 줄면(엔드포인트가 바뀌면) **설정을 다시 읽는다.** 오래 붙어 있는 연결이 많으면 직접 시험해 봐야 한다

### 같은 입구로 LLM 요청까지: Inference Extension

**왜 볼 만한가**: [AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})에서 봤듯 LLM 요청 하나는 GPU 를 몇 초씩 붙잡고, 어느 서버로 보내는 게 좋은지가 **그 순간의 대기열 길이 · 캐시 상태 · 올려 둔 어댑터**에 따라 달라진다. 서비스처럼 돌아가며 나눠 주는 방식은 이걸 모른다.

[Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/)(SIG Network 프로젝트)은 **InferencePool** 리소스와, 요청마다 가장 알맞은 파드를 고르는 **Endpoint Picker** 를 더한다. HTTPRoute 의 `backendRefs` 가 서비스 대신 InferencePool 을 가리키면 된다.

```yaml
    backendRefs:
    - group: inference.networking.k8s.io
      kind: InferencePool
      name: vllm-qwen3-32b
```

웹 요청과 추론 요청이 **같은 Gateway · 같은 규칙 쓰는 법**을 공유하는 셈이다. 어떤 구현이 이것을 지원하는지는 [구현 목록](https://gateway-api-inference-extension.sigs.k8s.io/implementations/gateways/)에서 본다.

**직접 확인**(어느 클러스터에서나):

```bash
kubectl api-resources --api-group=gateway.networking.k8s.io   # Gateway API CRD 가 깔려 있나
kubectl get gatewayclass                                      # 깔려 있다면 어떤 구현이 있나
kubectl get gateway,httproute -A                              # 입구와 규칙
```

첫 줄이 아무것도 안 나오면 Gateway API CRD 가 없는 것이다. CRD 만 깔아서는 아무 일도 안 일어나고 그것을 처리할 구현(컨트롤러)이 따로 있어야 한다. 인그레스와 인그레스 컨트롤러의 관계, 그리고 [기초 10편 CRD · 오퍼레이터]({% post_url 2026-12-03-k8s-basics-crd-operator %})와 같은 구조다.

출처: [CNCF 블로그, 12.14](https://www.cncf.io/blog/2026/12/14/what-carries-over-from-nginx-to-gateway-api-and-what-comes-next/) · [Ingress-NGINX 은퇴 공지(Kubernetes 블로그)](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/) · [Gateway API 문서](https://gateway-api.sigs.k8s.io/) · [Gateway API 구현 · 규격 보고서](https://gateway-api.sigs.k8s.io/implementations/) · [Inference Extension 소개(Kubernetes 블로그)](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)
