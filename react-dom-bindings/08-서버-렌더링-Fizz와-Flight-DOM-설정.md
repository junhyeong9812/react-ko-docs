# 08. 서버 렌더링 — Fizz와 Flight DOM 설정

> React 19.3.0 (main 브랜치) 기준 · `packages/react-dom-bindings/src/server/`

## 무엇을 / 왜

지금까지의 챕터는 브라우저에서 도는 client 쪽 바인딩(이벤트, DOM 속성, 하이드레이션)을 다뤘다. 이 챕터는 **서버에서 React를 HTML로 흘려보내는** `server/` 디렉토리를 다룬다. 핵심 질문은 하나다.

> reconciler/server 엔진은 "div를 시작하라", "Suspense 경계가 완료됐다" 같은 **추상 명령**만 안다. 그 명령을 **실제 HTML 문자열·`<script>` 명령으로 번역**하는 건 누가 하는가?

답이 이 디렉토리다. React의 서버 렌더링에는 두 개의 독립된 엔진이 있고, 각각 자기만의 "DOM 호스트 설정(host config)"을 `react-dom-bindings`에서 가져다 쓴다.

- **Fizz** — 스트리밍 SSR 엔진(`react-server/src/ReactFizzServer.js`). `<div>...</div>` 같은 **HTML 텍스트**를 점진적으로 흘려보내고, Suspense 경계가 늦게 완료되면 작은 `<script>`를 끼워 넣어 자리를 바꿔치기한다. 그 DOM 번역기가 **`ReactFizzConfigDOM.js`**다.
- **Flight (RSC)** — React Server Components 직렬화 엔진(`react-server/src/ReactFlightServer.js`). 컴포넌트 트리를 HTML이 아니라 **모델(직렬화 포맷)**로 내보낸다. DOM에 종속된 부분은 `preload`·`preconnect` 같은 **리소스 힌트**뿐이고, 그걸 담당하는 게 **`ReactFlightServerConfigDOM.js`**와 **`ReactDOMFlightServerHostDispatcher.js`**다.

이 챕터는 이 두 갈래가 어떻게 host config 경계를 통해 엔진과 연결되는지, 그리고 DOM 번역에서 가장 까다로운 부분(스트리밍 명령 셋)을 짚는다. 개별 태그를 어떤 HTML로 푸는지(`pushImg`·`pushLink`의 리소스 호이스팅 등)는 양이 방대하므로 흐름만 보이고, 클라이언트 쪽 처리는 [README](./README.md)의 다른 챕터로 넘긴다.

## 핵심 모듈 / 구조

`server/` 디렉토리는 "어느 엔진의, 어느 빌드용 호스트 설정인가"로 나뉜다.

```
packages/react-dom-bindings/src/server/
│
├── ReactFizzConfigDOM.js          ★ Fizz 호스트 설정 (7164줄) — HTML 생성의 본체
│                                     pushStartInstance / writeStartSegment /
│                                     writeCompletedBoundaryInstruction ...
├── ReactFizzConfigDOMLegacy.js       Fizz 레거시 fork (isPrimaryRenderer=false)
│                                     renderToString 계열, 위 파일을 얇게 래핑
│
├── ReactFlightServerConfigDOM.js  ★ Flight 호스트 설정 — 힌트 타입 + FormatContext
│                                     getChildFormatContext 로 img/link 자동 preload
├── ReactDOMFlightServerHostDispatcher.js ★ Flight용 ReactDOMSharedInternals.d 설치
│                                     preload/prefetchDNS → emitHint
│
├── ReactDOMLegacyServerStreamConfig.js   ReactServerStreamConfig fork (레거시 문자열)
│                                     Destination.push 기반, chunk = 그냥 string
├── ReactDOMServerExternalRuntime.js      외부 런타임(standalone 스크립트) 진입점
│                                     MutationObserver 로 <template data-*> 감시
├── escapeTextForBrowser.js               텍스트/속성 HTML 이스케이프 (다른 챕터)
│
└── fizz-instruction-set/          ★ 스트리밍 시 클라이언트로 보내는 JS 명령 셋
    ├── ReactDOMFizzInstructionSetInlineCodeStrings.js  생성된 minified 문자열
    ├── ReactDOMFizzInstructionSetShared.js             그 원본 구현
    └── ReactDOMFizzInline*.js                          개별 명령 소스
```

### host config 경계 — fork로 갈린다

reconciler가 `react-reconciler/src/forks/ReactFiberConfig.*.js`로 호스트와 분리되듯([스타일 가이드 §7](../STYLE-GUIDE.md)), **서버 엔진도 같은 방식으로 분리된다.** `react-server` 패키지가 빌드마다 fork 파일을 두고, 그 fork가 이 디렉토리의 구현을 그대로 재노출한다.

```
   react-server 엔진                  fork (빌드별 교체본)                실제 구현 (이 디렉토리)
 ┌────────────────────┐    import   ┌──────────────────────────┐  re-export
 │ ReactFizzServer.js │ ──────────▶ │ ReactFizzConfig.dom.js    │ ───────▶ ReactFizzConfigDOM.js
 │ (스트리밍 SSR)      │             │ ReactFizzConfig.dom-node  │ ───────▶  〃
 │                    │             │ ReactFizzConfig.dom-legacy│ ───────▶ ReactFizzConfigDOMLegacy.js
 └────────────────────┘             └──────────────────────────┘
 ┌────────────────────┐             ┌──────────────────────────┐
 │ReactFlightServer.js│ ──────────▶ │ ReactFlightServerConfig.  │ ───────▶ ReactFlightServerConfigDOM.js
 │ (RSC 직렬화)        │             │   dom-node / dom-edge ... │
 └────────────────────┘             └──────────────────────────┘
```

`react-server/src/forks/`에서 확인되는 배선이다.

```js
// packages/react-server/src/forks/ReactFizzConfig.dom.js
export * from 'react-dom-bindings/src/server/ReactFizzConfigDOM';
```

```js
// packages/react-server/src/forks/ReactFizzConfig.dom-legacy.js
export * from 'react-dom-bindings/src/server/ReactFizzConfigDOMLegacy';
```

즉 `react-dom-bindings/src/server`는 **"서버 엔진이 호출하는 host config의 DOM 구현 모음"**이다. 엔진(react-server)은 DOM을 모르고, 이 파일들이 DOM을 안다. 빌드(Node 스트림·Edge·정적·레거시 문자열)에 따라 어느 fork가 끼워지는지만 바뀐다.

## 동작 흐름 ① — Fizz 스트리밍 SSR

`renderToPipeableStream` 같은 API를 부르면, react-server의 Fizz 엔진이 트리를 깊이 우선으로 돌며 **호스트 설정 함수를 콜백처럼 호출**한다. ReactFizzConfigDOM이 그 호출마다 HTML 조각(chunk)을 만들어 버퍼에 쌓고, 엔진이 `Destination`으로 흘려보낸다.

```
 renderToPipeableStream(<App/>)
      │
      ▼  react-server: ReactFizzServer 가 트리를 순회
 ┌──────────────────────────────────────────────────────────────────┐
 │ 요청 1건 시작                                                       │
 │   createResumableState()  →  직렬화 가능한 전역 상태 (재개용)        │
 │   createRenderState()     →  이번 요청 한정 상태 (chunk 버퍼·리소스)│
 │   createRootFormatContext()→ 삽입 모드(HTML/SVG/MathML/table...)    │
 └──────────────────────────────────────────────────────────────────┘
      │
      │  엘리먼트마다:
      ▼
 pushStartInstance(target, type, props, ...)   ← 여는 태그 → HTML chunk
      │   type 으로 switch: 'a'→pushStartAnchor, 'img'→pushImg, ...
      │   target(배열)에 '<div ...>' 같은 chunk 를 push
      ▼
 (자식들 재귀)  ──  pushTextInstance(텍스트는 escapeTextForBrowser)
      ▼
 pushEndInstance(target, type, ...)            ← 닫는 태그 → '</div>'
      │
      ▼  shell 이 완성되면 flush
 writePreambleStart / writeCompletedRoot / writePostamble
      │   <!DOCTYPE html><html>...<head>...  부트스트랩 <script>  ...
      ▼
 ─ ─ ─ 클라이언트로 첫 바이트 전송 ─ ─ ─
      │
      │  Suspense 경계가 나중에 완료되면(데이터 도착):
      ▼
 writeStartSegment / writeCompletedBoundaryInstruction
      │   숨은 <div hidden id="B:0">완성된 내용</div>
      │   + <script>$RC("B:0","S:0")</script>   ← 자리 바꿔치기 명령
      ▼
 클라이언트의 인라인 런타임($RC)이 fallback 을 실제 내용으로 교체
```

핵심은 **두 종류의 출력이 한 스트림에 섞인다**는 점이다. (1) 평범한 HTML 텍스트와 (2) 늦게 완료된 Suspense 경계를 끼워 넣기 위한 작은 `<script>` 명령. 후자가 Fizz host config에서 가장 React다운 부분이다.

### 요청 상태 — RenderState vs ResumableState

한 요청은 두 종류의 상태를 든다. 구분이 중요하다.

```
┌─ ResumableState ───────────────────────────────────────────┐
│  "직렬화 가능 / 재개 가능"한 응답 전역 상태                  │
│   idPrefix, nextFormID, streamingFormat,                   │
│   instructions(보낸 런타임 함수 비트마스크),                │
│   bootstrapScripts, 리소스 중복 추적용 맵 ...               │
│   → prerender 후 resume 할 때 그대로 복원된다               │
├─ RenderState ──────────────────────────────────────────────┤
│  "이번 렌더 한정"의 휘발성 상태 (ResumableState 에서 재생성) │
│   placeholderPrefix/segmentPrefix/boundaryPrefix(ID 접두사),│
│   preamble(head/body chunk), bootstrapChunks,              │
│   styles/scripts/preloads(플러시 대기 리소스 큐),           │
│   onHeaders/headers(early flush 용 헤더) ...               │
└────────────────────────────────────────────────────────────┘
```

주석이 이 경계를 명확히 한다.

```js
// Per response, global state that is not contextual to the rendering subtree.
// This is resumable and therefore should be serializable.
export type ResumableState = { ... }
```

```js
export type RenderState = {
  // These can be recreated from resumable state.
  placeholderPrefix: PrecomputedChunk,
  ...
```

`ResumableState`만 직렬화하면 prerender(부분 정적 생성) 후 다른 환경에서 **이어서 렌더(resume)**할 수 있다. `RenderState`는 그로부터 다시 만들어지는 캐시성 상태라 직렬화하지 않는다. 이 분리가 React의 정적 생성/resume 기능을 떠받친다.

### FormatContext — 삽입 모드(insertion mode)

HTML은 문맥에 따라 같은 태그가 다르게 파싱된다(`<tr>`은 `<table>` 안에서만 의미가 있고, SVG·MathML은 네임스페이스가 다르다). Fizz는 이걸 `FormatContext`의 **삽입 모드**로 추적한다.

```js
export const ROOT_HTML_MODE = 0; // Used for the root most element tag.
// ... HTML_HTML_MODE, HTML_HEAD_MODE, HTML_MODE, SVG_MODE, MATHML_MODE,
//     HTML_TABLE_MODE, HTML_TABLE_BODY_MODE, HTML_TABLE_ROW_MODE, ...
```

`getChildFormatContext(parent, type, props)`가 자식으로 내려갈 때 모드를 갱신하고, `writeStartSegment`는 이 모드를 보고 **세그먼트 래퍼 태그를 바꾼다** — 테이블 안에서 Suspense가 끊기면 `<table>`을, SVG 안이면 `<svg>`를 래퍼로 쓴다. 같은 "세그먼트 시작" 명령이 문맥마다 다른 HTML이 되는 이유다.

## 동작 흐름 ② — Flight(RSC)의 DOM 설정

Flight는 HTML을 만들지 않는다. 그래서 DOM host config의 책임이 훨씬 좁다 — **리소스 힌트를 직렬화 스트림에 끼워 넣는 것** 하나다. 두 파일이 협력한다.

```
 컴포넌트에서 ReactDOM.preload(href, {as:'style'}) 호출
      │
      ▼  ReactDOMSharedInternals.d (전역 디스패처) 로 위임
 ReactDOMFlightServerHostDispatcher.js 가 설치한 preload()
      │
      ├─ resolveRequest() 로 "지금 Flight 요청 중인가?" 확인
      │
      ├─ 요청 있음 →  getHints(request) 의 Set 에 중복키 검사
      │                중복 아니면 emitHint(request, 'L', [href, as, opts])
      │                → Flight 스트림에 힌트 청크로 직렬화돼 클라이언트로 전송
      │
      └─ 요청 없음 →  previousDispatcher.L(...) 로 폴백
                      (Fizz/클라이언트 디스패처가 대신 처리)
```

### 디스패처 가로채기

`ReactDOMFlightServerHostDispatcher.js`는 import 되는 순간 **전역 디스패처를 자기 구현으로 덮어쓴다**.

```js
const previousDispatcher =
  ReactDOMSharedInternals.d; /* ReactDOMCurrentDispatcher */
ReactDOMSharedInternals.d /* ReactDOMCurrentDispatcher */ = {
  f /* flushSyncWork */: previousDispatcher.f /* flushSyncWork */,
  r /* requestFormReset */: previousDispatcher.r /* requestFormReset */,
  D /* prefetchDNS */: prefetchDNS,
  C /* preconnect */: preconnect,
  L /* preload */: preload,
  m /* preloadModule */: preloadModule,
  X /* preinitScript */: preinitScript,
  S /* preinitStyle */: preinitStyle,
  M /* preinitModuleScript */: preinitModuleScript,
};
```

`ReactDOM.preload()`는 내부적으로 이 `ReactDOMSharedInternals.d.L`을 호출한다. 환경에 따라 그 `.L`이 client(실제 `<link>` 삽입)·Fizz(HTML로 emit)·Flight(스트림 힌트) 중 무엇인지가 갈린다. **같은 사용자 API, 환경별로 다른 디스패처** — 이것이 React가 "서버에서도 `preload`를 부를 수 있게" 만드는 메커니즘이다. 흥미롭게도 `ReactFizzConfigDOM.js`도 파일 맨 위(96~108행)에서 똑같은 패턴으로 자기 디스패처를 설치한다.

### 중복 제거와 폴백

각 힌트 함수의 구조는 동일하다. `prefetchDNS`가 대표적이다.

```js
function prefetchDNS(href: string) {
  if (typeof href === 'string' && href) {
    const request = resolveRequest();
    if (request) {
      const hints = getHints(request);
      const key = 'D|' + href;
      if (hints.has(key)) {
        // duplicate hint
        return;
      }
      hints.add(key);
      emitHint(request, 'D', href);
    } else {
      previousDispatcher.D(/* prefetchDNS */ href);
    }
  }
}
```

요청 컨텍스트가 있으면 `key`로 **중복 힌트를 걸러** 한 번만 emit하고, 없으면 이전 디스패처로 폴백한다. `'D'`·`'C'`·`'L'`... 한 글자 힌트 코드는 `ReactFlightServerConfigDOM.js`의 `TypeMap`이 단일 출처다 — 페이로드를 줄이려고 `trimOptions`로 null 키까지 떼어낸다.

### Flight의 FormatContext — 자동 preload

`ReactFlightServerConfigDOM.js`는 비트마스크 한 개짜리 `FormatContext`만 둔다.

```js
const NO_SCOPE = /*         */ 0b000000;
const NOSCRIPT_SCOPE = /*   */ 0b000001;
const PICTURE_SCOPE = /*    */ 0b000010;

export opaque type FormatContext = number;
```

여기서 `getChildFormatContext`는 Fizz와 이름은 같지만 **HTML을 만들지 않는다.** 대신 `<img>`·`<link>`를 만나면 props를 보고 자동으로 `preload`를 호출한다 — 부모가 스코프(`<picture>`/`<noscript>`)인지만 비트로 기억해 불필요한 preload를 피한다.

```js
export function getChildFormatContext(parentContext, type, props): FormatContext {
  switch (type) {
    case 'img':
      processImg(props, parentContext);     // suspensey 이미지면 preload()
      return parentContext;
    case 'link':
      processLink(props, parentContext);    // rel=preload/stylesheet 면 preload()
      return parentContext;
    case 'picture':
      return parentContext | PICTURE_SCOPE;
    case 'noscript':
      return parentContext | NOSCRIPT_SCOPE;
    default:
      return parentContext;
  }
}
```

주석이 못 박듯 `processImg`는 **Fizz의 `pushImg` 로직을 그대로 따라가야 한다**("This should mirror the logic of pushImg in ReactFizzConfigDOM"). 두 엔진이 같은 입력에 같은 preload 결정을 내려야 SSR·RSC 혼용 시 동작이 어긋나지 않기 때문이다.

## 핵심 함수

### `pushStartInstance` — 엘리먼트 → 여는 태그 chunk

Fizz가 엘리먼트를 만날 때마다 부르는 디스패치 허브다. `type` 문자열로 switch해서 태그별 전용 함수로 보낸다.

```js
switch (type) {
  case 'div': case 'span': case 'svg': case 'path':
    break;                                  // 흔한 태그는 fast track
  case 'a':       return pushStartAnchor(target, props, formatContext);
  case 'input':   return pushInput(target, props, resumableState, renderState, formatContext);
  case 'link':    return pushLink(target, props, resumableState, renderState, hoistableState, textEmbedded, formatContext);
  case 'script':  return pushScript(...);
  case 'head':    return pushStartHead(target, props, renderState, preambleState, formatContext);
  ...
  default: {
    if (type.indexOf('-') !== -1) {
      return pushStartCustomElement(target, props, type, formatContext); // 커스텀 엘리먼트
    }
  }
}
// Generic element
return pushStartGenericElement(target, props, type, formatContext);
```

대부분의 태그는 `pushStartGenericElement`로 떨어지지만, **리소스 의미가 있는 태그(`link`·`script`·`style`·`title`·`meta`·`img`)는 전용 경로**를 탄다. 이들은 단순히 HTML을 쓰는 게 아니라 `RenderState`의 리소스 큐에 등록(호이스팅)되어 `<head>`로 끌어올려지거나 중복 제거된다. `target`은 chunk를 모으는 배열이고, 반환값은 보통 props.children(엔진이 이어서 재귀할 자식)이다.

### `pushEndInstance` — 닫는 태그, 그리고 생략

여는 쪽보다 단순하지만 미묘한 결정이 있다.

```js
case 'area': case 'base': case 'br': case 'img': case 'input':
case 'link': case 'meta': ... case 'wbr': {
  // No close tag needed.
  return;
}
case 'body': {
  if (formatContext.insertionMode <= HTML_HTML_MODE) {
    resumableState.hasBody = true;          // 닫는 태그를 지금 쓰지 않고
    return;                                 // postamble 까지 보류
  }
  break;
}
```

`<img>`·`<br>` 같은 void 요소는 닫는 태그가 없고, `<body>`·`<html>`은 **닫지 않고 보류**한다 — 스트리밍 도중에는 더 많은 콘텐츠(늦은 Suspense)가 `<body>` 안으로 들어올 수 있으므로, 진짜 끝(`writePostamble`)에서야 닫는다. `resumableState.hasBody/hasHtml` 플래그가 그 신호다.

### `writeCompletedBoundaryInstruction` 외 — 스트리밍 명령 셋

Suspense 경계가 늦게 완료되면, Fizz는 완성된 내용을 숨겨서 보낸 뒤 **클라이언트에서 도는 작은 JS 함수**로 자리를 바꾼다. 그 함수들은 처음 한 번만 전체 구현을 보내고, 이후엔 호출만 보낸다. `InstructionState` 비트마스크가 "이미 보냈는지"를 추적한다.

```js
if ((resumableState.instructions & SentCompleteSegmentFunction) === NothingSent) {
  // The first time we write this, we'll need to include the full implementation.
  resumableState.instructions |= SentCompleteSegmentFunction;
  writeChunk(destination, completeSegmentScript1Full);  // $RS 정의 + 호출
} else {
  // Future calls can just reuse the same function.
  // ... $RS 호출만
}
```

클라이언트로 가는 명령 함수들은 `fizz-instruction-set/`에 minify된 문자열로 들어 있다.

```js
// ReactDOMFizzInstructionSetInlineCodeStrings.js (생성된 파일)
export const completeSegment =
  '$RS=function(a,b){a=document.getElementById(a);b=document.getElementById(b);' +
  'for(a.parentNode.removeChild(a);a.firstChild;)b.parentNode.insertBefore(a.firstChild,b);' +
  'b.parentNode.removeChild(b)};';
```

전역 함수 이름이 명령의 정체다.

| 전역 | 의미 | 소스 |
|------|------|------|
| `$RS` | completeSegment — 세그먼트 내용을 자리로 이동 | `ReactDOMFizzInlineCompleteSegment.js` |
| `$RC` | completeBoundary — 완료된 Suspense 경계 드러내기 | `ReactDOMFizzInlineCompleteBoundary.js` |
| `$RX` | clientRenderBoundary — 서버 실패 시 클라이언트 렌더로 폴백 | `ReactDOMFizzInlineClientRenderBoundary.js` |
| `$RR` | completeBoundaryWithStyles — 스타일시트 로드 후 경계 드러내기 | `...WithStyles.js` |

이 minified 문자열은 손으로 쓴 게 아니다. 파일 맨 위 주석이 출처를 밝힌다.

```js
// This is a generated file. The source files are in react-dom-bindings/src/server/fizz-instruction-set.
// The build script is at scripts/rollup/generate-inline-fizz-runtime.js.
// Run `yarn generate-inline-fizz-runtime` to generate.
```

읽기 좋은 원본은 `ReactDOMFizzInstructionSetShared.js`에 있고(`revealCompletedBoundaries` 등), 빌드 스크립트가 그걸 Closure로 압축해 위 문자열을 만든다. 본문 코드와 명령 코드가 같은 저장소에서 한 출처로 관리되는 구조다.

### `createRenderState` — 요청 1건의 셋업

요청 시작 시 `RenderState`를 조립한다. nonce·부트스트랩·외부 런타임을 미리 chunk로 굳혀 둔다.

```js
export function createRenderState(resumableState, nonce, externalRuntimeConfig, importMap, onHeaders, maxHeadersLength): RenderState {
  const nonceScript = typeof nonce === 'string' ? nonce : nonce && nonce.script;
  const inlineScriptWithNonce =
    nonceScript === undefined
      ? startInlineScript
      : stringToPrecomputedChunk('<script nonce="' + escapeTextForBrowser(nonceScript) + '"');
  ...
  if (bootstrapScriptContent !== undefined) {
    bootstrapChunks.push(inlineScriptWithNonce);
    pushCompletedShellIdAttribute(bootstrapChunks, resumableState);
    bootstrapChunks.push(endOfStartTag, stringToChunk(escapeEntireInlineScriptContent(bootstrapScriptContent)), endInlineScript);
  }
  ...
}
```

여기서 만들어진 `<script nonce="...">` 프리픽스가 이후 모든 스트리밍 명령에 재사용된다. CSP nonce, importmap, 외부 런타임 스크립트 등 "요청마다 한 번만 결정되는" 것을 이 함수가 굳혀 둔다.

## 설계 포인트 / 확장점

- **두 엔진, 두 host config.** Fizz(HTML 스트리밍)와 Flight(RSC 직렬화)는 완전히 다른 출력을 내지만, 둘 다 `react-dom-bindings/src/server`에서 DOM 지식을 빌린다. Fizz는 거의 전부(7000줄)를, Flight는 힌트와 자동 preload만(두 작은 파일) 가져간다. DOM의 무게가 SSR 쪽에 쏠려 있음을 그대로 보여준다.

- **fork = 빌드별 교체.** `ReactFizzConfig.dom.js`·`dom-node.js`·`dom-edge.js`는 전부 `ReactFizzConfigDOM`을 재노출하고(엔진은 같음, 스트림 어댑터만 다름), `dom-legacy.js`만 `ReactFizzConfigDOMLegacy`로 간다. 후자는 `isPrimaryRenderer = false`로 자기를 표시하고, `renderToString` 같은 **비스트리밍 문자열 API**에 쓰인다 — DOM 본체를 래핑하되 일부 함수만 갈아끼운다. 짝이 되는 `ReactDOMLegacyServerStreamConfig.js`는 `ReactServerStreamConfig`의 fork로, chunk를 그냥 `string`으로 두고 `scheduleWork`를 동기 실행한다(스트리밍 없는 환경).

- **두 가지 스트리밍 포맷.** `StreamingFormat`은 `ScriptStreamingFormat(0)`과 `DataStreamingFormat(1)` 둘이다. 전자는 명령을 인라인 `<script>`로 보내고(기본), 후자는 `<template data-rsi="">` 같은 **데이터 노드**로 보낸다. 후자를 해석하는 게 `ReactDOMServerExternalRuntime.js` — 페이지에 standalone 스크립트로 한 번 로드되어 `MutationObserver`로 `<template data-*>`를 감시하다가 `$RX`·`$RR`·`$RC`·`$RS`를 호출한다. CSP가 인라인 스크립트를 막는 환경에서 쓴다. `enableFizzExternalRuntime` 플래그로 갈린다.

```js
// ReactDOMServerExternalRuntime.js
function handleNode(node_: Node) {
  ...
  if (dataset['rxi'] != null) {
    window['$RX'](dataset['bid'], dataset['dgst'], dataset['msg'], dataset['stck'], dataset['cstck']);
    node.remove();
  } else if (dataset['rri'] != null) {
    window['$RR'](dataset['bid'], dataset['sid'], JSON.parse(dataset['sty']));
    ...
```

- **명령 셋의 "한 번만 정의" 최적화.** `InstructionState` 비트마스크 덕분에 첫 Suspense 완료에는 함수 정의 + 호출을, 이후엔 호출만 보낸다. 명령 함수가 수십 번 반복돼도 정의는 응답당 한 번이다. 같은 정신으로 `RenderState`의 리소스 큐가 `<link>`·스타일을 중복 제거하고 `<head>`로 호이스팅한다(상세는 [README](./README.md)의 리소스/호이스팅 챕터).

- **feature flag로 갈리는 동작.** `enableFizzExternalRuntime`(외부 런타임 포맷), `enableFizzBlockingRender`(blocking render 명령), `enableViewTransition`(`completeBoundaryUpgradeToViewTransitions`, `$RV`), `enableSrcObject`(`srcObject` 속성)가 이 파일의 분기를 켠다. 본문은 OSS 기본값 기준이다.

## 정리

`react-dom-bindings/src/server`는 두 서버 엔진의 **DOM 호스트 설정**이다. Fizz(스트리밍 SSR)는 `ReactFizzConfigDOM.js`를 통해 엘리먼트를 HTML chunk로 번역하고(`pushStartInstance`/`pushEndInstance`), Suspense 경계가 늦게 완료되면 `$RC`·`$RS` 같은 인라인 `<script>` 명령으로 fallback을 실제 내용으로 바꿔치기한다 — 그 명령 셋이 `fizz-instruction-set/`에 생성된 문자열로 들어 있다. 요청 상태는 직렬화 가능한 `ResumableState`(재개용)와 휘발성 `RenderState`(chunk·리소스 큐)로 나뉜다. Flight(RSC)는 HTML을 만들지 않으므로 DOM 책임이 좁아, `ReactDOMFlightServerHostDispatcher.js`가 `ReactDOMSharedInternals.d`를 가로채 `preload`·`prefetchDNS`를 스트림 힌트(`emitHint`)로 바꾸고, `ReactFlightServerConfigDOM.js`가 `<img>`·`<link>`를 보고 자동 preload를 건다. 이 모든 구현은 `react-server/src/forks/`의 fork가 빌드별로 끼워 넣어, 엔진은 DOM을 모른 채 동작한다.
