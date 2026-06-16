# React 한글 해설서

> **React 소스 코드를 "책처럼 읽으며" 내부 구조와 동작 원리를 이해하기 위한 한글 해설서.**
> React 19.3.0 (main 브랜치) 기준.

이 문서는 React 모노레포의 패키지들을 하나씩 분석해, 각 패키지가 **무엇을 풀고(why)**, **어떤 핵심 모듈/타입으로 구성되며(what)**, **호출되면 내부에서 무슨 일이 일어나는가(how)** 를 코드 레벨에서 풀어쓴 책이다. 모든 구조도·흐름도는 ASCII 아트로 그려 GitHub/에디터에서 바로 읽을 수 있다.

---

## 이 저장소에 대하여

- **무엇**: [react/react](https://github.com/react/react)(구 `facebook/react`) 모노레포의 소스를 읽고 한글로 풀어쓴 **비공식 학습용 해설서**다. 공식 React 문서([react.dev](https://react.dev))가 아니라, 라이브러리 "사용법"이 아닌 "내부 구현"을 공부하려는 사람을 위한 자료다.
- **규모**: **24개 모듈 × (모듈 표지 + 번호 챕터) = 94개 챕터**, 약 37,000줄. 모든 다이어그램은 ASCII 아트.
- **기준 버전**: React 19.3.0 (`main` 브랜치) 기준. 소스가 바뀌면 일부 내용이 달라질 수 있다.
- **정확성**: 각 챕터는 추측이 아니라 **실제 소스를 읽고** 작성했고, 핵심 인용 함수가 실파일에 존재하는지 교차 검증했다. 그래도 오류가 있을 수 있으니 발견 시 원본 소스를 함께 확인하길 권한다.
- **라이선스/출처**: 인용된 코드 스니펫의 저작권은 React(MIT License, © Meta Platforms, Inc.)에 있다. 본 해설 텍스트는 학습 목적의 2차 저작물이다.

---

## 이 책을 읽는 법

- **대상 독자**: React를 써봤지만 내부가 궁금한 중급 개발자. "`setState`를 부르면 실제로 무슨 일이 벌어지나?", "Fiber가 뭐고 render와 commit은 어떻게 나뉘나?"가 궁금한 사람.
- **고도(추상화 수준)**: 아키텍처 + 핵심 흐름 중심. 모든 함수를 나열하는 API 레퍼런스가 아니라, **패키지의 책임 → 핵심 타입 → 대표 동작 시나리오의 흐름**을 따라간다.
- **구성**: 각 모듈은 디렉토리 하나다. 그 안의 `README.md`(모듈 표지)부터 읽고, 번호가 붙은 하위 챕터(`01-…`, `02-…`)를 순서대로 읽으면 된다.
- **표기 규약**: 집필 규약은 [STYLE-GUIDE.md](./STYLE-GUIDE.md) 참고. 함수/타입 이름은 영어 원문(`beginWork`, `Fiber`), 설명은 한글이다.

---

## 전체 아키텍처 개요

React는 **"무엇을 그릴지(reconciler)"와 "어디에 그릴지(renderer)"를 분리**한 구조다. 코어(`react`)는 화면을 기술하는 Element를 만들고, 재조정 엔진(`react-reconciler`)이 그 Element 트리를 Fiber 트리로 비교·계산하며, 호스트별 렌더러(`react-dom`, `react-native-renderer` 등)가 실제 출력을 담당한다. `scheduler`는 이 모든 작업의 우선순위와 시간 분할을 책임진다. 화살표(`──▶`)는 "의존한다/사용한다"를 뜻한다.

```
   ┌──────────────────────────────────────────────────────────────────┐
   │            사용자 코드  (JSX · Components · Hooks)                  │
   └─────────────────────────────┬────────────────────────────────────┘
                                 │
   ┌─────────────────────────────▼────────────────────────────────────┐
   │  react  — 코어 API (createElement · Hooks 디스패처 · Context)      │
   │           "무엇을 그릴지"를 기술하는 Element를 만든다              │
   └─────────────────────────────┬────────────────────────────────────┘
                                 │ Element 트리
   ┌─────────────────────────────▼────────────────────────────────────┐
   │  react-reconciler  — Fiber 재조정 엔진                            │
   │     render 단계(beginWork/completeWork) → commit 단계             │
   │     host config(forks/ReactFiberConfig.*)로 호스트와 분리         │
   └───────┬──────────┬──────────┬──────────┬──────────┬──────────────┘
           │          │          │          │          │  host config
           ▼          ▼          ▼          ▼          ▼
   ┌───────────┐ ┌─────────┐ ┌────────┐ ┌──────────┐ ┌──────────────┐
   │ react-dom │ │ native  │ │  art   │ │ test/noop│ │ react-markup │
   │ +bindings │ │ renderer│ │ (SVG)  │ │ (테스트) │ │ (정적 HTML)  │
   └───────────┘ └─────────┘ └────────┘ └──────────┘ └──────────────┘

   ┌────────────────────────────────────────────────────────────────┐
   │  scheduler  — 협력적 우선순위 스케줄링 (모든 렌더 작업의 시간 분할) │
   └────────────────────────────────────────────────────────────────┘

   ── 서버 컴포넌트 / Flight (RSC) ────────────────────────────────────
   react-server (직렬화 서버) ──▶ react-server-dom-* (webpack·turbopack·
        parcel·esm·unbundled·fb 번들러 바인딩)
   react-client (역직렬화 클라이언트)

   ── 공유 토대 ───────────────────────────────────────────────────────
   shared (상수·feature flag·공용 유틸) — 거의 모든 패키지가 의존
```

---

## 추천 학습 순서

처음 읽는다면 아래 순서를 권한다. 코어 → 재조정 → 렌더러 → 서버 순으로 의존 방향을 따라간다.

1. **토대와 코어** — [shared](./shared/README.md) (상수·플래그) → [react](./react/README.md) (Element·Hooks API 표면). 이후 모든 챕터의 어휘가 여기서 나온다.
2. **스케줄링** — [scheduler](./scheduler/README.md). 모든 렌더 작업이 어떻게 시간 분할·우선순위화되는지. React의 동시성(concurrent) 기반.
3. **재조정 엔진** — [react-reconciler](./react-reconciler/README.md). Fiber·lanes·render/commit. React 내부의 심장.
4. **DOM 렌더러** — [react-dom](./react-dom/README.md) → [react-dom-bindings](./react-dom-bindings/README.md). 재조정 결과가 실제 DOM·이벤트·하이드레이션으로 가는 길.
5. **서버 컴포넌트(RSC)** — [react-server](./react-server/README.md) → [react-client](./react-client/README.md) → [react-server-dom-*](./react-server-dom/README.md).
6. **그 외 렌더러·도구** — 필요한 것만: [react-native-renderer](./react-native-renderer/README.md), [react-test-renderer](./react-test-renderer/README.md), [react-refresh](./react-refresh/README.md), DevTools 등.

---

## 모듈 목차

24개 모듈, 94개 챕터. 각 모듈 표지(README)를 먼저 읽고 번호순 챕터로 내려가면 된다.

### 1. 코어 런타임

- **[react](./react/README.md)** — 코어 공개 API 표면. Element 생성, Hooks 디스패처, Context, `act`. (엔진이 아니라 인터페이스)
  - [01. 패키지 구조와 디스패처 위임](./react/01-패키지-구조와-디스패처-위임.md)
  - [02. Element와 JSX 런타임](./react/02-element와-jsx-런타임.md)
  - [03. Hooks 디스패처와 Context](./react/03-hooks-디스패처와-context.md)
  - [04. 컴포넌트 래퍼 — forwardRef·memo·lazy와 클래스](./react/04-컴포넌트-래퍼-forwardRef-memo-lazy-와-클래스-기반.md)
  - [05. 동시성과 서버 경계 API — startTransition·act·cache](./react/05-동시성과-서버-경계-api-transition-act-cache.md)
- **[react-reconciler](./react-reconciler/README.md)** — Fiber 재조정 엔진. React 내부의 심장.
  - [01. Fiber 노드와 작업 태그](./react-reconciler/01-fiber-자료구조와-작업태그.md)
  - [02. Lane 모델 — 31비트 업데이트 우선순위](./react-reconciler/02-lane-우선순위-모델.md)
  - [03. 진입점과 루트 스케줄링, host config 경계](./react-reconciler/03-진입점과-루트-스케줄링.md)
  - [04. 작업 루프 — render와 commit 분리](./react-reconciler/04-작업루프-render와-commit-분리.md)
  - [05. beginWork — 하강·자식 재조정·Context 전파](./react-reconciler/05-beginwork-하강과-자식재조정.md)
  - [06. completeWork와 커밋 단계](./react-reconciler/06-completework와-커밋단계.md)
  - [07. Hooks 실제 구현](./react-reconciler/07-hooks-구현.md)
  - [08. Suspense — 던지기·되감기·재시도](./react-reconciler/08-suspense-던지기-되감기-재시도.md)
- **[scheduler](./scheduler/README.md)** — 협력적 우선순위 스케줄러.
  - [01. 우선순위와 타이밍](./scheduler/01-우선순위와-타이밍.md)
  - [02. 스케줄링 루프와 시간 분할](./scheduler/02-스케줄링-루프와-시간분할.md)
  - [03. 최소 힙과 fork 구조](./scheduler/03-최소힙과-fork-구조.md)
- **[shared](./shared/README.md)** — 공유 토대(거의 모든 패키지가 의존).
  - [01. 빌드별 동작 분기 — ReactFeatureFlags](./shared/01-빌드-플래그-ReactFeatureFlags.md)
  - [02. Element 타입 태그 — ReactSymbols](./shared/02-Element-타입-태그와-컴포넌트-식별-ReactSymbols.md)
  - [03. 공유 슬롯 — ReactSharedInternals](./shared/03-공유-슬롯-react와-reconciler를-잇는-다리-ReactSharedInternals.md)
  - [04. 공유 타입과 공통 유틸 — ReactTypes](./shared/04-공유-타입-어휘와-공통-유틸-ReactTypes.md)
  - [05. 에러·경고와 스택 추적 개발 도구](./shared/05-에러-경고와-스택-추적-개발도구.md)
- **[react-dom](./react-dom/README.md)** — DOM 진입점·클라이언트/서버 API (얇은 진입점).
  - [01. 진입점 지도와 빌드 매트릭스](./react-dom/01-진입점-지도와-빌드-매트릭스.md)
  - [02. 공개 API와 디스패처 간접화](./react-dom/02-isomorphic-공개API와-디스패처-간접화.md)
  - [03. 클라이언트 진입점 — createRoot와 reconciler 부팅](./react-dom/03-클라이언트-진입점-createRoot와-reconciler-부팅.md)
  - [04. 서버 스트리밍 진입점 — Fizz 위임](./react-dom/04-서버-스트리밍-진입점-Fizz-위임.md)
  - [05. 레거시 문자열 렌더링과 정적 prerender](./react-dom/05-레거시-문자열-렌더링과-정적-prerender.md)
- **[react-dom-bindings](./react-dom-bindings/README.md)** — DOM 호스트 실제 구현(이벤트·속성·하이드레이션).
  - [01. 패키지 지도와 DOM 노드 ↔ Fiber 매핑](./react-dom-bindings/01-패키지-지도와-DOM-노드-Fiber-매핑.md)
  - [02. 호스트 설정 — 인스턴스 생성과 트리 변형](./react-dom-bindings/02-호스트-설정-인스턴스-생성과-트리-변형.md)
  - [03. prop 적용과 스타일 diffing](./react-dom-bindings/03-prop-적용과-스타일-diffing.md)
  - [04. 제어 컴포넌트와 선택 영역 복원](./react-dom-bindings/04-제어-컴포넌트와-선택-영역-복원.md)
  - [05. 이벤트 시스템 — 등록과 위임 디스패치](./react-dom-bindings/05-이벤트-시스템-등록과-위임-디스패치.md)
  - [06. 합성 이벤트와 이벤트 플러그인](./react-dom-bindings/06-합성-이벤트와-이벤트-플러그인.md)
  - [07. 하이드레이션과 리소스 모델](./react-dom-bindings/07-하이드레이션과-리소스-모델.md)
  - [08. 서버 렌더링 — Fizz와 Flight DOM 설정](./react-dom-bindings/08-서버-렌더링-Fizz와-Flight-DOM-설정.md)

### 2. 서버 컴포넌트 / Flight (RSC)

- **[react-server](./react-server/README.md)** — Flight 직렬화 서버 + Fizz SSR 엔진.
  - [01. 공유 기반 — 호스트 설정과 스트림 경계](./react-server/01-공유-기반-호스트-설정과-스트림-경계.md)
  - [02. Flight 엔진 — 요청과 태스크 루프](./react-server/02-flight-엔진-요청과-태스크-루프.md)
  - [03. Flight 값 직렬화와 참조 체계](./react-server/03-flight-값-직렬화와-참조-체계.md)
  - [04. Flight 디버그 정보와 비동기 시퀀스 추적](./react-server/04-flight-디버그-정보와-비동기-시퀀스-추적.md)
  - [05. Flight Reply — 서버 액션 역직렬화](./react-server/05-flight-reply-서버-액션-역직렬화.md)
  - [06. Fizz 엔진 — 요청·태스크·세그먼트와 렌더 루프](./react-server/06-fizz-엔진-요청-태스크-세그먼트와-렌더-루프.md)
  - [07. Fizz Suspense 스트리밍과 resume/replay](./react-server/07-fizz-suspense-스트리밍과-resume-replay.md)
  - [08. Fizz 컴포넌트 렌더 지원 모듈](./react-server/08-fizz-컴포넌트-렌더-지원-모듈.md)
- **[react-client](./react-client/README.md)** — Flight 역직렬화 클라이언트.
  - [01. 청크 모델과 Response 수명주기](./react-client/01-청크-모델과-Response-수명주기.md)
  - [02. 스트림 파싱 — 와이어 포맷](./react-client/02-스트림-파싱-와이어포맷.md)
  - [03. 모델 역직렬화와 참조 해소](./react-client/03-모델-역직렬화와-참조-해소.md)
  - [04. 서버 액션 인자 직렬화 (Reply)](./react-client/04-서버액션-인자-직렬화-Reply.md)
  - [05. config fork 경계와 디버그·관측](./react-client/05-config-fork-경계와-디버그-관측.md)
- **[react-server-dom](./react-server-dom/README.md)** — 번들러별 Flight 바인딩(webpack·turbopack·parcel·esm·unbundled·fb).
  - [01. 패키지 구조와 진입점 토폴로지](./react-server-dom/01-패키지-구조와-진입점-토폴로지.md)
  - [02. 서버 진입점과 클라이언트 참조 직렬화](./react-server-dom/02-서버-진입점과-참조-직렬화.md)
  - [03. 클라이언트 진입점과 번들러 청크 해소](./react-server-dom/03-클라이언트-진입점과-청크-해소.md)
  - [04. 모듈 참조와 use client·use server 계약](./react-server-dom/04-모듈-참조와-use-client-use-server.md)
  - [05. 여섯 가지 번들러 변형 비교](./react-server-dom/05-여섯-가지-번들러-변형-비교.md)
- **[react-flight-server-fb](./react-flight-server-fb/README.md)** — Meta 내부 Flight 서버.
  - [01. 서버 Flight 바인딩과 스트림 포크](./react-flight-server-fb/01-서버-바인딩과-스트림-포크.md)
  - [02. 클라이언트 바인딩과 내부 모듈 시스템](./react-flight-server-fb/02-클라이언트-바인딩과-내부-모듈-시스템.md)

### 3. 렌더러

- **[react-native-renderer](./react-native-renderer/README.md)** — React Native 호스트 렌더러(Paper/Fabric).
  - [01. 패키지 구조와 진입점](./react-native-renderer/01-패키지-구조와-진입점.md)
  - [02. Fabric 호스트 설정](./react-native-renderer/02-호스트-설정-Fabric-host-config.md)
  - [03. public 인스턴스와 노드 탐색](./react-native-renderer/03-public-인스턴스와-노드-탐색.md)
  - [04. 이벤트 시스템과 디스패치](./react-native-renderer/04-이벤트-시스템과-디스패치.md)
  - [05. Responder 터치 제스처 시스템](./react-native-renderer/05-Responder-터치-제스처-시스템.md)
- **[react-art](./react-art/README.md)** — ART(벡터 그래픽) 렌더러.
  - [01. 공개 API와 Surface 진입점](./react-art/01-공개-API와-Surface-진입점.md)
  - [02. Host Config — 가장 단순한 렌더러 구현](./react-art/02-host-config-가장-단순한-렌더러-구현.md)
- **[react-test-renderer](./react-test-renderer/README.md)** — JSON 트리 테스트 렌더러.
  - [01. 실제 호스트 없는 host config](./react-test-renderer/01-호스트-없는-host-config.md)
  - [02. create·toJSON·toTree와 탐색, act 통합](./react-test-renderer/02-create-toJSON과-탐색-트리-act.md)
- **[react-noop-renderer](./react-noop-renderer/README.md)** — 내부 테스트용 no-op 렌더러.
  - [01. 호스트 설정 인터페이스와 데이터 모델](./react-noop-renderer/01-호스트-설정-인터페이스와-데이터-모델.md)
  - [02. createReactNoop 구동기와 테스트 API](./react-noop-renderer/02-createReactNoop-구동기와-테스트-API.md)
  - [03. Fizz·Flight no-op 렌더러](./react-noop-renderer/03-Fizz와-Flight-noop-렌더러.md)
- **[react-markup](./react-markup/README.md)** — 정적 마크업 생성.
  - [01. renderToHTML — 비스트리밍 HTML](./react-markup/01-renderToHTML-두-진입-경로.md)
  - [02. ReactFizzConfigMarkup — 마크업 전용 Fizz 설정](./react-markup/02-Fizz-host-config-마크업-전용.md)

### 4. DevTools

- **[react-devtools](./react-devtools/README.md)** — DevTools 전체(backend·frontend·bridge·store + 패키징 변형).
  - [01. 전체 아키텍처와 글로벌 훅](./react-devtools/01-아키텍처와-글로벌-훅.md)
  - [02. Bridge 프로토콜과 Wall](./react-devtools/02-브리지-프로토콜과-Wall.md)
  - [03. Backend — Fiber 트리 관찰과 operations 인코딩](./react-devtools/03-백엔드-Fiber-트리-관찰과-operations-인코딩.md)
  - [04. Agent — 백엔드 명령 조정자](./react-devtools/04-Agent-백엔드-조정자와-명령-처리.md)
  - [05. Store — operations 디코딩과 트리 모델](./react-devtools/05-Store-operations-디코딩과-트리-모델.md)
  - [06. Frontend UI — 컴포넌트 인스펙터](./react-devtools/06-프론트엔드-UI-컴포넌트-인스펙터.md)
  - [07. Profiler와 Timeline](./react-devtools/07-프로파일러와-타임라인.md)
  - [08. 패키징 변형 — 확장·standalone·inline·fusebox](./react-devtools/08-패키징-변형-확장-standalone-inline-fusebox.md)

### 5. 도구 / 유틸리티

- **[react-is](./react-is/README.md)** — Element 타입 판별.
  - [01. Element 타입 시스템과 ReactSymbols](./react-is/01-element-타입-시스템과-ReactSymbols.md)
  - [02. typeOf 판별 엔진과 is* 검사기](./react-is/02-typeOf-판별-엔진과-is-검사기.md)
- **[react-cache](./react-cache/README.md)** — 실험적/레거시 Suspense 캐시.
  - [01. createResource와 Suspense 읽기](./react-cache/01-createResource와-Suspense-읽기.md)
  - [02. LRU 캐시와 축출](./react-cache/02-LRU-캐시-축출.md)
- **[react-refresh](./react-refresh/README.md)** — Fast Refresh 런타임.
  - [01. Babel 플러그인 — 컴파일타임 계측](./react-refresh/01-babel-플러그인-컴파일타임-계측.md)
  - [02. 런타임 — family·시그니처·리프레시](./react-refresh/02-런타임-family-시그니처-리프레시.md)
- **[react-debug-tools](./react-debug-tools/README.md)** — Hooks 인트로스펙션.
  - [01. 가짜 디스패처와 Hook 로그 수집](./react-debug-tools/01-가짜-디스패처와-Hook-로그-수집.md)
  - [02. 스택 트레이스로 Hook 트리 복원](./react-debug-tools/02-스택-트레이스로-Hook-트리-복원하기.md)
- **[use-sync-external-store](./use-sync-external-store/README.md)** — 외부 스토어 구독 shim.
  - [01. 진입점과 fork 디스패치](./use-sync-external-store/01-진입점과-fork-디스패치.md)
  - [02. shim 구현과 tearing 방지](./use-sync-external-store/02-shim-구현과-tearing-방지.md)
  - [03. with-selector 변형](./use-sync-external-store/03-with-selector-변형.md)
- **[use-subscription](./use-subscription/README.md)** — 구독 헬퍼(레거시).
  - [01. useSubscription — 얇은 래퍼와 역사적 맥락](./use-subscription/01-useSubscription-얇은-래퍼와-역사적-맥락.md)
- **[eslint-plugin-react-hooks](./eslint-plugin-react-hooks/README.md)** — Hooks 린트 규칙.
  - [01. 플러그인 진입점과 규칙 등록](./eslint-plugin-react-hooks/01-플러그인-진입점과-규칙-등록.md)
  - [02. rules-of-hooks와 제어흐름 분석](./eslint-plugin-react-hooks/02-rules-of-hooks와-제어흐름-분석.md)
  - [03. exhaustive-deps 의존성 배열 분석](./eslint-plugin-react-hooks/03-exhaustive-deps-의존성-배열-분석.md)
- **[test-utils](./test-utils/README.md)** — 내부 테스트 유틸(internal-test-utils·jest-react 등).
  - [01. act와 스케줄러 mock 기반 검증](./test-utils/01-act와-스케줄러-mock-기반-검증.md)
  - [02. console 단언과 jest-react 매처](./test-utils/02-console-단언과-jest-react-매처.md)
  - [03. 이벤트 시뮬레이션과 Suspense/RSC 헬퍼](./test-utils/03-이벤트-시뮬레이션과-suspense-rsc-헬퍼.md)

---

## 진행 상태

| 단계 | 상태 |
|------|------|
| 골격(README·STYLE-GUIDE) | ✅ |
| 24개 모듈 × (README + 챕터) | ✅ 완료 (94개 챕터) |
| 정확성 교차검증 | ✅ 핵심 모듈 함수 인용 소스 대조 |
