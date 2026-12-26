# 🚀 보너스: 계정별 접근 범위

## 🗂️ 실행과 결과

`checklist.md`의 4-1과 4-3에서 만든 계정과 디렉토리를 그대로 사용합니다. 

> 내 계정(hcv70714678), `devuser`, `guestuser`로 각각 실행합니다.

---

### 📝 내 계정(hcv70714678) 실행 및 결과.

```bash
# 내 계정(hcv70714678).
hcv70714678@GNIA-C202-D06:/srv/practice$ whoami
hcv70714678

# 진입 후, 목록 읽기.
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 4
drwxrws--- 2 root devteam 4096 Dec 26 19:35 shared

# 파일 만들기.
hcv70714678@GNIA-C202-D06:/srv/practice$ touch test_hcv70714678
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l
total 4
drwxrws--- 2 root    devteam 4096 Dec 26 19:35 shared
-rw-r--r-- 1 hcv70714678 hcv70714678    0 Dec 26 20:05 test_hcv70714678

# shared 폴더 읽기.(거부).
hcv70714678@GNIA-C202-D06:/srv/practice$ ls -l shared/
ls: cannot open directory 'shared/': Permission denied

# shared 폴더의 파일 생성.(거부).
hcv70714678@GNIA-C202-D06:/srv/practice$ touch shared/test_hcv70714678
touch: cannot touch 'shared/test_hcv70714678': Permission denied

# shared 폴더 진입.(거부).
hcv70714678@GNIA-C202-D06:/srv/practice$ cd shared/
bash: cd: shared/: Permission denied
```

---

### 📝 'devuser' 실행 및 결과.

```bash
# 'devuser' 로 계정 전환.
hcv70714678@GNIA-C202-D06:/srv/practice$ su - devuser
Password: 
devuser@DESKTOP-G3J6LO3:~$ whoami
devuser

# 진입 후, 목록 읽기.
devuser@DESKTOP-G3J6LO3:~$ cd /srv/practice/
devuser@DESKTOP-G3J6LO3:/srv/practice$ ls -l
total 4
drwxrws--- 2 root    devteam 4096 Dec 26 19:35 shared
-rw-r--r-- 1 hcv70714678 hcv70714678    0 Dec 26 20:05 test_hcv70714678

# 파일 만들기.(거부).
devuser@DESKTOP-G3J6LO3:/srv/practice$ touch test_devuser
touch: cannot touch 'test_devuser': Permission denied
devuser@DESKTOP-G3J6LO3:/srv/practice$ ls -ld .
drwxr-xr-x 3 hcv70714678 root 4096 Dec 26 20:05 .

# shared 폴더 읽기.
devuser@DESKTOP-G3J6LO3:/srv/practice$ ls -l shared/
total 0

# shared 폴더의 파일 생성.
devuser@DESKTOP-G3J6LO3:/srv/practice$ touch shared/test_devuser.txt

# shared 폴더 진입.
devuser@DESKTOP-G3J6LO3:/srv/practice$ cd shared/
devuser@DESKTOP-G3J6LO3:/srv/practice/shared$ ls -l
total 0
-rw-rw-r-- 1 devuser devteam 0 Dec 26 20:20 test_devuser.txt
```

---

### 📝 'guestuser' 실행 및 결과.

```bash
# 'guestuser' 로 계정 전환.
hcv70714678@GNIA-C202-D06:/srv$ su - guestuser
Password: 
guestuser@DESKTOP-G3J6LO3:/srv/practice$ whoami
guestuser

# 진입 후, 목록 읽기.
guestuser@DESKTOP-G3J6LO3:~$ cd /srv/practice/
guestuser@DESKTOP-G3J6LO3:/srv/practice$ ls -l
total 4
drwxrws--- 2 root    devteam 4096 Dec 26 20:22 shared
-rw-r--r-- 1 hcv70714678 hcv70714678    0 Dec 26 20:05 test_hcv70714678

# 파일 만들기.(거부).
guestuser@DESKTOP-G3J6LO3:/srv/practice$ touch test_guestuser.txt
touch: cannot touch 'test_guestuser.txt': Permission denied
guestuser@DESKTOP-G3J6LO3:/srv/practice$ ls -ld .
drwxr-xr-x 3 hcv70714678 root 4096 Dec 26 20:05 .

# shared 폴더 읽기.(거부).
guestuser@DESKTOP-G3J6LO3:/srv/practice$ ls -l shared/
ls: cannot open directory 'shared/': Permission denied

# shared 폴더의 파일 생성.(거부).
guestuser@DESKTOP-G3J6LO3:/srv/practice$ touch shared/test_guestuser.txt
touch: cannot touch 'shared/test_guestuser.txt': Permission denied

# shared 폴더 진입.(거부).
guestuser@DESKTOP-G3J6LO3:/srv/practice$ cd shared/
-bash: cd: shared/: Permission denied
```

---

**계정별 접근 범위** (**참고값**: Ubuntu 22.04 환경에서 실행한 결과).

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 ||
|---|---|---|---|---||
| 자기 계정 | /srv/practice | 됨 | 됨 | 됨 ||
| 자기 계정 | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/test_hcv70714678': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` ||
| devuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/test_devuser': Permission denied` | 됨 ||
| devuser | /srv/practice/shared | 됨 | 됨 | 됨 ||
| guestuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/test_guestuser': Permission denied` | 됨 ||
| guestuser | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/test_guestuser': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` ||
