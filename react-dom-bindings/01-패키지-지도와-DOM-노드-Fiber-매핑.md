# 01. 패키지 지도와 DOM 노드 ↔ Fiber 매핑

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-dom-bindings@19.3.0` (private)

## 무엇을 / 왜

`react-dom-bindings`는 이름 그대로 **React와 실제 DOM 사이의 "결합(binding) 코드"**다. `package.json`의 한 줄 설명이 성격을 그대로 말한다.

```json
"description": "React implementation details for react-dom.",
```

이 패키지는 독립 npm 패키지가 아니다(`"private": true`). `react-dom`의 빌드가 깊은 경로로 끌어다 쓰는 **구현 디테일 모음**이다. reconciler(재조정기)는 호스트 환경이 DOM인지 Native인지 모른 채 동작하고, "이 타입의 노드를 만들어라 / 이 prop을 반영해라 / 이 이벤트를 듣게 하라" 같은 명령만 host config 인터페이스로 내보낸다. 그 명령을 **진짜 `document.createElement`·`addEventListener`·attribute 설정으로 번역**하는 것이 이 패키지의 책임이다.

그 번역이 성립하려면 가장 먼저 풀어야 할 문제가 하나 있다. **"이 DOM 노드는 어느 Fiber가 만든 것인가?"** 그리고 그 역(逆) **"이 Fiber의 DOM 노드는 무엇인가?"**. 이벤트가 들어오면 React는 `event.target`(순수 DOM 노드)에서 출발해 어떤 컴포넌트가 처리해야 하는지 찾아야 하고, 커밋 단계에서는 Fiber에서 DOM 노드를 찾아 변경을 적용해야 한다. 이 양방향 다리를 놓는 모듈이 이 챕터의 주인공인 `client/ReactDOMComponentTree.js`다.

이 챕터는 (1) 패키지 전체 구조를 지도처럼 훑고, (2) DOM 노드 ↔ Fiber / Props / 이벤트 핸들의 매핑 메커니즘을 깊게 본다. 이벤트 시스템 자체, prop 반영(`setInitialProperties`), 컨트롤드 컴포넌트, 서버 렌더링(Fizz) 등 다른 영역은 해당 챕터로 넘긴다.

## 패키지 전체 지도

`src/` 아래는 크게 네 디렉토리로 나뉜다. 각자가 "DOM과의 결합" 중 한 측면을 맡는다.

```
packages/react-dom-bindings/
├── package.json          name: react-dom-bindings (private, react-dom 전용)
└── src/
    ├── client/      ★ 브라우저 클라이언트 — DOM 생성·prop 반영·노드↔Fiber 매핑
    │   ├── ReactFiberConfigDOM.js     호스트 config 구현체 (228KB, reconciler ↔ DOM 경계)
    │   ├── ReactDOMComponentTree.js   ★ 노드↔Fiber/Props/핸들 매핑   [이 챕터]
    │   ├── ReactDOMComponent.js       prop → DOM attribute/property 반영 (104KB)
    │   ├── ReactDOMInput/Select/Textarea/Option.js   컨트롤드 폼 요소
    │   ├── CSSPropertyOperations.js   style 객체 → inline style
    │   ├── DOMPropertyOperations.js   속성 set/remove 저수준
    │   ├── HTMLNodeType.js            nodeType 상수 (ELEMENT_NODE=1 등)
    │   └── validateDOMNesting.js      <td> 직속 <div> 같은 잘못된 중첩 경고(DEV)
    │
    ├── events/      이벤트 위임 시스템 (SyntheticEvent·플러그인)
    │   ├── DOMPluginEventSystem.js    루트에 위임 리스너 등록·디스패치 (31KB)
    │   ├── ReactDOMEventListener.js   네이티브 이벤트 진입점·우선순위
    │   ├── ReactDOMEventReplaying.js  하이드레이션 전 이벤트 재생
    │   ├── SyntheticEvent.js          합성 이벤트 객체
    │   ├── getListener.js             Fiber+이벤트명 → 사용자 콜백 조회
    │   ├── plugins/                   Change/Select/EnterLeave/Beforeinput...
    │   └── forks/                     env별 교체본
    │
    ├── server/      서버 렌더링(Fizz) — HTML 스트림 생성
    │   ├── ReactFizzConfigDOM.js      Fizz 호스트 config (241KB)
    │   ├── escapeTextForBrowser.js    XSS 방지 텍스트 이스케이프
    │   └── fizz-instruction-set/      클라이언트로 보내는 인라인 스크립트
    │
    └── shared/      client/server 공용 (prop 이름 정규화·ARIA·URL 살균)
        ├── possibleStandardNames.js   잘못 쓴 prop 이름 → 표준 이름 제안(DEV)
        ├── sanitizeURL.js             javascript: URL 차단
        └── isCustomElement.js 등
```

이 챕터가 다루는 `ReactDOMComponentTree.js`는 `client/`에 있고, 그 위에 두 소비자가 얹힌다.

```
        ┌──────────────────────────────────────────────────────┐
        │  react-reconciler  (호스트 무관 재조정 — DOM을 모름)   │
        └───────────────────────────┬──────────────────────────┘
                  host config 호출    │ createInstance / commitUpdate ...
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  client/ReactFiberConfigDOM.js  (DOM용 host config 구현) │
        │     · 노드를 만들 때    → precacheFiberNode/updateFiberProps │
        └───────────────────────────┬──────────────────────────┘
                                      │ "이 노드는 이 Fiber 것" 기록/조회
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  client/ReactDOMComponentTree.js   ★ 양방향 매핑 저장소   │
        │     노드 → Fiber  /  노드 → Props  /  노드 → 이벤트 핸들  │
        └───────────────────────────┬──────────────────────────┘
                                      │ get*FromNode 조회
                                      ▼
        ┌──────────────────────────────────────────────────────┐
        │  events/*  (이벤트 디스패치 — target에서 Fiber를 역추적)  │
        └──────────────────────────────────────────────────────┘
```

`ReactFiberConfigDOM.js`(host config)와 events 시스템은 각각 독립 챕터의 주제이므로 여기서는 매핑 호출 지점만 짚고 넘어간다.

## 핵심 모듈 / 상태 — "노드에 비밀 필드를 붙인다"

`ReactDOMComponentTree.js`의 발상은 단순하다. **DOM 노드 객체에 React 전용 프로퍼티(expando)를 직접 꽂아** Fiber·Props·이벤트 정보를 매단다. 그 프로퍼티 키들이 파일 맨 위에 정의된다.

```js
const randomKey = Math.random().toString(36).slice(2);
const internalInstanceKey = '__reactFiber$' + randomKey;
const internalPropsKey = '__reactProps$' + randomKey;
const internalContainerInstanceKey = '__reactContainer$' + randomKey;
const internalEventHandlersKey = '__reactEvents$' + randomKey;
const internalEventHandlerListenersKey = '__reactListeners$' + randomKey;
const internalEventHandlesSetKey = '__reactHandles$' + randomKey;
const internalRootNodeResourcesKey = '__reactResources$' + randomKey;
const internalHoistableMarker = '__reactMarker$' + randomKey;
```

키 이름에 `randomKey`를 붙이는 이유가 핵심이다. 한 페이지에 여러 버전의 React가 공존할 수 있고, 사용자 코드가 `__reactFiber`를 우연히 건드릴 수도 있다. **모듈이 로드될 때 한 번 뽑은 난수 접미사**를 모든 키에 붙여, 그 React 인스턴스만 아는 사실상 비공개 네임스페이스를 만든다. 브라우저 DevTools에서 DOM 요소를 찍어 보면 `__reactFiber$abc123` 같은 프로퍼티가 보이는 것이 바로 이것이다.

각 키가 노드에 매다는 것:

```
┌────────────────────────────── 하나의 DOM 노드 ──────────────────────────────┐
│  __reactFiber$xxx       → 이 노드를 만든 Fiber            (precacheFiberNode) │
│  __reactProps$xxx       → 현재 커밋된 Props (이벤트 핸들러 포함) (updateFiberProps)│
│  __reactContainer$xxx   → (루트 컨테이너에만) HostRoot Fiber  (markContainerAsRoot)│
│  __reactEvents$xxx      → 이 노드에 등록된 위임 이벤트 이름 Set                │
│  __reactListeners$xxx   → createEventHandle API 리스너 Set                   │
│  __reactHandles$xxx     → 이 타겟에 부착된 이벤트 핸들 Set                    │
│  __reactResources$xxx   → (루트에만) hoistable <style>/<script> 맵           │
│  __reactMarker$xxx      → hoistable로 표시된 노드 마커(<link> 등)             │
└──────────────────────────────────────────────────────────────────────────┘
```

가장 중요한 둘은 **`__reactFiber$`(노드→Fiber)**와 **`__reactProps$`(노드→현재 Props)**다. 나머지는 이벤트·리소스 호이스팅의 보조 저장소로, 이 챕터에서는 매핑의 일부로만 짚는다.

### 두 가지 저장 전략 — expando vs WeakMap

같은 정보를 어디에 저장할지는 feature flag `enableInternalInstanceMap`로 갈린다. 파일 상단에 두 개의 맵이 준비돼 있다.

```js
const PossiblyWeakMap = typeof WeakMap === 'function' ? WeakMap : Map;
const internalInstanceMap:
  | WeakMap<InstanceUnion, Fiber>
  | Map<InstanceUnion, Fiber> = new PossiblyWeakMap();
const internalPropsMap:
  | WeakMap<InstanceUnion, Props>
  | Map<InstanceUnion, Props> = new PossiblyWeakMap();
```

- **flag off (OSS 기본)**: 노드 객체에 프로퍼티를 직접 꽂는다 — `node[internalInstanceKey] = fiber`. 빠르고 단순하지만 DOM 노드에 비표준 프로퍼티가 남는다.
- **flag on**: Fiber·Props를 노드 바깥의 `WeakMap`에 보관한다. DOM 노드를 깨끗하게 두려는 실험적 방향이다. `WeakMap`이라 노드가 GC되면 항목도 자동 정리된다.

이 분기는 거의 모든 조회/기록 함수에 `if (enableInternalInstanceMap)`로 나타난다. **본문은 OSS 기본(flag off, expando)을 기준으로 설명**하고, WeakMap 경로는 같은 정보를 다른 곳에 둘 뿐 의미가 같다고 보면 된다.

## 동작 흐름 — 매핑이 만들어지고 사용되는 두 시점

매핑에는 생애주기가 있다. **커밋 시점에 기록(write)**되고, **이벤트 시점에 조회(read)**되며, **삭제 시점에 정리(delete)**된다.

```
[1] 커밋 — DOM 노드 생성/갱신                  [2] 이벤트 — target에서 Fiber 역추적
─────────────────────────────────────         ─────────────────────────────────────
reconciler 커밋 단계                            네이티브 이벤트 발생 (루트에 위임)
  │ createInstance(...)                          │  event.target = 어떤 DOM 노드
  ▼  (ReactFiberConfigDOM.js)                    ▼  (ReactDOMEventListener.js)
document.createElement(type)                    getClosestInstanceFromNode(target)
  │                                               │  node.__reactFiber$ 있나?
  ├─ precacheFiberNode(fiber, node)               │   ├ 있음 → 그 Fiber 반환
  │    node.__reactFiber$ = fiber                 │   └ 없음 → parentNode 거슬러 탐색
  └─ updateFiberProps(node, props)                ▼
       node.__reactProps$ = props                 dispatch 단계마다 getListener(fiber, 'onClick')
                                                    │  fiber.stateNode = node
[갱신] commitUpdate(...)                            ▼  getFiberCurrentPropsFromNode(node)
  └─ updateFiberProps(node, newProps)               node.__reactProps$.onClick → 사용자 콜백 실행

[삭제] detachDeletedInstance(node)
  └─ 모든 __react*$ 필드 delete
```

### 쓰기 시점 — 노드를 만들 때 곧바로 매단다

`ReactFiberConfigDOM.js`의 `createInstance`/`createTextInstance`/`createHoistableInstance`는 DOM 노드를 만들자마자 매핑을 기록한다. 예를 들어 `createHoistableInstance`는 이렇게 한다.

```js
const domElement: Instance = ownerDocument.createElement(type);
precacheFiberNode(internalInstanceHandle, domElement);
updateFiberProps(domElement, props);
setInitialProperties(domElement, type, props);
```

노드를 만든 직후 **Fiber를 매달고(`precacheFiberNode`) → Props를 매달고(`updateFiberProps`) → 실제 prop을 DOM에 반영(`setInitialProperties`, 다른 챕터)**하는 순서다. 텍스트 노드도 마찬가지로 `createTextNode` 직후 `precacheFiberNode`를 부른다(텍스트는 이벤트 핸들러가 없으므로 Props는 매달지 않는다). 갱신 시에는 `commitUpdate`가 `updateProperties`로 실제 DOM을 고치고 나서 `updateFiberProps(domElement, newProps)`로 **Props 핸들을 최신 커밋 값으로 교체**한다 — 이벤트가 항상 "현재 화면에 반영된" 핸들러를 보도록.

### 읽기 시점 — 이벤트가 들어오면 노드에서 Fiber를 찾는다

React는 개별 노드마다 리스너를 붙이지 않고 루트 컨테이너 한 곳에 위임 리스너를 건다(events 챕터). 그래서 이벤트가 발생하면 `event.target`이라는 **임의의 DOM 노드**에서 시작해 "이걸 처리할 Fiber가 누구인가"를 거꾸로 찾아야 한다. 그 진입점이 `ReactDOMEventListener.js`의 한 줄이다.

```js
let targetInst = getClosestInstanceFromNode(targetNode);
```

여기서 찾은 Fiber를 따라 캡처/버블 경로를 만들고, 경로의 각 Fiber에서 `getListener`가 `getFiberCurrentPropsFromNode`로 Props를 꺼내 `onClick` 같은 핸들러를 읽어 실행한다. 즉 **노드→Fiber→Props** 세 매핑이 이벤트 한 번에 모두 쓰인다.

## 핵심 함수

### `precacheFiberNode` — 노드에 Fiber를 매단다 (쓰기)

```js
export function precacheFiberNode(hostInst: Fiber, node): void {
  if (enableInternalInstanceMap) {
    internalInstanceMap.set(node, hostInst);
    if (__DEV__) {
      (node as any)[internalInstanceKey] = hostInst;
    }
    return;
  }
  (node as any)[internalInstanceKey] = hostInst;
}
```

매핑의 가장 기본 연산이다. OSS 기본 경로에서는 단순히 `node.__reactFiber$xxx = fiber` 한 줄이다. WeakMap 경로에서도 DEV에서는 expando를 함께 써 DevTools가 노드에서 Fiber를 볼 수 있게 한다("precache"라는 이름은 이 캐시를 미리 채워 둔다는 뜻).

### `getClosestInstanceFromNode` — 가장 가까운 host Fiber 역추적 (읽기, 핵심)

이 파일에서 가장 복잡하고 중요한 함수다. 임의의 DOM 노드에서 출발해 **가장 가까운 `HostComponent`/`HostText` Fiber 조상**을 찾는다.

```js
export function getClosestInstanceFromNode(targetNode: Node): null | Fiber {
  let targetInst = (targetNode as any)[internalInstanceKey];
  if (targetInst) {
    // 직접 React 노드면 그대로 반환 (HostRoot/Suspense/Activity는 여기로 안 옴)
    return targetInst;
  }
  // 직접 타겟이 React 노드가 아니면 부모로 거슬러 올라간다
  let parentNode = targetNode.parentNode;
  while (parentNode) {
    targetInst =
      (parentNode as any)[internalContainerInstanceKey] ||
      (parentNode as any)[internalInstanceKey];
    if (targetInst) {
      ...
      return targetInst;
    }
    targetNode = parentNode;
    parentNode = targetNode.parentNode;
  }
  return null;
}
```

핵심 로직을 단계로 보면:

- **빠른 경로**: 타겟 노드 자신에 `__reactFiber$`가 있으면 즉시 반환한다. 대부분의 이벤트가 여기서 끝난다.
- **부모 탐색**: 없으면 `parentNode`를 타고 올라가며 찾는다. 사용자가 ref로 React 노드 안에 비(非)React DOM을 직접 넣은 경우(예: 서드파티 라이브러리)에 이 경로를 탄다.
- **컨테이너 먼저 확인**: 부모에서 `internalContainerInstanceKey`(`__reactContainer$`)를 `internalInstanceKey`보다 먼저 본다. 주석이 설명하듯 Fiber는 개념적으로 **컨테이너 노드와 첫 자식 사이**에 있어서, dehydrated(아직 하이드레이션 안 된) 컨테이너 안쪽을 먼저 잡아야 하기 때문이다.
- **하이드레이션 경계 처리**: 중간에 건너뛴 노드가 아직 하이드레이션 안 된 Suspense/Activity 경계 안일 수 있다. 이때 `getParentHydrationBoundary`로 주석 노드 형태의 경계를 찾아 그 Fiber를 대신 반환한다. 이 부분은 하이드레이션 챕터의 영역이라 여기서는 "경계도 고려해 가장 깊은 적절한 Fiber를 돌려준다"는 사실만 짚는다.

주석이 명시하듯 이 함수는 **컨테이너 노드를 그대로 넘기면 `HostRoot`를 돌려주지 않는다** — 개념상 Fiber가 컨테이너를 감싸는 게 아니라 그 안쪽에 있기 때문에, HostRoot에 닿으려면 자식 노드를 넘겨야 한다.

### `getInstanceFromNode` — 태그 화이트리스트로 거르는 조회 (읽기)

```js
export function getInstanceFromNode(node: Node): Fiber | null {
  let inst =
    (node as any)[internalInstanceKey] ||
    (node as any)[internalContainerInstanceKey];
  if (inst) {
    const tag = inst.tag;
    if (
      tag === HostComponent || tag === HostText ||
      tag === SuspenseComponent || tag === ActivityComponent ||
      tag === HostHoistable || tag === HostSingleton || tag === HostRoot
    ) {
      return inst;
    } else {
      return null;
    }
  }
  return null;
}
```

`getClosestInstanceFromNode`와 달리 **부모를 거슬러 올라가지 않는다.** 노드에 직접 붙은 Fiber만 보고, 그 `tag`가 host 계열 화이트리스트에 들면 반환한다. 즉 "이 노드가 정확히 React가 만든 host 노드인가?"를 묻는 조회다. 컨테이너 키도 함께 보므로 루트 컨테이너에 대해서는 `HostRoot`도 반환할 수 있다(`getClosest`와 대비되는 지점).

### `getNodeFromInstance` — 역방향: Fiber → DOM 노드 (읽기)

```js
export function getNodeFromInstance(inst: Fiber): Instance | TextInstance {
  const tag = inst.tag;
  if (
    tag === HostComponent || tag === HostHoistable ||
    tag === HostSingleton || tag === HostText
  ) {
    return inst.stateNode;
  }
  throw new Error('getNodeFromInstance: Invalid argument.');
}
```

반대 방향은 훨씬 간단하다. host Fiber는 자신의 DOM 노드를 `stateNode` 필드에 직접 들고 있으므로 그것을 반환하면 끝이다. host가 아닌 Fiber(함수/클래스 컴포넌트 등)에는 대응하는 DOM 노드가 없으므로 명시적으로 throw해 호출자의 실수를 빨리 드러낸다.

### `getFiberCurrentPropsFromNode` / `updateFiberProps` — Props 핸들 (읽기/쓰기)

```js
export function getFiberCurrentPropsFromNode(node): Props | null {
  if (enableInternalInstanceMap) {
    return internalPropsMap.get(node) || null;
  }
  return (node as any)[internalPropsKey] || null;
}

export function updateFiberProps(node: Instance, props: Props): void {
  if (enableInternalInstanceMap) {
    internalPropsMap.set(node, props);
    return;
  }
  (node as any)[internalPropsKey] = props;
}
```

이벤트 디스패치가 Fiber가 아니라 **DOM 노드에서 Props를 읽는다**는 점이 설계상 흥미롭다. `getListener`(events/getListener.js)는 `inst.stateNode`로 노드를 얻은 뒤 `getFiberCurrentPropsFromNode(stateNode)`로 Props를 꺼내 `props['onClick']`를 읽는다. Fiber에는 `memoizedProps`/`pendingProps`가 따로 있는데도 노드 쪽 핸들을 쓰는 이유는, **노드의 `__reactProps$`가 "지금 화면에 커밋된" 값임이 보장**되기 때문이다(`commitUpdate`가 갱신 직후 교체한다). 렌더 중인 alternate Fiber의 미확정 props와 섞이지 않는다.

### `detachDeletedInstance` — 정리 (삭제)

```js
export function detachDeletedInstance(node: Instance): void {
  ...
  delete (node as any)[internalInstanceKey];
  delete (node as any)[internalPropsKey];
  delete (node as any)[internalEventHandlersKey];
  delete (node as any)[internalEventHandlerListenersKey];
  delete (node as any)[internalEventHandlesSetKey];
}
```

노드가 트리에서 제거(커밋의 삭제 단계)될 때 매단 모든 React 필드를 떼어낸다. expando 방식은 노드를 직접 참조하므로 **명시적으로 끊어 주지 않으면 Fiber → 노드 → Fiber 순환 참조로 메모리 누수**가 날 수 있다. WeakMap 경로에서는 `internalInstanceMap.delete(node)`만 하면 되고 GC가 나머지를 정리한다. 같은 함수의 두 분기가 두 저장 전략의 메모리 모델 차이를 그대로 보여 준다.

## 설계 포인트 / 확장점

- **양방향 다리, 비대칭 구현.** 노드→Fiber는 expando 조회 + 부모 탐색이 필요하지만, Fiber→노드는 `stateNode` 한 번이면 된다. 이벤트 위임 때문에 "임의 노드에서 시작"하는 정방향이 더 어렵다.
- **expando vs WeakMap (`enableInternalInstanceMap`).** OSS 기본은 DOM 노드에 직접 프로퍼티를 꽂는 expando 방식(빠름, 단 정리·노드 오염 책임이 따른다). flag가 켜지면 외부 WeakMap으로 옮겨 노드를 깨끗하게 둔다 — 거의 모든 함수의 `if` 분기로 공존한다.
- **`randomKey`로 만든 사실상 비공개 키.** 다중 React 인스턴스 공존·사용자 코드 충돌을 막는 런타임 네임스페이스. fork가 아니라 한 파일 안의 런타임 장치다.
- **Props는 노드에 산다.** 이벤트 핸들러 조회가 Fiber가 아닌 노드의 `__reactProps$`를 보는 것은 "커밋된 값"을 보장하기 위한 의도된 선택이다. `commitUpdate`가 갱신 직후 이 핸들을 교체하는 것과 짝을 이룬다.
- **하이드레이션·이벤트는 이 파일을 소비만 한다.** `getParentHydrationBoundary`(host config)·`getListener`(events)는 매핑을 읽어 쓰는 호출자다. 매핑의 기록·조회·삭제 자체만 이 파일이 소유한다.

## 정리

`react-dom-bindings`는 `react-dom`이 reconciler의 호스트 무관 명령을 실제 DOM 조작으로 번역하는 구현 모음이고, `client`·`events`·`server`·`shared` 네 영역으로 나뉜다. 그 중 `client/ReactDOMComponentTree.js`는 **DOM 노드 ↔ Fiber / Props / 이벤트 핸들의 양방향 매핑**을 담당한다. 매핑은 노드 객체에 난수 접미사 키(`__reactFiber$`·`__reactProps$` 등)를 expando로 꽂거나(OSS 기본) WeakMap에 보관(`enableInternalInstanceMap`)하는 두 전략으로 구현된다. 노드를 만들 때 `precacheFiberNode`·`updateFiberProps`로 기록하고, 이벤트가 들어오면 `getClosestInstanceFromNode`로 target에서 Fiber를 역추적한 뒤 `getFiberCurrentPropsFromNode`로 커밋된 핸들러를 읽어 실행하며, 노드가 삭제되면 `detachDeletedInstance`로 정리한다. 이 다리가 있어야 위임된 이벤트 시스템과 커밋 단계의 DOM 갱신이 성립한다.
