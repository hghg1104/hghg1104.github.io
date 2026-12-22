---
title: "개발 도구 · 환경 최신 동향 — 2026.12.23"
date: 2026-12-23 08:10:00 +0900
categories: [최신 동향, 개발 도구]
trend: true
permalink: /posts/2026-12-23-trends-dev-tools/
tags: [최신 동향, containerd, security, ssrf, registry, image]
---

지난 이틀(12.21 ~ 12.23) 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 하나다. 보안 패치이지만 단순한 CVE 목록이 아니고, **이미지를 받는 기본 동작이 바뀌었다**. 그래서 따로 다룬다.

> 한 줄 요약: containerd 2.4.4 · 2.3.9 · 2.0.15 가 이미지를 받을 때 **어디로 요청을 보내도 되는지 검사하는 정책(destination policy)** 을 기본으로 켰다. 레지스트리가 돌려준 주소를 따라가다 노드 안쪽(메타데이터 서버 · localhost)으로 요청이 새던 SSRF 를 막는 것이다. 사내 레지스트리 구성에 따라서는 **패치 버전만 올렸는데 pull 이 실패할 수 있다**.
{: .prompt-info }

## 1. containerd 이미지 pull 에 목적지 정책 — 2.4.4 · 2.3.9 · 2.0.15

**왜 볼 만한가**: [심화 3편]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %}#7-이미지-누가-받고-어디-두나)에서 봤듯이 이미지는 kubelet 이 아니라 containerd 가 받는다. 그런데 이미지 하나를 받는 일은 HTTP 요청 한 번이 아니다. 인증 토큰 받기 → 태그 풀기 → 인덱스 · 매니페스트 · 설정 받기 → 레이어 받기로 이어진다. 그중 몇 단계는 **레지스트리나 이미지가 알려 준 주소를 그대로 따라간다**.

- HTTP 리다이렉트(레이어는 흔히 CDN 으로 넘긴다)
- `WWW-Authenticate` 헤더의 토큰 서버 주소(realm)
- push 때 받는 업로드 `Location` 주소
- 매니페스트 안에 적힌 레이어 URL(`Descriptor.URLs`)

지금까지 containerd 는 이 주소들의 **목적지를 검사하지 않았다**. 그래서 악의적인 레지스트리가 "토큰은 `http://169.254.169.254/...` 에서 받아 가라"고 하면, containerd 는 **노드 안에서** 그 주소로 요청을 보낸다. 거기서 토큰 같은 값이 돌아오면 그것을 다시 레지스트리로 보낼 수도 있었다. 이것이 [SSRF](https://owasp.org/www-community/attacks/Server_Side_Request_Forgery)(서버가 남 대신 요청을 보내게 만드는 공격)다. 파드 스펙에 이미지 이름을 적을 수 있는 사람이면 누구나 노드를 통해 내부망을 찔러 볼 수 있다는 뜻이다.

공지는 이 문제의 등급을 low 로 매겼다. 메타데이터 서버가 특별한 헤더를 요구하면 막히고, 헤더 없이 토큰을 내주는 곳이 있어야 쓸모가 있기 때문이다.

### 정책의 규칙

목적지 주소를 IP 종류(class) 8가지로 나눈다. 공인(Public) · 사설(Private) · 루프백 · 링크 로컬 · CGNAT · 메타데이터 · 테스트용 · 예약이다. pull 한 번마다 **처음 응답한 IP**(보통 레지스트리나 미러)의 종류와 스킴(https · http)을 기억해 두고, 남은 요청을 이렇게 거른다.

| 규칙 | 예 |
|---|---|
| 공인 IP, 그리고 **레지스트리와 같은 종류**의 IP 는 허용 | 공인 레지스트리 → 공인 인증 서버 · CDN 은 통과. 사설 레지스트리 → 다른 사설 IP 도 통과 |
| 그 밖의 비공인 종류는 차단 | 공인 레지스트리가 사설 IP 로 넘기면 차단. 사설 레지스트리가 루프백 · 메타데이터(`169.254.169.254`)로 넘기면 차단 |
| https → http 로 내려가지 못함 | https 레지스트리가 `http://` 주소를 돌려주면 차단 |
| 매니페스트에 적힌 다른 호스트의 레이어 URL 은 **https + 공인 IP** 만 | 막히면 레지스트리의 `/blobs/` 로 다시 받는다 |

`localhost:5000` 처럼 포트가 붙은 로컬 레지스트리는 따로 설정하지 않아도 http · 루프백이 허용된다. 개발 PC 에서 띄우는 로컬 레지스트리는 그대로 된다.

### 업그레이드하면 깨질 수 있는 구성

문서가 직접 꼽은 경우 중 사내 환경에서 흔한 것만 추렸다.

1. **TLS 를 앞단 프록시 · 로드밸런서에서 끝내는 레지스트리가 `http://` 주소를 돌려줄 때.** 리다이렉트나 토큰 realm 이 `http://` 로 나오면 막힌다. 돌려주는 주소가 모두 `https://` 이거나 상대 경로면 괜찮다.
2. **사설 레지스트리의 인증 서버 · 저장소가 다른 비공인 종류에 있을 때.** 예를 들어 레지스트리는 사설 IP 인데 blob 저장소가 CGNAT 대역(`100.64.0.0/10`)이면 막힌다. 비공인끼리라도 종류가 다르면 안 된다.
3. **공인 IP 레지스트리인데 인증 · 저장소가 사설 IP 일 때.**
4. **`HTTPS_PROXY` 를 쓰면서 `NO_PROXY` 로 사설 저장소에 직접 붙을 때.** 프록시를 거친 요청은 레지스트리 종류가 기록되지 않는다. 그 뒤 사설 주소로 바로 가는 요청이 막힌다.

막히면 pull 오류에 `destination policy:` 와 이유가 같이 찍힌다. 그래서 [팁 4편]({% post_url 2026-12-21-k8s-tip-debug-order %})의 순서대로 `describe` 의 이벤트를 보면 원인이 바로 보인다.

```text
failed to do request: destination policy: Head "http://127.0.0.1:1/x?token=%5BREDACTED%5D": callscreen: blocked http://127.0.0.1:1/x?token=%5BREDACTED%5D: scheme not permitted
```

### 끄는 법 = "보고만 하기"

설정으로 완전히 끌 수는 없다. 값을 `false` 로 바꾸면 **보고만 하는 모드(report-only)** 가 된다. 막지는 않고, 켜져 있었다면 막혔을 요청을 경고 로그(`destination policy (report-only): ...`)로 남긴다. 업그레이드 전에 이 모드로 하루 돌려 보고 로그를 확인하는 식으로 쓸 만하다.

```toml
# CRI 가 transfer 서비스로 받을 때 (ctr images pull 도 여기)
[plugins."io.containerd.transfer.v1.local"]
  enforce_destination_policy = false

# CRI 가 로컬 방식으로 받을 때 (use_local_image_pull = true 등)
[plugins."io.containerd.cri.v1.images"]
  enforce_local_pull_destination_policy = false
```

`ctr` 를 클라이언트 쪽에서 돌릴 때는 `--disable-local-destination-policy` 옵션이 있다. containerd 를 Go 라이브러리로 가져다 쓰는 프로그램은 기본으로 검사하지 않는다. 막고 싶으면 [callscreen](https://github.com/containerd/callscreen) 패키지를 직접 붙여야 한다.

**이 정책이 막지 않는 것**: 검사하는 것은 IP 종류와 스킴뿐이다. **어떤 레지스트리를 써도 되는지**는 여전히 [어드미션 컨트롤](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/)로 정해야 한다. 노드에서 나가는 트래픽 제한(egress)도 따로 유지하라고 문서가 적어 두었다. 프록시를 쓰면 IP 검사는 프록시가 대신 연결하므로 빠진다.

### 같이 고쳐진 것

- **체크포인트 복원 때 아무 호스트 실행 파일이나 돌 수 있던 문제**(high). 체크포인트 이미지에 적힌 런타임 경로를 그대로 믿었다. `ctr` 와 containerd 클라이언트로 직접 복원할 때만 해당하고, **쿠버네티스 CRI 는 해당 없음**이라고 공지에 적혀 있다.
- **매니페스트를 반복해 넣은 이미지로 메모리를 바닥내던 문제**(medium). 압축 풀기에 동시 처리 수 제한이 없었다. 노드의 kubelet 까지 굶길 수 있었다. 제한이 생겼다.
- 함께 들어가는 runc 바이너리가 v1.6.1 로 올라갔다.

### 직접 확인

내 노드의 containerd 버전부터 본다. K3s 는 containerd 를 품고 있어서 K3s 버전을 따라간다. 이 글을 쓰는 PC 의 K3s(v1.37.2)는 `2.3.7-k3s1` 이라 아직 패치 전이다.

```bash
kubectl get nodes -o wide        # CONTAINER-RUNTIME 칸: containerd://2.3.7-k3s1
```

업그레이드한 뒤 정책에 걸린 요청이 있는지는 containerd 로그에서 찾는다. 막힌 요청은 경고로 남는다.

```bash
# containerd 를 systemd 로 돌릴 때
journalctl -u containerd | grep 'destination policy'
# K3s 는 containerd 로그를 따로 파일에 쓴다
sudo grep 'destination policy' /var/lib/rancher/k3s/agent/containerd/containerd.log
```

사내 레지스트리가 `https` 로 열려 있고 토큰 서버 · 저장소가 같은 사설 대역에 있으면 걸릴 일이 없다. 위 네 가지 중 하나라면 업그레이드 전에 report-only 로 먼저 확인한다.

출처: [containerd v2.4.4 릴리스](https://github.com/containerd/containerd/releases/tag/v2.4.4) · [SSRF 공지 GHSA-f8w3-6xjc-xvf6](https://github.com/containerd/containerd/security/advisories/GHSA-f8w3-6xjc-xvf6) · [체크포인트 공지 GHSA-mg9q-2m7w-vv47](https://github.com/containerd/containerd/security/advisories/GHSA-mg9q-2m7w-vv47) · [매니페스트 공지 GHSA-pg7v-24wh-2qrv](https://github.com/containerd/containerd/security/advisories/GHSA-pg7v-24wh-2qrv) · [Destination Policy 문서](https://github.com/containerd/containerd/blob/v2.4.4/docs/destination-policy.md)
