# 02. 스택 트레이스로 커스텀 Hook 중첩 트리 복원하기

> React 19.3.0 (main 브랜치) 기준 · 다루는 소스: `packages/react-debug-tools/src/ReactDebugHooks.js`

## 무엇을 / 왜

[01장](./01-가짜-Dispatcher로-Hook-읽기.md)에서 본 것은 절반이다. 가짜 `Dispatcher`를 꽂고 컴포넌트 함수를 한 번 호출하면, 컴포넌트가 부른 모든 Hook이 `hookLog`라는 **평평한 배열** 하나에 차곡차곡 쌓인다. 각 항목에는 그 Hook의 종류(`primitive`), 읽어낸 값(`value`), 그리고 결정적으로 `new Error()`로 그 자리에서 캡처해 둔 **호출 스택**(`stackError`)이 들어 있다.

그런데 DevTools가 화면에 그리고 싶은 것은 평평한 목록이 아니다. 개발자가 쓴 코드는 이렇게 생겼다.

```js
function useFancyState(v) {       // 커스텀 Hook
  const [s] = React.useState(v);  // primitive Hook
  React.useDebugValue('label');   // primitive Hook
  return s;
}
function MyComponent() {
  useFancyState('hi');            // 커스텀 Hook 호출
}
```

DevTools는 `State`를 그냥 나열하는 게 아니라 **"`useFancyState` 안에서 `useState`가 불렸다"**는 중첩 구조로 보여줘야 한다. 문제는, `hookLog`에는 primitive Hook(`State`, `Effect` 등)만 들어 있다는 것이다. **커스텀 Hook은 자기 자신을 로그에 남기지 않는다.** `useFancyState`라는 이름과 그 안에 무엇이 들어 있는지는 오직 `useState`가 호출되던 순간 캡처된 **스택 트레이스 안에만** 흔적이 남아 있다.

이 챕터는 그 후처리 절반을 다룬다. 즉, **평평한 `hookLog`를 각 항목의 스택을 비교·절단해서 DevTools가 쓰는 중첩 `HooksTree`로 복원**하는 과정이다. 핵심은 `buildTree`이고, 그것을 떠받치는 보조 함수들 — primitive 프레임 기준선을 만드는 `getPrimitiveStackCache`, 스택에서 커스텀 Hook 구간만 잘라내는 `parseTrimmedStack`(과 그 안의 `findCommonAncestorIndex`·`findPrimitiveIndex`), 이름을 다듬는 `parseHookName`, 그리고 `useDebugValue` 라벨을 부모로 끌어올리는 `processDebugValues`까지를 따라간다.

## 핵심 타입 / 모듈

먼저 출력 계약을 본다. `buildTree`가 만들어 내는 것은 `HooksNode`의 배열인 `HooksTree`다.

```js
export type HookSource = {
  lineNumber: number | null,
  columnNumber: number | null,
  fileName: string | null,
  functionName: string | null,
};

export type HooksNode = {
  id: number | null,
  isStateEditable: boolean,
  name: string,
  value: mixed,
  subHooks: Array<HooksNode>,
  debugInfo: null | ReactDebugInfo,
  hookSource: null | HookSource,
};
export type HooksTree = Array<HooksNode>;
```

- `name` — 노드 이름. primitive면 `'State'`·`'Effect'` 같은 종류, 커스텀 Hook이면 `'FancyState'`처럼 `use` 접두어를 뗀 이름.
- `subHooks` — 자식 노드. **커스텀 Hook 노드만** 자식을 가진다(그 안에서 불린 Hook들). primitive 노드는 항상 빈 배열.
- `value` — primitive면 읽어낸 상태값, 커스텀 Hook이면 보통 `undefined`(단 `useDebugValue` 라벨이 끌어올려지면 그 값으로 채워진다).
- `id` — State/Reducer 등 stateful primitive에만 0,1,2… 부여. 커스텀 Hook과 비-stateful primitive(Context, DebugValue 등)는 `null`.
- `isStateEditable` — `State`·`Reducer`만 `true`. DevTools에서 값을 직접 편집할 수 있는지.
- `hookSource` — 이 Hook이 호출된 소스 위치(파일·줄·열·함수명). 스택 프레임에서 뽑아 채운다.

입력과 출력의 관계는 이렇다.

```
입력: hookLog (평평)                         출력: HooksTree (중첩)
┌───────────────────────────────┐
│ {primitive:'State',  stack:S0} │           [ Bar ──────────────┐
│ {primitive:'Effect', stack:S1} │             ├─ Custom ────┐   │
│ {primitive:'LayoutEffect',S2}  │   buildTree │   ├─ Reducer │   │
│ {primitive:'LayoutEffect',S3}  │  ─────────▶ │   └─ Effect  │   │
│ {primitive:'Reducer', stack:S4}│             └─ LayoutEffect│   │
│           ...                  │             Baz ───────────┘   │
└───────────────────────────────┘             ... ]
  각 항목은 자기 호출 스택을           스택을 서로 비교해
  통째로 들고 있다                     중첩 구조를 재구성
```

이 변환을 가능케 하는 단 하나의 단서가 각 항목의 `stackError`다. `useState`가 `useFancyState` 안에서 불렸다면, 그 스택에는 `... → useFancyState → useState → (dispatcher)` 프레임이 들어 있다. 거꾸로 같은 `useFancyState`에서 불린 두 Hook은 스택의 윗부분(루트 쪽)을 **공유**한다. `buildTree`는 이 공유 여부를 비교해서 트리를 쌓는다.

## 동작 흐름 — `buildTree`가 트리를 쌓는 길

```
inspectHooksImpl (01장)
   │  ancestorStackError = new Error()   ← "루트" 기준 스택 캡처
   │  renderFunction(props)              ← hookLog 채워짐
   ▼
buildTree(rootStack, readHookLog)
   │
   │  for each hook in readHookLog:
   │     │
   │     ├─ parseTrimmedStack(rootStack, hook)
   │     │     ├─ ErrorStackParser.parse(hook.stackError)  → hookStack
   │     │     ├─ findCommonAncestorIndex(rootStack, hookStack)  → rootIndex
   │     │     │      "이 Hook 스택과 컴포넌트 루트 스택이 만나는 지점"
   │     │     ├─ findPrimitiveIndex(hookStack, hook)      → primitiveIndex
   │     │     │      "dispatcher 래퍼 프레임이 끝나는 지점"
   │     │     └─ return [primitiveFrame, stack]
   │     │            stack = hookStack[primitiveIndex .. rootIndex-1]
   │     │                  = 커스텀 Hook 구간만 남긴 조각
   │     │
   │     ├─ if (stack !== null):  ← 커스텀 Hook 안에서 불린 경우
   │     │     ├─ prevStack과 commonSteps 만큼 공통 → 그만큼 트리 유지
   │     │     ├─ 안 맞는 만큼 stackOfChildren.pop()으로 레벨 되돌리기
   │     │     └─ 남은 프레임을 새 커스텀 Hook 노드로 push
   │     │           name = parseHookName(stack[j-1].functionName)
   │     │
   │     └─ primitive 노드 생성 → levelChildren.push
   │           name = displayName || primitive
   │           id / isStateEditable / value / hookSource 채움
   │
   ▼
processDebugValues(rootChildren, null)
   │  DebugValue 노드를 트리에서 떼어내
   │  부모 커스텀 Hook의 value로 끌어올림
   ▼
return rootChildren   (= HooksTree)
```

핵심 아이디어는 두 단계다. **(1) 각 Hook마다 스택에서 "커스텀 Hook 구간"만 오려낸다**(`parseTrimmedStack`). **(2) 직전 Hook의 구간과 이번 Hook의 구간이 어디까지 공통인지 비교해서**, 공통 부분은 같은 부모 아래 두고 갈라지는 지점부터 새 노드를 만든다(`buildTree`의 본 루프).

구체적인 예로, 01장 테스트의 다음 컴포넌트를 보자(`__tests__/ReactHooksInspection-test.js`).

```js
function useCustom(value) {
  const [state] = React.useReducer((s, a) => s, value);
  React.useEffect(effect);
  return state;
}
function useBar(value) {
  const result = useCustom(value);
  React.useLayoutEffect(effect);
  return result;
}
function Foo(props) {
  const value1 = useBar('hello');
  const value2 = useBaz('world');
  ...
}
```

`Foo`가 부르는 Hook을 평평하게 보면 `Reducer, Effect, LayoutEffect`(useBar 쪽) 순서다. `buildTree`가 만들어 내는 트리는 이렇다.

```
Bar                          ← useBar (커스텀)
├─ Custom                    ← useCustom (커스텀)
│  ├─ Reducer   id:0  "hello"   ← useReducer (primitive, stateful)
│  └─ Effect    id:1            ← useEffect  (primitive)
└─ LayoutEffect id:2            ← useLayoutEffect (useBar 직속)
```

`Reducer`와 `Effect`는 둘 다 `Foo → useBar → useCustom → ...` 스택을 공유하므로 같은 `Custom` 노드 아래로 묶인다. 그런데 다음 `LayoutEffect`는 `useCustom`을 거치지 않고 `Foo → useBar → ...`에서 바로 불렸다 — 스택이 `useBar`까지만 공통이고 `useCustom`에서 갈라진다. `buildTree`는 이 차이를 감지해 `Custom` 레벨을 빠져나와 `Bar` 바로 아래에 `LayoutEffect`를 둔다. 이것이 "공통 스택 비교로 트리를 쌓는다"의 실체다.

## 핵심 함수

### `getPrimitiveStackCache` — primitive 프레임 기준선 만들기

스택에서 커스텀 Hook 구간을 오려내려면, 먼저 **"primitive Hook 하나를 부르면 스택 맨 위에 어떤 프레임이 붙는가"**를 알아야 한다. `useState`를 부르면 `useState → (dispatcher의 useState) → new Error()`처럼 React 자체가 추가하는 프레임이 항상 몇 개 얹힌다. 이 프레임들은 사용자 코드가 아니므로 트리에서 잘라내야 한다.

`getPrimitiveStackCache`는 이 "잘라낼 기준선"을 한 번 만들어 캐싱한다.

```js
function getPrimitiveStackCache(): Map<string, Array<any>> {
  // This initializes a cache of all primitive hooks so that the top
  // most stack frames added by calling the primitive hook can be removed.
  if (primitiveStackCache === null) {
    const cache = new Map<string, Array<any>>();
    let readHookLog;
    try {
      // Use all hooks here to add them to the hook log.
      Dispatcher.useContext({_currentValue: null} as any);
      Dispatcher.useState(null);
      Dispatcher.useReducer((s: mixed, a: mixed) => s, null);
      Dispatcher.useRef(null);
      ...
    } finally {
      readHookLog = hookLog;
      hookLog = [];
    }
    for (let i = 0; i < readHookLog.length; i++) {
      const hook = readHookLog[i];
      cache.set(hook.primitive, ErrorStackParser.parse(hook.stackError));
    }
    primitiveStackCache = cache;
  }
  return primitiveStackCache;
}
```

동작은 직관적이다. **존재하는 모든 primitive Hook을 가짜 `Dispatcher`로 직접 한 번씩 호출**한다. 이 호출들도 01장과 똑같이 `hookLog`에 항목을 쌓는데, 여기서는 어떤 사용자 커스텀 Hook도 거치지 않고 `getPrimitiveStackCache` 안에서 곧장 불렀다는 점이 다르다. 따라서 캡처된 스택은 **순수하게 "primitive Hook + React 래퍼 프레임"만** 담고 있다. 이걸 `primitive` 이름(`'State'`, `'Reducer'` …)을 키로 `Map`에 저장한다. 나중에 실제 Hook의 스택과 이 기준선을 위에서부터 한 프레임씩 비교하다가 **달라지는 지점**이 바로 "여기부터 사용자 코드"라는 신호가 된다.

`try/finally`로 `hookLog`를 비워 두는 것에 주목하자 — 이 워밍업이 실제 검사 대상의 로그를 오염시키면 안 된다. (그래서 `inspectHooksOfFiberImpl`은 본 검사 전에 `getPrimitiveStackCache()`를 미리 한 번 불러 "current hook을 소비하지 않도록" 캐시를 데워 둔다.)

### `findCommonAncestorIndex` / `findSharedIndex` — 루트와 만나는 지점

파일 상단의 긴 주석이 이 함수들의 존재 이유를 못 박는다.

```js
// Don't assume
//
// We can't assume that stack frames are nth steps away from anything.
// E.g. we can't assume that the root call shares all frames with the stack
// of a hook call. ...
// We also can't assume that the last frame of the root call is the same
// frame as the last frame of the hook call because long stack traces can be
// truncated to a stack trace limit.
```

즉 "Hook 스택의 N번째가 루트다"라고 **위치를 가정할 수 없다.** 폴리필이 `new Error`를 한 겹 감싸면 프레임이 하나 더 끼고, 스택 길이 제한으로 꼬리가 잘릴 수도 있다. 그래서 위치가 아니라 **내용(`source`)으로 매칭**한다.

```js
function findSharedIndex(hookStack, rootStack, rootIndex) {
  const source = rootStack[rootIndex].source;
  hookSearch: for (let i = 0; i < hookStack.length; i++) {
    if (hookStack[i].source === source) {
      // This looks like a match. Validate that the rest of both stack match up.
      for (let a = rootIndex + 1, b = i + 1;
           a < rootStack.length && b < hookStack.length; a++, b++) {
        if (hookStack[b].source !== rootStack[a].source) {
          continue hookSearch;   // 뒤가 안 맞으면 다른 후보로
        }
      }
      return i;
    }
  }
  return -1;
}
```

`rootStack`의 어떤 프레임(`source`)이 `hookStack` 어디에 나타나는지 찾되, **그 아래 프레임들까지 줄줄이 일치하는지 검증**한다(라벨 `hookSearch`로 불일치 시 다음 후보로 점프). 한 프레임의 우연한 일치를 배제하려는 것이다.

`findCommonAncestorIndex`는 이 탐색에 휴리스틱을 얹는다.

```js
function findCommonAncestorIndex(rootStack, hookStack) {
  let rootIndex = findSharedIndex(hookStack, rootStack, mostLikelyAncestorIndex);
  if (rootIndex !== -1) {
    return rootIndex;
  }
  for (let i = 0; i < rootStack.length && i < 5; i++) {
    rootIndex = findSharedIndex(hookStack, rootStack, i);
    if (rootIndex !== -1) {
      mostLikelyAncestorIndex = i;
      return rootIndex;
    }
  }
  return -1;
}
```

먼저 `mostLikelyAncestorIndex`(지난번에 맞았던 `rootStack` 인덱스)로 시도한다. 한 컴포넌트의 Hook들은 보통 같은 깊이에서 루트와 만나므로, 이 기억이 대부분 적중해 비용을 아낀다. 빗나가면 `rootStack` 앞쪽 **최대 5프레임**까지만 훑는다("5프레임 넘게 뒤져야 하면 뭔가 잘못된 것"이라는 주석의 휴리스틱). 반환값 `rootIndex`는 hookStack 안에서 "여기 위는 컴포넌트 공통 구간(커스텀 Hook이 아님)"이라는 위쪽 경계다.

### `findPrimitiveIndex` — dispatcher 래퍼 프레임 걷어내기

아래쪽 경계는 `findPrimitiveIndex`가 정한다. 기준선 캐시와 실제 스택을 위에서부터 비교한다.

```js
function findPrimitiveIndex(hookStack, hook) {
  const stackCache = getPrimitiveStackCache();
  const primitiveStack = stackCache.get(hook.primitive);
  if (primitiveStack === undefined) return -1;
  for (let i = 0; i < primitiveStack.length && i < hookStack.length; i++) {
    if (primitiveStack[i].source !== hookStack[i].source) {
      // 다음 두 프레임이 `useX` 래퍼면 건너뛴다
      if (i < hookStack.length - 1 &&
          isReactWrapper(hookStack[i].functionName, hook.dispatcherHookName)) {
        i++;
      }
      if (i < hookStack.length - 1 &&
          isReactWrapper(hookStack[i].functionName, hook.dispatcherHookName)) {
        i++;
      }
      return i;
    }
  }
  return -1;
}
```

기준선(`primitiveStack`)과 실제 스택(`hookStack`)을 맨 위부터 나란히 비교하다가 `source`가 **처음 달라지는 i**가 "여기부터는 사용자/래퍼 코드"라는 분기점이다. 그런데 React 패키지가 dispatcher 둘레에 `useState` 같은 얇은 래퍼를 한두 겹 두르는 경우가 있어, 그 다음 프레임의 함수명이 `useX` 꼴이면(`isReactWrapper`) 최대 두 번까지 더 건너뛴다. 그렇게 보정한 `i`가 `primitiveIndex` — **커스텀 Hook 구간의 아래쪽 경계**다.

### `parseTrimmedStack` — 커스텀 Hook 구간만 오려내기

두 경계를 합쳐 실제로 자르는 함수다.

```js
function parseTrimmedStack(rootStack, hook) {
  // Get the stack trace between the primitive hook function and
  // the root function call. I.e. the stack frames of custom hooks.
  const hookStack = ErrorStackParser.parse(hook.stackError);
  const rootIndex = findCommonAncestorIndex(rootStack, hookStack);
  const primitiveIndex = findPrimitiveIndex(hookStack, hook);
  if (rootIndex === -1 || primitiveIndex === -1 || rootIndex - primitiveIndex < 2) {
    if (primitiveIndex === -1) {
      return [null, null];                       // 완전 실패 — 포기
    } else {
      return [hookStack[primitiveIndex - 1], null];  // 커스텀 Hook 없음
    }
  }
  return [
    hookStack[primitiveIndex - 1],
    hookStack.slice(primitiveIndex, rootIndex - 1),
  ];
}
```

반환은 `[primitiveFrame, stack]` 두 값이다.

- `primitiveFrame` = `hookStack[primitiveIndex - 1]` — primitive Hook **자신**의 프레임. 여기서 함수명을 뽑으면 `displayName`이 없는 Hook의 이름을 추정할 수 있다.
- `stack` = `hookStack[primitiveIndex .. rootIndex-1]` — **primitive와 루트 사이의 프레임들 = 커스텀 Hook 체인**.

경계 사이 간격이 2 미만(`rootIndex - primitiveIndex < 2`)이면 그 사이에 커스텀 Hook이 없다는 뜻이라 `stack`을 `null`로 둔다. 이 경우 그 Hook은 컴포넌트가 직접 부른 primitive이고, 트리 루트에 바로 놓인다. `primitiveIndex`조차 못 찾으면(`-1`) 그 Hook은 통째로 포기한다.

### `buildTree` — 공통 스택 비교로 트리 쌓기

이제 본 루프다. 직전 Hook의 `stack`(`prevStack`)과 이번 `stack`을 **뒤(루트 쪽)부터** 비교해 공통 깊이를 잰다.

```js
let commonSteps = 0;
if (prevStack !== null) {
  while (commonSteps < stack.length && commonSteps < prevStack.length) {
    const stackSource = stack[stack.length - commonSteps - 1].source;
    const prevSource = prevStack[prevStack.length - commonSteps - 1].source;
    if (stackSource !== prevSource) break;
    commonSteps++;
  }
  // Pop back the stack as many steps as were not common.
  for (let j = prevStack.length - 1; j > commonSteps; j--) {
    levelChildren = stackOfChildren.pop();
  }
}
// The remaining part of the new stack are custom hooks. Push them to the tree.
for (let j = stack.length - commonSteps - 1; j >= 1; j--) {
  const children: Array<HooksNode> = [];
  const stackFrame = stack[j];
  const levelChild: HooksNode = {
    id: null,
    isStateEditable: false,
    name: parseHookName(stack[j - 1].functionName),
    value: undefined,
    subHooks: children,
    debugInfo: null,
    hookSource: { lineNumber: ..., columnNumber: ..., functionName: ..., fileName: ... },
  };
  levelChildren.push(levelChild);
  stackOfChildren.push(levelChildren);
  levelChildren = children;
}
prevStack = stack;
```

세 동작이 맞물린다.

1. **공통 깊이 측정** — `prevStack`과 `stack`을 꼬리에서부터 맞춰 보며 `commonSteps`를 센다. 이 깊이까지는 이전 Hook과 같은 커스텀 Hook 안에 있다는 뜻.
2. **레벨 되돌리기** — 공통이 아닌 만큼 `stackOfChildren.pop()`으로 `levelChildren`(현재 자식을 꽂을 위치)을 상위로 끌어올린다. 위 `useBar` 예에서 `Effect` 다음 `LayoutEffect`가 올 때, `useCustom` 레벨을 빠져나오는 게 이 단계다.
3. **새 커스텀 Hook 노드 push** — 공통을 뺀 나머지 프레임들이 새로 진입한 커스텀 Hook들이다. 각 프레임마다 `subHooks: children`을 가진 노드를 만들어 현재 레벨에 넣고, `levelChildren`을 그 자식 배열로 내려보낸다.

이름은 `parseHookName(stack[j - 1].functionName)`로 정한다. 주석이 짚듯 **인덱스 `j-1`에 이름이, `j`에 소스 위치가 있다** — `useCustom`이라는 함수명은 그것을 호출한 한 프레임 위에 나타나기 때문이다.

커스텀 Hook 노드들을 쌓은 뒤, 마지막으로 이번 항목의 **primitive 노드 자체**를 현재 `levelChildren`에 넣는다.

```js
const id =
  primitive === 'Context' || primitive === 'Context (use)' ||
  primitive === 'DebugValue' || primitive === 'Promise' ||
  primitive === 'Unresolved' || primitive === 'HostTransitionStatus'
    ? null
    : nativeHookID++;
const isStateEditable = primitive === 'Reducer' || primitive === 'State';
const name = displayName || primitive;
const levelChild: HooksNode = { id, isStateEditable, name, value: hook.value, subHooks: [], ... };
```

stateful primitive에는 `nativeHookID++`로 순번을 매기고, 값이 없는 Context·DebugValue 류는 `id: null`. `State`/`Reducer`만 편집 가능 표시를 단다. `name`은 `displayName`(예: Context의 표시 이름)이 있으면 그것, 없으면 `primitive` 종류명이다. `hookSource`는 `stack[0]`(있다면)에서 채워 "이 Hook이 호출된 줄"을 가리킨다.

### `parseHookName` — 함수명을 Hook 이름으로

스택 프레임의 함수명은 `Object.useFormStatus`, `useCustom`, `unstable_useFoo` 등 지저분하다. `parseHookName`이 이를 표시용 이름으로 정규화한다.

```js
function parseHookName(functionName) {
  if (!functionName) return '';
  let startIndex = functionName.lastIndexOf('[as ');
  if (startIndex !== -1) {
    // "Object.useHostTransitionStatus [as useFormStatus]" -> "useFormStatus"
    return parseHookName(functionName.slice(startIndex + '[as '.length, -1));
  }
  startIndex = functionName.lastIndexOf('.');     // "Object.useX" -> "useX"
  startIndex = startIndex === -1 ? 0 : startIndex + 1;
  if (functionName.slice(startIndex).startsWith('unstable_')) startIndex += 'unstable_'.length;
  if (functionName.slice(startIndex).startsWith('experimental_')) startIndex += 'experimental_'.length;
  if (functionName.slice(startIndex, startIndex + 3) === 'use') {
    if (functionName.length - startIndex === 3) return 'Use';   // 정확히 "use"
    startIndex += 3;
  }
  return functionName.slice(startIndex);
}
```

처리 순서: ① `[as ...]` 별칭이 있으면 그쪽 이름을 쓴다(소스맵이 `Object.useHostTransitionStatus [as useFormStatus]`처럼 만들어 내는 경우). ② `Object.` 같은 객체 접두 제거. ③ `unstable_`·`experimental_` 접두 제거. ④ `use` 접두 제거하되, 이름이 정확히 `use`면 `'Use'`로(즉 `use()` Hook). 그래서 `useCustom → 'Custom'`, `useBar → 'Bar'`가 된다.

### `processDebugValues` — useDebugValue 라벨을 부모로 끌어올리기

`useDebugValue`는 특별하다. 위 흐름을 그대로 타면 `DebugValue`라는 **별도 자식 노드**가 트리에 생긴다. 하지만 그 값은 다른 Hook들과 나란히 보여줄 게 아니라, **그것을 호출한 커스텀 Hook의 라벨**이어야 한다(`useFancyState`가 `'label'`이라고 자기 이름표를 다는 용도). `processDebugValues`가 트리를 다 만든 뒤(`buildTree` 끝에서 `processDebugValues(rootChildren, null)` 호출) 이 정리를 한다.

```js
function processDebugValues(hooksTree, parentHooksNode) {
  const debugValueHooksNodes: Array<HooksNode> = [];
  for (let i = 0; i < hooksTree.length; i++) {
    const hooksNode = hooksTree[i];
    if (hooksNode.name === 'DebugValue' && hooksNode.subHooks.length === 0) {
      hooksTree.splice(i, 1);            // 트리에서 떼어내고
      i--;
      debugValueHooksNodes.push(hooksNode);
    } else {
      processDebugValues(hooksNode.subHooks, hooksNode);   // 깊이 우선 재귀
    }
  }
  // Bubble debug value labels to their custom hook owner.
  if (parentHooksNode !== null) {
    if (debugValueHooksNodes.length === 1) {
      parentHooksNode.value = debugValueHooksNodes[0].value;
    } else if (debugValueHooksNodes.length > 1) {
      parentHooksNode.value = debugValueHooksNodes.map(({value}) => value);
    }
  }
}
```

각 레벨에서 잎(`subHooks.length === 0`)인 `DebugValue` 노드를 `splice`로 떼어 모은다. 그리고 재귀가 끝나면 그 레벨의 **부모**(`parentHooksNode`)의 `value`에 라벨을 채운다 — 하나면 그 값, 여러 개면 배열로. `parentHooksNode`가 `null`인 경우(컴포넌트가 커스텀 Hook 밖에서 `useDebugValue`를 부른 경우)는 끌어올릴 부모가 없으니 그냥 무시한다. 그래서 통합 테스트의 `useLabeledValue`는 자식 `State` 옆에 `DebugValue` 노드가 따로 뜨지 않고, 부모 `LabeledValue` 노드의 `value`가 `"custom label a"`로 채워진다(`__tests__/ReactHooksInspectionIntegration-test.js`).

## 설계 포인트 / 확장점

- **위치 가정 금지, 내용 매칭.** 이 후처리의 모든 까다로움은 "스택 프레임의 절대 위치를 믿을 수 없다"는 전제에서 나온다(`findSharedIndex`는 `source` 일치 + 뒤따르는 프레임 연쇄 검증, `findCommonAncestorIndex`는 최대 5프레임 제한, `findPrimitiveIndex`는 래퍼 두 겹 보정). 폴리필·소스맵·스택 길이 제한 같은 현실의 변형에 견디기 위한 방어다.
- **두 경계로 한 구간을 자른다.** `parseTrimmedStack`은 위(`findCommonAncestorIndex`=루트 경계)와 아래(`findPrimitiveIndex`=primitive 경계)를 각각 따로 찾아 그 사이만 커스텀 Hook으로 본다. 한쪽만으로는 폴리필·래퍼 프레임에 휘둘린다.
- **기준선 캐시는 한 번만, 그리고 격리되어야 한다.** `getPrimitiveStackCache`는 `primitiveStackCache`에 메모이즈되고, 워밍업이 실제 `hookLog`·`currentHook`을 오염시키지 않도록 `try/finally`와 사전 호출로 격리된다.
- **`mostLikelyAncestorIndex`는 모듈 전역 휴리스틱 상태.** 한 트리 안의 Hook들이 대체로 같은 깊이에서 루트와 만난다는 경험칙을 캐싱한다. 정확성에는 영향이 없고(틀리면 5프레임 스캔으로 폴백) 속도만 돕는다.
- **이름의 출처는 두 갈래.** 커스텀 Hook 이름은 스택 프레임 함수명(`parseHookName`)에서, primitive 이름은 `displayName`(있으면) 또는 `primitive` 종류명에서 온다. 소스맵이 없던 옛 React를 위해 `parseHookName(hook.dispatcherHookName)` 폴백도 남아 있다.
- **이 모듈은 후처리만 한다.** 가짜 Dispatcher를 꽂아 `hookLog`를 모으는 절반과 진입점(`inspectHooks`·`inspectHooksOfFiber`), `currentHook`/`currentFiber` 상태 관리는 [01장](./01-가짜-Dispatcher로-Hook-읽기.md)에서 다룬다. 여기서는 그 결과물인 평평한 로그와 루트 스택만 입력으로 받는다.

## 정리

`buildTree`는 평평한 `hookLog`를 DevTools용 중첩 `HooksTree`로 복원한다. 각 항목이 들고 있던 `stackError`가 유일한 단서다. `getPrimitiveStackCache`가 "primitive Hook + React 래퍼"의 기준선을 미리 만들어 두면, `parseTrimmedStack`이 `findCommonAncestorIndex`(루트 경계)와 `findPrimitiveIndex`(primitive 경계)로 각 Hook 스택에서 **커스텀 Hook 체인만** 오려낸다. 본 루프는 직전 항목의 체인과 이번 체인의 공통 깊이를 꼬리부터 재서, 공통은 같은 부모 아래 두고 갈라지는 지점부터 새 노드를 쌓는다 — 이름은 `parseHookName`이, 소스 위치는 스택 프레임이 채운다. 마지막으로 `processDebugValues`가 `useDebugValue` 노드를 떼어 부모 커스텀 Hook의 라벨로 끌어올린다. 그 결과가 `HooksNode`/`HooksTree` 계약을 만족하는, 사람이 작성한 코드 구조를 그대로 비추는 트리다.
