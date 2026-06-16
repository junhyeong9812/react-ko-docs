# 04. Flight 디버그 정보와 비동기 시퀀스 추적

## 무엇을 / 왜

[2장](02-flight-엔진-요청과-태스크-루프.md)에서 Flight 서버가 컴포넌트를 렌더해 Task를 흘려보내는 본류를 봤고, [3장](03-flight-값-직렬화와-참조-체계.md)에서 값이 와이어 포맷 행으로 인코딩되는 방식을 봤다. 이 챕터는 그 스트림에 **개발 모드에서만** 끼어드는 별도 채널을 다룬다 — 클라이언트의 React DevTools가 "이 컴포넌트는 어디서 왔고, 무엇을 기다렸으며, 서버에서 무슨 로그를 찍었는가"를 복원하기 위한 **디버그 정보**다.

핵심 질문은 셋이다.

1. 서버 컴포넌트가 `await fetch(...)`로 멈췄을 때, React는 **무엇을 기다렸는지(어떤 I/O, 어느 callsite)** 를 어떻게 알아내 클라이언트로 보내는가? — `async_hooks` 기반 비동기 시퀀스 추적.
2. 그 추적 정보에 붙는 **owner(누가 이 컴포넌트를 렌더했나)** 와 **스택 트레이스**는 어떻게 수집되는가? — owner 추적 + V8 `prepareStackTrace` 가로채기.
3. 서버에서 호출한 `console.log`가 어떻게 클라이언트 콘솔에 **서버 배지를 달고** 다시 나타나는가? — `console` 패칭과 전송.

이 모든 기능은 `__DEV__`와 feature flag(`enableAsyncDebugInfo`·`enableComponentPerformanceTrack`) 뒤에 숨어 있고, 프로덕션 번들에는 **단 한 줄도 들어가지 않는다**. 핵심 함수들이 하나같이 `if (!__DEV__) throw new Error(...)`로 시작하는 이유가 그것이다. 본문은 OSS 기본 fork인 `forks/ReactFlightServerConfig.dom-node.js`(Node 서버)를 기준으로 설명한다 — 뒤에서 보겠지만 **비동기 추적은 Node 빌드에서만 켜진다**.

소스: `packages/react-server/src/ReactFlightServer.js`, `ReactFlightAsyncSequence.js`, `ReactFlightStackConfigV8.js`, `ReactFlightServerConfigDebugNode.js`, `flight/ReactFlightCurrentOwner.js`, `ReactServerConsoleConfig*.js`.

## 핵심 타입 / 모듈

디버그 채널은 네 종류의 정보를 만들어 낸다. 각각 와이어 포맷에서 다른 행 마커로 나간다.

```
┌──────────────────────────────────────────────────────────────────────┐
│ 디버그 정보 종류        만드는 곳                       행 마커          │
├──────────────────────────────────────────────────────────────────────┤
│ I/O 정보(ReactIOInfo)   serializeIONode/emitIOInfoChunk  id:J{...}      │
│   "무엇을 기다렸나"      (name·start·end·stack·owner)                    │
│ async 정보(ReactAsyncInfo) emitDebugChunk                 D-row(id:D)    │
│   "어디서 await 했나"    (awaited→IOInfo 참조·stack·owner)               │
│ 컴포넌트 정보            outlineComponentInfo              D-row          │
│   (ReactComponentInfo)   (name·owner·props·stack)                       │
│ console 캡처            emitConsoleChunk                  :W[...]        │
│ 타이밍                  emitTimingChunk                  D-row{"time":n} │
│ 시간 원점               emitTimeOriginChunk              :N<timeOrigin>  │
└──────────────────────────────────────────────────────────────────────┘
```

이 정보의 **원천 데이터**는 `async_hooks`가 빌드한 그래프다. `ReactFlightAsyncSequence.js`가 그 노드 타입을 정의한다. 한 노드는 "Promise 하나" 또는 "await 한 번" 또는 "I/O 시작 한 번"을 나타내고, 노드들이 `awaited`·`previous` 포인터로 엮여 **인과 사슬**을 이룬다.

```
ReactFlightAsyncSequence.js — 다섯 가지 노드 태그
─────────────────────────────────────────────────
 IO_NODE (0)            외부 I/O 시작점. awaited=null (더 기다릴 게 없음)
 PROMISE_NODE (1)       Promise 생성·해소됨. awaited=무엇이 이걸 풀었나
 AWAIT_NODE (2)         await/.then/Promise.all 지점. awaited=기다린 대상
 UNRESOLVED_PROMISE_NODE(3)  아직 안 풀린 Promise (end = -1.1)
 UNRESOLVED_AWAIT_NODE (4)   아직 안 끝난 await   (end = -1.1)

 공통 필드:
   owner   : 이 일을 일으킨 컴포넌트(ReactComponentInfo)
   stack   : 이 일을 일으킨 callsite(ReactStackTrace)
   start/end : performance.now() 타임스탬프 (미해소면 end = -1.1)
   awaited : 이 노드가 직접 기다린 다음 노드 (인과의 "위")
   previous: 이 노드에 도달하기까지의 경로 (인과의 "옆/앞")
```

`-1.1`이라는 독특한 sentinel은 "아직 해소되지 않음"을 뜻한다(단순 `-1`이 아니라 `-1.1`인 것은 V8이 정수 슬롯을 double로 재배치하지 않게 하려는 미세 최적화). 해소되면 `tag`가 `UNRESOLVED_*` → `PROMISE_NODE`/`AWAIT_NODE`로 승격되고 `end`가 실제 시각으로 채워진다.

호스트 fork가 이 추적을 켤지 끌지를 정한다.

```
ReactFlightServerConfig.dom-node.js   → ReactFlightServerConfigDebugNode  (실체: async_hooks)
ReactFlightServerConfig.dom-edge.js   → ReactFlightServerConfigDebugNoop  (전부 빈 함수/null)
ReactFlightServerConfig.dom-browser.js→ ReactFlightServerConfigDebugNoop
ReactFlightServerConfig.dom-bun.js    → ReactFlightServerConfigDebugNoop
```

즉 `async_hooks`가 없는 환경(Edge/Browser/Bun)은 **Noop fork**를 받아 `getCurrentAsyncSequence()`가 항상 `null`을 반환한다. 비동기 시퀀스 추적은 사실상 **Node 전용 기능**이다. 나머지 디버그 정보(console 캡처, owner, 직접 첨부된 `_debugInfo`)는 호스트와 무관하게 동작한다.

## 동작 흐름

### 흐름 A — 비동기 시퀀스가 클라이언트로 가기까지

대표 시나리오: 서버 컴포넌트가 `const data = await db.query(...)`를 실행한다. Node에서 이 한 줄은 내부적으로 여러 개의 Promise·microtask를 만들고, `async_hooks`가 그것을 전부 관찰한다.

```
 [1] 모듈 로드 시 initAsyncDebugInfo() 호출 (ReactFlightServer.js:385)
      └ createHook({init, before, promiseResolve, destroy}).enable()
              │  이후 프로세스의 모든 async 자원 생성을 가로챈다
              ▼
 [2] db.query() 실행 → 새 I/O·Promise·await 발생
      async_hooks init 훅이 매번 호출됨
      ├ type==='PROMISE' & 교차 컨텍스트 → UNRESOLVED_AWAIT_NODE 생성
      ├ type==='PROMISE' & 자기 컨텍스트 → UNRESOLVED_PROMISE_NODE 생성
      ├ Microtask/TickObject/Immediate → 기존 노드(trigger) 그대로 이어감
      └ 그 외(새 I/O)               → IO_NODE 생성
      각 노드를 pendingOperations.set(asyncId, node)
              │  owner=resolveOwner(), stack=parseStackTracePrivate(new Error(),N)
              ▼
 [3] await가 풀려 컴포넌트가 재개 → retryTask → 직렬화 직전
      forwardDebugInfoFromThenable / ...FromCurrentContext (ReactFlightServer.js)
      └ getAsyncSequenceFromPromise(thenable)  ← Promise에서 asyncId 역추출
              │  → pendingOperations에서 그 노드를 찾음
              ▼
 [4] emitAsyncSequence(request, task, sequence, ...)  (2638)
      └ visitAsyncNode(...)로 사슬을 deepest→shallowest 순회
              │  · timeOrigin 이전 해소분은 버림(캐시·부팅 노이즈 제외)
              │  · task.time(cutOff) 이전 await는 "이전 컴포넌트 것"으로 무시
              │  · user space await를 만나면 거기서 I/O를 확정
              ▼
 [5] serializeIONode → emitIOInfoChunk  (id:J 행)  "무엇을"
      emitDebugChunk(asyncInfo)          (D 행)     "어디서 await"
      advanceTaskTime / markOperationEndTime (타이밍 행)
              ▼
 클라이언트: DevTools가 J·D 행을 모아 "이 컴포넌트가 db.query를 기다림" 복원
```

### 흐름 B — 서버 console 호출이 클라이언트로

```
 모듈 로드 시 patchConsole(console, 'log'/'error'/...) (ReactFlightServer.js:443~458)
      └ console.log 등을 래퍼로 교체
              ▼
 서버 컴포넌트가 console.log(x) 호출
      wrapperMethod 실행 (400)
      ├ resolveRequest() === null 이면 그냥 통과 (렌더 밖 로그)
      ├ stack = filterStackTrace(parseStackTracePrivate(new Error,1))
      ├ owner = resolveOwner()
      ├ env  = unbadgeConsole(...) ?? request.environmentName()
      └ emitConsoleChunk(request, methodName, owner, env, stack, args)  (:W 행)
              ▼  그리고 원본 console.log도 그대로 호출(서버 터미널에도 찍힘)
 클라이언트: :W 행을 받아 서버 환경 배지를 달고 콘솔에 재생
```

## 핵심 함수

### `initAsyncDebugInfo` — async_hooks 훅 설치

`ReactFlightServerConfigDebugNode.js`. 모듈 로드 시 `ReactFlightServer.js:385`에서 단 한 번 호출된다. 가드가 이중이다.

```js
export function initAsyncDebugInfo(): void {
  if (__DEV__ && enableAsyncDebugInfo) {
    createHook({
      init(asyncId, type, triggerAsyncId, resource) { ... },
      before(asyncId) { ... },
      promiseResolve(asyncId) { ... },
      destroy(asyncId) { pendingOperations.delete(asyncId); },
    }).enable();
  }
}
```

훅은 프로세스 전역이라 "요청별로 켜고 끄지" 않는다. 주석이 설명하듯, 작업이 첫 요청 전에 미리 시작될 수 있고 요청들이 서로 인터리브될 수 있어서 그냥 살아 있는 서버에 한 번 켜둔다. 네 콜백이 `pendingOperations: Map<asyncId, AsyncSequence>`를 함께 빌드한다.

- **`init`**: 새 async 자원이 생길 때마다 노드를 만든다. `triggerAsyncId`로 부모 노드를 찾아 `awaited`/`previous`로 연결한다. Promise의 `.then()` 같은 교차 컨텍스트는 await로, 같은 컨텍스트면 단순 Promise로 분류한다. `Microtask`·`TickObject`·`Immediate`는 새 I/O가 아니라 **같은 사슬의 연속**으로 보고 trigger 노드를 그대로 물려준다.
- **`before`**: 콜백이 실행되기 직전 — 즉 자원이 해소된 시점. `IO_NODE`의 `end`를 찍고, `UNRESOLVED_*`를 해소 노드로 승격한다. 재발하는 연결(소켓 등)은 끝 시각을 보존하려고 노드를 **복제**한다.
- **`promiseResolve`**: Promise가 풀린 시점. 자기 자신이 아닌 다른 컨텍스트가 풀었다면, 원래 저장한 `awaited`(trigger)가 진짜 의존이 아니었다는 뜻이라 `awaited`를 현재 실행 컨텍스트로 교정한다.

추적의 시작 경계는 `markAsyncSequenceRootTask()`가 긋는다 — React가 렌더 work를 돌리려고 스스로 띄운 Task는 `pendingOperations`에서 지워, "렌더 진입의 원인"까지 거슬러 올라가지 않게 한다.

### `getAsyncSequenceFromPromise` — Promise에서 노드 역추출

Promise는 개념적으로 async 자원이지만 자체 메서드가 없다. React는 `AsyncResource.prototype.asyncId`를 Promise에 `call`하는 **해킹**으로 내부 asyncId를 뽑아 노드를 찾는다.

```js
let asyncId: void | number;
try {
  asyncId = getAsyncId.call(promise);
} catch (x) {
  // Ignore errors extracting the ID. We treat it as missing.
}
```

`try/catch`가 중요하다. ClientReference 같은 Proxy는 이 접근에서 던질 수 있고, 그때는 "추적 정보 없음"으로 처리하면 된다.

### `visitAsyncNode` / `visitAsyncNodeImpl` — 사슬에서 "보고할 I/O" 고르기

이 챕터에서 가장 복잡한 로직이다. 한 await에 매달린 인과 사슬(`previous`/`awaited` 포인터로 깊을 수 있다)을 따라가며, 클라이언트에 보여줄 **가장 의미 있는 한 지점**을 고른다. `visitAsyncNode`는 재귀 대신 사슬을 배열로 모은 뒤 **deepest→shallowest** 순으로 도는데, 깊은 사슬에서 스택 오버플로를 피하기 위함이다.

```js
const chain: Array<AsyncSequence> = [];
let current: AsyncSequence | null = node;
while (current !== null) {
  if (visited.has(current)) break;
  chain.push(current);
  current = current.previous;
}
```

판정의 핵심 두 컷오프는 `visitAsyncNodeImpl` 안에 있다.

```js
if (node.end >= 0 && node.end <= request.timeOrigin) {
  // 렌더 시작 전에 이미 끝난 것 = 부팅 시퀀스·외부 캐시. 제외.
  return null;
}
```

```js
if (startTime < cutOff) {
  // 이 시퀀스 렌더를 시작하기 전에 이미 await가 걸려 있었다.
  // → 이 await는 현재 컴포넌트의 것이 아니다(이전 컴포넌트가 남긴 것).
  match = ioNode;
  ...
}
```

`cutOff`는 `task.time`이다. 즉 "이 Task가 렌더를 시작한 시각"보다 **이전에** 시작된 await는 다른 컴포넌트 소관으로 보고 건너뛴다. 그리고 진짜 보고 대상은 **user space에서 직접 한 await**다 — `isAwaitInUserspace(request, node.stack)`가 참인 지점에서 `serializeIONode`로 I/O를 확정하고, `emitDebugChunk`로 "여기서 그걸 기다렸다"는 async 정보를 낸다.

```js
// We found a user space await.
serializeIONode(request, ioNode, awaited.promise);
visited.set(ioNode, null);              // 같은 I/O 두 번 보고 방지
if (node.owner != null) outlineComponentInfo(request, node.owner);
advanceTaskTime(request, task, startTime);
request.pendingChunks++;
emitDebugChunk(request, task.id, {
  awaited: ioNode as any as ReactIOInfo, // 참조로 dedupe
  env: env,
  owner: node.owner,
  stack: node.stack === null ? null : filterStackTrace(request, node.stack),
});
markOperationEndTime(request, task, endTime);
```

`isAwaitInUserspace`는 스택의 맨 위 프레임이 첫 파티(사용자) 코드인지를 본다. `node:internal/async_hooks`나 `Promise.then`·`Promise.all` 같은 VM 내부 프레임은 건너뛰고, 그 다음 프레임이 `request.filterStackFrame`(프레임워크가 지정한 ignore list)을 통과하면 user space로 친다. 이렇게 해야 "라이브러리가 내부에서 한 await"가 아니라 "내 컴포넌트가 한 await"가 보고된다.

### `serializeIONode` / `emitIOInfoChunk` — "무엇을 기다렸나"를 행으로

`visitAsyncNode`가 고른 I/O 노드를 `id:J` 행으로 직렬화한다. 노드의 이름은 우선 Promise의 `displayName`을, 없으면 스택에서 호출 함수명을 추론한다.

```js
if (ioNode.stack !== null) {
  const fullStack = stripLeadingPromiseCreationFrames(ioNode.stack);
  stack = filterStackTrace(request, fullStack);
  if (name === '') {
    name = findCalledFunctionNameFromStackTrace(request, fullStack);
    ...
  }
}
```

`request.writtenDebugObjects` Map으로 같은 I/O 노드는 한 번만 직렬화하고 이후엔 `$<id>` 참조로 재사용한다(dedupe). 타임스탬프는 `request.timeOrigin` 기준 상대값으로 인코딩해 자릿수를 줄인다 — 이 timeOrigin이 스트림 앞쪽 `:N` 행으로 한 번 나가고, 이후 모든 시각이 그에 대한 상대값이다.

### `parseStackTrace` / `collectStackTrace` — V8 스택 수집

`ReactFlightStackConfigV8.js`는 `Error.prepareStackTrace`를 일시적으로 자기 함수로 바꿔, V8의 **구조화된 CallSite 배열**을 직접 받아낸다. 문자열 스택을 정규식으로 파싱하는 것보다 정확하고, 소스맵이 적용되기 전의 원본 위치를 얻을 수 있다.

```js
export function parseStackTrace(error: Error, skipFrames: number): ReactStackTrace {
  const existing = stackTraceCache.get(error);   // WeakMap 캐시
  if (existing !== undefined) return existing;
  ...
  const previousPrepare = Error.prepareStackTrace;
  Error.prepareStackTrace = collectStackTrace;
  try { stack = String(error.stack); }           // 트리거: .stack 접근
  finally { Error.prepareStackTrace = previousPrepare; }
  ...
}
```

각 프레임은 `[name, filename, line, col, enclosingLine, enclosingCol, isAsync]` 7-튜플로 인코딩된다(`ReactStackTrace`). `react_stack_bottom_frame`이라는 마커 프레임을 만나면 그 아래(React 내부)는 잘라낸다. `parseStackTracePrivate`는 React가 `new Error()`를 **완전히 소유**해 아무도 `.stack`을 먼저 읽지 않았다고 보장할 때 쓰는 더 빠른 변형이다 — `async_hooks` 훅처럼 에러를 즉석에서 만들어 바로 파싱하는 자리에서 쓴다.

### `resolveOwner` — 현재 컴포넌트 추적

`flight/ReactFlightCurrentOwner.js`. "지금 어느 서버 컴포넌트를 렌더 중인가"를 두 경로로 답한다.

```js
export function resolveOwner(): null | ReactComponentInfo {
  if (currentOwner) return currentOwner;
  if (supportsComponentStorage) {       // = __DEV__ && AsyncLocalStorage 지원
    const owner = componentStorage.getStore();
    if (owner) return owner;
  }
  return null;
}
```

동기 렌더 중에는 `setCurrentOwner`로 박아둔 `currentOwner`가 답이지만, `await` 너머의 async 컨텍스트에서는 그 전역이 이미 다른 컴포넌트로 바뀌어 있다. 그래서 Node fork는 `AsyncLocalStorage`(`componentStorage`)에 owner를 실어, await로 끊긴 실행이 재개돼도 자기 owner를 되찾게 한다. `DefaultAsyncDispatcher.getOwner = resolveOwner`로 연결되어 React 내부의 owner stack API가 이 함수를 본다.

### `patchConsole` / `emitConsoleChunk` — 서버 로그 캡처

`patchConsole`은 `console`의 각 메서드를 래퍼로 감싸되, **원본 호출은 그대로 통과**시킨다(서버 터미널에도 찍힘). 추가로 렌더 중이면 `:W` 행을 만들어 클라이언트로 보낸다.

```js
const stack = filterStackTrace(
  request, parseStackTracePrivate(new Error('react-stack-top-frame'), 1) || []);
request.pendingDebugChunks++;
const owner = resolveOwner();
const args = Array.from(arguments);
let env = unbadgeConsole(methodName, args);
if (env === null) env = (0, request.environmentName)();
emitConsoleChunk(request, methodName, owner, env, stack, args);
```

`unbadgeConsole`(`ReactServerConsoleConfigServer.js`)이 흥미롭다. **Flight Client가 Flight Server 안에서 다시 도는 중첩 환경**에서, 이미 배지가 달린 로그가 들어오면 그 배지를 벗겨 원래 환경 이름을 복원한다. 그래야 다중 서버 경계를 거친 로그도 환경이 중복 표기되지 않는다.

### `forwardDebugInfo` — 다른 환경에서 온 디버그 정보 중계

값에 직접 매달린 `_debugInfo`(예: 다른 Flight 서버가 보낸 Promise)를 현재 Task의 행으로 옮겨 적는다. 시간 정보는 현재 payload의 시간 공간으로 변환(`markOperationEndTime`)하고, 이름 있는 항목은 컴포넌트 정보로, `awaited` 있는 항목은 I/O 정보로 분기해 다시 emit한다. 이미 렌더 시작 전에 끝난 I/O(`ioInfo.end <= request.timeOrigin`)는 외부 캐시로 보고 버린다 — `visitAsyncNodeImpl`의 timeOrigin 컷과 같은 규칙이다.

## 설계 포인트 / 확장점

- **프로덕션 제로 코스트.** 모든 emit 계열 함수가 `if (!__DEV__) throw`로 시작하고, 호출부는 전부 `__DEV__`/`enableAsyncDebugInfo`/`enableComponentPerformanceTrack` 뒤에 있다. 빌드 시 dead code 제거로 프로덕션 번들에서 통째로 사라진다. 디버그 정보는 "있으면 좋은 것"이지 정확성에 필요한 게 아니므로 이 분리가 깨끗하다.
- **비동기 추적은 Node 전용 fork.** `ReactFlightServerConfigDebugNode`(async_hooks)는 `dom-node` 계열만 받고, Edge/Browser/Bun은 `ReactFlightServerConfigDebugNoop`을 받아 `getCurrentAsyncSequence()`가 항상 `null`이다. `async_hooks`가 Node 고유 API라 어쩔 수 없는 경계다. 같은 이유로 `ReactFlightStackConfigV8`(V8 의존)도 fork로 분리되어, V8이 아닌 엔진에서 갈아끼울 여지를 둔다. fork 구조 일반론은 [1장](01-공유-기반-호스트-설정과-스트림-경계.md) 참고.
- **두 개의 시간 컷오프.** `request.timeOrigin`(렌더 전 끝난 것 = 캐시/부팅 제외)과 `task.time`(이 컴포넌트 렌더 시작 전 await = 이전 컴포넌트 소관 제외). 이 둘이 "이 컴포넌트가 **실제로 이번에** 기다린 것"만 남기는 필터다. 추적이 모든 Promise를 토해내지 않고 actionable한 것만 보여주는 비결이다.
- **user space 우선.** `isAwaitInUserspace`/`hasUnfilteredFrame`은 `request.filterStackFrame`(프레임워크 ignore list)으로 첫 파티 프레임을 가린다. 라이브러리 내부 await가 아니라 "내 코드가 한 await"를 보고하려는 의도이고, 좋은 스택이 없으면 안쪽 I/O 노드로 폴백한다.
- **별도 디버그 채널(`debugDestination`).** `emitDebugChunk`/`emitTimingChunk`는 `request.debugDestination`이 있으면 실제 데이터를 별도 채널로 outline하고 본 스트림엔 `$<id>` 참조만 남긴다. 무거운 디버그 페이로드가 메인 RSC 스트림의 대역폭을 잠식하지 않게 하는 분리다(`startFlowingDebug`/`resolveDebugMessage`/`closeDebugChannel`). 직렬화·outlining 메커니즘 자체는 [3장](03-flight-값-직렬화와-참조-체계.md) 참고.
- **feature flag.** `enableAsyncDebugInfo`는 OSS·www 모두 기본 `true`지만, 항상 `__DEV__`와 `enableProfilerTimer`에 추가로 게이트된다. console 패칭은 `enableAsyncDebugInfo`와 무관하게 `__DEV__`만으로 켜진다.

## 정리

Flight 디버그 채널은 개발 모드 전용으로, 클라이언트 DevTools가 서버 렌더의 인과를 복원하도록 네 종류의 정보(I/O `:J`, async `D`, console `:W`, 타이밍/시간원점)를 본 스트림에 끼워 보낸다. 원천은 Node의 `async_hooks`가 빌드하는 `AsyncSequence` 그래프다 — `initAsyncDebugInfo`가 훅을 설치해 모든 Promise·await·I/O를 노드로 기록하고, await가 풀려 컴포넌트가 재개되면 `getAsyncSequenceFromPromise`로 노드를 되찾는다. `emitAsyncSequence`→`visitAsyncNode`가 그 사슬을 순회하며 timeOrigin·task.time 두 컷오프와 user space 판정으로 "이 컴포넌트가 실제로 기다린 한 지점"을 골라 `serializeIONode`/`emitDebugChunk`로 내보낸다. owner는 `AsyncLocalStorage`로 await를 건너 추적되고, 스택은 V8 `prepareStackTrace`를 가로채 구조화된 채로 수집되며, 서버 `console`은 패칭되어 배지와 함께 재생된다. 모든 코드가 `__DEV__`·feature flag 뒤에 있어 프로덕션엔 흔적도 남지 않고, async 추적은 Node fork에서만 켜진다.
