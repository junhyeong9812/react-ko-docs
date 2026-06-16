# react-noop-renderer — 출력 대상이 없는 테스트용 렌더러

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-noop-renderer` (private, version `16.0.0`)

## 한 줄 정의

`react-noop-renderer`는 **화면에 아무것도 그리지 않는(no-op) React 렌더러**다. 호스트 노드를 실제 DOM·네이티브 뷰가 아니라 **평범한 JavaScript 객체 트리**(`{id, type, children, ...}`)로 모델링해서, `react-reconciler`(그리고 Fizz·Flight 엔진)의 동작을 호스트 환경의 잡음 없이 격리해 관찰·테스트하게 해 준다.

소스 파일 첫머리 주석이 존재 이유를 그대로 말한다.

```js
/**
 * This is a renderer of React that doesn't have a render target output.
 * It is useful to demonstrate the internals of the reconciler in isolation
 * and for testing semantics of reconciliation separate from the host
 * environment.
 */
```

`package.json`의 description도 세 엔진을 모두 받는다는 점을 짚는다.

```json
"description": "React package for testing the Fiber, Fizz and Flight reconcilers.",
```

## 이 모듈이 푸는 문제

React의 렌더링 엔진(`react-reconciler`의 Fiber, `react-server`의 Fizz·Flight)은 그 자체로는 화면에 무엇도 그리지 않는다. "노드를 만들어라", "이 노드를 부모에 붙여라", "텍스트를 바꿔라" 같은 명령을 **호스트(host)** 에게 위임할 뿐이다. 호스트가 브라우저면 `react-dom`이 DOM을, 네이티브면 `react-native-renderer`가 뷰를 만든다.

그래서 reconciler 자체의 의미(재조정(reconciliation) 순서, lane 우선순위, Suspense, 동시성 양보 등)를 테스트하려면 **실제 DOM·HTTP 스트림·번들러가 함께 끌려 들어온다.** 이 모듈은 그 호스트 자리에 **아무것도 그리지 않는 가짜 호스트**를 끼워 넣어 문제를 푼다.

- **순수 JS 객체 호스트**: 호스트 인스턴스를 `{id, type, props, children}` 같은 객체로 표현한다. 그래서 테스트가 트리 상태를 JSON처럼 직접 들여다보고 단언(assert)할 수 있다.
- **가상 시간 scheduler**: `scheduler/unstable_mock`과 묶여, 동시성 렌더링의 "조금씩 진행 → 양보(yield)"를 테스트가 한 단계씩 결정론적으로 밀어볼 수 있다.
- **두 가지 호스트 모델**: 하나의 reconciler를 mutation 모델(DOM처럼 제자리 수정)과 persistence 모델(React Native Fabric처럼 트리 복제) 양쪽으로 구동할 수 있다 — `ReactNoop` vs `ReactNoopPersistent`.
- **Fizz·Flight까지 커버**: 같은 "출력 없는 호스트" 아이디어를 SSR(Fizz)과 RSC(Flight)에도 적용해, 스트림 청크를 소켓 대신 메모리 자료구조로 재조립한다.

즉 이 패키지는 React 코어 테스트 대부분이 올라타는 **테스트 하니스(test harness)** 다. 프로덕션 빌드에 포함되지 않으며(`"private": true`), 외부로 publish되지 않는다.

## 의존 관계

```
   ┌──────────────────────────────────────────────────────────────┐
   사용처 │  React 코어 테스트 스위트 (79+ 개 __tests__ 파일)        │
        │   react-reconciler / react-client / react-server /       │
        │   react-cache / react-dom 등의 *-test.js 가 직접 import   │
        └───────────────────────────────┬──────────────────────────┘
                                         │ import ReactNoop from 'react-noop-renderer'
                            ┌────────────▼────────────┐
                            │   react-noop-renderer    │
                            │      (이 패키지)          │
                            └────────────┬────────────┘
            의존 (host config 를 주입해 엔진을 구동)
        ┌───────────────────┬───────────┴───────────┬───────────────────┐
        ▼                   ▼                       ▼                   ▼
 react-reconciler      react-server           react-client        scheduler
 (Fiber 엔진)          (Fizz, Flight server)  (Flight client)     /unstable_mock
 ReactFiberReconciler  ReactFizzServer        ReactFlightClient   (가상 시간)
                       ReactFlightServer
```

- **이 패키지를 쓰는 모듈**: 프로덕션 코드가 아니라 **테스트**다. `react-reconciler`·`react-client`·`react-server`·`react-cache`·`react-dom` 등 여러 패키지의 `__tests__` 79개 이상이 `react-noop-renderer`(및 `/persistent`, `/server`, `/flight-server`, `/flight-client`)를 직접 import해서 엔진을 격리 구동한다.
- **이 패키지가 의존하는 것**: `package.json`의 dependencies는 `react-reconciler`·`react-client`·`react-server` 세 엔진이다. 거기에 가상 시간 테스트를 위해 `scheduler/unstable_mock`을 직접 import하고, `react`를 peerDependency(`^17.0.0`)로 둔다.
- **연결 방식**: 각 엔진은 "host config 객체를 받는 팩토리"로 설계돼 있다. 이 패키지는 그 자리에 "JS 객체 조작" 구현(`ReactFiberConfigNoop` 외)을 주입해 출력 없는 렌더러 인스턴스를 만든다.

## 하위 챕터

`react-noop-renderer`는 작은 패키지이므로 3개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-호스트-설정-인터페이스와-데이터-모델.md](01-호스트-설정-인터페이스와-데이터-모델.md) — reconciler와 호스트의 경계(host config). noop이 어떤 호스트 능력을 지원/미지원으로 선언하는가(8개 `ReactFiberConfigNoop*` 파일과 capability flag·shim 패턴), 호스트 노드를 `Instance`/`TextInstance`/`Container`로 어떻게 모델링하는가, `$$$config` 다리로 reconciler에 어떻게 연결되는가.
2. [02-createReactNoop-구동기와-테스트-API.md](02-createReactNoop-구동기와-테스트-API.md) — 핵심 공장 함수 `createReactNoop(reconciler, useMutation)`이 host config 구현을 통째로 만들어 `react-reconciler`에 주입하고, 그 위에 테스트용 API 묶음(`ReactNoop`)을 얹어 돌려주는 과정. mutation/persistence 두 모델 분기, 가상 시간 scheduler와의 결합.
3. [03-Fizz와-Flight-noop-렌더러.md](03-Fizz와-Flight-noop-렌더러.md) — 서버 쪽 엔진의 noop fork 3종. `ReactNoopServer`(Fizz)가 스트림 청크를 JSON 트리로 재조립하는 법, `ReactNoopFlightServer`/`ReactNoopFlightClient`(Flight)가 번들러 없이 `saveModule`/`readModule`로 client/server reference를 메모리에서 직렬화·역직렬화하는 법.

## 전체 디렉토리 구조

```
packages/react-noop-renderer/
│
├── index.js              ★ 기본 진입점 → src/ReactNoop          (Fiber, mutation 모델)  [02장]
├── persistent.js            → src/ReactNoopPersistent           (Fiber, persistence 모델) [02장]
├── server.js                → src/ReactNoopServer               (Fizz / SSR)            [03장]
├── flight-server.js         → src/ReactNoopFlightServer         (Flight / RSC server)   [03장]
├── flight-client.js         → src/ReactNoopFlightClient         (Flight / RSC client)   [03장]
├── flight-modules.js     ★ saveModule / readModule — Flight server↔client 공용 모듈 저장소 [03장]
├── package.json          private, deps: react-reconciler·react-client·react-server
├── npm/                     publish용 얇은 재export 래퍼 (index/persistent/server/flight-*)
│
└── src/
    │  ── host config (reconciler ↔ 가짜 호스트의 계약) ─────────────  [01장]
    ├── ReactFiberConfigNoop.js              ★ 진입점: 7개 모듈 re-export + 데이터 모델 타입
    ├── ReactFiberConfigNoopHydration.js        하이드레이션 능력 (대부분 미지원 shim)
    ├── ReactFiberConfigNoopNoMutation.js       persistence 모델 기본값(런타임에 덮임)
    ├── ReactFiberConfigNoopNoPersistence.js    mutation 모델 기본값(런타임에 덮임)
    ├── ReactFiberConfigNoopResources.js        리소스(preload 등) 미지원 선언
    ├── ReactFiberConfigNoopScopes.js           Scope 컴포넌트 미지원 선언
    ├── ReactFiberConfigNoopSingletons.js       호스트 싱글톤(<html>·<body>) 미지원 선언
    ├── ReactFiberConfigNoopTestSelectors.js    테스트 셀렉터 능력
    │
    │  ── Fiber 구동기 + 테스트 API ────────────────────────────────  [02장]
    ├── createReactNoop.js     ★ 공장 함수(1674줄) — host config 구현 + ReactNoop API 조립
    ├── ReactNoop.js              createReactNoop(R, /*useMutation*/ true)  진입점
    ├── ReactNoopPersistent.js    createReactNoop(R, /*useMutation*/ false) 진입점
    │
    │  ── 서버 쪽 엔진의 noop fork ─────────────────────────────────  [03장]
    ├── ReactNoopServer.js        Fizz(ReactFizzServer) host config — 스트림→JSON 트리
    ├── ReactNoopFlightServer.js  Flight server(ReactFlightServer) host config — 모델 직렬화
    └── ReactNoopFlightClient.js  Flight client(ReactFlightClient) host config — 모델 역직렬화
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. host config는 한 파일이 아니라 **능력(capability)별로 쪼개진 8개 파일**로 구성되며, 진입점 `ReactFiberConfigNoop.js`가 나머지를 re-export한다(1장). 본문은 OSS 기준으로 설명하고, `npm/` 아래 파일들은 publish 시 `cjs/` 빌드를 가리키는 얇은 재export 래퍼이므로 따로 다루지 않는다.
