# react-test-renderer — DOM 없는 JSON 트리 테스트 렌더러

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-test-renderer@19.3.0`

## 한 줄 정의

`react-test-renderer`는 **브라우저나 네이티브 환경 없이 React 컴포넌트를 평범한 JavaScript 객체 트리로 렌더링해, 그 결과를 JSON으로 스냅샷 테스트하거나 트리를 탐색할 수 있게 하는 테스트 전용 렌더러**다. `react-dom`이 DOM 노드를, `react-native-renderer`가 네이티브 뷰를 만드는 자리에서, 이 패키지는 `{type, props, children}` 형태의 plain object를 만든다.

`package.json`의 description이 패키지의 성격을 그대로 요약한다.

```json
"description": "React package for snapshot testing.",
```

## 이 모듈이 푸는 문제

React 컴포넌트의 출력을 테스트하려면 보통 실제 호스트 환경이 필요하다 — `react-dom`은 `jsdom`이나 브라우저를, `react-native-renderer`는 시뮬레이터를 요구한다. 하지만 "이 컴포넌트가 어떤 트리를 만들어내는가"만 검증하고 싶을 때는 무거운 호스트 환경이 부담이다.

`react-test-renderer`는 이 문제를 **호스트 출력단을 가장 단순한 형태(plain object/array)로 갈아끼우는** 방식으로 푼다.

- **DOM·네이티브 불필요**: `createInstance`는 `document.createElement` 대신 `{type, props, children: [], tag: 'INSTANCE'}`를 반환하고, `appendChild`는 진짜 트리 대신 `parent.children` 배열에 `push`한다. Node.js만으로 컴포넌트를 끝까지 렌더한다.
- **JSON 스냅샷**: `renderer.toJSON()`은 호스트 객체 트리를 사람이 읽기 쉬운 `{type, props, children}` JSON으로 직렬화한다. Jest의 `toMatchSnapshot()`과 짝을 이뤄 "출력 트리가 바뀌었는가"를 회귀 테스트한다.
- **트리 탐색**: `renderer.root`는 Fiber 하나하나를 감싸는 `ReactTestInstance` 핸들의 트리를 제공해, `findByType`·`findByProps` 등으로 컴포넌트 인스턴스를 찾고 props를 검사할 수 있다.
- **결정론적 시간**: 내부적으로 `scheduler/unstable_mock`(가상 시간 스케줄러)을 써, 동시성(concurrent) 렌더링도 테스트에서 한 단계씩 제어 가능하다.

즉 이 패키지는 reconciler의 **위(공개 API)와 아래(host config)를 모두 테스트용으로 얇게 채운** 렌더러다. 다만 React 팀은 현재 이 패키지를 deprecated로 안내하며 `@testing-library/react` 사용을 권장한다(`act` 재노출 시 경고 — 2장).

## 의존 관계

```
   ┌──────────────────────────────────────────────────────────────┐
   사용처 │  테스트 코드 (Jest 등)                               │
        │    import {create, act} from 'react-test-renderer'      │
        │    expect(renderer.toJSON()).toMatchSnapshot()          │
        └───────────────────────────┬──────────────────────────────┘
                                     │ create / toJSON / root.find*
                          ┌──────────▼───────────┐
                          │  react-test-renderer  │
                          │      (이 패키지)       │
                          │  ┌─────────────────┐  │
                          │  │ ReactTestRenderer│ │ ← 공개 API (reconciler 위)  [2장]
                          │  ├─────────────────┤  │
                          │  │ ReactFiberConfig │  │ ← host config (reconciler 아래) [1장]
                          │  │   TestHost       │  │
                          │  └─────────────────┘  │
                          └──────────┬───────────┘
                                     │ 의존
        ┌────────────────────────────┼────────────────────────────┐
        ▼                            ▼                            ▼
  react-reconciler           scheduler/unstable_mock        react / react-is
  createContainer            가상 시간(테스트용 fork)        React.act, 엘리먼트
  updateContainer            (../scheduler/README.md)        타입 판별
  (Fiber 재조정·커밋)
```

- **이 패키지에 의존하는 모듈**: 최종 소비자는 테스트 코드다. 다른 React 패키지가 런타임에 이 패키지에 의존하지는 않는다 (테스트 도구).
- **이 패키지가 의존하는 것**: `package.json` 기준 직접 의존성은 `react-is`(^19.3.0)와 `scheduler`(^0.28.0), peer로 `react`(^19.3.0)다. 실제 동작의 핵심은 빌드 시 묶이는 `react-reconciler`로, `createContainer`/`updateContainer`로 Fiber 트리를 재조정·커밋한다. 시간은 일반 `scheduler`가 아니라 `scheduler/unstable_mock`(가상 시간 fork)을 쓴다.
- **host config 연결**: reconciler는 추상 모듈 `react-reconciler/src/ReactFiberConfig`에서 host 함수를 import하고, 이 진입점은 **빌드 시 fork로 치환**된다. test 빌드에서는 `react-reconciler/src/forks/ReactFiberConfig.test.js`가 선택되며, 그 내용은 두 줄이다.

```js
export * from 'react-test-renderer/src/ReactFiberConfigTestHost';
export * from 'react-client/src/ReactClientConsoleConfigPlain';
```

  fork 선택은 `scripts/shared/inlinedHostConfigs.js`의 `shortName: 'test'`, `entryPoints: ['react-test-renderer']` 항목이 결정한다.

## 하위 챕터

react-test-renderer는 작은 모듈이므로 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다 — 먼저 reconciler "아래"(출력단)를 본 뒤, 그 위에 얹힌 공개 API로 올라간다.

1. [01-호스트-없는-host-config.md](01-호스트-없는-host-config.md) — `ReactFiberConfigTestHost.js`가 reconciler의 host config 인터페이스를 DOM·네이티브 없이 plain object/array로 채우는 방식. 세 종류 노드(`Container`/`Instance`/`TextInstance`)의 구조, `createInstance`·`appendChild`·`commitTextUpdate` 등의 구현, 그리고 어디를 의도적으로 no-op/shim으로 비웠는지. "렌더러를 만든다는 게 코드 레벨에서 무슨 뜻인가"를 가장 단순한 구현으로 읽는다.
2. [02-create-toJSON과-탐색-트리-act.md](02-create-toJSON과-탐색-트리-act.md) — `ReactTestRenderer.js`의 공개 API 진입점. `create`가 Container를 만들어 reconciler에 연결하는 과정(`createContainer`/`updateContainer`), 두 종류 직렬화(`toJSON` vs `toTree`), `renderer.root` 탐색 트리(`ReactTestInstance`, `wrapFiber` WeakMap 캐싱, `find*`), 그리고 `scheduler/unstable_mock` 기반 결정론적 시간과 재노출된 `act`/deprecation 경고.

## 전체 디렉토리 구조

```
packages/react-test-renderer/
│
├── index.js                 ★ 기본 진입점 → export * from './src/ReactTestRenderer'
├── shallow.js                  제거된 shallow renderer shim (호출 시 throw)
├── package.json             name: "react-test-renderer", version 19.3.0
│                              deps: react-is, scheduler / peer: react
│
├── npm/
│   ├── index.js                npm 배포용 진입 wrapper
│   └── shallow.js              "shallow has been removed" 에러를 던지는 stub
│
└── src/
    ├── ReactTestRenderer.js          ★ 공개 API — create/toJSON/toTree/root/act  [2장]
    ├── ReactFiberConfigTestHost.js   ★ host config — plain object 노드 조작       [1장]
    │
    └── __tests__/                    동작 명세(스냅샷·탐색·async·act) 테스트
        ├── ReactTestRenderer-test.js
        ├── ReactTestRenderer-test.internal.js
        ├── ReactTestRendererAct-test.js
        ├── ReactTestRendererAsync-test.js
        └── ReactTestRendererTraversal-test.js
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 두 파일은 각각 reconciler의 **아래**(`ReactFiberConfigTestHost.js` — 출력단 host config, 1장)와 **위**(`ReactTestRenderer.js` — 공개 API, 2장)를 담당하며, 그 사이의 재조정·커밋은 전부 `react-reconciler`가 처리한다. `shallow.js`(및 `npm/shallow.js`)는 과거 제공되던 shallow 렌더러가 제거되었음을 알리는 stub일 뿐 실제 기능이 없다.
