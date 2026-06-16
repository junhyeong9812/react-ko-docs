# 03. Flight 값 직렬화와 참조 체계

> React 19.3.0 (main 브랜치) 기준 · 핵심 소스 `packages/react-server/src/ReactFlightServer.js`

## 무엇을 / 왜

[2장](02-flight-엔진-요청과-태스크-루프.md)에서 Flight 서버가 `Task`를 큐에 쌓고 `performWork → retryTask`로 작업을 진행하는 골격을 봤다. 그런데 `retryTask`가 컴포넌트를 호출해 얻은 반환값은 결국 **JavaScript 값 그래프**다 — 객체·배열·문자열뿐 아니라 React Element, Promise, client/server reference, `Map`/`Set`, typed array, `Date`, `BigInt`까지 섞여 있다. 이 챕터는 그 임의의 값 그래프를 **클라이언트가 다시 조립할 수 있는 텍스트 행(row) 스트림**으로 바꾸는 직렬화 계층을 다룬다.

핵심 질문은 세 가지다.

1. `JSON.stringify`로는 표현할 수 없는 값(`undefined`·`Infinity`·Promise·Element)을 어떻게 인코딩하는가?
2. 같은 객체가 트리에 여러 번 등장하거나 너무 클 때, 어떻게 한 번만 보내고 나머지는 **참조(reference)**로 가리키는가?
3. 직렬화 결과가 실제 바이트 스트림의 **행(row)**으로 어떻게 떨어지는가?

이 세 질문의 답이 Flight 와이어 포맷의 본질이다. 중심에는 단 하나의 거대한 디스패치 함수 `renderModelDestructive`가 있다. 이 함수가 값의 타입을 보고 "직접 JSON으로 둘지 / `$` 마커 문자열로 바꿀지 / 별도 행으로 분리(outline)할지"를 결정한다.

> 반대 방향(클라이언트 → 서버, Server Actions 인자를 다시 JS 값으로 복원)은 [5장](05-flight-reply-서버-액션-역직렬화.md)에서 다룬다. 디버그 채널(`$Y` 등 dev 전용 직렬화)은 [4장](04-flight-디버그-정보와-비동기-시퀀스-추적.md)으로 넘긴다.

## 핵심 모듈 / 함수

직렬화는 한 파일(`ReactFlightServer.js`) 안에서 세 층으로 나뉜다.

```
┌──────────────────────────────────────────────────────────────────────┐
│  ① 재귀 walk 계층 — 값 그래프를 깊이 우선으로 훑는다                    │
│     resolveModel(req, task, parent, key, value)                        │
│       └ renderModel(...)            ← 키 길이 누적 + try/catch(suspend) │
│            └ renderModelDestructive(...)  ★ 타입 디스패치의 심장        │
├──────────────────────────────────────────────────────────────────────┤
│  ② 값 → 마커 문자열 계층 — JSON으로 못 담는 값을 "$..." 문자열로        │
│     serializeByValueID / serializeLazyID / serializePromiseID          │
│     serializeNumber / serializeUndefined / serializeBigInt / ...       │
│     serializeClientReference / serializeServerReference / ...          │
├──────────────────────────────────────────────────────────────────────┤
│  ③ 행(row) 쓰기 계층 — 완성된 JSON·바이너리를 와이어 포맷 행으로        │
│     emitModelChunk   "id:json\n"                                       │
│     emitImportChunk  "id:I[meta]\n"                                    │
│     emitTypedArrayChunk / emitTextChunk  (헤더 + 바이너리, atomic 쌍)  │
└──────────────────────────────────────────────────────────────────────┘
```

이 세 층의 협력이 한 문장으로 요약된다: **`renderModelDestructive`가 값을 훑으며 "JSON에 그대로 담을 수 있는 것"과 "마커 문자열로 치환할 것"을 가르고, 후자 중 큰 값은 별도 행으로 분리(outline)해 그 행의 `id`를 `$`+hex 참조로 가리킨다. 마지막에 남은 그래프를 `JSON.stringify`해 한 행으로 쓴다.**

### 와이어 포맷: 행(row)의 모양

Flight 스트림은 **개행(`\n`)으로 구분된 행의 나열**이다. 각 행은 16진수 ID로 시작한다.

```
0:{"name":"App","children":"$1"}      ← 모델 행: id 0, JSON 본문
1:I["./Button.js","Button"]           ← import 행(I): client reference 메타데이터
2:"$D2024-01-01T00:00:00.000Z"        ← 모델 행: Date 값
```

`emitModelChunk`이 이 행을 만든다.

```js
function emitModelChunk(request: Request, id: number, json: string): void {
  const row = id.toString(16) + ':' + json + '\n';
  const processedChunk = stringToChunk(row);
  request.completedRegularChunks.push(processedChunk);
}
```

`id.toString(16) + ':' + json + '\n'` — **16진수 ID, 콜론, JSON, 개행**. 이게 가장 흔한 "모델 행"이다. 콜론 바로 뒤에 한 글자 **태그**가 붙으면 특수 행이다(`I`=import, `T`=text, typed array는 타입별 태그 등). 태그가 없으면 순수 모델 행이다. `serializeRowHeader`가 `id:tag` 헤더를 만드는 공용 헬퍼다.

```js
function serializeRowHeader(tag: string, id: number) {
  return id.toString(16) + ':' + tag;
}
```

## 동작 흐름 — 값 하나가 행이 되기까지

대표 시나리오: `retryTask`가 어떤 `Task`의 모델(`task.model`)을 직렬화한다. 모델은 `{title: 'Hi', when: new Date(...), body: <Button/>}` 같은 객체라고 하자.

```
 retryTask(request, task)
   │  modelRoot = task.model         ← "지금 이 행이 루트다" 표시(순환 대비)
   ▼
 renderModelDestructive(req, task, emptyRoot, '', task.model)
   │  task.model = value
   │  객체이므로 → 프로퍼티별로 재귀하지 않고, 우선 자기 자신을 분류
   │  (plain object로 판정되면 value를 그대로 반환)
   ▼  반환값 resolvedModel (여전히 객체 — 내부에 Date·Element 남아 있음)
 emitChunk(request, task, resolvedModel)
   │  string·ArrayBuffer·typed array면 → 전용 바이너리 행으로 직행
   │  그 외(일반 객체)면 ↓
   ▼
 resolveModel(req, task, {'': value}, '', value)
   │  ┌────────────────────────────────────────────────┐
   │  │ renderModel → renderModelDestructive 로 값 변환  │
   │  │ 결과가 객체/배열이면 프로퍼티마다 resolveModel    │
   │  │ 재귀 (깊이 우선)                                  │
   │  │   title: 'Hi'        → "Hi"  (그대로)            │
   │  │   when:  Date(...)   → "$D2024-..." (마커 문자열)│
   │  │   body:  <Button/>   → "$L3"  (lazy 참조; Button │
   │  │            은 import 행 3으로 분리됨)             │
   │  └────────────────────────────────────────────────┘
   ▼  순수 JSON 값 그래프 (문자열·숫자·배열·plain object 만 남음)
 stringify(resolvedModel)
   ▼
 emitModelChunk(request, id, json)   → "0:{...}\n" 을 큐에 push
```

여기서 두 가지를 짚어야 한다.

- **`renderModelDestructive`는 "한 값"을 분류하지, 트리 전체를 재귀하지 않는다.** plain object로 판명되면 값을 *그대로* 반환한다. 트리를 깊이 우선으로 내려가며 각 프로퍼티를 다시 직렬화하는 재귀는 **`resolveModel`**이 담당한다(`emitChunk` 안에서 호출). 즉 "분류"와 "순회"가 분리돼 있다.
- **JSON으로 두 번 인코딩하지 않으려고 순서를 비틀었다.** 주석이 명시하듯, 모델 트리를 먼저 순수 JS로 해소(`resolveModel`)한 뒤 마지막에 한 번만 `stringify`한다. `JSON.stringify`의 replacer 콜백을 쓰면 C++↔JS 경계를 값마다 넘나들어 느리기 때문이다.

```js
  // For anything else we need to try to serialize it using JSON.
  // We resolve the model tree first in pure JS to avoid the C++->JS boundary
  // overhead of JSON.stringify's replacer callback.
  const resolvedModel = resolveModel(request, task, {'': value}, '', value);
  // $FlowFixMe[incompatible-type] stringify can return null for undefined but we never do
  const json: string = stringify(resolvedModel);
  emitModelChunk(request, task.id, json);
```

## 핵심 함수

### `renderModelDestructive` — 타입 디스패치의 심장

이 함수가 직렬화 계층 전체의 중심이다. 들어온 `value`의 타입을 위에서 아래로 검사하며, 처음 맞는 분기에서 "JSON에 담을 값" 또는 "`$` 마커 문자열"을 반환한다. 골격만 추리면 이렇다.

```js
function renderModelDestructive(request, task, parent, parentPropertyName, value): ReactJSONValue {
  task.model = value;                       // 현재 직렬화 중인 모델 기록

  if (value === REACT_ELEMENT_TYPE) return '$';   // 아주 흔한 심볼은 특례
  if (value === null) return null;

  if (typeof value === 'object') {
    switch (value.$$typeof) {
      case REACT_ELEMENT_TYPE: { /* Server Component를 호출/렌더 */ }
      case REACT_LAZY_TYPE:    { /* resolve 후 다시 renderModelDestructive */ }
      ...
    }
    if (isClientReference(value)) return serializeClientReference(...);
    if (typeof value.then === 'function') { /* Promise → $@id */ }
    if (isArray(value))         return renderFragment(request, task, value);
    if (value instanceof Map)   return serializeMap(request, value);   // $Q
    if (value instanceof Set)   return serializeSet(request, value);   // $W
    if (value instanceof Date)  return serializeDate(value);           // $D
    if (value instanceof Uint8Array) return serializeTypedArray(request, 'o', value);
    ...                                       // typed array / Blob / iterator / ReadableStream
    return value;                             // plain object → 그대로 (resolveModel이 재귀)
  }

  if (typeof value === 'string')   { ... return escapeStringValue(value); }
  if (typeof value === 'boolean')  return value;
  if (typeof value === 'number')   return serializeNumber(value);
  if (typeof value === 'undefined')return serializeUndefined();        // $undefined
  if (typeof value === 'function') { /* client/server/temporary reference 또는 throw */ }
  if (typeof value === 'symbol')   { /* Symbol.for 만 허용 → $id */ }
  if (typeof value === 'bigint')   return serializeBigInt(value);      // $n
  throw new Error(`Type ${typeof value} is not supported ...`);
}
```

분기 순서 자체가 설계다.

- **`value === REACT_ELEMENT_TYPE` 특례가 맨 위**다. Element를 배열로 펼치면 `[$$typeof, type, key, props, owner]`가 되는데, 그 첫 원소가 매번 등장한다. 그래서 이 심볼만 `'$'` 한 글자로 인코딩한다(클라이언트는 배열 첫 칸의 `'$'`를 보고 "이 배열은 Element다"라고 안다).
- **`$$typeof` switch가 객체 분기의 첫 단계**다. React Element면 그 자리에서 Server Component를 호출해 렌더하고(2장의 `renderElement`), 반환값을 다시 직렬화한다. Lazy면 `init()`으로 해소한 뒤 같은 함수를 재귀 호출한다.
- **plain object는 마지막에 `return value`**로 끝난다. 프로토타입이 `Object.prototype`(또는 null-proto의 단순 객체)인지 검증한 뒤, 변환 없이 그대로 돌려준다. 클래스 인스턴스·메서드 있는 객체·심볼 프로퍼티는 여기서 dev 경고 또는 에러가 난다 — "plain object만 클라이언트로 넘길 수 있다"는 RSC의 핵심 제약이 이 검증에 박혀 있다.
- **함수는 원칙적으로 금지**다. client reference(`"use client"`)·server reference(`"use server"`)·temporary reference로 등록된 함수만 통과하고, 그 외 함수는 `'Functions cannot be passed directly to Client Components...'`로 throw한다. `on[A-Z]`로 시작하는 prop(이벤트 핸들러)에는 더 친절한 전용 에러를 준다.

이름에 "Destructive"가 붙은 이유는 `task.model = value`로 **현재 태스크의 모델을 덮어쓰기** 때문이다. 직렬화 도중 무언가 suspend하면, `renderModel`의 `catch`가 이 `task.model`을 보고 "지금 어디까지 갔는지"를 복구해 같은 태스크로 재시도한다(새 태스크를 만들지 않는다).

### `$` 마커 — 참조와 특수값의 인코딩 규약

`JSON.stringify`가 표현 못 하는 모든 것은 **`$`로 시작하는 문자열**로 바뀐다. 클라이언트 파서는 문자열의 첫 글자가 `$`면 "이건 평범한 문자열이 아니라 마커"라고 해석한다. 마커 생성 함수들이 규약의 단일 출처다.

```js
function serializeByValueID(id: number): string {        // $f3   — id번 행의 값을 그대로
  return '$' + id.toString(16);
}
function serializeLazyID(id: number): string {           // $Lf3  — id번 행을 lazy로(suspend 가능)
  return '$L' + id.toString(16);
}
function serializePromiseID(id: number): string {        // $@f3  — id번 행이 Promise 결과
  return '$@' + id.toString(16);
}
function serializeServerReferenceID(id: number): string {// $hf3  — 서버 액션 참조
  return '$h' + id.toString(16);
}
function serializeNumber(number: number): string | number {
  if (Number.isFinite(number)) {
    if (number === 0 && 1 / number === -Infinity) return '$-0';   // 음의 0 보존
    else return number;                                           // 평범한 수는 그대로(문자열 X)
  } else {
    if (number === Infinity)       return '$Infinity';
    else if (number === -Infinity) return '$-Infinity';
    else                           return '$NaN';
  }
}
```

규약을 정리하면 이렇다 (모두 `ReactFlightServer.js`의 `serialize*` 함수가 출처):

```
 마커        의미                       만든 함수
 ──────────  ─────────────────────────  ─────────────────────────────
 $           REACT_ELEMENT_TYPE 심볼     (renderModelDestructive 특례)
 $<hex>      id번 행의 값 (by-value)     serializeByValueID
 $L<hex>     id번 행을 lazy 참조         serializeLazyID
 $@<hex>     id번 행 = Promise           serializePromiseID
 $h<hex>     server reference (액션)     serializeServerReferenceID
 $S<name>    전역 Symbol.for(name)       serializeSymbolReference
 $Q<hex>     Map (outline된 entries)     serializeMap
 $W<hex>     Set                         serializeSet
 $K<hex>     FormData                    serializeFormData
 $i<hex>     Iterator                    serializeIterator
 $B<hex>     Blob                        serializeBlob
 $D<iso>     Date                        serializeDate
 $n<dec>     BigInt                      serializeBigInt
 $-0 $Infinity $-Infinity $NaN  특수 수  serializeNumber
 $undefined  undefined                   serializeUndefined
 $$....      "$"로 시작하는 진짜 문자열   escapeStringValue (이스케이프)
```

마지막 줄이 중요하다. 사용자 데이터에 실제로 `"$100"` 같은 `$`-시작 문자열이 있으면, 마커와 충돌한다. 그래서 `escapeStringValue`가 `$`를 하나 더 붙여 이스케이프한다.

```js
function escapeStringValue(value: string): string {
  if (value[0] === '$') {
    // We need to escape $ prefixed strings since we use those to encode
    // references to IDs and as special symbol values.
    return '$' + value;
  } else {
    return value;
  }
}
```

클라이언트는 `$$`로 시작하는 문자열을 보면 첫 `$`를 떼어 평문 `"$100"`으로 복원한다. `$`로 시작하지 않는 문자열은 손대지 않는다 — 평문은 추가 비용 없이 그대로 흐른다.

### 참조 = ID, 그리고 중복 제거(dedup)

`$<hex>`의 핵심은 **숫자 ID가 곧 행 번호**라는 점이다. `serializeByValueID(3)`은 `"$3"`을 만들고, 클라이언트는 "3번 행이 도착하면 그 값을 여기에 끼워라"로 읽는다. 이 한 겹의 간접 참조가 두 가지를 가능케 한다 — **중복 제거**와 **비동기 채우기**.

중복 제거는 `request.writtenObjects`(WeakMap)로 이뤄진다. 같은 객체를 두 번째로 만나면 새 행을 만들지 않고 기존 참조를 돌려준다.

```js
const writtenObjects = request.writtenObjects;
const existingReference = writtenObjects.get(value);
...
if (existingReference !== undefined) {
  if (modelRoot === value) {
    ...
  } else {
    // We've already emitted this as an outlined object, so we can
    // just refer to that by its existing ID.
    return existingReference;
  }
} else if (parentPropertyName.indexOf(':') === -1) {
  // TODO: If the property name contains a colon, we don't dedupe. Escape instead.
  const parentReference = writtenObjects.get(parent);
  if (parentReference !== undefined) {
    // If the parent has a reference, we can refer to this object indirectly
    // through the property name inside that parent.
    writtenObjects.set(value, parentReference + ':' + propertyName);
  }
}
```

두 가지 참조 형태가 보인다.

- **행 참조**: `serializeByValueID(task.id)` → `"$3"`. 객체가 별도 행으로 분리(outline)됐을 때 그 행 번호를 가리킨다.
- **경로 참조**: `parentReference + ':' + propertyName` → `"$3:props:children"`. 부모가 이미 참조를 가지면, 자식은 부모 안에서의 **프로퍼티 경로**로 가리킨다. 새 행을 만들지 않고 "3번 행의 `.props.children`을 보라"고 한다. Element는 배열로 펼쳐지므로(`[$$typeof, type, key, props, owner]`) 인덱스 `'1'→type`, `'3'→props` 식으로 이름을 되돌려준다(코드의 switch).

`modelRoot`는 순환 참조 가드다. `retryTask`가 행을 쓰기 직전 `modelRoot = task.model`로 표시해 둔다. 직렬화 walk 중에 바로 그 루트 객체를 다시 만나면(순환), "지금 쓰고 있는 행이니 ID로는 못 가리킨다 → 한 번은 펼쳐 쓴다"고 판단하고 `modelRoot = null`로 풀어, 그 다음부터의 재발견은 정상적으로 ID 참조가 되게 한다.

### outlining — 큰 값/공유 값을 별도 행으로 분리

`Map`·`Set`·`FormData`·`Blob`, 그리고 너무 커진 행은 **그 자리에 펼치지 않고 별도 행으로 떼어낸 뒤 그 행을 참조**한다. 이걸 outlining이라 한다. `serializeMap`이 전형이다.

```js
function serializeMap(request, map): string {
  const entries = Array.from(map);
  const id = outlineModel(request, entries);   // entries를 별도 행으로 직렬화
  return '$Q' + id.toString(16);               // 그 행 번호를 $Q 마커로 가리킴
}
```

`Map`을 `[[k,v],...]` 배열로 바꿔 `outlineModel`로 **새 행**에 직렬화하고, 그 행 ID를 `$Q<hex>`로 돌려준다. `outlineModel`은 새 `Task`를 만들어 즉시 `retryTask`로 동기 직렬화한다.

```js
function outlineModelWithFormatContext(request, value, formatContext): number {
  const newTask = createTask(request, value, null, false, formatContext,
    request.abortableTasks, ...);
  retryTask(request, newTask);
  return newTask.id;
}
```

행이 너무 커지는 경우도 같은 메커니즘으로 잘린다. `renderModelDestructive`는 Element를 처리하다 누적 크기(`serializedSize`)가 `MAX_ROW_SIZE`(3200바이트)를 넘으면 `deferTask`로 미룬다.

```js
const MAX_ROW_SIZE = 3200;
...
if (serializedSize > MAX_ROW_SIZE) {
  return deferTask(request, task);
}
```

`deferTask`는 `outlineTask`와 닮았지만, 즉시 직렬화하지 않고 `pingTask`로 **부모 행 다음에** 처리되도록 큐에 넣은 뒤 `$L<id>`(lazy 참조)를 돌려준다. 덕분에 한 행이 무한정 커지지 않고, 큰 하위 트리는 별도 행으로 흘러 점진 스트리밍이 유지된다. `outlineTask`는 반대로 즉시 `retryTask`하고, 동기 완료됐으면 `$<id>`(by-value), 아니면 `$L<id>`(lazy)를 돌려준다.

### `serializeClientReference` — 번들러 모듈 ID로 가는 다리

client component(`"use client"`로 표시된 모듈의 export)는 서버에서 *실행할 수 없다*. 대신 "어느 번들에서 어떤 export를 불러오라"는 **메타데이터**만 보낸다.

```js
function serializeClientReference(request, parent, parentPropertyName, clientReference): string {
  const clientReferenceKey = getClientReferenceKey(clientReference);
  const writtenClientReferences = request.writtenClientReferences;
  const existingId = writtenClientReferences.get(clientReferenceKey);
  if (existingId !== undefined) {
    if (parent[0] === REACT_ELEMENT_TYPE && parentPropertyName === '1') {
      return serializeLazyID(existingId);   // Element의 type 자리면 lazy
    }
    return serializeByValueID(existingId);
  }
  try {
    const clientReferenceMetadata =
      resolveClientReferenceMetadata(request.bundlerConfig, clientReference);
    request.pendingChunks++;
    const importId = request.nextChunkId++;
    emitImportChunk(request, importId, clientReferenceMetadata, false);
    writtenClientReferences.set(clientReferenceKey, importId);
    ...
    return serializeByValueID(importId);
  } catch (x) { /* 에러 행을 대신 emit */ }
}
```

`resolveClientReferenceMetadata`가 핵심이다 — 이건 **host config shim**(1장)으로 주입되는 함수다. webpack이면 webpack 모듈 ID를, Turbopack이면 Turbopack ID를 돌려준다. 엔진 자체는 번들러를 모른다. 메타데이터는 `emitImportChunk`로 `I` 태그 행에 실린다.

```js
function emitImportChunk(request, id, clientReferenceMetadata, debug): void {
  const json: string = stringify(clientReferenceMetadata);
  const row = serializeRowHeader('I', id) + json + '\n';   // "id:I[...]\n"
  ...
  request.completedImportChunks.push(processedChunk);
}
```

`writtenClientReferences`로 같은 컴포넌트의 import 행을 한 번만 보낸다. 그리고 그 참조가 **Element의 type 위치**(`parent[0] === REACT_ELEMENT_TYPE && parentPropertyName === '1'`)면 by-value가 아니라 **lazy 참조**(`$L`)를 쓴다 — 주석대로, 클라이언트가 그 컴포넌트 코드가 로드될 때까지 *부모가 아니라 그 컴포넌트에서* suspend할 수 있게 하기 위해서다.

### 바이너리 행 — 헤더와 본문의 atomic 쌍

문자열(큰 것)과 typed array는 JSON에 넣지 않고 **길이 헤더 + 바이너리 본문** 두 청크로 직접 쓴다. `emitTypedArrayChunk`이 전형이다.

```js
const binaryChunk = typedArrayToBinaryChunk(typedArray);
const binaryLength = byteLengthOfBinaryChunk(binaryChunk);
const row = id.toString(16) + ':' + tag + binaryLength.toString(16) + ',';   // "id:o<len>,"
const headerChunk = stringToChunk(row);
// Push a NEXT_TWO_CHUNKS_ARE_ATOMIC sentinel before the header so that
// flushCompletedChunks can write the header and binary chunks atomically.
request.completedRegularChunks.push(
  NEXT_TWO_CHUNKS_ARE_ATOMIC,
  headerChunk,
  binaryChunk,
);
```

행 헤더는 `id:tag<바이트길이>,` 형태고(개행 대신 길이 prefix로 본문 경계를 알린다), 그 뒤에 raw 바이너리가 온다. `NEXT_TWO_CHUNKS_ARE_ATOMIC` 센티넬이 앞에 붙는 이유가 미묘하다 — 헤더와 본문 사이에서 destination의 backpressure가 뒤집히면, 그 틈에 Import나 Hint 행이 끼어들어 클라이언트가 그 바이트를 "이 행의 본문"으로 잘못 프레이밍할 수 있다. 그래서 둘을 쪼개지 못하게 묶는다. 큰 문자열을 처리하는 `emitTextChunk`도 `T` 태그로 같은 패턴을 쓴다(1024바이트 이상 문자열은 JSON 이중 인코딩을 피해 이 경로로 빠진다 — `serializeLargeTextString`).

## 설계 포인트 / 확장점

- **하나의 디스패치 + 마커 규약 = 와이어 포맷.** `JSON.stringify`로 표현 가능한 값은 그대로 두고, 불가능한 값만 `$`-마커 문자열로 치환한다. 평문 문자열은 추가 비용 0, 마커 충돌(`$`로 시작하는 평문)만 `$$`로 이스케이프한다. 포맷이 사람이 읽을 수 있는 텍스트 행으로 유지되는 비결이다.
- **참조 = 행 ID.** 모든 dedup·outline·비동기 채우기가 "숫자 ID로 행을 가리킨다"는 단일 메커니즘 위에 선다. by-value(`$id`)·lazy(`$Lid`)·promise(`$@id`)·경로(`$id:a:b`)는 같은 ID 참조의 변주다.
- **분류와 순회의 분리.** `renderModelDestructive`는 한 값만 분류하고, 트리 재귀는 `resolveModel`이 한다. 덕분에 outline·defer가 "이 값을 새 태스크로 떼어낸다"는 결정을 디스패치 한 곳에서 내릴 수 있다.
- **host config로 빠진 번들러 의존.** client/server reference의 모듈 ID 해석(`resolveClientReferenceMetadata`·`getServerReferenceId`)은 전부 `ReactFlightServerConfig` shim에서 온다(1장). 엔진은 webpack/Turbopack/Parcel/ESM을 모른 채 같은 직렬화 코드를 돌린다.
- **feature flag 분기.** `enableTaint`(taint 추적으로 민감 값 유출 차단)·`enableProfilerTimer`(타이밍 수집)가 직렬화 곳곳에 가드로 들어간다. `__DEV__` 분기는 대부분 "왜 이 값이 직렬화 불가인가"를 설명하는 경고(`describeObjectForErrorMessage`)와 디버그 행이다(4장).
- **`MAX_ROW_SIZE`(3200)와 `deferTask`.** 한 행이 무한정 커지지 않게 자르는 안전판. 점진 스트리밍을 위해 큰 하위 트리를 lazy 참조로 떼어 뒤 행으로 보낸다.

## 정리

Flight 직렬화의 중심은 `renderModelDestructive` 하나다. 이 함수가 값의 타입을 위에서 아래로 검사해 — Element면 Server Component를 렌더하고, `JSON.stringify`로 못 담는 값(`undefined`·특수 수·Promise·`Map`·typed array·client/server reference)은 `$`로 시작하는 **마커 문자열**로 치환하며, plain object는 그대로 둔다. 큰 값이나 공유 객체는 `outlineModel`/`deferTask`로 **별도 행**에 떼어내고 그 행의 16진수 ID를 `$<id>`(by-value)·`$L<id>`(lazy)·`$@<id>`(promise) 같은 참조로 가리킨다. 중복은 `writtenObjects`로 잡아 행 참조 또는 경로 참조(`$id:prop`)로 재사용한다. 최종적으로 `resolveModel`이 트리를 한 번 해소한 뒤 `JSON.stringify` 한 번으로 `id:json\n` 모델 행을 만들고, 문자열·바이너리는 길이 헤더 + atomic 본문 쌍으로 직행한다. 이 "텍스트 행 + `$` 마커 + ID 참조" 삼각 구조가 RSC 와이어 포맷의 전부다.
