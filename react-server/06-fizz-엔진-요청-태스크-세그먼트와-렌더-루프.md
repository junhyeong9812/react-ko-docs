# 06. Fizz 엔진 — 요청/태스크/세그먼트와 렌더 루프

> React 19.3.0 (main 브랜치) 기준 · 소스: `packages/react-server/src/ReactFizzServer.js`

## 무엇을 / 왜

Fizz는 **서버에서 React 트리를 HTML로 스트리밍 렌더링하는 SSR 엔진**이다. `renderToPipeableStream`(Node)·`renderToReadableStream`(Edge/Browser)·`prerender`(정적 생성)가 전부 이 엔진 위에 얹혀 있다. 이 챕터는 그 엔진의 **렌더(work) 단계**, 즉 "컴포넌트 트리를 돌면서 HTML 청크를 채우는" 부분만 다룬다.

핵심 질문은 셋이다.

1. 한 번의 SSR 요청을 무엇으로 표현하는가? → **`Request`** (엔진의 전역 상태 보따리)
2. 트리의 어느 한 지점을 그리는 작업 단위는 무엇인가? → **`Task`**, 그리고 그 작업이 글을 쓰는 출력 버퍼는 **`Segment`**
3. 이 작업들은 어떻게 큐에 쌓이고 실행되는가? → **`pingTask` → `performWork` → `retryTask`** 렌더 루프

Suspense 경계의 완료·에러 처리와 청크를 실제로 와이어로 흘려보내는 **flush(출력) 단계**는 [07장](07-fizz-suspense-스트리밍과-resume-replay.md)이, 컴포넌트를 실제로 호출하는 Hooks·클래스·Context 런타임은 [08장](08-fizz-컴포넌트-렌더-지원-모듈.md)이 맡는다. 이 챕터는 그 사이의 "골격과 루프"에 집중한다.

Flight(RSC) 엔진의 대응 구조 — `Request`/`Task`/`performWork`/`retryTask` — 는 [02장](02-flight-엔진-요청과-태스크-루프.md)에서 다뤘다. Fizz는 출력이 **HTML 텍스트 청크**라는 점, 그리고 Suspense 스트리밍을 위해 출력 버퍼를 트리 모양으로 쪼갠 **Segment** 개념이 추가됐다는 점이 Flight와 다르다.

## 핵심 타입 / 모듈

Fizz의 렌더 단계는 세 자료구조의 관계로 거의 다 설명된다.

```
┌──────────────────────────────────────────────────────────────────────┐
│  Request  (요청 1개 = 엔진 인스턴스 1개, opaque type)                  │
│                                                                        │
│   status            OPENING/OPEN/CLOSING/CLOSED — 작업 수용 가능 여부  │
│   pingedTasks: []   다음 performWork에서 실행할 "깨어난" 태스크 큐     │
│   currentTask       지금 실행 중인 Task                               │
│   abortableTasks    아직 미완료라 abort 대상인 Task 집합              │
│   allPendingTasks   0이 되면 연결을 닫을 수 있음                       │
│   pendingRootTasks  0이 되면 shell(루트 fallback)이 준비됨            │
│   completedRootSegment / completedBoundaries / partialBoundaries ...  │
│                     flush 대기 큐들 (출력은 07장)                      │
│   onShellReady / onAllReady / onError / ...  사용자 콜백              │
└───────────────┬────────────────────────────────────────────────────┬─┘
                │ 1                                                   N│
                ▼ 소유                                                 ▼
        ┌───────────────────────────┐                  ┌──────────────────────────┐
        │  Task  (= RenderTask       │   blockedSegment │  Segment  (출력 버퍼)     │
        │         | ReplayTask)      │ ───────────────▶ │   chunks: []  HTML 텍스트 │
        │   node        그릴 ReactNode│                  │   children: [] 하위 세그먼트│
        │   childIndex                │                  │   boundary    이 자리의   │
        │   blockedBoundary           │                  │              Suspense 경계 │
        │   blockedSegment ───────────┘                  │   status PENDING/COMPLETED │
        │   ping {resolve,reject}     │                  │   parentFlushed            │
        │   keyPath/formatContext/... │                  └──────────────────────────┘
        │   thenableState (재개용)    │
        └─────────────────────────────┘
```

- **`Request`** (`ReactFizzServer.js:373` `opaque type`): 한 SSR 요청의 모든 상태. 모듈 전역이 아니라 **요청마다 하나씩** 만들어지므로, 동시에 여러 요청을 렌더해도 서로 간섭하지 않는다. 카운터 두 개(`pendingRootTasks`·`allPendingTasks`)가 생명주기의 핵심 신호다.
- **`Task`** (`:336`): `export type Task = RenderTask | ReplayTask`. 트리의 한 지점을 그리는 작업 단위다. 일반 렌더는 `RenderTask`, prerender 후 이어 그리는 재생(replay)은 `ReplayTask`(07장). 두 타입은 `blockedSegment` 유무로 갈린다 — RenderTask는 세그먼트에 글을 쓰고, ReplayTask는 아무 데도 안 쓴다(`blockedSegment: null`).
- **`Segment`** (`:347`): 태스크가 만들어내는 **HTML 텍스트 조각의 버퍼**. `chunks`는 이 세그먼트가 쌓은 텍스트, `children`은 하위 세그먼트(주로 Suspense 경계의 내용이 따로 떨어져 나간 것)다. 트리를 세그먼트로 쪼개 두면, 일부가 suspend되어도 **준비된 세그먼트부터 먼저 flush**할 수 있다 — 이게 Fizz 스트리밍의 토대다.

`RenderTask`의 주석이 못 박은 제약이 인상적이다.

```js
  thenableState: null | ThenableState,
  legacyContext: LegacyContext, // the current legacy context that this task is executing in
  debugTask: null | ConsoleTask, // DEV only
  // DON'T ANY MORE FIELDS. We at 16 in prod already which otherwise requires converting to a constructor.
  // Consider splitting into multiple objects or consolidating some fields.
};
```

프로덕션 기준 필드가 16개라, 더 늘리면 객체 리터럴이 V8에서 효율적인 hidden class로 잡히지 않는다는 경고다. 태스크는 트리 노드 수만큼 만들어지므로 한 개의 메모리 비용이 곧 전체 성능이다.

### 상태 상수의 순서가 의미를 갖는다

`Request.status`와 `Segment.status`는 숫자 상수인데, **순서 자체가 로직**이다.

```js
// The ordering of these statuses matters. OPENING and OPEN are the only
// statuses in which newly scheduled work may be performed. Any status greater
// than OPEN represents a request that no longer admits work.
const OPENING = 10;
const OPEN = 11;
const CLOSING = 12;
const CLOSED = 13;
const STALLED_DEV = 14;
```

그래서 `performWork`는 `request.status > OPEN`만 검사하면 "더 이상 일하면 안 되는 상태"를 한 줄로 거른다(`:5421`). 세그먼트·태스크의 진행 상태도 같은 방식이다.

```js
const PENDING = 0;
const COMPLETED = 1;
const FLUSHED = 2;
const ABORTED = 3;
const ERRORED = 4;
const POSTPONED = 5;
```

## 동작 흐름 — createRequest에서 첫 HTML까지

대표 시나리오: `renderToPipeableStream(<App/>)`이 호출되면 내부적으로 `createRequest`가 불리고, 이후 작업이 큐를 거쳐 렌더된다. 큰 흐름은 이렇다.

```
 createRequest(children, ...)
      │  new RequestInstance(...)          status = OPENING (OSS 기본)
      │  rootSegment = createPendingSegment(... index 0 ...)
      │  rootSegment.parentFlushed = true  ← 루트는 위가 없으니 바로 flush 가능
      │  rootTask = createRenderTask(... node=children, blockedSegment=rootSegment ...)
      │  request.pingedTasks.push(rootTask)         ← 큐에 첫 태스크 등록
      ▼
 startWork(request)                         ← 별도 export, 렌더러가 호출
      │  scheduleMicrotask(() => performWork(request))   ← 마이크로태스크로 시동
      │  scheduleWork(() => { status: OPENING→OPEN; emit early preloads })
      ▼  ─ ─ ─ (마이크로태스크 경계) ─ ─ ─
 performWork(request)
      │  디스패처(H/A)·currentRequest·resumableState 교체 (try)
      │  for task of pingedTasks:  retryTask(request, task)
      │  pingedTasks.splice(0, i)          ← 처리분 제거
      │  if destination: flushCompletedQueues(...)        ← 출력은 07장
      ▼
 retryTask → retryRenderTask(request, task, segment)
      │  switchContext(task.context)        ← 태스크가 suspend됐던 컨텍스트 복원
      │  retryNode(request, task)           ← node를 렌더해 segment.chunks를 채움
      │  pushSegmentFinale(...)             ← 세그먼트 마감 태그
      │  segment.status = COMPLETED
      │  finishedTask(...)                  ← 카운터 감소 → shell/all 완료 판정
      │
      └─ (도중 throw) ─┬─ thenable? → segment.status=PENDING, x.then(ping.resolve)  → 나중에 다시 큐로
                       ├─ aborted?  → abortUnwoundTask                              (07장)
                       └─ error?    → segment.status=ERRORED, erroredTask          (07장)
```

핵심은 **"suspend = 던지기, 재개 = ping으로 다시 큐에 넣기"** 라는 협력 모델이다. 컴포넌트가 `use(promise)`로 일시중단하면 `retryRenderTask`가 그 thenable을 잡아 `task.ping.resolve`를 콜백으로 건다. promise가 풀리면 `pingTask`가 같은 태스크를 `pingedTasks`에 다시 밀어넣고, 다음 `performWork`가 **같은 태스크를 그대로 재실행**한다. 그래서 태스크에 `thenableState`(어디까지 진행했는지)를 보존한다.

### 1단계 — `createRequest`: 요청과 루트 태스크 만들기

```js
  // This segment represents the root fallback.
  const rootSegment = createPendingSegment(
    request,
    0,
    null,
    rootFormatContext,
    // Root segments are never embedded in Text on either edge
    false,
    false,
  );
  // There is no parent so conceptually, we're unblocked to flush this segment.
  rootSegment.parentFlushed = true;
  const rootTask = createRenderTask(
    request,
    null,
    children,
    -1,
    null,
    rootSegment,
    ...
  );
  pushComponentStack(rootTask);
  request.pingedTasks.push(rootTask);
  return request;
```

`createRequest`는 두 객체를 짝지어 만든다. 빈 출력 버퍼인 `rootSegment`(index 0)와, "이 children을 그 세그먼트에 그려라"는 `rootTask`다. `blockedBoundary`로 `null`(= `Root`, `:345`)을 넘기는 게 포인트 — 루트 태스크는 어떤 Suspense 경계에도 막혀 있지 않다는 뜻이다. 마지막에 `pingedTasks`에 넣어 두면 이후 `performWork`가 집어 간다. 실제 상태 초기화는 `RequestInstance` 생성자(`:515`)가 담당한다.

### 2단계 — `createRenderTask`: 카운터를 올리며 태스크 생성

```js
  request.allPendingTasks++;
  if (blockedBoundary === null) {
    request.pendingRootTasks++;
  } else {
    blockedBoundary.pendingTasks++;
  }
  ...
  const task: RenderTask = {
    replay: null,
    node,
    childIndex,
    ping: {
      resolve: () => pingTask(request, task),
      reject: error => pingRejectedTask(request, task, error),
    },
    blockedBoundary,
    blockedSegment,
    ...
  } as any;
  abortSet.add(task);
  return task;
```

태스크를 만드는 행위 자체가 **세 개의 카운터를 올린다**. `allPendingTasks`(전체 미완료 수), 그리고 루트면 `pendingRootTasks`·아니면 소속 `blockedBoundary.pendingTasks`. 이 카운터들이 0이 되는 시점이 곧 "shell 준비"·"전부 완료"의 신호라, 태스크 생성과 완료(`finishedTask`)가 정확히 대칭을 이뤄야 한다. `ping` 객체는 이 태스크 전용 resolve/reject를 클로저로 박아 둔 것이다 — suspend된 promise에 그대로 콜백으로 넘기기 위함이다. `abortSet.add(task)`로 abort 대상 집합에도 등록한다.

### 3단계 — `pingTask`: 깨어난 태스크를 큐에 넣고 루프 시동

```js
function pingTask(request: Request, task: Task): void {
  const pingedTasks = request.pingedTasks;
  pingedTasks.push(task);
  // $FlowFixMe[constant-condition]
  if (isWorkLoopExternallyDriven) {
    return;
  } else {
    if (request.pingedTasks.length === 1) {
      request.flushScheduled = request.destination !== null;
      if (request.trackedPostpones !== null || request.status === OPENING) {
        scheduleMicrotask(() => performWork(request));
      } else {
        scheduleWork(() => performWork(request));
      }
    }
  }
}
```

`pingTask`는 태스크를 `pingedTasks`에 넣고, **큐가 비어 있다 차오른 그 순간(`length === 1`)에만** 다음 `performWork`를 한 번 예약한다. scheduler 챕터의 `isHostCallbackScheduled` 패턴과 같은 발상 — N개를 연달아 ping해도 실행은 한 번만 예약된다. 예약 수단은 두 갈래다. prerender(`trackedPostpones !== null`)나 아직 안 열린 요청은 **마이크로태스크**(`scheduleMicrotask`)로 즉시 몰아치고, 라이브 스트리밍 중이면 **매크로태스크**(`scheduleWork`)로 미뤄 출력 사이에 숨 쉴 틈을 준다. `scheduleWork`는 호스트 fork가 제공한다 — Node는 `setImmediate`, Browser/Edge는 다른 구현이다([01장](01-공유-기반-호스트-설정과-스트림-경계.md)).

### 4단계 — `performWork`: 렌더 루프의 바깥 껍질

```js
export function performWork(request: Request): void {
  if (request.aborted || request.status > OPEN) {
    return;
  }
  ...
  ReactSharedInternals.H = HooksDispatcher;
  ...
  const prevRequest = currentRequest;
  currentRequest = request;
  ...
  try {
    const pingedTasks = request.pingedTasks;
    let i;
    for (i = 0; i < pingedTasks.length; i++) {
      const task = pingedTasks[i];
      retryTask(request, task);
    }
    pingedTasks.splice(0, i);
    if (request.destination !== null) {
      flushCompletedQueues(request, request.destination);
    }
  } catch (error) {
    const errorInfo: ThrownInfo = {};
    logRecoverableError(request, error, errorInfo, null);
    fatalError(request, error, errorInfo, null);
  } finally {
    ...
    currentRequest = prevRequest;
  }
}
```

`performWork`는 scheduler의 `flushWork`에 해당한다 — 본 루프 앞뒤로 **전역 디스패처를 교체**한다. `ReactSharedInternals.H`(Hooks 디스패처)와 `A`(async 디스패처)를 Fizz 서버용으로 갈아끼우고, `currentRequest`를 이 요청으로 세팅한 뒤 `finally`에서 전부 원복한다. 이 디스패처 스왑 덕분에 컴포넌트 안에서 부른 `useState`·`useId`가 SSR 전용 구현으로 라우팅된다(08장).

루프 본문은 단순하다. `pingedTasks`를 **인덱스로** 순회하며 각각 `retryTask`한다. `for`를 인덱스로 도는 이유는, 렌더 도중 새 태스크가 `pingedTasks`에 더 추가될 수 있기 때문이다 — 루프가 그 새 항목까지 같은 패스에서 처리한다. 다 돌면 `splice(0, i)`로 처리분을 잘라낸다. 끝에 `destination`이 있으면 `flushCompletedQueues`로 모아둔 출력을 흘려보낸다(07장). `try/catch`가 전체를 감싸 어떤 에러도 `fatalError`로 안전하게 떨어지게 한다.

### 5단계 — `retryRenderTask`: 한 태스크를 실제로 그리기

```js
function retryRenderTask(
  request: Request,
  task: RenderTask,
  segment: Segment,
): void {
  if (segment.status !== PENDING) {
    // We completed this by other means before we had a chance to retry it.
    return;
  }
  const prevTask = request.currentTask;
  request.currentTask = task;
  switchContext(task.context);
  ...
  const childrenLength = segment.children.length;
  const chunkLength = segment.chunks.length;
  try {
    retryNode(request, task);
    pushSegmentFinale(
      segment.chunks,
      request.renderState,
      segment.lastPushedText,
      segment.textEmbedded,
    );
    task.abortSet.delete(task);
    segment.status = COMPLETED;
    finishedSegment(request, task.blockedBoundary, segment);
    finishedTask(request, task.blockedBoundary, task.row, segment);
  } catch (thrownValue: mixed) {
    resetHooksState();
    // Reset the write pointers to where we started.
    segment.children.length = childrenLength;
    segment.chunks.length = chunkLength;
    ...
```

여기가 렌더의 심장이다. 들어오자마자 `segment.status !== PENDING`이면 즉시 반환 — 다른 경로(예: 부모 abort)로 이미 처리된 태스크의 중복 실행을 막는 가드다. `switchContext(task.context)`로 이 태스크가 suspend됐던 시점의 Context를 복원한 뒤, `retryNode`가 `task.node`를 따라 내려가며 `segment.chunks`에 HTML을 쌓는다.

**롤백 포인터**가 영리하다. 본 작업 전에 `childrenLength`·`chunkLength`를 찍어 두고, 도중 throw가 나면 `segment.children.length`·`segment.chunks.length`를 그 값으로 되돌린다. 절반쯤 쓰다 suspend된 HTML 찌꺼기를 깨끗이 지우고, 재시도 때 처음부터 다시 쓰게 만드는 것이다. 주석대로 **같은 태스크를 그대로 재사용**(destructive mutation)하므로 새 태스크를 만들 필요가 없다.

throw의 종류에 따라 셋으로 갈린다.

```js
    if (typeof x === 'object' && x !== null) {
      // $FlowFixMe[method-unbinding]
      if (typeof x.then === 'function') {
        // Something suspended again, let's pick it back up later.
        segment.status = PENDING;
        task.thenableState =
          thrownValue === SuspenseException
            ? getThenableStateAfterSuspending()
            : null;
        const ping = task.ping;
        (x as any).then(ping.resolve, ping.reject);
        return;
      }
    }
```

- **thenable(일시중단)**: 세그먼트를 다시 `PENDING`으로 돌리고, 진행 상태(`thenableState`)를 보존한 뒤, 그 promise에 `ping.resolve`/`ping.reject`를 건다. promise가 풀리면 3단계 `pingTask`로 돌아와 큐에 재등록된다. 이게 Suspense 재시도 루프를 닫는 고리다.
- **abort**: `request.aborted`면 `abortUnwoundTask`로 정리(07장).
- **그 외 에러**: 세그먼트를 `ERRORED`로 표시하고 `erroredTask`로 경계 에러 처리(07장).

성공 시엔 세그먼트를 `COMPLETED`로 올리고 `finishedTask`로 완료 카운팅에 들어간다.

### 6단계 — `finishedTask`: 카운터를 내리고 완료를 판정

```js
  request.allPendingTasks--;
  if (boundary === null) {
    if (segment !== null && segment.parentFlushed) {
      ...
      request.completedRootSegment = segment;
    }
    request.pendingRootTasks--;
    if (request.pendingRootTasks === 0) {
      completeShell(request);
    }
  } else {
    boundary.pendingTasks--;
    ...
  }
```

`finishedTask`는 `createRenderTask`가 올렸던 카운터를 내리는 거울이다. `allPendingTasks`를 줄이고, 루트 태스크였으면 `pendingRootTasks`도 줄인다. `pendingRootTasks`가 0이 되는 순간이 곧 **shell 완성** — `completeShell`이 호출되고 그 안에서 사용자 `onShellReady` 콜백이 불린다(스트리밍을 시작해도 좋다는 신호). `allPendingTasks`가 0이면 전체 완료(`completeAll` → `onAllReady`)다. 경계 소속 태스크면 대신 `boundary.pendingTasks`를 줄여 그 Suspense 경계의 완료를 판정하는데, 이 가지가 곧 07장의 스트리밍 로직으로 이어진다.

## 핵심 함수

위 흐름에 등장한 함수 외에 알아둘 둘.

### `retryNode` / `renderNodeDestructive` — 노드 분기의 입구

`retryNode`(`:3401`)는 `task.node`의 종류를 보고 갈래를 친다. React element면 `$$typeof`로 분기하고, 배열·iterable·문자열·thenable 등도 각각 처리한다. element의 타입별 실제 디스패치는 `renderElement`(`:2963`)가 맡는다.

```js
function renderElement(
  request: Request,
  task: Task,
  ...
): void {
  if (typeof type === 'function') {
    if (shouldConstruct(type)) {
      renderClassComponent(request, task, keyPath, type, props);
      return;
    } else {
      renderFunctionComponent(request, task, keyPath, type, props);
      return;
    }
  }
  if (typeof type === 'string') {
    renderHostElement(request, task, keyPath, type, props);
    return;
  }
  switch (type) {
    ...
    case REACT_FRAGMENT_TYPE: {
      ...
      renderNodeDestructive(request, task, props.children, -1);
      ...
    }
    case REACT_SUSPENSE_LIST_TYPE: {
      renderSuspenseList(request, task, keyPath, props);
      ...
```

함수형은 `shouldConstruct`로 클래스/함수를 가르고, 문자열 타입(`'div'` 등)은 `renderHostElement`로 호스트 태그를 찍는다. Fragment·StrictMode·Profiler는 children으로 그냥 내려가고, `Suspense`/`SuspenseList`는 전용 렌더 함수로 빠진다. 이 함수들의 내부(Hooks·클래스 생명주기·Context)는 08장, Suspense 경계 생성은 07장이 깊게 다룬다 — 이 챕터는 **여기까지 분기가 흘러온다**는 골격만 짚는다.

### `startWork` — 외부에서 엔진을 켜는 스위치

```js
export function startWork(request: Request): void {
  // $FlowFixMe[constant-condition]
  if (isWorkLoopExternallyDriven) {
    return;
  } else {
    request.flushScheduled = request.destination !== null;
    if (supportsRequestStorage) {
      scheduleMicrotask(() =>
        requestStorage.run(request, performWork, request),
      );
    } else {
      scheduleMicrotask(() => performWork(request));
    }
    scheduleWork(() => {
      if (request.status === OPENING) {
        request.status = OPEN;
      }
      ...
    });
  }
}
```

`createRequest`는 요청과 루트 태스크를 만들 뿐 실행하지 않는다. 렌더러(`react-dom/server`)가 `startWork`를 따로 불러야 비로소 첫 `performWork`가 마이크로태스크로 예약된다. 동시에 `scheduleWork`로 매크로태스크 하나를 걸어 `status`를 `OPENING → OPEN`으로 올리고 early preload를 내보낸다 — 이 분리 덕분에 "동기 마이크로태스크로 일은 시작하되, 매크로태스크 경계에서 요청을 정식 OPEN 상태로 전환"하는 2단계 시동이 가능하다. `supportsRequestStorage`면 `AsyncLocalStorage`로 `currentRequest`를 묶어 비동기 경계를 넘어 추적한다.

## 설계 포인트 / 확장점

- **요청당 상태 격리.** Fizz는 모듈 전역이 아니라 `Request` 인스턴스에 모든 상태를 담는다. 그래서 한 프로세스에서 수많은 요청을 동시에 렌더해도 섞이지 않는다. 렌더 중에만 `currentRequest`·`currentTask`·디스패처를 전역에 잠깐 세팅했다가 `finally`에서 원복한다.
- **세그먼트 = 스트리밍의 단위.** 출력 버퍼를 하나의 큰 문자열이 아니라 트리 모양 `Segment`로 쪼갠 게 Fizz의 본질적 선택이다. 어떤 가지가 suspend돼도 준비된 세그먼트는 먼저 flush할 수 있다. `parentFlushed` 플래그가 "내 부모가 이미 나갔으니 나는 따로 emit돼야 한다"를 표시한다(07장 flush).
- **suspend = throw, 재개 = ping.** 동기 렌더 도중 `use`/lazy가 promise를 던지면, 엔진은 그 자리에서 멈추는 대신 태스크를 큐에서 빼고 promise에 `ping`을 건다. promise가 풀리면 같은 태스크가 다시 큐로 들어와 **이어서가 아니라 처음부터 다시** 그려진다(세그먼트 롤백 + `thenableState` 복원). 이 destructive-retry 모델이 메모리를 아낀다.
- **마이크로태스크 vs 매크로태스크.** prerender/초기에는 `scheduleMicrotask`로 몰아쳐 빨리 끝내고, 라이브 스트리밍 중에는 `scheduleWork`(매크로태스크)로 양보해 출력과 렌더가 번갈아 돌게 한다(`pingTask` 4단계). 어느 쪽이든 큐가 0→1로 차는 순간 한 번만 예약한다.
- **fork 경계.** `isWorkLoopExternallyDriven`은 `forks/ReactFizzConfig.*.js`에서 정해진다 — OSS DOM 빌드(`dom`·`dom-node`·`dom-edge`)·`markup`은 전부 `false`라 Fizz가 스스로 루프를 돌린다([01장](01-공유-기반-호스트-설정과-스트림-경계.md)). `true`인 빌드(외부 호스트가 work loop를 구동)에서는 `startWork`·`pingTask`가 스케줄링을 건너뛰고 호스트가 직접 `performWork`를 부른다. `scheduleWork`(`setImmediate` 등)도 같은 fork 계층이 제공한다.
- **`progressiveChunkSize = 12800`.** 기본 점진 청크 크기(`DEFAULT_PROGRESSIVE_CHUNK_SIZE`, `:445`). shell을 얼마나 키운 뒤 경계를 떼어낼지를 가르는 휴리스틱 입력이다(07장 outlining).

## 정리

Fizz의 렌더 단계는 세 자료구조와 한 루프로 요약된다. **`Request`**는 요청당 하나뿐인 상태 보따리로, `pingedTasks` 큐와 두 완료 카운터(`pendingRootTasks`·`allPendingTasks`)가 생명주기를 표시한다. **`Task`**는 트리의 한 지점을 그리는 작업 단위이고, 그 결과물은 트리 모양으로 쪼개진 출력 버퍼 **`Segment`**에 쌓인다. `createRequest`가 루트 태스크를 큐에 넣고, `startWork`가 시동을 걸면, `performWork`가 디스패처를 갈아끼운 채 `pingedTasks`를 순회하며 `retryRenderTask`로 각 태스크를 그린다. 컴포넌트가 suspend하면 세그먼트를 롤백하고 promise에 `ping`을 걸어 두었다가, 풀리면 같은 태스크를 큐에 다시 넣어 재시도한다 — 이 "throw하고 ping으로 깨우는" 협력 루프가 Fizz가 중단 가능한 스트리밍 SSR을 구현하는 방식이다. 완료된 세그먼트·경계를 실제 와이어로 흘려보내는 flush 단계와 Suspense 스트리밍은 [07장](07-fizz-suspense-스트리밍과-resume-replay.md)에서 이어진다.
