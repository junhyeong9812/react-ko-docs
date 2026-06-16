# 01. 가짜 디스패처로 컴포넌트를 한 번 실행해 Hook 로그 모으기

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-debug-tools`

## 무엇을 / 왜

React DevTools에서 컴포넌트를 선택하면 오른쪽 패널에 `State`, `Effect`, `Context`, 그리고 커스텀 훅 트리가 보인다. 이 데이터를 만들어 내는 게 `react-debug-tools` 패키지다. 문제는 단순하지 않다. **이미 렌더링이 끝난 컴포넌트에서, 그 컴포넌트가 어떤 Hook을 어떤 순서로, 어떤 값으로 호출했는지를 사후에 알아내야 한다.** React는 이런 메타데이터를 따로 저장하지 않는다 — Fiber의 `memoizedState`에 Hook들이 연결 리스트로 남아 있을 뿐, "이게 `useState`였는지 `useReducer`였는지"는 기록되지 않는다.

`react-debug-tools`의 해법은 과감하다. **컴포넌트 함수를 한 번 더 실행한다.** 단, 진짜 React Dispatcher 대신 부수효과가 전혀 없는 "가짜 Dispatcher"를 끼워 넣어서. 이 가짜 Dispatcher의 각 Hook 구현은 상태를 만들지도, effect를 등록하지도 않는다. 그저 **호출됐다는 사실과 값을 평평한 배열(`hookLog`)에 기록**하고, 값은 원래 Fiber의 `memoizedState`에서 읽어 온다.

이 챕터는 그 "실행과 수집" 절반을 다룬다. 즉:

1. 공개 진입점(`inspectHooks` / `inspectHooksOfFiber`)이 어떻게 가짜 Dispatcher를 설치하고 렌더 함수를 동기 호출하는가.
2. 각 primitive hook(`useState`·`useReducer`·`use`·`useContext`…)이 어떻게 `nextHook`으로 Fiber의 `memoizedState`를 따라가며 값만 읽고 부수효과는 무력화하는가.
3. `currentFiber` / `currentHook` / context 의존성 같은 모듈 전역 상태가 어떻게 설정·복원되는가.
4. 미지원 Hook 차단과 Suspense/`use` 예외 처리.

수집된 평평한 `hookLog`를 스택 트레이스로 분석해 **트리로 재구성**하는 나머지 절반(`buildTree`·`parseTrimmedStack`·스택 파싱)은 다음 챕터에서 다룬다.

## 핵심 모듈 / 상태

이 패키지는 단 두 파일이다. `ReactDebugTools.js`는 4개의 함수를 re-export 하는 표지일 뿐이고, 모든 로직은 `ReactDebugHooks.js`에 있다.

```
packages/react-debug-tools/
└── src/
    ├── ReactDebugTools.js     공개 진입점 4개를 그대로 re-export (배럴)
    └── ReactDebugHooks.js  ★ 가짜 Dispatcher + 수집 + 트리 빌드 전부
```

`ReactDebugHooks.js`는 몇 개의 **모듈 전역 변수**로 자기 상태를 들고 있다. 이름만 봐도 역할이 드러난다.

```
┌────────────────────────────────────────────────────────────────────┐
│  hookLog: Array<HookLogEntry>                                        │
│      이번 실행에서 호출된 primitive hook을 순서대로 쌓는 평평한 로그 │
│      (각 항목: primitive 이름·value·new Error()로 잡은 stack·...)    │
│                                                                      │
│  currentFiber:  null | Fiber                                         │
│      지금 검사 중인 Fiber. null이면 "Fiber 없이 함수만 검사" 모드    │
│  currentHook:   null | Hook                                          │
│      memoizedState 연결 리스트에서 다음에 읽을 Hook (커서)           │
│  currentContextDependency: null | ContextDependency                 │
│      context 의존성 리스트의 커서 (useContext가 따라감)              │
│  currentThenableState / currentThenableIndex                        │
│      use(promise)가 참조할, 렌더 때 저장된 thenable 배열과 커서       │
│                                                                      │
│  Dispatcher:       가짜 Hook 구현 23종을 담은 객체                   │
│  DispatcherProxy:  Dispatcher를 Proxy로 감싼 것 (미지원 Hook 차단)   │
│  primitiveStackCache: 각 primitive의 "기준 스택"을 미리 구워둔 캐시   │
└────────────────────────────────────────────────────────────────────┘
```

핵심은 `hookLog`가 **모듈 레벨 단일 배열**이라는 점이다. 가짜 Hook들은 인자 없이 이 전역 배열에 `push` 하고, 진입점 함수가 실행 직후 이 배열을 통째로 꺼내(`readHookLog = hookLog; hookLog = []`) 비운다. 그래서 이 패키지는 한 번에 하나의 컴포넌트만 검사할 수 있는 동기 코드다.

`HookLogEntry`의 모양은 이렇다 (`ReactDebugHooks.js`).

```js
type HookLogEntry = {
  displayName: string | null,
  primitive: string,
  stackError: Error,
  value: mixed,
  debugInfo: ReactDebugInfo | null,
  dispatcherHookName: string,
};
```

- `primitive`: `'State'`, `'Reducer'`, `'Context'`, `'Effect'` 같은 Hook 종류 라벨.
- `value`: 사용자에게 보여 줄 값. **Fiber의 `memoizedState`에서 읽은 실제 값**이다.
- `stackError`: Hook 호출 지점에서 `new Error()`로 잡아 둔 스택. 다음 챕터의 트리 빌드가 이 스택을 파싱해 "어느 커스텀 훅 안에서 호출됐는지"를 복원한다.
- `dispatcherHookName`: 트리 빌드 시 이름 추정에 쓰는 보조 라벨.

## 동작 흐름 — Fiber 하나에서 HooksTree까지

대표 시나리오는 `inspectHooksOfFiber(fiber)`다. DevTools가 선택한 함수 컴포넌트 Fiber를 넘기면, 그 컴포넌트의 Hook 트리가 나온다.

```
 inspectHooksOfFiber(fiber, dispatcher?)
      │  dispatcher ?? ReactSharedInternals  로 보정
      ▼
 inspectHooksOfFiberImpl(fiber, currentDispatcher)
      │
      │ ① tag 검증: FunctionComponent / SimpleMemoComponent / ForwardRef 만 허용
      │ ② getPrimitiveStackCache()   ← 캐시를 먼저 데워 currentHook을 안 까먹게
      │ ③ 전역 커서 세팅:
      │     currentHook   = fiber.memoizedState   (Hook 연결 리스트 머리)
      │     currentFiber  = fiber
      │     currentThenableState = fiber.dependencies._debugThenableState
      │     currentContextDependency = dependencies.firstContext
      │ ④ props 준비 (defaultProps 해소)
      │ ⑤ (구버전 한정) setupContexts() 로 context._currentValue 임시 주입
      ▼
 inspectHooksImpl(type, props, currentDispatcher)   ─ 또는 ForwardRef면 inspectHooksOfForwardRef
      │
      │ previousDispatcher = currentDispatcher.H     ← 진짜 Dispatcher 백업
      │ currentDispatcher.H = DispatcherProxy        ← 가짜로 교체
      │ ancestorStackError = new Error()             ← 루트 기준 스택
      ▼
   renderFunction(props)   ← 컴포넌트를 "그냥 함수처럼" 동기 호출
      │
      │  내부에서 useState() → Dispatcher.useState() 호출
      │     → nextHook() 로 currentHook 한 칸 전진, 값 읽기
      │     → hookLog.push({primitive:'State', value, stackError:new Error(), ...})
      │     → 가짜 setter `() => {}` 반환 (부수효과 0)
      │  ... 컴포넌트의 모든 Hook이 차례로 hookLog에 쌓임 ...
      │
      ├─(정상 종료)──────────────────┐
      └─(throw)─→ handleRenderFunctionError(error)
                    · SuspenseException → 무시 (여기까지 모은 것만)
                    · UnsupportedHookError → 다시 throw
                    · 그 외 → RenderError로 감싸 throw
      ▼ finally
   readHookLog = hookLog; hookLog = []          ← 로그 회수 + 비우기
   currentDispatcher.H = previousDispatcher     ← 진짜 Dispatcher 복원
      ▼
   buildTree(rootStack, readHookLog)   ← 평평한 로그 → 트리 (다음 챕터)
      ▼
   finally(inspectHooksOfFiberImpl):
      currentFiber/currentHook/... 전역 전부 null 리셋
      restoreContexts()  ← 임시로 바꾼 context._currentValue 원복
```

이 그림의 핵심 두 가지를 짚자. 첫째, **`currentDispatcher.H` 한 칸을 가짜로 바꿨다가 `finally`에서 반드시 되돌린다.** 둘째, **`currentHook` 커서가 `fiber.memoizedState`에서 출발**해서, 가짜 Hook들이 호출될 때마다 한 칸씩 전진하며 값을 읽는다. 컴포넌트 안에서 Hook을 호출하는 순서와 `memoizedState` 리스트의 순서가 일치한다는 React의 "Hook 규칙"이 여기서 그대로 활용된다.

## 핵심 함수

### `inspectHooksImpl` — 가짜 Dispatcher 설치와 동기 실행

이 패키지의 심장이다. 진짜 React 렌더처럼 보이지만, 하는 일은 "Dispatcher만 갈아 끼우고 함수를 부른 뒤 로그를 회수"하는 것뿐이다.

```js
function inspectHooksImpl<Props>(
  renderFunction: Props => React$Node,
  props: Props,
  currentDispatcher: CurrentDispatcherRef,
): HooksTree {
  const previousDispatcher = currentDispatcher.H;
  currentDispatcher.H = DispatcherProxy;

  let readHookLog;
  let ancestorStackError;

  try {
    ancestorStackError = new Error();
    renderFunction(props);
  } catch (error) {
    handleRenderFunctionError(error);
  } finally {
    readHookLog = hookLog;
    hookLog = [];
    currentDispatcher.H = previousDispatcher;
  }
  const rootStack =
    ancestorStackError === undefined
      ? ([] as Array<ParsedStackFrame>)
      : ErrorStackParser.parse(ancestorStackError);
  return buildTree(rootStack, readHookLog);
}
```

여기서 `currentDispatcher.H`가 바로 React가 "지금 활성인 Hook Dispatcher"를 보관하는 슬롯이다. `H`는 `shared/ReactSharedInternals`(클라이언트 빌드는 `react/src/ReactSharedInternalsClient.js`)의 필드로, 주석에 `// ReactCurrentDispatcher for Hooks`라고 적혀 있다. 평소엔 reconciler가 mount/update용 진짜 Dispatcher를 여기에 꽂아 두는데, `inspectHooksImpl`은 잠깐 `DispatcherProxy`로 바꿔치기한다. 그러면 `renderFunction` 안에서 호출된 `useState` 등이 모두 이 가짜 구현으로 라우팅된다.

세 가지를 주목하자.

- **`ancestorStackError = new Error()`를 `renderFunction` 호출 직전에 잡는다.** 이게 "루트 호출 스택"이다. 각 Hook의 `stackError`와 비교해 둘이 공유하는 프레임을 찾으면, 그 사이가 사용자 커스텀 훅들이다(다음 챕터의 트리 빌드 입력).
- **`try/catch`로 렌더 에러를 잡아 `handleRenderFunctionError`에 위임한다.** Suspense를 던지든, 사용자 코드가 터지든 여기로 모인다.
- **`finally`에서 무조건 두 가지를 한다.** `hookLog`를 회수하고 비우는 것, 그리고 `currentDispatcher.H`를 원래대로 복원하는 것. 렌더가 던져도 진짜 Dispatcher가 새지 않도록 보장한다.

`previousDispatcher`로 백업·복원하는 구조라, 이 함수는 **현재 React가 렌더 중이든 아니든** 안전하게 끼어들 수 있다.

### `nextHook`과 primitive hook들 — 값만 읽고 부수효과는 죽인다

가짜 Dispatcher의 각 Hook은 같은 패턴을 따른다. `nextHook()`으로 커서를 한 칸 전진시켜 원래 Hook을 얻고, 그 `memoizedState`에서 값을 읽고, `hookLog`에 기록한 뒤, **아무 일도 하지 않는 더미를 반환**한다.

```js
function nextHook(): null | Hook {
  const hook = currentHook;
  if (hook !== null) {
    currentHook = hook.next;
  }
  return hook;
}
```

`currentHook`은 `fiber.memoizedState`(연결 리스트 머리)에서 시작했다. `nextHook`은 현재 Hook을 반환하면서 커서를 `hook.next`로 옮긴다 — 단순한 리스트 순회 커서다. 컴포넌트 함수를 다시 실행하면 Hook들이 같은 순서로 불리므로, 커서가 자연스럽게 정렬된다.

`useState`가 이 패턴의 표준형이다.

```js
function useState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  const hook = nextHook();
  const state: S =
    hook !== null
      ? hook.memoizedState
      : typeof initialState === 'function'
        ? initialState()
        : initialState;
  hookLog.push({
    displayName: null,
    primitive: 'State',
    stackError: new Error(),
    value: state,
    debugInfo: null,
    dispatcherHookName: 'State',
  });
  return [state, (action: BasicStateAction<S>) => {}];
}
```

- **값은 `hook.memoizedState`에서 읽는다.** 즉 화면에 실제로 반영된 그 상태값이다. `hook`이 `null`인 경우(예: 캐시 워밍업처럼 Fiber 없이 도는 경우)에만 `initialState`로 폴백한다.
- **반환하는 setter는 `(action) => {}`** — 빈 함수다. 검사 도중 누가 호출해도 상태가 변하지 않는다. 부수효과 무력화의 정수다.

effect 계열(`useEffect`·`useLayoutEffect`·`useInsertionEffect`)은 더 노골적이다. `nextHook()`으로 커서만 전진시키고, `create` 콜백을 **등록하지 않고 `value`로만 기록**한 뒤 끝낸다.

```js
function useEffect(create, deps): void {
  nextHook();
  hookLog.push({
    displayName: null,
    primitive: 'Effect',
    stackError: new Error(),
    value: create,
    ...
  });
}
```

진짜 `useEffect`라면 effect를 스케줄링하겠지만, 여기선 절대 실행하지 않는다. "검사는 화면을 바꾸지 않는다"는 불변식이다.

복합 Hook은 **내부 Hook 개수만큼 커서를 더 전진**시켜야 정렬이 깨지지 않는다. `useTransition`이 좋은 예다.

```js
function useTransition(): [...] {
  // useTransition() composes multiple hooks internally.
  // Advance the current hook index the same number of times
  // so that subsequent hooks have the right memoized state.
  const stateHook = nextHook();
  nextHook(); // Callback
  const isPending = stateHook !== null ? stateHook.memoizedState : false;
  hookLog.push({ ...primitive: 'Transition', value: isPending... });
  return [isPending, () => {}];
}
```

`useTransition`은 내부적으로 State + Callback 두 Hook을 쓴다. 그래서 `nextHook()`을 두 번 불러야 다음 Hook이 올바른 슬롯을 가리킨다. `useSyncExternalStore`(Store + Effect → 2번), `useFormState`/`useActionState`(FormState + PendingState + ActionQueue → 3번)도 같은 이유로 커서를 여러 칸 민다. 이 "커서 보정"이 어긋나면 그 뒤 모든 Hook 값이 한 칸씩 밀려 잘못 표시되므로, 복합 Hook의 내부 구성과 정확히 일치해야 한다.

`useReducer`도 `useState`와 쌍둥이다 — `hook.memoizedState`에서 상태를 읽고, 없으면 `init(initialArg)` 또는 `initialArg`로 폴백하며, dispatch는 빈 함수를 반환한다.

### `use` — Suspense와 thenable을 다루는 특수 케이스

`use`는 Promise나 Context를 받을 수 있어 가장 복잡하다. Context면 `readContext`로 위임하고, thenable이면 상태에 따라 분기한다.

```js
function use<T>(usable: Usable<T>): T {
  if (usable !== null && typeof usable === 'object') {
    if (typeof usable.then === 'function') {
      const thenable: Thenable<any> =
        currentThenableState !== null &&
        currentThenableIndex < currentThenableState.length
          ? currentThenableState[currentThenableIndex++]
          : (usable as any);

      switch (thenable.status) {
        case 'fulfilled': {
          const fulfilledValue: T = thenable.value;
          hookLog.push({ ...primitive: 'Promise', value: fulfilledValue... });
          return fulfilledValue;
        }
        case 'rejected': {
          throw thenable.reason;
        }
      }
      // If this was an uncached Promise we have to abandon this attempt
      // but we can still emit anything up until this point.
      hookLog.push({ ...primitive: 'Unresolved', value: thenable... });
      throw SuspenseException;
    } else if (usable.$$typeof === REACT_CONTEXT_TYPE) {
      const context: ReactContext<T> = usable as any;
      const value = readContext(context);
      hookLog.push({ ...primitive: 'Context (use)', value... });
      return value;
    }
  }
  throw new Error('An unsupported type was passed to use(): ' + String(usable));
}
```

여기서 `currentThenableState`가 중요하다. 매 렌더마다 새로 만들어지는 캐시되지 않은 Promise는, 검사 시점의 `usable`과 렌더 시점에 실제로 쓰인 Promise가 다를 수 있다. 그래서 React는 렌더 때 사용한 thenable들을 `fiber.dependencies._debugThenableState`에 저장해 두고(`inspectHooksOfFiberImpl`이 이걸 `currentThenableState`로 읽어 둔다), `use`는 인자 대신 **저장된 그 thenable을 `currentThenableIndex`로 따라가며** 상태를 본다.

- `fulfilled`이면 `Promise` primitive로 값을 기록하고 그 값을 반환한다.
- `rejected`이면 거부 사유를 그대로 throw 한다.
- 아직 미해결(uncached)이면 `Unresolved`로 기록한 뒤 **`SuspenseException`을 throw** 한다. 동기적으로 더 진행할 수 없으니, 여기까지 모은 로그만 남기고 중단하겠다는 신호다. 이 예외는 곧이어 `handleRenderFunctionError`가 조용히 삼킨다.

### `handleRenderFunctionError` — 세 갈래 예외 처리

가짜 렌더는 정상 종료만 하지 않는다. Suspense, 미지원 Hook, 사용자 코드 버그 — 세 종류의 throw를 구분해 다룬다.

```js
function handleRenderFunctionError(error: any): void {
  if (error === SuspenseException) {
    // An uncached Promise was used. We can't synchronously resolve the rest of
    // the Hooks but we can at least show what ever we got so far.
    return;
  }
  if (
    error instanceof Error &&
    error.name === 'ReactDebugToolsUnsupportedHookError'
  ) {
    throw error;
  }
  // ... 그 외: 사용자 코드 에러 → RenderError로 감싸 throw
  const wrapperError = new Error('Error rendering inspected component', {
    cause: error,
  });
  wrapperError.name = 'ReactDebugToolsRenderError';
  wrapperError.cause = error;
  throw wrapperError;
}
```

- **`SuspenseException`이면 그냥 `return`한다.** `use`가 미해결 Promise를 만나 중단했을 때다. 검사는 "지금까지 모은 Hook이라도 보여 주기"를 택한다 — 그래서 진입점은 이 뒤에 `buildTree`를 정상적으로 부른다.
- **`ReactDebugToolsUnsupportedHookError`이면 다시 throw 한다.** 아래 `DispatcherProxy`가 던지는 에러로, "이 React 버전엔 debug-tools가 모르는 Hook이 있다"는 뜻이라 삼키면 안 된다.
- **그 밖의 에러는 사용자 컴포넌트 코드의 버그**로 보고, `ReactDebugToolsRenderError`로 감싸 `cause`에 원본을 담아 던진다. DevTools가 "검사 중 컴포넌트가 에러를 냈다"고 명확히 보여 줄 수 있게 한다. (에러 이름들은 주석대로 `react-devtools-shared`와 문자열이 일치해야 한다.)

### `readContext`와 `setupContexts` — context 값 읽기

`useContext`/`use(Context)`는 값을 직접 못 만든다. 검사 중인 Fiber가 트리의 어디에 있느냐에 따라 context 값이 달라지기 때문이다. `readContext`가 이를 두 경로로 처리한다.

```js
function readContext<T>(context: ReactContext<T>): T {
  if (currentFiber === null) {
    // Hook inspection without access to the Fiber tree
    return context._currentValue;
  } else {
    if (currentContextDependency === null) {
      throw new Error('Context reads do not line up with context dependencies. ...');
    }
    let value: T;
    if (hasOwnProperty.call(currentContextDependency, 'memoizedValue')) {
      value = currentContextDependency.memoizedValue as any as T;
      currentContextDependency = currentContextDependency.next;
    } else {
      // Before React 18 ... rely on setupContexts
      value = context._currentValue;
    }
    return value;
  }
}
```

- **Fiber 없이(`currentFiber === null`) 검사**할 땐 — `inspectHooks(renderFunction)`처럼 트리 맥락이 없거나 캐시 워밍업 중일 때 — 그냥 `context._currentValue`(현재 전역 값)를 읽는다.
- **Fiber가 있으면** 그 Fiber에 기록된 context 의존성 리스트(`currentContextDependency`)를 커서로 따라가며 렌더 당시의 `memoizedValue`를 꺼낸다. 이 커서는 `useState`의 `currentHook`과 똑같은 발상이다 — 의존성 리스트와 호출 순서를 맞춰 한 칸씩 전진.

`memoizedValue`가 없는 구버전 React를 위해 `setupContexts`라는 폴백이 있다. `inspectHooksOfFiberImpl`이 Fiber에서 `return`을 타고 루트까지 올라가며 만나는 모든 `ContextProvider`의 값을 `context._currentValue`에 **임시로 덮어쓴다**.

```js
function setupContexts(contextMap: Map<ReactContext<any>, any>, fiber: Fiber) {
  let current: null | Fiber = fiber;
  while (current) {
    if (current.tag === ContextProvider) {
      let context: ReactContext<any> = current.type;
      if ((context as any)._context !== undefined) {
        context = (context as any)._context; // pre-19 provider 지원
      }
      if (!contextMap.has(context)) {
        contextMap.set(context, context._currentValue); // 원래 값 백업
        context._currentValue = current.memoizedProps.value; // 임시 주입
      }
    }
    current = current.return;
  }
}
```

검사하려는 컴포넌트가 실제 렌더될 때 "봤을" context 값을 재현하는 것이다. 안쪽 Provider부터 만나므로 `contextMap.has` 가드로 가장 가까운 값만 남긴다. 백업해 둔 원래 값은 `inspectHooksOfFiberImpl`의 `finally`에서 `restoreContexts`로 반드시 원복된다 — 전역 `_currentValue`를 건드린 흔적을 지운다.

### `DispatcherProxy` — 미지원 Hook 차단

`Dispatcher`는 현재 알려진 23종의 Hook 구현을 담은 평범한 객체다. 그런데 React에 새 Hook이 추가되면, debug-tools가 그걸 모르는 채로 `undefined`를 부르면 의미 없는 에러가 난다. 이를 막으려고 `Dispatcher`를 `Proxy`로 감싼다.

```js
const DispatcherProxyHandler: Proxy$traps<DispatcherType> = {
  get(target: DispatcherType, prop: string) {
    if (target.hasOwnProperty(prop)) {
      return target[prop];
    }
    const error = new Error('Missing method in Dispatcher: ' + prop);
    error.name = 'ReactDebugToolsUnsupportedHookError';
    throw error;
  },
};

const DispatcherProxy =
  typeof Proxy === 'undefined'
    ? Dispatcher
    : new Proxy(Dispatcher, DispatcherProxyHandler);
```

가짜 Dispatcher에 정의되지 않은 Hook을 컴포넌트가 호출하면, Proxy의 `get` 트랩이 `ReactDebugToolsUnsupportedHookError`를 던진다. 이 에러는 `handleRenderFunctionError`에서 (Suspense와 달리) **다시 throw**되어 위로 전파된다 — "이 React 버전은 debug-tools보다 새 Hook을 갖고 있으니 검사를 신뢰하지 말라"는 명확한 신호다. `Proxy`가 없는 구형 플랫폼에선 차단 없이 평범한 `Dispatcher`로 폴백한다.

## 설계 포인트 / 확장점

- **부수효과 없음이 불변식.** 모든 가짜 Hook은 값을 읽고 `hookLog`에 기록만 한다. setter·dispatch는 빈 함수, effect는 미등록, context 변경은 `finally`에서 원복. "검사가 앱 상태를 바꾸지 않는다"가 이 패키지 전체를 관통하는 계약이다.
- **`memoizedState` 연결 리스트 + 호출 순서 = 정렬.** `currentHook` 커서가 Fiber의 Hook 리스트를 따라가고, 컴포넌트를 재실행하면 같은 순서로 Hook이 불린다. React의 "Hook 규칙"(조건문 안에서 Hook 금지)이 이 검사의 정확성을 떠받친다. 복합 Hook의 `nextHook()` 다중 호출 보정이 이 정렬을 유지하는 핵심 디테일이다.
- **`WithoutDefaultDispatcher` 변형 — 번들에서 React 떼어내기.** 공개 진입점은 두 쌍이다. `inspectHooks`/`inspectHooksOfFiber`는 `currentDispatcher`가 없으면 `ReactSharedInternals`로 폴백하지만, `inspectHooksWithoutDefaultDispatcher`/`inspectHooksOfFiberWithoutDefaultDispatcher`는 **반드시 명시적 dispatcher를 받고 `ReactSharedInternals`를 절대 import하지 않는다.** 주석대로, DevTools(`react-devtools-facade`)처럼 렌더러가 주입한 dispatcher를 항상 가진 호출자가 이 변형을 쓰면 debug-tools를 컴파일해도 React가 번들로 끌려 들어오지 않는다. 실제 로직(`inspectHooksImpl`·`inspectHooksOfFiberImpl`)은 dispatcher를 인자로만 받는 공유 구현이고, 폴백은 export 래퍼 한 겹에서만 일어난다.
- **`getPrimitiveStackCache` 워밍업 순서.** `inspectHooksOfFiberImpl`은 `currentHook`을 세팅하기 **전에** `getPrimitiveStackCache()`를 부른다. 이 캐시 초기화는 모든 Hook을 한 번씩 호출해 `hookLog`를 만드는데, 만약 `currentHook` 세팅 후에 부르면 워밍업이 진짜 Fiber의 Hook 커서를 소비해 버린다. 캐시 자체는 다음 챕터(스택 트리밍)에서 쓰인다.
- **버전 호환 분기.** `inspectHooksOfFiberImpl`은 `dependencies`·`dependencies_old`·`dependencies_new`·`contextDependencies` 네 필드명을 차례로 확인해 여러 React 버전의 Fiber 구조를 지원한다. context도 `memoizedValue`(18+) vs `setupContexts`(이전) 두 길로 갈린다. DevTools가 임의 버전의 React 앱에 붙어야 하기 때문이다.

## 정리

`react-debug-tools`는 **컴포넌트를 가짜 Dispatcher로 한 번 더 실행해 Hook 사용을 사후 관측**하는 패키지다. 진입점(`inspectHooks`/`inspectHooksOfFiber` 및 `WithoutDefaultDispatcher` 변형)은 `currentDispatcher.H`를 `DispatcherProxy`로 바꿔치기하고, `currentHook`을 `fiber.memoizedState`에 맞춰 둔 뒤 렌더 함수를 동기 호출한다. 각 가짜 Hook은 `nextHook`으로 Fiber의 Hook 리스트를 따라가며 `memoizedState`에서 값만 읽어 평평한 `hookLog`에 쌓고, setter·effect·context 변경 같은 부수효과는 전부 무력화한다. `use`는 저장된 thenable 상태로 Suspense를 흉내 내고, 미해결이면 `SuspenseException`을 던져 "여기까지만" 보여 준다. `handleRenderFunctionError`가 Suspense·미지원 Hook·사용자 에러를 세 갈래로 가르고, `finally`가 Dispatcher와 context 값을 빠짐없이 원복한다. 이렇게 모인 `hookLog`를 스택 트레이스로 분석해 커스텀 훅 트리로 재구성하는 일은 다음 챕터의 몫이다.
</content>
</invoke>
