# 07. Hooks 실제 구현 — dispatcher와 hook 연결 리스트

> React 19.3.0 (main 브랜치) 기준 · 핵심 파일 `packages/react-reconciler/src/ReactFiberHooks.js` (5,241줄), `packages/react-reconciler/src/ReactHookEffectTags.js`

## 무엇을 / 왜

`useState`, `useEffect` 같은 hook은 사용자 입장에선 "그냥 함수 호출"이다. 하지만 함수 컴포넌트는 매 렌더마다 처음부터 다시 실행되는데, 어떻게 이전 렌더의 state를 기억하고, 같은 `useState`가 같은 슬롯을 가리키며, effect가 커밋 시점에 정확히 한 번 실행되는가? 이 챕터는 그 마법이 **추측이 아니라 자료구조와 호출 규약으로 구현된 것**임을 코드로 보인다.

핵심 아이디어는 세 가지다.

1. **hook 상태는 fiber에 산다.** 컴포넌트 함수가 아니라, 그 컴포넌트의 `fiber.memoizedState`에 매달린 **단일 연결 리스트**에 hook 하나하나가 노드로 저장된다. 함수가 다시 실행돼도 fiber는 유지되므로 state가 살아남는다.
2. **호출 순서가 곧 신원(identity)이다.** hook에는 이름표가 없다. 그저 "이번 렌더에서 몇 번째로 호출됐는가"가 그 hook을 식별한다. 이래서 "Hooks를 조건문 안에서 부르지 말라"가 규칙이 아니라 **물리 법칙**이다.
3. **무엇을 하느냐는 dispatcher가 결정한다.** `useState`라는 이름은 하나지만, mount 때와 update 때 실제로 실행되는 함수는 다르다. React는 렌더 직전에 `ReactSharedInternals.H`에 mount용/update용 함수 묶음(dispatcher)을 꽂아 이 분기를 처리한다.

이 챕터는 이 세 축을 따라 — dispatcher 교체, hook 리스트 구축, `useState`/`useReducer`의 update 큐와 eager 평가, `useEffect`/`useLayoutEffect`의 effect 링 리스트 — 를 실제 코드로 추적한다. 렌더 단계 전체의 흐름(`beginWork`→`completeWork`)이나 effect를 실제로 **소비**하는 커밋 단계는 다른 챕터의 영역이므로 여기서는 경계만 짚고 넘긴다.

## 핵심 타입 / 모듈

### `react` 패키지는 껍데기, 구현은 reconciler에 있다

사용자가 부르는 `import {useState} from 'react'`의 실체는 놀랍도록 얇다. `packages/react/src/ReactHooks.js`를 보자.

```js
function resolveDispatcher() {
  const dispatcher = ReactSharedInternals.H;
  ...
  return dispatcher as any as Dispatcher;
}

export function useState<S>(
  initialState: (() => S) | S,
): [S, Dispatch<BasicStateAction<S>>] {
  const dispatcher = resolveDispatcher();
  return dispatcher.useState(initialState);
}
```

`react` 패키지의 `useState`는 **자기가 아무 일도 하지 않는다.** 단지 `ReactSharedInternals.H`(현재 dispatcher)를 꺼내 거기 달린 `useState`로 위임할 뿐이다. 실제 로직은 전부 `react-reconciler`의 `ReactFiberHooks.js`에 있다. 이 분리 덕분에 `react` 코어는 렌더러(DOM/Native/Test)가 무엇인지 몰라도 되고, hook 구현은 reconciler가 호스트별로 가진다.

`ReactSharedInternals.H`가 `null`이면(=컴포넌트 렌더 바깥에서 hook을 부르면) 위임 대상이 없어 터진다. "Hooks는 함수 컴포넌트 본문에서만 호출"이라는 규칙의 1차 방어선이 바로 이 `H` 필드다.

### 한 컴포넌트의 hook들 = fiber에 매달린 연결 리스트

`Hook` 노드의 모양은 단순하다.

```js
export type Hook = {
  memoizedState: any,
  baseState: any,
  baseQueue: Update<any, any> | null,
  queue: any,
  next: Hook | null,
};
```

- `memoizedState` — 이 hook의 "현재 값". `useState`면 state 값, `useEffect`면 `Effect` 객체, `useRef`면 ref 객체. hook 종류마다 의미가 다르다.
- `baseState` / `baseQueue` — 우선순위 때문에 일부 update를 건너뛸 때, 다음 렌더에서 재계산할 기준점과 미처리 update 리스트(rebase용).
- `queue` — `useState`/`useReducer`의 `UpdateQueue`. dispatch된 update들이 여기 쌓인다.
- `next` — 다음 hook. 이 포인터가 리스트를 만든다.

이 노드들이 `fiber.memoizedState`를 머리로 하는 **단방향 연결 리스트**로 꿰어진다. 같은 이름이 두 군데 쓰여 헷갈리기 쉬운데, **fiber의 `memoizedState`는 "첫 hook"을 가리키고, 각 hook의 `memoizedState`는 "그 hook의 값"이다.**

```
  Fiber (함수 컴포넌트)
  ┌────────────────────────────┐
  │ memoizedState ─────────────┼──▶ Hook#0 ──next──▶ Hook#1 ──next──▶ Hook#2 ──▶ null
  │ updateQueue ───────┐       │    (useState)       (useState)       (useEffect)
  │ flags              │       │    memoizedState=42  memoizedState=  memoizedState=
  │ memoizedState 외에 │       │    queue:{pending..} 'hi'            Effect객체
  │ 위 리스트의 머리   │       │    baseState=42      queue:{...}      queue=null
  └────────────────────┼───────┘
                       │
                       ▼  (effect는 별도 링 리스트로)
              FunctionComponentUpdateQueue
              ┌───────────────────────────┐
              │ lastEffect ──▶ Effect 링   │   ← useEffect/useLayoutEffect 전용
              │ events / stores / memoCache│
              └───────────────────────────┘
```

`useEffect`처럼 effect를 만드는 hook은 두 군데에 동시에 등록된다는 점이 중요하다. **(1)** hook 리스트의 한 노드로(`memoizedState`에 `Effect` 객체) 들어가 "몇 번째 hook인지" 정체성을 유지하고, **(2)** `fiber.updateQueue.lastEffect`를 꼬리로 하는 별도의 **순환(원형) 링 리스트**에도 들어가 커밋 단계가 effect만 빠르게 순회할 수 있게 한다.

### dispatcher 4종 — 같은 이름, 다른 구현

`ReactFiberHooks.js`는 hook 함수들을 묶은 dispatcher 객체를 여러 벌 정의한다. 같은 `useState` 키에 서로 다른 함수가 매핑돼 있다.

```js
const HooksDispatcherOnMount: Dispatcher = {
  ...
  useEffect: mountEffect,
  useReducer: mountReducer,
  useState: mountState,
  ...
};

const HooksDispatcherOnUpdate: Dispatcher = {
  ...
  useEffect: updateEffect,
  useReducer: updateReducer,
  useState: updateState,
  ...
};
```

- `HooksDispatcherOnMount` — 최초 렌더. 각 hook이 새 노드를 **만든다**(`mountState` 등).
- `HooksDispatcherOnUpdate` — 재렌더. 각 hook이 기존 노드를 **복제·갱신한다**(`updateState` 등).
- `HooksDispatcherOnRerender` — 렌더 도중 setState로 인한 재렌더(render phase update). `useState`가 `rerenderState`로 바뀐다.
- `ContextOnlyDispatcher` — 렌더 바깥. 모든 stateful hook이 `throwInvalidHookError`로 매핑돼, 호출 즉시 던진다.

```js
export const ContextOnlyDispatcher: Dispatcher = {
  ...
  useEffect: throwInvalidHookError,
  useReducer: throwInvalidHookError,
  useState: throwInvalidHookError,
  ...
};
```

이 dispatcher가 "Hooks 규칙"의 강제 지점이다. 렌더가 끝나면 `H`를 `ContextOnlyDispatcher`로 되돌려, 이벤트 핸들러나 모듈 최상단에서 hook을 부르면 `throwInvalidHookError`가 즉시 발동한다. DEV 빌드엔 `*InDEV` 변형이 더 있어 hook 호출 순서 위반까지 잡지만, 본문은 OSS prod 기준으로 설명한다.

### hook 효과 태그 — `ReactHookEffectTags.js`

effect가 "어느 단계에서, 이번에 실행돼야 하는가"를 나타내는 비트 플래그가 이 작은 파일에 모여 있다. 파일 전체가 20줄 남짓이다.

```js
export const NoFlags = /*   */ 0b0000;
// Represents whether effect should fire.
export const HasEffect = /* */ 0b0001;
// Represents the phase in which the effect (not the clean-up) fires.
export const Insertion = /* */ 0b0010;
export const Layout = /*    */ 0b0100;
export const Passive = /*   */ 0b1000;
```

두 축이 비트로 분리돼 있다. **단계 축**(`Insertion`/`Layout`/`Passive`)은 effect가 커밋의 어느 국면에 실행되는지를 정하고 — `useInsertionEffect`·`useLayoutEffect`·`useEffect`에 각각 대응한다 — **`HasEffect` 축**은 "이번 렌더에서 실제로 다시 실행해야 하는가"를 따로 표시한다. 의존성 배열이 안 바뀌면 `HasEffect`만 빼고 단계 비트는 남긴다. 이 한 비트의 유무가 effect의 재실행을 가른다(뒤에서 `updateEffectImpl`이 이걸 어떻게 쓰는지 본다).

이 `HookFlags`(hook effect 태그)는 fiber 자체에 붙는 `Flags`(`PassiveEffect` 등, `ReactFiberFlags.js`)와 **다른 비트 공간**이다. 전자는 "이 effect 노드의 성격", 후자는 "이 fiber가 커밋 때 effect 처리가 필요함"이라는 표식이다. effect를 만드는 hook은 둘 다 켠다.

## 동작 흐름

### 흐름 ① mount — 처음 렌더에서 hook 리스트가 생긴다

`renderWithHooks`가 함수 컴포넌트를 실행하기 직전에 dispatcher를 고른다.

```
 renderWithHooks(current=null, workInProgress, Component, ...)
      │  renderLanes = nextRenderLanes
      │  currentlyRenderingFiber = workInProgress
      │  workInProgress.memoizedState = null   ← hook 리스트 비우고 시작
      │  workInProgress.updateQueue = null     ← effect 링도 비움
      ▼
 ReactSharedInternals.H = (current===null || current.memoizedState===null)
      │                     ? HooksDispatcherOnMount      ← mount 선택
      │                     : HooksDispatcherOnUpdate
      ▼
 children = Component(props, secondArg)         ← 사용자 함수 실행
      │
      │  본문에서 useState() 호출 ──▶ dispatcher.useState = mountState
      │       mountState → mountStateImpl → mountWorkInProgressHook()
      │            새 Hook 노드를 만들어 리스트 끝에 append
      │       useState() 또 호출 ──▶ 또 새 노드 append (순서대로)
      │       useEffect() 호출 ──▶ mountEffect → 노드 + effect 링 등록
      ▼
 didScheduleRenderPhaseUpdateDuringThisPass?    (렌더 중 setState 했나)
      ├ yes → renderWithHooksAgain (rerender dispatcher로 다시)
      └ no  → finishRenderingHooks
                 ReactSharedInternals.H = ContextOnlyDispatcher  ← 규칙 빗장
                 currentlyRenderingFiber = null
```

dispatcher 선택의 판정식은 한 줄이다(`renderWithHooks` 중).

```js
ReactSharedInternals.H =
  current === null || current.memoizedState === null
    ? HooksDispatcherOnMount
    : HooksDispatcherOnUpdate;
```

`current`(이전 커밋된 fiber)가 없거나 그 `memoizedState`가 비어 있으면 mount다. 주석이 짚듯 이 판정은 "stateful hook이 적어도 하나 쓰였을 때만" 정확하다 — context만 쓰는 컴포넌트는 `memoizedState`가 계속 `null`이라 늘 mount로 분류되지만, mount 경로가 그 경우에도 올바르게 동작하므로 문제없다.

`mountWorkInProgressHook`이 리스트를 키우는 코드다.

```js
function mountWorkInProgressHook(): Hook {
  const hook: Hook = {
    memoizedState: null,
    baseState: null,
    baseQueue: null,
    queue: null,
    next: null,
  };

  if (workInProgressHook === null) {
    // This is the first hook in the list
    currentlyRenderingFiber.memoizedState = workInProgressHook = hook;
  } else {
    // Append to the end of the list
    workInProgressHook = workInProgressHook.next = hook;
  }
  return workInProgressHook;
}
```

`workInProgressHook`은 모듈 전역 커서다. 첫 hook이면 `fiber.memoizedState`를 머리로 세우고, 이후엔 `next`로 이어 붙인다. **hook을 부르는 순서가 곧 리스트에 꿰이는 순서다.** 이름도 키도 없다 — 순서만이 신원이다.

### 흐름 ② update — 리스트를 따라 걸으며 복제한다

재렌더에선 dispatcher가 `HooksDispatcherOnUpdate`로 바뀌고, 각 hook은 `updateWorkInProgressHook`으로 **current(이전) 리스트의 대응 노드를 복제**한다.

```js
function updateWorkInProgressHook(): Hook {
  let nextCurrentHook: null | Hook;
  if (currentHook === null) {
    const current = currentlyRenderingFiber.alternate;
    nextCurrentHook = current !== null ? current.memoizedState : null;
  } else {
    nextCurrentHook = currentHook.next;
  }
  ...
  // Clone from the current hook.
  if (nextCurrentHook === null) {
    const currentFiber = currentlyRenderingFiber.alternate;
    if (currentFiber === null) {
      throw new Error('Update hook called on initial render. ...');
    } else {
      throw new Error('Rendered more hooks than during the previous render.');
    }
  }

  currentHook = nextCurrentHook;
  const newHook: Hook = {
    memoizedState: currentHook.memoizedState,
    baseState: currentHook.baseState,
    baseQueue: currentHook.baseQueue,
    queue: currentHook.queue,
    next: null,
  };
  ...
}
```

`currentHook`(이전 리스트 커서)와 `workInProgressHook`(새 리스트 커서) 두 포인터가 나란히 전진한다. 매 hook 호출이 이전 리스트의 한 칸을 소비하면서 새 노드를 복제해 붙인다. **만약 이번 렌더가 이전보다 hook을 더 많이 부르면**, 복제할 `nextCurrentHook`이 떨어져 `'Rendered more hooks than during the previous render.'`로 던진다. 반대로 더 적게 부르면, 렌더 종료 시 `finishRenderingHooks`가 `currentHook.next !== null`을 보고 `'Rendered fewer hooks than expected.'`로 던진다.

```js
// finishRenderingHooks 중
const didRenderTooFewHooks =
  currentHook !== null && currentHook.next !== null;
...
if (didRenderTooFewHooks) {
  throw new Error(
    'Rendered fewer hooks than expected. This may be caused by an accidental ' +
      'early return statement.',
  );
}
```

즉 "조건부 hook 호출 금지" 규칙은 별도의 검사기가 아니라, **두 커서를 짝 맞춰 전진시키는 자료구조 자체에서 어긋남이 예외로 터지는 것**이다. 이것이 Hooks 규칙이 코드로 강제되는 두 번째 지점이다(첫째는 dispatcher).

### 흐름 ③ setState → 다음 렌더까지

`useState`가 돌려준 `dispatch`(=`setState`)를 부르면 무슨 일이 일어나는가. 핵심은 **즉시 렌더하지 않고 update를 큐에 쌓은 뒤 reconciler를 스케줄**하며, 가능하면 렌더 진입 전에 **결과를 미리 계산(eager)해 불필요한 렌더를 건너뛴다**는 것이다.

```
 setState(action)   = dispatchSetState.bind(null, fiber, queue)
      │  lane = requestUpdateLane(fiber)
      ▼
 dispatchSetStateInternal(fiber, queue, action, lane)
      │  update = {lane, action, hasEagerState:false, eagerState:null, next:null}
      │
      ├─ isRenderPhaseUpdate(fiber)?  (렌더 중 호출인가)
      │     yes → enqueueRenderPhaseUpdate → 같은 렌더 다시 (rerender)
      │
      └─ no  → 큐가 비어 있나? (fiber.lanes==NoLanes && alternate도)
                 │
                 ├ yes → eager 평가 시도:
                 │        eagerState = lastRenderedReducer(currentState, action)
                 │        update.hasEagerState = true; update.eagerState = eagerState
                 │        if (is(eagerState, currentState))
                 │            → enqueueConcurrentHookUpdateAndEagerlyBailout
                 │              (큐에만 넣고 렌더 스케줄 안 함) ★bail out
                 │
                 └ 평가 결과 다르거나 큐가 비지 않음:
                      root = enqueueConcurrentHookUpdate(fiber, queue, update, lane)
                      scheduleUpdateOnFiber(root, fiber, lane)   ← 렌더 예약
```

eager 평가 부분의 실제 코드다.

```js
// dispatchSetStateInternal 중, 큐가 비어 있을 때
const lastRenderedReducer = queue.lastRenderedReducer;
if (lastRenderedReducer !== null) {
  ...
  try {
    const currentState: S = queue.lastRenderedState as any;
    const eagerState = lastRenderedReducer(currentState, action);
    update.hasEagerState = true;
    update.eagerState = eagerState;
    if (is(eagerState, currentState)) {
      // Fast path. We can bail out without scheduling React to re-render.
      enqueueConcurrentHookUpdateAndEagerlyBailout(fiber, queue, update);
      return false;
    }
  } catch (error) {
    // Suppress the error. It will throw again in the render phase.
  }
  ...
}
```

큐가 완전히 비어 있을 때만(이전 update가 없을 때만) 미리 계산할 수 있다. `lastRenderedReducer`(`useState`면 `basicStateReducer`)로 다음 state를 구해 `update.eagerState`에 저장해 둔다. 그 값이 `Object.is`로 현재 state와 같으면 — **`setCount(c => c)`처럼 변화가 없는 setState** — 렌더를 아예 예약하지 않고 빠져나간다. 다르면 update를 큐에 넣고 정식으로 렌더를 스케줄하되, 저장해 둔 eager 값은 렌더 단계에서 reducer를 또 부르지 않게 재활용된다.

## 핵심 함수

### `renderWithHooks` — hook 렌더의 진입·퇴장 관문

함수 컴포넌트를 실제로 호출하는 자리다(`beginWork`가 부른다). 책임은 (1) 모듈 전역 상태 초기화, (2) dispatcher 장착, (3) 컴포넌트 호출, (4) 렌더 중 setState로 인한 재렌더 처리, (5) `finishRenderingHooks`로 정리·빗장이다.

```js
export function renderWithHooks<Props, SecondArg>(
  current, workInProgress, Component, props, secondArg, nextRenderLanes,
): any {
  renderLanes = nextRenderLanes;
  currentlyRenderingFiber = workInProgress;
  ...
  workInProgress.memoizedState = null;
  workInProgress.updateQueue = null;
  workInProgress.lanes = NoLanes;

  ReactSharedInternals.H =
    current === null || current.memoizedState === null
      ? HooksDispatcherOnMount
      : HooksDispatcherOnUpdate;

  let children = Component(props, secondArg);

  if (didScheduleRenderPhaseUpdateDuringThisPass) {
    children = renderWithHooksAgain(workInProgress, Component, props, secondArg);
  }
  ...
  finishRenderingHooks(current, workInProgress, Component);
  return children;
}
```

진입 시 `workInProgress.memoizedState = null`로 hook 리스트를 비우는 게 mount/update 공통의 시작점이다(update는 이후 `updateWorkInProgressHook`이 current를 복제하며 다시 채운다). `currentlyRenderingFiber`·`renderLanes`·`workInProgressHook` 같은 모듈 전역이 "지금 렌더 중인 컴포넌트"의 암묵적 컨텍스트가 되어, dispatcher 함수들이 인자 없이도 현재 fiber와 hook 커서에 접근한다.

`renderWithHooksAgain`은 **렌더 도중 setState**(흔히 "파생 state 동기화" 패턴)를 흡수하는 루프다. `didScheduleRenderPhaseUpdateDuringThisPass`가 켜진 동안 같은 컴포넌트를 다시 실행하되, `RE_RENDER_LIMIT`(25)를 넘으면 `'Too many re-renders.'`로 무한 루프를 끊는다.

### `finishRenderingHooks` — 빗장을 다시 거는 자리

```js
function finishRenderingHooks(current, workInProgress, Component): void {
  ...
  ReactSharedInternals.H = ContextOnlyDispatcher;

  const didRenderTooFewHooks =
    currentHook !== null && currentHook.next !== null;

  renderLanes = NoLanes;
  currentlyRenderingFiber = null as any;
  currentHook = null;
  workInProgressHook = null;
  ...
  if (didRenderTooFewHooks) {
    throw new Error('Rendered fewer hooks than expected. ...');
  }
  ...
}
```

렌더가 끝나면 dispatcher를 다시 `ContextOnlyDispatcher`로 되돌린다 — 이 한 줄이 "렌더 바깥에선 hook 금지"를 매 렌더 닫을 때마다 재무장한다. 동시에 hook 개수 부족(`didRenderTooFewHooks`)을 검사한다. 예외를 던지기 **전에** 전역 커서들을 먼저 `null`로 정리하는 순서에 주목하라 — 던진 뒤에도 모듈 상태가 깨끗해야 다음 렌더가 오염되지 않는다.

### `updateReducerImpl` — update 큐를 접어 새 state를 만든다

`useState`의 update 경로(`updateState`)는 사실상 `updateReducer(basicStateReducer, ...)`다. `basicStateReducer`는 함수형 업데이트와 값 업데이트를 통합한다.

```js
function basicStateReducer<S>(state: S, action: BasicStateAction<S>): S {
  return typeof action === 'function' ? action(state) : action;
}
```

`setCount(5)`면 `action`이 값 `5`라 그대로 반환하고, `setCount(c => c + 1)`이면 함수라 `action(state)`로 적용한다. **`useState`가 `useReducer`의 특수 케이스**라는 사실이 이 한 줄에 담겨 있다.

`updateReducerImpl`이 큐를 실제로 소비한다. pending 큐와 baseQueue를 병합한 뒤, update 순환 리스트를 한 바퀴 돌며 state를 접는다.

```js
// pending(순환 리스트)을 base 큐에 합치고 한 바퀴 순회
const first = baseQueue.next;
let newState = baseState;
let update = first;
do {
  const updateLane = removeLanes(update.lane, OffscreenLane);
  let shouldSkipUpdate = !isSubsetOfLanes(renderLanes, updateLane);
  if (shouldSkipUpdate) {
    // 우선순위 부족 → 이 update는 건너뛰고 baseQueue에 보존(rebase 대비)
    ...
    markSkippedUpdateLanes(updateLane);
  } else {
    const action = update.action;
    if (update.hasEagerState) {
      newState = update.eagerState as any as S;   // dispatch 때 계산한 값 재활용
    } else {
      newState = reducer(newState, action);       // 여기서 reducer 호출
    }
  }
  update = update.next;
} while (update !== null && update !== first);
...
hook.memoizedState = newState;
hook.baseState = newBaseState;
hook.baseQueue = newBaseQueueLast;
```

두 가지가 핵심이다. **첫째, `update.hasEagerState`가 켜져 있으면 reducer를 다시 부르지 않고 `eagerState`를 그대로 쓴다** — 흐름 ③에서 dispatch 시점에 미리 계산해 둔 값이 여기서 회수된다. 둘째, `renderLanes`에 포함되지 않는 우선순위의 update는 **건너뛰되 baseQueue에 복제해 보존한다.** 이것이 동시성 렌더링의 "낮은 우선순위 update를 나중 렌더에서 rebase"를 가능케 하는 메커니즘이다(레인의 의미는 [README](README.md)의 lanes 챕터 참조). 새 state가 이전과 다르면 `markWorkInProgressReceivedUpdate()`로 "이 fiber는 진짜 일을 했다"고 표시해, 변화 없는 컴포넌트의 bailout과 구분한다.

### `mountEffect` / `updateEffectImpl` — effect를 링에 쌓는다

effect를 만드는 hook은 hook 노드와 effect 링 양쪽에 등록된다. mount는 `mountEffectImpl`로 단순하다.

```js
function mountEffectImpl(fiberFlags, hookFlags, create, deps): void {
  const hook = mountWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  currentlyRenderingFiber.flags |= fiberFlags;           // fiber에 "effect 있음" 표식
  hook.memoizedState = pushSimpleEffect(
    HookHasEffect | hookFlags,                            // 이번엔 무조건 실행
    createEffectInstance(),
    create,
    nextDeps,
  );
}
```

`useEffect`(=`mountEffect`)는 `fiberFlags`로 `PassiveEffect | PassiveStaticEffect`를, `hookFlags`로 `HookPassive`를 넘긴다. `useLayoutEffect`(`mountLayoutEffect`)는 `HookLayout`을, `useInsertionEffect`는 `HookInsertion`을 넘긴다 — 단계 비트만 다르고 구조는 같다. mount에선 항상 `HookHasEffect`를 켜 첫 커밋에 반드시 실행되게 한다.

update는 의존성 배열 비교가 추가된다.

```js
function updateEffectImpl(fiberFlags, hookFlags, create, deps): void {
  const hook = updateWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  const effect: Effect = hook.memoizedState;
  const inst = effect.inst;

  if (currentHook !== null) {
    if (nextDeps !== null) {
      const prevEffect: Effect = currentHook.memoizedState;
      const prevDeps = prevEffect.deps;
      if (areHookInputsEqual(nextDeps, prevDeps)) {
        hook.memoizedState = pushSimpleEffect(
          hookFlags,            // ← HookHasEffect 없이! 단계 비트만
          inst, create, nextDeps,
        );
        return;                 // fiberFlags도 안 켬 → 커밋이 건너뜀
      }
    }
  }

  currentlyRenderingFiber.flags |= fiberFlags;
  hook.memoizedState = pushSimpleEffect(
    HookHasEffect | hookFlags,  // ← deps 바뀜: 실행 표시
    inst, create, nextDeps,
  );
}
```

여기서 `ReactHookEffectTags.js`의 두 축 분리가 빛을 발한다. **deps가 같으면 `HookHasEffect`를 빼고** 단계 비트만으로 effect를 링에 다시 넣는다. 그러면 커밋 단계의 순회 검사(`(effect.tag & flags) === flags`, `flags`에 `HookHasEffect` 포함)에서 걸러져 `create`가 실행되지 않는다. 즉 effect는 매 렌더마다 링에 **다시 쌓이지만**, "이번에 실제로 발화할지"는 `HasEffect` 비트 하나로 결정된다. `inst`(destroy 함수를 담는 `EffectInstance`)는 이전 effect에서 그대로 물려받아 cleanup의 연속성을 유지한다.

### `pushEffectImpl` — 순환 링 만들기

```js
function pushEffectImpl(effect: Effect): Effect {
  let componentUpdateQueue = currentlyRenderingFiber.updateQueue as any;
  if (componentUpdateQueue === null) {
    componentUpdateQueue = createFunctionComponentUpdateQueue();
    currentlyRenderingFiber.updateQueue = componentUpdateQueue as any;
  }
  const lastEffect = componentUpdateQueue.lastEffect;
  if (lastEffect === null) {
    componentUpdateQueue.lastEffect = effect.next = effect;   // 자기 자신을 가리켜 링 시작
  } else {
    const firstEffect = lastEffect.next;
    lastEffect.next = effect;
    effect.next = firstEffect;                                // 꼬리 뒤에 끼우고 머리로 순환
    componentUpdateQueue.lastEffect = effect;
  }
  return effect;
}
```

effect들은 `fiber.updateQueue.lastEffect`를 꼬리로 하는 **순환 리스트**다. 첫 effect는 `next`가 자기 자신을 가리키고, 이후엔 꼬리 뒤에 끼워 넣어 항상 `lastEffect.next`가 첫 effect가 되도록 유지한다. 순환으로 만든 이유는 커밋 단계가 `lastEffect.next`(=첫 effect)부터 한 바퀴 돌면 등록 순서대로 전부 순회할 수 있기 때문이다.

## 동작 흐름 — effect는 어디서 소비되는가

effect를 **만드는** 것까지가 이 챕터, **실행**하는 것은 커밋 단계다. 경계만 흐름으로 짚는다.

```
 [렌더 단계 — 이 챕터]                    [커밋 단계 — 커밋 챕터]
 useEffect(create, deps)
   → updateEffectImpl
       deps 같음 → tag = HookPassive          (실행 안 됨)
       deps 다름 → tag = HookHasEffect|HookPassive
   → pushEffectImpl → fiber.updateQueue.lastEffect 링
                                  │
                                  ▼  (commit)
            commitHookEffectListUnmount(HookPassive|HookHasEffect, ...)  ← 이전 cleanup
            commitHookEffectListMount(HookPassive|HookHasEffect, ...)    ← 새 create
```

`commitHookEffectListMount`(`packages/react-reconciler/src/ReactFiberCommitEffects.js`)가 링을 순회하며 태그가 맞는 effect의 `create`를 부르고 그 반환값(cleanup)을 `inst.destroy`에 저장한다.

```js
// commitHookEffectListMount 중 (prod 경로)
const firstEffect = lastEffect.next;
let effect = firstEffect;
do {
  if ((effect.tag & flags) === flags) {     // HasEffect까지 켜진 것만
    const create = effect.create;
    const inst = effect.inst;
    const destroy = create();
    inst.destroy = destroy;                 // cleanup 보관
  }
  effect = effect.next;
} while (effect !== firstEffect);
```

`(effect.tag & flags) === flags`가 단계 비트와 `HookHasEffect`를 함께 요구하므로, deps가 안 바뀌어 `HasEffect`가 빠진 effect는 자연히 건너뛴다. `useLayoutEffect`는 같은 구조를 `HookLayout` 플래그로 돌리되 커밋의 **더 이른 동기 국면**에서, `useEffect`(`HookPassive`)는 페인트 이후 **비동기**로 실행된다는 점이 단계 비트로 갈린다. 상세는 커밋 단계 챕터의 영역이다([README](README.md) 목차 참조).

## 설계 포인트 / 확장점

- **dispatcher 교체 = 다형성을 분기 없이 구현.** `useState` 본문에 `if (mount)` 같은 분기가 없다. 대신 렌더 직전에 함수 묶음을 통째로 갈아 끼운다. 덕분에 hot path(hook 호출)에 조건 분기가 없고, mount/update/rerender/금지 네 모드가 깔끔히 분리된다. DEV 빌드는 같은 자리에 `*InDEV` 변형을 꽂아 순서 검증·경고를 더한다 — 런타임 `if`가 아니라 **객체 교체**라는 점에서 fork 구조와 닮았다(단, 파일 fork가 아니라 모듈 내 객체다).

- **`ReactSharedInternals.H`는 react↔reconciler의 유일한 접점.** `react` 패키지는 이 필드를 읽기만 하고, reconciler가 렌더 동안만 채운다. 이 간접층이 "한 `react`로 여러 렌더러"를 가능케 한다. 같은 메커니즘이 Server Components에선 다른 dispatcher를 꽂아 서버에서 쓸 수 있는 hook만 노출하는 식으로 재사용된다.

- **순서가 신원이라는 제약의 두 강제 지점.** ① 렌더 밖 호출 → `ContextOnlyDispatcher`의 `throwInvalidHookError`. ② 조건부 호출로 개수가 어긋남 → `updateWorkInProgressHook`의 "Rendered more/fewer hooks". 둘 다 별도 린터가 아니라 **자료구조를 짝 맞춰 전진시키다 깨지면 터지는** 방식이다. `eslint-plugin-react-hooks`는 이 런타임 실패를 정적으로 앞당겨 잡아줄 뿐이다.

- **eager state는 "변화 없는 setState"를 공짜로 만든다.** 큐가 빈 상태에서의 첫 setState는 렌더 진입 전 결과를 미리 계산하고, 값이 같으면 렌더 자체를 건너뛴다(`enqueueConcurrentHookUpdateAndEagerlyBailout`). 단 이미 대기 중인 update가 있으면(`fiber.lanes !== NoLanes`) 순서·rebase 보장을 위해 eager 경로를 포기한다.

- **effect의 두 리스트 분리.** hook 노드 리스트(정체성·순서)와 effect 링 리스트(커밋 순회)를 분리한 덕에, 커밋 단계는 hook 전체가 아니라 effect만 빠르게 돈다. 단계 비트(`Insertion`/`Layout`/`Passive`)와 `HasEffect` 비트의 직교 분리가 "어느 국면에 / 이번에 실행할지"를 독립적으로 표현한다.

- **feature flag로 갈리는 변형들.** `enableNoCloningMemoCache`(memo 캐시를 copy-on-write 대신 공유해 재개 가능하게), `enableGestureTransition`(`GestureLane` optimistic update) 등이 `updateReducerImpl`·`useMemoCache` 등에 분기로 들어 있다. 본문은 OSS 기본 플래그 기준이며, 이런 분기는 핵심 흐름의 곁가지다.

## 정리

함수 컴포넌트의 hook은 `fiber.memoizedState`를 머리로 하는 **단일 연결 리스트**에 노드로 저장되고, **호출 순서**가 각 hook의 신원이 된다. `renderWithHooks`는 컴포넌트 실행 직전 `ReactSharedInternals.H`에 mount/update/rerender 중 맞는 **dispatcher**를 꽂고, 끝나면 `ContextOnlyDispatcher`로 되돌려 렌더 밖 hook 호출을 봉쇄한다. `useState`는 `useReducer`의 특수 케이스(`basicStateReducer`)로, dispatch된 update를 hook의 `queue`에 순환 리스트로 쌓고, 가능하면 dispatch 시점에 **eager 평가**해 변화 없는 갱신을 렌더 없이 흘려보낸다. 렌더 단계의 `updateReducerImpl`이 그 큐를 접어 새 state를 만들되, 우선순위가 모자란 update는 baseQueue에 보존해 나중에 rebase한다. `useEffect`/`useLayoutEffect`는 hook 노드와 **effect 링 리스트** 양쪽에 등록되며, `ReactHookEffectTags.js`의 단계 비트와 `HasEffect` 비트로 "어느 국면에, 이번에 실행할지"를 표현한다 — 실제 실행은 커밋 단계의 `commitHookEffectListMount`가 그 링을 순회하며 수행한다. 이렇게 Hooks의 모든 "마법"은 dispatcher 교체와 두 종류의 리스트라는 구체적 자료구조로 환원된다.
