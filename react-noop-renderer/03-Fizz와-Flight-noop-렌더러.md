# 03. Fizz·Flight no-op 렌더러 — 서버/RSC를 호스트 없이 구동

> React 19.3.0 (main 브랜치) 기준

## 무엇을 / 왜

앞선 [01·02장](./README.md)은 `react-noop-renderer`가 **Fiber reconciler**를 호스트(DOM·Native) 없이 돌려서 재조정(reconciliation) 의미만 따로 테스트하게 해 주는 부분을 다뤘다. 그런데 React에는 클라이언트 렌더러(Fiber) 말고도 두 개의 "서버 쪽" 엔진이 더 있다.

- **Fizz** — 서버 사이드 렌더링(SSR). 컴포넌트 트리를 스트림 청크로 흘려보내며 Suspense 경계를 점진적으로 채운다 (`react-server`).
- **Flight** — React Server Components(RSC). 서버에서 렌더한 결과(모델)를 직렬화해 스트림으로 보내고, 클라이언트가 역직렬화해 트리로 복원한다 (`react-server/flight` + `react-client/flight`).

이 두 엔진도 Fiber와 똑같은 문제를 갖는다. **테스트하려면 보통 실제 HTTP 스트림·번들러·DOM이 필요하다.** `react-noop-renderer`는 이걸 전부 메모리 안의 자료구조로 대체한 별도 fork 3종을 제공한다. 이 챕터는 그 3종 — `ReactNoopServer`(Fizz), `ReactNoopFlightServer`·`ReactNoopFlightClient`(Flight) — 이 "출력 대상이 없는데도" 어떻게 동작하는지를 따라간다.

핵심 질문 두 가지다.

1. Fizz가 만들어 내는 **스트림 청크**를, 진짜 소켓 대신 `write` 콜백에서 어떻게 **JSON 트리로 재조립**하는가? (Segment·Suspense·placeholder)
2. Flight server/client가 번들러 없이, **`saveModule`/`readModule`로 client/server reference를 메모리에서** 어떻게 직렬화·역직렬화하는가?

> 이 챕터는 Fizz·Flight 엔진 **내부**(`ReactFizzServer.js`·`ReactFlightServer.js`)는 깊게 파지 않는다. 그건 `react-server`/`react-client` 모듈의 몫이다. 여기서는 noop fork가 그 엔진에 **무엇을 주입하는가**(host config)에 집중한다.

## 핵심 모듈 / 구조

세 파일 모두 같은 패턴을 따른다. **엔진 팩토리를 import해서 host config 객체를 넘겨 호출**하면, 출력 대상이 메모리인 렌더러 인스턴스가 나온다.

```
 react-noop-renderer/
 │
 ├─ server.js          ──▶ src/ReactNoopServer.js       ── ReactFizzServer(config)      [react-server]
 ├─ flight-server.js   ──▶ src/ReactNoopFlightServer.js ── ReactFlightServer(config)    [react-server/flight]
 ├─ flight-client.js   ──▶ src/ReactNoopFlightClient.js ── ReactFlightClient(config)    [react-client/flight]
 │
 └─ flight-modules.js  ◀──── saveModule / readModule ────┘   (Flight server↔client 공용 모듈 저장소)
```

`react-server`의 진입점이 팩토리라는 것은 패키지 진입 파일에서 확인된다.

```js
// packages/react-server/index.js
import typeof * as FizzAPI from './src/ReactFizzServer';
import typeof * as HostConfig from './src/ReactFizzConfig';

export * from './src/ReactFizzServer';

// At build time, this module is wrapped as a factory function ($$$reconciler).
// Consumers pass a host config object and get back the Fizz server API.
declare export default (hostConfig: HostConfig) => FizzAPI;
```

즉 `react-server`(Fizz)·`react-server/flight`(Flight server)·`react-client/flight`(Flight client)는 모두 "host config를 인자로 받아 엔진 API를 돌려주는 함수"로 빌드된다. 이는 reconciler가 `react-reconciler/src/forks/ReactFiberConfig.*.js`로 호스트를 갈아끼우는 것과 같은 분리선이지만, 주입 방식이 다르다.

### fork 주의 — 두 가지 host config 주입 방식

React는 같은 엔진을 환경별로 fork하는데, **third-party 렌더러용 npm 패키지에서는 host config를 "모듈 교체"가 아니라 "인자 전달"로 받는다.** 이 두 세계를 잇는 shim이 `ReactServerStreamConfig.noop.js`다.

```js
// packages/react-server/src/forks/ReactServerStreamConfig.noop.js
// It works because the `react-server` bundle is wrapped in something like:
//   module.exports = function ($$$config) { /* renderer code */ }
// So `$$$config` looks like a global variable, but it's
// really an argument to a top-level wrapping function.

declare const $$$config: $FlowFixMe;
...
export const writeChunk = $$$config.writeChunk;
export const writeChunkAndReturn = $$$config.writeChunkAndReturn;
export const close = $$$config.close;
```

엔진 내부 코드는 `writeChunk`를 그냥 **모듈에서 import**해 쓴다. 그런데 noop처럼 npm으로 배포되는 빌드에서는, 그 모듈이 `$$$config.writeChunk`로 바뀌어 있고 `$$$config`는 사실 팩토리 함수의 인자다. 그래서 `react-noop-renderer`가 `ReactFizzServer({writeChunk(...) {...}})`처럼 객체를 넘기면, 그 객체가 곧 엔진 내부의 host config가 된다. **`*.noop.js`는 "host config를 인자로 받는" 빌드 변형이고, `react-noop-renderer`는 바로 그 변형의 대표 소비자다.**

## 동작 흐름 ① — Fizz: 스트림 청크를 JSON 트리로 되감기

진짜 Fizz는 HTML 바이트를 소켓에 흘려보낸다. `ReactNoopServer`는 그 바이트 스트림을 받아 **스택 하나로 트리를 재구성**한다. 핵심은 `Destination`과 `write` 단 둘이다.

```js
// packages/react-noop-renderer/src/ReactNoopServer.js
type Destination = {
  root: null | Instance | TextInstance | SuspenseInstance,
  placeholders: Map<number, Placeholder>,
  segments: Map<number, Segment>,
  stack: Array<Segment | Instance | SuspenseInstance>,
};

const POP = Buffer.from('/', 'utf8');

function write(destination: Destination, buffer: Uint8Array): void {
  const stack = destination.stack;
  if (buffer === POP) {
    stack.pop();
    return;
  }
  // We assume one chunk is one instance.
  const instance = JSON.parse(Buffer.from(buffer as any).toString('utf8'));
  if (stack.length === 0) {
    destination.root = instance;
  } else {
    const parent = stack[stack.length - 1];
    parent.children.push(instance);
  }
  stack.push(instance);
}
```

규칙은 두 줄로 요약된다.

- **일반 청크**: "한 청크 = 한 instance"라고 가정한다. JSON으로 파싱해서, 스택이 비었으면 root로, 아니면 스택 맨 위(현재 부모)의 `children`에 붙인다. 그리고 자신을 스택에 push해 다음 청크들의 부모가 된다.
- **POP 청크**(`'/'`): 현재 요소가 끝났다는 신호. 스택에서 하나 pop한다.

이 push/POP 짝이 진짜 SSR의 여는 태그·닫는 태그에 대응한다. 그래서 트리 모양은 **청크가 흘러온 순서 + POP 위치**만으로 완벽히 복원된다.

```
 컴포넌트 트리             청크 스트림(target 배열)        write 스택 변화 → JSON 트리
 ─────────────            ────────────────────────       ───────────────────────────
 <div>                    {type:"div",...}               push div        root=div
   "hi"                   {text:"hi"}, POP               push txt, pop   div.children=[txt]
   <span/>                {type:"span",...}, POP         push span, pop  div.children=[txt,span]
 </div>                   POP                            pop div         stack=[]
```

청크를 만들어 내는 쪽은 host config의 `pushStartInstance`·`pushEndInstance`·`pushTextInstance`다.

```js
pushStartInstance(target, type, props): ReactNodeList {
  const instance: Instance = {type, children: [], prop: props.prop, hidden: false};
  target.push(Buffer.from(JSON.stringify(instance), 'utf8'));
  return props.children;
},
pushEndInstance(target, type, props): void {
  target.push(POP);
},
```

`pushStartInstance`는 instance를 JSON 직렬화해 `target`(청크 버퍼)에 넣고, `props.children`을 반환해 엔진이 자식 렌더를 이어가게 한다. `pushEndInstance`는 `POP`만 넣는다. 텍스트는 자식이 없으므로 `pushTextInstance`가 instance와 `POP`을 한꺼번에 넣어 "자기 완결"시킨다. 즉 noop 서버는 HTML 문자열 조립 로직을 전부 **"JSON 한 덩어리 + POP"**으로 바꿔치기한 것이다.

### Suspense·Segment·placeholder — 점진적 스트리밍의 재구성

Fizz의 진짜 가치는 Suspense 경계를 **나중에 채우는** 데 있다. shell을 먼저 보내고, 데이터가 준비되면 떨어진 조각(segment)을 보내 자리(placeholder)에 끼워 넣는다. noop 서버는 이 "나중에 끼워 넣기"를 Map과 배열 splice로 흉내 낸다.

먼저 경계가 열리면 상태를 가진 `SuspenseInstance`를 만들어 스택에 쌓는다.

```js
writeStartPendingSuspenseBoundary(destination, renderState): boolean {
  const suspenseInstance: SuspenseInstance = {state: 'pending', children: []};
  const parent = destination.stack[destination.stack.length - 1];
  parent.children.push(suspenseInstance);
  destination.stack.push(suspenseInstance);
  return true;
},
```

`state`는 `'pending'`(아직 fallback)·`'complete'`(콘텐츠 채워짐)·`'client-render'`(클라이언트로 넘김) 셋 중 하나로, 각각 `writeStart...SuspenseBoundary` 변형이 만든다. 한편 떨어져 나온 콘텐츠 조각은 `Segment`로 따로 등록된다.

```js
writeStartSegment(destination, renderState, formatContext, id): boolean {
  const segment: Segment = {children: []};
  destination.segments.set(id, segment);
  if (destination.stack.length > 0) {
    throw new Error('Segments are only expected at the root of the stack.');
  }
  destination.stack.push(segment);
  return true;
},
```

segment는 항상 **스택이 빈 상태(루트)**에서만 시작된다 — 본문 트리와 독립적으로 흘러오는 별개 스트림 조각이기 때문이다. 그 segment가 본문 어디에 들어갈지는 `writePlaceholder`가 미리 좌표로 남겨 둔다.

```js
writePlaceholder(destination, renderState, id): boolean {
  const parent = destination.stack[destination.stack.length - 1];
  destination.placeholders.set(id, {parent, index: parent.children.length});
},
```

placeholder는 "id번 구멍은 이 부모의 이 인덱스 자리"라는 메모다. 마지막으로 완료 지시(instruction)가 segment를 그 구멍에 꽂는다.

```js
writeCompletedSegmentInstruction(destination, renderState, contentSegmentID): boolean {
  const segment = destination.segments.get(contentSegmentID);
  if (!segment) throw new Error('Missing segment.');
  const placeholder = destination.placeholders.get(contentSegmentID);
  if (!placeholder) throw new Error('Missing placeholder.');
  placeholder.parent.children.splice(placeholder.index, 0, ...segment.children);
  return true;
},
writeCompletedBoundaryInstruction(destination, renderState, boundary, contentSegmentID): boolean {
  const segment = destination.segments.get(contentSegmentID);
  if (!segment) throw new Error('Missing segment.');
  boundary.children = segment.children;
  boundary.state = 'complete';
  return true;
},
```

두 지시의 의미가 다르다.

- `writeCompletedSegmentInstruction`: placeholder가 가리키는 부모의 `children`에 segment의 자식들을 `splice`로 **꽂아 넣는다**. 일반 지연 콘텐츠가 도착한 경우다.
- `writeCompletedBoundaryInstruction`: Suspense 경계의 `children`을 segment 내용으로 **교체**하고 `state`를 `'complete'`로 바꾼다. fallback을 실제 콘텐츠로 갈아끼우는 경우다.
- `writeClientRenderBoundaryInstruction`: 서버가 포기하고 클라이언트에 맡기는 경우 — `boundary.status = 'client-render'`만 세운다.

```
 ① shell 렌더            ② 데이터 늦은 자리          ③ segment 도착 후 splice
 ───────────             ───────────────────         ────────────────────────
 root                    root                        root
  └ Suspense(pending)     └ Suspense(pending)          └ Suspense(complete)
       └ [placeholder#7]       └ [placeholder#7] ◀─┐        └ <실제 콘텐츠...>
                            segments[7] = {…}  ────┘
                          writeCompletedBoundaryInstruction(boundary, 7)
```

DOM 전용 개념(preload·hoistable·preamble)은 호스트가 없으니 전부 no-op이다 — `writeHoistables`·`writePreambleStart`·`emitEarlyPreloads` 등은 빈 함수이고 `createHoistableState`는 `null`을 돌려준다. 이것들이 "출력 대상 없음"을 가장 솔직하게 보여 주는 부분이다.

마지막으로 진입점 `render`가 이 모든 걸 묶는다.

```js
function render(children, options): Destination {
  const destination: Destination = {root: null, placeholders: new Map(), segments: new Map(), stack: [], abort() {...}};
  const request = ReactNoopServer.createRequest(children, null, null, null, ...);
  ReactNoopServer.startWork(request);
  ReactNoopServer.startFlowing(request, destination);
  return destination;
}
```

`createRequest → startWork → startFlowing`은 Fizz 엔진의 표준 3단계 API다. noop의 `scheduleMicrotask`·`scheduleWork`가 `callback()`으로 **즉시 동기 실행**하기 때문에, `render`가 반환될 때면 트리가 이미 `destination.root`에 완성돼 있다. 테스트는 이 JSON 트리를 그대로 단언(assert)하면 된다.

## 동작 흐름 ② — Flight: 메모리 안의 직렬화 왕복

Flight는 성격이 다르다. HTML이 아니라 **React 모델(엘리먼트·값·reference)을 직렬화한 와이어 포맷**을 다룬다. noop Flight는 "스트림"을 그냥 **배열**로, "번들러"를 그냥 **모듈 Map**으로 대체한다.

서버 쪽 `Destination`은 청크 배열일 뿐이다.

```js
// packages/react-noop-renderer/src/ReactNoopFlightServer.js
type Destination = Array<Uint8Array | string>;
const textEncoder = new TextEncoder();

const ReactNoopFlightServer = ReactFlightServer({
  ...
  writeChunk(destination: Destination, chunk: string): void {
    destination.push(chunk);
  },
  stringToChunk(content: string): Uint8Array {
    return textEncoder.encode(content);
  },
  isClientReference(reference: Object): boolean {
    return reference.$$typeof === Symbol.for('react.client.reference');
  },
  isServerReference(reference: Object): boolean {
    return reference.$$typeof === Symbol.for('react.server.reference');
  },
  resolveClientReferenceMetadata(config, reference: {$$typeof: symbol, value: any}) {
    return saveModule(reference.value);
  },
});
```

여기서 결정적인 함수가 `resolveClientReferenceMetadata`다. Flight는 client reference(클라이언트에서 실행될 컴포넌트)를 만나면 그 코드를 스트림에 넣을 수 없다 — 대신 **"번들러가 나중에 찾아올 수 있는 식별자(metadata)"**만 넣는다. 진짜 빌드에서는 번들러가 모듈 경로·청크 이름을 주지만, noop은 `saveModule`로 함수를 메모리에 저장하고 그 인덱스 문자열을 metadata로 돌려준다. `isClientReference`/`isServerReference`는 `$$typeof` 심볼로 reference 종류를 판별한다.

그 메모리 저장소가 `flight-modules.js` — 이 챕터의 숨은 주인공이다.

```js
// packages/react-noop-renderer/flight-modules.js
let moduleIdx = 0;
const modules: Map<string, Function> = new Map();

// This simulates what the compiler will do when it replaces render functions with server blocks.
export function saveModule(render: Function): string {
  const idx = '' + moduleIdx++;
  modules.set(idx, render);
  return idx;
}
export function readModule(idx: string): Function {
  return modules.get(idx);
}
```

`saveModule`은 함수를 Map에 넣고 정수 인덱스를 문자열로 돌려준다. `readModule`은 그 인덱스로 같은 함수 객체를 도로 꺼낸다. 주석이 밝히듯 이는 **"컴파일러가 render 함수를 server block으로 치환하는 일"을 흉내 낸 것**이다. 핵심은 이 Map이 **모듈 전역**이라는 점 — noop 테스트에서는 Flight server와 client가 같은 프로세스·같은 모듈 인스턴스를 공유하므로, 서버가 저장한 함수를 클라이언트가 그대로 읽을 수 있다. 이것이 "번들러 없이 RSC가 도는" 트릭이다.

클라이언트 쪽은 이 인덱스를 받아 함수로 되돌린다.

```js
// packages/react-noop-renderer/src/ReactNoopFlightClient.js
const {createResponse, createStreamState, processBinaryChunk, getRoot, close} =
  ReactFlightClient({
    createStringDecoder() { return new TextDecoder(); },
    readPartialStringChunk(decoder, buffer) { return decoder.decode(buffer, decoderOptions); },
    readFinalStringChunk(decoder, buffer) { return decoder.decode(buffer); },
    resolveClientReference(bundlerConfig: null, idx: string) {
      return idx;
    },
    preloadModule(idx: string) {},
    requireModule(idx: string) {
      return readModule(idx);
    },
    ...
  });
```

`resolveClientReference`는 번들러 설정이 없으니 인덱스를 그대로 통과시키고(identity), `preloadModule`은 로드할 게 없으니 no-op이며, `requireModule`이 `readModule(idx)`로 서버가 저장해 둔 함수를 꺼낸다. 이 세 함수가 진짜 클라이언트의 "모듈 맵 조회 → preload → import"를 메모리 조회 한 번으로 압축한 것이다.

```
        [Flight Server]                                 [Flight Client]
 model(엘리먼트 트리)                              source: Array<Uint8Array>
   │ 직렬화 중 client reference 발견                     │  processBinaryChunk 루프
   ▼                                                     ▼
 resolveClientReferenceMetadata(ref)                 역직렬화 중 reference 만남
   │ saveModule(ref.value)                               │ requireModule(idx)
   ▼                                                     ▲
 modules: Map  "3" ─▶ render 함수  ──────(공용 전역)────┘ readModule("3")
   │ 스트림에는 "3"만 들어감                              │
   ▼                                                     ▼
 destination: ["...","3",...]  ───(같은 프로세스 배열)──▶ getRoot(response): Thenable<T>
```

클라이언트 진입점 `read`가 이 역직렬화 루프를 돌린다.

```js
function read<T>(source: Source, options: ReadOptions): Thenable<T> {
  const response = createResponse(source, null, null, ...);
  const streamState = createStreamState(response, source);
  for (let i = 0; i < source.length; i++) {
    processBinaryChunk(response, streamState, source[i], 0);
  }
  if (options !== undefined && options.close) {
    close(response);
  }
  return getRoot(response);
}
```

`source`(서버가 만든 청크 배열)를 처음부터 끝까지 `processBinaryChunk`에 흘려 넣고, `getRoot`로 복원된 트리를 `Thenable`로 돌려준다. 서버의 `render`가 반환한 배열을 그대로 이 `read`에 넣으면 직렬화→역직렬화 왕복이 메모리 안에서 완성된다 — Flight의 전체 계약을 단위 테스트로 검증할 수 있게 된다.

## 핵심 함수 정리

| 함수 | 파일 | 하는 일 |
|------|------|---------|
| `write` | `ReactNoopServer.js` | 청크/`POP`를 스택에 적용해 JSON 트리 재구성 (Fizz 출력의 심장) |
| `writeCompletedSegmentInstruction` / `writeCompletedBoundaryInstruction` | `ReactNoopServer.js` | placeholder 자리에 segment를 `splice`/교체 — 점진적 Suspense 채우기 |
| `resolveClientReferenceMetadata` | `ReactNoopFlightServer.js` | client reference를 `saveModule`로 저장하고 인덱스만 스트림에 기록 |
| `requireModule` (+`saveModule`/`readModule`) | `ReactNoopFlightClient.js`·`flight-modules.js` | 인덱스로 서버가 저장한 함수를 메모리에서 복구 — 번들러 대체 |
| `read` / `render` | Flight client/server | 청크 배열 ↔ 모델 트리의 왕복 진입점 |

## 설계 포인트 / 확장점

- **세 개의 독립 fork, 하나의 주입 패턴.** Fiber·Fizz·Flight는 서로 다른 엔진이지만 noop은 모두 "팩토리에 host config를 넘긴다"는 같은 형태로 묶었다. 그래서 한 패키지(`react-noop-renderer`) 안에 reconciler·SSR·RSC 테스트 더블이 공존한다.
- **출력 대상의 부재 = 직렬화 형식의 단순화.** 진짜 렌더러는 HTML 문자열·DOM 변이·HTTP 스트림을 만들지만, noop은 그 자리를 JSON 트리(Fizz)와 청크 배열(Flight)로 바꿨다. 검증이 문자열 파싱이 아니라 **객체 단언**으로 끝난다.
- **`*.noop.js` config fork는 "인자 주입" 빌드 변형이다.** `ReactServerStreamConfig.noop.js`·`ReactFlightServerConfig.noop.js` 등은 `$$$config.xxx`를 re-export하는 shim으로, 엔진을 npm 소비자(noop 같은 third-party 렌더러)에게 "함수형 host config" 형태로 노출한다. 런타임 `if` 분기가 아니라 **빌드 시 파일 교체**라는 점을 혼동하지 말 것.
- **`flight-modules.js`의 전역 Map은 테스트 전용 가정에 기댄다.** server와 client가 같은 프로세스라 모듈 전역을 공유한다 — 실전의 번들러/네트워크 경계를 의도적으로 지운 것이다. 비슷한 "메모리 안 Flight" 패턴은 `../react-markup/`(RSC를 정적 마크업으로)·`../react-flight-server-fb/`에서도 변형으로 볼 수 있다.
- **`__DEV__` 디버그 채널.** Flight server `render`와 client `read`는 `debugChannel`·`environmentName`·`filterStackFrame`을 옵션으로 받아, dev 모드에서 서버↔클라이언트 디버그 메시지를 주고받는다(`resolveDebugMessage`). 프로덕션에선 전부 비활성이다.

## 정리

`ReactNoopServer`는 Fizz 엔진에 host config를 주입해, 스트림 청크를 `write`의 스택 push/`POP`로 받아 **JSON 트리**로 재조립한다. Suspense는 상태를 가진 `SuspenseInstance`로, 지연 콘텐츠는 `Segment`+`placeholder`를 Map에 등록해 두었다가 완료 지시에서 `splice`로 꽂는 방식으로 점진적 스트리밍을 흉내 낸다. `ReactNoopFlightServer`/`Client`는 "스트림=배열, 번들러=`flight-modules.js`의 전역 Map"으로 단순화해, client reference를 `saveModule`로 인덱스화해 보내고 `readModule`/`requireModule`로 같은 프로세스에서 복구한다. 셋 다 출력 대상이 없다는 제약을 **직렬화 형식을 메모리 자료구조로 바꾸는** 방식으로 풀어, 서버/RSC 엔진의 의미를 호스트 없이 단위 테스트할 수 있게 한다.
