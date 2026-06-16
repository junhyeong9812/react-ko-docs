# react-dom — DOM 진입점과 공개 API

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-dom@19.3.0`

## 한 줄 정의

`react-dom`은 **React 트리를 브라우저 DOM에 마운트하거나(`client`) HTML로 직렬화하는(`server`) 진입점들과, 클라이언트·서버 공용 공개 API(`createPortal`·`flushSync`·`preload` 등)를 모아 둔 "표지(façade) 패키지"**다. 실제 일 — DOM 조작·이벤트·HTML 생성 — 은 거의 하지 않는다. 그 일은 `react-reconciler`(렌더·커밋 엔진), `react-dom-bindings`(DOM 호스트 설정·이벤트·Float), `react-server`(Fizz SSR 엔진)가 한다.

`package.json`의 description이 패키지 성격을 그대로 요약한다.

```json
"description": "React package for working with the DOM.",
```

## 이 모듈이 푸는 문제

React 코어(`react`)는 호스트 환경을 모른다. `<App/>`이라는 엘리먼트 트리를 만들 줄만 알지, 그걸 브라우저의 `<div>`로 바꾸는 법도, HTML 문자열로 바꾸는 법도 모른다. 그 "React 트리 ↔ DOM" 사이를 잇는 것이 `react-dom`의 책임이다.

그런데 "DOM에 붙인다"는 일은 환경마다 모습이 다르다.

- **브라우저 클라이언트**: 빈 컨테이너에 트리를 마운트(`createRoot`)하거나, 서버가 만든 HTML에 이벤트를 다시 붙인다(`hydrateRoot`).
- **서버 SSR(스트리밍)**: 컴포넌트를 HTML 청크로 흘려보낸다(`renderToPipeableStream`·`renderToReadableStream`). 이때 실행 환경이 Node·Edge·Bun·브라우저로 또 갈린다.
- **서버 SSR(비스트리밍·정적)**: 한 번에 완성된 문자열을 받거나(`renderToString`), 빌드 타임에 정적 HTML을 뽑는다(`prerender`).
- **React Server Components**: `react-server` 조건에서 import되는 축소판 — 클라이언트 진입점이 들어오면 안 된다.

`react-dom`은 이 모든 갈래를 **하나의 npm 패키지 안의 여러 진입점**으로 묶고, `package.json`의 `exports` 조건(`react-server`·`node`·`edge-light`·`bun`·`browser` …)으로 같은 import 한 줄을 환경에 맞는 파일로 라우팅한다. 그리고 클라이언트·서버 어디서나 똑같이 쓰는 함수(`createPortal`·`flushSync`·`preload` 류)는 **isomorphic 공개 API**로 메인 진입점에 모은다.

핵심은 `react-dom`이 **얇은 어댑터·부팅 레이어**라는 점이다. `createRoot`는 reconciler에 일을 위임하는 스위치이고, `renderToReadableStream`은 Fizz 엔진을 DOM용으로 설정해 스트림으로 감싸는 래퍼다. 무거운 알고리즘은 전부 아래 패키지에 있다.

## 의존 관계

```
   ┌──────────────────────────────────────────────────────────────────────┐
   사용처 │  애플리케이션 코드 (import 'react-dom/client' · '/server')      │
        │  Next.js 등 프레임워크 · react-server-dom-* (Flight) 가 위에 얹힘 │
        └───────────────────────────────┬──────────────────────────────────┘
                                         │  createRoot / hydrateRoot
                                         │  renderToPipeableStream / renderToString
                                         │  createPortal · flushSync · preload …
                              ┌──────────▼───────────┐
                              │      react-dom        │
                              │   (이 패키지 — 표지)   │
                              │  진입점 + isomorphic   │
                              │  공개 API + 부팅 레이어 │
                              └──────────┬───────────┘
            ┌──────────────┬────────────┼─────────────┬──────────────────┐
            ▼              ▼            ▼             ▼                  ▼
     react (peer)      scheduler   react-reconciler  react-dom-bindings  react-server
     엘리먼트·hook     협력적       렌더·커밋 엔진    DOM 호스트 설정·    Fizz SSR 엔진
     (^19.3.0)         스케줄러     (workspace)       이벤트·Float·      (workspace)
                       (^0.28.0)                     hydration (workspace)
```

- **이 패키지를 쓰는 쪽**: 모든 React 웹 애플리케이션, 그리고 그 위에 얹히는 프레임워크(Next.js 등)와 Flight 패키지(`react-server-dom-webpack` 등)가 SSR·하이드레이션 기반으로 `react-dom`을 깐다.
- **런타임 npm 의존성은 단 둘**: `scheduler`(dependency)와 `react`(peerDependency)뿐이다. `react-reconciler`·`react-dom-bindings`·`react-server`는 **빌드 시 번들에 인라인되는 monorepo 워크스페이스 패키지**라 `dependencies`에 없다. 소스 import로는 `react-dom-bindings/src/...`, `react-server/src/...`를 직접 끌어 쓴다.
- **isomorphic API의 간접화**: `createPortal`·`preload` 같은 공용 함수는 `react-dom-bindings`를 직접 import하지 않고 `ReactDOMSharedInternals`의 **디스패처(d) 슬롯**에 위임한다. 그 슬롯은 클라이언트/서버 렌더러가 런타임에 채운다(2장).

## 하위 챕터

진입점이 여러 갈래라, 먼저 "지도(1장)"로 좌표계를 세운 뒤 공용 API(2장) → 클라이언트(3장) → 서버 스트리밍(4장) → 서버 비스트리밍(5장) 순으로 읽기를 권한다.

1. [01-진입점-지도와-빌드-매트릭스.md](01-진입점-지도와-빌드-매트릭스.md) — 하나의 npm 패키지가 client / server.{browser,node,edge,bun} / static / profiling / test-utils / react-server로 갈라지는 이유, `package.json`의 `exports` 조건이 import를 어떤 파일로 라우팅하는가, "파일 교체 fork"와 "런타임 `if` 분기"의 차이.
2. [02-isomorphic-공개API와-디스패처-간접화.md](02-isomorphic-공개API와-디스패처-간접화.md) — 메인 진입점이 내보내는 isomorphic 함수(`createPortal`·`flushSync`·`preload` 류)와 `ReactDOMSharedInternals`의 `d`(디스패처)·`p`(우선순위) 필드, 단일 글자 키(`f/r/D/C/L/m/X/S/M`)의 정체, Float 함수의 "조용한 실패", `flushSync`의 동기 flush 강제.
3. [03-클라이언트-진입점-createRoot와-reconciler-부팅.md](03-클라이언트-진입점-createRoot와-reconciler-부팅.md) — `createRoot`/`hydrateRoot`가 DOM 컨테이너를 `FiberRoot`로 바꾸는 과정, 컨테이너 표식(`markContainerAsRoot`)과 이벤트 위임(`listenToAllSupportedEvents`), `root.render()`가 `updateContainer`로 reconciler에 넘어가는 경계.
4. [04-서버-스트리밍-진입점-Fizz-위임.md](04-서버-스트리밍-진입점-Fizz-위임.md) — `renderToReadableStream`·`renderToPipeableStream`이 Fizz 엔진(`createRequest`/`startWork`/`startFlowing`)으로 위임되는 4겹 구조, `react-dom-bindings`가 DOM "포맷"을 주입하는 방법, browser/node/edge/bun 네 벌로 갈리는 스트림 어댑터의 차이.
5. [05-레거시-문자열-렌더링과-정적-prerender.md](05-레거시-문자열-렌더링과-정적-prerender.md) — `renderToString`/`renderToStaticMarkup`의 동기 문자열 렌더링(Suspense를 못 기다림), `prerender`/`prerenderToNodeStream`의 정적 prerender(allReady까지 대기 + `PostponedState`), 같은 Fizz 엔진을 "언제 멈춰 출력을 모으는가"로 나누는 두 축.

## 전체 디렉토리 구조

```
packages/react-dom/
│
├── package.json          name: "react-dom", version 19.3.0
│                         deps: scheduler  /  peer: react                  [1장]
│
├── (소스 진입점 — 저장소에 커밋, 대부분 재노출만)                          [1장]
│   ├── index.js            ★ 메인 → src/shared/ReactDOM + SharedInternals  [2장]
│   ├── client.js              → src/client/ReactDOMClient                  [3장]
│   ├── server.browser.js      ┐
│   ├── server.node.js         │ 스트리밍 SSR 진입점 (환경별)               [4장]
│   ├── server.edge.js         │
│   ├── server.bun.js          │
│   ├── server.js              ┘ (테스트용 lazy 로더)
│   ├── static.{browser,node,edge}.js  정적 prerender 진입점               [5장]
│   ├── static.js
│   ├── profiling.js           프로파일링 빌드 진입점
│   ├── test-utils.js          → src/test-utils/ReactTestUtils (deprecated)
│   └── unstable_*.js          server-external-runtime · testing
│       (※ *.react-server.js / *.stable.js 변종은 빌드 시 생성 — 1장 참조)
│
└── src/
    ├── ReactDOMSharedInternals.js   ★ 디스패처(d)·우선순위(p) 보관소        [2장]
    ├── ReactDOMReactServer.js          react-server 조건 축소판 진입       [1장]
    ├── ReactDOMFB*.js / *TestingFB*.js  Meta 내부(FB) fork                 [1장]
    │
    ├── shared/                  ★ isomorphic 공개 API 본체                 [2장]
    │   ├── ReactDOM.js            createPortal·flushSync·preload… 조립      [2장]
    │   ├── ReactDOMFloat.js       preload/preinit 류 → 디스패처 위임        [2장]
    │   ├── ReactDOMFlushSync.js   flushSync 구현                           [2장]
    │   ├── ReactDOMTypes.js       HostDispatcher 등 타입
    │   └── ensureCorrectIsomorphicReactVersion.js  react↔react-dom 버전 검사
    │
    ├── client/                 ★ 클라이언트 부팅 레이어                    [3장]
    │   ├── ReactDOMClient.js      OSS 부팅 모듈 (createRoot·hydrateRoot 재노출)
    │   ├── ReactDOMRoot.js        createRoot/hydrateRoot 본체 → reconciler  [3장]
    │   ├── ReactDOMClientFB.js / ReactDOMRootFB.js   FB fork
    │   └── ReactDOMDefaultTransitionIndicator.js
    │
    ├── server/                 ★ SSR 어댑터 층 (Fizz를 DOM용으로 감쌈)
    │   ├── ReactDOMFizzServer{Browser,Node,Edge,Bun}.js  스트리밍 구현     [4장]
    │   ├── ReactDOMFizzStatic{Browser,Node,Edge}.js      정적 prerender    [5장]
    │   ├── ReactDOMLegacyServer{Impl,Browser,Node}.js    renderToString    [5장]
    │   └── react-dom-server.*.js / *.stable.js           내부 진입 변종
    │
    ├── events/                  이벤트 관련 테스트만 잔존
    │   ├── plugins/__tests__/     (실제 이벤트 플러그인 코드는
    │   └── __tests__/              react-dom-bindings 로 이동)
    │
    ├── test-utils/             test-utils + Fizz 테스트 유틸 (대부분 deprecated)
    │   ├── ReactTestUtils.js      act 등 — React.act 사용 권고
    │   └── FizzTestUtils.js
    │
    └── __tests__/              패키지 통합 테스트
```

각 `★` 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 **OSS 기본 진입점**(`index.js`·`client.js`·`server.*.js`)을 기준으로 설명하고, Meta 내부 `*FB*` fork와 `react-server` 변종은 1장에서 차이만 짚는다. 무거운 구현(렌더·커밋·이벤트·Fizz 엔진)은 이 패키지 밖의 [`react-reconciler`](../react-reconciler/README.md)·`react-dom-bindings`·`react-server`에 있고, 그 경계는 3·4·5장에서 명확히 표시한다.
