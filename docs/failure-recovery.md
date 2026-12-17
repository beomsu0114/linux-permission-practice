# 권한 관련 실패 3종 재현과 복구 기록

- 실습 환경: Ubuntu 26.04.1 LTS (일반 계정 `x`, `sudo` 미사용)
- 실습 범위: `/srv/practice` 내부

## 1. 읽기 거부 (`/srv/practice/secret.txt`)

- **재현 조건:** 파일 권한을 `000`(`----------`)으로 변경
- **오류 메시지 원문:** `cat: /srv/practice/secret.txt: Permission denied`
- **복구 명령어:** `chmod 644 /srv/practice/secret.txt`

```text
x@Ubuntu:~$ echo "secret data" > /srv/practice/secret.txt
chmod 000 /srv/practice/secret.txt
cat /srv/practice/secret.txt
ls -l /srv/practice/secret.txt
chmod 644 /srv/practice/secret.txt
cat /srv/practice/secret.txt
ls -l /srv/practice/secret.txt
cat: /srv/practice/secret.txt: Permission denied
---------- 1 x x 12 Dec 17 23:17 /srv/practice/secret.txt
secret data
-rw-r--r-- 1 x x 12 Dec 17 23:17 /srv/practice/secret.txt
```

## 2. 실행 거부 (`/srv/practice/run.sh`)

- **재현 조건:** 2줄 셸 파일 생성 후 권한을 `755` -> `644`(`-rw-r--r--`)로 변경하여 소유자 `x` 제거
- **오류 메시지 원문:** `bash: /srv/practice/run.sh: 허가 거부` (종료 코드 `126`)
- **복구 명령어:** `chmod u+x /srv/practice/run.sh` (종료 코드 `0`)

```text
x@Ubuntu:~$ printf '#!/bin/bash\nwhoami\n' > /srv/practice/run.sh
cat /srv/practice/run.sh
chmod 755 /srv/practice/run.sh
/srv/practice/run.sh
echo $?
chmod 644 /srv/practice/run.sh
ls -l /srv/practice/run.sh
/srv/practice/run.sh
echo $?
chmod u+x /srv/practice/run.sh
/srv/practice/run.sh
echo $?
#!/bin/bash
whoami
x
0
-rw-r--r-- 1 x x 19 Dec 17 23:18 /srv/practice/run.sh
bash: /srv/practice/run.sh: 허가 거부
126
x
0
```

## 3. 디렉토리 진입 거부 (`/srv/practice/locked`)

- **재현 조건:** 디렉토리 권한을 `644`(`drw-r--r--`)로 변경하여 `r`은 남기고 `x`만 제거
- **오류 메시지 원문:** `bash: cd: /srv/practice/locked: 허가 거부`
- **복구 명령어:** `chmod 755 /srv/practice/locked`

```text
x@Ubuntu:~$ mkdir -p /srv/practice/locked
echo "inside locked" > /srv/practice/locked/note.txt
chmod 644 /srv/practice/locked
cd /srv/practice/locked
ls -ld /srv/practice/locked
chmod 755 /srv/practice/locked
cd /srv/practice/locked && pwd && cat note.txt
cd ~
bash: cd: /srv/practice/locked: 허가 거부
drw-r--r-- 2 x x 4096 Dec 17 23:20 /srv/practice/locked
/srv/practice/locked
inside locked
```

## 4. 같은 오류 메시지의 원인을 구분하는 점검 절차

세 상황 모두 `Permission denied` 또는 `허가 거부`로 같은 문구가 나오지만, 아래 순서로 확인해 원인을 구분한다.

1. `whoami`, `id`로 현재 명령어를 실행하는 계정과 소속 그룹을 확인한다.
2. 대상이 파일이면 `ls -l`, 디렉토리이면 `ls -ld`로 맨 앞 글자(`-` 일반 파일, `d` 디렉토리), 소유자/그룹, 권한 9자리를 확인한다.
3. 권한 검사는 **소유자 -> 그룹 -> 기타** 순서에서 처음 맞는 한 부류에서만 끝난다. 이번 3종은 모두 소유자(`x`)와 일치하므로 앞 세 자리(`owner`)만 보고 판단한다.
   - `secret.txt`: `-` (파일), `----------` -> 읽기(`r`) 없음 -> 읽기 거부
   - `run.sh`: `-` (파일), `-rw-r--r--` -> 실행(`x`) 없음 -> 실행 거부 (`echo $?`가 `126`)
   - `locked`: `d` (디렉토리), `drw-r--r--` -> 진입(`x`) 없음 -> 디렉토리 진입 거부
