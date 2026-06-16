# 04. 작업 루프 — render와 commit의 두 단계 분리

> React 19.3.0 (main 브랜치) 기준 · 핵심 소스 `packages/react-reconciler/src/ReactFiberWorkLoop.js`, `packages/react-reconciler/src/Scheduler.js`

## 무엇을 / 왜

`setState`나 `useState`의 dispatch 한 번이 화면을 어떻게 바꾸는가? 그 전 과정을 한 파일이 지휘한다 — `ReactFiberWorkLoop.js`다. 이 파일은 5,600줄이 넘는 reconciler의 심장으로, **"업데이트가 예약되면 트리를 다시 그리고, 다 그렸으면 DOM에 반영한다"**는 한 문장을 구현한다.

핵심은 이 과정이 **두 단계로 명확히 갈린다**는 것이다.

- **render 단계 (작업 단계)**: 새 fiber 트리를 만든다. 컴포넌트 함수를 호출하고 변경점을 계산하지만 **DOM은 건드리지 않는다**. 순수하고, **중단·재시작·폐기가 가능**하다. 시간이 오래 걸리면 브라우저에 양보(yield)했다가 나중에 이어서 한다.
- **commit 단계 (반영 단계)**: render가 만든 트리를 실제 DOM·ref·effect에 적용한다. **부수효과(side effect)가 발생**하고, **한 번 시작하면 동기적으로 끝까지** 간다 — 중간에 끊으면 사용자가 반쯤 그려진 화면을 보게 되기 때문이다.

이 분리가 Concurrent React의 토대다. render는 끊을 수 있으니 급한 입력에 양보할 수 있고, commit은 끊지 않으니 화면 일관성이 깨지지 않는다. 이 챕터는 `scheduleUpdateOnFiber`(업데이트 예약)에서 출발해 `performWorkOnRoot`(작업 시작) → `workLoop`(트리 순회) → `performUnitOfWork`(fiber 한 칸 처리)로 이어지는 render 단계를 따라가고, render가 끝난 뒤 `commitRoot`로 넘어가는 경계까지 짚는다. 우선순위(lane)·beginWork/completeWork 내부·commit 단계의 세부는 각각 별도 챕터로 넘긴다.

## 핵심 모듈 / 상태

작업 루프는 객체 인스턴스가 아니라 **모듈 전역 변수 한 묶음**으로 자기 상태를 관리한다. 한 번에 하나의 render만 진행되므로 전역으로 충분하다(`ReactFiberWorkLoop.js` 상단).

```
┌──────────────────────────────────────────────────────────────────┐
│  executionContext   지금 어느 단계인가 (비트 플래그)               │
│     NoContext(0b000) / RenderContext(0b010) / CommitContext(0b100) │
│                                                                    │
│  workInProgressRoot       지금 작업 중인 FiberRoot (없으면 null)   │
│  workInProgress           지금 처리 중인 fiber 한 칸 (커서)        │
│  workInProgressRootRenderLanes   이번 render의 우선순위 집합        │
│  entangledRenderLanes     begin/complete가 보는 lane (superset)    │
│  workInProgressRootExitStatus    render 결과 (Completed/Suspended/ │
│                                   Errored/InProgress ...)          │
│  workInProgressSuspendedReason   왜 멈췄나 (데이터 대기·에러 등)   │
└──────────────────────────────────────────────────────────────────┘
```

`executionContext`가 단계 분리의 깃발이다. render에 들어가면 `RenderContext` 비트를 켜고, commit에 들어가면 `CommitContext`를 켠다. 두 단계가 절대 겹치면 안 되므로, `performWorkOnRoot`와 `completeRoot`는 진입하자마자 이렇게 막는다.

```js
if ((executionContext & (RenderContext | CommitContext)) !== NoContext) {
  throw new Error('Should not already be working.');
}
```

`workInProgress`는 트리를 훑는 **커서**다. 작업 루프는 이 커서를 한 칸씩 옮기며 트리를 깊이 우선으로 내려갔다 올라온다. 커서가 `null`이 되면 트리를 다 그린 것이다.

상태 묶음의 출처는 모두 다음 한 곳이다.

```js
let executionContext: ExecutionContext = NoContext;
let workInProgressRoot: FiberRoot | null = null;
let workInProgress: Fiber | null = null;
```

## 동작 흐름 — dispatch 한 번이 DOM 반영까지 가는 길

대표 시나리오: 이벤트 핸들러 안에서 `setState`가 호출됐다. 이것이 `scheduleUpdateOnFiber`로 들어와 화면이 갱신될 때까지의 전 과정이다.

```
 setState() ─▶ scheduleUpdateOnFiber(root, fiber, lane)
      │  markRootUpdated(root, lane)   "이 root에 할 일이 생겼다"
      │  ensureRootIsScheduled(root)   scheduler에 콜백 1개 예약
      ▼
 ─ ─ ─ (scheduler가 다음 양보 시점에 호출) ─ ─ ─
      ▼
 performWorkOnRoot(root, lanes, forceSync)
      │  shouldTimeSlice = ?  (blocking/expired lane이면 false)
      │
      ├─ true  ──▶ renderRootConcurrent(root, lanes)   ← 중단 가능
      └─ false ──▶ renderRootSync(root, lanes, true)    ← 끝까지 동기
                          │
   ┌──────── RENDER 단계 (executionContext |= RenderContext) ────────┐
   │  prepareFreshStack(root, lanes)                                 │
   │      workInProgress = createWorkInProgress(root.current)        │
   │                                                                 │
   │  workLoop:   while (workInProgress !== null [&& !shouldYield()])│
   │      performUnitOfWork(workInProgress)                          │
   │          ├ beginWork()   → 자식 fiber 반환 (트리 내려감)        │
   │          └ 자식 없으면 completeUnitOfWork()                     │
   │                ├ completeWork()  (DOM 노드 생성·effect 수집)    │
   │                ├ sibling 있으면 → 옆으로                        │
   │                └ 없으면 → 부모로 올라감                          │
   │  ↑ 양보 시 return RootInProgress → 나중에 같은 자리에서 재개    │
   └─────────────────────────────────────────────────────────────────┘
      │  workInProgress === null  → exitStatus = RootCompleted
      ▼
 finishConcurrentRender(root, exitStatus, finishedWork, lanes)
      │  Suspended면 commit 보류 / Completed면 진행
      ▼
 completeRoot → commitRoot(root, finishedWork, ...)
   ┌──────── COMMIT 단계 (executionContext |= CommitContext) ────────┐
   │  before mutation → mutation(DOM 변경) → layout effect           │
   │  root.current = finishedWork   ("현재 트리" 교체)               │
   │  중단 없음 — 동기적으로 끝까지                                   │
   └─────────────────────────────────────────────────────────────────┘
```

### 1단계 — `scheduleUpdateOnFiber`: 업데이트를 예약한다

모든 업데이트의 입구다. 이 함수는 **직접 렌더하지 않는다.** 단지 "이 root에 이 lane의 일이 생겼다"고 표시하고, scheduler에 콜백을 한 번 예약할 뿐이다.

```js
// Mark that the root has a pending update.
markRootUpdated(root, lane);
...
ensureRootIsScheduled(root);
```

`markRootUpdated`가 root의 `pendingLanes`에 이번 lane을 더하고, `ensureRootIsScheduled`가 scheduler에게 "나중에 `performWorkOnRoot`를 불러달라"고 콜백을 등록한다. 즉 업데이트와 실제 작업은 **시간적으로 분리**된다 — 한 이벤트에서 `setState`를 10번 불러도 콜백은 한 번만 예약되고(배칭), 실제 render는 이벤트가 끝난 뒤 한 번에 일어난다.

함수 앞부분에는 흥미로운 예외가 있다. 이미 진행 중인 render가 데이터를 기다리며 멈춰 있다면, 새 업데이트가 그 막힘을 풀 수도 있으니 **진행 중인 시도를 버리고 처음부터 다시 시작**한다.

```js
if (
  (root === workInProgressRoot &&
    (workInProgressSuspendedReason === SuspendedOnData ||
      workInProgressSuspendedReason === SuspendedOnAction)) ||
  root.cancelPendingCommit !== null
) {
  // The incoming update might unblock the current render. Interrupt the
  // current attempt and restart from the top.
  prepareFreshStack(root, NoLanes);
  ...
}
```

render가 **폐기 가능**하기에 가능한 일이다. 이미 그리던 트리를 통째로 버려도, DOM은 아직 안 건드렸으니 아무 손해가 없다.

### 2단계 — `performWorkOnRoot`: 동기로 갈지, 시간 분할로 갈지 정한다

scheduler가 예약된 콜백을 실행하면 이 함수가 불린다. 첫 결정은 **"이 작업을 끊을 수 있게 할까(time slicing), 아니면 한 번에 끝낼까"**다.

```js
const shouldTimeSlice =
  (!forceSync &&
    !includesBlockingLane(lanes) &&
    !includesExpiredLane(root, lanes)) ||
  checkIfRootIsPrerendering(root, lanes);

let exitStatus: RootExitStatus = shouldTimeSlice
  ? renderRootConcurrent(root, lanes)
  : renderRootSync(root, lanes, true);
```

세 조건이 모두 만족돼야 시간 분할을 쓴다.

- **`!forceSync`**: 강제 동기 플러시(`flushSync`)가 아니어야 한다.
- **`!includesBlockingLane(lanes)`**: lane이 `SyncLane`·`DefaultLane`·`InputContinuousLane` 같은 **블로킹 우선순위가 아니어야** 한다(`includesBlockingLane`은 이들의 집합을 검사한다). 이런 lane은 사용자가 즉시 결과를 봐야 하므로 끊지 않고 동기로 끝낸다.
- **`!includesExpiredLane(root, lanes)`**: 작업이 **만료(굶주림)되지 않았어야** 한다. 저우선순위 작업이라도 너무 오래 밀리면 expired로 표시돼 동기 실행으로 전환된다 — scheduler의 "만료 작업은 양보 없이 끝까지" 규칙(`../scheduler/02-스케줄링-루프와-시간분할.md`)과 같은 굶주림 방지다.

`renderRootConcurrent`는 중단 가능한 render이고, `renderRootSync`는 끝까지 동기로 가는 render다. render가 끝나면 `exitStatus`(완료/일시중단/에러 등)를 받고, 그 값에 따라 commit으로 넘길지 보류할지를 뒤의 `finishConcurrentRender`가 판단한다.

### 3단계 — `prepareFreshStack`: 새 작업 커서를 세운다

render를 처음 시작하거나(root·lane이 바뀌었으면) 재시작할 때, 작업 커서를 깨끗이 초기화한다.

```js
resetWorkInProgressStack();
workInProgressRoot = root;
const rootWorkInProgress = createWorkInProgress(root.current, null);
workInProgress = rootWorkInProgress;
workInProgressRootRenderLanes = lanes;
workInProgressSuspendedReason = NotSuspended;
...
workInProgressRootExitStatus = RootInProgress;
```

`createWorkInProgress(root.current, null)`이 핵심이다. React는 두 벌의 트리를 유지한다 — 화면에 떠 있는 **current 트리**와, 지금 만드는 **work-in-progress(WIP) 트리**다. `createWorkInProgress`는 current fiber의 짝(`alternate`)을 만들어 재사용한다. 이 **더블 버퍼링** 덕분에, WIP 트리를 다 그릴 때까지 current 트리는 그대로 화면에 남아 있고, commit 순간 한 번에 교체된다.

커서(`workInProgress`)를 이 새 WIP 루트로 놓고, exit status를 `RootInProgress`로 리셋한 뒤 작업 루프로 들어간다.

### 4단계 — `renderRootSync` / `renderRootConcurrent`: render 단계의 골격

두 함수는 구조가 거의 같다. render 단계의 시작과 끝을 감싼다.

```js
const prevExecutionContext = executionContext;
executionContext |= RenderContext;          // ← render 단계 진입 표시
const prevDispatcher = pushDispatcher(root.containerInfo);
...
if (workInProgressRoot !== root || workInProgressRootRenderLanes !== lanes) {
  ...
  prepareFreshStack(root, lanes);            // 새 시작이면 커서 초기화
}
// 아니면: 이전에 양보한 자리에서 그대로 이어감
```

진입하면서 `executionContext |= RenderContext`로 깃발을 켜고, `pushDispatcher`로 Hooks dispatcher를 render용으로 바꾼다(이것이 render 중에만 Hooks를 쓸 수 있는 이유다). 주목할 점은 root·lane이 **그대로면 `prepareFreshStack`을 건너뛴다**는 것 — 즉 이전에 양보하고 떠났던 그 `workInProgress` 자리에서 **끊김 없이 이어서** 작업한다. 이것이 "중단 후 재개"의 메커니즘이다.

루프 본체는 `try/catch`로 감싸 컴포넌트가 던지는 것(suspense의 promise나 에러)을 잡는다.

```js
outer: do {
  try {
    ...
    workLoopSync();                     // renderRootSync
    // 또는 workLoopConcurrentByScheduler() / workLoopConcurrent(...)  (renderRootConcurrent)
    exitStatus = workInProgressRootExitStatus;
    break;
  } catch (thrownValue) {
    handleThrow(root, thrownValue);     // suspense·에러를 SuspendedReason으로 변환
  }
} while (true);
```

차이는 끝맺음에 있다. `renderRootSync`는 항상 트리를 끝까지 그리지만, `renderRootConcurrent`는 양보로 도중에 나올 수 있어 마지막에 이렇게 확인한다.

```js
// renderRootConcurrent 끝부분
if (workInProgress !== null) {
  // Still work remaining.
  return RootInProgress;        // ← 아직 안 끝남. 나중에 재개
} else {
  // Completed the tree.
  workInProgressRoot = null;
  ...
  return workInProgressRootExitStatus;
}
```

커서가 남아 있으면(`workInProgress !== null`) `RootInProgress`를 반환한다 — `performWorkOnRoot`는 이걸 보고 commit을 미루고 scheduler에 다음 조각을 맡긴다.

### 5단계 — `workLoop`: 트리를 한 칸씩, 양보하며 훑는다

여기서 render의 두 모드가 갈린다. 동기 모드는 단순하다 — 양보를 묻지 않고 커서가 빌 때까지 돈다.

```js
/** @noinline */
function workLoopSync() {
  // Perform work without checking if we need to yield between fiber.
  while (workInProgress !== null) {
    performUnitOfWork(workInProgress);
  }
}
```

동시성 모드는 **매 fiber 사이에 "양보할 때인가"를 묻는다.** OSS 기본 빌드(`enableThrottledScheduling = false`)에서 쓰이는 함수가 이것이다.

```js
/** @noinline */
function workLoopConcurrentByScheduler() {
  // Perform work until Scheduler asks us to yield
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}
```

`shouldYield()`는 `Scheduler.js`가 scheduler 패키지에서 재노출한 함수다(`packages/react-reconciler/src/Scheduler.js`).

```js
export const shouldYield = Scheduler.unstable_shouldYield;
```

즉 reconciler는 **자기 루프 안에서 scheduler에게 직접 "5ms 지났니, 페인트 밀렸니?"를 묻는다.** scheduler가 `true`를 주면 루프가 멈추고, `workInProgress`는 멈춘 fiber를 가리킨 채 전역에 남는다. 함수가 그냥 return하면 제어권이 브라우저로 돌아가고, 다음 조각에서 `renderRootConcurrent`가 같은 커서로 이어받는다 — 이것이 **시간 분할된, 중단 가능한 render**다. scheduler 쪽 메커니즘은 [scheduler 02장](../scheduler/02-스케줄링-루프와-시간분할.md)이 자세히 다룬다.

(실험적 플래그 `enableThrottledScheduling`이 켜지면 대신 `workLoopConcurrent`가 쓰여, transition/retry는 25ms마다·idle은 5ms마다 직접 시간을 재며 양보한다. 또 `act` 테스트 스코프 안에서는 `shouldYield`를 믿을 수 없어 `workLoopSync`로 강제된다.)

### 6단계 — `performUnitOfWork`: fiber 한 칸을 처리한다

작업의 최소 단위다. fiber 하나에 대해 `beginWork`를 호출하고, 자식이 있으면 거기로 내려가고 없으면 완료 처리한다.

```js
function performUnitOfWork(unitOfWork: Fiber): void {
  // The current, flushed, state of this fiber is the alternate.
  const current = unitOfWork.alternate;

  let next;
  ...
  next = beginWork(current, unitOfWork, entangledRenderLanes);

  unitOfWork.memoizedProps = unitOfWork.pendingProps;
  if (next === null) {
    // If this doesn't spawn new work, complete the current work.
    completeUnitOfWork(unitOfWork);
  } else {
    workInProgress = next;
  }
}
```

`beginWork`는 컴포넌트를 호출(또는 메모이즈 비교)해 자식 fiber를 만들어 반환한다(상세는 재조정 챕터). 핵심 분기는 마지막 세 줄이다.

- `next`(자식)가 있으면 → 커서를 자식으로 옮긴다. 트리를 **더 깊이 내려간다**.
- `next`가 `null`이면(자식 없음, 리프 도달) → `completeUnitOfWork`로 **올라가기 시작**한다.

`beginWork` 호출 전 `current = unitOfWork.alternate`로 짝(이전 트리의 같은 fiber)을 꺼내는 데 주목하자 — render는 항상 "current는 그대로 두고 alternate(WIP)에 쓴다"는 더블 버퍼링 위에서 돈다. **DOM은 이 단계에서 전혀 바뀌지 않는다.** 만들어지는 건 fiber 객체와, fiber에 붙는 effect 플래그뿐이다.

### 7단계 — `completeUnitOfWork`: 올라가며 마무리하고 옆으로 간다

리프에 닿으면 트리를 거슬러 올라가며 각 fiber를 완성한다. 깊이 우선 순회의 "되돌아오는" 절반이다.

```js
function completeUnitOfWork(unitOfWork: Fiber): void {
  let completedWork: Fiber = unitOfWork;
  do {
    ...
    const returnFiber = completedWork.return;
    ...
    next = completeWork(current, completedWork, entangledRenderLanes);
    if (next !== null) {
      workInProgress = next;     // complete가 새 일을 낳음 → 그리로
      return;
    }

    const siblingFiber = completedWork.sibling;
    if (siblingFiber !== null) {
      workInProgress = siblingFiber;   // 형제가 있으면 옆으로
      return;
    }
    completedWork = returnFiber;        // 없으면 부모로 올라가 반복
    workInProgress = completedWork;
  } while (completedWork !== null);

  // We've reached the root.
  if (workInProgressRootExitStatus === RootInProgress) {
    workInProgressRootExitStatus = RootCompleted;
  }
}
```

`completeWork`는 호스트 컴포넌트라면 실제 DOM 노드를 **메모리에 생성**하고(아직 화면엔 안 붙인다), 자식들의 effect 플래그를 부모로 모아 올린다(`bubbleProperties`). 순회 규칙은 단순하다 — **형제가 있으면 옆으로, 없으면 부모로.** 이렇게 트리 전체를 한 바퀴 돌아 루트까지 올라오면 `workInProgressRootExitStatus = RootCompleted`로 표시하고, 커서는 `null`이 되어 `workLoop`가 끝난다.

만약 어떤 fiber가 `Incomplete` 플래그를 달고 있으면(자식이 suspense·에러로 완료 못 함) 여기서 `unwindUnitOfWork`로 갈라져 가장 가까운 경계(Suspense/Error boundary)까지 스택을 되감는다. 이 경로는 일시중단·에러 처리 챕터의 영역이다.

### 8단계 — render → commit 경계: `finishConcurrentRender`

`workLoop`가 트리를 다 그리면 `performWorkOnRoot`의 do-while이 결과를 점검한 뒤 `finishConcurrentRender`를 부른다. 이 함수가 **"commit해도 되는가"**의 판정자다.

```js
switch (exitStatus) {
  case RootSuspendedWithDelay: {
    if (!includesOnlyTransitions(lanes) && !includesOnlyRetries(lanes)) {
      break;                  // placeholder를 commit
    }
  }
  // Fallthrough
  case RootSuspendedAtTheShell: {
    // transition이면 commit 없이 데이터를 더 기다린다
    markRootSuspended(root, lanes, ...);
    return;                   // ← commit하지 않고 빠져나감
  }
  case RootErrored:
  case RootSuspended:
  case RootCompleted: {
    break;                    // commit 진행
  }
}
```

트리가 완성됐어도(`RootCompleted`) 바로 commit하지만, 데이터를 기다리며 멈춘 경우(`RootSuspendedAtTheShell` 등)에는 **commit을 보류**하고 더 나은 데이터를 기다린다 — 사용자에게 로딩 스피너를 너무 일찍·너무 자주 보이지 않게 하는 throttling이 여기 들어 있다. commit해도 좋다고 판정되면 `completeRoot`를 거쳐 `commitRoot`가 호출된다.

`commitRoot`는 진입하면서 단계를 바꾼다 — 이 챕터가 추적해 온 경계의 반대편이다.

```js
// commitRoot 내부
executionContext |= CommitContext;
```

여기서부터는 **동기·부수효과의 세계**다. before-mutation → mutation(실제 DOM 삽입·삭제·갱신) → `root.current = finishedWork`(현재 트리를 WIP로 교체) → layout effect 순서로, **단 한 번도 양보하지 않고** 끝까지 간다. commit 단계의 세 하위 단계와 passive effect 처리는 commit 챕터에서 다룬다.

## 핵심 함수 요약

| 함수 | 역할 |
|------|------|
| `scheduleUpdateOnFiber` | 업데이트 입구. lane을 root에 표시하고 scheduler에 콜백 1개 예약(배칭) |
| `performWorkOnRoot` | `shouldTimeSlice` 판정 → concurrent/sync render 선택 → 결과 점검 → commit 분기 |
| `prepareFreshStack` | `createWorkInProgress`로 WIP 루트를 만들고 커서·exit status 초기화(더블 버퍼링) |
| `workLoopConcurrentByScheduler` | 매 fiber 사이 `shouldYield()`를 물어 양보하는 동시성 루프 (OSS 기본) |
| `performUnitOfWork` | `beginWork`로 한 칸 처리 → 자식 있으면 내려가고 없으면 `completeUnitOfWork` |
| `completeUnitOfWork` | `completeWork`로 올라가며 마무리, 형제/부모로 순회, 루트 도달 시 `RootCompleted` |

## 설계 포인트 / 확장점

- **render는 순수·중단가능, commit은 동기·부수효과.** 이 한 줄이 전체 설계의 축이다. render 단계에서 만들어지는 건 fiber 객체와 effect 플래그뿐(DOM 무변경)이라 언제든 버리거나 멈출 수 있고, commit은 DOM을 실제로 바꾸므로 일관성을 위해 끊지 않는다. `executionContext`의 `RenderContext`/`CommitContext` 비트가 이 경계를 런타임에 강제한다("Should not already be working" 가드).
- **더블 버퍼링(`alternate`).** current 트리와 WIP 트리 두 벌을 두고, render는 WIP에만 쓴다. commit 순간 `root.current = finishedWork` 한 줄로 교체된다. 그래서 render가 도중에 폐기돼도 화면(current)은 멀쩡하다.
- **양보 = return, 재개 = 같은 커서.** 동시성 render에 "멈춤" 코드는 없다. `workLoop`가 `shouldYield()`에 멈춰 return하면 `workInProgress`가 전역에 남고, 다음 조각에서 `renderRootConcurrent`가 root·lane이 같음을 보고 `prepareFreshStack`을 건너뛰어 그 자리에서 이어간다.
- **블로킹·만료 lane은 시간 분할을 끈다.** `includesBlockingLane`(Sync/Default 등)이나 `includesExpiredLane`(굶주린 작업)이면 `renderRootSync`로 한 번에 끝낸다. 급한 일과 굶주린 일에는 끊김 없는 동기 실행을 보장하는 것이다.
- **호스트 분리.** `performUnitOfWork`가 부르는 `beginWork`/`completeWork`는 DOM·Native·Test 어디서나 같다. 실제 노드 생성은 `react-reconciler/src/forks/ReactFiberConfig.*.js`(host config)로 위임돼, 작업 루프 자체는 렌더 타깃과 무관하다.
- **`Scheduler.js`는 얇은 래퍼.** reconciler는 scheduler 패키지를 직접 import하지 않고 `Scheduler.js`를 통해 `scheduleCallback`·`shouldYield`·`now` 등을 재노출받아 쓴다(CommonJS interop 때문). 작업 루프와 scheduler의 접점이 이 한 파일에 모여 있다.

## 정리

`scheduleUpdateOnFiber`는 업데이트를 root의 lane에 표시하고 scheduler에 콜백 하나만 예약한다(배칭). scheduler가 그 콜백을 실행하면 `performWorkOnRoot`가 블로킹·만료 여부로 시간 분할 가능성을 판정해 `renderRootConcurrent` 또는 `renderRootSync`로 들어간다. render 단계는 `executionContext`에 `RenderContext`를 켜고, `prepareFreshStack`이 더블 버퍼링으로 WIP 트리를 세운 뒤, `workLoop`가 `performUnitOfWork`(beginWork로 내려가고 completeUnitOfWork로 올라옴)를 커서가 빌 때까지 돌린다 — 동시성 모드에서는 매 fiber 사이 `shouldYield()`로 양보하며, 양보는 단지 return이고 재개는 같은 커서에서 이어진다. 이 단계는 순수해서 DOM을 건드리지 않고 언제든 폐기·재시작된다. 트리가 완성되면 `finishConcurrentRender`가 commit 여부를 판정하고, 통과하면 `commitRoot`가 `CommitContext`로 전환해 부수효과를 **양보 없이 동기적으로** 끝까지 적용한다. "render는 끊을 수 있고 commit은 끊지 않는다" — 이 분리가 Concurrent React를 가능케 하는 핵심 원리다.
