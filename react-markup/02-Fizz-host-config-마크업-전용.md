# 02. ReactFizzConfigMarkup: 스트리밍·하이드레이션을 들어낸 Fizz 설정

> React 19.3.0 (main 브랜치) 기준 · `packages/react-markup/src/`

## 무엇을 / 왜

`react-markup`의 `experimental_renderToHTML`은 트리를 **단 한 번, 끝까지 렌더한 정적 HTML 문자열**로 만든다. 스트리밍도 없고, 클라이언트에서 다시 붙는 하이드레이션(hydration)도 없다. 그런데 이 렌더를 실제로 굴리는 엔진은 `react-server`의 **Fizz**(서버 사이드 렌더링 엔진)다. Fizz는 본래 Suspense 경계를 비동기로 흘려보내고, 세그먼트를 끊어 내보내고, 클라이언트가 받아 이어 붙일 수 있도록 `<script>` 지시문을 끼워 넣도록 설계돼 있다.

문제는 명확하다. **같은 Fizz 엔진으로, 스트리밍·하이드레이션 기능만 전부 꺼야 한다.** React는 이걸 엔진 코드를 고쳐서가 아니라 **host config 한 장을 갈아 끼워서** 해결한다. 그 host config가 이 챕터의 주인공 `ReactFizzConfigMarkup.js`다.

이 파일이 하는 일은 세 가지다.

1. DOM용 Fizz config(`react-dom-bindings`의 `ReactFizzConfigDOM`)에서 **태그를 직렬화하는 부분은 거의 그대로 재export**한다.
2. **스트리밍·하이드레이션에만 필요한 함수**(Suspense 경계 지시문, 세그먼트 종결, 부트스트랩 스크립트)는 전부 **no-op으로 덮어쓴다**.
3. `pushStartInstance`에서 **`ref`·이벤트 핸들러 prop을 거부**한다 — 어차피 하이드레이션이 없어 절대 연결될 수 없는 값이기 때문이다.

여기에 더해, 같은 빌드의 Flight 클라이언트가 쓰는 `ReactMarkupLegacyClientStreamConfig.js`가 `StringDecoder`를 빈 stub으로 제공한다(이 렌더는 바이트 스트림을 디코드할 일이 없다).

> renderToHTML 파이프라인 전체(Flight → Fizz 2단 렌더)와 모듈 개요는 [README.md](./README.md)에서 다룬다. 이 챕터는 "Fizz를 마크업 전용으로 만드는 config"에만 집중한다.

## 핵심 모듈 / 구조

host config는 **빌드 시 fork 치환**으로 Fizz 엔진에 주입된다. 런타임 `if` 분기가 아니라, 빌드가 어느 파일을 `ReactFizzConfig`라는 이름으로 묶느냐의 문제다.

```
                react-server 엔진 (코드는 빌드마다 동일)
                ┌───────────────────────────────────────────┐
                │  ReactFizzServer.js                         │
                │    import {pushStartInstance,               │
                │            writeStartCompletedSuspense...,   │
                │            writeCompletedRoot, ...}          │
                │      from 'react-server/src/ReactFizzConfig' │ ← 추상 이름
                └───────────────────────┬─────────────────────┘
                                        │  빌드가 fork로 치환
            ┌───────────────────────────┼───────────────────────────┐
            ▼ (shortName: 'dom')         ▼ (shortName: 'markup')      ▼ (...)
   ReactFizzConfig.dom.js        ReactFizzConfig.markup.js
        │                              │  export * from
        │  export * from              │  'react-markup/src/
        ▼  ReactFizzConfigDOM         ▼   ReactFizzConfigMarkup.js'   ★ 이 챕터
   ┌──────────────────┐         ┌────────────────────────────────────┐
   │ ReactFizzConfig  │         │ ReactFizzConfigMarkup               │
   │   DOM            │◀────────│  · 직렬화 함수 ~30개 재export ──────┘ (DOM 그대로)
   │ (react-dom-      │ re-export│  · Suspense/세그먼트/부트스트랩      │
   │  bindings)       │         │    함수는 no-op으로 덮어씀           │
   └──────────────────┘         │  · pushStartInstance: ref/핸들러 거부│
                                │  · isPrimaryRenderer = false        │
                                │  · supportsClientAPIs = false       │
                                └─────────────────────────────────────┘
```

빌드 등록은 `scripts/shared/inlinedHostConfigs.js`의 `shortName: 'markup'` 항목이 담당한다. 이 entry로 빌드될 때 `react-server/src/ReactFizzConfig`는 `forks/ReactFizzConfig.markup.js`로 해석되고, 그 파일은 첫 줄에서 우리 config를 통째로 다시 내보낸다.

```js
// packages/react-server/src/forks/ReactFizzConfig.markup.js
export * from 'react-markup/src/ReactFizzConfigMarkup.js';
...
export const isWorkLoopExternallyDriven = false;
export const supportsRequestStorage = false;
```

즉 Fizz 엔진 입장에서 "host config"라는 이름표는 그대로지만, 그 뒤에 꽂히는 실체가 마크업 빌드에서는 `ReactFizzConfigMarkup`으로 바뀐다. **DOM 빌드와 마크업 빌드는 같은 `ReactFizzServer.js`를 공유하고, 차이는 오직 이 fork 파일 한 장이다.**

`ReactFizzConfigMarkup`의 export는 성격에 따라 네 묶음으로 나뉜다.

```
┌─────────────────────────────────────────────────────────────────────┐
│ ① DOM에서 그대로 재export (직렬화·타입)                              │
│    getChildFormatContext, makeId, pushEndInstance,                    │
│    writeStartSegment/writeEndSegment, createRenderState,              │
│    createResumableState, createRootFormatContext, doctypeChunk, ...   │
│    + RenderState/ResumableState/FormatContext 등 타입                 │
├─────────────────────────────────────────────────────────────────────┤
│ ② 부분 위임 (인자를 고정해 한 동작만 강제)                            │
│    pushStartInstance   → 검증 후 DOM 구현에 위임                       │
│    writePreambleStart   → skipBlockingShell=true 고정 위임             │
├─────────────────────────────────────────────────────────────────────┤
│ ③ no-op으로 덮어씀 (스트리밍·하이드레이션 전용 기능)                  │
│    write{Start,End}{Completed,ClientRendered}SuspenseBoundary,         │
│    pushSegmentFinale, push{Start,End}ActivityBoundary,                │
│    writeCompletedRoot, hasSuspenseyContent, pushTextInstance          │
├─────────────────────────────────────────────────────────────────────┤
│ ④ 상수·플래그                                                         │
│    isPrimaryRenderer = false, supportsClientAPIs = false              │
└─────────────────────────────────────────────────────────────────────┘
```

## 동작 흐름 — Fizz가 마크업 config로 정적 HTML을 뱉는 길

Fizz 엔진이 한 호스트 엘리먼트(예: `<div className="x">hello</div>`)를 처리할 때, 마크업 config의 함수들이 어떻게 끼어드는지 따라가 보자.

```
 Fizz 엔진이 host 컴포넌트를 렌더
      │
      ▼
 pushStartInstance(target, 'div', props, ...)      ← ② 부분 위임
      │  for (propKey in props):
      │     · propKey === 'ref' && 값 있음  → throw  ← 하이드레이션 없음
      │     · typeof 값 === 'function'      → throw  ← 이벤트 핸들러 거부
      │  통과하면 ↓
      │  return pushStartInstanceImpl(...)   (DOM 구현이 '<div class="x">' 직렬화)
      ▼
 pushTextInstance(target, 'hello', ...)            ← ③ 덮어씀
      │  target.push(escapeTextForBrowser('hello'))  → 'hello'
      │  return false   (termination 불필요)
      ▼
 pushEndInstance(...)            ← ① DOM 그대로 ('</div>')
      │
      ▼  자식 중 <Suspense>가 있었다면?
 writeStartCompletedSuspenseBoundary(dest, rs)     ← ③ 덮어씀
      │  // Markup doesn't have any instructions.
      │  return true   ← <!--$--> 주석/지시문을 '안 쓴다'
      ▼
 pushSegmentFinale(...)          ← ③ 덮어씀 (세그먼트 종결 토큰 없음)
      │  return;
      ▼  렌더가 끝나면
 writeCompletedRoot(...)         ← ③ 덮어씀 (부트스트랩 <script> 없음)
      │  return true;
      ▼
 buffer 에 순수 태그 문자열만 쌓임 → renderToHTML이 resolve
```

핵심은, **Fizz 엔진의 호출 순서는 DOM SSR과 완전히 같다는 점**이다. 다만 스트리밍·하이드레이션을 위해 무언가를 "내보내야" 하는 지점마다, 마크업 config의 함수가 아무것도 쓰지 않고 조용히 돌아온다. 그래서 결과 buffer에는 태그와 escape된 텍스트만 남는다.

## 핵심 함수

### `pushStartInstance` — ref·이벤트 핸들러를 막는 문지기

이 config에서 가장 의미 있는 함수다. DOM 구현(`pushStartInstanceImpl`)에 위임하기 **전에** props를 한 바퀴 돌며 두 종류의 값을 거부한다.

```js
export function pushStartInstance(
  target: Array<Chunk | PrecomputedChunk>,
  type: string,
  props: Object,
  ...
): ReactNodeList {
  for (const propKey in props) {
    if (hasOwnProperty.call(props, propKey)) {
      const propValue = props[propKey];
      if (propKey === 'ref' && propValue != null) {
        throw new Error(
          'Cannot pass ref in renderToHTML because they will never be hydrated.',
        );
      }
      if (typeof propValue === 'function') {
        throw new Error(
          'Cannot pass event handlers (' + propKey + ') in renderToHTML because ' +
            'the HTML will never be hydrated so they can never get called.',
        );
      }
    }
  }

  return pushStartInstanceImpl(target, type, props, ...);
}
```

거부 규칙의 근거는 둘 다 **"하이드레이션이 없다"**는 한 가지 사실에서 나온다.

- **`ref`**: ref는 DOM 노드가 클라이언트에 마운트(또는 하이드레이트)될 때 채워진다. 정적 HTML에는 마운트 단계가 없으므로 ref는 영원히 `null`로 남는다 — 조용히 무시하는 대신 "절대 채워지지 않는다"고 명시적으로 던진다.
- **함수 prop**: `onClick` 같은 이벤트 핸들러는 클라이언트에서 이벤트 시스템에 등록돼야 호출된다. 하이드레이션이 없으면 등록 자체가 일어나지 않으므로, 직렬화해 봤자 호출될 길이 없는 죽은 값이다. 그래서 prop 이름을 메시지에 넣어 던진다.

검증을 통과하면 직렬화는 DOM 구현 그대로다. 즉 **태그·속성을 HTML로 바꾸는 어려운 로직은 재사용하고, 마크업 빌드에 맞는 정책(거부)만 앞에 덧댄다.**

### `pushTextInstance` — escape만 하고 종결 토큰은 안 붙인다

```js
export function pushTextInstance(
  target: Array<Chunk | PrecomputedChunk>,
  text: string,
  renderState: RenderState,
  textEmbedded: boolean,
): boolean {
  // Markup doesn't need any termination.
  target.push(stringToChunk(escapeTextForBrowser(text)));
  return false;
}
```

텍스트는 XSS 방지를 위해 `escapeTextForBrowser`로 escape한 뒤 그대로 buffer에 넣는다. DOM SSR이라면 인접 텍스트 노드를 클라이언트가 정확히 가르도록 `<!-- -->` 같은 마커를 끼우거나 `textEmbedded` 상태를 추적하지만, 마크업은 하이드레이션이 없으니 그런 경계 표시가 필요 없다. 그래서 항상 `false`(텍스트가 "embedded" 상태로 남지 않음)를 반환하고, 주석대로 **어떤 termination도 하지 않는다**.

### no-op 묶음 — Suspense 경계·세그먼트·부트스트랩

스트리밍 SSR의 핵심 장치들이 여기서는 전부 빈 함수다. 대표적인 것들을 묶어 보면 다음과 같다.

```js
export function writeStartCompletedSuspenseBoundary(destination, renderState): boolean {
  // Markup doesn't have any instructions.
  return true;
}
export function writeStartClientRenderedSuspenseBoundary(destination, renderState,
  errorDigest, errorMessage, errorStack, errorComponentStack): boolean {
  // Markup doesn't have any instructions.
  return true;
}
export function pushSegmentFinale(target, renderState, lastPushedText, textEmbedded): void {
  // Markup doesn't need any termination.
  return;
}
export function writeCompletedRoot(destination, resumableState, renderState, isComplete): boolean {
  // Markup doesn't have any bootstrap scripts nor shell completions.
  return true;
}
export function hasSuspenseyContent(hoistableState, flushingInShell): boolean {
  // Never outline.
  return false;
}
```

각각이 무엇을 "안 하는지"가 곧 마크업 렌더의 정의다.

- **Suspense 경계 지시문 (`writeStart/EndCompletedSuspenseBoundary` 등)**: DOM SSR은 경계마다 `<!--$-->`·`<!--/$-->` 같은 주석과, 나중에 도착한 콘텐츠를 끼워 넣는 `<script>` 지시문을 쓴다. 마크업은 모든 경계를 동기적으로 끝까지 렌더하므로 그런 지시문이 필요 없다 — `true`만 반환해 "성공적으로 (아무것도 안) 썼다"고 알린다. `ClientRendered` 변종이 받는 `errorDigest`/`errorMessage` 같은 인자도 그냥 버려진다(주석대로 이 레거시 포맷에서는 플러시되지 않음).
- **`pushSegmentFinale`·`push{Start,End}ActivityBoundary`**: 스트리밍은 출력을 세그먼트 단위로 끊어 보내고 경계 토큰을 남긴다. 단일 패스 마크업에는 세그먼트도 Activity 경계 지시문도 없으므로 빈 `return`이다.
- **`writeCompletedRoot`**: DOM SSR이 셸을 완성할 때 부트스트랩 `<script>`(클라이언트 React 로드·하이드레이션 트리거)를 내보내는 자리다. 마크업은 클라이언트 코드를 붙일 일이 없으니 부트스트랩 스크립트도, 셸 완료 처리도 없다.
- **`hasSuspenseyContent`**: 항상 `false`를 반환해, Fizz가 콘텐츠를 별도 경계로 분리(outline)하지 않게 만든다. 출력을 한 덩어리로 유지하려는 것이다.

### `writePreambleStart` — preamble 시작, 단 블로킹 셸은 건너뛴다

전부 no-op은 아니다. preamble(문서 앞부분, `<head>` 등)은 DOM 구현으로 위임하되 **인자 하나를 강제로 고정**한다.

```js
export function writePreambleStart(
  destination, resumableState, renderState,
  skipBlockingShell: boolean,
): void {
  return writePreambleStartImpl(
    destination, resumableState, renderState,
    true, // skipBlockingShell
  );
}
```

호출자가 넘긴 `skipBlockingShell` 값을 무시하고 항상 `true`로 못박아 DOM 구현을 부른다. 블로킹 셸(하이드레이션을 막는 동기 셸)이라는 개념 자체가 마크업에는 없으므로, 그 처리를 항상 건너뛰게 한다. `getViewTransitionFormatContext` 역시 비슷한 결로, view transition 정보를 무시하고 `parentContext`를 그대로 돌려준다(주석: "ViewTransition reveals are not supported in markup renders").

### `isPrimaryRenderer` / `supportsClientAPIs` — 임베드 가능성과 훅 차단

```js
// Allow embedding inside another Fizz render.
export const isPrimaryRenderer = false;

// Disable Client Hooks
export const supportsClientAPIs = false;
```

- **`isPrimaryRenderer = false`**: 이 렌더러를 "주(primary) 렌더러가 아니다"라고 선언한다. 주 렌더러만 쓸 수 있는 전역 자원(예: 문서 단위 ID 카운터 같은 단일 소유 상태)을 점유하지 않겠다는 뜻이라, **다른 Fizz 렌더 안에 이 마크업 렌더를 끼워 넣어도 충돌하지 않는다.** `renderToHTML`로 만든 HTML 조각을 바깥 SSR 출력의 일부로 임베드하는 시나리오를 위한 설정이다.
- **`supportsClientAPIs = false`**: 클라이언트 전용 훅(useState 등 상호작용성을 전제로 하는 API)을 끈다. 마크업은 정적 출력이므로, 클라이언트 API에 의존하는 컴포넌트는 이 단계에서 막혀야 한다.

### `createStringDecoder` — Flight 클라이언트용 빈 stub

마크업 빌드는 (`ReactMarkupServer.js` 경로에서) Flight로 트리를 먼저 직렬화한 뒤 그 결과를 Fizz로 렌더한다. 이때 react-client(Flight 클라이언트)도 함께 빌드되는데, 그 host config(`ReactFlightClientConfig.markup.js`)는 stream config를 `ReactMarkupLegacyClientStreamConfig.js`에서 가져온다. 그 파일의 전부가 바이트 디코더의 **빈 stub**이다.

```js
// packages/react-markup/src/ReactMarkupLegacyClientStreamConfig.js
export type StringDecoder = null;

export function createStringDecoder(): null {
  return null;
}

export function readPartialStringChunk(decoder: StringDecoder, buffer: Uint8Array): string {
  throw new Error('Not implemented.');
}

export function readFinalStringChunk(decoder: StringDecoder, buffer: Uint8Array): string {
  throw new Error('Not implemented.');
}
```

일반 Flight 클라이언트는 네트워크에서 받은 `Uint8Array` 바이트 청크를 `StringDecoder`(보통 `TextDecoder` 래퍼)로 점진적으로 문자열로 디코드한다. 하지만 마크업은 **같은 프로세스 안에서 Flight가 만든 결과를 이미 문자열로 들고 있다**(`ReactMarkupServer.js`의 `flightDestination.push`가 문자열 청크를 받아 `processFlightStringChunk`로 바로 넘긴다). 따라서 바이트→문자열 디코드 경로는 절대 타지 않는다. `createStringDecoder`는 `null`을 돌려주는 자리만 채우고, `readPartial/FinalStringChunk`는 만에 하나 불리면 버그라는 의미로 `throw 'Not implemented.'`를 둔다 — "지원 안 함"을 조용한 빈 함수가 아니라 명시적 에러로 표현한 것이다.

## 설계 포인트 / 확장점

- **fork 치환으로 기능을 끈다.** 마크업 전용 동작은 `if (isMarkup)` 같은 런타임 분기가 아니라, `ReactFizzConfig.markup.js`가 `ReactFizzConfigMarkup`을 재export하는 **빌드 시 fork 선택**으로 달성된다. Fizz 엔진(`ReactFizzServer.js`) 코드는 한 줄도 마크업을 모른다. 이것이 `forks/` 패턴의 본질이다(스타일 가이드 §7의 host config 경계).
- **"재사용 + 정책 덧대기".** 어려운 직렬화 로직(태그·속성·텍스트 escape)은 DOM 구현을 그대로 재export하고, 마크업이 달라야 하는 지점만 ① no-op으로 덮거나 ② 인자를 고정해 위임하거나 ③ 검증을 앞에 덧댄다. 덮어쓰기는 같은 이름으로 다시 `export function`을 선언해 재export를 가린다.
- **거부는 조용하지 않게.** `pushStartInstance`의 ref/핸들러 거부와 `read*StringChunk`의 `Not implemented.`는 모두 **명시적 throw**다. "정적 HTML에서는 의미 없는 입력"을 무시하지 않고 에러로 드러내, 사용자가 잘못된 가정(이 HTML이 인터랙티브할 것이라는)을 하지 못하게 막는다.
- **임베드를 1급 시나리오로 본다.** `isPrimaryRenderer = false`는 이 config가 독립 페이지뿐 아니라 **다른 Fizz 렌더 안의 조각**으로 쓰일 것을 전제한다. 전역 단일 소유 자원을 점유하지 않는다는 계약이다.
- **확장점은 거의 없다.** 이 config에는 feature flag 분기가 없고 환경별 fork도 없다(`ReactServerStreamConfig`처럼 stream 추상에 의존할 뿐이다). 동작을 바꾸려면 이 파일의 함수를 직접 고치는 수밖에 없는, 의도적으로 단순한 설정 레이어다.

## 정리

`ReactFizzConfigMarkup`은 **"스트리밍·하이드레이션을 들어낸 Fizz host config"**다. DOM Fizz config의 직렬화 함수는 거의 그대로 재export하되, Suspense 경계 지시문·세그먼트 종결·부트스트랩 스크립트처럼 스트리밍·하이드레이션에만 필요한 함수는 전부 `return true`/빈 `return`의 no-op으로 덮는다. `pushStartInstance`는 ref와 함수형 prop을 명시적 throw로 거부하는데, 그 근거는 "이 HTML은 절대 하이드레이트되지 않으므로 그 값들은 영원히 쓰이지 않는다"는 한 문장이다. `isPrimaryRenderer`/`supportsClientAPIs`를 `false`로 두어 다른 Fizz 렌더 안에 임베드 가능하게 하고 클라이언트 훅을 막으며, 짝을 이루는 `ReactMarkupLegacyClientStreamConfig`는 같은 프로세스 안에서 디코드가 필요 없는 Flight 클라이언트를 위해 `StringDecoder`를 빈 stub으로 제공한다. 이 모든 차이는 빌드 시 `ReactFizzConfig.markup.js` fork 한 장으로 Fizz 엔진에 주입된다 — 엔진은 그대로, 설정만 갈아 끼우는 구조다.
