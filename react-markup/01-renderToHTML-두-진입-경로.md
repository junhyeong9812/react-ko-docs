# 01. renderToHTML: 비스트리밍으로 완성 HTML 뽑아내기

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-markup@19.3.0`

## 무엇을 / 왜

`react-dom`의 `renderToString`·`renderToReadableStream`은 **브라우저에서 하이드레이션(hydration)될 것을 전제로** HTML을 만든다. 그래서 Suspense 경계마다 클라이언트 렌더링으로 넘어갈 수 있는 주석 마커, 부트스트랩 스크립트, 세그먼트 재조립 명령 같은 군더더기가 섞여 들어간다. 이메일 본문이나 RSS/Atom 피드처럼 **하이드레이션이 영영 일어나지 않는** 출력에는 이런 마커가 전부 쓰레기다.

`react-markup`은 이 틈을 메운다. `package.json`의 description이 성격을 그대로 요약한다.

```json
"description": "React package generating embedded markup such as e-mails with support for Server Components.",
```

이 패키지가 노출하는 단 하나의 핵심 API가 `experimental_renderToHTML`이다. 이름이 말하듯 스트림이 아니라 **`Promise<string>`을 반환한다** — 청크를 흘려보내는 게 아니라, 전부 모아 완성된 HTML 문자열 하나로 돌려준다. README의 사용 예가 이 비동기 성격을 강조한다.

```js
const htmlString = await renderToHTML(<EmailTemplate name={name} />);
```

이 챕터는 두 가지를 파고든다. 첫째, **어떻게 스트리밍 엔진(Fizz)을 비스트리밍 모드로 길들여 `Promise<string>`을 만드는가.** 둘째, 똑같은 이름의 함수가 **두 개의 fork**(기본 빌드 / react-server 빌드)로 갈라져, 한쪽은 Fizz만 쓰고 다른 한쪽은 Flight 파이프라인을 앞에 붙여 Server Component를 처리하는 차이다. 마크업 출력의 instruction-free 동작을 만드는 호스트 설정(`ReactFizzConfigMarkup`)은 별도 챕터에서 다루고, 여기서는 두 진입 경로의 골격에 집중한다.

## 핵심 모듈 / 파일

`react-markup`은 파일 수가 적지만, **빌드 채널과 조건부 export가 어느 파일을 진입점으로 고르는가**가 전부다.

```
packages/react-markup/
│
├── package.json
│     exports["."] = {
│        "react-server": "./react-markup.react-server.js",   ← RSC 런타임 조건
│        "default":      "./index.js"                         ← 그 외 전부
│     }
│
├── index.js                       → export * from './src/ReactMarkupClient'
├── react-markup.react-server.js   → export * from './src/ReactMarkupServer'
│
└── src/
    ├── ReactMarkupClient.js          ★ 기본 fork — Fizz만 (Server Component 불가)
    ├── ReactMarkupServer.js          ★ react-server fork — Flight→Flight→Fizz
    │
    ├── ReactMarkupClient.stable.js   ☠ stable 채널이 고르면 throw
    ├── ReactMarkupServer.stable.js   ☠ stable 채널이 고르면 throw
    │
    └── ReactFizzConfigMarkup.js      Fizz 호스트 설정 (다른 챕터)
```

진입점이 결정되는 단계는 두 축이 곱해진다.

- **조건부 export (런타임/번들러)**: Node의 `"react-server"` 컨디션(예: RSC 서버 런타임, `--conditions react-server`)이 켜져 있으면 `react-markup.react-server.js`가, 아니면 `index.js`가 선택된다. 즉 **Server Component를 다룰 수 있느냐**가 여기서 갈린다.
- **릴리스 채널 fork (빌드 시)**: `scripts/rollup/build.js`의 `resolveEntryFork`가 `__EXPERIMENTAL__` 여부로 진입 파일명을 바꿔치기한다. `react-markup`은 experimental 전용 패키지라, stable 채널로 빌드를 시도하면 `.stable.js`가 골라져 즉시 throw 한다(아래 §설계 포인트).

```
                         import 'react-markup'
                                  │
            ┌─────────────────────┴─────────────────────┐
   "react-server" 컨디션 ON                      그 외 (브라우저/일반 Node)
            │                                            │
            ▼                                            ▼
  react-markup.react-server.js                       index.js
            │                                            │
            ▼                                            ▼
     ReactMarkupServer.js                        ReactMarkupClient.js
   Flight 서버→Flight 클라이언트→Fizz                  Fizz 단독
```

## 동작 흐름 1 — 기본 fork (`ReactMarkupClient.js`): Fizz를 버퍼에 가두기

가장 단순한 경로부터 본다. Server Component가 없는 평범한 엘리먼트 트리를 HTML로 만드는 경우다. `experimental_renderToHTML`은 통째로 `new Promise(...)` 안에서 돈다.

```
 renderToHTML(children, options)
      │  new Promise((resolve, reject) => {
      │
      │   buffer = ''                               ← HTML이 쌓일 곳
      │   fizzDestination = { push, destroy }       ← Fizz가 쓸 "출력구"
      │
      │   createResumableState / createRenderState / createRootFormatContext
      │   fizzRequest = createFizzRequest(children, ..., handleError, ...)
      │
      │   if (options.signal) → abort 리스너 등록
      │
      ▼
   startFizzWork(fizzRequest)            ← 트리를 렌더 (청크 생성)
      │
      ▼
   startFizzFlowing(fizzRequest, fizzDestination)
      │      Fizz가 완성된 청크를 destination.push(chunk)로 밀어냄
      │      ┌─────────────────────────────────────────┐
      │      │ push(chunk):                            │
      │      │   chunk !== null → buffer += chunk      │  (계속 누적)
      │      │   chunk === null → resolve(buffer)      │  (끝! 약속 이행)
      │      └─────────────────────────────────────────┘
      ▼
   Promise<string> 이행
```

핵심은 **Fizz의 `Destination` 인터페이스를 메모리 버퍼로 구현했다**는 점이다. 보통 `react-dom/server`에서는 이 destination이 Node의 `Writable`이나 Web `ReadableStream` 컨트롤러다. 여기서는 그냥 문자열이다.

```js
let buffer = '';
const fizzDestination = {
  push(chunk: string | null): boolean {
    if (chunk !== null) {
      buffer += chunk;
    } else {
      // null indicates that we finished
      resolve(buffer);
    }
    return true;
  },
  destroy(error: mixed) {
    reject(error);
  },
};
```

Fizz는 출력할 게 생길 때마다 `push(chunk)`를 부르고, **더 흘려보낼 게 없으면 `push(null)`로 종료를 알린다.** 이 `null` 신호가 비스트리밍 패턴의 경첩이다 — 스트림이라면 "스트림을 닫아라"였을 신호를, 여기서는 "이제 버퍼가 완성됐다, 약속을 이행하라"(`resolve(buffer)`)로 해석한다. `push`가 항상 `true`를 반환하는 것도 의미가 있다. Fizz에게 "backpressure 없음, 계속 밀어도 된다"고 알리는 것이라, Fizz는 한 번에 끝까지 렌더해 버린다.

이 "한 번에 끝까지"를 보장하는 또 하나의 장치가 `createFizzRequest`에 넘기는 `progressiveChunkSize` 인자다.

```js
const fizzRequest = createFizzRequest(
  children,
  resumableState,
  createRenderState(/* ... */),
  createRootFormatContext(),
  Infinity,        // ← progressiveChunkSize
  handleError,
  /* onAllReady, onShellReady, ... 전부 undefined */
);
```

다섯 번째 인자(`packages/react-server/src/ReactFizzServer.js`의 `createRequest` 시그니처상 `progressiveChunkSize`)에 `Infinity`를 준다. 청크를 잘게 쪼개 점진적으로 흘려보내는 임계치를 무한대로 둔다는 뜻이라, Fizz는 콘텐츠를 outline(분리 세그먼트화)하지 않고 한 덩어리로 모은다. 스트리밍에 필요한 `onShellReady`·`onAllReady` 콜백을 전부 `undefined`로 비워둔 것도 같은 맥락이다 — 단계적 flush가 필요 없다.

## 동작 흐름 2 — react-server fork (`ReactMarkupServer.js`): Flight를 앞에 끼우기

이메일 템플릿이 **Server Component**라면 단순 Fizz로는 부족하다. Server Component는 먼저 직렬화(Flight 서버 → RSC wire format)된 뒤, 역직렬화(Flight 클라이언트 → React 트리)되어야 비로소 Fizz가 HTML로 만들 수 있다. `ReactMarkupServer.js`는 이 **3단 파이프라인**을 한 Promise 안에서 직접 배선한다.

```
 renderToHTML(children, options)   [react-server fork]
      │
      │  ── Flight 클라이언트(수신) 준비 ──
      │  flightResponse = createFlightResponse(... noServerCallOrFormAction ...)
      │  streamState    = createFlightStreamState(flightResponse, null)
      │  flightDestination = { push, destroy }
      │
      │  ── Fizz(출력) 준비 ──
      │  buffer = ''
      │  fizzDestination = { push, destroy }
      │
      │  ── Flight 서버(직렬화) 준비 ──
      │  flightRequest = createFlightRequest(children, ..., handleFlightError, 'Markup', ...)
      │  root = getFlightRoot(flightResponse)          ← Thenable<ReactNodeList>
      │  fizzRequest = createFizzRequest(root, ..., handleError, ...)
      │
      ▼
   ┌──────────────── 1) Flight 서버: children → RSC 청크 ────────────────┐
   │ startFlightWork(flightRequest)                                      │
   │ startFlightFlowing(flightRequest, flightDestination)                │
   │      flightDestination.push(chunk):                                 │
   │        chunk !== null → processFlightStringChunk(...)  ← 2)로 주입    │
   │        chunk === null → closeFlight(flightResponse)                 │
   └─────────────────────────────────┬──────────────────────────────────┘
                                      ▼
   ┌──────────── 2) Flight 클라이언트: RSC 청크 → React 트리 ────────────┐
   │ processFlightStringChunk가 flightResponse 안의 chunk 0을 채움        │
   │ → getFlightRoot가 돌려준 root(Thenable)가 resolve 가능해짐           │
   └─────────────────────────────────┬──────────────────────────────────┘
                                      ▼
   ┌──────────────── 3) Fizz: React 트리 → HTML 문자열 ─────────────────┐
   │ startFizzWork(fizzRequest)        ← root(thenable)를 children으로   │
   │ startFizzFlowing(fizzRequest, fizzDestination)                      │
   │      fizzDestination.push(chunk):                                   │
   │        chunk !== null → buffer += chunk                             │
   │        chunk === null → resolve(buffer)   ← 최종 이행                │
   └─────────────────────────────────────────────────────────────────────┘
```

배선의 핵심 세 가지를 짚는다.

**(1) Flight 출력이 곧 Flight 입력이다.** `flightDestination.push`는 Flight 서버가 만든 직렬화 청크를 받아, 같은 함수 안에서 만든 Flight **클라이언트**의 `processFlightStringChunk`로 곧장 먹인다. 네트워크를 건너지 않는 인-메모리 round-trip이다.

```js
const flightDestination = {
  push(chunk: string | null): boolean {
    if (chunk !== null) {
      processFlightStringChunk(flightResponse, streamState, chunk);
    } else {
      closeFlight(flightResponse);
    }
    return true;
  },
  destroy(error: mixed): void {
    abortFizz(fizzRequest, error);
    reject(error);
  },
};
```

**(2) Flight 루트는 Thenable로 Fizz에 넘어간다.** `getFlightRoot(flightResponse)`는 응답의 0번 청크를 `Thenable<T>`로 돌려준다(`packages/react-client/src/ReactFlightClient.js`의 `getRoot`). 이 thenable을 그대로 `createFizzRequest`의 `children`으로 넘긴다 — Fizz는 thenable children을 지원하므로, Flight 클라이언트가 트리를 다 복원해 thenable이 resolve되면 그 자리에서 렌더를 이어간다.

**(3) Server Reference는 금지된다.** `createFlightResponse`에 `noServerCallOrFormAction`을 두 번 넘긴다. 마크업 출력은 클라이언트로 보낼 함수 참조(Server Action 등)가 있을 수 없으므로, 만약 Flight가 Server Reference를 방출하면 즉시 "This is a bug in React"로 throw 한다.

```js
function noServerCallOrFormAction() {
  throw new Error(
    'renderToHTML should not have emitted Server References. This is a bug in React.',
  );
}
```

또한 `createFlightRequest`에 환경 이름으로 `'Markup'`을 넘겨, 이 Flight 렌더가 마크업 전용임을 디버그 정보에 표시한다.

## 핵심 함수

### `experimental_renderToHTML` (두 fork 공통 골격)

두 fork 모두 시그니처가 같다 — `(children, options?) => Promise<string>`. `options`는 `identifierPrefix`(ID 충돌 방지 접두사), `signal`(AbortSignal), `onError`(에러 콜백) 셋을 받는다. 차이는 Promise 안에서 **Fizz만 도느냐, Flight 두 개를 앞에 끼우느냐**뿐이다. 둘 다 `resolve`는 `fizzDestination.push(null)` 시점에서 일어난다.

### `handleError` — 모든 에러는 Promise를 reject 한다

기본 fork의 에러 처리는 단순하다. **어디서 났든 에러 하나면 Promise 전체를 reject** 한다.

```js
function handleError(error: mixed, errorInfo: ErrorInfo) {
  // Any error rejects the promise, regardless of where it happened.
  // Unlike other React SSR we don't want to put Suspense boundaries into
  // client rendering mode because there's no client rendering here.
  reject(error);

  const onError = options && options.onError;
  if (onError) {
    onError(error, errorInfo);
  }
}
```

주석이 설계 의도를 못 박는다. 일반적인 React SSR은 Suspense 경계에서 에러가 나면 그 경계만 "클라이언트 렌더링 모드"로 떨어뜨려 부분 복구한다. 하지만 **마크업에는 클라이언트가 없으므로** 부분 복구가 무의미하다 — 그냥 전체를 실패시킨다.

### `handleFlightError` + `handleError` — stash와 digest로 원본 에러 복원

react-server fork는 에러가 **두 단계**(Flight 직렬화 / Fizz 렌더)에서 날 수 있어, 더 정교하다. Flight 단계의 에러는 **즉시 reject하지 않는다.** 그 에러가 최종 HTML에 영향을 줄지 아직 모르기 때문이다(예: 렌더에 안 쓰이는 가지에서 난 에러). 대신 번호를 매겨 stash해두고, 그 번호를 digest로 반환한다.

```js
let stashErrorIdx = 1;
const stashedErrors: Map<string, mixed> = new Map();

function handleFlightError(error: mixed): string {
  // For Flight errors we don't immediately reject, because they might not matter
  // to the output of the HTML. We stash the error with a digest in case we need
  // to get to the original error from the Fizz render.
  const id = '' + stashErrorIdx++;
  stashedErrors.set(id, error);
  return id;
}
```

Flight 클라이언트는 이 digest를 들고 다니는 "에러 자리표시자"를 트리에 심는다. 그게 Fizz 렌더 중에 실제로 터지면, 이번엔 `handleError`가 digest로 stash를 되짚어 **원본 에러를 복원**한 뒤 reject 한다.

```js
function handleError(error: mixed, errorInfo: ErrorInfo) {
  if (typeof error === 'object' && error !== null) {
    const id = error.digest;
    // Note that the original error might be `undefined` so we need a has check.
    if (typeof id === 'string' && stashedErrors.has(id)) {
      // Get the original error thrown inside Flight.
      error = stashedErrors.get(id);
    }
  }
  reject(error);
  // ... onError 호출 (아래)
}
```

이 stash/digest 왕복 덕분에, 사용자의 `onError`는 Flight가 만든 익명 digest 에러가 아니라 **실제로 던져진 원본 에러 객체**를 받는다. 또 하나의 미묘한 처리가 DEV 전용 스택 트레이스 보정이다.

```js
if (__DEV__) {
  const prevGetCurrentStackImpl = ReactSharedInternalsServer.getCurrentStack;
  // We're inside a "client" callback from Fizz but we only have access to the
  // "server" runtime so to get access to a stack trace within this callback we
  // need to override it to get it from the client runtime.
  ReactSharedInternalsServer.getCurrentStack =
    ReactSharedInternalsClient.getCurrentStack;
  try {
    onError(error, errorInfo);
  } finally {
    ReactSharedInternalsServer.getCurrentStack = prevGetCurrentStackImpl;
  }
}
```

이 콜백은 Fizz("클라이언트" 런타임)가 호출하지만 코드가 도는 곳은 "서버" 런타임이다. 두 런타임은 각자의 `ReactSharedInternals`(서버용/클라이언트용)를 갖는데, 정확한 스택을 뽑으려면 `onError` 호출 동안만 서버 internals의 `getCurrentStack`을 클라이언트 구현으로 바꿔치기한 뒤 `finally`에서 원복한다. Flight/Fizz가 한 프로세스에 공존하는 마크업 렌더 특유의 이중 런타임 문제다.

### AbortSignal 처리 — fork마다 끄는 엔진 수가 다르다

`options.signal`이 주어지면 취소를 지원한다. 이미 abort된 신호면 즉시, 아니면 `abort` 이벤트에 리스너를 건다. 기본 fork는 Fizz 하나만 끄면 된다.

```js
if (options && options.signal) {
  const signal = options.signal;
  if (signal.aborted) {
    abortFizz(fizzRequest, (signal as any).reason);
  } else {
    const listener = () => {
      abortFizz(fizzRequest, (signal as any).reason);
      signal.removeEventListener('abort', listener);
    };
    signal.addEventListener('abort', listener);
  }
}
```

react-server fork는 **두 엔진(Flight + Fizz)을 모두** abort 한다 — 둘 다 진행 중일 수 있기 때문이다.

```js
abortFlight(flightRequest, (signal as any).reason);
abortFizz(fizzRequest, (signal as any).reason);
```

리스너는 한 번 발화하면 `removeEventListener`로 스스로를 떼어내, 같은 렌더에서 누수가 남지 않게 한다.

## 설계 포인트 / 확장점

- **비스트리밍 = "버퍼 destination + null에서 resolve".** 스트리밍 엔진 Fizz를 그대로 쓰면서, `Destination`만 메모리 버퍼로 갈아끼우고 종료 신호(`push(null)`)를 `resolve`로 해석해 `Promise<string>`을 만든다. `progressiveChunkSize = Infinity`와 빈 `onShellReady`/`onAllReady`가 "한 덩어리로 모아라"를 강제한다.

- **두 fork는 런타임 if 분기가 아니라 파일 교체다.** `index.js`(→ `ReactMarkupClient`)와 `react-markup.react-server.js`(→ `ReactMarkupServer`)는 `package.json`의 `exports` 컨디션(`"react-server"`)으로 갈린다. 같은 `experimental_renderToHTML`이지만, Server Component를 다룰 수 있느냐(Flight 파이프라인 유무)가 빌드/런타임 환경에 따라 통째로 교체된다. STYLE-GUIDE가 경고하는 "런타임 if 분기 ≠ 파일 교체 fork"의 전형이다.

- **stable 채널 throw — experimental 전용 패키지의 빗장.** `scripts/rollup/bundles.js`에서 두 번들 모두 `bundleTypes: __EXPERIMENTAL__ ? [NODE_DEV, NODE_PROD] : []`로 정의돼, stable 빌드에서는 번들 타입이 비어 아예 만들어지지 않는다. 한 발 더 나아가, `build.js`의 `resolveEntryFork`는 stable 채널에서 진입 파일명의 `.js`를 `.stable.js`로 바꾼다. 그래서 `ReactMarkupClient.js`/`ReactMarkupServer.js` 대신 `*.stable.js`가 골라지고, 그 안에는 단 한 줄이 있다.

  ```js
  // eslint-disable-next-line react-internal/prod-error-codes
  throw new Error('react-markup should not get built in stable');
  ```

  반대로 experimental 채널은 `.experimental.js`를 찾는데 그 파일이 없으므로(`resolveEntryFork`의 fallthrough), 기본 `.js`로 떨어져 정상 빌드된다. 즉 stable에서의 사고를 빌드 단계에서 폭발시켜 막는 안전장치다.

- **에러 비대칭 — 즉시 reject vs stash 후 복원.** 기본 fork는 단일 엔진이라 "어디서 나든 즉시 reject"면 충분하다. react-server fork는 Flight 에러가 HTML에 안 쓰일 수 있어 즉시 reject하지 않고 digest로 stash했다가, Fizz가 그걸 실제로 만나면 원본을 복원해 reject 한다. 이 비대칭이 두 fork 에러 코드 차이의 핵심이다.

- **호스트 설정은 별도.** Fizz가 마크업용 instruction-free 출력을 내는 것은 `ReactFizzConfigMarkup.js`(`isPrimaryRenderer = false`, `supportsClientAPIs = false`, 각종 `write*Instruction`이 no-op)가 담당한다. 두 fork 모두 이 설정을 공유하지만, 그 내부는 이 챕터 범위 밖이다.

## 정리

`experimental_renderToHTML`은 스트리밍 엔진 Fizz를 **메모리 버퍼 destination**으로 감싸 `Promise<string>`을 만든다. Fizz가 `push(chunk)`로 HTML을 버퍼에 쌓고, 종료 신호인 `push(null)`을 만나면 `resolve(buffer)`로 약속을 이행한다(`progressiveChunkSize = Infinity`가 한 덩어리 누적을 보장). 같은 함수는 두 fork로 갈린다. 기본 `ReactMarkupClient.js`는 Fizz 단독이고 에러는 즉시 reject 한다. react-server `ReactMarkupServer.js`는 **Flight 서버 → (인-메모리) Flight 클라이언트 → Fizz** 3단을 한 Promise에 배선해 Server Component를 처리하고, Flight 에러는 digest로 stash했다가 Fizz에서 원본을 복원해 reject 한다. 두 fork는 `package.json`의 `"react-server"` 컨디션으로 교체되며, 둘 다 experimental 전용이라 stable 채널에서는 `.stable.js`가 throw로 빌드를 막는다.
