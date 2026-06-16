# 03. Hooks 디스패처와 Context — 빈 껍데기 호출자

> React 19.3.0 (main 브랜치) 기준 · 핵심 소스: `packages/react/src/ReactHooks.js`, `packages/react/src/ReactContext.js`, `packages/react/src/ReactCreateRef.js`

## 무엇을 / 왜

`react` 패키지에서 `useState`를 import해 쓰면, 우리는 자연스럽게 "상태 관리 로직이 `react` 안에 있다"고 생각한다. 그러나 **틀렸다.** `react` 패키지의 `useState`에는 상태도, 클로저도, 이전 값을 기억하는 어떤 자료구조도 없다. 실제 상태 로직은 전부 `react-reconciler`(렌더러가 끌어쓰는 재조정 엔진)에 있다.

그렇다면 `react`의 훅들은 무엇인가? **요청을 그대로 전달하는 얇은 호출자(thin caller)**다. 이 챕터는 그 위임 구조를 본다. 핵심 질문 세 가지다.

1. `useState`·`useEffect`·`use`가 어떻게 "실제 구현이 없는 채로" 동작하는가? → `resolveDispatcher()`가 런타임에 reconciler가 꽂아둔 구현을 꺼내 쓴다.
2. 그 유명한 `Invalid hook call` 경고는 정확히 어디서, 왜 나오는가? → 디스패처 슬롯이 비어 있을(또는 "컴포넌트 밖" 디스패처일) 때.
3. `createContext`는 무엇을 만들길래 reconciler가 그걸 읽어 값을 흘려보낼 수 있는가? → `Provider`/`Consumer` 순환 객체와 `_currentValue` 슬롯을 미리 깔아 둔다.

즉 이 챕터의 주제는 한 문장으로 "**`react`는 인터페이스만 제공하고 구현은 reconciler가 주입한다**"는 의존성 역전(dependency inversion) 구조다.

## 핵심 모듈 / 구조

이 그림이 챕터 전체를 압축한다. `react` 패키지는 가운데 공유 객체(`ReactSharedInternals`)의 슬롯 `H`·`A`를 **읽기만** 하고, 그 슬롯을 **채우는** 쪽은 reconciler다.

```
   ┌───────────────────────── react 패키지 (구현 없음) ─────────────────────────┐
   │                                                                             │
   │   ReactHooks.js          ReactContext.js        ReactCreateRef.js           │
   │   ├ useState()           createContext()        createRef()                 │
   │   ├ useEffect()            └ Provider/Consumer     └ {current:null}          │
   │   ├ use(), useContext()      순환 객체 + _currentValue                       │
   │   ├ ...전부 동일 패턴                                                        │
   │   │   resolveDispatcher().useXxx(...)                                        │
   │   └ getCacheForType() → A 슬롯                                              │
   └──────────────────┬─────────────────────────────────────┬───────────────────┘
                      │ 읽기 (resolveDispatcher / getCacheForType)
                      ▼
       ┌──────────────────────────────────────────┐
       │  ReactSharedInternals  (shared, 단 하나)   │
       │   H : null | Dispatcher        ← Hooks     │
       │   A : null | AsyncDispatcher   ← Cache     │
       │   T, S, G ...                              │
       └──────────────────┬───────────────────────┘
                          ▲ 쓰기 (렌더 시작 시 주입, 종료 시 원복)
   ┌──────────────────────┴──────────────────────────────────────────┐
   │  react-reconciler (실제 구현)                                     │
   │   renderWithHooks()  →  H = HooksDispatcherOnMount / OnUpdate     │
   │   pushDispatcher()   →  H = ContextOnlyDispatcher (컴포넌트 밖)   │
   │   pushAsyncDispatcher() → A = DefaultAsyncDispatcher             │
   └──────────────────────────────────────────────────────────────────┘
```

세 파일의 책임은 이렇게 갈린다.

- **`ReactHooks.js`** — 모든 훅의 공개 진입점. 각 훅은 `resolveDispatcher()`로 `H` 슬롯을 꺼내 그 메서드를 호출할 뿐이다. 더해 일부 훅에 dev 전용 인자 검증(콜백 누락 경고 등)이 붙는다.
- **`ReactContext.js`** — `createContext`. reconciler가 렌더 중에 읽고 쓸 수 있도록 `$$typeof`·`_currentValue`·`Provider`·`Consumer`가 미리 박힌 **자료 객체**를 만든다(로직 없음, 형태만).
- **`ReactCreateRef.js`** — `createRef`. `{current: null}` 하나를 만든다. 가장 작은 파일이지만 "ref가 그냥 mutable 박스"라는 사실을 보여준다.

`ReactSharedInternals`는 `react` 안의 `ReactSharedInternalsClient.js`에 실체가 있고, `shared/ReactSharedInternals.js`가 그것을 `React.__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE`로 재노출한다. 이름이 곧 경고다 — 내부 전용이고 업그레이드 호환을 보장하지 않는다.

## 동작 흐름 — `useState()` 한 번이 reconciler까지 닿는 길

대표 시나리오: 함수 컴포넌트가 렌더되는 중에 `useState(0)`을 호출했다.

```
 (렌더 시작 전)
   react-reconciler: renderWithHooks(component)
        │  ReactSharedInternals.H = HooksDispatcherOnMount  (또는 OnUpdate)
        ▼
 컴포넌트 함수 본문 실행 중 …  useState(0) 호출
        │
        ▼  [react/src/ReactHooks.js]
 useState(0)
        │  const dispatcher = resolveDispatcher();   ── H 슬롯을 꺼낸다
        │       └ H === null?  →  (DEV) console.error('Invalid hook call …')
        │                          (PROD) 그대로 진행 → 다음 줄에서 터짐
        ▼
 dispatcher.useState(0)        ── 실제 구현으로 위임 (react엔 코드 없음)
        ▼  [react-reconciler/src/ReactFiberHooks.js]
 HooksDispatcherOnMount.useState
        │  mountState → Hook 노드 생성, 현재 Fiber.memoizedState 체인에 연결
        ▼
 [state, dispatch] 반환  ◀── 호출자 컴포넌트로 그대로 돌아감
        │
        ▼ (컴포넌트 렌더 종료)
   finishRenderingHooks: ReactSharedInternals.H = ContextOnlyDispatcher
        (렌더 밖에서 훅을 부르면 이 디스패처가 throw 하도록 원복)
```

핵심은 **`react` 패키지의 `useState`는 "꺼내서 부른다" 두 줄이 전부**라는 것이다. 상태가 어느 Fiber의 어느 슬롯에 저장되는지, mount인지 update인지는 전부 화살표 아래쪽(reconciler)에서 결정된다. `react`는 그 사실을 모른다.

## 핵심 함수

### `resolveDispatcher()` — 슬롯을 꺼내는 단 하나의 길

`ReactHooks.js`의 모든 훅이 이 함수를 통과한다. 실파일에서 그대로 옮긴다.

```js
function resolveDispatcher() {
  const dispatcher = ReactSharedInternals.H;
  if (__DEV__) {
    if (dispatcher === null) {
      console.error(
        'Invalid hook call. Hooks can only be called inside of the body of a function component. This could happen for' +
          ' one of the following reasons:\n' +
          ...
      );
    }
  }
  // Will result in a null access error if accessed outside render phase. We
  // intentionally don't throw our own error because this is in a hot path.
  // Also helps ensure this is inlined.
  return dispatcher as any as Dispatcher;
}
```

세 가지를 짚는다.

- **`H` 슬롯 한 줄을 읽는 게 전부다.** 디스패처는 렌더 중에만 채워지므로, 렌더 밖에서 훅을 부르면 `H`는 `null`이거나(아무 렌더러도 안 붙음) `ContextOnlyDispatcher`다.
- **DEV에서만 친절히 경고한다.** `dispatcher === null`이면 `console.error`로 "Invalid hook call …"을 출력한다. 이유 세 가지(React/렌더러 버전 불일치, 훅 규칙 위반, React 사본이 둘)도 같이 안내한다.
- **자기 에러를 던지지 않는다.** 주석이 분명히 한다 — 이건 hot path라 일부러 throw하지 않는다. PROD에서 `H`가 `null`이면 경고도 없이 다음 줄 `dispatcher.useState(...)`에서 `null`을 역참조해 자연스러운 `TypeError`가 난다. 또 throw를 안 해야 이 함수가 인라인되기 좋다.

> **두 가지 "Invalid hook call"을 구분하자.** (1) `H === null`은 *어떤 렌더러도 디스패처를 붙인 적이 없다*는 뜻 — isomorphic `react` 패키지는 기본 디스패처를 동봉하지 않기 때문이다(`pushDispatcher` 주석 참고). 이때는 위의 `console.error` 경로다. (2) `H`가 `ContextOnlyDispatcher`로 채워져 있는데 훅을 부르면 — 즉 렌더 경계 밖이지만 렌더러는 붙어 있는 경우 — reconciler의 `throwInvalidHookError`가 **실제로 `throw`**한다. 메시지 문구는 똑같지만 한쪽은 경고, 한쪽은 예외다. 이 분기를 채우는 쪽 코드는 [react-reconciler 챕터](../react-reconciler/README.md)에서 깊게 다룬다.

### 위임 훅들 — 전부 같은 두 줄

`useState`를 보면 패턴이 끝난다.

```js
export function useState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  const dispatcher = resolveDispatcher();
  return dispatcher.useState(initialState);
}
```

`useReducer`·`useRef`·`useCallback`·`useMemo`·`useTransition`·`useDeferredValue`·`useId`·`useSyncExternalStore`·`use`·`useActionState`·`useOptimistic` … 전부 토씨만 다르고 구조는 같다. "디스패처 꺼내고, 같은 이름의 메서드에 인자를 그대로 넘긴다." 그래서 이 파일에는 훅이 20개 넘게 있어도 **상태를 들고 있는 변수가 하나도 없다.**

일부 훅은 위임 앞에 dev 전용 검증을 덧댄다. 예를 들어 `useEffect`는 콜백 누락을 잡는다.

```js
export function useEffect(
  create: () => (() => void) | void,
  deps: Array<mixed> | void | null,
): void {
  if (__DEV__) {
    if (create == null) {
      console.warn(
        'React Hook useEffect requires an effect callback. Did you forget to pass a callback to the hook?',
      );
    }
  }
  const dispatcher = resolveDispatcher();
  return dispatcher.useEffect(create, deps);
}
```

`useInsertionEffect`·`useLayoutEffect`도 같은 콜백 검사를 가진다. `useDebugValue`는 한 발 더 나가서 **PROD에서는 디스패처를 아예 부르지 않는다** — `if (__DEV__)` 블록 안에서만 위임하므로, 프로덕션 번들에서 `useDebugValue`는 사실상 빈 함수다(개발 도구 표시용이라 런타임 비용을 0으로 만든다).

`useContext`도 위임형이지만 dev 검증이 흥미롭다.

```js
export function useContext<T>(Context: ReactContext<T>): T {
  const dispatcher = resolveDispatcher();
  if (__DEV__) {
    if (Context.$$typeof === REACT_CONSUMER_TYPE) {
      console.error(
        'Calling useContext(Context.Consumer) is not supported and will cause bugs. ...',
      );
    }
  }
  return dispatcher.useContext(Context);
}
```

`useContext(MyContext.Consumer)`처럼 Consumer 객체를 잘못 넘기면 잡아낸다. 여기서 검사하는 `$$typeof === REACT_CONSUMER_TYPE`는 바로 다음 절 `createContext`가 만들어 둔 표식이다 — 두 파일이 같은 심볼로 연결된다.

### `getCacheForType()` — H가 아니라 A 슬롯을 본다

같은 `ReactHooks.js`에 있지만 이 함수만 디스패처가 다르다.

```js
export function getCacheForType<T>(resourceType: () => T): T {
  const dispatcher = ReactSharedInternals.A;
  if (!dispatcher) {
    // If there is no dispatcher, then we treat this as not being cached.
    return resourceType();
  }
  return dispatcher.getCacheForType(resourceType);
}
```

- **`A` 슬롯(AsyncDispatcher)**을 읽는다. 훅 디스패처(`H`)와 별개의 슬롯이다. `H`는 "지금 함수 컴포넌트 렌더 중인가"를, `A`는 "지금 캐시를 가진 렌더 컨텍스트 안인가"를 가리킨다. 그래서 `resolveDispatcher`를 거치지 않고 `A`를 직접 본다.
- **`A`가 비어 있으면 캐싱을 포기한다.** 디스패처가 없으면(서버 컴포넌트/캐시 경계 밖) `resourceType()`을 그냥 호출해 매번 새로 만든다 — "캐시 미스로 취급"하는 안전한 폴백이다. 훅처럼 throw하지 않는다.
- 이 함수는 `react` 진입점에서 `unstable_getCacheForType`이라는 이름으로 노출된다. `A` 슬롯을 채우는 `DefaultAsyncDispatcher`는 reconciler의 `pushAsyncDispatcher()`가 렌더 시작 시 주입한다.

### `createContext()` — reconciler가 읽을 자료를 미리 깐다

`ReactContext.js` 전체가 하나의 객체 리터럴을 만든다. 로직이 아니라 **형태**를 만드는 함수다.

```js
export function createContext<T>(defaultValue: T): ReactContext<T> {
  const context: ReactContext<T> = {
    $$typeof: REACT_CONTEXT_TYPE,
    _currentValue: defaultValue,
    _currentValue2: defaultValue,
    _threadCount: 0,
    // These are circular
    Provider: null as any,
    Consumer: null as any,
  };

  context.Provider = context;
  context.Consumer = {
    $$typeof: REACT_CONSUMER_TYPE,
    _context: context,
  };
  ...
  return context;
}
```

만들어진 객체의 각 슬롯이 무엇을 위한 자리인지가 핵심이다.

- **`$$typeof: REACT_CONTEXT_TYPE`** — JSX/reconciler가 "이건 context다"라고 식별하는 태그. `<MyContext.Provider>`를 렌더할 때 이 심볼을 보고 context 경로로 분기한다.
- **`_currentValue` / `_currentValue2`** — 현재 흐르고 있는 context 값을 담는 **가변 슬롯**. reconciler가 Provider를 만나면 여기에 값을 밀어 넣었다가(push) Provider를 빠져나오면 되돌린다(pop). 슬롯이 둘인 이유는 주석이 설명한다 — 동시에 도는 렌더러가 둘일 수 있어서다(예: React Native가 primary, Fabric이 secondary / React DOM이 primary, React ART가 secondary). primary 렌더러는 `_currentValue`를, secondary는 `_currentValue2`를 써서 서로의 값을 밟지 않는다.
- **`_threadCount`** — 한 렌더러 안에서 이 context를 동시에 쓰는 렌더 수(예: 병렬 서버 렌더링)를 추적하는 카운터.
- **`Provider`와 `Consumer`의 순환 구조** — 여기가 재미있다. `context.Provider = context` 즉 **Provider가 context 자기 자신**이다. 그래서 `<MyContext.Provider>`의 `type`은 곧 context 객체이고, reconciler는 그 `type._currentValue`로 바로 값을 다룬다. 반면 `Consumer`는 별도 객체 `{$$typeof: REACT_CONSUMER_TYPE, _context: context}`로, `_context`로 원본 context를 거꾸로 가리킨다. 두 방향이 서로를 참조해 순환(circular)이 된다.

```
   createContext(defaultValue)
            │
            ▼
   ┌────────────────────────────────┐
   │ context                         │◀────────────┐
   │  $$typeof = REACT_CONTEXT_TYPE  │             │ Provider === self
   │  _currentValue  = defaultValue  │─────────────┘
   │  _currentValue2 = defaultValue  │
   │  _threadCount = 0               │
   │  Provider ───────────────────────▶ (자기 자신)
   │  Consumer ─────┐                │
   └────────────────┼────────────────┘
                    ▼
          ┌──────────────────────────┐
          │ Consumer                  │
          │  $$typeof =               │
          │     REACT_CONSUMER_TYPE   │
          │  _context ────────────────▶ (위 context)
          └──────────────────────────┘
```

`createContext`에 상태 변경 로직은 없다. **자료 구조만 깔아 두고, 그 위에서 push/pop하며 값을 흘려보내는 일은 전적으로 reconciler의 몫**이다. context 값이 실제로 어떻게 전파·구독되는지는 reconciler 쪽 `readContext`/`propagateContextChange`가 담당하므로 [react-reconciler 챕터](../react-reconciler/README.md)로 넘긴다. 이 챕터의 초점은 "react가 무엇을 *준비*하는가"까지다.

### `createRef()` — 가장 작은 증거

`ReactCreateRef.js`는 이 챕터의 주제를 한 줄로 요약한다.

```js
// an immutable object with a single mutable value
export function createRef(): RefObject {
  const refObject = {
    current: null,
  };
  if (__DEV__) {
    Object.seal(refObject);
  }
  return refObject;
}
```

ref는 마법이 아니라 **`current` 한 칸짜리 가변 박스**다. `react`가 하는 일은 그 박스를 만들어 주는 것뿐이고, 거기에 DOM 노드나 인스턴스를 꽂아 넣는 일(커밋 단계)은 reconciler가 한다. DEV에서 `Object.seal`로 봉인하는 건 사용자가 실수로 `current` 외의 키를 추가하지 못하게 막는 안전장치다(주석 "an immutable object with a single mutable value" — 객체 형태는 불변, 값 `current`만 가변).

## 설계 포인트 / 확장점

- **의존성 역전이 멀티 렌더러를 가능케 한다.** `react`가 구현을 들고 있지 않기 때문에, 같은 `useState`가 react-dom·react-native·react-test-renderer·react-art에서 전부 동작한다. 각 렌더러가 자기 `react-reconciler` 인스턴스로 `H` 슬롯을 채우면, `react`의 훅은 그게 누구든 그대로 위임한다. 호스트별 차이는 reconciler가 `react-reconciler/src/forks/ReactFiberConfig.*.js`로 흡수한다(스타일 가이드 §7의 host config 경계).
- **슬롯 교체가 곧 "훅 규칙" 집행 메커니즘이다.** reconciler는 렌더 시작 시 `H = HooksDispatcherOnMount/OnUpdate`, 렌더 종료 시 `H = ContextOnlyDispatcher`로 바꾼다. 후자는 모든 훅 메서드가 `throwInvalidHookError`로 채워진 디스패처라, 컴포넌트 본문 밖에서 훅을 부르면 던진다. mount/update 디스패처가 별도인 덕에, 첫 렌더는 `mountState`(슬롯 생성)로, 이후 렌더는 `updateState`(슬롯 읽기)로 라우팅된다 — `react`는 이 구분을 전혀 몰라도 된다.
- **DEV/PROD 갈림은 `__DEV__` 컴파일 분기다(fork 아님).** `resolveDispatcher`의 경고, `useEffect`의 콜백 검사, `useDebugValue`의 전체 동작, `createContext`의 `_currentRenderer` 필드는 전부 `if (__DEV__)` 안에 있다. 빌드 시 dead-code로 제거돼 프로덕션엔 남지 않는다. 이건 파일을 통째로 바꾸는 fork가 아니라 한 파일 안의 런타임/컴파일 분기다.
- **`H`와 `A`는 다른 축이다.** 훅(`H`)은 "함수 컴포넌트 렌더 중"을, 캐시(`A`)는 "캐시를 가진 비동기 렌더 컨텍스트"를 가리킨다. `getCacheForType`만 `A`를 보고, 비면 throw 대신 폴백(직접 호출)한다는 점이 훅과의 핵심 차이다. `ReactSharedInternals`에는 이 밖에도 `T`(Transition)·`S`·`G` 슬롯이 있어, 같은 "슬롯 주입" 패턴이 트랜지션·제스처에도 쓰인다.
- **확장점: 디스패처를 갈아끼우면 같은 훅이 다른 환경에서 동작한다.** 서버 컴포넌트(Flight), `react-debug-tools`의 훅 검사, `act()` 테스트 유틸이 모두 이 슬롯 메커니즘 위에 얹힌다. `react`의 훅 코드를 한 줄도 안 고치고 디스패처만 교체해 동작을 바꾸는 것이 이 설계가 노린 확장성이다.

## 정리

`react` 패키지의 훅·context·ref는 **구현이 아니라 인터페이스**다. 모든 훅은 `resolveDispatcher()`로 `ReactSharedInternals.H` 슬롯을 꺼내 같은 이름의 메서드에 인자를 그대로 넘기는 두 줄짜리 위임자이고, 실제 상태/효과 로직은 reconciler가 렌더 시작 시 그 슬롯에 꽂아 둔 디스패처에 있다. `H === null`이면 DEV에선 "Invalid hook call" 경고를, PROD에선 hot-path 최적화를 위해 자연스러운 null 역참조 에러를 낸다. `getCacheForType`만 예외적으로 `A` 슬롯을 보고 비면 폴백한다. `createContext`는 `$$typeof`·`_currentValue`·자기참조 `Provider`·역참조 `Consumer`로 이루어진 순환 자료 객체를 깔아 reconciler가 값을 push/pop할 자리를 마련하고, `createRef`는 `{current:null}` 박스 하나를 만든다. 한마디로 이 챕터의 파일들은 "**무대를 세팅하고, 연기는 reconciler가 한다**".
