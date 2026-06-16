# react — 공개 API 표면(인터페이스) 계층

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react@19.3.0`

## 한 줄 정의

`react`는 **사용자가 부를 API의 이름과 모양만 정의하고, 실제 동작은 현재 켜져 있는 엔진(`react-reconciler`)에게 위임하는 얇은 인터페이스 패키지**다. `useState`·`createElement`·`forwardRef` 같은 익숙한 이름이 전부 여기서 나오지만, 이 패키지 안에는 상태를 저장하거나 화면을 그리는 코드가 **한 줄도 없다.**

`package.json`의 description은 패키지의 성격이 아니라 라이브러리 전체를 요약한다.

```json
"description": "React is a JavaScript library for building user interfaces.",
```

그러나 디렉토리를 열어 보면 실체는 더 좁다. `react`가 export하는 것의 대부분은 **(1) "이 객체는 element/forwardRef/memo다"라고 표시하는 심볼 상수**와 **(2) 호출을 런타임 공유 슬롯으로 넘기는 위임 함수**, 둘뿐이다.

## 이 모듈이 푸는 문제

React 앱에는 엔진이 여러 개다. 브라우저면 `react-dom`, 네이티브면 `react-native-renderer`, 서버 컴포넌트면 Flight 서버. 그런데 사용자가 쓰는 API(`useState`, `<div/>`)는 어느 환경에서나 **똑같은 이름·똑같은 모양**이어야 한다. 그래서 React는 인터페이스와 구현을 분리한다.

- **인터페이스는 하나**: 앱에 `react` 사본은 정확히 하나여야 한다. 둘이면 Hooks가 깨진다(`resolveDispatcher`의 경고가 바로 그 상황이다).
- **구현은 환경마다 다름**: 실제 상태·렌더 로직은 전부 `react-reconciler`에 있고, 렌더러가 그것을 끌어쓴다.
- **연결은 공유 슬롯으로**: `react`는 자기가 어느 엔진 위에서 도는지 몰라야 한다. 그래서 호출을 직접 처리하지 않고, "지금 켜진 엔진"이 채워 넣은 함수 테이블(`ReactSharedInternals`)에 위임한다.

이 구조 덕분에 `react`는 **의존성 역전(dependency inversion)의 상단**에 선다. `react`는 `react-reconciler`를 import하지 않는다 — 오히려 reconciler가 렌더 직전에 `ReactSharedInternals`의 슬롯(`H`·`A`·`T`·`S`·`G`)을 자기 구현으로 채워 넣고, `react`의 API들은 그 슬롯을 **읽기만** 한다.

또 하나의 축은 **client / server fork**다. 같은 패키지가 빌드 조건(`"react-server"`)에 따라 `ReactClient`(브라우저·클라이언트) 또는 `ReactServer`(RSC 서버)로 갈린다. 서버 빌드는 의도적으로 더 작은 표면만 노출한다(예: `useState`·`useEffect` 없음, `cache`는 진짜 per-request 캐시).

## 의존 관계

```
   ┌─────────────────────────────────────────────────────────────┐
   사용처 │  애플리케이션 코드 (import {useState} from 'react')    │
        │  react-dom · react-native-renderer · react-art         │
        │  react-server-dom-* (Flight) · 컴파일러 출력 jsx-runtime │
        └───────────────────────────┬─────────────────────────────┘
                                     │ useState() / createElement() / ...
                          ┌──────────▼──────────┐
                          │       react          │
                          │   (이 패키지 — 구현   │
                          │    없는 인터페이스)    │
                          └──────────┬──────────┘
            읽기 전용 위임 │          │ 심볼·상수 정의는 자급
        ┌──────────────────▼─────┐   │   ┌───────────────────────┐
        │  shared/ReactShared    │   └──▶│ shared/ReactSymbols    │
        │  Internals (H·A·T·S·G) │       │ shared/ReactVersion    │
        └──────────▲─────────────┘       └───────────────────────┘
                   │ 슬롯을 "채우는" 쪽 (런타임 주입)
        ┌──────────┴─────────────────────────────────────────────┐
        │  react-reconciler  ←  여기에 진짜 Hooks·상태·렌더 구현    │
        └─────────────────────────────────────────────────────────┘
```

- **`react`에 의존하는 모듈**: 사실상 React 생태계 전부다. 모든 렌더러(`react-dom`·`react-native-renderer`·`react-art`), Flight 서버/클라이언트, 그리고 Babel·SWC·React Compiler가 JSX를 변환할 때 부르는 `react/jsx-runtime`이 모두 이 패키지를 거친다.
- **`react`가 의존하는 것**: 런타임 외부 npm 의존성이 없다. 내부적으로 `shared/ReactSymbols`(element·forwardRef 등을 구분하는 `$$typeof` 심볼), `shared/ReactVersion`, 그리고 핵심인 `shared/ReactSharedInternals`(엔진과의 유일한 연결 통로)에만 의존한다.
- **결정적 비대칭**: `react`는 `react-reconciler`를 **import하지 않는다.** 화살표가 한 방향(reconciler → 공유 슬롯)으로만 흐른다는 점이 이 패키지를 이해하는 열쇠다.

## 하위 챕터

`react`는 표면이 넓지만 깊이는 얕은 패키지다. "위임 메커니즘"을 한 번 이해하면 나머지는 그 변주다. 추천 읽는 순서는 번호 순이다.

1. [01-패키지-구조와-디스패처-위임.md](01-패키지-구조와-디스패처-위임.md) — 진입점 지도(`index.js`→`ReactClient`, `react.react-server.js`→`ReactServer`의 client/server fork), `react`가 export하는 것의 정체, 그리고 `ReactSharedInternals`의 `H`/`A`/`T`/`S`/`G` 슬롯에 reconciler가 구현을 주입(injection)하는 핵심 메커니즘.
2. [02-element와-jsx-런타임.md](02-element와-jsx-런타임.md) — React Element가 DOM이 아니라 `$$typeof`·`type`·`key`·`props`를 가진 불변 객체임을 출발점으로, 컴파일러용 런타임(`jsx`/`jsxs`/`jsxDEV`)과 레거시 `createElement`, `cloneElement`·`isValidElement`, 그리고 `React.Children` 순회까지 "element 데이터 구조 한 묶음"(`src/jsx/`, `ReactChildren.js`).
3. [03-hooks-디스패처와-context.md](03-hooks-디스패처와-context.md) — `useState`·`use`가 구현 없이 동작하는 원리(`resolveDispatcher()`가 `H` 슬롯에서 reconciler 구현을 꺼냄), 그 유명한 `Invalid hook call` 경고가 나오는 정확한 지점, `createContext`가 깔아 두는 `Provider`/`Consumer`·`_currentValue` 구조(`ReactHooks.js`·`ReactContext.js`·`ReactCreateRef.js`).
4. [04-컴포넌트-래퍼-forwardRef-memo-lazy-와-클래스-기반.md](04-컴포넌트-래퍼-forwardRef-memo-lazy-와-클래스-기반.md) — `forwardRef`·`memo`·`lazy`가 렌더링 대신 `$$typeof` 꼬리표 객체만 만드는 공통 패턴, `lazy`의 `Uninitialized→Pending→Resolved/Rejected` 상태머신(`_payload`/`_init`), 그리고 `Component`/`PureComponent`가 `setState`를 `ReactNoopUpdateQueue`에 위임했다가 렌더러가 진짜 updater를 주입하는 구조(`ReactForwardRef`·`ReactMemo`·`ReactLazy`·`ReactBaseClasses`).
5. [05-동시성과-서버-경계-api-transition-act-cache.md](05-동시성과-서버-경계-api-transition-act-cache.md) — 공유 슬롯을 **직접 조작**하는 세 API: `startTransition`(`T` 슬롯에 Transition을 꽂고 `S` 콜백으로 통지), `act`(dev 전용 `actQueue`로 작업을 결정론적 플러시), `cache`(client는 noop·server는 `A` AsyncDispatcher로 per-request 캐싱)의 "세팅→실행→정리" 골격(`ReactStartTransition`·`ReactAct`·`ReactCacheClient`/`Server`).

## 전체 디렉토리 구조

```
packages/react/
│
├── index.js                          ★ 기본 진입점 → src/ReactClient (브라우저/클라이언트 OSS) [1장]
├── react.react-server.js                → src/ReactServer  ("react-server" 조건 — RSC 서버)   [1장]
├── index.stable.js / .experimental.js   안정/실험 채널별 진입점 (export 표면 차이)
├── index.fb.js / index.development.js    Meta 내부·dev 빌드용 진입점
├── jsx-runtime.js                       → src/jsx/ReactJSX     (컴파일러가 부르는 진입점)      [2장]
├── jsx-runtime.react-server.js          → src/jsx/ReactJSXServer (서버 fork)
├── jsx-dev-runtime.js / .react-server.js   dev 모드 JSX 런타임 (jsxDEV)
├── compiler-runtime.js               → src/ReactCompilerRuntime (React Compiler 런타임)
├── package.json                      name: "react", version 19.3.0
│
└── src/
    ├── ReactClient.js                 ★ 클라이언트 export 집결지 (index.js의 실체)            [1장]
    ├── ReactServer.js                 ★ 서버 export 집결지 (더 좁은 표면)                     [1장]
    ├── ReactServer.experimental.js / .fb.js / .experimental.development.js  서버 채널 fork
    │
    ├── ReactSharedInternalsClient.js  ★ H·A·T·S·G 슬롯 정의 — 엔진과의 연결 통로 (client)    [1·5장]
    ├── ReactSharedInternalsServer.js     서버 fork (actQueue 없음, AsyncDispatcher 중심)
    │
    ├── jsx/
    │   ├── ReactJSXElement.js         ★ createElement·cloneElement·isValidElement·jsx 구현    [2장]
    │   ├── ReactJSX.js                   jsx/jsxs/jsxDEV 진입점 (client)
    │   └── ReactJSXServer.js             서버 fork
    ├── ReactChildren.js               ★ React.Children.map/forEach/count/toArray/only         [2장]
    │
    ├── ReactHooks.js                  ★ useState..use — 전부 H 슬롯으로 위임하는 호출자        [3장]
    ├── ReactContext.js                ★ createContext — Provider/Consumer·_currentValue 구성   [3장]
    ├── ReactCreateRef.js                 createRef — {current:null} 컨테이너                    [3장]
    │
    ├── ReactForwardRef.js             ★ forwardRef — REACT_FORWARD_REF_TYPE 꼬리표 객체         [4장]
    ├── ReactMemo.js                   ★ memo — REACT_MEMO_TYPE 꼬리표 객체                      [4장]
    ├── ReactLazy.js                   ★ lazy — _payload/_init 상태머신                          [4장]
    ├── ReactBaseClasses.js            ★ Component / PureComponent 베이스 클래스                 [4장]
    ├── ReactNoopUpdateQueue.js           setState의 기본(no-op) updater — 렌더러가 교체         [4장]
    │
    ├── ReactStartTransition.js        ★ startTransition — T 슬롯 조작 + S 통지                 [5장]
    ├── ReactAct.js                    ★ act — dev 전용 actQueue 결정론적 플러시                 [5장]
    ├── ReactCacheClient.js / Impl.js / Server.js  ★ cache — client noop / server per-request   [5장]
    ├── ReactTransitionType.js            addTransitionType — view transition type 큐
    ├── ReactTaint.js / ReactTaintRegistry.js   taintObjectReference 등 (서버 데이터 보호)
    ├── ReactOwnerStack.js                captureOwnerStack (dev 디버깅)
    ├── ReactCompilerRuntime.js           React Compiler가 emit하는 코드의 런타임 헬퍼
    ├── BadMapPolyfill.js                 환경 Map/Set 동작 점검 폴리필
    │
    └── __tests__/                     ReactCreateElement·forwardRef·StartTransition·Children 등
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 **OSS 기본 fork인 client 경로(`index.js`→`ReactClient.js`)**를 기준으로 설명하고, server fork(`ReactServer.js`·`*.react-server.js`·`ReactSharedInternalsServer.js`)는 표면·동작이 갈리는 지점에서만 차이를 짚는다.
