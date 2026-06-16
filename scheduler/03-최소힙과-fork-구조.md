# 03. 최소 힙과 fork 구조

## 무엇을 / 왜

앞의 두 챕터는 작업이 어떤 순서로 정렬되고(1장) 어떻게 실행되는지(2장)를 다뤘다. 그 바탕에는 두 가지 기반 설비가 있다.

1. **자료구조**: 두 큐(taskQueue·timerQueue)는 어떻게 "항상 가장 급한 것이 맨 앞"을 유지하는가 — `SchedulerMinHeap.js`.
2. **fork**: 같은 scheduler가 브라우저·React Native·테스트·실험 환경에서 서로 다르게 동작해야 한다. 이 차이를 어떻게 파일 단위로 분리하는가 — `forks/`와 feature flag.

이 챕터는 이 두 인프라를 설명한다. fork 구조는 React 전반의 공통 패턴이라, 여기서 한 번 제대로 이해하면 다른 패키지에도 그대로 적용된다.

## 핵심 모듈 — 배열 기반 최소 힙

### 왜 힙인가

scheduler는 매번 "가장 만료가 빠른 작업"을 꺼내야 한다. 정렬된 배열을 쓰면 삽입이 O(n), 정렬 안 된 배열은 꺼내기가 O(n)이다. **이진 최소 힙(binary min heap)**은 삽입·삭제 모두 O(log n)이고 맨 앞 조회는 O(1)이라, 큐가 커져도 안정적이다. `packages/scheduler/src/SchedulerMinHeap.js`가 이를 평범한 JS 배열 위에 구현한다.

### 노드와 공개 연산

```js
type Heap<T: Node> = Array<T>;
type Node = {
  id: number,
  sortIndex: number,
  ...
};
```

힙이 요구하는 것은 노드가 `id`와 `sortIndex` 두 필드만 가지는 것뿐이다. Task의 다른 필드(callback·priorityLevel 등)는 힙이 알 바 아니다. 공개 API는 세 개다.

```js
export function push<T: Node>(heap: Heap<T>, node: T): void {
  const index = heap.length;
  heap.push(node);
  siftUp(heap, node, index);
}

export function peek<T: Node>(heap: Heap<T>): T | null {
  return heap.length === 0 ? null : heap[0];
}

export function pop<T: Node>(heap: Heap<T>): T | null {
  if (heap.length === 0) {
    return null;
  }
  const first = heap[0];
  const last = heap.pop();
  if (last !== first) {
    heap[0] = last;
    siftDown(heap, last, 0);
  }
  return first;
}
```

- `peek`은 루트(`heap[0]`)를 그냥 본다 — 항상 최솟값이다. O(1).
- `push`는 배열 끝에 넣고 `siftUp`으로 제자리까지 끌어올린다.
- `pop`은 루트를 떼고, 마지막 원소를 루트 자리에 올린 뒤 `siftDown`으로 내려보낸다. 마지막 원소가 곧 루트였던 경우(원소 1개)는 그대로 반환한다.

### 정렬 기준 — `compare`

힙의 순서를 정하는 비교 함수가 scheduler 정렬 규칙의 단일 출처다.

```js
function compare(a: Node, b: Node) {
  // Compare sort index first, then task id.
  const diff = a.sortIndex - b.sortIndex;
  return diff !== 0 ? diff : a.id - b.id;
}
```

`sortIndex`(1장: taskQueue에선 expirationTime, timerQueue에선 startTime)를 먼저 비교하고, **같으면 `id`로 깬다.** `id`는 `taskIdCounter++`로 매겨지는 삽입 순서이므로(1장), 만료 시각이 동일한 두 작업은 **먼저 스케줄된 것이 먼저 실행된다**(FIFO 안정성). 시간 슬라이스가 같은 우선순위의 작업들 사이에서 순서가 뒤섞이지 않게 보장하는 장치다.

### siftUp / siftDown — O(log n)의 실제

```js
function siftUp<T: Node>(heap: Heap<T>, node: T, i: number): void {
  let index = i;
  while (index > 0) {
    const parentIndex = (index - 1) >>> 1;
    const parent = heap[parentIndex];
    if (compare(parent, node) > 0) {
      // The parent is larger. Swap positions.
      heap[parentIndex] = node;
      heap[index] = parent;
      index = parentIndex;
    } else {
      // The parent is smaller. Exit.
      return;
    }
  }
}
```

`(index - 1) >>> 1`은 부모 인덱스 계산이다. 부호 없는 우측 시프트(`>>>`)로 빠르게 2로 나눈다. 부모가 더 크면(`compare > 0`) 자리를 바꾸며 위로 올라가고, 부모가 더 작거나 같으면 멈춘다 — 트리 높이만큼만 도니 O(log n)이다. `siftDown`은 반대로 두 자식 중 작은 쪽과 비교하며 내려가는데, `halfLength = length >>> 1`로 "자식이 있는 마지막 노드"까지만 순회한다.

> 주의: 이 힙은 **임의 노드 삭제를 지원하지 않는다.** `pop`은 루트만 뗀다. 그래서 작업 취소(`unstable_cancelCallback`)는 힙에서 제거하지 않고 `task.callback = null`로만 표시하고, `workLoop`/`advanceTimers`가 큐 앞에서 만났을 때 비로소 `pop`한다(2장). 소스 주석이 이 결정을 명시한다 — "you can't remove arbitrary nodes from an array based heap, only the first one."

## fork 구조 — 한 모듈의 네 가지 얼굴

scheduler는 환경별로 동작이 달라야 한다. 브라우저는 `MessageChannel`로 양보하고, React Native는 C++ 네이티브 스케줄러를 쓰고, 테스트는 실제 시간 대신 가상 시간을 쓰고 싶다. React는 이를 **`if`문이 아니라 파일 교체**로 푼다. 진입점이 어떤 fork를 가리키는지가 곧 빌드의 동작을 정한다.

```
   진입 파일                         →  실제 구현 (forks/)            쓰이는 곳
   ─────────────────────────────────────────────────────────────────────────
   index.js                         →  Scheduler.js                 브라우저 (OSS 기본)
   index.native.js                  →  SchedulerNative.js           React Native
   unstable_mock.js                 →  SchedulerMock.js             테스트
   unstable_post_task.js            →  SchedulerPostTask.js         실험적 (postTask)
```

진입 파일은 한 줄짜리 재노출이다. 예를 들어 `packages/scheduler/index.js`는:

```js
export * from './src/forks/Scheduler';
```

`index.native.js`는 `./src/forks/SchedulerNative`를, `unstable_mock.js`는 `SchedulerMock`을, `unstable_post_task.js`는 `SchedulerPostTask`를 재노출한다. 번들러가 어느 진입점을 쓰느냐로 구현이 통째로 바뀐다.

### `SchedulerNative.js` — 네이티브로 위임, 없으면 폴백

React Native(신아키텍처)는 우선순위 스케줄링을 C++ 런타임에서 직접 한다. 이 fork는 그 네이티브 바인딩이 있으면 거기로 위임하고, 없으면 JS 구현으로 떨어진다.

```js
declare const nativeRuntimeScheduler: void | NativeSchedulerType;

export const unstable_scheduleCallback: (
  priorityLevel: PriorityLevel,
  callback: Callback,
) => Task =
  typeof nativeRuntimeScheduler !== 'undefined'
    ? nativeRuntimeScheduler.unstable_scheduleCallback
    : Scheduler.unstable_scheduleCallback;
```

모든 export가 이 패턴이다 — `nativeRuntimeScheduler`가 정의돼 있으면 네이티브 메서드를, 아니면 `Scheduler`(브라우저 fork)의 것을 쓴다. `NativeSchedulerType` 주석은 이 타입이 react-native의 `RuntimeSchedulerBinding.cpp`가 지원하는 메서드와 인자를 그대로 반영해야 한다고 못박는다.

흥미로운 점은 네이티브가 **구현하지 않는** 함수들을 일부러 막아 둔 것이다.

```js
// These were never implemented on the native scheduler because React never calls them.
// For consistency, let's disable them altogether and make them throw.
export const unstable_next: any = throwNotImplemented;
export const unstable_runWithPriority: any = throwNotImplemented;
export const unstable_wrapCallback: any = throwNotImplemented;
export const unstable_forceFrameRate: any = throwNotImplemented;
```

파일 맨 끝의 `null as any as ... as SchedulerExportsType` 한 줄은 Flow 타입 트릭으로, **이 fork의 export 집합이 원본 `Scheduler.js`와 정확히 일치하는지** 컴파일 타임에 검증한다. fork끼리 API가 어긋나는 것을 막는 안전장치다.

### `SchedulerMock.js` — 가상 시간 테스트 엔진

테스트는 "5ms 기다리기"를 실제로 기다리고 싶지 않다. Mock fork는 시간을 변수로 만들어 직접 전진시킨다.

```js
let currentMockTime: number = 0;
...
function getCurrentTime(): number {
  return currentMockTime;
}

function unstable_advanceTime(ms: number) {
  ...
  currentMockTime += ms;
  if (scheduledTimeout !== null && timeoutTime <= currentMockTime) {
    scheduledTimeout(currentMockTime);
    timeoutTime = -1;
    scheduledTimeout = null;
  }
}
```

`getCurrentTime`이 실제 시계 대신 `currentMockTime`을 반환하고, 테스트가 `unstable_advanceTime`으로 그 값을 밀면 만료·타이머가 결정론적으로 발화한다. 호스트 콜백도 실제 매크로태스크가 아니라 `scheduledCallback` 변수에 저장만 해 두고(`requestHostCallback`), 테스트가 명시적으로 플러시한다.

```js
function requestHostCallback(callback: (boolean, number) => boolean) {
  scheduledCallback = callback;
}
```

이 위에 다양한 플러시 헬퍼가 얹힌다 — `unstable_flushAll`(전부 실행), `unstable_flushNumberOfYields`(N번 양보까지), `unstable_flushUntilNextPaint`(다음 페인트까지), `unstable_flushExpired`(만료된 것만), `log`/`unstable_clearLog`(콜백이 yield한 값 기록). `workLoop`도 `hasTimeRemaining` 인자를 받는 등 테스트 제어에 맞게 변형돼 있다. 즉 Mock은 **scheduler를 한 단계씩 손으로 돌려보기 위한 fork**다.

### `SchedulerPostTask.js` — 브라우저 네이티브 스케줄링 실험

Chrome의 실험적 `scheduler.postTask` API에 직접 올라타는 fork다. 여기엔 **자체 힙이 없다** — 우선순위 큐 관리를 브라우저에 통째로 넘긴다.

```js
const scheduler = global.scheduler;
...
export function unstable_scheduleCallback<T>(
  priorityLevel: PriorityLevel,
  callback: SchedulerCallback<T>,
  options?: {delay?: number},
): CallbackNode {
  let postTaskPriority: PostTaskPriorityLevel;
  switch (priorityLevel) {
    case ImmediatePriority:
    case UserBlockingPriority:
      postTaskPriority = 'user-blocking';
      break;
    case LowPriority:
    case NormalPriority:
      postTaskPriority = 'user-visible';
      break;
    case IdlePriority:
      postTaskPriority = 'background';
      break;
    ...
  }
  const controller = new TaskController({priority: postTaskPriority});
  ...
  scheduler.postTask(runTask.bind(...), postTaskOptions).catch(handleAbortError);
  return node;
}
```

React의 다섯 우선순위를 `postTask`의 세 레벨(`user-blocking`/`user-visible`/`background`)로 매핑하고, 취소는 `TaskController.abort()`로 한다(반환 노드가 `_controller`만 들고 있는 이유). continuation은 `scheduler.yield()`(있으면) 또는 다시 `postTask`로 이어가고, 양보는 `getCurrentTime() >= deadline`(프레임 끝마다)으로 판단한다. 표준 fork와 달리 **timerQueue·workLoop·MessageChannel이 전부 없다** — 그 책임을 브라우저 API가 대신한다.

## 설계 포인트 — feature flag

같은 `Scheduler.js`라도 빌드마다 상수가 달라야 한다(www는 더 긴 프레임, dev는 프로파일링 켜기 등). 이건 fork보다 가는 단위인 **feature flag 파일 교체**로 처리한다. `Scheduler.js`는 항상 `'../SchedulerFeatureFlags'`에서 import하고, 빌드가 그 경로를 환경별 파일로 바꿔치기한다.

| 파일 | `enableProfiling` | `frameYieldMs` | `enableRequestPaint` | `enableAlwaysYieldScheduler` | 용도 |
|------|----|----|----|----|----|
| `SchedulerFeatureFlags.js` | `false` | `5` | `true` | `__EXPERIMENTAL__` | OSS 기본 |
| `forks/...www.js` | `__DEV__` | `10` | 동적(require) | `false` | meta 웹(www) |
| `forks/...native-fb.js` | `__DEV__` | `5` | `true` | `false` | RN(meta 내부) |
| `forks/...www-dynamic.js` | — | — | `__VARIANT__` | — | www 테스트용 GK 시뮬레이션 |

몇 가지 짚을 점:

- **`frameYieldMs`가 빌드마다 다르다.** OSS·native-fb는 5ms, www는 10ms로 더 길게 양보 간격을 잡는다(2장 `frameInterval`의 초기값).
- **`enableProfiling`**: OSS 기본은 `false`라 `SchedulerProfiling.js`의 `markTask*` 호출이 전부 죽은 코드로 트리쉐이킹된다. www/native-fb는 `__DEV__`에서 켜져 `Int32Array` 이벤트 로그(TaskStart/Run/Yield/Complete 등)를 기록한다.
- **`www-dynamic.js`**: `enableRequestPaint = __VARIANT__`. 주석대로 www의 GK(기능 게이트)를 흉내 내, 테스트를 플래그 on/off 양쪽으로 두 번 돌리기 위한 장치다.

## 정리

`SchedulerMinHeap.js`는 `push`/`pop`/`peek`만 노출하는 배열 기반 최소 힙으로, `compare`가 `sortIndex`→`id` 순으로 비교해 "가장 급한 작업"과 "동률 시 먼저 들어온 작업"을 O(log n)에 꺼내준다. 임의 삭제를 지원하지 않기에 취소는 `callback = null` 표시로 처리한다. fork 구조는 진입 파일이 `forks/`의 어느 구현을 재노출하느냐로 동작을 통째로 바꾼다 — 브라우저(`Scheduler`)·네이티브 위임(`SchedulerNative`)·가상 시간 테스트(`SchedulerMock`)·브라우저 postTask 실험(`SchedulerPostTask`). 그보다 가는 빌드별 차이(프레임 간격·프로파일링)는 `SchedulerFeatureFlags` 파일 교체로 조정한다. 이 두 인프라가 1·2장의 우선순위·시간 분할 로직을 다양한 환경에서 동일한 의미로 재사용할 수 있게 받쳐 준다.
