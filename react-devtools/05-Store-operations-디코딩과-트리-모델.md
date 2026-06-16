# 05. Store — operations 디코딩과 컴포넌트 트리 모델

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-devtools-shared`

## 무엇을 / 왜

React DevTools는 두 세계로 나뉜다. **backend**는 검사 대상 페이지(또는 React Native 앱) 안에서 Fiber 트리를 들여다보고, **frontend**는 개발자 도구 패널에서 그걸 그린다. 두 세계는 같은 메모리를 공유하지 않는다 — 확장 프로그램은 콘텐츠 스크립트·background·panel 사이를 메시지로 건너고, RN은 소켓을 건넌다. 그래서 backend는 트리의 변화를 **숫자 배열 하나**(`Array<number>`)로 인코딩해 bridge로 던지고, frontend는 그걸 받아 자기 쪽 트리를 복원해야 한다.

이 복원을 책임지는 단 하나의 객체가 **`Store`**다. `packages/react-devtools-shared/src/devtools/store.js`의 주석이 그 위치를 못박는다.

```js
/**
 * The store is the single source of truth for updates from the backend.
 * ContextProviders can subscribe to the Store for specific things they want to provide.
 */
export default class Store extends EventEmitter<{ ... }> {
```

Store는 **backend 업데이트의 단일 진실 공급원(single source of truth)**이다. 이 챕터는 그 핵심 책임 세 가지를 다룬다.

1. bridge가 보낸 `operations` 숫자 배열을 **디코딩**해 `Element` 트리를 만든다.
2. 가상 스크롤(windowing)을 위해 트리에 **weight(가중치)** 를 매겨, "N번째로 보이는 행"을 O(depth)에 찾는다.
3. 트리가 바뀔 때마다 **EventEmitter**로 `mutated`·`roots` 같은 이벤트를 쏘아, React UI(`TreeContext` 등)가 다시 그리게 한다.

backend가 이 숫자 배열을 **어떻게 만드는지**(인코딩 측)와 bridge가 메시지를 어떻게 나르는지는 다른 챕터에서 다룬다. 여기서는 frontend가 그걸 **어떻게 풀어 트리로 되살리는지**에 집중한다.

---

## 핵심 타입 / 모듈

### Element — frontend가 보는 노드

backend의 Fiber 하나가 frontend의 `Element` 하나에 대응한다. 정의는 `packages/react-devtools-shared/src/frontend/types.js`에 있다.

```js
// Each element on the frontend corresponds to an ElementID (e.g. a Fiber) on the backend.
// Some of its information (e.g. id, type, displayName) come from the backend.
// Other bits (e.g. weight and depth) are computed on the frontend for windowing and display purposes.
export type Element = {
  id: number,
  parentID: number,
  children: Array<number>,   // 자식은 Element가 아니라 "id"로만 들고 있다
  type: ElementType,
  displayName: string | null,
  ...
  isCollapsed: boolean,      // 접혀 있나?
  depth: number,             // 들여쓰기 깊이 — frontend 계산
  weight: number,            // 자신 포함, 트리에서 자기 아래 보이는 노드 수 — frontend 계산
  ...
};
```

주석이 핵심을 말한다. `id`·`type`·`displayName`은 **backend가 준 값**이고, `depth`·`weight`는 **frontend가 windowing(가상 스크롤)과 표시를 위해 계산한 값**이다. 그리고 `children`이 `Array<Element>`가 아니라 `Array<number>`(id 목록)라는 점이 중요하다 — 모든 노드는 평평한 `Map`에 살고, 부모는 자식을 id로만 참조한다.

### Store의 상태 지도

Store는 트리를 여러 개의 `Map`과 배열로 쪼개 들고 있다. 핵심만 추리면 이렇다.

```
┌──────────────────────────── Store 내부 상태 ────────────────────────────┐
│                                                                          │
│  _idToElement : Map<id, Element>     ★ 모든 노드의 평평한 저장소         │
│       └ Element.children = [id, id...]  (부모→자식은 id 참조로 연결)     │
│                                                                          │
│  _roots : $ReadOnlyArray<id>          현재 마운트된 루트 id 목록         │
│  _weightAcrossRoots : number          전체 "보이는" 행 수 = numElements  │
│                                                                          │
│  _idToSuspense : Map<id, SuspenseNode>    Suspense 트리 (별도 모델)      │
│  _errorsAndWarnings : Map<id,{err,warn}>  노드별 에러/경고 카운트         │
│  _ownersMap : Map<id, Set<id>>            owner → 소유한 노드들          │
│  _rootIDToRendererID / _rootIDToCapabilities  루트별 메타데이터          │
│                                                                          │
│  _revision : number                   변경마다 증가 (render↔commit 감지) │
└──────────────────────────────────────────────────────────────────────────┘
                              │  변경되면
                              ▼
                    emit('mutated') / emit('roots') ...
                              │
                              ▼
                    React UI (TreeContext 등) 재렌더
```

`_idToElement`가 트리의 본체다. 트리 모양은 이 Map 안의 `Element.children`(id 배열)과 `Element.parentID`로 표현된다 — 별도의 "트리 객체"는 없다. 나머지 Map들은 이 본체 위에 얹힌 **인덱스**다. 예를 들어 `_ownersMap`은 "이 컴포넌트가 렌더한(owns) 노드들"을 전체 트리 순회 없이 찾기 위한 역인덱스다.

> Element는 **의도적으로 가변(mutable)**이다. 소스 주석대로 "트리 업데이트 때 과도한 복제를 피하려고 Element를 직접 변형한다(`Elements are mutated to avoid excessive cloning`)". `_idToElement`에서 꺼낸 Element 객체에 `.weight += ...`처럼 직접 쓴다. 반면 `_roots` 배열은 **불변으로 취급**한다(`concat`/`filter`로 새 배열 생성) — passive effect가 render와 mount 사이의 변화를 참조 동일성으로 감지하기 때문이다.

### operations 배열의 레이아웃

bridge가 던지는 `operations`는 self-describing한 숫자 배열이다. `onBridgeOperations`가 읽는 순서가 곧 포맷의 정의다.

```
operations: Array<number>
┌────┬────┬──────────┬─────────────────────────┬───────────────────────────┐
│ [0]│ [1]│   [2]    │      문자열 테이블        │      트리 연산들 (가변)    │
│rndr│root│ strTab   │  len,cp,cp.. len,cp..    │  op, args...  op, args...  │
│ ID │ ID │  Size    │  (id 1번 문자열부터)      │                            │
└────┴────┴──────────┴─────────────────────────┴───────────────────────────┘
  └ 항상 고정 ┘ └ 가변 길이, 다음 연산들이 stringID로 참조 ┘
```

- `[0]` rendererID, `[1]` rootID — 항상 첫 두 값.
- `[2]` 문자열 테이블의 길이. 그 뒤로 `(길이, 코드포인트...)` 형태의 문자열들이 이어진다.
- 그다음부터 끝까지가 **트리 연산**의 나열이다. 각 연산은 첫 숫자가 **opcode**이고, 뒤에 그 연산의 인자가 가변 개수로 붙는다.

opcode 상수는 `packages/react-devtools-shared/src/constants.js`에 있다.

```js
export const TREE_OPERATION_ADD = 1;
export const TREE_OPERATION_REMOVE = 2;
export const TREE_OPERATION_REORDER_CHILDREN = 3;
export const TREE_OPERATION_UPDATE_TREE_BASE_DURATION = 4;
export const TREE_OPERATION_UPDATE_ERRORS_OR_WARNINGS = 5;
// Removed `TREE_OPERATION_REMOVE_ROOT`
export const TREE_OPERATION_SET_SUBTREE_MODE = 7;
export const SUSPENSE_TREE_OPERATION_ADD = 8;
...
export const TREE_OPERATION_APPLIED_ACTIVITY_SLICE_CHANGE = 13;
```

숫자를 직접 쓰지 않고 backend·frontend가 같은 상수 파일을 공유한다. (6번이 비어 있는 건 과거 `REMOVE_ROOT` 연산이 제거된 흔적이다 — 번호는 재사용하지 않는다.)

---

## 동작 흐름 — operations 한 묶음이 트리가 되기까지

대표 시나리오: backend가 "루트 아래에 `App` 컴포넌트가 하나 추가됐다"는 변화를 보냈다. 그 한 묶음의 `operations` 배열이 `onBridgeOperations`를 통과하며 일어나는 일이다.

```
 bridge.emit('operations', [rndrID, rootID, strTabSize, ...strings, ...ops])
        │
        ▼
 onBridgeOperations(operations)                       (store.js)
        │
        │ 1) i=0,1 → rendererID 읽기
        │ 2) i=2   → 문자열 테이블 재조립
        │            stringTable = [null]           ← id 0 = null 문자열
        │            while (i < stringTableEnd):
        │              len = operations[i++]
        │              str = utfDecodeStringWithRanges(operations, i, i+len-1)
        │              stringTable.push(str);  i += len
        │
        ▼ 3) 트리 연산 루프  while (i < operations.length)
   ┌──────────────────────────── switch(operation) ────────────────────────────┐
   │ TREE_OPERATION_ADD     → 새 Element 만들어 _idToElement·부모.children에 등록│
   │                          _adjustParentTreeWeight(parent, +1)               │
   │ TREE_OPERATION_REMOVE  → _idToElement에서 삭제, 부모.children에서 splice    │
   │                          _adjustParentTreeWeight(parent, -weight)          │
   │ TREE_OPERATION_REORDER_CHILDREN → 부모.children 배열을 새 순서로 덮어쓰기   │
   │ TREE_OPERATION_SET_SUBTREE_MODE → StrictMode/Activity hidden·visible 반영  │
   │ TREE_OPERATION_UPDATE_ERRORS_OR_WARNINGS → _errorsAndWarnings 갱신         │
   │ SUSPENSE_TREE_OPERATION_* (8~12) → _idToSuspense·R-tree 갱신               │
   │ default → _throwAndEmitError("Unsupported Bridge operation")               │
   └────────────────────────────────────────────────────────────────────────────┘
        │   (각 case가 자기 인자 개수만큼 i를 전진시킨다)
        ▼ 4) 루프 종료 후 일괄 정리
        │   _revision++
        │   _cachedErrorAndWarningTuples = null   ← 인덱스 캐시 무효화
        │   에러/경고 카운트 재계산, 루트 capabilities 재계산
        ▼ 5) 통지
   emit('roots')  / emit('suspenseTreeMutated')  / emit('mutated', [added, removed, sliceID])
        │
        ▼
   TreeContext 등 구독자가 다시 렌더 → Elements 패널 갱신
```

흐름의 본질은 **"커서 `i`를 들고 배열을 한 번 훑으면서, opcode마다 정해진 개수의 인자를 읽어 트리를 변형한다"**는 것이다. 배열에 길이 필드가 박혀 있어(문자열 테이블 크기, REMOVE의 removeLength, REORDER의 numChildren 등) 파서는 다음 연산이 어디서 시작하는지 항상 알 수 있다.

### 1단계 — 문자열 테이블 재조립

displayName·key·nameProp 같은 문자열은 연산 안에 직접 박히지 않는다. 대신 묶음 맨 앞의 **문자열 테이블**에 한 번만 싣고, 연산은 그 테이블의 **인덱스(stringID)**만 참조한다. 같은 컴포넌트 이름이 수백 번 나와도 문자열은 한 번만 보낸다.

```js
// Reassemble the string table.
const stringTable: Array<string | null> = [
  null, // ID = 0 corresponds to the null string.
];
const stringTableSize = operations[i];
i++;
const stringTableEnd = i + stringTableSize;

while (i < stringTableEnd) {
  const nextLength = operations[i];
  i++;
  const nextString = utfDecodeStringWithRanges(
    operations,
    i,
    i + nextLength - 1,
  );
  stringTable.push(nextString);
  i += nextLength;
}
```

테이블의 0번은 항상 `null`이다 — 그래서 연산에서 stringID가 `0`이면 "이름 없음"을 뜻한다. 각 문자열은 `(길이, 코드포인트들)`로 저장돼 있어, 길이를 읽고 그만큼을 `utfDecodeStringWithRanges`로 디코딩한 뒤 커서를 전진시킨다.

### 2단계 — `TREE_OPERATION_ADD`: 노드 한 개 살려내기

비루트 노드를 추가하는 경로가 디코딩의 전형이다. 인자를 하나씩 읽으며 커서를 민다.

```js
const parentID = operations[i];
i++;
const ownerID = operations[i];
i++;
const displayNameStringID = operations[i];
const displayName = stringTable[displayNameStringID];   // ← 테이블 참조
i++;
const keyStringID = operations[i];
const key = stringTable[keyStringID];
i++;
const namePropStringID = operations[i];
const nameProp = stringTable[namePropStringID];
i++;
...
const elementDepth = parentElement.depth + 1;
...
const element: Element = {
  children: [],
  depth: elementDepth,
  displayName: displayNameWithoutHOCs,
  ...
  isCollapsed: this._collapseNodesByDefault,
  parentID,
  type,
  weight: 1,
  compiledWithForget,
};
this._idToElement.set(id, element);
addedElementIDs.push(id);
this._adjustParentTreeWeight(parentElement, 1);
```

읽은 stringID로 `stringTable`에서 실제 문자열을 꺼내고, **`depth`는 부모의 depth + 1**로, **`weight`는 1**(자기 자신만)로 시작한다. `isCollapsed`는 Store 설정(`_collapseNodesByDefault`)을 따른다. 마지막 `_adjustParentTreeWeight(parentElement, 1)`이 이 노드가 추가됐다는 사실을 조상들의 weight에 전파한다(아래 핵심 함수에서 상술).

루트 노드(`type === ElementTypeRoot`)는 경로가 다르다. parentID 대신 `profilerFlags`·StrictMode 준수 여부·owner 메타데이터 같은 **루트 capabilities**를 읽어 `_rootIDToCapabilities`에 저장하고, `depth: -1`·`weight: 0`·`isCollapsed: false`로 만든다(루트는 Elements 트리에 직접 표시되지 않으므로 depth가 -1이고, 절대 접지 않는다). 이때 `_bridgeProtocol.version`을 보고 신·구 프로토콜의 필드 차이를 흡수한다 — 같은 디코더가 여러 backend 버전을 견디는 지점이다.

### 3단계 — 일괄 정리와 통지

루프가 끝나면 묶음 단위로 후처리를 한다.

```js
this._revision++;
...
// Any time the tree changes (e.g. elements added, removed, or reordered) cached indices may be invalid.
this._cachedErrorAndWarningTuples = null;
...
this.emit('mutated', [
  addedElementIDs,
  removedElementIDs,
  nextActivitySliceID,
]);
```

`_revision`을 올려 "트리가 바뀌었다"는 사실을 버전 숫자로 남기고, 트리 모양이 바뀌었으니 인덱스 기반 캐시(`_cachedErrorAndWarningTuples`)를 버린다. 마지막 `emit('mutated', ...)`이 UI를 깨운다. 페이로드는 `[추가된 id 배열, 제거된 id→부모 Map, Activity slice id]`다 — UI의 검색·선택 로직이 "무엇이 새로 생기고 무엇이 사라졌는지"를 정확히 알아야 하기 때문이다.

---

## 핵심 함수

### `onBridgeOperations` — 디코더 본체

bridge의 `'operations'` 이벤트에 묶인 리스너이자, 이 챕터의 주인공이다. 위 흐름 전체가 이 한 메서드(약 930줄짜리 `switch`) 안에 있다. 설계상 중요한 성질 두 가지를 짚는다.

- **단일 패스·커서 전진.** 배열을 처음부터 끝까지 한 번만 훑는다. 각 `case`가 자기 인자만큼 `i`를 정확히 늘려, 다음 opcode가 올바른 위치에 놓이게 한다. 이 불변식이 깨지면(인자 개수 오산) 그 뒤 전체가 어긋나므로, 포맷은 backend 인코더와 **숫자 단위로 정확히** 합을 맞춰야 한다.
- **fail-closed.** 모르는 opcode를 만나면 조용히 넘어가지 않고 `_throwAndEmitError(new UnsupportedBridgeOperationError(...))`로 던진다. 디코딩 오류를 무음 처리하면 트리가 미묘하게 깨진 채로 진행돼 추적 불가능한 버그가 되기 때문이다.

### `utfDecodeStringWithRanges` — 코드포인트 → 문자열

문자열 테이블을 푸는 최하위 도구다. `packages/react-devtools-shared/src/utils.js`에 있다.

```js
export function utfDecodeStringWithRanges(
  array: Array<number>,
  left: number,
  right: number,
): string {
  let string = '';
  for (let i = left; i <= right; i++) {
    string += String.fromCodePoint(array[i]);
  }
  return string;
}
```

배열의 `[left, right]` 구간(양끝 포함)을 코드포인트로 보고 `String.fromCodePoint`로 이어 붙인다. 짝이 되는 인코더 `utfEncodeString`은 이모지 같은 멀티바이트 문자를 surrogate pair로 합쳐 **하나의 코드포인트 = 배열 한 칸**으로 저장한다. 그래서 디코딩은 단순 루프로 충분하다 — 길이 필드가 "코드포인트 개수"와 정확히 일치한다.

> `displayName`은 디코딩 후 한 번 더 가공된다. `parseElementDisplayNameFromBackend`(`utils.js`)가 `Forget(...)` 래퍼를 벗겨 `compiledWithForget`를 세우고, `withRouter(Connect(App))` 같은 HOC 래퍼 이름을 분해해 `hocDisplayNames` 배열로 분리한다. Store는 가공된 결과만 Element에 담는다.

### `getElementAtIndex` — weight 기반 가상 스크롤 인덱싱

Elements 패널은 수만 개 노드를 다 그리지 않고 **보이는 행만** 그린다(windowing). UI가 "스크롤상 137번째 행의 노드"를 물으면 Store가 답해야 하는데, 트리를 매번 평탄화하면 느리다. 대신 `weight`를 이용해 트리를 내려가며 찾는다.

```js
// Find the element in the tree using the weight of each node...
// Skip over the root itself, because roots aren't visible in the Elements tree.
let currentElement: Element = root;
let currentWeight = rootWeight - 1;

while (index !== currentWeight) {
  const numChildren = currentElement.children.length;
  for (let i = 0; i < numChildren; i++) {
    const childID = currentElement.children[i];
    const child = this._idToElement.get(childID);
    ...
    const childWeight = child.isCollapsed ? 1 : child.weight;

    if (index <= currentWeight + childWeight) {
      currentWeight++;
      currentElement = child;
      break;
    } else {
      currentWeight += childWeight;
    }
  }
}
return currentElement || null;
```

각 노드의 `weight`는 "자신 포함, 자기 아래에 보이는 노드 수"다. 그래서 자식의 weight를 누적하다가 목표 `index`가 어느 자식의 구간 안에 들어오면 그 자식으로 내려간다 — **펼쳐진 부분합 트리(prefix-sum tree) 탐색**이다. 핵심은 `childWeight = child.isCollapsed ? 1 : child.weight`다. 접힌 노드는 자기 자신 한 줄만 차지하므로 weight를 1로 친다. 덕분에 전체 탐색 비용은 트리 전체 크기가 아니라 **깊이(depth)에 비례**한다.

역방향도 있다. `getIndexOfElementID`는 노드에서 루트까지 거슬러 올라가며, 자기 왼쪽 형제들의 weight를 더해 "이 노드가 몇 번째 행인가"를 구한다. 둘은 windowing의 양방향 변환을 이룬다.

### `_adjustParentTreeWeight` — weight 전파

노드가 추가·삭제될 때 조상들의 weight와 전체 카운트를 한 번에 맞춘다.

```js
_adjustParentTreeWeight: (parentElement, weightDelta) => {
  let isInsideCollapsedSubTree = false;
  while (parentElement != null) {
    parentElement.weight += weightDelta;
    // Additions and deletions within a collapsed subtree should not bubble beyond the collapsed parent.
    if (parentElement.isCollapsed) {
      isInsideCollapsedSubTree = true;
      break;
    }
    parentElement = this._idToElement.get(parentElement.parentID);
  }
  // Additions and deletions within a collapsed subtree should not affect the overall number of elements.
  if (!isInsideCollapsedSubTree) {
    this._weightAcrossRoots += weightDelta;
  }
};
```

부모를 따라 위로 올라가며 `weightDelta`를 더하되, **접힌 부모를 만나면 멈춘다.** 접힌 서브트리 안의 변화는 화면에 보이지 않으므로 그 위로 weight가 "거품처럼" 올라가면 안 된다. 같은 이유로, 변화가 접힌 서브트리 안에서 일어났다면 전체 행 수(`_weightAcrossRoots` = `numElements`)도 건드리지 않는다. 이 한 함수가 **"보이는 것만 센다"**는 모델 전체를 떠받친다.

### `toggleIsCollapsed` — 펼치고 접을 때의 weight 재계산

사용자가 화살표를 눌러 노드를 펼치거나 접으면 보이는 행 수가 바뀐다. `toggleIsCollapsed`는 그 delta를 조상에 전파하고 `_weightAcrossRoots`를 다시 합산한 뒤, 트리 모양 자체는 그대로이므로 **빈 배열로** `mutated`를 쏜다.

```js
// The Tree context's search reducer expects an explicit list of ids for nodes that were added or removed.
// In this case, we can pass it empty arrays since nodes in a collapsed tree are still there (just hidden).
this.emit('mutated', [[], new Map(), null]);
```

접기/펼치기는 노드의 **추가·제거가 아니라 가시성 변경**이라는 점을 페이로드가 표현한다 — added/removed는 비어 있고, UI는 "수는 바뀌었지만 집합은 그대로"임을 안다. 펼침이 부모로 "거품처럼" 번지는 처리(`expanding a node "bubbles" up`)도 이 함수가 담당한다.

### `printStore` — 디버깅용 직렬화이자 불변식 검사기

`packages/react-devtools-shared/src/devtools/utils.js`의 `printStore`는 Store를 사람이 읽을 수 있는 들여쓰기 트리로 찍는다. `__DEBUG__`와 테스트 스냅샷에서 쓰이는데, 단순 출력기를 넘어 **불변식 검사기** 역할을 한다.

```js
for (let i = rootWeight; i < rootWeight + weight; i++) {
  const element = store.getElementAtIndex(i);
  ...
}
rootWeight += weight;
...
// Make sure the pretty-printed test align with the Store's reported number of total rows.
if (rootWeight !== store.numElements) {
  throw Error(
    `Inconsistent Store state. Individual root weights ("${rootWeight}") do not match total weight ("${store.numElements}")`,
  );
}
```

루트들의 weight 합이 `store.numElements`(= `_weightAcrossRoots`)와 어긋나면 즉시 던진다. 즉 weight 누적 회계가 한 군데라도 틀어지면 테스트가 잡아낸다. `getElementAtIndex`로 0..weight를 훑어 트리를 재구성하는 것 자체가 인덱싱 모델의 자기 검증이다.

---

## 설계 포인트 / 확장점

- **단일 진실 공급원 + push 모델.** frontend는 트리를 polling하지 않는다. backend가 변화를 operations로 push하고, Store가 그것만으로 트리를 점진 갱신한다. UI는 Store를 구독할 뿐 직접 backend를 보지 않는다. 그래서 Store는 "정답"이고, 모든 패널은 그 파생이다.

- **숫자 배열 + 문자열 테이블이라는 wire 포맷.** 객체 대신 평평한 `Array<number>`를 쓰는 이유는 직렬화·전송 비용이다. 문자열을 테이블로 한 번만 싣고 stringID로 참조해 중복을 없앤다. opcode·인자 개수·길이 필드가 self-describing해 단일 패스로 파싱된다. 대가는 인코더·디코더가 **숫자 단위로 합을 맞춰야 하는** 강한 결합이다 — 그래서 opcode와 ElementType 상수는 backend·frontend 공용 파일(`constants.js`·`frontend/types.js`)에 두고 "번호를 재사용·재정렬하지 말라"는 경고가 붙어 있다.

- **weight = "보이는 행 수"라는 회계.** `weight`와 `_weightAcrossRoots`는 가상 스크롤을 위한 누적 합 인덱스다. 접힘(`isCollapsed`)은 효과 weight를 1로 만들고, 변화는 접힌 경계에서 전파가 멈춘다. 모든 weight 변경 경로(`ADD`·`REMOVE`·`toggleIsCollapsed`·Activity 접기)가 이 규칙을 공유하며, `printStore`가 합계 일치를 강제한다.

- **가변 Element vs 불변 roots.** 성능을 위해 Element 객체는 제자리에서 변형하지만, `_roots` 배열만은 새 배열로 교체한다. render와 commit 사이의 변화를 React passive effect가 참조 비교로 감지해야 하기 때문이다. 두 전략이 한 Store 안에 공존하는 의도된 비대칭이다.

- **fail-loud 에러 모델.** `_throwAndEmitError`는 던지기 **전에** `emit('error')`를 한다. 주석대로 Store가 조용히 던지면 그로 인한 하류 에러만 보고돼 진짜 원인이 가려지기 때문이다([facebook/react#21402](https://github.com/facebook/react/issues/21402)). ErrorBoundary가 원래 에러를 볼 수 있게 이벤트를 먼저 쏜다.

- **별도 트리들.** 이 챕터는 **Element 트리**(`_idToElement`)에 집중했다. Store는 같은 operations 묶음에서 **Suspense 트리**(`_idToSuspense` + R-tree로 rect 겹침 질의)와 **Activity slice**(`TREE_OPERATION_APPLIED_ACTIVITY_SLICE_CHANGE`로 트리 일부만 포커스) 모델도 함께 갱신한다. 이들은 Suspense 타임라인·Activity 패널을 다루는 별도 챕터의 영역이므로 여기서는 디코딩 루프 안에 같은 패턴으로 들어 있다는 점만 짚는다.

- **모듈 진입점은 얇다.** `packages/react-devtools-shared/src/devtools/index.js`의 `initDevTools`는 shell이 준 bridge를 연결하는 스텁(`TODO ...`)일 뿐이다. 실제 Store 구성·UI 마운트는 각 shell(브라우저 확장·standalone·inline)이 자기 진입점에서 한다 — `react-devtools-shared`는 그 공용 부품(Store·bridge·UI)을 제공하는 라이브러리다.

---

## 정리

`Store`는 backend가 push한 `operations` 숫자 배열을 frontend의 컴포넌트 트리로 되살리는 **단일 진실 공급원**이다. `onBridgeOperations`가 배열을 단일 패스로 훑으며, 먼저 문자열 테이블을 재조립하고(`utfDecodeStringWithRanges`), 이어 opcode마다 `_idToElement` Map과 부모의 `children` id 배열을 변형해 트리를 갱신한다. 모든 노드에는 "자기 아래 보이는 행 수"인 `weight`가 매겨지고(`_adjustParentTreeWeight`로 전파, 접힌 경계에서 차단), 그 누적 합 덕분에 `getElementAtIndex`가 N번째 보이는 행을 깊이에 비례하는 비용으로 찾아 가상 스크롤을 가능케 한다. 트리가 바뀌면 `_revision`을 올리고 `EventEmitter`로 `mutated`·`roots` 등을 쏘아 React UI를 다시 그린다. 숫자 배열 wire 포맷, weight 회계, push 기반 이벤트 통지 — 이 세 축이 DevTools가 거대한 트리를 끊김 없이 보여 주는 토대다.

> 이 챕터는 Element 트리 디코딩과 인덱싱에 집중했다. 이 배열을 **만드는** backend 인코더, 그것을 **나르는** bridge, 그리고 디코딩 결과를 **그리는** `TreeContext`/Elements 패널은 모듈 [README](./README.md)의 다른 챕터에서 다룬다.
