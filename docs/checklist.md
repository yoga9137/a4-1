# 🚀 계정과 권한 점검 체크리스트

## 🗝️ 핵심

> **▶ 리눅스 명령어 ls(목록보기)를 실행하려면** 권한에 'r', 'x' 속성이 있어야 되고,
rm(삭제)를 실행하려면 권한에 'w', 'x' 속성이 있어야 됨.('x' 속성의 중요성).

> **▶ 리눅스에서 파일 삭제(rm) 여부를 결정하는 것은 파일 자체의 권한이 아니라, 그 파일이 들어있는 '상위 디렉토리(폴더)'의 권한임.**
  
> **▶ 폴더 또는 파일을 누가 소유하고 있는가?(소유자 계정)** 그리고 **어느 그룹 계정**에 소속되어 있는가? 를 먼저 확인할 것.

> **▶ 마지막으로 기타 계정의 권한(r, w, x)** 에는 무엇이 있는지 잘 확인할 것.

## 🗂️ 점검 체크리스트

| 항목 | 확인 명령어 | 결과 |
|---|---|---|
| 실습 디렉토리 권한 | `ls -ld /srv/practice` | [4-0](#️-4-0-준비)|
| 사용자·그룹 생성과 소속 | `id devuser`, `id guestuser` | [4-1](#️-4-1-계정과-그룹-생성)|
| 계정 전환 | `su - devuser`, `whoami` | [4-1](#️-4-1-계정과-그룹-생성) |
| 읽기 전용 파일 삭제 2회 | `rm`, `rm -f`, `ls -l` | [4-2](#️-4-2-읽기-전용-파일-삭제-실험) |
| 공유 디렉토리 권한 | `ls -ld /srv/practice/shared` | [4-3](#️-4-3-공유-디렉토리-그룹-경계) |
| 그룹 안 계정 접근 | `cat`, `ls -l` | [4-3](#-시도-1-그룹-안-계정성공) |
| 그룹 밖 계정 접근 | `cat`, `touch` | [4-3](#-시도-2-그룹-밖-계정거부) |
| 프로세스 실행 계정 | `ps -eo user:20,pid,comm` | [4-5](#️-4-5-프로세스-실행-계정-확인)|
| 읽기 권한 복구 | `ls -l read.txt` | [4-4](failure-recovery.md) |
| 실행 권한 복구 | `ls -l run.sh`, `echo $?` | [4-4](failure-recovery.md) |
| 진입 권한 복구 | `ls -ld locked` | [4-4](failure-recovery.md) |

<!-- 굵은줄 표시: $\rule{350px}{1px}$ -->

## 🗂️ 4-0. 준비

환경은 Ubuntu 22.04 또는 동등한 리눅스 1대이며, `sudo`가 가능한 일반 계정으로 시작합니다.

컨테이너라면 `--cap-add NET_ADMIN`, 포트 20022·15034를 지정해 만들고, root로 `sudo`, `procps`를 설치한 뒤 일반 계정을 만듭니다.

`/srv`는 관리자 소유(root)이므로 `sudo`로 만들고 소유자를 내 계정(hcv70714678)으로 바꿉니다.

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

# 폴더권한 변경.
hcv70714678@GNIA-C202-D06:~$ chmod 755 /srv/practice
hcv70714678@GNIA-C202-D06:~$ ls -al /srv/practice
total 8
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 19:51 .
drwxr-xr-x 3 root        root        4096 Dec 22 19:51 ..

# 폴더권한 확인.
hcv70714678@GNIA-C202-D06:~$ ls -ld /srv/practice
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 19:51 /srv/practice
```

---

## 🗂️ 4-1. 계정과 그룹 생성

리눅스 시스템에서 협업용 그룹(devteam)을 만들고, 두 명의 새로운 사용자(devuser, guestuser)를 생성한 뒤, 그중 한 명(devuser)만 해당 그룹에 소속시키는 과정.

즉, `devuser`는 `devteam` 그룹 안, `guestuser`는 그룹 밖 계정으로 설정.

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
# -m: /home/devuser 경로에 개인 홈 폴더를 함께 생성.
# -s /bin/bash: 로그인 시 기본으로 사용할 셸(명령어 해석기)을 bash로 지정.
hcv70714678@GNIA-C202-D06:~$ sudo useradd -m -s /bin/bash devuser
hcv70714678@GNIA-C202-D06:~$ sudo useradd -m -s /bin/bash guestuser

# 'devuser' 와 'guestuser' 의 비밀번호를 설정.(테스트용).
#💡[참고: devuser 비밀번호는 1234, guestuser 비밀번호는 5678]
hcv70714678@GNIA-C202-D06:~$ sudo passwd devuser
New password:
Retype new password:
passwd: password updated successfully
hcv70714678@GNIA-C202-D06:~$ sudo passwd guestuser
New password:
Retype new password:
passwd: password updated successfully

# 'devuser' 의 설정을 수정(usermod)하여 devteam 그룹에 추가.
# -aG (append Group): 기존에 속해 있던 기본 그룹을 유지하면서(-a) 새로운 보조 그룹(-G)에 추가로 가입.
# -g : 파일, 폴더 생성 시 자동으로 부여되는 소유 그룹(기본그룹).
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
```

### ✍ 계정마다 권한을 주지 않고 그룹으로 묶은 이유

파일 하나에는 소유자 1명과 그룹 1개만 지정할 수 있다. 여러 명에게 같은 권한을 주려면 그룹으로 묶는 것이 기본 방법이다.

| 상황 | 그룹 없이 관리 | `devteam` 그룹으로 관리 |
|---|---|---|
| 팀원 1명 추가 | 공유 폴더마다 권한을 다시 설정 | `sudo usermod -aG devteam 새계정` 한번만 실행 |
| 팀원 1명 제외 | 폴더마다 찾아서 권한 회수 | `sudo gpasswd -d 계정 devteam` 한번만 실행 |
| 계정 10명, 폴더 5개 | 최대 10 × 5 = 50건 관리 | 그룹 가입 10건 + 폴더 설정 5건 = 15건 |
| 누가 접근 가능한지 확인 | 폴더마다 확인 | `getent group devteam` 한 줄 |

계정이 늘어도 `shared`의 권한(`2770`)은 그대로 두고 그룹 명단만 바꾸면 된다. 설정을 빠뜨리거나 퇴사자의 권한이 남는 실수도 줄어든다.

> 주의: 그룹 변경은 다시 로그인해야 적용된다. `-a` 없이 `usermod -G`만 쓰면 기존 보조 그룹에서 빠진다.

** 계정 전환 확인 **

    앞서 만든 'devuser'와 'guestuser' 계정으로 각각 로그인(전환)하여 현재 계정이 정상적으로 바뀌었는지 확인한 뒤, 다시 원래의 기본 계정(hcv70714678)으로 돌아오는 테스트.

💡[참고(테스트용): devuser 비밀번호는 1234, guestuser 비밀번호는 5678]

```bash
# 'devuser' 계정으로 로그인.
# - (하이픈): 단순 전환이 아니라 devuser의 홈 폴더(/home/devuser)로 이동하고, 해당 계정의 환경 설정까지 완전히 불러와 새로 로그인한 것과 같은 상태로 만듦.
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

# '@' 기호 앞의 계정이 바뀌었지만, "내가 누구인가?"라는 뜻으로 현재 터미널에 로그인되어 있는 사용자 계정 이름을 화면에 출력.
devuser@GNIA-C202-D06:~$ whoami
devuser

# 현재 로그인된 'devuser' 세션을 종료(로그아웃)하고, 다시 원래의 기본 계정으로 되돌아감.
devuser@GNIA-C202-D06:~$ exit
logout

# 원래의 기본 계정으로 돌아옴.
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

---

## 🗂️ 4-2. 읽기 전용 파일 삭제 실험

    파일을 생성한 뒤 '읽기 전용(444)'으로 권한을 변경하고, 그럼에도 불구하고 해당 파일이 삭제(rm)되는 현상을 통해 '파일 삭제 권한은 파일 자체가 아니라 상위 폴더에 있다'는 리눅스의 핵심 원리를 확인하는 실습.

    권한 `444` 파일을 두 번 삭제해 보고 결과를 비교합니다. 두 시도 모두 내 일반 계정으로 합니다.

### 📝 시도 1 (그대로 삭제)
```bash
# /srv/practice/ 폴더로 이동.
hcv70714678@GNIA-C202-D06:~$ cd /srv/practice/
hcv70714678@GNIA-C202-D06:/srv/practice$

# 현재 터미널에 로그인되어 있는 사용자 계정 이름을 화면에 출력.
hcv70714678@GNIA-C202-D06:/srv/practice$ whoami
hcv70714678

# "test"라는 글자가 담긴 readonly.txt 파일을 현재 위치에 생성.
hcv70714678@GNIA-C202-D06:/srv/practice$ echo "test" > readonly.txt

# 파일 내용 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ cat readonly.txt
test

# 'readonly.txt' 파일의 권한을 '읽기 전용(444)'(r--r--r--)로 변경함.
# 소유자, 그룹, 기타 사용자 모두 읽기(4)만 가능하고 쓰기·수정은 불가능한 상태.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod 444 readonly.txt
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l readonly.txt
-r--r--r-- 1 hcv70714678 hcv70714678 5 Dec 22 20:42 readonly.txt

# 현재 폴더(practice) 자체의 권한을 확인.
# 보통 소유자에게는 쓰기(w) 권한이 부여되어 있음.
hcv70714678@GNIA-C202-D06:~$ ls -ld /srv/practice
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 19:51 /srv/practice

# 읽기 전용으로 만든 'readonly.txt' 파일을 삭제함.
# 파일에 쓰기 권한이 없기 때문에 "쓰기 금지된 일반 파일 readonly.txt을(를) 지울까요?"라고 한 번 되묻는데, y를 입력하면 정상적으로 삭제됨.
hcv70714678@GNIA-C202-D06:/srv/practice$ rm readonly.txt
rm: remove write-protected regular file 'readonly.txt'? y

# 'readonly.txt' 파일이 실제로 삭제되었는지 최종 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 0
```

### 📝 시도 2 (상위 폴더의 쓰기('w') 권한 제거 후, 삭제)
```bash
hcv70714678@GNIA-C202-D06:/srv/practice$ echo "test" > readonly.txt

# 'readonly.txt' 파일의 권한을 '읽기 전용(444)'(r--r--r--)로 변경함. 
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod 444 readonly.txt

# 'readonly.txt' 파일권한 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -al
total 12
drwxr--r-- 2 hcv70714678 hcv70714678 4096 Dec 23 15:27 .
drwxr-xr-x 3 root        root        4096 Dec 22 19:51 ..
-r--r--r-- 1 hcv70714678 hcv70714678    5 Dec 23 15:27 readonly.txt
```

### 💡 _*chmod u-w /srv/practice*_

    /srv/practice 폴더에서 소유자(User)의 쓰기(Write) 권한을 제거하라는 리눅스 명령.

    명령어를 구성하는 각 요소의 의미는 다음과 같습니다.

    • chmod: 파일이나 폴더의 권한(모드)을 변경하는 명령어 (change mode)

    • u: 대상 지정 — 소유자(User)를 의미합니다.  
        • u: 소유자 (user)  
        • g: 그룹 (group)  
        • o: 기타 사용자 (others)  
        • a: 모든 사용자 (all)  

    • -: 동작 지정 — 해당 권한을 제거합니다. (+는 추가, =는 지정)

    • w: 권한 종류 — 쓰기(Write) 권한을 의미합니다.  
        • r: 읽기 (read)  
        • w: 쓰기 (write)  
        • x: 실행 및 폴더 접근 (execute)  

    • /srv/practice: 권한을 변경할 대상 경로입니다.  

```bash
# 폴더의 "소유자의 쓰기권한" 제거.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u-w /srv/practice

# 폴더의 소유자 권한(r-x) 확인.('.' 이나 /srv/practice 은 동일함).
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld .
dr-xr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 21:16 .
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld /srv/practice/
dr-xr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 21:16 /srv/practice/

# readonly.txt 파일의 소유자 권한 확인.(w:없음, 읽기전용).
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -al readonly.txt 
-r--r--r-- 1 hcv70714678 hcv70714678 5 Dec 23 15:36 readonly.txt

# readonly.txt 파일 삭제. -> "권한이 거부되었습니다"
# chmod u-w /srv/practice로 폴더에 대한 쓰기(w) 권한을 뺐기 때문에,
# 이후 해당 폴더 안에 새 파일을 만들거나(touch, mkdir), 삭제하려고 할 때
# 소유자 본인에게도 Permission denied가 뜹니다.(중요함).
# 즉, 생성·삭제만 상위 폴더의 'w'이고, 내용 수정은 파일 자체의 'w' 가 결정.(중요함).
hcv70714678@GNIA-C202-D06:/srv/practice$ rm -rf readonly.txt
rm: cannot remove 'readonly.txt': Permission denied

# 폴더 접근권한 다시 변경함.
hcv70714678@GNIA-C202-D06:/srv/practice$ chmod u+w /srv/practice/

# 폴더 접근권한 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld /srv/practice/
drwxr-xr-x 2 hcv70714678 hcv70714678 4096 Dec 22 21:16 /srv/practice/
```

### 💡 같은 작업을 하는 다른 명령

| 하려는 작업 | 이 실습에서 쓴 명령 | 다른 방법 |
|---|---|---|
| 파일을 읽기 전용으로 | `chmod 444 readonly.txt` | `chmod a=r readonly.txt` |
| 폴더의 소유자 쓰기 제거 | `chmod u-w /srv/practice` | `chmod 555 /srv/practice` (755였을 때) |
| 공유 폴더 권한 | `chmod 2770 shared` | `chmod u=rwx,g=rwxs,o= shared` |
| 소유자·그룹 변경 | `chown root:devteam shared` | `chown root shared` + `chgrp devteam shared` |
| 그룹에 계정 추가 | `usermod -aG devteam devuser` | `gpasswd -a devuser devteam` |
| 공유 폴더 생성부터 권한까지 | `mkdir` + `chown` + `chmod` | `install -d -o root -g devteam -m 2770 shared` |

- **숫자 방식(`555`)**: 전체 권한을 한 번에 정한다. 최종 상태가 분명하지만 기존 권한을 모두 덮어쓴다.
- **기호 방식(`u-w`)**: 지정한 자리만 바꾼다. 쓰기 권한만 뺐다가 되돌리는 실습이라 이 방식을 골랐다.

### 📒 결과 비교

| 시도 | 파일이 남았는가 | 거부 메시지 |
|---|---|---|
| 1. 그대로 삭제 | 남지 않음 (확인 물음에 `y` 입력 후 삭제) | 없음 |
| 2. 폴더 쓰기 권한 제거 후 삭제 | 남음 | `rm: cannot remove 'readonly.txt': Permission denied` |

### ✍ $\color{red}{\text{두 결과가 달랐던 이유(중요핵심)}}$

> ### _리눅스에서 파일(및 폴더)의 생성·삭제는 파일 자체의 권한이 아니라, 상위 폴더(/srv/practice)의 "쓰기(w)" 권한에 의해 결정됨. 그리고 파일의 수정은 파일 자체의 쓰기('w') 권한에 있음._

### ✍ $\color{red}{\text{rwx 대응표}}$

| 대상 | r로 할 수 있던 것 | w로 할 수 있던 것 | x로 할 수 있던 것 | 숫자 표기 |
|---|---|---|---|---|
| 파일 | 내용 읽기 (`cat`) | 내용 수정 (`>>`) | 직접 실행 (`./파일`, 셸 파일은 r도 필요) | 444 (r만 켜짐) |
| 폴더 | 이름 목록 보기 (`ls`) | 파일 생성·삭제 (x도 필요) | 진입 (`cd`), 안의 파일 접근 | 555 (r, x 켜짐, w 꺼짐) |

---

## 🗂️ 4-3. 공유 디렉토리 그룹 경계

`/srv/practice/shared`는 `devteam` 구성원만 읽고 쓰게 합니다. `2770`의 `770`은 소유자와 그룹만 rwx를 허용하고, 앞의 `2`(setgid)는 안에 만든 파일이 `devteam` 그룹을 이어받게 합니다.

```bash
# /srv/practice 디렉터리 아래에 shared라는 새 폴더를 생성.
hcv70714678@GNIA-C202-D06:/srv/practice$ mkdir shared

# shared 폴더의 소유자(Owner)를 root, 소유 그룹(Group)을 devteam으로 변경.
# 핵심 의도: 소유자를 root로 둠으로써, 이후 devteam에 속한 일반 사용자들이
# shared 폴더에 접근할 때 소유자 권한(u)이 아닌 그룹 권한(g)을 일관되게
# 적용받도록 하기위해서.(실습용).
hcv70714678@GNIA-C202-D06:/srv/practice$ sudo chown root:devteam shared/
[sudo] password for hcv70714678:
```

### 💡 chmod 2770 의미
 
| 자릿수|	값|	의미|	설명|
|---|---|---|---|
|특수 권한|	2	|SetGID (g+s)	|이 폴더 안에 새 파일이나 하위 폴더를 만들면, 만든 사람의 기본 그룹 대신 상위 폴더의 소유 그룹(devteam)이 자동으로 상속됩니다.
|소유자 (u)|	7	|rwx (읽기·쓰기·실행)|	root 계정은 모든 작업 가능
|그룹 (g)	|7|rwx (읽기·쓰기·실행)	|devteam 그룹원만 폴더 진입(x), 목록 조회(r), 파일 생성·삭제(w) 가능
|기타 (o)	|0	|--- (권한 없음)|	devteam에 속하지 않은 외부 계정(guestuser 등)은 접근 완전 차단

```bash
# 폴더 권한 변경.
# 2770(SetGID)을 걸어두면 이 폴더안에서 누가 파일을 만들든 소유 그룹이
# 무조건 devteam으로 고정되므로 팀원 간 협업 공유 폴더로 완벽하게 동작함.
hcv70714678@GNIA-C202-D06:/srv/practice$ sudo chmod 2770 shared/

# 원래 그룹 권한은 rwx(읽기·쓰기·실행)여야 하지만, chmod 2770의
# 맨 앞자리 2(SetGID)가 적용되면서 실행 권한 자리(x)가 's'로 바뀌어 
# 기존 실행 권한(x)이 있는 상태에서 SetGID 특수 권한까지 함께 켜졌다는 표시.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -ld shared/
drwxrws--- 2 root devteam 4096 Dec 23 15:49 shared/
```

### 📒 시도 1 (그룹 안 계정).(성공)

```bash
# 'devuser' 계정전환.(현재 테스트용 비밀번호:1234).(su:switch user).
hcv70714678@GNIA-C202-D06:/srv$ su - devuser
Password:

# 폴더 이동후, 계정 확인.
devuser@GNIA-C202-D06:/srv/practice$ whoami
devuser

# 폴더의 상세정보 확인.(폴더의 소유자와 그룹계정 확인 가능).
devuser@GNIA-C202-D06:/srv/practice$ ls -ld shared/
drwxrws--- 2 root devteam 4096 Dec 23 17:15 shared/

# shared 폴더에 memo.txt 파일 생성후, 내용 확인.
devuser@GNIA-C202-D06:/srv/practice$ echo "hello" > shared/memo.txt
devuser@GNIA-C202-D06:/srv/practice$ cat shared/memo.txt
hello

# memo.txt 파일 생성됨을 확인.
devuser@GNIA-C202-D06:/srv/practice$ ls -l shared/
total 4
-rw-rw-r-- 1 devuser devteam 6 Dec 23 17:47 memo.txt

# 기본계정(hcv70714678)으로 복귀.
devuser@GNIA-C202-D06:/srv/practice$ exit
logout
hcv70714678@GNIA-C202-D06:/srv$
```

### 📒 시도 2 (그룹 밖 계정).(거부)

```bash
# 'guestuser' 계정전환.(현재 테스트용 비밀번호:5678).
hcv70714678@GNIA-C202-D06:/srv$ su - guestuser
Password:

# 폴더 이동후, 계정 확인.
guestuser@GNIA-C202-D06:/srv$ whoami
guestuser

# guestuser 계정의 그룹확인.
guestuser@GNIA-C202-D06:/srv$ id guestuser
uid=1002(guestuser) gid=1003(guestuser) groups=1003(guestuser)

# 폴더의 기타 사용자(other) 권한이 '---'(모든 권한 없음)으로 설정되어 있어,
# devteam 그룹에 속하지 않은 guestuser의 접근이 완전히 차단됨.
guestuser@GNIA-C202-D06:/srv$ ls practice/shared/
ls: cannot open directory 'practice/shared/': Permission denied

# 현재 shared 디렉터리 권한은 drwxrws---로, devteam 그룹이 아닌 guestuser에게는 
# '---'(진입 x 권한 없음)가 적용됩니다.
# 따라서 memo.txt 파일 자체에 읽기 권한이 있더라도 문이 잠긴 
# shared 폴더를 통과하지 못해 Permission denied가 발생함.
guestuser@GNIA-C202-D06:/srv/practice$ cat shared/memo.txt
cat: shared/memo.txt: Permission denied

# 리눅스에서 특정 폴더 안에 새 파일(memo2.txt)을 생성(touch)하려면
# 대상 폴더(shared)에 대해 진입(x)과 쓰기(w) 권한이 모두 필요함.
# 폴더에 기타 사용자(other)의 쓰기(w) 및 진입(x) 권한이 없기 때문.
guestuser@GNIA-C202-D06:/srv/practice$ touch shared/memo2.txt
touch: cannot touch 'shared/memo2.txt': Permission denied

# 기본계정(hcv70714678)으로 복귀. 
guestuser@GNIA-C202-D06:/srv/practice$ exit
logout
hcv70714678@GNIA-C202-D06:/srv/practice$

# memo2.txt가 안 생겼는지 확인.
hcv70714678@GNIA-C202-D06:/srv/practice$ sudo -u devuser ls -l shared/
[sudo] password for hcv70714678:
total 4
-rw-rw-r-- 1 devuser devteam 6 Dec 23 19:52 memo.txt
```

### ✍ $\color{red}{\text{소유자, 그룹, 기타 중 어느 자리가 `guestuser`를 거부했는가?}}$

> guestuser 계정은 shared 폴더의 소유자가 root도 아니고 devteam 그룹 소속도 아니므로 기타 사용자(other) 권한인 '---'만 적용됨. 따라서 폴더에 대한 접근권한 없음.

---

## 🗂️ 4-5. 프로세스 실행 계정 확인

프로세스는 실행한 계정의 권한으로 동작하는 것을 실습.

```bash
# 현재 로그인한 사용자 소유로 300초간 대기하는 프로세스를 백그라운드(&)에서 실행함.
hcv70714678@GNIA-C202-D06:/srv$ sleep 300 &
[1] 74593

# 다음에 실행할 sudo sleep 300 &가 백그라운드에서 비밀번호 입력을 기다리며
# 멈추지 않도록, 미리 sudo 인증(비밀번호 입력)을 갱신함.
hcv70714678@GNIA-C202-D06:/srv$ sudo -v

# root 소유로 300초간 대기하는 프로세스를 백그라운드에서 실행.
hcv70714678@GNIA-C202-D06:/srv$ sudo sleep 300 &
[2] 74631

# 실행 중인 프로세스의 소유자(user, 20자 폭), PID(프로세스 ID), 명령어(comm)를
# 출력하고, 파이프 명령으로 sleep이 포함된 줄만 걸러냄.
# 74631은 sudo 명령어 자체의 PID이고, 74633은 sudo가 자식 프로세스로 새로 실행한 실제 sleep의 PID.
hcv70714678@GNIA-C202-D06:/srv$ ps -eo user:20,pid,comm | grep sleep
hcv70714678            74593 sleep
root                   74633 sleep

# sudo 없이 일반 사용자 계정으로 root 소유 프로세스 종료를 시도함.
# kill <root가_실행한_sleep의_PID>  <- 거부 메시지 확인.
hcv70714678@GNIA-C202-D06:/srv$ kill 74633
-bash: kill: (74633) - Operation not permitted

# root 계정으로 프로세스 종료함. 
hcv70714678@GNIA-C202-D06:/srv$ sudo kill 74633
[2]+  Terminated              sudo sleep 300

# 사용자 계정으로 프로세스 종료함.
hcv70714678@GNIA-C202-D06:/srv$ kill 74593
hcv70714678@GNIA-C202-D06:/srv$ ps -eo user:20,pid,comm | grep sleep
[1]+  Terminated              sleep 300

# sleep 프로세스를 확인함.
hcv70714678@GNIA-C202-D06:/srv$ ps -eo user:20,pid,comm | grep sleep
hcv70714678@GNIA-C202-D06:/srv$
```

### 💡 kill %1
    • %1의 의미: PID(74593) 대신 셸이 부여한 작업 번호(Job ID [1])를 가리킴.

    • %번호 표기법은 현재 셸(Bash)의 내장 기능에만 인식되므로,
      sudo kill %2처럼 sudo 뒤에 %2를 붙이면
      sudo가 %2를 해석하지 못해 오류가 납니다.
      root 프로세스는 반드시 sudo kill 74633처럼 실제 PID로 종료해야 합니다.

### ✍ $\color{red}{\text{두 프로세스의 차이, `kill`이 거부된 이유, `sudo`를 써야 하는 범위}}$

### 1. 두 프로세스의 차이

|구분|	일반 실행 (sleep 300 &)	|관리자 권한 실행 (sudo sleep 300 &)|
|---|---|---|
|소유자 (USER)|hcv70714678 (현재 일반 사용자)	|root (시스템 최고 관리자)|
|프로세스 구조|셸이 sleep을 직접 생성 (74593)|	셸 → sudo(74631) → sleep(74633) 순서로 자식 프로세스 생성|
|권한 수준|	일반 사용자 권한으로 동작|	root 권한으로 동작|

### 2. `kill`이 거부된 이유

    리눅스 커널은 보안과 시스템 안정성을 위해 프로세스 소유자 일치 원칙을 적용함.

    • 권한 검증: 종료 시그널(kill)을 보내는 주체와 대상 프로세스의 소유자(UID)가 같아야만 시그널 전달을 허용함.

    • 거부 원인: 일반 사용자(hcv70714678, UID 1000)가 최고 관리자(root, UID 0) 소유의 프로세스(74633)에 종료 신호를 보냈기 때문에 커널이 이를 차단하고 Operation not permitted 오류를 반환함.

### 3. `sudo`를 써야 하는 범위

    sudo는 일반 사용자 권한의 한계를 넘어 시스템 자원이나 타인(root)의 자원을 제어할 때만 제한적으로 사용해야함.

---

## 🗂️ 4-6. 최소 권한 원칙의 장점과 불편

| 실습에서 겪은 불편 | 실제 메시지 | 해결 방법 | 대신 얻은 안전 |
|---|---|---|---|
| `shared`를 만든 내 계정도 들어가지 못함 | `ls: cannot open directory 'shared/': Permission denied` | `sudo -u devuser ls -l shared/`로 확인 | 그룹 밖 계정은 예외 없이 차단 |
| `devuser`가 `/srv/practice`에 파일을 못 만듦 | `touch: cannot touch 'test_devuser': Permission denied` | 허용된 `shared` 안에서 작업 | 다른 사람의 작업 폴더를 건드리지 못함 |
| root가 실행한 `sleep`을 종료하지 못함 | `kill: (74633) - Operation not permitted` | `sudo kill 74633` | 시스템 프로세스를 실수로 끄지 못함 |

> **정리**: 최소 권한은 작업 단계를 늘리지만 실수와 사고의 범위를 줄인다. 불편하다고 `777`로 열지 않고, 필요한 계정만 그룹에 넣거나 필요한 명령에만 `sudo`를 쓴다.

---

## 🗂️ 4-7. 과도한 권한의 위험과 점검

```bash
cd /srv/practice
mkdir risk && chmod 777 risk
sudo -u devuser bash -c 'echo "important" > risk/report.txt'
ls -ld risk ; ls -l risk
sudo -u guestuser rm -f risk/report.txt   # 오류 없이 삭제됨
ls -l risk                                # total 0

sudo find /srv/practice -perm -0002 ! -type l -ls   # risk가 검색됨
chmod 770 risk
sudo -u guestuser touch risk/again.txt              # Permission denied
sudo find /srv/practice -perm -0002 ! -type l -ls   # 아무것도 안 나옴
```

`guestuser`는 `report.txt`의 소유자도 아니고 파일 쓰기 권한도 없었다. 그런데도 상위 폴더가 `777`이라 삭제할 수 있었다.

| 과도한 권한 | 왜 위험한가 |
|---|---|
| 폴더 `777` | 서버의 모든 계정이 남의 파일을 지우거나 바꿔치기할 수 있다 |
| 파일 `666` | 누구나 내용을 고칠 수 있다 |
| 불필요한 `sudo` 권한 | 실수 한 번이 시스템 전체에 영향을 준다 |
| 프로그램을 root로 실행 | 프로그램이 뚫리면 공격자도 root 권한을 얻는다 |
>.

| 점검 포인트 | 확인 명령어 | 정상 기준 |
|---|---|---|
| 기타 사용자 자리 | `ls -ld /srv/practice/shared` | 끝 세 자리가 `---` |
| 누구나 쓸 수 있는 파일·폴더 | `sudo find /srv/practice -perm -0002 ! -type l -ls` | 출력 없음 |
| 그룹 구성원 | `getent group devteam` | 필요한 계정만 있음 |
| 관리자 권한 계정 | `getent group sudo` | `devuser`, `guestuser` 없음 |
| root로 도는 프로세스 | `ps -eo user:20,pid,comm` | 내가 띄운 불필요한 root 프로세스 없음 |