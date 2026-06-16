# 03. Backend — Fiber 트리 순회와 operations 인코딩

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-devtools-shared`

## 무엇을 / 왜

DevTools 패널의 "Components" 트리는 실제로 어떻게 채워질까? React 앱은 자기 안에 **Fiber 트리**라는 거대한 가변 자료구조를 들고 있다. DevTools는 이 트리를 직접 화면에 그릴 수 없다 — 트리는 앱 쪽(페이지)에 있고, 패널은 별도 프레임/프로세스(`02-bridge와-agent.md`)에 있기 때문이다. 그래서 백엔드는 매 커밋(commit)마다 **"이번에 무엇이 추가/삭제/재정렬됐는가"를 컴팩트한 정수 배열로 인코딩**해서 다리(bridge) 너머로 보낸다. 이 챕터는 그 인코딩의 심장을 다룬다.

핵심 질문은 셋이다.

1. React에는 `react-dom`(Fiber), `react-dom@15`(legacy), Flight(서버 컴포넌트) 등 여러 렌더러가 있다. 백엔드는 어떻게 렌더러 종류를 알아보고 **알맞은 관찰자(attach 구현)**를 붙이는가?
2. Fiber 트리를 순회하면서 어떻게 **mount / unmount / reorder**를 `[1, id, type, ...]` 같은 **정수 배열(operations)**로 압축하는가? 문자열은?
3. 트리의 모든 노드를 다 보낼 필요는 없다 — `HostText`, `StrictMode` 래퍼, 사용자가 숨긴 컴포넌트는 빼야 한다. 이 **컴포넌트 필터**는 어디서 작동하는가?

본문은 OSS 기본 경로인 **Fiber 렌더러(`backend/fiber/renderer.js`)**를 기준으로 설명하고, legacy·flight fork는 차이점만 짚는다.

## 핵심 모듈 / 타입

세 개의 `attach` 구현이 있고, `attachRenderer.js`가 그중 하나를 골라 붙인다. 이건 런타임 `if` 분기가 아니라 **파일 단위로 분리된 세 구현**이다 (`backend/fiber/`, `backend/legacy/`, `backend/flight/`).

```
                         packages/react-devtools-shared/src/
                                       │
  hook.js  ──onCommitFiberRoot 등──▶  attachRenderer.js
                                       │  렌더러 capability 판별
              ┌────────────────────────┼────────────────────────┐
              ▼                        ▼                        ▼
   getCurrentComponentInfo?   findFiberByHostInstance      renderer.ComponentTree?
   → attachFlight             || currentDispatcherRef?     → attachLegacy
   (flight/renderer.js)       → attachFiber                (legacy/renderer.js)
   Server Components          (fiber/renderer.js)          react-dom v15
   ─ 트리 순회 없음 ─          ─ 이 챕터의 주역 ─            ─ Reconciler 몽키패치 ─
              │                        │                        │
              └────────────┬───────────┴────────────┬───────────┘
                           ▼                         ▼
                   RendererInterface          hook.emit('operations', Int[])
                   (40여 개 메서드 객체)        → bridge → 프론트엔드 Store
```

세 구현 모두 같은 모양의 `RendererInterface` 객체(`attach`, `handleCommitFiberRoot`, `inspectElement`, `updateComponentFilters` …)를 반환한다. 프론트엔드는 어느 렌더러인지 몰라도 같은 인터페이스로 말을 건다 — 이게 다형성의 경계다.

Fiber 백엔드는 React의 Fiber 트리를 **그대로 복제하지 않는다.** 대신 자기만의 가벼운 그림자 트리인 `DevToolsInstance`(`FIBER_INSTANCE` / `FILTERED_FIBER_INSTANCE` / `VIRTUAL_INSTANCE`)를 만든다. 각 인스턴스는 `id`(프론트엔드와 공유하는 정수 키)·`parent`·`firstChild`·`nextSibling`로 연결된 단순 트리다.

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:199
```
```js
function createFiberInstance(fiber: Fiber): FiberInstance {
  return {
    kind: FIBER_INSTANCE,
    id: getUID(),          // ← 프론트엔드와 주고받는 정수 ID
    parent: null,
    firstChild: null,
    nextSibling: null,     // ← firstChild/nextSibling 으로 엮인 자체 트리
    ...
    data: fiber,           // ← 원본 Fiber 로의 포인터
  };
}
```

`data`만 원본 Fiber를 가리킨다. 즉 DevToolsInstance는 "프론트엔드용 ID ↔ 실제 Fiber" 사이의 **번역 노드**다. 필터로 가려진 노드는 `id: 0`인 `FILTERED_FIBER_INSTANCE`로 만들어진다 — 트리에는 남아 host instance를 찾을 수 있지만, ID가 0이라 프론트엔드로는 절대 전송되지 않는다.

## 동작 흐름

### 흐름 ① — 커밋 한 번이 operations 배열이 되기까지

React가 트리를 커밋하면 `hook.js`가 `handleCommitFiberRoot`를 부른다. 거기서 출발해 정수 배열이 다리를 건너가는 전 과정이다.

```
 React 커밋 완료
      │  hook.onCommitFiberRoot(root)
      ▼
 handleCommitFiberRoot(root)                         [fiber/renderer.js:5072]
      │  prevWasMounted / nextIsMounted 로 분기
      ├─ 새 루트 mount  → mountFiberRecursively(nextFiber)
      ├─ 기존 루트 update → updateFiberRecursively(...)   (REORDER 등 발생)
      └─ 루트 unmount   → unmountInstanceRecursively(...)
      │
      ▼  (순회하며 노드마다)
 shouldFilterFiber(fiber)?  ── true ──▶ FILTERED_FIBER_INSTANCE (전송 안 함)
      │ false
      ▼
 recordMount(fiber, parent)                           [fiber/renderer.js:1730]
      │  pushOperation(TREE_OPERATION_ADD)
      │  pushOperation(id); pushOperation(elementType); ...
      ▼
 pendingOperations: [1, id, type, parentID, ownerID, ...]   ← 정수만 쌓임
 pendingStringTable: {"App"→1, "div"→2, ...}                ← 문자열은 따로
      │
      ▼  (순회 끝에서 한 번)
 flushPendingEvents(currentRoot)                      [fiber/renderer.js:1465]
      │  헤더 + 문자열 테이블 + unmount 배치 + pendingOperations 를
      │  하나의 Array<number> 로 직렬화
      ▼
 hook.emit('operations', operations)
      │  (아직 프론트엔드 미연결이면 pendingOperationsQueue 에 적재)
      ▼
 bridge → 프론트엔드 Store 가 트리를 재구성  (→ 04장)
```

핵심은 **두 단계 분리**다. 순회 중에는 `pushOperation`으로 정수를 `pendingOperations`에 차곡차곡 쌓기만 한다. 순회가 끝나면 `flushPendingEvents`가 한 번에 헤더·문자열 테이블·언마운트 배치까지 묶어 직렬화하고 `'operations'` 이벤트로 내보낸다. N개의 변경이 있어도 다리는 한 번만 건넌다.

### 흐름 ② — operations 배열의 물리적 레이아웃

`flushPendingEvents`가 만드는 최종 배열은 고정된 순서를 가진다. 프론트엔드는 이 순서를 알기에 같은 정수 스트림을 트리로 되돌릴 수 있다.

```
 operations = [
   rendererID,              ← (0) 어느 렌더러가 보냈나
   rootFiberID,             ← (1) 어느 루트의 변경인가 (없으면 -1)
   stringTableLength,       ← (2) 이어지는 문자열 테이블 길이
   len, ...utf코드,         ← (3+) 문자열 테이블: [길이, ...바이트] 반복
   len, ...utf코드,
   ── 여기까지 헤더 ──
   SUSPENSE_REMOVE, n, id…  ← Suspense 경계 언마운트 배치 (있을 때만)
   TREE_OPERATION_REMOVE,   ← 2
     n, id1, id2, ...,      ←   언마운트 ID 배치 (children-first 순서)
   ...pendingOperations,    ← ADD / REORDER / SET_SUBTREE_MODE / ... 본체
   SUSPENSE_SUSPENDERS, ... ← Suspender 변경 배치 (있을 때만)
 ]
```

operation 코드는 `constants.js`에 정의된 작은 정수다.

```
 packages/react-devtools-shared/src/constants.js:20
```
```js
export const TREE_OPERATION_ADD = 1;
export const TREE_OPERATION_REMOVE = 2;
export const TREE_OPERATION_REORDER_CHILDREN = 3;
export const TREE_OPERATION_UPDATE_TREE_BASE_DURATION = 4;
export const TREE_OPERATION_UPDATE_ERRORS_OR_WARNINGS = 5;
// Removed `TREE_OPERATION_REMOVE_ROOT`
export const TREE_OPERATION_SET_SUBTREE_MODE = 7;
```

ADD 하나를 예로 보면, 노드 추가는 가변 길이 레코드다. 비루트 노드의 ADD는 7개 정수를 쓴다.

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:1874
```
```js
pushOperation(TREE_OPERATION_ADD);
pushOperation(id);                 // 이 노드의 ID
pushOperation(elementType);        // ElementTypeFunction / HostComponent ...
pushOperation(parentID);           // 부모 ID (필터된 부모는 건너뛰어 위로)
pushOperation(ownerID);            // JSX 를 만든 owner 의 ID
pushOperation(displayNameStringID);// 문자열 테이블 인덱스 (직접 문자열 아님)
pushOperation(keyStringID);
pushOperation(namePropStringID);
```

루트 노드의 ADD는 형태가 다르다(`elementType` 자리에 `ElementTypeRoot`, 그 뒤로 strict-mode 비트·`profilingFlags`·owner 메타 유무). 즉 **같은 ADD 코드라도 두 번째 정수(elementType)가 루트인지에 따라 레코드 모양이 갈린다** — 디코더도 같은 규칙으로 읽는다.

## 핵심 함수

### `attachRenderer` — 렌더러 capability로 구현 고르기

```
 packages/react-devtools-shared/src/attachRenderer.js:47
```
```js
if (typeof renderer.getCurrentComponentInfo === 'function') {
  rendererInterface = attachFlight(hook, id, renderer, global);   // 서버 컴포넌트
} else if (
  typeof renderer.findFiberByHostInstance === 'function' ||  // v16-19
  renderer.currentDispatcherRef != null                      // v16.8+
) {
  rendererInterface = attachFiber(hook, id, renderer, ...);   // Fiber (주역)
} else if (renderer.ComponentTree) {
  rendererInterface = attachLegacy(hook, id, renderer, global); // react-dom v15
}
```

버전 문자열이 아니라 **렌더러가 가진 메서드/필드(capability)**로 분기하는 점이 중요하다. 객체에 `getCurrentComponentInfo`가 있으면 Flight, `findFiberByHostInstance`나 `currentDispatcherRef`가 있으면 Fiber, `ComponentTree`만 있으면 v15 legacy다. 맨 앞 `isMatchingRender`는 `hasAssignedBackend(version)`로 "이 React 버전이 자체 동봉 백엔드를 쓰는가"를 보고, 그렇다면 `undefined`를 반환해 **부착을 포기**한다(버전별 백엔드 충돌 방지).

### `shouldFilterFiber` — 무엇을 트리에서 숨길까

순회 중 모든 Fiber는 이 게이트를 통과한다. `true`면 프론트엔드 트리에서 빠진다.

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:1093
```
```js
function shouldFilterFiber(fiber: Fiber): boolean {
  const {tag, type, key} = fiber;

  if (tag !== HostRoot && !isInFocusedActivity) {
    return true;                       // 포커스된 Activity 슬라이스 밖이면 숨김
  }
  switch (tag) {
    case HostPortal:
    case HostText:
    case LegacyHiddenComponent:
    case OffscreenComponent:
    case Throw:
      return true;                     // 구조적으로 항상 숨기는 종류
    case HostRoot:
      return false;                    // 루트는 절대 못 숨김
    case Fragment:
      return key === null;             // key 없는 Fragment 만 숨김
    ...
  }
  const elementType = getElementTypeForFiber(fiber);
  if (hideElementsWithTypes.has(elementType)) {
    return true;                       // 사용자 "타입" 필터
  }
  ...
}
```

필터는 두 층이다. **구조적 필터**는 `HostText`·`StrictMode`/`ConcurrentMode` 래퍼·키 없는 `Fragment`처럼 트리에 노이즈만 더하는 노드를 항상 숨긴다. **사용자 필터**는 패널 설정에서 온 `hideElementsWithTypes`(타입별)·`hideElementsWithDisplayNames`(이름 정규식)·`hideElementsWithEnvs`(서버 환경)로 동적으로 숨긴다. `getElementTypeForFiber`가 Fiber의 `tag`/`type`을 `ElementTypeFunction` 같은 안정된 enum으로 정규화해, 필터와 ADD 인코딩이 같은 분류를 공유한다.

### `mountFiberRecursively` — 트리 순회의 본체

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:3299
```
```js
const shouldIncludeInTree = !shouldFilterFiber(fiber);
let newInstance = null;
if (shouldIncludeInTree) {
  newInstance = recordMount(fiber, reconcilingParent);  // ADD 기록
  ...
  insertChild(newInstance);
} else if (
  (reconcilingParent !== null &&
    reconcilingParent.kind === VIRTUAL_INSTANCE) ||
  fiber.tag === SuspenseComponent ||
  fiber.tag === OffscreenComponent ||
  fiber.tag === LegacyHiddenComponent
) {
  newInstance = createFilteredFiberInstance(fiber);     // 숨기되 추적은 유지
  ...
}
```

필터를 통과하면 `recordMount`로 ADD를 기록하고, 걸리면 대부분 인스턴스를 아예 안 만든다. 단 Suspense/Offscreen 등 일부는 트리 추적이 필요해 `id: 0`의 `FILTERED_FIBER_INSTANCE`로 남긴다. 그 뒤 자식으로 내려가기 전 `reconcilingParent`·`previouslyReconciledSibling` 같은 모듈 전역을 스택처럼 **stash → 자식 순회 → finally에서 restore**한다. 재귀 호출마다 스택 프레임에 부모/형제 포인터를 들고 다니는 대신, 전역 하나를 빌려 쓰고 되돌리는 패턴이다(할당 절감).

### `pushOperation` / `flushPendingEvents` — 쌓기와 직렬화

`pushOperation`은 정수 하나를 큐에 넣는 한 줄짜리다(dev에서 정수 여부만 검사). 문자열은 절대 직접 넣지 않는다 — `getStringID`로 **문자열 테이블 인덱스**로 바꿔 넣는다.

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:1701
```
```js
function getStringID(string: string | null): number {
  if (string === null) return 0;                  // null → 0 (예약값)
  const existingEntry = pendingStringTable.get(string);
  if (existingEntry !== undefined) return existingEntry.id;

  const id = pendingStringTable.size + 1;          // 1 부터 시작
  const encodedString = utfEncodeString(string);
  pendingStringTable.set(string, {encodedString, id});
  pendingStringTableLength += encodedString.length + 1;  // +1 은 길이 헤더
  return id;
}
```

같은 문자열(`"div"`가 1000번 나와도)은 테이블에 한 번만 들어가고, operations 배열에는 그 정수 ID만 반복된다 — 중복 제거이자 압축이다. `flushPendingEvents`는 이 모든 조각을 정확한 크기로 미리 계산한 `Array<number>` 하나에 채운다.

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:1544
```
```js
if (numUnmountIDs > 0) {
  operations[i++] = TREE_OPERATION_REMOVE;
  operations[i++] = numUnmountIDs;
  // Fill in the real unmounts in the reverse order.
  // They were inserted parents-first by React, but we want children-first.
  for (let j = 0; j < pendingRealUnmountedIDs.length; j++) {
    operations[i++] = pendingRealUnmountedIDs[j];
  }
}
```

언마운트는 개별 operation이 아니라 **배치**로 나간다: `[REMOVE, 개수, id1, id2, ...]`. 주석이 짚듯 React는 부모-먼저 순서로 언마운트를 기록하지만 프론트엔드 Store는 children-first가 필요하다 — 그래서 모았다가 한 번에 정렬해 보낸다. 마지막에 `pendingOperations`·`pendingStringTable` 등 모든 임시 상태를 비워 다음 커밋을 준비한다.

### `recordResetChildren` — 재정렬(REORDER) 인코딩

자식 순서가 바뀌면(리스트 reorder) 전부 unmount/remount하지 않고 순서 배열만 보낸다.

```
 packages/react-devtools-shared/src/backend/fiber/renderer.js:3874
```
```js
const nextChildren: Array<number> = [];
addUnfilteredChildrenIDs(parentInstance, nextChildren);   // 필터된 노드는 건너뜀

const numChildren = nextChildren.length;
if (numChildren < 2) return;                               // 1개 이하면 순서 무의미
pushOperation(TREE_OPERATION_REORDER_CHILDREN);
pushOperation(parentInstance.id);
pushOperation(numChildren);
for (let i = 0; i < nextChildren.length; i++) {
  pushOperation(nextChildren[i]);                          // 새 순서대로 ID 나열
}
```

`addUnfilteredChildrenIDs`가 핵심 보조다 — 그림자 트리를 훑되 `FILTERED_FIBER_INSTANCE`를 만나면 그 자식들을 끌어올려 평탄화한다. 덕분에 프론트엔드는 필터된 노드의 존재를 모른 채 "보이는 자식들의 새 순서"만 받는다. `[REORDER_CHILDREN, parentID, n, id1...idn]` 한 레코드로 끝난다.

### `DevToolsFiberComponentStack` — 컴포넌트 스택 포크

`backend/fiber/DevToolsFiberComponentStack.js`는 reconciler 내부의 `ReactFiberComponentStack`을 **DevTools용으로 복제(fork)**한 파일이다. 파일 상단 주석이 이유를 밝힌다.

```
 packages/react-devtools-shared/src/backend/fiber/DevToolsFiberComponentStack.js:10
```
```
// This is a DevTools fork of ReactFiberComponentStack.
// This fork enables DevTools to use the same "native" component stack format,
// while still maintaining support for multiple renderer versions
// (which use different values for ReactTypeOfWork).
```

DevTools는 하나의 백엔드로 React 16~19 여러 버전을 동시에 지원해야 한다. 그런데 `WorkTag`(예: `FunctionComponent`의 숫자값)는 버전마다 다르다. 그래서 reconciler 코드를 직접 가져다 쓰지 못하고, `workTagMap`을 **인자로 받아** `describeFiber`가 버전 독립적으로 스택 프레임을 만든다. `getStackByFiberInDevAndProd`는 `fiber.return`을 따라 올라가며 프레임을 잇고, `getOwnerStackByFiberInDev`는 `_debugOwner`를 따라 "이 JSX를 만든 곳"의 스택을 만든다 — 콘솔 경고에 컴포넌트 스택을 붙이는 데 쓰인다.

## 설계 포인트 / 확장점

- **파일 단위 fork ≠ 런타임 분기.** `attachFiber`/`attachLegacy`/`attachFlight`는 import된 세 개의 별도 파일이고, `attachRenderer`가 capability로 하나를 선택한다(파일 교체 fork). 반면 `shouldFilterFiber` 안의 `OffscreenComponent === -1`(legacy Suspense 판별) 같은 건 같은 파일 안의 런타임 if다. 둘을 혼동하지 말 것 — 전자는 "어느 React를 보는가", 후자는 "이 Fiber가 어떤 종류인가".

- **legacy 렌더러는 트리를 순회하지 않는다.** React 15에는 walk할 Fiber 트리가 없다. 그래서 `legacy/renderer.js`는 `renderer.Reconciler.mountComponent`/`unmountComponent`를 **`decorateMany`로 몽키패치**해, mount가 일어나는 순간을 가로채 `recordMount`를 부른다(`legacy/renderer.js:220`). 출력하는 operations 형식(ADD/REMOVE/REORDER)은 Fiber 백엔드와 동일해서, 프론트엔드 Store는 두 경로를 구분하지 않는다.

- **Flight 렌더러는 사실상 빈 인터페이스다.** `flight/renderer.js`가 반환하는 객체는 `flushInitialOperations`·`handleCommitFiberRoot`를 포함해 대부분 no-op 스텁이다. 서버 컴포넌트는 클라이언트에 Fiber로 존재하지 않으므로 **순회할 트리가 없다.** 의미 있는 건 두 개뿐 — `getComponentStack`(서버 컴포넌트 스택 포맷팅)과 `onErrorOrWarning`(렌더 중 로그를 컴포넌트별로 수집). 이 로그는 Fiber 커밋 때 트리에 합쳐진다.

- **컴팩트 정수 배열 + 문자열 테이블.** 모든 페이로드가 `Array<number>`인 이유는 다리(bridge)를 건너는 직렬화 비용 때문이다. 문자열은 한 번만 테이블에 넣고 인덱스로 참조하며, 좌표·duration은 `Math.round(x * 1000)`로 정수화한다. `utfEncodeString`을 쓰고 길이를 따로 보내는 건 이모지 같은 멀티바이트 문자에서 `string.length`가 깨지기 때문이다.

- **필터 변경 = 전체 remount.** `updateComponentFilters`는 부분 패치가 아니라 **모든 루트를 `unmountInstanceRecursively`로 내리고, 새 필터로 `mountFiberRecursively`를 다시 돌린다**(`renderer.js:907`). 주석대로 unmount operations가 mount보다 훨씬 작아 비용이 감당된다는 판단이다. 단 프로파일링 중에는 트리 재구성이 측정 가정을 깨므로 `throw`로 막는다.

- **연결 전 버퍼링.** 프론트엔드가 아직 안 붙었으면 `flushOrQueueOperations`가 `'operations'`를 emit하는 대신 `pendingOperationsQueue`에 쌓는다. 프론트엔드가 붙는 순간 `flushInitialOperations`가 큐를 비우거나, 큐가 없으면 현재 루트를 통째로 walk해 초기 상태를 만든다(`renderer.js:4982`).

## 정리

`attachRenderer`는 렌더러의 capability(`getCurrentComponentInfo`/`findFiberByHostInstance`/`ComponentTree`)를 보고 Flight·Fiber·legacy 세 구현 중 하나를 붙인다. Fiber 백엔드는 매 커밋마다 `handleCommitFiberRoot`에서 출발해 `mountFiberRecursively`로 Fiber 트리를 순회하고, `shouldFilterFiber`로 노이즈·사용자 숨김 노드를 걸러낸 뒤, 살아남은 노드를 `recordMount`→`pushOperation`으로 **정수 스트림**에 인코딩한다. 문자열은 `getStringID`로 테이블 인덱스가 되고, 언마운트와 재정렬은 각각 `[REMOVE, n, ...ids]`·`[REORDER_CHILDREN, parentID, n, ...ids]` 배치로 압축된다. 순회가 끝나면 `flushPendingEvents`가 헤더·문자열 테이블·배치를 하나의 `Array<number>`로 직렬화해 `'operations'` 이벤트로 다리 너머 프론트엔드 Store에 보낸다. legacy는 트리 대신 `Reconciler` 메서드를 가로채고, Flight는 순회할 트리가 없어 인터페이스 대부분이 no-op이라는 점이, 같은 operations 형식을 공유하면서도 세 환경을 갈라놓는 경계다.

> 다음: 이 정수 스트림이 프론트엔드 `Store`에서 어떻게 트리로 복원되는지는 [04장](04-프론트엔드-Store와-트리-재구성.md)에서, 다리(bridge)·agent 전송 계층은 [02장](02-bridge와-agent.md)에서 다룬다.
