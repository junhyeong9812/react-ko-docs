# 01. Element 타입 시스템과 ReactSymbols 태그

> React 19.3.0 (main 브랜치) 기준

## 무엇을 / 왜

React를 쓰다 보면 화면에 그릴 수 있는 "무언가"의 종류가 의외로 많다. 평범한 `<div>`(문자열 타입), 사용자 정의 컴포넌트(함수), `<Fragment>`·`<Suspense>` 같은 내장 심볼 타입, `React.memo(...)`·`React.forwardRef(...)`·`React.lazy(...)`로 감싼 래퍼 객체, 그리고 서버 컴포넌트 시대의 Flight client reference까지. 이들은 생김새가 제각각이다 — 어떤 건 string, 어떤 건 function, 어떤 건 `$$typeof` 심볼을 단 객체다.

이 챕터는 두 가지 질문에 답한다.

1. React는 "이 값이 React Element인가", "이 값을 컴포넌트 타입으로 렌더링해도 되는가"를 **어떻게 구분하는가?**
2. 그 구분의 토대인 `$$typeof` 심볼 규약(`Symbol.for('react.*')`)은 왜 그렇게 설계됐는가?

핵심 소스는 세 파일이다. 심볼 상수를 정의하는 `packages/shared/ReactSymbols.js`, 빌드별로 어떤 타입을 허용할지 결정하는 `packages/shared/ReactFeatureFlags.js`, 그리고 그 위에서 유효성을 판정하는 게이트키퍼 `packages/react-is/src/ReactIs.js`다. `react-is`는 이 판정 로직을 외부(테스트 라이브러리, DevTools, Storybook 등)에 공개하는 작은 패키지다.

## 핵심 모듈 / 타입

세 파일의 역할은 명확히 층으로 나뉜다. 아래로 갈수록 추상도가 낮고, 위로 갈수록 "판정"에 가깝다.

```
┌────────────────────────────────────────────────────────────────┐
│  react-is/src/ReactIs.js        ── 게이트키퍼 / 판정 계층        │
│    isValidElementType(type)  "이걸 컴포넌트 타입으로 써도 되나?" │
│    isElement(object)         "이게 React Element 객체인가?"      │
│    typeOf(object)            "이 Element의 실제 종류는?"         │
│    isMemo / isLazy / isForwardRef ...  ← 전부 typeOf 위에 얹힘   │
└───────────────┬───────────────────────────┬────────────────────┘
                │ import 심볼 상수            │ import 플래그
                ▼                            ▼
┌───────────────────────────────┐  ┌─────────────────────────────┐
│ shared/ReactSymbols.js        │  │ shared/ReactFeatureFlags.js  │
│   REACT_ELEMENT_TYPE          │  │   enableScopeAPI             │
│   REACT_FRAGMENT_TYPE         │  │   enableLegacyHidden         │
│   REACT_MEMO_TYPE  ...        │  │   enableTransitionTracing    │
│   = Symbol.for('react.*')     │  │   enableViewTransition       │
│   (전역 심볼 레지스트리 키)   │  │   = 빌드 시 주입되는 boolean │
└───────────────────────────────┘  └─────────────────────────────┘
```

- **`ReactSymbols.js`** — 모든 React "타입 태그"를 `Symbol.for(...)`로 정의하는 단일 출처다. 여기 정의된 상수가 Element의 `$$typeof`나 래퍼 객체의 `$$typeof`로 쓰인다.
- **`ReactFeatureFlags.js`** — 실험적/내부 전용 타입(Scope, LegacyHidden, TracingMarker, ViewTransition)을 "유효한 타입으로 인정할지"를 빌드별로 켜고 끄는 boolean 모음이다.
- **`ReactIs.js`** — 위 둘을 조합해 판정 함수를 만든다. React 코어가 내부적으로 쓰는 동일한 규칙을, 외부에서도 import할 수 있게 패키지화한 것이다.

### `Symbol.for` 규약 — 왜 그냥 문자열이 아닌가

`ReactSymbols.js`의 상수들은 전부 같은 패턴이다.

```js
// The Symbol used to tag the ReactElement-like types.
export const REACT_LEGACY_ELEMENT_TYPE: symbol = Symbol.for('react.element');
export const REACT_ELEMENT_TYPE: symbol = Symbol.for(
  'react.transitional.element',
);
export const REACT_PORTAL_TYPE: symbol = Symbol.for('react.portal');
export const REACT_FRAGMENT_TYPE: symbol = Symbol.for('react.fragment');
```

핵심은 `Symbol(...)`이 아니라 **`Symbol.for(...)`**라는 점이다. `Symbol.for`는 "전역 심볼 레지스트리"에 키로 등록된 심볼을 가져온다. 같은 문자열 키로 호출하면 **어느 모듈/realm에서 호출하든 동일한 심볼**을 돌려준다.

이 선택에는 분명한 이유가 있다.

- **번들 경계를 넘는 동일성**: 한 페이지에 React 코어와 `react-is`가 서로 다른 번들 복사본으로 들어와도, `Symbol.for('react.transitional.element')`는 둘 다 같은 심볼이다. 그래서 `react-is`의 `isElement`가 React 코어가 만든 Element를 정확히 알아본다.
- **위조 방지**: `$$typeof`를 심볼로 두면, JSON으로 직렬화된 객체(`{$$typeof: "react.element", ...}` 같은 문자열)는 절대 진짜 Element로 통과하지 못한다. 심볼은 JSON에 실릴 수 없기 때문이다. 이는 서버에서 받은 데이터를 그대로 children에 넣어 발생하는 XSS류 공격을 막는 고전적인 React 방어책이다.

`REACT_ELEMENT_TYPE`이 `'react.element'`가 아니라 `'react.transitional.element'`인 점도 주의하자. React 19에서 Element의 `$$typeof` 값이 바뀌었고, 옛 값 `'react.element'`는 `REACT_LEGACY_ELEMENT_TYPE`이라는 별도 상수로 남았다. 새 Element는 전부 `REACT_ELEMENT_TYPE`을 달지만(`packages/react/src/jsx/ReactJSXElement.js`에서 `$$typeof: REACT_ELEMENT_TYPE`로 생성), reconciler·Flight·DevTools는 구버전 Element와의 호환을 위해 `REACT_LEGACY_ELEMENT_TYPE`도 함께 인식한다(`packages/react-reconciler/src/ReactChildFiber.js` 등).

## 동작 흐름 — 두 갈래의 판정

`react-is`(그리고 이를 그대로 쓰는 React 코어)가 값을 받았을 때 하는 일은 크게 두 흐름이다. **"타입으로 써도 되나"(isValidElementType)**와 **"이미 만들어진 Element의 종류는"(typeOf 계열)**이다. 두 흐름이 보는 자리가 다르다.

```
                         입력값 (type 또는 object)
                                  │
            ┌─────────────────────┴──────────────────────┐
            ▼                                             ▼
   isValidElementType(type)                      typeOf(object) / isElement
   "JSX/createElement에 넘길                     "이미 생성된 Element를
    컴포넌트 타입으로 적법한가"                    분류한다"
            │                                             │
   ┌────────┴─────────┐                          object.$$typeof 를 본다
   │ 1) string/function?  → true                          │
   │ 2) 내장 심볼 태그?    → true        ┌─────────────────┴───────────────┐
   │    (+ 플래그 게이트)               │ $$typeof === REACT_ELEMENT_TYPE? │
   │ 3) 래퍼 객체?                      │   → object.type 을 한 겹 더 본다  │
   │    .$$typeof 가                    │ $$typeof === REACT_PORTAL_TYPE?  │
   │    memo/lazy/context/             │   → portal                       │
   │    forwardRef/consumer?  → true   └──────────────────────────────────┘
   │ 4) Flight client reference?
   │    .$$typeof === client.reference
   │    또는 .getModuleId 존재?  → true
   └──────────────────┘
```

- `isValidElementType`은 **아직 Element가 되기 전의 "타입"**을 검사한다. `<Foo />`의 `Foo` 자리에 올 수 있는 값인지를 본다. 그래서 string(`'div'`)·function(컴포넌트)·심볼(`Fragment`)·래퍼 객체(`memo(...)`)를 모두 통과시켜야 한다.
- `typeOf`·`isElement`는 **이미 `createElement`/JSX로 만들어진 결과 객체**를 검사한다. 그래서 `object.$$typeof`를 보는 데서 출발한다.

## 핵심 함수

### `isValidElementType` — 렌더 가능한 타입의 게이트키퍼

이 함수가 이 챕터의 주인공이다. JSX 트랜스파일 결과나 `createElement` 호출이 "정말 렌더할 수 있는 타입을 받았는가"를 한곳에서 판정한다. 네 갈래를 순서대로 통과시킨다.

```js
export function isValidElementType(type: mixed): boolean {
  if (typeof type === 'string' || typeof type === 'function') {
    return true;
  }
```

**1) string 또는 function이면 무조건 통과.** string은 호스트 컴포넌트(`'div'`, `'span'`)이고, function은 함수 컴포넌트이거나 (구식) 클래스 컴포넌트다. 가장 흔한 두 경우를 먼저 처리한다.

```js
  // Note: typeof might be other than 'symbol' or 'number' (e.g. if it's a polyfill).
  if (
    type === REACT_FRAGMENT_TYPE ||
    type === REACT_PROFILER_TYPE ||
    type === REACT_STRICT_MODE_TYPE ||
    type === REACT_SUSPENSE_TYPE ||
    type === REACT_SUSPENSE_LIST_TYPE ||
    (enableLegacyHidden && type === REACT_LEGACY_HIDDEN_TYPE) ||
    (enableScopeAPI && type === REACT_SCOPE_TYPE) ||
    (enableTransitionTracing && type === REACT_TRACING_MARKER_TYPE) ||
    (enableViewTransition && type === REACT_VIEW_TRANSITION_TYPE)
  ) {
    return true;
  }
```

**2) 내장 심볼 타입이면 통과 — 단 일부는 feature flag 게이트를 통과해야 한다.** `Fragment`·`Profiler`·`StrictMode`·`Suspense`·`SuspenseList`는 항상 유효한 내장 타입이다. 반면 뒤의 네 개는 **플래그와 묶여 있다**.

- `REACT_LEGACY_HIDDEN_TYPE`은 `enableLegacyHidden`이 켜져야만 유효하다(이 플래그는 `ReactFeatureFlags.js`에서 `false` — FB 내부 전용).
- `REACT_SCOPE_TYPE`은 `enableScopeAPI`(실험적 Scope API, 기본 `false`).
- `REACT_TRACING_MARKER_TYPE`은 `enableTransitionTracing`(기본 `false`).
- `REACT_VIEW_TRANSITION_TYPE`은 `enableViewTransition`(OSS 기본 `true`).

즉 같은 `<ViewTransition>`이라도 `enableViewTransition`이 꺼진 빌드에서는 "유효한 타입이 아니다"로 판정된다. 이 게이트가 **"빌드마다 렌더 가능한 타입 집합이 다르다"**를 코드로 표현한 자리다. 주석("typeof might be other than 'symbol'...")은 Symbol 폴리필 환경을 대비해 `typeof type === 'symbol'`로 좁히지 않고 값 동등성(`===`)으로 비교한다는 뜻이다.

```js
  if (typeof type === 'object' && type !== null) {
    if (
      type.$$typeof === REACT_LAZY_TYPE ||
      type.$$typeof === REACT_MEMO_TYPE ||
      type.$$typeof === REACT_CONTEXT_TYPE ||
      type.$$typeof === REACT_CONSUMER_TYPE ||
      type.$$typeof === REACT_FORWARD_REF_TYPE ||
      // This needs to include all possible module reference object
      // types supported by any Flight configuration anywhere since
      // we don't know which Flight build this will end up being used
      // with.
      type.$$typeof === REACT_CLIENT_REFERENCE ||
      type.getModuleId !== undefined
    ) {
      return true;
    }
  }

  return false;
}
```

**3) 래퍼 객체면 그 객체의 `$$typeof`를 본다.** `React.lazy(...)`·`React.memo(...)`·`React.forwardRef(...)`나 Context 객체는 함수가 아니라 **`$$typeof`를 단 plain 객체**다. 예를 들어 `memo(Foo)`는 `{$$typeof: REACT_MEMO_TYPE, type: Foo, ...}` 꼴이다. 그래서 여기서는 `type` 자체가 아니라 `type.$$typeof`를 검사한다.

**4) Flight client reference도 유효한 타입으로 받아들인다.** 마지막 두 조건이 서버 컴포넌트(Flight)를 위한 것이다.

- `type.$$typeof === REACT_CLIENT_REFERENCE` — `Symbol.for('react.client.reference')`다. 서버 측에서 클라이언트 모듈을 import하면, 번들러 플러그인이 실제 모듈 대신 이 태그를 단 reference 객체를 꽂는다(`packages/react-server-dom-webpack/src/ReactFlightWebpackReferences.js`의 `registerClientReferenceImpl`이 `$$typeof: CLIENT_REFERENCE_TAG`로 객체를 만든다). 이 reference를 `<ClientComp />`처럼 타입 자리에 써야 하므로 유효한 타입으로 인정한다.
- `type.getModuleId !== undefined` — 덕 타이핑 폴백이다. 주석이 명시하듯, `react-is`는 자기가 **어떤 Flight 번들러 설정과 함께 쓰일지 모른다**. 그래서 client reference의 정확한 심볼을 모르더라도, `getModuleId`라는 메서드를 가진 객체(어떤 번들러의 모듈 reference 표현)를 만나면 일단 유효한 타입으로 통과시킨다. "모든 Flight 설정의 모듈 reference 형태를 포괄하기 위한" 의도적으로 느슨한 검사다.

`REACT_CLIENT_REFERENCE`는 `ReactSymbols.js`가 아니라 **`ReactIs.js` 파일 상단에서 직접 정의**한다는 점도 눈여겨볼 만하다.

```js
const REACT_CLIENT_REFERENCE: symbol = Symbol.for('react.client.reference');
```

같은 `Symbol.for` 키이므로 Flight 측이 만든 reference와 동일한 심볼이지만, `react-is`는 Flight 패키지에 의존하지 않으려고 자체적으로 키를 다시 선언해 동일성을 확보한다.

### `isElement` — 가장 엄격한 단일 검사

```js
export function isElement(object: any): boolean {
  return (
    typeof object === 'object' &&
    object !== null &&
    object.$$typeof === REACT_ELEMENT_TYPE
  );
}
```

`isElement`는 `isValidElementType`과 정반대 위치를 본다. "타입"이 아니라 **이미 만들어진 Element 객체**인지를 판정한다. 조건은 단 하나로 모인다 — 객체이고, null이 아니고, `$$typeof`가 정확히 `REACT_ELEMENT_TYPE`(`Symbol.for('react.transitional.element')`)인가. `typeOf`를 거치지 않고 직접 비교하는 가장 빠르고 엄격한 검사다. 여기서 심볼 규약의 위조 방지 성질이 그대로 보장된다: JSON에서 온 가짜 `$$typeof` 문자열은 심볼과 `===`가 성립하지 않으므로 통과할 수 없다.

### `typeOf` — Element의 실제 종류를 풀어내는 해석기

`isMemo`·`isLazy`·`isForwardRef`·`isFragment`·`isPortal` 등 거의 모든 `is*` 헬퍼는 자기 로직을 갖지 않고 전부 `typeOf` 위에 한 줄로 얹힌다. 그래서 `typeOf`가 한 곳을 정확히 해석하면 나머지가 따라온다.

```js
export function typeOf(object: any): mixed {
  if (typeof object === 'object' && object !== null) {
    const $$typeof = object.$$typeof;
    switch ($$typeof) {
      case REACT_ELEMENT_TYPE:
        const type = object.type;

        switch (type) {
          case REACT_FRAGMENT_TYPE:
          case REACT_PROFILER_TYPE:
          case REACT_STRICT_MODE_TYPE:
          case REACT_SUSPENSE_TYPE:
          case REACT_SUSPENSE_LIST_TYPE:
          case REACT_VIEW_TRANSITION_TYPE:
            return type;
          default:
            const $$typeofType = type && type.$$typeof;

            switch ($$typeofType) {
              case REACT_CONTEXT_TYPE:
              case REACT_FORWARD_REF_TYPE:
              case REACT_LAZY_TYPE:
              case REACT_MEMO_TYPE:
                return $$typeofType;
              case REACT_CONSUMER_TYPE:
                return $$typeofType;
              // Fall through
              default:
                return $$typeof;
            }
        }
      case REACT_PORTAL_TYPE:
        return $$typeof;
    }
  }

  return undefined;
}
```

이 함수의 구조가 곧 React Element의 데이터 모델이다. **두 겹**으로 본다.

- **바깥 겹 — `object.$$typeof`**: Element인가(`REACT_ELEMENT_TYPE`) Portal인가(`REACT_PORTAL_TYPE`). Portal은 더 풀 게 없으므로 바로 `$$typeof`를 돌려준다.
- **안쪽 겹 — `object.type`**: Element라면 그 `type`을 다시 분류한다.
  - `type`이 내장 심볼(`Fragment`·`Profiler`·`Suspense`·`ViewTransition` 등)이면 **그 심볼 자체를 반환**한다. 그래서 `isFragment(el)`은 `typeOf(el) === REACT_FRAGMENT_TYPE`로 성립한다.
  - `type`이 래퍼 객체(`memo`·`lazy`·`forwardRef`·Context)이면, 한 겹 더 들어가 **`type.$$typeof`를 반환**한다. `<MemoizedFoo />`의 Element는 `object.$$typeof === REACT_ELEMENT_TYPE`이고 `object.type.$$typeof === REACT_MEMO_TYPE`이므로, `typeOf`는 `REACT_MEMO_TYPE`을 돌려주고 `isMemo`가 참이 된다.
  - 어디에도 안 걸리면(평범한 호스트/함수 컴포넌트) 바깥 `$$typeof`, 즉 `REACT_ELEMENT_TYPE`을 반환한다.

`REACT_CONSUMER_TYPE` 케이스가 별도 `case`로 떨어져 있고 위에 "Fall through" 주석이 붙어 있는데, 동작상 위 묶음과 같은 결과(`$$typeofType` 반환)다 — Consumer를 의도적으로 분리해 둔 흔적이다. 객체가 아니거나 위 어느 태그에도 안 맞으면 `undefined`를 반환한다.

## 설계 포인트 / 확장점

- **`Symbol.for` = 번들 경계를 넘는 신원증명.** `react-is`와 React 코어가 별개 번들이어도 같은 심볼을 공유하는 것, JSON 위조를 원천 차단하는 것 모두 이 한 가지 선택에서 나온다. 일반 `Symbol()`이었다면 둘 사이 동일성이 깨진다.
- **feature flag = 빌드별 타입 허용 집합.** `isValidElementType`의 `enableScopeAPI`·`enableViewTransition` 등은 런타임 `if` 분기처럼 보이지만, 빌드 시 상수로 인라이닝되어 사실상 빌드별로 다른 함수가 된다. OSS·www·native-fb 빌드는 `ReactFeatureFlags`의 fork(`forks/ReactFeatureFlags.www.js` 등)가 교체되어 인정 타입 집합이 달라진다. 본문은 OSS 기본 fork(`shared/ReactFeatureFlags.js`)를 기준으로 설명했다.
- **Flight를 위한 의도적 느슨함.** `type.getModuleId !== undefined` 덕 타이핑은 평소 React의 엄격한 심볼 비교와 결이 다르다. `react-is`가 어느 번들러(webpack/turbopack/기타)의 Flight 설정과 짝이 될지 모르기 때문에, 모르는 reference 형태도 통과시키는 안전판을 둔 것이다.
- **`react-is`는 코어 로직의 공개 창구다.** `ReactIs.js`의 판정은 React 내부가 쓰는 것과 동일한 규칙이다. 패키지 진입점 `index.stable.js`/`index.experimental.js`는 같은 함수 집합을 export하는 얇은 fork이고, 실제 차이는 함께 빌드되는 feature flag 값에서 갈린다.
- **`getIteratorFn`·`ASYNC_ITERATOR`도 같은 파일에 있다.** `ReactSymbols.js`에는 children 순회를 위해 iterator 심볼을 안전하게 꺼내는 `getIteratorFn`(`Symbol.iterator` 또는 `'@@iterator'` 폴백)도 정의돼 있다. Element 타입 판정과는 별개의 관심사라 이 챕터에서는 위치만 짚는다.

## 정리

React의 "이건 무엇인가" 판정은 전부 **`$$typeof` 심볼 규약** 위에 서 있다. `ReactSymbols.js`가 `Symbol.for('react.*')`로 번들 경계를 넘어 동일하고 위조 불가능한 태그를 정의하고, `ReactFeatureFlags.js`가 빌드별로 어떤 태그를 인정할지 결정하며, `ReactIs.js`가 그 둘을 묶어 판정한다. `isValidElementType`은 렌더에 쓸 "타입"을 string·function·내장 심볼(+플래그 게이트)·래퍼 객체·Flight client reference 다섯 부류로 받아들이는 게이트키퍼다. `isElement`는 이미 만들어진 Element 객체를 `$$typeof === REACT_ELEMENT_TYPE` 하나로 엄격히 확인하고, `typeOf`는 Element를 `$$typeof`(바깥)와 `type`(안쪽) 두 겹으로 풀어 `isMemo`·`isLazy` 같은 모든 헬퍼의 토대가 된다.
