---
title: "Redis 박살내기 2 - 자료구조"
description: "같은 글을 두 번 읽었을 때 최근 기록, 읽음 표시, 인기 순위에 남는 결과를 비교합니다. Redis에서 String, Hash, List, Set, Sorted Set, Stream을 쓰는 방법과 내부 인코딩을 확인합니다."
date: 2026-12-12 09:00:00 +0900
author: kkamji
categories: [System, DB]
tags: [redis, redis-series, data-structures, sorted-set, stream]
comments: true
published: true
image:
  path: /assets/img/system/redis/redis-stack-logo.png
  width: 547
  height: 365
  alt: 빨간 스택 아이콘과 회색 redis 글자로 된 Redis 로고
---

블로그에 "최근 본 글"을 세 개까지 보여주는 기능을 만든다고 가정해 보겠습니다. 42번, 17번, 다시 42번 글을 차례로 열었더니 세 자리 중 두 자리를 42번 글이 차지합니다. 중복을 없애려고 두 번째 방문을 무시하면 이번에는 방금 읽은 42번 글이 17번 글보다 아래에 남습니다.

최근 본 글에는 42번 글을 맨 위로 올리고, 방문 기록에는 세 번의 요청을 모두 남기고 싶습니다. 읽은 글에 표시를 남길 때는 42번과 17번 두 개면 충분합니다. [1편에서 만든 인기 글 순위](/posts/redis-introduction/)에서는 42번 글이 한 줄만 나오고 조회 수가 2여야 합니다. **같은 글을 다시 읽었을 때 무엇을 남길지**에 따라 자료구조를 골라 보겠습니다.

---

## 1. 방문 기록과 읽음 표시 - List, Set

7번 독자가 읽은 순서대로 `post:42`, `post:17`, `post:42`를 넣어 보겠습니다. 빈 Redis 8.12.2에서 `redis-cli`를 열고 세 번의 방문을 한 명령에 모아 넣었습니다.

```text
127.0.0.1:6379> LPUSH recent:7 post:42 post:17 post:42
(integer) 3
127.0.0.1:6379> LRANGE recent:7 0 2
1) "post:42"
2) "post:17"
3) "post:42"
```

`LPUSH`는 인자를 왼쪽부터 하나씩 **List의 맨 앞**에 넣습니다. 처음 넣은 42번 글은 뒤로 밀리고 마지막 42번 글이 맨 앞에 옵니다. `LRANGE`의 끝 위치도 결과에 포함되므로 0부터 2까지 읽으면 세 건입니다. 최근 20건만 유지할 때는 새 기록을 넣은 뒤 `LTRIM recent:7 0 19`로 오래된 항목을 잘라낼 수 있습니다.

글 목록에서 이미 읽은 글에만 표시를 붙이고 싶다면 중복된 방문을 보관할 필요가 없습니다. 같은 입력을 **Set**에 넣어 보겠습니다.

```text
127.0.0.1:6379> SADD read:7 post:42 post:17 post:42
(integer) 2
127.0.0.1:6379> SISMEMBER read:7 post:42
(integer) 1
127.0.0.1:6379> SCARD read:7
(integer) 2
```

두 번째로 들어온 `post:42`는 이미 집합에 있으므로 `SADD`가 추가한 항목은 두 개입니다. `SISMEMBER`의 1은 읽은 적이 있다는 뜻입니다. Set에는 방문 순서가 남지 않아서 두 글 중 어느 쪽을 마지막으로 읽었는지는 알 수 없습니다.

---

## 2. 중복 없는 최근 본 글 - Sorted Set

최근 본 글 목록에 42번 글을 한 번만 표시하되, 다시 열 때마다 맨 위로 올려 보겠습니다. **Sorted Set은 항목마다 점수를 하나씩 보관**합니다. 1편에서는 조회 수가 점수였습니다. 이번에는 방문 순서를 점수로 쓰겠습니다.

```text
127.0.0.1:6379> ZADD latest:7 1 post:42 2 post:17
(integer) 2
127.0.0.1:6379> ZADD latest:7 3 post:42
(integer) 0
127.0.0.1:6379> ZRANGE latest:7 0 1 REV WITHSCORES
1) "post:42"
2) "3"
3) "post:17"
4) "2"
```

두 번째 `ZADD`는 기존 42번 글의 점수를 1에서 3으로 바꿉니다. 기본 반환값은 새 항목 수라서 0입니다. `REV`로 점수가 높은 항목부터 읽으면 42번 글이 17번 글보다 앞에 옵니다. 실제로 방문 시각을 점수로 쓸 때는 같은 시각에 들어온 요청도 생각해야 합니다. 동점이면 `REV`에서는 항목의 바이트 값을 사전 역순으로 비교합니다. 방문 순서를 정확히 보존해야 한다면 예제처럼 방문마다 증가하는 번호를 점수로 쓸 수 있습니다.

인기 글 순위에서는 방문할 때마다 점수에 1을 더합니다. `popular` 키가 없는 상태에서 같은 순서대로 조회 수를 올려 보겠습니다.

```text
ZINCRBY popular 1 post:42
ZINCRBY popular 1 post:17
ZINCRBY popular 1 post:42
ZRANGE popular 0 1 REV WITHSCORES
```

42번 글이 두 목록 모두 첫 번째인데 점수는 서로 다릅니다.

| 키 | 42번 글의 점수 | 17번 글의 점수 | 점수의 의미 |
| --- | ---: | ---: | --- |
| `popular` | 2 | 1 | 모든 독자의 누적 조회 수 |
| `latest:7` | 3 | 2 | 7번 독자가 마지막으로 읽은 순번 |

이후 7번 독자가 17번 글을 한 번 더 열면 `popular`에서는 두 글이 2점으로 동점이 됩니다. `latest:7`에서는 17번 글의 점수가 4로 바뀌면서 첫 줄로 올라옵니다.

---

## 3. 제목 하나와 글 한 건 - String, Hash

1편에서는 글 제목을 60초 동안 캐시했습니다. 이번에는 제목 옆에 작성자 이름도 표시하려고 합니다. 먼저 같은 키에 제목을 필드로 저장해 보겠습니다. 첫 네 명령은 키가 만료되기 전에 이어서 실행합니다.

```text
127.0.0.1:6379> SET card:42 "Redis" EX 60
OK
127.0.0.1:6379> TYPE card:42
string
127.0.0.1:6379> HSET card:42 title Redis
(error) WRONGTYPE Operation against a key holding the wrong kind of value
127.0.0.1:6379> GET card:42
"Redis"
```

`SET`으로 저장한 값은 **String**입니다. `card:42`라는 이름에서 `card`와 `42`를 구분하는 건 애플리케이션의 규칙입니다. Redis는 이 키 전체로 문자열 하나를 찾습니다. `HSET`은 필드와 값을 쌍으로 저장하는 **Hash**에 쓰는 명령이라 여기서는 실패합니다.

제목과 작성자를 각각 읽거나 수정하려면 새 키 `post:42`에 두 필드를 담으면 됩니다.

```text
127.0.0.1:6379> HSET post:42 title Redis author kim
(integer) 2
127.0.0.1:6379> HSET post:42 title "Redis Overview"
(integer) 0
127.0.0.1:6379> HMGET post:42 title author
1) "Redis Overview"
2) "kim"
```

두 번째 `HSET`의 반환값이 0인데 제목은 바뀌었습니다. `HSET`은 새로 추가한 필드 수를 반환합니다. 기존 필드인 `title`만 수정했으니 0입니다. `HMGET`으로 읽어 보면 요청한 순서대로 새 제목과 기존 작성자가 돌아옵니다.

글 카드 전체를 한 번에 만들고 매번 통째로 읽는다면 JSON으로 직렬화해서 String 하나에 담아도 됩니다. 제목만 바꿀 때 작성자와 나머지 필드까지 다시 쓰고 싶지 않다면 Hash가 편합니다. 앞의 두 키는 저장 방법을 비교하기 위한 예제입니다. `post:42`를 고쳐도 `card:42`는 만료될 때까지 예전 제목을 돌려줍니다.

---

## 4. 처리한 방문 다음부터 이어 읽기 - Stream

방문 기록으로 일별 통계를 만드는 작업이 42번 글의 첫 방문까지만 처리하고 멈췄다고 가정해 보겠습니다. 그사이 List 앞에 새 기록이 들어오면 기존 항목의 위치가 달라집니다. 마지막으로 읽은 위치를 숫자 하나로 기억해 두기가 곤란합니다.

**Stream**은 기록마다 ID를 붙입니다. 예제에서는 순서를 알아보기 쉽게 ID를 직접 지정했습니다. 보통은 `XADD`에서 ID 자리에 `*`를 넣어 Redis가 생성하게 합니다.

```text
XADD reads 1-0 user 7 post 42
XADD reads 2-0 user 7 post 17
XADD reads 3-0 user 7 post 42
XRANGE reads (1-0 +
```

`XRANGE`의 시작 ID 앞에 붙인 `(`는 해당 기록을 제외합니다. 끝의 `+`는 마지막 기록까지 읽으라는 뜻입니다. 작업이 `1-0`까지 처리했다고 저장해 뒀다면 재시작할 때 `2-0`과 `3-0`을 읽을 수 있습니다. 같은 42번 글을 두 번 읽어도 방문마다 ID가 달라서 어디까지 처리했는지 구분할 수 있습니다. 처리한 기록을 다시 읽을 수 있는 기간은 Stream에 그 기록을 얼마나 오래 남겨 두느냐에 달려 있습니다.

---

## 5. 같은 자료구조의 메모리 사용량이 달라지는 이유

`INCR views:42`로 조회 수를 올린 뒤 Redis에 이 키의 타입을 물어보면 `string`이라고 답합니다. 메모리에 어떤 형식으로 저장했는지도 따로 볼 수 있습니다.

```text
127.0.0.1:6379> INCR views:42
(integer) 1
127.0.0.1:6379> TYPE views:42
string
127.0.0.1:6379> OBJECT ENCODING views:42
"int"
```

`TYPE`은 이 키에 어떤 명령을 쓸 수 있는지 알려 줍니다. `OBJECT ENCODING`은 Redis가 현재 값을 메모리에 담은 방식을 보여줍니다. 숫자로 표현할 수 있는 문자열을 내부에서 정수로 보관해도 `GET`으로 읽을 수 있습니다.

인기 글 순위도 글 수가 늘면 저장 방식이 달라집니다. Redis 8.12.2와 Valkey 9.2.2에서 `zset-max-listpack-entries`는 128, `zset-max-listpack-value`는 64바이트였습니다. 짧은 글 번호를 쓰고 항목 수만 바꿔 봤습니다. 아래 명령은 빈 실습용 Redis에 접속할 수 있는 셸에서 한 번 실행합니다. Valkey에서는 명령 이름 `redis-cli`를 `valkey-cli`로 바꿉니다.

```bash
redis-cli CONFIG GET zset-max-listpack-entries zset-max-listpack-value
for i in $(seq 1 128); do
  redis-cli ZADD lab:rank "$i" "post:$i" >/dev/null
done
redis-cli TYPE lab:rank
redis-cli OBJECT ENCODING lab:rank
redis-cli MEMORY USAGE lab:rank SAMPLES 0
redis-cli ZADD lab:rank 129 post:129
redis-cli TYPE lab:rank
redis-cli OBJECT ENCODING lab:rank
redis-cli MEMORY USAGE lab:rank SAMPLES 0
redis-cli ZREM lab:rank post:129
redis-cli TYPE lab:rank
redis-cli OBJECT ENCODING lab:rank
redis-cli MEMORY USAGE lab:rank SAMPLES 0
```

두 엔진에서 각각 새 컨테이너를 띄워 위 과정을 세 번씩 반복했습니다. 세 번 모두 같은 값이 나오면 한 값으로, 달라지면 최솟값과 최댓값으로 적었습니다.

| 항목 수 | 두 엔진의 타입 | 내부 인코딩 | Redis 8.12.2 | Valkey 9.2.2 |
| --- | --- | --- | ---: | ---: |
| 128개 | `zset` | `listpack` | 1,463 B | 1,568 B |
| 129개 | `zset` | `btree` | 7,563 B | 8,816-8,944 B |
| 129번째 글 삭제 후 128개 | `zset` | `btree` | 4,107 B | 8,792-8,920 B |

작은 정렬 집합에서는 항목과 점수를 연속된 메모리에 촘촘히 담습니다. 이 형식이 `listpack`입니다. 이 실험에서는 129번째 글을 넣자 두 엔진 모두 순서를 관리하는 B+ 트리로 바뀌었습니다. 새 글 한 건을 추가하면서 기존 128개 항목을 저장하는 방식까지 달라진 겁니다.

마지막 행은 `ZREM lab:rank post:129`를 실행한 뒤 다시 측정한 결과입니다. **처음과 똑같은 글 128개를 담고 있어도 인코딩은 `btree`로 남았습니다.** 항목 수만 보고 메모리 사용량을 추정하기 어려운 이유입니다. 표의 값은 64비트 환경에서 `MEMORY USAGE`로 확인한 키 하나의 추정치입니다. 서버 프로세스 전체가 차지하는 메모리는 별도로 측정해야 합니다.

최근 본 글을 20개만 보여주기로 했다면, 먼저 21번째 방문이 들어왔을 때 무엇을 버려도 되는지 정해야 합니다. 같은 글을 열 때마다 한 줄씩 쌓는 List의 20건과 글마다 마지막 순번만 남긴 Sorted Set의 20건은 독자에게 서로 다른 목록을 보여줍니다.

---

## 6. Reference

- [Redis Docs - Data types](https://redis.io/docs/latest/develop/data-types/)
- [Redis Docs - HSET](https://redis.io/docs/latest/commands/hset/)
- [Redis Docs - LPUSH](https://redis.io/docs/latest/commands/lpush/)
- [Redis Docs - SADD](https://redis.io/docs/latest/commands/sadd/)
- [Redis Docs - ZADD](https://redis.io/docs/latest/commands/zadd/)
- [Redis Docs - ZRANGE](https://redis.io/docs/latest/commands/zrange/)
- [Redis Docs - XRANGE](https://redis.io/docs/latest/commands/xrange/)
- [Redis Docs - OBJECT ENCODING](https://redis.io/docs/latest/commands/object-encoding/)
- [Redis Docs - MEMORY USAGE](https://redis.io/docs/latest/commands/memory-usage/)
- [Redis 8.12.2 - Sorted set implementation](https://github.com/redis/redis/blob/8.12.2/src/t_zset.c#L17-L19)
- [Valkey - Valkey 9.2 release](https://valkey.io/blog/valkey-9.2-release/)

> **궁금하신 점이나 추가해야 할 부분은 댓글이나 아래의 링크를 통해 문의해주세요.**  
> **Written with [KKamJi](https://www.linkedin.com/in/taejikim/)**  
{: .prompt-info}
