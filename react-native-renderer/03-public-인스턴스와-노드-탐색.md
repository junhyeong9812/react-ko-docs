# 03. public 인스턴스와 노드 탐색 — ref·핸들·shadow node 매핑

> React 19.3.0 (main 브랜치) 기준 · `packages/react-native-renderer`

## 무엇을 / 왜

React Native에서 `ref`로 잡은 컴포넌트 인스턴스에 `.measure(...)`를 호출하거나, `findNodeHandle(ref)`로 정수 태그를 얻거나, DevTools 인스펙터로 화면을 탭해 컴포넌트 계층을 띄울 수 있다. 이 모든 기능은 겉보기엔 서로 다르지만, 바닥에는 **같은 3자 매핑**이 깔려 있다.

```
   ref 가 가리키는 것        React 가 일하는 단위        네이티브가 그리는 것
   ─────────────────         ──────────────────         ─────────────────
     public instance    ◀──▶      fiber             ◀──▶    shadow node
   (사용자에게 노출)        (internalInstanceHandle)      (C++ 측 reactTag)
```

웹(`react-dom`)에서는 ref가 곧 실제 DOM 노드라 이 매핑이 거의 1:1이다. 하지만 Native에서는 세 객체가 **물리적으로 다른 곳에 산다** — public instance는 JS의 얇은 래퍼, fiber는 reconciler의 작업 단위, shadow node는 C++(Fabric) 측 트리의 노드다. 그래서 이 셋을 서로 오가는 변환 함수가 반드시 필요하고, 그것이 이 챕터의 주제다.

이 챕터는 세 파일을 따라간다.

- `packages/react-native-renderer/src/ReactNativePublicCompat.js` — 외부에 노출되는 호환 API (`findNodeHandle` 등)
- `packages/react-native-renderer/src/ReactFabricComponentTree.js` — 이벤트·DevTools가 쓰는 node↔fiber 변환
- `packages/react-native-renderer/src/ReactNativeFiberInspector.js` — 좌표 → 뷰 계층 역추적

fiber가 어떻게 commit되며 shadow node를 만드는지(`createInstance`·`getPublicInstance`의 호출 시점)는 host config 챕터의 영역이므로, 여기서는 "이미 만들어진 매핑을 어떻게 건너다니는가"에 집중한다. host config 전반은 [./README.md](./README.md)의 목차를 참고하라.

## 핵심 모듈 / 타입

### 매핑의 허브 — `canonical`

세 객체를 잇는 매듭은 host config(`packages/react-native-renderer/src/ReactFiberConfigFabric.js`)가 만드는 `Instance` 객체, 그중에서도 `canonical` 필드다. 실제 타입 정의를 보자.

```js
export type Instance = {
  // Reference to the shadow node.
  node: Node,
  // This object is shared by all the clones of the instance.
  // We use it to access their shared public instance (exposed through refs)
  // and to access its committed state for events, etc.
  canonical: {
    nativeTag: number,
    viewConfig: ViewConfig,
    currentProps: Props,
    // Reference to the React handle (the fiber)
    internalInstanceHandle: InternalInstanceHandle,
    // Exposed through refs. Potentially lazily created.
    publicInstance: PublicInstance | null,
    // This is only necessary to lazily create `publicInstance`.
    // Will be set to `null` after that is created.
    publicRootInstance?: PublicRootInstance | null,
  },
};
```

이 한 객체 안에 3자 매핑이 전부 들어 있다.

- `node` — shadow node로 가는 손잡이.
- `canonical.internalInstanceHandle` — fiber로 가는 손잡이.
- `canonical.publicInstance` — ref로 노출되는 public instance(아직 안 만들었으면 `null` — 뒤의 지연 생성 참고).
- `canonical.nativeTag` — 정수 핸들. `findNodeHandle`이 돌려주는 그 숫자다.

주석이 강조하듯 `canonical`은 **클론들이 공유하는 객체**다. Fabric은 불변(immutable) 트리라 업데이트 때마다 `Instance`를 클론하지만, 클론들은 같은 `canonical`을 가리킨다. 그래서 어느 클론을 통해 들어와도 항상 같은 public instance·fiber에 도달한다.

### 세 파일의 역할 분담

```
┌──────────────────────────────────────────────────────────────────────┐
│  ReactNativePublicCompat.js   "외부용 호환 API" (ReactFabric.js가 재노출)│
│    findNodeHandle / findHostInstance_DEPRECATED                        │
│    dispatchCommand / sendAccessibilityEvent                            │
│    └─ public instance → (RN 제공 헬퍼) → shadow node / nativeTag       │
├──────────────────────────────────────────────────────────────────────┤
│  ReactFabricComponentTree.js  "내부 배선용" (이벤트·DevTools)           │
│    getInstanceFromNode  : Instance(node) → fiber                       │
│    getNodeFromInstance  : fiber → public instance                      │
│    getFiberCurrentPropsFromNode : Instance → 커밋된 props              │
├──────────────────────────────────────────────────────────────────────┤
│  ReactNativeFiberInspector.js "DevTools 좌표 역추적" (__DEV__ 전용)     │
│    getInspectorDataForInstance     : fiber → owner 계층 + props        │
│    getInspectorDataForViewAtPoint  : (x,y) → 노드 → fiber → 계층       │
└──────────────────────────────────────────────────────────────────────┘
                         │ 셋 모두 결국 canonical 을 경유
                         ▼
         ReactFiberConfigFabric.js  ──  canonical / getPublicInstance
```

RN이 직접 제공하는 헬퍼들(`react-native/Libraries/ReactPrivate/ReactNativePrivateInterface`)도 매핑의 일부다. public instance는 RN 측 `createPublicInstance`가 만들고, 그 함수가 `nativeTag`·`viewConfig`·`internalInstanceHandle`·shadow node를 클로저로 붙잡는다. 그래서 거꾸로 `getNodeFromPublicInstance`·`getNativeTagFromPublicInstance`·`getInternalInstanceHandleFromPublicInstance`로 public instance에서 그 셋을 다시 꺼낼 수 있다. 렌더러는 이 헬퍼들을 import해서 쓸 뿐, 구현은 RN 쪽에 있다.

## 동작 흐름

### 흐름 1 — `findNodeHandle(ref)`가 정수 태그를 찾기까지

`findNodeHandle`은 여러 형태의 입력(이미 숫자, Fabric public instance, 클래스 컴포넌트 인스턴스)을 모두 받아 결국 하나의 정수 태그로 환원한다. 입력 형태별로 빠른 경로가 차례로 걸려 있다.

```
 findNodeHandle(componentOrHandle)
      │
      ├─ null/undefined ?            → return null
      │
      ├─ typeof === 'number' ?       → 이미 핸들. 그대로 return
      │
      ├─ .canonical.nativeTag 있나?  → Fabric instance. canonical.nativeTag return
      │     (Instance 를 직접 넘긴 경우)
      │
      ├─ getNativeTagFromPublicInstance(x) → 값 있으면 return
      │     (public instance 를 넘긴 흔한 경우 — RN 헬퍼)
      │
      └─ 그 외(클래스 컴포넌트 등):
              findHostInstance(componentOrHandle)   ← reconciler 가 fiber 트리에서
              │   ( __DEV__ 면 findHostInstanceWithWarning )   가장 가까운 host fiber 탐색
              ▼
            hostInstance == null ? → return (없음)
              │
              ▼
            getNativeTagFromPublicInstance(hostInstance)  → 정수 태그
```

핵심은 마지막 갈래다. 컴포넌트 인스턴스는 host(네이티브 뷰)가 아니므로, reconciler의 `findHostInstance`가 그 fiber 아래에서 **가장 가까운 host fiber**를 찾아 내려가야 한다. 그 결과(public instance)에서 다시 태그를 뽑는다. 앞쪽 빠른 경로들은 이 비싼 트리 탐색을 건너뛰기 위한 최적화 겸 호환 처리다.

### 흐름 2 — 인스펙터: 화면 좌표 → 뷰 계층

DevTools 인스펙터에서 화면의 한 점을 탭하면, 그 좌표 아래에 어떤 컴포넌트가 있는지 계층으로 보여준다. 이 역추적이 `getInspectorDataForViewAtPoint`의 일이다.

```
 탭한 좌표 (locationX, locationY) + inspectedView(루트 public instance)
      │
      ▼
 getNodeFromPublicInstance(inspectedView)   → fabricNode (shadow node)
      │   없으면 console.error 후 종료 (host 컴포넌트가 아님)
      ▼
 nativeFabricUIManager.findNodeAtPoint(fabricNode, x, y, cb)   ← C++ 측이 적중 판정
      │
      ▼  cb(internalInstanceHandle)               ← 적중한 노드의 fiber 핸들
      │
      ├─ handle/node 없음 → 빈 frame + getInspectorDataForInstance(null) 콜백
      │
      ▼
 node = getNodeFromInternalInstanceHandle(handle)         (fiber → shadow node)
 closestInstance   = handle.stateNode.canonical.internalInstanceHandle
 closestPublicInstance = handle.stateNode.canonical.publicInstance
 nativeViewTag     = handle.stateNode.canonical.nativeTag   (deprecated)
      │
      ▼
 nativeFabricUIManager.measure(node, (x,y,w,h,pageX,pageY) => {
      getInspectorDataForInstance(closestInstance)   ← fiber → owner 계층
      callback({ ...계층, frame:{left:pageX,top:pageY,width,height}, ... })
 })
```

좌표 → 노드 적중 판정은 네이티브(C++)가 하고(`findNodeAtPoint`), 돌려준 fiber 핸들에서 다시 `canonical`을 통해 shadow node·public instance·태그를 꺼낸 뒤, `measure`로 화면상의 사각형(frame)을 측정해 콜백에 실어 보낸다. 즉 **좌표는 네이티브가 알고, 컴포넌트 계층은 fiber가 안다** — 둘을 `canonical`이 잇는다.

## 핵심 함수

### `getPublicInstance` — ref 인스턴스의 지연 생성

ref로 노출되는 public instance는 처음부터 만들지 않는다. `getPublicInstance`(host config)가 처음 요청받는 순간 만들어 `canonical`에 캐시한다.

```js
export function getPublicInstance(instance: Instance): null | PublicInstance {
  if (instance.canonical != null) {
    if (instance.canonical.publicInstance == null) {
      instance.canonical.publicInstance = createPublicInstance(
        instance.canonical.nativeTag,
        instance.canonical.viewConfig,
        instance.canonical.internalInstanceHandle,
        instance.canonical.publicRootInstance ?? null,
      );
      // This was only necessary to create the public instance.
      instance.canonical.publicRootInstance = null;
    }

    return instance.canonical.publicInstance;
  }
  ...
}
```

`publicInstance == null`일 때만 `createPublicInstance`(RN 제공)를 호출한다. 만들 때 `nativeTag`·`viewConfig`·`internalInstanceHandle`·`publicRootInstance`를 넘기는데, 이 인자들이 곧 public instance가 클로저로 붙잡는 매핑이다. 생성 직후 `publicRootInstance`를 `null`로 지우는 것이 핵심 — 그 참조는 **public instance를 만들 때만** 필요했고, 더 들고 있으면 루트 인스턴스가 메모리에 묶여 누수가 되기 때문이다.

지연 생성의 이유는 비용이다. 대부분의 host 뷰는 ref로 접근되지 않는다. 모든 뷰마다 래퍼를 미리 만들면 낭비이므로, `ref`가 실제로 읽히거나 이벤트 타깃이 될 때 비로소 만든다.

### `getInstanceFromNode` / `getNodeFromInstance` — 이벤트·DevTools의 배선

`ReactFabricComponentTree.js`의 두 함수는 이름이 헷갈리니 주의해야 한다. 여기서 "Node"는 shadow node가 아니라 **Instance 또는 public instance**를 뜻한다(웹 ComponentTree와 이름을 맞춘 잔재다).

```js
function getInstanceFromNode(node: Instance | TextInstance): Fiber | null {
  const instance: Instance = node as $FlowFixMe; // In React Native, node is never a text instance

  if (
    instance.canonical != null &&
    instance.canonical.internalInstanceHandle != null
  ) {
    return instance.canonical.internalInstanceHandle;
  }

  // $FlowFixMe[incompatible-type] DevTools incorrectly passes a fiber in React Native.
  return node;
}
```

`getInstanceFromNode`(별칭 `getClosestInstanceFromNode`)는 `Instance`를 받아 `canonical.internalInstanceHandle`, 즉 **fiber**를 돌려준다. 주석대로 DevTools가 실수로 fiber를 직접 넘기는 경우엔 `canonical`이 없어 그대로(`return node`) 통과시키는 방어 코드가 있다.

```js
function getNodeFromInstance(fiber: Fiber): PublicInstance {
  const publicInstance = getPublicInstance(fiber.stateNode);

  if (publicInstance == null) {
    throw new Error('Could not find host instance from fiber');
  }

  return publicInstance;
}
```

반대 방향인 `getNodeFromInstance`는 fiber를 받아, 그 `stateNode`(= `Instance`)에서 `getPublicInstance`로 public instance를 얻는다. 위에서 본 지연 생성이 여기서 트리거된다.

이 함수들은 사용자 API가 아니라 **내부 배선용**이다. `ReactFabricInjection.js`가 이벤트 시스템에 주입한다.

```js
setComponentTree(
  getFiberCurrentPropsFromNode,
  getInstanceFromNode,
  getNodeFromInstance,
);
```

레거시 이벤트 플러그인(`ResponderEventPlugin` 등)이 네이티브 이벤트의 타깃 fiber로부터 핸들러 props(`getFiberCurrentPropsFromNode` → `canonical.currentProps`)와 이벤트 타깃 노드를 찾을 때 이 셋을 통해 매핑을 건넌다. 이벤트 디스패치 전반은 이벤트 챕터의 영역이다.

### `findHostInstance_DEPRECATED` — public instance를 직접 반환하는 구버전 API

```js
  // For compatibility with Fabric instances
  if (
    componentOrHandle.canonical &&
    componentOrHandle.canonical.publicInstance
  ) {
    return componentOrHandle.canonical.publicInstance;
  }

  let hostInstance;
  if (__DEV__) {
    hostInstance = findHostInstanceWithWarning(
      componentOrHandle,
      'findHostInstance_DEPRECATED',
    );
  } else {
    hostInstance = findHostInstance(componentOrHandle);
  }
  ...
  return hostInstance;
```

`findNodeHandle`이 정수 태그를 돌려주는 것과 달리, `findHostInstance_DEPRECATED`는 **public instance 자체**를 돌려준다. 옛 코드가 ref 대신 이걸로 host 인스턴스를 직접 잡던 패턴을 위한 호환 API이고, 이름 그대로 권장되지 않는다. 두 함수 모두 `__DEV__`에서 render() 도중 호출되면 "render는 순수해야 한다"는 경고를 띄운다(컴포넌트 인스턴스당 한 번).

### `dispatchCommand` / `sendAccessibilityEvent` — public instance → shadow node로 명령

```js
export function dispatchCommand(handle: any, command: string, args: Array<any>) {
  const node = getNodeFromPublicInstance(handle);

  if (node != null) {
    nativeFabricUIManager.dispatchCommand(node, command, args);
  } else {
    if (__DEV__) {
      console.error(
        "dispatchCommand was called with a ref that isn't a " +
          'native component. ...',
      );
    }
  }
}
```

두 함수는 똑같은 모양이다. ref로 잡은 public instance(`handle`)에서 `getNodeFromPublicInstance`로 shadow node를 꺼내고, 있으면 `nativeFabricUIManager`에 명령(스크롤 등)·접근성 이벤트를 전달한다. node가 `null`이면 — 즉 native 컴포넌트가 아닌 ref를 받았으면 — dev 경고만 하고 조용히 무시한다. 여기서 변환의 방향은 **public instance → shadow node**이고, 그 변환은 RN이 제공한다.

### `getInspectorDataForInstance` — fiber에서 owner 계층 만들기 (DEV 전용)

`getInspectorDataForViewAtPoint`가 적중 fiber를 찾은 뒤, 그 fiber를 사람이 읽을 컴포넌트 계층으로 바꾸는 것이 이 함수다. 핵심은 owner 트리를 거슬러 오르는 부분이다.

```js
  const traverseOwnerTreeUp = function (
    hierarchy: Array<$FlowFixMe>,
    instance: Fiber,
  ): void {
    hierarchy.unshift(instance);
    const owner = instance._debugOwner;
    if (owner != null && typeof owner.tag === 'number') {
      traverseOwnerTreeUp(hierarchy, owner as any);
    } else {
      // TODO: Traverse Server Components owners.
    }
  };
```

`_debugOwner`를 따라 올라가며(부모가 아니라 **JSX를 작성한 컴포넌트** = owner) 계층 배열을 만든다. 그래서 인스펙터가 보여주는 것은 DOM 부모-자식이 아니라 "누가 이 엘리먼트를 렌더했는가"의 사슬이다. 각 계층 항목에는 `measure` 콜백이 붙는데, 이는 `findCurrentHostFiber`로 가장 가까운 host fiber를 찾아 그 `stateNode.node`(shadow node)를 `nativeFabricUIManager.measure`에 넘긴다 — 또 한 번 fiber → shadow node 변환이다.

`getInspectorDataForInstance`와 `getInspectorDataForViewAtPoint`는 모두 `if (__DEV__)` 안에서만 정의되고, production에서 `getInspectorDataForViewAtPoint`를 부르면 `throw`한다. 이 둘은 host config의 `RendererInspectionConfig`로 reconciler에 등록되어 DevTools에서 호출된다.

## 설계 포인트 / 확장점

- **`canonical`이 단일 진실 공급원(single source of truth).** 3자 매핑(node·fiber·publicInstance·nativeTag)이 한 객체에 모여 있고, Fabric의 모든 클론이 이를 공유한다. 어느 경로로 들어와도(ref·이벤트·인스펙터) 같은 매핑에 수렴하는 것은 이 구조 덕분이다.
- **지연 생성 + 즉시 참조 해제.** public instance는 필요할 때 만들고(`getPublicInstance`), 만든 뒤 `publicRootInstance`를 `null`로 끊어 누수를 막는다. "만들 때만 필요한 참조는 만든 직후 버린다"는 패턴이다.
- **방향별로 변환 주체가 다르다.** public instance ↔ shadow node/태그/handle 변환은 **RN이 제공**(`createPublicInstance`가 만든 클로저)하고, fiber ↔ instance 변환은 **렌더러가**(`canonical`·`getPublicInstance`), 좌표 → 노드 적중은 **네이티브(C++)가**(`findNodeAtPoint`) 담당한다. 경계가 명확하다.
- **Fabric 전용, 그러나 호환 잔재가 남아 있다.** 이 패키지의 ComponentTree는 `ReactFabricComponentTree.js` 하나뿐이다(구 Paper 렌더러용 별도 파일 없음). 그럼에도 `findNodeHandle`·`findHostInstance_DEPRECATED`의 `_DEPRECATED` 접미사와 `canonical.nativeTag` 빠른 경로, 인스펙터의 `nativeViewTag`(주석에 "deprecated, DevTools 호환 위해 유지")는 구 API 표면을 위한 호환 코드다. 새 코드는 ref(public instance)를 쓰고, 정수 태그 경로는 피하는 방향이다.
- **인스펙터는 `__DEV__` 전용 확장점이다.** `getInspectorDataFor*`는 dev 빌드에서만 정의되며 `RendererInspectionConfig`로 reconciler에 주입된다. production 번들에는 owner 계층 추적·`measure` 코드가 포함되지 않는다.

## 정리

React Native에서 ref·핸들·이벤트·DevTools는 모두 **public instance ↔ fiber ↔ shadow node** 3자 매핑 위에서 동작하고, 그 매듭은 host config가 만드는 `Instance.canonical`이다. `findNodeHandle`/`findHostInstance_DEPRECATED`는 다양한 입력을 빠른 경로로 환원하다 마지막엔 `findHostInstance`로 host fiber를 찾아 태그·인스턴스를 뽑고, `dispatchCommand`/`sendAccessibilityEvent`는 public instance에서 shadow node를 꺼내 네이티브에 명령을 보낸다. `ReactFabricComponentTree.js`의 `getInstanceFromNode`/`getNodeFromInstance`는 `canonical`과 `getPublicInstance`(지연 생성)를 통해 node↔fiber를 오가며 이벤트 시스템에 주입되고, `ReactNativeFiberInspector.js`는 네이티브의 좌표 적중 판정과 fiber의 owner 계층을 결합해 인스펙터 데이터를 만든다. 세 파일 모두 결국 `canonical`이라는 하나의 허브를 경유한다는 점이 이 영역을 관통하는 설계다.
