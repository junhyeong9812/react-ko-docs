# 01. 청크 모델과 Response 수명주기

> React 19.3.0 (main 브랜치) 기준 · `packages/react-client/src/ReactFlightClient.js`

## 무엇을 / 왜

서버 컴포넌트(RSC)는 서버에서 직렬화한 트리를 한 줄(row)씩 스트림으로 클라이언트에 보낸다. 클라이언트는 이 스트림을 받아 React가 렌더할 수 있는 실제 값(엘리먼트·배열·Promise·클라이언트 컴포넌트)으로 복원한다. 그런데 스트림은 **순서가 보장되지 않는다.** id가 `2`인 행이 먼저 도착했는데 그 안이 id `5`를 참조할 수도 있고, 아직 도착하지 않은 모듈을 가리킬 수도 있다.

이 "아직 안 왔거나, 왔지만 아직 풀지 않은" 상태를 표현하는 단위가 **청크(chunk)** 다. Flight 클라이언트의 모든 값은 청크 하나에 담긴다. 청크는 7개의 상태를 가지며, 데이터가 도착하고 참조가 해소될 때마다 상태를 갈아탄다 — 본질적으로 **id별 작은 상태 머신**이다.

이 챕터는 그 자료구조 토대를 다룬다. 청크가 무엇이고(7개 상태), 왜 `Promise`를 흉내 내며(`ReactPromise`), 누가 청크를 만들고 깨우고 에러시키는지(`getChunk`·`wakeChunk`·`triggerErrorOnChunk`·`initializeModelChunk`), 그리고 이 모든 청크를 담는 컨테이너인 `Response`/`WeakResponse`가 어떻게 GC와 협력하는지를 본다.

> 스트림 바이트를 행으로 쪼개 `resolveModel`/`resolveText` 같은 진입점으로 분배하는 파서, 그리고 모델 문자열을 실제 엘리먼트로 파싱하는 `parseModel`·참조 해소(`waitForReference`)는 다른 챕터에서 다룬다. 여기서는 청크 상태 전이 자체에 집중한다.

## 핵심 타입 / 모듈

### SomeChunk: 7개 상태의 합집합

청크는 `SomeChunk<T>` 라는 유니온 타입이다. 각 상태가 별도의 객체 모양(shape)을 갖지만, **물리적으로는 같은 객체가 status 필드를 바꿔 가며 변신**한다(뒤에서 보듯 `chunk as any`로 같은 인스턴스를 재해석한다).

```js
const PENDING = 'pending';
const BLOCKED = 'blocked';
const RESOLVED_MODEL = 'resolved_model';
const RESOLVED_MODULE = 'resolved_module';
const INITIALIZED = 'fulfilled';
const ERRORED = 'rejected';
const HALTED = 'halted'; // DEV-only. Means it never resolves even if connection closes.
```

상태 상수 7개다. 눈여겨볼 점은 `INITIALIZED`의 실제 문자열이 `'fulfilled'`, `ERRORED`가 `'rejected'`라는 것 — 이건 우연이 아니라 **네이티브 `Promise`의 내부 상태 문자열과 일부러 맞춘 것**이다(뒤의 `ReactPromise` 참조). 각 상태의 의미와 두 핵심 필드(`value`/`reason`)의 용도는 다음과 같다.

```
 status            value 가 담는 것              reason 이 담는 것
 ─────────────────────────────────────────────────────────────────────────
 PENDING          resolve 리스너 배열 (대기자)   reject 리스너 배열
 BLOCKED          resolve 리스너 배열            reject 리스너 배열
 RESOLVED_MODEL   미파싱 JSON 문자열             Response (파싱에 필요)
 RESOLVED_MODULE  ClientReference<T>            null
 INITIALIZED      최종 값 T                      null | 스트림 컨트롤러
 ERRORED          null                          에러 객체
 HALTED           null                          null
```

핵심은 **`value`/`reason` 두 필드가 상태마다 전혀 다른 의미로 재사용된다**는 점이다. 대기 중(`PENDING`/`BLOCKED`)에는 "이 청크가 풀리면 깨울 콜백 목록"을 담고, 모델이 도착하면(`RESOLVED_MODEL`) "아직 안 푼 JSON 문자열 + 파싱에 쓸 `Response`"를, 다 풀리면(`INITIALIZED`) "최종 값"을 담는다. 메모리를 아끼려고 같은 슬롯을 돌려쓰는 설계다(`INITIALIZED`의 `reason`에 스트림 컨트롤러를 끼워 넣는 것도 같은 맥락 — 소스 주석이 *"a bit of a hack but efficient"*라고 적어 둔다).

각 상태의 타입 정의는 모두 동일한 5개 공통 필드(`status`/`value`/`reason`/`_children`/`_debugChunk`/`_debugInfo`)와 `then` 메서드를 갖는다. `_children`·`_debugInfo`·`_debugChunk`는 각각 프로파일링·DEV 전용 부가 정보이며 이 챕터의 상태 전이 흐름과는 직교한다.

### ReactPromise: Promise를 상속한 청크 본체

청크 객체는 전부 `ReactPromise` 생성자로 만든다. 이름 그대로 **네이티브 `Promise`인 척하는 thenable**이다.

```js
function ReactPromise(status: any, value: any, reason: any) {
  this.status = status;
  this.value = value;
  this.reason = reason;
  if (enableProfilerTimer && enableComponentPerformanceTrack) {
    this._children = [];
  }
  if (__DEV__) {
    this._debugChunk = null;
    this._debugInfo = [];
  }
}
// We subclass Promise.prototype so that we get other methods like .catch
ReactPromise.prototype = Object.create(Promise.prototype) as any;
```

`ReactPromise.prototype`을 `Promise.prototype`에서 파생시키는 이유는 주석대로 `.catch`·`.finally` 같은 메서드를 공짜로 얻기 위해서다. 그래서 청크는 `throw chunk`로 Suspense에 던질 수 있고(`React`는 thenable을 보면 일시중단으로 처리한다), `await chunk`도 동작한다. 앞서 `INITIALIZED='fulfilled'`/`ERRORED='rejected'`로 맞춘 것도 이 호환성의 일부다 — 네이티브 코드가 `.status`를 들여다봐도 자연스럽게 동작한다.

직접 작성한 `then`이 청크 상태 머신의 진입점 중 하나다. 핵심만 발췌하면 다음과 같다.

```js
ReactPromise.prototype.then = function <T>(this, resolve, reject?) {
  const chunk: SomeChunk<T> = this;
  // If we have resolved content, we try to initialize it first which
  // might put us back into one of the other states.
  switch (chunk.status) {
    case RESOLVED_MODEL:
      initializeModelChunk(chunk);
      break;
    case RESOLVED_MODULE:
      initializeModuleChunk(chunk);
      break;
  }
  // The status might have changed after initialization.
  switch (chunk.status) {
    case INITIALIZED:
      if (typeof resolve === 'function') resolve(chunk.value);
      break;
    case PENDING:
    case BLOCKED:
      // resolve/reject 콜백을 value/reason 리스너 배열에 등록
      ...
      break;
    case HALTED:
      break; // 영원히 풀리지 않음 — 아무것도 안 함
    default: // ERRORED
      if (typeof reject === 'function') reject(chunk.reason);
      break;
  }
};
```

여기서 **게으른 초기화(lazy initialization)** 패턴이 드러난다. `then`이 호출되는 순간, 청크가 `RESOLVED_MODEL`/`RESOLVED_MODULE`(데이터는 왔지만 아직 안 푼 상태)이면 **그 자리에서 즉시 파싱**(`initializeModelChunk`/`initializeModuleChunk`)을 시도한다. 그 결과 상태가 `INITIALIZED`·`BLOCKED`·`ERRORED` 중 하나로 바뀌므로, switch가 두 번 등장한다(초기화 전/후). 즉 "필요할 때(누가 값을 요청할 때) 비로소 푼다."

### readChunk: 동기 읽기와 Suspense 던지기

`then`이 비동기 소비 경로라면, `readChunk`는 **동기 읽기 경로**다. `createLazyChunkWrapper`가 만드는 `lazy` 노드의 `_init`이 바로 이 함수다.

```js
function readChunk<T>(chunk: SomeChunk<T>): T {
  switch (chunk.status) {           // 1차: 도착했으면 먼저 풀어 본다
    case RESOLVED_MODEL: initializeModelChunk(chunk); break;
    case RESOLVED_MODULE: initializeModuleChunk(chunk); break;
  }
  switch (chunk.status) {           // 2차: 풀린 뒤의 상태로 분기
    case INITIALIZED:
      return chunk.value;           // 값을 동기 반환
    case PENDING:
    case BLOCKED:
    case HALTED:
      throw chunk as any as Thenable<T>;  // Suspense 로 던짐
    default:
      throw chunk.reason;           // ERRORED: 에러를 던짐
  }
}
```

`readChunk`는 청크가 풀려 있으면 값을 바로 돌려주고, 아직이면(`PENDING`/`BLOCKED`/`HALTED`) **청크 자신을 throw**한다. 청크는 thenable이므로 React는 이를 Suspense 경계로 처리해 컴포넌트를 일시중단시킨다. 에러 상태면 에러를 throw해 에러 경계로 보낸다. `then`과 `readChunk`가 게으른 초기화 switch를 똑같이 반복하는 이유는, **누가 먼저 청크를 건드리든 그 시점에 초기화가 일어나야** 하기 때문이다.

### Response 와 WeakResponse: 청크의 컨테이너

청크 하나하나는 id로 식별되고, 그 모음을 들고 있는 것이 `Response`다. 핵심 필드만 추리면 다음과 같다.

```js
type Response = {
  _bundlerConfig: ServerConsumerModuleMap,
  _chunks: Map<number, SomeChunk<any>>,   // ★ id → 청크 맵
  _stringDecoder: StringDecoder,
  _closed: boolean,
  _closedReason: mixed,
  _allowPartialStream: boolean,
  _tempRefs: void | TemporaryReferenceSet,
  _pendingChunks: number,                  // DEV-only, 미해결 청크 수
  _weakResponse: WeakResponse,             // DEV-only
  ...                                       // 그 외 다수의 DEV/프로파일링 필드
};
```

`_chunks` 맵이 Response의 심장이다. id를 키로 청크를 저장하고, 같은 id로 두 번 접근하면 같은 청크 인스턴스를 돌려준다 — 순서가 뒤섞인 스트림에서 "id `5`를 먼저 참조했다가 나중에 받는" 상황을 이 맵이 흡수한다.

그런데 `Response`는 직접 노출되지 않고 **`WeakResponse`라는 한 겹의 간접층**으로 감싸진다.

```js
type WeakResponse = {
  weak: WeakRef<Response>,
  response: null | Response, // This is null when there are no pending chunks.
};

export type {WeakResponse as Response};
```

`export type {WeakResponse as Response}` 한 줄이 의도를 말해 준다 — 모듈 바깥에서 "Response"라 부르는 타입은 사실 `WeakResponse`다. `WeakResponse`는 두 개의 참조를 동시에 들고 있다.

- `weak`: 진짜 `Response`를 가리키는 **약한 참조**(`WeakRef`). 항상 살아 있다.
- `response`: **강한 참조**. **미해결 청크가 하나라도 있을 때만** 채워지고, 전부 해소되면 `null`로 끊긴다.

이 이중 참조가 수명주기의 끝(GC)을 제어하는 장치다. 자세한 동작은 아래 흐름에서 본다. 참고로 이 간접층은 **`__DEV__` 전용**이다 — 프로덕션에서는 `unwrapWeakResponse`/`getWeakResponse`가 그냥 `Response`를 그대로 통과시키고(`return response as any`), `WeakRef`/`FinalizationRegistry`로 디버그 채널을 정리하는 비용을 지지 않는다.

### 구조도

```
 ┌─────────────────────────────────────────────────────────────────┐
 │                       WeakResponse  (바깥 핸들)                    │
 │   weak: WeakRef ──────────┐  (항상 가리킴)                        │
 │   response: ──┐           │  (pendingChunks>0 일 때만 강한 참조)  │
 └───────────────┼───────────┼───────────────────────────────────────┘
                 ▼           ▼
        ┌────────────────────────────────────────────────┐
        │                 Response                         │
        │   _chunks: Map<number, SomeChunk>                │
        │   _closed / _closedReason / _allowPartialStream  │
        │   _pendingChunks (DEV)                            │
        └───────────────┬──────────────────────────────────┘
                        │  id 로 조회/생성
        ┌───────────────┼───────────────┬───────────────┐
        ▼               ▼               ▼               ▼
   ┌─────────┐    ┌──────────────┐ ┌──────────┐   ┌──────────┐
   │ chunk 0 │    │   chunk 2    │ │  chunk 5 │   │  chunk 9 │
   │INITIAL  │    │RESOLVED_MODEL│ │ PENDING  │   │ ERRORED  │
   │IZED     │    │ (미파싱 JSON) │ │(대기자들) │   │          │
   └─────────┘    └──────────────┘ └──────────┘   └──────────┘
   각 청크 = ReactPromise 인스턴스 (status 를 바꿔 가며 변신)
```

## 동작 흐름 — 청크가 거치는 상태 머신

### 상태 전이 다이어그램

```
                         createPendingChunk
                                 │
       (스트림보다 먼저 참조됨)    ▼
                          ┌──────────────┐
            ┌─────────────│   PENDING    │── then/readChunk 시 리스너만 누적
            │  데이터 도착  └──────┬───────┘
            │  resolveModelChunk  │
            │                     │ resolveModel/Module 직접 도착(맵에 없던 id)
            ▼                     ▼
     ┌──────────────┐      ┌─────────────────┐    ┌──────────────────┐
     │ ERRORED      │      │ RESOLVED_MODEL  │    │ RESOLVED_MODULE  │
     │(triggerError │      │ (미파싱 JSON)    │    │ (ClientReference)│
     │  OnChunk)    │      └────────┬────────┘    └────────┬─────────┘
     └──────────────┘   initialize  │              initialize│
            ▲           ModelChunk   │              ModuleChunk
            │                        ▼                       │
            │                 ┌─────────────┐                │
   파싱 중 에러 ──────────────│   BLOCKED    │  파싱 중 미해결  │
            │                 │ (의존성 대기) │  참조 발견       │
            │                 └──────┬───────┘                │
            │                        │ 의존성 모두 해소         │
            │                        ▼                        │
            │                 ┌─────────────┐                 │
            └─────────────────│ INITIALIZED │◀────────────────┘
                              │ (wakeChunk) │  requireModule 성공
                              └─────────────┘

  스트림 close 후 새 id 접근 + allowPartialStream  →  HALTED (영원히 PENDING)
```

핵심 시나리오 두 가지를 따라가 보자.

### 시나리오 A — 참조가 데이터보다 먼저 온 경우 (PENDING → RESOLVED_MODEL → INITIALIZED)

가장 흔한 경로다. 어떤 모델이 아직 도착하지 않은 id `5`를 참조한다고 하자.

```
 1. 누군가 getChunk(response, 5) 호출
        └─ _chunks 에 5 없음, 스트림 안 닫힘 → createPendingChunk
           → chunk[5] = PENDING (리스너 배열 비어 있음)
           → DEV: _pendingChunks++  (0→1 이면 WeakResponse.response 에 강한 참조 연결)

 2. 소비자가 chunk.then(onResolve) 호출
        └─ 아직 PENDING → onResolve 를 chunk.value 리스너 배열에 push

 3. 스트림에서 id 5 행이 도착 → resolveModel → resolveModelChunk(response, chunk, json)
        └─ status: PENDING → RESOLVED_MODEL (value=json, reason=response)
           └─ 리스너가 이미 있으므로 initializeModelChunk 를 즉시 호출
              ├─ status → BLOCKED (재진입/순환 대비)
              ├─ parseModel(response, json) 으로 실제 값 복원
              └─ 의존성 없음 → status → INITIALIZED (value=실제 값)
           └─ wakeChunkIfInitialized → wakeChunk: 2번에서 등록한 onResolve(value) 호출
```

3번에서 `resolveModelChunk`가 곧장 `INITIALIZED`까지 가지 않고 **`RESOLVED_MODEL`을 거치는** 이유가 게으른 초기화다. 만약 그 id를 기다리는 리스너가 **아무도 없으면** 파싱조차 하지 않고 `RESOLVED_MODEL`에 머문다 — 나중에 누가 `then`/`readChunk`로 건드릴 때 비로소 푼다(불필요한 파싱 회피). 리스너가 있을 때만 즉시 `initializeModelChunk`를 호출해 깨운다.

### 시나리오 B — 파싱 중 다른 청크에 막힘 (RESOLVED_MODEL → BLOCKED → INITIALIZED)

모델을 파싱하다 보면 그 안에서 또 다른 미도착 청크를 참조할 수 있다. 이때 `BLOCKED`가 등장한다.

```
 initializeModelChunk(chunk)         // chunk: RESOLVED_MODEL
   ├─ status → BLOCKED               // 파싱 시작 전에 먼저 막아 둠 (순환 참조 대비)
   ├─ value = parseModel(...)        // 파싱 도중 미해결 참조 발견
   │     └─ initializingHandler.deps > 0  (의존성 카운터 증가)
   ├─ deps > 0  →  BLOCKED 유지하고 return  (handler.value/handler.chunk 저장)
   │
   └─ (나중에) 의존성 청크가 도착·해소되면
         fulfillReference → handler.deps 0 도달 → 막혔던 chunk 를 INITIALIZED 로 승격
```

`initializeModelChunk`가 **파싱을 시작하기 전에** 먼저 `status = BLOCKED`로 바꾸는 점이 중요하다(`cyclicChunk`라는 변수명이 의도를 드러낸다). 모델이 자기 자신을 순환 참조하면 파싱 도중 같은 청크의 `then`이 다시 호출될 수 있는데, 그때 `BLOCKED`로 보이면 무한 재귀 대신 리스너로 등록되어 나중에 해소된다. `wakeChunkIfInitialized`와 `resolveBlockedCycle`이 이 순환을 감지·해소하는 짝이며, 깊은 메커니즘은 참조 해소 챕터에서 다룬다.

### 시나리오 C — 에러와 종료 (→ ERRORED / HALTED)

스트림이 에러로 닫히면 `reportGlobalError`가 `_chunks`를 순회하며 아직 `PENDING`인 청크 전부에 `triggerErrorOnChunk`를 호출한다. 반대로, `_allowPartialStream` 모드에서 닫힌 뒤 새 id에 접근하면 `HALTED`가 된다 — 영원히 풀리지 않는(그래서 Suspense를 영구히 유지하는) 의도된 막다른 상태다(DEV 전용 개념).

## 핵심 함수

### `getChunk` — id로 청크를 가져오거나 만든다

모든 "이 id의 값이 필요해"라는 요청이 통과하는 단일 관문이다.

```js
function getChunk(response: Response, id: number): SomeChunk<any> {
  const chunks = response._chunks;
  let chunk = chunks.get(id);
  if (!chunk) {
    if (response._closed) {
      if (response._allowPartialStream) {
        // For partial streams, chunks accessed after close should be HALTED
        chunk = createPendingChunk(response);
        const haltedChunk: HaltedChunk<any> = chunk as any;
        haltedChunk.status = HALTED;
        haltedChunk.value = null;
        haltedChunk.reason = null;
      } else {
        // We have already errored the response ... this will immediately error.
        chunk = createErrorChunk(response, response._closedReason);
      }
    } else {
      chunk = createPendingChunk(response);
    }
    chunks.set(id, chunk);
  }
  return chunk;
}
```

`getChunk`는 세 갈래를 가진다. (1) 맵에 이미 있으면 그대로 반환(같은 id는 항상 같은 인스턴스 — 참조 공유의 핵심). (2) 없고 스트림이 열려 있으면 빈 `PENDING` 청크를 만들어 등록한다(데이터가 늦게 와도 이 자리에 채워진다). (3) 없는데 스트림이 이미 닫혔으면, 부분 스트림 허용 시 `HALTED`, 아니면 즉시 `ERRORED` 청크를 돌려준다 — "올 데이터가 더 없다"는 사실을 청크 상태로 못 박는다.

### `createPendingChunk` — 빈 청크 + pending 카운팅

```js
function createPendingChunk<T>(response: Response): PendingChunk<T> {
  if (__DEV__) {
    // Retain a strong reference to the Response while we wait for the result.
    if (response._pendingChunks++ === 0) {
      response._weakResponse.response = response;
      if (response._pendingInitialRender !== null) {
        clearTimeout(response._pendingInitialRender);
        response._pendingInitialRender = null;
      }
    }
  }
  return new ReactPromise(PENDING, null, null);
}
```

단순히 `PENDING` 청크 하나를 만드는 함수지만, DEV에서는 **수명주기 카운팅**을 겸한다. `_pendingChunks`가 0에서 1로 올라가는 순간(첫 미해결 청크가 생긴 순간) `WeakResponse.response`에 강한 참조를 연결한다. 반대로 `releasePendingChunk`에서 `_pendingChunks`가 0으로 떨어지면 그 강한 참조를 `null`로 끊는다. 그 결과 **"기다리는 청크가 있는 동안만 Response가 강하게 살아 있고, 다 끝나면 약한 참조만 남아 GC 대상이 된다."** 부분 스트림에서 더 받을 게 없는데도 Response가 메모리에 영원히 붙어 있는 일을 막는 장치다.

### `wakeChunk` — INITIALIZED 도달 시 대기자 깨우기

```js
function wakeChunk<T>(response, listeners, value: T, chunk): void {
  for (let i = 0; i < listeners.length; i++) {
    const listener = listeners[i];
    if (typeof listener === 'function') {
      listener(value);
    } else {
      fulfillReference(response, listener, value, chunk);
    }
  }
  if (__DEV__) {
    processChunkDebugInfo(response, chunk, value);
  }
}
```

청크가 `INITIALIZED`에 도달하면, `PENDING`/`BLOCKED` 시절 `value` 배열에 쌓아 둔 대기자들을 순회하며 최종 값을 전달한다. 대기자는 두 종류다 — 함수면(`then`으로 등록한 콜백) 그냥 `listener(value)` 호출, `InitializationReference`면(다른 청크가 이 청크에 막혀 있던 경우) `fulfillReference`로 그 막힌 청크의 의존성 카운터를 하나 줄인다. 즉 `wakeChunk`는 **하나의 청크 완료가 그것을 기다리던 다른 청크들의 완료로 전파되는** 연쇄의 한 마디다.

### `triggerErrorOnChunk` — 청크를 ERRORED로

```js
function triggerErrorOnChunk<T>(response, chunk, error: mixed): void {
  if (chunk.status !== PENDING && chunk.status !== BLOCKED) {
    // 이미 풀린 id 에 더 온 데이터 → 스트림 청크로 간주하고 컨트롤러에 에러 전달
    const streamChunk: InitializedStreamChunk<any> = chunk as any;
    const controller = streamChunk.reason;
    controller.error(error);
    return;
  }
  releasePendingChunk(response, chunk);
  const listeners = chunk.reason;     // reject 리스너 배열
  ...
  const erroredChunk: ErroredChunk<T> = chunk as any;
  erroredChunk.status = ERRORED;
  erroredChunk.reason = error;
  ...
  if (listeners !== null) {
    rejectChunk(response, listeners, error);
  }
}
```

대기 중(`PENDING`/`BLOCKED`)인 청크를 `ERRORED`로 전이시키고, `reason`에 쌓여 있던 reject 리스너들을 `rejectChunk`로 깨워 에러를 전파한다(`releasePendingChunk`로 pending 카운트도 정리). 첫 가드가 흥미롭다 — 이미 `INITIALIZED`인 청크에 또 에러가 오면, 그건 **스트림 청크**(여러 행이 같은 id로 흘러드는 ReadableStream/AsyncIterator)로 간주해 `reason`에 숨겨 둔 컨트롤러의 `error()`를 호출한다. `value`/`reason` 슬롯을 다목적으로 재사용한 설계가 여기서 다시 쓰인다.

### `initializeModelChunk` — RESOLVED_MODEL을 실제 값으로

게으른 초기화의 심장이다. 앞서 여러 번 등장한 함수의 골격을 모으면 다음과 같다.

```js
function initializeModelChunk<T>(chunk: ResolvedModelChunk<T>): void {
  const resolvedModel = chunk.value;     // 미파싱 JSON
  const response = chunk.reason;          // 파싱에 쓸 Response

  // We go to the BLOCKED state until we've fully resolved this.
  const cyclicChunk: BlockedChunk<T> = chunk as any;
  cyclicChunk.status = BLOCKED;           // ① 먼저 막는다 (순환 대비)
  cyclicChunk.value = null;
  cyclicChunk.reason = null;
  ...
  try {
    const value: T = parseModel(response, resolvedModel);  // ② 파싱
    ...
    if (initializingHandler !== null && initializingHandler.deps > 0) {
      // ③ 미해결 의존성 발견 → BLOCKED 유지하고 보류
      initializingHandler.value = value;
      initializingHandler.chunk = cyclicChunk;
      return;
    }
    const initializedChunk: InitializedChunk<T> = chunk as any;
    initializedChunk.status = INITIALIZED;  // ④ 완료
    initializedChunk.value = value;
    initializedChunk.reason = null;
  } catch (error) {
    const erroredChunk: ErroredChunk<T> = chunk as any;
    erroredChunk.status = ERRORED;          // ⑤ 파싱 실패
    erroredChunk.reason = error;
  } finally { ... }
}
```

흐름은 ①막고 → ②파싱 → 결과에 따라 ③보류(`BLOCKED` 유지)/④완료(`INITIALIZED`)/⑤실패(`ERRORED`)로 갈린다. `RESOLVED_MODEL`의 `value`(JSON)와 `reason`(Response)을 꺼내 쓴 뒤, 같은 객체의 슬롯에 파싱 결과를 덮어쓰는 **in-place 변신**이 명확히 보인다. 자매 함수 `initializeModuleChunk`는 훨씬 단순하다 — `requireModule`로 모듈을 동기 로드해 성공하면 `INITIALIZED`, 실패하면 `ERRORED`로 간다(파싱·의존성 단계가 없어 `BLOCKED`를 거치지 않는다).

### `getRoot` — Response의 진입점 (id 0)

```js
export function getRoot<T>(weakResponse: WeakResponse): Thenable<T> {
  const response = unwrapWeakResponse(weakResponse);
  const chunk = getChunk(response, 0);
  return chunk as any;
}
```

Flight 응답의 루트 모델은 항상 **id `0`** 으로 약속돼 있다. `getRoot`는 `getChunk(response, 0)`으로 0번 청크를 가져와 thenable로 반환한다. 0번 행이 아직 안 왔으면 `PENDING` 청크가 만들어지고, 소비자(`react-server-dom-webpack` 등)는 이 thenable을 `await`하거나 `use()`로 읽어 루트가 풀릴 때까지 일시중단된다. 즉 `getRoot`가 **전체 스트림 해석의 시작점**이다. `unwrapWeakResponse`는 DEV에서 `WeakRef.deref()`로 진짜 Response를 꺼내고(이미 GC됐으면 에러를 던진다), 프로덕션에선 그대로 통과시킨다.

## 설계 포인트 / 확장점

- **하나의 객체, 일곱 얼굴.** 청크는 새 객체로 교체되지 않고 같은 `ReactPromise` 인스턴스가 `status`와 `value`/`reason` 슬롯을 갈아끼우며 상태를 옮겨 다닌다(`chunk as any`로 타입만 재해석). 다른 청크가 이 청크를 한 번 참조해 두면, 그 참조는 청크가 어떤 상태로 변하든 자동으로 따라간다 — 순서 없는 스트림에서 참조 공유가 성립하는 근본 이유다.
- **게으른 초기화.** 데이터가 도착해도(`RESOLVED_MODEL`/`RESOLVED_MODULE`) 곧장 풀지 않는다. `then`·`readChunk`로 **누가 실제로 값을 요구할 때** 비로소 `initialize*Chunk`가 돈다. 기다리는 리스너가 없으면 파싱조차 미룬다(`resolveModelChunk`의 `if (resolveListeners !== null)` 가드).
- **Promise 호환 = throw 가능.** `Promise.prototype`을 상속하고 `'fulfilled'`/`'rejected'` 문자열을 맞춘 덕에, 청크는 `throw chunk`로 Suspense에 던질 수 있고 `await`·`.then`·`.catch`가 모두 동작한다. 별도 어댑터 없이 React의 일시중단 메커니즘에 직접 올라탄다.
- **WeakResponse = GC 협력 (DEV 전용).** `_pendingChunks` 카운터가 0이 되면 강한 참조를 끊어, 더 받을 게 없는 Response가 GC되게 한다. `FinalizationRegistry`로 디버그 채널까지 정리한다. 프로덕션에서는 이 간접층 전체가 사라지고 `Response`를 직접 쓴다(`unwrapWeakResponse`/`getWeakResponse`가 통과 함수).
- **HALTED는 DEV 전용 부분 스트림 개념.** 정의 주석부터 *"DEV-only. Means it never resolves even if connection closes"* 라고 적혀 있다. `_allowPartialStream`으로 닫힌 응답에서 빠진 청크를 영구 일시중단 상태로 두어, 프리렌더 결과를 끊김 없이 재개·검사할 수 있게 한다.
- **이 모듈은 fork되지 않지만 환경 설정에 의존한다.** `ReactFlightClient.js` 자체는 빌드별로 교체되는 fork가 아니다. 대신 `./ReactFlightClientConfig`(번들러/플랫폼별 — webpack·turbopack·esm·node 등)에서 `resolveClientReference`·`requireModule`·`createStringDecoder` 등을 주입받는다. 청크 상태 머신은 이 모든 빌드에서 동일하게 동작하고, "모듈을 어떻게 로드하느냐"만 config 경계 너머로 위임된다.

## 정리

Flight 클라이언트의 모든 값은 id로 식별되는 **청크**에 담기고, 청크는 `Promise`를 상속한 `ReactPromise` 인스턴스로서 `PENDING`·`BLOCKED`·`RESOLVED_MODEL`·`RESOLVED_MODULE`·`INITIALIZED`·`ERRORED`·`HALTED` 7개 상태를 같은 객체의 `status`/`value`/`reason` 슬롯을 갈아끼우며 오간다. `getChunk`가 id별 단일 인스턴스를 보장해 순서 없는 스트림의 참조 공유를 가능케 하고, `createPendingChunk`가 빈 자리를 만든다. 데이터가 도착하면 `resolveModelChunk`로 `RESOLVED_MODEL`이 되고, 누군가 값을 요구하는 순간 `initializeModelChunk`가 파싱해 — 의존성이 없으면 `INITIALIZED`, 미해결 참조가 있으면 `BLOCKED` — 상태를 정한다. 완료된 청크는 `wakeChunk`로 대기자를 깨워 연쇄 해소를 일으키고, 실패는 `triggerErrorOnChunk`가 `ERRORED`로 전파한다. 이 모든 청크를 담는 `Response`는 DEV에서 `WeakResponse`로 감싸여 미해결 청크 수에 따라 GC와 협력하며, `getRoot`(id 0)가 전체 해석의 진입점이 된다.
