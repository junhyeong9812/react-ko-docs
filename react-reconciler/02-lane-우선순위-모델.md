# 02. Lane 모델 — 31비트로 표현한 업데이트 우선순위

> React 19.3.0 (main 브랜치) 기준 · 핵심 소스: `packages/react-reconciler/src/ReactFiberLane.js`, `packages/react-reconciler/src/ReactEventPriorities.js`

## 무엇을 / 왜

React가 동시성(concurrent) 렌더링을 하려면, 화면에 쌓인 여러 업데이트 중 **무엇을 먼저 처리하고 무엇을 함께 묶을지**를 매 순간 결정해야 한다. 사용자가 입력창에 타이핑하는 동안 백그라운드에서 거대한 목록을 다시 그리고 있다면, 타이핑(급함)이 목록 렌더(느긋함)보다 먼저 처리돼야 한다. 동시에, 같은 `startTransition` 안에서 발생한 두 업데이트는 "찢어진 화면"을 막기 위해 **반드시 한 배치(batch)로** 렌더돼야 한다.

이 "우선순위 + 그룹핑"을 한 개의 정수로 표현한 것이 **Lane**이다. Lane은 32비트 정수의 각 비트 하나에 우선순위 한 칸을 대응시킨 **비트마스크**다. 비트 하나가 단일 `Lane`, 여러 비트의 OR이 `Lanes`(복수)다. 비트 연산만으로 "이 업데이트가 저 그룹에 속하나?", "둘을 합치면?", "가장 급한 건?"을 O(1)에 답할 수 있다.

```js
// packages/react-reconciler/src/ReactFiberLane.js
export type Lanes = number;
export type Lane = number;
export type LaneMap<T> = Array<T>;
```

타입은 그냥 `number`다. 주석이 밝히듯 원래는 불투명(opaque) 타입으로 감추고 싶었지만, reconciler fork 인프라 때문에 reconciler 밖 패키지로 새어 나가서 일반 `number`로 둔다. 즉 Lane은 **약속에 의한 비트마스크**이지 언어가 강제하는 타입이 아니다.

이 챕터는 Lane이 어떻게 정의되고(비트 배치), 어떻게 다음에 일할 Lane을 고르며(`getNextLanes`), 어떻게 그룹으로 묶이고(`getHighestPriorityLanes`), 얽히고(entanglement), 만료되는지(expiration), 그리고 브라우저 이벤트 우선순위와 어떻게 변환되는지(`EventPriority`)를 다룬다. Lane을 실제로 만들어 스케줄링하는 상위 흐름(`ensureRootIsScheduled` → `performWorkOnRoot`)은 [렌더 스케줄링 챕터](./README.md)로 넘긴다.

## 핵심 타입 / 모듈

### 31개의 비트 — Lane 상수 배치

`ReactFiberLane.js` 맨 위가 이 모듈의 헌법이다. 31개 비트가 **왼쪽으로 갈수록 낮은 우선순위**가 되도록 배치돼 있다.

```js
export const TotalLanes = 31;

export const NoLanes: Lanes = /*                        */ 0b0000000000000000000000000000000;
export const NoLane: Lane = /*                          */ 0b0000000000000000000000000000000;

export const SyncHydrationLane: Lane = /*               */ 0b0000000000000000000000000000001;
export const SyncLane: Lane = /*                        */ 0b0000000000000000000000000000010;
export const SyncLaneIndex: number = 1;

export const InputContinuousHydrationLane: Lane = /*    */ 0b0000000000000000000000000000100;
export const InputContinuousLane: Lane = /*             */ 0b0000000000000000000000000001000;

export const DefaultHydrationLane: Lane = /*            */ 0b0000000000000000000000000010000;
export const DefaultLane: Lane = /*                     */ 0b0000000000000000000000000100000;
```

`NoLane`(0)은 "Lane 없음"이다. 가장 오른쪽 비트(`0b...001`, `SyncHydrationLane`)가 **가장 급한** Lane이고, 가장 왼쪽 비트(`DeferredLane`, 비트 30)가 **가장 느긋한** Lane이다. 이 "오른쪽=급함" 규칙이 모듈 전체의 비트 트릭을 떠받친다.

전체 비트 지도를 한눈에 보면 이렇다 (오른쪽 = 높은 우선순위).

```
 bit  : 30                    20                    10                 0
        │                     │                     │                 │
        D O I I S R R R R T T T T T T T T T T T T T T T G D D I I S S S
        e f d d e e e e e r r r r r r r r r r r r r r r e e e n n y y y
        f f l l l t t t t a a a a a a a a a a a a a a a s f f p p n n n
        e s e e e r r r r n n n n n n n n n n n n n n n t H L u u c c c
        r c   H c y y y y s s s s s s s s s s s s s s s u y a t t   L H
        r r   y t L L L L L 1 2 3 4 5 6 7 8 9 . . . . . r d n C C   a y
        e e   d i a a a a a            (1~14)         e r e t o     n d
        d e   r v n n n n n                          1 a t i n     e r
            n a e e e e e e                          4 t i n t     . a
            L  ...                                     i o u i     I t
                                                       o n o n     n i
                                                       n   u u     d o
        └─ 낮은 우선순위 ────────────────────────────────── 높은 우선순위 ─┘
```

대표 Lane 그룹을 우선순위 순(급함 → 느긋함)으로 정리하면:

| 그룹 | 비트 | 의미 |
|------|------|------|
| `SyncHydrationLane` / `SyncLane` | 0, 1 | 동기 — 클릭 등 이산(discrete) 이벤트, `flushSync` |
| `InputContinuousLane` | 3 | 연속 입력 — `mousemove`·`scroll` 등 |
| `DefaultLane` | 5 | 기본 우선순위 — 일반 `setState`, 네트워크 응답 |
| `GestureLane` | 6 | 제스처 트랜지션 (`enableGestureTransition`) |
| `TransitionLane1`~`14` | 8~21 | `startTransition` 업데이트 (1~10 update, 11~14 deferred) |
| `RetryLane1`~`4` | 23~26 | Suspense 재시도(retry) |
| `SelectiveHydrationLane` | 27 | 선택적 하이드레이션 |
| `IdleHydrationLane` / `IdleLane` | 28, 29 | 유휴(idle) |
| `OffscreenLane` | 30(-1) | 화면 밖 콘텐츠 |
| `DeferredLane` | 30 | `useDeferredValue`가 만든 파생 작업 표식 |

각 단일 Lane 외에, 여러 비트를 미리 OR 해 둔 **마스크 상수**가 그룹 판정을 빠르게 만든다.

```js
export const SyncUpdateLanes: Lane =
  SyncLane | InputContinuousLane | DefaultLane;

const TransitionLanes: Lanes = /*  */ 0b0000000001111111111111100000000;
const RetryLanes: Lanes = /*       */ 0b0000011110000000000000000000000;
const NonIdleLanes: Lanes = /*     */ 0b0000111111111111111111111111111;
```

`(lanes & TransitionLanes) !== 0`이면 "트랜지션이 섞여 있다"를 한 번의 AND로 안다. `includesBlockingLane`·`includesOnlyTransitions` 같은 수많은 술어(predicate) 함수가 전부 이 마스크와의 비트 AND다.

### Root에 흩어진 Lane 상태 (LaneMap)

Lane 자체는 비트지만, "각 Lane이 언제 만료되나", "누구와 얽혀 있나" 같은 **Lane별 부가 정보**는 `FiberRoot`에 배열로 매달린다. 그 배열이 `LaneMap`이다.

```js
export function createLaneMap<T>(initial: T): LaneMap<T> {
  // Intentionally pushing one by one.
  // https://v8.dev/blog/elements-kinds#avoid-creating-holes
  const laneMap = [];
  for (let i = 0; i < TotalLanes; i++) {
    laneMap.push(initial);
  }
  return laneMap;
}
```

길이 31 배열을 만들되, 구멍(hole) 없는 균일 배열이 되도록 일부러 하나씩 `push` 한다(V8 최적화). `root.expirationTimes`, `root.entanglements`, `root.hiddenUpdates` 등이 모두 `LaneMap`이다. 비트 인덱스(0~30)로 색인한다.

```
 FiberRoot
 ├─ pendingLanes      : Lanes   (대기 중인 모든 작업)
 ├─ suspendedLanes    : Lanes   (일시중단된 작업 — 데이터 기다림)
 ├─ pingedLanes       : Lanes   (suspended였다가 데이터 도착해 깨어난 작업)
 ├─ warmLanes         : Lanes   (미리 데워둔(prewarm) 작업)
 ├─ expiredLanes      : Lanes   (만료되어 동기로 강제할 작업)
 ├─ entangledLanes    : Lanes   (얽힘이 걸린 Lane들의 합집합)
 │
 ├─ expirationTimes[] : LaneMap<number>   (Lane별 데드라인 타임스탬프)
 └─ entanglements[]   : LaneMap<Lanes>    (Lane별로 "같이 렌더해야 할 Lane들")
```

`pendingLanes`가 "할 일 전체"라면, 나머지 비트 필드는 그 위에 덧씌우는 상태 레이어다. 다음에 일할 Lane을 고르는 `getNextLanes`는 이 레이어들을 조합해 결정한다.

## 동작 흐름

### 흐름 1 — 이벤트에서 Lane이 태어나 다음 작업으로 선택되기까지

`setState` 한 번이 화면에 반영되는 큰 그림에서 Lane이 등장하는 두 지점은 **(a) 업데이트에 Lane을 부여**하고 **(b) 다음에 렌더할 Lane을 고르는** 순간이다.

```
 [이벤트 핸들러] onClick / startTransition / setState
        │
        ▼
 requestUpdateLane(fiber)                 ← ReactFiberWorkLoop.js
        │   · legacy 모드면            → SyncLane
        │   · 트랜지션 안이면          → requestTransitionLane → claimNextTransitionUpdateLane()
        │   · 그 외                    → eventPriorityToLane(resolveUpdatePriority())
        ▼
 markRootUpdated(root, lane)              ← root.pendingLanes |= lane
        │   suspended/pinged/warm 클리어 (idle 제외)
        ▼
 ensureRootIsScheduled(root)              ← 렌더 스케줄링 챕터
        ▼
 performWorkOnRoot(root)
        │  markStarvedLanesAsExpired(root, now)   ← 굶주린 Lane → expiredLanes
        ▼
 getNextLanes(root, wipLanes, hasCommit)  ← "이번에 렌더할 Lanes"를 고른다
        │
        ▼
 getEntangledLanes(root, renderLanes)     ← 얽힌 Lane을 배치에 합류시킴
        │
        ▼
 [렌더] 선택된 Lanes로 작업 트리 순회
        ▼
 markRootFinished(root, finishedLanes, ...)  ← 끝난 Lane을 pendingLanes에서 제거
```

핵심은 `getNextLanes`다. `pendingLanes`(할 일 전체)에서 시작해 일시중단·유휴·진행 중 렌더를 차례로 걸러 **이번 렌더의 Lanes 한 묶음**을 반환한다.

### 흐름 2 — `getHighestPriorityLane`: "가장 급한 비트" 추출

거의 모든 우선순위 판정이 이 한 줄 위에 서 있다.

```js
export function getHighestPriorityLane(lanes: Lanes): Lane {
  return lanes & -lanes;
}
```

`lanes & -lanes`는 **최하위 1비트만 남기는** 고전 비트 트릭이다(2의 보수 성질). 오른쪽 비트가 높은 우선순위이므로, "최하위 1비트 = 가장 급한 Lane"이 된다. 예: `0b101100`이면 결과는 `0b000100`. 우선순위 비교 `higherPriorityLane`도 같은 규칙이라 단순 정수 비교로 끝난다.

```js
export function higherPriorityLane(a: Lane, b: Lane): Lane {
  // This works because the bit ranges decrease in priority as you go left.
  return a !== NoLane && a < b ? a : b;
}
```

반대로 **비트 인덱스**(0~30)가 필요할 땐 `clz32`(선행 0 개수 세기)를 쓴다. `LaneMap` 색인이 이걸 쓴다.

```js
function pickArbitraryLaneIndex(lanes: Lanes) {
  return 31 - clz32(lanes);
}
```

## 핵심 함수

### `getHighestPriorityLanes` — 단일 Lane을 "그룹"으로 확장

`getNextLanes`가 "이번에 일할 후보"를 좁혀 오면, 이 함수가 그 후보에서 **가장 급한 Lane이 속한 그룹 전체**를 골라낸다. 핵심은 단일 Lane이 아니라 **그룹**을 반환한다는 점 — 같은 종류의 작업은 한 배치로 묶어야 하기 때문이다.

```js
function getHighestPriorityLanes(lanes: Lanes | Lane): Lanes {
  const pendingSyncLanes = lanes & SyncUpdateLanes;
  if (pendingSyncLanes !== 0) {
    return pendingSyncLanes;
  }
  switch (getHighestPriorityLane(lanes)) {
    ...
    case TransitionLane1:
    ...
    case TransitionLane10:
      if (enableParallelTransitions) {
        return getHighestPriorityLane(lanes);
      }
      return lanes & TransitionUpdateLanes;
    ...
    case RetryLane1:
    ...
    case RetryLane4:
      return lanes & RetryLanes;
    ...
  }
}
```

규칙을 읽어 보면:

- **Sync 계열**(`SyncUpdateLanes`)은 항상 모두 함께 처리된다 — 어떤 동기 Lane이라도 걸려 있으면 전부 한 묶음으로 반환한다.
- **트랜지션** Lane 중 하나가 가장 급하면, 기본적으로 `TransitionUpdateLanes`(1~10) 전부를 반환한다. 즉 여러 트랜지션이 한 배치로 합쳐진다. (`enableParallelTransitions` 플래그가 켜지면 트랜지션을 분리해 단일 Lane만 반환 — 실험적, OSS 기본은 false다.)
- **Retry** Lane은 `RetryLanes` 전부를 함께 반환한다.

그래서 `getNextLanes`가 돌려주는 "이번 렌더 Lanes"는 보통 단일 비트가 아니라 **동질적인 비트 묶음**이다.

### `getNextLanes` — 무엇을 다음에 렌더할지 결정

이 함수가 Lane 모델의 정책 두뇌다. `pendingLanes`에서 출발해 **일시중단·유휴·진행 중 렌더**를 차례로 고려한다. 길지만 골격은 단순하다.

먼저, 유휴 작업은 비유휴 작업이 전부 끝날 때까지 미룬다.

```js
const nonIdlePendingLanes = pendingLanes & NonIdleLanes;
if (nonIdlePendingLanes !== NoLanes) {
  // First check for fresh updates.
  const nonIdleUnblockedLanes = nonIdlePendingLanes & ~suspendedLanes;
  if (nonIdleUnblockedLanes !== NoLanes) {
    nextLanes = getHighestPriorityLanes(nonIdleUnblockedLanes);
  } else {
    // No fresh updates. Check if suspended work has been pinged.
    const nonIdlePingedLanes = nonIdlePendingLanes & pingedLanes;
    if (nonIdlePingedLanes !== NoLanes) {
      nextLanes = getHighestPriorityLanes(nonIdlePingedLanes);
    } else {
      ...
    }
  }
}
```

우선순위 탐색 순서가 보인다. **(1) 일시중단 안 된 새 작업**(`& ~suspendedLanes`) → **(2) ping된(데이터 도착한) 일시중단 작업** → **(3) 미리 데워둘(prewarm) 작업** 순으로 내려간다. 일시중단된 Lane은 데이터가 없으니 지금 렌더해 봐야 또 멈출 뿐이라, 새 작업이 있으면 그쪽을 먼저 본다.

둘째 핵심은 **진행 중인 렌더를 함부로 끊지 않는** 가드다.

```js
if (
  wipLanes !== NoLanes &&
  wipLanes !== nextLanes &&
  (wipLanes & suspendedLanes) === NoLanes
) {
  const nextLane = getHighestPriorityLane(nextLanes);
  const wipLane = getHighestPriorityLane(wipLanes);
  if (
    // Tests whether the next lane is equal or lower priority than the wip one.
    nextLane >= wipLane ||
    // Default priority updates should not interrupt transition updates.
    (nextLane === DefaultLane && (wipLane & TransitionLanes) !== NoLanes)
  ) {
    // Keep working on the existing in-progress tree. Do not interrupt.
    return wipLanes;
  }
}
```

이미 작업 중인 트리(`wipLanes`)가 있는데 새로 고른 Lane이 **같거나 낮은 우선순위**면(`nextLane >= wipLane`, 비트 값이 클수록 낮은 우선순위), 진행 중 트리를 버리지 않고 그대로 이어 간다. 렌더를 중간에 갈아엎으면 그동안의 작업이 날아가기 때문이다. 추가로, `DefaultLane`은 트랜지션을 끊지 않는다는 특칙도 여기 박혀 있다.

### `markRootUpdated` — 업데이트를 Root에 등록

업데이트가 발생할 때마다 호출되어 해당 Lane을 `pendingLanes`에 켠다. 단순히 비트만 켜는 게 아니라 **일시중단 상태를 리셋**하는 게 중요하다.

```js
export function markRootUpdated(root: FiberRoot, updateLane: Lane) {
  root.pendingLanes |= updateLane;
  ...
  if (updateLane !== IdleLane) {
    root.suspendedLanes = NoLanes;
    root.pingedLanes = NoLanes;
    root.warmLanes = NoLanes;
  }
}
```

새 업데이트가 들어오면 이전에 일시중단됐던 작업들을 **다시 시도할 가치가 생긴다** — 새 데이터·새 상태가 그 멈춤을 풀어 줄 수 있기 때문이다. 그래서 `suspendedLanes`·`pingedLanes`·`warmLanes`를 모두 0으로 비워 "전부 다시 해보자"로 되돌린다. 단 유휴(`IdleLane`) 업데이트는 예외다 — 유휴 작업은 어차피 일반 작업이 다 끝난 뒤에야 처리되므로 일시중단을 풀어 줄 수 없다.

### entanglement(얽힘) — `markRootEntangled` / `getEntangledLanes`

**얽힘**은 "이 Lane은 저 Lane 없이는 렌더되면 안 된다"는 강제 동반 관계다. 같은 소스(예: 같은 `useState`의 연속 업데이트)에서 나온 작업을 찢어서 렌더하면 일관성이 깨지므로, 둘을 한 배치로 묶는다. `entanglements`는 `LaneMap<Lanes>` — 각 Lane 인덱스마다 "함께 가야 할 Lanes"를 저장한다.

먼저 얽힘을 거는 쪽이다. 핵심은 **전이적(transitive) 얽힘**이다.

```js
export function markRootEntangled(root: FiberRoot, entangledLanes: Lanes) {
  // If C is entangled with A, then entangling A with B also entangles C with B.
  const rootEntangledLanes = (root.entangledLanes |= entangledLanes);
  const entanglements = root.entanglements;
  let lanes = rootEntangledLanes;
  while (lanes) {
    const index = pickArbitraryLaneIndex(lanes);
    const lane = 1 << index;
    if (
      (lane & entangledLanes) |
      (entanglements[index] & entangledLanes)
    ) {
      entanglements[index] |= entangledLanes;
    }
    lanes &= ~lane;
  }
}
```

주석의 예시가 명확하다 — C가 A와 얽혀 있을 때 A를 B와 얽으면 C도 B와 얽힌다. 그래서 단순히 새 Lane들끼리만 OR 하는 게 아니라, **이미 이들 중 하나와 얽혀 있던 Lane까지 찾아내** 새 얽힘을 전파한다.

렌더 직전엔 얽힘을 **펼친다**. `getEntangledLanes`가 이번 렌더 Lanes에 얽힌 Lane들을 끌어와 배치에 합류시킨다.

```js
const allEntangledLanes = root.entangledLanes;
if (allEntangledLanes !== NoLanes) {
  const entanglements = root.entanglements;
  let lanes = entangledLanes & allEntangledLanes;
  while (lanes > 0) {
    const index = pickArbitraryLaneIndex(lanes);
    const lane = 1 << index;
    entangledLanes |= entanglements[index];
    lanes &= ~lane;
  }
}
```

이번에 렌더할 Lane들 중 얽힘이 걸린 것(`entangledLanes & allEntangledLanes`)을 하나씩 보면서, 그 Lane의 `entanglements[index]`(동반 Lanes)를 렌더 집합에 OR 한다. 주석이 짚듯 얽힘은 **이미 진행 중인 부분 작업(partial work)을 확인한 *뒤*에** 적용된다 — 얽힘은 "최선의 노력(best effort)"이라, 이미 렌더 중인 트리를 버려 가며까지 묶지는 않는다.

`upgradePendingLanesToSync`는 얽힘의 특수형이다. `popstate` 같은 상황에서 트랜지션을 동기로 끌어올려야 할 때, 대상 Lane들을 `SyncLane`과 얽어 같은 동기 배치에 강제 합류시킨다.

### 만료(expiration) — `computeExpirationTime` / `markStarvedLanesAsExpired`

시간 분할 렌더링의 위험은 **굶주림(starvation)**이다. 고우선순위 업데이트가 계속 끼어들면 저우선순위 작업이 영원히 밀릴 수 있다. Lane 모델은 각 Lane에 **데드라인**을 부여해 이를 막는다.

```js
function computeExpirationTime(lane: Lane, currentTime: number) {
  switch (lane) {
    case SyncLane:
    case InputContinuousLane:
    case GestureLane:
      // User interactions should expire slightly more quickly.
      return currentTime + syncLaneExpirationMs;       // 250ms
    case DefaultLane:
    case TransitionLane1:
    ...
    case TransitionLane14:
      return currentTime + transitionLaneExpirationMs;  // 5000ms
    case RetryLane1:
    ...
    case RetryLane4:
      return enableRetryLaneExpiration
        ? currentTime + retryLaneExpirationMs
        : NoTimestamp;
    case SelectiveHydrationLane:
    case IdleLane:
    case OffscreenLane:
    case DeferredLane:
      // Anything idle priority or lower should never expire.
      return NoTimestamp;
    ...
  }
}
```

Lane 종류별로 데드라인이 다르다. 사용자 상호작용(Sync·InputContinuous·Gesture)은 **250ms**(`syncLaneExpirationMs`), 트랜지션·기본은 **5000ms**(`transitionLaneExpirationMs`), 유휴 이하는 **만료 없음**(`NoTimestamp = -1`). Retry는 기본적으로 만료하지 않는다 — 주석대로 만료시켰더니 브라우저 크래시가 급증해 `enableRetryLaneExpiration`(OSS 기본 false) 뒤에 막아 뒀다.

데드라인을 실제로 적용하는 건 매 양보(yield)마다 도는 `markStarvedLanesAsExpired`다.

```js
export function markStarvedLanesAsExpired(root: FiberRoot, currentTime: number): void {
  ...
  let lanes = enableRetryLaneExpiration ? pendingLanes : pendingLanes & ~RetryLanes;
  while (lanes > 0) {
    const index = pickArbitraryLaneIndex(lanes);
    const lane = 1 << index;
    const expirationTime = expirationTimes[index];
    if (expirationTime === NoTimestamp) {
      // 데드라인이 아직 없는 Lane → CPU 바운드로 보고 지금 데드라인을 매긴다
      if ((lane & suspendedLanes) === NoLanes || (lane & pingedLanes) !== NoLanes) {
        expirationTimes[index] = computeExpirationTime(lane, currentTime);
      }
    } else if (expirationTime <= currentTime) {
      // This lane expired
      root.expiredLanes |= lane;
    }
    lanes &= ~lane;
  }
}
```

두 가지 일을 한다. **(1)** 아직 데드라인이 없는 대기 Lane에는 지금 시각 기준으로 데드라인을 새로 찍는다(처음 본 순간이 카운트 시작점). **(2)** 데드라인이 지난 Lane은 `expiredLanes`에 켠다. 한 번 `expiredLanes`에 들어가면 그 작업은 시간 분할을 무시하고 **동기로 끝까지** 렌더된다 — scheduler의 "만료 작업은 양보 없이 실행" 규칙과 짝을 이룬다(자세한 양보 메커니즘은 [scheduler의 시간 분할 챕터](../scheduler/02-스케줄링-루프와-시간분할.md) 참고). Retry Lane을 순회에서 빼는 이유도 주석에 있다 — Retry는 캐시 안 된 Promise를 풀려면 반드시 시간 분할돼야 해서다.

### EventPriority ↔ Lane 변환 — `ReactEventPriorities.js`

브라우저 이벤트 시스템(react-dom)은 Lane 31개를 다 알 필요가 없다. 그 경계에서 쓰는 **거친(coarse) 4단계 우선순위**가 `EventPriority`다. 흥미로운 건 이게 별도 타입이 아니라 **Lane을 그대로 재라벨링**한 것이라는 점이다.

```js
// packages/react-reconciler/src/ReactEventPriorities.js
export opaque type EventPriority = Lane;

export const NoEventPriority: EventPriority = NoLane;
export const DiscreteEventPriority: EventPriority = SyncLane;
export const ContinuousEventPriority: EventPriority = InputContinuousLane;
export const DefaultEventPriority: EventPriority = DefaultLane;
export const IdleEventPriority: EventPriority = IdleLane;
```

`EventPriority`는 `opaque type ... = Lane` — 값은 실제 Lane 상수다. `DiscreteEventPriority`는 곧 `SyncLane`이다. 그래서 EventPriority → Lane 변환은 항등 함수다.

```js
export function eventPriorityToLane(updatePriority: EventPriority): Lane {
  return updatePriority;
}
```

반대 방향(Lane → EventPriority)은 31개 Lane을 4단계로 **뭉개는** 과정이라 약간의 로직이 있다.

```js
export function lanesToEventPriority(lanes: Lanes): EventPriority {
  const lane = getHighestPriorityLane(lanes);
  if (!isHigherEventPriority(DiscreteEventPriority, lane)) {
    return DiscreteEventPriority;
  }
  if (!isHigherEventPriority(ContinuousEventPriority, lane)) {
    return ContinuousEventPriority;
  }
  if (includesNonIdleWork(lane)) {
    return DefaultEventPriority;
  }
  return IdleEventPriority;
}
```

가장 급한 Lane을 뽑은 뒤 위에서부터 구간으로 분류한다. `DiscreteEventPriority`(=`SyncLane`)보다 높거나 같으면 Discrete, 그다음 Continuous, 비유휴면 Default, 나머지는 Idle. `isHigherEventPriority(a, b)`는 `a !== 0 && a < b` — 비트 값이 작을수록 높은 우선순위라는 같은 규칙이다.

이 변환의 쓰임은 흐름 1에서 봤다. 이벤트 핸들러에서 `requestUpdateLane`은 `eventPriorityToLane(resolveUpdatePriority())`로 이벤트 우선순위를 Lane으로 바꿔 업데이트에 부여하고, 커밋 후 후속 작업의 우선순위를 정할 땐 `lanesToEventPriority(lanes)`로 다시 거친 단계로 환산한다.

```
   [react-dom 이벤트 시스템]            [react-reconciler 내부]
   ────────────────────────             ──────────────────────
   click  → DiscreteEventPriority  ──eventPriorityToLane──▶  SyncLane (bit 1)
   scroll → ContinuousEventPriority ─────────────────────▶  InputContinuousLane (bit 3)
   기타   → DefaultEventPriority    ─────────────────────▶  DefaultLane (bit 5)

   렌더 Lanes ──lanesToEventPriority──▶ 4단계 EventPriority (가장 급한 비트로 분류)
```

### Lane 할당기 — `claimNextTransitionUpdateLane`

트랜지션마다 **서로 다른 Lane**을 주려고, 모듈 전역 커서를 한 칸씩 옮겨 가며 순환 배정한다.

```js
let nextTransitionUpdateLane: Lane = TransitionLane1;

export function claimNextTransitionUpdateLane(): Lane {
  // Cycle through the lanes, assigning each new transition to the next lane.
  const lane = nextTransitionUpdateLane;
  nextTransitionUpdateLane <<= 1;
  if ((nextTransitionUpdateLane & TransitionUpdateLanes) === NoLanes) {
    nextTransitionUpdateLane = TransitionLane1;
  }
  return lane;
}
```

`<<= 1`로 비트를 왼쪽으로 한 칸 밀어 다음 트랜지션 Lane을 가리키고, `TransitionUpdateLanes`(1~10) 범위를 벗어나면 `TransitionLane1`로 되감는다. 트랜지션이 10개를 넘으면 Lane을 공유하게 되지만, 대개는 각 트랜지션이 독립 Lane을 가져 서로를 끊거나 묶지 않고 병렬로 흐른다. `claimNextRetryLane`(Retry용), `claimNextTransitionDeferredLane`(deferred용)도 같은 순환 패턴이다.

## 설계 포인트 / 확장점

- **비트마스크 = 우선순위 + 집합을 한 정수에.** "급함 비교"는 `& -lanes`, "그룹 판정"은 `& 마스크`, "합집합"은 `|`, "차집합"은 `& ~`로 전부 O(1)이다. `mergeLanes`·`removeLanes`·`intersectLanes`·`includesSomeLane` 같은 헬퍼는 이 비트 연산에 이름만 붙인 것이다.
- **오른쪽=급함이라는 단일 불변식.** `getHighestPriorityLane`, `higherPriorityLane`, `getNextLanes`의 인터럽트 가드, `lanesToEventPriority`가 전부 "비트 값이 작을수록 급하다"에 의존한다. 상수 배치를 바꾸면 이 모든 함수가 깨지므로, 파일 상단 주석은 `getLabelForLane()`(devtools-timeline)과의 동기화까지 당부한다.
- **suspended / pinged / warm 레이어.** `pendingLanes` 하나로는 "할 일"만 알 뿐이다. 일시중단·ping·prewarm 레이어가 그 위에 얹혀, "지금 렌더하면 또 멈출 Lane"을 걸러 내 헛수고를 막는다. `markRootUpdated`가 이 레이어를 리셋하고, `markRootSuspended`·`markRootPinged`가 갱신한다.
- **얽힘은 best-effort.** `getEntangledLanes`는 진행 중 부분 작업을 확인한 *뒤* 얽힘을 적용한다 — 묶음을 위해 이미 한 작업을 버리지는 않는다. 의미상 반드시 묶여야 하는 경우는 부분 작업이 없을 때 얽힘을 걸도록 호출 측이 보장해야 한다(소스 주석의 TODO).
- **feature flag로 갈리는 동작들.** `enableParallelTransitions`(트랜지션 분리 렌더), `enableRetryLaneExpiration`(Retry 만료 허용), `enableGestureTransition`(`GestureLane`), `enableDefaultTransitionIndicator`(`indicatorLanes`)가 핵심 분기다. 전부 OSS 기본은 보수적(대개 false)이며, 이 챕터 본문은 기본값 기준으로 설명했다.
- **fork가 아니라 단일 파일.** `ReactFiberLane.js`는 환경별 fork가 없다. 호스트(DOM/Native/Test) 차이는 `ReactFiberConfig.*`가 흡수하고, Lane 정책 자체는 모든 렌더러가 공유한다. 즉 비트 배치와 `getNextLanes` 정책은 react-dom이든 react-native든 동일하다.

## 정리

Lane은 31개 비트로 우선순위와 작업 그룹을 동시에 표현하는 정수다. 오른쪽 비트일수록 급하고(`SyncHydrationLane`이 최고, `DeferredLane`이 최저), `lanes & -lanes`로 가장 급한 비트를, 마스크 AND로 그룹 소속을 O(1)에 판정한다. 업데이트는 `requestUpdateLane`에서 이벤트 우선순위가 Lane으로 변환돼(`eventPriorityToLane`) 태어나고, `markRootUpdated`로 `pendingLanes`에 등록되며, `getNextLanes`가 일시중단·유휴·진행 중 렌더를 걸러 "이번에 렌더할 묶음"을 고른다. `getHighestPriorityLanes`가 그 묶음을 동질 그룹으로 확장하고, `getEntangledLanes`가 얽힌 Lane을 합류시키며, `markStarvedLanesAsExpired`가 데드라인을 넘긴 Lane을 동기로 강제해 굶주림을 막는다. 이렇게 Lane 모델은 "무엇을 먼저, 무엇과 함께, 언제까지" 렌더할지를 비트 연산만으로 결정하는, 동시성 렌더링의 우선순위 엔진이다.
