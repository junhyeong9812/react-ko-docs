# 04. 서버 액션 인자 직렬화 (Reply)

> 소스: `packages/react-client/src/ReactFlightReplyClient.js` (약 1,460줄) · `packages/react-client/src/ReactFlightTemporaryReferences.js` (32줄)
> 공개 진입: `packages/react-server-dom-webpack/src/client/ReactFlightDOMClientBrowser.js`의 `encodeReply` / `createServerReference` / `createTemporaryReferenceSet`

## 1. 무엇을 / 왜

지금까지의 01·02·03장은 전부 **서버 → 클라이언트** 방향이었다. 서버가 만든 직렬화 스트림을 받아 행으로 파싱하고(02장), `$`-마커 모델을 다시 살아 있는 객체 그래프로 복원했다(03장). 이 장은 **정확히 반대 방향**, 즉 클라이언트가 서버 함수(Server Action / Server Function)를 호출할 때 그 **인자를 직렬화해 서버로 돌려보내는** 경로를 다룬다.

겉보기엔 단순하다. `myServerAction(a, b, c)`를 부르면 `a, b, c`를 네트워크로 보내면 된다. 그런데 인자는 그냥 JSON이 아니다.

- 함수가 섞여 있을 수 있다. 단, **아무 함수나가 아니라 "서버에서 받아 온 서버 참조(Server Reference)"만** 다시 서버로 보낼 수 있다. 클라이언트 클로저는 직렬화 불가다.
- `File`/`Blob`/`FormData`/`ArrayBuffer`/`TypedArray` 같은 바이너리가 들어올 수 있다. JSON으로는 표현 못 한다.
- `Promise`·`ReadableStream`·`AsyncIterator`처럼 **아직 값이 없는** 비동기 소스가 들어올 수 있다. 직렬화 시점에 값이 다 모이지 않았다.
- `Map`/`Set`/`Date`/`BigInt`/`-0`/`Infinity`처럼 JSON이 잃어버리는 타입을 보존해야 한다.
- 서버가 응답으로 돌려줄 때 다시 가리킬 수 있도록, 직렬화 불가한 값(React Element·심볼·클래스 인스턴스)을 **임시 참조(temporary reference)**로 자리만 잡아 둬야 한다.

이 모든 걸 **`react-server`의 디코더와 정확히 대칭인 와이어 포맷**으로 인코딩하는 것이 `ReactFlightReplyClient.js`의 일이다. 핵심은 두 갈래다.

```
   ┌─────────────────────────────┐        ┌──────────────────────────────┐
   │ (A) 값 그래프 → 바디 인코딩  │        │ (B) 서버 함수 핸들 만들기     │
   │  processReply / encodeReply  │        │  createServerReference 등     │
   │  → string 또는 FormData      │        │  knownServerReferences 등록   │
   └─────────────────────────────┘        └──────────────────────────────┘
```

(A)는 "인자를 어떻게 바이트로 만드나"이고, (B)는 "그 인자 안에 들어갈 수 있는 *서버 함수 참조*를 클라이언트에서 어떻게 표현·식별하나"이다. 둘은 `knownServerReferences`라는 `WeakMap`을 통해 만난다.

> 직렬화의 **반대편**(서버가 보낸 `$`-마커를 클라이언트에서 푸는 쪽)은 03장 [03-모델-역직렬화와-참조-해소.md](03-모델-역직렬화와-참조-해소.md)가, 행 단위 와이어 포맷의 전체 그림은 02장 [02-스트림-파싱-와이어포맷.md](02-스트림-파싱-와이어포맷.md)가 다룬다. 여기서는 **인코딩 규칙**에만 집중한다.

## 2. 핵심 모듈 / 타입

```
 packages/react-client/src/
 ├─ ReactFlightReplyClient.js                 ← 이 장의 본체
 │   ├─ processReply(root, prefix, tempRefs, resolve, reject)  : 인코더 진입점
 │   │   └─ (내부 클로저들)
 │   │        resolveToJSON(key, value)        : JSON.stringify replacer = 타입 디스패치
 │   │        serializeModel(model, id)        : 값을 outline 해 FormData 파트로
 │   │        serializeTypedArray / serializeReader / serializeReadableStream
 │   │        serializeAsyncIterable / serializeBinaryReader
 │   │        abort(reason)                     : 진행 중 스트림을 잘라 resolve
 │   ├─ serialize*ID(...) 마커 헬퍼            : '$' + tag + id.toString(16)
 │   ├─ knownServerReferences : WeakMap<Function, {id, originalBind, bound}>
 │   ├─ registerServerReference / registerBoundServerReference
 │   ├─ createServerReference / createBoundServerReference
 │   ├─ bind                                    : 서버 액션 인식 .bind 교체본
 │   ├─ defaultEncodeFormAction / customEncodeFormAction / encodeFormData
 │   ├─ isSignatureEqual                        : progressive enhancement용 서명 비교
 │   └─ createFakeServerFunction / parseStackLocation : DEV 소스맵·스택용
 └─ ReactFlightTemporaryReferences.js
     ├─ TemporaryReferenceSet = Map<string, Reference|symbol>
     ├─ createTemporaryReferenceSet()
     ├─ writeTemporaryReference(set, ref, obj)
     └─ readTemporaryReference(set, ref)
```

### 서버 참조 클로저 — `knownServerReferences`

직렬화를 이해하기 전에 "서버 함수란 클라이언트에서 무엇인가"를 알아야 한다. 클라이언트에는 진짜 서버 함수가 없다. 대신 **호출하면 서버로 RPC를 날리는 가짜 함수(action)**가 있고, 그 가짜 함수의 정체(서버상의 id, 바인딩된 인자)는 별도 `WeakMap`에 보관된다.

```js
type ServerReferenceClosure = {
  id: ServerReferenceId,
  originalBind: Function,
  bound: null | Thenable<Array<any>>,
};

const knownServerReferences: WeakMap<Function, ServerReferenceClosure> =
  new WeakMap();
```

- `id`: 서버 측 액션을 식별하는 ID(보통 `모듈ID#export이름`). 서버의 ServerReferenceManifest가 이걸로 실제 함수를 찾는다.
- `bound`: `.bind(null, x, y)`로 미리 채워진 인자들. **Thenable**인 이유는 바인딩 인자 자체가 비동기로 직렬화될 수 있기 때문(아래 `bind` 참조).
- `originalBind`: 이 함수의 원래 `Function.prototype.bind`(서버 액션용 `bind`로 교체되기 전 핸들).

`WeakMap`을 쓰는 이유는 명확하다. 함수 객체 자체를 키로, 클로저 메타데이터를 값으로 두면 — 함수가 GC되면 메타데이터도 같이 사라진다. 그리고 직렬화 중 "이 함수가 서버 참조인가?"를 `knownServerReferences.get(value)` 한 번으로 판정할 수 있다.

## 3. 동작 흐름

### 3.1 큰 그림 — `encodeReply` → `processReply`

앱이 부르는 건 `react-server-dom-*`이 노출한 `encodeReply`다. 그게 `processReply`를 감싼 얇은 Promise 래퍼다.

```js
// react-server-dom-webpack/src/client/ReactFlightDOMClientBrowser.js
function encodeReply(value, options) {
  return new Promise((resolve, reject) => {
    const abort = processReply(
      value,
      '',                                   // formFieldPrefix
      options?.temporaryReferences ?? undefined,
      resolve,
      reject,
    );
    if (options?.signal) { /* AbortSignal → abort(reason) 연결 */ }
  });
}
```

`processReply`는 콜백 스타일(`resolve`/`reject`)이고, 반환값은 `abort` 함수다. `AbortSignal`이 발화하면 `abort`가 호출돼 **지금까지 모인 것만으로 resolve**한다(3.4). 결과는 `string` 또는 `FormData` 둘 중 하나다.

```
 encodeReply(args, {temporaryReferences, signal})
        │
        ▼
 processReply(root='args', prefix='', tempRefs, resolve, reject)
        │  ① json = serializeModel(root, 0)   ← JSON.stringify(root, resolveToJSON)
        │       │
        │       └─ resolveToJSON 가 값마다 타입 디스패치
        │            · 평범한 값          → 그대로 / '$'-마커 문자열
        │            · Promise/Stream/File → formData 로 "승격" + pendingParts++
        ▼
   ┌─────────────── formData === null ? ───────────────┐
   │ 예 (순수 직렬화 가능)        │ 아니오 (바이너리/비동기 포함)        │
   │   resolve(json)  ← 문자열   │   formData.set(prefix+'0', json)    │
   │                             │   pendingParts===0 ? resolve(formData)│
   │                             │   아니면 비동기 완료 시 resolve       │
   └─────────────────────────────┴──────────────────────────────────────┘
```

핵심 설계: **가능한 한 순수 JSON 문자열**로 끝내되, 직렬화 도중 File·Promise·Stream 같은 게 나오면 그 즉시 `formData = new FormData()`로 **"승격"**한다. 일단 FormData가 생기면 루트 JSON은 `0` 필드에 들어가고, 비동기 파트(`pendingParts`)가 모두 채워질 때 비로소 `resolve(formData)`가 호출된다.

### 3.2 한 값을 직렬화하는 길 — `resolveToJSON`

`serializeModel`은 결국 `JSON.stringify(model, resolveToJSON)`다. `resolveToJSON`은 표준 JSON replacer로, **트리의 모든 키/값마다 호출**되면서 값 타입을 보고 분기한다. 이게 인코더의 심장이다. 분기 순서를 따라가 보자.

```
 resolveToJSON(key, value)
   value === null            → null
   typeof value === 'object'
     ├ $$typeof === ELEMENT  → temp-ref 마커 '$T' (또는 throw)
     ├ $$typeof === LAZY     → init() 후 outline ('$id') / suspend 시 재시도
     ├ value.then 함수       → Promise: '$@id', 해소되면 파트 append
     ├ (부모 참조 있으면 dedupe 등록: parentRef + ':' + key)
     ├ Array                 → 그대로 반환(재귀)
     ├ FormData              → 필드 복사 + '$Kid'
     ├ Map                   → '$Qid'   / Set → '$Wid'
     ├ ArrayBuffer/TypedArray→ Blob 파트 + '$Aid'/'$Oid'/... 
     ├ Blob                  → 파트 + '$Bid'
     ├ Iterator/Iterable     → '$iid' / 배열로 펼침
     ├ ReadableStream        → '$Rid'(텍스트)/'$rid'(바이트)
     ├ AsyncIterable         → '$Xid'(iterable)/'$xid'(iterator)
     └ plain object?         → 그대로 / 아니면 temp-ref '$T' (또는 throw)
   typeof value === 'string' → '$' 이스케이프 / Date면 '$D...'
   typeof value === 'boolean'→ 그대로
   typeof value === 'number' → 유한수 그대로 / '$-0' '$Infinity' '$NaN'
   typeof value === 'undefined' → '$undefined'
   typeof value === 'function'
     ├ 알려진 서버 참조       → '$hid' (참조 클로저를 파트로 직렬화)
     └ 아니면                 → temp-ref '$T' (또는 throw '클라 함수 불가')
   typeof value === 'symbol' → temp-ref '$T' (또는 throw)
   typeof value === 'bigint' → '$nNNN'
   그 외                     → throw 'Type ... not supported'
```

몇 가지를 코드로 확인하자. 먼저 **숫자/특수값**. JSON은 `-0`·`Infinity`·`NaN`을 잃어버리므로 마커로 보존한다.

```js
function serializeNumber(number) {
  if (Number.isFinite(number)) {
    if (number === 0 && 1 / number === -Infinity) {
      return '$-0';                 // -0 은 1/x 로만 구분 가능
    } else {
      return number;                // 보통 숫자는 그대로
    }
  } else {
    if (number === Infinity) return '$Infinity';
    else if (number === -Infinity) return '$-Infinity';
    else return '$NaN';
  }
}
```

문자열은 `$`로 시작하면 마커와 충돌하므로 **이스케이프**(`$` 한 글자 덧붙임)한다. 또 `Date`는 `JSON.stringify`가 자동으로 `toISOString()`을 부르므로, replacer가 받은 값은 이미 ISO 문자열(`...Z`로 끝남)이다. 원본이 진짜 Date인지 `parent[key]`로 되짚어 확인한 뒤 `$D` 접두사를 붙인다.

```js
if (typeof value === 'string') {
  if (value[value.length - 1] === 'Z') {
    const originalValue = parent[key];          // replacer는 가공 전 원본을 parent에서 볼 수 있다
    if (originalValue instanceof Date) {
      return serializeDateFromDateJSON(value);  // '$D' + ISO 문자열
    }
  }
  return escapeStringValue(value);              // '$'로 시작하면 '$$...'
}
```

**바이너리는 FormData 파트로 빠진다.** TypedArray는 단일바이트 `Uint8Array`로 정규화한 Blob을 만들어 별도 필드에 붙이고, 본문에는 마커 문자열만 남긴다.

```js
function serializeTypedArray(tag, typedArray) {
  const blob = new Blob([
    new Uint8Array(typedArray.buffer, typedArray.byteOffset, typedArray.byteLength),
  ]);
  const blobId = nextPartId++;
  if (formData === null) formData = new FormData();   // 여기서 "승격"
  formData.append(formFieldPrefix + blobId, blob);
  return '$' + tag + blobId.toString(16);             // 본문엔 마커만
}
```

`Int8Array`→`O`, `Uint8Array`→`o`, `Float64Array`→`g` 식으로 **타입마다 다른 태그 글자**를 쓴다. 받는 쪽(`react-server`)이 같은 태그 표로 정확한 TypedArray 생성자를 골라 복원한다. 이 태그 표가 서버 디코더와 한 글자도 어긋나면 안 되는, 두 패키지가 공유하는 와이어 포맷의 일부다.

### 3.3 비동기 값과 `pendingParts` — Promise·Stream 직렬화

직렬화 시점에 값이 없는 것들(Promise·ReadableStream·AsyncIterator·suspend한 Lazy)은 **자리(마커)만 즉시 반환**하고, 실제 값이 도착하면 그때 FormData 파트에 채워 넣는다. 이 "아직 안 끝난 파트 수"를 세는 게 `pendingParts`다.

Promise를 보자.

```js
// $FlowFixMe[method-unbinding]
if (typeof value.then === 'function') {
  ...
  if (formData === null) formData = new FormData();
  pendingParts++;                          // ① 미해소 파트 +1
  const promiseId = nextPartId++;
  const promiseReference = serializePromiseID(promiseId);  // '$@' + id
  writtenObjects.set(value, promiseReference);             // dedupe 등록
  const thenable = value;
  thenable.then(
    partValue => {
      ...
      partJSON = serializeModel(partValue, promiseId);     // 해소값을 다시 직렬화
      data.append(formFieldPrefix + promiseId, partJSON);  // ② 파트 채움
      pendingParts--;
      if (pendingParts === 0) resolve(data);               // ③ 마지막이면 완료
    },
    reject,
  );
  return promiseReference;                 // 본문엔 '$@id' 만 즉시 반환
}
```

흐름은 항상 같다. ① `pendingParts++` 하고 마커를 즉시 돌려준다 → ② 비동기 완료 콜백에서 파트를 `append` 한다 → ③ `pendingParts`가 0이 되면 `resolve(formData)`. 모든 비동기 직렬화기(`serializeReader`·`serializeAsyncIterable`·`serializeBinaryReader`·Lazy의 suspend 재시도)가 이 규약을 공유한다. `processReply` 본문 끝에서 `pendingParts === 0`을 먼저 검사해, 동기적으로 다 끝난 경우엔 즉시 resolve하고, 아니면 마지막 콜백이 resolve를 책임지게 한다.

```
 시간 ──────────────────────────────────────────────▶
 pendingParts:  0 ─┬─ 1 ─┬─ 2 ────── 1 ────── 0
                   │     │             │        └ resolve(formData)  ← 마지막 파트
        Promise 발견┘     │             └ Stream done
                  Stream 발견
 본문 JSON: { "p": "$@1", "s": "$R2" }   ← 마커만, 값은 별도 필드로 흐름
 FormData:  0 → 본문 / 1 → promise 값 / 2 → 스트림 청크들 + 'C'(close)
```

스트림은 청크가 올 때마다 같은 `streamId` 필드에 **여러 번 append**하고, 끝나면 `'C'`(close 신호)를 마지막으로 붙인다. `ReadableStream`은 BYOB(바이트) 여부를 `getReader({mode:'byob'})` 시도로 감지해 텍스트(`$R`)·바이너리(`$r`) 경로로 가른다.

### 3.4 중단 — `abort`

`AbortSignal`이 발화하면 `processReply`가 돌려준 `abort`가 불린다.

```js
function abort(reason) {
  if (pendingParts > 0) {
    pendingParts = 0;             // 이후 콜백이 또 resolve하지 못하게 잠금
    if (formData === null) resolve(json);
    else resolve(formData);       // 지금까지 모인 것 + 구멍(hole) 그대로 resolve
  }
}
```

미완성 파트가 있어도 버리지 않고 **있는 것만으로 resolve**한다. 빠진 필드는 서버에서 스트림이 닫힐 때 에러로 처리된다. "취소 = 즉시 실패"가 아니라 "취소 = 지금까지를 보내고 나머지는 서버가 알아서 에러" 라는 점이 특징이다.

### 3.5 outline 과 dedupe — `serializeModel` / `writtenObjects`

`serializeModel(model, id)`은 한 값을 **독립 파트로 떼어내(outline)** 직렬화한다. Map·Set·Iterator·Lazy처럼 본문에 그대로 펼치기 곤란한 것들이 이걸 거쳐 `$id` 참조로 바뀐다.

```js
function serializeModel(model, id) {
  if (typeof model === 'object' && model !== null) {
    const reference = serializeByValueID(id);   // '$' + id(16진)
    writtenObjects.set(model, reference);        // 이 객체 = 이 참조 (dedupe 등록)
    if (temporaryReferences !== undefined) {
      writeTemporaryReference(temporaryReferences, reference, model);
    }
  }
  modelRoot = model;
  return JSON.stringify(model, resolveToJSON);
}
```

`writtenObjects`는 `WeakMap<객체, 참조문자열>`이다. 같은 객체가 그래프에 두 번 나오면(공유·순환), 두 번째부터는 다시 직렬화하지 않고 **이미 부여된 참조 문자열을 반환**한다(`existingReference`). 이게 순환 참조를 끊고 중복을 압축하는 장치다. 더해, 부모가 참조를 가지면 자식은 `부모참조 + ':' + key` 형태의 **경로 참조**로 dedupe 등록되어, 서버가 응답에서 이 슬롯을 되가리킬 수 있게 된다.

## 4. 핵심 함수

### 4.1 `processReply` — 인코더 오케스트레이터

`root`(인자 배열 등)를 받아 내부에 `formData`·`pendingParts`·`writtenObjects`·`nextPartId`를 클로저로 두고, 위의 모든 직렬화기를 조립한다. 마지막 결정 로직이 본질이다.

```js
const json = serializeModel(root, 0);
if (formData === null) {
  resolve(json);                       // 바이너리/비동기 전혀 없음 → 순수 문자열
} else {
  formData.set(formFieldPrefix + '0', json);   // 루트는 '0' 필드
  if (pendingParts === 0) resolve(formData);   // 비동기 파트 없음 → 즉시
  // 아니면: 마지막 비동기 콜백이 resolve(formData) 호출
}
```

"문자열로 끝낼 수 있으면 문자열, 못 하면 FormData" — 이 두 갈래가 `encodeReply`의 반환 타입(`string | FormData`)을 만든다. 단순 폼은 가볍게 가고, 리치 인자는 멀티파트로 스트리밍한다.

### 4.2 `resolveToJSON` — 타입 디스패치 (replacer)

3.2에서 본 거대한 분기 그 자체다. 짚을 두 가지.

**(a) React Element·심볼·클래스 인스턴스는 temp-ref가 없으면 던진다.** 클라이언트는 이런 값을 서버에서 의미 있게 복원할 방법이 없다. 단, 임시 참조 세트가 주어졌으면 "값은 못 보내지만 자리는 잡아 둔다"로 처리한다.

```js
case REACT_ELEMENT_TYPE: {
  if (temporaryReferences !== undefined && key.indexOf(':') === -1) {
    const parentReference = writtenObjects.get(parent);
    if (parentReference !== undefined) {
      const reference = parentReference + ':' + key;
      writeTemporaryReference(temporaryReferences, reference, value);
      return serializeTemporaryReferenceMarker();   // '$T'
    }
  }
  ...
  throw new Error(
    'React Element cannot be passed to Server Functions from the Client without a ' +
      'temporary reference set. Pass a TemporaryReferenceSet to the options.' + ...,
  );
}
```

**(b) 함수는 "알려진 서버 참조"만 통과**한다. 클라이언트 클로저를 서버로 보내는 건 원천 차단된다.

```js
if (typeof value === 'function') {
  const referenceClosure = knownServerReferences.get(value);
  if (referenceClosure !== undefined) {
    const {id, bound} = referenceClosure;
    const referenceClosureJSON = JSON.stringify({id, bound}, resolveToJSON);
    if (formData === null) formData = new FormData();
    const refId = nextPartId++;
    formData.set(formFieldPrefix + refId, referenceClosureJSON);
    return serializeServerReferenceID(refId);     // '$h' + id
  }
  // temp-ref 가 있으면 '$T', 없으면:
  throw new Error(
    'Client Functions cannot be passed directly to Server Functions. ' +
      'Only Functions passed from the Server can be passed back again.',
  );
}
```

여기서 `{id, bound}`를 **다시 `resolveToJSON`으로 재귀 직렬화**하는 점이 묘미다. `bound`(바인딩된 인자들)도 임의의 리치 값일 수 있으니, 같은 인코더를 한 번 더 태운다.

### 4.3 서버 참조 핸들 만들기 — `createServerReference` / `createBoundServerReference`

이쪽이 (B) 갈래다. 번들러가 클라이언트 코드에 "서버 액션 import"를 심으면, 그것이 런타임에 `createServerReference(id, callServer, ...)` 호출로 바뀐다. 반환값은 **호출하면 `callServer(id, args)`로 RPC를 날리는 함수**다.

```js
export function createServerReference(id, callServer, encodeFormAction, findSourceMapURL, functionName) {
  let action = function () {
    const args = Array.prototype.slice.call(arguments);
    return callServer(id, args);          // 호출 = 서버로 RPC
  };
  if (__DEV__) { /* 스택에서 위치 추출 → createFakeServerFunction 으로 소스맵 부여 */ }
  registerBoundServerReference(action, id, null, encodeFormAction);  // knownServerReferences 등록
  return action;
}
```

`createBoundServerReference`는 서버가 응답으로 돌려준 "이미 일부 인자가 바인딩된" 액션을 복원할 때 쓰며(`metaData.bound`가 Thenable), 바인딩이 해소되면 `boundArgs.concat(args)`로 합쳐 호출한다. 두 함수 모두 마지막에 `registerBoundServerReference`로 `knownServerReferences`에 자기 자신을 등록한다 — 그래야 4.2에서 "알려진 서버 참조"로 인식돼 다시 서버로 보낼 수 있다.

### 4.4 `registerBoundServerReference` 와 `bind`

등록의 본체다. `usedWithSSR` fork 분기가 핵심이다.

```js
export function registerBoundServerReference(reference, id, bound, encodeFormAction) {
  if (knownServerReferences.has(reference)) return;     // 중복 등록 방지
  knownServerReferences.set(reference, {
    id, originalBind: reference.bind, bound,
  });
  if (usedWithSSR) {                                     // ← fork 상수
    const $$FORM_ACTION = encodeFormAction === undefined
      ? defaultEncodeFormAction
      : function (identifierPrefix) { return customEncodeFormAction(this, identifierPrefix, encodeFormAction); };
    Object.defineProperties(reference, {
      $$FORM_ACTION: {value: $$FORM_ACTION},
      $$IS_SIGNATURE_EQUAL: {value: isSignatureEqual},
      bind: {value: bind},                              // .bind 를 서버 액션용으로 교체
    });
  }
}
```

브라우저 전용 빌드(`usedWithSSR = false`)에서는 `$$FORM_ACTION`·`$$IS_SIGNATURE_EQUAL`·커스텀 `bind`를 **달지 않는다**. 이들은 JS 없이도 `<form action={serverAction}>`이 동작하는 **progressive enhancement(점진적 향상)**용이라 SSR 빌드에서만 의미가 있기 때문이다(아래 5장). 코드 크기를 아끼려는 fork 분기다.

교체된 `bind`는 서버 액션의 의미를 보존한다. 평범한 `Function.prototype.bind`는 새 함수를 만들 뿐 `knownServerReferences`엔 없으니 서버로 못 보낸다. 그래서 이 `bind`는 바인딩 인자를 `bound` Thenable에 누적해 **새 함수도 서버 참조로 등록**한다.

```js
function bind(this: Function) {
  const referenceClosure = knownServerReferences.get(this);
  if (!referenceClosure) return FunctionBind.apply(this, arguments);  // 서버 참조 아님 → 표준 bind
  const newFn = referenceClosure.originalBind.apply(this, arguments);
  const args = ArraySlice.call(arguments, 1);
  let boundPromise = referenceClosure.bound !== null
    ? Promise.resolve(referenceClosure.bound).then(b => b.concat(args))  // 기존 + 새 인자
    : Promise.resolve(args);
  knownServerReferences.set(newFn, {id: referenceClosure.id, originalBind: newFn.bind, bound: boundPromise});
  ... // usedWithSSR이면 newFn에도 $$FORM_ACTION 등 복사
  return newFn;
}
```

## 5. 설계 포인트 / 확장점

### 5.1 임시 참조 세트 (Temporary References)

`ReactFlightTemporaryReferences.js`는 32줄짜리 작은 모듈인데, 역할이 크다. 직렬화 **불가능한** 값(React Element·심볼·클래스 인스턴스·클라이언트 함수)을 서버로 보낼 때, 값 대신 **"이 슬롯"이라는 자리표(`$T` 마커)**만 보내고, 실제 객체는 클라이언트의 `Map`에 보관한다.

```js
export opaque type TemporaryReferenceSet = Map<string, Reference | symbol>;
export function createTemporaryReferenceSet() { return new Map(); }
export function writeTemporaryReference(set, reference, object) { set.set(reference, object); }
export function readTemporaryReference(set, reference) { return set.get(reference); }
```

키는 `serializeModel`/`resolveToJSON`이 만든 **경로 참조 문자열**(예: `$2:foo:bar`)이다. 시나리오는 이렇다.

```
 ① 클라이언트: encodeReply(args, {temporaryReferences: set})
      args 안의 <MyComponent/> Element → 직렬화 불가
      → set.set("$1:child", element); 본문엔 '$T' 만
 ② 서버: 액션 실행. '$T' 슬롯은 "불투명한 임시 참조"로 받음(값 모름)
 ③ 서버: 응답에서 그 임시 참조를 그대로 되돌려보냄 ("$1:child")
 ④ 클라이언트(03장 디코더): readTemporaryReference(set, "$1:child")
      → 원래 element 객체를 그대로 복원 (왕복 후 동일성 유지)
```

즉 임시 참조는 "**클라이언트만 아는 값을 서버를 한 바퀴 돌려도 잃지 않게** 하는 토큰"이다. 같은 `set`이 인코딩(write)과 디코딩(read) 양쪽에서 쓰여야 하므로, 앱은 한 요청 동안 동일한 `TemporaryReferenceSet`을 `encodeReply`와 `createFromFetch` 양쪽에 넘긴다. read 쪽 사용은 03장에서 다룬다.

### 5.2 fork — `usedWithSSR` 와 form action

`usedWithSSR`은 `react-client/src/forks/ReactFlightClientConfig.*` 에서 빌드 타깃마다 주입되는 상수다.

```
 dom-browser*.js        → usedWithSSR = false   (브라우저 전용: form action 미설치)
 dom-browser-parcel/fb  → false
 dom-node*/edge*/legacy → usedWithSSR = true    (SSR: $$FORM_ACTION 등 설치)
 custom                 → true
```

`true`인 빌드에서만 서버 참조에 `$$FORM_ACTION`이 붙고, 그게 `defaultEncodeFormAction`을 통해 `<form action={action}>`을 **JS 비활성 환경에서도 동작하는 multipart POST**로 인코딩한다.

```js
function defaultEncodeFormAction(identifierPrefix) {
  const referenceClosure = knownServerReferences.get(this);
  ...
  if (boundPromise !== null) {            // 바인딩 인자 있음 → FormData 로 직렬화
    let thenable = boundCache.get(referenceClosure) ?? encodeFormData({id, bound});
    if (thenable.status === 'rejected') throw thenable.reason;
    else if (thenable.status !== 'fulfilled') throw thenable;   // suspend (렌더 중에만 호출 가정)
    // 모든 필드에 '$ACTION_<prefix>:' 접두사 부여
    name = '$ACTION_REF_' + identifierPrefix;
  } else {
    name = '$ACTION_ID_' + referenceClosure.id;   // 인자 없으면 ID만
  }
  return {name, method: 'POST', encType: 'multipart/form-data', data};
}
```

`encodeFormData`는 `processReply`를 **동기 완료 가정**으로 한 번 더 감싼 것이고, 결과 Thenable에 `status`/`value`를 직접 박아 React가 렌더 중 suspend로 다룰 수 있게 한다. `isSignatureEqual`은 hydration 시 서버가 그린 form과 클라이언트 액션이 같은지(같은 `id` + 같은 바인딩 인자 개수)를 비교해 progressive enhancement 일관성을 확인한다.

### 5.3 DEV 전용 — 가짜 서버 함수와 소스맵

`createFakeServerFunction`/`parseStackLocation`은 직렬화와 무관한 DX 장치다. DEV에서 `createServerReference`는 `eval`로 **이름·파일·라인이 원본 서버 위치로 소스맵된 가짜 함수**를 만들어, DevTools 스택 트레이스에 서버 액션이 그럴듯하게 보이도록 한다. `eval` 미지원 환경에서는 조용히 원래 함수로 폴백한다. `processReply` 진입 시 `checkEvalAvailabilityOnceDev()`로 eval 가능 여부를 미리 경고하는 것도 같은 맥락(이 동작은 컴포넌트 스택 재구성용). 자세한 디버그·관측 인프라는 05장 [05-config-fork-경계와-디버그-관측.md](05-config-fork-경계와-디버그-관측.md)로 넘긴다.

## 6. 정리

`ReactFlightReplyClient.js`는 Flight의 **클라이언트→서버 인코더**다. `processReply`가 인자 그래프를 순회하며, `resolveToJSON`이라는 `JSON.stringify` replacer 하나로 모든 타입을 분기한다. 순수 JSON으로 끝낼 수 있으면 **문자열**로, File·Promise·Stream·Map/Set·TypedArray가 섞이면 **FormData로 "승격"**해 본문엔 `$`-마커만 남기고 실제 값은 별도 필드로 흘려보낸다. 비동기 값은 `pendingParts` 카운터로 추적해 마지막 파트가 채워질 때 resolve하고, `writtenObjects` `WeakMap`으로 순환·중복을 압축한다. 함수는 `knownServerReferences`에 등록된 **서버 참조만** 다시 서버로 보낼 수 있으며(`createServerReference`/교체된 `bind`가 그 등록을 담당), 직렬화 불가한 값은 `TemporaryReferenceSet`에 자리표로 보관해 서버 왕복 후에도 클라이언트 객체 동일성을 보존한다. `usedWithSSR` fork가 `true`인 SSR 빌드에서만 `$$FORM_ACTION`·`isSignatureEqual`이 설치돼 form action progressive enhancement를 지원한다. 이 인코더의 출력은 02·03장 디코더의 입력 포맷과 정확히 대칭이다.
