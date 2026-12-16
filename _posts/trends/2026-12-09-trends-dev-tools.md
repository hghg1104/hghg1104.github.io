---
title: "개발 도구 · 환경 최신 동향 — 2026.12.09"
date: 2026-12-09 17:32:00 +0900
categories: [최신 동향, 개발 도구]
trend: true
permalink: /posts/2026-12-09-trends-dev-tools/
tags: [최신 동향, vllm, llm-serving, cuda, health-check, readiness-probe]
---

지난 이틀(12.07 ~ 12.09) 공식 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다.

> 한 줄 요약: LLM 서빙 엔진 **vLLM v0.35.0** 이 나왔다. 기본 빌드가 **CUDA 13.2** 로 올라가서 드라이버가 따라오는지 확인해야 하고, "프로세스는 살아 있는데 답을 못 만드는" 상태를 잡는 **`/health_generate`** 가 생겼다.
{: .prompt-info }

## 1. vLLM v0.35.0 — 올리기 전에 볼 것 두 가지

**왜 볼 만한가**: vLLM 은 [AI 인프라 기초]({% post_url 2026-12-07-ai-infra-study-roadmap %}) 7편에서 LLM 을 직접 띄워 볼 도구다. 릴리스 노트는 새 모델 · 커널 최적화 목록이 대부분이지만, **운영하는 쪽이 꼭 알아야 할 변화**가 두 개 섞여 있다.

### ① 기본 CUDA 가 13.0 → 13.2 로

- `pip install vllm` 과 공식 Docker 이미지(`vllm/vllm-openai:v0.35.0`)의 기본 빌드가 **CUDA 13.2** 를 쓴다. 이미지의 기본 Python 도 3.12 → **3.14** 로 바뀌었다
- 그러면 GPU 서버의 **드라이버가 CUDA 13.2 를 지원해야** 한다. [CUDA 잡담 글]({% post_url chat/2026-12-09-what-is-cuda %})의 "숫자 세 개" 중 ① 드라이버가 지원하는 버전 ≥ ② 툴킷(여기선 vLLM 이 쓰는 CUDA) 규칙이 그대로 적용되는 경우다
- 드라이버가 낮은 서버에서 무심코 `latest` 이미지를 받으면 컨테이너가 안 뜰 수 있다. 이미지 태그를 버전으로 고정하는 습관이 여기서 도움이 된다

**직접 확인**(GPU 서버에서):

```bash
nvidia-smi | head -4          # 맨 윗줄의 CUDA Version 이 13.2 이상인지
```

### ② `/health_generate` — "살아 있음"과 "답을 만들 수 있음"은 다르다

- 기존 `/health` 는 서버 프로세스가 **떠 있는지** 정도를 본다. 그런데 LLM 서빙에서는 프로세스는 멀쩡히 살아 있는데 **생성이 멈춘** 상태가 생긴다. 원래 PR 에 정리된 예: GPU 여러 장에 나눠 돌릴 때 GPU 끼리의 통신(collective)이 걸려 멈춘다, 수백만 번에 한 번 메모리 접근 오류가 난다, 특정 조합(투기적 디코딩 + MoE + 데이터 병렬)에서 생성이 걸린다
- `/health_generate` 는 **생성이 실제로 가능한지**를 보는 준비 상태 검사다. 준비가 안 됐으면 **왜 안 됐는지**도 같이 알려 준다(Python · Rust 프런트엔드 둘 다)
- 쿠버네티스로 서빙한다면 바로 연결된다. [기초 3편의 프로브]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %})에서 readiness 는 "트래픽을 받아도 되나", liveness 는 "다시 띄워야 하나"였다. 프로세스만 보는 검사로는 **멈춘 서버에 계속 요청을 보내게** 된다. 다만 생성 검사는 가벼운 검사보다 무겁고, 모델이 처음 올라오는 동안([AI 인프라 기초 2편의 콜드 스타트]({% post_url 2026-12-07-ai-infra-basics-inference-llm %}))은 당연히 실패하니, 프로브 주기 · 시작 대기 시간을 넉넉히 잡는 게 안전하다

**직접 확인**(v0.35 로 띄운 서버가 8000 번 포트에 있을 때):

```bash
curl -i localhost:8000/health            # 프로세스가 떠 있나
curl -i localhost:8000/health_generate   # 실제로 생성할 수 있나 (안 되면 이유가 같이 온다)
```

### 그 밖에

- **삭제 · 변경**: Mamba1 모델, `lm-format-enforcer` 구조화 출력 백엔드, 몇몇 옵션(`--disable-cascade-attn` 등)이 빠졌다. 예전 `api_server` 진입점 등은 v0.37 에서 지울 예정(deprecated)이다. 실행 스크립트에서 이 옵션들을 쓰고 있었다면 올리기 전에 확인한다
- **보안 수정 24건**: 그중 `--root-path` 를 쓸 때 인증 미들웨어를 우회할 수 있던 문제의 수정이 들어 있다. 외부에 API 를 여는 서버라면 올릴 이유가 된다

출처: [vLLM v0.35.0 릴리스 노트, 12.08](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) · [`/health_generate` PR #60505](https://github.com/vllm-project/vllm/pull/60505)
