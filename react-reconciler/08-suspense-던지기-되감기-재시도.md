# 08. Suspense — 던지기, 되감기, 재시도

> React 19.3.0 (main 브랜치) 기준 · `react-reconciler`

## 무엇을 / 왜

렌더 도중 컴포넌트가 "아직 데이터가 없다"는 사실을 어떻게 reconciler에 알릴까? React의 답은 **예외를 던지는 것**이다. `use(promise)`나 `React.lazy`가 데이터를 못 구하면 thenable(혹은 그 대역 예외)을 `throw`하고, 렌더 루프가 그걸 잡아 **가장 가까운 Suspense 경계**를 찾아 fallback으로 전환한다. 데이터가 도착하면("ping") 그 경계를 다시 렌더한다("retry").

이 메커니즘의 핵심은 **에러 경계(Error Boundary)와 Suspense가 같은 throw 경로를 공유한다**는 설계다. 둘 다 "자식이 던진 값을 조상 경계가 잡는다"는 동일한 구조를 쓴다 — 차이는 던진 값이 thenable이냐(일시중단), 일반 에러냐(에러 경계)일 뿐이다. 그래서 한 함수 `throwException`이 양쪽을 모두 처리한다.

이 챕터는 네 단계를 따라간다.

1. **던지기(throw)**: 컴포넌트가 thenable/에러를 던지고, 작업 루프가 그것을 잡아 분류한다.
2. **경계 찾기(throwException)**: 스택에서 가장 가까운 Suspense/에러 경계를 찾아 `ShouldCapture` 플래그를 단다.
3. **되감기(unwindWork)**: 던진 fiber부터 그 경계까지 작업 스택을 거꾸로 풀며 컨텍스트를 pop한다.
4. **재시도(ping/retry)**: thenable이 resolve되면 경계를 다시 렌더한다.

다루는 소스: `ReactFiberThenable.js`(던질 값의 정체), `ReactFiberThrow.js`(경계 찾기), `ReactFiberSuspenseContext.js`(경계 스택), `ReactFiberUnwindWork.js`(스택 되감기). 작업 루프와의 접점은 `ReactFiberWorkLoop.js`에서 필요한 함수만 짚는다. 일시중단 시 begin/complete 단계가 fallback을 실제로 그리는 부분은 [README](README.md)의 Suspense 컴포넌트 챕터로 넘긴다.

## 핵심 모듈 / 타입

```
┌─────────────────────────────────────────────────────────────────────┐
│  컴포넌트 (use / React.lazy / 레거시 throw promise)                   │
│     │  throw                                                          │
│     ▼                                                                 │
│  ReactFiberThenable.js   "던질 값"을 만든다                           │
│     · trackUsedThenable()      thenable 상태를 추적, 미해결이면 throw │
│     · SuspenseException        실제 thenable 대신 던지는 불투명 표식  │
│     · getSuspendedThenable()   작업 루프가 진짜 thenable을 회수       │
│     │                                                                 │
│     ▼  (작업 루프 catch → handleThrow → throwAndUnwindWorkLoop)       │
│  ReactFiberThrow.js      "경계를 찾아 표시"                           │
│     · throwException()                 에러/Suspense 공용 디스패처    │
│     · markSuspenseBoundaryShouldCapture()  경계에 ShouldCapture       │
│     │        ▲                                                        │
│     │        │ getSuspenseHandler() / getShellBoundary()             │
│     │   ReactFiberSuspenseContext.js   "경계 스택"                    │
│     │     · suspenseHandlerStackCursor  가장 가까운 catch 경계        │
│     │     · shellBoundary               셸 경계(미가시 트리의 바깥)   │
│     ▼                                                                 │
│  ReactFiberUnwindWork.js   "스택 되감기"                              │
│     · unwindWork()   ShouldCapture → DidCapture, 경계 fiber 반환     │
└─────────────────────────────────────────────────────────────────────┘
```

세 가지 fiber 플래그가 이 흐름의 신호선이다 (`ReactFiberFlags.js`).

- **`Incomplete`**: "이 fiber는 완료하지 못했다." 던진 직후 source fiber에 붙는다.
- **`ShouldCapture`**: "이 경계가 예외를 잡아야 한다." `throwException`이 경계에 단다.
- **`DidCapture`**: "이 경계가 예외를 잡았고, 이제 fallback/에러 UI를 렌더할 차례다." `unwindWork`가 `ShouldCapture`를 이걸로 바꾼다.

`ShouldCapture → DidCapture`의 전환이 "되감기 중(아직 경계를 찾는 중)"과 "되감기 끝(경계에서 다시 시작)"을 가른다.

## 동작 흐름 — `use(promise)`가 fallback까지 가는 길

대표 시나리오: concurrent 모드에서 `<Suspense fallback={<Spinner/>}>` 안의 컴포넌트가 `use(promise)`를 호출했고, promise가 아직 pending이다.

```
 컴포넌트: use(promise)
   │  trackUsedThenable(): thenable.status가 'pending'
   │  suspendedThenable = thenable
   │  throw SuspenseException        ← 진짜 thenable이 아니라 불투명 표식
   ▼
 작업 루프 catch (renderRootSync/Concurrent)
   │  handleThrow(root, SuspenseException)
   │    thrownValue = getSuspendedThenable()   ← 진짜 thenable 회수
   │    workInProgressSuspendedReason = SuspendedOnImmediate
   ▼
 (동기 렌더면 즉시 / concurrent면 마이크로태스크 확인 후)
 throwAndUnwindWorkLoop(root, unitOfWork, thenable, reason)
   │  resetSuspendedWorkLoopOnUnwind(unitOfWork)
   ▼
 throwException(root, returnFiber, sourceFiber, thenable, lanes)
   │  sourceFiber.flags |= Incomplete
   │  value.then이 함수다 → "wakeable, 컴포넌트가 일시중단됨"
   │  suspenseBoundary = getSuspenseHandler()   ← 스택에서 가장 가까운 경계
   │  case SuspenseComponent:
   │    · getShellBoundary() === null ? renderDidSuspendDelayIfPossible()
   │    · markSuspenseBoundaryShouldCapture() → boundary.flags |= ShouldCapture
   │    · boundary.updateQueue(retryQueue)에 wakeable 등록
   │    · attachPingListener(root, wakeable, lanes)   ← resolve 감시
   │    return false   (치명적 아님)
   ▼
 (unitOfWork.flags & Incomplete) → unwindUnitOfWork(unitOfWork, skipSiblings)
   │  do {
   │    next = unwindWork(current, incompleteWork, lanes)
   │    · 경계가 아니거나 ShouldCapture 없음 → null → 부모로 계속 pop
   │    · 경계 + ShouldCapture → flags를 DidCapture로 바꾸고 boundary 반환
   │    if (next !== null) { workInProgress = next; return }  ← 경계에서 멈춤
   │    incompleteWork = returnFiber (부모에 Incomplete 전파)
   │  } while
   ▼
 작업 루프 재개: workInProgress = Suspense 경계
   │  beginWork가 DidCapture를 보고 fallback(자식 대신 Spinner)을 렌더
   ▼
 commit: Spinner가 화면에 뜬다
   ▼
 ─ ─ ─ (시간이 흐른 뒤 promise resolve) ─ ─ ─
   │  attachPingListener가 건 ping 콜백 발화
   ▼
 pingSuspendedRoot / resolveRetryWakeable
   │  retry lane으로 경계에 업데이트 예약 → ensureRootIsScheduled
   ▼
 재렌더(retry): Suspense 경계를 정상 자식으로 다시 그림 → 데이터 표시
```

왼쪽 위에서 던진 예외가 `throwException`을 거쳐 경계에 표식을 남기고, `unwindWork`가 그 경계까지 스택을 되감은 뒤, 경계가 fallback을 그린다. 그리고 ping이 같은 경계를 retry로 깨운다 — 이 왕복이 일시중단의 전부다.

## 핵심 함수

### `trackUsedThenable` — 던질 값을 만든다 (`ReactFiberThenable.js`)

일시중단은 "thenable을 던진다"로 시작하지만, **실제로 던지는 값은 thenable이 아니다.** `use`가 호출하는 `trackUsedThenable`은 thenable의 `status` 확장 필드를 보고 동기적으로 분기한다.

```js
switch (thenable.status) {
  case 'fulfilled': {
    const fulfilledValue: T = thenable.value;
    return fulfilledValue;       // 이미 resolve됨 → 값을 그냥 반환, 던지지 않음
  }
  case 'rejected': {
    const rejectedError = thenable.reason;
    checkIfUseWrappedInAsyncCatch(rejectedError);
    throw rejectedError;         // 이미 reject됨 → 진짜 에러를 던짐(에러 경로)
  }
  default: {
    ...
    // Suspend.
    suspendedThenable = thenable;
    if (__DEV__) {
      needsToResetSuspendedThenableDEV = true;
    }
    throw SuspenseException;      // pending → 불투명 표식을 던짐
  }
}
```

세 갈래가 명확하다. **이미 fulfilled면 값을 그대로 반환**한다 — 던지지 않으므로 렌더가 끊기지 않는다(`use`가 같은 promise를 다시 만나면 즉시 통과하는 이유다). **rejected면 진짜 에러를 던져** 에러 경계 경로로 보낸다. **pending이면** 진짜 thenable을 모듈 변수 `suspendedThenable`에 숨겨두고, 대신 상수 `SuspenseException`을 던진다.

왜 진짜 thenable을 안 던질까? 주석이 답한다 — 사용자 코드의 `try/catch`가 우연히 그것을 삼키면 안 되기 때문이다. `SuspenseException`은 "이건 진짜 에러가 아니라 `use`의 구현 디테일이니 즉시 다시 던지라"는 메시지를 담은 불투명 표식이다. 작업 루프만 `getSuspendedThenable()`로 숨겨둔 진짜 thenable을 회수한다.

pending thenable에는 resolve/reject 리스너도 붙여, 나중에 `status`/`value`/`reason` 필드를 채우게 한다. 이것이 "Promise API의 확장"이다 — React는 thenable에 `status` expando를 달아 **다음 렌더에서 동기적으로 값을 꺼낼 수 있게** 만든다.

> `React.lazy`는 `resolveLazy`가, 레거시로 promise를 직접 throw하는 경우는 작업 루프가 직접 처리하지만, 결국 모두 `suspendedThenable`에 thenable을 싣고 throwException으로 모인다.

### `handleThrow` — 던진 값을 분류한다 (`ReactFiberWorkLoop.js`)

작업 루프는 `performUnitOfWork`를 `try/catch`로 감싼다. 무엇이 잡히든 `handleThrow`가 받아 **던진 값의 정체에 따라 "일시중단 사유(SuspendedReason)"를 정한다.**

```js
if (
  thrownValue === SuspenseException ||
  thrownValue === SuspenseActionException
) {
  thrownValue = getSuspendedThenable();           // 표식 → 진짜 thenable로 교체
  workInProgressSuspendedReason = SuspendedOnImmediate;
} else if (thrownValue === SuspenseyCommitException) {
  thrownValue = getSuspendedThenable();
  workInProgressSuspendedReason = SuspendedOnInstance;
} else if (thrownValue === SelectiveHydrationException) {
  workInProgressSuspendedReason = SuspendedOnHydration;
} else {
  const isWakeable =
    thrownValue !== null &&
    typeof thrownValue === 'object' &&
    typeof thrownValue.then === 'function';
  workInProgressSuspendedReason = isWakeable
    ? SuspendedOnDeprecatedThrowPromise   // 레거시: 직접 throw한 promise
    : SuspendedOnError;                   // 일반 에러
}
```

여기서 던진 값이 `SuspenseException`이면 회수한 thenable로 바꾸고 `SuspendedOnImmediate`로, 일반 객체이면서 `.then`이 있으면 레거시 일시중단으로, 그 외에는 `SuspendedOnError`로 분류한다. 이 사유 값이 뒤에서 "되감기를 하되 형제를 건너뛸지", "셸에서 일시중단됐는지" 등을 가른다. 핵심은 **이 시점엔 아직 스택을 건드리지 않는다**는 것 — 작업 루프 상태를 그대로 보존한 채, 다음 사이클에서 unwind할지 replay할지 결정한다.

### `throwException` — 에러와 Suspense의 공용 디스패처 (`ReactFiberThrow.js`)

이 함수가 챕터의 심장이다. 던진 값과 스택을 받아 **무엇이 이 예외를 잡을지** 결정하고 표식을 남긴다. 먼저 source fiber를 미완료로 표시한다.

```js
function throwException(root, returnFiber, sourceFiber, value, rootRenderLanes): boolean {
  // The source fiber did not complete.
  sourceFiber.flags |= Incomplete;
  ...
  if (value !== null && typeof value === 'object') {
    if (typeof value.then === 'function') {
      // This is a wakeable. The component suspended.
      const wakeable: Wakeable = value;
      resetSuspendedComponent(sourceFiber, rootRenderLanes);
      // Mark the nearest Suspense boundary to switch to rendering a fallback.
      const suspenseBoundary = getSuspenseHandler();
      ...
```

`value.then`이 함수냐로 **일시중단인지 에러인지를 가른다.** thenable이면 위쪽 분기 — `getSuspenseHandler()`로 스택에서 가장 가까운 Suspense 경계를 가져온다. 경계를 찾으면 tag별로 처리한다(`SuspenseComponent`/`ActivityComponent`/`SuspenseListComponent`/`OffscreenComponent`).

```js
if (disableLegacyMode || sourceFiber.mode & ConcurrentMode) {
  if (getShellBoundary() === null) {
    // Suspended in the "shell" of the app. This is an undesirable
    // loading state. We should avoid committing this tree.
    renderDidSuspendDelayIfPossible();
  } else {
    const current = suspenseBoundary.alternate;
    if (current === null) {
      renderDidSuspend();
    }
  }
}

suspenseBoundary.flags &= ~ForceClientRender;
markSuspenseBoundaryShouldCapture(
  suspenseBoundary, returnFiber, sourceFiber, root, rootRenderLanes,
);
```

`getShellBoundary() === null`이면 **앱의 "셸"에서 일시중단**된 것이다 — 화면에 이미 보이는(낡았더라도) 콘텐츠를 fallback으로 덮어야 하는 나쁜 상황이므로, `renderDidSuspendDelayIfPossible()`로 "이 트리는 커밋을 미루는 게 낫다"고 작업 루프에 알린다. 셸보다 깊은 곳이면 새 fallback이니 그냥 보여줘도 된다. 어느 쪽이든 `markSuspenseBoundaryShouldCapture`가 경계에 `ShouldCapture`를 단다.

그 다음 **retry를 위한 두 가지 등록**을 한다.

```js
const retryQueue: RetryQueue | null = suspenseBoundary.updateQueue;
if (retryQueue === null) {
  suspenseBoundary.updateQueue = new Set([wakeable]);
} else {
  retryQueue.add(wakeable);
}
if (disableLegacyMode || suspenseBoundary.mode & ConcurrentMode) {
  attachPingListener(root, wakeable, rootRenderLanes);
}
return false;
```

wakeable을 경계의 `updateQueue`(retryQueue)에 모아둔다 — fallback이 커밋될 때 commit 단계가 이걸 읽어 retry 리스너를 단다. 동시에 `attachPingListener`로 **렌더 도중에도** resolve를 감시한다(fallback을 커밋하기 전에 데이터가 도착할 수 있으므로). 그리고 `return false` — "치명적 아님, 복구 가능"을 뜻한다.

**경계를 못 찾으면**(`getSuspenseHandler() === null`) concurrent 루트에서는 일시중단을 허용하고(커밋 없이 무한 대기) ping 리스너만 단다. 레거시 루트에서는 에러로 전환한다.

함수 후반부가 **에러 경로**다. thenable이 아니거나, 위에서 에러로 전환됐으면 여기로 떨어진다.

```js
const errorInfo = createCapturedValueAtFiber(value, sourceFiber);
let workInProgress: Fiber = returnFiber;
do {
  switch (workInProgress.tag) {
    case HostRoot: { ... workInProgress.flags |= ShouldCapture; ... }
    case ClassComponent:
      const ctor = workInProgress.type;
      const instance = workInProgress.stateNode;
      if (
        (workInProgress.flags & DidCapture) === NoFlags &&
        (typeof ctor.getDerivedStateFromError === 'function' ||
          (instance !== null &&
            typeof instance.componentDidCatch === 'function' && ...))
      ) {
        workInProgress.flags |= ShouldCapture;
        ...
        return false;
      }
      break;
    ...
  }
  workInProgress = workInProgress.return;
} while (workInProgress !== null);
```

여기가 **에러 경계 탐색**이다. `returnFiber`부터 부모를 거슬러 올라가며 `getDerivedStateFromError`나 `componentDidCatch`를 가진 `ClassComponent`(=에러 경계)를 찾는다. 찾으면 거기에 `ShouldCapture`를 달고 에러 정보를 담은 captured update를 큐에 넣는다. 못 찾으면 `HostRoot`까지 올라가 루트가 잡는다(전체 언마운트).

**Suspense와 에러 경계가 같은 함수의 위/아래 절반**이라는 점을 보라. 둘 다 "스택을 올라가며 잡을 경계를 찾아 `ShouldCapture`를 단다"는 동일 구조다. 차이는 (1) 잡는 주체(Suspense 경계 vs 에러 경계), (2) Suspense는 retry/ping을 등록한다는 것뿐이다. `unwindWork`는 둘을 구분조차 하지 않는다.

### `markSuspenseBoundaryShouldCapture` — concurrent vs 레거시 (`ReactFiberThrow.js`)

concurrent 모드에서 이 함수는 한 줄이 본질이다.

```js
suspenseBoundary.flags |= ShouldCapture;
suspenseBoundary.lanes = rootRenderLanes;
return suspenseBoundary;
```

경계에 `ShouldCapture`만 달고 끝난다 — 실제 fallback 전환은 되감기 후 begin 단계가 한다. 함수 앞부분의 긴 분기는 **레거시 모드**용이다. 레거시 Suspense는 커밋을 미룰 수 없어서, "일시중단한 fiber가 `null`을 렌더한 척"하고 계속 진행한 뒤 경계가 complete될 때 두 번째 패스로 fallback을 그린다. 그래서 source fiber에서 lifecycle 효과 태그를 떼고(`sourceFiber.flags &= ~(LifecycleEffectMask | Incomplete)`) `DidCapture`를 즉시 단다. OSS의 기본은 concurrent 경로이므로, 레거시 분기는 호환성 잔재로 이해하면 된다.

### `unwindWork` — 스택 되감기 (`ReactFiberUnwindWork.js`)

`throwException`이 표식을 달았으면, 이제 던진 fiber부터 그 경계까지 스택을 거꾸로 풀어야 한다. `unwindUnitOfWork`(작업 루프)가 각 fiber마다 `unwindWork`를 부른다. Suspense 케이스를 보자.

```js
case SuspenseComponent: {
  popSuspenseHandler(workInProgress);
  const suspenseState: null | SuspenseState = workInProgress.memoizedState;
  if (suspenseState !== null && suspenseState.dehydrated !== null) { ... }
  const flags = workInProgress.flags;
  if (flags & ShouldCapture) {
    workInProgress.flags = (flags & ~ShouldCapture) | DidCapture;
    // Captured a suspense effect. Re-render the boundary.
    ...
    return workInProgress;
  }
  return null;
}
```

두 가지 일을 한다. **첫째, 컨텍스트 스택을 pop한다** — `popSuspenseHandler`로 이 경계가 push했던 suspense 핸들러를 되돌린다(다른 case는 host 컨텍스트·provider·cache 등을 pop). 정상 complete 단계가 컨텍스트를 pop하지 않고 건너뛰므로, 되감기가 직접 균형을 맞춰야 스택이 어긋나지 않는다.

**둘째, `ShouldCapture`가 있으면 `DidCapture`로 바꾸고 이 fiber를 반환한다.** 반환값이 non-null이면 "여기가 예외를 잡을 경계다"라는 신호 — 작업 루프는 되감기를 멈추고 이 경계를 `workInProgress`로 삼아 begin 단계로 재진입한다. `ShouldCapture`가 없으면 `null`을 반환해 "이 fiber는 경계가 아니니 계속 위로 풀라"고 한다.

`unwindUnitOfWork`가 이 반환값을 따라 루프를 돈다.

```js
const next = unwindWork(current, incompleteWork, entangledRenderLanes);
if (next !== null) {
  next.flags &= HostEffectMask;     // 호스트 효과 외 모든 효과 태그 제거
  workInProgress = next;
  return;                            // 경계에서 멈춤 → 정상 작업 루프로 복귀
}
...
const returnFiber = incompleteWork.return;
if (returnFiber !== null) {
  returnFiber.flags |= Incomplete;   // 부모도 미완료로 전파
  returnFiber.subtreeFlags = NoFlags;
  returnFiber.deletions = null;
}
```

경계를 찾으면(`next !== null`) `HostEffectMask`로 효과 태그를 정리하고 멈춘다. 못 찾으면 부모에 `Incomplete`를 전파하고 부모로 올라가 반복한다. 루트까지 풀렸는데 경계가 없으면 `workInProgressRootExitStatus = RootSuspendedAtTheShell`로 끝낸다(셸 일시중단 — 커밋 없이 대기).

`ClassComponent`(에러 경계), `HostRoot`, `OffscreenComponent`, `ActivityComponent`, `SuspenseListComponent` 케이스도 **구조가 똑같다** — pop하고, `ShouldCapture`가 있으면 `DidCapture`로 바꿔 반환한다. Suspense든 에러 경계든 되감기 코드는 단일하다. `unwindWork`에 짝인 `unwindInterruptedWork`는 예외가 아니라 **상위 우선순위 작업이 끼어들어** 진행 중 스택을 버릴 때 쓰는, 캡처 로직 없는 단순 pop 버전이다.

### `getSuspenseHandler` / `shellBoundary` — 경계 스택 (`ReactFiberSuspenseContext.js`)

`throwException`이 "가장 가까운 경계"를 어떻게 즉시 아는가? begin 단계에서 Suspense 경계에 진입할 때마다 그 경계를 스택에 push해뒀기 때문이다.

```js
const suspenseHandlerStackCursor: StackCursor<Fiber | null> = createCursor(null);

export function getSuspenseHandler(): Fiber | null {
  return suspenseHandlerStackCursor.current;
}
```

`suspenseHandlerStackCursor`는 **"지금 위치에서 가장 가까운 catch 경계"**를 가리키는 커서다. `pushPrimaryTreeSuspenseHandler`가 정상 자식(primary tree)을 렌더하기 전에 이 경계를 push하고, `popSuspenseHandler`(되감기/complete 시)가 pop한다. 그래서 `getSuspenseHandler()`는 스택 탐색 없이 O(1)로 가장 가까운 경계를 돌려준다.

대비되는 게 `pushFallbackTreeSuspenseHandler`다.

```js
export function pushFallbackTreeSuspenseHandler(fiber: Fiber): void {
  // We're about to render the fallback. If something in the fallback suspends,
  // it's akin to throwing inside of a `catch` block. This boundary should not
  // capture. Reuse the existing handler on the stack.
  reuseSuspenseHandlerOnStack(fiber);
}
```

**fallback을 렌더할 때는 자기 자신을 핸들러로 push하지 않는다.** fallback 안에서 또 일시중단되는 건 "catch 블록 안에서 다시 던지는 것"과 같아서, 이 경계가 또 잡으면 안 되기 때문이다. 대신 바깥 경계를 그대로 재사용한다. 이것이 중첩 Suspense의 fallback 전파를 자연스럽게 만든다.

`shellBoundary`는 다른 축이다 — "현재 트리에서 보이지 않는 가장 바깥 경계". 이게 `null`이면 지금 그리는 곳이 **앱의 셸**(이미 화면에 보이는 영역)이라는 뜻이고, `throwException`은 이를 보고 "fallback으로 덮는 게 나쁜 로딩 상태인지"를 판단한다(위의 `getShellBoundary() === null` 분기). 새 트리(아직 안 보이는) 안에서의 일시중단은 셸을 가리지 않으므로 fallback을 곧장 보여줘도 된다.

### `attachPingListener` / `pingSuspendedRoot` — resolve 감시와 재시도 (`ReactFiberWorkLoop.js`)

fallback을 띄웠으면, 이제 thenable이 resolve될 때 다시 렌더해야 한다. `attachPingListener`가 그 리스너를 단다.

```js
let pingCache = root.pingCache;
...
if (!threadIDs.has(lanes)) {
  workInProgressRootDidAttachPingListener = true;
  threadIDs.add(lanes);
  const ping = pingSuspendedRoot.bind(null, root, wakeable, lanes);
  ...
  wakeable.then(ping, ping);
}
```

핵심은 **중복 방지**다. `root.pingCache`에 wakeable→lanes(스레드 ID) 매핑을 두고, 같은 (wakeable, lanes) 조합엔 리스너를 한 번만 단다. 같은 promise가 여러 fiber에서 쓰여도 ping은 한 번만 울린다. `wakeable.then(ping, ping)`은 resolve·reject 양쪽에 같은 콜백을 건다 — 실패해도 일단 다시 렌더해서 에러 경로로 흘려보내야 하기 때문이다.

resolve되면 `pingSuspendedRoot`가 발화한다.

```js
function pingSuspendedRoot(root, wakeable, pingedLanes) {
  const pingCache = root.pingCache;
  if (pingCache !== null) {
    pingCache.delete(wakeable);     // 다시 던질 일 없으니 캐시 정리
  }
  markRootPinged(root, pingedLanes);
  ...
  if (
    workInProgressRoot === root &&
    isSubsetOfLanes(workInProgressRootRenderLanes, pingedLanes)
  ) {
    // 지금 렌더 중인 바로 그 작업이 핑됨 → 재시작을 고려
    if (
      workInProgressRootExitStatus === RootSuspendedWithDelay || ...
    ) {
      if ((executionContext & RenderContext) === NoContext) {
        prepareFreshStack(root, NoLanes);   // 루트부터 새로 시작
      } else { ... }
    }
    ...
  }
  ensureRootIsScheduled(root);
}
```

ping은 두 경우를 다룬다. **지금 렌더 중인 작업이 바로 그 lane에서 핑되면**, 진행 중 렌더를 버리고 루트부터 다시 시작할 수 있다(`prepareFreshStack`). 그 외에는 `markRootPinged`로 "이 lane은 이제 풀렸다"고 표시만 하고, `ensureRootIsScheduled`로 새 작업을 예약한다. 어느 쪽이든 결과는 같다 — **일시중단됐던 lane이 다시 스케줄돼 재렌더된다.**

`pingSuspendedRoot`는 fallback이 **아직 커밋되기 전**의 retry다. fallback이 이미 커밋된 뒤의 retry는 commit 단계가 retryQueue를 읽어 다른 리스너를 달고, 그것이 `resolveRetryWakeable`을 부른다.

```js
export function resolveRetryWakeable(boundaryFiber: Fiber, wakeable: Wakeable) {
  let retryLane: Lane = NoLane;
  let retryCache: ... ;
  switch (boundaryFiber.tag) {
    case SuspenseComponent:
      retryCache = boundaryFiber.stateNode;
      const suspenseState = boundaryFiber.memoizedState;
      if (suspenseState !== null) { retryLane = suspenseState.retryLane; }
      break;
    ...
  }
  if (retryCache !== null) { retryCache.delete(wakeable); }
  retryTimedOutBoundary(boundaryFiber, retryLane);
}

function retryTimedOutBoundary(boundaryFiber: Fiber, retryLane: Lane) {
  if (retryLane === NoLane) { retryLane = requestRetryLane(boundaryFiber); }
  const root = enqueueConcurrentRenderForLane(boundaryFiber, retryLane);
  if (root !== null) {
    markRootUpdated(root, retryLane);
    ensureRootIsScheduled(root);
  }
}
```

차이는 **재시작 대상의 정밀도**다. ping은 루트 전체를 다시 시작할 수 있지만, `resolveRetryWakeable`은 **경계 fiber에만** retry lane으로 업데이트를 예약한다 — 이미 화면에 fallback이 떠 있으니 그 경계만 다시 그리면 된다. 이 retry lane은 별도 우선순위라, 정상 fallback 표시를 깜빡이지 않으면서 백그라운드에서 데이터를 채운다.

## 설계 포인트 / 확장점

- **throw = 제어 흐름.** React는 예외를 에러 처리가 아니라 **렌더 중단의 수단**으로 쓴다. 컴포넌트는 평범하게 `throw`하고, 작업 루프의 `try/catch`가 그것을 잡아 스택을 되감는다. 이로써 "데이터 없음"을 알리는 데 콜백·async/await 없이 동기 코드처럼 작성할 수 있다(`use`의 토대).

- **불투명 표식으로 누수 차단.** 진짜 thenable이 아니라 `SuspenseException` 상수를 던지는 건, 사용자 `try/catch`가 일시중단 신호를 삼키는 사고를 막기 위해서다. DEV에서는 `checkIfUseWrappedInTryCatch`로 표식이 가로채였는지 감지해 경고한다.

- **에러 경계와 Suspense의 코드 공유.** `throwException` 하나가 둘을 처리하고, `unwindWork`는 둘을 구분조차 않는다. `ShouldCapture/DidCapture/Incomplete` 세 플래그가 공통 프로토콜이다 — "잡을 경계를 찾아 `ShouldCapture`를 달고, 되감기가 `DidCapture`로 바꿔 재렌더한다." 다른 점은 Suspense만 retry/ping을 등록한다는 것뿐.

- **두 단계 retry: ping(커밋 전) vs retry lane(커밋 후).** fallback 커밋 전에는 `attachPingListener`→`pingSuspendedRoot`가 루트를 재시작할 수 있고, 커밋 후에는 retryQueue→`resolveRetryWakeable`이 경계만 정밀 재렌더한다. 둘 다 결국 thenable resolve에 반응하지만 재시작 범위가 다르다.

- **셸 경계 휴리스틱.** `shellBoundary`/`getShellBoundary`로 "지금 일시중단이 보이는 콘텐츠를 가리는가"를 판단해, 셸에서의 일시중단은 커밋을 미루고(낡은 콘텐츠 유지), 새 트리에서의 일시중단은 fallback을 곧장 보여준다. `throwException` 주석의 긴 "Suspense Heuristics" 단락이 transition·throttle·delayed 케이스의 의도를 설명한다.

- **레거시 vs concurrent fork는 런타임 분기.** 이 메커니즘에는 파일 교체 fork가 없다. `disableLegacyMode`·`mode & ConcurrentMode` 같은 **런타임 if**로 레거시(커밋 못 미룸, 동기 fallback, ping 없음)와 concurrent(되감기·ping·retry lane)를 가른다. OSS 기본은 concurrent 경로다.

- **무한 ping 루프 방어.** `trackUsedThenable`은 `root.shellSuspendCounter > 100`이면 "캐시되지 않은 promise로 인한 무한 핑 루프"로 보고 에러를 던진다 — 흔히 `'use client'` 잘못 붙인 async 클라이언트 컴포넌트가 원인이다.

## 정리

렌더 중 컴포넌트가 데이터를 못 구하면 thenable을 던진다 — 정확히는 `trackUsedThenable`이 pending thenable을 숨기고 불투명 표식 `SuspenseException`을 throw한다. 작업 루프의 `handleThrow`가 이를 잡아 진짜 thenable을 회수하고 일시중단 사유를 분류한 뒤, `throwAndUnwindWorkLoop`가 `throwException`을 부른다. `throwException`은 `getSuspenseHandler()`로 가장 가까운 Suspense 경계를 찾아 `ShouldCapture`를 달고, retryQueue에 wakeable을 모으고 `attachPingListener`로 resolve를 감시한다 — 같은 함수의 나머지 절반은 동일한 방식으로 에러 경계를 찾는다. 이어 `unwindUnitOfWork`가 `unwindWork`를 반복 호출해 던진 fiber부터 그 경계까지 컨텍스트 스택을 pop하고, 경계에서 `ShouldCapture→DidCapture`로 바꿔 begin 단계로 복귀시킨다 — 경계는 이제 fallback을 그린다. thenable이 resolve되면 `pingSuspendedRoot`(커밋 전) 또는 `resolveRetryWakeable`(커밋 후)이 그 경계를 다시 스케줄해 정상 콘텐츠로 retry한다. 던지기·되감기·재시도라는 이 왕복이 일시중단의 전부이며, 에러 경계가 같은 길을 공유한다는 것이 이 설계의 핵심이다.
