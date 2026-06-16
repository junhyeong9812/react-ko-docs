# react-debug-tools — Hooks 인트로스펙션(가짜 디스패처)

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-debug-tools@0.16.0` (private)

## 한 줄 정의

`react-debug-tools`는 **이미 렌더링된 컴포넌트가 어떤 Hook을 어떤 순서로, 어떤 값으로 호출했는지를 사후에 알아내는** 인트로스펙션 도구다. 부수효과가 전혀 없는 "가짜 Dispatcher"를 끼운 채 컴포넌트 함수를 한 번 더 실행해 Hook 호출을 평평하게 수집한 뒤, 스택 트레이스를 분석해 React DevTools가 그리는 중첩 `HooksTree`로 복원한다.

`package.json`의 description이 패키지의 성격을 그대로 요약한다.

```json
"description": "React package for debugging React trees.",
```

## 이 모듈이 푸는 문제

React DevTools에서 컴포넌트를 선택하면 오른쪽 패널에 `State`·`Effect`·`Context`와 커스텀 Hook 트리가 나온다. 이 데이터를 만들어 내는 게 이 패키지인데, 문제는 자명하지 않다.

- **React는 Hook의 메타데이터를 저장하지 않는다.** Fiber의 `memoizedState`에는 Hook들이 연결 리스트로 남아 있을 뿐이고, "이 노드가 `useState`였는지 `useReducer`였는지", "커스텀 Hook `useFancyState` 안에서 불린 것인지"는 어디에도 기록되지 않는다.
- **그래서 컴포넌트를 한 번 더 실행한다.** 단, 진짜 Dispatcher 대신 상태도 만들지 않고 effect도 등록하지 않는 **가짜 Dispatcher**를 꽂는다. 각 가짜 Hook은 호출됐다는 사실과 값(원래 Fiber의 `memoizedState`에서 읽음)을 모듈 전역 배열 `hookLog`에 `push`만 한다.
- **커스텀 Hook의 중첩 구조는 스택 트레이스에서만 복원할 수 있다.** `hookLog`에는 primitive Hook만 들어간다. 커스텀 Hook은 자기 자신을 로그에 남기지 않으므로, 각 primitive가 호출되던 순간 `new Error()`로 캡처한 **호출 스택**을 비교·절단해 "누구 안에서 불렸는가"를 역산한다.

즉 이 패키지는 **"실행해서 평평하게 모으고(01장), 스택으로 트리를 복원한다(02장)"**는 두 단계로 동작하는, React 내부에만 의존하는 작은 도구다.

## 의존 관계

```
        ┌──────────────────────────────────────────────────────────┐
  사용처 │  react-devtools-shared (핵심 소비자)                      │
        │    backend/fiber/renderer.js                              │
        │      import {inspectHooksOfFiber} from 'react-debug-tools'│
        │    → react-devtools-core / -extensions / -shell 번들에 포함 │
        └───────────────────────────┬──────────────────────────────┘
                                     │ inspectHooksOfFiber(fiber, dispatcherRef)
                          ┌──────────▼──────────────┐
                          │     react-debug-tools    │
                          │  ReactDebugTools.js (배럴)│
                          │  ReactDebugHooks.js (전부)│
                          └──────────┬──────────────┘
            ┌────────────────────────┼───────────────────────────┐
            ▼                        ▼                            ▼
   error-stack-parser        react-reconciler (types)    shared/*
   (유일한 npm 의존성)        ReactInternalTypes ·        ReactSharedInternals
   스택 문자열을 프레임으로   ReactWorkTags ·             (진짜 Dispatcher 교체 지점) ·
   파싱                      ReactFiberConfig            ReactSymbols · assign 등
```

- **이 패키지에 의존하는 모듈**: 핵심 소비자는 `react-devtools-shared`다. `packages/react-devtools-shared/src/backend/fiber/renderer.js`가 `inspectHooksOfFiber`를 import해 검사된 Fiber의 Hook 트리를 만들고, 이 백엔드가 `react-devtools-core`·`react-devtools-extensions`·`react-devtools-shell` 번들로 묶여 브라우저 확장/standalone에서 쓰인다.
- **이 패키지가 의존하는 것**: 런타임 npm 의존성은 `error-stack-parser` 하나다(스택 문자열을 `{fileName, lineNumber, functionName...}` 프레임으로 파싱). 나머지는 전부 React 내부 — `shared/ReactSharedInternals`(진짜 Dispatcher를 가짜로 잠깐 바꿔치기하는 지점), `react-reconciler`의 타입(`ReactInternalTypes`·`ReactWorkTags`·`ReactFiberConfig`), `shared/ReactSymbols`·`assign`·`hasOwnProperty`. `peerDependencies`로 `react ^17.0.0`을 요구한다.
- **공개 API 4개**: `ReactDebugTools.js`는 `ReactDebugHooks.js`의 함수 4개를 그대로 re-export하는 배럴이다.

```js
export {
  inspectHooks,
  inspectHooksWithoutDefaultDispatcher,
  inspectHooksOfFiber,
  inspectHooksOfFiberWithoutDefaultDispatcher,
};
```

`inspectHooks`(렌더 함수만 검사) / `inspectHooksOfFiber`(이미 마운트된 Fiber 검사)의 두 짝이 있고, 각각 `...WithoutDefaultDispatcher` 변형은 DevTools가 React 본체를 번들에 끌어들이지 않도록 진짜 Dispatcher 참조(`dispatcherRef`)를 호출자가 주입하는 버전이다.

## 하위 챕터

이 패키지는 소스 파일이 둘뿐인 작은 모듈이라 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-가짜-디스패처와-Hook-로그-수집.md](01-가짜-디스패처와-Hook-로그-수집.md) — 공개 진입점이 어떻게 가짜 Dispatcher를 설치하고 렌더 함수를 동기 호출하는가, 각 primitive Hook(`useState`·`useReducer`·`use`·`useContext`…)이 `nextHook`으로 `memoizedState`를 따라가며 값만 읽고 부수효과는 무력화하는 방식, `currentFiber`/`currentHook`/context 의존성 같은 모듈 전역 상태의 설정·복원, 미지원 Hook 차단(`DispatcherProxy`)과 Suspense/`use` 예외 처리.
2. [02-스택-트레이스로-Hook-트리-복원하기.md](02-스택-트레이스로-Hook-트리-복원하기.md) — 평평한 `hookLog`를 각 항목의 스택을 비교·절단해 중첩 `HooksTree`로 복원하는 후처리. 핵심 `buildTree`와 그 보조 함수들 — primitive 기준선 캐시 `getPrimitiveStackCache`, 커스텀 Hook 구간을 잘라내는 `parseTrimmedStack`(`findCommonAncestorIndex`·`findPrimitiveIndex`), 이름을 다듬는 `parseHookName`, `useDebugValue` 라벨을 부모로 끌어올리는 `processDebugValues`.

## 전체 디렉토리 구조

```
packages/react-debug-tools/
│
├── index.js                  진입점 → src/ReactDebugTools 재노출
├── package.json              name: "react-debug-tools", version 0.16.0 (private)
│                             dep: error-stack-parser / peer: react ^17
│
└── src/
    ├── ReactDebugTools.js     공개 API 4개를 그대로 re-export (배럴)
    │                            inspectHooks / inspectHooksOfFiber (+ ...WithoutDefaultDispatcher)
    ├── ReactDebugHooks.js  ★ 가짜 Dispatcher + hookLog 수집 + buildTree 트리 복원 전부  [1·2장]
    │
    └── __tests__/
        ├── ReactDevToolsHooksIntegration-test.js
        ├── ReactHooksInspection-test.js
        ├── ReactHooksInspectionIntegration-test.js
        └── ReactHooksInspectionIntegrationDOM-test.js
```

★ 표시한 `ReactDebugHooks.js`가 이 패키지의 거의 전부이며, 두 챕터 모두 이 파일을 깊게 파고든다. 이 패키지에는 환경별 `forks/`나 `*.www.js`·`*.native-fb.js` fork가 없다 — 단일 구현이다.
