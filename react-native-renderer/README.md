# react-native-renderer — React Native 호스트 렌더러 (Fabric)

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-native-renderer@16.0.0`

## 한 줄 정의

`react-native-renderer`는 **`react-reconciler`가 계산한 트리 변경을 React Native의 네이티브 뷰 계층(Fabric)에 반영하는 호스트 렌더러**다. `react-dom`이 같은 React 트리를 브라우저 DOM에 그린다면, 이 패키지는 그 트리를 RN의 C++ shadow node 트리에 그리고, 네이티브에서 올라온 터치·스크롤 이벤트를 React의 합성 이벤트로 되돌린다.

```js
// fabric.js — 번들 진입점은 ReactFabric 하나만 노출한다
export * from './src/ReactFabric';
```

## 이 모듈이 푸는 문제

`react-reconciler`는 화면이 DOM인지 네이티브 뷰인지 **모른다.** 재조정(reconciliation)으로 "무엇이 어떻게 바뀌어야 하는가"를 계산할 뿐, 실제로 뷰를 만들고 붙이고 바꾸는 일은 **호스트 설정(host config)** 이라는 인터페이스(`react-reconciler/src/forks/ReactFiberConfig.*.js`)에 위임한다. `react-native-renderer`는 그 host config의 **Fabric 구현**을 들고, 그 위에 RN 앱이 호출하는 공개 API를 얹은 패키지다.

웹과 다른 RN만의 제약이 이 모듈의 설계를 결정한다.

- **DOM이 없다.** 노드는 JS가 아니라 C++(Fabric) 쪽 트리에 산다. JS는 정수 태그(`reactTag`)와 얇은 래퍼로만 그것을 가리킨다. 그래서 ref·`findNodeHandle`·DevTools는 *public instance ↔ fiber ↔ shadow node* 3자 매핑을 건너다녀야 한다(3장).
- **노드를 직접 수정하지 않는다.** Fabric은 mutation이 아니라 **persistent(불변) 커밋 모델**이다. 속성이 바뀌면 노드를 직접 고치지 않고 **새 노드를 복제(clone)** 해 통째로 교체한다(2장).
- **실제 이벤트 전파가 없다.** 캡처/버블 단계가 없으니, 네이티브가 던진 raw 이벤트를 받아 **Fiber 트리 구조만으로 two-phase 전파를 흉내** 낸다(4장). 거기에 더해, 하나의 제스처를 한 뷰가 독점하도록 협상하는 **Responder 시스템**이라는 RN 고유 메커니즘이 있다(5장).

> **Paper는 제거되었다.** 과거 이 패키지는 레거시 Paper 렌더러와 Fabric을 함께 담았으나, 이 버전의 번들 진입점은 `fabric.js` 하나이며 본문은 **Fabric 전용**이다. UIManager 등 네이티브 측 API는 RN이 글로벌·private 인터페이스로 주입한다.

## 의존 관계

```
        ┌──────────────────────────────────────────────┐
  사용처 │  React Native 프레임워크 / RN 앱 코드          │
        │   ReactFabric.render() · findNodeHandle() 등   │
        └───────────────────────┬──────────────────────┘
                                │ 공개 API 호출
                  ┌─────────────▼──────────────┐
                  │   react-native-renderer     │
                  │      (이 패키지, fabric.js)   │
                  └──────┬───────────────┬───────┘
       host config 위임 │               │ 네이티브 인터페이스 사용
                        ▼               ▼
            ┌────────────────────┐   ┌──────────────────────────────┐
            │  react-reconciler   │   │ RN private interface (C++)    │
            │  (Fiber 재조정 엔진) │   │  nativeFabricUIManager        │
            │  + scheduler        │   │  ReactNativeViewConfigRegistry │
            └────────────────────┘   │  RawEventEmitter / DOMRegistry │
                                     └──────────────────────────────┘
```

- **이 패키지에 의존하는 쪽**: React Native 프레임워크가 `ReactFabric`을 호출해 surface를 렌더하고, `findNodeHandle`·`dispatchCommand` 같은 호환 API를 쓴다.
- **이 패키지가 의존하는 쪽**:
  - `react-reconciler` — 트리 재조정 엔진. 이 모듈은 그 host config 슬롯(`ReactFiberConfigFabric.js`)을 채워 넣는다. `scheduler`는 reconciler를 통해 간접 사용한다(`package.json`의 직접 의존성이기도 하다).
  - **RN private interface** — `nativeFabricUIManager`(노드 생성/복제/커밋), `ReactNativeViewConfigRegistry`(ViewConfig 등록), `RawEventEmitter` 등은 RN이 글로벌·private 모듈로 주입한다. OSS 빌드에는 이들의 **mock**이 `src/__mocks__/react-native/`에 들어 있다.
- **외부 계약**: `ReactNativeTypes.js`가 `ViewConfig`·`ReactFabricType`·`PublicInstance` 등 RN과 주고받는 타입을 정의한다.

## 하위 챕터

읽는 순서는 번호 순이다. "부팅(01) → 호스트 설정(02) → 노드 매핑(03) → 이벤트(04) → 제스처(05)"로 바깥 껍데기에서 안쪽 메커니즘으로 들어간다.

1. [01-패키지-구조와-진입점.md](01-패키지-구조와-진입점.md) — 패키지의 책임과 디렉토리 구성, 번들 진입점 `fabric.js`, `ReactFabric.render()`/`stopSurface()`/`createPortal()`이 root를 만들고 reconciler(`createContainer`/`updateContainer`)에 위임하는 방식, 로드 시점의 injection 순서, Paper 제거 후 Fabric 전용이라는 점.
2. [02-호스트-설정-Fabric-host-config.md](02-호스트-설정-Fabric-host-config.md) — host config 본체 `ReactFiberConfigFabric.js`. `createInstance`가 JS 객체에서 네이티브 shadow node를 만드는 과정(ViewConfig·attribute payload·`createNode`), DOM과 달리 매번 노드를 복제(clone)하는 **persistent / no-mutation 커밋 모델**, reconciler 우선순위 ↔ Fabric 네이티브 우선순위 변환(`resolveUpdatePriority`).
3. [03-public-인스턴스와-노드-탐색.md](03-public-인스턴스와-노드-탐색.md) — *public instance ↔ fiber ↔ shadow node* 3자 매핑. `ReactNativePublicCompat.js`의 `findNodeHandle` 등 호환 API, `ReactFabricComponentTree.js`의 node↔fiber 변환, `ReactNativeFiberInspector.js`의 좌표 → 뷰 계층 역추적.
4. [04-이벤트-시스템과-디스패치.md](04-이벤트-시스템과-디스패치.md) — 네이티브가 던진 raw 이벤트의 단일 진입점 `dispatchEvent`. `legacy-events/`의 plugin 레지스트리·`ReactNativeBridgeEventPlugin`이 트리 구조만으로 시뮬레이션하는 캡처/버블 전파, 합성 이벤트 풀링과 dispatch 배칭, feature flag로 갈리는 레거시 ↔ 네이티브 EventTarget 경로.
5. [05-Responder-터치-제스처-시스템.md](05-Responder-터치-제스처-시스템.md) — RN 고유의 "전역적·단일 상호작용 잠금" Responder 시스템(`ResponderEventPlugin.js`). 단 하나의 responder를 뽑는 협상(negotiation), 터치 시작/이동/종료의 분류와 이력 추적(`ResponderTouchHistoryStore`), 네이티브 통지(`GlobalResponderHandler`).

## 전체 디렉토리 구조

```
packages/react-native-renderer/
│
├── fabric.js                  ★ 번들 진입점 → export * from src/ReactFabric  [1장]
├── package.json               name: "react-native-renderer", version 16.0.0
│                              (deps: scheduler · peer: react)
└── src/
    │
    ├── ReactFabric.js                    ★ 공개 진입 모듈 — render/stopSurface/createPortal [1장]
    ├── ReactNativeTypes.js               ★ 공개 계약 타입 (ViewConfig·ReactFabricType)      [1장]
    ├── ReactFabricInjection.js              로드 시 plugin·tree 주입 (entry side-effect)    [1장]
    ├── ReactNativeInjectionShared.js        injection 공통 부분
    ├── ReactNativeFeatureFlags.js            RN 글로벌에서 읽는 lazy feature flag           [4장]
    │
    ├── ReactFiberConfigFabric.js          ★ Fabric host config 본체 (createInstance·clone 커밋) [2장]
    ├── ReactFiberConfigFabricWithViewTransition.js  view transition 변형 host config
    │
    ├── ReactNativePublicCompat.js         ★ findNodeHandle 등 호환 공개 API               [3장]
    ├── ReactFabricComponentTree.js        ★ node ↔ fiber 변환                             [3장]
    ├── ReactNativeFiberInspector.js       ★ 좌표 → 뷰 계층 역추적 (DevTools)              [3장]
    ├── ReactNativeGetListener.js             fiber + 이벤트명 → prop listener 추출          [4장]
    │
    ├── ReactFabricEventEmitter.js         ★ dispatchEvent — 네이티브 raw 이벤트 진입점     [4장]
    ├── ReactNativeBridgeEventPlugin.js    ★ 트리 기반 캡처/버블 전파 시뮬레이션            [4장]
    ├── ReactNativeEventPluginOrder.js        plugin 처리 순서 (Responder가 먼저)            [4·5장]
    ├── LegacySyntheticEvent.js               레거시 합성 이벤트 wrapper
    ├── ReactFabricGlobalResponderHandler.js  responder 확정 시 네이티브 통지               [5장]
    │
    ├── legacy-events/                      ★ 웹에서 포크해 온 plugin 기반 이벤트 인프라
    │   ├── EventPluginRegistry.js             plugin 등록·이름 → plugin 매핑               [4장]
    │   ├── EventPluginUtils.js                listener 추출·실행 유틸                       [4장]
    │   ├── EventBatching.js                   dispatch 큐 배칭/flush                        [4장]
    │   ├── ReactGenericBatching.js            batchedUpdates 경계
    │   ├── SyntheticEvent.js                  합성 이벤트 + 풀링                            [4장]
    │   ├── ResponderSyntheticEvent.js         responder 전용 합성 이벤트                    [5장]
    │   ├── ResponderEventPlugin.js         ★ responder 협상 핵심 plugin                    [5장]
    │   ├── ResponderTouchHistoryStore.js   ★ 터치 이력(시작/이동/종료) 추적                [5장]
    │   ├── ResponderTopLevelEventTypes.js     responder 관련 top-level 이벤트 정의          [5장]
    │   ├── TopLevelEventTypes.js              top-level 이벤트 타입
    │   ├── PluginModuleType.js                plugin 모듈 인터페이스 타입
    │   ├── ReactSyntheticEventType.js         합성 이벤트 타입
    │   ├── accumulate.js / accumulateInto.js / forEachAccumulated.js  단일↔배열 누적 유틸
    │
    ├── __mocks__/react-native/Libraries/ReactPrivate/   OSS 테스트용 RN private interface mock
    │   ├── InitializeNativeFabricUIManager.js    nativeFabricUIManager mock
    │   ├── ReactNativeViewConfigRegistry.js      ViewConfig 등록소 mock
    │   ├── createAttributePayload.js / diffAttributePayloads.js / deepDiffer.js  속성 payload mock
    │   ├── createPublicInstance.js / createPublicTextInstance.js / createPublicRootInstance.js
    │   ├── getNodeFromPublicInstance.js / getNativeTagFromPublicInstance.js
    │   └── RawEventEmitter.js · ReactNativePrivateInterface.js 등
    │
    └── __tests__/                          ReactFabric / ResponderEventPlugin / EventPluginRegistry 테스트
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 OSS 기본 빌드(Fabric, mock RN interface)를 기준으로 설명하고, RN 내부 빌드(`native-fb`)나 네이티브 EventTarget 경로 같은 변형은 해당 챕터에서 차이점만 짚는다.
