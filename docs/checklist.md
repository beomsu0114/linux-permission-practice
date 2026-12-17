# 계정과 권한 점검 체크리스트

- 실습 환경: Ubuntu 26.04.1 LTS (일반 계정 `x`, `sudo` 그룹 소속)
- 실습 경로: `/srv/practice`

## 1. 점검 체크리스트

| 항목 | 확인 명령어 | 결과 |
| --- | --- | --- |
| 실습 환경 및 기본 계정 | `cat /etc/os-release \| grep PRETTY_NAME`, `whoami`, `id`, `ls -ld /srv` | `Ubuntu 26.04.1 LTS`, 계정 `x`(`27(sudo)` 포함), `/srv`는 `root:root` (`drwxr-xr-x`) — [4.1] |
| 실습 디렉토리 생성 및 소유권 | `ls -ld /srv/practice` | `drwxr-xr-x 2 x x 4096 Dec 17 20:43 /srv/practice` — [4.1] |
| 그룹 소속 확인 (`devuser`) | `id devuser` | `uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)` — [4.1] |
| 그룹 소속 확인 (`guestuser`) | `id guestuser` | `uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)` — [4.1] |
| 계정 전환 확인 (`devuser`, `guestuser`) | `su - devuser`, `whoami`, `su - guestuser`, `whoami` | 각각 `devuser`, `guestuser` 출력 후 `exit`로 로그아웃 확인 — [4.1] |
| 읽기 전용(`444`) 파일 삭제 1차 (디렉토리 `755`) | `ls -ld /srv/practice`, `ls -l`, `cat`, `rm -f`, `ls -l` | `readonly test` 읽기 성공, `rm -f` 후 `No such file or directory`로 삭제 확인 — [4.2] |
| 읽기 전용(`444`) 파일 삭제 2차 (디렉토리 `555`) | `chmod 555 /srv/practice`, `rm -f /srv/practice/readonly.txt`, `ls -l` | `rm: '/srv/practice/readonly.txt'을(를) 제거할 수 없습니다: 허가 거부`, 파일 잔존 — [4.2] |
| 공유 디렉토리 권한 설정 | `ls -ld /srv/practice/shared` | `drwxrws--- 2 x devteam 4096 Dec 17 22:52 /srv/practice/shared` (`2770`) — [4.3] |
| 공유 디렉토리 접근 (`devuser`, 성공) | `su - devuser` 후 `whoami`, `echo ... > memo.txt`, `cat`, `ls -l` | `memo.txt` 생성·열람 성공 (`-rw-rw-r-- 1 devuser devteam`) — [4.3] |
| 공유 디렉토리 접근 (`guestuser`, 거부) | `sudo -u guestuser cat /srv/practice/shared/memo.txt`, `touch .../memo2.txt`, `sudo -u devuser ls -l` | `cat`, `touch` 모두 `Permission denied`, `memo2.txt` 미생성 확인 — [4.3] |
| 프로세스 실행 계정 비교 | `sleep 300 &`, `sudo -b sleep 300`, `ps -eo user:20,pid,comm \| grep sleep` | `x` (`7378 sleep`)와 `root` (`7384 sleep`) 나란히 실행됨 — [4.4] |
| 일반 계정의 관리자 프로세스 종료 시도 | `kill 7384`, `ps -eo user:20,pid,comm \| grep sleep` | `bash: kill: (7384) - 명령을 허용하지 않음`, `root`의 `sleep` 유지 확인 — [4.4] |

## 2. rwx 권한 대응표 (실습 확인 기준)

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
| --- | --- | --- | --- | --- |
| 파일 | 파일 내용 읽기 (`readonly.txt`의 `cat` 성공) | 파일 내용 수정·생성 (실험 시 `w` 제거 상태라 비허용, 복구 시 `644`로 부여) | 파일 직접 실행 (실험 시 `x` 제거 상태라 비허용, `run.sh`에서 `u+x`로 부여 후 실행 성공) | 444 (복구 644, 실행 755) |
| 디렉토리 | 디렉토리 목록 조회 (실험 시 `r` 켜짐) | 내부 파일 생성·삭제 (`755`에서 삭제 성공, `555`에서 `w` 제거 시 삭제 거부) | 디렉토리 진입 (`cd`, `644`에서 `x` 제거 시 진입 거부) | 555 (기본 755, 공유 2770) |

## 3. 읽기 전용(444) 파일 삭제 실험 결과 및 원인 분석

| 시도 | 결과 |
| --- | --- |
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 상위 디렉토리가 `drwxr-xr-x`(`755`)일 때 `readonly.txt`(`-r--r--r--`)는 `cat`으로 `readonly test`가 읽혔고, `rm -f`는 메시지 없이 끝난 뒤 `ls -l`에서 `ls: cannot access '/srv/practice/readonly.txt': No such file or directory`가 출력되어 삭제됨 |
| 같은 이름의 읽기 전용 파일을 다시 만들고, 그 파일이 들어 있는 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | 상위 디렉토리를 `dr-xr-xr-x`(`555`)로 바꾸자 `rm -f` 실행 시 `rm: '/srv/practice/readonly.txt'을(를) 제거할 수 없습니다: 허가 거부`가 출력되었고, `ls -l`에서도 `-r--r--r--` 상태로 파일이 남아 있음 |

파일을 삭제하는 작업은 파일 자체의 내용을 바꾸는 것이 아니라 상위 디렉토리 목록에서 해당 파일 이름을 지우는 작업이다. 1차 시도에서는 `/srv/practice`에 `w` 권한이 있어 삭제됐고, 2차 시도에서는 `555`로 `w` 권한을 제거했기 때문에 삭제가 거부됐다.

한 줄 요약: 파일 삭제는 파일 자체의 쓰기 권한(`444`)이 아니라 **상위 디렉토리의 쓰기 권한(`w`)**으로 결정된다.

## 4. 명령어 및 출력 원문 기록

### 4.1 환경 확인 및 디렉토리·계정·그룹 생성과 소속 확인

실습 디렉토리와 계정·그룹은 아래 순서로 생성했고(오류 없이 완료되어 별도 출력 없음), 직후 `ls -ld`, `id`, `su -`로 상태를 확인했다.

- 디렉토리 생성 및 소유권 변경: `sudo mkdir -p /srv/practice`, `sudo chown x:x /srv/practice`
- 그룹 및 계정 생성: `sudo groupadd devteam`, `sudo useradd -m -s /bin/bash -G devteam devuser`, `sudo useradd -m -s /bin/bash guestuser`
- 전환용 암호 설정: `sudo passwd devuser`, `sudo passwd guestuser`

```text
x@Ubuntu:~$ cat /etc/os-release | grep PRETTY_NAME
whoami
id
ls -ld /srv
PRETTY_NAME="Ubuntu 26.04.1 LTS"
x
uid=1000(x) gid=1000(x) groups=1000(x),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),111(lpadmin),114(lxd)
drwxr-xr-x 2 root root 4096 Aug 26 18:14 /srv

x@Ubuntu:~$ ls -ld /srv/practice
drwxr-xr-x 2 x x 4096 Dec 17 20:43 /srv/practice

x@Ubuntu:~$ id devuser
id guestuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)

guestuser@Ubuntu:~$ su - devuser
비밀번호:
devuser@Ubuntu:~$ whoami
devuser
devuser@Ubuntu:~$ exit
로그아웃
guestuser@Ubuntu:~$ su - guestuser
비밀번호:
guestuser@Ubuntu:~$ whoami
guestuser
guestuser@Ubuntu:~$ exit
로그아웃
```

### 4.2 읽기 전용(444) 파일 삭제 실험

```text
x@Ubuntu:~$ echo "readonly test" > /srv/practice/readonly.txt
chmod 444 /srv/practice/readonly.txt
ls -ld /srv/practice
ls -l /srv/practice/readonly.txt
cat /srv/practice/readonly.txt
rm -f /srv/practice/readonly.txt
ls -l /srv/practice/readonly.txt
drwxr-xr-x 2 x x 4096 Dec 17 21:14 /srv/practice
-r--r--r-- 1 x x 14 Dec 17 21:14 /srv/practice/readonly.txt
readonly test
ls: cannot access '/srv/practice/readonly.txt': No such file or directory

x@Ubuntu:~$ echo "readonly test" > /srv/practice/readonly.txt
chmod 444 /srv/practice/readonly.txt
chmod 555 /srv/practice
ls -ld /srv/practice
ls -l /srv/practice/readonly.txt
rm -f /srv/practice/readonly.txt
ls -l /srv/practice/readonly.txt
dr-xr-xr-x 2 x x 4096 Dec 17 21:15 /srv/practice
-r--r--r-- 1 x x 14 Dec 17 21:15 /srv/practice/readonly.txt
rm: '/srv/practice/readonly.txt'을(를) 제거할 수 없습니다: 허가 거부
-r--r--r-- 1 x x 14 Dec 17 21:15 /srv/practice/readonly.txt

x@Ubuntu:~$ chmod 755 /srv/practice
rm -f /srv/practice/readonly.txt
ls -ld /srv/practice
drwxr-xr-x 2 x x 4096 Dec 17 21:15 /srv/practice
```

### 4.3 공유 디렉토리 그룹 경계 (`/srv/practice/shared`)

```text
x@Ubuntu:~$ sudo mkdir -p /srv/practice/shared
sudo chown x:devteam /srv/practice/shared
sudo chmod 2770 /srv/practice/shared
ls -ld /srv/practice/shared
[sudo: authenticate] 비밀번호:
drwxrws--- 2 x devteam 4096 Dec 17 22:52 /srv/practice/shared

x@Ubuntu:~$ su - devuser
비밀번호:
devuser@Ubuntu:~$ whoami
echo "hello devteam" > /srv/practice/shared/memo.txt
cat /srv/practice/shared/memo.txt
ls -l /srv/practice/shared
devuser
hello devteam
total 4
-rw-rw-r-- 1 devuser devteam 14 Dec 17 22:58 memo.txt
devuser@Ubuntu:~$ exit
로그아웃

x@Ubuntu:~$ sudo -u guestuser cat /srv/practice/shared/memo.txt
sudo -u guestuser touch /srv/practice/shared/memo2.txt
sudo -u devuser ls -l /srv/practice/shared
cat: /srv/practice/shared/memo.txt: Permission denied
touch: setting times of '/srv/practice/shared/memo2.txt': Permission denied
total 4
-rw-rw-r-- 1 devuser devteam 14 Dec 17 22:58 memo.txt
```

`/srv/practice/shared`의 `ls -ld` 출력은 `drwxrws--- 2 x devteam 4096 Dec 17 22:52 /srv/practice/shared`다. 소유자는 `x`, 그룹은 `devteam`이고 기타(others) 자리는 `---`로 닫혀 있다. `guestuser`는 `id` 확인 결과 `groups=1003(guestuser)`로 소유자도 `devteam` 소속도 아니기 때문에 마지막 `---` 자리가 적용되어 읽기와 쓰기가 모두 거부됐다.

### 4.4 프로세스 실행 계정 확인 및 종료 거부

```text
x@Ubuntu:~$ sudo -v
[sudo: authenticate] 비밀번호:
x@Ubuntu:~$ sleep 300 &
sudo -b sleep 300
sleep 1
ps -eo user:20,pid,comm | grep sleep
[1] 7378
x                    7378 sleep
root                 7384 sleep
x@Ubuntu:~$ kill 7384
bash: kill: (7384) - 명령을 허용하지 않음
x@Ubuntu:~$ ps -eo user:20,pid,comm | grep sleep
x                    7378 sleep
root                 7384 sleep
x@Ubuntu:~$ kill 7378
[1]+  종료됨               sleep 300
x@Ubuntu:~$ sudo kill 7384
x@Ubuntu:~$
```

## 5. 권한 운영 및 설계 판단

### 5.1 계정이 늘어날 때 그룹(`devteam`) 관리가 유리한 이유

팀원이 1명에서 10명, 50명으로 늘어난다고 가정하면, 개별 계정마다 권한을 따로 주는 방식과 그룹으로 묶어 관리하는 방식은 운영 부담과 누락 위험에서 크게 차이가 난다.

| 비교 기준 | 개별 계정별 권한 관리 | 그룹(`devteam`) 기반 관리 |
| --- | --- | --- |
| 신규 팀원 합류 | 공유 디렉토리와 파일마다 새 계정의 권한을 일일이 추가해야 함 | `usermod -aG devteam <계정>`으로 그룹 소속만 1회 추가하면 됨 |
| 팀원 이탈·부서 이동 | 계정이 포함된 모든 경로를 찾아 하나씩 권한을 회수해야 하며 누락 위험이 큼 | 그룹에서 제외(`gpasswd -d <계정> devteam`)하면 `shared` 전체 접근이 즉시 차단됨 |
| 새 파일 생성 시 일관성 | 생성한 계정의 기본 그룹이 붙어 다른 팀원이 수정하지 못할 수 있음 | `2770`의 `setgid`(`s`) 덕분에 새 파일(`memo.txt`)도 자동으로 `devteam` 그룹이 유지됨 |

### 5.2 같은 작업의 대체 명령과 선택 이유

| 작업 목적 | 선택한 명령 | 대체 명령 | 차이 및 선택 이유 |
| --- | --- | --- | --- |
| 다른 계정으로 접근 테스트 | `sudo -u guestuser cat ...` | `su - guestuser` 후 `cat ...` | `su -`는 대상 계정 비밀번호로 로그인 셸을 완전히 전환해 연속 작업(`devuser` 파일 생성·열람)에 적합하다. 반면 `sudo -u`는 단일 명령만 해당 계정으로 즉시 실행해 단발 거부 테스트를 빠르게 확인하고 로그로 남기기에 유리하다. |
| 권한 변경 | `chmod 644`, `chmod 2770` | `chmod u+x run.sh` (기호 표기) | 숫자 표기는 소유자·그룹·기타 전체 비트를 한 번에 고정해 재현성이 높다(`444`, `555`, `2770`). 기호 표기는 기존 권한을 건드리지 않고 필요한 비트 하나만 더하거나 뺄 때 실수가 적어 `run.sh` 복구에 사용했다. |
| 관리자 작업 수행 | `sudo mkdir`, `sudo kill 7384` | `sudo -i` 또는 `su -` (root 셸 진입) | `sudo <명령>`은 해당 명령 1건에만 일시적으로 관리자 권한을 부여한다. root 셸에 계속 머물면 실수로 일반 파일·프로세스를 건드릴 위험이 크고 일반 계정의 거부 상황도 재현할 수 없다. |

### 5.3 프로세스 실행 계정 확인이 중요한 이유와 일반 계정 작업 범위

- **실행 계정 확인 이유:** 프로세스는 실행한 계정의 권한으로만 파일에 접근하거나 다른 프로세스에 신호를 보낼 수 있다. `ps -eo user:20,pid,comm | grep sleep`에서 `x` 소유(`7378`)와 `root` 소유(`7384`)를 구분해야 어떤 프로세스가 어떤 자원에 접근할 수 있는지, 장애나 보안 사고 시 어떤 계정이 원인인지 파악할 수 있다.
- **일반 계정(`x`)으로 충분한 작업 (`sudo` 미사용):** `/srv/practice` 내부 파일 생성·읽기·삭제(`echo`, `cat`, `rm -f`), 본인 소유 파일 권한 변경(`chmod`), 스크립트 실행(`/srv/practice/run.sh`), 본인 소유 프로세스 종료(`kill 7378`).
- **`sudo`가 필요한 작업:** `/srv` 아래 최초 디렉토리 생성(`sudo mkdir`), 소유권 변경(`sudo chown`), 그룹·사용자 생성 및 암호 설정(`groupadd`, `useradd`, `passwd`), 다른 계정(`root`) 소유 프로세스 종료(`sudo kill 7384`).

### 5.4 최소 권한 원칙의 보안 이점과 실습 불편 사례

- **보안 이점 사례:** `/srv/practice/shared`를 `2770`으로 제한하고 일반 계정(`x`)을 기본으로 사용했기 때문에, 그룹 밖 `guestuser`의 무단 열람·생성이 차단됐고(`Permission denied`), `x` 계정으로는 `root` 소유 프로세스(`kill 7384`)도 실수로 종료되지 않았다(`명령을 허용하지 않음`).
- **실습 불편 사례:** `/srv/practice` 생성·소유권 변경마다 `sudo` 비밀번호를 입력해야 했고, `chmod 555 /srv/practice` 실험 뒤에는 삭제가 막혀 `chmod 755`로 다시 복구해야 했다. 또한 `root`로 띄운 `sleep 300`(`7384`)을 정리할 때도 일반 `kill 7384`가 거부되어 `sudo kill 7384`를 한 번 더 실행해야 했다.

### 5.5 과다권한 위험과 점검 위치

- **권한이 너무 넓을 때의 위험:**
  - 디렉토리나 파일에 기타(others) 쓰기·실행 권한(`777`, `666`)이 열리면 `guestuser` 같은 외부 계정이 내용을 변조·유출하거나 파일을 삭제할 수 있다. (파일 자체가 `444`여도 상위 디렉토리에 `w`가 열려 있으면 삭제된다.)
  - 실행 스크립트에 불필요한 `w` 권한이 있으면 타인이 내용을 바꿔 악성 명령을 삽입할 수 있다.
  - 일반 작업까지 `root` 권한으로 실행하면 오타나 실수 하나의 영향 범위가 시스템 전체와 타 계정 프로세스로 번진다.
- **점검 위치 및 확인 명령어:**
  - 공유·실습 디렉토리: `/srv/practice`, `/srv/practice/shared` (`ls -ld`, `ls -l` — 기타 자리 `---` 여부와 `setgid` `s` 비트 유지 여부 확인)
  - 실행 파일·민감 파일: `/srv/practice/run.sh`, `/srv/practice/secret.txt` (`ls -l` — 불필요한 `w`·`x` 비트 여부 확인)
  - 계정·그룹 소속: `id <계정>`, `/etc/group`의 `devteam`·`sudo` 행 (불필요한 계정이 그룹이나 `sudo`에 남아 있지 않은지 확인)
  - 실행 중인 프로세스: `ps -eo user:20,pid,comm` (일반 작업이 불필요하게 `root` 권한으로 실행되고 있지 않은지 확인)
