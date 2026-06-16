# 02. Bridge 프로토콜 — backend와 frontend의 경계

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-devtools-shared`

## 무엇을 / 왜

React DevTools는 두 개의 분리된 세계로 이루어진다.

- **backend** — 검사 대상 앱과 **같은 자바스크립트 컨텍스트** 안에서 돈다. 실제 Fiber 트리를 읽고, hook을 들여다보고, 컴포넌트를 강조 표시한다. (`Agent`, `renderer` — 자세한 건 `../react-devtools/03-backend-agent.md` 참고)
- **frontend** — DevTools **패널 UI**다. 트리를 그리고, 사용자가 노드를 클릭하면 "이 노드를 검사해 줘"라고 요청한다. (`Store`, React UI)

문제는 이 둘이 **같은 메모리를 공유하지 않는다**는 점이다. 브라우저 확장에서는 backend가 검사 대상 탭의 페이지 안에, frontend는 DevTools 패널(별도 컨텍스트)에 산다. 둘 사이에는 `chrome.runtime` 포트가 있다. React Native에서는 디바이스(backend)와 데스크톱 디버거(frontend)가 WebSocket으로 갈라져 있다. standalone 셸에서는 프로세스가 아예 다르다.

즉 backend와 frontend는 **직렬화 가능한 메시지를 한 통로로 주고받는 것 외에는 서로에게 접근할 방법이 없다.** 이 챕터가 다루는 두 추상화가 정확히 그 경계를 그린다.

- **Wall** — "메시지를 보내는 구멍 하나 + 받는 구멍 하나"라는 최소 인터페이스. 전송 수단(포트·소켓·`postMessage`)의 차이를 한 타입 뒤로 숨긴다.
- **Bridge** — Wall 위에 얹혀, 양방향 `EventEmitter`처럼 보이게 만드는 클래스. `bridge.send('inspectElement', ...)` / `bridge.addListener('operations', ...)`라는 이벤트 모델로 통신을 표현하고, 그 아래에서 **메시지 배치**와 **프로토콜 버전 협상**을 처리한다.

핵심 소스는 단 세 파일이다.

- `packages/react-devtools-shared/src/bridge.js` — `Bridge` 클래스, 이벤트 타입 카탈로그, `BRIDGE_PROTOCOL` 버전 표.
- `packages/react-devtools-shared/src/events.js` — `Bridge`의 부모인 작은 `EventEmitter`.
- `packages/react-devtools-shared/src/UnsupportedBridgeOperationError.js` — frontend가 모르는 메시지를 받았을 때 던지는 전용 에러.

## 핵심 타입 / 모듈

### Wall — 가장 얇은 경계

`Wall`은 `packages/react-devtools-shared/src/frontend/types.js`에 정의된 **딱 두 함수짜리 타입**이다.

```js
export type Wall = {
  // `listen` returns the "unlisten" function.
  listen: (fn: Function) => Function,
  send: (event: string, payload: any, transferable?: Array<any>) => void,
};
```

- `send(event, payload)` — 직렬화된 메시지를 반대편으로 밀어 넣는다.
- `listen(fn)` — 반대편이 보낸 메시지를 받을 때마다 `fn`을 부른다. 반환값은 "구독 해제" 함수다.

Wall이 이렇게까지 얇은 이유가 핵심이다. **Wall은 전송 수단마다 따로 구현된다.** 브라우저 확장은 `chrome.runtime.Port` 위에, React Native는 WebSocket 위에, `react-devtools-inline`은 두 개의 `window.postMessage` 위에 각자 Wall을 만든다. `Bridge`는 이 중 무엇이 깔려 있는지 전혀 모른 채 `wall.send` / `wall.listen`만 호출한다 — 이것이 DevTools가 그토록 다양한 환경에서 같은 코드로 도는 비결이다.

### EventEmitter — 이벤트 모델의 바닥

`events.js`의 `EventEmitter`는 Node의 그것과 이름만 같은 **자체 구현**이다. `Map<string, Array<Function>>` 하나가 전부다.

```
┌─────────────────────────────────────────────────────────────┐
│  EventEmitter (events.js)                                     │
│    listenersMap: Map<event, listener[]>                       │
│    addListener / removeListener / removeAllListeners / emit   │
└──────────────────────────▲──────────────────────────────────┘
                           │ extends
┌──────────────────────────┴──────────────────────────────────┐
│  Bridge (bridge.js)                                           │
│    _wall          : Wall          ← 전송 수단                  │
│    _messageQueue  : any[]         ← 보낼 메시지 배치 버퍼       │
│    _scheduledFlush: boolean       ← microtask flush 예약 여부   │
│    _isShutdown    : boolean                                   │
│    send() / _flush() / shutdown() / overrideValueAtPath()     │
└──────────────────────────────────────────────────────────────┘
```

Bridge가 `EventEmitter`를 상속하므로, **"반대편이 보낸 메시지"는 곧 로컬 이벤트 emit**으로 변환된다. 생성자에서 이 변환이 한 번에 배선된다(아래 흐름 참고). 즉 한 객체가 두 역할을 겸한다 — `send`로 나가고, 상속받은 `emit`/`addListener`로 들어온다.

### Bridge의 두 인스턴스 — 같은 클래스, 반대 방향

`Bridge`는 제네릭으로 "나가는 이벤트 집합"과 "들어오는 이벤트 집합"을 받는다. 그래서 같은 클래스가 backend 쪽과 frontend 쪽에서 **타입만 뒤집힌 채** 산다.

```js
export type BackendBridge = Bridge<BackendEvents, FrontendEvents>;
export type FrontendBridge = Bridge<FrontendEvents, BackendEvents>;
```

- `BackendBridge`는 `BackendEvents`(예: `operations`, `inspectedElement`)를 **보내고** `FrontendEvents`(예: `inspectElement`, `startProfiling`)를 **받는다.**
- `FrontendBridge`는 정확히 그 반대다.

`bridge.js`의 `BackendEvents` / `FrontendEvents` 타입은 사실상 **두 컨텍스트가 합의한 전체 메시지 사전**이다. 예를 들어 frontend가 보내는 명령들:

```js
export type FrontendEvents = {
  inspectElement: [InspectElementParams],
  highlightHostInstance: [HighlightHostInstance],
  startProfiling: [StartProfilingParams],
  getBridgeProtocol: [],
  updateComponentFilters: [Array<ComponentFilter>],
  shutdown: [],
  // ... (수십 개)
};
```

그리고 backend가 응답·통보로 보내는 것들(`operations`, `inspectedElement`, `bridgeProtocol`, `shutdown` 등)이 `BackendEvents`다. 각 값이 `[PayloadType]` 형태의 튜플인 이유는 `emit(event, ...args)`의 가변 인자 타입과 맞추기 위해서다(실제로는 인자 1개만 쓴다 — `_flush`의 주석이 이를 짚는다).

## 동작 흐름 1 — `send` 한 통이 반대편 이벤트가 되기까지

frontend가 노드를 검사하려고 `bridge.send('inspectElement', params)`를 부른 순간부터, backend의 `Agent`가 그 이벤트를 받기까지를 따라가자.

```
[frontend 컨텍스트]                        [backend 컨텍스트]

bridge.send('inspectElement', p)
   │  _isShutdown? → 경고 후 return
   │  _messageQueue.push(event, payload)
   │  !_scheduledFlush?
   │     _scheduledFlush = true
   │     queueMicrotask(this._flush)      ← 같은 tick의 send들을 모음
   │
   │  ... 같은 tick에 send를 더 불러도
   │      큐에 쌓이기만 하고 flush는 1회만 예약 ...
   ▼
(microtask 경계: tick 끝)
_flush()
   │  for i in 0..len step 2:
   │     _wall.send(queue[i], queue[i+1][0])  ──┐ 직렬화 전송
   │  _messageQueue.length = 0                  │ (Wall 구현이 책임)
   │  _scheduledFlush = false                   │
                                                ▼
                          ─ ─ ─ (포트/소켓/postMessage) ─ ─ ─▶
                                                │
                                  wall.listen 에 등록된 콜백 발화
                                                ▼
                          (Bridge 생성자에서 배선된 리스너)
                          message.event 있으면:
                             this.emit(message.event, message.payload)
                                                ▼
                          addListener('inspectElement', ...) 한
                          Agent 핸들러 실행
```

흐름의 출발점은 생성자다. Bridge는 만들어질 때 **Wall에서 오는 모든 메시지를 자기 자신의 `emit`으로 흘려보내도록** 배선한다.

```js
constructor(wall: Wall) {
  super();
  this._wall = wall;
  this._wallUnlisten =
    wall.listen((message: Message) => {
      if (message && message.event) {
        (this as any).emit(message.event, message.payload);
      }
    }) || null;
  // ...
  this.addListener('overrideValueAtPath', this.overrideValueAtPath);
}
```

이 한 덩어리가 "들어오는 방향"의 전부다. Wall이 `{event, payload}` 형태의 메시지를 전달하면, Bridge는 그걸 그대로 `emit(event, payload)`로 바꾼다. 그래서 소비자(예: `Store`, `Agent`)는 전송 계층을 전혀 의식하지 않고 `bridge.addListener('operations', handler)`처럼 **로컬 이벤트만 구독**하면 된다. `wall.listen`이 돌려준 해제 함수는 `_wallUnlisten`에 보관해 뒀다가 `shutdown`에서 호출한다.

생성자 끝줄의 `addListener('overrideValueAtPath', ...)`는 하위 호환용 어댑터인데, 설계 포인트에서 따로 다룬다.

### 왜 microtask로 배치하는가

`send`의 본문이 이 챕터 초점인 **배치(batching)**의 핵심이다.

```js
this._messageQueue.push(event, payload);
if (!this._scheduledFlush) {
  this._scheduledFlush = true;
  if (typeof devtoolsJestTestScheduler === 'function') {
    devtoolsJestTestScheduler(this._flush); // jest 테스트 전용 훅
  } else {
    queueMicrotask(this._flush);
  }
}
```

`send`는 메시지를 **즉시 보내지 않는다.** `_messageQueue`에 `event`와 `payload`를 한 쌍씩 밀어 넣고, "아직 flush가 예약 안 됐으면" 딱 한 번 `queueMicrotask(this._flush)`를 건다. 같은 동기 tick 안에서 `send`를 100번 불러도, 큐에는 100쌍이 쌓이지만 flush는 **한 번만** 예약된다. tick이 끝나 microtask가 돌 때 `_flush`가 큐 전체를 한꺼번에 `wall.send`로 내보낸다.

이게 중요한 이유는 DevTools가 한 번의 커밋에서 수백 개의 작은 메시지를 만들기 때문이다. 트리 변경(`operations`)·하이라이트·프로파일링 통보가 같은 tick에 쏟아질 때, 매번 포트/소켓을 두드리면 직렬화 비용과 IPC 왕복이 폭발한다. **같은 tick의 메시지를 한 묶음으로 모아 통로를 한 번만 건너는 것** — 이것이 Bridge의 스로틀링 전략이다.

> 정확성 메모: `send` 위의 긴 주석은 `setTimeout(0)`과 `BATCH_DURATION` 기반의 **옛 배치 방식**을 설명한다. 실제 현재 코드는 그보다 단순한 `queueMicrotask` 한 줄로 바뀌었다(주석이 코드보다 뒤처져 있다). 동작의 본질 — "같은 tick의 send를 모아 한 번에 flush" — 은 같지만, 타이밍은 `setTimeout`이 아니라 **microtask 경계**다.

`_flush`는 큐를 두 칸씩 건너뛰며 비운다.

```js
_flush: () => void = () => {
  try {
    if (this._messageQueue.length) {
      for (let i = 0; i < this._messageQueue.length; i += 2) {
        // This only supports one argument in practice...
        this._wall.send(this._messageQueue[i], this._messageQueue[i + 1][0]);
      }
      this._messageQueue.length = 0;
    }
  } finally {
    this._scheduledFlush = false;
  }
};
```

`i += 2`로 도는 이유는 `send`가 `push(event, payload)`로 **두 칸씩** 넣기 때문이다. `payload`는 `...payload` 가변 인자라 배열로 들어와 있어 `[i + 1][0]`으로 첫 인자만 꺼낸다. `_scheduledFlush = false`를 **`finally`에서** 마지막에 푸는 게 미묘하다 — flush 도중 동기적으로 새 `send`가 들어와 큐가 더 자라도, 그 메시지들은 이미 이 루프가 처리하니 새 flush를 또 예약하지 않게 막는다.

## 동작 흐름 2 — BRIDGE_PROTOCOL 버전 협상

frontend와 backend는 **따로 배포된다.** 사용자가 최신 DevTools 확장(frontend)을 깔았는데 검사 대상 React Native 앱에는 1년 전 backend가 박혀 있을 수 있고, 그 반대도 가능하다. 그래서 둘이 연결되면 **"우리 같은 프로토콜로 말하고 있나?"**를 먼저 확인해야 한다. 그 협상의 토대가 `bridge.js`의 `BRIDGE_PROTOCOL` 표다.

```js
export const BRIDGE_PROTOCOL: Array<BridgeProtocol> = [
  { version: 0, minNpmVersion: '"<4.11.0"', maxNpmVersion: '"<4.11.0"' },
  { version: 1, minNpmVersion: '4.13.0',    maxNpmVersion: '4.21.0' },
  // Version 2 adds a StrictMode-enabled and supports-StrictMode bits to add-root operation.
  { version: 2, minNpmVersion: '4.22.0',    maxNpmVersion: null },
];

export const currentBridgeProtocol: BridgeProtocol =
  BRIDGE_PROTOCOL[BRIDGE_PROTOCOL.length - 1];
```

규칙은 단순하다. **backend의 프로토콜은 항상 이 배열의 마지막 항목(`currentBridgeProtocol`)이다.** 메시지 포맷에 하위 호환을 깨는 변경이 생길 때마다 `version`을 올리고 새 항목을 추가한다. `minNpmVersion` / `maxNpmVersion`은 "이 프로토콜 버전을 이해하는 `react-devtools-inline`의 npm 버전 범위"다 — 협상이 실패했을 때 사용자에게 **"몇 버전으로 올리거나 내리세요"**라고 안내하기 위한 정보다. 이 표는 frontend·backend **양쪽 빌드에 똑같이 박혀** 나간다.

협상 자체는 `Store`(frontend)와 `Agent`(backend)가 이 프로토콜 위에서 수행한다. 이 챕터의 초점은 Bridge가 그 협상을 어떻게 **운반**하느냐이므로, 흐름만 짚는다(`Store`의 상세 동작은 `../react-devtools/04-store.md` 참고).

```
[frontend: Store.onBackendInitialized]        [backend: Agent]

shouldCheckBridgeProtocolCompatibility?
   │ yes
   ▼
setTimeout(onBridgeProtocolTimeout, 10000) ── 10초 타임아웃 무장
addListener('bridgeProtocol', onBridgeProtocol)
bridge.send('getBridgeProtocol') ─────────────▶ addListener('getBridgeProtocol')
                                                bridge.send('bridgeProtocol',
                                                            currentBridgeProtocol)
        ┌──────────────◀──────────────────────────────────┘
        ▼
  (A) bridgeProtocol 이벤트 도착          (B) 10초간 무응답
      onBridgeProtocol(protocol)              onBridgeProtocolTimeout()
        clearTimeout(타임아웃 해제)             _bridgeProtocol = BRIDGE_PROTOCOL[0]
        _bridgeProtocol = protocol             emit('unsupportedBridgeProtocolDetected')
        (버전 다르면 현재는 관대하게 통과)         → 업그레이드/다운그레이드 다이얼로그
```

핵심은 **타임아웃이 곧 "구버전 backend 감지"**라는 점이다. `Store`는 `getBridgeProtocol`을 보내고 10초를 기다린다.

```js
// store.js — onBridgeProtocolTimeout
this._onBridgeProtocolTimeoutID = null;
// If we timed out, that indicates the backend predates the bridge protocol,
// so we can set a fake version (0) to trigger the downgrade message.
this._bridgeProtocol = BRIDGE_PROTOCOL[0];
this.emit('unsupportedBridgeProtocolDetected');
```

아주 오래된 backend는 `getBridgeProtocol`이라는 명령 자체를 모른다 — 그래서 `bridgeProtocol` 응답이 영영 오지 않는다. `Store`는 이 **침묵을 신호로 해석**해 가짜 버전 0을 박고 `unsupportedBridgeProtocolDetected`를 emit한다. 그러면 UI(`UnsupportedBridgeProtocolDialog`)가 떠 사용자에게 버전 안내를 보여준다. 응답이 제때 오면(경로 A) 타임아웃을 풀고 backend가 알려준 프로토콜을 저장한다. 흥미롭게도 버전이 달라도 현재는 다이얼로그를 띄우지 않는다 — 주석대로 "신버전 frontend는 적어도 지금까지는 구버전 backend를 우아하게 다룰 수 있어서"다.

backend 쪽 응답은 한 줄이다.

```js
// agent.js
getBridgeProtocol: () => void = () => {
  this._bridge.send('bridgeProtocol', currentBridgeProtocol);
};
```

backend는 그냥 자기 빌드에 박힌 `currentBridgeProtocol`(=배열 마지막 항목)을 돌려준다. 협상의 "판단"은 전부 frontend(`Store`)가 한다.

### UnsupportedBridgeOperationError — 메시지 단위의 비호환 감지

프로토콜 핸드셰이크가 통과해도, **개별 메시지** 수준에서 비호환이 드러날 수 있다. backend가 보낸 `operations` 스트림(트리 변경 명령 묶음) 안에 frontend가 모르는 연산 코드가 섞여 있는 경우다. `Store`는 이 스트림을 해석하다 모르는 op를 만나면 전용 에러를 던진다.

```js
// store.js — operations 디코딩 루프의 default 분기
default:
  this._throwAndEmitError(
    new UnsupportedBridgeOperationError(
      `Unsupported Bridge operation "${operation}"`,
    ),
  );
```

`UnsupportedBridgeOperationError.js`는 평범한 `Error`의 얇은 하위 클래스다.

```js
export default class UnsupportedBridgeOperationError extends Error {
  constructor(message: string) {
    super(message);
    if (Error.captureStackTrace) {
      Error.captureStackTrace(this, UnsupportedBridgeOperationError);
    }
    this.name = 'UnsupportedBridgeOperationError';
  }
}
```

왜 일반 `Error`가 아니라 **전용 타입**일까? frontend의 `ErrorBoundary`가 `error instanceof UnsupportedBridgeOperationError`로 이 에러를 **특별 취급**하기 위해서다. 일반 크래시는 "버그 신고" 화면을 띄우지만, 이 에러는 "backend가 frontend보다 최신이라 메시지를 해석 못 한다"는 **버전 불일치**이므로 사용자에게 보여줄 안내가 다르다(`ErrorBoundary.js`의 `isUnsupportedBridgeOperationError` 분기). `Error.captureStackTrace`로 생성자 프레임을 스택에서 지워, 스택 추적이 실제 발생 지점을 가리키게 하는 것도 V8에서의 디버깅 편의다.

## 핵심 함수

### `Bridge.send` — 나가는 방향 + 배치

위에서 본 대로, 나가는 모든 메시지의 단일 관문이다. `_isShutdown`이면 경고만 남기고 버리고, 아니면 큐에 쌓고 microtask flush를 한 번 예약한다. **"보낸다"가 곧 "보낸다"가 아니라 "보낼 큐에 넣는다"**라는 점이 이 함수의 핵심이다.

### `EventEmitter.emit` — 들어오는 방향 + 에러 격리

들어온 메시지가 여러 리스너로 퍼질 때, 한 리스너가 던져도 나머지가 실행되도록 보호한다.

```js
emit<Event>(event: Event, ...args): void {
  const listeners = this.listenersMap.get(event);
  if (listeners !== undefined) {
    if (listeners.length === 1) {
      listeners[0].apply(null, args);        // 빠른 경로: clone·try 없음
    } else {
      const clonedListeners = Array.from(listeners);
      for (let i = 0; i < clonedListeners.length; i++) {
        try {
          clonedListeners[i].apply(null, args);
        } catch (error) {
          if (caughtError === null) { didThrow = true; caughtError = error; }
        }
      }
      if (didThrow) { throw caughtError; }
    }
  }
}
```

두 가지 방어가 들어 있다. 첫째, 리스너 배열을 `Array.from`으로 **복제한 뒤** 순회한다 — 어떤 리스너가 실행 중에 `addListener`/`removeListener`를 호출해 배열을 바꿔도 순회가 깨지지 않는다. 둘째, 각 리스너를 `try/catch`로 감싸 **첫 번째 에러만 기억**했다가 전부 실행한 뒤 다시 던진다. backend에서 온 한 메시지를 여러 구독자가 듣는데, 하나가 터졌다고 나머지가 통보를 못 받으면 안 되기 때문이다. 리스너가 하나뿐일 땐 이 비용(clone·try)을 모두 건너뛰는 빠른 경로를 둔다.

### `Bridge.shutdown` — 통로를 닫는 순서

연결이 끊기거나 패널이 닫힐 때, 양쪽 Bridge를 안전하게 정리한다. **순서가 곧 정확성**인 함수다.

```js
shutdown() {
  if (this._isShutdown) { console.warn('Bridge was already shutdown.'); return; }

  this.emit('shutdown');     // ① 로컬 구독자에게 알림
  this.send('shutdown');     // ② 반대편에도 통보 (큐에 들어감)

  this._isShutdown = true;   // ③ 공개 API 봉인
  this.addListener = function () {};
  this.emit = function () {};
  this.removeAllListeners();

  const wallUnlisten = this._wallUnlisten;
  if (wallUnlisten) { wallUnlisten(); }   // ④ Wall 수신 중단

  do { this._flush(); } while (this._messageQueue.length);  // ⑤ 남은 큐 동기 flush
}
```

순서를 풀어 보면, ① 먼저 로컬 `shutdown` 리스너에게 알리고 ② 반대편에도 `shutdown`을 보낸다(이건 아직 큐에만 들어간다). ③ `_isShutdown`을 세우고 `addListener`/`emit`을 빈 함수로 덮어써 **이후 어떤 호출도 무시**되게 한다(인스턴스 메서드 교체로 상속 메서드를 봉인). ④ Wall 구독을 끊어 더 이상 들어오는 메시지를 받지 않고, ⑤ `do/while`로 큐가 빌 때까지 **동기적으로** `_flush`를 반복한다. ⑤가 동기인 이유는, microtask flush를 기다리지 못하고 지금 당장 ②의 `shutdown` 통보를 포함한 잔여 메시지를 모두 내보내야 하기 때문이다. `bridge-test.js`가 이 보장을 검증한다 — `shutdown` 직전에 큐에 넣은 `update '1'`, `update '2'`가 `shutdown`과 함께 전부 전달되는지 확인한다.

### `Bridge.overrideValueAtPath` — 구버전 backend로의 명령 포워딩

`BRIDGE_PROTOCOL` 협상이 "버전을 알려주는" 거라면, 이 메서드는 **버전 차이를 런타임에 메우는** 어댑터다. 신버전 frontend는 값 덮어쓰기를 `overrideValueAtPath` 하나로 통일했지만, 구버전 backend는 `overrideContext`/`overrideHookState`/`overrideProps`/`overrideState`라는 **타입별 명령**을 듣고 있을 수 있다.

```js
overrideValueAtPath: OverrideValueAtPath => void = ({id, path, rendererID, type, value}) => {
  switch (type) {
    case 'hooks':
      this.send('overrideHookState', {id, path, rendererID, wasForwarded: true, value});
      break;
    case 'props':
      this.send('overrideProps', {id, path, rendererID, wasForwarded: true, value});
      break;
    // context / state 도 동일 패턴
  }
};
```

생성자에서 `addListener('overrideValueAtPath', this.overrideValueAtPath)`로 자기 자신에게 이 핸들러를 건다. 그래서 `overrideValueAtPath` 메시지가 오면, Bridge가 그것을 `type`에 따라 옛 이름의 명령으로 **번역해 다시 send**한다. `wasForwarded: true`는 "이건 포워딩된 거야"라는 표식이라 중복 처리를 막는다. `bridge.js`의 주석이 솔직하게 밝히듯, 이건 React Native가 backend를 임베드하지만 사용자가 쓰는 frontend 버전을 통제할 수 없는 현실에 대한 임시 대응이다 — 더 흔하고 사용자가 고치기 어려운 시나리오(신 frontend ↔ 구 backend)만 지원한다.

## 설계 포인트 / 확장점

- **Wall = 의존성 역전의 경계.** Bridge는 전송 수단을 모른다. 새 환경(예: 새 임베더)을 지원하려면 `Wall` 두 함수만 구현해 `new Bridge(wall)`에 넘기면 된다. fork도, 런타임 분기도 없다 — 이게 같은 `bridge.js`가 확장·standalone·inline·Native 전부에서 재사용되는 이유다. (`react-devtools-inline`, `react-devtools-extensions` 등 각 패키지가 자기 Wall을 만든다.)
- **이벤트 모델 = 양방향을 단방향 둘로.** 한 `Bridge` 객체가 `send`(나감)와 상속 `emit`(들어옴)을 겸하되, 제네릭 `Bridge<Out, In>`으로 방향별 타입을 분리한다. `BackendBridge`/`FrontendBridge`는 같은 코드의 타입만 뒤집은 쌍이다.
- **배치는 microtask, 협상은 timeout.** 둘 다 "통로를 적게/늦게 건넌다"는 같은 철학이지만 시간 척도가 다르다. 메시지 배치는 **한 tick**(microtask) 단위로 묶어 IPC를 줄이고, 프로토콜 협상은 **10초** timeout으로 "구버전 침묵"을 감지한다. 코드 주석의 `setTimeout`/`BATCH_DURATION` 서술은 옛 구현 잔재이고, 현 구현은 `queueMicrotask`다.
- **버전 비호환의 두 층위.** ① **핸드셰이크 층** — `BRIDGE_PROTOCOL` + `getBridgeProtocol`/타임아웃으로 연결 직후 한 번 확인. ② **메시지 층** — `operations` 디코딩 중 모르는 op를 만나면 `UnsupportedBridgeOperationError`로 그때그때 감지. 전자는 다이얼로그(업/다운그레이드 안내), 후자는 `ErrorBoundary` 특수 분기로 이어진다.
- **shutdown은 멱등 + 동기 flush.** 두 번 불러도 안전하고(`_isShutdown` 가드), 메서드 덮어쓰기로 사후 호출을 봉인하며, 잔여 큐를 microtask가 아니라 `do/while`로 즉시 비워 마지막 통보가 유실되지 않게 한다.
- **테스트 훅(`devtoolsJestTestScheduler`)**: `send`가 `queueMicrotask` 대신 이 전역 함수를 우선 쓴다. jest가 microtask를 마음대로 mock하지 못하는 제약 때문에 둔 우회로다(주석이 "이 테스트들은 다시 쓰여야 한다"고 인정한다). 프로덕션 경로에는 영향이 없다.

## 정리

backend와 frontend는 메모리를 공유하지 않는 두 컨텍스트라, **직렬화 메시지를 한 통로로만** 주고받는다. `Wall`은 그 통로를 `send`/`listen` 두 함수로 추상화해 전송 수단(포트·소켓·`postMessage`)을 숨기고, `Bridge`는 그 위에 얹혀 양방향 통신을 `EventEmitter` 이벤트 모델로 바꾼다 — 나갈 땐 `send`가 메시지를 큐에 모아 `queueMicrotask`로 한 번에 flush(배치), 들어올 땐 생성자가 배선한 `wall.listen → emit`이 로컬 이벤트로 변환한다. 같은 `Bridge` 클래스가 타입만 뒤집혀 `BackendBridge`/`FrontendBridge`로 산다. 버전이 어긋난 frontend·backend가 만났을 때를 위해 `BRIDGE_PROTOCOL` 표와 `getBridgeProtocol` 핸드셰이크(+10초 타임아웃)로 핸드셰이크 층 호환을 확인하고, 그래도 모르는 메시지가 섞여 오면 `UnsupportedBridgeOperationError`로 메시지 층에서 잡아 `ErrorBoundary`가 버전 안내를 띄운다.
