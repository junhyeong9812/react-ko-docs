# react-dom-bindings — React와 실제 DOM을 잇는 결합 코드

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-dom-bindings@19.3.0` (private)
> 소스: `packages/react-dom-bindings/src`

## 한 줄 정의

`react-dom-bindings`는 호스트 환경을 모르는 `react-reconciler`·`react-server`의 **추상 명령**("이 노드를 만들어라 / 이 prop을 반영해라 / 이 이벤트를 들어라 / 이 HTML을 흘려보내라")을 **진짜 브라우저 DOM 조작과 HTML 문자열**로 번역하는, `react-dom` 전용 구현 디테일 묶음이다.

## 이 모듈이 푸는 문제

React의 핵심 엔진(reconciler, Fizz, Flight)은 의도적으로 호스트 환경에 무지하다. 같은 reconciler가 브라우저(`react-dom`)·네이티브(`react-native-renderer`)·테스트(`react-test-renderer`) 위에서 똑같이 돌 수 있어야 하기 때문이다. 그래서 엔진은 "host config"라 부르는 **함수 묶음 인터페이스**만 호출하고, 그 구현을 호스트가 채워 넣는다. `react-dom-bindings`는 그 인터페이스의 **DOM 구현**이다.

`package.json`이 성격을 그대로 말한다 — 독립 배포되는 npm 패키지가 아니라(`"private": true`), `react-dom` 빌드가 깊은 경로로 끌어다 쓰는 내부 구현이다.

```json
"name": "react-dom-bindings",
"description": "React implementation details for react-dom.",
"private": true,
"peerDependencies": { "react": "^19.0.0" }
```

이 모듈이 실제로 푸는 문제들은 다음과 같다.

- **DOM ↔ Fiber 매핑** — 이벤트가 들어온 `event.target`(순수 DOM 노드)에서 어느 컴포넌트가 처리해야 하는지 역추적하고, 커밋 단계에서 Fiber로부터 DOM 노드를 찾는 양방향 다리(`ReactDOMComponentTree.js`).
- **인스턴스 생성·트리 변형** — `createElement`·`appendChild`·텍스트 교체 등 커밋 단계의 실제 mutation(`ReactFiberConfigDOM.js`).
- **prop 적용·스타일 diffing** — JSX의 `className`·`style`·`value` 등을 attribute/property로 번역하고, 업데이트 시 이전/다음 props를 diff(`ReactDOMComponent.js`·`CSSPropertyOperations.js`).
- **제어 컴포넌트** — 브라우저가 멋대로 바꾼 `<input>`/`<select>`/`<textarea>` 값을 React 선언값으로 되돌리고, 커밋 중 날아간 포커스·선택 영역을 복원.
- **이벤트 위임 시스템** — 개별 노드 대신 루트 컨테이너 한 곳에 리스너를 걸고, 발화 시 합성 이벤트(SyntheticEvent)로 정규화해 fiber 트리를 따라 디스패치.
- **하이드레이션·리소스 모델** — SSR이 남긴 DOM 노드를 새로 만들지 않고 "주워" fiber에 붙이고, `<link>`/`<script>`/`<title>`을 문서 전역에서 중복 제거·호이스팅.
- **서버 렌더링 host config** — Fizz(스트리밍 HTML)와 Flight(RSC 직렬화) 두 엔진을 위한 DOM 번역기.

## 의존 관계 (누가 쓰고, 무엇에 의존하나)

`react-dom-bindings`는 위로는 `react-dom` 빌드가 직접 import해 쓰고, 옆으로는 reconciler/server 엔진이 **fork 파일을 통해** host config를 끌어간다. 아래로는 `react`·`shared`의 공용 모듈에 의존한다.

```
                        ┌───────────────────────────────────────────┐
       (직접 import)    │              react-dom                     │
   ┌────────────────────│  ReactDOMRoot · ReactDOMFizzServer* ·      │
   │                    │  ReactDOMFloat · ReactDOM.js …             │
   │                    └───────────────────────────────────────────┘
   │
   │   (host config를 fork로 끌어감 — 엔진은 경로만 알고 내부는 모름)
   │
   │   react-reconciler/src/forks/ReactFiberConfig.dom.js
   │        └─ export * from 'react-dom-bindings/src/client/ReactFiberConfigDOM'
   │   react-server  (Fizz)  ──▶ server/ReactFizzConfigDOM.js
   │   react-server  (Flight)──▶ server/ReactFlightServerConfigDOM.js
   ▼
┌──────────────────────────────────────────────────────────────────┐
│                     react-dom-bindings/src                        │
│   client/   events/   server/   shared/                           │
└──────────────────────────────────────────────────────────────────┘
   │ 의존 (아래로)
   ▼
┌──────────────────┐   ┌───────────────────────────────────────────┐
│  react           │   │  shared/ (모노레포 공용)                   │
│  (peer ^19.0.0)  │   │  ReactFeatureFlags · ReactDOMSharedInternals │
└──────────────────┘   └───────────────────────────────────────────┘
```

- **누가 쓰나**: `react-dom`의 client/server 진입점들이 직접 import하고, `react-reconciler`와 `react-server`는 자신의 `forks/` 파일에서 이 패키지의 host config를 re-export 한다. 엔진은 `react-dom-bindings`라는 이름조차 코드에 박지 않고, fork 경로만 본다 — 이것이 호스트 교체가 가능한 fork 경계다.
- **무엇에 의존하나**: `react`(peerDependency)와 모노레포 `shared/`(feature flag, 공용 내부 상태)에 의존한다. 반대로 reconciler 내부 구현에는 의존하지 않는다 — host config 인터페이스라는 한 방향 계약만 채운다.

## 하위 챕터 목차

| # | 챕터 | 한 줄 요약 |
|---|------|-----------|
| 01 | [패키지 지도와 DOM 노드 ↔ Fiber 매핑](./01-패키지-지도와-DOM-노드-Fiber-매핑.md) | 패키지 전체 구조를 지도처럼 훑고, `event.target`↔Fiber/Props/이벤트 핸들의 양방향 매핑(`ReactDOMComponentTree.js`)을 본다. |
| 02 | [호스트 설정 — 인스턴스 생성과 트리 변형](./02-호스트-설정-인스턴스-생성과-트리-변형.md) | 커밋 단계가 `createInstance`→`document.createElement`로, 그리고 append/이동/삭제/텍스트 교체로 트리를 변형하는 host config 경로(`ReactFiberConfigDOM.js`). |
| 03 | [prop 적용과 스타일 diffing](./03-prop-적용과-스타일-diffing.md) | `setInitialProperties`/`updateProperties`/`setProp`이 props를 attribute·property로 번역하고, `style` 객체의 "diff 안의 diff"(`CSSPropertyOperations.js`)를 수행한다. |
| 04 | [제어 컴포넌트와 선택 영역 복원](./04-제어-컴포넌트와-선택-영역-복원.md) | `<input>`/`<select>`/`<textarea>`의 값 추적·강제 복원(`inputValueTracking.js`)과 커밋 전후 포커스·선택 범위 복원(`ReactInputSelection.js`). |
| 05 | [이벤트 시스템 — 등록과 위임 디스패치](./05-이벤트-시스템-등록과-위임-디스패치.md) | 루트 컨테이너 한 곳에 모든 이벤트를 위임 등록(`listenToAllSupportedEvents`)하고, 발화 시 `dispatchEvent`→플러그인 추출→리스너 실행으로 잇는 경로. |
| 06 | [합성 이벤트와 이벤트 플러그인](./06-합성-이벤트와-이벤트-플러그인.md) | 네이티브 이벤트를 정규화한 `SyntheticEvent` 팩토리 구조와, `extractEvents`로 합성 이벤트를 만드는 플러그인들(`SimpleEventPlugin`·`ChangeEventPlugin` 등). |
| 07 | [하이드레이션과 리소스 모델](./07-하이드레이션과-리소스-모델.md) | SSR 노드를 새로 만들지 않고 "줍는" 하이드레이션 매칭/경고와, `<link>`/`<script>`/`<title>`을 호이스팅·중복 제거하는 ReactDOMFloat 리소스 체계. |
| 08 | [서버 렌더링 — Fizz와 Flight DOM 설정](./08-서버-렌더링-Fizz와-Flight-DOM-설정.md) | 스트리밍 SSR(Fizz, `ReactFizzConfigDOM.js`)과 RSC 직렬화(Flight, `ReactFlightServerConfigDOM.js`) 두 엔진을 위한 server 쪽 host config와 fizz instruction set. |

## 전체 디렉토리 구조 ASCII 맵

```
packages/react-dom-bindings/
├── package.json                         name: react-dom-bindings (private, react-dom 전용)
└── src/
    │
    ├── client/                          ── 브라우저 DOM host config + DOM 조작 본체
    │   ├── ReactFiberConfigDOM.js        ★ reconciler용 host config 본체(~6,700줄): 인스턴스 생성·
    │   │                                    트리 변형·하이드레이션·리소스(ReactDOMFloat) (02·07장)
    │   ├── ReactDOMComponent.js          ★ setInitialProperties/updateProperties/setProp — prop→DOM 번역 (03·07장)
    │   ├── ReactDOMComponentTree.js      ★ DOM 노드 ↔ Fiber/Props/이벤트핸들 양방향 매핑 (01장)
    │   ├── CSSPropertyOperations.js      setValueForStyles — style 객체 diff·적용 (03장)
    │   ├── CSSShorthandProperty.js       단축 CSS 속성 확장 테이블
    │   ├── DOMPropertyOperations.js      setValueForAttribute/Property — attribute 저수준 기록
    │   ├── DOMNamespaces.js              HTML/SVG/MathML 네임스페이스 전환
    │   ├── DOMAccessibilityRoles.js      role → 암묵적 ARIA 기본값
    │   ├── HTMLNodeType.js               nodeType 상수
    │   ├── ReactDOMContainer.js          유효한 컨테이너 노드 판정
    │   ├── ReactDOMEventHandle.js        명령형 이벤트 핸들 API(createEventHandle)
    │   ├── ReactDOMEventHandleTypes.js     〃 타입
    │   ├── ReactDOMInput.js              <input> 값/checked 제어 (04장)
    │   ├── ReactDOMSelect.js             <select> 선택 제어 (04장)
    │   ├── ReactDOMTextarea.js           <textarea> 값 제어 (04장)
    │   ├── ReactDOMOption.js             <option> 텍스트/선택 처리
    │   ├── ReactInputSelection.js        포커스·선택 영역 저장/복원 (04장)
    │   ├── ReactDOMSelection.js          텍스트 선택 범위 계산 (04장)
    │   ├── inputValueTracking.js         value/checked setter 가로채 사용자 입력 감지 (04장)
    │   ├── ReactDOMSrcObject.js          <video>/<audio> srcObject 특수 처리
    │   ├── ReactDOMUpdatePriority.js      이벤트→업데이트 우선순위(lane) 매핑
    │   ├── ToStringValue.js              안전한 문자열 강제 변환
    │   ├── setTextContent.js             textContent 설정
    │   ├── getActiveElement.js           document.activeElement (iframe 안전)
    │   ├── getNodeForCharacterOffset.js  문자 오프셋 → 텍스트 노드 위치
    │   ├── validateDOMNesting.js         <p> 안의 <div> 등 잘못된 중첩 dev 경고
    │   ├── estimateBandwidth.js          대역폭 추정(리소스 우선순위 힌트)
    │   └── escapeSelectorAttributeValueInsideDoubleQuotes.js  querySelector 안전 이스케이프
    │
    ├── events/                          ── 이벤트 위임 시스템 (05·06장)
    │   ├── DOMPluginEventSystem.js        ★ 등록·디스패치 조정의 중심 (05장)
    │   ├── ReactDOMEventListener.js       ★ 브라우저가 직접 부르는 진입 래퍼 + 우선순위 주입 (05장)
    │   ├── SyntheticEvent.js              ★ 합성 이벤트 "공장" createSyntheticEvent (06장)
    │   ├── EventRegistry.js               네이티브 이벤트 이름 등록 테이블
    │   ├── DOMEventNames.js               top-level 이벤트 이름 상수
    │   ├── DOMEventProperties.js          이벤트 이름 ↔ 의존 네이티브 이벤트 매핑
    │   ├── TopLevelEventTypes.js          top-level 이벤트 타입
    │   ├── EventSystemFlags.js            디스패치 단계 플래그(캡처/버블 등)
    │   ├── PluginModuleType.js            플러그인 모듈 타입
    │   ├── ReactSyntheticEventType.js     DispatchConfig 등 합성 이벤트 타입 (06장)
    │   ├── getListener.js                 fiber props에서 on* 핸들러 추출
    │   ├── getEventTarget.js              이벤트의 실제 target 노드 보정
    │   ├── getEventCharCode.js            keypress charCode 정규화
    │   ├── getVendorPrefixedEventName.js  벤더 프리픽스 이벤트명 탐지
    │   ├── isEventSupported.js            브라우저 이벤트 지원 여부
    │   ├── isTextInputElement.js          텍스트 입력 요소 판정
    │   ├── checkPassiveEvents.js          passive 리스너 지원 감지
    │   ├── EventListener.js               add/removeEventListener 얇은 래퍼
    │   ├── FallbackCompositionState.js    IME 조합 폴백 상태
    │   ├── CurrentReplayingEvent.js       리플레이 중인 이벤트 추적
    │   ├── ReactDOMControlledComponent.js 제어 컴포넌트 복원 큐 (04장)
    │   ├── ReactDOMEventReplaying.js      하이드레이션 중 이벤트 재생 (05·07장)
    │   ├── ReactDOMUpdateBatching.js      이벤트발 업데이트 배칭
    │   ├── forks/
    │   │   └── EventListener-www.js       Meta(www) 빌드용 리스너 fork
    │   └── plugins/                      ── extractEvents 플러그인들 (06장)
    │       ├── SimpleEventPlugin.js        onClick 등 1:1 단순 이벤트
    │       ├── ChangeEventPlugin.js        onChange "값 실제 변경" 합성
    │       ├── EnterLeaveEventPlugin.js    onMouseEnter/Leave 합성
    │       ├── SelectEventPlugin.js        onSelect 합성
    │       ├── BeforeInputEventPlugin.js   onBeforeInput·IME 조합
    │       ├── FormActionEventPlugin.js    <form action={fn}> 서버 액션
    │       └── ScrollEndEventPlugin.js     onScrollEnd 합성
    │
    ├── server/                          ── 서버 렌더링 host config (08장)
    │   ├── ReactFizzConfigDOM.js          ★ Fizz 호스트 설정(~7,100줄) — HTML 생성 본체 (08장)
    │   ├── ReactFizzConfigDOMLegacy.js    레거시(non-streaming) Fizz 설정
    │   ├── ReactDOMLegacyServerStreamConfig.js  레거시 서버 스트림 설정
    │   ├── ReactFlightServerConfigDOM.js  ★ Flight(RSC)용 DOM 리소스 힌트 설정 (08장)
    │   ├── ReactDOMFlightServerHostDispatcher.js  Flight preload/preconnect 디스패처 (08장)
    │   ├── ReactDOMServerExternalRuntime.js  외부 런타임(External Runtime) 진입
    │   ├── escapeTextForBrowser.js        HTML 텍스트 이스케이프
    │   └── fizz-instruction-set/         ── Suspense 자리 바꿔치기용 인라인 <script> 명령 셋
    │       ├── ReactDOMFizzInstructionSetShared.js          공용 명령 본체
    │       ├── ReactDOMFizzInstructionSetInlineCodeStrings.js  인라인 코드 문자열
    │       ├── ReactDOMFizzInstructionSetExternalRuntime.js    외부 런타임 명령 셋
    │       ├── ReactDOMFizzInlineClientRenderBoundary.js   경계 클라이언트 폴백
    │       ├── ReactDOMFizzInlineCompleteBoundary.js       경계 완료 치환
    │       ├── ReactDOMFizzInlineCompleteBoundaryWithStyles.js  스타일 포함 완료
    │       ├── ReactDOMFizzInlineCompleteBoundaryUpgradeToViewTransitions.js  뷰 트랜지션 업그레이드
    │       ├── ReactDOMFizzInlineCompleteSegment.js        세그먼트 완료 치환
    │       ├── ReactDOMFizzInlineFormReplaying.js          폼 액션 리플레이
    │       └── ReactDOMFizzInlineShellTime.js              셸 타이밍 측정
    │
    └── shared/                          ── client·server·events 공용 유틸·검증
        ├── ReactDOMFormActions.js        form action 공용 처리
        ├── ReactFlightClientConfigDOM.js Flight 클라이언트 DOM 설정
        ├── sanitizeURL.js                javascript: URL 등 위험 URL 차단
        ├── isAttributeNameSafe.js        속성 이름 안전성 검사
        ├── getAttributeAlias.js          React prop명 → DOM 속성명 별칭
        ├── possibleStandardNames.js      비표준 prop명 → 표준명 dev 제안
        ├── isCustomElement.js            커스텀 엘리먼트(하이픈 태그) 판정
        ├── isUnitlessNumber.js           단위 없는 CSS 숫자 속성 테이블
        ├── hyphenateStyleName.js         camelCase → kebab-case 스타일명
        ├── crossOriginStrings.js         crossOrigin 속성 정규화
        ├── escapeSelectorAttributeValueInsideDoubleQuotes.js  (shared 사본)
        ├── validAriaProperties.js        유효 ARIA 속성 목록
        ├── warnValidStyle.js             잘못된 style 값 dev 경고
        ├── ReactControlledValuePropTypes.js   제어 컴포넌트 prop dev 검증
        ├── ReactDOMInvalidARIAHook.js     잘못된 ARIA dev 경고
        ├── ReactDOMNullInputValuePropHook.js  null value dev 경고
        ├── ReactDOMUnknownPropertyHook.js     알 수 없는 prop dev 경고
        └── ReactDOMResourceValidation.js  리소스 prop dev 검증
```

> **fork 주의**: `events/forks/EventListener-www.js`는 Meta 내부(www) 빌드용 교체본이고, server의 `*Legacy.js` 파일들은 비스트리밍 레거시 서버 빌드용이다. 본 해설서는 OSS 기본 fork(`client/ReactFiberConfigDOM.js`·`server/ReactFizzConfigDOM.js`)를 기준으로 설명하며, 어느 빌드에서 어느 fork가 쓰이는지는 각 챕터에서 짚는다.

각 영역의 깊은 동작은 위 목차의 챕터에서 다룬다. 처음 읽는다면 **01장(패키지 지도)** → **02·03장(인스턴스·prop)** → **05·06장(이벤트)** → **07·08장(하이드레이션·서버)** 순서를 권한다.
