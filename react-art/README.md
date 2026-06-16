# react-art — ART 벡터 그래픽 렌더러

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-art@19.3.0`

## 한 줄 정의

`react-art`는 **[ART](https://github.com/sebmarkbage/art) 벡터 그래픽 라이브러리(Canvas·SVG·VML을 한 API로 추상화) 위에 React 컴포넌트 레이어를 씌운 렌더러**다. `<Surface>` 안에 `<Group>`·`<Shape>`·`<Text>`를 선언하면, 그 JSX 트리가 react-reconciler를 거쳐 실제 ART 노드 트리로 그려진다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "React ART is a JavaScript library for drawing vector graphics using React. It provides declarative and reactive bindings to the ART library. Using the same declarative API you can render the output to either Canvas, SVG or VML (IE8).",
```

## 이 모듈이 푸는 문제

벡터 그래픽을 명령형으로 그리면(예: `ctx.moveTo(...); ctx.lineTo(...)`) 상태가 바뀔 때마다 무엇을 지우고 무엇을 다시 그릴지 직접 관리해야 한다. React는 이 "변경분 계산"을 잘하는 도구지만, react-dom처럼 DOM에 묶여 있다.

`react-art`는 이 문제를 **react-reconciler를 ART에 연결**하는 방식으로 푼다. 즉 그래픽을 선언형(declarative)으로 기술하고, 어떤 노드를 새로 만들고 갱신하고 제거할지는 reconciler에게 맡긴다. 동시에 이 패키지는 **host config를 최소한으로 채우면 어디까지 가능한가**를 보여주는 교본이기도 하다.

- **선언형 그래픽**: `<Shape d={path} fill="blue" />`처럼 그래픽을 컴포넌트 트리로 기술한다. state가 바뀌면 reconciler가 달라진 prop만 ART 노드에 반영한다.
- **react-dom과 공존하는 secondary 렌더러**: `isPrimaryRenderer = false`로 선언되어, 한 페이지 안에서 react-dom과 나란히 동작한다(예: DOM 안에 ART 캔버스를 임베드).
- **별도 `render()` 호출이 없는 마운트**: `Surface` 컴포넌트가 자기 생명주기 안에서 reconciler 루트를 만들고 자식을 동기 커밋한다 — 컴포넌트인 동시에 미니 렌더러 진입점이다(1장).
- **최소 host config**: mutation 모드를 택하고 안 쓰는 계약은 통째로 noop으로 비워, 600여 줄로 렌더러 하나를 완성한다(2장).

## 의존 관계

```
   ┌───────────────────────────────────────────────────────────┐
사용처 │  애플리케이션 코드 (JSX)                                │
      │   <Surface><Group><Shape .../></Group></Surface>        │
      │   + 헬퍼 컴포넌트: Circle / Rectangle / Wedge           │
      └────────────────────────────┬──────────────────────────┘
                                    │ import 'react-art'
                       ┌────────────▼────────────┐
                       │       react-art          │
                       │     (이 패키지)           │
                       └────────────┬────────────┘
            ┌───────────────────────┼───────────────────────┐
            ▼                       ▼                       ▼
   ┌────────────────┐   ┌────────────────────┐   ┌──────────────────┐
   │ react          │   │ react-reconciler    │   │ art (외부 npm)    │
   │ (peer dep)     │   │ createContainer /   │   │ modes/current ·   │
   │ Component·     │   │ updateContainerSync │   │ core/transform ·  │
   │ createElement  │   │ injectIntoDevTools  │   │ Mode.Group/Shape  │
   └────────────────┘   └─────────┬──────────┘   └──────────────────┘
                                  │ ReactFiberConfig 로 치환
                                  ▼
                        ┌────────────────────────┐
                        │ ReactFiberConfigART.js  │  ← host config
                        │ (react-art 가 제공)      │
                        └────────────────────────┘
                                  │ 간접 의존
                                  ▼
                            scheduler (^0.28.0)
```

- **react-art가 의존하는 것** (`package.json` dependencies): `art`(^0.10.1, 실제 벡터 노드를 만드는 외부 라이브러리), `create-react-class`(^15.6.2, 헬퍼 컴포넌트 Circle/Rectangle/Wedge가 사용), `scheduler`(^0.28.0). `react`는 peerDependency(^19.3.0)다.
- **react-reconciler와의 관계**: `ReactART.js`는 `react-reconciler/src/ReactFiberReconciler`에서 `createContainer`·`updateContainerSync`·`injectIntoDevTools` 등을 직접 import한다. 반대로 react-art는 `ReactFiberConfigART.js`라는 host config를 reconciler에 **제공**한다 — 빌드 시 reconciler 내부의 `ReactFiberConfig`가 이 파일로 치환된다(2장).
- **react-art에 의존하는 것**: 최종 애플리케이션 코드와, 같은 패키지가 제공하는 헬퍼 컴포넌트(`Circle`·`Rectangle`·`Wedge`)다. 이들은 `react-art`의 `Path`·`Shape`를 다시 사용해 자주 쓰는 도형을 캡슐화한다.

## 하위 챕터

react-art는 작은 모듈이라 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-공개-API와-Surface-진입점.md](01-공개-API와-Surface-진입점.md) — 진입점 두 파일(`ReactART.js`·`ReactARTInternals.js`)이 노출하는 공개 API(`Surface`·`Text`·`Group`·`Shape` 등)와, `Surface`가 자기 생명주기 안에서 `createContainer`로 reconciler 루트를 만들고 자식을 동기 커밋하는 "브리지" 구조. "진짜 컴포넌트 vs 타입 문자열"의 구분.
2. [02-host-config-가장-단순한-렌더러-구현.md](02-host-config-가장-단순한-렌더러-구현.md) — `ReactFiberConfigART.js`가 host config 계약을 채우는 방식. mutation 모드(`supportsMutation`) 선택, `createInstance`/`appendChild`/`commitUpdate` 등 직접 구현, `applyNodeProps` 체인, 그리고 안 쓰는 능력을 `ReactFiberConfigWithNo*` 모듈과 noop으로 비우는 최소 구현 전략.

## 전체 디렉토리 구조

```
packages/react-art/
│
├── index.js                 ★ 기본 진입점 → export * from './src/ReactART'
├── package.json             name: "react-art", version 19.3.0
│                            deps: art · create-react-class · scheduler
│
├── Circle.js                → ./npm/Circle    (헬퍼 컴포넌트 재노출)
├── Rectangle.js             → ./npm/Rectangle
├── Wedge.js                 → ./npm/Wedge
│
├── npm/                     create-react-class 기반 도형 헬퍼 (Path·Shape 사용)
│   ├── Circle.js
│   ├── Rectangle.js
│   ├── Wedge.js
│   └── index.js
│
└── src/
    ├── ReactART.js              ★ 공개 API + Surface 브리지 (createContainer)  [1장]
    ├── ReactARTInternals.js     ★ TYPES · EVENT_TYPES · childrenAsString      [1장]
    ├── ReactFiberConfigART.js   ★ host config — createInstance·commitUpdate 등 [2장]
    │
    └── __tests__/
        ├── ReactART-test.js              SVG 모드로 렌더 결과 검증
        └── __snapshots__/ReactART-test.js.snap
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 OSS 기본 빌드(`art/modes/fast-noSideEffects`를 현재 모드로 설정)를 기준으로 설명하며, react-art는 환경별 fork 파일(`*.www.js` 등)을 두지 않는다 — 동작 차이는 `art` 패키지에서 어떤 mode(SVG·DOM·canvas)를 선택하느냐로 갈린다.
