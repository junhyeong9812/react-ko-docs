# 01. 진입점 구조와 built-in/shim 디스패치

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `use-sync-external-store@1.7.0`

## 무엇을 / 왜

`useSyncExternalStore`는 React 18에서 **내장(built-in) Hook**으로 정식 추가됐다. 외부 스토어(Redux·Zustand 같은 상태 라이브러리, 브라우저 API 구독 등)를 동시성 렌더링(concurrent rendering)에서도 찢김(tearing) 없이 읽게 해 주는 훅이다. 문제는 그 이전 버전 — React 16.8/17 — 에는 이 훅이 아예 없다는 점이다.

`use-sync-external-store` 패키지는 이 간극을 메우는 **하위 호환 shim**이다. `package.json`의 description이 패키지의 성격을 그대로 요약한다.

```json
"name": "use-sync-external-store",
"description": "Backwards compatible shim for React's useSyncExternalStore. Works with any React that supports hooks.",
"version": "1.7.0",
```

```json
"peerDependencies": {
  "react": "^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0"
}
```

peer 의존성이 React 16.8부터 19까지 전부를 받는다는 게 이 패키지의 존재 이유다. 즉 라이브러리 저자는 이 shim 하나만 의존하면, **사용자가 어떤 React 버전을 쓰든** 동일한 API로 외부 스토어를 구독할 수 있다.

문제는 "어떤 React 버전이냐", "서버냐 클라이언트냐", "DOM이냐 React Native냐"에 따라 **실제로 실행돼야 하는 구현이 다르다**는 것이다. 이 챕터는 그 갈래가 **두 층의 디스패치**로 어떻게 갈라지는지를 추적한다.

- **런타임 디스패치**: `package.json`의 `exports` 맵이 `import` 경로를 파일로 해석하고, 코드 안의 `builtInAPI !== undefined ? ... : ...` / `isServerEnvironment ? ... : ...` 삼항 분기가 실행 시점에 구현을 고른다.
- **빌드타임 fork**: `scripts/rollup/forks.js`가 **어떤 번들 엔트리를 빌드하느냐**에 따라 같은 소스 파일을 다른 fork 파일로 통째로 교체한다.

이 둘을 구분하는 것이 챕터의 핵심이다 (스타일 가이드 §7 — "런타임 if 분기와 파일 교체 fork를 혼동하지 말 것").

## 핵심 모듈 / 구조

패키지는 **얇은 진입점 파일들**(저장소 루트에 위치, 단순 재export)과 **실제 구현**(`src/`)으로 나뉜다.

```
packages/use-sync-external-store/
│
├── package.json            name·version·★exports 맵 (런타임 해석의 단일 출처)
│
├── index.js                ★ "."          → src/useSyncExternalStore   (built-in 전용)
├── with-selector.js          "./with-selector" → src/...WithSelector    [2장]
│
├── shim/
│   ├── index.js            ★ "./shim"          (default)  → src/useSyncExternalStoreShim
│   ├── index.native.js     ★ "./shim" (react-native)      → src/useSyncExternalStoreShim
│   └── with-selector.js      "./shim/with-selector"        → src/...WithSelector   [2장]
│
└── src/
    ├── useSyncExternalStore.js        ★ built-in 재export + DEV 경고  (index.js의 대상)
    ├── useSyncExternalStoreShim.js    ★ 2단계 디스패치 (built-in 폴백 + server/client)
    ├── useSyncExternalStoreShimClient.js   클라이언트 shim 구현            [다음 챕터]
    ├── useSyncExternalStoreShimServer.js   서버 shim 구현 (getSnapshot만)  [다음 챕터]
    ├── isServerEnvironment.js          ★ !canUseDOM  (DOM 유무로 서버 판정)
    ├── useSyncExternalStoreWithSelector.js  셀렉터 래퍼                   [2장]
    │
    └── forks/
        ├── isServerEnvironment.native.js            ★ 항상 false (RN=클라이언트)
        ├── useSyncExternalStore.forward-to-built-in.js  ★ React 내장으로 직결
        └── useSyncExternalStore.forward-to-shim.js       ★ shim으로 직결
```

★ 표시가 이 챕터에서 깊게 보는 파일이다. `src/...Client.js`/`...Server.js`의 **내부 구현**(실제로 어떻게 찢김을 막는가)은 다음 챕터에서 다루고, 여기서는 "어떤 조건에서 어느 파일이 선택되는가"의 **배선(wiring)**에만 집중한다.

### exports 맵 — 런타임 경로 해석

`package.json`의 `exports`가 `import 'use-sync-external-store/...'`를 실제 파일로 매핑하는 권위 있는 테이블이다.

```json
"exports": {
  ".": "./index.js",
  "./with-selector": "./with-selector.js",
  "./with-selector.js": "./with-selector.js",
  "./shim": {
    "react-native": "./shim/index.native.js",
    "default": "./shim/index.js"
  },
  "./shim/index.js": "./shim/index.js",
  "./shim/index.native": "./shim/index.native.js",
  "./shim/index.native.js": "./shim/index.native.js",
  "./shim/with-selector": "./shim/with-selector.js",
  "./shim/with-selector.js": "./shim/with-selector.js",
  "./package.json": "./package.json",
  "./src/*": "./src/*.js"
}
```

여기서 세 가지를 읽어 낼 수 있다.

1. **`"."` 와 `"./shim"`이 갈린다.** 패키지 루트(`use-sync-external-store`)는 `index.js`로, `use-sync-external-store/shim`은 `shim/` 아래로 간다. 이것이 **built-in 전용 경로 vs 폴백 가능한 shim 경로**의 첫 분기다.
2. **`"./shim"`만 조건부 객체다.** `react-native` 조건이면 `shim/index.native.js`, `default`(브라우저·Node)면 `shim/index.js`. 이것이 **default vs native** 분기 — 단, 뒤에서 보듯 두 파일의 내용은 사실상 같다. 진짜 분기는 빌드 fork에서 일어난다.
3. **`"./src/*"`가 열려 있다.** 내부 모듈(`src/useSyncExternalStoreShim` 등)에 직접 접근하는 경로가 노출돼 있다. React 본체의 다른 패키지들이 빌드 시 이 경로로 구현을 끌어다 fork로 갈아끼우기 위한 통로다.

## 동작 흐름 — 하나의 import가 구현에 닿기까지

세 가지 대표 import가 각각 어디로 가는지를 따라가 보자.

```
 import 'use-sync-external-store'            import 'use-sync-external-store/shim'
            │  (exports ".")                          │  (exports "./shim", default)
            ▼                                         ▼
        index.js                              shim/index.js  ──┐
            │                                                   │  (둘 다 같은 곳을 재export)
            ▼                          shim/index.native.js ──┤
   src/useSyncExternalStore.js          (exports "react-native")│
            │                                                   ▼
            │                              src/useSyncExternalStoreShim.js
            ▼                                          │
   React.useSyncExternalStore             ┌────────────┴─────────────┐
   (없으면 undefined·                      │  builtInAPI !== undefined? │
    DEV에서 console.error)                 ▼ 예                 아니오 ▼
                                    React 내장 사용         isServerEnvironment?
                                    (React 18+)            ┌────────┴────────┐
                                                       예 ▼               아니오 ▼
                                                   server shim         client shim
                                                  (getSnapshot()       (useState+
                                                   만 호출)             구독 동기화)
```

왼쪽(`"."`)은 **분기가 없다** — 무조건 React의 내장 API를 그대로 내보낸다. 오른쪽(`"./shim"`)은 **두 번 분기한다** — 먼저 "내장 API가 있는가", 없으면 "서버인가 클라이언트인가". 이 비대칭이 패키지 설계의 핵심이다.

### 1단계 — `"."`: built-in 직결 + "쓰지 말라"는 경고

루트 진입점 `index.js`는 한 줄짜리 재export다.

```js
// packages/use-sync-external-store/index.js
export {useSyncExternalStore} from './src/useSyncExternalStore';
```

그 대상 `src/useSyncExternalStore.js`는 React의 내장 훅을 그대로 통과시키고, 추가로 `__DEV__`에서 경고를 띄운다.

```js
// packages/use-sync-external-store/src/useSyncExternalStore.js
import * as React from 'react';

export const useSyncExternalStore = React.useSyncExternalStore;

if (__DEV__) {
  console['error'](
    "The main 'use-sync-external-store' entry point is not supported; all it " +
      "does is re-export useSyncExternalStore from the 'react' package, so " +
      'it only works with React 18+.' +
      ...
  );
}
```

핵심은 **루트 진입점은 사실상 쓸모가 없다**는 점이다. React 18+에서만 동작하고, 그 경우라면 `react`에서 직접 import하면 되기 때문이다. 그래서 경고는 "16/17도 지원하려면 `use-sync-external-store/shim`을 써라"라고 안내한다. 라이브러리가 실제로 의존하는 것은 거의 항상 `/shim` 쪽이다.

두 가지 디테일이 fork 구조와 직접 연결된다.

- `import * as React`로 네임스페이스 전체를 가져온 뒤 `React.useSyncExternalStore`로 꺼낸다. 주석(다른 shim 파일들에 동일하게 있음)이 설명하듯, **named import를 일부러 피한다** — Rollup이 CommonJS interop의 named import를 동적 디스패치로 처리하기 때문이다. React 16/17 빌드 산출물에는 `useSyncExternalStore`라는 프로퍼티가 아예 없으므로, named import였다면 빌드/링크 단계에서 깨질 수 있다. 네임스페이스 접근은 런타임에 `undefined`로 안전하게 평가된다.
- `console.error`가 아니라 `console['error']`로 호출한다. 소스 주석대로, 빌드 산출물이 React 내부 경로에 접근하게 만들지 않으려는 회피책이다(`console.error` 호출은 빌드 변환 대상이라 React internals를 끌어들인다). React 버전마다 internals 경로가 다르기 때문에, 버전 불문으로 동작해야 하는 이 패키지는 그 변환을 피해야 한다.

### 2단계 — `"./shim"`: built-in 폴백, 그다음 server/client

`shim/index.js`와 `shim/index.native.js`는 **내용이 동일하다.** 둘 다 같은 구현으로 위임한다.

```js
// packages/use-sync-external-store/shim/index.js
// packages/use-sync-external-store/shim/index.native.js  ← 글자까지 동일
export {useSyncExternalStore} from 'use-sync-external-store/src/useSyncExternalStoreShim';
```

"그럼 왜 `.native.js`를 따로 두나?"라는 의문이 자연스럽다. 답은 **빌드 fork**에 있다(아래 4단계). 소스 레벨에서는 둘이 같지만, 빌드 시 서로 다른 엔트리로 처리되면서 그 아래 `isServerEnvironment`가 다른 fork로 갈아끼워진다.

핵심 디스패치는 `src/useSyncExternalStoreShim.js` 단 7줄에 들어 있다.

```js
// packages/use-sync-external-store/src/useSyncExternalStoreShim.js
import {useSyncExternalStore as client} from './useSyncExternalStoreShimClient';
import {useSyncExternalStore as server} from './useSyncExternalStoreShimServer';
import {isServerEnvironment} from './isServerEnvironment';
import {useSyncExternalStore as builtInAPI} from 'react';

const shim = isServerEnvironment ? server : client;

export const useSyncExternalStore: <T>(
  subscribe: (() => void) => () => void,
  getSnapshot: () => T,
  getServerSnapshot?: () => T,
) => T = builtInAPI !== undefined ? builtInAPI : shim;
```

여기서 **두 번의 삼항 분기**가 전부를 결정한다.

- **`isServerEnvironment ? server : client`** — 먼저 환경에 맞는 shim을 고른다. 서버면 `getSnapshot()`만 부르는 단순 구현, 클라이언트면 `useState`+구독을 동기화하는 본격 구현(다음 챕터).
- **`builtInAPI !== undefined ? builtInAPI : shim`** — 그러나 그 shim은 **폴백**일 뿐이다. `react`에서 가져온 `builtInAPI`가 정의돼 있으면(React 18+) shim을 버리고 **내장 API를 그대로 쓴다**. shim은 내장 API가 없을 때만(React 16/17) 등판한다.

이 우선순위가 패키지의 정신이다 — **"가능하면 진짜를, 없을 때만 흉내를."** 같은 코드를 React 18에서 돌리면 내장 동시성 안전 구현이 쓰이고, React 17에서 돌리면 client shim이 쓰인다. 호출하는 라이브러리 코드는 한 줄도 바뀌지 않는다.

> client shim 주석은 이 폴백이 성립하는 전제를 못박는다 — shim은 "업데이트가 항상 동기적"이라는 가정 위에서만 동작하고, 동시성 렌더링은 내장 API가 있는 버전에만 존재하므로 shim이 동시성과 충돌할 일이 없다. 구현 세부는 다음 챕터.

### 3단계 — `isServerEnvironment`: DOM 유무로 서버 판정

서버/클라이언트 분기의 입력값은 단순하다.

```js
// packages/use-sync-external-store/src/isServerEnvironment.js
import {canUseDOM} from 'shared/ExecutionEnvironment';

export const isServerEnvironment = !canUseDOM;
```

`canUseDOM`은 `window`·`document`·`document.createElement`가 모두 존재하는지로 DOM 환경을 판정한다(`packages/shared/ExecutionEnvironment.js`). 즉 **DOM이 없으면 서버 환경**으로 본다. Node에서 SSR할 때 `window`가 없으니 `isServerEnvironment === true`가 되어 server shim이 선택되는 식이다.

이 모듈 변수는 import 시점에 **한 번** 평가된다. 런타임 내내 다시 계산하지 않는다 — 한 프로세스의 환경은 바뀌지 않기 때문이다.

### 4단계 — fork 교체: 같은 소스, 빌드 엔트리별로 다른 파일

지금까지는 소스 코드 안의 런타임 분기였다. 마지막 한 겹은 **빌드 시점에 파일 자체를 갈아끼우는** fork다. 규칙은 `scripts/rollup/forks.js`에 있다.

```js
// scripts/rollup/forks.js
'./packages/use-sync-external-store/src/useSyncExternalStore.js': (
  bundleType,
  entry
) => {
  if (entry.startsWith('use-sync-external-store/shim')) {
    return './packages/use-sync-external-store/src/forks/useSyncExternalStore.forward-to-shim.js';
  }
  if (entry !== 'use-sync-external-store') {
    // Internal modules that aren't shims should use the native API from the
    // react package.
    return './packages/use-sync-external-store/src/forks/useSyncExternalStore.forward-to-built-in.js';
  }
  return null;
},

'./packages/use-sync-external-store/src/isServerEnvironment.js': (
  bundleType,
  entry
) => {
  if (entry.endsWith('.native')) {
    return './packages/use-sync-external-store/src/forks/isServerEnvironment.native.js';
  }
},
```

이 맵의 키는 **교체 대상 소스 모듈**, 값은 **"어떤 엔트리를 빌드 중이냐"로 분기하는 함수**다. 동일한 `src/useSyncExternalStore.js`가 빌드되는 엔트리에 따라 세 갈래로 갈린다.

```
 src/useSyncExternalStore.js 를 import 하는 번들을 빌드할 때:
 ────────────────────────────────────────────────────────────
   entry 가 'use-sync-external-store/shim…' 로 시작
        →  forks/useSyncExternalStore.forward-to-shim.js 로 교체
           (shim 으로 우회 — 폴백 로직을 태운다)

   entry 가 'use-sync-external-store' 가 "아닌" 그 외 내부 모듈
        →  forks/useSyncExternalStore.forward-to-built-in.js 로 교체
           (React 내장으로 직결 — DEV 경고 없이)

   entry 가 정확히 'use-sync-external-store' (루트 진입점)
        →  null (교체 안 함 — 원본 그대로, DEV 경고 포함)
```

두 fork 파일의 내용을 보면 의도가 분명하다.

```js
// forks/useSyncExternalStore.forward-to-built-in.js
import * as React from 'react';
export const useSyncExternalStore = React.useSyncExternalStore;
```

```js
// forks/useSyncExternalStore.forward-to-shim.js
import * as shim from 'use-sync-external-store/shim';
export const useSyncExternalStore = shim.useSyncExternalStore;
```

`forward-to-built-in`은 `src/useSyncExternalStore.js`에서 **DEV 경고만 뺀 판**이다. 왜 필요한가? 원본에는 "이 진입점은 지원되지 않는다"는 경고가 박혀 있다. 그 경고는 **사용자가 직접 루트 진입점을 import했을 때만** 떠야 한다. React 본체의 다른 내부 모듈이 같은 소스 파일을 끌어다 쓸 때 그 경고가 같이 따라오면 안 되므로, 내부 소비자용으로는 경고 없는 fork(`forward-to-built-in`)로 갈아끼운다. 반대로 shim 번들을 빌드할 때는 `forward-to-shim`으로 우회시켜 폴백 로직을 거치게 한다. 그래서 루트 엔트리(`entry === 'use-sync-external-store'`)에서만 `null`을 반환해 경고가 살아 있는 원본을 그대로 쓴다.

두 번째 fork — `isServerEnvironment`의 native 교체 — 가 default/native 분기의 진짜 알맹이다.

```js
// forks/isServerEnvironment.native.js
export const isServerEnvironment = false;
```

엔트리 이름이 `.native`로 끝날 때(즉 `use-sync-external-store/shim/index.native` 빌드 시) `isServerEnvironment.js`가 이 fork로 교체된다. **왜 하드코딩 `false`인가?**

기본 구현 `!canUseDOM`을 React Native에서 평가하면 문제가 생긴다. RN에는 `window`/`document`가 없으므로 `canUseDOM === false` → `isServerEnvironment === true`가 되어 **server shim이 잘못 선택된다**. 하지만 React Native는 엄연한 **클라이언트** 환경이다(화면을 그리고 상호작용한다). 그래서 native fork는 `isServerEnvironment`를 `false`로 못박아, RN에서 항상 client shim이 선택되도록 교정한다. 앞서 `shim/index.js`와 `shim/index.native.js`의 내용이 같았던 이유가 여기서 풀린다 — **소스가 같아도, 빌드 엔트리가 `.native`냐에 따라 그 아래 `isServerEnvironment`가 다른 fork로 바뀐다.**

## 핵심 함수 / 모듈

이 챕터의 "핵심 함수"는 알고리즘이라기보다 **디스패치 지점**들이다. 각각이 무엇을 결정하는지 정리한다.

- **`src/useSyncExternalStore.js` (built-in 재export + DEV 경고)** — `"."` 진입점의 종착지. React 내장을 그대로 통과시키되, 루트 진입점 직접 사용을 경고로 만류한다. fork 규칙에서 `null`(미교체) 케이스의 주인공.
- **`src/useSyncExternalStoreShim.js` (2단계 디스패치)** — 패키지의 두뇌. `builtInAPI !== undefined ? builtInAPI : (isServerEnvironment ? server : client)`라는 우선순위로 **React 버전 × 실행 환경**의 네 조합을 한 표현식으로 해소한다. 내장이 있으면 무조건 내장이 이긴다.
- **`isServerEnvironment` (+ native fork)** — server/client 축의 입력. 기본은 `!canUseDOM`(DOM 유무), RN 빌드에서는 fork로 `false` 고정. "DOM 없음 = 서버"라는 휴리스틱과 그 예외(RN)를 함께 보여 준다.
- **`scripts/rollup/forks.js`의 두 항목 (빌드 fork 라우터)** — 소스를 안 건드리고 빌드 엔트리별로 파일을 교체하는 메커니즘. 루트는 경고 포함 원본, 내부 소비자는 경고 없는 built-in 직결, shim 빌드는 shim 우회, native 빌드는 server 판정을 client로 강제.

## 설계 포인트 / 확장점

- **두 층의 디스패치를 분리해 읽어라.** (1) `exports` 맵 + 코드 안 삼항 = **런타임** 결정(앱이 실제로 도는 환경에서). (2) `forks.js` = **빌드타임** 결정(어떤 번들 산출물을 만드느냐). 같은 "분기"처럼 보여도 작동 시점이 다르다. shim/index.js와 .native.js가 소스는 같은데 동작이 갈리는 미스터리는 (2) 없이는 풀리지 않는다.
- **폴백 우선순위 = "진짜 우선, 흉내는 최후."** `builtInAPI !== undefined`가 가장 바깥 분기인 게 핵심이다. React 18+로 올리면 이 패키지를 쓰는 코드가 자동으로 내장 동시성 안전 구현으로 갈아탄다 — 라이브러리 저자가 코드를 바꿀 필요 없이. shim은 16/17을 위한 안전망일 뿐이다.
- **named import 회피는 버전 무관 동작의 조건.** `import * as React` 후 프로퍼티 접근은, `useSyncExternalStore`가 없는 16/17 산출물에서도 깨지지 않고 `undefined`로 평가된다. 같은 이유로 `console['error']` 같은 우회가 곳곳에 있다 — 빌드 변환이 특정 React 버전의 internals 경로를 끌어들이지 못하게.
- **fork = 파일 교체, 런타임 if 아님.** `forward-to-built-in`/`forward-to-shim`/`isServerEnvironment.native`는 전부 **소스를 통째로 갈아끼우는** fork다(스타일 가이드 §7). `useSyncExternalStoreShim.js` 안의 삼항은 런타임 분기다. 둘을 섞어 읽으면 "왜 같은 함수가 환경마다 다르지?"에서 길을 잃는다.
- **확장점은 거의 없다 — 의도된 단순함.** 이 패키지는 사용자 커스터마이징 훅을 두지 않는다. 환경 판정(`canUseDOM`)과 버전 판정(`builtInAPI`)을 패키지가 알아서 하고, 사용자는 `subscribe`/`getSnapshot`/`getServerSnapshot` 세 콜백만 넘긴다. "라이브러리들이 각자 쓰던 영리한 해킹을 이 훅 하나로 대체"하는 게 목적이라고 client shim 주석이 못박는다.

## 정리

`use-sync-external-store`는 React 16.8~19 전 버전에서 `useSyncExternalStore`를 동일 API로 제공하는 하위 호환 shim이다. 진입점은 두 갈래다 — `"."`(루트)는 React 내장으로 직결되며 18+에서만 의미가 있어 DEV 경고로 `/shim` 사용을 권한다. `"./shim"`은 `useSyncExternalStoreShim.js`로 가서 `builtInAPI !== undefined ? builtInAPI : (isServerEnvironment ? server : client)` 두 단계로 분기한다 — 내장이 있으면 내장을, 없으면 환경(서버/클라이언트)에 맞는 shim을 고른다. 여기에 빌드타임 fork(`forks.js`)가 한 겹 더 얹혀, 같은 소스를 엔트리별로 교체한다 — 루트는 경고 포함 원본, 내부 소비자는 경고 없는 built-in 직결, shim 빌드는 shim 우회, `.native` 빌드는 `isServerEnvironment`를 `false`로 고정해 React Native를 항상 클라이언트로 취급한다. shim 구현(client/server)이 실제로 어떻게 찢김 없이 스토어를 읽는지는 다음 챕터에서 다룬다.
