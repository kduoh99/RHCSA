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

### 1-3. Firewall 설정

> 다음 조건에 따라 웹 서버와 방화벽을 구성하시오.
> * Apache HTTP 서버(`httpd`)를 설치해야 한다.
> * 사이트 접속 시 `"Welcome to RHEL 10"` 텍스트가 표시되도록 구성해야 한다.
> * 부팅 시 서비스가 자동으로 시작되어야 한다.
> * HTTP 서비스 트래픽을 영구적으로 허용하도록 방화벽을 구성해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. httpd 설치
dnf install -y httpd

# 2. 웹 페이지 생성
vi /var/www/html/index.html
```
```text
Welcome to RHEL 10
```
```bash
# 3. httpd 활성화
systemctl enable --now httpd

# 4. 방화벽 HTTP 서비스 영구 허용 후 적용
firewall-cmd --permanent --add-service=http
firewall-cmd --reload
```

#### 검증
```bash
curl http://localhost
firewall-cmd --list-services
systemctl is-enabled httpd
```
* `"Welcome to RHEL 10"` 출력 확인
* 방화벽 `http` 서비스 허용, `httpd` 부팅 자동 실행(`enabled`) 확인

</details>

---

### 1-4. 로컬 계정 생성

> 다음 조건에 따라 로컬 계정과 그룹을 구성하시오.
> * `sysadms` 그룹을 생성해야 한다.
> * `natasha`, `harry` 사용자를 생성하고 보조 그룹으로 `sysadms`를 지정해야 한다.
> * `sarah` 사용자를 생성하고 대화형 셸이 없는 상태로 구성하며, `sysadms` 그룹에 속하지 않아야 한다.
> * 모든 사용자의 비밀번호는 `trootent`로 설정해야 한다.
> * `sysadms` 그룹은 서버에서 사용자를 추가할 수 있는 권한을 가져야 한다.
> * `harry` 사용자는 `sudo` 비밀번호 입력 없이 다른 사용자의 비밀번호를 설정할 수 있어야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 보조 그룹 생성
groupadd sysadms

# 2. 로컬 계정 생성
useradd -G sysadms natasha
useradd -G sysadms harry
useradd -s /sbin/nologin sarah

# 3. 비밀번호 설정
passwd natasha
passwd harry
passwd sarah

# 4. sudo 권한 설정
visudo
```
```text
%sysadms ALL=(ALL) /usr/sbin/useradd
harry ALL=(ALL) NOPASSWD: /usr/bin/passwd
```

#### 검증
```bash
id natasha; id harry; id sarah
grep -E 'natasha|harry|sarah' /etc/passwd /etc/shadow
sudo -l -U natasha; sudo -l -U harry
```
* `natasha`, `harry`의 `sysadms` 그룹 소속 여부 확인 (`sarah` 제외)
* `sarah`의 `/sbin/nologin` 셸, 세 계정의 비밀번호 설정 확인
* `natasha`, `harry`의 `sudo` 권한 적용 확인

#### 참고
* `%<그룹>`: `sudoers` 그룹 지정 접두사

</details>

---

### 1-5-1. Crontab 작업 등록

> 다음 조건에 따라 크론 작업을 구성하시오.
> * `natasha` 사용자로 2분마다 `logger "EX200 in progress"` 명령을 실행해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. cronie 설치, crond 활성화
dnf install -y cronie
systemctl enable --now crond

# 2. natasha 크론탭 등록
crontab -u natasha -e
```
```text
*/2 * * * * logger "EX200 in progress"
```

#### 검증
```bash
crontab -u natasha -l
grep "EX200 in progress" /var/log/messages
```
* `natasha` 크론탭 등록 확인
* 2분 후 `/var/log/messages` 로그 기록 확인

</details>

---

### 1-5-2. Crontab 작업 등록

> 다음 조건에 따라 크론 작업을 구성하시오.
> * `natasha` 사용자로 매일 12:30(로컬 시간)에 `/bin/echo "Hello World"` 명령을 실행해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. cronie 설치, crond 활성화
dnf install -y cronie
systemctl enable --now crond

# 2. natasha 크론탭 등록
crontab -u natasha -e
```
```text
30 12 * * * /bin/echo "Hello World"
```

#### 검증
```bash
crontab -u natasha -l
```
* `natasha` 크론탭 등록 확인

#### 참고
* 시간 필드 순서: `분(0-59) 시(0-23) 일(1-31) 월(1-12) 요일(0-7)`

</details>

---

### 1-5-3. Crontab 접근 제한

> 다음 조건에 따라 크론 작업 생성 권한을 구성하시오.
> * `tom`, `susan` 사용자만 크론 작업을 생성할 수 있도록 시스템을 구성해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. cronie 설치, crond 활성화
dnf install -y cronie
systemctl enable --now crond

# 2. 크론 작업 생성 권한 제한
vi /etc/cron.allow
```
```text
tom
susan
```

#### 검증
```bash
cat /etc/cron.allow
```
* `/etc/cron.allow` 내 `tom`, `susan` 등록 확인

</details>

---

### 1-6-1. 협업 디렉터리 설정

> 다음 조건에 따라 협업 디렉터리를 구성하시오.
> * `/home/manager` 디렉터리를 생성해야 한다.
> * `/home/manager`의 그룹 소유권을 `sysadms` 그룹으로 지정해야 한다.
> * `sysadms` 그룹 구성원에게는 모든 권한을 부여하고, `root`를 제외한 다른 사용자에게는 권한이 없어야 한다.
> * 향후 `/home/manager` 아래에 생성되는 파일은 동일한 그룹 소유권을 가져야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. /home/manager 생성, 그룹과 권한 설정
mkdir /home/manager
chown :sysadms /home/manager
chmod 2770 /home/manager
```

#### 검증
```bash
ls -ld /home/manager
touch /home/manager/testfile
ls -l /home/manager/testfile
rm -f /home/manager/testfile
```
* `/home/manager` 권한(`drwxrws---`), 그룹 소유권(`sysadms`) 확인
* 신규 파일의 그룹 소유권(`sysadms`) 상속 확인

#### 참고
* `chmod 2770`: SetGID(`2`) 설정 시 디렉터리 내 신규 파일에 그룹 소유권 상속

</details>

---

### 1-6-2. 공유 디렉터리 삭제 제한 설정

> 다음 조건에 따라 공유 디렉터리를 구성하시오.
> * 모든 사용자가 파일을 생성할 수 있지만, 본인이 생성한 파일만 삭제할 수 있는 `/shared/projects` 디렉터리를 생성해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. /shared/projects 생성, 권한 설정
mkdir -p /shared/projects
chmod 1777 /shared/projects
```

#### 검증
```bash
ls -ld /shared/projects
```
* `/shared/projects` 전체 쓰기 권한, Sticky Bit(`drwxrwxrwt`) 확인

#### 참고
* `chmod 1777`: Sticky Bit(`1`) 설정 시 본인 소유 파일만 삭제 가능

</details>

---

### 1-7. NTP 설정

> 다음 조건에 따라 NTP를 구성하시오.
> * 시스템 시간을 `time.bora.net` 서버와 동기화해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. chrony 설치
dnf install -y chrony

# 2. NTP 서버 설정, 기존 pool 항목 주석 처리
vi /etc/chrony.conf
```
```text
server time.bora.net iburst
```
```bash
# 3. chronyd 재시작, 부팅 시 자동 실행, NTP 동기화 활성화
systemctl restart chronyd
systemctl enable chronyd
timedatectl set-ntp true
```

#### 검증
```bash
chronyc sources
timedatectl
```
* `time.bora.net` 소스 등록, 동기화 완료(`^*`) 확인
* `NTP service: active`, `System clock synchronized: yes` 상태 확인

#### 참고
* `iburst`: 초기 동기화 요청 간격 단축
* `^?`: 동기화 대기, 연결 실패 상태

</details>

---

### 1-8. Autofs 설정

> 다음 조건에 따라 Autofs를 구성하시오.
> * 필요한 NFS, Autofs 패키지를 설치해야 한다.
> * 원격 디렉터리 `192.168.1.100:/shares/public`을 로컬 디렉터리 `/data/public`에 마운트하도록 Autofs를 구성해야 한다.
> * 디렉터리에 접근할 때만 온디맨드 방식으로 마운트되어야 한다.
> * 부팅 시 Autofs가 자동으로 시작되어야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. nfs-utils, autofs 설치
dnf install -y nfs-utils autofs

# 2. 마스터 맵 설정
vi /etc/auto.master
```
```text
/data /etc/auto.data
```
```bash
# 3. 세부 맵 파일 생성
vi /etc/auto.data
```
```text
public -fstype=nfs,rw,sync 192.168.1.100:/shares/public
```
```bash
# 4. autofs 재시작, 부팅 시 자동 실행 설정
systemctl restart autofs
systemctl enable autofs
```

#### 검증
```bash
ls /data/public
df -h /data/public
systemctl is-enabled autofs
```
* `/data/public` 접근 시 온디맨드 자동 마운트 확인
* `autofs` 부팅 자동 실행(`enabled`) 확인

</details>

---

### 1-9. 파일 찾기

> 다음 조건에 따라 파일과 디렉터리를 검색하여 복사하시오.
> * 사용자 `natasha` 소유의 모든 파일과 디렉터리를 찾아 `/root/natashafiles` 디렉터리에 복사해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 대상 디렉터리 생성
mkdir /root/natashafiles

# 2. natasha 소유 파일, 디렉터리 검색 후 복사
find / -user natasha -exec cp -ap {} /root/natashafiles/ \;
```

#### 검증
```bash
ls -la /root/natashafiles
```
* `/root/natashafiles` 내 `natasha` 소유 파일, 디렉터리 복사 확인

</details>

---

### 1-10. 문자열 찾기

> 다음 조건에 따라 문자열을 검색하여 저장하시오.
> * `/usr/share/dict/words` 파일에서 문자열 `ich`가 포함된 모든 행을 찾아 `/root/lines` 파일에 저장해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 문자열 검색 후 저장
grep ich /usr/share/dict/words > /root/lines
```

#### 검증
```bash
cat /root/lines
```
* `/root/lines` 내 `ich` 포함 행 저장 확인

</details>

---

### 1-11-1. 아카이브 생성

> 다음 조건에 따라 아카이브를 생성하시오.
> * `/usr/local`의 내용을 포함하는 `tar` 아카이브를 생성하고, `bzip2`로 압축하여 `/root/backup.tar.bz2`로 저장해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. bzip2 설치
dnf install -y bzip2

# 2. bzip2 아카이브 생성
tar -cvjf /root/backup.tar.bz2 /usr/local
```

#### 검증
```bash
tar -tvf /root/backup.tar.bz2
```
* `/root/backup.tar.bz2` 내 `/usr/local` 목록 확인

</details>

---

### 1-11-2. 아카이브 생성

> 다음 조건에 따라 아카이브를 생성하시오.
> * `/usr/local`의 내용을 포함하는 `tar` 아카이브를 생성하고, `gzip`으로 압축하여 `/root/backup.tar.gz`로 저장해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. gzip 아카이브 생성
tar -cvzf /root/backup.tar.gz /usr/local
```

#### 검증
```bash
tar -tvf /root/backup.tar.gz
```
* `/root/backup.tar.gz` 내 `/usr/local` 목록 확인

#### 참고
* `tar` 옵션: `-c`(생성), `-v`(과정 출력), `-f`(파일 지정), `-t`(목록 확인)
* 압축 옵션: `-j`(`bzip2`), `-z`(`gzip`), `-J`(`xz`)

</details>

---

### 1-12. 파일 권한

> 다음 조건에 따라 파일과 디렉터리의 권한을 구성하시오.
> * `/etc/fstab`을 `/var/tmp/fstab`으로 복사해야 한다.
> * `/var/tmp/fstab`의 소유자는 `root` 사용자여야 한다.
> * `/var/tmp/fstab`의 그룹 소유권은 `root` 그룹이어야 한다.
> * 누구도 `/var/tmp/fstab`을 실행할 수 없어야 한다.
> * `natasha` 사용자는 `/var/tmp/fstab`을 읽고 쓸 수 있어야 한다.
> * `harry` 사용자는 `/var/tmp/fstab`을 읽거나 쓸 수 없어야 한다.
> * 현재와 향후의 모든 기타 사용자는 `/var/tmp/fstab`을 읽을 수 있어야 한다.
> * `finance` 그룹에 `/groups/accounting` 디렉터리와 내부에 새로 생성되는 파일에 대한 읽기와 실행 권한을 부여해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 파일 복사, 기본 소유권과 권한 설정
cp /etc/fstab /var/tmp/fstab
chown root:root /var/tmp/fstab
chmod 644 /var/tmp/fstab

# 2. /var/tmp/fstab ACL 설정
setfacl -m u:natasha:rw /var/tmp/fstab
setfacl -m u:harry:--- /var/tmp/fstab
setfacl -m o::r /var/tmp/fstab

# 3. /groups/accounting ACL, 기본 ACL 설정
setfacl -m g:finance:rx /groups/accounting
setfacl -d -m g:finance:rx /groups/accounting
```

#### 검증
```bash
ls -l /var/tmp/fstab
getfacl /var/tmp/fstab
getfacl /groups/accounting
```
* `/var/tmp/fstab`의 `root:root` 소유권, 실행 권한 미부여 확인
* `natasha`(`rw-`), `harry`(`---`), `other`(`r--`) 권한 확인
* `/groups/accounting`의 `finance` 그룹(`r-x`), 기본 ACL(`default:group:finance:r-x`) 확인

#### 참고
* `setfacl -m`: ACL 규칙 추가, 수정 (`u:<사용자>:<권한>`, `g:<그룹>:<권한>`, `o::<권한>`)
* `setfacl -d`: 디렉터리 내 신규 파일에 상속되는 기본 ACL 설정
* `chmod` 선행: `setfacl` 이후 실행 시 ACL `mask` 권한이 덮어쓰이므로 먼저 적용

</details>

---

### 1-13-1. 로컬 계정 생성

> 다음 조건에 따라 로컬 계정을 생성하시오.
> * UID가 `2334`이고 비밀번호가 `souspolo`인 `unilao` 사용자를 생성해야 한다.
> * `unilao` 사용자는 대화형 셸에 접근할 수 없어야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. unilao 계정 생성, 비대화형 셸 설정
useradd -u 2334 -s /sbin/nologin unilao

# 2. unilao 비밀번호 설정
passwd unilao
```

#### 검증
```bash
id unilao
grep unilao /etc/passwd /etc/shadow
```
* `unilao`의 UID(`2334`), 로그인 셸(`/sbin/nologin`), 비밀번호 설정 확인

</details>

---

### 1-13-2. 로컬 계정 수정

> 다음 조건에 따라 로컬 계정을 수정하시오.
> * `sam` 사용자의 기본 로그인 셸을 `/bin/bash`로 변경해야 한다.
> * `sam` 계정의 만료일을 `2029-12-21`로 설정해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. sam 기본 로그인 셸, 계정 만료일 설정
usermod -s /bin/bash -e 2029-12-21 sam
```

#### 검증
```bash
grep sam /etc/passwd
chage -l sam
```
* `sam`의 기본 셸(`/bin/bash`), 계정 만료일(`Dec 21, 2029`) 확인

</details>

---

### 1-14-1. Systemd Timer 설정

> 다음 조건에 따라 Systemd 서비스와 타이머를 구성하시오.
> * `logger`를 사용해 시스템 로그에 `Time for Break!`를 기록하는 `/usr/local/bin/notify.sh` 스크립트를 생성하고 실행 권한을 부여해야 한다.
> * 해당 스크립트를 실행하는 `notify.service` 유닛을 생성해야 한다.
> * 매일 오전 7시에 `notify.service`를 실행하는 `notify.timer` 유닛을 생성해야 한다.
> * `notify.timer`가 활성화되고 부팅 시 자동 실행되도록 설정해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. notify.sh 스크립트 생성, 실행 권한 부여
vi /usr/local/bin/notify.sh
```
```bash
#!/bin/bash
logger "Time for Break!"
```
```bash
chmod +x /usr/local/bin/notify.sh

# 2. notify.service 유닛 생성
vi /etc/systemd/system/notify.service
```
```text
[Unit]
Description=Break Notification Service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/notify.sh
```
```bash
# 3. notify.timer 유닛 생성
vi /etc/systemd/system/notify.timer
```
```text
[Unit]
Description=Run notify.service daily at 7:00 AM

[Timer]
OnCalendar=*-*-* 07:00:00

[Install]
WantedBy=timers.target
```
```bash
# 4. 데몬 리로드, 타이머 활성화
systemctl daemon-reload
systemctl enable --now notify.timer
```

#### 검증
```bash
systemctl list-timers --all
systemctl is-enabled notify.timer
```
* `notify.timer` 활성화, `enabled` 상태 확인

</details>

---

### 1-14-2. Systemd Timer 설정

> 다음 조건에 따라 Systemd 서비스와 타이머를 구성하시오.
> * `/var/log/system-check.log` 파일에 현재 날짜를 추가하는 `/usr/local/bin/system-check.sh` 스크립트를 생성하고 실행 권한을 부여해야 한다.
> * 해당 스크립트를 실행하는 `system-check.service` 유닛을 생성해야 한다.
> * 매분 `system-check.service`를 실행하는 `system-check.timer` 유닛을 생성해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. system-check.sh 스크립트 생성, 실행 권한 부여
vi /usr/local/bin/system-check.sh
```
```bash
#!/bin/bash
date >> /var/log/system-check.log
```
```bash
chmod +x /usr/local/bin/system-check.sh

# 2. system-check.service 유닛 생성
vi /etc/systemd/system/system-check.service
```
```text
[Unit]
Description=System Check Service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/system-check.sh
```
```bash
# 3. system-check.timer 유닛 생성
vi /etc/systemd/system/system-check.timer
```
```text
[Unit]
Description=Run system-check.service every minute

[Timer]
OnCalendar=*-*-* *:*:00

[Install]
WantedBy=timers.target
```
```bash
# 4. 데몬 리로드, 타이머 활성화
systemctl daemon-reload
systemctl enable --now system-check.timer
```

#### 검증
```bash
systemctl list-timers --all
systemctl is-enabled system-check.timer
cat /var/log/system-check.log
```
* `system-check.timer` 활성화, `enabled` 상태 확인
* 1분 후 `/var/log/system-check.log` 날짜 기록 확인

#### 참고
* `Type=oneshot`: 스크립트 실행 후 종료되는 단발성 서비스 유형
* `OnCalendar`: `요일 년-월-일 시:분:초` 형식으로 실행 주기 지정

</details>

---

## Node 2

### 2-1. root 비밀번호 재설정

> 다음 조건에 따라 `root` 비밀번호를 재설정하시오.
> * 시스템에 로그인할 수 있도록 `root` 사용자의 비밀번호를 재설정해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 재부팅 후 GRUB 메뉴에서 e 입력
# 2. linux 행 맨 끝에 init=/bin/bash 추가 후 Ctrl + x 입력

# 3. 루트 파일 시스템 읽기, 쓰기 재마운트
mount -o rw,remount /

# 4. root 비밀번호 재설정
passwd root

# 5. SELinux 재레이블링 예약
touch /.autorelabel

# 6. init 프로세스 실행
exec /sbin/init
```

#### 검증
```bash
su - root
```
* 재설정한 비밀번호로 `root` 로그인 확인

#### 참고
* GRUB 메뉴 미표시 시 부팅 직후 `Esc` 입력

</details>

---

### 2-2. Yum Repository 설정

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

### 2-3. Flatpak 설정

> 다음 조건에 따라 Flatpak 저장소와 애플리케이션을 구성하시오.
> * `http://ABC` 경로의 Flatpak 저장소를 `flatdb` 이름으로 등록해야 한다.
> * 해당 저장소는 `student` 사용자 전용으로 구성해야 한다.
> * `student` 사용자로 `codium` 애플리케이션을 설치해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. flatpak 설치
dnf install -y flatpak

# 2. student 사용자 전환
su - student

# 3. 사용자 전용 Flatpak 저장소 등록
flatpak remote-add --user flatdb http://ABC

# 4. codium 애플리케이션 설치
flatpak install --user -y flatdb codium
```

#### 검증
```bash
flatpak remotes --user
flatpak list --user
exit
```
* `flatdb` 저장소(`user`) 등록 확인
* `codium` 설치 확인

#### 참고
* `--user`: 현재 사용자 전용 범위로 저장소 등록, 애플리케이션 설치
* `--no-gpg-verify`: GPG 서명 검증이 없는 저장소 등록 시 사용

</details>

---

### 2-4. LVM 크기 조정

> 다음 조건에 따라 논리 볼륨 크기를 조정하시오.
> * `vo` 논리 볼륨과 파일 시스템의 크기를 `230MiB`로 조정해야 한다. (`217MiB` ~ `243MiB` 범위 허용)

<details>
<summary><b>풀이</b></summary>

```bash
# 1. VG 이름, 현재 크기, 마운트 경로 확인
lvs; df -Th
```

#### 확장 (230MiB 미만 시)
```bash
# 1. LV, 파일 시스템 동시 확장
lvextend -r -L 230M /dev/<VG>/vo
```

#### 축소 (230MiB 초과 시)
```bash
# 1. 마운트 해제, 파일 시스템 무결성 검사
umount <마운트경로>
e2fsck -f /dev/<VG>/vo

# 2. 파일 시스템, LV 순서대로 축소
resize2fs /dev/<VG>/vo 230M
lvreduce -L 230M /dev/<VG>/vo

# 3. 다시 마운트
mount -a
```

#### 검증
```bash
lvs; df -Th
```
* `vo` 크기(`217MiB` ~ `243MiB` 범위) 확인
* 마운트 상태 유지 확인

</details>

---

### 2-5. LVM 생성

> 다음 조건에 따라 `wgroup` 볼륨 그룹에서 `wshare` 이름의 논리 볼륨을 생성하시오.
> * PE 크기는 `8MB`여야 한다.
> * 논리 볼륨 크기는 `50` extents여야 한다.
> * `ext4` 파일 시스템으로 포맷하고 `/mnt/wshare`에 마운트해야 한다.
> * 시스템 재부팅 후에도 자동으로 마운트되어야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 가용 디스크 확인
lsblk

# 2. LVM 파티션 생성 (n → Enter 반복 → t → lvm → w)
fdisk /dev/sdb

# 3. PV, VG, LV 생성
pvcreate /dev/sdb1
vgcreate -s 8M wgroup /dev/sdb1
lvcreate -l 50 -n wshare wgroup

# 4. ext4 포맷, 마운트 디렉터리 생성
mkfs.ext4 /dev/wgroup/wshare
mkdir /mnt/wshare

# 5. 자동 마운트 설정
vi /etc/fstab
```
```text
/dev/wgroup/wshare /mnt/wshare ext4 defaults 0 0
```
```bash
# 6. 데몬 리로드, 마운트 적용
systemctl daemon-reload
mount -a
```

#### 검증
```bash
vgdisplay wgroup; lvdisplay /dev/wgroup/wshare
df -Th /mnt/wshare
```
* `PE Size 8.00 MiB`, `Current LE 50` 확인
* `/mnt/wshare`에 `ext4` 파일 시스템 마운트 확인

#### 참고
* `vgcreate -s <크기>`: PE 크기 지정
* `lvcreate -l <개수>`: Extent 단위 크기 지정 (`-L`: 용량 단위 지정)

</details>

---

### 2-6. Swap 파티션 생성

> 다음 조건에 따라 Swap 파티션을 생성하시오.
> * 크기는 `400MB`여야 한다.
> * 시스템 재부팅 후에도 자동으로 활성화되어야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. 가용 디스크 확인
lsblk

# 2. Swap 파티션 생성 (n → Enter 반복 → +400M → t → swap → w)
fdisk /dev/sdb

# 3. Swap 포맷
mkswap /dev/sdb2

# 4. 자동 활성화 설정
vi /etc/fstab
```
```text
/dev/sdb2 swap swap defaults 0 0
```
```bash
# 5. 데몬 리로드, Swap 활성화
systemctl daemon-reload
swapon -a
```

#### 검증
```bash
swapon --show
```
* `/dev/sdb2` 활성화, `SIZE 400M` 확인

</details>

---

### 2-7. Tuned 설정

> 다음 조건에 따라 Tuned를 구성하시오.
> * 시스템에 권장되는 프로파일을 적용해야 한다.

<details>
<summary><b>풀이</b></summary>

```bash
# 1. tuned 서비스 활성화
systemctl enable --now tuned

# 2. 권장 프로파일 확인
tuned-adm recommend

# 3. 권장 프로파일 적용
tuned-adm profile virtual-guest
```

#### 검증
```bash
tuned-adm active
```
* `Current active profile: virtual-guest` 출력 확인

</details>
