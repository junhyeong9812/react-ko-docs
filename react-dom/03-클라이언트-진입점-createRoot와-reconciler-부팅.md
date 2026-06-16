# 03. 클라이언트 진입점 — createRoot/hydrateRoot가 reconciler를 부팅하는 길

## 무엇을 / 왜

브라우저에서 React 앱은 거의 항상 이 두 줄로 시작한다.

```js
import {createRoot} from 'react-dom/client';
createRoot(document.getElementById('root')).render(<App />);
```

이 챕터는 그 `createRoot`(와 SSR용 짝꿍 `hydrateRoot`)가 호출되면 **DOM 컨테이너 하나가 어떻게 React가 관리하는 "루트"로 바뀌는가**를 추적한다. 핵심 질문은 셋이다.

1. `createRoot(container)`는 무엇을 만들어 돌려주는가? (`RootType` 객체와 그 뒤의 `FiberRoot`)
2. 컨테이너 DOM 노드에는 어떤 표식이 박히고, 이벤트는 어떻게 한 곳에 모여 위임되는가? (`markContainerAsRoot`·`listenToAllSupportedEvents`)
3. `root.render(<App/>)`가 호출되면 그 일은 어떻게 reconciler에게 넘어가는가? (`updateContainer`)

`react-dom/client`는 사실 reconciler에 일을 위임하는 **얇은 부팅 레이어**다. 실제 렌더·커밋은 `react-reconciler`가 하고(이 챕터에서는 경계까지만 짚고 [reconciler 모듈](../react-reconciler/README.md)로 넘긴다), 이벤트 처리는 `react-dom-bindings`가 한다. 여기서는 "그 두 세계를 켜는 스위치"만 본다.

이 챕터가 따라가는 파일은 다음 여섯이다.

```
packages/react-dom/client.js                                  ← 공개 진입점 (재노출만)
packages/react-dom/src/client/ReactDOMClient.js               ← OSS 부팅 모듈
packages/react-dom/src/client/ReactDOMRoot.js                 ← createRoot/hydrateRoot 본체
packages/react-dom/src/client/ReactDOMDefaultTransitionIndicator.js  ← 기본 전환 표시기
packages/react-dom/src/client/ReactDOMClientFB.js             ← www(메타 내부) 빌드 fork
packages/react-dom/src/client/ReactDOMRootFB.js               ← www 빌드 fork (레거시 API 포함)
```

## 핵심 모듈 / 타입

먼저 진입점부터 본체까지의 파일 의존 관계를 그려 본다.

```
   import 'react-dom/client'
            │
            ▼
 ┌──────────────────────────┐   "공개 진입점 — 재노출만"
 │ react-dom/client.js       │   export {createRoot, hydrateRoot, version}
 └────────────┬─────────────┘            from './src/client/ReactDOMClient'
              ▼
 ┌──────────────────────────────────────────────────────────┐
 │ ReactDOMClient.js  (OSS 부팅 모듈)                          │
 │  · ensureCorrectIsomorphicReactVersion()  ← react/react-dom 버전 일치 검사 │
 │  · Map/Set 폴리필 검사 (__DEV__)                            │
 │  · findDOMNode → Internals.findDOMNode 노출                 │
 │  · injectIntoDevTools()  → 없으면 DevTools 설치 안내         │
 │  · createRoot·hydrateRoot·version 재export                  │
 └────────────┬─────────────────────────────────────────────┘
              ▼ (실제 구현)
 ┌──────────────────────────────────────────────────────────┐
 │ ReactDOMRoot.js                                            │
 │  · RootType / CreateRootOptions / HydrateRootOptions 타입   │
 │  · ReactDOMRoot(internalRoot)        생성자                  │
 │  · ReactDOMHydrationRoot(internalRoot) 생성자               │
 │  · .render() / .unmount() 프로토타입 메서드                 │
 │  · createRoot() / hydrateRoot() 본체                        │
 └───┬───────────────────────────────┬──────────────────────┘
     │ reconciler 경계               │ DOM bindings 경계
     ▼                               ▼
 react-reconciler              react-dom-bindings
  createContainer               markContainerAsRoot
  createHydrationContainer      listenToAllSupportedEvents
  updateContainer / Sync        isContainerMarkedAsRoot
```

`client.js`는 단 한 줄(`export {createRoot, hydrateRoot, version} from './src/client/ReactDOMClient'`)뿐이다. 공개 API 표면을 한 파일에 고정해 두고, 실제 배선은 `ReactDOMClient.js`가 한다. 이렇게 진입점과 구현을 분리하는 것이 React 패키지의 일관된 패턴이다.

`RootType`은 `render`로 돌려받는 객체의 계약이다.

```js
export type RootType = {
  render(children: ReactNodeList): void,
  unmount(): void,
  _internalRoot: FiberRoot | null,
};
```

겉으로는 `render`·`unmount` 두 메서드뿐이지만, 진짜 알맹이는 `_internalRoot`에 숨은 `FiberRoot`다. 사용자가 만지는 것은 이 얇은 래퍼이고, reconciler가 보는 것은 `_internalRoot`다.

## 동작 흐름 ① — createRoot가 컨테이너를 루트로 만드는 길

`createRoot(container, options)`의 본체를 단계로 펼치면 이렇다.

```
 createRoot(container, options)
      │
      │ 1. isValidContainer(container) 아니면 throw
      │    'Target container is not a DOM element.'
      │
      │ 2. warnIfReactDOMContainerInDEV(container)
      │    이미 루트로 쓰인 컨테이너면 DEV 경고
      │
      │ 3. options 파싱 → 기본값에서 덮어쓰기
      │      isStrictMode          ← options.unstable_strictMode
      │      identifierPrefix      ← options.identifierPrefix     (기본 '')
      │      onUncaughtError       ← options.onUncaughtError      (기본 defaultOnUncaughtError)
      │      onCaughtError         ← options.onCaughtError
      │      onRecoverableError    ← options.onRecoverableError
      │      onDefaultTransitionIndicator (flag: enableDefaultTransitionIndicator)
      │      transitionCallbacks   ← options.unstable_transitionCallbacks
      ▼
 4. root = createContainer(container, ConcurrentRoot, ...옵션들)   ── reconciler
      │     → createFiberRoot(...)  로 FiberRoot 생성
      ▼
 5. markContainerAsRoot(root.current, container)                  ── DOM bindings
      │     container.__reactContainer$xxx = HostRoot fiber
      ▼
 6. rootContainerElement 결정
      │   주석 컨테이너(COMMENT_NODE)면 부모 노드를 리스너 부착 대상으로
      ▼
 7. listenToAllSupportedEvents(rootContainerElement)              ── DOM bindings
      │     모든 네이티브 이벤트를 컨테이너에 한 번만 위임 등록
      ▼
 8. return new ReactDOMRoot(root)     ← RootType (_internalRoot = FiberRoot)
```

핵심은 4·5·7번 세 줄이다 — 이 세 줄이 "맨 DOM 노드 하나"를 "React가 소유하는 루트"로 승격시킨다.

### 1·2단계 — 컨테이너 검증과 중복 경고

```js
export function createRoot(
  container: Element | Document | DocumentFragment,
  options?: CreateRootOptions,
): RootType {
  if (!isValidContainer(container)) {
    throw new Error('Target container is not a DOM element.');
  }

  warnIfReactDOMContainerInDEV(container);
```

`isValidContainer`는 `react-dom-bindings`가 제공하며, Element·Document·DocumentFragment(설정에 따라 주석 노드)만 통과시킨다. `warnIfReactDOMContainerInDEV`는 같은 컨테이너에 `createRoot`를 두 번 부르거나 옛 `ReactDOM.render`로 쓰던 노드에 부르는 실수를 DEV에서 잡는다 — 그 판정에 쓰이는 것이 바로 5단계의 표식(`isContainerMarkedAsRoot`)이다.

### 3단계 — options 처리: 콜백·strictMode·identifierPrefix

옵션은 "없으면 기본값, 있으면 덮어쓰기" 패턴으로 하나씩 읽는다.

```js
  let onUncaughtError = defaultOnUncaughtError;
  let onCaughtError = defaultOnCaughtError;
  let onRecoverableError = defaultOnRecoverableError;
  let onDefaultTransitionIndicator = defaultOnDefaultTransitionIndicator;
  ...
  if (options !== null && options !== undefined) {
    ...
    if (options.unstable_strictMode === true) {
      isStrictMode = true;
    }
    if (options.identifierPrefix !== undefined) {
      identifierPrefix = options.identifierPrefix;
    }
    if (options.onUncaughtError !== undefined) {
      onUncaughtError = options.onUncaughtError;
    }
    ...
  }
```

세 종류의 에러 콜백이 의미가 다르다는 점이 중요하다. `onCaughtError`는 에러 경계(error boundary)가 잡은 에러, `onUncaughtError`는 아무도 안 잡아 루트까지 올라온 에러, `onRecoverableError`는 React가 스스로 복구한 에러(예: 하이드레이션 불일치)에 대한 콜백이다. 사용자가 안 주면 `react-reconciler`가 export하는 `defaultOnUncaughtError`/`defaultOnCaughtError`/`defaultOnRecoverableError`가 쓰인다 — 이들이 콘솔에 에러를 보고하는 기본 동작을 담당한다.

`identifierPrefix`는 `useId`가 만드는 ID에 붙는 접두사로, 한 페이지에 여러 React 루트가 있을 때 ID 충돌을 막는 용도다. `onDefaultTransitionIndicator`는 `enableDefaultTransitionIndicator` 플래그가 켜졌을 때만 읽는다(아래 흐름 ④).

### 4단계 — createContainer: FiberRoot 탄생

```js
  const root = createContainer(
    container,
    ConcurrentRoot,
    null,
    isStrictMode,
    concurrentUpdatesByDefaultOverride,
    identifierPrefix,
    onUncaughtError,
    onCaughtError,
    onRecoverableError,
    onDefaultTransitionIndicator,
    transitionCallbacks,
  );
```

두 번째 인자 `ConcurrentRoot`가 결정적이다. `react-dom/client`로 만든 루트는 **언제나 동시성 루트**다(`react-reconciler/src/ReactRootTags`의 `ConcurrentRoot` 태그). 옛 `LegacyRoot`는 www fork의 레거시 `render` 경로에서만 쓰인다(흐름 ⑤). reconciler 쪽 `createContainer`는 받은 옵션을 그대로 `createFiberRoot`에 넘겨 `FiberRoot` 한 개를 만든다.

```js
// react-reconciler/src/ReactFiberReconciler.js
export function createContainer(...): OpaqueRoot {
  const hydrate = false;
  const initialChildren = null;
  const root = createFiberRoot(containerInfo, tag, hydrate, initialChildren, ...);
  registerDefaultIndicator(onDefaultTransitionIndicator);
  return root;
}
```

`FiberRoot`는 트리 전체의 메타 정보(컨테이너 참조·대기 중인 lane·콜백들)를 들고 있는 객체이고, 그 `current` 필드가 트리의 뿌리 Fiber인 **HostRoot**를 가리킨다. 즉 `createContainer`가 돌아온 시점에 트리는 "껍데기만 있고 자식은 없는" 상태다 — 실제 `<App/>`은 아직 그려지지 않았다. `createRoot`는 렌더를 시작하지 않는다는 뜻이다(`hydrateRoot`와 결정적으로 다른 점, 흐름 ②).

### 5단계 — markContainerAsRoot: DOM에 박는 표식

```js
  markContainerAsRoot(root.current, container);
```

이 한 줄이 DOM 노드에 "이 노드는 이 Fiber가 소유한다"는 도장을 찍는다. 구현은 놀랄 만큼 단순하다.

```js
// react-dom-bindings/src/client/ReactDOMComponentTree.js
const internalContainerInstanceKey = '__reactContainer$' + randomKey;

export function markContainerAsRoot(hostRoot: Fiber, node: Container): void {
  node[internalContainerInstanceKey] = hostRoot;
}
```

컨테이너 DOM 노드에 `__reactContainer$<랜덤>`이라는 프로퍼티를 박고 그 값으로 HostRoot fiber를 넣는다. 랜덤 접미사는 같은 페이지의 다른 React 사본과 충돌하지 않기 위함이다. 이 표식 덕분에 나중에 이벤트가 발생했을 때 "이 DOM이 어느 React 루트에 속하는지"를 역추적할 수 있고, `isContainerMarkedAsRoot`(2단계의 중복 경고)도 이걸 본다. `unmount` 시에는 `unmarkContainerAsRoot`가 이 값을 `null`로 지운다.

### 6·7단계 — listenToAllSupportedEvents: 이벤트 위임 부팅

React는 모든 DOM 요소에 개별 리스너를 달지 않는다. 대신 **루트 컨테이너 한 곳에 모든 이벤트 타입의 리스너를 한 번만** 걸고, 실제 디스패치는 합성 이벤트(synthetic event) 시스템이 위임으로 처리한다. 그 부팅이 여기서 일어난다.

```js
  const rootContainerElement: Document | Element | DocumentFragment =
    !disableCommentsAsDOMContainers && container.nodeType === COMMENT_NODE
      ? (container.parentNode as any)
      : container;
  listenToAllSupportedEvents(rootContainerElement);
```

컨테이너가 주석 노드(`COMMENT_NODE`)면 리스너를 달 수 없으니 부모 노드를 부착 대상으로 삼는다. `listenToAllSupportedEvents`의 본체는 모든 네이티브 이벤트를 순회하며 버블·캡처 양쪽 단계로 등록한다.

```js
// react-dom-bindings/src/events/DOMPluginEventSystem.js
export function listenToAllSupportedEvents(rootContainerElement: EventTarget) {
  if (!(rootContainerElement as any)[listeningMarker]) {
    (rootContainerElement as any)[listeningMarker] = true;
    allNativeEvents.forEach(domEventName => {
      if (domEventName !== 'selectionchange') {
        if (!nonDelegatedEvents.has(domEventName)) {
          listenToNativeEvent(domEventName, false, rootContainerElement);
        }
        listenToNativeEvent(domEventName, true, rootContainerElement);
      }
    });
    ...
  }
}
```

`listeningMarker` 가드가 핵심이다 — 같은 컨테이너에 두 번 부착하지 않도록 한 번만 등록하고 플래그를 박는다. 위임이 안 되는 이벤트(`nonDelegatedEvents`, 예: `scroll`)는 캡처 단계만 달고, 나머지는 버블·캡처 둘 다 단다. `selectionchange`는 버블하지 않아 별도로 `document`에 붙인다. 이벤트 시스템의 자세한 동작은 [이벤트 시스템 챕터](../react-dom/README.md)로 넘긴다 — 여기서는 "루트를 만들 때 이벤트 위임이 켜진다"는 것만 짚는다.

### 8단계 — ReactDOMRoot 래퍼 반환

```js
  return new ReactDOMRoot(root);
```

```js
function ReactDOMRoot(internalRoot: FiberRoot) {
  this._internalRoot = internalRoot;
}
```

생성자는 `FiberRoot`를 `_internalRoot`에 담는 게 전부다. 사용자는 이 래퍼의 `render`/`unmount`만 보고, reconciler 세부에는 닿지 않는다.

## 동작 흐름 ② — hydrateRoot: 서버 HTML 위에서 부팅

`hydrateRoot`는 `createRoot`와 골격이 같지만 두 가지가 다르다. (1) `createContainer` 대신 `createHydrationContainer`를 쓰고, (2) **만든 즉시 초기 렌더(하이드레이션)를 스케줄**한다.

```js
  const root = createHydrationContainer(
    initialChildren,            // ← createRoot엔 없던, 그릴 children을 미리 받는다
    null,
    container,
    ConcurrentRoot,
    hydrationCallbacks,
    ...
    formState,                  // ← SSR 폼 상태 복원용 (hydrateRoot 전용)
  );
  markContainerAsRoot(root.current, container);
  // 주석 노드 위에선 하이드레이션이 안 되므로 컨테이너를 그대로 사용
  listenToAllSupportedEvents(container);

  return new ReactDOMHydrationRoot(root);
```

차이가 드러나는 곳은 reconciler 쪽이다. `createContainer`는 빈 껍데기만 만들고 멈추는 반면, `createHydrationContainer`는 끝에서 **초기 렌더 업데이트를 큐에 넣고 스케줄한다**.

```js
// react-reconciler/src/ReactFiberReconciler.js
export function createHydrationContainer(...): OpaqueRoot {
  const hydrate = true;
  const root = createFiberRoot(containerInfo, tag, hydrate, initialChildren, ...);
  ...
  // Schedule the initial render. In a hydration root, this is different from
  // a regular update because the initial render must match was was rendered
  // on the server.
  const current = root.current;
  let lane = requestUpdateLane(current);
  lane = getBumpedLaneForHydrationByLane(lane);
  const update = createUpdate(lane);
  update.callback = ...;
  enqueueUpdate(current, update, lane);
  startUpdateTimerByLane(lane, 'hydrateRoot()', null);
  scheduleInitialHydrationOnRoot(root, lane);
  return root;
}
```

그래서 `hydrateRoot(container, <App/>)`은 `createRoot(...).render(<App/>)`처럼 별도 `.render` 호출 없이도 곧장 작업을 시작한다 — children을 인자로 미리 받는 이유가 이것이다. 주석(`hydrate = true`)이 짚듯 초기 렌더는 일반 업데이트와 달리 "서버가 그린 HTML과 맞아야 한다"는 제약이 있어, 전용 경로(`scheduleInitialHydrationOnRoot`)를 탄다. 반환 타입도 `ReactDOMHydrationRoot`로, 일반 루트와 달리 `unstable_scheduleHydration`(특정 DOM 노드의 하이드레이션을 앞당기는 실험 API)을 추가로 갖는다.

```js
function scheduleHydration(target: Node) {
  if (target) {
    queueExplicitHydrationTarget(target);
  }
}
ReactDOMHydrationRoot.prototype.unstable_scheduleHydration = scheduleHydration;
```

## 동작 흐름 ③ — render와 unmount가 reconciler에 위임하는 길

`ReactDOMRoot`와 `ReactDOMHydrationRoot`는 **프로토타입을 공유**한다. 한 줄로 둘 다에 메서드를 단다.

```js
ReactDOMHydrationRoot.prototype.render = ReactDOMRoot.prototype.render =
  function (children: ReactNodeList): void {
    const root = this._internalRoot;
    if (root === null) {
      throw new Error('Cannot update an unmounted root.');
    }
    ...
    updateContainer(children, root, null, null);
  };
```

`render`의 알맹이는 마지막 한 줄, `updateContainer(children, root, null, null)`다. 앞의 DEV 블록은 흔한 실수(둘째 인자로 콜백·컨테이너·JSX를 넘기는 옛 습관)를 경고할 뿐이다. `_internalRoot`가 `null`이면 — 즉 이미 unmount된 루트면 — 즉시 throw한다.

`unmount`는 동기 경로다.

```js
ReactDOMHydrationRoot.prototype.unmount = ReactDOMRoot.prototype.unmount =
  function (): void {
    ...
    const root = this._internalRoot;
    if (root !== null) {
      this._internalRoot = null;
      const container = root.containerInfo;
      ...
      updateContainerSync(null, root, null, null);
      flushSyncWork();
      unmarkContainerAsRoot(container);
    }
  };
```

세 줄의 순서가 의미를 가진다. (1) `updateContainerSync(null, ...)` — children을 `null`로 동기 업데이트해 트리 전체를 언마운트(effect 정리 포함)하도록 예약하고, (2) `flushSyncWork()` — 그 작업을 즉시 끝까지 흘려보내고, (3) `unmarkContainerAsRoot(container)` — 5단계에서 박은 DOM 표식을 지운다. `_internalRoot = null`을 가장 먼저 해 두어 이후 `render`/`unmount` 재호출이 throw 또는 무시되게 만든다.

`render`(concurrent)와 `unmount`(sync)가 호출하는 `updateContainer`/`updateContainerSync`가 reconciler와의 경계다. 둘 다 결국 `updateContainerImpl`로 모인다.

```
 root.render(<App/>)            root.unmount()
        │ updateContainer            │ updateContainerSync(null, ...)
        │  (requestUpdateLane)       │  (SyncLane 고정)
        ▼                            ▼
 ┌──────────────────────────────────────────────┐
 │ updateContainerImpl(rootFiber, lane, element) │
 │   update = createUpdate(lane)                 │
 │   update.payload = {element}                  │  ← DevTools가 "element" 이름에 의존
 │   root = enqueueUpdate(rootFiber, update)     │
 │   scheduleUpdateOnFiber(root, rootFiber, lane)│  ── 여기서 reconciler 루프 진입
 │   entangleTransitions(root, rootFiber, lane)  │
 └──────────────────────────────────────────────┘
```

```js
export function updateContainer(element, container, parentComponent, callback): Lane {
  const current = container.current;
  const lane = requestUpdateLane(current);
  updateContainerImpl(current, lane, element, container, parentComponent, callback);
  return lane;
}
```

`updateContainer`는 `requestUpdateLane`으로 우선순위 lane을 정하고, `updateContainerSync`는 lane을 `SyncLane`으로 못박는다는 차이만 있다. 그 안에서 `createUpdate`로 업데이트 객체를 만들어 `element`를 payload로 싣고, `enqueueUpdate`로 HostRoot fiber의 큐에 넣은 뒤 `scheduleUpdateOnFiber`를 부른다. **이 `scheduleUpdateOnFiber` 호출이 reconciler 작업 루프의 시작점**이다 — 여기서부터 render/commit은 [react-reconciler](../react-reconciler/README.md)의 영역이고, 화면을 그리는 호스트 동작은 `ReactFiberConfigDOM`(host config)이 맡는다. client 부팅 레이어의 책임은 "이 줄까지 데려다 주는 것"으로 끝난다.

## 동작 흐름 ④ — ReactDOMClient.js의 부팅 부수 작업

`ReactDOMClient.js`는 `createRoot`/`hydrateRoot`를 재export하는 김에, 모듈이 import되는 순간 몇 가지 부팅 작업을 실행한다.

```js
import {ensureCorrectIsomorphicReactVersion} from '../shared/ensureCorrectIsomorphicReactVersion';
ensureCorrectIsomorphicReactVersion();
```

최상단에서 **react와 react-dom의 버전 일치**를 강제한다. 둘의 메이저 버전이 어긋나면 미묘한 런타임 버그 대신 명확한 에러로 일찍 죽인다. 이어 DEV에서 `Map`/`Set` 내장 타입이 있는지 확인하고(구형 브라우저 폴리필 안내), `findDOMNode`를 정의해 내부 객체에 노출한다.

```js
function findDOMNode(componentOrElement): null | Element | Text {
  return findHostInstance(componentOrElement);
}
Internals.findDOMNode = findDOMNode;
```

OSS 빌드의 `findDOMNode`는 reconciler의 `findHostInstance`로 위임하는 한 줄짜리다(공개 API에서는 19에서 사실상 폐기 경로). 같은 이름이 www fork에서는 DEV 경고와 분기를 더 갖는다(흐름 ⑤). 마지막으로 DevTools 연동을 시도한다.

```js
const foundDevTools = injectIntoDevTools();

if (__DEV__) {
  if (!foundDevTools && canUseDOM && window.top === window.self) {
    // Chrome/Firefox면 설치 링크를 콘솔에 안내
    ...
    console.info('%cDownload the React DevTools ...', 'font-weight:bold');
  }
}
```

`injectIntoDevTools`는 reconciler가 제공하며, 전역 DevTools 훅에 reconciler 정보를 등록한다.

```js
// react-reconciler/src/ReactFiberReconciler.js
export function injectIntoDevTools(): boolean {
  const internals: Object = {
    bundleType: __DEV__ ? 1 : 0,
    version: rendererVersion,
    rendererPackageName: rendererPackageName,
    currentDispatcherRef: ReactSharedInternals,
    reconcilerVersion: ReactVersion,
  };
  if (__DEV__) {
    internals.overrideHookState = overrideHookState;
    ...
  }
  ...
}
```

DevTools 확장이 설치돼 있으면 이 객체가 훅에 꽂혀 컴포넌트 트리 검사·hook 상태 덮어쓰기·Fast Refresh가 가능해진다. 반환값(설치 여부)이 `false`면 — 그리고 최상위 프레임의 Chrome/Firefox면 — 콘솔에 설치 링크를 한 줄 띄운다. `chrome-extension://`이나 `file:` 같은 예외 상황은 정규식으로 걸러 시끄럽게 굴지 않는다.

## 동작 흐름 ⑤ — 기본 전환 표시기(default transition indicator)

`ReactDOMDefaultTransitionIndicator.js`는 `enableDefaultTransitionIndicator` 플래그가 켜진 빌드에서 `onDefaultTransitionIndicator`의 기본값(`defaultOnDefaultTransitionIndicator`)을 제공한다. 이것은 **`startTransition`이 진행 중일 때 브라우저 기본 로딩 표시기를 흉내내는** 훅이다.

```js
export function defaultOnDefaultTransitionIndicator(): void | (() => void) {
  if (typeof navigation !== 'object') {
    // Navigation API가 없으면 noop.
    return;
  }
  ...
  setTimeout(startFakeNavigation, 100);

  return function () {
    isCancelled = true;
    ...
  };
}
```

원리는 브라우저의 Navigation API를 빌려 **같은 페이지로의 "가짜 내비게이션"을 일으켜** 브라우저가 자체 로딩 인디케이터를 띄우게 하는 것이다. 전환이 시작되면 가짜 내비게이션을 걸고(`navigate(url, {info: 'react-transition', history: 'replace'})`), 그 사이 브라우저는 로딩 UI를 보여 준다. 반환된 정리 함수가 전환 종료 시 리스너를 떼고 미해결 Promise를 풀어 인디케이터를 끈다. Navigation API가 없는 환경(대부분의 비-Chromium)에서는 `return`으로 즉시 noop이 된다 — 그래서 안전한 점진적 향상(progressive enhancement)이다.

## 설계 포인트 / fork 구조

- **얇은 위임 레이어.** client 부팅 코드의 거의 모든 "진짜 일"은 `react-reconciler`(트리 생성·스케줄)와 `react-dom-bindings`(표식·이벤트)로 넘어간다. `createRoot`가 직접 하는 일은 옵션 파싱과 세 번의 위임 호출(`createContainer`·`markContainerAsRoot`·`listenToAllSupportedEvents`)이 전부다.
- **createRoot는 안 그리고, hydrateRoot는 그린다.** `createContainer`는 빈 루트만 만들어 `.render`를 기다리는 반면, `createHydrationContainer`는 끝에서 초기 하이드레이션 렌더를 스케줄한다. 이 비대칭이 두 API의 사용법 차이(`createRoot().render()` vs `hydrateRoot(c, <App/>)`)를 만든다.
- **항상 ConcurrentRoot.** `react-dom/client` 경로는 예외 없이 동시성 루트다. `LegacyRoot`는 www fork의 레거시 `render`/`unmountComponentAtNode`에서만 등장한다.
- **OSS fork vs www fork.** 이 챕터의 기준은 OSS 기본 fork인 `ReactDOMClient.js`/`ReactDOMRoot.js`다. `ReactDOMClientFB.js`·`ReactDOMRootFB.js`는 **메타 내부(www) 빌드** 전용으로, `ReactDOMFB.js`가 import한다(`scripts/rollup/bundles.js`의 `react-dom/src/ReactDOMFB.js` 엔트리). 이들은 파일 자체가 다른 fork이지 런타임 `if` 분기가 아니다. www fork가 더 갖는 것:
  - **레거시 API**: `ReactDOMRootFB.js`는 `render`·`unmountComponentAtNode`·`legacyCreateRootFromDOMContainer`를 품는다(`disableLegacyMode` 플래그로 막히면 throw/경고). 이들은 `LegacyRoot` 태그로 컨테이너를 만들고 `container._reactRootContainer`에 루트를 캐싱한다.
  - **www 전용 에러 다이얼로그**: `createRoot`/`hydrateRoot`가 옵션에 `wwwOnUncaughtError`/`wwwOnCaughtError`를 끼워 넣어 메타 내부의 `ReactFiberErrorDialog`(redbox)로 에러를 보낸다.
  - **추가 표면**: `createPortal`·`flushSync`·`unstable_batchedUpdates`(19에서 사실상 noop)·`unstable_createEventHandle`·`Internals.Events` 배열 등. `findDOMNode`도 DEV에서 "render 안에서 ref 접근" 경고를 더한다.
- **프로토타입 공유로 코드 절약.** `ReactDOMRoot`와 `ReactDOMHydrationRoot`는 `render`/`unmount`를 한 줄로 공유 정의하고, 하이드레이션 루트만 `unstable_scheduleHydration`을 더한다. 두 생성자를 따로 두는 이유는 이 추가 메서드와 타입 구분 때문이다.

## 정리

`react-dom/client`의 `createRoot`는 (1) 컨테이너를 검증하고 옵션(strictMode·identifierPrefix·세 에러 콜백·전환 콜백)을 파싱한 뒤, (2) `createContainer(container, ConcurrentRoot, ...)`로 `FiberRoot`를 만들고, (3) `markContainerAsRoot`로 DOM 노드에 `__reactContainer$` 표식을 박고, (4) `listenToAllSupportedEvents`로 그 컨테이너에 모든 이벤트의 위임 리스너를 한 번 걸고, (5) `ReactDOMRoot` 래퍼를 돌려준다. 이후 `root.render(<App/>)`는 `updateContainer`로, `root.unmount()`는 `updateContainerSync(null)`+`flushSyncWork`로 reconciler에 위임하며, 둘 다 `updateContainerImpl` → `scheduleUpdateOnFiber`에서 reconciler 루프로 넘어간다. `hydrateRoot`는 `createHydrationContainer`로 초기 렌더를 즉시 스케줄한다는 점만 다르다. `ReactDOMClient.js`는 이 모든 것을 재export하면서 버전 일치 검사·DevTools 연동·findDOMNode 노출 같은 부팅 부수 작업을 곁들이고, www 빌드는 `*FB.js` fork로 레거시 API와 내부 에러 다이얼로그를 더한다.
