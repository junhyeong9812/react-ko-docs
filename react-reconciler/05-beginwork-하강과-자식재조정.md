# 05. beginWork — 트리 하강, 자식 재조정, Context 전파

> React 19.3.0 (main 브랜치) 기준
> 핵심 소스: `packages/react-reconciler/src/ReactFiberBeginWork.js` · `packages/react-reconciler/src/ReactChildFiber.js` · `packages/react-reconciler/src/ReactFiberNewContext.js`

## 무엇을 / 왜

work loop는 fiber 트리를 깊이 우선으로 순회한다. 각 fiber에서 **내려갈 때(하강)** 부르는 함수가 `beginWork`, **올라올 때(상승)** 부르는 함수가 `completeWork`다. 이 챕터는 그 절반, **하강 단계**를 다룬다.

`beginWork`가 한 fiber에서 하는 일은 본질적으로 세 가지다.

1. **WorkTag별로 컴포넌트를 "렌더"한다.** FunctionComponent면 함수를 호출하고, HostComponent면 `props.children`을 읽는다. 결과는 항상 **다음 자식 엘리먼트(`nextChildren`)** — 즉 `React.createElement`가 만든 가벼운 객체들이다.
2. **그 엘리먼트를 자식 fiber로 변환한다(`reconcileChildren`).** 이전 자식 fiber와 새 엘리먼트를 key로 맞춰보고(diff), 재사용할 건 재사용하고 새로 만들 건 만들고 사라진 건 삭제 예약한다. 여기서 `Placement`(삽입/이동)·`ChildDeletion`(삭제) 플래그가 찍힌다.
3. **일이 없으면 건너뛴다(bailout).** props도 안 바뀌고 예약된 업데이트도 없으면, 서브트리 전체를 재사용하고 빠르게 빠져나간다.

그리고 이 세 가지에 얽힌 가로축이 하나 더 있다 — **Context**. Provider의 `value`가 바뀌면, 그 값을 읽는 소비자(consumer)들은 props가 안 바뀌었어도 다시 렌더돼야 한다. bailout 최적화가 소비자를 건너뛰지 않도록 깨우는 게 `propagateContextChanges`다.

> 이 챕터는 "하강하며 자식을 만든다"에 집중한다. 만든 자식을 호스트 인스턴스로 굳히는 `completeWork`, 플래그를 실제 DOM에 적용하는 커밋, work loop 자체의 순회 구조는 각각 다른 챕터([../react-reconciler/README.md](README.md) 목차 참고)가 다룬다.

## 핵심 모듈 / 타입

세 파일이 역할을 나눠 갖는다.

```
┌───────────────────────────────────────────────────────────────────┐
│  ReactFiberBeginWork.js                                            │
│   beginWork()                  WorkTag 디스패치 + bailout 게이트   │
│   updateFunctionComponent()    renderWithHooks → nextChildren      │
│   updateHostComponent()        props.children → nextChildren       │
│   updateContextProvider()      pushProvider + reconcileChildren    │
│   reconcileChildren()  ───────┐  current 유무로 두 reconciler 선택 │
│   bailoutOnAlreadyFinishedWork()│ 서브트리 재사용 / 자식 clone     │
└─────────────────────────────────┼─────────────────────────────────┘
                                  │
        ┌─────────────────────────┴──────────────────────────┐
        ▼                                                     ▼
┌──────────────────────────────────┐   ┌───────────────────────────────┐
│ ReactChildFiber.js               │   │ ReactFiberNewContext.js       │
│  createChildReconciler(track)    │   │  pushProvider/popProvider     │
│   → reconcileChildFibers (update)│   │   스택에 _currentValue 저장    │
│   → mountChildFibers   (mount)   │   │  prepareToReadContext         │
│  reconcileSingleElement()        │   │  readContext() → dependencies  │
│  reconcileChildrenArray()        │   │  propagateContextChanges()    │
│  placeChild()/deleteChild()      │   │   소비자 lanes 마킹            │
│  cloneChildFibers()              │   │  checkIfContextChanged()      │
└──────────────────────────────────┘   └───────────────────────────────┘
```

- **`ReactFiberBeginWork.js`** — 하강의 진입점. `beginWork`가 거대한 `switch (workInProgress.tag)`로 WorkTag마다 전용 `update*` 함수에 위임한다. 모든 `update*` 함수는 끝에서 `reconcileChildren`을 부르고 `workInProgress.child`를 반환한다 — work loop가 이 반환값을 다음 작업 단위로 삼는다.
- **`ReactChildFiber.js`** — 실제 diff 알고리즘. 같은 코드를 **mount용(`mountChildFibers`)**과 **update용(`reconcileChildFibers`)** 두 벌로 인스턴스화한다. 차이는 `shouldTrackSideEffects` 불리언 하나(설계 포인트 절에서 상술).
- **`ReactFiberNewContext.js`** — Provider 값의 스택 푸시/팝, 소비자가 값을 읽을 때 의존성(`dependencies`) 목록을 만드는 일, 그리고 값이 바뀌었을 때 소비자들을 깨우는 전파 로직.

### 상태를 가르는 전역 변수 둘

```
┌────────────────────────────────────────────────────────────────┐
│  didReceiveUpdate   (ReactFiberBeginWork.js)                    │
│    "이 fiber는 props/state/context가 실제로 바뀌었다"           │
│    → false면 bailoutOnAlreadyFinishedWork로 빠진다              │
│                                                                │
│  current === null ?  (각 update* 함수 / reconcileChildren)     │
│    null  = 첫 마운트 → mountChildFibers (부수효과 추적 안 함)   │
│    있음  = 업데이트   → reconcileChildFibers (Placement/Delete) │
└────────────────────────────────────────────────────────────────┘
```

`didReceiveUpdate`는 모듈 전역 플래그다. `beginWork` 진입부에서 props 비교로 한 번 정하고, 렌더 도중 update queue나 context 소비가 "값이 바뀌었다"고 판단하면 `markWorkInProgressReceivedUpdate()`로 `true`가 된다. 이 플래그가 bailout 여부를 가르는 핵심 신호다.

## 동작 흐름

### 흐름 ① — beginWork 한 사이클: 게이트 → 디스패치 → 재조정

`workInProgress` fiber 하나가 들어왔을 때 `beginWork`가 그리는 길이다.

```
 beginWork(current, workInProgress, renderLanes)
      │
      ├─ current !== null  (업데이트)
      │     │
      │     ├ oldProps !== newProps || legacy context 변함?
      │     │     └─ yes → didReceiveUpdate = true ─────────────┐
      │     │                                                    │
      │     └ no → checkScheduledUpdateOrContext(current)        │
      │            ├ 예약 업데이트도 context 변화도 없음          │
      │            │   && DidCapture 아님                        │
      │            │      → didReceiveUpdate = false             │
      │            │      → attemptEarlyBailoutIfNoScheduledUpdate│
      │            │         (스택만 push 하고 자식 clone/스킵)──┼─▶ 조기 종료
      │            └ 있음 → didReceiveUpdate = false (일단)       │
      │                                                          │
      └─ current === null  (첫 마운트) didReceiveUpdate = false  │
                                                                 │
      workInProgress.lanes = NoLanes        ◀──────────────────┘
      │
      ▼  switch (workInProgress.tag)
   ┌──────────────────────────────────────────────────────────┐
   │ FunctionComponent → updateFunctionComponent              │
   │ ClassComponent    → updateClassComponent                 │
   │ HostRoot          → updateHostRoot                       │
   │ HostComponent     → updateHostComponent                  │
   │ ContextProvider   → updateContextProvider                │
   │ ContextConsumer   → updateContextConsumer                │
   │ MemoComponent / SuspenseComponent / Fragment / ...       │
   └──────────────────────────────────────────────────────────┘
      │  각 update*:  (1) 렌더해서 nextChildren 생성
      │               (2) 필요하면 prepareToReadContext / pushProvider
      │               (3) didReceiveUpdate 재확인 → 가능하면 bailout
      ▼
   reconcileChildren(current, workInProgress, nextChildren, renderLanes)
      │   current null → mountChildFibers   (Placement 안 찍음)
      │   current 있음 → reconcileChildFibers (diff + 플래그)
      ▼
   return workInProgress.child     ← work loop의 다음 작업 단위
```

핵심은 **게이트(상단)와 디스패치(하단)가 분리**돼 있다는 점이다. 게이트에서 "이 fiber는 일이 없다"가 확정되면 `switch`에 들어가기도 전에 `attemptEarlyBailoutIfNoScheduledUpdate`로 빠진다. 게이트를 통과하면 WorkTag별 `update*`가 렌더와 재조정을 수행한다.

### 흐름 ② — 한 단계 깊이의 자식 diff (`reconcileChildrenArray`)

`reconcileChildren`이 `reconcileChildFibers`로 들어가 자식이 배열일 때, 핵심 diff가 도는 모습이다. React는 이전 자식 fiber 연결 리스트(`oldFiber → sibling → ...`)와 새 엘리먼트 배열(`newChildren[]`)을 맞춘다.

```
 1차 패스 (인덱스 정렬 가정, 빠른 경로)
   oldFiber, newIdx 를 나란히 전진
   ┌─────────────────────────────────────────────────┐
   │ updateSlot(oldFiber, newChildren[newIdx])        │
   │   key 일치? ─ no  → return null → 루프 break ─────┼─▶ 느린 경로로
   │   key 일치 + type 일치 → fiber 재사용(useFiber)   │
   │   key 일치 + type 다름 → 새 fiber, 옛것 deleteChild│
   │ placeChild(newFiber, lastPlacedIndex, newIdx)    │
   └─────────────────────────────────────────────────┘
        │
        ├ 새 배열 끝에 먼저 도달 → deleteRemainingChildren(나머지 옛 fiber)
        ├ 옛 fiber 먼저 소진     → 남은 new는 전부 createChild (삽입)
        │
        ▼ 둘 다 안 끝남 (이동/재정렬 발생)
 2차 패스 (느린 경로, Map 사용)
   existingChildren = mapRemainingChildren(oldFiber)   // key→fiber 맵
   for 남은 newChildren:
     updateFromMap(map, newChildren[newIdx])  // 맵에서 key로 옛 fiber 검색
       └ 찾음 → 재사용 + map에서 제거
       └ 못찾음 → createChild (삽입)
     placeChild(...)   // lastPlacedIndex 와 비교해 "이동"이면 Placement
   map에 남은 것 전부 → deleteChild (삭제)
```

`reconcileChildrenArray`는 **두 패스**로 동작한다. 1차 패스는 "순서가 거의 그대로"라는 흔한 경우를 위한 빠른 경로로, 앞에서부터 슬롯을 짝지어 본다. key가 어긋나는 순간 break 하고, 남은 자식들을 key→fiber `Map`에 넣은 뒤(2차 패스) 맵 조회로 이동·삽입·삭제를 처리한다. 양끝 탐색(two-ended)을 하지 않는 건 fiber에 backpointer가 없기 때문이라고 코드 주석이 밝힌다(아래 `reconcileChildrenArray` 인용).

## 핵심 함수

### `beginWork` — 게이트와 디스패치

`beginWork`의 업데이트 게이트가 bailout의 1차 관문이다.

```js
if (
  oldProps !== newProps ||
  hasLegacyContextChanged() ||
  // Force a re-render if the implementation changed due to hot reload:
  (__DEV__ ? workInProgress.type !== current.type : false)
) {
  // If props or context changed, mark the fiber as having performed work.
  // This may be unset if the props are determined to be equal later (memo).
  didReceiveUpdate = true;
} else {
  // Neither props nor legacy context changes. Check if there's a pending
  // update or context change.
  const hasScheduledUpdateOrContext = checkScheduledUpdateOrContext(
    current,
    renderLanes,
  );
  if (
    !hasScheduledUpdateOrContext &&
    (workInProgress.flags & DidCapture) === NoFlags
  ) {
    // No pending updates or context. Bail out now.
    didReceiveUpdate = false;
    return attemptEarlyBailoutIfNoScheduledUpdate(
      current,
      workInProgress,
      renderLanes,
    );
  }
  ...
}
```

props 참조가 그대로(`oldProps === newProps`)면 — JSX가 매번 새 props 객체를 만드니 보통은 부모가 리렌더되면 자식 props도 새 객체지만, bailout으로 자식이 clone될 때는 `pendingProps`가 보존돼 같은 참조가 유지된다 — 예약된 업데이트나 context 변화가 있는지(`checkScheduledUpdateOrContext`)만 본다. 둘 다 없고 에러/Suspense 2차 패스(`DidCapture`)도 아니면, 컴포넌트 함수를 **아예 호출하지 않고** `attemptEarlyBailoutIfNoScheduledUpdate`로 빠진다. 이게 "변하지 않은 서브트리는 건드리지 않는다"는 React 성능의 토대다.

게이트 통과 후에는 `workInProgress.lanes = NoLanes`로 이 fiber의 대기 우선순위를 비우고, `switch (workInProgress.tag)`로 WorkTag별 `update*` 함수에 위임한다. 각 분기는 위 흐름도의 매핑 그대로다.

### `updateFunctionComponent` — 렌더해서 nextChildren 만들기

대표적인 `update*` 함수. 함수 컴포넌트를 호출해 자식 엘리먼트를 얻고 재조정으로 넘긴다.

```js
prepareToReadContext(workInProgress, renderLanes);
...
nextChildren = renderWithHooks(
  current,
  workInProgress,
  Component,
  nextProps,
  context,
  renderLanes,
);
hasId = checkDidRenderIdHook();
...
if (current !== null && !didReceiveUpdate) {
  bailoutHooks(current, workInProgress, renderLanes);
  return bailoutOnAlreadyFinishedWork(current, workInProgress, renderLanes);
}
...
// React DevTools reads this flag.
workInProgress.flags |= PerformedWork;
reconcileChildren(current, workInProgress, nextChildren, renderLanes);
return workInProgress.child;
```

순서가 의미를 갖는다. ① `prepareToReadContext`로 이 fiber의 context 의존성 목록을 리셋한다(렌더 중 `useContext`가 다시 채운다). ② `renderWithHooks`가 실제로 컴포넌트 함수를 호출해 `nextChildren`(반환된 JSX)을 얻는다 — 훅 처리는 [Hooks 챕터](README.md)의 영역이다. ③ **렌더를 마치고도** `!didReceiveUpdate`이면(예약된 업데이트는 있었지만 state·context가 실제로는 같은 값을 내놓은 경우) 여전히 bailout으로 빠진다. ④ 그렇지 않으면 `reconcileChildren`으로 자식 fiber를 만들고 첫 자식을 반환한다.

`updateHostComponent`도 구조가 같다 — 다만 "렌더"가 함수 호출이 아니라 `nextProps.children`을 읽는 것이고, 직접 텍스트 자식이면 `nextChildren = null`로 두어 별도 HostText fiber를 만들지 않는 최적화를 한다.

### `reconcileChildren` — 두 reconciler의 갈림길

```js
export function reconcileChildren(
  current: Fiber | null,
  workInProgress: Fiber,
  nextChildren: any,
  renderLanes: Lanes,
) {
  if (current === null) {
    workInProgress.child = mountChildFibers(
      workInProgress,
      null,
      nextChildren,
      renderLanes,
    );
  } else {
    workInProgress.child = reconcileChildFibers(
      workInProgress,
      current.child,
      nextChildren,
      renderLanes,
    );
  }
}
```

분기가 단순하다. `current === null`(첫 마운트)이면 **이전 자식이 없으므로** diff할 게 없다 — `mountChildFibers`는 부수효과를 추적하지 않고 자식을 통째로 만든다. `current`가 있으면(업데이트) `reconcileChildFibers`가 `current.child`(이전 자식 연결 리스트)와 `nextChildren`을 비교한다. 두 함수는 **같은 알고리즘의 다른 인스턴스**다(설계 포인트 절).

### `reconcileChildrenArray` — key 매칭과 `lastPlacedIndex`

배열 자식 diff의 본체. 두 패스 구조는 흐름도 ②에서 봤고, 여기서는 **이동 판정**이 핵심이다.

```js
let oldFiber = currentFirstChild;
let lastPlacedIndex = 0;
let newIdx = 0;
let nextOldFiber = null;
for (; oldFiber !== null && newIdx < newChildren.length; newIdx++) {
  ...
  const newFiber = updateSlot(returnFiber, oldFiber, newChildren[newIdx], lanes);
  if (newFiber === null) {
    ...
    break;
  }
  if (shouldTrackSideEffects) {
    if (oldFiber && newFiber.alternate === null) {
      // We matched the slot, but we didn't reuse the existing fiber, so we
      // need to delete the existing child.
      deleteChild(returnFiber, oldFiber);
    }
  }
  lastPlacedIndex = placeChild(newFiber, lastPlacedIndex, newIdx);
  ...
}
```

`updateSlot`이 같은 슬롯의 옛 fiber와 새 엘리먼트를 key로 맞춰본다. key가 같으면 `updateElement`로 진행하고(같은 type이면 fiber를 `useFiber`로 재사용해 `alternate`가 채워진다), 다르면 `null`을 반환해 빠른 경로를 끝낸다. `newFiber.alternate === null`은 "재사용 못 하고 새로 만들었다"는 뜻이라 옛 fiber를 삭제 예약한다.

이동 여부는 `placeChild`가 `lastPlacedIndex`로 판정한다.

```js
function placeChild(
  newFiber: Fiber,
  lastPlacedIndex: number,
  newIndex: number,
): number {
  newFiber.index = newIndex;
  ...
  const current = newFiber.alternate;
  if (current !== null) {
    const oldIndex = current.index;
    if (oldIndex < lastPlacedIndex) {
      // This is a move.
      newFiber.flags |= Placement | PlacementDEV;
      return lastPlacedIndex;
    } else {
      // This item can stay in place.
      return oldIndex;
    }
  } else {
    // This is an insertion.
    newFiber.flags |= Placement | PlacementDEV;
    return lastPlacedIndex;
  }
}
```

`lastPlacedIndex`는 "지금까지 제자리를 지킨 가장 큰 옛 인덱스"다. 재사용된 fiber의 옛 인덱스(`oldIndex`)가 이 값보다 작으면, 그 노드는 앞으로 끌려가야 하므로 `Placement`(이동) 플래그를 받는다. 크거나 같으면 제자리에 둘 수 있어 `lastPlacedIndex`를 그 값으로 올린다. **새로 만든 fiber(`alternate === null`)는 항상 `Placement`(삽입)다.** 이 알고리즘 덕에 "리스트 끝에 추가"는 이동 0번, "맨 앞에 삽입"은 뒤따르는 모두가 이동 — 이게 안정적인 key가 성능에 중요한 이유다.

key가 어긋나 2차 패스로 넘어가면 `mapRemainingChildren`이 남은 옛 fiber를 `key`(없으면 `index`) 기준 `Map`으로 만들고, `updateFromMap`이 새 엘리먼트의 key로 옛 fiber를 끌어와 재사용한다. 끝까지 맵에 남은 fiber는 사라진 것이므로 `existingChildren.forEach(child => deleteChild(...))`로 일괄 삭제 예약된다.

### `reconcileSingleElement` — 단일 자식의 key 일치 탐색

자식이 배열이 아니라 단일 엘리먼트일 때다(흔한 경우).

```js
const key = element.key;
let child = currentFirstChild;
while (child !== null) {
  if (child.key === key || (enableOptimisticKey && child.key === REACT_OPTIMISTIC_KEY)) {
    const elementType = element.type;
    ...
    if (child.elementType === elementType || ...) {
      deleteRemainingChildren(returnFiber, child.sibling);
      const existing = useFiber(child, element.props);
      ...
      return existing;            // 재사용
    }
    // Didn't match.
    deleteRemainingChildren(returnFiber, child);
    break;
  } else {
    deleteChild(returnFiber, child);
  }
  child = child.sibling;
}
...
const created = createFiberFromElement(element, returnFiber.mode, lanes);
```

이전 자식들을 형제 방향으로 훑으며 **key가 같은** fiber를 찾는다. 찾았고 type까지 같으면, 나머지 형제를 전부 삭제(`deleteRemainingChildren(child.sibling)`)하고 그 fiber를 `useFiber`로 재사용한다. key는 같은데 type이 다르면 그 fiber 이하를 모두 삭제하고 break — 새로 만든다. key가 다른 형제들은 지나가며 `deleteChild`로 삭제 예약된다. 못 찾으면 `createFiberFromElement`로 새 fiber를 만든다. 단일 자식이라 이동 개념이 없고, 호출부에서 `placeSingleChild`가 새 fiber에만 `Placement`를 찍는다.

### `bailoutOnAlreadyFinishedWork` — 서브트리 재사용과 lazy context 점검

bailout이 확정됐을 때 자식을 어떻게 처리할지 정한다.

```js
markSkippedUpdateLanes(workInProgress.lanes);

// Check if the children have any pending work.
if (!includesSomeLane(renderLanes, workInProgress.childLanes)) {
  if (current !== null) {
    // Before bailing out, check if there are any context changes in
    // the children.
    lazilyPropagateParentContextChanges(current, workInProgress, renderLanes);
    if (!includesSomeLane(renderLanes, workInProgress.childLanes)) {
      return null;
    }
  } else {
    return null;
  }
}

// This fiber doesn't have work, but its subtree does. Clone the child
// fibers and continue.
cloneChildFibers(current, workInProgress);
return workInProgress.child;
```

`childLanes`에 이번 렌더 레인이 없으면 자식들도 일이 없다 — 하지만 **곧장 끊지 않는다.** context는 게으르게 전파되므로, `lazilyPropagateParentContextChanges`로 "내 위의 Provider 중 값이 바뀐 게 있나, 있으면 내 서브트리의 소비자를 깨워라"를 먼저 확인한다. 그래도 자식 일이 없으면 `null`을 반환해 work loop가 이 fiber에서 형제로 넘어가게 한다(서브트리 통째 스킵). 자식에 일이 있으면 `cloneChildFibers`로 자식 fiber만 얕게 복제하고 첫 자식을 반환한다 — 이 fiber 자신은 재렌더하지 않지만 자식은 방문한다.

### `updateContextProvider`와 Context 전파

Provider의 begin 단계는 의외로 짧다.

```js
function updateContextProvider(current, workInProgress, renderLanes) {
  const context: ReactContext<any> = workInProgress.type;
  const newProps = workInProgress.pendingProps;
  const newValue = newProps.value;
  ...
  pushProvider(workInProgress, context, newValue);

  const newChildren = newProps.children;
  reconcileChildren(current, workInProgress, newChildren, renderLanes);
  return workInProgress.child;
}
```

`pushProvider`가 context의 현재 값을 스택에 쌓고 `context._currentValue`를 새 값으로 바꾼다(아래 인용). 그게 전부다 — **여기서는 소비자에게 변화를 능동적으로 알리지 않는다.** 소비자 깨우기는 게으르게(lazy), 자식들이 하강하다 bailout하려 할 때 일어난다.

```js
export function pushProvider<T>(providerFiber, context, nextValue): void {
  if (isPrimaryRenderer) {
    push(valueCursor, context._currentValue, providerFiber);
    context._currentValue = nextValue;
    ...
  } else {
    push(valueCursor, context._currentValue2, providerFiber);
    context._currentValue2 = nextValue;
    ...
  }
}
```

`isPrimaryRenderer`(주 렌더러: React DOM)는 `_currentValue`를, 보조 렌더러(같은 트리에 끼어든 다른 reconciler)는 `_currentValue2`를 쓴다 — 한 context 객체를 두 렌더러가 공유할 때 값이 섞이지 않게 하는 fork 슬롯이다. `completeWork`에서 같은 fiber를 빠져나올 때 `popProvider`가 스택에서 옛 값을 꺼내 복원한다.

소비자 쪽은 렌더 중 `readContext`로 의존성을 등록한다.

```js
function readContextForConsumer<T>(consumer, context): T {
  const value = isPrimaryRenderer ? context._currentValue : context._currentValue2;
  const contextItem = {
    context: (context: any),
    memoizedValue: value,
    next: null,
  };
  if (lastContextDependency === null) {
    ...
    consumer.dependencies = {lanes: NoLanes, firstContext: contextItem, ...};
    consumer.flags |= NeedsPropagation;
  } else {
    lastContextDependency = lastContextDependency.next = contextItem;
  }
  return value;
}
```

값을 읽으면서 그 시점의 값(`memoizedValue`)을 fiber의 `dependencies.firstContext` 연결 리스트에 기록해 둔다. 나중에 "이 소비자가 본 값이 지금 값과 다른가"를 비교할 근거다.

### `propagateContextChanges` — 소비자 깨우기

값이 바뀐 Provider 아래에서 소비자를 찾아 lanes를 마킹하는 본체다. `lazilyPropagateParentContextChanges`(bailout 직전 호출)가 먼저 **위로** 올라가며 값이 바뀐 Provider를 모으고(`propagateParentContextChanges`), 모인 context들로 이 함수가 **아래로** 내려간다.

```js
const list = fiber.dependencies;
if (list !== null) {
  nextFiber = fiber.child;
  let dep = list.firstContext;
  findChangedDep: while (dep !== null) {
    const dependency = dep;
    const consumer = fiber;
    findContext: for (let i = 0; i < contexts.length; i++) {
      const context: ReactContext<T> = contexts[i];
      if (dependency.context === context) {
        // Match! Schedule an update on this fiber.
        consumer.lanes = mergeLanes(consumer.lanes, renderLanes);
        const alternate = consumer.alternate;
        if (alternate !== null) {
          alternate.lanes = mergeLanes(alternate.lanes, renderLanes);
        }
        scheduleContextWorkOnParentPath(consumer.return, renderLanes, workInProgress);
        if (!forcePropagateEntireTree) {
          nextFiber = null;
        }
        break findChangedDep;
      }
    }
    dep = dependency.next;
  }
}
```

각 fiber의 `dependencies` 목록을 바뀐 context 배열과 대조한다. 일치하면 그 소비자 fiber의 `lanes`에 `renderLanes`를 합쳐 "이 fiber는 이번에 일이 있다"고 표시하고(alternate에도 동일), `scheduleContextWorkOnParentPath`로 **소비자에서 Provider까지의 조상 경로 `childLanes`를 모두 갱신**한다 — 그래야 위에서 bailout한 조상들이 "자식에 일이 생겼다"를 알고 `cloneChildFibers`로 자식을 방문한다. 이렇게 마킹된 소비자는 다음에 `beginWork`에 도달할 때 `checkScheduledUpdateOrContext`(또는 `checkIfContextChanged`)에서 걸려 bailout하지 않고 재렌더된다.

`forcePropagateEntireTree`가 핵심 분기다. **lazy 전파**(기본, `false`)에서는 소비자를 찾으면 그 자식으로는 더 안 내려간다(`nextFiber = null`) — 어차피 렌더하며 방문할 거니까. **eager 전파**(`true`)는 서브트리를 끝까지 훑는다. 후자는 지금 렌더에서 방문하지 않을 deferred 트리(Suspense·Offscreen fallback)나 Cache 컴포넌트처럼, "나중에 다시 방문할 때는 누가 바뀌었는지 잊어버릴" 경우에 쓴다. dehydrated Suspense·fallback 트리를 보수적으로 마킹하는 특수 분기들(코드의 `DehydratedFragment`·`SuspenseComponent` 케이스)이 같은 함수 안에 있다.

마지막으로 소비자 begin 단계의 최종 확인이 `checkIfContextChanged`다.

```js
export function checkIfContextChanged(currentDependencies: Dependencies): boolean {
  let dependency = currentDependencies.firstContext;
  while (dependency !== null) {
    const newValue = isPrimaryRenderer
      ? dependency.context._currentValue
      : dependency.context._currentValue2;
    const oldValue = dependency.memoizedValue;
    if (!is(newValue, oldValue)) {
      return true;
    }
    dependency = dependency.next;
  }
  return false;
}
```

소비자가 예전에 기록해 둔 `memoizedValue`와 현재 `_currentValue`를 `Object.is`로 비교한다. 하나라도 다르면 `true` — `checkScheduledUpdateOrContext`가 이걸 호출해 "props는 그대로지만 context가 바뀌었으니 bailout 금지"를 판정한다.

## 설계 포인트 / 확장점

- **mount/update reconciler는 fork가 아니라 같은 코드의 두 인스턴스.** `createChildReconciler(shouldTrackSideEffects)`를 `true`/`false`로 두 번 호출해 `reconcileChildFibers`·`mountChildFibers`를 만든다. `shouldTrackSideEffects`가 `false`면 `deleteChild`·`placeChild`가 `Placement`/`ChildDeletion` 플래그를 찍지 않는다 — 첫 마운트는 트리 전체가 새것이라 부수효과를 추적할 필요 없이 단번에 붙이면 되기 때문(`reconcileChildren`의 주석). 주석이 밝히듯 "각 경로를 따로 최적화하려고 일부러 코드를 복제"한 구조다.
- **bailout은 3중 게이트.** ① `beginWork` 진입부(props 동일 + 예약/context 없음) → 컴포넌트 함수 호출 자체를 건너뜀. ② 렌더 후 `!didReceiveUpdate`(memo·동일 state) → `bailoutOnAlreadyFinishedWork`. ③ `childLanes`까지 비면 서브트리 통째 스킵(`return null`). 단계가 깊을수록 더 많은 일을 한 뒤 빠진다.
- **Context 전파는 게으르다(lazy).** 옛 React는 `updateContextProvider`에서 값이 바뀌면 즉시 서브트리를 훑어 소비자를 깨웠다. 지금은 `pushProvider`로 값만 바꾸고, 자식이 하강하다 bailout하려는 순간(`bailoutOnAlreadyFinishedWork` → `lazilyPropagateParentContextChanges`) 비로소 위로 올라가 바뀐 Provider를 찾아 전파한다. 능동(eager) 전파인 `propagateContextChange`는 코드 주석대로 현재 Cache 컴포넌트 등 제한된 경로만 쓴다. "한 번 렌더에 한 서브트리당 한 번만 전파"를 보장하려고 `DidPropagateContext`·`NeedsPropagation` 플래그를 둔다.
- **primary/secondary 렌더러 슬롯(`_currentValue` vs `_currentValue2`).** 같은 트리에 두 reconciler(예: React DOM + react-art)가 끼어들 수 있어, context는 값 슬롯을 둘 갖는다. `isPrimaryRenderer`(host config가 주입)가 어느 슬롯을 쓸지 정한다 — host config 경계의 한 사례다([../react-reconciler/README.md](README.md)의 host config 설명 참고).
- **재조정 중 에러는 "던지는 가상 자식"으로 바뀐다.** `reconcileChildFibers`는 try/catch로 감싸 있고, Suspense 예외가 아닌 일반 에러가 나면 `createFiberFromThrow`로 begin 단계에서 던지는 가짜 자식 fiber를 만들어 반환한다. 그래야 부모 경계가 정상 흐름으로 에러를 잡거나 Suspense 처리를 할 수 있다.
- **`enableOptimisticKey`·`REACT_OPTIMISTIC_KEY`** (실험적 flag). useOptimistic 등에서 임시 key를 가진 fiber가 "진짜 key가 다른 곳에서 매치되면 양보"하도록, key 매칭에 음수 인덱스 슬롯과 `REACT_OPTIMISTIC_KEY` 분기가 끼어 있다. 기본 OSS 빌드에서 켜지는지는 `shared/ReactFeatureFlags.js`를 따른다.

## 정리

`beginWork`는 하강 단계의 진입점으로, 두 가지를 결정한다 — **건너뛸까(bailout), 아니면 렌더할까.** props가 그대로고 예약된 일·context 변화도 없으면 컴포넌트를 호출하지도 않고 `attemptEarlyBailoutIfNoScheduledUpdate`로 빠진다. 렌더하기로 하면 WorkTag별 `update*`가 컴포넌트를 실행(또는 `props.children`을 읽어) `nextChildren`을 만들고, `reconcileChildren`이 이전 자식과 key로 맞춰 fiber를 재사용·이동·삽입·삭제한다 — `placeChild`의 `lastPlacedIndex` 비교가 이동을, `Placement`/`ChildDeletion` 플래그가 커밋 단계의 작업 목록을 만든다. Context는 게으르게 전파된다: Provider는 값만 스택에 바꿔 두고, 소비자는 bailout 직전 `propagateContextChanges`가 `dependencies`를 대조해 깨운다. 이 모든 길의 출구는 하나 — `return workInProgress.child`로 work loop에 다음 작업 단위를 건넨다.
