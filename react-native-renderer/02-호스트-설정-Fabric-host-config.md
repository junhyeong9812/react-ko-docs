# 02. Fabric 호스트 설정 — UIManager로 네이티브 뷰 만들기

## 무엇을 / 왜

`react-reconciler`는 화면이 DOM인지 네이티브 뷰인지 모른다. 재조정(reconciliation)으로 "무엇이 어떻게 바뀌어야 하는가"를 계산할 뿐, 실제로 뷰를 만들고 붙이고 바꾸는 일은 **호스트 설정(host config)**에 위임한다. 이 챕터가 다루는 `packages/react-native-renderer/src/ReactFiberConfigFabric.js`가 바로 그 호스트 설정의 본체다 — Fabric(React Native의 새 아키텍처) 위에서 reconciler와 네이티브 세계를 잇는 어댑터다.

핵심 질문은 세 가지다.

1. `createInstance`가 호출되면, JS 객체 하나에서 어떻게 **네이티브 shadow node**가 만들어지는가? (ViewConfig·attribute payload·`createNode`)
2. React Native는 왜 DOM처럼 "노드를 직접 수정"하지 않고, **매번 새 노드를 복제(clone)**해서 통째로 교체하는가? (persistent / no-mutation 커밋 모델)
3. reconciler가 만든 이벤트 우선순위와 Fabric의 네이티브 우선순위는 어떻게 매핑되는가? (`resolveUpdatePriority`)

이 파일은 함수가 많지만 대부분 noop이거나 단순 위임이다. 우리는 "실제로 무슨 일이 일어나는" 함수들 — 인스턴스 생성, 복제 커밋, 우선순위 변환 — 에 집중한다. host config가 reconciler 안에서 어느 슬롯에 끼워지는지는 [README](./README.md)와 reconciler 쪽 문서(`../react-reconciler/`)를 참고하라.

## 핵심 모듈 / 구조

### 호스트 설정의 합성 구조

Fabric host config는 한 파일이 모든 동작을 정의하지 않는다. reconciler가 요구하는 거대한 인터페이스를 **"지원 안 함" 모듈을 re-export** 해서 빈칸을 메우고, 자기가 실제로 구현하는 것만 직접 정의한다.

```
ReactFiberConfigFabric.js  (Fabric host config 본체)
   │
   ├─ export * from 'ReactFiberConfigWithNoMutation'   ← mutation 미지원 (shim)
   ├─ export * from 'ReactFiberConfigWithNoHydration'   ← 서버 hydration 없음
   ├─ export * from 'ReactFiberConfigWithNoScopes'
   ├─ export * from 'ReactFiberConfigWithNoTestSelectors'
   ├─ export * from 'ReactFiberConfigWithNoResources'
   ├─ export * from 'ReactFiberConfigWithNoSingletons'
   ├─ export * from './ReactFiberConfigFabricWithViewTransition'  ← VT 스텁
   │
   └─ (직접 구현) createInstance · createTextInstance ·
                  cloneInstance · replaceContainerChildren ·
                  resolveUpdatePriority · getChildHostContext · ...
```

여기서 가장 중요한 줄은 `export * from 'react-reconciler/src/ReactFiberConfigWithNoMutation'`다. 이 모듈은 `supportsMutation = false`를 내보내고, `appendChild`·`removeChild`·`commitUpdate` 같은 **mutation API를 전부 throw하는 shim**으로 채운다.

```js
// react-reconciler/src/ReactFiberConfigWithNoMutation.js
function shim(...args: any): empty {
  throw new Error(
    'The current renderer does not support mutation. ...',
  );
}
export const supportsMutation = false;
export const appendChild = shim;
export const commitUpdate = shim;
// ...
```

즉 Fabric은 의도적으로 mutation 경로를 막아둔다. 대신 뒤에서 볼 persistence 경로(`supportsPersistence = true`)를 쓴다. 이것이 ReactDOM(mutation)과 Fabric을 가르는 가장 근본적인 갈림길이다.

### nativeFabricUIManager — 네이티브로 나가는 문

파일 상단에서 전역 객체 `nativeFabricUIManager`를 구조 분해한다. 이 객체는 React가 만든 게 아니라 **C++ 네이티브 측이 JS 런타임에 주입**한 바인딩이다. shadow node를 만들고 복제하고 커밋하는 모든 "진짜 작업"이 여기 있다.

```js
const {
  createNode,
  cloneNodeWithNewChildren,
  cloneNodeWithNewChildrenAndProps,
  cloneNodeWithNewProps,
  createChildSet: createChildNodeSet,
  appendChild: appendChildNode,
  appendChildToSet: appendChildNodeToSet,
  completeRoot,
  registerEventHandler,
  unstable_DefaultEventPriority: FabricDefaultPriority,
  unstable_DiscreteEventPriority: FabricDiscretePriority,
  unstable_ContinuousEventPriority: FabricContinuousPriority,
  unstable_IdleEventPriority: FabricIdlePriority,
  unstable_getCurrentEventPriority: fabricGetCurrentEventPriority,
  suspendOnActiveViewTransition: fabricSuspendOnActiveViewTransition,
} = nativeFabricUIManager;
```

host config의 함수들은 거의 다 이 메서드들로 위임하는 얇은 래퍼다. 테스트에서 이 객체가 어떤 모양인지는 `__mocks__/.../InitializeNativeFabricUIManager.js`의 mock으로 확인할 수 있는데, `createNode`는 `{reactTag, viewName, props, children}` 형태의 평범한 객체를 돌려준다. 즉 shadow node는 JS에서 보면 불변(immutable) 트리 노드다.

### Instance 자료구조 — node + canonical

Fabric의 `Instance`는 두 부분으로 나뉜다. 이 분리가 persistent 모델의 핵심이다.

```
Instance
 ├─ node        ← shadow node 그 자체. 복제될 때마다 "새 node"로 바뀐다 (불변)
 └─ canonical   ← 모든 clone이 공유하는 안정적 핸들 (가변, 단 1개)
       ├─ nativeTag             고유 태그 (allocateTag)
       ├─ viewConfig            이 타입의 prop 검증/변환 규칙
       ├─ currentProps          커밋된 최신 props (이벤트가 참조)
       ├─ internalInstanceHandle  → fiber
       └─ publicInstance        ref로 노출되는 객체 (지연 생성)
```

```js
export type Instance = {
  // Reference to the shadow node.
  node: Node,
  // This object is shared by all the clones of the instance.
  canonical: {
    nativeTag: number,
    viewConfig: ViewConfig,
    currentProps: Props,
    internalInstanceHandle: InternalInstanceHandle,
    publicInstance: PublicInstance | null,
    publicRootInstance?: PublicRootInstance | null,
  },
};
```

`node`는 복제될 때마다 갈아끼워지지만, `canonical`은 그 인스턴스의 모든 clone이 **같은 참조를 공유**한다. 그래서 `ref`로 받은 공개 인스턴스나 이벤트 핸들러는 노드가 몇 번 복제되든 항상 같은 대상을 가리킨다. `TextInstance`는 "복제되지 않는다"는 점이 핵심이라 canonical이 없다 — 주석이 명시하듯 텍스트는 clone되지 않으므로 공유 핸들이 필요 없다.

## 동작 흐름 ① — 마운트: 엘리먼트에서 shadow node까지

`<View><Text>hi</Text></View>`를 처음 렌더한다고 하자. reconciler의 complete 단계에서 host config의 생성 함수들이 leaf부터 호출된다.

```
 (reconciler complete 단계, leaf → root)
        │
        ▼
 createTextInstance("hi")
        │  allocateTag()  → tag
        │  createNode(tag, 'RCTRawText', rootTag, {text:'hi'}, handle)
        ▼  → { node }
 createInstance('RCTText'/'View', props, container, hostCtx, handle)
        │  tag = allocateTag()
        │  viewConfig = getViewConfigForType(type)     ← 타입별 prop 스키마
        │  updatePayload = createAttributePayload(props, viewConfig.validAttributes)
        │  node = createNode(tag, viewConfig.uiViewClassName, rootTag, updatePayload, handle)
        ▼  → { node, canonical:{ viewConfig, currentProps:props, ... } }
 appendInitialChild(parent, child)
        │  appendChildNode(parent.node, child.node)    ← 네이티브 트리에 붙임
        ▼
 finalizeInitialChildren(...) → false   (커밋 시 별도 후처리 없음)
        │
        ▼
 (root 도달 → 커밋 단계로)
```

### `createInstance` — ViewConfig가 props를 거른다

```js
export function createInstance(
  type: string,
  props: Props,
  rootContainerInstance: Container,
  hostContext: HostContext,
  internalInstanceHandle: InternalInstanceHandle,
): Instance {
  const tag = allocateTag();
  const viewConfig = getViewConfigForType(type);
  // ... __DEV__: deepFreezeAndThrowOnMutationInDev(props[key]) ...
  const updatePayload = createAttributePayload(
    props,
    viewConfig.validAttributes,
  );
  const node = createNode(
    tag,                              // reactTag
    viewConfig.uiViewClassName,       // viewName
    rootContainerInstance.containerTag, // rootTag
    updatePayload,                    // props
    internalInstanceHandle,           // internalInstanceHandle
  );
  return {
    node: node,
    canonical: { nativeTag: tag, viewConfig, currentProps: props, /* ... */ },
  };
}
```

세 단계를 짚자.

- **`allocateTag()`**: 뷰마다 고유한 정수 태그를 발급한다. 카운터는 2씩 증가하는데, 파일 주석에 따르면 `% 2 === 0`이면 Fabric 태그, `% 10 === 1`이면 rootTag라서 서로 절대 겹치지 않게 설계돼 있다.
- **`getViewConfigForType(type)`**: `ReactNativeViewConfigRegistry`에서 그 타입(`'View'`, `'RCTText'` 등)의 **ViewConfig**를 가져온다. ViewConfig는 `uiViewClassName`(네이티브 클래스명)과 `validAttributes`(이 뷰가 받는 prop 스키마)를 담는다. JSX에 쓴 컴포넌트와 네이티브 뷰를 잇는 등록부다.
- **`createAttributePayload`**: 사용자 props 전체가 아니라 **`validAttributes`에 정의된 prop만** 골라 네이티브가 이해하는 payload로 변환한다. 알 수 없는 prop은 여기서 버려진다. 이 payload를 `createNode`에 넘겨 shadow node를 만든다.

`__DEV__`에서는 `deepFreezeAndThrowOnMutationInDev`로 prop 값을 깊은 동결(deep freeze)한다 — Fabric은 props를 불변으로 다루므로, 실수로 prop 객체를 mutate하면 즉시 던지게 만든다.

### `createTextInstance`와 텍스트 host context

```js
export function createTextInstance(text, rootContainerInstance, hostContext, internalInstanceHandle) {
  if (__DEV__) {
    if (!hostContext.isInAParentText) {
      console.error('Text strings must be rendered within a <Text> component.');
    }
  }
  const tag = allocateTag();
  const node = createNode(
    tag, 'RCTRawText', rootContainerInstance.containerTag, {text: text}, internalInstanceHandle,
  );
  return { node: node };
}
```

raw 텍스트는 항상 `'RCTRawText'`라는 고정 viewName으로 노드를 만든다. 여기서 `hostContext.isInAParentText`를 검사하는데, 이 값은 어디서 오는가? host context가 트리를 내려가며 "지금 `<Text>` 안인가"를 추적한다.

```js
export type HostContext = $ReadOnly<{ isInAParentText: boolean }>;

export function getChildHostContext(parentHostContext, type) {
  if (__DEV__) {
    const isInAParentText =
      type === 'AndroidTextInput' ||      // Android
      type === 'RCTMultilineTextInputView' || // iOS
      type === 'RCTSelectableText' ||
      type === 'RCTSinglelineTextInputView' ||
      type === 'RCTText' ||
      type === 'RCTVirtualText';
    if (prevIsInAParentText !== isInAParentText) {
      return {isInAParentText};
    }
  }
  return parentHostContext;
}
```

reconciler는 자식으로 내려갈 때마다 `getChildHostContext`를 불러 컨텍스트를 갱신한다. 텍스트 계열 뷰를 만나면 `isInAParentText`를 켜고, 그 안에서 raw 텍스트가 나오면 정상으로 본다. 만약 `<Text>` 바깥에서 문자열을 직접 렌더하면 위의 경고가 뜬다. 단 이 검사 전체가 `__DEV__` 한정이며, 프로덕션에서는 `getRootHostContext`가 상수 `PROD_HOST_CONTEXT = {isInAParentText: true}`를 돌려주고 분기 비용을 없앤다.

참고로 `shouldSetTextContent`는 **항상 `false`**를 반환한다. DOM 렌더러는 `<div>text</div>` 같은 경우 자식 fiber를 만들지 않고 부모에 텍스트를 직접 세팅하지만, Fabric은 그 최적화를 포기하고 모든 raw 텍스트에 별도 fiber를 만든다(추가 네이티브 뷰가 생기진 않는다). 주석에 "어느 쪽이 나은지 불분명해 보류한다"고 적혀 있다.

## 동작 흐름 ② — 업데이트: persistent(no-mutation) 커밋

여기가 Fabric의 정체성이다. DOM 렌더러는 변경된 노드를 제자리에서 수정(mutation)하지만, Fabric은 **바뀐 노드와 그 조상들을 복제해 새 트리를 만들고, 루트를 통째로 교체**한다. 이 모델을 reconciler는 `supportsPersistence = true`로 인식한다.

```
 (reconciler completeWork: 변경된 서브트리만 bottom-up 복제)
        │
        ▼
 cloneInstance(inst, type, oldProps, newProps, keepChildren, newChildSet)
        │  updatePayload = diffAttributePayloads(oldProps, newProps, validAttributes)
        │  ┌ keepChildren=true & diff=null → return inst (변경 없음, 복제 생략)
        │  ├ keepChildren=true            → cloneNodeWithNewProps(node, diff)
        │  └ keepChildren=false           → cloneNodeWithNewChildren[AndProps](...)
        ▼  → { node: clone, canonical: inst.canonical }   ← canonical은 그대로 공유
        │
 createContainerChildSet() ──▶ appendChildToContainerChildSet(set, child) (루트 자식 모음)
        │
        ▼
 finalizeContainerChildren(...) → noop
        │
        ▼  (커밋 mutation 페이즈 종료 시)
 replaceContainerChildren(container, newChildren)
        │
        ▼
 completeRoot(container.containerTag, newChildren)   ← 네이티브: 새 트리를 화면에 반영
```

### `cloneInstance` — 복제하되 canonical은 공유

```js
export function cloneInstance(instance, type, oldProps, newProps, keepChildren, newChildSet): Instance {
  const viewConfig = instance.canonical.viewConfig;
  const updatePayload = diffAttributePayloads(oldProps, newProps, viewConfig.validAttributes);
  // ... currentProps를 render 단계에서 미리 갱신(이벤트용) ...
  instance.canonical.currentProps = newProps;

  const node = instance.node;
  let clone;
  if (keepChildren) {
    if (updatePayload !== null) {
      clone = cloneNodeWithNewProps(node, updatePayload);
    } else {
      return instance;   // ← 변경 없음: 복제조차 하지 않고 원본 그대로
    }
  } else {
    // children도 바뀌는 경우 ... cloneNodeWithNewChildren / ...AndProps
  }
  return { node: clone, canonical: instance.canonical };
}
```

세 가지를 주목하자.

- **`diffAttributePayloads`**: 마운트의 `createAttributePayload`와 짝이다. 이번엔 old/new props의 **차이만** 뽑아 최소 payload를 만든다. 차이가 없고(`updatePayload === null`) 자식도 유지(`keepChildren`)면, `cloneInstance`는 **원본 인스턴스를 그대로 반환**한다 — 불필요한 네이티브 복제를 건너뛰는 최적화다.
- **canonical 공유**: 반환하는 새 객체는 `node`만 새 clone이고 `canonical: instance.canonical`로 같은 핸들을 물려준다. 그래서 ref가 가리키던 공개 인스턴스가 유지된다.
- **`currentProps`를 render 단계에서 갱신**하는 점은 주석이 "hack"이라고 인정한다. 이벤트 핸들러가 바뀌어도 커밋 단계에서 props를 갱신할 host config 훅이 아직 없어서, 어쩔 수 없이 render 단계에서 `canonical.currentProps`를 최신으로 맞춰 둔다.

`keepChildren`이 false일 때는 `passChildrenWhenCloningPersistedNodes` feature flag에 따라 자식 집합(ChildSet)을 배열로 넘길지(`cloneNodeWithNewChildrenAndProps`) 빈 자식으로 만들지(`cloneNodeWithNewChildren`) 갈린다. 같은 이유로 `createContainerChildSet`도 플래그가 켜지면 `[]`(배열), 아니면 네이티브 `createChildNodeSet()`를 쓴다.

### `replaceContainerChildren` → `completeRoot`

```js
export function finalizeContainerChildren(container, newChildren): void {
  // Noop - children will be replaced in replaceContainerChildren
}

export function replaceContainerChildren(container, newChildren): void {
  completeRoot(container.containerTag, newChildren);
}
```

복제로 만든 새 자식 집합이 준비되면, reconciler가 `replaceContainerChildren`를 한 번 호출한다. 이게 `completeRoot`로 위임되고, 네이티브 Fabric이 **새 shadow 트리를 기존 화면과 비교해 실제 뷰를 갱신**한다. 즉 React가 자식 노드를 일일이 추가/삭제하지 않는다 — 새 트리를 통째로 건네면 diff와 적용은 네이티브가 한다. `prepareForCommit`·`resetAfterCommit`이 둘 다 noop인 것도 이 모델 덕분이다(커밋 전후로 JS가 손댈 전역 상태가 없다).

숨김 처리도 같은 철학이다. `cloneHiddenInstance`는 `{style:{display:'none'}}` payload로 복제본을 만들어 Offscreen(Suspense fallback 등) 뷰를 감춘다 — mutation 대신 "감춰진 새 노드"로 교체한다.

## 핵심 함수 — 이벤트 우선순위 매핑

### `resolveUpdatePriority` — Fabric 우선순위 → reconciler 우선순위

reconciler는 자기만의 `EventPriority`(`DiscreteEventPriority` 등)로 lane을 결정한다. 하지만 "지금 이 업데이트가 어떤 우선순위인가"의 1차 근거는 네이티브에서 온다. `resolveUpdatePriority`가 둘을 잇는다.

```js
export function resolveUpdatePriority(): EventPriority {
  if (currentUpdatePriority !== NoEventPriority) {
    return currentUpdatePriority;   // ① 명시적으로 설정된 값이 있으면 그대로
  }
  const currentEventPriority = fabricGetCurrentEventPriority
    ? fabricGetCurrentEventPriority()
    : null;
  if (currentEventPriority != null) {
    switch (currentEventPriority) {   // ② Fabric 우선순위 → reconciler 우선순위
      case FabricDiscretePriority:   return DiscreteEventPriority;
      case FabricContinuousPriority: return ContinuousEventPriority;
      case FabricIdlePriority:       return IdleEventPriority;
      case FabricDefaultPriority:
      default:                       return DefaultEventPriority;
    }
  }
  return DefaultEventPriority;        // ③ 정보 없으면 Default
}
```

우선순위 결정에는 명확한 순서가 있다.

1. `setCurrentUpdatePriority`로 명시적으로 박아둔 값(`currentUpdatePriority`)이 있으면 최우선. (예: flushSync 경로)
2. 없으면 네이티브에 `fabricGetCurrentEventPriority()`로 "지금 처리 중인 이벤트의 우선순위"를 물어, Fabric 상수를 reconciler 상수로 번역한다. 탭 같은 **discrete** 입력은 높은 우선순위(즉시), 스크롤 같은 **continuous** 입력은 중간 우선순위로 매핑된다.
3. 그래도 모르면 `DefaultEventPriority`.

이 함수가 있어서 "사용자가 버튼을 누른 업데이트"와 "스크롤 중 일어난 업데이트"가 서로 다른 lane으로 들어가 동시성 스케줄링이 의미를 갖는다. 짝이 되는 이벤트 메타데이터 함수들(`resolveEventType`·`resolveEventTimeStamp`·`trackSchedulerEvent`)은 `global.event`를 읽어 현재 디스패치 중인 네이티브 이벤트의 타입·타임스탬프를 reconciler에 노출한다. 실제 이벤트 디스패치 자체는 별도 모듈(`ReactFabricEventEmitter`)의 책임이라 여기서는 다루지 않는다 — 이벤트 챕터로 넘긴다.

### microtask 지원

```js
export const supportsMicrotasks: boolean =
  typeof RN$enableMicrotasksInReact !== 'undefined' &&
  !!RN$enableMicrotasksInReact;

export const scheduleMicrotask: any =
  typeof queueMicrotask === 'function' ? queueMicrotask : scheduleTimeout;
```

`supportsMicrotasks`는 네이티브가 주입한 전역 플래그 `RN$enableMicrotasksInReact`로 켜진다. 켜져 있으면 reconciler가 동기 작업 flush를 매크로태스크(`setTimeout`) 대신 **microtask**(`queueMicrotask`)로 예약해, 이벤트 핸들러 직후 같은 tick 안에서 더 빠르고 일관되게 업데이트를 처리한다. `queueMicrotask`가 없는 런타임이면 `scheduleTimeout`(=`setTimeout`)으로 폴백한다.

## 설계 포인트 / 확장점

- **mutation vs persistence는 파일 교체가 아니라 "지원 플래그"로 갈린다.** Fabric은 `ReactFiberConfigWithNoMutation`을 re-export해 `supportsMutation=false`로 두고, 자기 파일에서 `supportsPersistence=true`와 `cloneInstance`/`completeRoot`를 직접 구현한다. reconciler는 이 두 플래그를 보고 커밋 알고리즘(제자리 수정 vs 트리 복제 교체)을 통째로 바꾼다.
- **`nativeFabricUIManager`는 런타임 주입 의존성이다.** 이 host config는 그 위의 얇은 어댑터일 뿐, shadow node 생성·복제·커밋의 실제 구현은 C++ 쪽이다. 테스트에서는 `__mocks__/.../InitializeNativeFabricUIManager.js`가 `{reactTag, viewName, props, children}` 형태로 흉내 낸다.
- **canonical / node 분리**가 persistent 모델을 가능하게 한다. node는 매 복제마다 새것이지만 canonical은 인스턴스당 하나로 공유돼, ref·이벤트·공개 인스턴스가 복제와 무관하게 안정적이다.
- **`isPrimaryRenderer = false`.** Fabric은 (옛 Paper 렌더러에 대해) secondary로 표시된다. 이 플래그는 여러 렌더러가 공존할 때 context 등의 소유권 결정에 쓰인다. 또 `warnsIfNotActing = false`라 `act()` 미사용 경고를 띄우지 않는다.
- **fork·feature flag 지점**: `passChildrenWhenCloningPersistedNodes`(ChildSet을 배열로 전달할지), `enableFragmentRefsInstanceHandles`/`enableFragmentRefsTextNodes`(Fragment ref 관련 — 이 파일의 `FragmentInstance` 구현부), 그리고 View Transition 관련 함수들이 `ReactFiberConfigFabricWithViewTransition.js`로 분리돼 re-export된다.
- **View Transition은 대부분 스텁이다.** `ReactFiberConfigFabricWithViewTransition.js`의 `measureInstance`·`hasInstanceChanged`·`restoreViewTransitionName` 등은 `__DEV__`에서 "not implemented" 경고만 내는 미구현 상태다. 실제로 동작하는 건 `applyViewTransitionName`(→ `fabricApplyViewTransitionName`), `createViewTransitionInstance`, 그리고 `startViewTransition` 정도다. `startViewTransition`은 네이티브가 transition을 시작하지 못하면(플래그 미설정 등) `mutationCallback`/`layoutCallback`을 동기로 flush하고 `null`을 반환하는 폴백 경로를 가진다 — Fabric의 VT는 아직 발전 중인 영역이라는 신호다.

## 정리

`ReactFiberConfigFabric.js`는 reconciler와 React Native 네이티브 세계를 잇는 host config다. 마운트 시 `createInstance`/`createTextInstance`가 **ViewConfig로 props를 거른 attribute payload**를 만들어 `createNode`로 네이티브 shadow node를 생성하고, 그 결과를 `{node, canonical}` 인스턴스로 감싼다. 업데이트는 DOM처럼 제자리 수정하지 않고, `cloneInstance`로 바뀐 노드와 조상을 복제한 뒤 `replaceContainerChildren → completeRoot`로 **새 트리를 통째로 커밋**하는 persistent(no-mutation) 모델을 쓴다 — `supportsMutation=false`/`supportsPersistence=true`가 그 스위치다. canonical 공유로 ref·이벤트가 복제와 무관하게 안정적이고, `resolveUpdatePriority`가 Fabric 우선순위를 reconciler 우선순위로 번역하며, `supportsMicrotasks`로 더 빠른 flush를 지원한다. 나머지 함수 대부분은 noop이거나 "지원 안 함" shim으로, 이 렌더러가 무엇을 **하지 않기로** 선택했는지를 보여준다.
