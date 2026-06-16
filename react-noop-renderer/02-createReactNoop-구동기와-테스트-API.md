# 02. createReactNoop — 호스트 없는 reconciler 구동기와 테스트 API

> React 19.3.0 (main 브랜치) 기준 · `packages/react-noop-renderer/src/createReactNoop.js`

## 무엇을 / 왜

`react-noop-renderer`는 **출력 대상(DOM·네이티브 뷰)이 없는 React 렌더러**다. 파일 첫머리 주석이 존재 이유를 그대로 말한다.

```js
/**
 * This is a renderer of React that doesn't have a render target output.
 * It is useful to demonstrate the internals of the reconciler in isolation
 * and for testing semantics of reconciliation separate from the host
 * environment.
 */
```

즉 "호스트 환경과 분리해서 재조정(reconciliation)의 의미만 테스트"하기 위한 렌더러다. 실제 화면 대신 **평범한 JavaScript 객체 트리**(`{id, type, children, ...}`)를 호스트 인스턴스로 쓴다. 이 챕터의 주인공 `createReactNoop`은 그 객체 트리를 조작하는 host config 구현체를 통째로 만들어 `react-reconciler`에 주입하고, 그 위에 테스트가 트리를 구동·검증할 수 있는 API 묶음(`ReactNoop`)을 얹어 돌려주는 **공장 함수(factory)**다.

핵심은 세 가지다.

1. reconciler는 호스트를 모른다 — host config라는 인터페이스(`createInstance`·`appendChild`·`commitUpdate`·`cloneInstance` 등)로만 바깥과 통신한다. `createReactNoop`은 이 인터페이스를 "JS 객체 조작"으로 구현한다.
2. 같은 reconciler를 **두 가지 host config**로 구동할 수 있다 — `useMutation` 플래그로 mutation 모델(DOM처럼 제자리 수정)과 persistence 모델(React Native Fabric처럼 트리 복제)을 분기한다. 이게 `ReactNoop.js` vs `ReactNoopPersistent.js` 두 진입점의 정체다.
3. 가상 시간 scheduler(`scheduler/unstable_mock`)와 묶여, 동시성 렌더링의 "조금씩 진행 → 양보"를 테스트가 결정론적으로 한 단계씩 밀어볼 수 있다.

host config 인터페이스 자체의 카탈로그는 [01장](./01-개요와-host-config.md)에서 다뤘으니, 이 챕터는 **그 구현이 어떻게 조립되어 reconciler를 구동하는가**에 집중한다.

## 핵심 모듈 / 구조

`createReactNoop(reconciler, useMutation)` 한 번 호출이 만들어 내는 것들의 관계다.

```
   ReactNoop.js                         ReactNoopPersistent.js
   createReactNoop(R, true)             createReactNoop(R, false)
   (useMutation)                        (persistence)
        │                                     │
        └──────────────┬──────────────────────┘
                       ▼
        ┌─────────────────────────────────────────────────────┐
        │  createReactNoop(reconciler, useMutation)             │
        │                                                       │
        │  ┌─ sharedHostConfig ────────────────────────────┐   │
        │  │  ...DefaultConfig (ReactFiberConfigNoop)        │  │
        │  │  createInstance / createTextInstance            │  │
        │  │  getRootHostContext / shouldSetTextContent      │  │
        │  │  scheduleMicrotask / maySuspendCommit / …       │  │
        │  └─────────────────────────────────────────────────┘ │
        │             +                                          │
        │  useMutation ? mutationHostConfig                      │
        │              : persistenceHostConfig                   │
        │   (appendChild/commitUpdate)  (cloneInstance/…)        │
        │             ▼                                          │
        │   const hostConfig = {...shared, ...분기}              │
        │   const NoopRenderer = reconciler(hostConfig) ─────────┼──▶ react-reconciler
        │                                                        │   (createContainer,
        │   const ReactNoop = { render, createRoot,              │    updateContainer,
        │     getChildrenAsJSX, flushSync, dumpTree, … }         │    flushSyncWork, …)
        └────────────────────────┬───────────────────────────────┘
                                 ▼
                            return ReactNoop      (테스트가 import)
```

`createReactNoop`은 1600여 줄짜리 함수지만 구조는 단순하다. 함수 본문 안에서 (1) host config 조각들을 정의하고, (2) `reconciler(hostConfig)`로 reconciler 인스턴스 `NoopRenderer`를 얻고, (3) 그 위에 테스트 API 객체 `ReactNoop`을 만들어 반환한다. 클로저로 잡힌 모듈 상태 몇 개가 전체를 떠받친다.

```
┌────────────────────────────────────────────────────────────────┐
│  instanceCounter     생성된 인스턴스에 부여하는 증가 id          │
│  hostUpdateCounter   commitUpdate/commitTextUpdate 호출 횟수     │
│  hostCloneCounter    cloneInstance 호출 횟수 (persistence 측정)  │
│  rootContainers      rootID → Container(JS 객체 트리의 뿌리)     │
│  roots               rootID → FiberRoot                          │
│  currentUpdatePriority / currentEventPriority   이벤트 우선순위  │
│  suspenseyThingCache  src → {status, subscriptions} 로딩 캐시    │
└────────────────────────────────────────────────────────────────┘
```

이 변수들이 클로저 안에 있으므로, `ReactNoop.js`와 `ReactNoopPersistent.js`는 `createReactNoop`을 **각각 따로 호출**해 서로 격리된 상태 집합을 갖는다.

## 동작 흐름 1 — host config 조립과 mutation/persistence 분기

가장 먼저 일어나는 일은 host config를 짜 맞추는 것이다. 세 덩어리로 나뉜다.

`sharedHostConfig`는 두 모델 공통의 구현이다. 맨 위에서 기본 fork 모듈을 펼친다.

```js
const sharedHostConfig: HostConfig = {
  rendererVersion: ReactVersion,
  rendererPackageName: 'react-noop',

  ...DefaultConfig,

  extraDevToolsConfig: null,

  getRootHostContext() {
    return NO_CONTEXT;
  },
  ...
```

`...DefaultConfig`는 `import * as DefaultConfig from './ReactFiberConfigNoop'`을 펼친 것이다. `ReactFiberConfigNoop.js`는 hydration·scopes·test-selectors·resources·singletons 같은 부가 영역을 `export *`로 모아 두는데, 거기엔 다음 두 줄도 들어 있다.

```js
// createReactNoop will overwrite these with the mutation or persistence versions.
export * from './ReactFiberConfigNoopNoMutation';
export * from './ReactFiberConfigNoopNoPersistence';
```

이 두 파일은 흥미롭다. 둘 다 모든 메서드를 **던지는 shim**으로 채운다.

```js
// ReactFiberConfigNoopNoMutation.js
function shim(...args: any): empty {
  throw new Error(
    'This entrypoint of react-noop-renderer does not support mutation. ...',
  );
}
export const supportsMutation = false;
export const appendChild = shim;
export const commitUpdate = shim;
// …
```

즉 `DefaultConfig`를 펼친 직후의 상태는 **"mutation도 persistence도 둘 다 지원 안 함"**이다. 그래서 주석이 "createReactNoop이 덮어쓴다"고 예고한 것이다. 실제 덮어쓰기는 맨 마지막 한 줄에서 일어난다.

```js
const hostConfig: HostConfig = useMutation
  ? {...sharedHostConfig, ...mutationHostConfig}
  : {...sharedHostConfig, ...persistenceHostConfig};

const NoopRenderer = reconciler(hostConfig);
```

`useMutation`이 참이면 `mutationHostConfig`를 펼쳐 `supportsMutation = true`로 켜고 `appendChild`·`commitUpdate` 같은 **제자리 수정** 메서드를 채운다. 거짓이면 `persistenceHostConfig`로 `supportsPersistence = true`와 `cloneInstance`·`replaceContainerChildren` 같은 **트리 복제** 메서드를 채운다. 켜지지 않은 쪽은 shim으로 남아, 잘못 호출되면 즉시 에러를 던진다(잘못된 빌드 조합을 테스트가 바로 알아채게).

```
        useMutation = true                 useMutation = false
   ┌──────────────────────────┐      ┌──────────────────────────┐
   │ supportsMutation = true   │      │ supportsPersistence = true│
   │ appendChild   = 구현      │      │ cloneInstance = 구현      │
   │ commitUpdate  = 구현      │      │ finalizeContainerChildren │
   │ insertBefore  = 구현      │      │ replaceContainerChildren  │
   │                           │      │                           │
   │ cloneInstance = shim ✗    │      │ appendChild   = shim ✗    │
   │ (persistence shim 잔존)   │      │ commitUpdate  = shim ✗    │
   └──────────────────────────┘      └──────────────────────────┘
     ReactNoop.js 진입점               ReactNoopPersistent.js 진입점
```

### mutation 모델: 제자리 수정

mutation 모델에서 reconciler는 커밋 단계에서 기존 인스턴스를 **직접 고친다**. `commitUpdate`가 그 핵심이다.

```js
commitUpdate(
  instance: Instance,
  type: string,
  oldProps: Props,
  newProps: Props,
): void {
  if (oldProps === null) {
    throw new Error('Should have old props');
  }
  hostUpdateCounter++;
  instance.prop = newProps.prop;
  instance.hidden = !!newProps.hidden;
  ...
}
```

같은 `instance` 객체의 필드를 새 props로 덮어쓴다. `hostUpdateCounter++`가 여기서 올라간다 — 이 카운터가 뒤의 host counter API로 이어진다. `appendChild`·`insertBefore`·`removeChild`도 모두 부모의 `children` 배열을 `splice`/`push`로 제자리 조작한다.

### persistence 모델: 트리 복제

persistence 모델에서는 인스턴스를 고치지 않고 **복제본을 만들어 갈아 끼운다**. `cloneInstance`가 그 핵심이다.

```js
function cloneInstance(
  instance, type, oldProps, newProps, keepChildren, children,
): Instance {
  ...
  const clone: Instance = {
    id: instance.id,
    type: type,
    parent: instance.parent,
    children: keepChildren ? instance.children : (children ?? []),
    text: shouldSetTextContent(type, newProps) ? computeText(...) : null,
    prop: newProps.prop,
    hidden: !!newProps.hidden,
    context: instance.context,
  };
  ...
  hostCloneCounter++;
  return clone;
}
```

원본 `instance`는 손대지 않고 새 객체를 만든다. `keepChildren`이 참이면 자식 배열을 공유하고, 아니면 넘겨받은 새 자식 집합을 쓴다. `hostCloneCounter++`로 복제 횟수를 센다. 커밋의 마지막에 `replaceContainerChildren`가 컨테이너의 `children`을 새로 만든 집합으로 통째로 교체한다. 이는 React Native Fabric이 쓰는 불변(immutable) 트리 모델을 노옵 렌더러로 흉내 낸 것이다. mutation/persistence의 의미 차이를 더 깊이 보려면 [03장](./03-mutation과-persistence-모델.md)으로.

## 동작 흐름 2 — render부터 reconciler 구동까지

테스트가 `ReactNoop.render(<App/>)`을 부르면 무슨 일이 일어나는가. 가장 짧은 경로를 따라가 보자.

```
 ReactNoop.render(element, cb)
      │
      ▼
 renderToRootWithID(element, '<default>', cb)
      │  ① getOrCreateRootContainer(rootID, ConcurrentRoot)
      │       └ rootContainers 에 없으면:
      │           container = {rootID, children:[], pendingChildren:[]}
      │           root = NoopRenderer.createContainer(container, tag, …)
      │           roots.set(rootID, root)        ← FiberRoot 생성
      │  ② root = roots.get(container.rootID)
      ▼
 NoopRenderer.updateContainer(element, root, null, cb)
      │       (= react-reconciler 진입점. element 를 FiberRoot 에 스케줄)
      ▼
 react-reconciler 가 작업을 scheduler(unstable_mock)에 등록
      │       (아직 실제로 렌더되지 않음 — 가상 시간 큐에 대기)
      ▼
 테스트가 act(...) / flushSync(...) / Scheduler.unstable_flushAll() 로
 큐를 비워야 비로소 beginWork→completeWork→commit 이 돈다
      │
      ▼
 커밋 단계가 host config(appendChild/commitUpdate 또는 cloneInstance)를
 호출 → container.children (JS 객체 트리)이 갱신됨
      ▼
 ReactNoop.getChildrenAsJSX() 로 결과 트리를 JSX 형태로 읽어 검증
```

`getOrCreateRootContainer`가 두 자료구조를 동시에 만든다는 점이 중요하다.

```js
getOrCreateRootContainer(rootID = DEFAULT_ROOT_ID, tag) {
  let root = roots.get(rootID);
  if (!root) {
    const container: Container = {
      rootID: rootID,
      pendingChildren: [],
      children: [],
    };
    rootContainers.set(rootID, container);
    root = NoopRenderer.createContainer(container, tag, null, null, false, '', …);
    roots.set(rootID, root);
  }
  return root.current.stateNode.containerInfo;
}
```

`container`는 우리가 검증할 **호스트 트리의 뿌리**(평범한 JS 객체)이고, `root`는 reconciler가 만든 **FiberRoot**다. reconciler에는 `container`를 `containerInfo`로 넘겨 둔다 — 그래서 커밋 때 host config가 받는 `parentInstance`가 바로 이 `container`다. `rootContainers`(검증용)와 `roots`(구동용)를 rootID로 짝지어 들고 있는 게 노옵 렌더러의 기본 살림이다.

`createRoot`는 같은 일을 신식 API 형태로 한다. `ConcurrentRoot`로 컨테이너를 만들고, `render`/`getChildrenAsJSX`를 가진 root 핸들을 돌려준다.

```js
createRoot(options?) {
  const container = {rootID: '' + idCounter++, pendingChildren: [], children: []};
  const fiberRoot = NoopRenderer.createContainer(container, ConcurrentRoot, …);
  return {
    _Scheduler: Scheduler,
    render(children) {
      NoopRenderer.updateContainer(children, fiberRoot, null, null);
    },
    getChildren() { return getChildren(container); },
    getChildrenAsJSX() { return getChildrenAsJSX(container); },
  };
}
```

여기서 `render`가 곧 `updateContainer` 한 줄임을 볼 수 있다. **노옵 렌더러는 자기 로직이 거의 없다** — reconciler 진입점(`createContainer`·`updateContainer`)을 호출하고, 그 결과로 갱신된 JS 트리를 읽어 주는 얇은 껍질이다. 이게 "reconciler를 격리해서 본다"는 이 패키지의 정체성이다.

## 핵심 함수

### `createInstance` — 호스트 인스턴스 = JS 객체

reconciler가 호스트 노드를 만들어야 할 때 부르는 함수다. 노옵 렌더러는 DOM 노드 대신 평범한 객체를 만든다.

```js
createInstance(type, props, rootContainerInstance, hostContext, internalInstanceHandle) {
  if (type === 'errorInCompletePhase') {
    throw new Error('Error in host config.');
  }
  ...
  const inst: Instance = {
    id: instanceCounter++,
    type: type,
    children: [],
    parent: -1,
    text: shouldSetTextContent(type, props) ? computeText(...) : null,
    prop: props.prop,
    hidden: !!props.hidden,
    context: hostContext,
  };
  ...
  Object.defineProperty(inst, 'id', {value: inst.id, enumerable: false});
  Object.defineProperty(inst, 'fiber', {value: internalInstanceHandle, enumerable: false});
  return inst;
}
```

두 가지를 눈여겨보자. 첫째, `id`·`parent`·`text`·`context`·`fiber`를 `Object.defineProperty(..., {enumerable: false})`로 **열거 불가**로 숨긴다. 이유는 주석대로 "Hide from unit tests" — 테스트가 트리를 `toEqual`로 비교할 때 이 내부 필드들이 끼어들지 않게 하려는 것이다. 그래서 `getChildrenAsJSX`가 만드는 출력엔 `prop`·`hidden`·`children` 같은 "보이는" props만 남는다. 둘째, `type === 'errorInCompletePhase'` 같은 특수 타입이 일부러 에러를 던진다 — reconciler의 에러 경로를 테스트하기 위한 약속된 트리거다(`shouldSetTextContent`의 `'errorInBeginPhase'`도 같은 용도).

### `getChildrenAsJSX` / `childToJSX` — 트리를 JSX로 환원

검증의 핵심 도구다. 노옵 트리(JS 객체)를 React 엘리먼트 형태로 되돌려, 테스트가 `<div>...</div>` 같은 JSX와 직접 비교할 수 있게 한다.

```js
function getChildrenAsJSX(root: ?(Container | Instance)) {
  const children = childToJSX(getChildren(root), null);
  if (children === null) return null;
  if (isArray(children)) {
    return createJSXElementForTestComparison(REACT_FRAGMENT_TYPE, {children});
  }
  return children;
}
```

실제 변환은 `childToJSX`가 재귀로 한다. 인스턴스면 `{prop, hidden?, src?, children?}`만 추려 가짜 엘리먼트로 만들고, 텍스트면 문자열을 그대로 쓰되 `hidden`이면 빈 문자열로 환원한다.

```js
if (isArray(child.children)) {
  // This is an instance.
  const instance: Instance = child as any;
  const children = childToJSX(instance.children, instance.text);
  const props = {prop: instance.prop} as any;
  if (instance.hidden) props.hidden = true;
  if (instance.src) props.src = instance.src;
  if (children !== null) props.children = children;
  return createJSXElementForTestComparison(instance.type, props);
}
```

`createJSXElementForTestComparison`은 `$$typeof: REACT_ELEMENT_TYPE`를 가진 객체를 직접 만든다 — 진짜 `React.createElement` 대신, 비교에 필요한 최소 형태만 갖춘 "테스트 비교용 엘리먼트"다. 참고로 옛 `getChildren`/`getPendingChildren`은 이제 던지는 함수로 막혀 있고("bad performance when used with `expect()`"), 대신 `getChildrenAsJSX` 사용을 강제한다. 깊은 fiber 구조를 `toEqual`로 비교하면 불일치 시 성능이 끔찍해지기 때문이다.

### `flushSync` — 동기 강제 비우기

`flushSync`는 스케줄된 작업을 즉시 동기로 처리한다. legacy 모드 여부로 두 갈래다.

```js
function flushSync<R>(fn: () => R): ?R {
  ...
  if (disableLegacyMode) {
    const previousTransition = ReactSharedInternals.T;
    const preivousEventPriority = currentEventPriority;
    try {
      ReactSharedInternals.T = null;
      currentEventPriority = DiscreteEventPriority;
      if (fn) return fn();
      else return undefined;
    } finally {
      ReactSharedInternals.T = previousTransition;
      currentEventPriority = preivousEventPriority;
      NoopRenderer.flushSyncWork();
    }
  } else {
    return NoopRenderer.flushSyncFromReconciler(fn);
  }
}
```

신식 경로(`disableLegacyMode`)는 `fn`을 도는 동안 우선순위를 `DiscreteEventPriority`로 올리고 transition을 끈 뒤, `finally`에서 `flushSyncWork()`로 밀린 동기 작업을 끝까지 비운다. `currentEventPriority`를 잠깐 바꿨다 원복하는 패턴은 `idleUpdates`·`unstable_runWithPriority`에서도 똑같이 쓰인다 — reconciler에 "이 업데이트의 우선순위는 무엇"인지를 host config의 `resolveUpdatePriority`를 통해 알려 주기 위해서다.

```js
resolveUpdatePriority() {
  if (currentUpdatePriority !== NoEventPriority) {
    return currentUpdatePriority;
  }
  return currentEventPriority;
}
```

### host counter — 커밋 작업량 측정

reconciler가 "불필요한 일을 하지 않는다"를 검증하려면, 호스트 변경 횟수를 세어야 한다. 그 도구가 host counter다.

```js
startTrackingHostCounters(): void {
  hostUpdateCounter = 0;
  hostCloneCounter = 0;
},

stopTrackingHostCounters() {
  const result = useMutation
    ? {hostUpdateCounter}
    : {hostCloneCounter};
  hostUpdateCounter = 0;
  hostCloneCounter = 0;
  return result;
},
```

`start`로 0에서 시작하고, 그 사이 `commitUpdate`/`cloneInstance`가 카운터를 올리고, `stop`이 합계를 돌려준다. **mutation 빌드면 `hostUpdateCounter`, persistence 빌드면 `hostCloneCounter`**를 반환한다는 점이 두 모델의 차이를 그대로 드러낸다 — mutation은 "몇 번 수정했나", persistence는 "몇 번 복제했나"가 작업량의 척도이기 때문이다.

### suspensey-thing — 커밋 일시중단의 모형

동시성 React는 리소스(이미지 등)가 준비될 때까지 커밋을 미룰 수 있다. 노옵 렌더러는 `'suspensey-thing'`이라는 가짜 타입과 `src` prop으로 이 메커니즘을 모형화한다. `preloadInstance`가 캐시에 `pending` 레코드를 만들고, `suspendInstance`가 아직 안 끝난 것에 구독을 건다.

```js
function suspendInstance(state, instance, type, props): void {
  const src = props.src;
  if (type === 'suspensey-thing' && typeof src === 'string') {
    const record = suspenseyThingCache.get(src);
    ...
    } else if (record.status === 'pending') {
      state.pendingCount++;
      if (record.subscriptions === null) record.subscriptions = [];
      record.subscriptions.push(state);
    }
  } ...
}
```

`pendingCount`가 0보다 크면 `waitForCommitToBeReady`가 "커밋을 보류하라"는 콜백을 돌려준다. 테스트가 `ReactNoop.resolveSuspenseyThing(src)`를 부르면 레코드가 `fulfilled`로 바뀌고, 구독들의 `pendingCount`를 하나씩 내려 0이 되는 순간 보류했던 `commit()`을 실행한다. 즉 **테스트가 "리소스 로딩 완료" 시점을 직접 제어**해 일시중단 커밋의 경계를 검증할 수 있다.

### `dumpTree` — 디버깅용 트리 덤프

`dumpTree`는 호스트 인스턴스 트리와 fiber 트리를 한꺼번에 콘솔에 찍는다. `logHostInstances`가 `container.children`을 들여쓰기로 출력하고, `logFiber`가 `root.current`부터 `child`/`sibling`을 재귀로 따라가며 fiber 트리를 그린다. 검증용이라기보단 테스트가 막혔을 때 트리 상태를 눈으로 보려는 진단 도구다.

## 설계 포인트 / 확장점

- **fork는 "파일 교체"가 아니라 "인자 분기"다.** scheduler의 `forks/`처럼 파일을 갈아 끼우는 대신, 여기선 같은 `createReactNoop`을 `useMutation` 인자만 바꿔 두 번 호출한다(`ReactNoop.js`는 `true`, `ReactNoopPersistent.js`는 `false`). reconciler는 동일하고 host config만 달라진다 — host config가 reconciler와 호스트를 가르는 경계임을 가장 선명하게 보여 주는 예다.
- **shim으로 잘못된 조합을 빨리 깨뜨린다.** `ReactFiberConfigNoopNoMutation`/`NoPersistence`의 던지는 shim 덕에, persistence 빌드에서 실수로 `appendChild`가 호출되면 즉시 명확한 에러가 난다. "지원 안 하는 경로는 조용히 무시"가 아니라 "시끄럽게 실패"하는 테스트 친화적 설계다.
- **가상 시간 scheduler 연동.** 맨 위에서 `import * as Scheduler from 'scheduler/unstable_mock'`을 쓴다. 그래서 `expire = Scheduler.unstable_advanceTime`, `flushExpired = Scheduler.unstable_flushExpired`, `flushNextYield`(→ `unstable_flushNumberOfYields(1)` + `unstable_clearLog`)처럼 **테스트가 시간을 손으로 흘려보내고 양보 단위로 작업을 밀 수 있다**. 실제 타이머에 의존하지 않으므로 동시성 동작을 결정론적으로 재현한다. mock scheduler의 내부는 [scheduler 03장](../scheduler/03-최소힙과-fork-구조.md)을 참고하라.
- **`enumerable: false`로 비교 노이즈 제거.** 내부 필드를 열거 불가로 숨기는 패턴이 인스턴스 생성 전반에 일관되게 적용된다. 테스트가 트리를 직렬화·비교할 때 구현 디테일이 새지 않게 하는 의도적 장치다.
- **`act`는 더 이상 여기서 제공되지 않는다(주의).** `ReactNoop.js`의 export 목록에 `act`가 들어 있지만, `createReactNoop`이 반환하는 `ReactNoop` 객체에는 `act` 속성이 **정의돼 있지 않다** — 따라서 그 이름의 export는 실제로 `undefined`로 풀린다. 현재 테스트가 쓰는 정식 `act`는 `packages/internal-test-utils/ReactInternalTestUtils.js`가 `internalAct`에서 re-export하는 쪽이다. 노옵 렌더러로 동시성 트리를 비울 때는 보통 이 `act`(또는 `Scheduler.unstable_flushAll` 류)를 쓴다. 이 챕터를 읽으며 "`ReactNoop.act`가 어디 정의돼 있지?"를 찾다 헷갈리지 않도록 짚어 둔다.

## 정리

`createReactNoop(reconciler, useMutation)`은 **호스트 없는 reconciler 구동기를 찍어 내는 공장**이다. `sharedHostConfig`에 mutation 또는 persistence 조각을 합쳐 host config를 완성하고, `reconciler(hostConfig)`로 `NoopRenderer`를 얻은 뒤, 그 위에 `render`·`createRoot`·`getChildrenAsJSX`·`flushSync`·host counter·suspensey-thing·`dumpTree` 같은 테스트 API를 얹어 돌려준다. `useMutation`이 `ReactNoop.js`(제자리 수정)와 `ReactNoopPersistent.js`(트리 복제) 두 진입점을 가른다. 호스트 인스턴스는 평범한 JS 객체이고 내부 필드는 열거 불가로 숨겨, `getChildrenAsJSX`가 깔끔한 JSX로 환원해 검증을 돕는다. 시간은 `scheduler/unstable_mock`으로 가상화되어, 동시성 렌더링의 진행·양보를 테스트가 한 단계씩 결정론적으로 밀어볼 수 있다. 한마디로 이 패키지는 **reconciler를 호스트 환경에서 떼어 내 현미경 아래 올려놓는 장치**다.
