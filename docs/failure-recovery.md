# 권한 관련 실패 3종 재현과 복구 기록

- 실습 환경: Ubuntu 26.04.1 LTS (일반 계정 `x`, `sudo` 미사용)
- 실습 범위: `/srv/practice` 내부

## 요약: 오류 원문 · 복구 명령 · 재확인 결과

| 실패 유형 (대상) | 오류 메시지 원문 | 복구 명령어 | 재확인 결과 |
| --- | --- | --- | --- |
| 읽기 거부 (`secret.txt`) | `cat: /srv/practice/secret.txt: Permission denied` | `chmod 644 /srv/practice/secret.txt` | `cat` 실행 시 `secret data` 출력 (`-rw-r--r--`) |
| 실행 거부 (`run.sh`) | `bash: /srv/practice/run.sh: 허가 거부` (종료 코드 `126`) | `chmod u+x /srv/practice/run.sh` | 실행 시 `x` 출력 (종료 코드 `0`) |
| 디렉토리 진입 거부 (`locked`) | `bash: cd: /srv/practice/locked: 허가 거부` | `chmod 755 /srv/practice/locked` | `cd` 진입 및 `note.txt`(`inside locked`) 읽기 성공 |

## 1. 읽기 거부 (`/srv/practice/secret.txt`)

- **한 줄 정리:** `cat: /srv/practice/secret.txt: Permission denied` -> `chmod 644 /srv/practice/secret.txt` -> `cat`으로 `secret data` 출력 확인 (`-rw-r--r--`)
- **재현 조건:** 파일 권한을 `000`(`----------`)으로 변경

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

- **한 줄 정리:** `bash: /srv/practice/run.sh: 허가 거부` (종료 코드 `126`) -> `chmod u+x /srv/practice/run.sh` -> 실행 시 `x` 출력 및 종료 코드 `0` 확인
- **재현 조건:** 2줄 셸 파일 생성 후 권한을 `755` -> `644`(`-rw-r--r--`)로 변경하여 소유자 `x` 제거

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

- **한 줄 정리:** `bash: cd: /srv/practice/locked: 허가 거부` -> `chmod 755 /srv/practice/locked` -> `cd` 진입 및 `inside locked` 출력 확인
- **재현 조건:** 디렉토리 권한을 `644`(`drw-r--r--`)로 변경하여 `r`은 남기고 `x`만 제거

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

1. `whoami` / `id`로 현재 명령어를 실행하는 계정과 소속 그룹을 확인한다.
2. 파일은 `ls -l`, 디렉토리는 `ls -ld`로 유형(`-`/`d`)과 소유자·그룹·권한 9자리를 확인한다.
3. 권한 검사는 **소유자 -> 그룹 -> 기타** 중 처음 맞는 한 부류에서만 끝나므로, 일치하는 자리의 빠진 비트만 보고 원인을 판별한다.

| 대상 | 유형 | 당시 권한 | 적용 부류(처음 일치) · 빠진 비트 | 원인 판별 |
| --- | --- | --- | --- | --- |
| `secret.txt` | `-` (파일) | `----------` | 소유자(`x`) · `r` 없음 | 읽기 거부 |
| `run.sh` | `-` (파일) | `-rw-r--r--` | 소유자(`x`) · `x` 없음 | 실행 거부 (`$?` = `126`) |
| `locked` | `d` (디렉토리) | `drw-r--r--` | 소유자(`x`) · `x` 없음 | 디렉토리 진입 거부 |
