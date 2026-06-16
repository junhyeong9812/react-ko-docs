# 02. Flight 엔진 — 요청과 태스크 루프

## 무엇을 / 왜

[1장](01-공유-기반-호스트-설정과-스트림-경계.md)에서 두 엔진이 공통으로 의존하는 호스트 추상화(바이트 쓰기·번들러 참조)를 봤다. 이 챕터는 그 토대 위에서 도는 **Flight 서버(RSC 직렬화 엔진)의 심장 — `Request`와 `Task`의 생명주기, 그리고 둘을 굴리는 실행 루프**를 다룬다. 핵심 질문은 셋이다.

1. 렌더링 요청 하나가 들어오면 무엇이 만들어지는가? (`createRequest` → `Request` 객체와 루트 `Task`)
2. Server Component가 `await`로 멈추면(thenable을 던지면) 엔진은 어떻게 그 작업을 **버리지 않고** 나중에 이어서 하는가? (`Task`의 일시중단·재개)
3. 완성된 직렬화 행(row)은 어떻게 스트림으로 흘러나가는가? (`flushCompletedChunks`와 backpressure)

`ReactFlightServer.js`(~6,600줄)의 골격은 사실 단순하다. **"태스크를 큐에 쌓고 → 하나씩 렌더하다 → 멈추면 thenable에 ping을 걸고 → 깨어나면 다시 큐에 넣어 재시도하고 → 완성분을 흘려보낸다."** 이 한 문장이 이 챕터 전체다. 값을 실제로 와이어 포맷으로 바꾸는 직렬화는 [3장](03-flight-값-직렬화와-참조-체계.md), 디버그 채널은 [4장](04-flight-디버그-정보와-비동기-시퀀스-추적.md)으로 넘긴다.

> Fizz(SSR)도 거의 똑같은 골격(`createRequest`/`Task`/`performWork`/`retryTask`/`pingTask`)을 쓴다 — [6장](06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md)에서 같은 구조를 HTML 출력 관점으로 다시 본다.

## 핵심 타입 / 모듈

엔진의 상태는 두 객체에 모인다. **요청 전체를 대표하는 `Request`**, 그리고 **직렬화할 값 하나하나를 대표하는 `Task`**다.

```
┌──────────────────────────────────────── Request ────────────────────────────────────────┐
│  status      OPENING(10)→OPEN(11)→(ABORTING 12 / CLOSING 13)→CLOSED(14)  요청 상태기계   │
│  type        RENDER(20) | PRERENDER(21)        렌더 모드 (스케줄 방식이 갈림)            │
│  destination 출력 스트림 (null이면 아직/멈춤 — startFlowing이 꽂는다)                    │
│  nextChunkId 다음 행 ID 카운터 (Task·outline마다 ++)                                     │
│  pendingChunks  아직 안 쓰인 행 수 — 0이 되면 스트림을 close                             │
│                                                                                          │
│  pingedTasks    "지금 실행할 준비가 된" Task 큐  ← performWork가 비운다                   │
│  abortableTasks 아직 안 끝난 Task 집합 (Set) ← 0이 되면 onAllReady                        │
│  flushScheduled 다음 틱에 flush가 예약돼 있나 (중복 예약 방지)                            │
│                                                                                          │
│  completedImportChunks / HintChunks / RegularChunks / ErrorChunks   출력 대기 행 버퍼     │
│  writtenObjects / writtenClientReferences / ...  중복 직렬화 dedupe 맵 (3장)             │
│  cache / cacheController   RSC cache()와 cacheSignal (완료 시 abort)                      │
└──────────────────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────── Task (직렬화 단위 = 와이어의 한 행) ──────────────────────────┐
│  id            이 task가 차지하는 행 번호 (참조는 "$id"로 가리킴)                          │
│  status        PENDING(0)→RENDERING(5)→COMPLETED(1) / ERRORED(4) / ABORTED(3)             │
│  model         아직 직렬화 안 된 값 (Server Component element, 객체, thenable 등)          │
│  thenableState 멈췄던 use() thenable 기록 — 재개 시 같은 자리에서 이어 읽기 위함           │
│  ping          () => pingTask(request, task)  — thenable이 풀리면 호출될 콜백              │
│  keyPath / implicitSlot  부모 Server Component 키 경로 (참조 식별용)                       │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

상태 상수는 파일 상단에 그대로 정의돼 있다(`packages/react-server/src/ReactFlightServer.js`).

```js
const PENDING = 0;
const COMPLETED = 1;
const ABORTED = 3;
const ERRORED = 4;
const RENDERING = 5;
...
const OPENING = 10;
const OPEN = 11;
const ABORTING = 12;
const CLOSING = 13;
const CLOSED = 14;

const RENDER = 20;
const PRERENDER = 21;
```

`Task.status`(0·1·3·4·5)와 `Request.status`(10~14)가 숫자 범위로 분리돼 있어 헷갈리지 않는다. `Request.type`은 `RENDER`(스트리밍 렌더)와 `PRERENDER`(정적 사전 렌더)를 구분하는데, 뒤에서 보듯 **이 값이 작업을 다음 틱으로 미루는 방식**을 가른다.

## 동작 흐름 — 요청 하나가 스트림이 되기까지

대표 시나리오: 소비자(`react-server-dom-webpack` 등)가 `createRequest(model, ...)`로 요청을 만들고, `startWork`로 시동을 건 뒤, 출력 스트림이 준비되면 `startFlowing(request, destination)`으로 흘려보낸다.

```
 createRequest(model, bundlerConfig, onError, ...)
      │  new RequestInstance(RENDER, ...)
      │   ├ status = OPENING, 각종 Map/Set/버퍼 초기화
      │   ├ ReactSharedInternals.A = DefaultAsyncDispatcher (RSC 단일 렌더러 강제)
      │   └ rootTask = createTask(model, ...);  pingedTasks.push(rootTask)
      ▼
 startWork(request)
      │  scheduleMicrotask(() => performWork(request))   ← 렌더는 마이크로태스크로
      │  scheduleWork(() => { if status===OPENING → OPEN })
      ▼  ─ ─ (마이크로태스크) ─ ─
 performWork(request)
      │  ReactSharedInternals.H = HooksDispatcher (RSC Hooks 켜기)
      │  pingedTasks를 [] 로 비우고, 사본을 순회
      │  for task of pinged:  retryTask(request, task)
      │  flushCompletedChunks(request)
      ▼
 retryTask(request, task)              ← 핵심 루프 본체
      │  task.status = RENDERING
      │  resolved = renderModelDestructive(request, task, '', task.model)
      │     │  ├ Server Component면 함수 호출 → 반환값을 재귀 직렬화
      │     │  └ use()가 미해결 promise를 만나면 ─────────┐
      │     ▼                                            │ throw SuspenseException
      │  ┌── 정상 완료 ──────────────────┐               │
      │  │ emitChunk / emitModelChunk    │               ▼
      │  │ task.status = COMPLETED       │   catch: x.then(ping, ping)
      │  │ abortableTasks.delete(task)   │   task.status = PENDING (재시도 대기)
      │  │ callOnAllReadyIfReady         │   task.thenableState = 저장
      │  └───────────────────────────────┘   return  (이 task는 일단 멈춤)
      ▼
 flushCompletedChunks(request)
      │  destination에 import→hint→(debug)→regular→error 순서로 writeChunk
      │  backpressure(writeChunkAndReturn===false)면 destination=null로 멈춤
      │  pendingChunks===0 이면 close(destination)
      ▼
   ─ ─ (나중에 thenable이 resolve) ─ ─
 ping() → pingTask(request, task)
      │  pingedTasks.push(task)
      │  길이가 1이면(=큐가 비어 있었으면) 다시 performWork 예약
      └────────────────────────────────▶ (performWork 루프 재진입)
```

### 1단계 — `createRequest`와 `RequestInstance`

진입점은 `createRequest`(스트리밍)와 `createPrerenderRequest`(정적 사전 렌더) 둘이다. 둘 다 같은 `RequestInstance` 생성자를 부르되 `type`만 다르게 넘긴다.

```js
export function createRequest(
  model: ReactClientValue,
  bundlerConfig: ClientManifest,
  onError: void | ((error: mixed) => ?string),
  ...
): Request {
  ...
  return new RequestInstance(
    RENDER,
    model,
    bundlerConfig,
    onError,
    noop,      // onAllReady
    noop,      // onFatalError
    ...
  );
}
```

스트리밍 렌더(`createRequest`)는 "전부 준비될 때까지 기다리는" 콜백이 필요 없으므로 `onAllReady`·`onFatalError`에 `noop`을 넘긴다. 반면 `createPrerenderRequest`는 정적 출력을 위해 **모든 task가 끝나야** 결과를 쓸 수 있으므로 진짜 `onAllReady`/`onFatalError`를 받는다(`type = PRERENDER`).

`RequestInstance` 생성자는 두 가지 중요한 일을 한다. 첫째, **이 프로세스에 RSC 렌더러가 둘 이상 동시에 돌지 못하게** 막는다.

```js
if (
  ReactSharedInternals.A !== null &&
  ReactSharedInternals.A !== DefaultAsyncDispatcher
) {
  throw new Error(
    'Currently React only supports one RSC renderer at a time.',
  );
}
ReactSharedInternals.A = DefaultAsyncDispatcher;
```

`ReactSharedInternals.A`는 `cache()`·`cacheSignal()` 같은 RSC async API가 현재 요청을 찾는 통로다(자세히는 `flight/ReactFlightAsyncDispatcher.js`). 둘째, 생성자 끝에서 **모델을 감쌀 루트 Task를 만들고 곧장 `pingedTasks`에 넣는다.**

```js
const rootTask = createTask(
  this, model, null, false, createRootFormatContext(),
  abortSet, timeOrigin, null, null, null,
);
pingedTasks.push(rootTask);
```

이 시점에 루트 Task는 큐에 들어와 있지만 아직 실행되지 않았다 — 실제 실행은 `startWork`가 예약하는 마이크로태스크에서 일어난다.

### 2단계 — `startWork`: 렌더를 마이크로태스크로 미룬다

```js
export function startWork(request: Request): void {
  request.flushScheduled = request.destination !== null;
  if (supportsRequestStorage) {
    scheduleMicrotask(() => {
      requestStorage.run(request, performWork, request);
    });
  } else {
    scheduleMicrotask(() => performWork(request));
  }
  scheduleWork(() => {
    if (request.status === OPENING) {
      request.status = OPEN;
    }
  });
}
```

`createRequest`가 만든 요청은 **즉시 렌더되지 않는다.** `startWork`가 `scheduleMicrotask`로 `performWork`를 다음 마이크로태스크로 미룬다 — 그래서 소비자는 `createRequest` 직후 `request`에 추가 설정을 하거나 `startFlowing`으로 출력을 연결할 틈을 얻는다. `supportsRequestStorage`(Node의 `AsyncLocalStorage`)가 있으면 `requestStorage.run`으로 감싸, 렌더 도중 호출되는 `resolveRequest()`가 현재 요청을 찾을 수 있게 한다. `scheduleMicrotask`/`scheduleWork`는 모두 1장에서 본 stream config가 주입하는 함수다(호스트별 구현).

`status`는 별도의 `scheduleWork`(매크로태스크)에서 `OPENING → OPEN`으로 넘어간다. 이 미묘한 순서가 다음 단계의 분기와 맞물린다.

### 3단계 — `pingTask`: 큐에 넣고, 필요하면 루프를 깨운다

Task를 실행 큐에 올리는 유일한 경로가 `pingTask`다. 루트 Task 최초 등록은 생성자가 직접 `push`했지만, 그 외 모든 등록(특히 thenable 재개)은 여기를 거친다.

```js
function pingTask(request: Request, task: Task): void {
  ...
  const pingedTasks = request.pingedTasks;
  pingedTasks.push(task);
  if (pingedTasks.length === 1) {
    request.flushScheduled = request.destination !== null;
    if (request.type === PRERENDER || request.status === OPENING) {
      scheduleMicrotask(() => performWork(request));
    } else {
      scheduleWork(() => performWork(request));
    }
  }
}
```

핵심은 `if (pingedTasks.length === 1)` — **큐가 비어 있다가 첫 task가 들어올 때만** `performWork`를 새로 예약한다. 이미 큐에 task가 쌓여 있으면 진행 중인(또는 예약된) 루프가 알아서 집어 가므로 중복 예약하지 않는다. scheduler의 `isHostCallbackScheduled` 가드와 같은 발상이다.

예약 방식이 두 갈래인 게 중요하다. **`PRERENDER`이거나 아직 `OPENING`이면 마이크로태스크**(`scheduleMicrotask`)로, 그 외(이미 흘려보내는 중인 `RENDER`)면 **매크로태스크**(`scheduleWork`)로 미룬다. 사전 렌더와 초기 스타트업은 가능한 한 빨리·뭉쳐서 처리하고, 스트리밍 중에는 호스트가 backpressure·I/O를 처리할 틈을 주려는 의도다.

### 4단계 — `performWork`: 큐를 비우는 한 번의 패스

```js
function performWork(request: Request): void {
  markAsyncSequenceRootTask();
  const prevDispatcher = ReactSharedInternals.H;
  ReactSharedInternals.H = HooksDispatcher;
  const prevRequest = currentRequest;
  currentRequest = request;
  prepareToUseHooksForRequest(request);
  try {
    const pingedTasks = request.pingedTasks;
    request.pingedTasks = [];
    for (let i = 0; i < pingedTasks.length; i++) {
      const task = pingedTasks[i];
      retryTask(request, task);
    }
    flushCompletedChunks(request);
  } catch (error) {
    logRecoverableError(request, error, null);
    fatalError(request, error);
  } finally {
    ReactSharedInternals.H = prevDispatcher;
    resetHooksForRequest();
    currentRequest = prevRequest;
  }
}
```

`performWork`는 **현재 큐 스냅샷을 통째로 비운 뒤 한 번에 처리**한다 — `request.pingedTasks = []`로 새 빈 배열을 꽂아두고 기존 배열을 순회한다. 그래서 `retryTask` 도중 새로 ping된 task는 *다음* `performWork` 패스로 넘어간다(이번 루프를 무한히 늘리지 않는다). 진입 시 `ReactSharedInternals.H`에 **RSC 전용 HooksDispatcher**를 꽂고(`ReactFlightHooks.js`), `finally`에서 원복한다 — 이 dispatcher가 서버 컴포넌트 안의 `use()`·`useId` 같은 훅을 처리한다. 모든 task를 돌린 뒤 `flushCompletedChunks`로 그 패스에서 완성된 행을 흘려보낸다. 루프 자체가 던지는 예외는 복구 불가능한 것이므로 `fatalError`로 요청 전체를 죽인다.

### 5단계 — `retryTask`: 렌더·완료·일시중단의 분기점

이 함수가 Flight 엔진에서 가장 중요하다. task 하나를 직렬화하되, 멈추면 **같은 task를 그대로 재사용**할 수 있게 설계돼 있다.

```js
function retryTask(request: Request, task: Task): void {
  if (task.status !== PENDING) {
    // We completed this by other means before we had a chance to retry it.
    return;
  }
  ...
  task.status = RENDERING;
  ...
  try {
    modelRoot = task.model;
    // We call the destructive form that mutates this task. That way if something
    // suspends again, we can reuse the same task instead of spawning a new one.
    const resolvedModel = renderModelDestructive(
      request, task, emptyRoot, '', task.model,
    );
    ...
    if (typeof resolvedModel === 'object' && resolvedModel !== null) {
      request.writtenObjects.set(resolvedModel, serializeByValueID(task.id));
      emitChunk(request, task, resolvedModel);
    } else {
      const json: string = stringify(resolvedModel);
      emitModelChunk(request, task.id, json);
    }
    task.status = COMPLETED;
    request.abortableTasks.delete(task);
    callOnAllReadyIfReady(request);
  } catch (thrownValue) {
    ...
  }
}
```

`renderModelDestructive`가 task의 모델을 실제 와이어 값으로 바꾸는 본 작업이다(여기서 Server Component 함수가 호출되고, 반환값이 재귀적으로 직렬화된다 — [3장](03-flight-값-직렬화와-참조-체계.md)). 정상 종료하면 결과를 `emitChunk`(객체) 또는 `emitModelChunk`(문자열·숫자 등 terminal)로 행 버퍼에 담고, task를 `COMPLETED`로 표시한 뒤 `abortableTasks`에서 제거한다. 그 집합이 비면 `callOnAllReadyIfReady`가 `onAllReady`를 부른다 — prerender가 "이제 다 됐다"를 아는 지점이다.

진짜 묘미는 `catch`다. **thenable(미해결 promise)을 만나 멈춘 경우**를 일반 에러와 구별한다.

```js
const x =
  thrownValue === SuspenseException
    ? getSuspendedThenable()
    : thrownValue;
if (typeof x === 'object' && x !== null) {
  if (typeof x.then === 'function') {
    // Something suspended again, let's pick it back up later.
    task.status = PENDING;
    task.thenableState = getThenableStateAfterSuspending();
    const ping = task.ping;
    x.then(ping, ping);
    return;
  }
}
erroredTask(request, task, x);
```

`use()`가 미해결 promise를 만나면 `ReactFlightThenable.js`의 `trackUsedThenable`이 불투명한 `SuspenseException`을 던진다(promise 자체를 던지면 userspace의 `try/catch`에 잡힐 수 있으므로). `retryTask`는 이걸 잡아 `getSuspendedThenable()`로 실제 thenable을 꺼낸 뒤,

- task를 **다시 `PENDING`으로** 되돌리고,
- `getThenableStateAfterSuspending()`으로 "어디까지 읽었는지"를 `task.thenableState`에 저장하고,
- `x.then(ping, ping)`으로 **promise가 풀리면 `pingTask`가 호출되도록** 등록한다.

그리고 그냥 `return` 한다 — 이 task는 큐에서 빠졌지만 버려지지 않았다. 나중에 promise가 resolve되면 `ping`이 `pingTask`를 호출해 같은 task를 다시 `pingedTasks`에 올리고, `performWork`가 재진입해 `retryTask`가 다시 돈다. 이번엔 `renderFunctionComponent`가 저장해둔 `thenableState`를 복원하므로(`prepareToUseHooksForComponent`), 컴포넌트는 **처음부터 다시 실행되지만 이미 해결된 `use()`는 캐시된 값을 즉시 돌려받아** 멈췄던 자리를 지나간다. thenable이 아닌 진짜 에러면 `erroredTask`로 가서 행 슬롯에 에러 청크를 쓴다.

`ABORTING` 상태에서 던져진 경우는 별도 분기로, prerender면 슬롯을 빈 채 두고(`haltTask`) 스트리밍이면 에러 참조를 쓴다(`abortTask`).

### 6단계 — `flushCompletedChunks`와 `startFlowing`: 출력과 backpressure

완성된 행은 곧바로 소켓에 쓰이지 않는다. 종류별 버퍼(`completedImportChunks`·`completedHintChunks`·`completedRegularChunks`·`completedErrorChunks`)에 쌓였다가 `flushCompletedChunks`가 **정해진 순서로** 비운다.

```js
const destination = request.destination;
if (destination !== null) {
  beginWriting(destination);
  try {
    // We emit module chunks first ... so that they can be preloaded ...
    const importsChunks = request.completedImportChunks;
    ... writeChunkAndReturn(destination, chunk) ...
    // Next comes hints.  Then (DEV) debug.  Then model data.  Finally errors.
  } finally {
    request.flushScheduled = false;
    completeWriting(destination);
  }
  flushBuffered(destination);
}
```

순서에는 이유가 있다. **import(클라이언트 모듈 참조)를 맨 앞에** 둬서 클라이언트가 가능한 한 빨리 모듈을 preload하게 하고, **error를 맨 뒤로** 미뤄 나머지 화면을 먼저 보여준다. 각 `writeChunkAndReturn`이 `false`를 돌려주면(backpressure — 소비자 스트림이 꽉 참) `request.destination = null`로 쓰기를 멈추고 빠져나온다. 출력이 다시 흐를 준비가 되면 소비자가 `startFlowing`을 호출한다.

```js
export function startFlowing(request: Request, destination: Destination): void {
  if (request.status === CLOSING) { ... closeWithError(...); return; }
  if (request.status === CLOSED) { return; }
  if (request.destination !== null) { return; } // 이미 흐르는 중
  request.destination = destination;
  try {
    flushCompletedChunks(request);
  } catch (error) {
    logRecoverableError(request, error, null);
    fatalError(request, error);
  }
}
```

`startFlowing`은 destination을 다시 꽂고 `flushCompletedChunks`를 한 번 더 부른다 — backpressure로 멈췄던 지점부터 이어 쓴다. 모든 행을 쓰고 `request.pendingChunks === 0`이 되면 `flushCompletedChunks`가 `cacheController.abort(...)`로 cacheSignal을 정리하고 `close(destination)`으로 스트림을 닫는다. `completedRegularChunks` 안에 `NEXT_TWO_CHUNKS_ARE_ATOMIC` 센티넬이 있으면 그 뒤 두 청크([header, content])는 **반드시 함께** 써서 backpressure 경계에서 content만 남는 일을 막는다(text·typed array 행 — 3장에서 다룬다).

## 핵심 함수 요약

- **`createRequest` / `RequestInstance`** — 요청 객체를 만들고, RSC 단일 렌더러 가드(`ReactSharedInternals.A`)를 세우고, 모델을 감싼 루트 Task를 큐에 넣는다. `createPrerenderRequest`는 같은 생성자에 `type=PRERENDER`와 실제 `onAllReady`를 넘기는 변형.
- **`startWork`** — `performWork`를 마이크로태스크로 미뤄 시동을 건다. 소비자에게 출력 연결(`startFlowing`)·설정 틈을 준다.
- **`pingTask`** — task를 `pingedTasks`에 올리고, 큐가 비어 있었을 때만(`length === 1`) `performWork`를 예약한다. PRERENDER/OPENING은 마이크로태스크, 스트리밍은 매크로태스크.
- **`performWork`** — 큐 스냅샷을 비우고 각 task에 `retryTask`를 돌린 뒤 `flushCompletedChunks`. RSC HooksDispatcher를 켜고 끄는 경계.
- **`retryTask`** — 핵심 본체. `renderModelDestructive`로 렌더 → 완료(`COMPLETED`+emit) / 일시중단(thenable이면 `PENDING`으로 되돌리고 `ping` 등록) / 에러(`erroredTask`)로 분기. **멈춰도 같은 task를 재사용**하는 게 설계의 핵심.
- **`flushCompletedChunks` / `startFlowing`** — 버퍼를 import→hint→(debug)→model→error 순으로 destination에 쓰고, backpressure면 멈췄다가 `startFlowing`으로 재개. `pendingChunks===0`이면 스트림을 닫는다.

## 설계 포인트 / 확장점

- **Task 재사용 = 중단 가능한 직렬화의 토대.** `retryTask`는 멈출 때 새 task를 만들지 않고 같은 task를 `PENDING`으로 되돌린 뒤 `thenableState`만 저장한다. promise가 풀리면 `ping`이 그 task를 큐에 다시 올린다. 그래서 한 Server Component가 여러 번 `await`해도 행 ID(`task.id`)는 그대로 유지되고, 클라이언트의 참조(`$id`)가 깨지지 않는다.
- **`SuspenseException`은 userspace 격리 장치.** `use()`가 promise 자체가 아니라 불투명한 예외를 던지는 이유는, 사용자 `try/catch`가 실수로 일시중단을 삼키지 못하게 하기 위함이다(`ReactFlightThenable.js`의 주석). 엔진만 `getSuspendedThenable()`로 실제 thenable을 꺼낸다. 이 메커니즘은 Fiber·Fizz의 wakeable과 의도적으로 닮은꼴이다(`ReactFizzThenable`·`ReactFiberThenable`).
- **마이크로태스크 vs 매크로태스크 스케줄링.** 스타트업·prerender는 `scheduleMicrotask`로 빠르게, 스트리밍 중 추가 ping은 `scheduleWork`(매크로태스크)로 미뤄 backpressure·배칭 여지를 둔다. 이 분기는 `pingTask`와 `startWork`에 하드코딩돼 있고, 두 스케줄 함수 자체는 1장의 stream config가 호스트별로 주입한다.
- **`type: RENDER vs PRERENDER`.** 같은 엔진이 스트리밍 렌더(즉시 흘려보냄·`onAllReady`=noop)와 정적 사전 렌더(전부 끝난 뒤 처리·실제 `onAllReady`)를 모두 구동한다. 분기는 `type` 필드 하나로 표현되고, abort 시 동작도 갈린다(prerender=슬롯 비움/halt, render=에러 참조).
- **출력 버퍼 4분할 + backpressure.** 행을 종류별 버퍼에 모았다가 우선순위 순서로 쓰는 구조 덕분에, 한 task가 완성될 때마다 소켓을 두드리지 않고 `flushCompletedChunks` 한 번에 묶어 쓴다. `writeChunkAndReturn`의 반환값으로 backpressure를 감지해 `destination`을 떼었다가 `startFlowing`으로 다시 붙인다.

## 정리

Flight 서버는 `createRequest`로 `Request` 객체와 루트 `Task`를 만들고, `startWork`가 `performWork`를 마이크로태스크로 예약하면서 깨어난다. `performWork`는 `pingedTasks` 큐를 비우며 각 task에 `retryTask`를 돌린다. `retryTask`는 `renderModelDestructive`로 값을 직렬화하다, Server Component가 `use()`로 멈추면(`SuspenseException`) task를 `PENDING`으로 되돌리고 `ping`을 thenable에 걸어둔 뒤 빠져나온다 — task는 버려지지 않고, promise가 풀리면 `pingTask`가 같은 task를 다시 큐에 올려 `performWork`를 재진입시킨다. 완성된 행은 종류별 버퍼에 쌓였다가 `flushCompletedChunks`가 import→hint→model→error 순으로 destination에 쓰고, backpressure를 만나면 멈췄다가 `startFlowing`으로 재개한다. **"큐 → 렌더 → 멈추면 ping → 재시도 → flush"**라는 협력 루프가 RSC 직렬화의 비동기성과 스트리밍을 동시에 떠받친다. 실제로 값이 어떤 마커로 인코딩되는지는 [3장](03-flight-값-직렬화와-참조-체계.md)에서 이어 본다.
