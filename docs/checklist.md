# 🚀 계정과 권한 점검 체크리스트

> **▶ 직접 실행**은 내 서버의 출력을 텍스트로 붙여넣고, **✍ 직접 작성**은 내 말로 쓴다. 참고값은 내 결과로 확인한 뒤 고친다.

## 🗂️ 점검 체크리스트

**✍ 직접 작성**: 아래의 출력을 근거로 결과를 요약한다. 공유 디렉토리는 `devuser`로 전환한 뒤 확인한다.

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 사용자·그룹 생성과 소속 | `id devuser`, `id guestuser` | |
| 계정 전환 | `su - devuser`, `whoami` | |
| 실습 디렉토리 권한 | `ls -ld /srv/practice` | |
| 읽기 전용 파일 삭제 2회 | `rm`, `rm -f`, `ls -l` | |
| 공유 디렉토리 권한 | `ls -ld /srv/practice/shared` | |
| 그룹 안 계정 접근 | `cat`, `ls -l` | |
| 그룹 밖 계정 접근 | `cat`, `touch` | |
| 읽기 권한 복구 | `ls -l read.txt` | |
| 실행 권한 복구 | `ls -l run.sh`, `echo $?` | |
| 진입 권한 복구 | `ls -ld locked` | |
| 프로세스 실행 계정 | `ps -eo user:20,pid,comm` | |

<!-- 굵은줄 표시: $\rule{350px}{1px}$ -->

### 🗂️ 4-0. 준비

환경은 Ubuntu 22.04 또는 동등한 리눅스 1대이며, `sudo`가 가능한 일반 계정으로 시작한다.

컨테이너라면 `--cap-add NET_ADMIN`, 포트 20022·15034를 지정해 만들고, root로 `sudo`, `procps`를 설치한 뒤 일반 계정을 만든다.

`/srv`는 관리자 소유(root)이므로 `sudo`로 만들고 소유자를 내 계정(hcv70714678)으로 바꾼다.

```bash
# /srv 소유자 확인.
hcv70714678@GNIA-C202-D06:~$ ls -al /srv
total 8
drwxr-xr-x  2 root root 4096 Mar  9  2026 .
drwxr-xr-x 19 root root 4096 Dec 22 19:38 ..

# /srv/practice 폴더 생성.
hcv70714678@GNIA-C202-D06:~$ sudo mkdir /srv/practice
[sudo] password for hcv70714678:
hcv70714678@GNIA-C202-D06:~$ ls -al /srv/practice
total 8
drwxr-xr-x 2 root root 4096 Dec 22 19:51 .
drwxr-xr-x 3 root root 4096 Dec 22 19:51 ..

# 소유자를 내계정으로 변경함.(주의: 공백있음)
hcv70714678@GNIA-C202-D06:~$ sudo chown "hcv70714678": /srv/practice
hcv70714678@GNIA-C202-D06:~$ ls -al /srv/practice
total 8
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 19:51 .
drwxr-xr-x 3 root        root        4096 Dec 22 19:51 ..

# 파일권한 변경.
hcv70714678@GNIA-C202-D06:~$ chmod 755 /srv/practice
hcv70714678@GNIA-C202-D06:~$ ls -al /srv/practice
total 8
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 19:51 .
drwxr-xr-x 3 root        root        4096 Dec 22 19:51 ..

# 폴더권한 확인.
hcv70714678@GNIA-C202-D06:~$ ls -ld /srv/practice
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 19:51 /srv/practice
```

### 🗂️ 4-1. 계정과 그룹 생성

리눅스 시스템에서 협업용 그룹(devteam)을 만들고, 두 명의 새로운 사용자(devuser, guestuser)를 생성한 뒤, 그중 한 명(devuser)만 해당 그룹에 소속시키는 과정.

`devuser`는 `devteam` 그룹 안, `guestuser`는 그룹 밖 계정이다.

```bash
# 'devteam'이라는 이름의 새로운 사용자 그룹을 생성
hcv70714678@GNIA-C202-D06:~$ sudo groupadd devteam

# 전체 그룹목록 확인.
hcv70714678@GNIA-C202-D06:~$ cat /etc/group
root:x:0:
daemon:x:1:
bin:x:2:
sys:x:3:
netdev:x:117:
hcv70714678:x:1000:
devteam:x:1001:

# 특정 그룹(devteam)만 검색해서 확인.
hcv70714678@GNIA-C202-D06:~$ grep devteam /etc/group
devteam:x:1001:

# 'devuser'라는 새 계정을 만듦.
# -m: /home/devuser 경로에 개인 홈 디렉터리를 함께 생성.
# -s /bin/bash: 로그인 시 기본으로 사용할 셸(명령어 해석기)을 bash로 지정.
hcv70714678@GNIA-C202-D06:~$ sudo useradd -m -s /bin/bash devuser
hcv70714678@GNIA-C202-D06:~$ sudo useradd -m -s /bin/bash guestuser

# 'devuser' 와 'guestuser' 의 비밀번호를 설정.
hcv70714678@GNIA-C202-D06:~$ sudo passwd devuser
New password:
Retype new password:
passwd: password updated successfully
hcv70714678@GNIA-C202-D06:~$ sudo passwd guestuser
New password:
Retype new password:
passwd: password updated successfully

# 기존 사용자(devuser)의 설정을 수정(usermod)하여 devteam 그룹에 추가.
# -aG (append Group): 기존에 속해 있던 기본 그룹을 유지하면서(-a) 새로운 보조 그룹(-G)에 추가로 가입.
hcv70714678@GNIA-C202-D06:~$ sudo usermod -aG devteam devuser

# 'devuser' 가 속한 그룹 확인.
hcv70714678@GNIA-C202-D06:~$ groups devuser
devuser : devuser devteam
```

** 그룹 소속 확인 **
```bash
hcv70714678@GNIA-C202-D06:~$ id devuser
uid=1001(devuser) gid=1002(devuser) groups=1002(devuser),1001(devteam)
hcv70714678@GNIA-C202-D06:~$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)
id guestuser
```

** 계정 전환 확인 **

    앞서 만든 'devuser'와 'guestuser' 계정으로 각각 로그인(전환)하여 현재 계정이 정상적으로 바뀌었는지 확인한 뒤, 다시 원래의 기본 계정으로 돌아오는 테스트 과정.

    💡[참고: devuser 비밀번호는 1234, guestuser 비밀번호는 5678]

```bash
# 'devuser' 계정으로 로그인.
# - (하이픈): 단순 전환이 아니라 devuser의 홈 디렉터리(/home/devuser)로 이동하고, 해당 계정의 환경 설정까지 완전히 불러와 새로 로그인한 것과 같은 상태로 만듦.
hcv70714678@GNIA-C202-D06:~$ su - devuser
Password:
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.18.58.1-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Tue Dec 22 20:26:20 KST 2026

  System load:  0.08                Processes:             31
  Usage of /:   0.1% of 1006.85GB   Users logged in:       1
  Memory usage: 2%                  IPv4 address for eth0: 172.24.223.44
  Swap usage:   0%

  => /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2 is using 100.0%
     of 96MB

This message is shown once a day. To disable it please create the
/home/devuser/.hushlogin file.

# "내가 누구인가?"라는 뜻으로, 현재 터미널에 로그인되어 있는 사용자 계정 이름을 화면에 출력.
devuser@GNIA-C202-D06:~$ whoami
devuser

# 현재 로그인된 'devuser' 세션을 종료(로그아웃)하고, 다시 원래의 기본 계정으로 되돌아감.
devuser@GNIA-C202-D06:~$ exit
logout
hcv70714678@GNIA-C202-D06:~$

# 'guestuser' 계정으로 로그인.
hcv70714678@GNIA-C202-D06:~$ su - guestuser
Password:
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 6.18.58.1-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Tue Dec 22 20:36:49 KST 2026

  System load:  0.03                Processes:             31
  Usage of /:   0.1% of 1006.85GB   Users logged in:       1
  Memory usage: 2%                  IPv4 address for eth0: 172.24.223.44
  Swap usage:   0%

  => /usr/src/linux-headers-6.18.58.1-microsoft-standard-WSL2 is using 100.0%
     of 96MB

This message is shown once a day. To disable it please create the
/home/guestuser/.hushlogin file.
guestuser@GNIA-C202-D06:~$ whoami
guestuser
guestuser@GNIA-C202-D06:~$ exit
logout
hcv70714678@GNIA-C202-D06:~$
```

### 🗂️ 4-2. 읽기 전용 파일 삭제 실험

    파일을 생성한 뒤 '읽기 전용(444)'으로 권한을 변경하고, 그럼에도 불구하고 해당 파일이 삭제(rm)되는 현상을 통해 '파일 삭제 권한은 파일 자체가 아니라 상위 폴더에 있다'는 리눅스의 핵심 원리를 확인하는 실습.

    권한 `444` 파일을 두 번 삭제해 보고 결과를 비교한다. 두 시도 모두 내 일반 계정으로 한다.

#### 📒 시도 1 (그대로 삭제)
```bash
# /srv/practice/ 폴더로 이동.
hcv70714678@GNIA-C202-D06:~$ cd /srv/practice/
hcv70714678@GNIA-C202-D06:/srv/practice$

# 현재 터미널에 로그인되어 있는 사용자 계정 이름을 화면에 출력.
hcv70714678@GNIA-C202-D06:/srv/practice$ whoami
hcv70714678

# 
hcv70714678@GNIA-C202-D06:/srv/practice$ echo "test" > readonly.txt
hcv70714678@GNIA-C202-D06:/srv/practice$ cat readonly.txt
test

# "test"라는 글자가 담긴 readonly.txt 파일을 현재 위치에 생성.
echo "test" > readonly.txt

# 'readonly.txt' 파일의 권한을 444 (r--r--r--)로 변경함.
# 소유자, 그룹, 기타 사용자 모두 읽기(4)만 가능하고 쓰기·수정은 불가능한 상태.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod 444 readonly.txt
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 hcv70714678 hcv70714678 5 Dec 22 20:42 readonly.txt

# 현재 폴더(.) 자체의 권한을 확인. 보통 소유자에게 쓰기(w) 권한이 부여되어 있슴.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld .
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 20:42 .

# 읽기 전용으로 만든 'readonly.txt' 파일을 삭제함. 쓰기 권한이 없기 때문에
# "쓰기 금지된 일반 파일 readonly.txt을(를) 지울까요?"라고 한 번 되묻는데, y를 입력하면 정상적으로 삭제됨.
hcv70714678@GNIA-C202-D06:/srv/practice$ rm readonly.txt
rm: remove write-protected regular file 'readonly.txt'? y

# 'readonly.txt' 파일이 실제로 삭제되었는지 최종 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 0
hcv70714678@GNIA-C202-D06:/srv/practice$
```

#### 📒 시도 2 (상위 디렉터리의 쓰기 권한 제거 후 삭제)
```bash
hcv70714678@GNIA-C202-D06:/srv/practice$ echo "test" > readonly.txt

# 'readonly.txt' 파일권한 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -al readonly.txt
-rw-r--r-- 1 hcv70714678 hcv70714678 5 Dec 22 21:16 readonly.txt
```

### * _*chmod u-w /srv/practice*_
/srv/practice 디렉터리에서 소유자(User)의 쓰기(Write) 권한을 제거하라는 리눅스 명령.

명령어를 구성하는 각 요소의 의미는 다음과 같습니다.

• chmod: 파일이나 디렉터리의 권한(모드)을 변경하는 명령어 (change mode)

• u: 대상 지정 — 소유자(User)를 의미합니다.  
    • u: 소유자 (user)  
    • g: 그룹 (group)  
    • o: 기타 사용자 (others)  
    • a: 모든 사용자 (all)  

• -: 동작 지정 — 해당 권한을 제거합니다. (+는 추가, =는 지정)

• w: 권한 종류 — 쓰기(Write) 권한을 의미합니다.  
    • r: 읽기 (read)  
    • w: 쓰기 (write)  
    • x: 실행 및 디렉터리 접근 (execute)  

• /srv/practice: 권한을 변경할 대상 경로입니다.

```bash
# 디렉터리의 "소유자의 쓰기권한" 변경.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u-w /srv/practice

# 디렉터리의 소유자 권한 확인.('.' 이나 디렉터리명은 동일함).
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld .
dr-xr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 21:16 .
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld /srv/practice/
dr-xr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 21:16 /srv/practice/

# readonly.txt 파일의 소유자 권한 확인.(w:있음).
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l readonly.txt
-rw-r--r-- 1 hcv70714678 hcv70714678 5 Dec 22 21:16 readonly.txt

# readonly.txt 파일 삭제. -> "권한이 거부되었습니다"
# chmod u-w /srv/practice로 디렉터리에 대한 쓰기(w) 권한을 뺐기 때문에,
# 이후 해당 디렉터리 안에 새 파일을 만들거나(touch, mkdir), 수정하거나, 삭제하려고 할 때
# 소유자 본인에게도 Permission denied가 뜹니다.(중요).
hcv70714678@GNIA-C202-D06:/srv/practice$ rm -rf readonly.txt
rm: cannot remove 'readonly.txt': Permission denied

# 디렉터리 접근권한 다시 변경함.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u+w /srv/practice/

# 디렉터리 접근권한 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld /srv/practice/
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 21:16 /srv/practice/
```

#### 📒 결과 비교

| 시도 | 파일이 남았는가 | 거부 메시지 |
|---|---|---|
| 1. 그대로 삭제 | 남지 않음 (확인 물음에 `y` 입력 후 삭제) | 없음 |
| 2. 디렉토리 쓰기 권한 제거 후 삭제 | 남음 | `rm: cannot remove 'readonly.txt': Permission denied` |

#### ✍ $\color{red}{\text{두 결과가 달랐던 이유}}$

> #### _리눅스에서 파일의 생성·삭제·교체는 파일 자체의 권한이 아니라, 상위 디렉터리(/srv/practice)의 "쓰기(w)" 권한에 의해 결정됨._

#### ✍ $\color{red}{\text{rwx 대응표}}$

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 읽기 (`cat`) | 내용 수정 (`>>`) | 직접 실행 (`./파일`, 셸 파일은 r도 필요) | 444 (r만 켜짐) |
| 디렉토리 | 이름 목록 보기 (`ls`) | 파일 생성·삭제 (x도 필요) | 진입 (`cd`), 안의 파일 접근 | 555 (r, x 켜짐, w 꺼짐) |

### 🗂️ 4-3. 공유 디렉토리 그룹 경계

`/srv/practice/shared`는 `devteam` 구성원만 읽고 쓰게 한다. `2770`의 `770`은 소유자와 그룹만 rwx를 허용하고, 앞의 `2`(setgid)는 안에 만든 파일이 `devteam` 그룹을 이어받게 한다.

```bash
mkdir /srv/practice/shared
sudo chown root:devteam /srv/practice/shared
sudo chmod 2770 /srv/practice/shared
```

**▶ 직접 실행**: 그룹 안 계정 (성공)
```bash
su - devuser
whoami
ls -ld /srv/practice/shared
echo "hello" > /srv/practice/shared/memo.txt
cat /srv/practice/shared/memo.txt
ls -l /srv/practice/shared
exit
```
```text
(여기에 출력 붙여넣기)
```

**▶ 직접 실행**: 그룹 밖 계정 (거부)
```bash
su - guestuser
whoami
ls /srv/practice/shared
cat /srv/practice/shared/memo.txt
touch /srv/practice/shared/memo2.txt
exit
sudo -u devuser ls -l /srv/practice/shared   # memo2.txt가 안 생겼는지 확인
```
```text
(여기에 출력 붙여넣기)
```

**✍ 직접 작성**: 소유자, 그룹, 기타 중 어느 자리가 `guestuser`를 거부했는가? 그렇게 판단한 이유는?

> ㄹㅇㅁㄹㅇㅁㄹㅇ

### 4-5. 프로세스 실행 계정 확인

프로세스는 실행한 계정의 권한으로 동작한다.

**▶ 직접 실행**
```bash
sleep 300 &
sudo -v                       # 비밀번호를 먼저 입력
sudo sleep 300 &
ps -eo user:20,pid,comm | grep sleep
kill <root가_실행한_sleep의_PID>    # 거부 메시지 확인
```
```text
(여기에 출력 붙여넣기)
```

확인이 끝나면 `sudo kill <PID>`와 `kill %1`로 정리한다.

**✍ 직접 작성**: 두 프로세스의 차이, `kill`이 거부된 이유, `sudo`를 써야 하는 범위

> ㄹㅇㅁㄹㅇㅁ
