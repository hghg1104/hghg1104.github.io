---
title: "개발 도구 · 환경 최신 동향 — 2026.12.07"
date: 2026-12-07 14:32:00 +0900
categories: [최신 동향, 개발 도구]
trend: true
permalink: /posts/2026-12-07-trends-dev-tools/
tags: [최신 동향, sglang, helm, containerd, kai-scheduler, hami, proxmox]
---

지난 한 주(11.30 ~ 12.07) 공식 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다.

> 한 줄 요약: LLM 서빙 엔진 **SGLang 이 1.0** 을 냈고, **Helm 보안 업데이트**가 나왔다. Helm 을 쓰고 있다면 버전부터 확인하자.
{: .prompt-info }

## 1. SGLang 1.0 — LLM 서빙 엔진

**왜 볼 만한가**: [AI 인프라 기초 2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})에서 "LLM 을 띄워 두고 질문에 답하는 서버"를 서빙이라 했다. SGLang 은 vLLM 과 함께 가장 많이 쓰이는 서빙 엔진이다.

- 0.5 시리즈에서 만든 기능을 정리해 **1.x 줄을 시작**했다. 앞으로 호환 · 업그레이드 규칙을 더 분명히 지키겠다는 뜻이다.
- 바뀌는 것: 0.5 에서 경고만 하고 넘어가던 **지원 안 하는 설정은 이제 시작할 때 막힌다.** 관리용 주소는 `--admin-api-key` 가 따로 있어야 열린다. 0.5 에서 올리면 실행 명령을 고쳐야 할 수 있다.
- 새 것:
  - 여러 SGLang 서버에 요청을 나눠 주는 **sgl-router 0.1.0** 이 나왔다. 서빙에서 "로드 밸런서" 자리다.
  - **PD 분리** 배치도 지원한다. PD 분리는 [2편]({% post_url 2026-12-07-ai-infra-basics-inference-llm %})에서 본 prefill 과 decode 를 서로 다른 GPU 에서 돌리는 방식이다.
  - 긴 공통 앞부분(같은 시스템 프롬프트 등)이 있으면 첫 토큰이 최대 49% 빨라졌다고 한다. 2편의 **TTFT** 가 바로 이 숫자다.
  - 16GB 소비자용 GPU(+ 62GB RAM)에서 큰 MoE 모델을 돌리는 Paged Experts 기능도 들어갔다. 16GB GPU 로 실습할 때 참고할 만하다.

출처: [SGLang v1.0.0 릴리스](https://github.com/sgl-project/sglang/releases/tag/v1.0.0)

## 2. Helm 보안 업데이트 — v4.3.3 · v3.22.2

- 12월 6일 Helm 4 줄과 3 줄에 동시에 **보안 릴리스**가 나왔다. 보안 권고(GHSA)가 7건 붙어 있다.
- 내 버전 확인:

```bash
helm version --short
```

`v4.3.3` 또는 `v3.22.2` 보다 낮으면 올리는 것을 권한다. 남이 만든 차트를 받아 설치하는 경우가 많다면 특히 그렇다.

출처: [Helm v4.3.3](https://github.com/helm/helm/releases/tag/v4.3.3) · [Helm v3.22.2](https://github.com/helm/helm/releases/tag/v3.22.2)

## 3. GPU 나눠 쓰기 도구들

- **KAI 스케줄러 v0.19.1**(12.01): GPU 조각(fraction)을 요청할 때 `gpu-memory.limit` · `gpu-fraction.limit` 로 **상한**을 따로 줄 수 있게 됐다(NvFraction 모드에서). 그리고 kubelet 이 미뤄 둔 in-place 크기 변경을 위해 노드에서 자리를 비우는 기능(선택)도 들어갔다. → [Run:ai 오픈소스 글]({% post_url chat/2026-12-03-nvidia-runai-open-source %})에서 본 "요청만 하고 막지는 않는다" 문제와 이어서 볼 만하다. 저장소 주소가 `kai-scheduler/KAI-Scheduler` 로 옮겨졌다. [릴리스 노트](https://github.com/kai-scheduler/KAI-Scheduler/releases/tag/v0.19.1)
- **HAMi v2.11.1**(12.01): 버그 수정 릴리스. [HAMi 글]({% post_url chat/2026-12-04-hami-gpu-sharing %})이 기준으로 삼은 버전이 이것이다. [릴리스 노트](https://github.com/Project-HAMi/HAMi/releases/tag/v2.11.1)

## 4. Proxmox Datacenter Manager 1.2

- [Proxmox VE 글]({% post_url chat/2026-12-03-proxmox-ve-basics %})의 Proxmox 가 만든, **여러 Proxmox 클러스터를 한 화면에서 관리**하는 도구다.
- 1.2 에는 원격 VM · 컨테이너 콘솔 바로 열기, 여러 게스트 한꺼번에 조작, 업데이트 기록 모아 보기, Ceph 점검 모드 버튼 등이 들어갔다. Debian 13.8 기반, 기본 커널 7.0.
- 장비가 한두 대면 필요 없고, 클러스터가 여러 개일 때 쓰는 도구라는 것만 알아 두면 된다.

출처: [Proxmox 포럼 공지, 12.02](https://forum.proxmox.com/threads/proxmox-datacenter-manager-1-2-released.187923/)

## 5. 짧게

- **containerd v2.4.3 · v2.3.8**(12.03): 패치 릴리스(버그 수정). [v2.4.3](https://github.com/containerd/containerd/releases/tag/v2.4.3)
