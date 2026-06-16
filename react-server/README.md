# react-server — 커스텀 스트리밍 서버 렌더러를 위한 내부 엔진

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-server@0.1.0` (private)

## 한 줄 정의

`react-server`는 **호스트(Node/Edge/Bun/Browser)와 묶이지 않은, 두 개의 서버 측 렌더링 엔진을 담은 React 내부 패키지**다. 하나는 React Server Components 트리를 직렬화 모델 스트림으로 내보내는 **Flight 서버**, 다른 하나는 컴포넌트 트리를 HTML로 점진 스트리밍하는 SSR 엔진 **Fizz**다. 두 엔진 모두 바이트 쓰기·번들러 참조·DOM 출력 같은 호스트 관심사를 **빌드 시 교체되는 shim 모듈**로부터 주입받는다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "React package for creating custom streaming server renderers.",
```

"렌더러를 만든다"가 아니라 "렌더러를 **만들기 위한**(for creating)" 패키지라는 점이 핵심이다. `react-dom/server`·`react-server-dom-webpack` 같은 실제 렌더러가 이 엔진을 감싸 쓴다. 패키지는 `private: true`라 npm에 직접 배포되지 않고, 빌드 시 다른 패키지 안으로 인라인된다.

## 이 모듈이 푸는 문제

서버에서 React를 렌더하는 일은 두 갈래로 갈린다.

- **HTML 스트리밍(SSR)**: 컴포넌트 트리를 한 번 렌더해 HTML 문자열 바이트로 만들고, Suspense 경계가 풀리는 대로 조각조각 흘려보낸다. 브라우저는 첫 바이트부터 화면을 그리기 시작한다. — 이것이 **Fizz**다.
- **Server Components 직렬화(RSC)**: 서버에서만 도는 컴포넌트 트리를, HTML이 아니라 "클라이언트가 다시 조립할 수 있는 직렬화 모델"(행 단위 와이어 포맷)로 내보낸다. client reference·promise·서버 액션 같은 특수 값까지 인코딩한다. — 이것이 **Flight**다.

두 엔진은 공통 난제를 안고 있다. **렌더링 로직은 호스트와 무관해야 하지만, 출력은 철저히 호스트에 묶여 있다.** Node의 stream에 쓰는 것과 Edge의 `ReadableStream`에 쓰는 것, webpack 모듈 ID와 Turbopack 모듈 ID는 모두 다르다. 매 엔진마다 호스트별 분기를 `if`로 흩뿌리면 6000줄짜리 엔진이 호스트 수만큼 오염된다.

`react-server`는 이 문제를 **호스트 설정(host config) shim**으로 푼다. 엔진(`ReactFlightServer.js`·`ReactFizzServer.js`)은 `ReactServerStreamConfig`·`ReactFlightServerConfig`·`ReactFizzConfig`라는 가상 모듈에서 `writeChunk`·`resolveClientReference`·`pushStartInstance` 같은 함수를 import할 뿐이다. 이 세 파일의 실제 본문은 단 한 줄이다.

```js
throw new Error('This module must be shimmed by a specific renderer.');
```

빌드 시 Rollup이 이 import를 호스트별 fork 파일(`forks/ReactFizzConfig.dom-node.js` 등)로 **치환**한다. 런타임 `if` 분기가 아니라 **파일 교체**다 — 엔진 코드에는 호스트 이름이 단 한 번도 등장하지 않는다. 이 경계 덕분에 같은 Fizz 엔진이 Node·Edge·Bun·Browser·정적 prerender·`react-markup`(마크업 전용)까지 전부를 구동한다. (이 메커니즘은 [1장](01-공유-기반-호스트-설정과-스트림-경계.md)에서 깊게 다룬다.)

## 의존 관계

```
   ┌─────────────────────────────────────────────────────────────────────┐
   │  상위 렌더러 패키지 (이 엔진을 host config로 shim해 감싸 씀)          │
   │                                                                       │
   │   Fizz 소비자                      Flight 소비자                       │
   │   ├ react-dom/server               ├ react-server-dom-webpack         │
   │   │   (Node/Edge/Bun/Browser/      ├ react-server-dom-turbopack       │
   │   │    Static)                     ├ react-server-dom-parcel          │
   │   ├ react-markup                   ├ react-server-dom-esm/unbundled   │
   │   └ react-noop-renderer            ├ react-flight-server-fb           │
   │                                    └ react-noop-renderer              │
   └───────────────┬──────────────────────────────┬────────────────────────┘
                   │ index.js (Fizz)               │ flight.js (Flight)
                   │ default export = (hostConfig) │ default export = (hostConfig)
                   │   => FizzAPI                   │   => FlightServerAPI
                   ▼                                ▼
        ┌──────────────────────────────────────────────────────┐
        │                react-server (이 패키지)                │
        │                                                        │
        │   ReactFizzServer.js          ReactFlightServer.js     │
        │   (HTML 스트리밍 SSR)         (RSC 직렬화)             │
        │        │                            │                  │
        │        ▼  import (빌드 시 fork로 치환)  ▼               │
        │   ReactFizzConfig          ReactFlightServerConfig     │
        │   ReactServerStreamConfig  ReactServerStreamConfig     │
        │   (throw-shim → forks/*)   (throw-shim → forks/*)      │
        └───────────────────────────┬──────────────────────────┘
                                     │ 의존
        ┌────────────────────────────┼────────────────────────────┐
        ▼                            ▼                            ▼
   react (공유)                 scheduler                    shared/*
   ReactSharedInternals         scheduleWork (config 경유)   ReactFeatureFlags
   ReactSymbols / ReactLazy                                  ReactTypes 등
```

- **이 패키지에 의존하는 모듈(소비자)**: 모두 "엔진을 감싸는 렌더러"다. 빌드 설정이 `index.js`/`flight.js`를 팩토리 함수(`$$$reconciler`)로 감싸고, 소비자는 host config 객체를 넘겨 엔진 API를 돌려받는다. Fizz 쪽은 `react-dom/server`(가장 큰 소비자), `react-markup`, `react-noop-renderer`. Flight 쪽은 `react-server-dom-*`(webpack/turbopack/parcel/esm) 번들러별 패키지와 `react-flight-server-fb`다.
- **react-server가 의존하는 것**: 호스트 관심사는 전부 config shim으로 빠졌으므로, 엔진이 직접 의존하는 것은 좁다. `react`의 공유 내부(`ReactSharedInternals`·`ReactSymbols`·`ReactLazy`), `shared/*`(feature flag·타입·직렬화 에러), 그리고 작업을 다음 틱으로 미루는 `scheduleWork`/`scheduleMicrotask`(이마저도 stream config를 통해 주입된다). `scheduler` 패키지 자체에 대한 직접 의존은 호스트 config 쪽에 있다.
- **두 진입점은 완전히 분리돼 있다**: `index.js`는 Fizz만, `flight.js`는 Flight만 export한다. 한 소비자가 둘을 동시에 쓰더라도 각각 다른 host config로 따로 인스턴스화한다.

## 두 엔진, 한 패키지

이 패키지를 읽을 때 가장 중요한 분리선은 **Flight ↔ Fizz**다. 둘은 같은 디렉토리에 살지만 출력물도, 방향도, 자료구조도 다르다.

```
            ┌────────────────────────────┬────────────────────────────┐
            │        Flight 서버          │           Fizz             │
            ├────────────────────────────┼────────────────────────────┤
   출력     │ 직렬화 모델 행(row) 스트림  │ HTML 바이트 스트림          │
   방향     │ 서버 → 클라이언트(+ Reply: │ 서버 → 브라우저(단방향)     │
            │   클라이언트 → 서버 액션)   │                            │
   단위     │ Task → chunk(row)          │ RenderTask → Segment →      │
            │                            │   SuspenseBoundary          │
   엔트리   │ flight.js                  │ index.js                    │
   엔진     │ ReactFlightServer.js       │ ReactFizzServer.js          │
            │   (~6,600줄)               │   (~6,500줄)                │
   대표소비 │ react-server-dom-webpack   │ react-dom/server            │
            └────────────────────────────┴────────────────────────────┘
```

두 엔진은 놀랄 만큼 닮은 골격을 공유한다 — `createRequest`로 요청 객체를 만들고, `Task`를 큐에 쌓고, `performWork` 루프가 `retryTask`로 작업을 진행하다 thenable을 만나면 멈췄다가 `pingTask`로 재개하고, 완료분을 `flush*`로 흘려보낸다. 하지만 "무엇을 만들어 흘려보내는가"가 근본적으로 달라, 이 해설서도 Flight(2~5장)와 Fizz(6~8장)를 나눠 다룬다.

## 하위 챕터

read 순서는 번호 순이다. 1장(공유 기반)을 먼저 읽고, 관심 엔진 쪽으로 내려가면 된다.

**공유 기반**

1. [01-공유-기반-호스트-설정과-스트림-경계.md](01-공유-기반-호스트-설정과-스트림-경계.md) — 두 엔진이 공통으로 의존하는 호스트 추상화 계층. `Destination`/`Chunk` 바이트 쓰기 API, `ReactServerStreamConfig`가 빌드 시 Node/Edge/Bun/Browser fork로 교체되는 throw-shim 메커니즘, `ReactFlightServerConfig`·`ReactFizzConfig`의 동일한 패턴, 그리고 런타임 `if` 분기가 아니라 파일 교체로 호스트를 갈아끼우는 fork 구조.

**Flight 서버 (RSC 직렬화) — `ReactFlightServer.js` 외**

2. [02-flight-엔진-요청과-태스크-루프.md](02-flight-엔진-요청과-태스크-루프.md) — Flight 서버의 심장인 `Request`/`Task` 생명주기와 실행 루프. `createRequest`/`createTask` → `pingTask` → `performWork` → `retryTask` → `flushCompletedChunks` 작업 큐 흐름, `renderElement`·`renderFunctionComponent`로 Server Component를 호출하고 반환값(thenable 포함)을 처리하는 과정, RSC 전용 Hooks 디스패처와 thenable 처리(`ReactFlightHooks`/`ReactFlightThenable`).
3. [03-flight-값-직렬화와-참조-체계.md](03-flight-값-직렬화와-참조-체계.md) — JS 값을 와이어 포맷 행으로 바꾸는 직렬화 계층. `resolveModel`과 `serialize*` 계열 함수, client reference(번들러 모듈 ID)·server reference·temporary reference·lazy·promise·typed array·Blob·Map/Set/FormData가 각각 어떤 마커로 인코딩되는지, outlining(큰 값을 별도 행으로 분리)과 atomic chunk 쌍 처리.
4. [04-flight-디버그-정보와-비동기-시퀀스-추적.md](04-flight-디버그-정보와-비동기-시퀀스-추적.md) — 개발 모드에서 RSC가 클라이언트로 보내는 디버그 채널. `async_hooks` 기반 비동기 시퀀스 추적(`visitAsyncNode`·`emitAsyncSequence`), I/O·컴포넌트 타이밍 `forwardDebugInfo`, V8 스택 트레이스 수집(`ReactFlightStackConfigV8`), 서버 `console` 호출 패칭·전송(`ReactServerConsoleConfig*`).
5. [05-flight-reply-서버-액션-역직렬화.md](05-flight-reply-서버-액션-역직렬화.md) — 클라이언트→서버 방향(Server Actions)의 역직렬화 엔진. 와이어 포맷/`FormData`를 다시 JS 값 그래프로 복원하는 `createResponse`·`parseModelString`·`resolveField`, 바인딩된 서버 참조를 실제 함수로 로드하는 `decodeAction`/`decodeFormState`, 파일 청크를 `FormData`로 모으는 backing store.

**Fizz (HTML 스트리밍 SSR) — `ReactFizzServer.js` 외**

6. [06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md](06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md) — HTML 스트리밍 SSR 엔진 Fizz의 렌더(work) 단계. `Request`/`RenderTask`/`Segment` 자료구조, `createRequest`·`createRenderTask`·`pingTask`·`performWork`·`retryTask` 루프, `renderNode`/`renderElement`가 컴포넌트(함수·클래스·forwardRef·memo·lazy)를 분기 렌더해 세그먼트를 채우는 흐름과 컴포넌트 스택 추적.
7. [07-fizz-suspense-스트리밍과-resume-replay.md](07-fizz-suspense-스트리밍과-resume-replay.md) — Fizz의 출력(flush) 단계와 Suspense 스트리밍. `SuspenseBoundary` 생성·완료·에러, `SuspenseList` 행 순서 제어, `flushCompletedQueues`가 shell→경계→세그먼트를 점진적으로 흘려보내는 진행적 로딩, prerender 후 이어 그리는 `resumeRequest`/`replay`와 postpone(부분 사전 렌더) 메커니즘.
8. [08-fizz-컴포넌트-렌더-지원-모듈.md](08-fizz-컴포넌트-렌더-지원-모듈.md) — Fizz가 컴포넌트를 서버에서 한 번 렌더할 때 필요한 보조 런타임. SSR용 Hooks 디스패처(`useId`·`useState` 등 서버 제약), 클래스 컴포넌트 생명주기, 새 Context와 레거시 Context, 트리 위치 기반 ID(`TreeContext`), Suspense용 thenable 처리, ViewTransition 컴포넌트 처리.

## 전체 디렉토리 구조

```
packages/react-server/
│
├── index.js                  ★ Fizz 진입점 → src/ReactFizzServer (+ ReactFizzConfig)
├── flight.js                 ★ Flight 진입점 → src/ReactFlightServer (+ ReactFlightServerConfig)
├── package.json              name: "react-server", private, v0.1.0
├── npm/                       배포용 래퍼(index.js / flight.js)
│
└── src/
    │
    │── ── ── 공유 기반: 호스트 설정 shim (1장) ── ── ──
    ├── ReactServerStreamConfig.js     ★ throw-shim — 바이트 쓰기 API 추상화
    ├── ReactFlightServerConfig.js     ★ throw-shim — Flight 번들러/참조 추상화
    ├── ReactFizzConfig.js             ★ throw-shim — Fizz DOM 출력 추상화
    ├── ReactFlightServerConfigBundlerCustom.js   커스텀 번들러용 베이스
    ├── ReactSharedInternalsServer.js     서버용 ReactSharedInternals
    ├── createFastHashJS.js               경계 ID용 빠른 해시
    │
    ├── forks/                          ★ 빌드 시 위 config로 치환되는 호스트별 실체
    │   ├── ReactServerStreamConfig.dom-node/edge/bun/browser/...
    │   ├── ReactFlightServerConfig.dom-{node,edge,browser}-{webpack,turbopack,parcel,esm,...}
    │   ├── ReactFizzConfig.dom / dom-node / dom-edge / dom-legacy / markup / noop / custom
    │   └── *.noop.js / *.custom.js / *.markup.js / *-fb.js   (테스트·커스텀·메타 내부)
    │
    │── ── ── Flight 서버: RSC 직렬화 (2~5장) ── ── ──
    ├── ReactFlightServer.js            ★ 엔진 — 루프·렌더·직렬화 (~6,600줄) [2·3·4장]
    ├── ReactFlightReplyServer.js       ★ Reply — 서버 액션 인자 역직렬화 (~2,000줄) [5장]
    ├── ReactFlightActionServer.js         decodeAction/decodeFormState 진입 [5장]
    ├── ReactFlightReplyBackingFormData.js  파일 청크 → FormData backing store [5장]
    ├── ReactFlightHooks.js                RSC 전용 Hooks 디스패처 [2장]
    ├── ReactFlightThenable.js             thenable(use) 처리 [2장]
    ├── ReactFlightCallUserSpace.js        사용자 코드 호출 경계(스택 정리)
    ├── ReactFlightServerTemporaryReferences.js  temporary reference 집합 [3장]
    ├── ReactFlightAsyncSequence.js        async_hooks 시퀀스 노드 [4장]
    ├── ReactFlightStackConfigV8.js        V8 스택 트레이스 수집 [4장]
    ├── ReactFlightServerConfigDebugNode.js / DebugNoop.js   디버그 채널 fork [4장]
    ├── ReactServerConsoleConfigServer/Browser/Plain.js      서버 console 패칭·전송 [4장]
    └── flight/
        ├── ReactFlightAsyncDispatcher.js     RSC async 디스패처(cache 등)
        └── ReactFlightCurrentOwner.js        현재 owner 추적(디버그)
    │
    │── ── ── Fizz: HTML 스트리밍 SSR (6~8장) ── ── ──
    ├── ReactFizzServer.js              ★ 엔진 — 렌더·flush·boundary·resume (~6,500줄) [6·7장]
    ├── ReactFizzHooks.js                  SSR용 Hooks 디스패처 [8장]
    ├── ReactFizzClassComponent.js         클래스 컴포넌트 생명주기 [8장]
    ├── ReactFizzNewContext.js             새 Context API 처리 [8장]
    ├── ReactFizzLegacyContext.js          레거시 Context 처리 [8장]
    ├── ReactFizzTreeContext.js            트리 위치 기반 ID(useId 토대) [8장]
    ├── ReactFizzThenable.js               Suspense용 thenable 처리 [8장]
    ├── ReactFizzViewTransitionComponent.js  ViewTransition 처리 [8장]
    ├── ReactFizzAsyncDispatcher.js        SSR async 디스패처(cache)
    ├── ReactFizzComponentStack.js         컴포넌트 스택 추적 [6장]
    ├── ReactFizzCurrentTask.js            현재 Task 추적
    └── ReactFizzCallUserSpace.js          사용자 코드 호출 경계
    │
    └── __tests__/                      ReactFlightServer / ReactServer / AsyncDebugInfo 테스트
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 **OSS 기본 fork**(예: `forks/ReactFizzConfig.dom-node.js`, `forks/ReactFlightServerConfig.dom-node-webpack` 계열)를 기준으로 설명하고, `*-fb`·`*-turbopack`·`*-parcel`·`markup`·`noop` 등 나머지 fork는 1장에서 "무엇이 어느 빌드에서 왜 다른가"만 짚는다. **엔진 두 파일(`ReactFlightServer.js`·`ReactFizzServer.js`)은 호스트 이름을 모른다** — 호스트별 차이는 전부 `forks/`에 있다는 점을 기억하고 읽으면 6000줄짜리 엔진이 훨씬 단순하게 보인다.
