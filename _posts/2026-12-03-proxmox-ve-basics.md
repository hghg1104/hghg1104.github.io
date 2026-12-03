---
title: "Proxmox VE 처음 써 보기: 설치부터 VM · LXC · 템플릿 · 클러스터까지"
date: 2026-12-03 14:50:00 +0900
categories: [개발 도구 · 환경, 가상화]
tags: [proxmox, virtualization, kvm, qemu, lxc, cloud-init, homelab, k3s]
toc: true
image:
  path: /assets/img/posts/proxmox-ve-basics.svg
  alt: Proxmox VE 한 대의 구조. Debian 과 Proxmox 커널 위에 KVM VM 과 LXC 컨테이너가 올라가고, 웹 화면(포트 8006)으로 둘 다 다룬다. 저장소는 local, LVM-thin, ZFS, Ceph, 네트워크는 리눅스 브리지 vmbr0
---

서버 한 대에 VM 을 여러 개 띄워 쓰고 싶을 때 가장 먼저 듣는 이름이 **Proxmox VE**(Proxmox Virtual Environment)다. 공짜로 받아 깔 수 있고, 웹 화면에서 VM 과 컨테이너를 만들고, 여러 대를 묶어 클러스터까지 꾸릴 수 있다.
쿠버네티스 실습용으로 "VM 3대"가 필요할 때도 Proxmox 한 대면 된다.
이 글은 Proxmox 가 무엇인지, 설치하고 처음 맞출 것, VM · 컨테이너 · 템플릿 만들기, 백업과 클러스터, 그리고 처음 쓸 때 자주 막히는 곳을 순서대로 정리한다.

> 이 글은 **Proxmox VE 9.3(2026-11-25 출시) 공식 문서 기준**으로 정리했다. 내 쪽에 Proxmox 장비가 없어서 명령을 직접 돌려 본 결과가 아니다. 그래서 "이렇게 나오면 맞다" 는 출력 대신 화면에서 무엇을 보면 되는지로 적었다. 버전이 올라가면 메뉴 이름이나 옵션이 바뀔 수 있으니 글 끝 참고 링크의 공식 문서를 같이 본다.
{: .prompt-info }

![Proxmox VE 한 대의 구조: Debian 위에 KVM VM 과 LXC 컨테이너, 웹 화면, 저장소, 브리지 네트워크](/assets/img/posts/proxmox-ve-basics.svg){: w="960" h="504" }
_Debian 위에 KVM 과 LXC 를 얹고, 웹 화면 하나로 다룬다_

## 1. Proxmox VE 가 뭔가

VM 이 무엇이고 컨테이너와 어떻게 다른지는 [쿠버네티스 기초 0편]({% post_url 2026-11-27-k8s-basics-containers-and-vms %})에 정리했다. 여기서는 그 VM 을 **서버에서 많이, 편하게 돌리는 도구**의 이야기다.

Proxmox VE 는 한마디로 **Debian 리눅스 + KVM(VM) + LXC(컨테이너) + 웹 관리 화면**을 한 묶음으로 만든 설치판이다.

| 부품 | 하는 일 |
|---|---|
| Debian 13 "Trixie" | 바닥 OS. 그래서 `apt` 로 업데이트하고, 셸에 들어가면 그냥 Debian 이다 |
| KVM · QEMU | VM 을 돌린다. 윈도도, 다른 리눅스도 자기 커널로 돈다. 명령은 `qm` |
| LXC | 가벼운 리눅스 컨테이너. 호스트 커널을 같이 쓴다. 명령은 `pct` |
| 웹 화면 · API | `https://<서버 주소>:8006` 으로 들어가 거의 모든 일을 마우스로 한다 |
| corosync · pmxcfs | 여러 대를 묶을 때 쓰는 클러스터 통신과, 모든 노드가 같이 보는 설정 폴더 `/etc/pve` |

비슷한 것들과 비교하면 이렇다.

| | Proxmox VE | VMware ESXi | Hyper-V | VirtualBox |
|---|---|---|---|---|
| 어디에 까나 | 서버에 통째로(베어메탈) | 서버에 통째로 | 윈도 서버 · 윈도 | 내 PC 프로그램 |
| 돈 | 무료(AGPLv3). 유료 구독은 안정 저장소 + 기술 지원 | 상용 구독 | 윈도 라이선스에 따라 | 무료 |
| 컨테이너 | LXC 기본 지원 | 없음 | 없음 | 없음 |
| 클러스터 · 라이브 마이그레이션 | 기본 포함 | vCenter 가 따로 필요 | 장애 조치 클러스터로 | 없음 |

**돈 이야기를 정확히 하면**: 소프트웨어는 AGPLv3 오픈소스라 기능 제한 없이 다 쓸 수 있다. 유료 구독을 사면 더 오래 검증한 **enterprise 저장소**에서 업데이트를 받고 기술 지원을 받는다. 구독이 없으면 **no-subscription 저장소**를 쓰면 된다(3장).

**요즘 많이 들리는 이유**: 2023년 말 Broadcom 이 VMware 를 인수한 뒤 영구 라이선스를 없애고 구독 묶음으로 바꾸면서 비용 부담이 커졌다는 이야기가 많았다. 그 무렵부터 Proxmox 로 옮기는 곳이 늘었다. Proxmox 도 8.2(2024년)부터 **ESXi 에서 VM 을 그대로 가져오는 마법사**(Import Wizard)를 넣었다.

지금 버전 흐름은 이렇다.

| 버전 | 나온 때 | 바닥 | 기억할 것 |
|---|---|---|---|
| 8.x | 2023 ~ | Debian 12 | **2026년 8월 지원 끝.** 아직 8 이면 9 로 올릴 때다 |
| 9.0 | 2025-08-05 | Debian 13 | 저장소 설정 파일이 새 형식(`.sources`)으로 바뀜 |
| 9.2 | 2026-05-21 | Debian 13.5 | 기본 커널 7.0 |
| 9.3 | 2026-11-25 | Debian 13.8 | 기본 커널 7.0(7.3 은 골라 쓰기), QEMU 11.1, LXC 7.0, ZFS 2.4, Ceph Tentacle 20.2. 클러스터 단위 SAN(멀티패스) 관리, 공유 LVM 스냅숏 정식 지원 |

## 2. 설치

### 준비물

- **64비트 x86 서버나 PC 한 대.** CPU 가상화 기능(인텔 VT-x / AMD-V)을 BIOS 에서 켜 둔다. 보통 "Intel Virtualization Technology", "SVM Mode" 같은 이름이다
- **통째로 지워도 되는 디스크.** 설치하면 고른 디스크가 **전부 지워진다.** 원래 쓰던 PC 라면 자료부터 옮긴다
- **8GB 이상 USB 메모리**
- **유선 랜.** 와이파이로는 VM 네트워크(브리지)가 제대로 안 된다
- 서버에 줄 **고정 IP 하나.** 공유기를 쓰면 DHCP 범위 밖의 주소를 하나 정해 둔다(예시: `192.168.0.10/24`, 게이트웨이 `192.168.0.1`)

### 설치 USB 만들기

1. [proxmox.com 다운로드 페이지](https://www.proxmox.com/en/downloads)에서 **Proxmox VE ISO Installer** 를 받는다.
2. USB 에 굽는다.
   - 윈도: balenaEtcher 로 굽는다. Rufus 를 쓰면 굽는 방식을 묻는 창에서 **DD 모드**를 고른다
   - 리눅스: 먼저 USB 가 어떤 장치인지 확인한다

   ```bash
   lsblk
   ```

   USB 를 꽂기 전과 후에 각각 쳐 보면 새로 생긴 줄(예: `sdb`)이 USB 다. 다른 디스크를 고르면 그 디스크가 지워지니 두 번 확인한다.

   ```bash
   # 받은 ISO 파일 이름과, 위에서 찾은 장치 이름으로 바꿔서 친다
   sudo dd bs=1M conv=fdatasync if=./proxmox-ve_9.3-1.iso of=/dev/sdb status=progress
   ```

### 설치 화면

USB 로 부팅하면 메뉴가 나온다. **Install Proxmox VE (Graphical)** 를 고르고 아래 순서로 넘긴다.

| 화면 | 고를 것 |
|---|---|
| Target Harddisk | 설치할 디스크. **Options** 에서 파일 시스템을 고른다. 디스크 하나면 기본 `ext4` 로 충분하다. 디스크가 여러 개면 ZFS(RAID1 등)를 골라도 된다 |
| Location and Time Zone | Country `South Korea`, Time zone `Asia/Seoul`, Keyboard `U.S. English` |
| Administration Password and Email | 웹 화면과 셸에서 쓸 **root 비밀번호**, 알림 받을 메일 |
| Management Network Configuration | 랜카드, Hostname(FQDN, 예시: `pve1.home.lan`), IP(CIDR), Gateway, DNS. 9.3 부터는 여기서 본딩 · VLAN 도 잡을 수 있다 |

마지막 요약 화면에서 **Install** 을 누르면 몇 분 뒤 재부팅된다. USB 를 뽑는다.

**이렇게 나오면 맞다**: 재부팅이 끝나면 검은 콘솔 화면에 "웹 화면은 `https://<설치 때 넣은 IP>:8006/` 으로 접속하라"는 안내와 로그인 프롬프트가 나온다.

### 웹 화면 들어가기

같은 네트워크의 PC 브라우저에서 `https://<서버 주소>:8006` 을 연다(**https** 와 **:8006** 둘 다 꼭 붙인다).

- 처음에는 "연결이 비공개로 설정되어 있지 않습니다" 같은 인증서 경고가 뜬다. Proxmox 가 스스로 만든 인증서라서 그렇다. **고급 → 계속** 으로 넘어간다
- User name `root`, Password 는 설치 때 넣은 것, Realm 은 **Linux PAM standard authentication**

**이렇게 나오면 맞다**: 왼쪽 트리에 `Datacenter` 아래 내 노드 이름(예시: `pve1`)이 보이고, 그 아래 `local`, `local-lvm` 저장소가 보인다.

## 3. 처음 맞출 것: 업데이트 저장소

### "No valid subscription" 창

로그인할 때마다 **"You do not have a valid subscription for this server"** 창이 뜬다. 고장이 아니라 "유료 구독이 없다"는 안내다. **OK** 를 누르면 그대로 다 쓸 수 있다.
인터넷에는 이 창을 없애는 스크립트가 많은데, 웹 화면 파일을 고치는 방식이라 업데이트할 때마다 되돌아가거나 화면이 깨질 수 있다. 처음에는 그냥 OK 를 누르고 쓰는 걸 권한다.

### apt update 가 401 로 실패하는 이유

설치 직후에는 **enterprise 저장소**(구독자 전용)가 켜져 있다. 구독이 없으니 셸에서 `apt update` 를 치면 `enterprise.proxmox.com` 쪽에서 **401 Unauthorized** 로 실패한다.
해결은 enterprise 저장소를 끄고 **no-subscription 저장소**를 켜는 것이다. Proxmox 공식 문서는 no-subscription 을 "테스트 · 개인 · 구독 없는 환경용"으로 안내한다. 실서비스라면 구독을 고려한다.

**웹 화면으로 (추천)**

1. 왼쪽에서 노드(예시: `pve1`) → **Updates** → **Repositories**
2. 목록에서 `enterprise.proxmox.com` 이 들어간 줄(pve-enterprise, Ceph enterprise)을 하나씩 골라 **Disable**
3. **Add** → Repository 에서 **No-Subscription** 을 골라 추가

**셸로**

Proxmox VE 9 부터 저장소 설정은 한 줄짜리 `.list` 가 아니라 여러 줄짜리 **`.sources` 파일**(deb822 형식)이다. 웹 화면에서 노드 → **Shell** 을 누르면 root 셸이 열린다.

먼저 지금 무엇이 있는지 본다.

```bash
ls /etc/apt/sources.list.d/
```

`pve-enterprise.sources` 와 `ceph.sources` 가 보일 것이다. enterprise 저장소를 끄려면 그 파일 맨 아래에 `Enabled: no` 한 줄을 넣는다(공식 문서 Package Repositories 에 나온 방법).

```bash
echo "Enabled: no" >> /etc/apt/sources.list.d/pve-enterprise.sources
```

`ceph.sources` 의 `URIs:` 줄에 `enterprise.proxmox.com` 이 들어 있으면 그 파일에도 같은 줄을 넣는다(Ceph 를 안 써도 apt 가 401 을 낸다).

no-subscription 저장소 파일을 만든다.

```bash
cat > /etc/apt/sources.list.d/proxmox.sources <<'EOF'
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

업데이트한다. Proxmox 는 `apt upgrade` 가 아니라 **`apt full-upgrade`**(또는 `dist-upgrade`)를 쓰라고 안내한다. 패키지가 새로 생기거나 빠지는 업데이트가 있어서다.

```bash
apt update
apt full-upgrade
```

**이렇게 나오면 맞다**: `apt update` 가 401 없이 끝나고, 마지막 줄이 "패키지 목록을 읽는 중… 완료" 류로 끝난다. 커널이 올라갔으면 `reboot` 한다.

> 예전 글을 보고 `pve-no-subscription.list`(한 줄짜리)도 만들어 두면 "configured multiple times" 경고가 난다. 둘 중 하나만 남긴다.
{: .prompt-warning }

## 4. VM 만들기

### ISO 올리기

1. 왼쪽 노드 아래 **local** 저장소 → **ISO Images**
2. **Upload**(내 PC 의 ISO 파일) 또는 **Download from URL**(ISO 주소를 붙여 넣으면 서버가 직접 받음)

예시로 Ubuntu Server 24.04 ISO 를 올린다고 하자.

### 만들기 마법사

오른쪽 위 **Create VM** 을 누르고 탭을 넘긴다. 처음에는 아래만 바꾸고 나머지는 기본값으로 둔다.

| 탭 | 설정 | 왜 |
|---|---|---|
| General | VM ID `100`, Name `ubuntu-test` | VM ID 는 클러스터 전체에서 겹치면 안 되는 번호 |
| OS | 방금 올린 ISO | |
| System | **Qemu Agent** 체크 | 4장 끝의 게스트 에이전트와 짝 |
| Disks | Bus `SCSI`, 크기 `32` GiB, **Discard** 체크 | 디스크에서 지운 공간을 호스트에 돌려준다(8장 LVM-thin 문제 예방) |
| CPU | Cores `2`, Type 은 기본값 | VM 안에서 또 VM 을 돌릴 거면 `host`(8장) |
| Memory | `4096` MiB | |
| Network | Bridge `vmbr0`, Model **VirtIO** | 가장 빠른 가상 랜카드 |

**Finish** → 왼쪽에서 VM `100` → **Start** → **Console** 을 누르면 브라우저 안에 VM 화면이 뜨고, 평소처럼 Ubuntu 를 설치한다.

> 윈도 VM 은 VirtIO 디스크 · 랜카드 드라이버가 기본으로 없다. Proxmox 문서가 안내하는 **virtio-win ISO** 를 두 번째 CD 로 붙여서 설치 중에 드라이버를 읽힌다.
{: .prompt-tip }

### 게스트 에이전트 깔기

VM 안(Ubuntu)에서 친다.

```bash
sudo apt update
sudo apt install -y qemu-guest-agent
sudo systemctl start qemu-guest-agent
```

**이렇게 나오면 맞다**: 웹 화면에서 VM `100` → **Summary** 의 IPs 칸에 VM 의 IP 가 보인다. 에이전트가 없으면 "Guest Agent not running" 이 뜬다. 에이전트가 있어야 Proxmox 가 VM 을 깔끔하게 끄고, 백업 때 파일 시스템을 잠깐 멈춰 일관된 백업을 뜬다.

같은 일을 호스트 셸에서 하면 이렇다.

```bash
qm list               # VM 목록과 상태
qm start 100          # 켜기
qm shutdown 100       # 정상 종료(에이전트 · ACPI 로)
qm stop 100           # 전원 뽑듯 끄기
```

## 5. LXC 컨테이너 만들기

LXC 는 VM 보다 훨씬 가볍다(몇 초 만에 뜨고 메모리도 적게 쓴다). 대신 **호스트 커널을 같이 쓰기 때문에** 리눅스만 되고, 커널을 건드리는 일(커널 모듈, 일부 네트워크 설정)은 제한된다.

### 템플릿 받기

컨테이너는 ISO 가 아니라 **템플릿**(미리 만든 리눅스 파일 묶음)으로 만든다. 호스트 셸에서:

```bash
pveam update                                   # 템플릿 목록 새로 받기
pveam available --section system | grep debian # 받을 수 있는 Debian 템플릿 보기
```

목록의 두 번째 칸이 템플릿 이름이다. 가장 새 `debian-13-standard` 를 골라 받는다.

```bash
T=$(pveam available --section system | awk '/debian-13-standard/ {print $2}' | tail -1)
echo "$T"
pveam download local "$T"
```

**이렇게 나오면 맞다**: `echo` 가 `debian-13-standard_13.x-x_amd64.tar.zst` 모양의 이름을 찍고, 다운로드가 끝난 뒤 웹 화면 **local → CT Templates** 에 같은 이름이 보인다. 웹 화면에서는 **local → CT Templates → Templates** 버튼으로 같은 일을 한다.

### 컨테이너 만들기

```bash
pct create 200 "local:vztmpl/$T" \
  --hostname ct-test \
  --cores 1 --memory 512 \
  --rootfs local-lvm:8 \
  --net0 name=eth0,bridge=vmbr0,ip=dhcp \
  --unprivileged 1 \
  --password
```

마지막 `--password` 에서 컨테이너 root 비밀번호를 두 번 묻는다. 그다음 켜고 들어간다.

```bash
pct start 200
pct enter 200      # 컨테이너 안 셸로 들어감. 나올 때는 exit
```

**이렇게 나오면 맞다**: `pct list` 에서 `200` 이 `running` 이고, `pct enter 200` 하면 프롬프트가 `root@ct-test` 로 바뀐다.

웹 화면에서는 오른쪽 위 **Create CT** 로 같은 일을 한다.

> **unprivileged(권한 없는) 컨테이너**가 기본이고 그대로 쓰는 게 안전하다. 컨테이너 안의 root 가 호스트에서는 일반 사용자로 바뀐다.
> 컨테이너 안에서 Docker 를 돌리려면 **Options → Features → nesting** 을 켜야 한다. **K3s · 쿠버네티스 노드는 LXC 보다 VM 으로** 만드는 게 훨씬 덜 고생한다. 커널 모듈 · cgroup · `/dev/kmsg` 같은 걸 일일이 열어 줘야 해서다.
{: .prompt-warning }

## 6. 템플릿 + cloud-init 으로 VM 빨리 찍어 내기

VM 을 만들 때마다 ISO 로 설치하면 한 대에 10~20분 걸린다. 실습용 VM 을 여러 대 찍어 낼 때는 **클라우드 이미지 + cloud-init + 템플릿**을 쓴다. 클라우드에서 VM 을 만들 때와 같은 방식이다.

- **클라우드 이미지**: 이미 설치가 끝난 리눅스 디스크 파일(Ubuntu 는 `cloud-images.ubuntu.com` 에서 받는다)
- **cloud-init**: VM 이 처음 켜질 때 사용자 · SSH 키 · IP 를 넣어 주는 장치
- **템플릿**: 바뀌지 않게 굳힌 VM. 여기서 복제(clone)해서 VM 을 만든다

### 템플릿 한 번 만들기

호스트 셸에서 차례로 친다. VM ID 는 템플릿용으로 `9000` 을 쓴다.

```bash
cd /root
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img

# 빈 VM 만들기
qm create 9000 --name ubuntu-2404-tpl --memory 2048 --cores 2 \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci

# 받은 이미지를 VM 디스크로 가져오기
qm set 9000 --scsi0 local-lvm:0,import-from=/root/noble-server-cloudimg-amd64.img

# cloud-init 장치 붙이기, 부팅 디스크 지정, 콘솔을 시리얼로
qm set 9000 --ide2 local-lvm:cloudinit
qm set 9000 --boot order=scsi0
qm set 9000 --serial0 socket --vga serial0

# 템플릿으로 굳히기
qm template 9000
```

**이렇게 나오면 맞다**: 웹 화면 왼쪽에서 `9000` 의 아이콘이 일반 VM 과 다른 **템플릿 아이콘**으로 바뀌고, 그 VM 의 **Cloud-Init** 탭이 보인다.

### 템플릿에서 VM 만들기

cloud-init 이 넣어 줄 SSH 공개 키가 호스트에 있어야 한다. 내 PC 의 공개 키(`~/.ssh/id_ed25519.pub` 내용)를 호스트의 `/root/my-key.pub` 에 붙여 넣어 둔다.

```bash
qm clone 9000 101 --name k3s-1 --full
qm set 101 --ciuser ubuntu --sshkeys /root/my-key.pub \
  --ipconfig0 ip=192.168.0.101/24,gw=192.168.0.1      # 예시 주소. 내 네트워크에 맞게
qm resize 101 scsi0 +20G                               # 클라우드 이미지 디스크는 3~4GB 뿐이라 늘린다
qm start 101
```

**이렇게 나오면 맞다**: 1분쯤 뒤 내 PC 에서 `ssh ubuntu@192.168.0.101` 로 비밀번호 없이 들어가진다.

- `--full` 은 템플릿 디스크를 통째로 복사한다. 빼면 **링크드 클론**이 된다. 링크드 클론은 템플릿과 디스크를 나눠 써서 빠르고 작지만, 템플릿을 지울 수 없게 된다
- cloud-init 설정은 처음 켤 때 들어간다. 바꾼 뒤에는 웹 화면 **Cloud-Init → Regenerate Image** 를 누르고 VM 을 다시 켠다
- Ubuntu 클라우드 이미지에는 게스트 에이전트가 없다. 필요하면 VM 안에서 4장처럼 깔고 `qm set 101 --agent enabled=1` 한다

## 7. 스냅숏 · 백업 · 클러스터

### 스냅숏

"이 상태로 돌아올 수 있게 찍어 두기"다. 위험한 작업 전에 찍는다.

```bash
qm snapshot 101 before-k3s     # 찍기
qm listsnapshot 101            # 목록
qm rollback 101 before-k3s     # 그때로 되돌리기
qm delsnapshot 101 before-k3s  # 지우기
```

스냅숏은 VM 디스크와 **같은 저장소 안에** 있다. 디스크가 망가지면 스냅숏도 같이 사라지니 **백업이 아니다.** 스냅숏이 되는 저장소는 LVM-thin, ZFS, Ceph, qcow2 파일 등이다. 일반(thick) LVM 은 9.3 부터 정식으로 된다.

### 백업

```bash
vzdump 101 --storage local --mode snapshot --compress zstd
```

VM 을 켠 채로 뜬다. 파일은 `/var/lib/vz/dump/` 에 `vzdump-qemu-101-날짜.vma.zst` 로 생긴다. 웹 화면에서 VM → **Backup → Backup now** 도 같다.
되살릴 때는 웹 화면에서 백업 파일 → **Restore**, 셸에서는 `qmrestore <백업 파일> <새 VM ID>` 다.

정기 백업은 **Datacenter → Backup → Add** 에서 일정(예: 매일 새벽 2시)과 남길 개수를 정한다. 백업을 **같은 서버의 디스크에만** 두면 서버가 죽을 때 같이 잃는다. NFS 같은 다른 곳이나 **Proxmox Backup Server**(PBS, 같은 회사의 무료 백업 서버)로 보낸다. PBS 는 겹치는 데이터를 한 번만 저장하고 바뀐 부분만 보내서 빠르고 작다.

### 클러스터

Proxmox 여러 대를 묶으면 웹 화면 하나에서 전부 다루고, VM 을 켠 채로 다른 서버로 옮기고(라이브 마이그레이션), 서버가 죽으면 VM 을 다른 서버에서 다시 켜는(HA) 것까지 된다.

첫 서버에서:

```bash
pvecm create my-cluster
```

나머지 서버에서(첫 서버 주소로):

```bash
pvecm add <첫 서버 주소>
```

확인:

```bash
pvecm status
```

**이렇게 나오면 맞다**: `Quorate: Yes` 와 노드 수가 보이고, 웹 화면 Datacenter 아래에 서버들이 다 보인다.

들어가기 전에 지킬 것:
- 들어가는 서버에는 **VM · 컨테이너가 없어야** 한다(VM ID 가 겹칠 수 있어서)
- 서버마다 호스트 이름 · IP 가 달라야 하고, 나중에 바꾸기 어렵다
- 버전을 맞춘다

**쿼럼(quorum)이 제일 많이 막히는 곳이다.** 클러스터는 **과반이 살아 있어야** 설정을 바꿀 수 있다.
- **3대**면 1대가 죽어도 2/3 라 괜찮다. 그래서 3대를 권한다
- **2대**면 1대만 죽어도 1/2 라 과반이 아니다. 살아 있는 서버의 `/etc/pve` 가 **읽기 전용**이 되어 VM 을 새로 켜거나 설정을 바꿀 수 없다
- 2대로 꾸려야 한다면 라즈베리파이 같은 작은 기계를 **QDevice**(표만 던지는 세 번째 투표자)로 붙인다. 바깥 기계에 `corosync-qnetd`, 두 노드에 `corosync-qdevice` 를 깔고 `pvecm qdevice setup <바깥 기계 주소>` 를 한다
- 급할 때 `pvecm expected 1` 로 "1표면 된다"고 잠깐 낮출 수 있지만, 비상용이다. 두 서버가 서로 따로 설정을 바꾸게 될 수 있다

라이브 마이그레이션은 `qm migrate 101 <다른 노드 이름> --online` 이다. 디스크가 공유 저장소(Ceph, NFS 등)에 있으면 메모리만 옮겨서 빠르다. 각 서버 로컬 디스크에 있으면 `--with-local-disks` 로 디스크까지 복사한다.

## 8. 처음 쓸 때 자주 막히는 곳

| 증상 | 원인 | 해결 |
|---|---|---|
| `apt update` 가 401 Unauthorized | 구독 없는 서버에 enterprise 저장소가 켜져 있음 | 3장처럼 enterprise 끄고 no-subscription 켜기 |
| 웹 화면이 안 열림 | `http://` 로 들어갔거나 `:8006` 을 뺌. 또는 설치 뒤 IP 를 바꿈 | `https://<주소>:8006`. IP 를 바꿨으면 `/etc/network/interfaces` 와 `/etc/hosts` 를 **둘 다** 고친다 |
| VM 이 갑자기 멈추거나 디스크 오류 | `local-lvm`(LVM-thin)은 실제보다 크게 나눠 줄 수 있어서, VM 들이 실제로 다 쓰면 꽉 찬다 | 셸에서 `lvs` 로 `data` 의 Data% 확인. 디스크 **Discard** 를 켜고 VM 안에서 `sudo fstrim -av`, 안 쓰는 스냅숏 지우기 |
| VM 안에서 또 VM(또는 KVM 을 쓰는 것)이 안 됨 | CPU 가상화 기능이 VM 에 안 넘어감 | VM → Hardware → Processors → Type `host`. 호스트에서 `cat /sys/module/kvm_intel/parameters/nested`(AMD 는 `kvm_amd`)가 `Y` 또는 `1` 인지 확인 |
| GPU 를 VM 에 넘기고 싶음(PCI 패스스루) | IOMMU 가 꺼져 있음 | BIOS 에서 VT-d(AMD 는 AMD-Vi · IOMMU) 켜기. 인텔은 커널 옵션 `intel_iommu=on` 필요. 그다음 VM → Hardware → Add → PCI Device. **넘긴 GPU 는 호스트와 다른 VM 이 못 쓴다** |
| 클러스터에서 VM 이 안 켜지고 설정이 안 바뀜 | 쿼럼을 잃어 `/etc/pve` 가 읽기 전용 | `pvecm status` 로 확인. 죽은 노드를 살리거나 QDevice 로 표를 채운다 |
| LXC 안에서 Docker · K3s 가 안 됨 | 컨테이너는 호스트 커널을 같이 써서 막힌 게 많음 | Docker 는 nesting 켜기. 쿠버네티스 노드는 VM 으로 |

## 9. 이어서: Proxmox VM 3대로 K3s 클러스터

이 블로그의 [쿠버네티스 기초 1편]({% post_url 2026-11-27-k8s-basics-what-is-kubernetes %})은 K3s 를 PC 한 대에 깔았다. Proxmox 가 있으면 6장의 템플릿으로 VM 3대를 찍어 진짜 여러 노드 클러스터를 만들 수 있다.

```bash
# 호스트 셸에서: 템플릿 9000 으로 3대 (IP 는 예시)
for i in 1 2 3; do
  qm clone 9000 10$i --name k3s-$i --full
  qm set 10$i --ciuser ubuntu --sshkeys /root/my-key.pub \
    --ipconfig0 ip=192.168.0.10$i/24,gw=192.168.0.1 --memory 4096 --cores 2
  qm resize 10$i scsi0 +20G
  qm start 10$i
done
```

그다음은 VM 안에서 한다.
1. `k3s-1` 에 기초 1편과 같이 K3s 를 깐다.
2. `k3s-1` 의 `/var/lib/rancher/k3s/server/node-token` 내용을 복사한다.
3. `k3s-2`, `k3s-3` 에서 에이전트로 붙인다.

```bash
# k3s-2, k3s-3 안에서 (토큰은 k3s-1 에서 복사한 값)
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.0.101:6443 K3S_TOKEN=<복사한 토큰> sh -
```

`k3s-1` 에서 `kubectl get nodes` 를 쳐서 세 줄이 `Ready` 면 끝이다. 깔기 전에 `qm snapshot` 을 찍어 두면, 실습하다 망가져도 몇 초 만에 처음으로 돌아올 수 있다. 이게 Proxmox 로 실습할 때 가장 편한 점이다.

## 정리

| 하고 싶은 것 | 웹 화면 | 셸 |
|---|---|---|
| 업데이트 저장소 맞추기 | 노드 → Updates → Repositories | `/etc/apt/sources.list.d/*.sources`, `apt full-upgrade` |
| VM 만들기 | Create VM | `qm create`, `qm start` |
| 컨테이너 만들기 | Create CT | `pveam download`, `pct create` |
| VM 빨리 찍기 | 템플릿 → Clone | `qm template`, `qm clone`, `qm set --ipconfig0` |
| 되돌릴 지점 | VM → Snapshots | `qm snapshot`, `qm rollback` |
| 백업 | Datacenter → Backup | `vzdump`, `qmrestore` |
| 여러 대 묶기 | Datacenter → Cluster | `pvecm create`, `pvecm add`, `pvecm status` |

- Proxmox VE = Debian + KVM + LXC + 웹 화면. 무료로 다 쓸 수 있고, 구독은 안정 저장소와 지원을 사는 것
- 설치 후 첫 일은 **저장소 맞추기**. 9 부터는 `.sources` 파일
- VM 은 VirtIO + 게스트 에이전트, 여러 대는 **템플릿 + cloud-init**
- 스냅숏은 백업이 아니다. 백업은 다른 곳(PBS · NFS)에
- 클러스터는 **3대**, 2대면 QDevice

## 참고

- [Proxmox VE 다운로드](https://www.proxmox.com/en/downloads)
- [Package Repositories (공식 위키)](https://pve.proxmox.com/wiki/Package_Repositories)
- [Upgrade from 8 to 9 (공식 위키)](https://pve.proxmox.com/wiki/Upgrade_from_8_to_9)
- [Cloud-Init Support (공식 위키)](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [pveam 매뉴얼](https://pve.proxmox.com/pve-docs/pveam.1.html)
- [What's new in Proxmox VE 9.3 (Proxmox)](https://www.proxmox.com/en/services/training-courses/videos/proxmox-virtual-environment/whats-new-in-proxmox-ve-9-3)
- [Proxmox VE 9.3 Adds Centralized SAN Management, LVM Snapshots (Linuxiac)](https://linuxiac.com/proxmox-ve-9-3-adds-centralized-san-management-lvm-snapshots/)
- [Proxmox Virtual Environment 9.0 보도 자료](https://www.proxmox.com/en/about/press-releases/proxmox-virtual-environment-9-0)
- [Proxmox VE Import Wizard for VMware (Proxmox)](https://www.proxmox.com/en/services/videos/proxmox-virtual-environment/proxmox-ve-import-wizard-for-vmware)
- [Proxmox VE 문서 모음(관리자 가이드)](https://pve.proxmox.com/pve-docs/)
