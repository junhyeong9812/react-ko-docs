# useSubscription: 얇은 래퍼와 동시성 구독의 역사

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `use-subscription@1.13.0`

## 무엇을 / 왜

`use-subscription`은 **컴포넌트 외부의 데이터 소스(이벤트 디스패처, 옵저버블 등)를 React 렌더와 안전하게 동기화하는 훅**을 제공하는 패키지다. "외부 값이 바뀌면 컴포넌트를 다시 그린다"는 단순해 보이는 요구는, React가 동시성 렌더링을 도입하면서 의외로 까다로운 문제(tearing — 같은 외부 값을 읽는 두 컴포넌트가 한 화면에서 서로 다른 값을 보여주는 현상)가 되었다.

이 챕터의 핵심은 두 가지다.

1. **지금의 `useSubscription`은 거의 빈 함수다.** 받은 두 콜백을 그대로 `useSyncExternalStore`에 넘기고 끝난다. 그 한 줄짜리 위임이 어떻게 구성되어 있는지를 코드로 짚는다.
2. **왜 빈 함수가 되었는가.** 이 패키지는 한때 동시성 안전 구독 로직을 직접 구현하고 있었다. 그 로직이 `useSyncExternalStore`라는 정식 React API로 흡수되면서, `use-subscription`은 하위 호환을 위한 얇은 래퍼(thin wrapper)로 축소되었고 더 이상 갱신되지 않는 레거시가 되었다. 그 마이그레이션 맥락과 의존 관계를 정리한다.

소스는 작다. `packages/use-subscription/`의 핵심 파일 전부를 합쳐도 100줄이 안 된다. 그래서 이 챕터 하나로 패키지 전체를 다룬다.

## 핵심 모듈 / 구조

패키지는 진입점(`index.js`)이 단일 구현 파일(`src/useSubscription.js`)을 재노출하고, 그 구현이 다시 외부 패키지 `use-sync-external-store`로 위임하는 3단 구조다.

```
packages/use-subscription/
│
├── package.json     name: "use-subscription", version 1.13.0
│                    peer:  react        (^16.8 || ^17 || ^18 || ^19)
│                    dep:   use-sync-external-store ^1.5.0   ← 실제 일꾼
│                    dev:   rxjs ^5.5.6  ← 테스트용 옵저버블
│
├── index.js         'use strict'; export * from './src/useSubscription'
│
├── README.md        "이제 use-sync-external-store로 직접 마이그레이션하라.
│                     이 패키지는 얇은 래퍼이며 더 이상 갱신되지 않는다."
│
└── src/
    ├── useSubscription.js        ★ 본체 — useSyncExternalStore로 전량 위임
    └── __tests__/
        └── useSubscription-test.js   기본 구독·재구독·tearing 시나리오
```

위임 사슬을 한눈에 보면 이렇다. `use-subscription`이 직접 하는 일은 **콜백 두 개를 받아 인자 순서를 바꿔 넘기는 것**뿐이다.

```
  사용자 컴포넌트
      │  useSubscription({ getCurrentValue, subscribe })
      ▼
  use-subscription/src/useSubscription.js
      │  return useSyncExternalStore(subscribe, getCurrentValue)
      │                              └── 순서 뒤바뀜 (아래 설명)
      ▼
  use-sync-external-store/shim
      │  builtInAPI !== undefined ? builtInAPI : shim
      │
      ├── React 18+ : React.useSyncExternalStore  (네이티브 — tearing 방지 내장)
      └── React 16.8/17 : useState+useEffect 기반 폴리필(shim)
```

## 동작 흐름 — 호출 한 번이 위임으로 끝나는 길

`useSubscription`의 본체는 전부 다음 한 파일이다. `packages/use-subscription/src/useSubscription.js`를 통째로 읽어도 30줄이다.

```js
import {useSyncExternalStore} from 'use-sync-external-store/shim';

// Hook used for safely managing subscriptions in concurrent mode.
//
// In order to avoid removing and re-adding subscriptions each time this hook is called,
// the parameters passed to this hook should be memoized in some way–
// either by wrapping the entire params object with useMemo()
// or by wrapping the individual callbacks with useCallback().
export function useSubscription<Value>({
  // (Synchronously) returns the current value of our subscription.
  getCurrentValue,

  // This function is passed an event handler to attach to the subscription.
  // It should return an unsubscribe function that removes the handler.
  subscribe,
}: {
  getCurrentValue: () => Value,
  subscribe: (callback: Function) => () => void,
}): Value {
  return useSyncExternalStore(subscribe, getCurrentValue);
}
```

읽을 거리는 사실상 마지막 `return` 한 줄이지만, 그 한 줄에 세 가지 사실이 압축돼 있다.

### 1단계 — 입력: 객체 하나, 콜백 두 개

`useSubscription`은 `{getCurrentValue, subscribe}` 형태의 객체 하나를 받는다.

- `getCurrentValue: () => Value` — **동기적으로** 외부 소스의 현재 값을 반환한다. 비동기로 값을 가져오는 소스는 이 모델에 맞지 않는다. README가 RxJS `Subject`나 `Observable`을 지원할 수 없다고 못 박는 이유가 이것이다 — "방출된 뒤 현재 값을 동기로 다시 읽을" 방법이 없기 때문이다.
- `subscribe: (callback) => () => void` — 변경 알림을 받을 핸들러(`callback`)를 소스에 붙이고, **구독 해제 함수**를 반환한다. React는 이 해제 함수를 effect 정리 시점에 호출한다.

### 2단계 — 위임과 인자 순서 뒤집기

본체가 하는 유일한 변환이 여기 있다.

```js
return useSyncExternalStore(subscribe, getCurrentValue);
```

`useSubscription`은 객체의 필드를 `getCurrentValue` → `subscribe` 순으로 받지만, `useSyncExternalStore`의 시그니처는 `(subscribe, getSnapshot)` 순이다. 그래서 **인자 순서를 뒤집어** 넘긴다. `getCurrentValue`가 `useSyncExternalStore`의 `getSnapshot` 자리에 들어간다. 이름만 다를 뿐 같은 책임(현재 스냅샷을 동기로 반환)이다. 이 사소해 보이는 순서 차이가 두 API의 형태가 갈라진 흔적이고, 마이그레이션 시 손으로 바꿔줘야 하는 지점이다.

### 3단계 — `use-sync-external-store/shim`이 고르는 두 갈래

위임 대상은 `react`가 아니라 `use-sync-external-store/shim`이다. shim의 정체는 `packages/use-sync-external-store/src/useSyncExternalStoreShim.js`에 있다.

```js
import {useSyncExternalStore as builtInAPI} from 'react';
...
export const useSyncExternalStore = builtInAPI !== undefined ? builtInAPI : shim;
```

즉 shim은 **런타임에 React 버전을 감지**한다. React 18 이상이면 `react`가 `useSyncExternalStore`를 내장 export하므로 그것(`builtInAPI`)을 그대로 쓴다. React 16.8/17처럼 내장 API가 없는 구버전이면 `useState`+`useEffect`로 동작을 흉내 낸 폴리필(`shim`)로 떨어진다. `package.json`의 `peerDependencies`가 `^16.8 || ^17 || ^18 || ^19`로 넓은 것이 이 분기와 짝을 이룬다 — 한 패키지로 네 메이저 버전을 커버하는 비결이 shim의 런타임 감지다.

> 이 갈래(네이티브 vs 폴리필)와 폴리필 내부의 tearing 방어 로직은 `use-sync-external-store` 패키지의 책임이다. 여기서는 "useSubscription이 그쪽으로 넘긴다"까지만 다루고, 폴리필 동작 자체는 `packages/use-sync-external-store/src/useSyncExternalStoreShimClient.js`를 참고하라.

## 핵심 함수와 계약

본체가 한 줄이므로, 이 패키지의 진짜 내용은 "올바르게 쓰기 위한 계약"에 있다. 테스트(`src/__tests__/useSubscription-test.js`)가 그 계약을 그대로 증언한다.

### `useSubscription` — 인자 메모이제이션이 성능 계약이다

소스 주석과 README가 똑같이 강조하는 요구사항이 있다.

```
// In order to avoid removing and re-adding subscriptions each time this hook is called,
// the parameters passed to this hook should be memoized in some way–
// either by wrapping the entire params object with useMemo()
// or by wrapping the individual callbacks with useCallback().
```

`subscribe`가 매 렌더마다 **새 함수 참조**로 들어오면, `useSyncExternalStore`(그리고 폴리필)는 "구독 대상이 바뀌었다"고 판단해 매번 구독 해제 → 재구독을 반복한다. 이를 막으려면 인자를 안정된 참조로 고정해야 한다. 테스트는 두 가지 메모이제이션 방식을 모두 검증한다.

- **객체 전체를 `useMemo`로 감싸기** — `should ... when memoized props change` 테스트는 `React.useMemo(() => ({getCurrentValue, subscribe}), [source])`로 감싼다. `source`가 같으면 재구독하지 않고, 바뀌면 옛 소스를 해제하고 새 소스를 구독한다(`subscriptions` 배열 길이로 확인).
- **개별 콜백을 `useCallback`으로 감싸기** — `should ... when useCallback functions change` 테스트는 `getCurrentValue`/`subscribe`를 각각 `React.useCallback(..., [source])`로 감싼다. 결과는 동일하다.

즉 메모이제이션은 정확성이 아니라 **성능 계약**이다. 안 지켜도 값은 맞지만, 매 렌더 재구독으로 비싸진다.

### tearing 방어 — 이 패키지가 원래 존재한 이유

`should not tear if a mutation occurs during a concurrent update` 테스트가 패키지의 존재 이유를 압축한다. 같은 `subscription`을 읽는 `<Subscriber>` 두 개를 두고, 동시성 업데이트(`startTransition`) 도중에 외부 값을 변형(`mutate`)한다.

```js
React.startTransition(() => {
  mutate('C');
});
await waitForPaint(['render:first:C', 'render:second:C']);
React.startTransition(() => {
  mutate('D');
});
await waitForAll(['render:first:D', 'render:second:D']);
```

기대 로그는 항상 `first`와 `second`가 **같은 값**(`C`/`C`, `D`/`D`)을 본다는 것이다. 한쪽이 `C`, 다른 쪽이 `D`로 갈라지는 화면 찢김(tearing)이 일어나지 않아야 한다. 동기 렌더라면 자명하지만, 렌더 도중 양보(yield)가 끼어드는 동시성 모드에서는 두 컴포넌트가 서로 다른 시점의 외부 값을 읽을 수 있다. 이 보장을 정확히 제공하는 것이 `useSyncExternalStore`이고, 과거의 `use-subscription`이 직접 풀던 문제다.

`should ignore values emitted by a new subscribable until the commit phase`와 `should not drop values emitted between updates` 테스트는 더 미묘한 계약을 본다 — **커밋되지 않은(uncommitted) 구독이 방출한 중간 값은 무시하되, 마지막 값은 커밋 시점에 다시 읽어 반영**한다. 이 "커밋 단계 값 재확인"이 tearing을 막는 핵심 메커니즘이며, 역시 `useSyncExternalStore` 쪽에 내장돼 있다.

## 설계 포인트 / 역사적 맥락

### 자체 구현 → 얇은 래퍼로의 축소

README 최상단의 한 문장이 이 패키지의 현재 위상을 그대로 선언한다.

```
**You may now migrate to use-sync-external-store directly instead, which has
the same API as React.useSyncExternalStore. The use-subscription package is now
a thin wrapper over use-sync-external-store and will not be updated further.**
```

읽어낼 사실은 세 가지다.

- **"thin wrapper over use-sync-external-store"** — 본체가 `useSyncExternalStore(subscribe, getCurrentValue)` 한 줄인 지금 상태가 이 선언과 정확히 일치한다. 동시성 안전 구독의 실제 로직은 전부 `use-sync-external-store`(혹은 React 18+의 내장 `useSyncExternalStore`)로 옮겨 갔다.
- **"will not be updated further"** — 더 이상 기능 추가·갱신이 없는 레거시다. 새 코드는 이 패키지를 쓰지 않는 것이 권장된다.
- **마이그레이션 경로** — `getCurrentValue`/`subscribe`를 담은 객체를 넘기던 호출을, `useSyncExternalStore(subscribe, getSnapshot)`처럼 인자 두 개를 **순서대로** 넘기는 형태로 바꾸면 된다(2단계의 순서 뒤집기를 사람이 직접 한다고 보면 된다). React 18 이상이라면 패키지 의존 없이 `React.useSyncExternalStore`를 곧장 쓸 수 있다.

### 의존 관계가 말해주는 것

`package.json`의 세 의존 구획이 패키지의 성격을 요약한다.

- **peer `react` `^16.8 || ^17 || ^18 || ^19`** — 직접 react를 끌어오지 않고 호스트 앱의 react를 빌려 쓴다(훅 패키지의 정석). 넓은 버전 범위는 앞서 본 shim 런타임 감지로 뒷받침된다.
- **dep `use-sync-external-store` `^1.5.0`** — 유일한 런타임 의존성이자 실제 일꾼. `use-subscription`을 설치하면 이 패키지가 함께 설치되어, 본체의 `import ... from 'use-sync-external-store/shim'`이 해소된다.
- **devDep `rxjs` `^5.5.6`** — 런타임이 아니라 테스트용이다. 테스트는 `BehaviorSubject`/`ReplaySubject`를 외부 소스로 삼아 "현재 값을 동기로 읽을 수 있는 옵저버블"의 대표 사례를 검증한다(README의 두 옵저버블 예제와 같은 패턴). RxJS가 디펜던시가 **아니라** 디펜던시라는 점이 중요하다 — 사용자가 RxJS를 쓸 의무는 없고, 단지 동기 getter를 가진 어떤 소스든 붙일 수 있음을 보이는 도구일 뿐이다.

### fork 구조와는 무관하다

scheduler나 reconciler와 달리, 이 패키지에는 `forks/`·`*.www.js`·`*.native-fb.js` 같은 환경별 교체본이 없다. 환경 분기는 전부 하류의 `use-sync-external-store/shim` 안에서 **런타임 if 분기**(`builtInAPI !== undefined ? ...`)로 처리되지, 파일 교체로 이뤄지지 않는다. `use-subscription` 자체는 단일 파일·단일 구현이다.

## 정리

`useSubscription`은 `{getCurrentValue, subscribe}` 객체를 받아 인자 순서를 뒤집어 `useSyncExternalStore(subscribe, getCurrentValue)`로 전량 위임하는, 본체 한 줄짜리 훅이다. 위임 대상인 `use-sync-external-store/shim`은 런타임에 React 버전을 감지해 18+면 내장 `useSyncExternalStore`를, 구버전이면 폴리필을 고른다. 호출자는 재구독 비용을 피하기 위해 인자를 `useMemo`/`useCallback`으로 메모이즈해야 한다(정확성이 아닌 성능 계약). 이 패키지는 한때 동시성 모드의 tearing 방어 로직을 직접 구현했지만, 그 로직이 `useSyncExternalStore`로 표준화되면서 얇은 래퍼로 축소되었고, README가 명시하듯 더 이상 갱신되지 않는 레거시 — 새 코드는 `use-sync-external-store` 또는 `React.useSyncExternalStore`로 직접 마이그레이션하는 것이 권장된다.
