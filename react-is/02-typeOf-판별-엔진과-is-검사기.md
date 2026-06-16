# 02. typeOf 판별 엔진과 is* 검사기

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-is@19.3.0`

## 무엇을 / 왜

`react-is`가 외부에 답하는 질문은 단 하나다 — **"이 값은 React의 무엇인가?"** 임의의 JavaScript 값을 받아서, 그게 평범한 React 엘리먼트인지, Fragment인지, `memo`로 감싼 컴포넌트인지, `forwardRef`인지, Portal인지, Context인지를 구분해 돌려준다.

이 판별이 왜 필요한가? React의 컴포넌트 타입은 **여러 겹으로 감싸인다.** `memo(forwardRef(Comp))` 같은 조합도 있고, JSX `<Comp />`는 그 타입을 다시 엘리먼트로 한 번 더 감싼다. devtools가 트리를 그릴 때, 서드파티 라이브러리가 children을 검사할 때, 이 "겹친 브랜드"를 정확히 벗겨내 정체를 알아야 한다. 그 벗겨내기를 한 곳에 모은 함수가 `typeOf`이고, 그 위에 "이것이 X인가?"를 묻는 얇은 술어들이 `isFragment`·`isMemo`·`isPortal` 같은 **is\* 패밀리**다.

1장에서 본 브랜드 심볼들(`$$typeof`)이 이 판별의 재료다. 이 챕터는 그 재료가 **2단계 switch 디스패치**로 어떻게 정체로 환산되는지를 `packages/react-is/src/ReactIs.js` 한 파일로 따라간다.

## 핵심 모듈 / 타입

판별의 입력이 되는 값들은 모두 `$$typeof` 심볼로 브랜드되어 있지만, **그 심볼이 어디에 박혀 있는지가 종류마다 다르다.** 이 위치 차이가 `typeOf`가 2단계로 디스패치해야 하는 이유다.

```
입력 값의 세 가지 모양 (typeOf가 마주치는 형태)
─────────────────────────────────────────────────────────────────

(A) JSX 엘리먼트   <Foo />            ← createElement / jsx 의 결과
   ┌────────────────────────────────────────┐
   │ $$typeof : REACT_ELEMENT_TYPE   ◀─ 1단계 │
   │ type     : Foo  ────────────────────────┼─▶ 2단계에서 이걸 본다
   │ props, key, ref ...                     │
   └────────────────────────────────────────┘

(B) Portal         createPortal(...)
   ┌────────────────────────────────────────┐
   │ $$typeof : REACT_PORTAL_TYPE    ◀─ 1단계에서 바로 끝 │
   └────────────────────────────────────────┘

(C) 래퍼 컴포넌트  (A의 type 자리에 들어가는 객체)
   memo(C)    → { $$typeof: REACT_MEMO_TYPE,        type, compare }
   forwardRef → { $$typeof: REACT_FORWARD_REF_TYPE, render }
   lazy(...)  → { $$typeof: REACT_LAZY_TYPE,        _payload, _init }
   createContext → { $$typeof: REACT_CONTEXT_TYPE,  Provider, Consumer }
   ctx.Consumer  → { $$typeof: REACT_CONSUMER_TYPE, _context }
   Fragment/Profiler/StrictMode/Suspense/... → 심볼 그 자체 (래퍼 아님)
```

핵심은 (C)의 래퍼들이다. `<Memoized />`라고 쓰면 `memo(Component)`가 만든 객체 (C)가 엘리먼트 (A)의 `type` 필드에 들어간다. 따라서 "이 엘리먼트가 memo인가?"를 알려면 `element.$$typeof`(= 엘리먼트라는 사실)를 확인한 뒤, 한 겹 더 들어가 `element.type.$$typeof`(= memo라는 사실)를 봐야 한다. (C)의 객체 모양은 각각 `packages/react/src/ReactMemo.js`·`ReactForwardRef.js`·`ReactLazy.js`·`ReactContext.js`가 만든다.

반면 `Fragment`·`Suspense` 같은 것들은 래퍼 객체가 아니라 **심볼 상수 그 자체**가 `element.type`에 들어간다. 그래서 2단계 디스패치는 "type이 심볼이냐(직접 비교), 아니면 객체냐($$typeof를 또 본다)"로 갈린다.

`ReactIs.js` 상단은 이 심볼들을 `shared/ReactSymbols`에서 가져오고, 일부는 그대로 공개 상수로 재노출한다.

```js
export const ContextConsumer: symbol = REACT_CONSUMER_TYPE;
export const ContextProvider: symbol = REACT_CONTEXT_TYPE;
export const Element = REACT_ELEMENT_TYPE;
export const ForwardRef = REACT_FORWARD_REF_TYPE;
export const Fragment = REACT_FRAGMENT_TYPE;
export const Lazy = REACT_LAZY_TYPE;
export const Memo = REACT_MEMO_TYPE;
export const Portal = REACT_PORTAL_TYPE;
...
```

이 상수들은 `typeOf`의 **반환값과 직접 비교**하라고 노출된 것이다. `typeOf(node) === ReactIs.Memo` 같은 식으로. is\* 패밀리가 내부에서 바로 이 비교를 한다.

## 동작 흐름 — typeOf의 2단계 switch 디스패치

`typeOf` 본체는 중첩된 switch 세 개다. 위 (A)/(B)/(C) 모양을 그대로 따라 내려간다.

```
typeOf(object)
  │
  ├─ object가 object 아니거나 null?  ── yes ─▶ return undefined
  │                                            (문자열·숫자·심볼은 여기서 탈락)
  ▼
[1단계]  switch (object.$$typeof)
  │
  ├─ REACT_PORTAL_TYPE ───────────────────────▶ return $$typeof  (= Portal)  [B]
  │
  └─ REACT_ELEMENT_TYPE                                                       [A]
        │  const type = object.type
        ▼
     [2단계]  switch (type)        ← type을 "심볼 상수"와 직접 비교
        │
        ├─ REACT_FRAGMENT_TYPE
        ├─ REACT_PROFILER_TYPE
        ├─ REACT_STRICT_MODE_TYPE
        ├─ REACT_SUSPENSE_TYPE
        ├─ REACT_SUSPENSE_LIST_TYPE
        ├─ REACT_VIEW_TRANSITION_TYPE ─────────▶ return type  (그 심볼 자체)
        │
        └─ default: type이 심볼이 아니다 → 래퍼 객체일 수 있다             [C]
              │  const $$typeofType = type && type.$$typeof
              ▼
           [3단계]  switch (type.$$typeof)   ← 한 겹 더 벗긴다
              │
              ├─ REACT_CONTEXT_TYPE
              ├─ REACT_FORWARD_REF_TYPE
              ├─ REACT_LAZY_TYPE
              ├─ REACT_MEMO_TYPE ─────────────▶ return $$typeofType
              ├─ REACT_CONSUMER_TYPE ─────────▶ return $$typeofType
              │
              └─ default ─────────────────────▶ return $$typeof (= Element)
                    (type이 평범한 함수/문자열/클래스인 보통 엘리먼트)
```

세 단계의 의미가 다르다는 점이 이 흐름의 핵심이다.

- **1단계 (`object.$$typeof`)**: "이게 React가 만든 노드이긴 한가?" 엘리먼트와 Portal만 통과한다. Portal은 더 벗길 게 없어 여기서 바로 끝난다.
- **2단계 (`object.type` 직접 비교)**: 엘리먼트의 타입이 **심볼 상수**(Fragment 등)인가? 이들은 래퍼 객체가 아니라 심볼 그 자체가 type에 들어가므로 `===`로 곧장 맞춘다.
- **3단계 (`object.type.$$typeof`)**: 2단계에서 안 걸렸으면 type이 객체일 수 있다. 그 객체의 브랜드를 보고 memo·forwardRef·lazy·context·consumer를 구분한다. 여기서도 안 걸리면 type은 평범한 함수/문자열 컴포넌트이므로 "그냥 엘리먼트"(`Element`)로 본다.

### 실제 본문 — 1·2단계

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
```

맨 앞 가드 `typeof object === 'object' && object !== null`이 문자열·숫자·심볼·`null`·`undefined`를 전부 떨군다(테스트에서 `typeOf('abc')`·`typeOf(123)`·`typeOf(null)`이 모두 `undefined`인 이유). 통과하면 `object.$$typeof`로 1단계 분기. 엘리먼트면 `type`을 꺼내 2단계에서 심볼 상수들과 직접 비교하고, 맞으면 **그 심볼을 그대로 반환**한다. `typeOf(<React.Fragment />)`가 `ReactIs.Fragment`(= `REACT_FRAGMENT_TYPE`)인 까닭이다.

### 실제 본문 — 3단계와 Portal

```js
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

`type && type.$$typeof` — `&&`로 type이 `null`/문자열일 때의 접근 오류를 막는다(문자열에 `.​$$typeof`는 `undefined`라 default로 떨어진다). context·forwardRef·lazy·memo·consumer는 자기 브랜드(`$$typeofType`)를 반환한다. 따라서 `typeOf(<Memoized />)`는 `element.type`이 memo 객체이고 그 `$$typeof`가 `REACT_MEMO_TYPE`이므로 `ReactIs.Memo`가 나온다.

**default가 `$$typeofType`이 아니라 `$$typeof`(바깥 변수 = `REACT_ELEMENT_TYPE`)를 반환하는 점**에 주목하자. type이 평범한 함수/클래스/`'div'` 같은 문자열이면 특별한 브랜드가 없으니, "이건 그냥 보통 엘리먼트"라는 의미로 `Element`를 돌려준다(`typeOf(<div />) === ReactIs.Element`). 그리고 1단계의 `REACT_PORTAL_TYPE` case는 중첩 switch 바깥에 있어, Portal은 2·3단계를 거치지 않고 곧장 `Portal`을 반환한다.

`REACT_CONSUMER_TYPE` case가 위 네 개와 같은 `return $$typeofType`인데도 `// Fall through` 주석과 함께 별도 case로 떨어져 있는 것은, 값이 달라서가 아니라 Consumer를 의미상 구분해 두려는 의도다 — 동작은 동일하다.

## 핵심 함수

### `typeOf` — 단일 판별 엔진

위에서 본 그대로다. 모든 is\* 패밀리가 이 함수 하나에 위임하므로, **판별 로직의 단일 출처**다. 새로운 React 타입(예: 과거의 `view_transition`)이 추가될 때 여기 case 하나만 늘리면 모든 is\* 검사기가 자동으로 따라온다.

### is\* 패밀리 — typeOf 위의 얇은 술어

대부분의 is\* 함수는 `typeOf(object) === <상수>` 한 줄이다.

```js
export function isForwardRef(object: any): boolean {
  return typeOf(object) === REACT_FORWARD_REF_TYPE;
}
export function isFragment(object: any): boolean {
  return typeOf(object) === REACT_FRAGMENT_TYPE;
}
export function isMemo(object: any): boolean {
  return typeOf(object) === REACT_MEMO_TYPE;
}
export function isPortal(object: any): boolean {
  return typeOf(object) === REACT_PORTAL_TYPE;
}
export function isLazy(object: any): boolean {
  return typeOf(object) === REACT_LAZY_TYPE;
}
```

`isProfiler`·`isStrictMode`·`isSuspense`·`isSuspenseList`·`isContextConsumer`·`isContextProvider`도 전부 같은 형태다. 즉 **검사기 자체엔 로직이 없다** — `typeOf`가 모든 일을 하고, is\* 는 "어느 상수와 비교할지"만 고정한다. 그래서 이들은 모두 엘리먼트/Portal을 입력으로 받는다는 같은 호출 규약을 공유한다. 예컨대 `isMemo(<Memoized />)`는 `true`지만, **memo로 감싸지 않은 `isMemo(<Component />)`는 `false`**이고, JSX로 감싸지 않은 날(raw) memo 객체를 넣어도 1단계에서 `$$typeof`가 `REACT_ELEMENT_TYPE`이 아니라 `REACT_MEMO_TYPE`이라 매칭 case가 없어 `undefined`로 떨어진다 — is\* 는 "엘리먼트의 타입이 무엇인가"를 묻는 도구다.

### `isElement` — typeOf를 쓰지 않는 유일한 예외

```js
export function isElement(object: any): boolean {
  return (
    typeof object === 'object' &&
    object !== null &&
    object.$$typeof === REACT_ELEMENT_TYPE
  );
}
```

`isElement`만 `typeOf`를 거치지 않고 `$$typeof`를 직접 본다. 이유는 의미가 다르기 때문이다. `typeOf(<div/>)`도 `Element`를 반환하지만, `typeOf`로 "엘리먼트인가"를 물으면 `typeOf(x) === Element`로 비교해야 하는데 — 이는 Fragment·memo 엘리먼트를 **제외**해 버린다(그것들은 `Fragment`·`Memo`를 반환하므로). `isElement`가 묻는 것은 "타입이 무엇이든 **React 엘리먼트라는 형태**인가"이므로, 1단계 브랜드(`$$typeof === REACT_ELEMENT_TYPE`)만 보는 게 정확하다. 그래서 별도 구현이다.

### `isValidElementType` — 다른 질문에 답하는 함수

같은 파일에 있지만 `isValidElementType`은 결이 다르다. `typeOf`가 "**이미 만들어진 노드**의 정체"를 묻는다면, 이것은 "이 값을 `createElement`의 **타입 인자로 넘겨도 되는가**"를 묻는다.

```js
export function isValidElementType(type: mixed): boolean {
  if (typeof type === 'string' || typeof type === 'function') {
    return true;
  }
  ...
  if (typeof type === 'object' && type !== null) {
    if (
      type.$$typeof === REACT_LAZY_TYPE ||
      type.$$typeof === REACT_MEMO_TYPE ||
      ...
      type.$$typeof === REACT_CLIENT_REFERENCE ||
      type.getModuleId !== undefined
    ) {
      return true;
    }
  }
  return false;
}
```

그래서 입력이 다르다 — `typeOf`는 엘리먼트(`<Foo/>`)를 받지만 `isValidElementType`은 **타입 그 자체**(`'div'`, 함수 컴포넌트, memo 객체)를 받는다. 문자열·함수를 곧장 통과시키고(호스트 태그·함수형 컴포넌트), Flight의 클라이언트 참조(`REACT_CLIENT_REFERENCE`)나 `getModuleId`를 가진 모듈 참조까지 폭넓게 허용하는 것도 이 "관문" 성격 때문이다. 이 함수의 feature flag 분기와 Flight 연계는 [01장](README.md)에서 다룬다.

## 설계 포인트 / 확장점

- **단일 디스패치, 다수 술어.** 판별 로직은 `typeOf` 하나에만 있고 is\* 는 비교 한 줄짜리 껍데기다. 새 타입 추가 시 수정점이 `typeOf`의 case 하나로 국소화된다(단일 출처).
- **브랜드 위치가 디스패치 단계를 정한다.** Portal은 1단계, Fragment류 심볼은 2단계, memo·forwardRef·lazy·context는 3단계에서 잡힌다. 이는 우연이 아니라 "심볼이 엘리먼트에 직접 박혔나 / 래퍼 객체에 박혔나"라는 데이터 모양의 차이를 그대로 반영한 것이다.
- **`isElement`만 예외인 이유.** "형태가 엘리먼트인가"와 "타입이 무엇인가"는 다른 질문이다. 전자는 1단계 브랜드만, 후자는 끝까지 벗긴 정체를 본다.
- **feature flag로 갈리는 타입.** `REACT_VIEW_TRANSITION_TYPE`은 `typeOf`의 2단계 case에 들어 있지만, 그 엘리먼트를 만드는 쪽(`enableViewTransition`)이 꺼져 있으면 애초에 생성되지 않는다. `isValidElementType`은 `enableScopeAPI`·`enableTransitionTracing`·`enableLegacyHidden`·`enableViewTransition` 플래그를 직접 조건에 넣어, 비활성 타입을 유효 타입에서 제외한다. 플래그 정의는 `shared/ReactFeatureFlags.js`.
- **fork 아님.** `ReactIs.js`는 환경별 fork가 없는 단일 구현이다. 분기는 위 런타임 feature flag(`if (enableViewTransition && ...)`)뿐, 파일 교체식 fork(`*.www.js` 등)는 없다. devtools 쪽에는 별도의 심볼 사본(`react-devtools-shared/src/backend/ReactSymbols`)이 있다는 점만 `ReactSymbols.js` 상단 주석이 일러둔다.

## 정리

`typeOf`는 임의의 값을 받아 React 노드의 정체를 돌려주는 **단일 판별 엔진**이다. `object.$$typeof`로 엘리먼트/Portal을 가르고(1단계), 엘리먼트면 `object.type`을 심볼 상수와 직접 비교해 Fragment·Suspense류를 잡고(2단계), 거기서 안 걸리면 `object.type.$$typeof`를 한 겹 더 벗겨 memo·forwardRef·lazy·context·consumer를 구분한다(3단계). 어디서도 안 걸린 보통 엘리먼트는 `Element`, 입력이 React 노드가 아니면 `undefined`다. is\* 패밀리는 이 `typeOf` 위에 `=== 상수` 비교만 얹은 얇은 술어들이라 로직 중복이 없고, `isElement`만은 "형태가 엘리먼트인가"라는 다른 질문이라 1단계 브랜드를 직접 본다. 같은 파일의 `isValidElementType`은 "정체"가 아니라 "타입 인자 적격성"을 묻는 별개의 관문 함수다.
