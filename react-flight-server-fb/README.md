# react-flight-server-fb — Meta 내부 번들러용 Flight 바인딩

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-flight-server-fb@19.3.0`

## 한 줄 정의

`react-flight-server-fb`는 **React Server Components(RSC)의 Flight 프로토콜을 Meta(FB) 내부 번들러·런타임에 맞게 갈아끼운 진입점(어댑터) 패키지**다. RSC의 직렬화/역직렬화 엔진 본체는 `react-server`·`react-client` 코어에 있고, 이 패키지는 그 코어를 얇게 감싸면서 **webpack/turbopack 대신 Meta의 자체 모듈 로더(`JSResource`·`Bootloader`)** 와 **Node `util`/`crypto`가 없는 www 서버 환경**에 코어를 연결한다.

`package.json`의 description이 이 패키지의 성격을 그대로 못박는다.

```json
"description": "React Server Components bindings for DOM using Meta's internal bundler. It is not intended to be imported directly.",
```

그리고 README는 한 문장으로 경고한다.

```
React Flight bindings for DOM using Meta's internal bundler.

**Use it at your own risk.**
```

## 이 모듈이 푸는 문제

RSC의 서버 렌더링 엔진(`react-server`)과 클라이언트 디코딩 엔진(`react-client`)은 의도적으로 **호스트 환경을 모른다**. 바이트를 어디에 쓸지(`ReactServerStreamConfig`), client/server reference를 어떻게 식별·로딩할지(`ReactFlightServerConfig`/`ReactFlightClientConfig`)는 전부 "설정(config)"으로 빌드 시점에 외부 주입된다. OSS는 이 슬롯을 webpack/turbopack용 바인딩(`react-server-dom-webpack` 등)으로 채운다.

Meta 내부 환경에는 webpack도, Node의 `crypto`/`util` 의존을 그대로 들고 갈 여유도 없다. 이 패키지는 그 빈 슬롯을 **FB 환경 전용 fork**로 채워서 다음을 가능하게 한다.

- **번들러 교체**: webpack manifest 없이 `$$id`/`$$bound`/`$$typeof` 문자열 태그만으로 reference를 식별하고(`ClientManifest = null`), 클라이언트 모듈은 `JSResource`·`Bootloader`로 로딩한다.
- **런타임 의존 제거**: 서버 스트림 설정에서 Node의 `util`(TextEncoder)·`crypto`(md5)를 걷어내고 글로벌 `TextEncoder`와 stub 해시로 대체한다. 문자열 디코딩도 `TextDecoder` 대신 `Buffer.toString('utf8')`을 쓴다.
- **얇은 진입점 노출**: 서버 쪽은 `renderToPipeableStream`·`decodeReply`·`decodeReplyFromBusboy`·`decodeAction` 등을, 클라이언트 쪽은 `createFromFetch`·`createFromReadableStream`·`encodeReply`·`createServerReference` 등을 코어에서 재노출한다.

즉 이 패키지에는 RSC 로직이 거의 없다. **"어느 코어 함수를, 어떤 FB용 config fork와 함께 묶을 것인가"** 만 정의하는 배선(wiring) 계층이다.

## 의존 관계

```
   누가 쓰나 (consumer)
   ┌──────────────────────────────────────────────────────────────┐
   │  Meta 내부 www 빌드 — 직접 import 금지(internal bundler 경유)   │
   │    · 서버: server/react-flight-dom-server.node.js  (비공개 진입)│
   │    · 클라이언트: require('react-flight-server-fb/client')        │
   │                  → client.browser.js  (package.json exports 유일)│
   └───────────────────────────────┬────────────────────────────────┘
                                    │ 얇은 재노출 / 래핑
                       ┌────────────▼────────────┐
                       │  react-flight-server-fb  │
                       │      (이 패키지)          │
                       └────────────┬────────────┘
                                    │ 실제 로직은 전부 코어에 위임
        ┌─────────────────┬─────────┴─────────┬──────────────────┐
        ▼                 ▼                   ▼                  ▼
  react-server      react-client       react-dom-bindings    Node/브라우저
  (서버 직렬화)     (클라 디코딩)       (Hint 타입만 참조)    호스트 API
  createRequest     createResponse     ReactFlightServer     stream(Writable/
  startWork         getRoot/close      ConfigDOM 타입        Readable), busboy,
  startFlowing      processReply       (dispatchHint no-op)  Buffer, TextEncoder
  decodeAction      createServer                              WebSocket
                    Reference

  peerDependencies: react ^19.0.0 · react-dom ^19.0.0
```

- **이 패키지에 의존하는 쪽**: Meta 내부 www 빌드뿐이다. npm 공개 `exports`는 `./client`(= `client.browser.js`) 하나로, 외부에서 직접 쓰라고 만든 패키지가 아니다(description의 "not intended to be imported directly"). 서버 진입점 `server/react-flight-dom-server.node.js`는 `exports`에 없고 내부 번들 설정으로만 묶인다.
- **이 패키지가 의존하는 것**: 핵심 로직은 `react-server`(서버 직렬화)·`react-client`(클라 디코딩) 코어에 있다. `react-dom-bindings`는 `ReactFlightServerConfigDOM`의 Hint 타입을 참조할 뿐 실제 dispatch는 no-op으로 죽인다. 런타임은 Node `stream`·`busboy`·`Buffer`와 브라우저 `fetch`/`ReadableStream`/`WebSocket`에 붙는다.

## 하위 챕터

이 패키지는 코드 양이 적고 "서버 절반 / 클라이언트 절반"으로 깔끔히 갈리므로 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-서버-바인딩과-스트림-포크.md](01-서버-바인딩과-스트림-포크.md) — www 서버 진입점이 `react-server` 코어(`createRequest`→`startWork`→`startFlowing`)를 어떻게 감싸 `renderToPipeableStream`·`decodeReply`·`decodeReplyFromBusboy`·debugChannel을 노출하는지, Node `util`/`crypto` 의존을 버린 `ReactServerStreamConfigFB`, 그리고 `ClientManifest = null` + `$$id`/`$$bound`/`$$typeof` 기반 reference 식별 모델(`ReactFlightFBReferences`).
2. [02-클라이언트-바인딩과-내부-모듈-시스템.md](02-클라이언트-바인딩과-내부-모듈-시스템.md) — 유일한 공개 진입점 `client.browser.js`가 가리키는 브라우저 클라이언트(`ReactFlightDOMClientBrowser`)가 `react-client` 디코딩 엔진을 어떻게 감싸는지, 그리고 webpack 청크 로더 대신 `JSResource`·`Bootloader`로 클라이언트 모듈을 로딩하는 config fork 3종(`...ConfigBundlerFB`/`...ConfigDOMFB`/`...ConfigTargetFBBrowser`).

## 전체 디렉토리 구조

```
packages/react-flight-server-fb/
│
├── package.json          name: "react-flight-server-fb", version 19.3.0
│                         exports: "./client" → client.browser.js (유일 공개)
├── README.md             "Use it at your own risk."
├── client.browser.js     ★ 공개 진입점 → export * ReactFlightDOMClientBrowser  [2장]
│
└── src/
    ├── ReactServerStreamConfigFB.js     ★ 바이트 쓰기 설정 fork              [1장]
    │                                       util/crypto 제거, 글로벌 TextEncoder
    ├── ReactFlightFBReferences.js        ★ reference 데이터 모델              [1장]
    │                                       $$id/$$bound/$$typeof, register*
    │
    ├── server/                           (내부 전용 — exports 미포함)
    │   ├── react-flight-dom-server.node.js   ★ www 서버 진입점(export 화이트리스트) [1장]
    │   │        └─ re-export ↓
    │   ├── ReactFlightDOMServerNode.js        ★ 실제 서버 바인딩 — 코어 래퍼      [1장]
    │   │        renderToPipeableStream / decodeReply / decodeReplyFromBusboy
    │   │        / decodeAction / decodeFormState / debugChannel 처리
    │   ├── ReactFlightServerConfigFBBundler.js   reference 식별 설정(번들러 축)   [1장]
    │   └── ReactFlightServerConfigDOMFB.js       resource hint 설정 (전부 no-op) [1장]
    │
    └── client/
        ├── ReactFlightDOMClientBrowser.js        ★ 브라우저 클라 진입점          [2장]
        │        createFromFetch / createFromReadableStream / encodeReply
        │        / createServerReference / createTemporaryReferenceSet
        ├── ReactFlightClientConfigBundlerFB.js    ★ JSResource / Bootloader 로더 [2장]
        │        resolveClientReference / preloadModule / requireModule
        ├── ReactFlightClientConfigDOMFB.js        dispatchHint = no-op           [2장]
        └── ReactFlightClientConfigTargetFBBrowser.js  ModuleLoading = null       [2장]
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 이 패키지의 파일들은 모두 **얇은 어댑터**이고, 본체 로직은 `react-server`·`react-client` 코어에 있다 — 본문은 "FB fork가 코어의 어떤 config 슬롯에 어떻게 끼워지는가"를 기준으로 설명한다.
