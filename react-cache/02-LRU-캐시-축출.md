# 02. LRU 캐시와 한가할 때의 축출

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-cache`
> 핵심 소스: `packages/react-cache/src/LRU.js`

## 무엇을 / 왜

`react-cache`는 Suspense 기반으로 비동기 데이터를 읽는 실험적 패키지다(read 경로의 전체 흐름은 [README.md](README.md)와 인접 챕터에서 다룬다). 이 패키지는 한 번 가져온 결과를 메모리에 캐싱해 두는데, 캐시가 무한정 커지면 메모리 누수가 된다. 그래서 **오래 안 쓴 항목부터 버리는 LRU(Least Recently Used) 정책**이 필요하다.

이 챕터가 답하는 질문은 세 가지다.

1. "가장 최근에 쓴 항목"과 "가장 오래된 항목"을 어떻게 O(1)로 추적하는가? → **원형 이중 연결 리스트(circular doubly-linked list)**.
2. 항목을 읽거나(`access`) 넣을(`add`) 때마다 어떻게 "최근 사용 순서"를 갱신하는가? → **head로 이동(move-to-front)**.
3. 한도(기본 500)를 넘었을 때, 어떻게 **read 경로를 막지 않고** 가장 오래된 항목을 버리는가? → **scheduler의 `IdlePriority`로 축출을 한가할 때 비동기 예약**.

`LRU.js`는 React에 의존하지 않는 순수 자료구조 모듈이다. `scheduler` 하나만 import한다.

```js
import * as Scheduler from 'scheduler';

// Intentionally not named imports because Rollup would
// use dynamic dispatch for CommonJS interop named imports.
const {
  unstable_scheduleCallback: scheduleCallback,
  unstable_IdlePriority: IdlePriority,
} = Scheduler;
```

가져오는 건 딱 두 개 — 콜백 예약 함수 `scheduleCallback`과 가장 낮은 우선순위 `IdlePriority`다. 주석이 named import를 피한 이유까지 적어 둔다(Rollup의 CommonJS interop이 동적 디스패치를 쓰는 것을 막으려는 빌드 최적화). 이 두 개가 "축출을 한가할 때 미룬다"는 이 모듈의 핵심 설계를 가능하게 한다.

## 핵심 타입 / 모듈

`createLRU`는 클래스가 아니라 **클로저로 캡슐화한 상태 + 네 개의 메서드**를 돌려주는 팩토리다. 상태는 모두 함수 안의 지역 변수라 외부에서 건드릴 수 없다.

```js
export function createLRU<T>(limit: number): LRU<T> {
  let LIMIT = limit;

  // Circular, doubly-linked list
  let first: Entry<T> | null = null;
  let size: number = 0;

  let cleanUpIsScheduled: boolean = false;
  ...
```

세 개의 클로저 상태가 전부다.

```
┌──────────────────────────────────────────────────────────────┐
│  LIMIT               축출 임계치 (react-cache는 500을 넘김)    │
│  first               리스트의 head = "가장 최근에 쓴 항목"     │
│  size                현재 항목 수                              │
│  cleanUpIsScheduled  "축출 콜백을 이미 예약했다" (중복 예약 방지)│
└──────────────────────────────────────────────────────────────┘
```

각 항목은 `Entry<T>`로, 값과 삭제 콜백, 그리고 양쪽 이웃 포인터를 갖는다.

```js
type Entry<T> = {
  value: T,
  onDelete: () => mixed,
  previous: Entry<T>,
  next: Entry<T>,
};
```

`onDelete`가 중요하다. LRU는 값이 무엇인지 모른 채 항목을 버리기만 하면 되는데, 그 항목이 외부(여기서는 `ReactCacheOld`의 `Map`)에도 등록돼 있다면 함께 지워줘야 한다. 그 "버릴 때 같이 해줄 일"을 항목마다 콜백으로 들고 다닌다. `ReactCacheOld`는 `lru.add(newResult, deleteEntry.bind(null, resource, key))`처럼 `Map`에서 키를 지우는 콜백을 넘긴다(`packages/react-cache/src/ReactCacheOld.js:127`).

### 왜 원형 이중 연결 리스트인가

LRU가 O(1)로 해야 하는 연산은 세 가지다 — (a) 임의 항목을 리스트 중간에서 떼어내기, (b) 그 항목을 head에 붙이기, (c) tail(가장 오래된 항목)을 찾기. 단방향 리스트로는 (a)에서 이전 노드를 찾느라 O(n)이 든다. **이중** 연결이면 `entry.previous`로 즉시 떼어낼 수 있다. **원형**으로 만들면 `first.previous`가 곧 tail이라, 별도 tail 포인터 없이 가장 오래된 항목에 O(1)로 닿는다.

```
   first (head, MRU)                              tail (LRU)
     │                                              │
     ▼                                              ▼
   ┌─────┐   next   ┌─────┐   next   ┌─────┐  next ┌─────┐
   │  D  │ ───────▶ │  C  │ ───────▶ │  B  │ ────▶ │  A  │
   │     │ ◀─────── │     │ ◀─────── │     │ ◀──── │     │
   └─────┘ previous └─────┘ previous └─────┘  prev └─────┘
     ▲                                              │
     └──────────────────────────────────────────────┘
        first.previous = tail,  tail.next = first   (원형으로 닫힘)
```

`first`(head)가 가장 최근에 쓴 항목(MRU), `first.previous`(tail)가 가장 오래된 항목(LRU)이다. 축출은 항상 tail에서 일어난다.

## 동작 흐름

### 흐름 1 — `add`/`access`가 항목을 head로 끌어올린다

읽거나 새로 넣을 때마다 해당 항목이 head(`first`)가 된다. 이게 "최근 사용 순서"를 유지하는 전부다.

```
 access(B)  ← 중간에 있던 B를 읽음
     │
     │ ① B를 현재 위치에서 떼어냄
     │     B.previous.next = B.next
     │     B.next.previous = B.previous
     ▼
   ┌─────┐      ┌─────┐      ┌─────┐
   │  D  │ ───▶ │  C  │ ───▶ │  A  │        (B 빠진 상태)
   └─────┘      └─────┘      └─────┘
     │ ② B를 head에 붙임
     │     last = first.previous (= A, tail)
     │     last.next = B ; B.previous = last
     │     first.previous = B ; B.next = first
     │     first = B
     ▼
   ┌─────┐  ┌─────┐  ┌─────┐  ┌─────┐
   │  B  │─▶│  D  │─▶│  C  │─▶│  A  │       (B가 새 head = MRU)
   └─────┘  └─────┘  └─────┘  └─────┘
     │ ③ scheduleCleanUp() — size가 LIMIT 넘으면 축출 예약
     ▼
```

### 흐름 2 — 한도 초과 시 한가할 때 비동기로 축출

핵심은 `access`/`add`가 **그 자리에서 항목을 지우지 않는다**는 점이다. 대신 "나중에 한가할 때 지워라"를 scheduler에 예약하고 곧장 값을 반환한다. read 경로(렌더 중 호출되는 Suspense 경로)는 멈추지 않는다.

```
 access(entry) 또는 setLimit(작은값)
     │
     ▼
 scheduleCleanUp()
     │  cleanUpIsScheduled === false  &&  size > LIMIT ?
     │     ├ 아니오 → 아무것도 안 함 (이미 예약됐거나 한도 이내)
     │     └ 예
     │         cleanUpIsScheduled = true
     ▼         scheduleCallback(IdlePriority, cleanUp)
     │
     │   ← 여기서 access는 즉시 return entry.value (read 안 막힘)
     │
     ▼  ─ ─ ─ (scheduler가 "할 일 없는 한가한 시점"에 호출) ─ ─ ─
 cleanUp()
     │  cleanUpIsScheduled = false      ← 다음 예약을 받을 수 있게 풂
     ▼
 deleteLeastRecentlyUsedEntries(LIMIT)
     │  last = first.previous (= tail, 가장 오래된 항목)
     │  while (size > targetSize && last !== null):
     │     ┌─────────────────────────────────────────┐
     │     │ onDelete = last.onDelete                 │
     │     │ 리스트에서 last 분리 (size -= 1)          │
     │     │ last = last.previous  (한 칸 더 오래된 쪽)│
     │     │ onDelete()   ← 분리 끝난 뒤 호출          │
     │     └─────────────────────────────────────────┘
     ▼
   tail부터 size가 LIMIT 이하가 될 때까지 제거
```

"한가할 때"가 코드로 어떻게 보장될까? `IdlePriority`로 예약된 작업은 scheduler에서 timeout이 `maxSigned31BitInt`(약 12일)로 설정된다(`packages/scheduler/src/forks/Scheduler.js:365`). 즉 사실상 만료되지 않으므로, scheduler에 그보다 급한 작업이 하나라도 있으면 계속 뒤로 밀린다. 결과적으로 축출은 **메인 스레드가 진짜로 한가할 때만** 실행된다. 우선순위 체계 자체는 [scheduler 챕터](../scheduler/01-우선순위와-타이밍.md)에서 다룬다.

## 핵심 함수

### `add` — 새 항목을 head에 매단다

```js
function add(value: Object, onDelete: () => mixed): Entry<Object> {
  const entry = {
    value,
    onDelete,
    next: null as any,
    previous: null as any,
  };
  if (first === null) {
    entry.previous = entry.next = entry;
    first = entry;
  } else {
    // Append to head
    const last = first.previous;
    last.next = entry;
    entry.previous = last;

    first.previous = entry;
    entry.next = first;

    first = entry;
  }
  size += 1;
  return entry;
}
```

두 경우로 갈린다. 리스트가 비어 있으면(`first === null`) 새 항목이 자기 자신을 가리키게 해서 "크기 1짜리 원형 리스트"를 만든다(`entry.previous = entry.next = entry`). 이미 항목이 있으면 tail(`first.previous`)과 현재 head(`first`) 사이에 끼워 넣고 자신을 새 `first`로 만든다 — 새로 넣은 것이 곧 가장 최근 사용이라는 의미다. 주목할 점: `add`는 `scheduleCleanUp`을 **부르지 않는다**. 새 항목을 넣을 때의 축출 트리거는 호출자(`accessResult`)가 같은 항목을 곧 `access`하지 않으므로, 한도 검사는 다음 `access`/`setLimit` 때 일어난다. (`add`의 반환값 `entry`를 호출자가 보관했다가 다음에 `access`로 넘긴다.)

### `access` — 항목을 head로 옮기고 한도를 점검한다

```js
function access(entry: Entry<T>): T {
  const next = entry.next;
  // $FlowFixMe[invalid-compare]
  if (next !== null) {
    // Entry already cached
    const resolvedFirst: Entry<T> = first as any;
    if (first !== entry) {
      // Remove from current position
      const previous = entry.previous;
      previous.next = next;
      next.previous = previous;

      // Append to head
      const last = resolvedFirst.previous;
      last.next = entry;
      entry.previous = last;

      resolvedFirst.previous = entry;
      entry.next = resolvedFirst;

      first = entry;
    }
  } else {
    // Cannot access a deleted entry
    // TODO: Error? Warning?
  }
  scheduleCleanUp();
  return entry.value;
}
```

먼저 `entry.next`로 항목이 아직 살아 있는지 확인한다 — 축출된 항목은 `deleteLeastRecentlyUsedEntries`에서 `next`/`previous`가 `null`로 끊겼기 때문이다. 살아 있고 이미 head가 아니면(`first !== entry`) 현재 위치에서 떼어내(흐름 1의 ①) head에 다시 붙인다(②). 이미 head면 이동이 필요 없다. 그리고 **항상 `scheduleCleanUp()`을 호출한 뒤** 값을 반환한다 — 이 한 줄이 "읽을 때마다 한도를 점검하되, 점검 자체는 비동기로 미룬다"를 만든다. 반환 직전 `scheduleCleanUp`이 무거운 일을 하지 않으므로(아래) read 경로는 빠르다.

### `scheduleCleanUp` — 축출을 한 번만, 한가할 때 예약한다

```js
function scheduleCleanUp() {
  if (cleanUpIsScheduled === false && size > LIMIT) {
    // The cache size exceeds the limit. Schedule a callback to delete the
    // least recently used entries.
    cleanUpIsScheduled = true;
    scheduleCallback(IdlePriority, cleanUp);
  }
}
```

두 가드가 핵심이다. `cleanUpIsScheduled === false`는 **중복 예약을 막는다** — 한도를 넘긴 상태에서 `access`가 100번 불려도 축출 콜백은 단 하나만 예약된다. `size > LIMIT`는 한도 이내면 아예 예약하지 않는다. 둘 다 통과하면 `IdlePriority`로 `cleanUp`을 예약하는데, 이것이 read를 막지 않는 비결이다. `cleanUp`은 콜백이 실제로 실행될 때 곧바로 `cleanUpIsScheduled = false`로 플래그를 풀어, 그 이후의 한도 초과가 다시 새 축출을 예약할 수 있게 한다.

### `deleteLeastRecentlyUsedEntries` — tail부터 잘라낸다

```js
function deleteLeastRecentlyUsedEntries(targetSize: number) {
  // Delete entries from the cache, starting from the end of the list.
  if (first !== null) {
    const resolvedFirst: Entry<T> = first as any;
    let last: null | Entry<T> = resolvedFirst.previous;
    while (size > targetSize && last !== null) {
      const onDelete = last.onDelete;
      const previous = last.previous;
      last.onDelete = null as any;

      // Remove from the list
      last.previous = last.next = null as any;
      if (last === first) {
        // Reached the head of the list.
        first = last = null;
      } else {
        (first as any).previous = previous;
        previous.next = first as any;
        last = previous;
      }

      size -= 1;

      // Call the destroy method after removing the entry from the list. If it
      // throws, the rest of cache will not be deleted, but it will be in a
      // valid state.
      onDelete();
    }
  }
}
```

`first.previous`(tail = 가장 오래된 항목)부터 시작해 `size`가 `targetSize`(보통 `LIMIT`) 이하가 될 때까지 거꾸로 거슬러 올라가며 제거한다. 각 단계에서 (1) `onDelete`를 먼저 떼어 두고, (2) 항목의 `previous`/`next`를 `null`로 끊어 리스트에서 분리하고, (3) `size`를 줄인 뒤, (4) **마지막에** `onDelete()`를 호출한다. 이 순서가 의도적이다 — 주석이 명시하듯, `onDelete()`가 예외를 던져도 그 항목은 이미 리스트에서 제거된 **유효한 상태**라, 나머지 캐시가 망가지지 않는다. tail이 곧 head가 되는 순간(`last === first`)은 마지막 한 항목까지 지우는 경우이고, 이때 리스트를 통째로 비운다(`first = last = null`).

`last.next` 대신 `last.previous`로 이동하는 점에 주목하라 — head→tail 방향이 "최근→오래됨"이므로, tail에서 `previous`를 따라가면 **다음으로 오래된 항목**으로 간다. 가장 오래된 것부터 차례로 잘리는 LRU 의미가 여기서 실현된다.

## 설계 포인트 / 확장점

- **동기 갱신, 비동기 축출의 분리.** `add`/`access`/`update`는 즉시 끝나는 O(1) 포인터 조작만 하고, 비용이 드는 대량 삭제(`onDelete` 콜백 N번 호출 포함)는 `IdlePriority` 콜백으로 분리했다. read 경로는 렌더 도중 도는 hot path라, 거기서 동기적으로 N개를 지우면 렌더가 끊긴다. 이 분리가 이 모듈의 가장 큰 설계 결정이다.
- **`size > LIMIT`로 "넘김"을 허용한다.** 한도에 정확히 맞추지 않고 일시적으로 초과를 허용한다. 축출이 한가할 때까지 밀리므로, 바쁜 동안에는 캐시가 500을 넘을 수 있다. 메모리 상한의 엄밀성을 포기하는 대신 read 지연을 0으로 만드는 트레이드오프다.
- **`cleanUpIsScheduled` 단일 플래그로 디바운스.** 폭주하는 `access` 호출에도 예약은 하나로 합쳐진다(scheduler 큐에 콜백이 쌓이지 않음). 실행 시점에 한 번에 `LIMIT`까지 끌어내린다.
- **`onDelete`로 외부 자료구조와 동기화.** LRU는 값의 정체를 모른 채, 항목별 콜백으로 "버릴 때 같이 정리할 일"을 위임받는다. `ReactCacheOld`는 이걸로 `Map` 엔트리를 지운다. 자료구조와 캐시 정책을 깔끔히 분리한 형태다.
- **`setLimit`도 축출을 트리거한다.** `unstable_setGlobalCacheLimit`이 호출하는 `setLimit`은 `LIMIT`을 바꾼 뒤 `scheduleCleanUp`을 부른다. 한도를 줄이면 그 즉시(정확히는 한가할 때) 초과분이 축출 예약된다.
- **fork 없음.** `LRU.js`는 환경별 교체본(`forks/`, `*.www.js` 등)이 없는 단일 구현이다. 단, 의존하는 `scheduler`는 fork 구조를 가진다([scheduler 챕터](../scheduler/README.md) 참고). 이 모듈은 `scheduler`의 OSS 기본 동작만 가정한다.
- **"deleted entry" 접근은 무처리.** `access`에서 `next === null`(이미 축출된 항목)이면 아무 일도 하지 않고 값을 반환한다. 코드에는 `// TODO: Error? Warning?`만 남아 있다 — react-cache 자체가 은퇴 예정인 실험적 패키지라 다듬지 않은 흔적이다(`ReactCacheOld.js`의 "we're going to retire this package anyway" 주석과 같은 맥락).

## 정리

`createLRU`는 원형 이중 연결 리스트로 항목을 잇고, `first`(head)에 가장 최근 항목을, `first.previous`(tail)에 가장 오래된 항목을 둔다. `add`는 새 항목을 head에 매달고, `access`는 읽은 항목을 head로 옮긴 뒤(move-to-front) 항상 `scheduleCleanUp`을 부른다. `scheduleCleanUp`은 `size > LIMIT`이고 아직 예약이 없을 때만 `IdlePriority`로 `cleanUp` 콜백 하나를 예약한다 — `IdlePriority`는 사실상 만료되지 않는 우선순위라, 축출은 메인 스레드가 한가할 때만 실행된다. 실제 삭제는 `deleteLeastRecentlyUsedEntries`가 tail부터 거꾸로 거슬러 올라가며 `size`가 `LIMIT` 이하가 될 때까지 진행하고, 항목을 리스트에서 분리한 **뒤에** `onDelete`를 호출해 예외에도 캐시가 유효 상태를 유지하게 한다. 핵심 의도는 한 가지로 요약된다 — **read 경로는 절대 막지 않고, 정리는 한가할 때 미룬다.**
</content>
</invoke>
