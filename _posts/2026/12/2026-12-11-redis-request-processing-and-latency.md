---
title: "Redis와 Valkey의 요청 처리와 지연 시간"
description: "Redis와 Valkey의 요청 처리 경로를 비교합니다. 파이프라인으로 처리량을 높이는 방법과 I/O 스레드를 늘려도 긴 명령이 다른 연결을 지연시키는 이유를 실험으로 설명합니다."
date: 2026-12-11 08:00:00 +0900
author: kkamji
categories: [System, DB]
tags: [redis, valkey, resp, pipelining, latency]
comments: true
published: true
image:
  path: /assets/img/system/redis/redis-stack-logo.png
  width: 547
  height: 365
  alt: 빨간 스택 아이콘과 회색 redis 글자로 된 Redis 로고
---

Redis에서 `PING`을 보내면 서버는 `PONG`을 돌려줍니다. 읽을 키도 계산할 값도 없는 명령인데, 다른 클라이언트가 긴 명령을 실행하는 동안에는 응답이 얼마나 늦어질까요?

첫 번째 연결에서 Lua 스크립트 전송을 마치고 약 3 ms 뒤 두 번째 연결에서 `PING`을 보냈습니다. Redis 8.12.2와 Valkey 9.2.2 모두 평소 1 ms도 걸리지 않던 응답이 이때는 30 ms를 넘었습니다(중앙값). 이 중 얼마를 `PING` 자체가 썼는지 알려면, 클라이언트가 응답을 기다린 시간과 서버가 명령을 실행한 시간을 따로 봐야 합니다.

---

## 1. 요청 바이트가 명령이 되기까지

Redis와 Valkey의 클라이언트는 TCP 또는 Unix 소켓으로 접속합니다. 클라이언트가 `GET account:42`를 보내면, 서버가 받는 일반적인 요청은 명령 이름과 인자를 담은 RESP 배열입니다. RESP는 Redis Serialization Protocol의 약자입니다. 아래에서 `\r\n`은 실제 CRLF 바이트를 나타냅니다.

```text
*2\r\n$3\r\nGET\r\n$10\r\naccount:42\r\n
```

TCP의 읽기 한 번이 RESP 명령 하나와 일치할 필요는 없습니다. 여러 명령의 바이트가 한 번에 도착하거나 하나의 명령이 나뉘어 도착할 수 있습니다. 서버는 RESP에 들어 있는 길이와 타입 표식을 사용해 요청을 복원합니다.

RESP 버전은 클라이언트가 받는 응답의 형태에도 영향을 줍니다. 같은 hash를 조회했을 때 두 엔진 모두 `HGETALL`에 대해 RESP2에서는 필드와 값이 번갈아 나오는 배열을 반환했습니다. `HELLO 3`으로 전환한 연결에서는 같은 내용을 map으로 반환했습니다. 프로토콜을 바꿔도 서버 안의 hash나 명령의 실행 순서가 바뀌지는 않습니다. 클라이언트에서 응답을 해석하는 방법이 바뀝니다.

---

## 2. 소켓 I/O와 데이터에 대한 명령 실행

소켓에서 읽은 바이트를 파싱하는 단계와, 그 명령을 데이터에 실행하는 단계를 나눠서 봐야 합니다. Redis와 Valkey 모두 설정과 조건에 따라 I/O 스레드에서 소켓 작업 일부를 처리합니다. Redis 8.12.2의 고정 소스에는 I/O 스레드가 준비한 명령을 메인 스레드가 실행하는 경로가 있습니다. Valkey 9.2.2도 I/O job을 처리하는 코드와 메인 스레드에서 일반 명령을 실행하는 경로가 나뉩니다. 두 버전에서 `io-threads=4`는 메인 스레드 1개와 I/O 워커 최대 3개를 뜻합니다. 연결과 부하에 따라 워커에 맡기는 I/O가 달라집니다.

두 서버에서 `io-threads=4`로 TCP `GET` 부하를 주자 `INFO STATS`의 `io_threaded_reads_processed`와 `io_threaded_writes_processed`가 증가했습니다. 별도 실험에서는 `EVAL`과 `PING`에 서로 다른 Unix 소켓 연결을 사용했습니다. TCP 실험의 카운터는 Unix 소켓의 `PING`을 워커가 처리했다는 증거가 아닙니다.

| 엔진 | `io-threads` | 유휴 `PING` | `EVAL`과 겹친 `PING` | `SLOWLOG`의 `EVAL` |
| --- | ---: | ---: | ---: | ---: |
| Redis 8.12.2 | 1 | 0.095 ms | 34.892 ms | 37.822 ms |
| Redis 8.12.2 | 4 | 0.161 ms | 32.745 ms | 35.530 ms |
| Valkey 9.2.2 | 1 | 0.082 ms | 32.894 ms | 35.770 ms |
| Valkey 9.2.2 | 4 | 0.091 ms | 32.763 ms | 35.648 ms |

각 설정에서 유휴 상태의 `PING`은 20회, `EVAL`과 겹친 `PING`은 7회 측정했습니다. 일곱 번 모두 `PING`을 보낼 때까지 첫 번째 연결은 `EVAL` 응답을 기다리고 있었습니다. 표에는 각 측정값의 중앙값을 적었습니다. `PING`은 클라이언트에서 전송부터 응답 파싱까지 잰 시간이고, `EVAL`은 서버의 `SLOWLOG`에 기록된 실행 시간입니다. 서버가 `EVAL`을 시작하거나 `PING`을 읽은 정확한 시각은 계측하지 않았습니다.

**두 엔진 모두 `io-threads`를 4로 늘려도 다른 연결의 `PING` 응답에 30 ms 이상 걸렸습니다.** `EVAL` 자체의 실행 시간도 조건마다 달랐으므로 두 설정 사이의 응답 시간 차이를 I/O 스레드의 효과로 단정하기는 어렵습니다.

영속성이나 일부 모듈 작업까지 전부 메인 스레드가 실행한다고 일반화할 수는 없습니다. 여기서 관측한 것은 일반 키 명령과 유한 반복을 수행하는 Lua 스크립트의 실행 경계입니다.

---

## 3. 파이프라인은 응답을 기다리는 횟수를 줄입니다

클라이언트가 `GET`을 보내고 응답이 올 때까지 기다린 뒤 다음 `GET`을 보내면, 한 연결은 직렬로 왕복합니다. 파이프라인은 앞선 응답을 다 읽기 전에 후속 명령을 전송합니다. 여러 요청이 진행 중일 수 있어 왕복과 소켓 처리 비용을 여러 명령에 나눌 수 있습니다. 서버가 여러 명령을 하나의 원자적 작업으로 실행한다는 의미는 아닙니다.

두 엔진에서 같은 64 B 값에 대한 `GET`을 비교했습니다. I/O 스레드 설정은 `1`, 연결은 24개로 고정했습니다. 각 조건에서 30,000건을 실행했고 첫 실행을 버린 뒤 세 번의 중앙값을 사용했습니다. 서버와 벤치마크 클라이언트는 한 Docker 컨테이너 안에서 TCP loopback을 사용했고 4 vCPU 한도를 공유했습니다.

| 엔진 | 깊이 1 처리량 | 깊이 16 처리량 | 깊이 1 first-read p99 | 깊이 16 first-read p99 |
| --- | ---: | ---: | ---: | ---: |
| Redis 8.12.2 | 80,645 ops/s | 1,428,572 ops/s | 0.247 ms | 0.279 ms |
| Valkey 9.2.2 | 84,986 ops/s | 1,250,000 ops/s | 0.279 ms | 0.439 ms |

두 엔진에서 파이프라인을 깊게 했을 때 초당 완료 명령이 늘었습니다. 두 도구는 배치 전송 시작부터 첫 읽기 콜백까지 걸린 시간을 응답을 읽고 파싱하기 전에 한 번 잽니다. 같은 값을 배치 내 완료 응답의 히스토그램에 재사용합니다. 표의 p99는 전체 실행에서 샘플을 합산한 p99가 아니라, **실행별 first-read p99의 중앙값**입니다. 앱이 각 응답을 끝까지 받아 해석하는 시간과 구분해야 합니다.

아래는 비교 형태만 보여주는 간이 명령입니다. Redis 8.12.2 또는 Valkey 9.2.2 격리 서버에 64 B 값의 `bench:key`를 준비하고 `io-threads=1`로 설정합니다. 서버와 같은 네트워크 네임스페이스에서 각 명령을 4회 실행하고 첫 결과를 제외합니다. Valkey에서는 `valkey-benchmark`를 사용합니다.

```bash
redis-benchmark -h 127.0.0.1 -c 24 -n 30000 -P 1 --csv GET bench:key
redis-benchmark -h 127.0.0.1 -c 24 -n 30000 -P 16 --csv GET bench:key
```

4 KiB 값과 깊이 16에서는 설정을 `io-threads=1`에서 `4`로 바꿨을 때 Redis 처리량이 625,000에서 461,538 ops/s로 낮아졌고 Valkey는 697,674에서 882,353 ops/s로 높아졌습니다. 같은 컨테이너에서 클라이언트와 서버가 CPU를 공유하므로 그 차이를 엔진 구현 하나에 돌릴 수 없습니다. 다른 호스트의 클라이언트, TLS, 혼합 명령이나 지속 부하는 측정하지 않았습니다.

운영에서 파이프라인의 깊이를 정할 때는 명령 개수와 예상 응답 바이트를 함께 제한하는 편이 안전합니다. 클라이언트가 아직 읽지 않은 응답이 늘면 서버의 출력 버퍼도 커질 수 있습니다. **작은 응답 16개와 큰 응답 16개는 같은 깊이여도 서버와 클라이언트에 같은 비용을 만들지 않습니다.**

---

## 4. 파이프라인, 트랜잭션, Lua의 경계

파이프라인은 전송 방식입니다. `MULTI`와 `EXEC`는 여러 명령의 실행이 다른 클라이언트 명령에 끊기지 않게 하는 방식입니다. 둘을 함께 사용할 수 있지만 서로를 대체하지 못합니다.

격리 서버 두 곳에서 숫자 문자열 `0`과 숫자로 해석할 수 없는 문자열 `text`에 `INCR`를 각각 호출했습니다. 둘 다 큐에 들어간 뒤 `EXEC`에서 두 번째가 실패했습니다. 첫 번째 키의 결과는 `1`로 남았습니다. 아래는 두 엔진에서 공통으로 관측한 결과를 정리한 것입니다.

```text
SET lab:good 0       => OK
SET lab:bad text     => OK
MULTI               => OK
INCR lab:good       => QUEUED
INCR lab:bad        => QUEUED
EXEC                => [1, ERR value is not an integer or out of range]
GET lab:good        => "1"
```

**다른 클라이언트가 실행 중간에 끼어들지 않는 것과 오류 시 이미 실행한 작업을 되돌리는 것은 다른 보장입니다.** 큐에 넣는 단계에서 난 오류로 트랜잭션 전체가 거부되는 경우는 위와 같은 실행 중 오류와 구분합니다.

Valkey 9.2는 `EXEC IFEQ key value`처럼 실행 시점에 조건을 평가하는 문법을 추가했습니다. Valkey 9.2.2에서는 값이 불일치하자 null을 반환하고 큐의 명령을 실행하지 않았습니다. Redis 8.12.2에서는 `EXEC`가 인자를 받지 않으므로 인자 개수 오류로 트랜잭션이 폐기됐습니다(`EXECABORT`). 두 엔진이 지원하는 `WATCH`는 감시를 시작한 뒤 키가 바뀌었는지를 봅니다. Valkey의 `IFEQ`는 `EXEC` 시점에 값이 일치하는지를 봅니다.

Lua와 서버에 등록한 Functions는 서버에서 로직을 한 번에 실행하는 수단입니다. 조건을 읽고 후속 작업을 정하기 위해 클라이언트가 여러 번 왕복하지 않아도 됩니다. 대신 단일 호출이 오래 실행되면 다른 요청이 기다릴 수 있습니다. 2절의 Lua는 이 비용만 분리해 보기 위해 외부 호출 없이 반복 계산만 수행했습니다.

---

## 5. 앱 응답 시간과 `SLOWLOG` 실행 시간

앱의 요청 시간에는 연결 풀 대기, 네트워크 왕복, 서버 실행 순서를 기다린 시간, 응답 수신과 디코딩이 모두 들어갈 수 있습니다. `SLOWLOG`는 이 전체 시간을 재는 도구가 아닙니다. 실험에서는 실행 시간 임계값을 1,000 us로 설정하고 각 조건의 `SLOWLOG`에서 `EVAL` 7건씩을 확인했습니다. 보존한 표본은 `EVAL`만 골라낸 값이므로, `PING`이 로그에 있었는지는 이 표본으로 판단하지 않습니다.

Redis 8.12.2의 `SLOWLOG GET`은 8필드였습니다. 3번째는 실행 시간(us), 7번째는 전체 인자 수, 8번째는 CPU 시간의 상한 추정치(us)입니다. CPU 시간 필드의 `0`은 미계측일 수 있습니다. Valkey 9.2.2의 `SLOWLOG GET`은 `COMMANDLOG`의 `SLOW` 기록을 6필드로 읽습니다.

Valkey에서 `commandlog-reply-larger-than 8192`를 적용하고 64 KiB 값을 조회하자 `COMMANDLOG GET 10 LARGE-REPLY`에 `GET`이 남았습니다. Valkey 로그의 3번째 필드는 `SLOW`에서는 실행 시간(us), `LARGE-REPLY`에서는 RESP 프레이밍을 포함한 응답 크기(B)입니다. 여기서 64 KiB는 저장한 값의 크기입니다. 실제 소켓으로 전송한 바이트를 잰 것은 아닙니다.

p99가 오르면 먼저 같은 시간대의 앱 요청, 명령 종류, 응답 크기와 서버 로그를 맞춰 봅니다. 실행 시간이 긴 명령이 있으면 해당 명령이 다루는 데이터 양을 줄이는 것이 우선입니다. 실행 로그가 조용해도 큰 응답과 출력 버퍼가 같이 늘었다면 반환 범위와 파이프라인 깊이를 점검합니다. 클라이언트의 연결 풀 대기와 네트워크 지연은 서버 명령 로그와 별도로 측정합니다. 그래야 I/O 스레드를 늘릴 문제인지, 메인 실행 경로의 작업이나 클라이언트 대기를 줄일 문제인지 판단할 수 있습니다.

---

## 6. Reference

- [Redis Docs - RESP specification](https://redis.io/docs/latest/develop/reference/protocol-spec/)
- [Redis Docs - Pipelining](https://redis.io/docs/latest/develop/using-commands/pipelining/)
- [Redis Docs - Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/)
- [Valkey - 9.2 release and conditional EXEC](https://valkey.io/blog/valkey-9.2-release/)
- [Redis 8.12.2 - I/O to main thread handoff](https://github.com/redis/redis/blob/048c952b2e2625af56ed152431a18556804a322d/src/iothread.c#L688-L695)
- [Valkey 9.2.2 - Socket input worker](https://github.com/valkey-io/valkey/blob/c949477343c6fcdd984530d905f8b73f35951da8/src/networking.c#L7278-L7343)
- [Valkey 9.2.2 - Main thread handles completed I/O reads](https://github.com/valkey-io/valkey/blob/c949477343c6fcdd984530d905f8b73f35951da8/src/io_threads.c#L1219-L1243)
- [Valkey 9.2.2 - Command execution path](https://github.com/valkey-io/valkey/blob/c949477343c6fcdd984530d905f8b73f35951da8/src/networking.c#L4759-L4771)
- [Redis 8.12.2 - Benchmark latency sampling](https://github.com/redis/redis/blob/048c952b2e2625af56ed152431a18556804a322d/src/redis-benchmark.c#L452-L541)
- [Valkey 9.2.2 - Benchmark latency sampling](https://github.com/valkey-io/valkey/blob/c949477343c6fcdd984530d905f8b73f35951da8/src/valkey-benchmark.c#L778-L861)
- [Redis 8.12.2 - SLOWLOG response fields](https://github.com/redis/redis/blob/048c952b2e2625af56ed152431a18556804a322d/src/slowlog.c#L285-L345)
- [Valkey 9.2.2 - Command log and reply size](https://github.com/valkey-io/valkey/blob/c949477343c6fcdd984530d905f8b73f35951da8/src/commandlog.c#L132-L208)

> **궁금하신 점이나 추가해야 할 부분은 댓글이나 아래의 링크를 통해 문의해주세요.**  
> **Written with [KKamJi](https://www.linkedin.com/in/taejikim/)**  
{: .prompt-info}
