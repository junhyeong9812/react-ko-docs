# react-is — React Element 브랜드 검사기

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-is@19.3.0`

## 한 줄 정의

`react-is`는 **임의의 JavaScript 값을 받아 "이게 React의 무엇인가"를 판별해 주는 작은 순수 함수 모음**이다. React Element인지, Fragment·Suspense 같은 내장 타입인지, `memo`·`forwardRef`·`lazy`로 감싼 래퍼인지, Portal·Context인지를 `$$typeof` 브랜드 심볼로 구분한다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "Brand checking of React Elements.",
```

## 이 모듈이 푸는 문제

React가 다루는 "렌더 가능한 것"의 종류는 생각보다 많고, 생김새도 제각각이다. 평범한 `<div>`는 string, 사용자 컴포넌트는 function, `<Fragment>`·`<Suspense>`는 심볼 상수, `memo(...)`·`forwardRef(...)`·`lazy(...)`는 `$$typeof`를 단 객체다. 게다가 이들은 **여러 겹으로 감싸인다** — `memo(forwardRef(Comp))`처럼.

이 값들을 안전하게 구분하려면 두 가지가 필요하다.

- **위조 불가능한 브랜드**: 단순히 `obj.type === 'element'` 같은 문자열 비교는 JSON에서 넘어온 데이터로 위조될 수 있다. React는 `Symbol.for('react.*')`로 만든 전역 심볼을 `$$typeof`에 박아 이 문제를 막는다(1장).
- **겹친 브랜드를 벗겨내는 디스패치**: JSX 엘리먼트는 `element.$$typeof`(엘리먼트라는 사실)와 `element.type.$$typeof`(memo·forwardRef 같은 속살)를 2단계로 봐야 정체가 나온다. 이 벗겨내기를 한 곳에 모은 함수가 `typeOf`이고, 그 위에 얇은 술어 `isMemo`·`isFragment` 등이 얹힌다(2장).

핵심은 이 판별 로직이 **React 코어가 내부적으로 쓰는 규칙과 동일**하다는 점이다. `react-is`는 그 규칙을 외부(테스트 라이브러리, DevTools, Storybook, 서드파티 HOC)에서도 import할 수 있게 패키지로 떼어낸 것이다.

## 의존 관계

```
   ┌─────────────────────────────────────────────────────────────┐
사용처 │  외부 생태계 (이 패키지의 진짜 소비자)                   │
      │    react-test-renderer · enzyme · DevTools · Storybook    │
      │    각종 HOC/유틸 라이브러리 — children 타입 검사용         │
      └───────────────────────────┬───────────────────────────────┘
                                  │ typeOf / isValidElementType / is*
                       ┌──────────▼──────────┐
                       │      react-is        │
                       │   src/ReactIs.js     │
                       └──────────┬──────────┘
                                  │ import (빌드 시 인라인)
        ┌─────────────────────────┼─────────────────────────┐
        ▼                         ▼                         ▼
  shared/ReactSymbols.js   shared/ReactFeatureFlags.js   Symbol.for(
  REACT_*_TYPE 상수         enableScopeAPI 등 boolean      'react.client.
  = Symbol.for('react.*')   (실험 타입 허용 여부)           reference')
```

- **이 패키지에 의존하는 모듈**: React 코어는 `react-is`를 런타임에 import하지 않는다(코어는 `shared/ReactSymbols`를 직접 쓴다). 실제 소비자는 **외부 도구·라이브러리**다 — 트리를 그리거나 children을 검사할 때 "이 노드가 memo냐, Portal이냐"를 알아야 하는 코드들이다.
- **react-is가 의존하는 것**: 런타임 npm 의존성이 없다. 빌드 시 `shared/ReactSymbols`(브랜드 심볼의 단일 출처)와 `shared/ReactFeatureFlags`(실험 타입을 유효한 것으로 인정할지 여부)를 인라인한다. 단 하나의 심볼 `REACT_CLIENT_REFERENCE`만 `ReactIs.js` 안에서 직접 `Symbol.for(...)`로 만든다(Flight 빌드를 모르는 채로도 client reference를 유효 타입으로 봐주기 위해).
- **API의 성격**: scheduler와 달리 `unstable_` 접두사가 없는 **공개 안정 API**다. `typeOf`·`isValidElementType`·`isElement`와 `is*` 패밀리, 그리고 비교용 상수(`Memo`·`Fragment` 등)를 노출한다.

## 하위 챕터

react-is는 매우 작은 모듈(소스 한 파일)이라 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-element-타입-시스템과-ReactSymbols.md](01-element-타입-시스템과-ReactSymbols.md) — 판별의 *재료* 편. `shared/ReactSymbols.js`의 `Symbol.for('react.*')` 브랜드 규약(왜 문자열이 아닌 전역 심볼인가), Element·Portal·래퍼·심볼 타입의 모양, 그리고 `isValidElementType`이 feature flag로 실험 타입(Scope/LegacyHidden/TracingMarker/ViewTransition)을 켜고 끄는 방식.
2. [02-typeOf-판별-엔진과-is-검사기.md](02-typeOf-판별-엔진과-is-검사기.md) — 판별의 *엔진* 편. `typeOf`가 `$$typeof` → `type` → `type.$$typeof`로 이어지는 **2단계 switch 디스패치**로 겹친 브랜드를 벗겨내는 흐름과, 그 위에 얇게 얹힌 `isMemo`·`isFragment`·`isPortal` 등 is\* 패밀리 및 공개 상수.

## 전체 디렉토리 구조

```
packages/react-is/
│
├── index.js                 ★ 기본 진입점 → export * from './src/ReactIs'
├── index.stable.js             안정 채널 — 명시적 named export 목록
├── index.experimental.js       실험 채널 — (현재 stable과 동일 목록)
├── npm/index.js                배포 패키지 진입점 (cjs 빌드로 분기)
├── package.json             name: "react-is", version 19.3.0
│
└── src/
    ├── ReactIs.js           ★ 유일한 구현 파일 — typeOf · isValidElementType
    │                          · isElement · is* 패밀리 · 공개 상수  [1·2장]
    │
    └── __tests__/
        └── ReactIs-test.js     판별 함수 전수 테스트

      ── 의존하는 외부 단일 출처 (이 패키지 밖) ──
      packages/shared/ReactSymbols.js        브랜드 심볼 정의          [1장]
      packages/shared/ReactFeatureFlags.js   실험 타입 허용 플래그     [1장]
```

★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 진입점은 여러 개지만(`index.stable.js`·`index.experimental.js`는 채널 분리용 named export 목록일 뿐 현재 내용이 같다), 실제 로직은 전부 **`src/ReactIs.js` 한 파일**에 들어 있다. 본문은 이 파일과, 그 재료가 되는 `shared/ReactSymbols.js`를 기준으로 설명한다.
