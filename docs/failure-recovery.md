# 🚀 권한 실패 3종의 재현과 복구 기록

### 🗂️ 4-4. 권한 거부 재현과 복구

대상은 `/srv/practice` 안으로 한정하고, 일반 계정으로 수행합니다.

리눅스의 권한은 소유자 → 그룹 → 기타 중 **처음 해당하는 한 부류**로만 검사합니다.(핵심).

---

#### (1) 읽기 거부

```bash
# 폴더 이동.
hcv70714678@GNIA-C202-D06:~$ cd /srv/practice/
hcv70714678@GNIA-C202-D06:/srv/practice$ 

# 파일 생성.
hcv70714678@GNIA-C202-D06:/srv/practice$ echo "secret" > read.txt
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 8
-rw-r--r-- 1 hcv70714678 hcv70714678 7 Dec 26 17:34 read.txt

# 소유자의 읽기권한('r') 제거.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u-r read.txt 
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 4
--w-r--r-- 1 hcv70714678 hcv70714678 7 Dec 26 17:34 read.txt

# 읽기거부 재현.
hcv70714678@GNIA-C202-D06:/srv/practice$ cat read.txt 
cat: read.txt: Permission denied

# whoami는 현재 로그인된 사용자의 계정 이름만 간단히 출력.
# id는 현재 사용자의 고유 번호(UID), 기본 그룹(GID), 그리고
# 속해 있는 모든 보조 그룹 목록까지 상세하게 출력하는 명령어.
hcv70714678@GNIA-C202-D06:/srv/practice$ whoami
hcv70714678
hcv70714678@GNIA-C202-D06:/srv/practice$ id
uid=1000(hcv70714678) gid=1000(hcv70714678) groups=1000(hcv70714678),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users),1001(docker)

# namei -l /경로/파일을 한 번만 실행하면 최상위 폴더(/)부터
# 목표 파일까지 어느 구간에서 권한(x 또는 r)이 끊겼는지 
# 한 번에 찾아낼 수 있습니다.
hcv70714678@GNIA-C202-D06:/srv/practice$ namei -l /srv/practice/read.txt 
f: /srv/practice/read.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x hcv70714678 root    practice
--w-r--r-- hcv70714678 hcv70714678 read.txt

# 읽기권한 복구.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u+r read.txt 
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 4
-rw-r--r-- 1 hcv70714678 hcv70714678 7 Dec 26 17:34 read.txt

# 파일 읽기.(정상).
hcv70714678@GNIA-C202-D06:/srv/practice$ cat read.txt 
secret
```

---

#### (2) 실행 거부

`run.sh`는 내 계정 이름을 출력하는 2줄짜리 셸 파일입니다. 종료 코드는 실행 **직후** `echo $?`로 확인합니다.

```bash
# run.sh 셸파일 생성.
hcv70714678@GNIA-C202-D06:/srv/practice$ printf '#!/bin/bash\nwhoami\n' > run.sh
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 4
-rw-r--r-- 1 hcv70714678 hcv70714678 19 Dec 26 18:00 run.sh

# 소유자에게 실행권한('x') 부여.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u+x run.sh

# 파일 실행.
hcv70714678@GNIA-C202-D06:/srv/practice$ ./run.sh 
hcv70714678
```

### 💡 echo $?

    바로 직전에 실행한 명령어가 성공했는지 실패했는지를 나타내는 종료 상태 코드(Exit Status)를 화면에 출력하는 명령어.

|출력값|	의미|	예시 상황|
|---|---|---|
|0|	성공 (정상 종료)|	ls, cat read.txt 등이 에러 없이 실행됨|
|1|	일반적인 에러|	cat read.txt에서 Permission denied 발생, 없는 파일 조회 등|
|2|	명령어 문법/옵션 오류|	ls --wrong-option처럼 잘못된 옵션을 넘겼을 때|
|126|	실행 권한 없음|	실행 파일에 +x 권한이 없을 때|
|127|	명령어를 찾을 수 없음|	오타가 있거나 설치되지 않은 명령어를 입력했을 때 (command not found)|

```bash
# 정상 실행 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ echo $?
0

# 모든 계정에서 실행권한('x') 제거.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod a-x run.sh
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 4
-rw-r--r-- 1 hcv70714678 hcv70714678 19 Dec 26 18:00 run.sh

# 거부 재현.
hcv70714678@GNIA-C202-D06:/srv/practice$ ./run.sh
bash: ./run.sh: Permission denied

# 실행 권한없음 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ echo $?
126

# 원인 확인.(실행권한('x') 없음)
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l run.sh 
-rw-r--r-- 1 hcv70714678 hcv70714678 19 Dec 26 18:00 run.sh

# 소유자에게 실행권한('x') 부여.(복구).
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u+x run.sh

# 파일 실행.
hcv70714678@GNIA-C202-D06:/srv/practice$ ./run.sh 
hcv70714678

# 정상 실행 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ echo $?
0
```

---

#### (3) 디렉토리 진입 거부

```bash
# locked 폴더 생성.
hcv70714678@GNIA-C202-D06:/srv/practice$ mkdir locked
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld locked/
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 26 18:22 locked/

# 파일 생성 및 읽기.
hcv70714678@GNIA-C202-D06:/srv/practice$ echo "note" > locked/note.txt
hcv70714678@GNIA-C202-D06:/srv/practice$ cat locked/note.txt 
note

# locked 폴더의 소유자의 실행권한('x') 제거.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u-x locked/
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld locked/
drw-r-xr-x 2 hcv70714678 hcv70714678 4096 Dec 26 18:23 locked/

# 거부 재현.
hcv70714678@GNIA-C202-D06:/srv/practice$ cd locked/
bash: cd: locked/: Permission denied

# 거부 재현.
hcv70714678@GNIA-C202-D06:/srv/practice$ cat locked/note.txt 
cat: locked/note.txt: Permission denied

# 거부 재현.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l locked/note.txt 
ls: cannot access 'locked/note.txt': Permission denied

# 원인 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld locked/
drw-r-xr-x 2 hcv70714678 hcv70714678 4096 Dec 26 18:23 locked/

# locked 디렉터리의 소유자 권한에 실행(x) 권한이 빠지고,
# 읽기·쓰기(rw-)만 설정되어 있기 때문.
hcv70714678@GNIA-C202-D06:/srv/practice$ namei -l /srv/practice/locked/note.txt 
f: /srv/practice/locked/note.txt
drwxr-xr-x root    root    /
drwxr-xr-x root    root    srv
drwxr-xr-x hcv70714678 root    practice
drw-r-xr-x hcv70714678 hcv70714678 locked
                            note.txt - Permission denied

# 실행권한 복구.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u+x locked
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld locked/
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 26 18:23 locked/

# 파일 읽기.(정상).
hcv70714678@GNIA-C202-D06:/srv/practice$ cat locked/note.txt 
note
```

---

### ✍ 같은 메시지의 원인 구분

|상황|	오류 메시지 원문|	확인 명령어|	판별한 원인|	복구 명령어|
|---|---|---|---|---|
|읽기 거부|	cat: read.txt: Permission denied|	ls -l, whoami, id, namei -l /srv/practice/read.txt|	파일 소유자(hcv70714678) 권한이 --w-로 설정되어 읽기(r) 권한이 없음|	chmod u+r read.txt
|실행 거부|	bash: ./run.sh: Permission denied|	echo $? (126), ls -l run.sh|	파일(run.sh) 권한이 -rw-r--r--로 모든 계정에 실행(x) 권한이 없음|	chmod u+x run.sh
|진입 거부|	bash: cd: locked/: Permission denied (cat: locked/note.txt: Permission denied, ls: cannot access 'locked/note.txt': Permission denied)|	ls -ld locked/, namei -l /srv/practice/locked/note.txt|	디렉터리(locked) 소유자(hcv70714678) 권한이 drw-로 설정되어 진입/통과(x) 권한이 없음|	chmod u+x locked


### 🔑 핵심원리 분석 (--w-r--r--)

```bash
hcv70714678@GNIA-C202-D06:/srv/practice/locked$ ls -l
total 4
--w-r--r-- 1 hcv70714678 hcv70714678 5 Dec 26 18:23 note.txt
hcv70714678@GNIA-C202-D06:/srv/practice/locked$ cat note.txt 
cat: note.txt: Permission denied
```

리눅스는 파일 접근 권한을 검사할 때 소유자(Owner) → 그룹(Group) → 기타 사용자(Others) 순서로 확인하며, 가장 먼저 일치하는 조건 하나만 적용하고 나머지 권한은 무시합니다.

• 소유자(hcv70714678) 권한: -w- (읽기 ❌, 쓰기 ⭕, 실행 ❌)

• 그룹(hcv70714678) 권한: r-- (읽기 ⭕, 쓰기 ❌, 실행 ❌)

• 기타(others) 권한: r-- (읽기 ⭕, 쓰기 ❌, 실행 ❌)

현재 접속한 hcv70714678 계정은 이 파일의 소유자이므로, 그룹이나 기타 사용자에게 읽기(r) 권한이 있더라도 무시되고, 소유자 권한인 -w-만 적용되어 파일 읽기 Permission denied 가 발생합니다.