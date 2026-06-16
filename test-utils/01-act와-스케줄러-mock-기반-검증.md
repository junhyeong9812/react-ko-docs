# 01. act와 스케줄러 mock 기반 검증

> React 19.3.0 (main 브랜치) 기준 · 소스: `packages/internal-test-utils`

## 무엇을 / 왜

React 자체를 테스트할 때 가장 어려운 점은 **렌더가 비동기이고, 시간 분할(time slicing)로 잘게 쪼개져 실행된다**는 것이다. `setState`를 부르거나 컴포넌트를 마운트해도, 실제 렌더·커밋은 스케줄러 콜백이 "나중에" 실행될 때 일어난다. 테스트가 결과를 검증하려면 그 사이의 비동기 작업을 **결정적으로(deterministically) 끝까지 흘려보내야** 한다.

`internal-test-utils`는 이 문제를 두 축으로 푼다.

1. **스케줄러를 mock으로 교체** — 진짜 타이머·`MessageChannel` 대신 가상 시간과 수동 flush로 작업을 흘린다. (`scheduler/unstable_mock`)
2. **flush를 감싸는 헬퍼** — `act`, `waitFor`, `waitForAll` 등이 "작업이 더 없을 때까지" 또는 "정확히 N개의 yield까지" mock을 흘려보내고, 그 사이 컴포넌트가 남긴 로그를 기댓값과 비교한다.

이 챕터는 이 두 축이 어떻게 맞물리는지를 `internalAct.js`와 `ReactInternalTestUtils.js`를 따라 설명한다. 한 가지 강조할 점부터: **이 `act`는 `react-dom/test-utils`의 공개 `act`와 다른 물건이다.** 앱 개발자용이 아니라 **React 자신의 테스트 스위트 전용**이며, prod·dev에서 동일하게 동작하도록 설계됐다. 파일 상단 주석이 이를 명시한다.

```js
// This version of `act` is only used by our tests. Unlike the public version
// of `act`, it's designed to work identically in both production and
// development.
```

> 콘솔 경고/에러 단언(`assertConsoleErrorDev` 등)과 `simulateEventDispatch`의 이벤트 디스패치 메커니즘은 별도 영역이다. 여기서는 act·flush가 그 단언들을 **강제하는 지점**만 짚고 깊이는 다루지 않는다.

## 핵심 모듈 / 구조

먼저 누가 누구를 부르는지 본다. 핵심은 헬퍼들이 전부 **하나의 mock 스케줄러 인스턴스**를 공유하며, 그 mock의 flush 함수를 골라 쓴다는 점이다.

```
   테스트 코드
   ──────────────────────────────────────────────────────────
   await act(() => root.render(<App/>))        ← 비동기 전부 흘림
   await waitFor(['A', 'B'])                    ← 정확히 N yield까지
   await waitForAll(['A', 'B', 'C'])            ← 끝까지 + 로그 비교
   assertLog(['A'])                             ← 흘리지 않고 로그만 비교
        │
        ▼
   ┌──────────────────────────────────────────────────────┐
   │  packages/internal-test-utils                          │
   │                                                        │
   │  internalAct.js          act / serverAct               │
   │  ReactInternalTestUtils.js                             │
   │     waitFor / waitForAll / waitForThrow                │
   │     waitForPaint / waitForDiscrete / assertLog         │
   │     unstable_waitForExpired                            │
   │                                                        │
   │  enqueueTask.js          waitForMicrotasks 의 토대      │
   └───────────────────────────┬────────────────────────────┘
                               │ import * as Scheduler from
                               │   'scheduler/unstable_mock'
                               ▼
   ┌──────────────────────────────────────────────────────┐
   │  scheduler/unstable_mock  →  forks/SchedulerMock.js    │
   │                                                        │
   │  상태:  scheduledCallback   (단 하나의 대기 콜백)        │
   │         yieldedValues       (log()가 쌓는 yield 로그)   │
   │         currentMockTime     (가상 시간)                 │
   │                                                        │
   │  flush: unstable_flushNumberOfYields(n)                │
   │         unstable_flushUntilNextPaint()                 │
   │         unstable_flushAllWithoutAsserting()            │
   │         unstable_flushExpired()                        │
   │  질의:  unstable_hasPendingWork()                      │
   │         unstable_clearLog()                            │
   └──────────────────────────────────────────────────────┘
```

SchedulerMock 자체(가상 시간, 두 큐, fork가 어느 빌드에서 쓰이는지)는 scheduler 모듈에서 다룬다 — [../scheduler/03-최소힙과-fork-구조.md](../scheduler/03-최소힙과-fork-구조.md). 여기서는 **테스트 헬퍼가 사용하는 표면**만 본다.

### mock의 핵심: "메시지 루프가 없다"

진짜 스케줄러(`forks/Scheduler.js`)는 `MessageChannel`로 다음 매크로태스크에 콜백을 자동 실행한다. mock은 그 자동 실행을 **제거**한다. 대신 예약된 콜백을 단 하나의 변수에 보관해 두고, 테스트가 명시적으로 flush할 때만 실행한다.

```js
function requestHostCallback(callback: (boolean, number) => boolean) {
  scheduledCallback = callback;
}

function unstable_hasPendingWork(): boolean {
  return scheduledCallback !== null;
}
```

`requestHostCallback`은 콜백을 `scheduledCallback`에 **저장만** 한다 — 실행 예약을 걸지 않는다. 그래서 `unstable_hasPendingWork()`는 "흘릴 작업이 남았는가"를 단순히 "예약된 콜백이 있는가"로 답할 수 있다. 모든 flush 헬퍼는 이 `scheduledCallback`을 직접 호출(`cb(hasTimeRemaining, currentMockTime)`)해 작업을 진행시킨다.

### yield 로그: 컴포넌트가 남기는 발자국

테스트는 컴포넌트 안에서 `Scheduler.log('A')`를 호출해 **무슨 순서로 무엇이 렌더됐는지**를 기록한다. mock은 이를 모듈 전역 배열에 쌓는다.

```js
function log(value: mixed): void {
  ...
  if (yieldedValues === null) {
    yieldedValues = [value];
  } else {
    yieldedValues.push(value);
  }
}

function unstable_clearLog(): Array<mixed> {
  if (yieldedValues === null) {
    return [];
  }
  const values = yieldedValues;
  yieldedValues = null;
  return values;
}
```

`waitFor`·`waitForAll`·`assertLog`가 기댓값과 비교하는 "actualLog"가 바로 이 `yieldedValues`다. 그리고 뒤에서 보듯 `unstable_flushNumberOfYields`는 **이 로그의 길이**를 보고 언제 멈출지 정한다 — yield의 개수가 곧 로그 항목의 개수다.

## 동작 흐름 — act가 비동기 렌더를 끝까지 흘리는 길

대표 시나리오: `await act(() => root.render(<App/>))`. App은 렌더 중 `Scheduler.log(...)`를 남기고, Suspense·effect 등으로 추가 작업을 스케줄할 수 있다. act의 목표는 **큐가 완전히 빌 때까지** 흘린 뒤 결과를 반환하는 것이다.

```
 act(scope)
   │
   │ ── 진입 가드 ──────────────────────────────────────────────
   │  · Scheduler.unstable_flushUntilNextPaint 있나? (mock 빌드 검사)
   │  · unstable_clearLog() 비었나? → 아니면 "assertLog 먼저" 에러
   │  · assertConsoleLogsCleared()  (직전 콘솔 단언 강제)
   │  · jest.isMockFunction(setTimeout)?  (가짜 타이머 필수)
   │
   │  actingUpdatesScopeDepth++   (중첩 추적)
   │  depth===1 이면 IS_REACT_ACT_ENVIRONMENT = false
   │
   ▼
 await waitForMicrotasks()        ← scope 호출 전에 의도적 async gap
   │  (enqueueTask: MessageChannel 한 바퀴)
   │  전역 error 핸들러 등록 (window 'error' / process 'uncaughtException')
   ▼
 result = await scope()           ← render() 등 실제 작업 스케줄
   │
   ▼  ┌──────────────── drain 루프 ────────────────────────────┐
      │ await waitForMicrotasks()                              │
      │ jest 환경 torn down? → "await 빠뜨림" 에러              │
      │                                                        │
      │ if (!hasPendingWork()):                                │
      │    jest 타이머 있나? → runAllTicks + runOnlyPending     │
      │       (Suspense fallback 표시 강제용)                   │
      │       await waitForMicrotasks()                        │
      │    아직도 작업 없나? → break (완료)                     │
      │    있으면 → 계속                                        │
      │                                                        │
      │ unstable_flushUntilNextPaint()   ← React가 yield할 때까지 │
      └──────────────────┬─────────────────────────────────────┘
                         │ (루프 반복)
                         ▼
 thrownErrors 있나? → aggregate 후 throw
 return result
   │
   ▼ finally:
   IS_REACT_ACT_ENVIRONMENT 복원, error 핸들러 해제
   depth 복원 + 겹친 act() 감지 → "overlapping act()" 에러
```

핵심은 두 가지다. ① `act`는 매 반복마다 **마이크로태스크를 비운 뒤** 스케줄러에 일이 남았는지 확인하고, 남았으면 `flushUntilNextPaint`로 한 "페인트 단위"만큼 흘린다. ② 마이크로태스크·스케줄러 큐가 모두 빈 뒤에도 jest 가짜 타이머에 걸린 작업(주로 Suspense fallback)이 있으면 그것까지 한 번 흘려 화면을 안정시킨 다음 종료한다.

### 왜 마이크로태스크를 매번 비우나

`flushUntilNextPaint`는 React가 yield하면 멈춘다. 그런데 React는 렌더 도중 마이크로태스크(`then` 콜백 등)로 후속 작업을 예약할 수 있다. flush 직후 곧장 `hasPendingWork()`를 물으면, 아직 예약되지 않은 작업을 놓칠 수 있다. 그래서 매 반복 첫 줄에서 `await waitForMicrotasks()`로 **마이크로태스크 큐를 먼저 비우고** 나서 판단한다.

## 핵심 함수

### `waitForMicrotasks` / `enqueueTask` — async gap의 토대

모든 헬퍼가 "현재 태스크·마이크로태스크의 끝"을 기다릴 때 쓰는 1차 도구다.

```js
// internalAct.js
async function waitForMicrotasks() {
  return new Promise(resolve => {
    enqueueTask(() => resolve());
  });
}
```

```js
// enqueueTask.js
const {MessageChannel} = require('node:worker_threads');

export default function enqueueTask(task: () => void): void {
  const channel = new MessageChannel();
  channel.port1.onmessage = () => {
    channel.port1.close();
    task();
  };
  channel.port2.postMessage(undefined);
}
```

`enqueueTask`는 `MessageChannel`로 **새 매크로태스크**를 하나 만든다. `postMessage`로 보낸 메시지는 현재 태스크와 그에 딸린 모든 마이크로태스크가 끝난 뒤에야 `onmessage`로 도착한다. 따라서 `await waitForMicrotasks()`는 "지금 돌고 있는 동기 코드 + 마이크로태스크가 전부 정리될 때까지" 대기하는 의미가 된다. 가짜 타이머(`jest.useFakeTimers`)가 `setTimeout`을 막아도 `MessageChannel`은 영향을 받지 않으므로 이 방식이 쓰인다.

### `act` 드레인 루프 — "작업이 없을 때까지"

`act`의 본체는 앞 흐름도의 drain 루프다. 종료 조건이 핵심이다.

```js
do {
  await waitForMicrotasks();
  ...
  if (!Scheduler.unstable_hasPendingWork()) {
    const j = jest;
    if (j.getTimerCount() > 0) {
      j.runAllTicks();
      j.runOnlyPendingTimers();
      await waitForMicrotasks();
    }
    if (Scheduler.unstable_hasPendingWork()) {
      // Committing a fallback scheduled additional work. Continue flushing.
    } else {
      break;
    }
  }
  Scheduler.unstable_flushUntilNextPaint();
} while (true);
```

`hasPendingWork()`가 false여도 곧장 끝내지 않는다. jest 타이머에 걸린 작업(예: Suspense의 지연 fallback)을 한 번 실행하고, 그게 또 새 작업을 스케줄했는지 다시 확인한다. 이 "타이머→재확인" 단계 덕분에 act는 **화면이 더 이상 바뀌지 않는 안정 상태**에 도달한 뒤에야 반환한다. 주석이 경고하듯 타이머를 강제로 흘리는 건 부작용(다른 타이머도 같이 발화)이 있어, 내부 테스트에서는 가급적 타이머 사용을 피하라고 권한다.

### `waitFor` — 정확히 N개의 yield까지만 흘리기

`act`가 "끝까지"라면, `waitFor`는 "딱 여기까지"를 본다. 동시성 렌더가 **중간에 멈추는 지점**을 검증할 때 쓴다.

```js
export async function waitFor(expectedLog, options) {
  assertYieldsWereCleared(waitFor);
  ...
  const stopAfter = expectedLog.length;
  const actualLog = [];
  do {
    await waitForMicrotasks();
    if (SchedulerMock.unstable_hasPendingWork()) {
      SchedulerMock.unstable_flushNumberOfYields(stopAfter - actualLog.length);
      actualLog.push(...SchedulerMock.unstable_clearLog());
      if (stopAfter > actualLog.length) {
        // Continue flushing ...
      } else {
        await waitForMicrotasks();
        actualLog.push(...SchedulerMock.unstable_clearLog());
        break;
      }
    } else {
      break;
    }
  } while (true);
  ...
}
```

기댓값 배열의 길이가 곧 "몇 개의 yield까지 흘릴지"다. `unstable_flushNumberOfYields(n)`은 mock의 `shouldYieldToHost`가 **yield 로그 길이 ≥ n**이 되는 순간 멈추도록 만든다.

```js
// SchedulerMock.js — flush 측
function unstable_flushNumberOfYields(count: number): void {
  ...
  const cb = scheduledCallback;
  expectedNumberOfYields = count;
  isFlushing = true;
  try {
    let hasMoreWork = true;
    do {
      hasMoreWork = cb(true, currentMockTime);
    } while (hasMoreWork && !didStop);
    ...
  }
}

// SchedulerMock.js — 멈춤 판정
function shouldYieldToHost(): boolean {
  if (
    (expectedNumberOfYields === 0 && yieldedValues === null) ||
    (expectedNumberOfYields !== -1 &&
      yieldedValues !== null &&
      yieldedValues.length >= expectedNumberOfYields) ||
    (shouldYieldForPaint && needsPaint)
  ) {
    didStop = true;
    return true;
  }
  return false;
}
```

`flushNumberOfYields`는 예약된 콜백을 `didStop`이 설 때까지 반복 호출한다. `didStop`은 `shouldYieldToHost`가 세운다. 즉 컴포넌트가 `Scheduler.log`를 `count`번 호출하면 로그 길이가 임계에 닿아 다음 yield 지점에서 멈춘다. `waitFor`는 이렇게 모은 `actualLog`를 `expectedLog`와 `@jest/expect-utils`의 `equals`로 비교하고, 다르면 `jest-diff`로 차이를 그려 던진다.

### `waitForAll` — 끝까지 흘리고 전체 로그 비교

```js
export async function waitForAll(expectedLog) {
  assertYieldsWereCleared(waitForAll);
  ...
  do {
    await waitForMicrotasks();
    if (!SchedulerMock.unstable_hasPendingWork()) {
      break;
    }
    SchedulerMock.unstable_flushAllWithoutAsserting();
  } while (true);

  const actualLog = SchedulerMock.unstable_clearLog();
  ...
}
```

`waitForAll`은 멈춤 임계 없이 `unstable_flushAllWithoutAsserting`을 호출한다. 이 함수는 예약 콜백을 `hasMoreWork`가 false가 될 때까지 — **yield를 무시하고** — 끝까지 돌린다(`shouldYieldForPaint`·`expectedNumberOfYields`를 건드리지 않으므로 `shouldYieldToHost`가 계속 false). 큐가 비면 누적된 yield 로그 전체를 한 번에 꺼내 기댓값과 비교한다.

### 진입 가드 `assertYieldsWereCleared` — 로그 누락 방지

거의 모든 wait 헬퍼는 시작 시 이 가드를 통과한다.

```js
function assertYieldsWereCleared(caller) {
  const actualYields = SchedulerMock.unstable_clearLog();
  if (actualYields.length !== 0) {
    const error = Error(
      'The event log is not empty. Call assertLog(...) first.',
    );
    Error.captureStackTrace(error, caller);
    throw error;
  }
  assertConsoleLogsCleared();
}
```

새 flush를 시작하기 전에 **이전 yield 로그가 반드시 비어 있어야** 한다. 비어 있지 않다는 건 직전 작업이 남긴 로그를 테스트가 단언하지 않고 넘어갔다는 뜻 — 즉 검증 누락이다. 이 가드가 "assertLog를 먼저 부르라"고 강제해, 모든 렌더 발자국이 명시적으로 확인되도록 만든다. `assertConsoleLogsCleared`도 같은 취지로 처리되지 않은 콘솔 경고/에러가 남았는지 막는다(콘솔 mock 영역은 별도 챕터).

## 설계 포인트 / 확장점

- **mock 스케줄러는 fork로 주입된다.** `internalAct.js`와 `ReactInternalTestUtils.js`는 `import * as Scheduler from 'scheduler/unstable_mock'`로 mock fork를 직접 가져온다. 테스트 빌드에서 reconciler가 보는 스케줄러도 동일 mock이므로, 헬퍼와 React가 **같은 `scheduledCallback`·`yieldedValues`를 공유**한다. 이 단일 인스턴스 공유가 결정적 flush의 전제다. fork 교체 메커니즘 자체는 [../scheduler/03-최소힙과-fork-구조.md](../scheduler/03-최소힙과-fork-구조.md)를 보라.

- **yield의 두 가지 멈춤 신호.** mock의 `shouldYieldToHost`는 (1) 로그 길이가 `expectedNumberOfYields`에 도달했거나 (2) `shouldYieldForPaint && needsPaint`일 때 멈춘다. 전자는 `waitFor`/`flushNumberOfYields`, 후자는 `act`/`waitForPaint`가 쓰는 `flushUntilNextPaint`가 활성화한다. 같은 mock이 헬퍼마다 다른 종료 조건을 켜고 끄는 구조다.

- **헬퍼 군의 역할 분담.** 같은 mock 위에서 종료 조건만 바꿔 다양한 검증을 제공한다.

  | 헬퍼 | flush 방식 | 멈추는 지점 |
  |------|-----------|-------------|
  | `waitForAll` | `flushAllWithoutAsserting` | 큐가 빌 때까지 (yield 무시) |
  | `waitFor` | `flushNumberOfYields(n)` | 로그 N개째 yield |
  | `waitForPaint` | `flushUntilNextPaint` | React가 페인트로 yield |
  | `unstable_waitForExpired` | `flushExpired` | 만료된 작업만 (`cb(false,…)`) |
  | `waitForDiscrete` | flush 안 함 | 마이크로태스크만 비우고 로그 비교 |
  | `assertLog` | flush 안 함 | 즉시 로그만 비교 |

  `unstable_waitForExpired`는 굶주림 방지(starvation) 같은 구현 디테일 검증용이라 이름에 `unstable_` 접두사가 붙어 "되도록 쓰지 말라"는 신호를 준다.

- **`serverAct` — 스케줄러 루프가 없는 경로.** SSR(서버 렌더)에는 mock 스케줄러의 페인트 단위 flush가 없다. `serverAct`는 `flushUntilNextPaint` 루프 대신 `waitForTasksAndTimers`(마이크로태스크 + jest 타이머)만 돌리고, `scope()`가 돌려준 promise를 await한다. JSDOM 환경에서는 의미가 없어 명시적으로 막는다(`'serverAct is not supported in JSDOM environments'`).

- **에러를 전역에서 거둬 다시 던진다.** `act`/`serverAct`/`waitForThrow`는 실행 동안 `window`의 `'error'` 또는 Node의 `'uncaughtException'`을 가로채 `thrownErrors`에 모은다. React가 비동기 경계에서 삼킨 에러까지 테스트 스코프의 실패로 되살리기 위함이다. 여러 개면 `AggregateError`로 합쳐 던진다.

- **`IS_REACT_ACT_ENVIRONMENT = false`의 이유.** 공개 `act`가 아니므로, React가 "act로 감싸라"는 경고를 내지 않도록 최상위 진입(`depth === 1`)에서 이 전역 플래그를 끈다. 중첩된 act 호출은 `actingUpdatesScopeDepth`로 추적하고, finally에서 깊이가 어긋나면 "overlapping act()" 에러로 잘못된 await 누락을 잡는다.

## 정리

`internal-test-utils`의 `act`·`waitFor`·`waitForAll`은 **mock 스케줄러를 결정적으로 흘려보내는 래퍼**다. mock(`scheduler/unstable_mock`)은 진짜 메시지 루프를 없애고 예약 콜백을 `scheduledCallback` 하나에 보관하며, 컴포넌트가 남긴 `Scheduler.log` 발자국을 `yieldedValues`에 쌓는다. 헬퍼들은 `waitForMicrotasks`(= `MessageChannel` 매크로태스크)로 마이크로태스크를 비운 뒤, 목적에 맞는 flush 함수를 골라 — 끝까지(`flushAllWithoutAsserting`), N개 yield까지(`flushNumberOfYields`), 페인트 단위(`flushUntilNextPaint`) — 작업을 진행시키고, 모은 로그를 기댓값과 비교한다. 진입 가드(`assertYieldsWereCleared`)가 모든 렌더 발자국의 단언을 강제해, 비동기 렌더의 모든 단계를 빠짐없이 검증하게 만든다.
