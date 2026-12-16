# RHCSA (EX200)

## Node 1

### 1-1. Network 설정

> 다음 조건에 따라 시스템의 네트워크를 구성하시오.
> * **Host Name:** `node1.domain250.example.com`
> * **IPv4 address:** `172.25.250.100`
> * **Subnet mask:** `255.255.255.0`
> * **Gateway:** `172.25.250.254`
> * **DNS:** `172.25.250.254`

<details>
<summary><b>풀이</b></summary>

#### CLI
```bash
# 1. 연결 이름 확인
nmcli con show

# 2. 고정 IP, 게이트웨이, DNS 설정 후 활성화
nmcli con mod <연결이름> \
  ipv4.addresses 172.25.250.100/24 \
  ipv4.gateway 172.25.250.254 \
  ipv4.dns 172.25.250.254 \
  ipv4.method manual \
  autoconnect yes
nmcli con up <연결이름>

# 3. 호스트네임 설정
hostnamectl set-hostname node1.domain250.example.com
```

#### TUI
```bash
nmtui
```
1. **Edit a connection** → 대상 연결 선택 후 **Edit...**
   * **IPv4 CONFIGURATION** `<Manual>` 변경 → `<Show>` 선택
   * **Addresses:** `172.25.250.100/24`
   * **Gateway:** `172.25.250.254`
   * **DNS servers:** `172.25.250.254`
   * `[X] Automatically connect` 체크 확인 → **OK** → **Back**
2. **Set system hostname** → `node1.domain250.example.com` 입력 → **OK**
3. **Activate a connection** → 대상 연결 **Deactivate** 후 **Activate** → **Back** → **Quit**

#### 검증
```bash
nmcli; hostnamectl
```
* `<연결이름>` 활성화, IP, 게이트웨이, DNS 적용 확인
* `Static hostname: node1.domain250.example.com` 확인

#### 참고
* `<연결이름>`: 공백 포함 시 작은따옴표(`'...'`)로 감싸서 입력
* `nmtui`: 설정 변경 후 `Activate a connection`에서 재활성화해야 즉시 적용

</details>

---

### 1-2. Yum Repository 설정

> 다음 조건에 따라 YUM 저장소를 구성하시오.
> * **BaseOS:** `http://content.example.com/rhel8.0/x86_64/dvd`
> * **AppStream:** `http://content.example.com/rhel8.0/x86_64/dvd/AppStream`

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 저장소 설정 파일 생성
vi /etc/yum.repos.d/rhel.repo
```
```ini
[BaseOS]
name=BaseOS
baseurl=http://content.example.com/rhel8.0/x86_64/dvd
enabled=1
gpgcheck=0

[AppStream]
name=AppStream
baseurl=http://content.example.com/rhel8.0/x86_64/dvd/AppStream
enabled=1
gpgcheck=0
```
```bash
# 2. 캐시 초기화
dnf clean all
```

#### 검증
```bash
dnf repolist -v
```
* `BaseOS`, `AppStream` 저장소 활성화 확인

</details>

---
