# 보너스: 계정별 접근 범위

> **▶ 직접 실행**은 내 서버의 출력을 텍스트로 붙여넣고, **✍ 직접 작성**은 내 말로 쓴다. 참고값은 내 결과로 확인한 뒤 고친다.

## 실행과 결과

`checklist.md`의 4-1과 4-3에서 만든 계정과 디렉토리를 그대로 쓴다. 보너스는 모든 항목을 완료해야 인정된다.

**▶ 직접 실행**: 내 계정, `devuser`, `guestuser`로 각각 실행한다.
```bash
whoami
for d in /srv/practice /srv/practice/shared; do
  echo "== $d"
  ls "$d"                                   # 목록 읽기
  f="$d/test_$(whoami)"
  touch "$f" && echo "create OK" && rm "$f" # 파일 만들기
  (cd "$d" && echo "enter OK")              # 진입
done
```
```text
(여기에 세 계정의 출력 붙여넣기)
```

**계정별 접근 범위** (칸은 "됨" 또는 거부 메시지 원문)

> **참고값**: Ubuntu 24.04의 별도 환경에서 실행한 결과다. 내 서버에서 직접 실행해 확인하고, 다르면 내 결과로 고친다.

| 계정 | 디렉토리 | 목록 읽기 | 파일 만들기 | 진입 |
|---|---|---|---|---|
| 자기 계정 | /srv/practice | 됨 | 됨 | 됨 |
| 자기 계정 | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/test_<내계정>': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` |
| devuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/test_devuser': Permission denied` | 됨 |
| devuser | /srv/practice/shared | 됨 | 됨 | 됨 |
| guestuser | /srv/practice | 됨 | `touch: cannot touch '/srv/practice/test_guestuser': Permission denied` | 됨 |
| guestuser | /srv/practice/shared | `ls: cannot open directory '/srv/practice/shared': Permission denied` | `touch: cannot touch '/srv/practice/shared/test_guestuser': Permission denied` | `bash: cd: /srv/practice/shared: Permission denied` |
