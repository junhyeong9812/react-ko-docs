# 08. Fizz 컴포넌트 렌더 지원 모듈

## 무엇을 / 왜

[6장](06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md)에서 본 `renderWithHooks`·`renderElement`는 컴포넌트를 한 번 호출해 자식 엘리먼트를 얻는다. 그런데 그 "한 번의 호출"이 성립하려면, 컴포넌트 함수가 부르는 `useState`·`useId`·`useContext`가 **서버에서 동작하는 구현**으로 연결돼 있어야 한다. 클라이언트의 Hooks는 effect를 등록하고 재렌더를 스케줄하지만, 서버에는 effect도 재렌더도 없다. HTML을 한 번 만들고 끝이다.

이 챕터는 그 차이를 메우는 **Fizz의 컴포넌트 렌더 지원 런타임**을 다룬다. 핵심 질문은 다음과 같다.

1. 서버에는 effect도, 사용자 상호작용으로 인한 재렌더도 없는데, `useState`·`useReducer`·`useId`는 무엇을 반환하는가?
2. 서버·클라이언트가 **같은 `useId` 값**을 만들어 hydration mismatch를 피하려면, 트리 어디에 있는지를 어떻게 ID로 인코딩하는가? (`TreeContext`)
3. provider/consumer가 동기 단일 패스 안에서 context 값을 어떻게 읽는가? (`NewContext`)
4. `use(promise)`가 Suspense를 일으킬 때, 어떤 자료구조가 promise를 추적하다 재개하는가? (`Thenable`)
5. 에러·DEV 경고가 가리키는 "컴포넌트 스택"은 어떻게 만들어지는가? (`ComponentStack`)

엔진 본체(`ReactFizzServer.js`, ~6,500줄)는 이 지원 모듈들을 import해 쓸 뿐이다. 이 챕터는 그 import 대상들을 하나씩 연다.

## 핵심 모듈

지원 모듈은 책임별로 다섯 묶음이다. 모두 `packages/react-server/src/` 아래에 있다.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  ReactFizzServer.js  (엔진 본체 — 6·7장)                                   │
│    renderWithHooks ─┐  renderElement ─┐  switchContext ─┐  componentStack ─┐│
└─────────────────────┼─────────────────┼─────────────────┼──────────────────┘│
                      ▼                 ▼                 ▼                   ▼
   ┌─────────────────────┐ ┌─────────────────────┐ ┌──────────────┐ ┌──────────────┐
   │  ReactFizzHooks      │ │  ReactFizzTreeContext │ │ReactFizzNew  │ │ReactFizz     │
   │  SSR용 Hooks 디스패처│ │  트리 위치 → 비트 ID  │ │Context       │ │ComponentStack│
   │  useState/useReducer │ │  pushTreeContext      │ │ pushProvider │ │ DEV/에러 스택 │
   │  useId/useActionState│ │  getTreeId            │ │ switchContext│ │              │
   │  use/useMemo/useRef   │ └──────────┬───────────┘ │ readContext  │ └──────────────┘
   └──────────┬───────────┘            │             └──────────────┘
              │ getTreeId              │ makeId(config)        ▲
              │ unwrapThenable         ▼                       │ readContextImpl
              ▼              ┌──────────────────┐              │
   ┌─────────────────────┐  │ ReactFizzConfig  │   ┌──────────────────────┐
   │  ReactFizzThenable   │  │  makeId (fork)   │   │ ReactFizzLegacyContext │
   │  use/Suspense 추적   │  └──────────────────┘   │  getMaskedContext      │
   │  trackUsedThenable   │                          │  processChildContext   │
   │  SuspenseException   │   ┌────────────────────┐ └──────────────────────┘
   └─────────────────────┘   │ ReactFizzCurrentTask │
                             │ + AsyncDispatcher    │  DEV owner / cache
                             └────────────────────┘
   ┌────────────────────────────┐
   │ ReactFizzViewTransition…    │  getViewTransitionName (treeId 기반)
   └────────────────────────────┘
```

엔진은 함수 컴포넌트면 `ReactFizzHooks`의 디스패처를, 클래스면 `ReactFizzClassComponent`+`ReactFizzLegacyContext`를 쓰고, 두 경우 모두 `TreeContext`와 `NewContext`를 통과한다. 클래스 컴포넌트의 생명주기(`constructClassInstance`·`mountClassInstance`) 자체는 6장에서 다루므로 여기서는 레거시 context 부분만 본다.

## 1) ReactFizzHooks — 서버 제약을 가진 Hooks 디스패처

React의 모든 Hook 호출은 `ReactSharedInternals.H`(현재 디스패처)로 위임된다. 6장의 `renderWithHooks`가 컴포넌트를 부르기 직전 이 슬롯을 Fizz용 디스패처로 갈아끼운다.

```js
// ReactFizzServer.js renderWithHooks 진입 직전(주변)
ReactSharedInternals.H = HooksDispatcher;
```

`HooksDispatcher`는 `ReactFizzHooks.js` 맨 아래에 정의된, "서버에서 의미 있는 동작만" 담은 객체다.

```js
export const HooksDispatcher: Dispatcher = supportsClientAPIs
  ? {
      readContext, use, useContext, useMemo, useReducer, useRef, useState,
      useInsertionEffect: noop,
      useLayoutEffect: noop,
      useImperativeHandle: noop,
      useEffect: noop,            // Effects are not run in the server environment.
      ...
      useId,
      useSyncExternalStore,
      ...
    }
  : { /* renderToHTML(markup) 모드: state/effect 훅은 전부 throw */ };
```

핵심 설계가 이 객체 하나에 압축돼 있다.

- **effect 계열은 전부 `noop`**: `useEffect`·`useLayoutEffect`·`useInsertionEffect`·`useImperativeHandle`은 서버에서 실행되지 않으므로 아무것도 하지 않는 빈 함수다. 등록만 무시되고 경고도 없다.
- **두 개의 디스패처를 `supportsClientAPIs`로 가른다**: 기본 SSR(`react-dom/server`)은 위쪽 객체를 쓴다. 반면 `react-markup`(hydration이 전제되지 않는 정적 마크업 전용)은 아래쪽 객체를 쓰는데, 거기서는 `useState`·`useReducer`·`useRef`가 `clientHookNotSupported`로 **즉시 throw**한다. "이 컴포넌트는 절대 hydrate되지 않으니 상태 훅을 쓰면 안 된다"는 제약을 런타임 에러로 강제한다.

### useReducer / useState — "한 번만 도는" 상태

서버에는 시간에 따른 상태 변화가 없다. 그래서 `useState`는 초깃값을 그대로 돌려주는 것이 본질이다. 구현은 `useReducer`에 위임된다.

```js
export function useState<S>(initialState) {
  return useReducer(basicStateReducer, initialState as any);
}
```

`useReducer`는 초기 호출(`!isReRender`)에서 초깃값을 계산해 `workInProgressHook.memoizedState`에 저장하고, `dispatchAction`을 바인딩한 `dispatch`를 만들어 `[state, dispatch]`를 반환한다.

```js
const dispatch = (queue.dispatch = dispatchAction.bind(
  null, currentlyRenderingComponent, queue,
) as any);
return [workInProgressHook.memoizedState, dispatch];
```

여기서 흥미로운 점은 `dispatch`가 **완전히 죽은 함수는 아니라는** 것이다. `dispatchAction`은 "지금 렌더 중인 그 컴포넌트가" 자기 자신에게 dispatch한 경우(=render phase update)만 처리한다.

```js
function dispatchAction(componentIdentity, queue, action) {
  if (componentIdentity === currentlyRenderingComponent) {
    // render phase update — 큐에 쌓고 didScheduleRenderPhaseUpdate 플래그를 켠다
    didScheduleRenderPhaseUpdate = true;
    ...
  } else {
    // 컴포넌트가 이미 반환된 뒤의 업데이트. On the server this is a no-op.
  }
}
```

컴포넌트가 렌더 도중 `setState`를 부르면(초기 상태를 즉시 보정하는 흔한 패턴) `finishHooks`가 그것을 감지해 컴포넌트를 **다시 호출**한다.

```js
export function finishHooks(Component, props, children, refOrContext) {
  while (didScheduleRenderPhaseUpdate) {
    didScheduleRenderPhaseUpdate = false;
    localIdCounter = 0; actionStateCounter = 0; ...
    numberOfReRenders += 1;
    workInProgressHook = null;          // hook 리스트를 처음부터 다시
    children = Component(props, refOrContext);
  }
  resetHooksState();
  return children;
}
```

즉 서버에도 "렌더 단계 재실행"은 있다 — 다만 클라이언트처럼 다음 프레임이 아니라, **같은 동기 패스 안에서** 안정 상태에 수렴할 때까지 반복한다. `RE_RENDER_LIMIT = 25`와 `numberOfReRenders`가 무한 루프를 막는다(`dispatchAction`이 한도 초과 시 "Too many re-renders"를 던진다).

### 서버에서 의미가 바뀌는 훅들

여러 훅은 서버에서 "안전한 정적 값"이나 "throw"로 대체된다.

```js
function useTransition() {
  return [false, unsupportedStartTransition];   // isPending=false 고정
}
function useDeferredValue<T>(value, initialValue) {
  return initialValue !== undefined ? initialValue : value;  // 지연 없음
}
function useOptimistic<S, A>(passthrough, reducer) {
  return [passthrough, unsupportedSetOptimisticState];  // 낙관 상태 변경 불가
}
function useSyncExternalStore<T>(subscribe, getSnapshot, getServerSnapshot) {
  if (getServerSnapshot === undefined) {
    throw new Error('Missing getServerSnapshot, which is required for server-rendered content. ...');
  }
  return getServerSnapshot();   // 서버 스냅샷만 읽는다
}
```

`useTransition`은 항상 `isPending=false`를 주고, `startTransition`을 부르면 throw한다. `useSyncExternalStore`는 구독을 설정하지 않고 `getServerSnapshot()`만 읽으며, 그게 없으면 에러로 "클라이언트 렌더링으로 폴백하라"고 알린다. `useDeferredValue`는 첫 패스이므로 `initialValue`(있으면) 또는 값 그대로를 돌려준다. 이 정적 대체가 "서버는 한 순간(initial)만 그린다"는 의미를 훅 단위로 구현한 것이다.

### useId — 트리 위치 + 로컬 카운터

`useId`는 서버·클라이언트가 **반드시 같은 문자열**을 만들어야 하는, hydration의 핵심 훅이다. Fizz는 두 좌표를 합쳐 ID를 만든다 — (a) 트리에서의 위치(`TreeContext`, 아래 2절), (b) 한 컴포넌트 안에서 몇 번째 `useId`인지(`localIdCounter`).

```js
function useId(): string {
  const task: Task = currentlyRenderingTask as any;
  const treeId = getTreeId(task.treeContext);
  const resumableState = currentResumableState;
  if (resumableState === null) { throw new Error('Invalid hook call. ...'); }
  const localId = localIdCounter++;
  return makeId(resumableState, treeId, localId);
}
```

`getTreeId`가 트리 경로를 base-32 문자열로 주고, `localIdCounter++`가 같은 컴포넌트 내 순번을 더한다. 실제 문자열 조립은 호스트 config의 `makeId`(DOM fork)다.

```js
// react-dom-bindings/src/server/ReactFizzConfigDOM.js
export function makeId(resumableState, treeId, localId): string {
  const idPrefix = resumableState.idPrefix;
  let id = '_' + idPrefix + 'R_' + treeId;
  if (localId > 0) { id += 'H' + localId.toString(32); }  // 같은 컴포넌트의 2번째+ useId
  return id + '_';
}
```

`_«prefix»R_«treeId»«H로컬»_` 형태다. `idPrefix`는 같은 페이지에 여러 React 루트가 있을 때 충돌을 막고, `treeId`가 트리 위치를, `H...`가 컴포넌트 내 순번을 담는다. 클라이언트 reconciler가 같은 트리를 같은 순서로 걸으면 동일한 `treeId`·`localId`가 나오므로 ID가 일치한다. 한편 `checkDidRenderIdHook()`(=`localIdCounter !== 0`)은 6장의 엔진이 "이 컴포넌트가 ID를 만들었으니 트리 슬롯을 materialize해야 한다"를 판단하는 데 쓰인다.

### useActionState — 서버 액션과 MPA 폼

`useActionState`(구 `useFormState`)는 지원 모듈 중 가장 복잡하다. 서버 액션(`action.$$FORM_ACTION`이 함수)일 때, JS 없이 폼이 제출되는 MPA(progressive enhancement) 시나리오를 지원해야 하기 때문이다. 핵심만 보면:

```js
const postbackActionState = getFormState(request);
...
if (isSignatureEqual.call(action, postbackReferenceId, postbackBoundArity)) {
  nextPostbackStateKey = createPostbackActionStateKey(permalink, componentKeyPath, actionStateHookIndex);
  if (postbackKey === nextPostbackStateKey) {
    actionStateMatchingIndex = actionStateHookIndex;   // 이 훅이 폼 제출과 매칭됨
    state = postbackActionState[0];                     // 제출된 상태를 재사용
  }
}
```

직전 폼 제출(postback)로 받은 상태가 있고, 그 액션 서명(`$$IS_SIGNATURE_EQUAL`)과 키 경로 해시가 일치하면 초깃값 대신 **제출된 상태를 복원**한다. 그래서 JS가 로드되기 전이라도 폼이 "마지막 제출 결과"를 반영한 HTML로 그려진다. 매칭 인덱스(`actionStateMatchingIndex`)와 카운트는 `getActionStateCount`/`getActionStateMatchingIndex`로 엔진에 전달돼 스트림에 마커로 새겨진다. (와이어 포맷·서버 참조 디코딩은 Flight Reply 쪽 [5장](05-flight-reply-서버-액션-역직렬화.md)과 짝을 이룬다.)

### 모듈 전역 상태와 리셋

`ReactFizzHooks.js`는 클래스 인스턴스가 아니라 **모듈 전역 변수**로 현재 렌더 상태를 들고 있다(`currentlyRenderingComponent`·`firstWorkInProgressHook`·`localIdCounter`…). 한 번에 한 컴포넌트만 렌더하므로 가능한 구조다. 진입은 `prepareToUseHooks`가, 정상 종료는 `finishHooks → resetHooksState`가, 에러 시 정리는 `resetHooksState`가 담당한다. `task.thenableState`를 통한 thenable 복원도 여기서 시작된다(아래 4절).

## 2) ReactFizzTreeContext — 트리 위치를 비트로 인코딩

`useId`가 필요로 하는 "트리에서의 위치"는 `ReactFizzTreeContext.js`가 만든다. ID는 **노드의 트리 위치를 이진수로 표현한 base-32 문자열**이다. 트리가 자식 여럿으로 갈라질 때마다, 현재 레벨에서의 자식 위치를 나타내는 비트를 왼쪽에 덧붙인다.

```
     00101       00010001011010101
     ╰─┬─╯       ╰───────┬───────╯
  Fork 5 of 20       Parent id
```

`Task`는 `treeContext: {id, overflow}`를 들고 다닌다. 6장의 `renderChildrenArray`가 자식 배열을 돌 때 매 자식마다 `pushTreeContext`로 위치를 누적하고, 끝나면 부모 값으로 되돌린다.

```js
// ReactFizzServer.js renderChildrenArray (주변)
const prevTreeContext = task.treeContext;
...
task.treeContext = pushTreeContext(prevTreeContext, totalChildren, i);
renderNode(...);
...
task.treeContext = prevTreeContext;   // 복원
```

`pushTreeContext`는 `index+1`(슬롯, 1-indexed)을 `totalChildren`을 표현하는 데 필요한 비트 폭만큼 시프트해 기존 id 위에 얹는다.

```js
export function pushTreeContext(baseContext, totalChildren, index) {
  ...
  const slot = index + 1;                                  // 1-indexed (0번 슬롯=부모와 구분 불가 방지)
  const length = getBitLength(totalChildren) + baseLength;
  if (length > 30) { /* 30비트 초과 → overflow 문자열로 일부를 떼어낸다 */ }
  else {
    const newBits = slot << baseLength;
    const id = newBits | baseId;
    return { id: (1 << length) | id, overflow: baseOverflow };
  }
}
```

설계 디테일 둘이 주석에 박혀 있다. **슬롯이 1-indexed인 이유**는 0번이면 부모 id와 비트열이 같아져 구분이 안 되기 때문이고, **leading 1**(`1 << length`)은 "여기까지가 시퀀스 끝"을 표시해 앞쪽 0들을 잃지 않게 한다. 비트 폭이 30을 넘으면(`length > 30`) 비트 연산 안전 범위를 벗어나므로, 5비트(=base-32 한 글자) 단위로 잘라 `overflow` 문자열로 옮기는 느린 경로를 탄다. `getTreeId`가 leading bit를 떼고 `id.toString(32) + overflow`로 최종 문자열을 만든다.

자식이 하나뿐이고 `useId`를 쓰지 않는 노드는 비트를 할당하지 않고 **투명하게 건너뛴다**(주석의 Indirection 예시). 하지만 id를 materialize하는 노드는 건너뛸 수 없어, 단일 슬롯 레벨을 새로 연다. 이 규칙 덕분에 서버·클라이언트가 같은 트리를 같은 방식으로 걸으면 ID가 결정론적으로 일치한다.

## 3) ReactFizzNewContext — 동기 패스의 context 스택

`createContext`로 만든 새 context(Provider/consumer)는 `ReactFizzNewContext.js`가 처리한다. Fizz는 한 번에 하나의 작업만 동기로 진행하므로, context 읽기를 **공짜로** 만들기 위해 영리한 트릭을 쓴다 — context의 `_currentValue` 필드를 **직접 변경(mutate)** 하고, 읽기는 그 필드를 그냥 읽는다.

```js
export function readContext<T>(context) {
  const value = isPrimaryRenderer ? context._currentValue : context._currentValue2;
  return value;
}
```

대신 작업 사이를 오갈 때(Suspense로 멈췄다 다른 task를 재개할 때) `_currentValue`를 올바른 값으로 **복원**해야 한다. 이를 위해 provider마다 역방향 링크드 리스트 노드(`ContextNode`: parent·depth·parentValue·value)를 만들어 "현재 활성 스냅샷"을 추적한다.

```js
export function pushProvider<T>(context, nextValue): ContextSnapshot {
  let prevValue;
  if (isPrimaryRenderer) {
    prevValue = context._currentValue;
    context._currentValue = nextValue;     // 전역 필드를 즉시 갱신
  } else { /* _currentValue2 (secondary renderer) */ }
  const newNode = { parent: currentActiveSnapshot, depth: ..., context, parentValue: prevValue, value: nextValue };
  currentActiveSnapshot = newNode;
  return newNode;
}
```

`Task`는 자신이 속한 context 스냅샷(`task.context`)을 기억한다. 엔진이 한 작업을 시작할 때 `switchContext(task.context)`를 부르면, 현재 활성 스냅샷에서 목표 스냅샷으로 **두 트리의 최근 공통 조상을 찾아** 그 사이만 pop/push한다.

```js
export function switchContext(newSnapshot) {
  const prev = currentActiveSnapshot;
  const next = newSnapshot;
  if (prev !== next) {
    if (prev === null)            pushAllNext(next);
    else if (next === null)       popAllPrevious(prev);
    else if (prev.depth === next.depth) popToNearestCommonAncestor(prev, next);
    else if (prev.depth > next.depth)   popPreviousToCommonLevel(prev, next);
    else                          popNextToCommonLevel(prev, next);
    currentActiveSnapshot = next;
  }
}
```

깊이를 맞춘 뒤 공통 조상까지 거슬러 올라가며 `popNode`(부모 값 복원)하고, 돌아오는 길에 `pushNode`(새 값 적용)한다. 깊이가 다르면 깊은 쪽을 먼저 끌어올린다. 이 "공통 조상까지만 갈아끼우기"가 작업 전환 비용을 최소화한다. 핵심 거래는 명확하다 — **읽기를 O(1)로 만드는 대신, 작업 전환 때 스택을 복원하는 비용을 치른다.** 주석대로 "읽히지 않는 context까지 갱신"하는 손해를 감수하고 읽기를 싸게 만든 것이다.

`isPrimaryRenderer`(config fork)는 한 페이지에서 두 React 렌더러가 같은 context를 공유할 때를 위해 `_currentValue`/`_currentValue2` 두 슬롯을 가른다. DEV에서는 `_currentRenderer` 시질로 "동시에 같은 provider를 렌더하는 다중 렌더러"를 감지해 경고한다.

## 4) ReactFizzThenable — use와 Suspense의 추적

`use(promise)`나 데이터 fetch가 아직 안 끝난 promise를 만나면, Fizz는 작업을 **멈췄다가**(suspend) promise가 풀리면 재개해야 한다. `ReactFizzThenable.js`가 그 promise를 추적한다. (멈춤·재개·`pingTask`로의 복귀 같은 **엔진 측 흐름**은 [6장](06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md)·[7장](07-fizz-suspense-스트리밍과-resume-replay.md)이 다룬다. 여기서는 promise 자료구조만 본다.)

`ThenableState`는 컴포넌트가 만난 thenable들의 배열이다. `useId`처럼 인덱스 순서로 재현된다.

```js
export function trackUsedThenable<T>(thenableState, thenable, index): T {
  const previous = thenableState[index];
  if (previous === undefined) { thenableState.push(thenable); }
  else if (previous !== thenable) { thenable.then(noop, noop); thenable = previous; } // 재시도 시 이전 것 재사용
  switch (thenable.status) {
    case 'fulfilled': return thenable.value;     // 이미 풀림 → 값 즉시 반환
    case 'rejected':  throw thenable.reason;     // 거부됨 → 에러 throw
    default: {
      // pending: status/value를 채울 리스너를 붙이고 ...
      suspendedThenable = thenable;
      throw SuspenseException;                    // 작업 루프를 풀기 위한 불투명 신호
    }
  }
}
```

React는 promise에 `status`/`value`/`reason` expando를 붙여 **동기적으로 풀린 값을 꺼낸다**. 이미 `fulfilled`면 즉시 값을 반환하고, `rejected`면 throw, `pending`이면 리스너를 달고 `SuspenseException`을 던진다. 이 예외는 **진짜 에러가 아니라** 호출 스택을 풀기 위한 구현 디테일이다 — 그래서 thenable 자체가 아닌 불투명한 `SuspenseException`을 던져 userspace의 `try/catch`에 잡히지 않게 한다. 실제 thenable은 작업 루프가 `getSuspendedThenable()`로 따로 꺼낸다.

```js
export const SuspenseException: mixed = new Error(
  "Suspense Exception: This is not a real error! It's an implementation detail of `use` ...");
```

`ReactFizzHooks`의 `unwrapThenable`이 이 모듈을 호출하는 진입점이다 — `thenableIndexCounter`로 인덱스를 매겨 `trackUsedThenable`에 넘긴다. 재개 시 같은 컴포넌트를 다시 돌리면, 이미 풀린 thenable은 같은 인덱스에서 `fulfilled` 값을 즉시 돌려주므로 그 지점부터 매끄럽게 이어진다.

> 주석이 밝히듯 이 파일은 `ReactFiberThenable`(reconciler)·`ReactFlightThenable`(Flight)과 형제다. 세 환경이 같은 thenable 추적 알고리즘을 각자 포크해 쓴다. DEV 전용 `captureSuspendedCallSite`·`ensureSuspendableThenableStateDEV`는 abort 시 디버그 스택을 보존하기 위한 보조다.

## 5) ReactFizzComponentStack — 에러·DEV 스택

에러 경계나 DEV 경고가 "어느 컴포넌트에서 났는가"를 보여줄 때, `ReactFizzComponentStack.js`가 그 텍스트를 만든다. `Task`는 `componentStack: ComponentStackNode | null`(부모 포인터를 가진 단방향 리스트)을 들고 다니고, 렌더가 한 단계 내려갈 때마다 노드가 쌓인다.

```js
export function getStackByComponentStackNode(componentStack): string {
  let info = '';
  let node = componentStack;
  do {
    info += describeComponentStackByType(node.type);
    node = node.parent;
  } while (node);
  return info;
}
```

`describeComponentStackByType`이 노드 타입별로 한 프레임 문자열을 만든다. 문자열이면 내장 엘리먼트(`describeBuiltInComponentFrame`), 함수면 클래스 여부(`shouldConstruct`)에 따라 클래스/함수 프레임, 객체면 `$$typeof`로 `forwardRef`·`memo`·`lazy`를 분기한다.

```js
function describeComponentStackByType(type): string {
  if (typeof type === 'string') return describeBuiltInComponentFrame(type);
  if (typeof type === 'function')
    return shouldConstruct(type) ? describeClassComponentFrame(type) : describeFunctionComponentFrame(type);
  if (typeof type === 'object' && type !== null) {
    switch (type.$$typeof) {
      case REACT_FORWARD_REF_TYPE: return describeFunctionComponentFrame(type.render);
      case REACT_MEMO_TYPE:        return describeFunctionComponentFrame(type.type);
      case REACT_LAZY_TYPE:        /* init() 후 재귀 */ ...
    }
  }
  ...
}
```

DEV 전용 `getOwnerStackByComponentStackNodeInDev`는 다른 스택을 만든다 — "지금 실행 중인" 스택이 아니라 **각 엘리먼트가 생성된(owner) 위치**의 스택이다. Server Component는 `debugStack`을, Client Component는 `node.stack`(`Error` 객체를 lazily 포맷)을 따라 owner 체인을 거슬러 오른다. 이것이 React DevTools가 보여주는 "owner stack"의 서버 측 원천이다.

`currentTaskInDEV`로의 연결은 `ReactFizzCurrentTask.js`(DEV 전용 현재 task 참조)와 `ReactFizzAsyncDispatcher.js`가 담당한다. 후자는 `cache`/owner 조회용 비동기 디스패처인데, 서버 Fizz에서는 cache가 구현돼 있지 않아 `getCacheForType`이 throw하고, DEV의 `getOwner`만 현재 task의 `componentStack`을 돌려준다.

```js
export const DefaultAsyncDispatcher: AsyncDispatcher = { getCacheForType, cacheSignal } as any;
if (__DEV__) {
  DefaultAsyncDispatcher.getOwner = () =>
    currentTaskInDEV === null ? null : currentTaskInDEV.componentStack;
}
```

## 6) ReactFizzLegacyContext — 레거시 context

레거시 context API(`contextTypes`/`childContextTypes`/`getChildContext`)는 `ReactFizzLegacyContext.js`가 처리한다. 클래스 컴포넌트만 쓰는 경로다. 두 함수가 전부다 — 자식에게 줄 마스킹된 context를 뽑는 `getMaskedContext`와, 자식 context를 부모에 병합하는 `processChildContext`.

```js
export function processChildContext(instance, type, parentContext, childContextTypes) {
  if (disableLegacyContext) return parentContext;
  if (typeof instance.getChildContext !== 'function') return parentContext;  // DEV 경고
  const childContext = instance.getChildContext();
  for (const contextKey in childContext) {
    if (!(contextKey in childContextTypes))
      throw new Error(`... key "${contextKey}" is not defined in childContextTypes.`);
  }
  return {...parentContext, ...childContext};
}
```

두 함수 모두 `disableLegacyContext` feature flag가 켜지면 빈 객체/부모 그대로를 반환하는 단락(short-circuit) 경로를 먼저 둔다 — 레거시 API가 단계적으로 제거되고 있기 때문이다. 새 context(`ReactFizzNewContext`)와 달리 값을 전역 필드에 mutate하지 않고, 평범한 객체를 트리로 전달한다.

## 7) ReactFizzViewTransitionComponent — 짧게

`<ViewTransition>`(실험적, `enableViewTransition` 플래그) 처리의 서버 측 조각이다. 핵심은 transition 이름을 `treeId` 기반으로 만들어, 서버·클라이언트가 같은 이름을 갖게 하는 것이다.

```js
export function getViewTransitionName(props, treeContext, resumableState): string {
  if (props.name != null && props.name !== 'auto') return props.name;  // 명시 이름 우선
  const treeId = getTreeId(treeContext);
  return makeId(resumableState, treeId, 0);   // useId와 같은 ID 체계 재사용
}
```

이름이 `auto`(또는 없음)면 `useId`와 똑같은 `getTreeId`+`makeId` 조합으로 안정적인 이름을 생성한다. `getViewTransitionClassName`은 default/event 클래스를 `'none'`·`'auto'` 우선순위 규칙으로 합친다. 이 컴포넌트의 렌더 분기 자체는 6장 `renderElement`가 다룬다.

## 설계 포인트 / 확장점

- **디스패처 교체로 환경을 가른다.** 같은 `useState` 호출이 reconciler에서는 Fiber 훅으로, Fizz에서는 `ReactFizzHooks.HooksDispatcher`로 간다. 슬롯 하나(`ReactSharedInternals.H`)를 갈아끼우는 것이 전부다. effect=noop, transition=정적값, 상태=단일 패스라는 "서버의 의미"가 이 객체에 응축돼 있다.
- **`supportsClientAPIs`로 마크업 모드를 한 번 더 가른다.** hydration이 없는 `react-markup`은 상태 훅을 throw로 막아, 절대 동작하지 않을 코드를 빌드가 아닌 런타임에 차단한다.
- **결정론적 ID가 hydration의 토대.** `TreeContext`(트리 위치) + `localIdCounter`(컴포넌트 내 순번) + `idPrefix`(루트 구분)의 합성이 서버·클라이언트 ID 일치를 보장한다. `ViewTransition` 이름도 같은 체계를 재사용한다.
- **context 읽기 O(1) ↔ 전환 비용의 거래.** `NewContext`는 `_currentValue`를 직접 mutate해 읽기를 공짜로 만들고, 작업 전환 시 `switchContext`가 공통 조상까지만 스택을 복원한다. Suspense로 작업이 인터리브되는 Fizz에 맞춘 설계다.
- **`SuspenseException`은 제어 흐름이지 에러가 아니다.** thenable 대신 불투명 값을 던져 userspace `try/catch`를 우회하고, 실제 thenable은 `getSuspendedThenable`로 따로 회수한다. `ReactFiberThenable`·`ReactFlightThenable`과 형제 포크다.
- **호스트 의존은 `makeId` 하나로 좁다.** 지원 모듈 대부분은 호스트 무관이고, ID 문자열 조립만 `ReactFizzConfig`(DOM fork의 `makeId`)에 위임한다. fork 메커니즘은 [1장](01-공유-기반-호스트-설정과-스트림-경계.md) 참고.

## 정리

Fizz가 컴포넌트를 서버에서 "한 번" 렌더하려면, 클라이언트의 Hooks·context·Suspense를 서버 의미로 재구현한 지원 런타임이 필요하다. `ReactFizzHooks`는 effect를 noop으로, transition을 정적값으로, 상태를 단일 동기 패스로 바꾼 디스패처를 제공한다. `useId`는 `ReactFizzTreeContext`가 만든 트리 위치 비트열과 로컬 카운터를 `makeId`로 합쳐 서버·클라이언트가 일치하는 ID를 만든다. `ReactFizzNewContext`는 `_currentValue`를 직접 갱신해 읽기를 공짜로 만들고 작업 전환 때 `switchContext`로 스택을 복원하며, 레거시 context는 `ReactFizzLegacyContext`가 객체 병합으로 처리한다. `ReactFizzThenable`은 `use`가 만난 promise를 추적해 `SuspenseException`으로 작업을 멈췄다 재개하고, `ReactFizzComponentStack`(+`CurrentTask`/`AsyncDispatcher`)이 에러·DEV 스택을 만든다. 이 모듈들이 엮여 6·7장의 엔진 본체가 "컴포넌트 한 번 호출"을 실제로 성립시킨다.
