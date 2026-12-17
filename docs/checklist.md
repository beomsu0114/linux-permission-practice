# 계정과 권한 점검 체크리스트

- 실습 환경: Ubuntu 26.04.1 LTS (일반 계정 `x`, `sudo` 그룹 소속)
- 실습 경로: `/srv/practice`

## 1. 점검 체크리스트

| 항목 | 확인 명령어 | 결과 |
| --- | --- | --- |
| 실습 환경 및 기본 계정 | `cat /etc/os-release \| grep PRETTY_NAME`, `whoami`, `id`, `ls -ld /srv` | `Ubuntu 26.04.1 LTS`, 계정 `x`(`sudo` 포함), `/srv`는 `root:root` (`drwxr-xr-x`) |
| 실습 디렉토리 생성 및 소유권 | `ls -ld /srv/practice` | `drwxr-xr-x 2 x x 4096 Dec 17 20:43 /srv/practice` |
| 그룹 소속 확인 (`devuser`) | `id devuser` | `uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)` (`devteam` 포함) |
| 그룹 소속 확인 (`guestuser`) | `id guestuser` | `uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)` (`devteam` 미포함) |
| 계정 전환 확인 (`devuser`, `guestuser`) | `su - devuser`, `whoami`, `su - guestuser`, `whoami` | 각각 `devuser`, `guestuser` 출력 후 `exit`로 로그아웃 확인 |
| 읽기 전용(`444`) 파일 삭제 1차 (디렉토리 `755`) | `ls -ld /srv/practice`, `ls -l /srv/practice/readonly.txt`, `cat`, `rm -f`, `ls -l` | 파일 내용(`readonly test`) 읽기 성공, `rm -f` 후 `No such file or directory`로 삭제 확인 |
| 읽기 전용(`444`) 파일 삭제 2차 (디렉토리 `555`) | `chmod 555 /srv/practice`, `rm -f /srv/practice/readonly.txt`, `ls -l` | `rm: '/srv/practice/readonly.txt'을(를) 제거할 수 없습니다: 허가 거부`, 파일 그대로 잔존 |
| 공유 디렉토리 권한 설정 | `ls -ld /srv/practice/shared` | `drwxrws--- 2 x devteam 4096 Dec 17 22:52 /srv/practice/shared` (`2770`) |
| 공유 디렉토리 접근 (`devuser`, 성공) | `su - devuser` 후 `whoami`, `echo ... > memo.txt`, `cat`, `ls -l` | `memo.txt` 생성·읽기 성공 (`-rw-rw-r-- 1 devuser devteam`) |
| 공유 디렉토리 접근 (`guestuser`, 거부) | `sudo -u guestuser cat /srv/practice/shared/memo.txt`, `touch .../memo2.txt`, `sudo -u devuser ls -l` | `cat`, `touch` 모두 `Permission denied`, `memo2.txt` 미생성 확인 |
| 프로세스 실행 계정 비교 | `sleep 300 &`, `sudo -b sleep 300`, `ps -eo user:20,pid,comm \| grep sleep` | `x` (`7378 sleep`)와 `root` (`7384 sleep`) 나란히 실행됨 |
| 일반 계정의 관리자 프로세스 종료 시도 | `kill 7384`, `ps -eo user:20,pid,comm \| grep sleep` | `bash: kill: (7384) - 명령을 허용하지 않음`, `root`의 `sleep` 유지 확인 |

---

## 2. rwx 권한 대응표 (실습 확인 기준)

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
| --- | --- | --- | --- | --- |
| 파일 | 파일 내용 읽기 (`readonly.txt`의 `cat` 성공) | 파일 내용 수정·생성 (실험 시 `w` 제거 상태라 비허용, 복구 시 `644`로 부여) | 파일 직접 실행 (실험 시 `x` 제거 상태라 비허용, `run.sh`에서 `u+x`로 부여 후 실행 성공) | 444 (복구 644, 실행 755) |
| 디렉토리 | 디렉토리 목록 조회 (실험 시 `r` 켜짐) | 내부 파일 생성·삭제 (`755`에서 삭제 성공, `555`에서 `w` 제거 시 삭제 거부) | 디렉토리 진입 (`cd`, `644`에서 `x` 제거 시 진입 거부) | 555 (기본 755, 공유 2770) |

---

## 3. 읽기 전용(444) 파일 삭제 실험 결과 및 원인 분석

| 시도 | 결과 |
| --- | --- |
| 실습 디렉토리에 읽기 전용 파일을 만들고 삭제해 본다 | 상위 디렉토리가 `drwxr-xr-x`(`755`)일 때 `readonly.txt`(`-r--r--r--`)는 `cat`으로 `readonly test`가 읽혔고, `rm -f`는 메시지 없이 끝난 뒤 `ls -l`에서 `ls: cannot access '/srv/practice/readonly.txt': No such file or directory`가 출력되어 삭제됨 |
| 같은 이름의 읽기 전용 파일을 다시 만들고, 그 파일이 들어 있는 디렉토리의 쓰기 권한을 제거한 뒤 삭제해 본다 | 상위 디렉토리를 `dr-xr-xr-x`(`555`)로 바꾸자 `rm -f` 실행 시 `rm: '/srv/practice/readonly.txt'을(를) 제거할 수 없습니다: 허가 거부`가 출력되었고, `ls -l`에서도 `-r--r--r--` 상태로 파일이 남아 있음 |

**두 시도의 결과가 달랐던 이유 (직접 작성할 부분 — 본인 말로 수정하세요):**
파일을 삭제하는 작업은 파일 자체의 내용을 바꾸는 것이 아니라 상위 디렉토리의 목록에서 해당 파일 이름을 지우는 작업이다. 따라서 파일 자체의 쓰기 권한(`444`, `w` 없음)이 아니라 파일이 들어 있는 **상위 디렉토리의 쓰기 권한(`w`)**이 삭제 가능 여부를 결정한다. 1차 시도에서는 `/srv/practice`에 `w` 권한이 있어 삭제됐고, 2차 시도에서는 `555`로 `w`를 제거했기 때문에 삭제가 거부됐다.

---

## 4. 명령어 및 출력 원문 기록

### 4.1 환경 및 계정·그룹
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

**그룹 경계 분석 (직접 작성할 부분 — 본인 말로 수정하세요):**
`/srv/practice/shared`의 권한은 `drwxrws---`이고 소유자는 `x`, 그룹은 `devteam`이다. `guestuser`는 소유자도 아니고 `devteam` 그룹 소속도 아니므로 **소유자·그룹·기타 중 마지막 '기타(others)' 자리(`---`)**가 적용되어 읽기와 쓰기(진입 포함)가 모두 거부됐다.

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

**실행 계정과 `sudo` 사용 범위 (직접 작성할 부분 — 본인 말로 수정하세요):**
프로세스는 실행한 계정의 권한으로 동작한다. 일반 계정(`x`)으로 실행한 `sleep`(`7378`)은 본인 소유이므로 종료할 수 있지만, `sudo`로 실행한 `sleep`(`7384`)은 `root` 소유라서 일반 계정으로 `kill`하면 거부된다. 따라서 `sudo`는 `/srv` 아래 디렉토리 생성, 계정·그룹 관리, 관리자 프로세스 제어처럼 꼭 필요한 작업에만 최소한으로 써야 한다.
