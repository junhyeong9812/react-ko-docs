# 01. 실제 호스트 없는 host config 구현

> React 19.3.0 (main 브랜치) 기준 · `packages/react-test-renderer/src/ReactFiberConfigTestHost.js`

## 무엇을 / 왜

`react-reconciler`는 Fiber 트리를 재조정(reconciliation)하고 커밋(commit)하는 "두뇌"지만, 화면에 실제로 무언가를 그리는 일은 직접 하지 않는다. 노드를 만들고·붙이고·지우고·텍스트를 갱신하는 **호스트 조작**은 전부 *host config*라는 인터페이스 뒤로 위임된다. `react-dom`은 이 인터페이스를 DOM API(`document.createElement`, `appendChild` 등)로 채우고, `react-native-renderer`는 네이티브 브리지로 채운다.

`react-test-renderer`는 이 인터페이스를 **DOM도 네이티브도 없이 평범한 JavaScript 객체와 배열로** 채운다. `createInstance`는 `document.createElement` 대신 `{type, props, children: [], tag: 'INSTANCE'}` 같은 plain object를 반환하고, `appendChild`는 진짜 DOM 트리 대신 `parent.children` 배열에 `push`한다. 그 결과 브라우저나 시뮬레이터 없이도 React 컴포넌트를 끝까지 렌더링해, 결과 트리를 JSON으로 스냅샷 테스트할 수 있다.

이 챕터는 그 host config 한 파일(`ReactFiberConfigTestHost.js`)이 reconciler의 요구사항을 **어떻게 최소한으로, 그리고 어디를 의도적으로 비워서(no-op·shim)** 충족하는지를 본다. 즉 "렌더러를 만든다는 게 코드 레벨에서 무슨 뜻인가"를 가장 단순한 구현으로 읽는 챕터다.

## host config 경계 — reconciler는 이 파일을 어떻게 찾는가

먼저 이 파일이 reconciler에 어떻게 연결되는지 짚어야 한다. reconciler 내부 코드는 항상 추상 모듈 `react-reconciler/src/ReactFiberConfig.js`에서 host 함수를 import한다. 이 파일은 **빌드 시점에 fork로 교체**되는 진입점이다(런타임 `if` 분기가 아니다).

```
                        빌드 시 fork 치환
  react-reconciler 코드 ─────────────────────────────┐
    import {createInstance, appendChild, ...}         │
    from 'react-reconciler/src/ReactFiberConfig'      │
                                                       ▼
                       scripts/shared/inlinedHostConfigs.js
                       shortName: 'test' → forks/ReactFiberConfig.test.js
                                                       │
                                                       ▼
   ┌────────────────────────────────────────────────────────────────┐
   │  forks/ReactFiberConfig.test.js                                  │
   │    export * from 'react-test-renderer/src/ReactFiberConfigTestHost'│  ← 이 챕터
   │    export * from 'react-client/src/ReactClientConsoleConfigPlain' │
   └────────────────────────────────────────────────────────────────┘
```

`forks/ReactFiberConfig.test.js`는 단 두 줄로, 호스트 조작 전부를 `ReactFiberConfigTestHost.js`에서 그대로 re-export한다. 즉 reconciler가 `createInstance(...)`를 부르면 실제로는 우리가 읽을 이 파일의 함수가 실행된다. DOM 빌드라면 같은 자리에 `ReactFiberConfig.dom.js`가 들어갔을 것이다 — host config의 본질은 "교체 가능한 한 장의 슬롯"이라는 점이다. 이 경계는 [scheduler 모듈](../scheduler/README.md)이 reconciler 아래에 끼는 것과는 다른 축으로, reconciler의 *위*가 아니라 *아래*(출력단)를 갈아끼우는 구조다.

## 핵심 타입 / 모듈

이 host config가 다루는 "노드"는 단 세 종류의 plain object다. DOM의 Element/Text/Document에 각각 대응한다.

```
┌─────────────────────────────────────────────────────────────────┐
│  Container  (tag: 'CONTAINER')          ← 루트. DOM의 document 격 │
│    children: Array<Instance | TextInstance>                       │
│    createNodeMock: Function             ← 사용자 제공 mock 훅      │
│                                                                   │
│  Instance   (tag: 'INSTANCE')           ← 호스트 엘리먼트 (<div>) │
│    type: string          props: Object                            │
│    children: Array<...>  isHidden: boolean                        │
│    internalInstanceHandle: Object   ← 대응하는 Fiber              │
│    rootContainerInstance: Container                               │
│                                                                   │
│  TextInstance (tag: 'TEXT')             ← 텍스트 노드             │
│    text: string          isHidden: boolean                        │
└─────────────────────────────────────────────────────────────────┘
```

`Instance | TextInstance`는 그대로 `PublicInstance`(ref가 가리키는 공개 인스턴스)이자 `HydratableInstance`로도 타입 별칭된다. `tag` 문자열 필드가 세 종류를 런타임에 구분하는 유일한 식별자다 — `instanceof` 대신 `switch (inst.tag)`로 분기한다.

파일 상단의 메타 export도 host config 계약의 일부다.

```js
export const rendererPackageName = 'react-test-renderer';
export const isPrimaryRenderer = false;
export const warnsIfNotActing = true;
export const supportsMutation = true;
```

- `isPrimaryRenderer = false` — 이 렌더러는 "주 렌더러"가 아니다. 한 페이지에 여러 렌더러가 섞일 때 context 값을 저장하는 슬롯이 둘(`_currentValue`/`_currentValue2`)인데, primary가 아닌 렌더러는 두 번째 슬롯을 쓴다. 테스트 렌더러는 보통 ReactDOM과 공존할 수 있으므로 secondary로 둔다.
- `warnsIfNotActing = true` — `act()` 밖에서 업데이트가 일어나면 경고하라는 신호. 테스트 환경이므로 켜둔다.
- `supportsMutation = true` — 아래에서 자세히 본다. "노드를 제자리에서 변경하는" mutation 모드를 쓴다는 선언이다.

## 동작 흐름 — 컴포넌트가 children 배열 트리가 되기까지

`TestRenderer.create(<App/>)`가 호출된 뒤, reconciler가 이 host config의 함수들을 어떤 순서로 부르는지 따라가 보자. 핵심은 **render 단계에서 노드를 만들고(create*) 초기 자식을 붙인 뒤(appendInitialChild), commit 단계에서 컨테이너에 꽂는(appendChildToContainer)** 두 박자다.

```
 TestRenderer.create(<App/>)
   │  container = {children: [], createNodeMock, tag: 'CONTAINER'}
   │  createContainer(container, ...) → updateContainer(element, root)
   ▼
 ── render(beginWork/completeWork) ──────────────────────────
   │  호스트 엘리먼트 Fiber를 complete 할 때마다:
   │
   │  createInstance('div', props, container, ctx, fiber)
   │     → {type:'div', props, children:[], isHidden:false, tag:'INSTANCE'}
   │
   │  appendInitialChild(divInstance, childInstance)   ← 아직 화면 밖, 트리 조립
   │     → divInstance.children.push(child)
   │
   │  finalizeInitialChildren(...) → false              ← commitMount 불필요 신호
   ▼
 ── commit(mutation 단계) ───────────────────────────────────
   │  루트 자식을 컨테이너에 삽입:
   │  appendChildToContainer(container, rootInstance)   (= appendChild)
   │     → container.children.push(rootInstance)
   ▼
 결과: container.children = [Instance 트리]
   │
   ▼  testRenderer.toJSON()
 toJSON(inst): tag로 분기해 {type, props, children} JSON 으로 직렬화
              (isHidden 인스턴스는 null 로 생략)
```

업데이트가 일어나면 mutation 모드답게 **새 트리를 만들지 않고 기존 객체를 제자리에서 고친다**.

```
 setState() → 재렌더 → commit(mutation)
   │
   ├ props만 바뀜      → commitUpdate(inst, type, old, new)
   │                       inst.type = type; inst.props = new   (객체 필드 덮어쓰기)
   ├ 텍스트 바뀜       → commitTextUpdate(textInst, old, new)
   │                       textInst.text = new
   ├ 위치 이동         → insertBefore(parent, child, before)
   │                       splice 로 빼서 before 앞에 다시 splice
   └ 삭제              → removeChild(parent, child)
                           splice 로 배열에서 제거
```

DOM 렌더러라면 같은 자리에서 `el.setAttribute`·`el.removeChild`를 부를 것을, 여기서는 전부 **배열 splice/push와 객체 필드 대입**으로 끝낸다. 이것이 "실제 호스트 없는" 구현의 전부다.

## 핵심 함수

### `createInstance` / `createTextInstance` — 노드 생성

```js
export function createInstance(
  type: string,
  props: Props,
  rootContainerInstance: Container,
  hostContext: Object,
  internalInstanceHandle: Object,
): Instance {
  return {
    type,
    props,
    isHidden: false,
    children: [],
    internalInstanceHandle,
    rootContainerInstance,
    tag: 'INSTANCE',
  };
}
```

reconciler가 호스트 엘리먼트(`<div>` 등)를 complete 할 때 부른다. 하는 일은 객체 리터럴 하나를 반환하는 것뿐이다. 주목할 두 인자: `rootContainerInstance`는 나중에 `getPublicInstance`가 `createNodeMock`을 찾아가는 통로이고, `internalInstanceHandle`은 이 객체가 가리키는 **Fiber 자신**이다 — 즉 노드↔Fiber 역참조를 여기서 심는다. `createTextInstance`는 더 단순해서 `{text, isHidden, tag:'TEXT'}`만 만든다(텍스트 노드는 container 참조도 Fiber 핸들도 보관하지 않는다).

### `appendChild` / `insertBefore` / `removeChild` — 배열로 구현한 트리 mutation

```js
export function appendChild(
  parentInstance: Instance | Container,
  child: Instance | TextInstance,
): void {
  if (__DEV__) {
    if (!isArray(parentInstance.children)) {
      console.error(
        'An invalid container has been provided. ' +
          'This may indicate that another renderer is being used in addition to the test renderer. ' +
          '(For example, ReactDOM.createPortal inside of a ReactTestRenderer tree.) ' +
          'This is not supported.',
      );
    }
  }
  const index = parentInstance.children.indexOf(child);
  if (index !== -1) {
    parentInstance.children.splice(index, 1);
  }
  parentInstance.children.push(child);
}
```

DOM의 `parent.appendChild(child)`를 배열로 옮긴 것이다. 핵심 디테일은 **push 전에 기존 위치를 먼저 제거**한다는 점이다(`indexOf` → `splice`). DOM의 `appendChild`도 이미 다른 부모에 붙어 있던 노드를 옮길 때 원래 자리에서 떼어 내는데, 그 의미를 배열 위에서 재현한 것이다. `insertBefore`는 같은 "먼저 제거 후 삽입" 패턴에 `beforeChild`의 인덱스를 찾아 그 앞에 `splice`로 끼워 넣고, `removeChild`는 인덱스를 찾아 `splice` 하나로 끝낸다.

`__DEV__` 가드의 경고가 흥미롭다. `parentInstance.children`이 배열이 아니면 — 즉 host config가 만든 노드가 아니면 — "다른 렌더러(예: ReactDOM portal)가 섞여 들어왔다"고 알린다. 테스트 렌더러 트리 안에서 `ReactDOM.createPortal`을 쓰는 것이 지원되지 않음을 잡아내는 지점이다.

컨테이너용 함수들은 별도 구현이 아니라 같은 함수의 별칭이다. Container도 Instance도 똑같이 `children` 배열을 갖기 때문에 코드를 공유할 수 있다.

```js
export const appendChildToContainer = appendChild;
export const insertInContainerBefore = insertBefore;
export const removeChildFromContainer = removeChild;
```

### `commitUpdate` / `commitTextUpdate` — 제자리 갱신 (mutation 모드)

```js
export const supportsMutation = true;

export function commitUpdate(
  instance: Instance,
  type: string,
  oldProps: Props,
  newProps: Props,
  internalInstanceHandle: Object,
): void {
  instance.type = type;
  instance.props = newProps;
}

export function commitTextUpdate(
  textInstance: TextInstance,
  oldText: string,
  newText: string,
): void {
  textInstance.text = newText;
}
```

`supportsMutation = true`는 reconciler에게 "노드를 새로 복제하지 말고 기존 노드를 제자리에서 고치는 방식으로 커밋하라"고 지시하는 플래그다(반대가 persistence 모드 — 아래 참조). 그래서 `commitUpdate`는 새 인스턴스를 만들지 않고 **같은 객체의 `type`·`props` 필드를 덮어쓴다**. ref나 다른 곳이 잡고 있던 인스턴스 참조가 그대로 유효하게 남는다. `oldProps`를 받지만 쓰지 않는다 — DOM 렌더러는 prop diff를 계산해 바뀐 속성만 건드려야 하지만, 여기서는 props 객체 통째로 교체가 곧 커밋이다.

`commitMount`·`resetTextContent`처럼 mutation 인터페이스가 요구하지만 이 호스트에서 할 일이 없는 함수는 빈 본문(no-op)으로 둔다. `finalizeInitialChildren`이 `false`를 반환하는 것과 짝인데, `false`는 "commitMount를 호출할 필요 없음"을 뜻한다.

### `getPublicInstance` 와 `createNodeMock` — ref가 가리키는 가짜 노드

이 host config에서 가장 "테스트 렌더러다운" 함수다. DOM에서는 ref가 실제 DOM 엘리먼트를 가리키지만, 여기엔 DOM이 없다. 그래서 사용자가 주입한 mock을 대신 돌려준다.

```js
export function getPublicInstance(inst: Instance | TextInstance): $FlowFixMe {
  switch (inst.tag) {
    case 'INSTANCE':
      const createNodeMock = inst.rootContainerInstance.createNodeMock;
      const mockNode = createNodeMock({
        type: inst.type,
        props: inst.props,
      });
      if (typeof mockNode === 'object' && mockNode !== null) {
        nodeToInstanceMap.set(mockNode, inst);
      }
      return mockNode;
    default:
      return inst;
  }
}
```

reconciler가 ref를 붙일 때(예: `<div ref={r} />`) 이 함수를 불러 "공개 인스턴스"를 얻는다. 호스트 엘리먼트면 `rootContainerInstance.createNodeMock`을 찾아 `{type, props}`를 넘겨 호출하고, 그 반환값을 ref에 넣는다. `createNodeMock`은 `TestRenderer.create(el, {createNodeMock})` 옵션으로 사용자가 제공한다. 기본값은 `null`만 반환하는 함수다.

```js
// ReactTestRenderer.js
const defaultTestOptions = {
  createNodeMock: function () {
    return null;
  },
};
```

즉 기본 동작은 "ref에 null이 들어간다"이고, DOM 메서드를 흉내 내야 하는 테스트라면 사용자가 `createNodeMock`으로 `{focus() {...}}` 같은 가짜 노드를 돌려주게 만든다. 반환된 mock이 객체이면 `nodeToInstanceMap`(`WeakMap`)에 `mock → inst`로 등록해 둔다. 이 역방향 매핑이 `getInstanceFromNode`에서 쓰인다 — mock 노드를 받아 그에 대응하는 Fiber(`internalInstanceHandle`)를 되찾는 통로다. 텍스트 노드 등 `INSTANCE`가 아닌 경우는 mock 없이 인스턴스 자체를 반환한다.

### `hideInstance` / `unhideInstance` — Suspense 가시성

```js
export function hideInstance(instance: Instance): void {
  instance.isHidden = true;
}
export function unhideInstance(instance: Instance, props: Props): void {
  instance.isHidden = false;
}
```

Suspense 경계가 fallback을 보여줄 때, reconciler는 일시중단된 콘텐츠를 트리에서 제거하지 않고 **숨긴다**. DOM 렌더러라면 `style.display = 'none'`을 쓰는 자리다. 테스트 호스트는 `isHidden` 불리언만 토글한다. 이 플래그는 직렬화 단계에서 의미를 가진다 — `toJSON`은 `isHidden`인 노드를 `null`로 만들어 출력에서 통째로 빼버린다(이 직렬화 동작은 [README의 toJSON 챕터](./README.md)에서 다룬다). 텍스트용 `hideTextInstance`/`unhideTextInstance`도 동일하게 `isHidden`만 건드린다.

## 설계 포인트 / 확장점

### 1) 기능 비활성을 "fork re-export"로 선언한다

이 host config의 절반 가까이는 **직접 구현이 아니라, "이 기능을 지원하지 않음"을 공용 shim 모듈에서 통째로 가져오는 것**이다.

```js
export * from 'react-reconciler/src/ReactFiberConfigWithNoPersistence';
export * from 'react-reconciler/src/ReactFiberConfigWithNoHydration';
export * from 'react-reconciler/src/ReactFiberConfigWithNoTestSelectors';
export * from 'react-reconciler/src/ReactFiberConfigWithNoMicrotasks';
export * from 'react-reconciler/src/ReactFiberConfigWithNoResources';
export * from 'react-reconciler/src/ReactFiberConfigWithNoSingletons';
```

각 `WithNo*` 모듈은 `supportsXxx = false` 상수 하나와, 그 기능에 속한 함수들을 전부 던지는 `shim`으로 채워져 있다. 예를 들어 persistence 모듈은 이렇다.

```js
// ReactFiberConfigWithNoPersistence.js
function shim(...args: any): empty {
  throw new Error(
    'The current renderer does not support persistence. ' +
      'This error is likely caused by a bug in React. ' +
      'Please file an issue.',
  );
}
export const supportsPersistence = false;
export const cloneInstance = shim;
export const createContainerChildSet = shim;
// ... 나머지도 모두 shim
```

reconciler는 `supportsPersistence`/`supportsHydration` 같은 플래그를 먼저 보고 분기하므로, 정상 경로에서 이 shim들은 **호출되지 않는다.** shim이 던지는 에러는 "지원 안 하는 기능을 reconciler 버그로 잘못 호출했다"는 안전망일 뿐이다. 이 패턴 덕분에 host config는 **자기가 켜는 기능만 직접 구현하고, 끄는 기능은 한 줄 re-export로 끈다.** 테스트 렌더러가 끄는 것:

- **Persistence** — 위에서 본 mutation 모드(`supportsMutation = true`)와 양자택일이다. mutation을 쓰므로 persistence(매 커밋마다 트리를 복제하는 모드, React Native Fabric이 사용)는 끈다.
- **Hydration** — 서버에서 온 마크업에 이어 붙이는 기능. 테스트 렌더러는 빈 컨테이너에서만 시작하므로 불필요.
- **TestSelectors / Resources / Singletons / Microtasks** — DOM 전용 고급 기능들(`<title>` 같은 hoistable 리소스, `<html>`·`<head>` 싱글톤, 마이크로태스크 스케줄링). 테스트 호스트엔 없다.

### 2) mutation vs persistence — 한 플래그가 가르는 두 세계

`supportsMutation = true` 하나가 이 렌더러의 커밋 전략 전체를 결정한다. mutation 모드에서 reconciler는 `commitUpdate`·`appendChild`·`removeChild`로 **기존 노드를 제자리에서 변형**한다. persistence 모드라면 `cloneInstance`로 매번 새 트리를 만들어 루트만 교체했을 것이다(불변 트리). 테스트 렌더러는 plain object를 그냥 고치는 게 가장 단순하므로 mutation을 택했고, 그래서 persistence 함수군 전체를 shim으로 비활성화한다. 두 모드는 동시에 켤 수 없는 배타 관계다.

### 3) view transition·suspense-commit·measure 류의 no-op 슬롯

파일 뒷부분은 비교적 최근에 추가된 인터페이스들로 채워져 있는데, 테스트 호스트에서는 대부분 **의미 있는 일을 하지 않는 슬롯**이다. 인터페이스 계약은 채우되 동작은 비운다.

```js
export function applyViewTransitionName(instance, name, className): void {
  // Noop
}
export function startViewTransition(
  suspendedState, rootContainer, transitionTypes,
  mutationCallback, layoutCallback, afterMutationCallback,
  spawnedWorkCallback, passiveCallback, errorCallback,
  blockedCallback, finishedAnimation,
): null | RunningViewTransition {
  mutationCallback();
  layoutCallback();
  // Skip afterMutationCallback(). We don't need it since we're not animating.
  spawnedWorkCallback();
  // Skip passiveCallback(). Spawned work will schedule a task.
  return null;
}
```

- **View Transition** (`applyViewTransitionName`, `startViewTransition`, `measureInstance` 등): 브라우저의 View Transition API로 애니메이션을 거는 기능. 애니메이션이 없는 테스트 호스트는 이름 지정 함수들을 전부 no-op으로 두고, `startViewTransition`은 받은 콜백들을 **그냥 동기로 즉시 호출**해 버린다 — 애니메이션 단계를 거치지 않고 변경을 바로 반영한다는 뜻이다. `measureInstance`류는 레이아웃 측정이 불가능하므로 `null`/`true`/`false` 같은 고정값을 반환한다.
- **Suspense commit 지연** (`maySuspendCommit`, `startSuspendingCommit`, `waitForCommitToBeReady` 등): 이미지·리소스가 로드될 때까지 커밋을 늦추는 기능. 테스트 호스트는 `maySuspendCommit → false`(절대 지연 안 함), `preloadInstance → true`("이미 로드됨")로 답해 **커밋을 멈추는 일이 없게** 한다.
- **Fragment instance / Form instance / Gesture** 등도 `null` 반환이나 빈 본문으로 둔 계약 충족용 슬롯이다.

이 슬롯들이 비어 있다는 사실 자체가 정보다 — 테스트 렌더러는 "DOM/브라우저에 묶인 기능(애니메이션·리소스 로딩·제스처·측정)은 시뮬레이션하지 않고, 순수한 트리 구조와 props/text 변경만 충실히 재현한다"는 설계 선택을 드러낸다.

### 4) 우선순위·타이머는 호스트 기본값으로

```js
export const scheduleTimeout = setTimeout;
export const cancelTimeout = clearTimeout;
export const noTimeout: -1 = -1;

let currentUpdatePriority: EventPriority = NoEventPriority;
export function resolveUpdatePriority(): EventPriority {
  if (currentUpdatePriority !== NoEventPriority) {
    return currentUpdatePriority;
  }
  return DefaultEventPriority;
}
```

타이머는 글로벌 `setTimeout`/`clearTimeout`을 그대로 위임하고, 이벤트 우선순위는 명시 설정이 없으면 `DefaultEventPriority`로 떨어진다. DOM 렌더러처럼 실제 이벤트 종류(클릭=Discrete 등)에서 우선순위를 끌어올 소스가 없기 때문이다. `resolveEventType`/`resolveEventTimeStamp` 등은 `null`·`-1.1`을 반환하는 자리 채우기다.

## 정리

`ReactFiberConfigTestHost.js`는 reconciler의 host config 슬롯을 **DOM 없이 plain object 세 종류(Container/Instance/TextInstance)와 배열 조작만으로** 채운 가장 단순한 렌더러 백엔드다. `createInstance`는 객체 리터럴을 만들고, `appendChild`·`insertBefore`·`removeChild`는 `children` 배열을 `push`/`splice` 하며, `commitUpdate`·`commitTextUpdate`는 `supportsMutation = true` 모드답게 기존 객체 필드를 제자리에서 덮어쓴다. ref가 가리킬 공개 인스턴스는 DOM 노드가 없으므로 사용자가 준 `createNodeMock`으로 만들고, `getInstanceFromNode`를 위해 `WeakMap`에 역참조를 심는다. 켜는 기능(mutation)만 직접 구현하고, persistence·hydration·resources·singletons 등 쓰지 않는 기능군은 `WithNo*` 모듈을 `export *`로 가져와 `supportsXxx = false` + 던지는 shim으로 비활성화하며, view transition·suspense-commit·measure 류는 인터페이스 계약만 채운 no-op 슬롯으로 남긴다. 이 파일을 읽으면 "React 렌더러를 만든다"는 것이 결국 *이 함수 집합을 호스트 환경에 맞게 채우는 일*임이 또렷해진다.
