# 02. Element 타입 태그와 컴포넌트 식별 — ReactSymbols

> React 19.3.0 (main 브랜치) 기준

## 무엇을 / 왜

React 트리를 도는 코드(재조정·서버 렌더·DevTools)는 끊임없이 한 가지를 묻는다. **"지금 손에 든 이 객체는 무엇인가?"** 사용자가 만든 함수 컴포넌트인가, `<Fragment>`인가, `memo(...)`로 감싼 래퍼인가, 아니면 그냥 텍스트인가. 이 판별을 빠르고 안전하게 하기 위해 React는 두 가지 규약을 쓴다.

1. **`$$typeof` 태그** — 모든 "React 노드 같은" 객체는 `$$typeof`라는 필드에 **Symbol**을 달고 다닌다. 이 심볼 하나로 "이건 진짜 React Element다", "이건 Portal이다"를 한 번의 `===` 비교로 가른다.
2. **`type` 분류** — Element의 `type` 자리에는 문자열(`'div'`), 함수(컴포넌트), 또는 또 다른 심볼(`REACT_FRAGMENT_TYPE` 같은 빌트인)이나 래퍼 객체(`memo`/`forwardRef`/`lazy`)가 올 수 있다. 이걸 사람이 읽는 이름으로 푸는 게 `getComponentNameFromType`이다.

이 챕터는 `packages/shared/ReactSymbols.js`가 정의하는 심볼 레지스트리, 그 심볼이 **왜 `Symbol.for(...)`**여야 하는지(번들 경계·iframe·직렬화 안전성), `getIteratorFn`으로 이터러블을 알아내는 방식, 그리고 이 태그들을 이름으로 되돌리는 `getComponentNameFromType`(`packages/shared/getComponentNameFromType.js`)의 분기를 다룬다. Element 객체 자체의 생성·검증 로직은 [react 패키지의 JSX 챕터](../react/README.md)가, Fiber 쪽 식별은 `react-reconciler`의 `getComponentNameFromFiber`가 따로 맡으므로 여기서는 링크로 넘긴다.

## 핵심 타입 / 모듈

세 파일이 작은 삼각형을 이룬다.

```
┌───────────────────────────────────────────────────────────────────┐
│ packages/shared/ReactSymbols.js                                      │
│   "노드 종류"를 나타내는 전역 심볼 상수의 단일 출처                  │
│   REACT_ELEMENT_TYPE / REACT_FRAGMENT_TYPE / REACT_MEMO_TYPE ...     │
│   + getIteratorFn (이터러블 판별)                                   │
└───────────┬──────────────────────────────────────────┬─────────────┘
            │ import (심볼을 비교 대상으로 사용)         │ import
            ▼                                            ▼
┌─────────────────────────────┐        ┌──────────────────────────────┐
│ ReactElementType.js          │        │ getComponentNameFromType.js   │
│   ReactElement의 Flow 타입    │        │   type → 사람이 읽는 이름      │
│   $$typeof / type / key /    │        │   switch(type),               │
│   ref / props / _debug*      │        │   switch(type.$$typeof)        │
└─────────────────────────────┘        └──────────────────────────────┘
```

- **`ReactSymbols.js`**: 노드 종류를 가리키는 심볼 상수를 한곳에 모은 레지스트리. 다른 패키지(`react`, `react-reconciler`, `react-server`, `react-devtools-shared`)는 전부 여기서 import해 같은 심볼을 비교한다. 파일 맨 위 주석은 "심볼을 추가하면 `react-devtools-shared`의 사본에도 넣어달라"고 당부한다 — DevTools는 별도 번들이라 같은 목록을 따로 유지해야 하기 때문이다.
- **`ReactElementType.js`**: `ReactElement`의 모양을 정의하는 **Flow 타입 선언뿐**인 파일이다(런타임 코드 없음). `$$typeof`·`type`·`key`·`ref`·`props`와 dev 전용 디버그 필드(`_owner`, `_store`, `_debugStack` 등)가 무엇인지 알려준다. `$$typeof`의 자리가 곧 1번 규약의 물리적 위치다.
- **`getComponentNameFromType.js`**: 위 심볼들을 역방향으로 푼다. 에러 메시지·경고·DevTools 표시·스택 트레이스에서 "이 컴포넌트 이름이 뭐죠?"에 답한다.

`ReactElement`의 타입 선언을 보면 `$$typeof`가 첫 필드로 박혀 있다.

```js
export type ReactElement = {
  $$typeof: any,
  type: any,
  key: any,
  ref: any,
  props: any,
  // __DEV__ or for string refs
  _owner: any,
  ...
};
```

위 `$$typeof`에는 항상 `REACT_ELEMENT_TYPE` 심볼이 들어간다. `type`은 `any`로 열려 있는데, 바로 이 열린 자리에 문자열·함수·심볼·래퍼 객체가 다 올 수 있기 때문이고, 그래서 `getComponentNameFromType`이 `type`을 여러 갈래로 나눠 봐야 한다.

## 동작 흐름

### 흐름 1 — 어떤 객체가 "진짜 React Element"인지 판별

`$$typeof` 규약이 실제로 어떻게 소비되는지를 보자. `react` 패키지의 `isValidElement`(`packages/react/src/jsx/ReactJSXElement.js`)는 단 세 줄로 판별한다.

```js
export function isValidElement(object) {
  return (
    typeof object === 'object' &&
    object !== null &&
    object.$$typeof === REACT_ELEMENT_TYPE
  );
}
```

객체이고, null이 아니고, `$$typeof`가 `REACT_ELEMENT_TYPE` 심볼과 정확히 같으면 Element다. 여기서 결정적인 점은 비교 대상이 **문자열이 아니라 심볼**이라는 것이다. 흐름을 그리면 이렇다.

```
  JSX <App/>  ──────▶  { $$typeof: REACT_ELEMENT_TYPE, type: App, ... }
                                    │
  서버에서 온 JSON ──▶  { "$$typeof": "react.element", ... }  ← 문자열일 뿐
                                    │
                                    ▼
                       isValidElement(obj)
                         obj.$$typeof === REACT_ELEMENT_TYPE ?
                         ├ 심볼 === 심볼   → true   (진짜 Element)
                         └ 문자열 === 심볼 → false  (위조 불가)
```

`JSON.parse`로 만든 객체는 `$$typeof`에 **문자열** `"react.element"`밖에 담을 수 없다. 심볼은 JSON으로 표현되지 않기 때문이다. 따라서 신뢰할 수 없는 서버 응답을 그대로 자식으로 렌더해도, 그것이 진짜 Element로 둔갑해 DOM 주입(XSS)으로 이어지지 못한다. **`$$typeof`를 심볼로 둔 핵심 동기 중 하나가 이 직렬화 안전성**이다.

### 흐름 2 — 같은 심볼인데 왜 `Symbol.for`인가 (번들 경계)

`ReactSymbols.js`의 모든 상수는 `Symbol(...)`이 아니라 `Symbol.for(...)`로 만든다.

```js
export const REACT_ELEMENT_TYPE: symbol = Symbol.for(
  'react.transitional.element',
);
export const REACT_PORTAL_TYPE: symbol = Symbol.for('react.portal');
export const REACT_FRAGMENT_TYPE: symbol = Symbol.for('react.fragment');
```

`Symbol('x')`는 호출될 때마다 **서로 다른** 고유 심볼을 만든다. 반면 `Symbol.for('x')`는 **전역 심볼 레지스트리(global symbol registry)**를 조회해, 같은 키면 어디서 호출하든 **동일한** 심볼을 돌려준다. 왜 이게 필요한지는 다음 상황에서 드러난다.

```
   번들 A의 react 사본              번들 B의 react 사본
   ┌────────────────────┐          ┌────────────────────┐
   │ Symbol('react...')  │   ≠      │ Symbol('react...')  │   ← 매번 새 심볼
   └────────────────────┘          └────────────────────┘
        Element 생성                     isValidElement
        $$typeof = A의 심볼   ──▶  obj.$$typeof === B의 심볼 ?  → false! (오판)

   ─────────────────────  Symbol.for 를 쓰면  ─────────────────────

   ┌────────────────────────────  전역 레지스트리  ────────────────────────────┐
   │             'react.transitional.element'  →  ❖ (단 하나의 심볼)            │
   └───────────────────────────────────────────────────────────────────────────┘
        번들 A도 ❖ 를 받음   ═══════   번들 B도 ❖ 를 받음   → 같은 심볼, 판별 성공
```

한 페이지에 react가 두 벌 로드되거나(중복 번들), iframe·마이크로프론트엔드처럼 **realm이 다른** 환경끼리 Element를 주고받을 때, `Symbol.for`는 키 문자열만 같으면 동일 심볼을 보장한다. 그래서 A에서 만든 Element를 B의 `isValidElement`가 올바르게 인식한다. 평범한 `Symbol()`이었다면 사본마다 심볼이 달라 전부 "Element가 아님"으로 오판했을 것이다.

### 흐름 3 — type을 사람이 읽는 이름으로 풀기

DevTools나 에러 메시지가 `getComponentNameFromType(type)`을 부르면, `type`의 종류에 따라 분기가 차례로 적용된다.

```
 getComponentNameFromType(type)
      │
      ├ type == null            → null        (HostRoot·텍스트·잘못된 타입)
      │
      ├ typeof type === 'function'
      │     ├ $$typeof === REACT_CLIENT_REFERENCE → null
      │     └ else → type.displayName || type.name || null
      │
      ├ typeof type === 'string'  → type        ('div' 등 호스트 컴포넌트)
      │
      ├ switch (type)            ← type 자체가 빌트인 심볼인 경우
      │     REACT_FRAGMENT_TYPE     → 'Fragment'
      │     REACT_PROFILER_TYPE     → 'Profiler'
      │     REACT_STRICT_MODE_TYPE  → 'StrictMode'
      │     REACT_SUSPENSE_TYPE     → 'Suspense'  ...
      │
      └ typeof type === 'object'  ← 래퍼 객체인 경우, type.$$typeof 로 다시 분기
            switch (type.$$typeof)
              REACT_PORTAL_TYPE       → 'Portal'
              REACT_CONTEXT_TYPE      → getContextName(type)
              REACT_CONSUMER_TYPE     → getContextName(type._context)+'.Consumer'
              REACT_FORWARD_REF_TYPE  → getWrappedName(..., 'ForwardRef')
              REACT_MEMO_TYPE         → displayName || 재귀(type.type) || 'Memo'
              REACT_LAZY_TYPE         → init(payload) 풀어서 재귀
```

여기서 **두 번의 switch가 서로 다른 대상을 본다**는 점이 핵심이다. 빌트인(Fragment·Suspense 등)은 `type` **자체**가 심볼이라 `switch (type)`으로 잡고, 래퍼(memo·forwardRef·lazy·Context)는 `type`이 **객체**라서 그 안의 `type.$$typeof`로 한 번 더 들어간다. 이 구조는 Element에서 `$$typeof`(노드가 Element인지)와 `type`(그 Element가 무엇을 그리는지)이 분리돼 있다는 사실을 그대로 반영한다.

## 핵심 함수

### `getComponentNameFromType` — 타입 → 이름

위 흐름의 본체다. 단순 케이스부터 처리해 내려간다.

```js
export default function getComponentNameFromType(type: mixed): string | null {
  if (type == null) {
    // Host root, text node or just invalid type.
    return null;
  }
  if (typeof type === 'function') {
    if ((type as any).$$typeof === REACT_CLIENT_REFERENCE) {
      // TODO: Create a convention for naming client references with debug info.
      return null;
    }
    return (type as any).displayName || type.name || null;
  }
  if (typeof type === 'string') {
    return type;
  }
```

함수 컴포넌트면 `displayName`을 먼저 보고, 없으면 함수의 `name`을 쓴다 — `displayName`을 우선하는 이유는 HOC나 빌드 도구가 더 친절한 이름을 거기에 심어두기 때문이다. `REACT_CLIENT_REFERENCE`(서버 컴포넌트 경계의 클라이언트 참조)는 이름 규약이 아직 없어 `null`로 빠진다. 문자열 타입(`'div'`)은 그대로가 이름이다.

object 분기에서는 dev 모드에서 방어 코드가 하나 끼어든다.

```js
  if (typeof type === 'object') {
    if (__DEV__) {
      if (typeof (type as any).tag === 'number') {
        console.error(
          'Received an unexpected object in getComponentNameFromType(). ' +
            'This is likely a bug in React. Please file an issue.',
        );
      }
    }
    switch (type.$$typeof) {
```

`tag`가 숫자인 객체는 **Fiber**다. 이 함수는 `type`(Element의 타입)을 받도록 설계됐는데 Fiber가 들어왔다면 호출자가 잘못 쓴 것이므로 경고한다. 파일 상단 주석이 "reconciler는 가급적 `getComponentNameFromFiber()`를 쓰라"고 안내하는 것과 같은 맥락이다(Fiber에는 별도 함수가 있다 → `react-reconciler/src/getComponentNameFromFiber.js`).

`REACT_MEMO_TYPE`과 `REACT_LAZY_TYPE` 분기는 **재귀**라서 특히 흥미롭다.

```js
      case REACT_MEMO_TYPE:
        const outerName = (type as any).displayName || null;
        if (outerName !== null) {
          return outerName;
        }
        return getComponentNameFromType(type.type) || 'Memo';
      case REACT_LAZY_TYPE: {
        const lazyComponent: LazyComponent<any, any> = type as any;
        const payload = lazyComponent._payload;
        const init = lazyComponent._init;
        try {
          return getComponentNameFromType(init(payload));
        } catch (x) {
          return null;
        }
      }
```

`memo(Foo)`는 자체 `displayName`이 없으면 감싼 대상(`type.type`)을 다시 풀어 "Foo"를 얻고, 그래도 안 되면 `'Memo'`로 떨어진다. `lazy`는 `_init(_payload)`를 호출해 실제 모듈을 풀어내야 이름을 알 수 있는데, 아직 로드되지 않았으면 예외가 나므로 `try/catch`로 감싸 `null`을 돌려준다 — **이름 조회 때문에 lazy를 강제로 동기 해석시키지 않으려는** 방어다.

### `getWrappedName`과 `getContextName` — 래퍼 이름 합성

```js
function getWrappedName(
  outerType: mixed,
  innerType: any,
  wrapperName: string,
): string {
  const displayName = (outerType as any).displayName;
  if (displayName) {
    return displayName;
  }
  const functionName = innerType.displayName || innerType.name || '';
  return functionName !== '' ? `${wrapperName}(${functionName})` : wrapperName;
}
```

`forwardRef`처럼 무언가를 감싼 타입의 이름을 만든다. 바깥에 `displayName`이 있으면 그걸 쓰고, 없으면 `ForwardRef(MyInput)`처럼 `래퍼(내부이름)` 꼴로 합성한다. 내부 이름조차 없으면 그냥 `ForwardRef`다. 주석의 "Keep in sync with react-reconciler/getComponentNameFromFiber"는 Fiber 쪽 동명 로직과 결과가 일치해야 한다는 표시다 — 두 경로(Element/Fiber)가 같은 컴포넌트에 같은 이름을 보여야 하므로 수동 동기화 대상이다.

`getContextName`은 `type.displayName || 'Context'`로 컨텍스트 이름을 돌려주고, Consumer는 여기에 `.Consumer`를 붙인다.

### `getIteratorFn` — 이터러블 판별

`ReactSymbols.js`에 함께 사는, 심볼과는 결이 다르지만 같은 "정체 판별" 임무를 띤 함수다. React의 자식 조정 로직은 배열뿐 아니라 임의의 이터러블(Set·Map·제너레이터 등)도 자식 목록으로 받기 때문에, 어떤 값이 이터러블인지 알아내야 한다.

```js
const MAYBE_ITERATOR_SYMBOL = Symbol.iterator;
const FAUX_ITERATOR_SYMBOL = '@@iterator';

export function getIteratorFn(maybeIterable: ?any): ?() => ?Iterator<any> {
  if (maybeIterable === null || typeof maybeIterable !== 'object') {
    return null;
  }
  const maybeIterator =
    (MAYBE_ITERATOR_SYMBOL && maybeIterable[MAYBE_ITERATOR_SYMBOL]) ||
    maybeIterable[FAUX_ITERATOR_SYMBOL];
  if (typeof maybeIterator === 'function') {
    return maybeIterator;
  }
  return null;
}
```

표준 `Symbol.iterator`로 먼저 이터레이터 메서드를 찾고, 그것이 없으면(또는 환경에 `Symbol`이 없으면) 구형 폴리필 규약인 문자열 키 `'@@iterator'`(`FAUX_ITERATOR_SYMBOL`)로 폴백한다. 함수를 찾으면 그 **이터레이터 팩토리 함수**를 돌려주고, 아니면 `null`이다. 호출자는 반환값이 `null`이 아니면 "이건 이터러블이다"로 판단한다. 자식 조정에서 이 함수가 어떻게 쓰이는지는 `react-reconciler`의 `ReactChildFiber.js`가 다룬다.

## 설계 포인트 / 확장점

- **`$$typeof` = 노드 종류, `type` = 그릴 대상.** 두 축이 분리돼 있어 판별이 2단계로 일어난다. 먼저 `$$typeof`로 "Element/Portal/Context/..."를 가르고, Element라면 다시 `type`으로 "div/함수/Fragment/memo..."를 가른다. `getComponentNameFromType`의 두 switch가 이 구조의 그림자다.
- **legacy vs transitional element type.** `REACT_ELEMENT_TYPE`은 `'react.transitional.element'`이지만, 옛 키 `'react.element'`는 `REACT_LEGACY_ELEMENT_TYPE`으로 따로 남아 있다.

  ```js
  export const REACT_LEGACY_ELEMENT_TYPE: symbol = Symbol.for('react.element');
  export const REACT_ELEMENT_TYPE: symbol = Symbol.for(
    'react.transitional.element',
  );
  ```

  키를 바꾼 덕에, 옛 버전 React가 만든 Element(`$$typeof === REACT_LEGACY_ELEMENT_TYPE`)가 흘러들어오면 reconciler가 그것을 **감지해 명시적 에러**를 던진다(`ReactChildFiber.js`의 `throwOnInvalidObjectTypeImpl` — "A React Element from an older version of React was rendered"). react가 중복 번들됐을 때 조용히 깨지는 대신 친절한 진단을 주려는 장치다.
- **feature flag로 켜지는 빌트인.** `switch (type)`의 일부 케이스는 플래그에 묶여 있다. `REACT_VIEW_TRANSITION_TYPE`은 `enableViewTransition`이 켜졌을 때만 `'ViewTransition'`을 반환하고 아니면 fall through하며, `REACT_TRACING_MARKER_TYPE`은 `enableTransitionTracing` 의존이다. 플래그가 꺼진 빌트인은 이름이 안 풀리고 끝에서 `null`로 떨어진다. 플래그 자체는 [`shared/ReactFeatureFlags.js`](../README.md)가 단일 출처다.
- **DevTools는 심볼 목록을 따로 복제한다.** `ReactSymbols.js` 첫 주석이 "추가 시 `react-devtools-shared/src/backend/ReactSymbols`에도 넣어달라"고 못 박는다. DevTools 백엔드는 페이지의 react와 다른 번들에서 돌 수 있어 import로 공유할 수 없고, 대신 같은 `Symbol.for` 키를 따로 선언해 같은 전역 심볼을 받는다 — 2번 흐름의 번들 경계 문제를 DevTools도 똑같이 `Symbol.for`로 푸는 셈이다.
- **`REACT_MEMO_CACHE_SENTINEL`·`REACT_OPTIMISTIC_KEY`·`ASYNC_ITERATOR`.** 같은 파일에 노드 종류가 아닌 용도의 심볼도 산다. `REACT_MEMO_CACHE_SENTINEL`은 컴파일러의 `useMemoCache` 슬롯 초기값 표식, `REACT_OPTIMISTIC_KEY`는 낙관적 업데이트 키 식별자, `ASYNC_ITERATOR`(`Symbol.asyncIterator`)는 비동기 이터러블 판별에 쓰인다. 모두 "고유하면서 충돌 없는 표식"이 필요한 곳이라 심볼로 둔 것이다.

## 정리

`ReactSymbols.js`는 React가 객체의 정체를 묻는 두 규약의 토대다. 모든 React 노드는 `$$typeof`에 `Symbol.for(...)`로 만든 전역 심볼을 달고, 이 심볼은 (1) JSON으로 위조되지 않아 신뢰할 수 없는 데이터가 Element로 둔갑하는 것을 막고, (2) 번들·realm 경계를 넘어도 같은 키면 같은 심볼이라 중복 react·iframe 환경에서 판별이 깨지지 않는다. `getComponentNameFromType`은 이 태그를 역방향으로 풀어, `type`이 함수·문자열·빌트인 심볼·래퍼 객체 중 무엇이냐에 따라 두 단계 switch로 사람이 읽는 이름을 만들고, memo·lazy는 재귀로 안쪽까지 들어간다. `getIteratorFn`은 같은 "정체 판별" 정신으로 `Symbol.iterator`/`@@iterator`를 보고 이터러블을 알아낸다. 이 작은 파일들이 재조정·서버 렌더·DevTools 전반에서 "이게 무엇인가"라는 질문의 공통 답안지 역할을 한다.
