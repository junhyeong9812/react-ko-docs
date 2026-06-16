# react-server-dom — 번들러별 Flight 바인딩

> React 19.3.0 (main 브랜치) 기준 · 대표 패키지 `react-server-dom-webpack@19.3.0`

## 한 줄 정의

`react-server-dom-*`은 React Server Components(RSC)의 **추상 엔진**(`react-server`·`react-client`)을 **실제 번들러**(webpack/turbopack/parcel/esm/unbundled/fb)와 **실제 DOM 스트림 환경**(브라우저·엣지·Node)에 묶어 주는 **접착제(glue) 패키지 묶음**이다. 직접 import 하라고 만든 것이 아니라 메타 프레임워크(Next.js 등)가 통합한다.

`react-server-dom-webpack/package.json`의 description이 성격을 그대로 요약한다.

```json
"description": "React Server Components bindings for DOM using Webpack. This is intended to be integrated into meta-frameworks. It is not intended to be imported directly.",
```

## 이 모듈이 푸는 문제

RSC에는 세 명의 주연이 있다.

- **생산자(producer)** — 서버에서 컴포넌트 트리를 렌더해 직렬화된 스트림을 뽑는 쪽. 엔진은 `react-server` 패키지의 `ReactFlightServer`다.
- **소비자(consumer)** — 그 스트림을 받아 React 엘리먼트로 되살리고 필요한 클라이언트 모듈을 끌어오는 쪽. 엔진은 `react-client` 패키지다.
- **번들러(bundler)** — 클라이언트 컴포넌트를 청크(chunk)로 쪼개고 "이 모듈은 어느 청크의 어느 export인가"를 매니페스트로 알려주는 쪽.

문제는 `react-server`와 `react-client`가 **번들러도, 스트림 환경도 모른다**는 것이다. 이들은 "ID로 클라이언트 모듈을 가져와라" 정도의 추상 계약만 안다. 누군가 그 계약을 webpack의 `__webpack_require__`·`__webpack_chunk_load__`(또는 Vite의 동적 `import()`, Parcel의 `parcelRequire`)로 번역해 줘야 하고, 한쪽 끝의 DOM 스트림(`ReadableStream`·Node `Readable`)도 환경마다 다른 API로 감싸 줘야 한다.

`react-server-dom-*`은 정확히 이 두 가지 빈칸을 채운다.

1. **번들러 바인딩** — 매니페스트를 읽어 청크를 로드하고 모듈을 require하는 어댑터(`resolveClientReference`·`preloadModule`·`requireModule`·`resolveServerReference` …). 번들러마다 이 어댑터 파일 한 장만 갈린다.
2. **DOM 진입점** — 추상 엔진을 환경별 스트림 API에 묶은 진입 함수(`renderToReadableStream`·`createFromFetch`·`encodeReply`·`decodeReply` …). 브라우저·엣지·Node로 fork 된다.

즉 이 모듈은 **"무엇을 직렬화/디코드할지"가 아니라 "어떤 번들러 좌표로 환산하고, 어디로 내보낼지"**를 책임진다. 와이어 포맷 자체의 직렬화·파싱은 `react-server`/`react-client`의 몫이다.

## 의존 관계

```
        애플리케이션 / 메타 프레임워크 (Next.js, Waku …)
                          │
   import 'react-server-dom-webpack/server'   import '.../client'
                          ▼
   ┌──────────────────────────────────────────────────────────────┐
   │   react-server-dom-{webpack | turbopack | parcel | esm |       │  ← 이 모듈
   │                     unbundled | fb}                            │
   │                                                                │
   │   server/  진입점 ──┐        client/  진입점 ──┐                │
   │   (renderToReadable │        (createFromFetch  │                │
   │    Stream, decode   │         encodeReply …)   │                │
   │    Reply …)         │                          │                │
   │   ServerConfig      │        ClientConfig       │  ← 번들러별 교체  │
   │   Bundler(매니페스트)│        Bundler(청크 로드)  │   되는 어댑터    │
   └──────────┬──────────┴───────────┬──────────────┴────────────────┘
              │ 추상 콜백             │ 추상 콜백
              ▼                       ▼
     ┌─────────────────┐      ┌─────────────────┐
     │  react-server    │      │  react-client    │   ← 변형 무관 코어 엔진
     │ (ReactFlight     │      │ (Flight 디코드   │
     │  Server: 직렬화) │      │  루프·하이드레)  │
     └────────┬────────┘      └────────┬────────┘
              ▼                         ▼
        react (Server)            react / scheduler
```

- **이 모듈을 쓰는 쪽**: 메타 프레임워크가 `react-server-dom-webpack/server`·`/client`·`/plugin`·`/node-loader` 등 조건부 `exports`로 환경에 맞는 진입점을 고른다. 일반 애플리케이션 코드가 직접 import 하지 않는다.
- **이 모듈이 의존하는 것**: 직렬화·디코드의 핵심 로직은 전부 `react-server`(생산자)와 `react-client`(소비자)에 있다. 이 모듈은 그 추상 엔진을 호스트 스트림 API와 번들러 매니페스트에 배선만 한다.
- **번들러 변형의 경계**: 여섯 패키지는 같은 코어를 공유하고 `client/ReactFlightClientConfigBundler*.js`·`server/ReactFlightServerConfig*Bundler.js`만 교체한다. 자세한 비교는 5장.

## 하위 챕터

추천 읽는 순서는 번호 순이다. 모두 webpack 패키지를 기준선으로 설명하고, 마지막 장에서 다른 번들러 변형으로 일반화한다.

1. [01-패키지-구조와-진입점-토폴로지.md](01-패키지-구조와-진입점-토폴로지.md) — `client.browser.js` → `react-flight-dom-client.browser.js` → `ReactFlightDOMClientBrowser.js`로 이어지는 다층 진입 파일 구조와, `package.json`의 조건부 `exports`(`workerd`/`node`/`browser`/`react-server`)가 환경마다 무엇을 고르는지.
2. [02-서버-진입점과-참조-직렬화.md](02-서버-진입점과-참조-직렬화.md) — `server/`의 세 진입점(Browser·Edge·Node)이 `ReactFlightServer`의 풀(pull) API를 스트림으로 감싸는 방식, `ReactFlightServerConfigWebpackBundler`가 ClientManifest를 와이어 메타데이터로 환산하는 콜백.
3. [03-클라이언트-진입점과-청크-해소.md](03-클라이언트-진입점과-청크-해소.md) — `createFromFetch`/`createFromReadableStream`이 응답을 `react-client` 파서에 흘려보내는 과정, `encodeReply`로 서버 함수 인자를 직렬화하는 과정, `[id, chunks, name]` 메타데이터 튜플을 webpack 청크 로딩으로 푸는 과정.
4. [04-모듈-참조와-use-client-use-server.md](04-모듈-참조와-use-client-use-server.md) — `'use client'`/`'use server'` 참조 객체의 계약(`$$typeof`·`$$id`·`$$async`·`$$bound`), `createClientModuleProxy`의 `Proxy` 트랩, 와이어 튜플 `ReactFlightImportMetadata`, 그리고 빌드 타임 `ReactFlightWebpackPlugin`·런타임 node-register/node-loader가 이 표시를 심는 방식.
5. [05-여섯-가지-번들러-변형-비교.md](05-여섯-가지-번들러-변형-비교.md) — webpack을 기준으로 turbopack·esm·parcel·unbundled·fb 변형이 `ReactFlightClientConfigBundler*` 어댑터의 청크 로드·require 수단에서 정확히 어디가 갈라지는지 비교.

## 전체 디렉토리 구조

대표 패키지 `react-server-dom-webpack`의 구조다. 나머지 다섯 변형(`-turbopack`/`-parcel`/`-esm`/`-unbundled`/`-fb`)은 같은 레이아웃을 공유하되 번들러 어댑터 파일만 다르다(5장).

```
packages/react-server-dom-webpack/
│
├── package.json                  조건부 exports — 환경별 진입점 선택의 단일 출처
│
├── (패키지 루트 진입 파일 — 빌드 시 src 로 매핑)
│   client.js / client.browser.js / client.edge.js / client.node.js
│   server.js / server.browser.js / server.edge.js / server.node.js
│   static.js / static.browser.js / static.edge.js / static.node.js
│   index.js · plugin.js · node-register.js
│
└── src/
    │
    ├── server/                              ★ 2장 — 서버(생산자) 진입점
    │   ├── ReactFlightDOMServerBrowser.js      renderToReadableStream (Web Stream)
    │   ├── ReactFlightDOMServerEdge.js          엣지 런타임 fork
    │   ├── ReactFlightDOMServerNode.js          renderToPipeableStream (Node Readable)
    │   ├── react-flight-dom-server.{browser,edge,node}.js   재노출 층
    │   └── ReactFlightServerConfigWebpackBundler.js   ★ 번들러 어댑터(ClientManifest→메타)
    │
    ├── client/                              ★ 3장 — 클라이언트(소비자) 진입점
    │   ├── ReactFlightDOMClientBrowser.js      createFromFetch / encodeReply
    │   ├── ReactFlightDOMClientEdge.js          SSR용 — serverConsumerManifest 필수
    │   ├── ReactFlightDOMClientNode.js          Node Readable 입력
    │   ├── react-flight-dom-client.{browser,edge,node}.js  재노출 층
    │   ├── ReactFlightClientConfigBundlerWebpack.js          ★ 번들러 어댑터(청크 로드/require)
    │   ├── ReactFlightClientConfigBundlerWebpackBrowser.js   브라우저 청크 로딩
    │   ├── ReactFlightClientConfigBundlerWebpackServer.js    SSR 측 청크 로딩
    │   └── ReactFlightClientConfigTargetWebpack{Browser,Server}.js  타깃별 분기
    │
    ├── shared/
    │   └── ReactFlightImportMetadata.js     ★ 4장 — [ID, CHUNKS, NAME, async] 와이어 튜플
    │
    ├── ReactFlightWebpackReferences.js      ★ 4장 — 참조 객체 계약($$typeof·$$id …)
    ├── ReactFlightWebpackPlugin.js          ★ 4장 — 빌드 타임 매니페스트 생성 플러그인
    ├── ReactFlightWebpackNodeRegister.js    런타임 require 가로채기('use client' 변환)
    ├── ReactFlightWebpackNodeLoader.js      ESM loader 훅(node --loader)
    │
    └── __tests__/                           ReactFlightDOM*-test.js + utils/WebpackMock.js
```

다른 번들러 변형 패키지(같은 부모 디렉토리 `packages/` 아래):

```
packages/
├── react-server-dom-webpack/     ★ 기준선 (이 README)
├── react-server-dom-turbopack/   turbopack 어댑터
├── react-server-dom-parcel/      Parcel 어댑터 (parcelRequire)
├── react-server-dom-esm/         순수 ESM / Vite 스타일 (동적 import())
├── react-server-dom-unbundled/   번들 없는 Node 환경
└── react-server-dom-fb/          Meta 내부(fb) fork
```
