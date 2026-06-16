# use-sync-external-store — 외부 스토어 구독 shim

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `use-sync-external-store@1.7.0`
> 소스: `packages/use-sync-external-store/`

## 한 줄 정의

`useSyncExternalStore`를 **어떤 React 버전(16.8~19)에서도** 동일한 API로 쓸 수 있게 해 주는 하위 호환 shim 패키지. React 18+에서는 내장 훅을 그대로 재export하고, 16/17에서는 `useState`+`useEffect`로 같은 동작을 흉내 내며 **찢김(tearing)**을 방지한다.

## 이 모듈이 푸는 문제

외부 스토어(Redux·Zustand 같은 상태 라이브러리, 브라우저 API 구독 등)를 React에서 안전하게 읽으려면, 한 번의 화면 갱신 안에서 모든 컴포넌트가 **같은 스냅샷**을 봐야 한다. 그렇지 않으면 컴포넌트 A는 옛 값, B는 새 값을 그려 화면이 "찢어지는" tearing이 발생한다. 동시성 렌더링(concurrent rendering)에서는 렌더가 중단·재개되며 길어져 이 위험이 특히 커진다.

React 18은 이 문제를 풀기 위해 `useSyncExternalStore`를 **내장 훅**으로 추가했다. 하지만 라이브러리 저자에게는 두 가지 현실적 문제가 남는다.

- **버전 간극**: 16.8/17 사용자에게는 이 훅이 아예 없다. 라이브러리가 React 버전마다 코드를 분기할 수는 없다.
- **환경 분기**: 같은 호출이라도 서버냐 클라이언트냐, DOM이냐 React Native냐에 따라 실제로 실행돼야 할 구현이 다르다.

이 패키지는 그 모두를 **하나의 진입점 뒤에 숨긴다**. 라이브러리는 `use-sync-external-store/shim`만 의존하면, 사용자의 React 버전·실행 환경에 맞는 구현이 **두 층의 디스패치**(런타임 삼항 분기 + 빌드타임 fork 교체)로 자동 선택된다.

```
┌───────────────────────────────────────────────────────────────────┐
│  핵심 질문 3가지 (하위 챕터가 답한다)                              │
│                                                                     │
│  1. 어떤 구현이 선택되는가?   builtIn ↔ shim, client ↔ server      │
│     → 01장 (두 층 디스패치: exports 맵 + 삼항 분기 + rollup fork)  │
│                                                                     │
│  2. 내장 API 없이 tearing을 어떻게 막는가?                         │
│     → 02장 (useState 강제 리렌더 + 3중 interleaved mutation 검사)  │
│                                                                     │
│  3. 일부만 구독하며 불필요한 리렌더를 어떻게 줄이는가?             │
│     → 03장 (selector 메모이제이션 어댑터)                          │
└───────────────────────────────────────────────────────────────────┘
```

## 의존 관계

이 패키지는 React 코어에 의존하되, **호스트 reconciler 내부에는 손대지 않는** 순수 소비자다. 위로는 외부 상태 라이브러리가 이 shim을 의존한다.

```
        ┌───────────────────────────────────────────────────┐
        │  외부 상태 라이브러리 (Redux, Zustand 등 — repo 밖)│
        └───────────────────────┬───────────────────────────┘
                                 │ import 'use-sync-external-store/shim'
                                 ▼
   ┌──────────────────────────────────────────────────────────────┐
   │  use-sync-external-store  (이 패키지)                         │
   │                                                                │
   │   index.js ─────────────▶ src/useSyncExternalStore.js         │
   │   (".")                    └─ React.useSyncExternalStore 재export│
   │                                                                │
   │   shim/index.js ────────▶ src/useSyncExternalStoreShim.js     │
   │   ("./shim")               ├─ builtIn 있으면 → react           │
   │                            └─ 없으면 → ShimClient / ShimServer │
   │                                                                │
   │   with-selector.js ─────▶ src/useSyncExternalStoreWithSelector│
   └──────────────┬─────────────────────────────┬─────────────────┘
                  │ import * as React            │ canUseDOM
                  ▼                              ▼
        ┌──────────────────┐         ┌───────────────────────────┐
        │  react           │         │ shared/ExecutionEnvironment│
        │ (peer 16.8~19)   │         │  (DOM 가용성 판정)         │
        └──────────────────┘         └───────────────────────────┘

   이 패키지를 쓰는 repo 내부 모듈:
        packages/use-subscription  (이 shim 위에 구독 API를 한 겹 더 얹음)
```

- **의존받는 쪽(consumers)**: repo 외부의 상태 라이브러리, 그리고 repo 내부의 `use-subscription`.
- **의존하는 쪽(dependencies)**: `react`(peer, 16.8~19 전 범위), 그리고 DOM 가용성 판정을 위한 `shared/ExecutionEnvironment`(`canUseDOM`).
- **fork 경계**: 빌드 시 `scripts/rollup/forks.js`가 엔트리에 따라 `src/useSyncExternalStore.js`를 `forks/*.forward-to-shim.js` 또는 `forward-to-built-in.js`로, `isServerEnvironment.js`를 `.native` fork로 통째 교체한다. 본문은 OSS 기본 fork(삼항 분기가 살아 있는 소스)를 기준으로 설명한다 — 자세한 교체 규칙은 01장.

## 하위 챕터 목차

읽는 순서대로 번호를 붙였다. 디스크의 실제 `NN-*.md` 파일로 링크한다.

| # | 챕터 | 한 줄 요약 |
|---|------|-----------|
| 01 | [진입점 구조와 built-in/shim 디스패치](01-진입점과-fork-디스패치.md) | `exports` 맵·삼항 분기(런타임)와 rollup `forks.js`(빌드타임)가 어떻게 두 층으로 구현을 고르는가 |
| 02 | [shim 구현 — tearing이 왜 생기고 어떻게 막는가](02-shim-구현과-tearing-방지.md) | 내장 API 없이 `useState`+`useLayoutEffect`+`useEffect`로 구독을 재구성하고, 3중 interleaved mutation 검사로 놓친 변경·tearing을 막는 client/server shim 본체 |
| 03 | [with-selector 변형 — 셀렉터 메모이제이션과 동시성 안전성](03-with-selector-변형.md) | `useMemo` 클로저로 selection을 메모이즈해 부분 구독 bailout을 안전하게(동시성에서 사본 간 캐시 오염 없이) 구현하는 어댑터 계층 |

## 전체 디렉토리 구조

```
packages/use-sync-external-store/
│
├── package.json                  name·version·★exports 맵 (런타임 경로 해석의 단일 출처)
│
│   ── 얇은 진입점 (단순 재export 표면) ──
├── index.js                      "."          → src/useSyncExternalStore (built-in 재export, 18+ 전용)
├── with-selector.js              "./with-selector" → src/useSyncExternalStoreWithSelector
├── shim/
│   ├── index.js                  "./shim"     → src/useSyncExternalStoreShim
│   ├── index.native.js           "./shim" (react-native 조건)
│   └── with-selector.js          "./shim/with-selector" → src/useSyncExternalStoreWithSelector
│
└── src/                          ── 실제 구현 ──
    ├── useSyncExternalStore.js              "." 본체: React.useSyncExternalStore 재export + __DEV__ 경고
    ├── useSyncExternalStoreShim.js          shim 디스패처: builtIn 있으면 그것, 없으면 client/server
    ├── useSyncExternalStoreShimClient.js    client shim 본체 (tearing 방지 핵심 로직)        ← 02장
    ├── useSyncExternalStoreShimServer.js    server shim (getServerSnapshot 전용)             ← 02장
    ├── useSyncExternalStoreWithSelector.js  selector 메모이제이션 어댑터                      ← 03장
    ├── isServerEnvironment.js               canUseDOM 기반 환경 판정 (!canUseDOM)
    │
    ├── forks/                               ── 빌드타임 교체본 (OSS 기본 아님) ──            ← 01장
    │   ├── useSyncExternalStore.forward-to-built-in.js  내부 모듈용: 항상 react로 forward
    │   ├── useSyncExternalStore.forward-to-shim.js      shim 엔트리용: 항상 shim으로 forward
    │   └── isServerEnvironment.native.js                React Native fork (항상 false)
    │
    └── __tests__/
        ├── useSyncExternalStoreShared-test.js     client/내장 공통 동작 (tearing 시나리오)
        ├── useSyncExternalStoreNative-test.js      React Native 환경
        └── useSyncExternalStoreShimServer-test.js   server shim 단독
```

핵심은 `package.json`의 `exports` 맵이다. `.`은 built-in 재export로(18+ 전용, 그 이하에선 DEV 경고), `./shim`은 버전·환경에 맞춰 갈라지는 shim으로, `./with-selector`는 selector 어댑터로 각각 연결된다. 이 한 장의 맵이 "어떤 import 경로가 어떤 파일로 해석되는가"의 단일 출처이며, 그 뒤의 실제 구현 선택은 01장의 두 층 디스패치가 마무리한다.
