---
title: "쿠버네티스 최신 동향 — 2026.12.20"
date: 2026-12-20 08:05:00 +0900
categories: [최신 동향, K8s]
trend: true
permalink: /posts/2026-12-20-trends-kubernetes/
tags: [최신 동향, kubernetes, v1.38, configmap, secret, volume, security, pod-security]
---

지난 이틀(12.18 ~ 12.20) 공식 블로그 · 릴리스에서 **공부에 도움이 될 만한 것만** 골랐다. 작지만 실무에서 자주 부딪히는 기능 하나다.

> 한 줄 요약: 컨피그맵 · 시크릿을 볼륨으로 붙이면 파일 주인이 늘 **root** 였다. v1.38 부터 `defaultUser` · `user` 칸으로 **파일 주인(UID)을 직접 정할 수 있다**(Beta, 기본으로 켜짐). root 로 도는 init 컨테이너에서 `chown` 하던 우회가 필요 없어진다.
{: .prompt-info }

## 1. 볼륨 파일의 주인을 정한다 — `defaultUser` · `user` (Beta)

**왜 볼 만한가**: [기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %}#2-컨피그맵-설정을-이미지-밖으로)에서 컨피그맵 · 시크릿을 파일로 붙였다. 그 파일은 **root 소유**로 만들어진다. 그런데 어떤 프로그램은 파일 주인을 까다롭게 따진다. 원문이 든 예는 MongoDB 복제 세트의 [키 파일](https://www.mongodb.com/docs/manual/tutorial/enforce-keyfile-access-control-in-existing-replica-set/)과 sshd 의 [호스트 키](https://man.openbsd.org/sshd_config#HostKey)다. 컨테이너를 일반 사용자로 돌리면 이런 프로그램은 "내 파일이 아니다"라며 뜨지 않는다.

### 지금까지의 우회와 그 한계

흔한 우회는 [init 컨테이너]({% post_url 2026-11-30-k8s-basics-pod-lifecycle %}#5-init-컨테이너와-사이드카)를 **root 로** 돌려 `chown` 하는 것이었다. 하지만 클러스터가 [Pod Security Standard 의 `restricted`](https://kubernetes.io/docs/concepts/security/pod-security-standards/#restricted) 를 강제하면 **init 컨테이너 · 사이드카까지 전부** root 가 아니어야 하고 모든 capability 를 버려야 한다. 그래서 이 우회 자체가 막힌다. 막히지 않는 클러스터에서도 컨테이너가 하나 더 늘어 관리할 게 많아진다.

### 어떻게 쓰나

| 칸 | 위치 | 뜻 |
|---|---|---|
| `defaultUser` | 볼륨 단위 | 그 볼륨이 만드는 **모든 파일의 주인 UID** |
| `user` | `items` 의 항목 단위 | **그 파일 하나**의 주인 UID. `defaultUser` 보다 앞선다 |

대상 볼륨은 `configMap` · `secret` · `downwardAPI` · `projected` 넷이다. 아래는 원문 예다. 주석에 각 파일 주인이 누가 되는지 적혀 있다.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-user-fields-example
spec:
  containers:
  - name: test
    image: busybox:1.28
    command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
    volumeMounts:
    - name: vol-a
      mountPath: /mnt/volA
    - name: vol-b
      mountPath: /mnt/volB
    - name: vol-c
      mountPath: /mnt/volC
  volumes:
  - name: vol-a
    configMap:
      defaultUser: 1000
      name: cm1
      items:
      - key: foo # 주인 = defaultUser(1000)
        path: foo
      - key: bar # 주인 = user(1001)
        path: bar
        user: 1001
  - name: vol-b
    secret: # 모든 파일 주인 = defaultUser(1000)
      defaultUser: 1000
      secretName: secret1
  - name: vol-c
    projected:
      sources:
      - secret:
          name: secret2
          items:
          - key: moo # 아무것도 안 적음 → root
            path: moo
          - key: baa # 주인 = user(1000)
            path: baa
            user: 1000
```

따라 하려면 컨피그맵 `cm1`(키 `foo` · `bar`), 시크릿 `secret1`, 시크릿 `secret2`(키 `moo` · `baa`)가 먼저 있어야 한다.

```bash
kubectl create configmap cm1 --from-literal=foo=a --from-literal=bar=b
kubectl create secret generic secret1 --from-literal=key=x
kubectl create secret generic secret2 --from-literal=moo=m --from-literal=baa=n
```

볼 점:

- 이번에 정한 것은 **주인 UID** 다. 권한 비트는 원래 있던 `defaultMode` · `mode` 로 정한다. 키 파일처럼 "주인만 읽기"가 필요하면 둘을 같이 쓴다
- 아무것도 안 적으면 예전처럼 root 다. 기존 매니페스트의 동작은 바뀌지 않는다
- 기능 이름(`AtomicWriteVolumeUserFields`)의 "atomic write"는 이 볼륨들이 파일을 **한 번에 바꿔 끼우는 방식**으로 쓰인다는 뜻이다. [기초 5편]({% post_url 2026-11-30-k8s-basics-service-config-storage %}#값을-바꾸면-파드에-언제-들어가나)에서 컨피그맵 값을 바꾸면 파드 안 파일이 조금 뒤에 바뀌던 그 방식이다

**직접 확인**:

```bash
kubectl version                                           # 서버가 v1.38 이상이면 기본으로 켜져 있다
kubectl explain pod.spec.volumes.configMap.defaultUser    # 칸 설명과 단계(Alpha/Beta)
kubectl explain pod.spec.volumes.secret.items.user
# 위 파드를 띄운 뒤, 링크를 따라가서(-L) 숫자 UID 로(-n) 본다
kubectl exec volume-user-fields-example -- ls -lnL /mnt/volA /mnt/volB /mnt/volC
```

v1.37 kind 클러스터에서 둘째 줄을 쳐 보니 칸은 보이지만 설명에 `(Alpha) This field requires the AtomicWriteVolumeUserFields feature gate to be enabled.` 라고 나왔다. **v1.37 에서는 기능 게이트를 켜야** 쓸 수 있다는 뜻이다. v1.38 kind 노드 이미지가 아직 나오지 않아 파드를 띄워 소유자까지 보지는 않았다. 원문대로라면 마지막 줄에서 `foo` 는 1000, `bar` 는 1001, `moo` 는 0(root), `baa` 는 1000 으로 보여야 한다.

권한 이야기는 [기초 9편 권한]({% post_url 2026-12-03-k8s-basics-rbac %})과 결이 다르다. 그쪽은 **API 에 누가 무엇을 요청할 수 있나**이고, 이쪽은 **컨테이너 안 파일을 어느 리눅스 사용자가 가지나**다.

출처: [공식 블로그 "A Better Way to Configure File Owner of Volume Files", 12.18](https://kubernetes.io/blog/2026/12/18/kubernetes-v1-38-atomic-write-volume-user-fields-beta/) · [볼륨 문서: User ownership (UID)](https://kubernetes.io/docs/concepts/storage/volumes/#user-ownership-uid) · [KEP-5936](https://www.kubernetes.dev/resources/keps/5936/)
