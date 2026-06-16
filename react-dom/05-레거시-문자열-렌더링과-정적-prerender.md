# 05. 레거시 문자열 렌더링과 정적 prerender — renderToString·prerender

> React 19.3.0 (main 브랜치) 기준 · `react-dom`의 서버 렌더링 비(非)스트리밍 갈래

## 무엇을 / 왜

`react-dom`의 서버 렌더링은 크게 **스트리밍**과 **비스트리밍**으로 갈린다. 스트리밍(`renderToPipeableStream`·`renderToReadableStream`)은 Suspense 경계가 풀릴 때마다 청크를 흘려보내며, 별도 챕터에서 다룬다. 이 챕터는 **한 번에 결과를 받는 두 갈래**를 본다.

1. **동기 문자열 렌더링** — `renderToString` / `renderToStaticMarkup`. 호출이 끝나는 순간 완성된 HTML 문자열을 동기로 반환한다. 가장 오래된 API이고, **Suspense를 기다리지 못한다**(suspend하면 throw하거나 클라이언트 렌더 표시를 남긴다).
2. **정적 prerender** — `prerender` / `prerenderToNodeStream` (+ `resumeAndPrerender`). 빌드 타임에 정적 HTML을 뽑는 용도다. 트리가 **전부 준비될 때까지(allReady) 기다린** 뒤, 완성된 출력과 함께 "아직 못 끝낸 부분"을 담은 `PostponedState`를 돌려준다.

둘 다 내부적으로는 같은 엔진인 **Fizz**(`react-server/src/ReactFizzServer.js`)를 쓴다. 차이는 "어느 시점에 멈춰 출력을 모으는가", 그리고 "어떤 RenderState로 Fizz를 구동하는가"에 있다. 이 챕터는 그 두 축을 따라간다.

소스 위치:
- 동기 문자열: `packages/react-dom/src/server/ReactDOMLegacyServerImpl.js` (+ `...Browser.js` / `...Node.js`)
- 정적 prerender: `packages/react-dom/src/server/ReactDOMFizzStaticBrowser.js` / `...Node.js` / `...Edge.js`
- 진입점: `packages/react-dom/static.*.js`, `.../src/server/react-dom-server.*.stable.js`

## 핵심 모듈 / 구조

두 갈래가 Fizz 위에 어떻게 얹히는지 먼저 구조로 본다. **진입점 파일(얇은 재노출)** → **구현 파일** → **Fizz 엔진** 3층 구조다.

```
  사용자가 import 하는 진입점                구현 파일                         공통 엔진
 ┌───────────────────────────┐   ┌──────────────────────────────┐   ┌────────────────────┐
 │ react-dom/server(.browser/ │  │ ReactDOMLegacyServerBrowser   │   │                    │
 │ .node) — renderToString,   │─▶│ ReactDOMLegacyServerNode      │─▶ │                    │
 │ renderToStaticMarkup       │  │   └─ ReactDOMLegacyServerImpl  │   │   ReactFizzServer  │
 └───────────────────────────┘   │       (renderToStringImpl)    │   │   (Fizz)           │
                                  └──────────────┬───────────────┘   │                    │
                                                 │ uses               │  createRequest /   │
                                                 ▼                    │  createPrerender    │
                                  ┌──────────────────────────────┐   │  Request /          │
                                  │ ReactFizzConfigDOMLegacy      │   │  startWork /        │
                                  │  (마크업 모드 host config)     │   │  abort /            │
                                  └──────────────────────────────┘   │  startFlowing /     │
                                                                      │  getPostponedState  │
 ┌───────────────────────────┐   ┌──────────────────────────────┐   │                    │
 │ react-dom/static(.browser/ │  │ ReactDOMFizzStaticBrowser     │   │                    │
 │ .node/.edge) — prerender,  │─▶│ ReactDOMFizzStaticNode        │─▶ │                    │
 │ resumeAndPrerender, ...     │  │ ReactDOMFizzStaticEdge        │   │                    │
 └───────────────────────────┘   │   └─ uses ReactFizzConfigDOM   │   └────────────────────┘
                                  │       (스트리밍과 동일 config) │
                                  └──────────────────────────────┘
```

핵심은 **두 갈래가 서로 다른 host config(RenderState 생성기)를 쓴다**는 점이다.

- 동기 문자열은 `react-dom-bindings/src/server/ReactFizzConfigDOMLegacy`를 쓴다 — 마크업 모드를 켜고 끄는 `generateStaticMarkup` 인자를 받는 특수 config다.
- prerender는 스트리밍과 똑같은 `ReactFizzConfigDOM`을 쓴다 — 부트스트랩 스크립트·헤더·preload 같은 풀 기능 RenderState를 그대로 만든다.

> fork 주의: `ReactFizzConfigDOMLegacy.js`와 `ReactFizzConfigDOM.js`는 런타임 `if` 분기가 아니라 **import 대상 자체가 다른 별개 파일**이다. 어느 구현이 어느 config를 import하는지가 곧 동작 차이다. (`ReactFizzConfigDOMLegacy.js`는 맨 앞에서 `export const isPrimaryRenderer = false;`로 자신을 비주력 렌더러로 선언한다.)

## 동작 흐름 1 — renderToString의 동기 문자열 조립

`renderToString('<App/>')`이 문자열을 반환하기까지를 따라가자. 실제 구현은 `ReactDOMLegacyServerImpl.js`의 `renderToStringImpl` 하나다.

```
 renderToString(children, options)            ← Browser/Node 진입 함수
      │  generateStaticMarkup = false
      │  abortReason = "...renderToString does not support Suspense..."
      ▼
 renderToStringImpl(children, options, generateStaticMarkup, abortReason)
      │
      │ 1) result='' 를 모으는 가짜 destination 생성
      │      push(chunk) → result += chunk
      │      destroy(error) → didFatal=true; fatalError=error
      │
      │ 2) createResumableState(...)
      │    createRequest(..., createRenderState(resumableState, generateStaticMarkup),
      │                   ..., Infinity, onError, ..., onShellReady, ...)
      │      onShellReady → readyToStream = true
      ▼
 startWork(request)                ← 동기로 렌더 수행 (Fizz가 트리를 walk)
      │
      ▼
 abort(request, abortReason)       ← 아직 pending(suspend)인 작업을 전부 중단
      │   "처음부터 client-rendered 경계만 쓰겠다"
      ▼
 startFlowing(request, destination)  ← 완성된 청크를 destination.push로 쏟아냄
      │   destination.push 가 result 문자열에 누적
      ▼
 검사:
   if (didFatal && fatalError !== abortReason) throw fatalError   ← 진짜 치명 에러만 전파
   if (!readyToStream) throw "A component suspended ..."          ← 셸이 suspend함
      │
      ▼
 return result                     ← 완성된 HTML 문자열
```

이 흐름의 정수는 **"렌더 → 즉시 abort → 한 번에 flush"**라는 3박자다. Fizz는 본래 비동기 스트리밍 엔진인데, 동기 문자열 API는 그 위에서 "기다리지 않는" 동기 의미를 흉내 낸다.

### 가짜 destination — 문자열 누적기

Fizz는 청크를 `destination`으로 밀어낸다(스트리밍이면 실제 stream). 동기 렌더는 stream 대신 **문자열에 이어 붙이는 객체**를 destination으로 넘긴다.

```js
const destination = {
  // $FlowFixMe[missing-local-annot]
  push(chunk) {
    if (chunk !== null) {
      result += chunk;
    }
    return true;
  },
  // $FlowFixMe[missing-local-annot]
  destroy(error) {
    didFatal = true;
    fatalError = error;
  },
};
```

`push`는 청크를 `result`에 더하고 **항상 `true`를 반환**한다 — `true`는 "백프레셔 없음, 더 써도 된다"는 신호다. 문자열은 무한히 받을 수 있으니 항상 받아들인다. `destroy`는 에러를 던지지 않고 **플래그에만 기록**한다(`didFatal`). 던지는 판단은 호출자가 나중에 한다.

### 즉시 abort — "기다리지 않는다"의 구현

```js
startWork(request);
// If anything suspended and is still pending, we'll abort it before writing.
// That way we write only client-rendered boundaries from the start.
abort(request, abortReason);
startFlowing(request, destination);
```

`startWork`가 트리를 동기로 렌더한다. 컴포넌트가 suspend하면 그 Suspense 경계는 **pending 상태로 남는다**. 스트리밍이라면 여기서 기다렸다가 풀리는 대로 흘려보내겠지만, 동기 API는 기다릴 수 없다. 그래서 곧바로 `abort(request, abortReason)`를 불러 **남은 pending 작업을 전부 중단**한다.

`abort`는 Fizz에서 "미완 경계를 client-rendered 상태로 만드는" 함수다(`ReactFizzServer.js`의 `abort`). 주석대로 그 결과 출력에는 **처음부터 클라이언트에서 렌더될 경계 표시만** 남는다 — 서버는 fallback조차 채우지 않고 넘긴다. 그 뒤 `startFlowing`이 완성된 청크들을 destination(문자열)으로 한 번에 쏟아낸다.

### 두 가지 throw — 치명 에러와 셸 suspend

```js
if (didFatal && fatalError !== abortReason) {
  throw fatalError;
}

if (!readyToStream) {
  ...
  throw new Error(
    'A component suspended while responding to synchronous input. This ' +
      'will cause the UI to be replaced with a loading indicator. To fix, ' +
      'updates that suspend should be wrapped with startTransition.',
  );
}
```

두 검사가 동기 렌더의 제약을 그대로 드러낸다.

- **첫째 throw**: 렌더 중 진짜 치명 에러가 났으면(`didFatal`) 전파한다. 단 `fatalError === abortReason`이면 제외한다 — 우리가 방금 부른 `abort`의 reason이 destination을 destroy시켜 `didFatal`을 켰을 수 있는데, 그건 "우리가 의도한 중단"이지 에러가 아니기 때문이다.
- **둘째 throw**: `readyToStream`은 `onShellReady` 콜백에서만 `true`가 된다. 셸(최상위, Suspense로 감싸지지 않은 부분)이 suspend하면 onShellReady가 끝내 호출되지 않고 `false`로 남는다. 이때는 "동기 입력에 응답하는 중 컴포넌트가 suspend했다"는 에러를 던진다. 즉 **renderToString은 셸이 suspend하면 아예 실패한다** — 부분 결과조차 주지 않는다. (소스 주석마저 "이 메시지는 클라이언트용이라 여기선 어색하다, 곧 지울 거다"라고 적어둘 만큼 레거시 취급이다.)

### renderToString vs renderToStaticMarkup — generateStaticMarkup 한 비트

Browser/Node 진입 함수는 같은 `renderToStringImpl`을 `generateStaticMarkup` 값만 바꿔 호출한다.

```js
function renderToString(children, options) {
  return renderToStringImpl(children, options, false, '...renderToString...');
}
function renderToStaticMarkup(children, options) {
  return renderToStringImpl(children, options, true, '...renderToStaticMarkup...');
}
```

이 `boolean` 하나가 `createRenderState(resumableState, generateStaticMarkup)`로 흘러 들어가, `ReactFizzConfigDOMLegacy.js` 곳곳의 분기를 켠다.

```js
// ReactFizzConfigDOMLegacy.js
if (renderState.generateStaticMarkup) {
  ...
}
```

`generateStaticMarkup`이 `false`면(=`renderToString`) 출력에 **하이드레이션용 마커**(주석 노드, 텍스트 분리 마커 등)가 섞인다 — 나중에 클라이언트가 `hydrateRoot`로 이어받을 수 있게 하기 위함이다. `true`면(=`renderToStaticMarkup`) 그 마커를 전부 빼고 **순수 정적 HTML**만 낸다 — 이메일 본문이나 클라이언트 React가 붙지 않는 정적 페이지용이다. 같은 엔진, 같은 코드 경로에서 마크업 모드만 갈리는 것이다.

> Browser와 Node 두 구현은 본문이 동일하고 **abortReason 문자열만 다르다**. Browser는 "switch to renderToReadableStream", Node는 "switch to renderToPipeableStream"을 권한다 — 각 환경에서 Suspense를 지원하는 스트리밍 API로 안내하는 것이다.

## 동작 흐름 2 — prerender의 allReady 정적 출력

이제 두 번째 갈래다. `prerender`는 정반대 전략을 쓴다 — **abort하지 않고, 전부 끝날 때까지 기다린다.** `ReactDOMFizzStaticBrowser.js`의 `prerender`를 따라가자.

```
 prerender(children, options): Promise<{postponed, prelude}>
      │
      │ new Promise((resolve, reject) => {
      │   onFatalError = reject               ← 치명 에러는 Promise reject
      │
      │   createResumableState(... bootstrapScripts, modules ...)
      │   createPrerenderRequest(
      │       children, resources,
      │       createRenderState(...),         ← 풀 기능 ReactFizzConfigDOM
      │       createRootFormatContext(...),
      │       ..., onAllReady, ..., onFatalError)
      │
      │   if (options.signal) → abort 연결    ← AbortSignal 지원
      ▼
 startWork(request)         ← 렌더 시작 (비동기: suspend하면 풀릴 때까지 대기)
      │
      │   ...모든 Suspense 경계가 풀리면...
      ▼
 onAllReady()               ← 트리 전체가 준비됐을 때만 호출
      │
      │   ReadableStream 생성:
      │     pull(controller)   → startFlowing(request, controller)
      │     cancel(reason)     → stopFlowing(request); abort(request, reason)
      │
      │   result = {
      │     postponed: getPostponedState(request),   ← 못 끝낸 부분 (없으면 null)
      │     prelude:   stream,                        ← 완성된 출력 스트림
      │   }
      ▼
 resolve(result)            ← Promise가 {postponed, prelude}로 이행
```

renderToString과 비교하면 차이가 선명하다.

| | renderToString | prerender |
|---|---|---|
| 반환 | 동기 `string` | `Promise<{postponed, prelude}>` |
| 대기 시점 | **안 기다림** (즉시 abort) | `onAllReady` — **전부 끝날 때까지** |
| host config | `ReactFizzConfigDOMLegacy` | `ReactFizzConfigDOM` (풀 기능) |
| Fizz 진입 | `createRequest` | `createPrerenderRequest` (postpone 추적) |
| suspend 처리 | 셸이면 throw, 나머지는 client-render | 풀릴 때까지 대기, 못 풀면 postpone |

### onShellReady가 아니라 onAllReady

renderToString은 `createRequest`의 **여덟 번째** 인자 자리(`onShellReady`)에 콜백을 넣어 "셸만 되면" 신호를 받았다. prerender는 **일곱 번째** 자리(`onAllReady`)에 콜백을 넣는다.

`createRequest`의 시그니처(`ReactFizzServer.js`)가 이 자리 차이를 보여준다.

```js
export function createRequest(
  children, resumableState, renderState, rootFormatContext,
  progressiveChunkSize,
  onError,
  onAllReady,     // ← prerender가 채우는 자리
  onShellReady,   // ← renderToString이 채우는 자리
  onShellError,
  onFatalError,
  formState,
): Request { ... }
```

`onAllReady`는 셸뿐 아니라 **모든 Suspense 경계의 콘텐츠가 다 준비됐을 때** 발화한다. prerender가 노리는 게 "완성된 정적 산출물"이므로, 일부만 된 셸이 아니라 전부 끝난 시점을 기다리는 것이 맞다. 그래서 prerender의 출력은 fallback이 아니라 **실제 콘텐츠로 채워진 HTML**이 된다 — renderToString이 client-render 자리만 남기는 것과 정반대다.

### createPrerenderRequest — postpone를 추적하는 모드

prerender는 `createRequest`가 아니라 `createPrerenderRequest`로 Fizz를 띄운다. 둘의 차이는 딱 한 가지다.

```js
export function createPrerenderRequest(...): Request {
  const request = createRequest(...);
  // Start tracking postponed holes during this render.
  request.trackedPostpones = {
    workingMap: new Map(),
    rootNodes: [],
    rootSlots: null,
  };
  return request;
}
```

`request.trackedPostpones`를 채워 **"이 렌더는 prerendering 모드"**임을 켠다. 이 객체가 있으면 Fizz는 컴포넌트가 `postpone`(예: 데이터가 빌드 타임엔 없어 나중으로 미루기)할 때 그 "구멍"의 위치를 `trackedPostpones`에 기록해 둔다. 일반 렌더라면 postpone은 그냥 client-render 처리되겠지만, prerender 모드에서는 **나중에 이어서 완성할 수 있도록 좌표를 남긴다**.

### getPostponedState — 끝났는지 / 이어야 하는지

`onAllReady` 안에서 결과를 만들 때, postpone 여부를 `getPostponedState`로 환산한다.

```js
const result: StaticResult = {
  postponed: getPostponedState(request),
  prelude: stream,
};
```

`getPostponedState`(`ReactFizzServer.js`)의 앞부분이 핵심 분기다.

```js
export function getPostponedState(request: Request): null | PostponedState {
  const trackedPostpones = request.trackedPostpones;
  if (
    trackedPostpones === null ||
    (trackedPostpones.rootNodes.length === 0 &&
      trackedPostpones.rootSlots === null)
  ) {
    // Reset. Let the flushing behave as if we completed the whole document.
    request.trackedPostpones = null;
    return null;
  }
  ...
  return { nextSegmentId, rootFormatContext, progressiveChunkSize,
           resumableState, replayNodes, replaySlots };
}
```

미뤄둔 구멍이 하나도 없으면(`rootNodes`가 비어 있고 `rootSlots`도 없음) **`null`을 반환**한다 — "문서를 통째로 완성했다, 이어서 할 게 없다"는 뜻이다. 구멍이 있으면 재개에 필요한 모든 정보(`resumableState`, `replayNodes` 등)를 담은 `PostponedState`를 돌려준다. 즉 호출자는 결과의 `postponed`가 `null`인지로 **"완전한 정적 HTML"인지 "이어서 resume해야 하는 부분 출력"인지** 판별한다.

### resumeAndPrerender — 미뤄둔 부분을 마저 prerender

`prerender`가 `postponed`(non-null)를 돌려줬다면, 나중에(데이터가 준비됐을 때) 그걸 들고 `resumeAndPrerender`를 부른다.

```js
const request = resumeAndPrerenderRequest(
  children,
  postponedState,
  resumeRenderState(postponedState.resumableState, undefined),
  options ? options.onError : undefined,
  onAllReady,
  ...
  onFatalError,
);
```

`createPrerenderRequest` 대신 `resumeAndPrerenderRequest`를 쓴다. 이것은 내부적으로 `resumeRequest`(저장된 `postponedState`에서 렌더를 이어 시작) 위에 다시 `trackedPostpones`를 얹은 것이다(`ReactFizzServer.js`).

```js
export function resumeAndPrerenderRequest(...): Request {
  const request = resumeRequest(children, postponedState, renderState, ...);
  // Start tracking postponed holes during this render.
  request.trackedPostpones = { workingMap: new Map(), rootNodes: [], rootSlots: null };
  return request;
}
```

`RenderState`도 새로 만들지 않고 `resumeRenderState(postponedState.resumableState, ...)`로 **이전 렌더의 자원 상태를 복원**한다. 흐름의 나머지(onAllReady → ReadableStream → `{postponed, prelude}`)는 `prerender`와 동일하다. 그래서 결과도 다시 `{postponed, prelude}`다 — 한 번 더 미뤄졌으면 또 resume할 수 있다. **prerender → (부분 출력 + postponed) → resumeAndPrerender → ...** 의 단계적 정적 생성 파이프라인이 이렇게 성립한다.

> 정적 prerender가 만든 `prelude`/`postponed`를 받아 **런타임에 동적 부분을 채워 스트리밍**하는 `resume`/`resumeToPipeableStream`은 스트리밍 챕터의 영역이다. 여기서는 "정적 단계가 무엇을 남기는가"까지만 본다.

## 환경별 fork와 stable 진입점 — 무엇을 노출하나

prerender 갈래는 출력 매체(Web Stream vs Node Stream)에 따라 파일이 갈린다. 구현은 거의 같고 **destination을 무엇으로 감싸느냐만 다르다.**

```
 ReactDOMFizzStaticBrowser.js   prerender, resumeAndPrerender
   └ ReadableStream (Web)        pull → startFlowing(request, controller)

 ReactDOMFizzStaticEdge.js      prerender, resumeAndPrerender
   └ ReadableStream (Web)        Browser와 사실상 동일 (Edge 런타임용)

 ReactDOMFizzStaticNode.js      prerender, prerenderToNodeStream,
   ├ ReadableStream (Web)         resumeAndPrerender, resumeAndPrerenderToNodeStream
   └ Readable (Node)            "가짜 Writable"로 Readable에 push
```

Node판만 출력 형태가 두 가지다. `prerenderToNodeStream`은 Node의 `Readable`을 prelude로 내는데, Fizz는 `Writable`을 기대하므로 어댑터를 끼운다.

```js
// ReactDOMFizzStaticNode.js
function createFakeWritableFromReadable(readable: any): Writable {
  // The current host config expects a Writable so we create
  // a fake writable for now to push into the Readable.
  return {
    write(chunk) { return readable.push(chunk); },
    end() { readable.push(null); },
    destroy(error) { readable.destroy(error); },
  } as any;
}
```

`write`가 곧 `readable.push`다 — Fizz가 보기엔 Writable이지만 실제로는 Readable에 데이터를 밀어 넣는다. (Web Stream 쪽도 `createFakeWritableFromReadableStreamController`로 같은 어댑터 패턴을 쓴다.) 이런 어댑터 차이를 빼면 Browser/Edge/Node의 `prerender` 본문은 동일하다.

### 진입점 파일이 가리는 것과 노출하는 것

사용자가 실제로 import하는 `static.*.js`는 **얇은 재노출 파일**이다.

```js
// static.browser.js
export { prerender, resumeAndPrerender, version } from './src/server/react-dom-server.browser';

// static.edge.js → react-dom-server.edge
// static.js       → export * from './static.node'
// static.node.js  → require('./src/server/react-dom-server.node').prerender ...  (지연 로드)
```

`static.node.js`만 `require(...)` 지연 로드 형태인데, 주석대로 "테스트에서만 쓰이며 host config 세트를 올바르게 고르기 위해" 늦게 로드한다. 어느 쪽이든 사용자에게 보이는 정적 API는 **`prerender`(+Node는 `prerenderToNodeStream`)와 그 resume 짝**이다.

여기서 중요한 게 **stable vs experimental 게이트**다. npm 배포에서 안정 채널이 가리키는 진입은 `react-dom-server.*.stable.js`이고, 이 파일들이 **수동으로 노출 목록을 추린다**.

```js
// react-dom-server.browser.stable.js
export { renderToReadableStream, resume, version } from './ReactDOMFizzServerBrowser.js';
export { prerender, resumeAndPrerender } from './ReactDOMFizzStaticBrowser.js';

// react-dom-server.node.stable.js
export { renderToPipeableStream, renderToReadableStream, resume,
         resumeToPipeableStream, version } from './ReactDOMFizzServerNode.js';
export { prerenderToNodeStream, prerender,
         resumeAndPrerender, resumeAndPrerenderToNodeStream } from './ReactDOMFizzStaticNode.js';
```

`.stable.js`에 이름이 적혀 있으면 안정 API, 빠지면 실험 전용이다. **`prerender`·`prerenderToNodeStream`·`resumeAndPrerender`(+Node판)는 stable 목록에 올라 있어 안정 채널에서도 노출된다.** 반면 실험 전용 함수들은 `.stable.js`가 의도적으로 빼서 가린다(같은 구현 파일에 들어 있어도 stable 진입이 re-export하지 않으면 사용자에게 안 보인다).

한편 **`renderToString`/`renderToStaticMarkup`은 이 `static`/`server.*.stable` 라인이 아니라 별도 `server`(=`server.browser`/`server.node`) 진입에 산다.** `server.browser.js`/`server.node.js`가 `ReactDOMLegacyServer*`의 두 함수를 `require`로 노출한다. 즉 같은 react-dom이라도 **정적 prerender는 `react-dom/static*` 진입, 레거시 문자열은 `react-dom/server*` 진입**으로 갈린다 — 둘은 패키지 안에서 완전히 분리된 모듈 트리다.

## 설계 포인트 / 확장점

- **하나의 Fizz, 두 출력 전략.** renderToString과 prerender는 같은 엔진을 정반대로 쓴다. 전자는 "렌더 → 즉시 `abort` → 한 번 flush"로 **기다리지 않는 동기 의미**를, 후자는 "`onAllReady`까지 대기 → flush"로 **전부 완성된 정적 산출물**을 만든다. 멈추는 시점이 API의 성격을 결정한다.
- **abort의 두 얼굴.** 같은 `abort(request, reason)`가 renderToString에서는 "pending을 버리고 client-render 표시만 남기는" 정상 경로이고, prerender의 `ReadableStream.cancel`에서는 "소비자가 취소했으니 정리"하는 경로다. Fizz의 abort는 "미완 경계를 client-rendered로 전환"이라는 한 가지 의미지만, 호출 맥락이 용도를 바꾼다.
- **prerendering 모드 = `trackedPostpones` 한 객체.** `createPrerenderRequest`/`resumeAndPrerenderRequest`가 일반 요청과 다른 점은 `request.trackedPostpones`를 켜는 것뿐이다. 이 플래그가 postpone를 client-render가 아니라 "재개 가능한 구멍"으로 기록하게 만들고, `getPostponedState`가 그걸 `PostponedState`로 직렬화한다. **부분 정적 생성 → resume**의 토대가 이 한 객체에 있다.
- **fork는 출력 매체에서만.** Browser/Edge/Node 구현 차이는 prelude를 `ReadableStream`(Web)으로 낼지 `Readable`(Node)로 낼지, 그리고 그걸 위한 "가짜 Writable" 어댑터뿐이다. 렌더 로직 자체는 동일하다.
- **stable 게이트는 re-export 목록.** 런타임 if가 아니라 `*.stable.js`가 노출할 이름을 손으로 추리는 방식이다. `prerender` 계열은 stable에 올라 공개됐고, 실험 함수는 같은 구현 파일에 있어도 stable 진입이 가린다. `renderToString`/`renderToStaticMarkup`은 아예 다른 `server` 진입에 산다.

## 정리

`react-dom`의 비스트리밍 서버 렌더링은 두 갈래다. **renderToString/renderToStaticMarkup**는 `ReactDOMLegacyServerImpl`의 `renderToStringImpl` 하나로, `ReactFizzConfigDOMLegacy`(generateStaticMarkup로 마크업 모드 전환)를 써 Fizz를 동기로 돌린 뒤, pending 작업을 **즉시 `abort`하고 `startFlowing`으로 문자열 destination에 한 번에 모은다**. 셸이 suspend하면 throw하는 게 이 레거시 API의 본질적 제약이다. **prerender/prerenderToNodeStream(+resumeAndPrerender)**은 `createPrerenderRequest`로 `trackedPostpones`를 켜 prerendering 모드로 돌리고, **`onAllReady`까지 기다려** 완성된 prelude와 `getPostponedState`가 만든 `PostponedState`를 함께 낸다 — `postponed`가 `null`이면 완전한 정적 HTML, 아니면 `resumeAndPrerender`로 이어 완성한다. 진입점 차원에서는 `react-dom/static*`이 prerender 계열을, `react-dom/server*`이 레거시 문자열을 노출하며, `*.stable.js`가 re-export 목록으로 stable/experimental을 가른다(prerender 계열은 stable에 공개).
