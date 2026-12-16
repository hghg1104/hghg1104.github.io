---
title: "쿠버네티스 최신 동향 — 2026.12.11"
date: 2026-12-11 08:00:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-11-trends-kubernetes/
tags: [최신 동향, kubernetes, kwok, scheduler, testing, simulation]
---

지난 이틀(12.09 ~ 12.11) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 이번엔 한 꼭지다.

> 한 줄 요약: 노드 수천 대를 **kubelet 없이 흉내 내는** 도구 **KWOK** 을 누가 어떻게 쓰는지 정리한 CNCF 글이 나왔다. 운영 클러스터의 상태를 떠 와서 가짜 클러스터에 되살린 뒤 **스케줄러 · 정책 변경을 미리 시험하는** 방법이 핵심이다. 1.38.0-rc.1 도 나왔다.
{: .prompt-info }

## 1. 가짜 노드로 스케줄러를 시험하기 — KWOK

**왜 볼 만한가**: [심화 5편 스케줄러 프레임워크]({% post_url 2026-12-10-k8s-advanced-scheduler-framework %})에서 두 번째 스케줄러를 띄우고 점수 방식을 바꿔 봤는데, 노드가 3대뿐이라 "노드 1000대에서도 그렇게 배치될까"는 확인할 수 없었다. 스케줄러 · 자동 증설 · 정책을 바꿀 때 **진짜 노드 없이** 큰 클러스터 모양을 흉내 내는 방법이 이 글의 주제다.

**KWOK 이 뭔가**: [KWOK](https://kwok.sigs.k8s.io/)(Kubernetes WithOut Kubelet)은 쿠버네티스 SIG 프로젝트다. 노드와 파드를 **API 객체로만** 만들고, kubelet 대신 컨트롤러 하나가 "이 노드는 Ready", "이 파드는 Running" 같은 상태를 적어 준다.

- API 서버 · etcd · 스케줄러는 **진짜**다. 그래서 스케줄러가 어느 노드를 고르는지는 실제와 같은 코드로 정해진다
- 컨테이너는 **안 뜬다.** 이미지 받기 · 프로브 · CNI · 볼륨 · device plugin 은 흉내 범위 밖이다
- 원문에 나온 예: Apple 발표에서는 노드 5천 대 · 파드 5만 개를 노트북 한 대에서 100MB 아래 메모리로 돌렸다

[심화 1편 API 서버 · etcd]({% post_url 2026-12-03-k8s-advanced-apiserver-etcd %})와 [심화 3편 kubelet]({% post_url 2026-12-03-k8s-advanced-kubelet-runtime %})를 떠올리면 이해가 쉽다. 노드의 Ready 와 파드의 Running 은 결국 **kubelet 이 API 서버에 써 넣는 status 값**이다. 그 값을 다른 프로그램이 써도 컨트롤 플레인은 구분하지 못한다.

**글의 핵심 — 떠 오기 · 되살리기 · 확인하기**: Adobe 가 KubeCon 북미 2026 포스터로 소개한 방식이다.

1. **떠 오기**: 운영 클러스터에서 읽기 전용 계정으로 객체를 내보낸다(`--record` 를 주면 Ctrl+C 까지 변경도 계속 기록)
2. **되살리기**: KWOK 클러스터를 만들고 그 스냅샷을 넣는다. 기록한 변경을 원래 시간 간격대로 다시 틀 수도 있다
3. **바꾸기**: 스케줄러 설정 · 플러그인, 입장(admission) 정책, Karpenter · Cluster Autoscaler 설정, 새 오퍼레이터 버전을 적용한다
4. **확인하기**: Pending 파드 수, 어느 노드에 배치됐는지 · 걸린 시간, 노드 수, 거부된 객체 등을 비교한다

원문 명령(v0.8.0 이상 기준):

```bash
# 1. 진짜 클러스터에서 내보내기: 전체 스냅샷 + Ctrl+C 까지 변경 기록
kwokctl snapshot export --kubeconfig ./prod.kubeconfig --path prod.yaml --record
# 2. KWOK 클러스터 만들기
kwokctl create cluster --name replay
# 3a. 스냅샷만 되살리기(멈춘 사본)
kwokctl --name replay kectl snapshot replay --path prod.yaml --snapshot
# 3b. 스냅샷 + 기록한 변경을 시간 순서대로 다시 틀기
kwokctl --name replay kectl snapshot replay --path prod.yaml
```

**버전 함정**: `snapshot record` · `snapshot replay` 는 v0.5.0 ~ v0.7.0 에서는 `kwokctl snapshot ...` 이었는데, 2025년 12월에 별도 도구 [kectl](https://github.com/kwok-ci/kectl) 로 옮겨 가서 v0.8.0 부터는 `kwokctl kectl snapshot ...` 으로 쳐야 한다(`snapshot export --record` 는 그대로). 원문에 따르면 [공식 Snapshot 문서](https://kwok.sigs.k8s.io/docs/user/kwokctl-snapshot/)는 아직 옛 명령이라 **문서대로 치면 안 된다.**

**조심할 점**(원문 Limitations):

- 상태가 흉내라서 나온 성능 숫자는 **바꾸기 전후 비교용**이지, 실제 용량 계획용이 아니다
- API 객체만 되살린다. 클라우드 API · DNS · 바깥 저장소는 안 따라온다
- 기본 내보내기 목록에 **Secret · ConfigMap 이 들어가고**, CRD · 커스텀 리소스는 빠진다. `--filter` 로 Secret 은 빼고 필요한 커스텀 리소스는 넣고, 스냅샷 파일은 민감한 자료로 다룬다

**그 밖에 알아 둘 기능**:

- **한 줄로 생태계 붙이기**: v0.8.0 의 `kwokctl create cluster --enable` 로 Kueue · JobSet · LeaderWorkerSet · scheduler-plugins · descheduler · metrics-server 등을 함께 깐다. 원문 예: `kwokctl create cluster --enable kueue,jobset,lws` 다음 `kwokctl scale node --replicas 1000`
- **Stage**: 리소스의 상태 변화를 적는 설정 객체. 노드 · 파드는 기본 Stage 가 있고, 내 CRD 에 Stage 를 써 주면 [오퍼레이터]({% post_url 2026-12-03-k8s-basics-crd-operator %}) 시험 때 커스텀 리소스도 상태가 바뀐다 → [Stage 문서](https://kwok.sigs.k8s.io/docs/user/stages-configuration/)
- **고장 넣기**: `node-not-ready` · `pod-container-running-failed` · `pod-init-container-running-failed` 세 가지 Stage 가 들어 있고, 객체에 라벨을 붙이면 동작한다. [실습 3편 일부러 망가뜨리기]({% post_url 2026-12-08-k8s-lab-break-and-fix %})를 노드 수천 대 규모로 흉내 내는 셈이다 → [Inject Failure 예제](https://kwok.sigs.k8s.io/docs/examples/injectfailure/)
- **GPU 없이 GPU 스케줄링**: DRA 예제대로 DeviceClass · ResourceSlice · ResourceClaimTemplate 을 만들면 가짜 노드에서 장치 할당을 흉내 낸다. NVIDIA 의 Fake GPU Operator 도 KWOK 위에서 GPU device plugin 을 흉내 낸다 → [DRA 예제](https://kwok.sigs.k8s.io/docs/examples/dra/)

**생각해 볼 점**: [AI 인프라 기초 4편]({% post_url 2026-12-09-ai-infra-basics-gpu-on-kubernetes %})에서 GPU 가 없는 노드에서는 파드가 `Insufficient nvidia.com/gpu` 로 Pending 에 걸렸다. KWOK 으로는 "GPU 노드 200대 · 팀 큐 10개"처럼 손에 없는 규모의 배치 정책을 먼저 돌려 볼 수 있다. 다만 결과는 **어디에 놓이는가**까지만 믿을 수 있고, 실제로 잘 도는지(이미지 · 드라이버 · 성능)는 진짜 노드에서 따로 봐야 한다.

**직접 확인**(kind 처럼 컨테이너로 도는 도구라 Docker 가 있으면 된다. [설치 문서](https://kwok.sigs.k8s.io/docs/user/installation/)대로 `kwokctl` 을 받은 뒤):

```bash
kwokctl create cluster --name kwok-test     # 가짜 클러스터 만들기
kwokctl scale node --replicas 100 --name kwok-test   # 가짜 노드 100대
kubectl --context kwok-kwok-test get nodes | head    # Ready 노드가 보이면 맞다
kubectl --context kwok-kwok-test create deployment web --image=nginx --replicas=50
kubectl --context kwok-kwok-test get pods -o wide | head   # 이미지 안 받고도 Running, 노드에 흩어짐
kwokctl delete cluster --name kwok-test     # 치우기
```

출처: [CNCF 블로그, 12.10](https://www.cncf.io/blog/2026/12/10/more-than-fake-nodes-who-uses-kwok-and-how/) · [KWOK 문서](https://kwok.sigs.k8s.io/) · [kubernetes-sigs/kwok](https://github.com/kubernetes-sigs/kwok)

## 짧게

- **v1.38.0-rc.1**(12.10): 다음 마이너 버전의 릴리스 후보. 바뀌는 점은 정식판이 나오면 따로 정리한다. [릴리스](https://github.com/kubernetes/kubernetes/releases/tag/v1.38.0-rc.1) · [CHANGELOG-1.38](https://github.com/kubernetes/kubernetes/blob/master/CHANGELOG/CHANGELOG-1.38.md)
