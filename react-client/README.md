# react-client — Flight 클라이언트 런타임

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-client@0.1.0` (private, 번들러 패키지에 내장됨)

## 한 줄 정의

`react-client`는 **React Server Components(RSC/Flight)의 클라이언트 측 런타임**이다. `react-server`가 서버에서 만들어 흘려보낸 직렬화 스트림을 받아, 바이트/문자 청크를 행(row) 단위로 파싱하고, 각 행을 Promise 기반 청크로 적재한 뒤, `$`-접두사 모델 문자열을 역직렬화해 Element·Promise·Lazy·Map/Set/Stream 등으로 되살린다. 반대 방향으로는 서버 액션(Server Action) 호출 인자를 직렬화해 서버로 돌려보낸다.

`package.json`의 description이 패키지 성격을 한 줄로 요약한다.

```json
"description": "React package for consuming streaming models.",
```

여기서 "streaming models(스트리밍 모델)"이 핵심이다. 이 패키지는 화면을 직접 그리지 않는다 — 서버가 보낸 **직렬화된 React 트리(모델)**를 소비해 다시 살아 있는 객체 그래프로 복원하는 일만 한다. 실제 렌더는 그 복원된 트리를 받은 `react-dom`이 한다.

## 이 모듈이 푸는 문제

서버 컴포넌트는 서버에서 실행되고, 그 결과를 클라이언트로 보내야 한다. 그런데 React 트리는 그냥 JSON이 아니다 — Element, Promise, Lazy, 클라이언트 컴포넌트 참조, 순환 참조, Map/Set, ReadableStream까지 담는다. 게다가 서버는 트리 전체가 준비될 때까지 기다리지 않고 **준비된 부분부터 스트리밍**한다. 그래서 클라이언트는 다음 네 가지를 동시에 풀어야 한다.

- **점진적 파싱**: 네트워크에서 청크가 조각조각 도착한다. 한 행(row)이 여러 청크에 걸쳐 있을 수도, 한 청크에 여러 행이 들어 있을 수도 있다. 바이트/문자 경계와 무관하게 행을 재조립해야 한다. → 02장
- **미해소 참조의 비동기 봉합**: 자식이 부모보다 먼저 도착할 수 있다. 아직 안 온 데이터를 가리키는 참조는 일단 PENDING 청크로 두고, 나중에 그 데이터가 도착하면 자동으로 이어 붙여야 한다. → 01·03장
- **타입 복원(역직렬화)**: 순수 JSON으로는 표현 못 하는 Element·Promise·Lazy·Map/Set 등을 `$`-접두사 마커 문자열로 인코딩한 것을, 클라이언트에서 다시 진짜 객체로 되살려야 한다. → 03장
- **양방향 통신**: 클라이언트가 서버 액션을 호출하면, 그 인자(함수가 섞인 객체 그래프, File, Promise 등)를 거꾸로 직렬화해 서버로 보내야 한다. → 04장

`react-client`는 이 네 문제를 **`react-server`의 직렬화 포맷과 한 쌍을 이루는 디코더/인코더**로 푼다. 서버가 쓰는 방식과 클라이언트가 읽는 방식이 정확히 대칭이어야 하므로, 두 패키지는 같은 와이어 포맷 명세를 공유한다.

핵심 자료구조는 `ReactPromise`를 상속한 **`SomeChunk`(7-상태 머신)**다. 도착한 데이터든 아직 안 온 데이터든 전부 "청크"라는 하나의 Promise-유사 객체로 표현하고, 상태 전이로 점진적 도착을 흡수한다. 이 한 가지 추상이 위 네 문제를 한데 묶는다(01장).

## 의존 관계

```
   소비자 (client 엔트리들)
   ┌──────────────────────────────────────────────────────────────┐
   │ react-server-dom-webpack/turbopack/parcel  ·client/*          │
   │   ReactFlightDOMClientBrowser / ...Edge / ...Node             │
   │   → createFromReadableStream / createFromFetch /              │
   │     encodeReply / createServerReference 를 노출               │
   └───────────────────────────────┬──────────────────────────────┘
                                    │ import { createResponse, getRoot,
                                    │   processBinaryChunk, processReply, ... }
                       ┌────────────▼─────────────┐
                       │       react-client        │   ← 이 패키지
                       │  ReactFlightClient (디코더)│
                       │  ReactFlightReplyClient    │
                       │       (인코더)             │
                       └────┬───────────────┬──────┘
                            │               │ import { resolveClientReference,
       의존 (정적·항상) ──┐ │               │   requireModule, createStringDecoder,
                          ▼ ▼               ▼   bindToConsole, ... }
   ┌───────────────────────────┐   ┌─────────────────────────────────────┐
   │ shared/                   │   │ ReactFlightClientConfig.js (shim)    │
   │  · ReactFeatureFlags      │   │   throw '...must be shimmed...'      │
   │  · ReactTypes / ReactSymbols│  │        ↑ 빌드 시 fork로 교체         │
   │ react/src/ReactLazy 등    │   │  forks/ReactFlightClientConfig.*     │
   └───────────────────────────┘   │   (번들러 × 타겟 행렬, 03·05장)      │
                                    │     ↓ 실제 구현 주입                 │
                                    │  react-server-dom-*/client/Bundler* │
                                    │  react-dom-bindings/...ConfigDOM    │
                                    └─────────────────────────────────────┘
```

- **이 패키지를 쓰는 모듈**: `react-server-dom-webpack`·`react-server-dom-turbopack`·`react-server-dom-parcel`의 **client 엔트리**들이다. 예를 들어 `react-server-dom-webpack/src/client/ReactFlightDOMClientBrowser.js`가 `react-client/src/ReactFlightClient`에서 `createResponse`·`getRoot`·`processBinaryChunk` 등을 가져와 `createFromReadableStream` 같은 공개 API로 감싼다. 즉 앱 개발자가 직접 import하는 패키지는 `react-server-dom-*`이고, 그 안의 엔진이 `react-client`다.
- **이 패키지가 의존하는 것 (항상)**: `shared/ReactFeatureFlags`(`enableProfilerTimer`·`enableComponentPerformanceTrack`·`enableAsyncDebugInfo` 등으로 디버그·관측 경로가 갈린다), `shared/ReactTypes`·`shared/ReactSymbols`, `react/src/ReactLazy` 같은 React 코어 타입.
- **이 패키지가 의존하는 것 (fork로 교체)**: `ReactFlightClientConfig.js`는 **던지는 shim**이다(`throw new Error('This module must be shimmed by a specific renderer.')`). 실제 구현은 빌드 시 `forks/ReactFlightClientConfig.*` 중 하나로 교체되고, 그 fork가 다시 번들러별 모듈(`react-server-dom-webpack/.../ReactFlightClientConfigBundlerWebpack`)과 DOM 바인딩(`react-dom-bindings/.../ReactFlightClientConfigDOM`)을 re-export해 끼워 넣는다. 이 fork 경계가 05장의 주제다.
- **`react-server`와의 짝**: 직접적인 코드 import는 거의 없지만(타입 정도), **와이어 포맷을 공유**한다. 서버의 직렬화 규칙(`$`-마커, 행 태그 `I/H/E/T/R/X/C` 등)이 바뀌면 이 패키지의 파서도 같이 바뀌어야 한다. 논리적으로는 가장 강하게 결합된 상대다.

## 하위 챕터

`react-client`는 디코더(`ReactFlightClient.js`, 약 5,400줄)와 인코더(`ReactFlightReplyClient.js`, 약 1,460줄)를 중심으로 한 큰 모듈이라 5개 챕터로 나눈다. 추천 읽는 순서는 번호 순이다. 01→02→03이 "서버→클라이언트" 디코딩 경로를 자료구조→파싱→복원 순서로 따라가고, 04가 반대 방향, 05가 그 전체를 떠받치는 fork·관측 인프라다.

1. [01-청크-모델과-Response-수명주기.md](01-청크-모델과-Response-수명주기.md) — Flight 클라이언트의 자료구조 토대. `ReactPromise`를 상속한 `SomeChunk`의 7개 상태(PENDING/BLOCKED/RESOLVED_MODEL/RESOLVED_MODULE/INITIALIZED/ERRORED/HALTED)와 전이, `getChunk`·`createPendingChunk`·`wakeChunk`·`triggerErrorOnChunk`·`initializeModelChunk`가 만드는 상태 머신, 그리고 `Response`/`WeakResponse` 컨테이너와 `getRoot`.
2. [02-스트림-파싱-와이어포맷.md](02-스트림-파싱-와이어포맷.md) — `processBinaryChunk`·`processStringChunk`의 행 파서 상태 머신(ROW_ID→TAG→LENGTH→CHUNK)과 `processFullStringRow`/`processFullBinaryRow`의 태그 디스패치(I/H/E/T/R/X/C 등), 거기서 호출되는 `resolveModel`·`resolveText`·`resolveModule`·`resolveError`·`resolveStream`, 그리고 Web/Node로 갈리는 `StringDecoder` fork.
3. [03-모델-역직렬화와-참조-해소.md](03-모델-역직렬화와-참조-해소.md) — RESOLVED_MODEL 청크가 초기화될 때 도는 `parseModel`·`reviveModel`·`parseModelString`의 `$`-접두사 디스패치(`$L` lazy·`$@` promise·`$h` server ref·`$T` temp ref·`$Q` map·`$W` set 등), `getOutlinedModel`과 `waitForReference`/`fulfillReference`/`rejectReference`로 미해소 청크를 비동기로 잇는 메커니즘, `createElement`·`initializeElement`·`createLazyChunkWrapper`·`loadServerReference`.
4. [04-서버액션-인자-직렬화-Reply.md](04-서버액션-인자-직렬화-Reply.md) — 클라이언트→서버 방향. `processReply`가 인자 그래프를 FormData/JSON으로 직렬화하는 과정(`serializeByValueID`·`serializePromiseID` 등 마커, `encodeFormData`), `registerServerReference`·`createServerReference`·`createBoundServerReference`와 `bind` 의미, 그리고 직렬화 불가 값을 잇는 temporary reference set(`ReactFlightTemporaryReferences`)의 write/read.
5. [05-config-fork-경계와-디버그-관측.md](05-config-fork-경계와-디버그-관측.md) — `ReactFlightClientConfig.js`가 던지는 shim이고 실제 구현이 `forks/` 행렬(번들러×타겟)로 교체 주입되는 경계, console/debug 환경별 fork(Browser/Node/Plain/Server), DevTools 주입(`injectIntoDevTools`), 그리고 `enableComponentPerformanceTrack` 기반 서버 컴포넌트·IO 타이밍을 user timing으로 마킹하는 `ReactFlightPerformanceTrack`.

## 전체 디렉토리 구조

```
packages/react-client/
│
├── package.json            name: "react-client", version 0.1.0 (private)
│
└── src/
    │  ── 코어 엔진 (OSS 기본 경로에서 항상 쓰임) ──
    ├── ReactFlightClient.js              ★ 디코더 본체 ~5,400줄         [01·02·03]
    │                                       청크 상태머신·행 파서·역직렬화·DevTools 주입
    ├── ReactFlightReplyClient.js         ★ 인코더 본체 ~1,460줄         [04]
    │                                       서버 액션 인자 직렬화·server reference
    ├── ReactFlightTemporaryReferences.js   직렬화 불가 값의 임시 참조 set [04]
    │
    │  ── config shim (★ 던지는 stub — 빌드 시 forks/* 로 교체) ──
    ├── ReactFlightClientConfig.js        ★ throw '...must be shimmed...' [05]
    │
    │  ── 스트림 디코더 fork (StringDecoder: 환경별) ──         [02]
    ├── ReactFlightClientStreamConfigWeb.js   TextDecoder 기반 (브라우저/Edge)
    ├── ReactFlightClientStreamConfigNode.js  Node Buffer 기반
    │
    │  ── console 패치 fork (서버 로그 재생 시 콘솔 출력) ──     [05]
    ├── ReactClientConsoleConfigBrowser.js    브라우저 (badge·스타일)
    ├── ReactClientConsoleConfigServer.js     SSR 환경
    ├── ReactClientConsoleConfigPlain.js      플레인(터미널)
    │
    │  ── debug 채널 fork (소스 위치·eval 가용성 등 dev 관측) ── [05]
    ├── ReactClientDebugConfigBrowser.js
    ├── ReactClientDebugConfigNode.js
    ├── ReactClientDebugConfigPlain.js
    │
    │  ── 관측·디버그 보조 ──
    ├── ReactFlightClientDevToolsHook.js      DevTools 훅 주입 헬퍼       [05]
    ├── ReactFlightPerformanceTrack.js     ★ ~650줄 user timing 마킹      [05]
    │                                       서버 컴포넌트·IO 타이밍 트랙
    │
    ├── forks/
    │   │  ── config shim 의 실제 교체본 (번들러 × 타겟 행렬) ── [05]
    │   ├── ReactFlightClientConfig.dom-browser.js   ★ OSS 기본 (webpack×browser)
    │   ├── ReactFlightClientConfig.dom-node.js          webpack × node(SSR)
    │   ├── ReactFlightClientConfig.dom-edge-webpack.js  webpack × edge
    │   ├── ReactFlightClientConfig.dom-browser-turbopack.js  turbopack 계열
    │   ├── ReactFlightClientConfig.dom-edge-turbopack.js
    │   ├── ReactFlightClientConfig.dom-node-turbopack.js
    │   ├── ReactFlightClientConfig.dom-browser-parcel.js     parcel 계열
    │   ├── ReactFlightClientConfig.dom-edge-parcel.js
    │   ├── ReactFlightClientConfig.dom-node-parcel.js
    │   ├── ReactFlightClientConfig.dom-browser-esm.js   esm/unbundled/legacy/bun
    │   ├── ReactFlightClientConfig.dom-node-esm.js          ...
    │   ├── ReactFlightClientConfig.dom-node-unbundled.js
    │   ├── ReactFlightClientConfig.dom-legacy.js
    │   ├── ReactFlightClientConfig.dom-bun.js
    │   ├── ReactFlightClientConfig.dom-browser-fb.js    Meta 내부(fb) 빌드
    │   ├── ReactFlightClientConfig.dom-node-fb.js
    │   ├── ReactFlightClientConfig.markup.js            정적 HTML(markup) 타겟
    │   ├── ReactFlightClientConfig.custom.js            커스텀 번들러
    │   └── ReactFlightClientConfig.noop.js              react-noop ($$$config 주입)
    │
    └── __tests__/
        ├── ReactFlight-test.js             통합 동작 테스트
        └── ReactFlightDebugChannel-test.js  디버그 채널 테스트
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 **OSS 기본 fork인 `forks/ReactFlightClientConfig.dom-browser.js`**(webpack × browser, `react-server-dom-webpack`이 `rendererPackageName`)를 기준으로 설명하고, 나머지 fork는 05장에서 "어느 빌드가 무엇을 끼워 넣는가"의 차이만 짚는다.

> **fork 읽는 법**: `forks/ReactFlightClientConfig.*`의 한 파일은 코드가 아니라 **선택표**다. 예컨대 `dom-browser.js`는 `ReactFlightClientStreamConfigWeb`(Web 디코더) + `ReactClientConsoleConfigBrowser`(브라우저 콘솔) + `ReactClientDebugConfigBrowser` + 번들러 모듈(`react-server-dom-webpack/.../Bundler*`) + DOM 바인딩을 `export *`로 합쳐, shim 자리에 들어갈 한 덩어리를 만든다. `*.dom-browser.js`처럼 파일 자체가 갈리는 것은 **빌드 시 교체되는 fork**이고, `ReactFlightClient.js` 안에서 `enableComponentPerformanceTrack`으로 갈리는 것은 **런타임 if 분기**다 — 둘을 혼동하지 말 것(05장에서 구분).
</content>
</invoke>
