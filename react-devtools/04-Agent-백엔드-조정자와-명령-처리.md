# 04. Agent — 백엔드 명령 조정자

> React 19.3.0 (main 브랜치) 기준 · `react-devtools-shared/src/backend`

## 무엇을 / 왜

DevTools 백엔드(검사 대상 페이지 안에서 도는 쪽)에는 두 종류의 흐름이 교차한다.

1. **위로 올라가는 이벤트**: 페이지의 각 React 렌더러가 마운트·업데이트·언마운트할 때마다 fiber 트리 변화를 hook이 잡아 frontend(DevTools 패널)로 보고한다.
2. **아래로 내려오는 명령**: 사용자가 패널에서 요소를 클릭하거나, hook 값을 수정하거나, 하이라이트를 켜면 frontend가 backend에 "이걸 해줘"라고 요청한다.

이 두 방향이 만나는 교차로가 **`Agent`**다. `Agent`는 `bridge`(frontend↔backend 메시지 채널, [01장](./01-아키텍처-개요.md) 참조)를 한쪽에, 등록된 여러 **`RendererInterface`**(렌더러별 검사 API, [03장](./03-RendererInterface와-fiber-순회.md) 참조)를 다른 쪽에 두고 앉아, 들어온 명령을 해당 렌더러 호출로 변환한다. 동시에 in-page 하이라이트(`Highlighter`)와 리렌더 시각화(`TraceUpdates`) 같은 화면 효과의 수명도 조율한다.

이 챕터는 그 교차로의 동작을 다룬다. `inspectElement`가 frontend의 비동기 요청에서 시작해 `RendererInterface` 호출로 이어지는 길, 요소 하이라이트와 trace updates가 어떻게 켜지는지, 설정(component filter·trace updates·hook settings)이 어떻게 모든 렌더러에 퍼지는지를 따라간다. `RendererInterface` 내부(fiber 순회·dehydration)는 03장이, bridge의 직렬화는 01장이 다룬다 — 여기서는 "Agent가 그것들을 어떻게 부르는가"에 집중한다.

핵심 소스는 네 곳이다.

- `packages/react-devtools-shared/src/backend/agent.js` — Agent 본체
- `packages/react-devtools-shared/src/backend/views/Highlighter/` — in-page 하이라이트 오버레이
- `packages/react-devtools-shared/src/backend/views/TraceUpdates/` — 리렌더된 노드에 사각형을 그리는 시각화
- `packages/react-devtools-shared/src/backendAPI.js` — frontend가 비동기 요청을 만들 때 쓰는 헬퍼(요청/응답 짝맞춤)

## 핵심 모듈 / 구조

Agent를 가운데 둔 백엔드의 배치다. 한쪽엔 bridge, 다른 쪽엔 렌더러들, 그리고 Agent가 소유한 두 view 플러그인이 매달려 있다.

```
        frontend (DevTools 패널)
                 ▲ │
   bridge.send() │ │ bridge.addListener()   ← 직렬화된 메시지 채널 (01장)
                 │ ▼
        ┌────────────────────────────────────────────────┐
        │                   Agent                          │
        │  _bridge        : BackendBridge                  │
        │  _rendererInterfaces : {[rendererID]: Renderer}  │ ← 여러 렌더러 등록
        │  _persistedSelection / _persistedSelectionMatch  │ ← 리로드 후 선택 복원
        │  _isProfiling / _traceUpdatesEnabled             │
        │                                                  │
        │  (EventEmitter: traceUpdates, shutdown,          │
        │   showNativeHighlight, updateHookSettings, ...)  │
        └───┬───────────────┬──────────────────────┬───────┘
            │ 명령 위임       │ emit('traceUpdates')  │ setup*(bridge, this)
            ▼               ▼                      ▼
   ┌─────────────────┐  ┌──────────────┐   ┌──────────────────┐
   │ RendererInterface│  │ TraceUpdates │   │   Highlighter    │
   │  (렌더러별, 03장) │  │  (views/)    │   │   (views/)       │
   │  inspectElement  │  │ 리렌더 사각형  │   │ 오버레이·요소 선택 │
   │  overrideValueAt │  │ canvas 그리기 │   │ inspect 모드      │
   │  findHostInst... │  └──────────────┘   └──────────────────┘
   └─────────────────┘
```

세 가지를 먼저 못 박아 두자.

- **Agent는 라우터지 구현자가 아니다.** 거의 모든 명령 핸들러는 `rendererID`로 `_rendererInterfaces`에서 렌더러를 찾아 그 메서드를 호출하고, 결과를 `bridge.send`로 돌려보내는 얇은 위임이다. 실제 fiber 검사는 `RendererInterface`가 한다.
- **여러 렌더러가 공존한다.** 한 페이지에 `react-dom` 루트와 `react-art`, 또는 마이크로프론트엔드로 여러 React가 섞일 수 있다. `_rendererInterfaces`는 `rendererID → RendererInterface` 맵이고, 일부 명령(`getEnvironmentNames`·`setTraceUpdatesEnabled` 등)은 모든 렌더러를 순회한다.
- **view 플러그인은 Agent에 종속된다.** `Highlighter`와 `TraceUpdates`는 생성자에서 `setupHighlighter(bridge, this)`·`setupTraceUpdates(this)`로 배선된다. 이들은 bridge에서 직접 명령을 받거나(`Highlighter`), Agent의 EventEmitter 이벤트를 구독한다(`TraceUpdates`).

## 동작 흐름

### 흐름 1 — `inspectElement`: frontend 비동기 요청부터 렌더러 호출까지

사용자가 컴포넌트 트리에서 요소를 클릭하면, frontend는 그 요소의 props/state/hooks 상세를 받아와야 한다. 이건 **요청-응답**이다 — bridge는 단방향 `send`만 있으므로, frontend가 `requestID`를 붙여 보내고 같은 `requestID`가 박힌 응답을 기다리는 식으로 비동기를 흉내 낸다. 그 짝맞춤이 `backendAPI.js`에 있다.

```
[frontend]  backendAPI.inspectElement(bridge, ...)
   │  requestID = requestCounter++
   │  getPromiseForRequestID(requestID, 'inspectedElement', ...)
   │     └─ bridge.addListener('inspectedElement', onInspectedElement)
   │     └─ setTimeout(onTimeout, 10_000)   ← 타임아웃 가드
   │  bridge.send('inspectElement', {id, path, rendererID, requestID, forceFullData})
   ▼ ─ ─ ─ ─ (bridge 직렬화 → backend) ─ ─ ─ ─
[backend]   Agent.inspectElement({id, path, rendererID, requestID, ...})
   │  renderer = _rendererInterfaces[rendererID]
   │  payload = renderer.inspectElement(requestID, id, path, forceFullData)   ← 03장
   │  bridge.send('inspectedElement', payload)   ← responseID === requestID
   │  (선택 영속화 throttle: setTimeout(_persistSelection, 1000))
   ▼ ─ ─ ─ ─ (bridge 직렬화 → frontend) ─ ─ ─ ─
[frontend]  onInspectedElement(data)
   │  if (data.responseID === requestID)        ← 내 요청의 응답인가?
   │     cleanup(); resolve(data)               ← Promise 완료
   ▼
   convertInspectedElementBackendToFrontend(payload)  ← dehydrate 역변환
```

frontend 쪽 `getPromiseForRequestID`가 이 패턴의 핵심이다. 응답·shutdown·타임아웃·polling 취소 네 경로를 모두 한 Promise로 묶는다.

```js
const onInspectedElement = (data: any) => {
  if (data.responseID === requestID) {
    cleanup();
    resolve(data as T);
  }
};
const onTimeout = () => {
  cleanup();
  reject(new TimeoutError(timeoutMessage));
};
...
bridge.addListener(eventType, onInspectedElement);
bridge.addListener('shutdown', onShutdown);
...
const timeoutID = setTimeout(onTimeout, TIMEOUT_DELAY);
```

`responseID === requestID` 비교가 동시에 날아가는 여러 요청을 구분한다. bridge는 이벤트 타입(`'inspectedElement'`)만 같으면 모든 리스너에게 메시지를 뿌리므로, 각 응답이 자기 `requestID`를 들고 와야 올바른 Promise만 깨운다. `cleanup`은 성공·실패 어느 쪽이든 리스너 세 개와 `setTimeout`을 모두 해제해 누수를 막는다. `TIMEOUT_DELAY = 10_000`이라, backend가 10초 안에 답하지 않으면 `TimeoutError`로 reject된다.

backend 쪽 `Agent.inspectElement`는 정반대로 단순하다.

```js
inspectElement: InspectElementParams => void = ({
  forceFullData, id, path, rendererID, requestID,
}) => {
  const renderer = this._rendererInterfaces[rendererID];
  if (renderer == null) {
    console.warn(`Invalid renderer id "${rendererID}" for element "${id}"`);
  } else {
    this._bridge.send(
      'inspectedElement',
      renderer.inspectElement(requestID, id, path, forceFullData),
    );
    ...
  }
};
```

`rendererID`로 렌더러를 찾고, `renderer.inspectElement(...)`가 만든 payload(이 안에 `responseID: requestID`가 들어 있다 — 03장)를 그대로 `bridge.send`로 돌려보낸다. Agent는 payload의 내용물을 모른다. dehydration·`path` 부분 수화는 `RendererInterface`의 책임이고, Agent는 운반만 한다.

`inspectElement` 핸들러 뒤쪽에는 **선택 영속화** 로직이 붙어 있다. 사용자가 새 요소를 선택하면 `_persistedSelection`을 비우고, 1초 throttle된 `_persistSelection`을 예약해 현재 선택 경로를 `sessionStorage`에 저장한다. 페이지를 리로드해도 같은 요소를 다시 선택해 주려는 장치다(아래 "설계 포인트"에서 복원 쪽을 본다).

### 흐름 2 — 요소 하이라이트: frontend hover에서 in-page 오버레이까지

frontend에서 트리의 한 줄에 마우스를 올리면, 그 컴포넌트가 페이지의 어느 DOM 노드인지 사각형으로 강조해야 한다. 이건 요청-응답이 아니라 단방향 명령이다.

```
[frontend]  bridge.send('highlightHostInstance', {id, rendererID, displayName, ...})
   ▼
[backend]   Highlighter: highlightHostInstance(params)
   │  renderer = agent.rendererInterfaces[rendererID]
   │  if (!renderer.hasElementWithId(id)) → hideOverlay(agent); return
   │  nodes = renderer.findHostInstancesForElementID(id)   ← elementID → DOM 노드들
   │  (getClientRects로 보이는 노드 선별, 필요시 scrollIntoView)
   │  showOverlay(nodes, displayName, agent, hideAfterTimeout)
   ▼
   showOverlayWeb → new Overlay(agent).inspect(nodes, name)   ← DOM 위에 div 오버레이
```

여기서 Agent는 직접 등장하지 않지만 **`agent.rendererInterfaces`를 통해 렌더러 맵을 빌려 쓴다.** `Highlighter`는 `setupHighlighter(bridge, agent)`로 배선되어 bridge 명령을 자기가 직접 받지만, "elementID가 어느 DOM 노드냐"를 풀려면 Agent가 들고 있는 렌더러가 필요하다. 그래서 `agent.rendererInterfaces[rendererID].findHostInstancesForElementID(id)`를 호출한다.

반대 방향도 있다. 사용자가 패널의 "요소 선택(inspect)" 버튼을 누르면 frontend가 `startInspectingHost`를 보내고, `Highlighter`가 페이지에 포인터 리스너를 깐다. 이제 페이지에서 마우스를 움직이면:

```js
function onPointerDown(event: MouseEvent) {
  event.preventDefault();
  event.stopPropagation();
  selectElementForNode(getEventTarget(event));
}
...
const selectElementForNode = (node: HTMLElement) => {
  const match = agent.getIDForHostInstance(node, inspectOnlySuspenseNodes);
  if (match !== null) {
    bridge.send('selectElement', match.id);
  }
};
```

여기서 `agent.getIDForHostInstance(node)`가 역방향 변환(DOM 노드 → elementID)을 한다. 이건 Agent가 직접 구현한 몇 안 되는 "라우팅이 아닌" 메서드 중 하나다(아래 핵심 함수에서 본다). 매치가 나오면 `bridge.send('selectElement', id)`로 frontend에 "이 요소를 트리에서 선택해"라고 알린다 — hover와 선택이 양방향으로 동기화된다.

### 흐름 3 — trace updates: 리렌더 표시가 켜지는 길

"Highlight updates when components render" 옵션을 켜면, 리렌더된 컴포넌트의 DOM 영역에 색 사각형이 깜빡인다. 이 데이터는 **위로 올라가는 흐름**이다 — 렌더러가 커밋할 때마다 어떤 host 노드가 바뀌었는지 Agent에 알리고, Agent가 그걸 `TraceUpdates` 플러그인으로 흘린다.

```
[설정 켜기]
 frontend → bridge.send('setTraceUpdatesEnabled', true)
   ▼
 Agent.setTraceUpdatesEnabled(true)
   │  this._traceUpdatesEnabled = true
   │  setTraceUpdatesEnabled(true)          ← TraceUpdates 모듈 toggleEnabled
   │  for each renderer: renderer.setTraceUpdatesEnabled(true)  ← 렌더러도 추적 시작

[리렌더 발생 — 위로 올라가는 흐름]
 (렌더러 커밋) → agent.onTraceUpdates(nodes: Set<HostInstance>)
   │  this.emit('traceUpdates', nodes)      ← EventEmitter로 발행
   ▼
 TraceUpdates.traceUpdates(nodes)           ← initialize에서 addListener 해둠
   │  각 node의 rect 측정, count·expirationTime 갱신 (nodeToData 맵)
   │  requestAnimationFrame(prepareToDraw)
   ▼
 prepareToDraw → draw(nodeToData, agent)    ← canvas에 사각형, 만료된 건 제거
```

설정을 켜는 쪽과 데이터가 흐르는 쪽이 분리돼 있다는 게 핵심이다. `Agent.setTraceUpdatesEnabled`는 (a) 자기 플래그, (b) `TraceUpdates` 모듈의 `toggleEnabled`, (c) **모든** 렌더러의 추적을 한 번에 켠다.

```js
setTraceUpdatesEnabled: (traceUpdatesEnabled: boolean) => void =
  traceUpdatesEnabled => {
    this._traceUpdatesEnabled = traceUpdatesEnabled;
    setTraceUpdatesEnabled(traceUpdatesEnabled);   // TraceUpdates/index.js toggleEnabled
    for (const rendererID in this._rendererInterfaces) {
      const renderer = this._rendererInterfaces[rendererID as any] as any;
      renderer.setTraceUpdatesEnabled(traceUpdatesEnabled);
    }
  };
```

그 다음부터 리렌더 데이터는 EventEmitter를 타고 흐른다. 렌더러가 host 노드 집합을 Agent의 `onTraceUpdates`로 밀면, Agent는 내용을 보지 않고 `emit('traceUpdates', nodes)`만 한다. `TraceUpdates`는 `initialize(agent)`에서 이 이벤트를 구독해 둔 상태다.

```js
export function initialize(injectedAgent: Agent): void {
  agent = injectedAgent;
  agent.addListener('traceUpdates', traceUpdates);
}
```

이 **EventEmitter 간접화**가 trace updates를 하이라이트와 다르게 만든다. 하이라이트는 bridge 명령을 직접 받지만, trace updates는 Agent를 이벤트 허브로 써서 backend 내부 모듈끼리 통신한다. 덕분에 React Native처럼 canvas가 없는 환경에서는 같은 이벤트를 다른 소비자(`drawTraceUpdates`·`drawGroupedTraceUpdatesWithNames` 이벤트)가 받아 네이티브 방식으로 그릴 수 있다.

## 핵심 함수

### 생성자 — bridge 명령 배선과 view 부팅

`Agent`의 생성자가 백엔드 명령 표면 전체를 정의한다. 30개 가까운 `bridge.addListener(이벤트, this.핸들러)`가 frontend가 보낼 수 있는 모든 명령을 등록한다.

```js
bridge.addListener('inspectElement', this.inspectElement);
bridge.addListener('overrideValueAtPath', this.overrideValueAtPath);
bridge.addListener('setTraceUpdatesEnabled', this.setTraceUpdatesEnabled);
bridge.addListener('updateComponentFilters', this.updateComponentFilters);
...
setupHighlighter(bridge, this);
setupTraceUpdates(this);
bridge.send('backendInitialized');
```

마지막 세 줄이 부팅 순서를 보여준다. `setupHighlighter`·`setupTraceUpdates`로 두 view 플러그인을 배선한 뒤, **`bridge.send('backendInitialized')`로 frontend에 "준비 끝"을 알린다.** 주석대로 이 시점이면 frontend의 Store가 이미 이벤트를 가로챌 준비가 됐다고 가정한다. 핸들러들이 클래스 필드 화살표 함수(`inspectElement: ... => {}`)로 정의된 것도 중요하다 — `this` 바인딩이 인스턴스에 고정돼, `addListener`에 그대로 넘겨도 `this._rendererInterfaces`가 살아 있다.

생성자에는 하위호환 배선도 있다. `overrideContext`·`overrideHookState`·`overrideProps`·`overrideState`는 옛 standalone frontend가 쓰던 명령들로, 모두 새 `overrideValueAtPath`로 전달(forward)된다. React Native가 backend를 임베드하지만 frontend 버전은 사용자가 고르기 때문에 생긴 호환 장치다.

### `registerRendererInterface` — 렌더러 등록과 상태 동기화

렌더러가 페이지에 붙으면(hook이 새 React 인스턴스를 감지하면) 이 메서드로 Agent에 등록된다.

```js
registerRendererInterface(rendererID, rendererInterface) {
  this._rendererInterfaces[rendererID] = rendererInterface;
  rendererInterface.setTraceUpdatesEnabled(this._traceUpdatesEnabled);
  const selection = this._persistedSelection;
  if (selection !== null && selection.rendererID === rendererID) {
    rendererInterface.setTrackedPath(selection.path);
  }
}
```

단순히 맵에 넣는 게 아니라, **현재 Agent 상태를 새 렌더러에 주입한다.** trace updates가 이미 켜져 있으면 새 렌더러도 즉시 추적을 시작하고(`setTraceUpdatesEnabled`), 리로드 전 선택을 복원 중이면 그 경로를 새 렌더러가 추적하게 한다(`setTrackedPath`). 늦게 붙은 렌더러도 일관된 상태로 합류하도록 보장하는 것이다.

### `getIDForHostInstance` — DOM 노드에서 elementID로 (역방향)

Agent가 직접 구현한 핵심 변환이다. 페이지의 DOM 노드(또는 RN 노드) 하나를 받아 "어느 렌더러의 어느 elementID인가"를 찾는다. inspect 모드에서 포인터가 가리킨 노드를 트리 선택으로 잇는 데 쓰인다.

```js
// DOM 분기: 가장 깊은(가장 구체적인) 매치를 고른다
for (const rendererID in this._rendererInterfaces) {
  const renderer = this._rendererInterfaces[rendererID as any] as any;
  const nearestNode = renderer.getNearestMountedDOMNode(target as any);
  if (nearestNode !== null) {
    if (nearestNode === target) { /* 정확 매치, 즉시 종료 */ break; }
    if (bestMatch === null || bestMatch.contains(nearestNode)) {
      bestMatch = nearestNode; bestRenderer = renderer; bestRendererID = +rendererID;
    }
  }
}
```

여러 렌더러가 공존할 수 있으므로 **모든 렌더러에 물어보고 가장 깊은 매치를 채택한다.** 클릭한 노드가 정확히 React가 마운트한 노드면 즉시 그걸 쓰고(`break`), 아니면 그 노드를 포함하는 가장 가까운 조상 중 가장 깊은 것을 고른다. `bestMatch.contains(nearestNode)`가 "더 깊으면 더 좋다"는 비교다. React Native나 비-DOM 환경은 위쪽 분기에서 단순히 "매치되는 아무 렌더러나" 고른다(`getElementIDForHostInstance`). `getComponentNameForHostInstance`도 이 메서드 위에 얹혀, TraceUpdates가 사각형에 컴포넌트 이름을 띄울 때 쓴다.

### `updateComponentFilters` — 설정 전파와 선택 보존

컴포넌트 필터(특정 타입의 컴포넌트를 트리에서 숨기기)를 바꾸면 DevTools 트리가 통째로 언마운트·리마운트된다. 그러면 선택이 날아가므로, 변경 직전에 현재 선택 경로를 박제한다.

```js
updateComponentFilters: (componentFilters) => void = componentFilters => {
  for (const rendererIDString in this._rendererInterfaces) {
    const rendererID = +rendererIDString;
    const renderer = this._rendererInterfaces[rendererID as any] as any;
    if (this._lastSelectedRendererID === rendererID) {
      const path = renderer.getPathForElement(this._lastSelectedElementID);
      if (path !== null) {
        renderer.setTrackedPath(path);
        this._persistedSelection = {rendererID, path};
      }
    }
    renderer.updateComponentFilters(componentFilters);
  }
  ...
};
```

`_lastSelectedRendererID`/`_lastSelectedElementID`는 `inspectElement` 때 기록해 둔 값이다. 필터를 적용하기 전에 그 요소의 경로를 `setTrackedPath`로 렌더러에 심어, 리마운트 후 렌더러가 같은 경로를 다시 찾으면 선택을 복원하게 한다. 이 메서드 역시 **모든 렌더러를 순회**하며 필터를 일괄 적용한다 — 설정은 한 렌더러가 아니라 백엔드 전체의 속성이기 때문이다.

### `onHookOperations` — 위로 올라가는 흐름과 점진적 선택 복원

렌더러의 커밋 결과(트리 변화 연산 배열)는 이 메서드를 통해 frontend로 흘러간다. 동시에 영속 선택 복원의 "한 걸음씩 깊어지기"가 여기서 일어난다.

```js
this._bridge.send('operations', operations);
if (this._persistedSelection !== null) {
  const rendererID = operations[0];
  if (this._persistedSelection.rendererID === rendererID) {
    const nextMatch = renderer.getBestMatchForTrackedPath();
    ...
    if (nextMatchID !== null) {
      this._bridge.send('selectElement', nextMatchID);   // 더 깊은 노드로 선택 전진
    }
    if (nextMatch !== null && nextMatch.isFullMatch) {
      this._persistedSelection = null;                    // 완전 복원 — 추적 종료
      this._persistedSelectionMatch = null;
      renderer.setTrackedPath(null);
    }
  }
}
```

연산을 frontend로 보내는 게 1차 임무지만, 리로드 후 복원 중이라면 매 커밋마다 추적 경로가 얼마나 매치됐는지 확인한다. 트리가 점점 마운트되며 더 깊은 노드가 나타나면 그쪽으로 선택을 옮기고(`selectElement`), 경로가 끝까지(`isFullMatch`) 매치되면 복원을 종료한다. 주석 표현대로 "더 깊은 노드를 하나씩 잠금 해제"하는 식이다. `inspectElement`의 throttle 저장과 짝을 이루는 복원 쪽이다.

## 설계 포인트 / 확장점

- **Agent = 라우터 + 허브.** 대부분의 명령은 `rendererID → RendererInterface → 메서드 호출 → bridge.send` 위임이다. Agent가 직접 일하는 예외는 (a) DOM↔elementID 역변환(`getIDForHostInstance`), (b) 다중 렌더러 집계(`getEnvironmentNames`·`inspectScreen`의 root 병합), (c) 선택 영속화/복원뿐이다. "비즈니스 로직은 렌더러에, 조율은 Agent에"라는 경계가 일관된다.

- **요청-응답은 `requestID`로 흉내 낸다.** bridge는 단방향 `send`만 있으므로, `backendAPI.js`가 `requestID`를 발급하고 `responseID` 일치로 Promise를 깨우는 패턴으로 비동기 요청을 만든다. 10초 타임아웃·shutdown·polling 취소가 모두 한 `getPromiseForRequestID`에 묶여 누수 없이 정리된다. `inspectElement`·`inspectScreen`이 이 경로를 쓴다.

- **두 가지 backend 내부 통신: bridge 직접 vs EventEmitter.** `Highlighter`는 bridge 명령을 자기가 직접 `addListener`로 받지만, `TraceUpdates`는 Agent의 EventEmitter 이벤트(`traceUpdates`)를 구독한다. 후자는 "데이터 출처(렌더러)와 소비자(canvas)를 Agent가 중계"하는 구조라, 같은 이벤트를 웹 canvas와 RN 네이티브 드로잉이 갈라 받을 수 있다.

- **웹/네이티브 fork는 런타임 분기다.** `Highlighter.js`·`Overlay`의 `showOverlay`/`hideOverlay`는 `isReactNativeEnvironment()`로 web(`Overlay` div)과 native(`agent.emit('showNativeHighlight')`)를 가른다. 파일 교체 fork가 아니라 한 파일 안의 if 분기다 — 같은 backend 번들이 양쪽 환경에서 돈다. TraceUpdates의 `canvas.js`도 `drawWeb`/`drawNative`로 같은 패턴을 쓴다.

- **TraceUpdates의 만료 기반 페이드.** `nodeToData` 맵이 노드별 `count`·`expirationTime`·`rect`를 들고, 리렌더가 반복되면 `expirationTime`을 `DISPLAY_DURATION`(250ms)씩 늘리되 `MAX_DISPLAY_DURATION`(3000ms)로 막는다. `prepareToDraw`가 `requestAnimationFrame`으로 그리고, 만료된 항목을 지운 뒤 가장 이른 만료 시각에 맞춰 `setTimeout`으로 다시 그린다. color가 `count`에 비례해 "자주 리렌더되는 노드일수록 뜨거운 색"이 되는 게 이 데이터에서 나온다.

- **설정은 백엔드 전체 속성 → 모든 렌더러 순회.** `setTraceUpdatesEnabled`·`startProfiling`·`stopProfiling`·`updateComponentFilters`·`getEnvironmentNames`는 `for (const rendererID in this._rendererInterfaces)`로 모든 렌더러에 일괄 적용/집계한다. 새로 등록되는 렌더러는 `registerRendererInterface`에서 현재 상태를 주입받아 합류한다.

- **`shutdown` 정리.** `Agent.shutdown`은 `emit('shutdown')`(view 플러그인들이 오버레이·canvas를 정리)과 `bridge.removeAllListeners()`·`this.removeAllListeners()`로 모든 구독을 끊는다. frontend의 `getPromiseForRequestID`도 `'shutdown'`을 듣다가 대기 중인 요청을 reject한다 — 양쪽이 같은 신호로 정리된다.

## 정리

`Agent`는 hook 이벤트와 bridge 사이의 교차로다. 한쪽으로 frontend 명령을 `bridge.addListener`로 받아 `rendererID`로 `RendererInterface`를 찾아 위임하고, 결과를 `bridge.send`로 돌려보낸다. `inspectElement` 같은 요청-응답은 `backendAPI.js`가 `requestID`/`responseID` 짝맞춤과 10초 타임아웃으로 비동기를 흉내 내고, Agent는 payload를 운반만 한다. 요소 하이라이트는 `Highlighter`가 bridge 명령을 직접 받되 `agent.rendererInterfaces`로 elementID↔DOM 노드를 변환하고, trace updates는 Agent의 EventEmitter를 허브 삼아 렌더러의 리렌더 데이터를 `TraceUpdates` canvas로 흘린다. 설정(trace updates·component filter·profiling)은 백엔드 전체 속성이라 모든 렌더러를 순회해 적용하며, 늦게 붙는 렌더러는 `registerRendererInterface`에서 현재 상태를 주입받는다. 비즈니스 로직은 [`RendererInterface`](./03-RendererInterface와-fiber-순회.md)에, 직렬화는 [bridge](./01-아키텍처-개요.md)에 맡기고 Agent는 조율만 한다는 경계가 이 모듈 전체를 관통한다.
