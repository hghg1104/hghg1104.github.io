---
title: "리눅스 커널 최신 동향 — 2026.12.30"
date: 2026-12-30 08:05:00 +0900
categories: [최신 동향, 커널]
trend: true
permalink: /posts/2026-12-30-trends-linux-kernel/
tags: [최신 동향, linux, kernel, dma, iommu, scatterlist, dma-buf, p2pdma]
---

[12.07 동향]({% post_url trends/2026-12-07-trends-linux-kernel %}#다음-주에-볼-것)에서 "곧 무료로 풀린다"고 적어 둔 LWN 기사 하나를 이제 읽을 수 있다. 장치가 메모리를 직접 읽고 쓰는 **DMA** 의 밑바닥 이야기다. GPU 를 공부한다면 "CPU → GPU 복사가 실제로 어떻게 일어나나"의 한 겹 아래다. linux-next 스냅숏은 뺐고, 새로 나온 LWN 기사(7.5 병합 기간 · FUSE 등)는 아직 유료라 다음에 다룬다.

> 한 줄 요약: 장치에게 "메모리 어디서 얼마나"를 알려 주는 커널의 오래된 표 **scatterlist**(1992년부터)를 걷어 내는 작업이 dma-buf 부터 시작됐다. scatterlist 는 항목마다 `struct page` 를 가리켜서 **드라이버에 메모리 관리 내부를 드러내고**, `struct page` 가 없는 **장치 메모리**(장치끼리 직접 주고받는 P2PDMA)를 담지 못한다. 새 구조는 **CPU 쪽(물리 주소 범위)과 장치 쪽(장치가 쓸 주소 범위)을 나눈다.**
{: .prompt-info }

## 1. DMA 주소표 scatterlist 를 걷어 내기 — dma-buf 부터

**왜 볼 만한가**: [GPU 기초 3편]({% post_url 2026-12-10-gpu-basics-memory %}#보통-메모리-vs-고정-메모리)에서 고정(pinned) 메모리여야 GPU 가 **CPU 를 거치지 않고 직접 가져간다(DMA)**고 했다. 그 "직접 가져간다" 뒤에서 커널은 장치에게 **어느 메모리 조각을 얼마나** 옮길지 적은 표를 건넨다. 그 표가 바뀌는 중이다. 운영체제 수업의 "장치 · 메모리 · 주소 공간" 이 실제 코드에서 어떻게 생겼는지 보기 좋은 글이다.

### 장치가 보는 주소는 CPU 가 보는 주소와 다르다

I/O 버퍼는 보통 커널이나 사용자 프로세스의 **가상 주소**로 만들어진다. 그런데 DMA 를 하는 장치는 그 주소 공간 밖에 있어서 이 주소를 쓸 수 없다. 단순한 시스템에서는 장치가 물리 주소를 그대로 쓴다. 복잡한 시스템에서는 버스마다 자기 주소 공간이 있다. 여기에 **IOMMU** 가 끼면 장치용 가상 주소 공간이 하나 더 생긴다. CPU 의 MMU 가 프로세스마다 주소를 바꿔 주듯, IOMMU 는 장치가 내놓은 주소를 물리 주소로 바꾸고 허락 안 된 곳은 막는다. 드라이버마다 이 경우를 다 처리하면 같은 코드와 버그가 쌓인다. 그래서 커널은 [DMA 매핑 API](https://docs.kernel.org/core-api/dma-api.html) 로 이 차이를 감춘다.

### scatterlist 는 이렇게 생겼다

그 API 의 한가운데에 있는 것이 `struct scatterlist` 다(기사에 실린 정의).

```c
struct scatterlist {
	unsigned long	page_link;
	unsigned int	offset;
	unsigned int	length;
	dma_addr_t	dma_address;
#ifdef CONFIG_NEED_SG_DMA_LENGTH
	unsigned int	dma_length;
#endif
#ifdef CONFIG_NEED_SG_DMA_FLAGS
	unsigned int    dma_flags;
#endif
};
```

- 가상 주소로 된 버퍼를 **(페이지, 그 페이지 안의 시작 위치, 길이)** 조각들로 바꾼다. 항목 하나가 조각 하나다. `page_link` 에 그 메모리의 `struct page` 주소가 들어간다.
- 버퍼는 보통 여러 군데에 흩어져 있어서(scatter) 항목을 **배열**로 만든다. 배열 두 개를 이어 붙일 때는 새로 복사하지 않는다. 앞 배열의 마지막 항목 `page_link` 에 표시를 하고 다음 배열을 가리키게 한다. 기사 표현으로는 "처음부터 page 와 scatterlist 중 하나를 담는 union 이었어야 했지만, 그렇게 자라지 않았다".
- DMA 매핑 쪽이 이 표를 받아 `dma_address` 에 **장치가 쓸 주소**를 채운다. IOMMU 가 흩어진 물리 메모리를 장치에게는 이어진 한 덩어리처럼 보이게 할 수도 있다. 그러면 장치에 넘기는 항목 수가 처음보다 줄어든다.

1992년 리눅스 0.98.6 때 SCSI 용으로 들어온 구조다.

### 왜 바꾸나

- **`struct page` 를 드라이버에 드러낸다.** 드라이버가 scatterlist 를 받으면 그 메모리의 `struct page` 까지 손에 쥔다. 메모리 관리 쪽은 오래전부터 [folio](https://lwn.net/Articles/849538/) 로 옮기면서 `struct page` 를 내부 사정으로 숨기려 하고 있다. 그 방향과 맞지 않는다.
- **`struct page` 가 없는 메모리를 못 담는다.** 장치 쪽 메모리는 `struct page` 가 아예 없을 수 있다. PCI 장치끼리 CPU 메모리를 거치지 않고 직접 주고받는 [P2PDMA](https://docs.kernel.org/driver-api/pci/p2pdma.html) 에 쓰는 장치 메모리가 그런 경우다.

블록 계층은 이미 scatterlist 를 거의 안 쓴다. 남은 큰 사용자 중 하나가 [dma-buf](https://docs.kernel.org/driver-api/dma-buf.html) 다. 여러 드라이버 · 서브시스템 사이에서 **장치가 직접 접근하는 버퍼를 나눠 쓰게** 하는 장치다. 예를 들어 GPU 드라이버(DRM)가 그린 버퍼를 다른 프로세스나 영상 장치(V4L2)에 복사 없이 넘길 때 쓴다. 개발자들은 dma-buf 로 P2PDMA 도 하고 싶어 하는데, scatterlist 가 그 길을 막는다.

### 새 구조: CPU 쪽과 장치 쪽을 나눈다

이번 패치 묶음(RFC)은 dma-buf 에서 scatterlist 를 빼고 구조체 둘로 나눈다.

| | 옛 방식 | 새 방식 |
|---|---|---|
| CPU 쪽 설명 | scatterlist 항목 = `struct page` + 위치 + 길이 | `struct dma_shared_buf` = **물리 주소 + 길이**(`phys_vec`) 범위들 + 장치 메모리면 그 장치(`provider`) |
| 장치 쪽 결과 | 같은 항목의 `dma_address` 칸에 채움 | `dma_shared_buf_map()` 이 따로 돌려주는 `struct dma_addr_list` = **장치가 쓸 주소 + 길이** 범위들 |
| 드라이버가 보는 것 | 장치 주소와 `struct page` 둘 다 | **장치 주소만**. 원래 메모리가 무엇이었는지 흔적이 없다 |
| `struct page` 없는 메모리 | 못 담음 | 물리 주소로 적으니 담김 |

장치 쪽 결과에는 출처가 없다. 그래서 드라이버가 원래 메모리를 건드릴 수 없다. 옮길 곳이 시스템 메모리인지 **다른 장치의 메모리**인지도 드라이버가 몰라도 된다. 아직 scatterlist 를 기대하는 드라이버를 위해 `dma_addr_list_to_sgt()` 로 바꿔 주는 함수도 있다. 단 이렇게 만든 scatterlist 는 `page_link` 가 0 이다. `struct page` 를 꺼내 쓰던 드라이버는 그대로는 안 돈다.

아직 새 RFC 이고, 더 큰 작업의 일부를 떼어 "큰 방향이 맞는지" 의견을 구하는 단계다. 기사 시점에는 설계에 대한 의견이 거의 없었다. DMA 쪽 변경은 영향이 넓어서 시간이 걸릴 것이다. 이것이 들어가도 커널에는 scatterlist 를 쓰는 곳이 **수천 군데** 남는다. 기사 말로는 다 걷어 내는 것은 "아무리 좋게 말해도 오래 걸릴 일"이다.

### 직접 확인: 내 서버의 IOMMU 와 dma-buf

**IOMMU 가 켜져 있나.** 실제 리눅스 서버 · PC 에서 본다(WSL 이나 VM 안에서는 비어 있을 수 있다. 이 PC 의 WSL 에서는 둘 다 비어 있었다).

```bash
ls /sys/class/iommu/
ls /sys/kernel/iommu_groups | wc -l
cat /sys/kernel/iommu_groups/*/type | sort | uniq -c
```

A30 서버(인텔 CPU, 우분투 커널 7.0)에서는 이렇게 나온다.

```text
dmar0
dmar1
23
     23 DMA-FQ
```

`dmar0` · `dmar1` 은 인텔 IOMMU(VT-d) 장치다. 장치들이 23개 **IOMMU 그룹**으로 나뉘어 있다. 그룹은 시스템의 다른 장치들과 **떼어 놓을 수 있는** 장치 묶음이다. IOMMU 가 장치 하나하나를 못 가를 때도 있어서 이렇게 묶는다. [Proxmox 글]({% post_url chat/2026-12-03-proxmox-ve-basics %})의 GPU 패스스루가 IOMMU 를 켜야 하는 이유가 이것이다. `type` 의 뜻은 [커널 ABI 문서](https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-kernel-iommu_groups)에 있다.

| type | 뜻 |
|---|---|
| `DMA` | 그룹 장치의 DMA 를 모두 IOMMU 가 주소 변환한다 |
| `DMA-FQ` | 위와 같은데, 다 쓴 변환을 **모아서 늦게** 지운다. 부담이 줄고 보호는 조금 약해진다 |
| `identity` | 변환하지 않는다. 가장 빠르지만 보호가 없다 |

커널 옵션에 `iommu` 를 적지 않았는데도 켜져 있다. 이 커널의 빌드 설정을 보면 이유가 나온다.

```bash
grep -E 'INTEL_IOMMU_DEFAULT_ON|IOMMU_DEFAULT_DMA' /boot/config-$(uname -r)
```

```text
# CONFIG_IOMMU_DEFAULT_DMA_STRICT is not set
CONFIG_IOMMU_DEFAULT_DMA_LAZY=y
CONFIG_INTEL_IOMMU_DEFAULT_ON=y
```

인텔 IOMMU 를 기본으로 켜고(`DEFAULT_ON`), 기본 방식을 늦게 지우기(`LAZY` = `DMA-FQ`)로 빌드했다는 뜻이다.

**GPU 는 어느 그룹에 있나.** PCI 주소를 찾고, 그 장치의 `iommu_group` 링크를 따라간다(주소 `0000:02:00.0` 은 자기 것으로 바꾼다).

```bash
lspci -D | grep -E 'VGA compatible|3D controller'
basename $(readlink /sys/bus/pci/devices/0000:02:00.0/iommu_group)
ls /sys/kernel/iommu_groups/14/devices
```

```text
0000:00:02.0 VGA compatible controller: Intel Corporation Arrow Lake-U [Intel Graphics] (rev 06)
0000:02:00.0 3D controller: NVIDIA Corporation GA100GL [A30 PCIe] (rev a1)
14
0000:02:00.0
```

A30 은 14번 그룹에 **혼자** 있다. VM 이나 사용자 프로그램에 장치를 통째로 넘기는 [VFIO](https://docs.kernel.org/driver-api/vfio.html) 는 그룹 단위로 넘긴다. 그래서 혼자 있는 그룹이 넘기기 쉽다.

**지금 있는 dma-buf.** debugfs 에 목록이 있다(root 가 필요하다).

```bash
sudo cat /sys/kernel/debug/dma_buf/bufinfo
```

```text
Dma-buf Objects:
size    	flags   	mode    	count   	exp_name	ino     	name
00004096	00000002	02080007	00000003	i915	00000003	<none>
	Attached Devices:
Total 0 devices attached


Total 1 objects, 4096 bytes
```

이 서버에는 내장 그래픽 드라이버(`i915`)가 내보낸 4KB 버퍼 하나뿐이다. `exp_name` 이 버퍼를 내보낸 드라이버, `Attached Devices` 가 그 버퍼에 붙은 장치다(지금은 0개).

출처: [A step toward scatterlist removal (LWN, 12.04)](https://lwn.net/Articles/1111121/) · [패치 묶음(RFC)](https://lwn.net/ml/all/20261201-dmabuf_shared_buf_v1_xe_rc5-v1-0-b672717c7fc9@nvidia.com) · [dma-buf 문서](https://docs.kernel.org/driver-api/dma-buf.html) · [P2PDMA 문서](https://docs.kernel.org/driver-api/pci/p2pdma.html)

## 다음에 볼 것

LWN 유료 기사 넷이 차례로 무료로 풀린다. 풀리면 커널 · OS 동향에서 다룬다.

- "The trouble with FUSE mounts in user namespaces": 사용자 네임스페이스(컨테이너) 안에서 FUSE 마운트를 허락할 때 생기는 문제(1.7 무료)
- "The beginning of the 7.5 merge window": 7.5 병합 기간 첫 주에 들어간 것들(1.14 무료)
- "File descriptors with strings attached": fd 를 가지면 읽기 · 쓰기 말고도 다시 열기 · ioctl · 소켓 다시 묶기 같은 일까지 할 수 있다는 데서 시작해, fd 를 다른 프로세스에 넘길 때의 문제를 다루는 글(1.14 무료)
- "In-place memory conversion for confidential VMs": 기밀 VM 의 메모리 페이지를 비공개 ↔ 공유로 제자리에서 바꾸는 방법(1.14 무료)
