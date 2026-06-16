# react-markup — 하이드레이션 없는 정적 마크업 생성기

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-markup@19.3.0`

## 한 줄 정의

`react-markup`은 **하이드레이션(hydration)이 영영 일어나지 않는 정적 HTML 문자열**을 React 트리에서 뽑아내는 패키지다. 스트리밍·세그먼트 재조립·부트스트랩 스크립트 같은 클라이언트 복원용 군더더기를 전부 들어낸, 비스트리밍 모드의 Fizz(서버 렌더링 엔진)를 사용한다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "React package generating embedded markup such as e-mails with support for Server Components.",
```

노출하는 핵심 API는 단 하나, `experimental_renderToHTML`이다. 이름의 `experimental_` 접두사와 함께 — 이 패키지는 **experimental 채널 전용**이라, stable 채널로 빌드하면 즉시 throw 한다.

```js
const htmlString = await renderToHTML(<EmailTemplate name={name} />);
```

반환 타입이 스트림이 아니라 `Promise<string>`이라는 점이 전부를 말해준다. 청크를 흘려보내는 게 아니라, 트리를 끝까지 렌더해 **완성된 HTML 문자열 하나**로 모아 돌려준다.

## 이 모듈이 푸는 문제

`react-dom`의 `renderToString`·`renderToReadableStream`은 **브라우저에서 하이드레이션될 것을 전제로** HTML을 만든다. 그래서 Suspense 경계마다 클라이언트 렌더링으로 넘어갈 수 있는 주석 마커, 부트스트랩 스크립트, 세그먼트 재조립 지시문 같은 것들이 출력에 섞인다. 이메일 본문이나 RSS/Atom 피드처럼 **다시 붙을 클라이언트가 없는** 출력에서는 이 마커들이 전부 쓰레기다.

`react-markup`은 이 틈을 메운다. 핵심은 **엔진을 새로 만들지 않는다**는 점이다. SSR 엔진인 Fizz를 그대로 쓰되, 두 가지 장치로 정적 마크업 전용으로 길들인다.

- **호스트 설정 교체**: `ReactFizzConfigMarkup`이 DOM용 Fizz config에서 태그 직렬화는 재사용하고, 스트리밍·하이드레이션에만 필요한 함수는 전부 no-op으로 덮어쓴다. 동작이 아니라 **빌드 시 fork 치환**으로 주입된다.
- **비스트리밍 어댑터**: `experimental_renderToHTML`이 Fizz의 `startFlowing`이 밀어내는 청크를 destination 객체에서 문자열 버퍼에 이어 붙이고, `null`(완료 신호)을 받는 순간 Promise를 resolve 한다.

여기에 더해, **Server Component를 지원하는 변형**이 따로 있다. react-server 빌드에서는 `ReactMarkupServer`가 Flight(서버 컴포넌트 직렬화) → Flight 클라이언트 → Fizz의 2단 파이프라인을 구성해, 서버 컴포넌트가 섞인 트리도 정적 HTML로 펼친다.

## 의존 관계

```
   ┌──────────────────────────────────────────────────────────────┐
   사용처 │  애플리케이션 (이메일 템플릿 · RSS/Atom 피드 등)        │
        │    import {experimental_renderToHTML} from 'react-markup' │
        └────────────────────────────┬─────────────────────────────┘
                                      │  await renderToHTML(<App/>)
                          ┌───────────▼───────────┐
                          │      react-markup       │
                          │   (이 패키지 — 어댑터)   │
                          └───────────┬───────────┘
            ┌──────────────────────────┼──────────────────────────┐
            ▼ (기본 빌드)               ▼ (react-server 빌드)        ▼
   react-server/ReactFizzServer   react-server/ReactFlightServer   shared/
        (Fizz SSR 엔진)            react-client/ReactFlightClient   ReactVersion
            │                      react-server/ReactFizzServer
            │  host config 주입(빌드 시 fork)
            ▼
   react-dom-bindings/ReactFizzConfigDOM   ← 태그 직렬화 재사용
   (ReactFizzConfigMarkup이 no-op으로 덮어씀)
```

- **이 패키지에 의존하는 쪽**: 애플리케이션 코드가 직접 `experimental_renderToHTML`을 호출한다. React 내부의 다른 패키지가 소비하지는 않는다(`peerDependencies`는 `react ^19.0.0` 하나뿐).
- **react-markup이 의존하는 것**:
  - **기본 빌드**(`ReactMarkupClient`): `react-server/src/ReactFizzServer`의 `createRequest`·`startWork`·`startFlowing`·`abort`만 쓴다. Fizz 단독.
  - **react-server 빌드**(`ReactMarkupServer`): 위 Fizz에 더해 `react-server/src/ReactFlightServer`(서버 컴포넌트 직렬화)와 `react-client/src/ReactFlightClient`(역직렬화)를 앞단에 붙인다.
  - 두 빌드 모두 `./ReactFizzConfigMarkup`에서 `createResumableState`·`createRenderState`·`createRootFormatContext`를 가져와 Fizz 요청을 만든다. 이 config 자체는 `react-dom-bindings`의 `ReactFizzConfigDOM`을 재export한 것이다.
- **공개 안정 API 아님**: 유일한 export가 `experimental_renderToHTML`이며, stable 채널 진입점(`*.stable.js`)은 곧바로 `throw new Error('react-markup should not get built in stable')`로 빌드를 막는다.

## 하위 챕터

react-markup은 파일 수가 적은 작은 패키지라 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-renderToHTML-두-진입-경로.md](01-renderToHTML-두-진입-경로.md) — 조건부 export와 릴리스 채널 fork가 어느 진입 파일을 고르는지, 그리고 같은 이름의 `experimental_renderToHTML`이 **기본 빌드(Fizz 단독)** 와 **react-server 빌드(Flight → Flight 클라이언트 → Fizz 2단)** 로 갈리는 차이. 스트림 엔진을 destination 버퍼로 길들여 `Promise<string>`을 만드는 비스트리밍 어댑터의 골격.
2. [02-Fizz-host-config-마크업-전용.md](02-Fizz-host-config-마크업-전용.md) — `ReactFizzConfigMarkup.js`가 DOM용 Fizz config에서 직렬화 함수는 재export하고 Suspense 경계 지시문·세그먼트 종결·부트스트랩 스크립트 함수는 no-op으로 덮어쓰는 방식. `pushStartInstance`에서 `ref`·이벤트 핸들러 prop을 거부하는 이유와, `ReactMarkupLegacyClientStreamConfig.js`의 `StringDecoder` 빈 stub.

## 전체 디렉토리 구조

```
packages/react-markup/
│
├── package.json              name: "react-markup", version 19.3.0
│     exports["."] = {
│        "react-server": "./react-markup.react-server.js",  ← RSC 런타임 조건
│        "default":      "./index.js"                         ← 그 외 전부
│     }
│
├── index.js                       → export * from './src/ReactMarkupClient'
├── react-markup.react-server.js   → export * from './src/ReactMarkupServer'
├── README.md
│
├── npm/                       배포 패키징 진입점(빌드 산출물 stub)
│   ├── index.js
│   └── react-markup.react-server.js
│
└── src/
    ├── ReactMarkupClient.js          ★ 기본 fork — Fizz 단독 (Server Component 불가)  [1장]
    ├── ReactMarkupServer.js          ★ react-server fork — Flight → Flight클라이언트 → Fizz  [1장]
    │
    ├── ReactMarkupClient.stable.js   ☠ stable 채널이 고르면 throw
    ├── ReactMarkupServer.stable.js   ☠ stable 채널이 고르면 throw
    │
    ├── ReactFizzConfigMarkup.js      ★ Fizz 호스트 설정 — DOM config 재사용 + no-op 덮어쓰기  [2장]
    ├── ReactMarkupLegacyClientStreamConfig.js   StringDecoder 빈 stub (바이트 디코드 불필요)  [2장]
    │
    └── __tests__/
        ├── ReactMarkupClient-test.js
        └── ReactMarkupServer-test.js
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 **OSS 기본 fork**(`ReactMarkupClient`)를 기준으로 설명하고, react-server fork와 stable stub은 1장에서 진입 경로 차이로 짚는다.
