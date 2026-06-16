# 07. Fizz Suspense 스트리밍과 resume/replay

> React 19.3.0 (main 브랜치) 기준 · 핵심 파일 `packages/react-server/src/ReactFizzServer.js` (~6,500줄)

## 무엇을 / 왜

[6장](06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md)은 Fizz가 컴포넌트 트리를 **렌더(work)** 해서 `Segment`의 chunk 배열을 채우는 과정을 다뤘다. 이 챕터는 그 다음, **채워진 것을 언제·어떤 순서로 바이트로 흘려보내는가(flush)**, 그리고 **렌더가 한 번에 끝나지 않을 때 어떻게 쪼개서 스트리밍하는가**를 다룬다. 질문은 네 가지다.

1. `<Suspense>` 안의 콘텐츠가 아직 준비되지 않았을 때, 어떻게 fallback을 먼저 보내고 콘텐츠를 나중에 끼워 넣는가?
2. 여러 경계가 동시에 풀릴 때, 어떤 순서로 흘려보내야 화면이 자연스럽게 채워지는가? (`SuspenseList`)
3. `flushCompletedQueues`는 shell → 경계 → 세그먼트를 어떤 우선순위로 내보내는가?
4. 정적 prerender로 일부만 그려두고, 나중에 **이어 그리는**(resume) 모델은 어떻게 동작하는가? (postpone / replay)

핵심 통찰은 **Fizz가 두 단계로 명확히 나뉜다**는 것이다. **work 단계**(`performWork → retryTask → render*`)는 메모리상의 `Segment`/`SuspenseBoundary` 트리를 채우고 상태를 `COMPLETED`로 바꾼다. **flush 단계**(`flushCompletedQueues`)는 그 트리를 순회하며 실제 바이트를 `Destination`으로 쓴다. 두 단계는 큐(`completedBoundaries`·`partialBoundaries` 등)를 통해서만 연결되고, 한쪽이 다른 쪽을 직접 호출하지 않는다.

> HTML 바이트를 실제로 쓰는 `writeChunk`·`writeStartPendingSuspenseBoundary` 같은 호스트 함수는 `ReactFizzConfig`가 빌드 시 fork로 주입한다([1장](01-공유-기반-호스트-설정과-스트림-경계.md)). 이 챕터의 엔진 코드는 그 함수들을 호출만 할 뿐, HTML 문자열의 실제 모양은 모른다.

## 핵심 타입 / 모듈

flush 단계를 이해하려면 세 자료구조의 관계를 알아야 한다. `Segment`(바이트 조각), `SuspenseBoundary`(보여줄지 말지의 단위), 그리고 `Request`에 달린 **flush 큐들**이다.

```
┌──────────────────────────────────────────────────────────────────────┐
│ Request (engine 상태)                                                  │
│                                                                        │
│  pendingRootTasks   ─ 0이 되면 shell(루트) 완성 → completeShell        │
│  allPendingTasks    ─ 0이 되면 전체 완성 → completeAll                 │
│  completedRootSegment ─ 루트 세그먼트 (shell). flush 1순위             │
│                                                                        │
│  ── flush 큐 (우선순위 순서대로 비운다) ──                            │
│  clientRenderedBoundaries  ─ 에러/포기된 경계 (클라이언트가 그려라)   │
│  completedBoundaries       ─ 완전히 끝난 경계 (콘텐츠를 끼워 넣어라)  │
│  partialBoundaries         ─ 일부만 끝난 경계 (세그먼트를 미리 보내라)│
│                                                                        │
│  trackedPostpones   ─ null이 아니면 "지금 prerender 중" (홀 기록)     │
└────────────────────────────────────┬───────────────────────────────────┘
                                      │ 담는다
        ┌─────────────────────────────▼──────────────────────────────┐
        │ SuspenseBoundary                                            │
        │   status: PENDING(0) │ COMPLETED(1) │ CLIENT_RENDERED(4)    │
        │   pendingTasks   ─ 0이 되면 이 경계의 콘텐츠를 보일 수 있다 │
        │   rootSegmentID  ─ 클라이언트가 이 경계를 찾을 ID          │
        │   completedSegments ─ 끝났지만 아직 flush 안 한 세그먼트들  │
        │   parentFlushed  ─ 부모가 이미 흘러갔나 (별도 큐잉 필요)    │
        │   row            ─ 속한 SuspenseList 행                     │
        └────────────────────────────┬───────────────────────────────┘
                                      │ 담는다
        ┌─────────────────────────────▼──────────────────────────────┐
        │ Segment                                                     │
        │   status: PENDING│COMPLETED│FLUSHED│ABORTED│ERRORED│POSTPONED│
        │   chunks[]   ─ 이 세그먼트의 바이트들                       │
        │   children[] ─ 중간에 끼어드는 하위 세그먼트들              │
        │   boundary   ─ 이 세그먼트가 Suspense 경계면 그 경계        │
        │   id         ─ 늦게 flush될 때 placeholder로 참조할 번호    │
        └─────────────────────────────────────────────────────────────┘
```

상태 상수는 파일 상단에 정의돼 있다. `Segment.status`와 `SuspenseBoundary.status`가 일부 값을 공유한다.

```js
// packages/react-server/src/ReactFizzServer.js:338
const PENDING = 0;
const COMPLETED = 1;
const FLUSHED = 2;
const ABORTED = 3;
const ERRORED = 4;
const POSTPONED = 5;
...
const CLIENT_RENDERED = 4; // if it errors or infinitely suspends
```

`SuspenseBoundary.status`는 `0 | 1 | 4 | 5`만 가진다(`PENDING`·`COMPLETED`·`CLIENT_RENDERED`·`POSTPONED`). `CLIENT_RENDERED`가 `ERRORED`와 같은 값 `4`인 것은 우연이 아니다 — 경계 입장에서 "콘텐츠를 못 만들었다"는 곧 "클라이언트가 그려야 한다"와 같은 처리이기 때문이다.

## 동작 흐름 1 — Suspense 경계의 점진적 스트리밍

대표 시나리오: shell 안에 `<Suspense fallback={<Spinner/>}>` 하나가 있고, 콘텐츠가 데이터를 기다린다고 하자. 일반 렌더(prerender 아님) 기준이다.

```
[work 단계]
 renderSuspenseBoundary(task)
   │  parentSegment를 둘로 쪼갠다:
   │   · boundarySegment   ← fallback이 들어갈 자리 (parentSegment.children에 push)
   │   · contentRootSegment ← 콘텐츠가 들어갈 자리 (parentFlushed=true)
   │
   │  콘텐츠를 같은 task로 "즉시" 렌더 시도 (task.blockedSegment=contentRootSegment)
   ▼
 renderNode(content) ───── use(promise)가 throw ─────┐
   │                                                  ▼
   │                              spawnNewSuspendedRenderTask
   │                              (콘텐츠용 새 task → wakeable.then(ping))
   │  콘텐츠가 suspend 했으니 fallback이 필요하다
   ▼
 suspendedFallbackTask 생성 → pingedTasks.push
   (fallback을 boundarySegment에 렌더할 task. 낮은 우선순위로 뒤에)

 ── 이 시점에 boundary.status = PENDING, pendingTasks > 0 ──

[flush 단계: shell 먼저 흘러감]
 flushCompletedQueues
   │  pendingRootTasks === 0 → completedRootSegment(shell) flush
   ▼
 flushSegment(shell) → flushSegment(boundarySegment)
   │  boundary.status === PENDING 이므로:
   │   writeStartPendingSuspenseBoundary(id)   ← <!--$?--> 같은 마커
   │   flushSubtree(boundarySegment)           ← fallback HTML
   │   writeEndPendingSuspenseBoundary         ← <!--/$-->
   ▼  (브라우저: spinner가 보인다)

[work 단계: 나중에 promise resolve]
 ping.resolve → pingTask → performWork → retryTask(콘텐츠 task)
   │  콘텐츠 렌더 성공 → segment COMPLETED
   ▼
 finishedTask(boundary)
   │  boundary.pendingTasks-- → 0 → status = COMPLETED
   │  boundary.parentFlushed === true 이므로
   ▼  request.completedBoundaries.push(boundary)

[flush 단계: 경계 콘텐츠를 끼워 넣음]
 flushCompletedQueues → completedBoundaries 루프
   ▼
 flushCompletedBoundary(boundary)
   │  flushPartiallyCompletedSegment → 콘텐츠 세그먼트 컨테이너 HTML
   │  writeCompletedBoundaryInstruction(rootSegmentID, contentState)
   ▼  (브라우저: <script>가 spinner를 콘텐츠로 교체)
```

여기서 핵심은 **경계 진입 시 무조건 세그먼트를 둘로 쪼갠다**는 것이다. fallback이 들어갈 자리(`boundarySegment`)와 콘텐츠가 들어갈 자리(`contentRootSegment`)를 미리 분리해 두기 때문에, 콘텐츠가 suspend하면 그 빈 자리에 fallback을 채워 먼저 보내고, 나중에 콘텐츠가 준비되면 클라이언트 측 `$RC` 스크립트가 그 자리를 교체할 수 있다.

## 동작 흐름 2 — flush 큐의 우선순위

`flushCompletedQueues`는 여러 큐를 **고정된 우선순위 순서**로 비운다. "보여줄 수 있는 것"을 "조각만 있는 것"보다 먼저 내보내는 게 원칙이다.

```
flushCompletedQueues(request, destination)
  │
  ├─ 0. pendingRootTasks > 0 ?  → 아무것도 안 함 (shell 미완성)
  │
  ├─ 1. completedRootSegment (shell)
  │      · POSTPONED면 멈춤, preamble 없으면 멈춤
  │      · flushPreamble → flushSegment(shell) → writeCompletedRoot
  │      · 단 한 번만 (이후 null로 비움)
  │
  ├─ 2. writeHoistables  (preload·스타일 등 끌어올린 자원)
  │
  ├─ 3. clientRenderedBoundaries  ── 에러난 경계 먼저!
  │      "이건 못 그렸으니 클라이언트가 그려라"를 빨리 알린다
  │
  ├─ 4. completedBoundaries  ── 완전히 끝난 경계
  │      flushCompletedBoundary: 콘텐츠 + $RC 명령
  │
  ├─ (completeWriting → beginWriting: 버퍼를 sink로 내보냄)
  │
  ├─ 5. partialBoundaries  ── 일부만 끝난 경계
  │      flushPartialBoundary: 준비된 세그먼트만 미리
  │
  └─ 6. largeBoundaries (= completedBoundaries 재확인)
         5번 처리 중 새로 추가된 outlined 경계
  │
  └─ finally:
       allPendingTasks===0 && 모든 큐 비었나?
         예 → writePostamble → close → CLOSED
         아니오 → flushBuffered (다음 flush를 기다림)
```

각 루프는 `writeChunk` 계열이 `false`(sink가 "그만 써라")를 반환하면 **그 항목까지만 마치고 `return`** 한다. 처리한 만큼 `splice`로 큐에서 제거하므로, 다음 flush가 정확히 멈춘 지점부터 이어간다.

```js
// packages/react-server/src/ReactFizzServer.js:6098
const completedBoundaries = request.completedBoundaries;
for (i = 0; i < completedBoundaries.length; i++) {
  const boundary = completedBoundaries[i];
  if (!flushCompletedBoundary(request, destination, boundary)) {
    request.destination = null;
    i++;
    completedBoundaries.splice(0, i);
    return;
  }
}
completedBoundaries.splice(0, i);
```

이 "써내려가다 sink가 막으면 멈추고, 처리분만 잘라낸다" 패턴은 6개 큐 전부에서 동일하게 반복된다. 백프레셔(backpressure)를 큐 인덱스 하나로 다루는 방식이다.

## 핵심 함수

### `renderSuspenseBoundary` — 경계를 두 세그먼트로 쪼개기

경계 진입의 본질은 부모 세그먼트를 fallback 자리와 콘텐츠 자리로 분리하는 것이다.

```js
// packages/react-server/src/ReactFizzServer.js:1444
const insertionIndex = parentSegment.chunks.length;
// The children of the boundary segment is actually the fallback.
const boundarySegment = createPendingSegment(
  request, insertionIndex, newBoundary, task.formatContext, false, false,
);
parentSegment.children.push(boundarySegment);
...
// This segment is the actual child content. We can start rendering that immediately.
const contentRootSegment = createPendingSegment(
  request, 0, null, task.formatContext, false, false,
);
contentRootSegment.parentFlushed = true;
```

`boundarySegment`는 부모의 `children`에 끼워지고 `boundary` 필드로 새 경계를 가리킨다 — flush 때 `flushSegment`가 이 필드를 보고 "여기는 경계다"를 안다. `contentRootSegment`는 부모가 없으므로 `parentFlushed = true`로 표시해, 콘텐츠가 완성되면 곧장 별도로 흘려보낼 수 있게 한다.

이후 분기는 **prerender/defer 모드**냐 **일반 렌더**냐로 갈린다.

```js
// packages/react-server/src/ReactFizzServer.js:1473
const trackedPostpones = request.trackedPostpones;
if (trackedPostpones !== null || defer) {
  // prerender/deferred: fallback을 동기로 먼저 렌더, 콘텐츠는 나중 task로
  ...
  request.pingedTasks.push(suspendedPrimaryTask);
} else {
  // 일반 렌더: 콘텐츠를 먼저 동기 시도, 성공하면 fallback을 생략
  task.blockedBoundary = newBoundary;
  task.blockedSegment = contentRootSegment;
  ...
  renderNode(request, task, content, -1);
  ...
  if (newBoundary.pendingTasks === 0 && newBoundary.status === PENDING) {
    newBoundary.status = COMPLETED;
    if (!isEligibleForOutlining(request, newBoundary)) {
      ...
      return; // fallback task를 아예 안 만든다
    }
  }
}
```

두 모드의 우선순위가 정반대다. **일반 렌더는 콘텐츠를 낙관적으로 먼저 시도**해서, 콘텐츠가 동기로 끝나면 fallback 자체를 만들지 않고 `return`한다(비용 절약). **prerender/defer는 fallback을 먼저 확정**한다 — 정적 생성에서는 콘텐츠를 일부러 나중으로 미뤄 "어디까지 미리 그렸는가"의 경계를 만들기 때문이다(흐름 4 참고).

### `finishedTask` — pendingTasks가 0이 되는 순간

work가 끝날 때마다 호출되어 카운터를 내리고, 0이 되면 경계를 완료 상태로 전환해 flush 큐에 넣는다.

```js
// packages/react-server/src/ReactFizzServer.js:5058
} else {
  boundary.pendingTasks--;
  if (boundary.status === CLIENT_RENDERED) {
    // This already errored.
  } else if (boundary.pendingTasks === 0) {
    if (boundary.status === PENDING) {
      boundary.status = COMPLETED;
    }
    if (segment !== null && segment.parentFlushed) {
      if (segment.status === COMPLETED || segment.status === ABORTED) {
        queueCompletedSegment(boundary, segment);
      }
    }
    if (boundary.parentFlushed) {
      request.completedBoundaries.push(boundary);
    }
    ...
```

핵심 조건은 `boundary.parentFlushed`다. 부모가 **이미 흘러갔다면** 이 경계는 placeholder(pending 마커)로 먼저 나간 상태이므로, 완성된 콘텐츠를 `completedBoundaries`에 넣어 나중에 따로 보내야 한다. 부모가 아직 안 흘러갔다면 부모가 흐를 때 인라인으로 함께 나가므로 큐에 넣지 않는다.

함수 끝에서 `allPendingTasks === 0`이면 `completeAll`을 불러 `onAllReady`를 발화한다. 한편 경계가 아니라 루트 세그먼트가 끝난 경우(`boundary === null`)에는 `pendingRootTasks`를 내려 0이 되면 `completeShell`로 `onShellReady`를 발화한다 — 이것이 "shell 준비됨" 신호다.

### `flushSegment` — fallback이냐 콘텐츠냐의 결정

flush 단계에서 세그먼트를 순회하다 `boundary` 필드가 있는 세그먼트를 만나면, 경계 상태에 따라 무엇을 쓸지 결정한다.

```js
// packages/react-server/src/ReactFizzServer.js:5682
const boundary = segment.boundary;
if (boundary === null) {
  return flushSubtree(request, destination, segment, hoistableState);
}
segment.boundary = null;
boundary.parentFlushed = true;
if (boundary.status === CLIENT_RENDERED) {
  // 클라이언트 렌더 래퍼 + fallback
  writeStartClientRenderedSuspenseBoundary(...);
  flushSubtree(request, destination, segment, hoistableState);
  return writeEndClientRenderedSuspenseBoundary(...);
} else if (boundary.status !== COMPLETED) {
  // 아직 로딩 중 → pending 래퍼 + fallback
  boundary.rootSegmentID = request.nextSegmentId++;
  ...
  writeStartPendingSuspenseBoundary(destination, request.renderState, id);
  flushSubtree(request, destination, segment, hoistableState);
  return writeEndPendingSuspenseBoundary(destination, request.renderState);
} else if (... isEligibleForOutlining(request, boundary) ...) {
  // 완성됐지만 너무 커서 인라인하면 부모가 너무 길어진다 → 따로 보낸다
  boundary.rootSegmentID = request.nextSegmentId++;
  request.completedBoundaries.push(boundary);
  writeStartPendingSuspenseBoundary(...);  // 일단 fallback
  ...
} else {
  // 완성 & 인라인 가능 → 콘텐츠를 바로 끼워 쓴다
  writeStartCompletedSuspenseBoundary(...);
  flushSegment(request, destination, contentSegment, hoistableState);
  return writeEndCompletedSuspenseBoundary(...);
}
```

네 갈래다. **(1) 에러** — 클라이언트 렌더 마커와 함께 fallback을 쓴다. **(2) 미완성** — pending 마커와 fallback을 쓰고, `rootSegmentID`를 발급해 나중에 콘텐츠가 이 ID로 찾아오게 한다. **(3) 완성이지만 큼(outlining)** — fallback을 먼저 쓰고 경계를 `completedBoundaries`에 다시 넣어, 콘텐츠는 별도 청크로 흘려보낸다. 한 번에 너무 큰 덩어리를 쓰면 다른 콘텐츠의 점진적 표시를 막기 때문이다. **(4) 완성 & 작음** — 콘텐츠를 그 자리에 인라인한다. `flushedByteSize`와 `progressiveChunkSize`(기본 12,800바이트) 비교가 (3)/(4)를 가른다.

### `trackPostpone` / `getPostponedState` — prerender의 "홀" 기록

prerender 중 콘텐츠를 끝까지 못 그리면(postpone 또는 abort), 그 자리를 나중에 채울 "구멍(hole)"으로 기록한다. 이것이 resume의 토대다.

```js
// packages/react-server/src/ReactFizzServer.js:3984
function trackPostpone(request, trackedPostpones, task, segment) {
  segment.status = POSTPONED;
  const keyPath = task.keyPath;
  const boundary = task.blockedBoundary;
  if (boundary === null) {
    segment.id = request.nextSegmentId++;
    trackedPostpones.rootSlots = segment.id;
    if (request.completedRootSegment !== null) {
      request.completedRootSegment.status = POSTPONED;
    }
    return;
  }
  if (boundary !== null && boundary.status === PENDING) {
    const boundaryNode = trackPostponedBoundary(request, trackedPostpones, boundary);
    ...
    boundaryNode[3] = segment.id; // 이 경계 안쪽에서 재개할 슬롯
    return;
  }
  ...
}
```

`trackPostpone`는 세그먼트를 `POSTPONED`로 표시하고, `task.keyPath`(트리 위치를 나타내는 연결 리스트)를 키로 `ReplayNode`를 `workingMap`에 쌓는다. `ReplayNode`는 `[name, key, children[], slots]` 형태로, 트리의 어느 위치에 어떤 세그먼트 ID로 이어 붙일지를 담는다.

prerender가 끝나면 `getPostponedState`가 이 맵을 직렬화 가능한 `PostponedState`로 추린다.

```js
// packages/react-server/src/ReactFizzServer.js:6413
export function getPostponedState(request: Request): null | PostponedState {
  const trackedPostpones = request.trackedPostpones;
  if (trackedPostpones === null ||
      (trackedPostpones.rootNodes.length === 0 &&
       trackedPostpones.rootSlots === null)) {
    request.trackedPostpones = null;
    return null; // 구멍이 없다 → 완전히 다 그렸다
  }
  ...
  return {
    nextSegmentId, rootFormatContext, progressiveChunkSize,
    resumableState, replayNodes: trackedPostpones.rootNodes, replaySlots,
  };
}
```

`PostponedState`는 직렬화돼 저장되거나 전송된다. 구멍이 하나도 없으면 `null`을 반환하는데, 이는 "이 페이지는 정적으로 완성됐으니 resume이 필요 없다"는 신호다. `replayNodes`(트리 구조의 구멍들)와 `resumableState`(이미 emit한 자원·ID 추적)가 핵심 페이로드다.

## 동작 흐름 3 — prerender → resume(replay) 모델

정적 생성은 **두 번의 렌더**로 이뤄진다. 첫 번째(prerender)는 가능한 만큼 그리고 나머지를 구멍으로 기록한다. 두 번째(resume)는 그 구멍만 채운다.

```
[1단계: prerender]
 createPrerenderRequest
   │  request.trackedPostpones = {workingMap, rootNodes, rootSlots}
   ▼  (= "지금부터 못 그린 곳은 구멍으로 기록" 모드)
 performWork ── 콘텐츠가 postpone/미완성 ──▶ trackPostpone
   │                                         (ReplayNode를 workingMap에 축적)
   ▼
 getPostponedState(request)
   │  workingMap → rootNodes 트리로 정리
   ▼
 PostponedState { replayNodes, replaySlots, resumableState, nextSegmentId }
   │  (직렬화하여 저장 — 정적 HTML과 함께 배포)
   ▼  ─ ─ ─ ─ ─ ─ (시간 경과, 다른 요청) ─ ─ ─ ─ ─ ─

[2단계: resume]
 resumeRequest(children, postponedState, ...)
   │  nextSegmentId, resumableState를 PostponedState에서 복원
   │
   ├─ replaySlots === number (루트 자체가 구멍)
   │    → createRenderTask (사실상 전체 재렌더)
   │
   └─ 그 외
        → ReplaySet { nodes: replayNodes, slots: replaySlots }
          createReplayTask (blockedSegment = null)
   ▼
 performWork → retryReplayTask
   │  ReplayTask는 세그먼트에 "쓰지 않는다" (blockedSegment===null)
   │  트리를 다시 걸어 내려가되, replay.nodes와 keyPath를 매칭
   │  구멍에 해당하는 노드를 만나면 거기서부터 진짜로 렌더
   ▼
 (구멍 채운 HTML + $RC 명령을 스트리밍)
```

`resumeRequest`가 두 경로로 갈리는 게 핵심이다.

```js
// packages/react-server/src/ReactFizzServer.js:697
if (typeof postponedState.replaySlots === 'number') {
  // We have a resume slot at the very root. This is effectively just a full rerender.
  const rootSegment = createPendingSegment(...);
  rootSegment.parentFlushed = true;
  const rootTask = createRenderTask(request, null, children, -1, null, rootSegment, ...);
  ...
  return request;
}
const replay: ReplaySet = {
  nodes: postponedState.replayNodes,
  slots: postponedState.replaySlots,
  pendingTasks: 0,
};
const rootTask = createReplayTask(request, null, replay, children, -1, null, ...);
```

루트가 통째로 구멍이면(`replaySlots`이 숫자) 그냥 처음부터 다시 그린다(`RenderTask`). 하지만 일부만 구멍이면 `ReplaySet`을 들고 `ReplayTask`를 만든다. 두 task 타입의 결정적 차이는 `blockedSegment`다 — `RenderTask`는 세그먼트에 바이트를 쓰지만, `ReplayTask`는 `blockedSegment: null`이라 **아무것도 쓰지 않는다**. 대신 이미 그려진 트리 위치를 `replay.nodes`와 대조하며 걸어 내려가다, 구멍(미렌더 위치)을 만나면 그 지점부터만 실제 렌더를 시작한다. 이미 prerender HTML로 존재하는 부분은 다시 만들지 않는 것이다.

`renderSuspenseBoundary`도 replay 경로를 별도 처리한다. 이미 완성된 경계를 replay로 지나칠 때는 새 경계를 만들지 않고 그냥 콘텐츠로 통과한다.

```js
// packages/react-server/src/ReactFizzServer.js:1393
if (someTask.replay !== null) {
  // If we're replaying through this pass, it means we're replaying through
  // an already completed Suspense boundary. It's too late to do anything about it
  // so we can just render through it.
  ...
  renderNode(request, someTask, content, -1);
  ...
  return;
}
```

## 동작 흐름 4 — SuspenseList 행(row) 순서 제어

`SuspenseList`는 여러 경계가 **순서대로** 드러나게 만든다(`revealOrder="forwards"` 등). 구현은 `SuspenseListRow`의 `pendingTasks` 카운터와 `next` 연결 리스트로 "행 N이 끝나야 행 N+1이 풀린다"를 표현한다.

```
row1 ─next→ row2 ─next→ row3        (각 row.boundaries = 이 행의 경계들)
 │           │            │
 │           │ pendingTasks: 이전 행 + 내 경계들이 막고 있다
 ▼           ▼            ▼
row1 완성 → finishSuspenseListRow(row1)
              └ unblockSuspenseListRow(row1.next, row1.hoistables)
                   row2.pendingTasks-- → 0이면 row2의 경계들을 finishedTask
                   → row2 완성 → 다시 row3 unblock ...
```

한 행이 끝나면 다음 행을 푸는 연쇄가 `unblockSuspenseListRow`다.

```js
// packages/react-server/src/ReactFizzServer.js:1864
function unblockSuspenseListRow(request, unblockedRow, inheritedHoistables) {
  // We do this in a loop to avoid stack overflow for very long lists that get unblocked.
  while (unblockedRow !== null) {
    ...
    const unblockedBoundaries = unblockedRow.boundaries;
    if (unblockedBoundaries !== null) {
      unblockedRow.boundaries = null;
      for (let i = 0; i < unblockedBoundaries.length; i++) {
        const unblockedBoundary = unblockedBoundaries[i];
        ...
        finishedTask(request, unblockedBoundary, null, null);
      }
    }
    unblockedRow.pendingTasks--;
    if (unblockedRow.pendingTasks > 0) {
      break; // Still blocked.
    }
    inheritedHoistables = unblockedRow.hoistables;
    unblockedRow = unblockedRow.next;
  }
}
```

행이 콘텐츠를 일찍 완성했더라도 앞 행이 안 끝났으면 `row.boundaries`에 묶여 대기한다. 앞 행이 끝나 `unblockSuspenseListRow`가 호출되면 그제서야 묶인 경계들에 `finishedTask`를 불러 flush 큐로 보낸다. 그 결과 **콘텐츠는 먼저 준비됐어도 화면에는 순서대로** 드러난다. 매우 긴 리스트가 한꺼번에 풀릴 때 재귀로 스택이 터지지 않도록 `while` 루프로 전개하는 점도 주석에 명시돼 있다.

`hoistables`(preload·스타일 등 끌어올린 자원)를 행에서 행으로 전달하는 것도 이 함수의 책임이다 — 뒤 행의 새 경계가 앞 행과 같은 자원 의존성을 물려받아야 깜빡임 없이 드러나기 때문이다.

## 설계 포인트 / 확장점

- **work와 flush의 완전한 분리.** `performWork`는 메모리 트리만 채우고 상태를 바꾼 뒤, 마지막에 `flushCompletedQueues`를 한 번 부른다(`ReactFizzServer.js:5448`). 둘은 `completedBoundaries` 같은 큐로만 연결된다. 덕분에 flush는 sink가 막으면 언제든 멈췄다 재개할 수 있고, work는 flush 타이밍을 신경 쓰지 않는다.

- **세그먼트 분할이 스트리밍의 단위다.** 경계마다 `boundarySegment`(fallback)와 `contentRootSegment`(콘텐츠)를 미리 쪼개 두기에, "먼저 fallback, 나중에 콘텐츠 교체"가 자연스럽게 표현된다. `id`/`rootSegmentID`가 클라이언트가 그 자리를 찾는 좌표 역할을 한다.

- **`progressiveChunkSize`로 점진성 조율.** 기본 12,800바이트(약 500ms마다 새 콘텐츠 표시를 목표로 산정, `ReactFizzServer.js:431` 주석)다. 완성된 경계라도 이 예산을 넘으면 outlining으로 분리해 다른 콘텐츠의 표시를 막지 않는다. `enableFizzBlockingRender`가 켜지면 shell이 `progressiveChunkSize * 40`(약 512kb)을 넘을 때 경고한다.

- **prerender/resume은 같은 엔진의 두 모드.** 핵심 스위치는 `request.trackedPostpones`가 `null`이냐 아니냐 하나다. null이 아니면 "못 그린 곳을 구멍으로 기록"하는 prerender, null이면 일반 렌더/resume. `ReplayTask`(쓰지 않고 걷기)와 `RenderTask`(쓰기)의 구분이 "이미 그린 곳은 건드리지 않는다"를 구현한다. 이 메커니즘 위에 `react-dom/server`의 `prerender`(정적)와 `resume`(이어 그리기) API가 얹힌다.

- **fork 경계.** 이 챕터의 함수들은 전부 `ReactFizzServer.js`(엔진) 안에 있고 호스트 이름을 모른다. `writeStartPendingSuspenseBoundary`·`writeCompletedBoundaryInstruction`·`writePlaceholder` 등 실제 바이트 모양은 `ReactFizzConfig`가 빌드 시 `forks/ReactFizzConfig.dom-node.js` 등으로 치환해 주입한다([1장](01-공유-기반-호스트-설정과-스트림-경계.md)). 같은 엔진이 Node·Edge·markup·정적 prerender를 전부 구동하는 이유다.

## 정리

Fizz의 스트리밍은 **work(트리를 채움)와 flush(바이트를 씀)의 분리**가 골격이다. 경계에 진입하면 `renderSuspenseBoundary`가 부모 세그먼트를 fallback 자리와 콘텐츠 자리로 쪼개고, 콘텐츠가 suspend하면 fallback을 먼저 흘려보낸다. work가 끝날 때마다 `finishedTask`가 `pendingTasks`를 내려 0이 되면 경계를 `COMPLETED`로 바꿔 `completedBoundaries` 큐에 넣고, `flushCompletedQueues`가 shell → 에러 경계 → 완성 경계 → 부분 경계 순으로 우선순위에 따라 내보낸다. `flushSegment`는 경계 상태(에러/미완성/큼/작음)에 따라 fallback·콘텐츠·outlining을 결정한다. 정적 생성에서는 `trackedPostpones`가 켜져 못 그린 곳을 `ReplayNode` 구멍으로 기록하고(`getPostponedState`), 나중에 `resumeRequest`가 그 `PostponedState`로 `ReplayTask`를 만들어 **이미 그린 부분은 건드리지 않고 구멍만** 채운다. `SuspenseList`는 `SuspenseListRow`의 `pendingTasks`와 `next` 연결로 콘텐츠가 먼저 준비돼도 순서대로 드러나게 통제한다. Fizz의 보조 런타임(SSR Hooks·클래스·Context·TreeContext)은 [8장](08-fizz-컴포넌트-렌더-지원-모듈.md)에서 다룬다.
