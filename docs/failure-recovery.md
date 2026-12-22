# 권한 실패 3종의 재현과 복구 기록

> **▶ 직접 실행**은 내 서버의 출력을 텍스트로 붙여넣고, **✍ 직접 작성**은 내 말로 쓴다. 참고값은 내 결과로 확인한 뒤 고친다.

준비: `/srv/practice`를 만들고 일반 계정으로 수행한다. (`checklist.md`의 4-0 참고)

### 4-4. 권한 거부 재현과 복구

대상은 `/srv/practice` 안으로 한정하고, 일반 계정으로 수행한다. 권한은 소유자 → 그룹 → 기타 중 **처음 해당하는 한 부류**로만 검사한다.

#### (1) 읽기 거부

**▶ 직접 실행**
```bash
cd /srv/practice
echo "secret" > read.txt
chmod u-r read.txt
cat read.txt                  # 거부 재현
whoami; id                    # 원인 확인
ls -l read.txt
namei -l /srv/practice/read.txt
chmod u+r read.txt            # 복구
cat read.txt
```
```text
(여기에 출력 붙여넣기)
```

#### (2) 실행 거부

`run.sh`는 내 계정 이름을 출력하는 2줄짜리 셸 파일이다. 종료 코드는 실행 **직후** `echo $?`로 확인한다.

**▶ 직접 실행**
```bash
cd /srv/practice
printf '#!/bin/bash\nwhoami\n' > run.sh
chmod u+x run.sh
./run.sh
echo $?
chmod a-x run.sh
./run.sh                      # 거부 재현
echo $?
ls -l run.sh                  # 원인 확인
chmod u+x run.sh              # 복구
./run.sh
echo $?
```
```text
(여기에 출력 붙여넣기)
```

#### (3) 디렉토리 진입 거부

**▶ 직접 실행**
```bash
cd /srv/practice
mkdir locked
echo "note" > locked/note.txt
chmod u-x locked
cd locked                     # 거부 재현
cat locked/note.txt           # 거부 재현
ls -l locked/note.txt
ls -ld locked                 # 원인 확인
namei -l /srv/practice/locked/note.txt
chmod u+x locked              # 복구
cat locked/note.txt
```
```text
(여기에 출력 붙여넣기)
```

#### 같은 메시지의 원인 구분

**✍ 직접 작성**

| 상황 | 오류 메시지 원문 | 확인 명령어 | 판별한 원인 | 복구 명령어 |
|---|---|---|---|---|
| 읽기 거부 | | | | |
| 실행 거부 | | | | |
| 진입 거부 | | | | |

점검 절차 (어떤 순서로 무엇을 보고 원인을 좁혔는가):

>
