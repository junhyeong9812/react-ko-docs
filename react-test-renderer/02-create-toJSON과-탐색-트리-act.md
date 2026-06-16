# 02. create·toJSON·toTree와 ReactTestInstance 탐색, act 통합

> React 19.3.0 (main 브랜치) 기준 · `react-test-renderer@19.3.0`
> 대상 소스: `packages/react-test-renderer/src/ReactTestRenderer.js`

## 무엇을 / 왜

[01장](README.md)에서 봤듯이 `react-test-renderer`는 DOM 없이 React 트리를 "JS 객체 트리"로 렌더하는 테스트용 렌더러다. 호스트 환경(DOM 대신 평범한 객체)을 정의하는 쪽은 `ReactFiberConfigTestHost.js`이고, 이 챕터가 다루는 `ReactTestRenderer.js`는 그 위에 얹힌 **공개 API 진입점**이다. 사용자는 보통 이렇게 쓴다.

```js
import {create, act} from 'react-test-renderer';

let renderer;
act(() => {
  renderer = create(<App />);
});
expect(renderer.toJSON()).toMatchSnapshot();   // 스냅샷
const button = renderer.root.findByType(Button); // 트리 탐색
```

이 한 줄짜리 사용법 뒤에서 실제로 무슨 일이 일어나는가가 이 챕터의 주제다. 네 가지 질문에 답한다.

1. `create`는 어떻게 Container를 만들고 reconciler에 연결하는가? (`createContainer`/`updateContainer`)
2. 렌더 결과인 호스트 객체 트리를 어떻게 직렬화하는가? (`toJSON` vs `toTree` — 두 가지 직렬화)
3. `renderer.root`로 시작하는 탐색 트리(`ReactTestInstance`, `find*`)는 무엇을 감싸고 어떻게 캐싱되는가?
4. `scheduler/unstable_mock` 기반 결정론적 시간과 재노출된 `act`/deprecation 경고는 어떤 역할인가?

## 핵심 모듈 / 타입

이 파일은 크게 네 덩어리로 나뉜다. 각각이 위 네 질문에 대응한다.

```
┌──────────────────────────────────────────────────────────────────────┐
│  ReactTestRenderer.js                                                  │
│                                                                        │
│  ① 진입점        create(element, options)                              │
│                    → Container 생성 → createContainer/updateContainer  │
│                    → entry 객체(toJSON/toTree/update/unmount/...) 반환  │
│                                                                        │
│  ② 직렬화        toJSON(inst)   호스트 객체(Instance/TextInstance) →   │
│                                  ReactTestRendererJSON (스냅샷용)       │
│                  toTree(fiber)  Fiber 트리 → nodeType 구분 트리         │
│                                  (component/host, 컴포넌트도 포함)      │
│                                                                        │
│  ③ 탐색 래퍼     ReactTestInstance   Fiber 하나를 감싸는 핸들          │
│                    .props/.parent/.children/.instance                  │
│                    .find*/.findAll*  (predicate·type·props 탐색)       │
│                  wrapFiber(fiber)    WeakMap 캐시로 래퍼 1:1 보장       │
│                  getChildren(fiber)  Fiber → 자식 ReactTestInstance[]  │
│                                                                        │
│  ④ 시간·재노출   import Scheduler from 'scheduler/unstable_mock'       │
│                  act = React.act  (deprecation 경고와 함께 재export)   │
└──────────────────────────────────────────────────────────────────────┘
```

여기서 **두 종류의 트리가 등장한다는 점**이 가장 헷갈리는 부분이다. 정리하면:

```
                    React 엘리먼트 (<App/>)
                            │ updateContainer → reconciler가 렌더/커밋
            ┌───────────────┴───────────────┐
            ▼                                ▼
   Fiber 트리 (root.current ...)     호스트 객체 트리 (container.children)
   "내부 작업 단위"                   "TestHost가 만든 평범한 객체"
            │                                │
   toTree(fiber) ───────┐         ┌───────── toJSON(inst)
   getChildren(fiber)   │         │
   = ReactTestInstance  │         │   = ReactTestRendererJSON
     (탐색 트리)         │         │     (스냅샷 트리)
            │            │         │              │
            ▼            ▼         ▼              ▼
    renderer.root   renderer.toTree()   renderer.toJSON()
```

- `toJSON`은 **호스트 객체 트리**(`container.children` 안의 `Instance`/`TextInstance`)에서 출발한다. 호스트 노드만 보이므로 함수/클래스 컴포넌트는 등장하지 않는다 → 스냅샷에 적합.
- `toTree`와 `getChildren`(탐색)은 **Fiber 트리**(`root.current`)에서 출발한다. 컴포넌트 단위까지 보인다 → `findByType(MyComponent)` 같은 탐색에 적합.

## 동작 흐름 — create부터 첫 렌더·탐색까지

대표 시나리오: `create(<App/>)`을 호출하고 `renderer.toJSON()`·`renderer.root.findByType(...)`을 차례로 부른다.

```
 create(<App/>, options)
   │  __DEV__: enableReactTestRendererWarning 이면 deprecation console.error
   │  options 파싱 → createNodeMock / isConcurrent / isStrictMode 결정
   │
   ├─▶ container = { children: [], createNodeMock, tag: 'CONTAINER' }
   │
   ├─▶ root = createContainer(container, ConcurrentRoot|LegacyRoot, ...)
   │        (react-reconciler에 FiberRoot 등록 — 아직 비어 있음)
   │
   ├─▶ updateContainer(<App/>, root, null, null)
   │        │  reconciler가 렌더 → 커밋
   │        │  커밋 중 TestHost.createInstance / appendChild 가
   │        ▼  container.children 를 채운다 (호스트 객체 트리 완성)
   │
   └─▶ entry 객체 구성 후 반환
          ├ toJSON()   → container.children 직렬화
          ├ toTree()   → toTree(root.current)
          ├ update(el) → updateContainer(el, root, ...)  (재렌더)
          ├ unmount()  → updateContainer(null, ...) + root/container = null
          ├ getInstance() → getPublicRootInstance(root)
          └ root (getter) → getChildren(root.current) → ReactTestInstance

 ── 이후 사용 ──
 renderer.toJSON()
   │  container.children.length 로 분기 (0 → null, 1 → 단일, 2+ → 배열)
   ▼
 toJSON(inst) 재귀 → ReactTestRendererJSON

 renderer.root.findByType(Button)
   │  root getter: getChildren(root.current) → wrapFiber → ReactTestInstance
   ▼
 findAll(this, node => node.type === Button, {deep:false})
   │  ReactTestInstance.children 재귀 (getChildren = Fiber 순회)
   ▼
 expectOne(results)  → 정확히 1개면 반환, 아니면 throw
```

흐름의 핵심은 `create`가 **즉시 `updateContainer`까지 부른다**는 점이다. 그래서 `create`가 반환된 시점에 (적어도 동기 렌더라면) `container.children`은 이미 채워져 있다. 비동기/concurrent 렌더라면 `act`가 그 사이의 작업을 플러시해 준다(뒤의 act 절).

## 핵심 함수

### `create` — 진입점이 Container를 만들고 reconciler에 연결한다

`create`는 이 모듈의 유일한 핵심 진입점이다. 먼저 옵션을 해석한다.

```js
let createNodeMock = defaultTestOptions.createNodeMock;
const isConcurrentOnly =
  disableLegacyMode === true &&
  global.IS_REACT_NATIVE_TEST_ENVIRONMENT !== true;
let isConcurrent = isConcurrentOnly;
let isStrictMode = false;
if (typeof options === 'object' && options !== null) {
  if (typeof options.createNodeMock === 'function') {
    createNodeMock = options.createNodeMock;
  }
  if (isConcurrentOnly === false) {
    isConcurrent = options.unstable_isConcurrent;
  }
  if (options.unstable_strictMode === true) {
    isStrictMode = true;
  }
}
```

세 가지 옵션을 받는다. `createNodeMock`은 호스트 인스턴스의 "public instance"(예: ref로 받는 값)를 가짜로 만들어 주는 함수다 — 기본값은 `null`을 돌려준다(`defaultTestOptions`). `unstable_isConcurrent`는 ConcurrentRoot/LegacyRoot 선택, `unstable_strictMode`는 StrictMode 래핑 여부다. 주목할 점은 `disableLegacyMode` 플래그가 켜진 빌드에서는 **무조건 concurrent**가 강제된다는 것(`isConcurrentOnly`) — legacy 모드 자체가 사라지는 방향이라 옵션이 무시된다.

그다음이 핵심이다. Container를 손수 만들고 reconciler에 등록한 뒤, 곧바로 트리를 흘려보낸다.

```js
let container: Container = {
  children: [] as Array<Instance | TextInstance>,
  createNodeMock,
  tag: 'CONTAINER',
};
let root: FiberRoot | null = createContainer(
  container,
  isConcurrent ? ConcurrentRoot : LegacyRoot,
  null,
  isStrictMode,
  false,
  '',
  defaultOnUncaughtError,
  defaultOnCaughtError,
  defaultOnRecoverableError,
  defaultOnDefaultTransitionIndicator,
  null,
);
...
updateContainer(element, root, null, null);
```

`container`는 DOM 노드가 아니라 `{children, createNodeMock, tag:'CONTAINER'}`라는 평범한 객체다. 이 객체가 `ReactFiberConfigTestHost.js`의 `appendChildToContainer` 등에서 변형되어 자식 호스트 객체를 담는 그릇이 된다. `createContainer`는 이 그릇을 받아 `FiberRoot`를 만들어 reconciler에 등록하고(아직 자식 없음), `updateContainer(element, root, ...)`가 실제로 `<App/>`을 렌더·커밋한다. 즉 `react-dom`의 `createRoot().render()`에 해당하는 두 단계가 `create` 안에서 한 번에 일어난다. 세 개의 `defaultOn*Error` 콜백은 reconciler가 제공하는 기본 에러 핸들러를 그대로 넘긴 것이고, `defaultOnDefaultTransitionIndicator`는 `noop`이다.

반환값 `entry`는 사용자가 보게 될 객체다. `toJSON`/`toTree`/`update`/`unmount`/`getInstance`/`unstable_flushSync`를 메서드로 갖고, `root`만은 `Object.defineProperty`로 정의된 getter다(뒤에서 설명). 모든 메서드는 첫 줄에서 `root == null || root.current == null`을 검사한다 — `unmount` 이후 호출되면 조용히 `null`을 돌려주거나 일을 하지 않기 위함이다.

### `toJSON` — 호스트 객체 트리를 스냅샷 JSON으로

`toJSON`(파일 상단의 자유 함수)은 **호스트 객체** 하나를 받아 재귀적으로 직렬화한다.

```js
function toJSON(inst: Instance | TextInstance): ReactTestRendererNode | null {
  if (inst.isHidden) {
    // Omit timed out children from output entirely. ...
    return null;
  }
  switch (inst.tag) {
    case 'TEXT':
      return inst.text;
    case 'INSTANCE': {
      // We don't include the `children` prop in JSON.
      const {children, ...props} = inst.props;
      let renderedChildren = null;
      if (inst.children && inst.children.length) {
        for (let i = 0; i < inst.children.length; i++) {
          const renderedChild = toJSON(inst.children[i]);
          ...
        }
      }
      const json: ReactTestRendererJSON = {
        type: inst.type,
        props: props,
        children: renderedChildren,
      };
      Object.defineProperty(json, '$$typeof', {
        value: Symbol.for('react.test.json'),
      });
      return json;
    }
    ...
  }
}
```

세 가지가 핵심이다. 첫째, `isHidden`(Suspense fallback으로 숨겨진 노드)은 통째로 출력에서 빠진다 — 주석대로 "least surprising"한 동작이다. 둘째, `props`에서 **`children` prop을 제거**하고(`const {children, ...props}`) 대신 실제로 렌더된 자식(`inst.children`)을 직렬화해 넣는다. 사용자가 넘긴 `children` prop과 실제 호스트 자식은 다를 수 있으므로, 출력은 후자만 반영한다. 셋째, 결과 객체에 `Symbol.for('react.test.json')`을 `$$typeof`로 박는다 — Jest의 스냅샷 직렬화기가 이 심볼을 보고 `<div .../>` 형태로 예쁘게 출력한다.

여기서 다루는 `Instance`/`TextInstance`/`Container`의 구조는 `ReactFiberConfigTestHost.js`가 정의한다([01장](README.md) 참고). `inst.children`이 채워지는 시점이 바로 커밋 중 `appendChild`가 불리는 때다.

### `entry.toJSON` — 컨테이너 레벨의 분기 처리

자유 함수 `toJSON`은 노드 하나를 다루지만, `entry.toJSON`은 컨테이너의 최상위 자식 개수에 따라 결과 모양을 다르게 만든다.

```js
toJSON(): Array<ReactTestRendererNode> | ReactTestRendererNode | null {
  if (root == null || root.current == null || container == null) {
    return null;
  }
  if (container.children.length === 0) {
    return null;
  }
  if (container.children.length === 1) {
    return toJSON(container.children[0]);
  }
  if (
    container.children.length === 2 &&
    container.children[0].isHidden === true &&
    container.children[1].isHidden === false
  ) {
    // Omit timed out children ... fallback and timed out children in an array.
    return toJSON(container.children[1]);
  }
  ...
}
```

자식이 0개면 `null`, 1개면 그 노드만(배열로 감싸지 않음), 2개 이상이면 배열을 돌려준다. 가운데 특수 분기는 Suspense를 위한 것이다 — 일시중단 중에는 `[숨겨진 실제 콘텐츠, 보이는 fallback]` 두 노드가 잠시 공존하는데, 이 경우 보이는 쪽 하나만 출력해 "fallback 하나만 렌더된 것처럼" 보이게 한다.

### `toTree` — Fiber 트리를 컴포넌트 포함 트리로

`toJSON`과 달리 `toTree`는 **Fiber 트리**(`root.current`)에서 출발해, 컴포넌트 노드까지 포함한 트리를 만든다. `WorkTag`로 분기한다.

```js
function toTree(node: null | Fiber): $FlowFixMe {
  ...
  switch (node.tag) {
    case HostRoot:
      return childrenToTree(node.child);
    case ClassComponent:
      return {
        nodeType: 'component',
        type: node.type,
        props: {...node.memoizedProps},
        instance: node.stateNode,        // 클래스 인스턴스
        rendered: childrenToTree(node.child),
      };
    case FunctionComponent:
    case SimpleMemoComponent:
      return {
        nodeType: 'component',
        type: node.type,
        props: {...node.memoizedProps},
        instance: null,                  // 함수형은 인스턴스 없음
        rendered: childrenToTree(node.child),
      };
    case HostComponent: {
      return {
        nodeType: 'host',
        type: node.type,
        props: {...node.memoizedProps},
        instance: null,
        rendered: flatten(nodeAndSiblingsArray(node.child).map(toTree)),
      };
    }
    case HostText:
      return node.stateNode.text;
    case Fragment: case ContextProvider: case ContextConsumer:
    case Mode: case Profiler: case ForwardRef: case MemoComponent: ...
      return childrenToTree(node.child);
    default:
      throw new Error(`toTree() does not yet know how to handle ... tag=${node.tag}`);
  }
}
```

세 부류로 나뉜다. **컴포넌트**(`nodeType:'component'`)는 `type`·`props`와 함께 `rendered`(렌더 결과)를 담는다 — 클래스만 `instance`(stateNode)를 채우고 함수형은 `null`이다. **호스트**(`nodeType:'host'`)는 DOM 태그에 해당하며 `rendered`에 호스트 자식들을 평탄화해 담는다. **투명 노드**(`Fragment`·`Context*`·`ForwardRef`·`Mode` 등)는 자기 자신을 트리에 남기지 않고 `childrenToTree(node.child)`로 자식만 끌어올린다. 여기 쓰이는 보조 함수가 `childrenToTree`(자식이 0개면 null, 1개면 그것, 여럿이면 평탄화 배열), `nodeAndSiblingsArray`(`sibling` 링크를 따라 형제를 배열로), `flatten`(중첩 배열 평탄화)이다. `default` 분기가 `throw`라는 점이 중요하다 — `toTree`는 알려진 태그만 다루며, 새 컴포넌트 종류는 명시적으로 추가해야 한다.

`toJSON`은 호스트만, `toTree`는 컴포넌트까지 — 이 비대칭이 두 API의 용도를 가른다. `toTree`는 거의 쓰이지 않는 레거시 API이고, 실무 스냅샷은 `toJSON`을 쓴다.

### `getChildren`과 `ReactTestInstance` — 탐색 트리

`renderer.root`가 돌려주는 것은 `ReactTestInstance`다. 이 클래스는 **Fiber 하나를 감싸는 얇은 핸들**로, `.props`·`.children`·`.parent`·`.instance`와 `find*` 메서드를 제공한다.

```js
const validWrapperTypes: Set<WorkTag> = new Set([
  FunctionComponent, ClassComponent, HostComponent,
  ForwardRef, MemoComponent, SimpleMemoComponent,
  // Normally skipped, but used when there's more than one root child.
  HostRoot,
]);
```

탐색 트리에 "재료화(materialize)"되는 Fiber는 `validWrapperTypes`에 든 태그뿐이다 — 사용자가 의미 있게 찾을 컴포넌트와 호스트 노드만 노출하고, `Fragment`·`Context`·`Mode` 같은 투명 노드는 건너뛴다. `getChildren`이 이 규칙으로 Fiber 트리를 순회하며 자식 래퍼를 모은다.

```js
function getChildren(parent: Fiber) {
  const children = [];
  ...
  outer: while (true) {
    let descend = false;
    if (validWrapperTypes.has(node.tag)) {
      children.push(wrapFiber(node));           // 래퍼로 감싸 수집, 더 안 내려감
    } else if (node.tag === HostText) {
      ...
      children.push('' + node.memoizedProps);   // 텍스트는 문자열로
    } else {
      descend = true;                            // 투명 노드: 자식으로 내려감
    }
    if (descend && node.child !== null) {
      node.child.return = node;
      node = node.child;
      continue;
    }
    // 형제로, 없으면 부모로 거슬러 올라가며 순회 (DFS)
    while (node.sibling === null) {
      if (node.return === startingNode) break outer;
      node = node.return as any;
    }
    ...
    node = node.sibling as any;
  }
  return children;
}
```

핵심 규칙은 "유효 타입을 만나면 거기서 멈춰 래퍼로 수집하고(자식으로 내려가지 않음), 투명 노드면 자식으로 내려간다"이다. 그래서 `<App>` 바로 아래 `<Fragment>`가 있어도 탐색 트리에서는 보이지 않고 그 안의 실제 컴포넌트가 `App`의 직속 자식처럼 나타난다.

`ReactTestInstance`의 게터들은 모두 이 위에 얹혀 있다.

```js
get props(): Object {
  return this._currentFiber().memoizedProps;
}
get parent(): ?ReactTestInstance {
  let parent = this._fiber.return;
  while (parent !== null) {
    if (validWrapperTypes.has(parent.tag)) {
      if (parent.tag === HostRoot) {
        // root는 자식이 2개 이상일 때만 materialize
        if (getChildren(parent).length < 2) return null;
      }
      return wrapFiber(parent);
    }
    parent = parent.return;
  }
  return null;
}
get children(): Array<ReactTestInstance | string> {
  return getChildren(this._currentFiber());
}
```

`props`·`children`은 `this._currentFiber()`를 통해 읽는다. 이 메서드는 `findCurrentFiberUsingSlowPath`로 **현재 커밋된 Fiber**(current ↔ workInProgress 중 살아 있는 쪽)를 찾고, 언마운트됐으면 throw한다. 즉 래퍼는 한 번 만든 `_fiber`를 들고 있지만, 값을 읽을 때마다 최신 Fiber로 재조회해 stale 데이터를 피한다. `parent`의 `HostRoot` 특수 처리는 `entry.root` getter의 규칙과 짝을 이룬다 — 루트 자식이 하나뿐이면 루트를 생략하고 그 자식을 최상위로 보여 주기 때문에, 그 경우 `parent`도 `null`이 된다.

탐색 메서드는 단순하다.

```js
find(predicate: Predicate): ReactTestInstance {
  return expectOne(this.findAll(predicate, {deep: false}), `matching custom predicate: ...`);
}
findByType(type: any): ReactTestInstance {
  return expectOne(this.findAllByType(type, {deep: false}), `with node type: "..."`);
}
findAll(predicate, options): Array<ReactTestInstance> {
  return findAll(this, predicate, options);
}
```

`findAll`(자유 함수)이 실제 순회를 한다. `predicate(root)`가 참이면 결과에 넣고, `deep:false`면 그 노드의 자식은 더 안 보고 멈춘다(greedy 중단). 그다음 `root.children`을 재귀로 훑는다 — 즉 탐색은 `ReactTestInstance.children`(= `getChildren`)을 타고 도는 Fiber 순회다. `find*`(단수)는 `findAll*`의 결과를 `expectOne`에 넘겨 **정확히 1개가 아니면 throw**한다("No instances found" 또는 "Expected 1 but found N"). 테스트에서 모호한 매칭을 즉시 실패로 만드는 안전장치다.

### `wrapFiber` — WeakMap으로 래퍼를 1:1로 캐싱

같은 Fiber에 대해 `ReactTestInstance`가 매번 새로 생기면 `===` 비교가 깨진다. `wrapFiber`가 이를 캐시로 막는다.

```js
const fiberToWrapper = new WeakMap<Fiber, ReactTestInstance>();
function wrapFiber(fiber: Fiber): ReactTestInstance {
  let wrapper = fiberToWrapper.get(fiber);
  if (wrapper === undefined && fiber.alternate !== null) {
    wrapper = fiberToWrapper.get(fiber.alternate);
  }
  if (wrapper === undefined) {
    wrapper = new ReactTestInstance(fiber);
    fiberToWrapper.set(fiber, wrapper);
  }
  return wrapper;
}
```

`WeakMap`이라 Fiber가 GC되면 래퍼도 함께 사라진다. 핵심 디테일은 **`fiber.alternate`도 조회한다**는 점이다. React는 더블 버퍼링으로 current/workInProgress 두 Fiber를 번갈아 쓰는데, 리렌더 후에는 같은 컴포넌트가 alternate Fiber로 바뀐다. alternate까지 캐시 키로 보기 때문에, 리렌더 전후로 얻은 `ReactTestInstance`가 동일 객체로 유지된다.

## 설계 포인트 / 확장점

### scheduler/unstable_mock — 결정론적 가상 시간

파일 맨 위에서 스케줄러를 mock fork로 가져온다.

```js
import * as Scheduler from 'scheduler/unstable_mock';
```

일반 렌더러는 `scheduler`의 실시간 fork(`MessageChannel`·`performance.now`)를 쓰지만, 테스트 렌더러는 **가상 시간으로 도는 `SchedulerMock`**을 쓴다([scheduler 03장](../scheduler/03-최소힙과-fork-구조.md) 참고). 이래야 "5ms 양보" 같은 실제 타이밍에 의존하지 않고, 테스트가 명시적으로 시간을 흘려보낼 때만 작업이 진행된다 — 결과가 결정론적이 된다. 이 `Scheduler`는 `entry._Scheduler`와 모듈의 `_Scheduler` export로도 노출되어, 테스트가 직접 큐를 플러시할 수 있다.

### act — React.act 재노출과 deprecation

`act`는 이 패키지가 자체 구현하지 않는다. `react`의 것을 그대로 재export한다.

```js
// $FlowFixMe[prop-missing]: This is only in the development export.
const act = React.act;
...
export {
  Scheduler as _Scheduler,
  create,
  batchedUpdates as unstable_batchedUpdates,
  act,
  ReactVersion as version,
};
```

`act`는 렌더·이펙트·스케줄된 작업을 동기적으로 모두 비우고 경고를 모으는 테스트 헬퍼다. 주석대로 development 빌드에만 존재하므로(`React.act`), production 빌드에서는 `undefined`다. 테스트 렌더러는 단지 진입점을 한 곳으로 모아 주는 것뿐이며, 실제 구현은 React 코어에 있다.

`create`는 호출 즉시 deprecation 경고를 낸다.

```js
if (__DEV__) {
  if (
    enableReactTestRendererWarning === true &&
    global.IS_REACT_NATIVE_TEST_ENVIRONMENT !== true
  ) {
    console.error(
      'react-test-renderer is deprecated. See https://react.dev/warnings/react-test-renderer',
    );
  }
}
```

`enableReactTestRendererWarning` 플래그가 켜져 있고, React Native 테스트 환경이 아닐 때만 경고한다. RN 내부 테스트(`react-test-renderer`를 여전히 쓰는)에서는 노이즈가 되므로 `global.IS_REACT_NATIVE_TEST_ENVIRONMENT`로 면제한다. 즉 이 패키지는 웹 사용자에게는 "더 이상 쓰지 말라"는 신호를 보내면서, RN 내부에서는 조용히 동작하도록 fork 없이 런타임 플래그로 갈라 둔 셈이다.

### injectIntoDevTools — DevTools 통합

```js
// Enable ReactTestRenderer to be used to test DevTools integration.
injectIntoDevTools();
```

모듈 로드 시점에 reconciler를 DevTools 글로벌 훅에 등록한다. 테스트 렌더러로 DevTools 통합 자체를 테스트하기 위한 장치다.

## 정리

`create`는 `{children, createNodeMock, tag:'CONTAINER'}` 객체를 만들어 `createContainer`로 reconciler에 등록하고, 곧바로 `updateContainer`로 엘리먼트를 렌더·커밋한다. 커밋 중 `ReactFiberConfigTestHost`가 `container.children`에 호스트 객체 트리를 채우면, 사용자는 두 가지로 그 결과를 본다. **`toJSON`**은 호스트 객체 트리를 `$$typeof: react.test.json` 심볼이 박힌 JSON으로 직렬화해 스냅샷에 쓰고(컴포넌트는 안 보임), **`toTree`**·**`renderer.root`**는 Fiber 트리(`root.current`)에서 출발해 컴포넌트까지 포함한 트리를 만든다. 탐색 트리는 `validWrapperTypes`에 든 Fiber만 `ReactTestInstance`로 재료화하며, `wrapFiber`가 alternate까지 본 WeakMap 캐시로 래퍼를 1:1로 유지하고, `find*`는 `expectOne`으로 모호한 매칭을 실패시킨다. 시간은 `scheduler/unstable_mock`으로 결정론적이고, `act`는 `React.act`를 재노출할 뿐이며, `create`는 RN을 제외한 환경에서 deprecation 경고를 낸다.
