# use-subscription

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `use-subscription@1.13.0`

## 한 줄 정의

`use-subscription`은 **컴포넌트 외부 데이터 소스(이벤트 디스패처, 옵저버블 등)를 React 렌더와 안전하게 동기화하는 레거시 훅**을 제공하는 패키지로, 지금은 `use-sync-external-store` 위에 얹힌 한 줄짜리 얇은 래퍼(thin wrapper)다.

## 이 모듈이 푸는 문제

"외부 값이 바뀌면 컴포넌트를 다시 그린다"는 요구는 단순해 보이지만, React가 동시성 렌더링을 도입하면서 **tearing**(같은 외부 값을 읽는 두 컴포넌트가 한 화면에서 서로 다른 값을 보여주는 현상)이라는 함정을 안게 되었다. `use-subscription`은 한때 이 동시성 안전 구독 로직을 직접 구현했지만, 그 로직이 정식 React API인 `useSyncExternalStore`로 흡수되면서 **하위 호환을 위한 얇은 위임 래퍼**로 축소되었다.

따라서 이 패키지가 오늘날 푸는 문제는 두 가지로 나뉜다.

1. **기존 사용자 보호** — `useSubscription({ getCurrentValue, subscribe })`라는 옛 API를 쓰던 코드가 깨지지 않도록, 두 콜백을 받아 그대로 `useSyncExternalStore`에 위임한다.
2. **마이그레이션 안내** — 패키지 README가 "이제 `use-sync-external-store`로 직접 마이그레이션하라. 이 패키지는 얇은 래퍼이며 더 이상 갱신되지 않는다"고 명시한다. 즉 신규 코드는 이 패키지를 쓰지 않는 것이 권장된다.

소스는 매우 작다. 패키지 전체 핵심 파일을 합쳐도 100줄이 안 되며, 실제 구현 본체(`src/useSubscription.js`)는 위임 한 줄이다.

## 의존 관계 (누가 쓰고 무엇에 의존하나)

`use-subscription`은 외부에 공개된 npm 패키지로, **애플리케이션 코드가 직접 가져다 쓴다.** 그리고 자신은 실제 일을 `use-sync-external-store`에 전부 넘긴다. 그 사이에서 하는 일은 콜백 두 개를 받아 **인자 순서를 바꿔 넘기는 것**뿐이다.

```
        ┌─────────────────────────────┐
        │  사용자 애플리케이션 코드    │
        │  (옛 useSubscription API 사용)│
        └──────────────┬──────────────┘
                       │  useSubscription({ getCurrentValue, subscribe })
                       ▼
        ┌─────────────────────────────────────────────┐
        │  use-subscription                            │
        │  index.js → src/useSubscription.js           │
        │  return useSyncExternalStore(                │
        │           subscribe, getCurrentValue)        │  ← 인자 순서 뒤바뀜
        └──────────────┬──────────────────────────────┘
                       │  (peer) react ^16.8 || ^17 || ^18 || ^19
                       │  (dep)  use-sync-external-store ^1.5.0  ← 실제 일꾼
                       ▼
        ┌─────────────────────────────────────────────┐
        │  use-sync-external-store/shim                │
        │  builtInAPI !== undefined ? builtInAPI : shim│
        │                                              │
        │  ├─ React 18+   : React.useSyncExternalStore │  (네이티브, tearing 방지 내장)
        │  └─ React 16.8/17 : useState+useEffect 폴리필 │  (shim)
        └─────────────────────────────────────────────┘
```

- **의존받는 쪽(소비자)**: React 컴포넌트를 작성하는 애플리케이션 코드. React 코어 내부에서는 이 패키지를 사용하지 않는다.
- **의존하는 쪽**: 런타임 의존성은 `use-sync-external-store`(실제 구독·tearing 방지 구현) 하나뿐이고, `react`는 peer dependency다. `rxjs ^5.5.6`은 테스트에서 옵저버블 구독을 검증하기 위한 devDependency다.
- 자세한 위임 사슬과 인자 순서가 뒤바뀌는 이유는 [01장](./01-useSubscription-얇은-래퍼와-역사적-맥락.md)에서 코드로 짚는다.

## 하위 챕터 목차

이 패키지는 소스가 작아 한 챕터로 전체를 다룬다.

| 번호 | 챕터 | 한 줄 요약 |
|------|------|-----------|
| 01 | [useSubscription: 얇은 래퍼와 동시성 구독의 역사](./01-useSubscription-얇은-래퍼와-역사적-맥락.md) | 한 줄 위임 구현을 코드로 읽고, 왜 이 패키지가 `useSyncExternalStore`로 흡수되어 레거시 래퍼가 되었는지 — 인자 순서 변환·shim 분기·tearing 맥락을 정리한다. |

## 전체 디렉토리 구조

```
packages/use-subscription/
│
├── package.json     name: "use-subscription", version 1.13.0
│                    peer: react (^16.8 || ^17 || ^18 || ^19)
│                    dep:  use-sync-external-store ^1.5.0   ← 실제 일꾼
│                    dev:  rxjs ^5.5.6                      ← 테스트용 옵저버블
│
├── index.js         'use strict'; export * from './src/useSubscription'
│
├── README.md        "use-sync-external-store로 직접 마이그레이션하라.
│                     이 패키지는 얇은 래퍼이며 더 이상 갱신되지 않는다."
│
├── npm/
│   └── index.js     배포 빌드 진입점 (dev/prod 번들 분기)
│
└── src/
    ├── useSubscription.js          ★ 본체 — useSyncExternalStore로 전량 위임
    └── __tests__/
        └── useSubscription-test.js  기본 구독·재구독·tearing 시나리오 검증
```
