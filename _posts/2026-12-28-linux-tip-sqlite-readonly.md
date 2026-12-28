---
title: "리눅스 서버 팁 2 — SQLite 파일을 읽기만 하기: mode=ro 와 immutable=1"
date: 2026-12-28 14:30:00 +0900
categories: [운영체제, 서버 운영]
tags: [linux, sqlite, python, wal, lock, uri]
toc: true
series: 리눅스 서버 팁
series_order: 2
image:
  path: /assets/img/posts/linux-tip-sqlite-readonly.svg
  alt: SQLite 를 mode=ro 로 열 때와 mode=ro&immutable=1 로 열 때의 차이. 둘 다 쓰기는 막는다. mode=ro 는 잠금을 걸고 남이 바꾼 내용과 WAL 을 보며, 남이 쓰는 도중이면 기다렸다가 바른 값을 읽는다. immutable=1 은 잠금을 걸지 않아 쓰는 쪽을 막지 않지만, 바뀐 내용과 WAL 을 못 보고, 쓰는 도중에 읽으면 깨진 값을 읽는다
---

많은 프로그램이 기록 · 상태를 **SQLite 파일 하나**에 쌓는다. 측정 수집기가 결과를 `.db` 에 넣고, 내 스크립트가 그걸 읽어 그래프를 그리는 식이다. 그런데 **남의 프로그램이 지금도 쓰고 있는 DB 파일**을 내 스크립트로 열 때는 세 가지가 걱정된다.

1. 내가 실수로 **쓰지** 않을까
2. 내 읽기가 상대의 **쓰기를 막지** 않을까
3. 내가 읽은 값이 **맞는** 값일까

SQLite 는 파일 이름 대신 `file:a.db?mode=ro` 같은 **URI** 로 열면 옵션을 붙일 수 있다. 읽기 전용에 쓰는 옵션이 둘 있는데, 이름은 비슷해 보여도 하는 일이 전혀 다르다.

- `mode=ro`: "나는 **쓰지 않겠다**." 잠금 · 바뀐 내용 확인은 평소대로 한다
- `immutable=1`: "이 파일은 **절대 안 바뀐다고 믿어라**." 잠금도, 바뀌었는지 확인도, WAL 도 다 건너뛴다

결론부터 말하면 **돌고 있는 DB 에는 `mode=ro`, 정말 안 바뀌는 파일에만 `immutable=1`** 이다. 왜 그런지 직접 해 본다. 감시하는 쪽이 감시받는 쪽을 방해하지 않아야 한다는 점에서 [/proc 을 싸게 읽기]({% post_url 2026-12-28-linux-res-proc-cheap %})와 같은 이야기다.

![mode=ro 와 immutable=1 의 차이](/assets/img/posts/linux-tip-sqlite-readonly.svg){: w="960" h="560" }
_둘 다 쓰기는 막는다. immutable=1 은 잠금을 안 거는 대신, 남이 바꾸는 것을 전혀 모른다_

## 0. 준비

Docker 로 빈 우분투를 띄우고 Python 과 SQLite 명령줄 도구를 깐다.

```bash
docker run -it --name sqlab --hostname sqlab ubuntu:24.04 bash
```

이제부터는 컨테이너 안(`root@sqlab:/#`)이다.

```bash
apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y python3 sqlite3
python3 -c 'import sqlite3, sys; print(sys.version.split()[0], sqlite3.sqlite_version)'
```

```text
3.12.3 3.45.1
```

Python 3.12, SQLite 3.45 다(`DEBIAN_FRONTEND=noninteractive` 는 설치 중에 시간대 같은 질문을 묻지 않고 기본값으로 넘어가게 한다). 작업 폴더를 만들고, URI 와 SQL 을 받아 한 번 실행해 주는 작은 도구 `q.py` 를 만든다.

```bash
mkdir -p ~/sq && cd ~/sq
cat > q.py <<'EOF'
# 사용법: python3 q.py "URI" "SQL"
import sqlite3, sys
try:
    con = sqlite3.connect(sys.argv[1], uri=True)
    print(con.execute(sys.argv[2]).fetchall())
except sqlite3.Error as e:
    print("오류:", e)
EOF
```

연습용 DB `a.db` 에 숫자 1000개를 넣는다.

```bash
python3 - <<'EOF'
import sqlite3
con = sqlite3.connect("a.db")
con.execute("create table t(x)")
con.executemany("insert into t values (?)", [(i,) for i in range(1000)])
con.commit()
EOF
ls -l
```

```text
total 24
-rw-r--r-- 1 root root 20480 Dec 28 08:29 a.db
-rw-r--r-- 1 root root   210 Dec 28 08:29 q.py
```

## 1. URI 로 열기: mode=ro

### 읽기는 되고 쓰기는 막힌다

```bash
python3 q.py "file:a.db?mode=ro" "select count(*) from t"
python3 q.py "file:a.db?mode=ro" "insert into t values (1)"
```

```text
[(1000,)]
오류: attempt to write a readonly database
```

`file:` 뒤에 경로, `?` 뒤에 옵션이다. 경로는 상대 경로(`a.db`)도 되고 절대 경로(`file:/root/sq/a.db`)도 된다.

### 덤: 없는 파일을 새로 만들지 않는다

그냥 열면 SQLite 는 파일이 없을 때 **빈 DB 를 새로 만든다.** 경로에 오타가 나면 에러 대신 빈 파일이 생기고, 나중에 "테이블이 없다"는 엉뚱한 오류를 보게 된다.

```bash
python3 -c 'import sqlite3; sqlite3.connect("typo.db").execute("select 1")'
ls -l typo.db; rm typo.db
```

```text
-rw-r--r-- 1 root root 0 Dec 28 08:29 typo.db
```

`mode=ro` 는 없는 파일이면 바로 실패한다.

```bash
python3 q.py "file:no.db?mode=ro" "select 1"
ls
```

```text
오류: unable to open database file
a.db  q.py
```

### Python 에서는 uri=True 를 꼭 준다

`sqlite3.connect` 는 `uri=True` 를 줘야 첫 인자를 URI 로 읽는다. 빠뜨리면 어떻게 되나 본다.

```bash
python3 -c 'import sqlite3; sqlite3.connect("file:a.db?mode=ro").execute("insert into t values (1)")' 2>&1 | tail -1
ls
python3 -c 'import sqlite3; print([o for o in sqlite3.connect(":memory:").execute("pragma compile_options").fetchall() if "URI" in o[0]])'
```

```text
sqlite3.OperationalError: attempt to write a readonly database
a.db  q.py
[('USE_URI',)]
```

여기서는 빠뜨려도 됐다. 우분투의 SQLite 가 `USE_URI` 옵션을 켜고 빌드돼서, 무엇이든 URI 로 읽기 때문이다. 그런데 [SQLite 기본값은 꺼짐](https://www.sqlite.org/uri.html)이다. 다른 환경에서는 `file:a.db?mode=ro` 라는 **이름의 빈 DB 가 새로 생기고** 읽기 전용도 걸리지 않는다. 어디서 돌지 모르는 스크립트라면 `uri=True` 를 항상 준다.

### 명령줄 도구와 셸 따옴표

`sqlite3` 명령도 URI 를 받는다. 읽기 전용만 필요하면 `-readonly` 옵션도 된다.

```bash
sqlite3 'file:a.db?mode=ro' 'select count(*) from t'
sqlite3 -readonly a.db 'insert into t values (1)'
```

```text
1000
Error: stepping, attempt to write a readonly database (8)
```

URI 는 **꼭 따옴표로 감싼다.** 셸에서 `&` 는 "앞 명령을 뒤에서 돌려라", `?` 는 "아무 글자 하나"라는 뜻이라, 따옴표 없이 `file:a.db?mode=ro&immutable=1` 을 치면 셸이 엉뚱하게 자른다.

### 경로에 빈칸이 있으면

URI 안에서는 빈칸 · `?` · `#` 같은 글자를 `%20` 처럼 바꿔 써야 한다. Python 이라면 `pathlib` 이 바꿔 준다.

```bash
mkdir -p "my data" && cp a.db "my data/"
python3 -c 'import pathlib; print(pathlib.Path("my data/a.db").absolute().as_uri())'
python3 q.py "$(python3 -c 'import pathlib; print(pathlib.Path("my data/a.db").absolute().as_uri())')?mode=ro" "select count(*) from t"
```

```text
file:///root/sq/my%20data/a.db
[(1000,)]
```

## 2. mode=ro 도 잠금은 건다

`mode=ro` 는 "내가 안 쓴다"일 뿐, 남과 맞춰 읽는 규칙(잠금)은 그대로 따른다. 이 규칙이 **저널 모드**에 따라 다르다. `a.db` 는 기본값이다.

```bash
sqlite3 'file:a.db?mode=ro' 'pragma journal_mode'
```

```text
delete
```

### 기본(롤백 저널) 모드: 읽는 동안 쓰는 쪽이 막힌다

읽는 쪽이 읽기 트랜잭션을 연 채 3초 머무는 동안, 쓰는 쪽이 1초만 기다리며(`timeout=1`) 한 줄을 넣어 본다. 읽는 쪽은 뒤(`&`)에서 돌린다.

```bash
python3 -u - <<'EOF' &
import sqlite3, time
r = sqlite3.connect("file:a.db?mode=ro", uri=True, isolation_level=None)
r.execute("begin")
print("읽는 쪽:", r.execute("select count(*) from t").fetchone())
time.sleep(3)
r.execute("commit")
print("읽는 쪽: 끝")
EOF
sleep 1
python3 -u - <<'EOF'
import sqlite3, time
w = sqlite3.connect("a.db", timeout=1)
t = time.time()
try:
    w.execute("insert into t values (-1)"); w.commit()
    print("쓰는 쪽: 성공", round(time.time() - t, 2), "초")
except sqlite3.Error as e:
    print("쓰는 쪽: 오류:", e, round(time.time() - t, 2), "초")
EOF
wait
```

```text
읽는 쪽: (1000,)
쓰는 쪽: 오류: database is locked 1.0 초
읽는 쪽: 끝
```

**읽기만 하는 내 스크립트 때문에 상대가 쓰기에 실패했다.** 롤백 저널 모드에서는 읽는 동안 "공유 잠금"을 잡고, 쓰는 쪽은 커밋하려면 공유 잠금이 모두 풀리기를 기다려야 한다([잠금 문서](https://www.sqlite.org/lockingv3.html)). 기다리는 시간(`timeout`, Python 기본 5초)을 넘기면 `database is locked` 다.

그래서 돌고 있는 DB 를 `mode=ro` 로 읽을 때는 **읽기를 짧게 끝낸다.** 트랜잭션을 열어 둔 채 다른 일을 하거나, 큰 SELECT 결과를 천천히 돌며 처리하지 않는다. 필요한 만큼 한 번에 읽고 닫는다.

### WAL 모드: 막지 않는다

요즘 프로그램은 **WAL(Write-Ahead Log) 모드**를 많이 쓴다. 바뀐 내용을 본 파일에 바로 쓰지 않고 옆 파일(`-wal`)에 덧붙이고, 누가 어디까지 읽는지는 공유 메모리 파일(`-shm`)로 맞춘다. WAL 모드 DB `w.db` 를 만든다.

```bash
python3 - <<'EOF'
import sqlite3
c = sqlite3.connect("w.db")
print(c.execute("pragma journal_mode=wal").fetchone())
c.execute("create table t(x)")
c.executemany("insert into t values (?)", [(i,) for i in range(1000)])
c.commit(); c.close()
EOF
ls w.db*
```

```text
('wal',)
w.db
```

연결이 모두 닫히면 `-wal` 의 내용이 본 파일로 옮겨지고(체크포인트) 옆 파일은 지워진다. 같은 실험을 `w.db` 로 한다. 이번에는 읽는 쪽이 같은 트랜잭션 안에서 한 번 더, 새 트랜잭션에서 한 번 더 읽는다.

```bash
python3 -u - <<'EOF' &
import sqlite3, time
r = sqlite3.connect("file:w.db?mode=ro", uri=True, isolation_level=None)
r.execute("begin")
print("읽는 쪽:", r.execute("select count(*) from t").fetchone())
time.sleep(3)
print("읽는 쪽(같은 트랜잭션):", r.execute("select count(*) from t").fetchone())
r.execute("commit")
print("읽는 쪽(새 트랜잭션):", r.execute("select count(*) from t").fetchone())
EOF
sleep 1
python3 -u - <<'EOF'
import sqlite3, time
w = sqlite3.connect("w.db", timeout=1)
t = time.time()
w.execute("insert into t values (-1)"); w.commit()
print("쓰는 쪽: 성공", round(time.time() - t, 2), "초")
EOF
wait
ls w.db*
```

```text
읽는 쪽: (1000,)
쓰는 쪽: 성공 0.02 초
읽는 쪽(같은 트랜잭션): (1000,)
읽는 쪽(새 트랜잭션): (1001,)
w.db  w.db-shm  w.db-wal
```

- 쓰는 쪽은 바로 성공했다. **WAL 에서는 읽는 쪽과 쓰는 쪽이 서로 막지 않는다**([WAL 문서](https://www.sqlite.org/wal.html))
- 읽는 쪽은 트랜잭션을 시작한 순간의 모습(1000)을 끝까지 본다. 새 트랜잭션을 열어야 새 값(1001)이 보인다
- `ls` 를 보면 `-shm` · `-wal` 이 다시 생겼다. **읽기 전용이어도 WAL DB 를 읽으려면 `-shm` 이 필요해서 만든다.** 마지막에 닫은 쪽이 읽기 전용이라 지우지도 못하고 남았다

> root 로 남의 WAL DB 를 읽어도 새로 생긴 `-shm` · `-wal` 의 주인은 DB 파일 주인으로 맞춰진다(SQLite 가 맞춰 준다). 주인 프로그램이 "파일을 못 연다"로 깨지지는 않는다.
{: .prompt-info }

## 3. immutable=1: 안 바뀐다고 믿게 하기

`immutable=1` 은 "이 파일은 읽기 전용 매체에 있어서 아무도 못 바꾼다"고 SQLite 에 알려 주는 옵션이다. 그러면 SQLite 는 [잠금과 바뀌었는지 확인을 모두 건너뛰고](https://www.sqlite.org/uri.html), 늘 읽기 전용으로 연다.

```bash
python3 q.py "file:a.db?immutable=1" "insert into t values (1)"
```

```text
오류: attempt to write a readonly database
```

`immutable=1` 만 줘도 읽기 전용이다. `mode=ro&immutable=1` 처럼 둘을 같이 쓰는 건 뜻을 드러내려는 것이다. 이제 2절에서 문제였던 잠금부터 본다.

### 쓰는 쪽을 막지 않는다

2절 첫 실험을 `mode=ro&immutable=1` 로 다시 한다(롤백 저널 모드 `a.db`).

```bash
python3 -u - <<'EOF' &
import sqlite3, time
r = sqlite3.connect("file:a.db?mode=ro&immutable=1", uri=True, isolation_level=None)
r.execute("begin")
print("읽는 쪽:", r.execute("select count(*) from t").fetchone())
time.sleep(3)
r.execute("commit")
EOF
sleep 1
python3 -u - <<'EOF'
import sqlite3, time
w = sqlite3.connect("a.db", timeout=1)
t = time.time()
w.execute("insert into t values (-1)"); w.commit()
print("쓰는 쪽: 성공", round(time.time() - t, 2), "초")
EOF
wait
```

```text
읽는 쪽: (1000,)
쓰는 쪽: 성공 0.02 초
```

잠금을 안 거니 쓰는 쪽이 바로 성공한다. 여기까지만 보면 좋아 보인다. 문제는 그 대가다.

### 대가 ① 바뀐 내용을 못 본다

연결을 하나씩 열어 둔 채, 다른 쪽이 500줄을 넣는다. 그 뒤 두 연결로 다시 센다.

```bash
python3 - <<'EOF'
import sqlite3
im = sqlite3.connect("file:a.db?mode=ro&immutable=1", uri=True)
ro = sqlite3.connect("file:a.db?mode=ro", uri=True)
print("전  immutable", im.execute("select count(*) from t").fetchone(), " ro", ro.execute("select count(*) from t").fetchone())
w = sqlite3.connect("a.db")
w.executemany("insert into t values (?)", [(i,) for i in range(500)]); w.commit()
print("후  immutable", im.execute("select count(*) from t").fetchone(), " ro", ro.execute("select count(*) from t").fetchone())
im2 = sqlite3.connect("file:a.db?mode=ro&immutable=1", uri=True)
print("새로 연 immutable", im2.execute("select count(*) from t").fetchone())
EOF
```

```text
전  immutable (1001,)  ro (1001,)
후  immutable (1001,)  ro (1501,)
새로 연 immutable (1501,)
```

(1001 은 바로 앞 실험에서 한 줄을 넣어서다.) `mode=ro` 연결은 1501 로 따라왔는데 `immutable=1` 연결은 **1001 에 머문다.** 한 번 읽은 내용을 들고 있고, 파일이 바뀌었는지 다시 확인하지 않기 때문이다. 연결을 새로 열면 그때의 파일을 읽는다. 연결을 오래 열어 두는 감시 프로그램이라면 **영원히 옛 값**을 보게 된다.

### 대가 ② WAL 안의 내용을 무시한다

WAL DB 에서는 더 크다. 쓰는 쪽이 `w.db` 에 표 `u` 를 만들고 커밋한 뒤, 연결을 4초 열어 둔다(그동안은 체크포인트가 안 돼서 내용이 `-wal` 에만 있다).

```bash
python3 - <<'EOF' &
import sqlite3, time
w = sqlite3.connect("w.db")
w.execute("create table u(y)"); w.execute("insert into u values (1)"); w.commit()
time.sleep(4)
EOF
sleep 1
ls -l w.db*
python3 q.py "file:w.db?mode=ro" "select count(*) from u"
python3 q.py "file:w.db?mode=ro&immutable=1" "select count(*) from u"
wait
```

```text
-rw-r--r-- 1 root root 20480 Dec 28 08:29 w.db
-rw-r--r-- 1 root root 32768 Dec 28 08:29 w.db-shm
-rw-r--r-- 1 root root 16512 Dec 28 08:29 w.db-wal
[(1,)]
오류: no such table: u
```

`mode=ro` 는 `-wal` 까지 읽어서 표가 보인다. `immutable=1` 은 본 파일만 읽으니 **이미 커밋된 표가 없다**고 한다. "안 바뀌는 파일"에는 `-wal` 이 있을 리 없다고 믿기 때문이다.

### 대가 ③ 쓰는 도중에 읽으면 깨진 값을 읽는다

가장 위험한 경우다. 쓰는 쪽이 큰 트랜잭션을 연다. 1000줄을 지우고 큰 값 20000줄을 넣은 뒤, **커밋하지 않고** 4초 머물다가 되돌린다(rollback). 메모리 캐시를 일부러 작게(`cache_size=-200`, 200KB) 줘서, 커밋 전에도 바뀐 쪽을 본 파일에 쓰게 만든다. SQLite 는 메모리가 모자라면 이렇게 하고, 원래 내용은 `-journal` 파일에 백업해 둔다.

```bash
python3 - <<'EOF'
import sqlite3
c = sqlite3.connect("c.db")
c.execute("create table t(x)")
c.executemany("insert into t values (?)", [(i,) for i in range(1000)])
c.commit()
EOF
python3 -u - <<'EOF' &
import sqlite3, time
w = sqlite3.connect("c.db", isolation_level=None)
w.execute("pragma cache_size=-200")
w.execute("begin")
w.execute("delete from t")
w.executemany("insert into t values (?)", [(b"x" * 500,) for i in range(20000)])
print("쓰는 쪽: 쓰는 중(아직 커밋 안 함)")
time.sleep(4)
w.execute("rollback")
print("쓰는 쪽: rollback")
EOF
sleep 2
ls -l c.db*
for o in "mode=ro&immutable=1" "mode=ro"; do
python3 -u - "$o" <<'EOF'
import sqlite3, sys, time
t = time.time()
r = sqlite3.connect("file:c.db?" + sys.argv[1], uri=True, timeout=5)
print(sys.argv[1], r.execute("select count(*), typeof(min(x)) from t").fetchone(), round(time.time() - t, 2), "초")
print("  integrity_check:", r.execute("pragma integrity_check").fetchall())
EOF
done
wait
```

```text
쓰는 쪽: 쓰는 중(아직 커밋 안 함)
-rw-r--r-- 1 root root 10108928 Dec 28 08:29 c.db
-rw-r--r-- 1 root root    22016 Dec 28 08:29 c.db-journal
mode=ro&immutable=1 (24, 'blob') 0.0 초
  integrity_check: [('*** in database main ***\nTree 2 page 2 cell 1: Rowid 936 out of order\nTree 2 page 2 cell 0: Rowid 482 out of order',)]
쓰는 쪽: rollback
mode=ro (1000, 'integer') 2.03 초
  integrity_check: [('ok',)]
```

- 본 파일이 커밋 전인데도 10MB 로 커졌다. 반쯤 쓴 상태다
- `immutable=1` 은 그걸 그대로 읽었다. 1000 도 20000 도 아닌 **24**, 그것도 숫자가 아닌 `blob` 이다. 구조 검사(`integrity_check`)는 깨졌다고 한다. 이 값은 **한 번도 커밋된 적이 없는** 값이다
- `mode=ro` 는 잠금을 보고 2초를 기다렸다가, 되돌린 뒤의 바른 값(1000)을 읽었다

이번에는 검사로 잡혔지만, `count(*)` 하나만 읽는 스크립트였다면 24 를 그대로 믿고 그래프를 그렸을 것이다. 오류 없이 틀린 값이 나오는 게 제일 무섭다.

## 4. immutable=1 이 맞는 자리

그럼 `immutable=1` 은 언제 쓰나. 이름 그대로 **정말 안 바뀌는 파일**이다. 읽기 전용 폴더에 둔 WAL DB 로 해 본다. `w.db` 를 복사해서 폴더와 파일을 모두 읽기 전용으로 만든다.

```bash
mkdir -p /srv/ro && cp w.db /srv/ro/app.db
sqlite3 /srv/ro/app.db 'pragma journal_mode'
chmod 555 /srv/ro && chmod 444 /srv/ro/app.db
ls -l /srv/ro
```

```text
wal
total 24
-r--r--r-- 1 root root 24576 Dec 28 08:29 app.db
```

root 는 권한을 무시하므로, 일반 사용자 `nobody` 로 읽는다. `q.py` 는 `nobody` 가 못 들어가는 `/root` 아래 있으니 `/tmp` 로 복사해 둔다.

```bash
cp q.py /tmp/q.py
for o in "mode=ro" "mode=ro&immutable=1"; do echo -n "$o: "; setpriv --reuid=nobody --regid=nogroup --clear-groups python3 /tmp/q.py "file:/srv/ro/app.db?$o" "select count(*) from t"; done
```

```text
mode=ro: 오류: attempt to write a readonly database
mode=ro&immutable=1: [(1001,)]
```

`mode=ro` 는 읽기만 하려는데도 "읽기 전용 DB 에 쓰려 했다"는 엉뚱한 오류로 실패한다. 2절에서 본 대로 WAL DB 를 읽으려면 `-shm` 을 만들어야 하는데, 폴더가 읽기 전용이라 못 만든 것이다. `immutable=1` 은 `-shm` 이 필요 없으니 읽힌다.

이런 자리가 `immutable=1` 의 자리다.

- 읽기 전용으로 마운트한 디스크 · 이미지 안의 DB
- 끝난 실험의 기록, 다른 곳에서 받아 온 사본
- 아래 5절처럼 **내가 떠 둔 사본**

## 5. 돌고 있는 DB 를 오래 보고 싶으면: 사본을 뜬다

분석이 길어서 `mode=ro` 로 오래 붙잡기 곤란하면, **한 순간의 사본**을 떠서 그 사본을 마음껏 읽는다. 이때 `cp` 는 쓰면 안 된다. 쓰는 쪽이 표 `v` 를 커밋하고 연결을 열어 둔 상태에서 세 가지로 떠 본다.

```bash
python3 - <<'EOF' &
import sqlite3, time
w = sqlite3.connect("w.db")
w.execute("create table v(z)"); w.execute("insert into v values (1)"); w.commit()
time.sleep(4)
EOF
sleep 1
cp w.db copy-cp.db
sqlite3 'file:w.db?mode=ro' ".backup copy-backup.db"
python3 q.py "file:w.db?mode=ro" "vacuum into 'copy-vacuum.db'"
wait
for f in copy-cp copy-backup copy-vacuum; do echo -n "$f: "; python3 q.py "file:$f.db?mode=ro&immutable=1" "select count(*) from v"; done
```

```text
[]
copy-cp: 오류: no such table: v
copy-backup: [(1,)]
copy-vacuum: [(1,)]
```

(`[]` 는 `vacuum into` 가 돌려준 빈 결과다.)

- `cp` 는 본 파일만 복사해서 `-wal` 에 있던 표 `v` 가 빠졌다. 롤백 저널 모드라면 3절 ③처럼 반쯤 쓴 파일을 복사할 수도 있다
- 명령줄 도구의 [`.backup`](https://www.sqlite.org/cli.html) 과 SQL 의 [`VACUUM INTO`](https://www.sqlite.org/lang_vacuum.html) 는 SQLite 가 잠금 규칙을 지키며 **일관된 한 순간**을 떠 준다. 원본은 `mode=ro` 로 열어도 된다

뜬 사본은 이제 아무도 안 바꾸니 `mode=ro&immutable=1` 로 마음껏 읽으면 된다. 다만 사본을 뜨는 동안은 읽기라서, 롤백 저널 모드 DB 라면 2절처럼 그 잠깐 동안 쓰는 쪽이 기다린다. 큰 DB 라면 쓰기가 한가한 때 뜬다.

## 6. 치우기

컨테이너에서 나와(`exit`) 지운다.

```bash
docker rm -f sqlab
```

## 7. 정리

| | `mode=ro` | `mode=ro&immutable=1` |
|---|---|---|
| 내가 쓰기 | 막는다 | 막는다 |
| 잠금 | 건다. 롤백 저널 모드면 긴 읽기가 쓰는 쪽을 막는다 | 안 건다 |
| 남이 바꾼 내용 | 본다(새 트랜잭션에서) | 연결을 연 뒤에는 못 본다 |
| `-wal` 안의 내용 | 읽는다 | 무시한다 |
| 쓰는 도중에 읽으면 | 기다렸다가 바른 값 | 반쯤 쓴 깨진 값 |
| 읽기 전용 폴더의 WAL DB | 못 연다(`-shm` 을 못 만듦) | 연다 |

| 상황 | 쓸 것 |
|---|---|
| 돌고 있는 DB 를 가끔 들여다본다 | `mode=ro` + 읽기를 짧게. 상대가 WAL 모드면 서로 안 막는다 |
| 돌고 있는 DB 를 오래 분석한다 | `.backup` · `VACUUM INTO` 로 사본 → 사본을 `mode=ro&immutable=1` |
| 읽기 전용 매체 · 끝난 기록 · 받은 사본 | `mode=ro&immutable=1` |
| 하지 말 것 | 돌고 있는 DB 에 `immutable=1`, 돌고 있는 DB 를 `cp` 로 복사 |

그리고 Python 에서는 `uri=True`, 셸에서는 URI 를 따옴표로 감싼다.

## 참고

- [SQLite: URI Filenames](https://www.sqlite.org/uri.html) — `mode` · `immutable` 등 옵션 설명
- [SQLite: Write-Ahead Logging](https://www.sqlite.org/wal.html)
- [SQLite: File Locking (롤백 저널)](https://www.sqlite.org/lockingv3.html)
- [Python sqlite3 모듈](https://docs.python.org/3/library/sqlite3.html)

{% include series.html %}
