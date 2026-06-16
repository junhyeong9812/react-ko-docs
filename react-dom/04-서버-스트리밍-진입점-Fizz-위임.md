# 04. 서버 스트리밍 진입점 — renderToReadableStream·renderToPipeableStream과 Fizz 위임

> React 19.3.0 (main 브랜치) 기준 · `react-dom/server` 스트리밍 렌더러

## 무엇을 / 왜

서버 컴포넌트를 HTML로 그려 브라우저에 흘려보내는 일은 `react-dom`이 직접 하지 않는다. 실제 SSR 렌더 엔진은 **Fizz**라는 이름으로 `react-server` 패키지(`ReactFizzServer.js`)에 들어 있고, `react-dom/server`는 그 엔진을 **DOM용으로 설정하고, 실행 환경(브라우저/Node/Edge/Bun)에 맞는 스트림으로 감싸는 얇은 어댑터 층**이다.

이 챕터가 답하는 질문은 세 가지다.

1. `renderToReadableStream`·`renderToPipeableStream`을 호출하면 무슨 일이 일어나며, 그게 어떻게 Fizz 엔진(`createRequest`/`startWork`/`startFlowing`/`stopFlowing`/`abort`)으로 위임되는가?
2. DOM이라는 "포맷"은 어떻게 주입되는가? (`react-dom-bindings`의 `createResumableState`·`createRenderState`·`createRootFormatContext`)
3. 똑같은 Fizz 코어를 쓰면서 왜 진입점이 browser/node/edge/bun **네 벌**로 갈라지는가? (스트림 어댑터의 차이)

Fizz 엔진 내부(Task·Segment·`flushCompletedQueues`)는 이 챕터의 범위가 아니다 — 그건 `react-server` 모듈 쪽에서 다루고, 여기서는 **경계와 위임**만 본다.

## 핵심 모듈 — 4겹 위임 구조

`react-dom/server`의 스트리밍 API는 한 함수를 호출하기까지 네 겹을 지난다.

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │ ① 공개 진입점 (테스트용 lazy 로더)                                      │
 │   packages/react-dom/server.browser.js / server.node.js               │
 │                          / server.edge.js / server.bun.js / server.js │
 │   · "This file is only used for tests" — require()로 ②를 지연 로드     │
 │   · 실제 빌드는 ②를 직접 entryPoint로 묶는다 (inlinedHostConfigs)       │
 └───────────────────────────────┬──────────────────────────────────────┘
                                  │ require('./src/server/react-dom-server.<env>')
                                  ▼
 ┌──────────────────────────────────────────────────────────────────────┐
 │ ② 환경별 집약 re-export                                                 │
 │   src/server/react-dom-server.browser.js / .node.js / .edge.js / .bun  │
 │   · export * from ReactDOMFizzServer<Env>  (스트리밍)                   │
 │   · + prerender / resumeAndPrerender (정적 — ReactDOMFizzStatic*, 별챕) │
 └───────────────────────────────┬──────────────────────────────────────┘
                                  │
                                  ▼
 ┌──────────────────────────────────────────────────────────────────────┐
 │ ③ 환경별 스트림 어댑터  ★ 이 챕터의 본체                                 │
 │   ReactDOMFizzServerBrowser.js  renderToReadableStream / resume        │
 │   ReactDOMFizzServerEdge.js     renderToReadableStream / resume        │
 │   ReactDOMFizzServerBun.js      renderToReadableStream                 │
 │   ReactDOMFizzServerNode.js     renderToPipeableStream /               │
 │                                 renderToReadableStream / resume(+Node)  │
 └──────────────┬───────────────────────────────────┬───────────────────┘
                │ Fizz 코어 호출                       │ DOM 포맷 주입
                ▼                                     ▼
 ┌──────────────────────────────┐    ┌──────────────────────────────────┐
 │ ④a react-server / Fizz 엔진   │    │ ④b react-dom-bindings             │
 │   ReactFizzServer.js          │    │   ReactFizzConfigDOM.js           │
 │   createRequest / resumeRequest│    │   createResumableState            │
 │   startWork                    │    │   createRenderState               │
 │   startFlowing / stopFlowing   │    │   createRootFormatContext         │
 │   abort                        │    │   resumeRenderState               │
 │  (호스트 무관 SSR 알고리즘)     │    │  (DOM 전용 포맷·부트스트랩 설정)    │
 └──────────────────────────────┘    └──────────────────────────────────┘
```

핵심은 **④a Fizz 엔진은 DOM을 모른다**는 것이다. 엔진은 "어떤 포맷의 청크를 어떻게 만들지"를 `react-dom-bindings`가 만들어 넘긴 `resumableState`·`renderState`·`rootFormatContext` 세 객체로부터 받는다. 이는 `react-reconciler`가 호스트를 `ReactFiberConfig.*`로 분리하는 것과 같은 패턴 — **렌더 알고리즘과 호스트 포맷의 경계**다.

### ① 공개 진입점은 "테스트용" lazy 로더

네 파일 모두 머리에 같은 주석을 달고 있다 (`packages/react-dom/server.browser.js`).

```js
// This file is only used for tests.
// It lazily loads the implementation so that we get the correct set of host configs.

export function renderToReadableStream() {
  return require('./src/server/react-dom-server.browser').renderToReadableStream.apply(
    this,
    arguments,
  );
}
```

`require`를 함수 호출 시점까지 미루는 이유가 주석에 있다 — 빌드마다 다른 host config fork로 컴파일되므로, 모듈 로드 시점에 잘못된 fork를 끌어오지 않도록 **호출 시점에 올바른 구현을 묶는다.** 실제 배포 번들은 이 shim을 거치지 않고 `inlinedHostConfigs.js`의 `entryPoints`에 `react-dom-server.browser.js`(②)를 직접 올린다. `server.js`는 한 줄 `export * from './server.node'`로 Node를 기본으로 삼는다.

### ③ 환경별 어댑터가 노출하는 함수 매트릭스

같은 Fizz 코어 위에 환경마다 노출하는 함수가 다르다. `server.*.js`(①)가 실제로 re-export하는 것을 기준으로 정리하면:

```
                   │ renderTo       │ renderTo        │            │ legacy
 진입점             │ ReadableStream │ PipeableStream  │ resume     │ renderToString
───────────────────┼────────────────┼─────────────────┼────────────┼───────────────
 server.browser    │      ✓         │       ✗         │  resume    │  ✓ (Browser)
 server.edge       │      ✓         │       ✗         │  resume    │  ✓ (Browser)
 server.bun        │      ✓         │  ✓ (←Node)      │  resume    │  ✓ (Browser)
 server.node       │      ✓         │  ✓             │ resume +   │  ✓ (Node)
 (= server.js)     │  (fake Writable)│ (네이티브)      │ resumeTo.. │
```

- **web 계열(browser/edge/bun)**: 웹 표준 `ReadableStream`을 돌려주는 `renderToReadableStream`이 1순위 API다. `pipe`는 없다 — Node `Writable`이 없는 환경이기 때문.
- **node**: `renderToPipeableStream`(Node `Writable`로 pipe)이 1순위이고, 웹 스트림도 가짜 `Writable` 어댑터로 함께 제공한다.
- **bun**: 스트리밍은 자기 파일(`ReactDOMFizzServerBun.js`)의 `renderToReadableStream`만 쓰고, `renderToPipeableStream`·`resume`은 **Node 구현을 그대로 가져다 re-export**한다 (`src/server/react-dom-server.bun.js`):

```js
export * from './ReactDOMFizzServerBun.js';
export {
  renderToPipeableStream,
  resumeToPipeableStream,
  resume,
} from './ReactDOMFizzServerNode.js';
```

## 동작 흐름 1 — renderToReadableStream (web)

`ReactDOMFizzServerBrowser.js`의 `renderToReadableStream`이 대표 흐름이다. Promise를 돌려주되, 그 Promise는 **셸(shell, 최초 동기 콘텐츠)이 준비됐을 때** resolve된다.

```
 renderToReadableStream(children, options)
   │  return new Promise((resolve, reject) => {
   │
   │  ┌─ allReady = new Promise(onAllReady=res, onFatalError=rej)  ← 전체 완료 신호
   │
   │  ① DOM 포맷 주입 (react-dom-bindings)
   │     resumableState  = createResumableState(identifierPrefix, externalRuntimeSrc,
   │                                            bootstrapScriptContent/Scripts/Modules)
   │     renderState     = createRenderState(resumableState, nonce, ..., onHeaders, ...)
   │     rootFormatContext = createRootFormatContext(namespaceURI)
   │
   │  ② Fizz Request 생성
   │     request = createRequest(children, resumableState, renderState,
   │                             rootFormatContext, progressiveChunkSize, onError,
   │                             onAllReady, onShellReady, onShellError, onFatalError,
   │                             formState)
   │
   │  ③ signal 배선 (abort)
   │     if signal.aborted → abort(request, reason)
   │     else signal.addEventListener('abort', () => abort(request, reason))
   │
   │  ④ startWork(request)         ← 렌더 시작 (microtask로 performWork 예약)
   └─ })
        │
        │  …Fizz가 셸을 다 그리면 onShellReady() 콜백…
        ▼
   onShellReady()
     │  stream = new ReadableStream({ type:'bytes',
     │             pull:   ctrl => startFlowing(request, ctrl),   ← 소비자가 당길 때 flush
     │             cancel: rsn  => { stopFlowing(request); abort(request, rsn); } },
     │           {highWaterMark: 0})
     │  stream.allReady = allReady
     │  resolve(stream)          ← 여기서 호출자의 await가 풀린다
     ▼
   (소비자가 stream을 읽음 → pull → startFlowing → Fizz가 청크를 controller.enqueue)
        │
        │  …모든 Suspense 경계까지 완료되면…
        ▼
   onAllReady() → allReady resolve
```

흐름의 요점:

- **resolve 시점 = 셸 준비.** Promise는 전체 렌더가 끝날 때가 아니라 `onShellReady`에서 풀린다. 그래서 호출자는 셸 HTML을 즉시 받아 흘려보내고, 나머지 Suspense 콘텐츠는 스트림으로 뒤따라 받는다.
- **`stream.allReady`** 는 "모든 경계까지 완료"를 알리는 별도 Promise다. SSG처럼 전부 기다려야 할 때 `await stream.allReady`를 쓴다. 셸이 실패하면(`onShellError`) `allReady.catch(()=>{})`로 중복 거부를 삼켜 `UnhandledPromiseRejection`을 막고 바깥 Promise만 reject한다.
- **백프레셔는 pull 기반.** `highWaterMark: 0`이라 소비자가 읽을 때마다 `pull`이 불려 `startFlowing`이 한 덩이씩 내보낸다. 메인 스레드를 막지 않는다.

## 동작 흐름 2 — renderToPipeableStream (Node)

Node는 웹 스트림이 아니라 **Node `Writable`로 pipe**하는 명령형 API다. Promise도 아니다 — 동기적으로 `{pipe, abort}` 핸들을 즉시 돌려준다 (`ReactDOMFizzServerNode.js`).

```
 renderToPipeableStream(children, options)
   │  request = createRequestImpl(children, options)   ← ①+② 묶음 (아래 참고)
   │  startWork(request)                               ← 즉시 렌더 시작
   │  return {
   │    pipe(destination) {
   │       if (hasStartedFlowing) throw "한 스트림에만 pipe 가능"
   │       hasStartedFlowing = true
   │       prepareForStartFlowingIfBeforeAllReady(request)  ← early preload 기회
   │       startFlowing(request, destination)               ← Writable로 쓰기 시작
   │       destination.on('drain',  () => startFlowing(request, destination)) ← 재개
   │       destination.on('error',  () => { stopFlowing; abort })
   │       destination.on('close',  () => { stopFlowing; abort })
   │       return destination
   │    },
   │    abort(reason) { abort(request, reason) }
   │  }
```

web 흐름과의 차이가 환경 어댑터의 본질을 보여준다.

- **`onShellReady` 콜백 대신 명령형 `pipe`.** 호출자가 직접 `res`(HTTP 응답 등) Node `Writable`을 `pipe`에 넘긴다. 푸시 기반이라 `'drain'` 이벤트로 백프레셔를 처리한다 — 버퍼가 비면 `startFlowing`을 다시 불러 재개한다.
- **`prepareForStartFlowingIfBeforeAllReady`** 는 Node 전용이다. `renderToPipeableStream`만이 셸 완료 **전에** 흐름을 시작할 수 있어서, DOM 렌더러가 early preload를 한 번 내보낼 기회를 흘리지 않도록 방어적으로 호출한다(`ReactFizzServer.js`의 주석이 "Node only"임을 명시).
- **`createRequestImpl`** 이 ①(포맷 주입)+②(`createRequest`)를 한 헬퍼로 묶는다. web의 `renderToReadableStream`이 인라인으로 펼쳐 둔 것과 같은 내용이다.

### Node의 renderToReadableStream — 가짜 Writable

Node 빌드도 웹 `ReadableStream`을 제공하는데, Fizz의 Node host config는 `Destination`을 `Writable`로 기대한다. 그래서 web 컨트롤러를 **`Writable`처럼 보이게 감싼다** (`ReactDOMFizzServerNode.js`).

```js
function createFakeWritableFromReadableStreamController(controller) {
  return {
    write(chunk) {
      if (typeof chunk === 'string') chunk = textEncoder.encode(chunk);
      controller.enqueue(chunk);
      return true;     // 웹 스트림은 백프레셔가 없으니 항상 더 써도 됨
    },
    end() { controller.close(); },
    destroy(error) { controller.error?.(error) ?? controller.close(); },
  };
}
```

이 어댑터 덕에 Fizz 엔진은 `startFlowing(request, writable)`만 부르면 되고, 안에서 일어나는 `controller.enqueue`는 모른다. **하나의 엔진, 환경별 Destination shim** — 이게 fork의 핵심 동기다.

## 핵심 함수

### Fizz 코어로의 위임 (react-server/src/ReactFizzServer.js)

어댑터가 부르는 Fizz 함수는 다섯 개뿐이다. 각각 "무엇을 하는가"만 짚는다.

- **`createRequest(children, resumableState, renderState, rootFormatContext, progressiveChunkSize, onError, onAllReady, onShellReady, onShellError, onFatalError, formState)`** — SSR 한 번의 모든 상태를 담은 `Request` 객체를 만들고 루트 Task/Segment를 세운다. 콜백 4종(`onShellReady`/`onShellError`/`onAllReady`/`onFatalError`)이 어댑터와 엔진을 잇는 신호선이다.
- **`startWork(request)`** — 렌더를 시동한다. `scheduleMicrotask`로 `performWork`를 예약하고, 상태를 `OPENING→OPEN`으로 올린 뒤 초기 작업 후 early preload를 내보낸다. 즉 **렌더는 비동기로 시작**한다(호출 직후 메인 스레드를 막지 않음).
- **`startFlowing(request, destination)`** — `request.destination`을 지정하고 완성된 큐를 `flushCompletedQueues`로 그 destination에 흘린다. 이미 흐르는 중이거나(`destination !== null`) 닫혔으면 무시한다. **"청크를 실제 스트림으로 밀어내는" 펌프.**
- **`stopFlowing(request)`** — `request.destination = null` 한 줄. 흐름을 **일시 정지**할 뿐 렌더를 끝내지 않는다(소비자가 cancel하거나 백프레셔 시).
- **`abort(request, reason)`** — 대기 중인 모든 Suspense 경계를 클라이언트 렌더 모드로 떨어뜨리고 렌더를 조기 종료한다. `request.aborted` 가드로 **렌더당 최대 한 번**만 효과가 있다.

### DOM 포맷 주입 (react-dom-bindings/src/server/ReactFizzConfigDOM.js)

네 어댑터가 동일하게 부르는 세 함수가 "DOM이라는 포맷"의 전부다.

- **`createResumableState(identifierPrefix, externalRuntimeSrc, bootstrapScriptContent, bootstrapScripts, bootstrapModules)`** — 부트스트랩 스크립트/모듈, 식별자 prefix 등 **재개(resume) 가능한 상태**를 만든다. prerender 후 `resume`이 이 상태를 직렬화/복원한다.
- **`createRenderState(resumableState, nonce, externalRuntimeSrc, importMap, onHeaders, maxHeadersLength)`** — 이번 렌더에서 청크를 만들 때 필요한 휘발 상태(nonce, import map, 헤더 콜백 등).
- **`createRootFormatContext(namespaceURI)`** — 루트의 초기 삽입 모드를 정한다. SVG/MathML 네임스페이스면 그 모드로, 아니면 `ROOT_HTML_MODE`로 시작한다.

```js
export function createRootFormatContext(namespaceURI?: string): FormatContext {
  const insertionMode =
    namespaceURI === 'http://www.w3.org/2000/svg'
      ? SVG_MODE
      : namespaceURI === 'http://www.w3.org/1998/Math/MathML'
        ? MATHML_MODE
        : ROOT_HTML_MODE;
  return createFormatContext(insertionMode, null, NO_SCOPE, null);
}
```

이 `FormatContext`가 트리를 내려가며 자식 태그마다 갱신되어(`getChildFormatContext`), Fizz가 `<svg>`·`<select>`·`<table>` 같은 문맥별로 올바른 HTML을 뱉게 한다. 엔진은 이 규칙을 모르고, 전부 이 config 객체에 위임한다.

## 설계 포인트 / 확장점

- **fork의 두 층위를 구분하라.** 이 챕터의 어댑터 파일들(`ReactDOMFizzServerBrowser.js` vs `Edge.js`)은 **거의 바이트 단위로 동일한 별도 파일**이다. 진짜 환경 차이는 이 파일이 import하는 `react-server`의 `Destination`/`ReactServerStreamConfig`가 **빌드 시 fork로 교체**되는 데서 온다: `dom-browser → ReactServerStreamConfigBrowser`(`Destination = ReadableStreamController`), `dom-edge → ...Edge`, `dom-node → ...Node`(`Destination = Writable`), `dom-bun → ...Bun`. 즉 "런타임 if 분기"가 아니라 **파일 교체 fork**다(`scripts/shared/inlinedHostConfigs.js`).
- **Destination이 스트림 모양을 가른다.** Browser/Edge는 `type:'bytes'`·`highWaterMark:0` web 바이트 스트림에 컨트롤러를 그대로 `Destination`으로 넘긴다. Bun은 `type:'direct'`·`highWaterMark:2048`로 자기 직결 스트림을 쓴다. Node는 `Writable` 푸시 모델이라 `pipe`+`drain`, 웹이 필요하면 가짜 `Writable`로 우회한다.
- **셸 vs 전체 — 두 개의 완료 신호.** `onShellReady`(또는 `pipe` 가능 시점)는 "지금 흘려보낼 게 있다", `allReady`/`onAllReady`는 "끝까지 다 됐다". 스트리밍 SSR은 전자로 TTFB를 줄이고, 정적 생성은 후자를 기다린다.
- **abort는 두 경로로 들어온다.** web은 표준 `AbortSignal`(`options.signal`)을 `abort(request, reason)`에 배선한다. Node `pipe`는 destination의 `'error'`/`'close'` 이벤트를 `stopFlowing + abort`로 잇고, 핸들의 `abort(reason)`로도 받는다. 어느 경로든 종착지는 같은 Fizz `abort`다.
- **onHeaders 어댑터 차이.** web 어댑터는 Fizz가 주는 `HeadersDescriptor`를 `new Headers(...)`로 감싸 콜백에 넘긴다(웹 표준 `Headers` 기대). Node는 descriptor를 그대로 전달한다 — 같은 엔진 출력에 환경별 포장만 다르다.
- **resume/prerender는 별개 파이프라인.** `resume`·`resumeToPipeableStream`은 `resumeRequest`+`resumeRenderState`로 prerender가 남긴 `PostponedState`를 이어 그린다. 정적 prerender(`prerender`/`prerenderToNodeStream`)는 `ReactDOMFizzStatic*.js`가 담당하며 이 챕터의 스트리밍과 짝을 이룬다(다른 챕터 참조).

## 정리

`react-dom/server`의 스트리밍 API는 자체 렌더 엔진이 없다. 공개 진입점(`server.<env>.js`)은 테스트용 lazy 로더이고, 실제 구현은 `ReactDOMFizzServer<Env>.js` 네 어댑터가 **`react-server`의 Fizz 엔진**(`createRequest`→`startWork`→`startFlowing`/`stopFlowing`→`abort`)에 위임한다. DOM이라는 포맷은 `react-dom-bindings`의 `createResumableState`·`createRenderState`·`createRootFormatContext` 세 객체로 엔진에 주입된다. 환경 차이는 코어가 아니라 **스트림 어댑터와 빌드 시 교체되는 `Destination` fork**에 있다 — web은 `ReadableStream`(pull, `onShellReady`로 resolve), Node는 `Writable`(push, `pipe`/`drain`), Bun은 direct 스트림, 그리고 Node는 가짜 `Writable`로 웹 스트림까지 메운다. 셸 준비(`onShellReady`)와 전체 완료(`allReady`)라는 두 신호가 스트리밍 SSR의 점진적 전송을 가능하게 한다.
