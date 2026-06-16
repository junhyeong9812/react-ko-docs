# 08. 패키징 변형 — 코어를 감싸는 셸들

## 무엇을 / 왜

지금까지 챕터들이 다룬 것은 React DevTools의 **코어**다 — `react-devtools-shared`에 들어 있는 `Agent`(백엔드 두뇌), `Bridge`(메시지 채널 추상), `Store`(프론트엔드 상태), `installHook`/`initBackend`(런타임 주입), 그리고 `DevTools` React 컴포넌트(UI). 이 코어는 "어디서 도는가"를 모른다. 백엔드는 검사 대상 React 런타임 옆에서, 프론트엔드는 어딘가의 DOM에서 돈다는 것만 안다. 둘 사이를 잇는 통로는 **`Wall`이라는 `{listen, send}` 인터페이스 하나로 추상화**돼 있다.

문제는 "어디서 도는가"가 환경마다 전혀 다르다는 것이다.

- **브라우저 확장**: 백엔드는 검사 대상 웹페이지 안에서, 프론트엔드는 별도의 DevTools 패널 안에서 돈다. 둘은 서로 다른 프로세스라 직접 함수 호출이 불가능하다.
- **standalone**(`react-devtools-core` + Electron `react-devtools`): 백엔드는 React Native 앱(또는 다른 프로세스) 안에서, 프론트엔드는 Electron 창에서 돈다. 둘은 아예 다른 기기일 수도 있다.
- **inline**(`react-devtools-inline`): 백엔드와 프론트엔드가 **같은 브라우저 탭** 안의 서로 다른 iframe에서 돈다.
- **fusebox**(`react-devtools-fusebox`): React Native/Hermes의 새 디버거 스택(Chrome DevTools 기반)에 프론트엔드만 끼워 넣는다. 백엔드는 Hermes 런타임 안에 임베드된 core 백엔드다.

이 챕터의 초점은 단 하나다. **같은 코어가 네 환경에 배포될 때, (1) `Wall`을 무엇으로 구현하고 (2) 백엔드를 검사 대상에 어떻게 주입하는가.** 코어 내부(Bridge 프로토콜·Agent·Store)는 다른 챕터로 넘기고, 여기서는 "코어를 감싸는 셸"의 차이만 비교한다.

> 코어 자체는 [README](./README.md)와 백엔드/프론트엔드 챕터를 보라. 이 챕터는 그 코어를 감싸는 4개 패키지가 **어떻게 다른가**에만 집중한다.

## 핵심 모듈 — 하나의 코어, 네 개의 셸

먼저 모든 변형이 공유하는 코어 조각을 확인하자. 백엔드 쪽은 어느 셸이든 다음 4개를 반드시 조립한다.

```
   ┌──────────────────── 공유 코어 (react-devtools-shared) ────────────────────┐
   │                                                                            │
   │  installHook(window)      __REACT_DEVTOOLS_GLOBAL_HOOK__ 를 페이지에 심음    │
   │       │  (React가 자기를 등록할 훅)                                          │
   │       ▼                                                                    │
   │  new Bridge(wall) ◀──── Wall {listen, send}  ★ 셸마다 다른 유일한 부분       │
   │       │                                                                    │
   │       ▼                                                                    │
   │  new Agent(bridge)        백엔드 두뇌 (검사·프로파일·하이라이트)             │
   │       │                                                                    │
   │       ▼                                                                    │
   │  initBackend(hook, agent, window)   훅 ↔ Agent 연결, 렌더러 구독 시작        │
   │                                                                            │
   └────────────────────────────────────────────────────────────────────────────┘

   프론트엔드 쪽도 대칭이다:
        new Bridge(wall) → new Store(bridge) → <DevTools bridge store/>
```

`Wall`의 타입은 fusebox의 `.d.ts`에 가장 간결하게 박혀 있다 (`packages/react-devtools-fusebox/src/frontend.d.ts`).

```ts
export type Wall = {
  listen: (fn: WallListener) => Function;
  send: (event: string, payload?: MessagePayload) => void;
};
```

`listen`은 "상대가 보낸 메시지를 받으면 `fn`을 불러달라"(구독), `send`는 "이 이벤트를 상대에게 보내라"(발신)다. 이 둘만 구현하면 `Bridge`가 그 위에 양방향 RPC 프로토콜을 얹는다. **즉 각 패키징 변형이 실제로 작성하는 코드의 핵심은 이 `listen`/`send` 두 함수뿐이다.** 나머지는 코어를 호출해 조립하는 배선이다.

네 셸을 한눈에 비교하면:

```
 변형           Wall 전송 매체              백엔드 주입 방식                  프론트엔드 위치
 ───────────── ─────────────────────────── ──────────────────────────────── ──────────────────
 extension      window.postMessage          backend.js(content script,        DevTools 패널
                + chrome.runtime port        MAIN world)이 hook.backends.set   (chrome.runtime
                (content script proxy가      → backendManager가 activate       port 로 연결)
                 둘을 중계)
 ───────────── ─────────────────────────── ──────────────────────────────── ──────────────────
 standalone     WebSocket (JSON.stringify)  앱이 connectToDevTools() 직접 호출 Electron 창
 (core)                                      또는 http 서버가 backend.js +     (startServer 가
                                             연결 스크립트를 응답으로 서빙       ws 서버 + UI)
 ───────────── ─────────────────────────── ──────────────────────────────── ──────────────────
 inline         window.postMessage          호스트가 activate(iframeWindow)    같은 탭의 부모
                (iframe ↔ 부모)              직접 호출                          window
 ───────────── ─────────────────────────── ──────────────────────────────── ──────────────────
 fusebox        호스트(CDP)가 Wall 제공      core 백엔드가 Hermes에 임베드       RN 디버거(Chrome
                (기본값은 no-op)             (이 패키지 밖)                     DevTools) 패널
```

이제 각 셸이 이 두 칸(Wall·주입)을 어떻게 채우는지 코드로 본다.

## 동작 흐름 1 — 브라우저 확장: 두 프로세스를 잇는 가장 복잡한 경로

확장이 가장 복잡하다. 백엔드(웹페이지)와 프론트엔드(DevTools 패널)가 **다른 프로세스**라, `window.postMessage`(페이지 안)와 `chrome.runtime` 포트(확장 간)를 content script가 중계해야 한다.

```
 [검사 대상 웹페이지: MAIN world]          [content script]          [DevTools 패널]
 ─────────────────────────────────         ───────────────          ──────────────
  installHook.js → __..._HOOK__
  backend.js → hook.backends.set(ver,{Agent,Bridge,...})
       │  hook.emit('devtools-backend-installed')
       ▼
  backendManager.js: welcome()
       │  hook.backends.forEach → activateBackend(ver)
       ▼
  new Bridge({                            proxy.js
    listen: window 'message' 중             window 'message' 수신
            source==='...content-script'    → port.postMessage()  ──▶  port.onMessage
    send:   window.postMessage(             chrome.runtime port              │
            source:'...bridge')  ──────────▶  ◀── port 양방향 중계 ──         ▼
  })                                                              main/index.js:
  new Agent(bridge)                                                 new Bridge({
  initBackend(hook, agent, window)                                   listen: port.onMessage
       │                                                             send:   port.postMessage
  bridge.send('extensionBackendInitialized') ───────────────────▶  })
                                                                    new Store(bridge)
                                                                    <DevTools .../>
```

핵심은 두 군데서 `Bridge`가 만들어지고, 그 사이를 **content script proxy가 두 매체(window 메시지 ↔ chrome 포트) 사이의 어댑터**로 잇는다는 점이다.

### 백엔드 주입 — 훅에 백엔드를 "등록"한다

확장은 백엔드 코드를 페이지에 직접 실행하지 않는다. 대신 `backend.js`(MAIN world content script)가 **백엔드 구현체를 훅에 등록만** 한다 (`packages/react-devtools-extensions/src/backend.js`).

```js
setup(window.__REACT_DEVTOOLS_GLOBAL_HOOK__);

function setup(hook: ?DevToolsHook) {
  if (hook == null) {
    return;
  }
  hook.backends.set(COMPACT_VERSION_NAME, {
    Agent,
    Bridge,
    initBackend,
    setupNativeStyleEditor,
  });
  hook.emit('devtools-backend-installed', COMPACT_VERSION_NAME);
}
```

여기서 백엔드는 **아직 실행되지 않았다.** `Agent`·`Bridge`를 묶어 훅의 `backends` 맵에 넣어두고, "설치됐다"는 이벤트만 쏜다. 왜 이렇게 미루는가? 페이지의 React 버전마다 호환되는 백엔드 버전이 다를 수 있어, 어떤 렌더러가 붙는지 본 뒤에 맞는 백엔드를 골라 켜야 하기 때문이다. 그 "켜는" 일을 `backendManager.js`가 한다 (`activateBackend`, 아래 핵심 함수).

### 프론트엔드의 Wall — chrome.runtime 포트

패널 쪽(`packages/react-devtools-extensions/src/main/index.js`)의 `Wall`은 확장 전용 통신 수단인 `chrome.runtime` 포트를 쓴다.

```js
function createBridge() {
  bridge = new Bridge({
    listen(fn) {
      const bridgeListener = (message: Message) => fn(message);
      const portOnMessage = port.onMessage;
      portOnMessage.addListener(bridgeListener);
      ...
    },
    send(event: string, payload: any, transferable?: Array<any>) {
      port?.postMessage({event, payload}, transferable);
    },
  });
```

`listen`은 포트의 `onMessage`에 리스너를 달고, `send`는 포트로 메시지를 던진다. 이 포트의 반대쪽 끝이 content script proxy이고, proxy가 다시 페이지 안 `window.postMessage`로 변환해 백엔드 `Bridge`에 닿는다. 페이지와 패널은 직접 말할 수 없으므로 이 2단 중계가 불가피하다.

## 동작 흐름 2 — standalone: WebSocket이 곧 Wall

standalone(`react-devtools-core`)은 매체를 **WebSocket**으로 바꾼다. 백엔드와 프론트엔드가 다른 프로세스(심지어 다른 기기)일 수 있으니, 프로세스 경계를 넘는 가장 단순한 선택이다. 양쪽 `Wall` 모두 메시지를 `JSON.stringify`해 소켓으로 보내고, 받은 쪽이 `JSON.parse`한다.

```
 [React Native 앱 / 백엔드 프로세스]          [Electron 창 / 프론트엔드]
 ───────────────────────────────────          ──────────────────────────
  connectToDevTools({host, port})              startServer(8097)
       │  ws = new WebSocket(uri)                    │  ws.Server 생성
       │  ws.onopen:                                 │  on('connection', socket)
       ▼                                             ▼
  new Bridge({                                  initialize(socket):
    listen: ws.onmessage →                        new Bridge({
            JSON.parse → listeners                   listen: socket.onmessage→JSON.parse
    send:   ws.send(JSON.stringify(...))  ◀══ws══▶   send:   socket.send(JSON.stringify)
  })                                              })
  new Agent(bridge)                              new Store(bridge)
  initBackend(hook, agent, window)               reload() → <DevTools/>
```

### 백엔드 Wall — ws.send / ws.onmessage

`connectToDevTools`(`packages/react-devtools-core/src/backend.js`)가 소켓 위에 `Wall`을 만든다.

```js
ws.onopen = function () {
  bridge = new Bridge({
    listen(fn) {
      messageListeners.push(fn);
      return () => { /* splice */ };
    },
    send(event: string, payload: any, transferable?: Array<any>) {
      if (ws.readyState === ws.OPEN) {
        ws.send(JSON.stringify({event, payload}));
      } else {
        ...
        if (bridge !== null) { bridge.shutdown(); }
        scheduleRetry();
      }
    },
  });
  ...
  const agent = new Agent(bridge, isProfiling, onReloadAndProfile);
  initBackend(hook, agent, window, isReloadAndProfileSupported);
};
```

`send`는 소켓이 열려 있으면 JSON을 보내고, 닫혀 있으면 브리지를 내리고 재연결을 예약한다(`scheduleRetry`). 소켓의 `onmessage`는 받은 JSON을 파싱해 `messageListeners`로 흘려보낸다. 이게 standalone 백엔드 Wall의 전부다. 주목할 점은 **백엔드가 검사 대상 런타임(RN 앱)과 같은 컨텍스트에서 직접 실행된다**는 것 — 확장처럼 등록 후 지연 활성화하는 단계가 없다. 그래서 `connectToDevTools`는 "React 패키지를 import하기 전에 호출하라"는 제약이 있다(훅을 먼저 심어야 React가 자기를 등록한다).

### 백엔드 주입의 다른 모드 — http로 스크립트를 서빙

Electron `react-devtools` 앱은 RN 앱이 백엔드 코드를 갖고 있지 않을 수도 있는 경우를 위해, **백엔드 자체를 http로 내려준다.** `startServer`(`packages/react-devtools-core/src/standalone.js`)의 request 핸들러가 그렇다.

```js
httpServer.on('request', (request, response) => {
  // Serve a file that immediately sets up the connection.
  const backendFile = readFileSync(join(__dirname, 'backend.js'));
  ...
  response.end(
    backendFile.toString() +
      '\n;' +
      `var ReactDevToolsBackend = typeof ReactDevToolsBackend !== "undefined" ? ReactDevToolsBackend : require("ReactDevToolsBackend");\n` +
      `ReactDevToolsBackend.initialize(undefined, undefined, undefined, ${componentFiltersString});` +
      '\n' +
      `ReactDevToolsBackend.connectToDevTools({port: ${clientPort}, host: '${clientHost}', useHttps: ${
        clientUseHttps ? 'true' : 'false'
      }${path != null ? `, path: '${path}'` : ''}});
      `,
  );
});
```

응답 본문은 "번들된 backend.js + `initialize()` 호출 + `connectToDevTools()` 호출"을 이어 붙인 한 덩어리의 JS다. 클라이언트는 이 한 줄(`<script src="http://localhost:8097">` 같은)을 로드하기만 하면 훅 설치와 소켓 연결이 끝난다. 컴포넌트 필터는 프론트엔드의 localStorage에 저장되므로 백엔드가 직접 못 읽고, 서버가 이 스크립트에 **문자열로 끼워 넣어** 전달한다(`componentFiltersString`). `clientOptions`로 host/port/protocol을 덮어쓸 수 있게 한 것은 리버스 프록시 뒤에서 돌릴 때를 위해서다.

### Electron 셸 — `react-devtools/app.js`

`react-devtools` 패키지는 위 core의 standalone UI를 Electron 창에 띄우는 얇은 껍데기다 (`packages/react-devtools/app.js`).

```js
mainWindow.loadURL('file://' + __dirname + '/app.html');
mainWindow.webContents.executeJavaScript(
  'window.devtools.setProjectRoots(' + JSON.stringify(projectRoots) + ')',
);
```

`app.html`이 `react-devtools-core/standalone`을 로드해 `startServer`를 부르고, Electron은 명령행 인자(`projectRoots`)를 `setProjectRoots`로 주입할 뿐이다. "에디터로 열기"가 파일 경로를 프로젝트 루트 기준으로 풀 수 있게 하는 설정이다. 즉 **standalone 로직은 전부 core에 있고, `react-devtools`는 창·아이콘·projectRoots만 얹는다.**

## 동작 흐름 3 — inline: 같은 탭, postMessage로 충분

inline(`react-devtools-inline`)은 백엔드와 프론트엔드가 **같은 브라우저 탭**의 다른 iframe에서 돈다(예: 코드 샌드박스가 자기 프리뷰 iframe을 DevTools로 검사). 프로세스가 같으니 WebSocket도 chrome 포트도 필요 없다. `window.postMessage`로 부모 ↔ iframe 사이만 오가면 된다.

### 백엔드 Wall — parent.postMessage

`packages/react-devtools-inline/src/backend.js`의 `createBridge`:

```js
export function createBridge(contentWindow: any, wall?: Wall): BackendBridge {
  const {parent} = contentWindow;

  if (wall == null) {
    wall = {
      listen(fn) {
        const onMessage = ({data}: $FlowFixMe) => { fn(data); };
        contentWindow.addEventListener('message', onMessage);
        return () => { contentWindow.removeEventListener('message', onMessage); };
      },
      send(event: string, payload: any, transferable?: Array<any>) {
        parent.postMessage({event, payload}, '*', transferable);
      },
    };
  }
  return new Bridge(wall) as BackendBridge;
}
```

백엔드(iframe 안)는 자기 `contentWindow`의 `message` 이벤트를 듣고(`listen`), `parent.postMessage`로 부모에게 보낸다(`send`). 프론트엔드(부모, `frontend.js`)는 대칭으로 `window`의 `message`를 듣고 `contentWindow.postMessage`로 iframe에 보낸다. 두 함수의 방향만 뒤집힌 거울상이다.

### 백엔드 주입 — 호스트가 activate를 직접 호출

inline은 확장의 content script 같은 자동 주입 인프라가 없다. 대신 **호스트 앱이 명시적으로 API를 부른다.** iframe 쪽에서 `initialize(contentWindow)`로 훅을 심고, 렌더러가 붙을 준비가 되면 `activate(contentWindow)`를 부른다 (`backend.js`).

```js
export function activate(contentWindow, {bridge} = {}): void {
  if (bridge == null) {
    bridge = createBridge(contentWindow);
  }
  startActivation(contentWindow, bridge);
}

export function initialize(contentWindow: any): void {
  installHook(contentWindow, componentFiltersPromise);
}
```

`startActivation`은 흥미로운 핸드셰이크를 한다 — iframe은 샌드박스라 부모의 localStorage(컴포넌트 필터가 저장된 곳)를 못 읽는다. 그래서 `bridge.send('getSavedPreferences')`로 부모에게 필터를 **요청**하고, 부모 프론트엔드(`frontend.js`의 `onGetSavedPreferences`)가 `savedPreferences`로 응답하면 그제서야 `finishActivation`으로 `Agent`를 만들고 `initBackend`를 부른다. standalone이 http 스크립트에 필터를 끼워 넣은 것과 같은 문제(필터는 프론트엔드가 소유)를 inline은 postMessage 왕복으로 푼다.

## 동작 흐름 4 — fusebox: 프론트엔드만, Wall은 호스트가 준다

fusebox(`react-devtools-fusebox`)는 가장 얇다. React Native의 새 디버거 스택("Fusebox", Chrome DevTools 기반)에 **DevTools 프론트엔드 패널만** 끼워 넣는다. 백엔드는 이 패키지에 없다 — Hermes 런타임 안에 임베드된 `react-devtools-core` 백엔드이고, Wall은 호스트(CDP, Chrome DevTools Protocol 계층)가 제공한다.

`packages/react-devtools-fusebox/src/frontend.js`:

```js
export function createBridge(wall?: Wall): FrontendBridge {
  if (wall != null) {
    return new Bridge(wall);
  }
  return new Bridge({listen: () => {}, send: () => {}});
}

export function createStore(bridge: FrontendBridge, config?: Config): Store {
  return new Store(bridge, {
    checkBridgeProtocolCompatibility: true,
    supportsTraceUpdates: true,
    supportsClickToInspect: true,
    ...config,
  });
}
```

핵심은 **`wall`이 인자로 들어온다는 것** — fusebox 자신은 Wall을 만들지 않는다. 호스트가 CDP 메시지를 `{listen, send}` 모양으로 감싸 넘겨주고, fusebox는 그걸 `Bridge`에 꽂을 뿐이다. `wall`이 없으면 no-op으로 빈 브리지를 만든다(아직 연결 전 단계). `initializeComponents`/`initializeProfiler`는 받은 bridge·store로 `<DevTools showTabBar={false} overrideTab={tab} .../>`를 특정 탭만 노출한 채 렌더한다 — RN 디버거가 "Components" 탭, "Profiler" 탭을 각각 따로 마운트하기 때문이다. fusebox README가 못 박듯 이 패키지는 비공개이며, 일반 용도는 inline이나 core를 쓰라고 안내한다.

## 핵심 함수

### `activateBackend` — 확장의 지연 백엔드 활성화

확장의 백엔드 "주입"은 등록(`backend.js`)과 활성화(`backendManager.js`) 둘로 나뉜다. 활성화가 실제로 코어를 조립하는 지점이다 (`packages/react-devtools-extensions/src/contentScripts/backendManager.js`).

```js
function activateBackend(version: string, hook: DevToolsHook) {
  const backend = hook.backends.get(version);
  if (!backend) {
    throw new Error(`Could not find backend for version "${version}"`);
  }
  const {Agent, Bridge, initBackend, setupNativeStyleEditor} = backend;
  const bridge = new Bridge({
    listen(fn) {
      const listener = (event: $FlowFixMe) => {
        if (
          event.source !== window || !event.data ||
          event.data.source !== 'react-devtools-content-script' ||
          !event.data.payload
        ) { return; }
        fn(event.data.payload);
      };
      window.addEventListener('message', listener);
      return () => { window.removeEventListener('message', listener); };
    },
    send(event: string, payload: any, transferable?: Array<any>) {
      window.postMessage(
        {source: 'react-devtools-bridge', payload: {event, payload}},
        '*', transferable,
      );
    },
  });
  const agent = new Agent(bridge, getIfReloadedAndProfiling(), onReloadAndProfile);
  ...
  initBackend(hook, agent, window, getIsReloadAndProfileSupported());
  ...
  bridge.send('extensionBackendInitialized');
}
```

`backend.js`가 훅에 등록해 둔 `{Agent, Bridge, initBackend, ...}`를 꺼내, 페이지 안 `window.postMessage` 기반 Wall로 `Bridge`를 만들고 `Agent`·`initBackend`까지 조립한다. Wall의 `listen`이 `source: 'react-devtools-content-script'`만 받아들이고 `send`가 `source: 'react-devtools-bridge'`로 태그를 붙이는 게 핵심 — 같은 `window`에 여러 메시지가 섞여 흐르므로 **출처 태그로 자기 채널을 구분**한다. content script proxy(`proxy.js`)는 이 두 태그를 보고 chrome 포트와 중계한다. 마지막 `bridge.send('extensionBackendInitialized')`는 "백엔드가 리스너를 달았으니 이제 메시지를 보내도 된다"고 프론트엔드에 알리는 신호다.

### `connectToDevTools` vs `connectWithCustomMessagingProtocol` — core의 두 진입점

core 백엔드는 연결 방식을 두 가지로 연다. 하나는 위에서 본 WebSocket 기반 `connectToDevTools`. 다른 하나는 **매체를 호출자가 정하게** 하는 `connectWithCustomMessagingProtocol`이다 (`backend.js`).

```js
const wall: Wall = {
  listen(fn: Function) {
    onSubscribe(fn);
    return () => { onUnsubscribe(fn); };
  },
  send(event: string, payload: any) {
    onMessage(event, payload);
  },
};
const bridge: BackendBridge = new Bridge(wall);
...
const unsubscribeBackend = initBackend(hook, agent, window, isReloadAndProfileSupported);
return unsubscribeBackend;
```

여기서는 WebSocket을 강제하지 않고, 호출자가 넘긴 `onSubscribe`/`onUnsubscribe`/`onMessage`를 그대로 Wall에 꽂는다. Flipper처럼 자체 메시징 채널을 가진 통합이 이걸로 붙는다. **즉 core는 "WebSocket Wall(편의)"과 "임의 Wall(유연)" 두 길을 동시에 제공**한다 — 이게 fusebox·Flipper 같은 비표준 호스트가 같은 백엔드 코어를 재사용하는 비결이다.

### `startServer` / `initialize` — standalone 프론트엔드의 소켓 Wall

standalone 프론트엔드(`standalone.js`)는 `startServer`로 `ws.Server`를 띄우고, 연결마다 `initialize(socket)`로 소켓 Wall을 만든 뒤 `Store`를 생성하고 `reload()`로 `<DevTools/>`를 렌더한다.

```js
function initialize(socket: WebSocket) {
  ...
  bridge = new Bridge({
    listen(fn) { listeners.push(fn); return () => {/* splice */}; },
    send(event, payload, transferable) {
      if (socket.readyState === socket.OPEN) {
        socket.send(JSON.stringify({event, payload}));
      }
    },
  });
  store = new Store(bridge, {
    checkBridgeProtocolCompatibility: true,
    supportsTraceUpdates: true,
    supportsClickToInspect: true,
  });
  ...
  reload();
}
```

백엔드 Wall(`connectToDevTools`)과 정확히 거울상이다 — 한쪽이 `ws.send(JSON.stringify)`면 반대쪽도 `socket.send(JSON.stringify)`, 한쪽 `onmessage`가 파싱하면 반대쪽도 파싱한다. **Wall은 양 끝이 같은 직렬화 규약을 공유하기만 하면 되는, 대칭적 계약**임을 standalone이 가장 선명하게 보여준다.

## 설계 포인트 / 확장점

- **`Wall`이 유일한 변형 지점이다.** 네 패키지 전부가 `Agent`·`Bridge`·`Store`·`initBackend`·`DevTools`를 그대로 쓰고, 새로 작성하는 것은 `listen`/`send` 두 함수뿐이다. 환경 차이(프로세스 경계·전송 매체·직렬화)는 전부 이 두 함수 안에 갇힌다. 코어는 "메시지가 어떻게 운반되는지" 전혀 모른다.

- **백엔드 주입의 4가지 모델.** ① 확장은 *등록 후 지연 활성화*(`hook.backends.set` → `activateBackend`) — 페이지 React 버전에 맞는 백엔드를 골라야 해서. ② standalone은 *같은 컨텍스트 직접 실행*(`connectToDevTools`) 또는 *http 스크립트 서빙*. ③ inline은 *호스트가 `activate(window)` 직접 호출*. ④ fusebox는 *Hermes 런타임 임베드*(주입 코드가 이 패키지 밖). 환경이 백엔드 코드를 페이지에 넣을 수 있는 자유도에 따라 갈린다.

- **컴포넌트 필터는 프론트엔드가 소유한다 — 셸마다 전달법이 다르다.** 필터는 프론트엔드 localStorage에 저장되는데 백엔드는 그걸 못 읽는다. standalone은 http 스크립트에 **문자열로 주입**, inline은 `getSavedPreferences`/`savedPreferences` **postMessage 왕복**, 확장은 content script가 중계한다. "어디에 저장되고 누가 못 읽는가"라는 같은 제약을 셸마다 다른 메커니즘으로 우회한다.

- **fork가 아니라 별도 패키지다.** scheduler의 `forks/`처럼 같은 모듈을 파일 교체하는 구조가 아니라, 각 변형이 코어(`react-devtools-shared`)를 `import`하는 **독립 npm 패키지**다. 빌드도 각자 webpack 설정을 갖는다(`webpack.backend.js`, `webpack.config.frontend.js` 등). "환경별 교체본"이 아니라 "환경별 래퍼"라는 점에서, 런타임 if 분기나 파일 fork와는 다른 차원의 변형이다.

- **재연결·재시도는 매체 특성을 반영한다.** WebSocket 셸(core·standalone)만 `scheduleRetry`/`startServerTimeoutID` 같은 재연결 로직을 갖는다 — 네트워크 매체라 끊길 수 있어서다. postMessage 셸(inline)이나 같은 프로세스 셸은 끊김 개념이 없어 이런 코드가 없다.

## 정리

React DevTools의 패키징 변형은 **하나의 코어(`Agent`·`Bridge`·`Store`·`initBackend`·`DevTools`)를 환경별 셸로 감싼 것**이다. 모든 셸이 공유하는 추상은 `Wall {listen, send}` 하나뿐이고, 각 패키지가 실제로 작성하는 핵심은 이 두 함수의 구현이다. 확장은 `window.postMessage`(출처 태그) + `chrome.runtime` 포트를 content script proxy로 중계하고 백엔드를 훅에 등록 후 버전에 맞춰 활성화한다. standalone(`react-devtools-core`)은 WebSocket을 Wall로 삼아 `JSON.stringify` 대칭 채널을 만들고, 백엔드를 같은 컨텍스트에서 직접 실행하거나 http로 서빙한다. inline은 같은 탭의 iframe ↔ 부모를 `postMessage`로 잇고 호스트가 `activate(window)`를 직접 부른다. fusebox는 프론트엔드만 제공하고 Wall은 호스트(CDP)가 주입한다. 네 경우 모두 "운반은 셸이, 의미는 코어가"라는 경계가 일관되게 유지된다 — 이 경계가 같은 DevTools를 브라우저·Electron·웹페이지·React Native에 동시에 배포하게 하는 설계의 핵심이다.
