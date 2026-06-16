# 06. completeWork와 커밋 — 플래그를 모으고 호스트 트리에 반영하기

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-reconciler`

## 무엇을 / 왜

[05장](05-beginwork와-렌더단계.md)의 `beginWork`가 트리를 위에서 아래로 내려가며 자식 fiber를 만들어 냈다면, 이 챕터는 그 **반대 방향**을 다룬다. 한 fiber의 모든 자식이 처리되고 나면 React는 그 fiber를 "완료(complete)"시키며 다시 부모 쪽으로 올라온다. 이 상승 과정에서 두 가지 일이 일어난다.

1. **호스트 인스턴스 생성** — `<div>` 같은 호스트 노드에 대응하는 실제 DOM 노드(혹은 Native 뷰)를 만들고, 이미 만들어진 자식 인스턴스들을 그 아래에 붙인다(`createInstance` → `appendAllChildren`). 단, 아직 화면(document)에는 붙이지 않는다. 메모리 상의 "분리된 부분 트리(detached subtree)"를 조립할 뿐이다.
2. **effect 플래그 수집** — 자식들이 가진 변경 표시(Placement·Update·Deletion 등)를 부모의 `subtreeFlags`로 OR 연산해 끌어올린다(`bubbleProperties`). 덕분에 커밋 단계는 "이 부분 트리에 할 일이 있나?"를 부모 한 곳만 보고 판단해, 변화 없는 가지를 통째로 건너뛴다.

렌더(render) 단계는 여기까지다. 이 단계는 **중단·재시작이 가능**하고 화면에는 아무 영향도 주지 않는다. 그 뒤 **커밋(commit) 단계**가 한 번에, 동기적으로, 중단 없이 돌면서 `bubbleProperties`가 모아 둔 플래그를 따라 실제 호스트 트리를 변경한다. 커밋은 다시 세 하위 단계로 쪼개진다 — **mutation**(DOM 삽입·삭제·속성 변경), **layout**(`useLayoutEffect`·ref 부착), 그리고 화면 그린 뒤 비동기로 도는 **passive**(`useEffect`).

이 챕터는 "completeWork가 무엇을 조립하고 무엇을 표시하는가" → "커밋의 세 하위 단계가 그 표시를 어떻게 소비하는가"를 한 줄기로 따라간다.

## 핵심 모듈 / 타입

이 챕터가 다루는 네 파일과 책임은 다음과 같다. completeWork 한 파일이 "표시(mark)"를 만들고, 나머지 세 파일이 그 표시를 "소비(commit)"한다.

```
 ┌──────────────────────────── 렌더 단계 (중단 가능) ────────────────────────────┐
 │  ReactFiberCompleteWork.js                                                    │
 │    completeWork()        ── tag별로 분기: 호스트면 인스턴스 생성·자식 append   │
 │    appendAllChildren()   ── 부분 트리의 terminal 호스트 노드를 부모에 붙임     │
 │    bubbleProperties()    ── child.flags|subtreeFlags 를 부모로 OR 끌어올림    │
 │    updateHostComponent() ── 업데이트면 prop diff → markUpdate(Update 플래그)  │
 └───────────────────────────────────────────┬──────────────────────────────────┘
                                              │  workInProgress 트리 + 플래그 완성
                                              ▼
 ┌──────────────────────────── 커밋 단계 (동기, 중단 없음) ───────────────────────┐
 │  ReactFiberCommitWork.js   ── 세 하위 단계의 트리 순회 + tag별 디스패치        │
 │    commitMutationEffects() / commitLayoutEffects() / commitPassiveMountEffects()│
 │                                                                               │
 │  ReactFiberCommitHostEffects.js ── 호스트 트리 실제 조작 (host config 호출)   │
 │    commitHostPlacement / commitHostUpdate / commitHostMount / ...RemoveChild  │
 │                                                                               │
 │  ReactFiberCommitEffects.js ── 컴포넌트 effect (훅·클래스 생명주기·ref)        │
 │    commitHookEffectListMount / ...Unmount / commitAttachRef / 클래스 lifecycle │
 └───────────────────────────────────────────────────────────────────────────────┘
                                              │
                                              ▼
                          host config (forks/ReactFiberConfig.*.js)
                          createInstance · appendChild · commitUpdate · removeChild ...
```

`ReactFiberCommitWork.js`는 **순회와 디스패치**만 한다 — 어떤 fiber를 어떤 순서로 방문할지, 그 fiber의 플래그가 무엇이니 어떤 커밋 함수를 부를지 결정한다. 실제 손을 더럽히는 일(DOM `appendChild` 등)은 두 갈래로 위임된다. 호스트 노드 조작은 `ReactFiberCommitHostEffects.js`가, 그리고 그 안에서 다시 `host config`(DOM/Native/Test 렌더러별 fork)를 부른다. 컴포넌트 effect(훅·클래스 생명주기·ref)는 `ReactFiberCommitEffects.js`가 맡는다.

### 알아둘 effect 플래그

`bubbleProperties`가 모으고 커밋이 소비하는 비트 플래그는 `ReactFiberFlags.js`에 정의돼 있다. 핵심만 추리면:

```js
export const Placement = /*     */ 0b0000000000000000000000000000010; // 삽입/이동
export const Update = /*        */ 0b0000000000000000000000000000100; // prop/text/effect 갱신
export const ChildDeletion = /* */ 0b0000000000000000000000000010000; // 자식 삭제 예약
export const Ref = /*           */ 0b0000000000000000000001000000000; // ref 부착/분리
export const Snapshot = /*      */ 0b0000000000000000000010000000000; // getSnapshotBeforeUpdate
export const Passive = /*       */ 0b0000000000000000000100000000000; // useEffect
export const Visibility = /*    */ 0b0000000000000000010000000000000; // Offscreen 숨김/표시
```

커밋의 세 하위 단계는 각자 자기 관심 플래그의 합집합(mask)을 본다.

```js
export const MutationMask =
  Placement | Update | ChildDeletion | ContentReset | Ref | Hydrating | Visibility | FormReset;
export const LayoutMask = Update | Callback | Ref | Visibility;
export const PassiveMask = Passive | Visibility | ChildDeletion;
```

`recursivelyTraverse*` 함수들은 자식으로 내려가기 전에 `parentFiber.subtreeFlags & 해당Mask`를 검사해서, 마스크에 걸리는 비트가 하나도 없으면 그 가지 전체를 건너뛴다. 이것이 `bubbleProperties`가 존재하는 이유다.

## 동작 흐름

### 흐름 1 — completeWork가 상승하며 인스턴스를 조립한다

`completeWork` 자체는 재귀가 아니다. 렌더 루프의 `completeUnitOfWork`(`ReactFiberWorkLoop.js`)가 형제·부모를 따라가며 fiber 하나하나에 대해 `completeWork`를 호출한다. 한 fiber가 완료되면 형제로, 형제가 없으면 부모로 올라가 다시 그 부모를 완료시킨다.

```
 completeUnitOfWork(unitOfWork)            ← 트리의 한 leaf에서 시작
   │
   │  do {
   │    next = completeWork(current, completedWork, lanes)   ← 이 fiber 완료
   │      ├ 호스트 노드면: createInstance → appendAllChildren → markUpdate?
   │      └ 항상 끝에: bubbleProperties (자식 플래그 → subtreeFlags)
   │
   │    if (next !== null) → workInProgress = next; return    ← 새 작업 spawn(Suspense 등)
   │    if (sibling !== null) → workInProgress = sibling; return  ← 형제로
   │    completedWork = returnFiber                            ← 부모로 상승
   │  } while (completedWork !== null)
   ▼
 루트 도달 → workInProgressRootExitStatus = RootCompleted     ← 렌더 끝, 커밋 준비
```

핵심은 **부모의 `completeWork`가 실행되는 시점엔 모든 자식의 호스트 인스턴스가 이미 만들어져 있다**는 점이다. 그래서 부모는 자식 fiber의 `stateNode`(완성된 DOM 노드)를 곧장 자기 인스턴스 아래에 붙일 수 있다. 트리가 leaf→root로 조립되므로, 루트에 도달하면 화면에 붙이기 직전의 완전한 분리 트리가 메모리에 준비된다.

### 흐름 2 — 커밋이 플래그를 따라 호스트 트리에 반영한다

렌더가 `RootCompleted`로 끝나면 `commitRootImpl`(`ReactFiberWorkLoop.js`)이 세 하위 단계를 순서대로 부른다. before-mutation(스냅샷)·after-mutation(view transition)은 보조 단계이고, 본 흐름은 mutation → layout → passive다.

```
 commitRootImpl(root, finishedWork)
   │
   ├─ commitBeforeMutationEffects()   getSnapshotBeforeUpdate 등 (DOM 변경 직전 읽기)
   │
   ├─ ★ commitMutationEffects()       ── DOM 을 실제로 바꾸는 유일한 단계
   │     · 삭제: commitDeletionEffects → removeChild (자식 effect보다 먼저)
   │     · 삽입: commitReconciliationEffects → commitHostPlacement → insertBefore/appendChild
   │     · 갱신: commitHostUpdate (prop), commitHostTextUpdate (text)
   │     · layout effect/ref 의 destroy 를 여기서 미리 실행
   │     [이 사이에 root.current = finishedWork 로 트리 포인터 교체]
   │
   ├─ ★ commitLayoutEffects()         ── DOM 반영 직후, 브라우저 페인트 전 (동기)
   │     · commitHookLayoutEffects → useLayoutEffect 의 create() 실행
   │     · commitAttachRef → ref.current = instance / ref(instance)
   │     · 클래스: componentDidMount / componentDidUpdate
   │
   │   ─ ─ ─ (브라우저가 화면을 그림) ─ ─ ─
   │
   └─ ★ commitPassiveMountEffects()   ── 나중에 비동기로 (scheduler 콜백)
         · commitHookPassiveMountEffects → useEffect 의 create() 실행
```

세 단계의 분리가 곧 React 훅 모델의 토대다. **mutation은 DOM을 바꾸고**, **layout은 바뀐 DOM을 동기적으로 측정·조작할 수 있게 해 주며**(페인트 전이라 깜빡임 없음), **passive는 화면을 막지 않도록 페인트 뒤로 미룬다**. 같은 커밋의 모든 destroy가 모든 create보다 먼저 실행되도록, layout effect의 정리(destroy)는 layout 단계가 아니라 그 앞 mutation 단계에서 미리 돈다(아래 핵심 함수 참고).

## 핵심 함수

### `completeWork` — tag별 완료 디스패치

`completeWork`는 fiber의 `tag`로 switch 한다. 함수·클래스·Fragment 같은 비호스트 컴포넌트는 컨텍스트를 pop하고 `bubbleProperties`만 호출한 뒤 끝난다. 진짜 일은 호스트 tag(`HostComponent`·`HostText`·`HostRoot`·`HostSingleton`·`HostHoistable`)에서 벌어진다. `HostComponent`의 신규 마운트 경로가 대표적이다.

```js
case HostComponent: {
  popHostContext(workInProgress);
  const type = workInProgress.type;
  if (current !== null && workInProgress.stateNode != null) {
    updateHostComponent(current, workInProgress, type, newProps, renderLanes);
  } else {
    // ... (생략: abort/hydration 분기)
    const rootContainerInstance = getRootHostContainer();
    const instance = createInstance(
      type, newProps, rootContainerInstance, currentHostContext, workInProgress,
    );
    markCloned(workInProgress);
    appendAllChildren(instance, workInProgress, false, false);
    workInProgress.stateNode = instance;

    if (finalizeInitialChildren(instance, type, newProps, currentHostContext)) {
      markUpdate(workInProgress);
    }
  }
  bubbleProperties(workInProgress);
  // ...
}
```

읽는 순서가 곧 의미다. `current`가 있으면(=업데이트) `updateHostComponent`로 가고, 없으면(=마운트) **`createInstance`로 DOM 노드를 새로 만든다**. `createInstance`는 host config 함수라 DOM 렌더러에선 `document.createElement`로 귀결된다(렌더러 경계는 [README](README.md) 참고). 만든 인스턴스에 `appendAllChildren`으로 자식 호스트 노드들을 붙이고, `workInProgress.stateNode`에 보관한다. `finalizeInitialChildren`이 초기 prop을 인스턴스에 적용하는데, 자동 포커스처럼 **커밋 시점 처리가 더 필요하면 `true`를 반환**하고 그러면 `markUpdate`로 `Update` 플래그를 세워 mutation/layout 단계가 마저 처리하게 한다. 마지막 `bubbleProperties`는 모든 분기의 공통 종착점이다.

업데이트 경로의 `updateHostComponent`는 mutation 모드(DOM)에서 단순하다.

```js
function updateHostComponent(current, workInProgress, type, newProps, renderLanes) {
  if (supportsMutation) {
    const oldProps = current.memoizedProps;
    if (oldProps === newProps) {
      return; // prop 동일 → 아무 표시도 안 함 (자식이 바뀌어도 이 노드는 안 건드림)
    }
    markUpdate(workInProgress);
  } else if (supportsPersistence) {
    // ... cloneInstance 로 새 노드를 복제 (아래 설계 포인트 참고)
  }
}
```

DOM 같은 **mutation 렌더러는 prop이 바뀌었다는 `Update` 플래그만 세우고**, 실제 무엇을 어떻게 바꿀지는 커밋의 `commitHostUpdate`로 미룬다. 참조 비교(`oldProps === newProps`)로 같으면 표시조차 안 한다 — 자식이 바뀌었더라도 이 노드 자체는 손대지 않아도 되기 때문이다.

### `appendAllChildren` — 분리 트리의 terminal 노드 모으기

`completeWork`는 자기 fiber의 직속 자식 fiber만 알지, 그 아래 손자가 함수 컴포넌트인지 호스트인지는 모른다. `appendAllChildren`은 자식 fiber들을 깊이 우선으로 훑어 **실제 호스트 노드(terminal node)만** 골라 부모 인스턴스에 붙인다.

```js
function appendAllChildren(parent, workInProgress, needsVisibilityToggle, isHidden) {
  if (supportsMutation) {
    let node = workInProgress.child;
    while (node !== null) {
      if (node.tag === HostComponent || node.tag === HostText) {
        appendInitialChild(parent, node.stateNode);
      } else if (node.tag === HostPortal || (supportsSingletons ? node.tag === HostSingleton : false)) {
        // portal/singleton: 자기 자리에 따로 삽입되므로 내려가지 않음
      } else if (node.child !== null) {
        node.child.return = node;
        node = node.child;       // 비호스트면 한 단계 더 내려가 호스트를 찾는다
        continue;
      }
      if (node === workInProgress) return;
      while (node.sibling === null) {
        if (node.return === null || node.return === workInProgress) return;
        node = node.return;      // 형제가 없으면 부모로 되돌아 올라간다
      }
      node.sibling.return = node.return;
      node = node.sibling;       // 다음 형제로
    }
  } else if (supportsPersistence) { /* ... persistent fork: 숨김 토글 시 cloneHiddenInstance */ }
}
```

핵심 규칙은 "호스트 노드를 만나면 붙이고 더 내려가지 않는다, 비호스트면 그 호스트 자손을 찾으러 내려간다"이다. 예를 들어 `<div><Foo/></div>`에서 `Foo`가 `<span>`을 렌더하면, `div`의 `completeWork`가 `appendAllChildren`을 돌려 `Foo` fiber(비호스트)를 건너뛰고 그 아래 `span`의 `stateNode`를 `div`에 붙인다. portal과 singleton은 트리 어딘가 다른 부모에 독립적으로 삽입되므로 여기서 건너뛴다. `appendInitialChild` 역시 host config 함수다.

### `bubbleProperties` — 자식 플래그를 부모로 끌어올리기

이 함수가 커밋 단계의 가지치기(skip)를 가능하게 하는 토대다. 자식들의 `flags`와 `subtreeFlags`를 전부 OR 해서 `completedWork.subtreeFlags`에 합친다.

```js
function bubbleProperties(completedWork) {
  const didBailout =
    completedWork.alternate !== null &&
    completedWork.alternate.child === completedWork.child;
  let newChildLanes = NoLanes;
  let subtreeFlags = NoFlags;

  if (!didBailout) {
    let child = completedWork.child;
    while (child !== null) {
      newChildLanes = mergeLanes(newChildLanes, mergeLanes(child.lanes, child.childLanes));
      subtreeFlags |= child.subtreeFlags;
      subtreeFlags |= child.flags;
      child.return = completedWork;
      child = child.sibling;
    }
    completedWork.subtreeFlags |= subtreeFlags;
  } else {
    // bailout: StaticMask 비트만 끌어올린다 (LayoutStatic/PassiveStatic/RefStatic 등 fiber 수명 동안 유지되는 것)
    let child = completedWork.child;
    while (child !== null) {
      newChildLanes = mergeLanes(newChildLanes, mergeLanes(child.lanes, child.childLanes));
      subtreeFlags |= child.subtreeFlags & StaticMask;
      subtreeFlags |= child.flags & StaticMask;
      child.return = completedWork;
      child = child.sibling;
    }
    completedWork.subtreeFlags |= subtreeFlags;
  }
  completedWork.childLanes = newChildLanes;
  return didBailout;
}
```

`flags`는 **자기 자신**의 할 일, `subtreeFlags`는 **자손들**의 할 일을 모은 요약본이다. 둘을 합쳐 올리므로, 트리 깊숙한 곳의 `Update` 하나가 루트까지 비트로 전파된다. 커밋 순회는 각 노드에서 `subtreeFlags & Mask`만 보고 자식으로 내려갈지 결정하니, 변화 없는 거대한 부분 트리를 O(1)로 건너뛴다.

`didBailout`(자식 포인터가 이전 렌더와 동일 = 이 노드는 일을 안 했음)일 때는 **`StaticMask` 비트만** 끌어올린다. Static 계열 플래그는 한 번 렌더+커밋이 아니라 fiber/훅의 수명 전체를 따라가야 하므로 bailout에도 보존하고, 나머지 일회성 플래그는 무시한다. lanes(`childLanes`)도 함께 끌어올려 어느 자손에 처리할 우선순위 작업이 남았는지 부모가 알 수 있게 한다.

### `commitMutationEffectsOnFiber` — DOM을 바꾸는 단계

mutation 단계의 노드별 처리다. `HostComponent` 케이스가 순서를 잘 보여 준다.

```js
case HostComponent: {
  // ...
  recursivelyTraverseMutationEffects(root, finishedWork, lanes); // ① 자식 먼저 (삭제 포함)
  commitReconciliationEffects(finishedWork, lanes);              // ② 이 노드 삽입(Placement)

  if (flags & Ref) {
    if (!offscreenSubtreeWasHidden && current !== null) {
      safelyDetachRef(current, current.return);                 // ③ 옛 ref 분리
    }
  }
  if (supportsMutation) {
    if (finishedWork.flags & ContentReset) commitHostResetTextContent(finishedWork);
    if (flags & Update) {
      const instance = finishedWork.stateNode;
      if (instance != null) {
        const newProps = finishedWork.memoizedProps;
        const oldProps = current !== null ? current.memoizedProps : newProps;
        commitHostUpdate(finishedWork, newProps, oldProps);      // ④ prop 변경 적용
      }
    }
  }
  break;
}
```

순서가 불변식이다. `recursivelyTraverseMutationEffects`가 **자식을 먼저** 처리하는데, 그 안에서 `parentFiber.deletions`를 돌며 `commitDeletionEffects`(→ host config `removeChild`)를 가장 먼저 실행한다 — 삭제는 다른 effect보다 앞서야 한다. 그다음 `commitReconciliationEffects`가 이 fiber의 `Placement` 플래그를 보고 삽입을, 마지막으로 `Update` 플래그를 보고 `commitHostUpdate`로 prop 변경을 적용한다.

삽입의 실제 로직은 `commitReconciliationEffects` → `commitHostPlacement` → `commitPlacement`(`ReactFiberCommitHostEffects.js`)에 있다.

```js
function commitReconciliationEffects(finishedWork, committedLanes) {
  const flags = finishedWork.flags;
  if (flags & Placement) {
    commitHostPlacement(finishedWork);
    finishedWork.flags &= ~Placement; // 삽입 끝났으니 플래그 제거
  }
  // ...
}
```

`commitPlacement`는 fiber의 `return`을 따라 올라가 **가장 가까운 호스트 부모**(`isHostParent`)를 찾고, `getHostSibling`으로 **삽입 기준이 될 다음 형제 DOM 노드**를 찾은 뒤, `insertOrAppendPlacementNode`로 `insertBefore`(형제 있음)나 `appendChild`(없음)를 부른다. `getHostSibling`은 "연속 삽입이 있으면 그것들을 건너뛰며 안정된(=`Placement` 없는) 호스트 노드를 찾는" 선형 탐색이라 소스 주석이 직접 "지수적일 수 있다"고 경고한다.

mutation 단계의 또 한 가지 미묘한 일은 **layout effect의 destroy를 여기서 미리 돌리는 것**이다. 함수 컴포넌트 케이스를 보면 `flags & Update`일 때 `commitHookLayoutUnmountEffects(... HookLayout | HookHasEffect)`를 호출한다. 같은 커밋 안의 모든 컴포넌트가 자기 `useLayoutEffect` 정리(destroy)를 layout의 create보다 먼저 끝내도록 하기 위해서다 — 한 컴포넌트의 정리가 다른 컴포넌트가 막 부착한 ref를 덮어쓰는 일을 막는다.

### `commitLayoutEffectOnFiber` — 페인트 전 동기 effect와 ref

DOM이 다 바뀐 뒤(그리고 `root.current` 포인터가 새 트리로 교체된 뒤) 도는 단계다.

```js
case HostHoistable:
case HostComponent: {
  recursivelyTraverseLayoutEffects(finishedRoot, finishedWork, committedLanes);
  if (current === null) {                       // 최초 마운트일 때만
    if (flags & Update) commitHostMount(finishedWork);          // 예: input 자동 포커스
    else if (flags & Hydrate) commitHostHydratedInstance(finishedWork);
  }
  if (flags & Ref) safelyAttachRef(finishedWork, finishedWork.return); // ref 부착
  break;
}
```

함수 컴포넌트 케이스에선 `flags & Update`일 때 `commitHookLayoutEffects(finishedWork, HookLayout | HookHasEffect)`로 **`useLayoutEffect`의 create()** 를 실행한다. 클래스 케이스는 `commitClassLayoutLifecycles`로 `componentDidMount`/`componentDidUpdate`를 부른다. ref 부착은 `safelyAttachRef` → `commitAttachRef`인데, 호스트 노드면 `getPublicInstance(stateNode)`를 ref에 넣는다.

```js
function commitAttachRef(finishedWork) {
  const ref = finishedWork.ref;
  if (ref !== null) {
    let instanceToUse;
    switch (finishedWork.tag) {
      case HostHoistable:
      case HostSingleton:
      case HostComponent:
        instanceToUse = getPublicInstance(finishedWork.stateNode);
        break;
      // ...
      default:
        instanceToUse = finishedWork.stateNode;
    }
    if (typeof ref === 'function') {
      finishedWork.refCleanup = ref(instanceToUse);  // 콜백 ref → 반환값은 cleanup
    } else {
      ref.current = instanceToUse;                    // 객체 ref → .current 대입
    }
  }
}
```

이 단계가 **페인트 직전 동기 실행**이라는 점이 `useLayoutEffect`/ref의 계약이다. 여기서 DOM을 측정하거나 추가 조작해도 사용자는 중간 상태를 보지 못한다.

### `commitHookEffectListMount` — 훅 effect 리스트 실행

layout과 passive 단계가 공유하는 훅 실행 엔진이다. `flags` 인자(`HookLayout` 또는 `HookPassive`)로 어떤 종류의 effect를 돌릴지 구분한다.

```js
export function commitHookEffectListMount(flags, finishedWork) {
  try {
    const updateQueue = finishedWork.updateQueue;
    const lastEffect = updateQueue !== null ? updateQueue.lastEffect : null;
    if (lastEffect !== null) {
      const firstEffect = lastEffect.next;
      let effect = firstEffect;
      do {
        if ((effect.tag & flags) === flags) {       // 이 effect가 요청한 종류인가
          const create = effect.create;
          const inst = effect.inst;
          destroy = create();                        // effect 본문 실행
          inst.destroy = destroy;                    // 반환된 정리 함수 저장
        }
        effect = effect.next;
      } while (effect !== firstEffect);
    }
  } catch (error) {
    captureCommitPhaseError(finishedWork, finishedWork.return, error);
  }
}
```

훅 effect들은 순환 연결 리스트(`updateQueue.lastEffect.next`가 첫 effect)로 묶여 있고, `effect.tag & flags`로 필터링한다. `create()`의 반환값이 정리 함수이며 `inst.destroy`에 저장돼 다음 커밋의 `commitHookEffectListUnmount`가 호출한다. passive 단계의 `useEffect`(`commitPassiveMountOnFiber` → `commitHookPassiveMountEffects` → 이 함수, `HookPassive | HookHasEffect`)도 정확히 같은 코드를 탄다 — 차이는 **언제 호출되느냐(layout=동기, passive=페인트 후 scheduler 콜백)** 뿐이다. 모든 effect 실행이 `try/catch`로 감싸여 에러가 한 컴포넌트에 갇히고 `captureCommitPhaseError`로 가장 가까운 에러 경계에 전달되는 점도 주목할 만하다.

## 설계 포인트 / 확장점

- **렌더는 인스턴스를 만들기만, 커밋만 화면을 바꾼다.** `createInstance`/`appendAllChildren`로 조립한 트리는 `commitMutationEffects` 전까지 document에 붙지 않는다(detached). 그래서 렌더 단계는 부작용 없이 중단·폐기·재시작될 수 있다. "변경의 단일 지점"이 mutation 단계 하나라는 것이 동시성 모델의 안전성 근거다.

- **mutation vs persistent — 런타임 if가 아니라 host config 분기.** `completeWork`·`appendAllChildren`은 `supportsMutation`/`supportsPersistence` 상수로 갈린다. DOM·Native는 mutation 모드라 기존 인스턴스를 제자리에서 바꾸지만(`commitUpdate`), persistent 렌더러(예: react-art 일부, fabric)는 변경 시 `cloneInstance`로 새 노드를 만들어 부모까지 복제해 올린다(`markCloned`·`doesRequireClone`). 이 상수들은 빌드 시 host config에서 고정되는 값이라, 코드상의 `if`처럼 보여도 한 빌드에선 한 갈래만 살아 있는 **컴파일 타임 분기**다.

- **세 하위 단계는 effect 타이밍 계약 그 자체.** mutation(DOM 변경)→layout(`useLayoutEffect`·ref, 페인트 전 동기)→passive(`useEffect`, 페인트 후 비동기). 같은 커밋의 모든 layout destroy를 모든 create보다 먼저 돌리려고 layout 정리를 mutation 단계로 앞당긴 것, 삭제를 다른 effect보다 먼저 돌리는 것 모두 "정리가 부착보다 먼저"라는 불변식을 지키기 위한 배치다.

- **`subtreeFlags`는 커밋의 가지치기 인덱스.** `bubbleProperties`가 없으면 커밋은 매번 전체 트리를 순회해야 한다. 자식 플래그를 부모로 OR 해 두는 덕에 `recursivelyTraverse*`가 `subtreeFlags & Mask == 0`인 가지를 통째로 건너뛴다. bailout 시 `StaticMask`만 보존하는 규칙은 "일회성 effect"와 "fiber 수명 effect"를 구분하는 장치다.

- **호스트 effect의 에러 격리.** `commitHost*`·`safely*` 계열은 모두 `try/catch`로 host config 호출을 감싸 `captureCommitPhaseError`로 보낸다. 커밋은 중단 불가능한 동기 단계라, 한 노드의 예외가 커밋 전체를 망가뜨리지 않도록 노드 단위로 격리하는 것이 필수다.

- **호스트 경계는 host config가 단독 소유.** `createInstance`·`appendChild`·`insertBefore`·`commitUpdate`·`removeChild`·`getPublicInstance`는 전부 `react-reconciler/src/forks/ReactFiberConfig.*.js`에서 주입된다. reconciler는 "무엇을 언제 할지"만 알고 "어떻게 할지"는 모른다 — 이 경계가 같은 reconciler로 DOM·Native·Test·ART 렌더러를 모두 굴리는 비결이다(렌더러 구성은 [README](README.md) 참고).

## 정리

`completeWork`는 렌더 루프가 leaf→root로 상승할 때 fiber마다 호출되어, 호스트 노드면 `createInstance`로 DOM을 만들고 `appendAllChildren`으로 자식 호스트 노드를 그 아래 조립한 뒤(아직 화면 밖), 업데이트면 prop을 비교해 `Update` 플래그만 세운다. 모든 분기는 `bubbleProperties`로 끝나 자식들의 `flags`/`subtreeFlags`를 부모로 OR 끌어올린다 — 이 요약 비트가 커밋의 가지치기 인덱스가 된다. 렌더가 루트까지 완료되면 커밋이 동기·무중단으로 mutation(삭제→삽입→prop/text 변경, DOM을 바꾸는 유일한 단계)→layout(`useLayoutEffect`·ref, 페인트 전)→passive(`useEffect`, 페인트 후) 세 하위 단계를 돌며 그 플래그를 실제 호스트 트리와 컴포넌트 effect에 반영한다. 호스트 조작은 `ReactFiberCommitHostEffects.js`를 거쳐 host config로, 훅·생명주기·ref는 `ReactFiberCommitEffects.js`로 위임된다.
