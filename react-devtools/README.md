# react-devtools — React 내부를 들여다보는 분산 디버거

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-devtools-shared`

## 한 줄 정의

`react-devtools-shared`는 **검사 대상 앱(페이지·React Native·서버)의 Fiber 트리를 가로채 읽고, 그 변화를 직렬화해 별도 컨텍스트의 DevTools 패널 UI로 옮겨 그리는, 환경 독립적인 코어**다. "브라우저 확장 프로그램"으로 알려진 React DevTools의 두뇌·심장·UI가 전부 이 한 패키지에 들어 있고, 각 배포 환경(확장·standalone·inline·fusebox)은 이 코어를 얇게 감싸는 셸일 뿐이다.

## 이 모듈이 푸는 문제

DevTools가 풀어야 하는 근본 제약은 하나다. **검사하는 쪽(패널 UI)과 검사받는 쪽(React 앱)은 같은 메모리를 공유하지 않는다.** 브라우저 확장에서 backend는 검사 대상 탭의 페이지 안에, frontend는 별도 DevTools 패널에 산다. React Native에서는 디바이스(backend)와 데스크톱 디버거(frontend)가 WebSocket으로 갈라져 있고, standalone 셸에서는 프로세스가 아예 다르다. 직접 함수 호출도, 객체 참조 공유도 불가능하다.

그래서 이 모듈은 "같은 메모리"라는 가정을 버리고 **메시지를 직렬화해 한 통로로 주고받는** 구조를 택한다. 그 결과 네 개의 책임으로 쪼개진 분산 시스템이 된다.

- **backend** — 검사 대상과 **같은 JS 컨텍스트**에서 돌며 Fiber 트리를 순회하고, 매 커밋(commit)마다 mount/unmount/reorder를 **정수 배열(operations)**로 압축한다.
- **bridge** — backend와 frontend 사이의 유일한 통로. 전송 수단(`postMessage`·소켓·포트)의 차이를 `Wall` 인터페이스 뒤로 숨기고, 그 위에서 메시지 배치와 프로토콜 버전 협상을 처리한다.
- **store** — frontend 쪽에서 operations 배열을 **디코딩**해 컴포넌트 트리를 복원하는, backend 업데이트의 단일 진실 공급원(single source of truth).
- **frontend UI** — Store 위에 올라가는 실제 React 앱. 트리 패널·인스펙터·Profiler·Timeline을 그린다. 비동기로 오는 백엔드 데이터는 Suspense + 캐시로 다룬다.

즉 이 모듈은 **"앱의 내부 상태를 어떻게 가로채고(backend), 어떻게 옮기고(bridge), 어떻게 복원해(store) 어떻게 그리는가(frontend)"**의 한 줄기를 책임진다. 실제로 어디서 도는지(확장·RN·Electron)는 8장의 셸들이 채운다.

## 의존 관계

```
   ┌──────────────────── 검사 대상 (페이지 / RN 앱 / Hermes) ────────────────────┐
   │                                                                            │
   │  react-dom / react-reconciler ──onCommitFiberRoot 등──▶                     │
   │      __REACT_DEVTOOLS_GLOBAL_HOOK__  (installHook 가 페이지에 먼저 심음)      │
   │                              │                                             │
   │                     initBackend  ──▶  Agent  ◀──▶  RendererInterface        │
   │                                          │            (fiber/legacy/flight) │
   └──────────────────────────────────────────┼─────────────────────────────────┘
                                               │  bridge.send / addListener
                                    ┌──────────▼──────────┐
                                    │   Bridge  (Wall 위)  │   ← 직렬화된 메시지만
                                    └──────────┬──────────┘
                                               │  operations(정수 배열) 등
   ┌──────────────────────────────────────────▼─────────────────────────────────┐
   │  DevTools 패널 (확장 panel / Electron 창 / iframe / fusebox)                 │
   │                                                                            │
   │     Store  ──mutated/roots──▶  DevTools.js (React UI)                       │
   │       └ operations 디코딩       └ Components · Inspector · Profiler · Timeline │
   └────────────────────────────────────────────────────────────────────────────┘

   감싸는 셸 (이 코어에 의존):
     react-devtools-extensions · react-devtools-core · react-devtools(Electron)
     react-devtools-inline · react-devtools-fusebox · react-devtools-shell(개발용)
   곁들이는 패키지: react-devtools-timeline (Timeline 캔버스 뷰)
```

- **이 모듈에 의존하는 것**: 위의 6개 배포 패키지가 `react-devtools-shared`의 코어 조각(`installHook`·`initBackend`·`Agent`·`Bridge`·`Store`·`DevTools` 컴포넌트)을 조립해 각자의 환경에 끼워 넣는다(8장).
- **이 모듈이 의존하는 것**: 런타임에는 검사 대상 React가 호출해 주는 전역 훅 이벤트(`onCommitFiberRoot` 등)와, 셸이 제공하는 `Wall`(전송 통로)에 의존한다. frontend UI는 React 자신과 `react-devtools-timeline`을 쓴다. hook 이름 복원은 소스맵 파서(`source-map`)를 Web Worker에서 돌린다(6장).
- **경계의 핵심**: backend와 frontend는 **직렬화 가능한 메시지** 외에는 서로에게 접근할 수 없다. 이 한 줄의 제약이 operations 인코딩(3장)·Store 디코딩(5장)·Suspense 기반 비동기 UI(6장)를 모두 강제한다.

## 하위 챕터

읽는 순서는 번호 순을 권한다. 1·2장에서 경계와 통로를 잡고, 3~5장에서 데이터가 흐르는 한 줄기(backend 인코딩 → bridge → store 디코딩)를 따라간 뒤, 6~8장에서 UI·프로파일링·배포 변형으로 넓힌다.

1. [01-아키텍처와-글로벌-훅.md](01-아키텍처와-글로벌-훅.md) — 왜 backend↔bridge↔frontend↔store로 쪼개졌는가(실행 컨텍스트 경계), 페이지보다 먼저 주입되는 전역 훅 `__REACT_DEVTOOLS_GLOBAL_HOOK__`의 정체(`installHook`), 그리고 `initBackend`가 훅 이벤트를 `Agent`에 잇는 첫 배선.
2. [02-브리지-프로토콜과-Wall.md](02-브리지-프로토콜과-Wall.md) — 전송 수단의 차이를 숨기는 최소 인터페이스 `Wall`, 그 위에 얹혀 양방향 `EventEmitter`처럼 동작하는 `Bridge` 클래스, 메시지 배치와 `BRIDGE_PROTOCOL` 버전 협상.
3. [03-백엔드-Fiber-트리-관찰과-operations-인코딩.md](03-백엔드-Fiber-트리-관찰과-operations-인코딩.md) — 렌더러 종류를 판별해 알맞은 `attach` 구현(fiber/legacy/flight)을 붙이는 법, Fiber 트리 순회로 mount/unmount/reorder를 정수 배열(operations)로 압축하는 인코딩, 컴포넌트 필터.
4. [04-Agent-백엔드-조정자와-명령-처리.md](04-Agent-백엔드-조정자와-명령-처리.md) — bridge(메시지 채널)와 여러 `RendererInterface`(렌더러별 검사 API) 사이에 앉아 명령을 변환하는 교차로 `Agent`. `inspectElement`의 비동기 요청 흐름, in-page 하이라이트(`Highlighter`)·리렌더 시각화(`TraceUpdates`), 설정 전파.
5. [05-Store-operations-디코딩과-트리-모델.md](05-Store-operations-디코딩과-트리-모델.md) — frontend의 단일 진실 공급원 `Store`. operations 숫자 배열을 디코딩해 `Element` 트리 복원, 가상 스크롤을 위한 weight(가중치) 계산, `mutated`·`roots` 이벤트로 UI를 다시 그리게 하는 EventEmitter.
6. [06-프론트엔드-UI-컴포넌트-인스펙터.md](06-프론트엔드-UI-컴포넌트-인스펙터.md) — Store 위에 올라가는 React UI. 비동기로 오는 컴포넌트 상세(props·state·hooks)를 Suspense + 캐시로 다루는 "클릭 → 캐시 → 화면" 파이프라인, 소스맵을 역파싱해 익명 hook에 이름을 붙이는 `parseHookNames` 파이프라인.
7. [07-프로파일러와-타임라인.md](07-프로파일러와-타임라인.md) — 커밋별 렌더 비용을 막대로 보는 Profiler 탭과 시간축에 펼치는 Timeline 탭. 리컨실러의 `mark*` 훅 수집(backend) → `ProfilingDataBackend` 직렬화(bridge) → `ProfilerStore`·`ProfilingCache` 재가공(frontend)으로 이어지는 프로파일링 데이터의 생애주기.
8. [08-패키징-변형-확장-standalone-inline-fusebox.md](08-패키징-변형-확장-standalone-inline-fusebox.md) — 같은 코어가 네 환경(브라우저 확장·standalone·inline·fusebox)에 배포될 때 `Wall`을 무엇으로 구현하고 backend를 검사 대상에 어떻게 주입하는지의 비교. `config/DevToolsFeatureFlags.*.js` 변형도 함께.

## 전체 디렉토리 구조

소스 루트는 `packages/react-devtools-shared/src/`. 4분할 책임이 디렉토리에 거의 그대로 드러난다 — 루트의 진입 파일들(훅·bridge), `backend/`(가로채기·인코딩), `devtools/`(Store·frontend UI), `hooks/`(hook 이름 복원), `frontend/`·`config/`(타입·빌드 변형).

```
packages/react-devtools-shared/src/
│
├── hook.js                       ── installHook: __REACT_DEVTOOLS_GLOBAL_HOOK__ 설치        [01]
├── bridge.js                     ── Bridge 클래스 + 이벤트 카탈로그 + BRIDGE_PROTOCOL        [02]
├── events.js                     ── Bridge의 부모인 작은 EventEmitter                       [02]
├── UnsupportedBridgeOperationError.js  ── 모르는 메시지 수신 시 에러                          [02]
├── attachRenderer.js             ── 렌더러 capability를 보고 attach 구현 선택                [03]
├── backendAPI.js                 ── frontend 비동기 요청 헬퍼(요청/응답 짝맞춤)              [04]
├── constants.js                  ── 트리 연산 코드(TREE_OPERATION_*)·빌드 식별 상수          [01]
├── hookNamesCache.js             ── hook 이름의 Suspense 캐시                                [06]
├── inspectedElementCache.js      ── props/state/hooks 데이터의 Suspense 캐시                 [06]
├── inspectedElementMutableSource.js
├── dynamicImportCache.js · hookSourceLocation.js · symbolicateSource.js
├── utils.js · isArray.js · storage.js · Logger.js · PerformanceLoggingUtils.js
├── registerDevToolsEventLogger.js
│
├── backend/                      ── 검사 대상과 같은 컨텍스트에서 도는 "두뇌"
│   ├── index.js                  ── initBackend: 훅 이벤트를 Agent에 배선                    [01]
│   ├── agent.js                  ── Agent: 명령 조정 교차로                                  [04]
│   ├── types.js                  ── DevToolsHook·ReactRenderer·RendererInterface 타입        [01]
│   ├── profilingHooks.js         ── 리컨실러 mark*() 수집                                    [07]
│   ├── fiber/                    ── OSS 기본 렌더러 attach (renderer.js)                     [03]
│   ├── legacy/                   ── react-dom@15 등 legacy fork                              [03]
│   ├── flight/                   ── 서버 컴포넌트(Flight) fork                               [03]
│   ├── shared/                   ── component stack·console patching·ReactSymbols
│   ├── utils/                    ── 콘솔 인자 포맷·스택 파싱
│   ├── views/                    ── in-page 화면 효과
│   │   ├── Highlighter/          ── 요소 하이라이트 오버레이                                 [04]
│   │   └── TraceUpdates/         ── 리렌더 노드 사각형 시각화                                [04]
│   ├── NativeStyleEditor · StyleX · DevToolsNativeHost.js
│
├── devtools/                     ── frontend: Store + React UI
│   ├── store.js                  ── Store: operations 디코딩, 트리 단일 진실 공급원          [05]
│   ├── ProfilerStore.js          ── 프로파일링 데이터 frontend 모델                          [07]
│   ├── ProfilingCache.js         ── Flamegraph·Ranked lazy 계산                              [07]
│   ├── cache.js · constants.js · utils.js · index.js
│   ├── ContextMenu/
│   └── views/                    ── 패널 UI 컴포넌트 트리
│       ├── DevTools.js           ── 최상위 UI + Context 적층                                 [06]
│       ├── Components/           ── 트리 패널·인스펙터(Tree·Element·Inspected*·TreeContext)  [06]
│       ├── Profiler/             ── Flamegraph·Ranked·CommitTreeBuilder                      [07]
│       ├── InspectedElement · Editor · Settings · SuspenseTab · ErrorBoundary
│       └── 공통 위젯(Button·TabBar·ModalDialog·ThemeProvider ...)
│
├── frontend/                     ── frontend 전용 타입·훅·유틸
│   ├── types.js
│   ├── hooks/useExtensionComponentsPanelVisibility.js
│   └── utils/withPermissionsCheck.js
│
├── hooks/                        ── hook 이름 복원(소스맵 파싱)                              [06]
│   ├── parseHookNames/           ── index·loadSourceAndMetadata·parse*.worker
│   ├── SourceMapConsumer.js · SourceMapMetadataConsumer.js · SourceMapUtils.js
│   ├── astUtils.js · generateHookMap.js · getHookNameForLocation.js
│   └── ErrorTester.js
│
├── config/                       ── 빌드별 feature flag fork                                 [08]
│   ├── DevToolsFeatureFlags.default.js       (기본)
│   ├── DevToolsFeatureFlags.core-oss.js / core-fb.js
│   └── DevToolsFeatureFlags.extension-oss.js / extension-fb.js
│
├── errors/                       ── 전용 에러 타입(Timeout·Permission·UnknownHook ...)
├── hydration.js                  ── 검사 데이터 dehydrate/hydrate
└── __tests__/

감싸는 셸 패키지 (별도 디렉토리, 이 코어에 의존 — [08]):
  packages/react-devtools-extensions/   브라우저 확장
  packages/react-devtools-core/         standalone backend/frontend
  packages/react-devtools/              Electron 앱
  packages/react-devtools-inline/       같은 탭 iframe
  packages/react-devtools-fusebox/      Hermes 디버거 임베드
  packages/react-devtools-timeline/     Timeline 캔버스 뷰
  packages/react-devtools-shell/        로컬 개발용 셸
```

각 챕터 끝의 `[NN]`은 해당 파일/디렉토리를 깊게 다루는 챕터 번호다. 위 맵에 모든 파일을 다 적지는 않았다 — `devtools/views/Components/`처럼 큰 디렉토리는 대표 파일만 골랐고, 세부는 6·7장에서 다룬다.
