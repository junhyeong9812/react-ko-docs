# 05. Flight Reply — 서버 액션 역직렬화

> React 19.3.0 (main 브랜치) 기준 · 핵심 소스 `packages/react-server/src/ReactFlightReplyServer.js`

## 무엇을 / 왜

지금까지의 챕터는 전부 **서버 → 클라이언트** 방향이었다. [02장](02-flight-엔진-요청과-태스크-루프.md)의 Flight 엔진이 Server Component를 렌더하고, [03장](03-flight-값-직렬화와-참조-체계.md)이 그 결과를 와이어 포맷 행으로 직렬화했다. 이 챕터는 **반대 방향** — 클라이언트가 Server Action을 호출할 때 브라우저가 보낸 데이터를 서버가 다시 JS 값으로 복원하는 과정을 다룬다.

구체적인 시나리오는 두 가지다.

1. **`useActionState` / `<form action={fn}>`** — 폼이 제출되면 브라우저가 `multipart/form-data`(`FormData`)를 보낸다. 서버는 거기서 "어느 Server Action을 호출할지"와 "바인딩된 인자들"을 꺼내야 한다.
2. **`fn(arg1, arg2, ...)` 직접 호출** — `'use server'` 함수를 클라이언트에서 직접 부르면, 인자 배열이 Flight 와이어 포맷 문자열(또는 `FormData`)로 직렬화돼 온다. 서버는 이걸 다시 인자 그래프로 되살린다.

이 역직렬화를 담당하는 파일이 `ReactFlightReplyServer.js`다. 이름에 **Reply**가 붙은 이유는, 클라이언트가 서버에 "답신(reply)"으로 보내는 페이로드를 푸는 쪽이기 때문이다. 흥미로운 점은 이 파일이 `react-client`의 설정(`ReactFlightClientConfig`)을 import 한다는 것이다.

```js
// The server acts as a Client of itself when resolving Server References.
// That's why we import the Client configuration from the Server.
import {
  resolveServerReference,
  preloadModule,
  requireModule,
} from 'react-client/src/ReactFlightClientConfig';
```

**서버가 서버 참조를 풀 때만큼은 스스로 "클라이언트" 역할**을 한다 — 그래서 클라이언트 측 모듈 로딩 API를 빌려 쓴다. 이 비대칭이 이 모듈을 이해하는 첫 열쇠다.

이 챕터는 역직렬화 엔진의 골격과 Server Action 진입점에 집중한다. 와이어 포맷 마커가 **어떻게 만들어지는지**(인코딩)는 [03장](03-flight-값-직렬화와-참조-체계.md), Flight 엔진 전체 생명주기는 [02장](02-flight-엔진-요청과-태스크-루프.md)을 참고하라. 여기서는 그 마커를 **어떻게 되읽는지**(디코딩)만 본다.

## 핵심 타입 / 모듈

세 파일이 한 팀으로 움직인다.

```
┌───────────────────────────────────────────────────────────────────────┐
│ ReactFlightReplyServer.js                 (역직렬화 엔진 본체, ~2000줄)  │
│   Response          역직렬화 세션 상태 (한 reply = 한 Response)         │
│   SomeChunk         행(row) 하나의 상태 머신                            │
│                     pending → blocked → resolved_model → fulfilled      │
│                                                        ↘ rejected       │
│   parseModelString  "$..." 마커 한 글자를 보고 값 종류를 분기           │
│   reviveModel       JSON.parse 결과 그래프를 재귀적으로 되살림          │
│   createResponse / resolveField / getRoot / close   (외부 진입점)       │
│   decodeAction / decodeFormState (← ReactFlightActionServer.js)         │
└───────────────────────────────────────────────────────────────────────┘
        │ uses                                  │ uses
        ▼                                        ▼
┌────────────────────────────────┐   ┌─────────────────────────────────────┐
│ ReactFlightReplyBackingFormData │   │ ReactFlightServerTemporaryReferences │
│   BackingFormData               │   │   TemporaryReferenceSet (WeakMap)    │
│   peek/advance/consume 커서      │   │   createTemporaryReference (Proxy)   │
│   네이티브 FormData.keys()의     │   │   registerTemporaryReference         │
│   Blob 삭제 버그를 우회          │   │   클라이언트 객체를 불투명 핸들로    │
└────────────────────────────────┘   └─────────────────────────────────────┘
```

### `Response` — 한 번의 역직렬화 세션

`Response`는 하나의 reply를 푸는 동안의 모든 상태를 담는 그릇이다.

```js
export type Response = {
  _bundlerConfig: ServerManifest,   // 서버 참조 ID → 실제 모듈 매핑
  _prefix: string,                  // 폼 필드 키 접두사 (액션마다 다름)
  _formData: BackingFormData,       // 들어온 모든 필드/파일의 백킹 스토어
  _chunks: Map<number, SomeChunk<any>>,  // 행 ID → 청크(상태 머신)
  _closed: boolean,
  _closedReason: mixed,
  _temporaryReferences: void | TemporaryReferenceSet,  // 불투명 참조 집합
  _rootArrayContexts: WeakMap<$ReadOnlyArray<mixed>, NestedArrayContext>,
  _arraySizeLimit: number,          // 중첩 배열 폭주 방어 한계
};
```

핵심은 `_chunks`다. 와이어 포맷의 각 "행"은 숫자 ID를 가지며, 그 ID마다 `SomeChunk` 하나가 대응한다. 서버→클라이언트 방향과 달리, 여기서 데이터는 `FormData`의 필드로 들어온다 — 그래서 `_formData`(백킹 스토어)와 `_chunks`(상태 머신)가 짝을 이룬다.

### `SomeChunk` — 행 하나의 상태 머신

각 행은 다섯 상태를 오간다. [02장](02-flight-엔진-요청과-태스크-루프.md)/클라이언트 측 `ReactFlightClient`와 같은 패턴이다.

```
 createPendingChunk
        │  (필드가 아직 안 들어옴)
        ▼
   ┌─────────┐  resolveField   ┌────────────────┐  .then()/read  ┌────────────┐
   │ pending │ ──────────────▶ │ resolved_model │ ─────────────▶ │ fulfilled  │
   └─────────┘                 │ (문자열 보유)   │                │ (JS 값)    │
        │                      └────────────────┘                └────────────┘
        │ getBackingEntry가                │ initializeModelChunk      ▲
        │ 이미 문자열을 갖고 있으면         │ 중 외부 의존 발견          │ deps==0
        └──────────────▶ resolved_model    ▼                          │
                                       ┌─────────┐  의존 해소           │
                                       │ blocked │ ────────────────────┘
                                       └─────────┘
                                            │ 에러
                                            ▼
                                       ┌──────────┐
                                       │ rejected │
                                       └──────────┘
```

- **pending** — 아직 해당 필드가 스트림으로 안 들어왔다. 리스너를 `value`/`reason` 배열에 모아 둔다.
- **resolved_model** — 원시 JSON 문자열은 받았지만 아직 파싱 전이다. `value`에 문자열을, `reason`에 `{id, [RESPONSE_SYMBOL]: response}`를 stash한다.
- **blocked** — 파싱 중 아직 안 끝난 다른 청크(Blob의 `arrayBuffer()`, 서버 모듈 로드 등)에 의존이 걸렸다. cyclic reference 보호를 위해 파싱 **전에** 미리 이 상태로 전환한다.
- **fulfilled** — 최종 JS 값. `value`가 실제 값이고, `reason`에는 배열 카운트 컨텍스트(또는 스트림 컨트롤러)가 들어간다.
- **rejected** — 에러.

`ReactPromise`는 `Promise.prototype`을 상속해 `.then`/`.catch`를 흉내내는 thenable이다. `getRoot`가 반환하는 값도 이 청크라서, 호출자는 그냥 `await` 할 수 있다.

## 동작 흐름

### 흐름 A — 인자 그래프 역직렬화 (`decodeReply`)

`react-server-dom-webpack`의 `decodeReply`가 외부 진입점이다(`packages/react-server-dom-webpack/src/server/ReactFlightDOMServerNode.js`). 문자열 본문이면 `'0'` 필드 하나짜리 `FormData`로 감싼 뒤 `Response`를 만든다.

```js
function decodeReply<T>(body, webpackMap, options) {
  if (typeof body === 'string') {
    const form = new FormData();
    form.append('0', body);   // 루트 모델은 항상 행 0
    body = form;
  }
  const response = createResponse(
    webpackMap, '', options?.temporaryReferences, body, options?.arraySizeLimit);
  const root = getRoot<T>(response);
  close(response);
  return root;
}
```

전체 그림은 이렇다.

```
 decodeReply(body, webpackMap, {temporaryReferences})
      │
      ▼
 createResponse(...)               ← _formData / _chunks 초기화
      │
      ▼
 getRoot(response) = getChunk(response, 0)
      │   필드 "0"이 _formData에 있으면 → createResolvedModelChunk
      │
      ▼
 close(response)                   ← 남은 pending 청크에 "Connection closed" 에러
      │
      ▼  (호출자가 await root)
 root.then(...)  → status가 resolved_model이면
      │
      ▼
 initializeModelChunk(chunk)
      │   1. status = BLOCKED (사이클 방어)
      │   2. rawModel = JSON.parse(chunk.value)
      │   3. reviveModel(response, {'':rawModel}, '', rawModel, '0', arrayRoot)
      │        └─ 문자열이면 parseModelString → "$..." 마커 해석
      │        └─ 배열/객체면 자식마다 재귀
      │   4. 의존(deps) 남았으면 BLOCKED 유지, 없으면 INITIALIZED
      ▼
 최종 JS 값 (인자 배열)
```

핵심은 **lazy + 동기 우선** 전략이다. `decodeReply`는 `getRoot`로 행 0 청크만 만들고 곧장 반환한다. 실제 파싱은 호출자가 그 thenable을 읽을 때(`then`) 비로소 `initializeModelChunk`로 일어난다. 그리고 의존이 전부 동기적으로 풀리면(대부분의 평범한 인자) `await` 한 번에 값이 나온다 — Promise 마이크로태스크를 거치지 않는다.

### 흐름 B — Server Action 추출 (`decodeAction`)

폼 제출은 결이 다르다. `FormData` 안에는 사용자 입력 필드와 React가 심은 `$ACTION_*` 메타 필드가 섞여 있다. `decodeAction`(`ReactFlightActionServer.js`)이 둘을 갈라낸다.

```
 POST formData = {
   username: "kim",                       ← 사용자 입력
   $ACTION_REF_1: "",                     ← "1번 행에 액션 메타가 있다"
   $ACTION_1:0: "{\"id\":\"abc#fn\",\"bound\":\"$1\"}",  ← 메타데이터
   $ACTION_1:1: "[42]",                   ← bound 인자
 }
      │
      ▼  decodeAction(body, serverManifest)
      │
      ├─ key가 $ACTION_ 으로 시작 안 함 → 새 formData에 그대로 복사
      │
      ├─ $ACTION_REF_1  →  formFieldPrefix = "$ACTION_1:"
      │     │
      │     ▼ decodeBoundActionMetaData(body, manifest, "$ACTION_1:")
      │     │   createResponse(manifest, "$ACTION_1:", ...)
      │     │   close(); getRoot()  → {id, bound} 동기 추출
      │     ▼
      │   loadServerReference(manifest, {id, bound})
      │     │   resolveServerReference → preloadModule → requireModule
      │     │   bound 인자를 fn.bind(null, ...args)
      │     ▼
      │   action: Promise<(formData) => T>
      │
      └─ 끝나면: action.then(fn => fn.bind(null, formData))
            └─ 남은 사용자 필드(formData)를 첫 인자로 바인딩
```

`$ACTION_REF_` 는 "이 액션은 bound 인자가 있고, 그 메타가 별도 행에 인코딩돼 있다"는 신호다. `$ACTION_ID_` 는 "bound 인자 없는 단순 액션"이다. `seenActions` Set으로 같은 액션이 두 번(기본 form action + 버튼 override) 들어와도 한 번만 로드한다.

마지막 `action.then(fn => fn.bind(null, formData))`가 묘미다 — `$ACTION_` 메타를 제거한 **나머지 폼 필드를 액션 함수의 첫 인자**로 묶어 준다. 그래서 Server Action의 시그니처가 `(prevState, formData)` 또는 `(formData)`로 떨어진다.

## 핵심 함수

### `createResponse` / `resolveField` — 들어오는 필드를 받아 청크를 깨운다

`createResponse`는 `Response` 객체를 초기화할 뿐이다. 실제 스트리밍 입력은 `resolveField`가 받는다.

```js
export function resolveField(response, key, value) {
  appendBackingEntry(response._formData, key, value);   // 백킹 스토어에 보존
  const prefix = response._prefix;
  if (key.startsWith(prefix)) {
    const id = +key.slice(prefix.length);
    const chunk = response._chunks.get(id);
    if (chunk) {
      // 누군가 이 행을 기다리고 있었으면 깨운다
      resolveModelChunk(response, chunk, value, id);
    }
  }
}
```

들어온 모든 필드는 일단 `appendBackingEntry`로 `BackingFormData`에 쌓는다(Blob/파일은 나중에 마커가 가리킬 때 꺼내야 하므로). 그리고 그 키가 행 ID 꼴이고 누군가 `pending`으로 기다리고 있었다면 `resolveModelChunk`로 상태를 `resolved_model`로 올린다. 즉 **백킹 스토어는 항상 보존, 청크는 필요할 때만 깨움**이라는 이중 구조다.

`Node` 빌드의 `decodeReplyFromBusboy`/`decodeReplyFromAsyncIterable`은 `multipart` 스트림을 파싱하며 필드마다 `resolveField`를, 파일마다 `resolveFileInfo`→`resolveFileChunk`→`resolveFileComplete`를 호출해 점진적으로 채운다.

### `parseModelString` — 마커 한 글자 해석기

이 함수가 역직렬화의 심장이다. 문자열이 `'$'`로 시작하면 두 번째 글자로 값 종류를 분기한다. [03장](03-flight-값-직렬화와-참조-체계.md)의 인코딩 표와 정확히 대칭이다.

```js
function parseModelString(response, obj, key, value, reference, arrayRoot) {
  if (value[0] === '$') {
    switch (value[1]) {
      case '$': return value.slice(1);        // 이스케이프된 "$..." 문자열
      case '@': /* Promise */ return getChunk(response, parseInt(value.slice(2), 16));
      case 'h': /* Server Reference */ return getOutlinedModel(..., loadServerReference);
      case 'T': /* Temporary Reference */ return createTemporaryReference(response._temporaryReferences, reference);
      case 'Q': /* Map */  return getOutlinedModel(..., createMap);
      case 'W': /* Set */  return getOutlinedModel(..., createSet);
      case 'K': /* FormData */ /* ↓ 아래 별도 설명 */
      case 'B': /* Blob */ return getBackingEntry(response._formData, prefix + id);
      case 'A': /* ArrayBuffer */ return parseTypedArray(response, value, ArrayBuffer, 1, ...);
      // ... O o U S s L l G g M m V → 각 TypedArray
      case 'D': return new Date(Date.parse(value.slice(2)));
      case 'n': return BigInt(value.slice(2));   // 길이 제한 MAX_BIGINT_DIGITS
      case 'I': return Infinity;
      case 'N': return NaN;
      case 'u': return undefined;
      case 'R': case 'r': return parseReadableStream(...);
      case 'X': case 'x': return parseAsyncIterable(...);
    }
    // 그 외 → 다른 행(row)을 가리키는 참조 ID
    return getOutlinedModel(response, value.slice(1), obj, key, arrayRoot, createModel);
  }
  return value;   // 평범한 문자열
}
```

마커가 없는 평범한 문자열은 그대로 통과한다. `'$$'`로 시작하면 사용자가 진짜로 `'$'`로 시작하는 문자열을 보낸 경우라 한 글자를 벗겨 돌려준다(이스케이프 해제). 나머지는 전부 특수 타입 — primitive(`Infinity`/`NaN`/`undefined`/`BigInt`/`Date`)부터 TypedArray, Blob, 다른 행 참조까지.

#### `case 'K'` — `FormData` 복원과 백킹 스토어 커서

가장 까다로운 케이스가 중첩 `FormData`다. 클라이언트가 `FormData` 안에 `FormData`를 넣어 보내면, 그 안쪽 항목들은 평탄화돼 접두사 키로 들어온다. 이걸 다시 모으려면 백킹 스토어를 **순서대로** 훑어야 한다.

```js
case 'K': {
  const stringId = value.slice(2);
  const anyFormPrefix = response._prefix + '_';
  const formPrefix = anyFormPrefix + stringId + '_';
  const data = new FormData();
  const backingFormData = response._formData;
  while (true) {
    const formDataKey = peekBackingEntry(backingFormData);   // 커서 위치 엿보기
    if (formDataKey === undefined) break;
    if (formDataKey.startsWith(formPrefix)) {
      // 이 FormData의 항목 → 접두사 떼고 data에 추가, 원본은 소비(삭제)
      ...
      consumeBackingEntry(backingFormData, formDataKey);
    } else if (formDataKey.startsWith(anyFormPrefix)) {
      break;   // 다른 FormData 값 구간 → 여기서 멈춤
    } else {
      advanceBackingEntryIterator(backingFormData);   // 무관한 항목 → 커서만 전진
    }
  }
  return data;
}
```

여기서 `ReactFlightReplyBackingFormData`의 존재 이유가 드러난다. 파일 헤더 주석이 설명하듯, **네이티브 `FormData.keys()`는 Blob 항목을 `delete`하면 이터레이터가 키를 건너뛰는 버그**가 있다. 그래서 `BackingFormData`는 키 배열을 한 번 떠서(`keys`) `keyPointer`로 직접 커서를 관리한다 — `peek`(엿보기) / `advance`(전진) / `consume`(삭제+전진)로 안전하게 항목을 소비한다. `'K'` 케이스가 이 커서 API의 유일한 본격 사용처다.

### `loadServerReference` — 참조를 실제 함수로

`'h'`(server reference) 마커나 `decodeAction`이 도달하는 함수다. 핵심은 **모듈 로드가 비동기일 수 있고**, **같은 참조가 페이로드에 여러 번 나올 수 있다**는 점이다.

```js
function loadServerReference(response, metaData, parentObject, key) {
  const id = metaData.id;
  // 같은 metaData로 이전에 만든 promise가 있으면 재사용 (dedup)
  const cachedPromise = metaData.$$promise;
  if (cachedPromise !== undefined) {
    if (cachedPromise.status === INITIALIZED) {
      parentObject[key] = cachedPromise.value;   // 이미 풀림 → 즉시 대입
      return cachedPromise.value;
    }
    // 아직 blocked → handler.deps++ 하고 리스너 등록
    cachedPromise.then(resolveReference.bind(...), rejectReference.bind(...));
    return null;   // placeholder
  }
  const blockedPromise = new ReactPromise(BLOCKED, null, null);
  metaData.$$promise = blockedPromise;
  const serverReference = resolveServerReference(response._bundlerConfig, id);
  let serverReferencePromise = preloadModule(serverReference);
  if (!serverReferencePromise) {
    // 동기 가용 → requireModule로 즉시 해소
    ...
    return resolvedValue;
  }
  // 비동기 → fulfill/reject 콜백에서 bound 인자를 bind 하고 캐시 promise 깨움
  serverReferencePromise.then(fulfill, reject);
  return null;
}
```

`resolveServerReference` → `preloadModule` → `requireModule`은 [03장](03-flight-값-직렬화와-참조-체계.md)에서 본 client reference 로딩과 같은 API다 — 서버가 자기 자신을 "클라이언트"로 취급하는 그 비대칭이다. `metaData.$$promise` 캐시는 같은 액션이 인자 그래프에 중복 등장할 때 모듈을 한 번만 로드하게 한다. `bound` 인자가 있으면 `fn.bind.apply(fn, [null, ...args])`로 미리 묶어 부분 적용된 함수를 만든다.

### `createTemporaryReference` — 클라이언트 객체의 불투명 핸들

`'T'` 마커는 **temporary reference**다. 클라이언트가 서버로 "이건 클라이언트 쪽 객체인데, 너는 들여다보지 말고 나중에 돌려주기만 해"라고 보내는 값이다. 대표적으로 Server Action이 JSX나 클라이언트 콜백을 인자로 받을 때 쓰인다.

```js
export function createTemporaryReference(temporaryReferences, id) {
  const reference = Object.defineProperties(
    (function () {
      throw new Error('Attempted to call a temporary Client Reference from the server ...');
    }),
    { $$typeof: {value: TEMPORARY_REFERENCE_TAG} },
  );
  const wrapper = new Proxy(reference, proxyHandlers);
  registerTemporaryReference(temporaryReferences, wrapper, id);
  return wrapper;
}
```

반환값은 `Proxy`다. 서버 코드가 이 값의 속성에 점(`.`)으로 접근하려 하면 `proxyHandlers.get`이 대부분의 키에서 에러를 던진다 — "서버에서 임시 클라이언트 참조를 들여다볼 수 없다. 클라이언트로 그대로 통과시킬 수만 있다". `$$typeof`/`then` 등 Flight 런타임이 직렬화 판단에 쓰는 몇몇 키만 예외로 허용한다. 원래 id는 `TemporaryReferenceSet`(WeakMap)에 등록돼, 나중에 이 객체를 서버→클라이언트로 되돌려 보낼 때 같은 id로 다시 인코딩된다(왕복 보존). 이 `WeakMap`은 `_temporaryReferences`로 `Response`에 들어 있어야만 `'T'` 케이스가 동작하며, 없으면 "misconfiguring the temporaryReferences options" 에러가 난다.

## 설계 포인트 / 확장점

- **서버가 자기 자신의 클라이언트** — reply 역직렬화에서 서버 참조를 풀 때 `react-client`의 `resolveServerReference`/`requireModule`을 쓴다. 모듈 로딩 추상화를 한 곳에 모으기 위한 의도된 비대칭이다. 그래서 이 파일은 `react-server` 패키지에 있으면서도 `react-client`를 import 한다.

- **동기 우선(fast path)** — `loadServerReference`·`parseTypedArray`·스트림 모두 "동기적으로 가능하면 Promise를 건너뛴다". `initializeModelChunk`도 의존이 없으면 그 자리에서 `INITIALIZED`로 끝낸다. Server Action 호출 지연을 최소화하려는 설계다. 의존이 생길 때만 `InitializationHandler.deps` 카운터로 blocked 상태를 유지하다가 `deps===0`이 되는 순간 청크를 깨운다.

- **보안 한계가 곳곳에 박혀 있다** — reply는 **신뢰할 수 없는 외부 입력**이다. 그래서 ① `__proto__` 키는 `reviveModel`에서 통째로 삭제(프로토타입 오염 방지), ② `MAX_BIGINT_DIGITS`(300)로 BigInt 파싱 CPU 폭주 차단, ③ `_arraySizeLimit`(기본 100만)과 `NestedArrayContext.fork`로 깊은 중첩 배열 폭탄 차단(`bumpArrayCount`가 한계 초과 시 throw), ④ `MAX_BOUND_ARGS`(1000)로 과도한 bound 인자 거부. 서버→클라이언트 직렬화엔 없던 방어막이다.

- **`forward reference` 금지** — `getOutlinedModel`이 아직 `pending`인 행을 만나면 "Invalid forward reference"로 던진다. reply는 의존 대상이 항상 **먼저** 등장하도록 인코딩돼 있어야 한다(클라이언트 측 RSC 스트림과 다른 제약).

- **`Backing FormData`는 버그 우회용 fork가 아니라 별도 자료구조** — 네이티브 `FormData.keys()`의 Blob 삭제 시 키 건너뜀 버그를 피하려고 키 배열 + 커서를 직접 들고 있는다. 환경별 fork(`forks/`)와는 무관한, 순수 알고리즘적 래퍼다.

- **스트림/AsyncIterable도 푼다** — `'R'`/`'r'`(`ReadableStream`), `'X'`/`'x'`(`AsyncIterable`/`Iterator`)는 클라이언트가 서버로 스트림을 흘려보낼 때 쓰인다. `parseReadableStream`/`parseAsyncIterable`이 컨트롤러를 만들고, 같은 ID로 추가 청크가 `resolveModelChunk`에 도착하면 enqueue/close 한다. 본 챕터의 주 흐름은 아니지만, reply가 단순 폼 값을 넘어 풀스트림까지 역직렬화할 수 있음을 보여준다.

## 정리

`ReactFlightReplyServer.js`는 Flight의 **클라이언트→서버** 역직렬화 엔진이다. 한 reply마다 `Response` 세션을 만들고, 들어오는 필드를 `resolveField`로 `BackingFormData`에 쌓으면서 행 ID별 `SomeChunk` 상태 머신(pending→resolved_model→blocked→fulfilled)을 깨운다. 실제 복원은 `getRoot`가 반환한 thenable을 읽을 때 `initializeModelChunk`→`reviveModel`→`parseModelString`으로 lazy하게 일어나며, `'$'` 마커 한 글자로 Promise·서버 참조·임시 참조·Map/Set·TypedArray·Blob·중첩 FormData·스트림을 분기 복원한다. Server Action 진입점인 `decodeAction`은 `$ACTION_*` 메타 필드에서 참조 id와 bound 인자를 뽑아 `loadServerReference`로 실제 함수를 로드하고, 남은 폼 필드를 첫 인자로 묶는다. 외부 입력을 다루는 만큼 `__proto__` 제거·BigInt/배열/인자 수 한계·forward reference 금지 같은 방어가 곳곳에 박혀 있는 것이 이 모듈의 성격을 말해 준다.
