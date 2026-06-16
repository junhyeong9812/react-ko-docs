# 05. config fork 경계와 디버그·관측 계층

> React 19.3.0 (main 브랜치) 기준 · `packages/react-client/src/`

## 무엇을 / 왜

`react-client`의 본체인 `ReactFlightClient.js`는 서버에서 보낸 RSC(React Server Components) 스트림을 파싱해 트리를 복원한다. 그런데 이 본체는 "스트림을 어떻게 디코딩하고, 모듈을 어떻게 로드하고, 콘솔에 어떻게 출력하는가" 같은 **환경 의존적인 부분**을 직접 알면 안 된다. 같은 파서가 브라우저(`fetch` 스트림)에서도, Node 서버(SSR)에서도, 서드파티 번들러(webpack/turbopack/parcel) 위에서도 돌아야 하기 때문이다.

React는 이 문제를 **host config 패턴**으로 푼다. 본체는 `./ReactFlightClientConfig` 한 모듈에서 필요한 모든 함수를 `import`하고, 빌드 시점에 그 모듈이 **타깃에 맞는 fork 파일로 통째로 교체**된다. `ReactFlightClientConfig.js` 원본은 호출되면 즉시 throw하는 "절대 실행되면 안 되는 shim"일 뿐이다.

이 챕터는 두 가지를 본다.

1. **config fork 경계** — `ReactFlightClientConfig.js`가 던지는 shim이고, 실제 구현이 `forks/` 행렬(번들러 × 타깃)로 어떻게 주입되는가. 그 fork가 다시 끌어 모으는 환경별 console/debug 모듈(Browser/Server/Plain).
2. **디버그·관측 계층** — DevTools에 자기 자신을 주입하는 `injectInternals`, 그리고 `enableComponentPerformanceTrack` 기반으로 서버 컴포넌트·IO 타이밍을 브라우저 Performance 패널의 user timing 트랙으로 마킹하는 `ReactFlightPerformanceTrack`.

번들러별 모듈 로딩(`resolveClientReference`·`requireModule`)이나 스트림 디코딩 자체는 다른 챕터가 다루므로 여기서는 경계만 짚고 넘긴다.

## 핵심 모듈 / 구조

config는 단일 파일이 아니라 **교체 가능한 한 점(`ReactFlightClientConfig.js`)과 그것을 채우는 fork 행렬**이다.

```
                  ReactFlightClient.js  (본체 — 환경을 모른다)
                          │ import {bindToConsole, requireModule,
                          │   checkEvalAvailabilityOnceDev, ...}
                          ▼
            ┌──────────────────────────────────────────┐
            │  './ReactFlightClientConfig'              │
            │  ─ 원본 .js 는 throw 하는 shim 일 뿐 ─     │
            └──────────────────────────────────────────┘
                          │  빌드 시 rollup forks.js 가
                          │  타깃 shortName 으로 파일 교체
        ┌─────────────────┼──────────────────┬─────────────────┐
        ▼                 ▼                  ▼                 ▼
 dom-browser.js      dom-node.js         noop.js           custom.js
 (브라우저 OSS)      (Node SSR)         (react-noop)     (react-server npm)
        │                 │                  │                 │
        │ re-export *     │ re-export *      │ $$$config.*     │ $$$config.*
        ▼                 ▼              (인자로 주입)     (인자로 주입)
 ┌──────────────┐  ┌──────────────┐
 │ Stream: Web  │  │ Stream: Node │   ← 스트림 디코더 (다른 챕터)
 │ Console:     │  │ Console:     │
 │  Browser     │  │  Server      │   ← bindToConsole fork (이 챕터)
 │ Debug:       │  │ Debug:       │
 │  Browser     │  │  Node        │   ← checkEvalAvailabilityOnceDev (이 챕터)
 │ Bundler:     │  │ Bundler:     │
 │  Webpack/Br  │  │  Webpack/Sv  │   ← 모듈 로딩 (다른 챕터)
 │ DOM hints    │  │ DOM hints    │
 └──────────────┘  └──────────────┘
```

별개의 관측 계층 두 모듈은 fork가 아니라 본체가 직접 import한다.

```
 ReactFlightClient.js
   ├── injectInternals ──▶ ReactFlightClientDevToolsHook.js
   │                         (__REACT_DEVTOOLS_GLOBAL_HOOK__ 에 주입)
   └── logComponentRender / logIOInfo / markAllTracksInOrder ──▶
                             ReactFlightPerformanceTrack.js
                               (console.timeStamp / performance.measure)
```

### shim 파일 — 절대 실행되면 안 되는 파일

`ReactFlightClientConfig.js` 전체가 사실상 한 줄이다.

```js
// We expect that our Rollup, Jest, and Flow configurations
// always shim this module with the corresponding host config
// (either provided by a renderer, or a generic shim for npm).
//
// We should never resolve to this file, but it exists to make
// sure that if we *do* accidentally break the configuration,
// the failure isn't silent.

throw new Error('This module must be shimmed by a specific renderer.');
```

이 파일이 실제로 실행되는 일은 정상 빌드에서는 없다. 존재 이유는 주석 그대로 — **설정이 깨졌을 때 조용히 실패하지 않게** 하는 안전장치다. import는 정적으로 성공하지만(Flow 타입 체크용 export가 fork 쪽에 있으므로), 만약 fork 교체가 누락되면 `import` 시점이 아니라 모듈 평가 시점에 명시적 에러로 터진다. 이것이 reconciler의 `react-reconciler/src/forks/ReactFiberConfig.*.js` 호스트 config(STYLE-GUIDE §7)와 똑같은 경계 패턴이다.

### 빌드 시 fork가 선택되는 규칙

교체는 런타임 `if`가 아니라 **빌드 시 파일 치환**이다. `scripts/rollup/forks.js`가 담당한다.

```js
'./packages/react-client/src/ReactFlightClientConfig.js': (...) => {
  ...
  const foundFork = findNearestExistingForkFile(
    './packages/react-client/src/forks/ReactFlightClientConfig.',
    rendererInfo.shortName,
    '.js'
  );
  if (foundFork) {
    return foundFork;
  }
  ...
}
```

각 빌드 타깃은 `scripts/shared/inlinedHostConfigs.js`에 `shortName`을 갖는다(`dom-browser`, `dom-node`, `dom-edge-webpack`, `noop`, `custom` 등). `findNearestExistingForkFile`은 그 이름을 `-`로 쪼개며 **가장 가까운 실제 fork 파일을 찾을 때까지 꼬리를 잘라낸다.**

```js
function findNearestExistingForkFile(path, segmentedIdentifier, suffix) {
  const segments = segmentedIdentifier.split('-');
  while (segments.length) {
    const candidate = segments.join('-');
    const forkPath = path + candidate + suffix;
    try {
      fs.statSync(forkPath);
      return forkPath;
    } catch (error) { /* 다음 후보 */ }
    segments.pop();
  }
  return null;
}
```

그래서 `forks/`에 파일은 4개뿐(`dom-browser`·`dom-node`·`noop`·`custom`)이지만 수십 개의 타깃을 커버한다. 예를 들어 `dom-browser-esm`·`dom-browser-fb`·`dom-browser-turbopack`·`dom-browser-parcel`은 모두 `dom-browser.js` fork로 떨어지고, `dom-node-webpack`·`dom-edge-webpack`·`dom-node-unbundled`는 `dom-node.js`로 떨어진다(번들러 차이는 fork가 다시 import하는 `...BundlerWebpack`/`...BundlerTurbopack` 모듈에서 흡수된다).

### fork가 하는 일 — 모아서 re-export

fork 파일은 로직이 없다. 환경에 맞는 조각들을 `export *`로 한데 모으는 **manifest**다. `dom-browser.js`를 보자.

```js
export {default as rendererVersion} from 'shared/ReactVersion';
export const rendererPackageName = 'react-server-dom-webpack';

export * from 'react-client/src/ReactFlightClientStreamConfigWeb';
export * from 'react-client/src/ReactClientConsoleConfigBrowser';
export * from 'react-client/src/ReactClientDebugConfigBrowser';
export * from 'react-server-dom-webpack/src/client/ReactFlightClientConfigBundlerWebpack';
export * from 'react-server-dom-webpack/src/client/ReactFlightClientConfigBundlerWebpackBrowser';
export * from 'react-server-dom-webpack/src/client/ReactFlightClientConfigTargetWebpackBrowser';
export * from 'react-dom-bindings/src/shared/ReactFlightClientConfigDOM';
export const usedWithSSR = false;
```

`dom-node.js`는 같은 슬롯을 **Node/Server 변형**으로 채운다.

```js
export * from 'react-client/src/ReactFlightClientStreamConfigNode';   // Web → Node
export * from 'react-client/src/ReactClientConsoleConfigServer';      // Browser → Server
export * from 'react-client/src/ReactClientDebugConfigNode';          // Browser → Node
...
export const usedWithSSR = true;                                       // false → true
```

다섯 종류의 슬롯이 타깃별로 교체된다고 보면 된다. 이 챕터가 책임지는 슬롯은 **Console**(`ReactClientConsoleConfig*`)와 **Debug**(`ReactClientDebugConfig*`) 둘이다. Stream·Bundler·DOM hints 슬롯은 디코딩/모듈로딩 챕터의 영역이다.

### noop / custom fork — `$$$config` 인자 주입

`dom-browser`/`dom-node`가 "모듈 import로 채우는" fork라면, `noop.js`(내부 `react-noop-renderer` 테스트용)와 `custom.js`(npm `react-server` 패키지, 서드파티 렌더러용)는 **함수 인자로 채우는** fork다.

```js
// noop.js / custom.js 공통
declare const $$$config: $FlowFixMe;

export const resolveClientReference = $$$config.resolveClientReference;
export const requireModule = $$$config.requireModule;
export const bindToConsole = $$$config.bindToConsole;
export const checkEvalAvailabilityOnceDev = $$$config.checkEvalAvailabilityOnceDev;
export const rendererVersion = $$$config.rendererVersion;
...
```

주석이 설명하듯, `react-server` 번들은 `module.exports = function ($$$config) { /* renderer code */ }`로 감싸 빌드된다. 그래서 `$$$config`는 전역처럼 보이지만 실제로는 **최상위 래핑 함수의 인자**다. 호스트(서드파티 렌더러)가 런타임에 config 객체를 넘겨주면 그것이 본체에 연결된다. 즉 OSS 빌드(`dom-browser`/`dom-node`)는 config가 **컴파일 타임에 고정**되고, npm 빌드(`custom`)는 **런타임에 주입**된다 — 같은 host config 추상을 두 방식으로 구현한 셈이다.

## 동작 흐름

### 흐름 1 — 서버 컴포넌트의 콘솔 로그를 클라이언트에서 되살리기

서버에서 `console.log("hi")`를 호출하면, 그 호출은 RSC 스트림에 직렬화되어 클라이언트로 넘어온다. 클라이언트는 그것을 다시 재생(replay)하되, **어느 환경에서 찍힌 로그인지 배지로 표시**해야 한다. 이때 fork된 `bindToConsole`이 쓰인다.

```
 서버: console.log("hi")  ──(직렬화)──▶  RSC 스트림
                                            │
 클라이언트 ReactFlightClient.js (replayConsole)
   methodName='log', args=["hi"], env='Server'
            │
            ▼
   bindToConsole('log', ["hi"], 'Server')   ← fork 로 교체된 구현
            │
   ┌────────┴─────────────────────────────┐
   │ Browser fork: %c%s%c + CSS 배지 스타일 │  ← Performance/Console 패널 색칠
   │ Server  fork: ANSI 역상 + CSS 배지     │  ← 터미널 + DevTools 양쪽
   │ Plain   fork: [Server] 텍스트 접두사   │  ← 색 지원 없는 환경
   └────────┬─────────────────────────────┘
            ▼
   bind 된 console.log  ──(본체가 호출)──▶  " Server  hi"
```

`ReactFlightClient.js`는 `bindToConsole(methodName, args, env)`(약 4203행)로 **미리 바인딩된 함수**를 받아서 호출한다. "어떻게 배지를 입히느냐"는 fork가 결정하므로 본체는 환경을 몰라도 된다.

### 흐름 2 — 서버 컴포넌트·IO 타이밍을 Performance 트랙에 마킹

`enableProfilerTimer && enableComponentPerformanceTrack` 플래그가 켜진 DEV 빌드에서, 본체는 스트림에서 받은 컴포넌트/IO 타이밍 정보를 브라우저 Performance 패널의 커스텀 트랙으로 그린다.

```
 createResponse()  ──▶ checkEvalAvailabilityOnceDev()   ← eval 가능 여부 1회 점검
        │
        │ (스트림 파싱 진행)
        ▼
 markAllTracksInOrder()        ← "Server Requests ⚛" / "Server Components ⚛"
        │                         트랙 그룹을 0.001ms 슬롯으로 먼저 생성(정렬 고정)
        │
        ├─ 컴포넌트 렌더 완료 ─▶ logComponentRender(info, trackIdx, start, end, ...)
        │                          selfTime 으로 색 결정 → console.timeStamp(...)
        │
        ├─ await 한 Promise   ─▶ logComponentAwait / ...Errored / ...Aborted
        │
        └─ IO 정보 도착       ─▶ logIOInfo(ioInfo, env, value)
                                   getIOShortName 으로 URL 축약 → "Server Requests ⚛" 트랙
```

핵심은 **두 갈래 출력**이다. `__DEV__`이고 `debugTask`(서버 쪽 콜스택을 담은 작업)가 있으면 `performance.measure`를 `debugTask.run(...)`으로 감싸 **원래 서버 콜스택 안에서** 측정을 기록한다(콜스택 복원). 그렇지 않으면 가벼운 `console.timeStamp(...)`로 마킹한다. 측정 직후 `performance.clearMeasures(measureName)`로 항목 누적을 막는다.

## 핵심 함수

### `bindToConsole` — 환경별 배지 입히기 (Console fork)

세 fork(`Browser`/`Server`/`Plain`)가 같은 시그니처로 같은 일을 하되, **배지 포맷 문자열만 다르다.**

```js
// ReactClientConsoleConfigBrowser.js
const badgeFormat = '%c%s%c';               // CSS 색상 지시자
const badgeStyle = 'background: ...; border-radius: 2px';
```

```js
// ReactClientConsoleConfigServer.js
const badgeFormat = '\x1b[0m\x1b[7m%c%s\x1b[0m%c';  // ANSI 역상 + CSS
```

```js
// ReactClientConsoleConfigPlain.js
const badgeFormat = '[%s]';                 // 색 없이 텍스트만
```

본문 로직은 동일하다. 인자 배열을 복제한 뒤, 첫 인자가 문자열이면 포맷 문자열에 합치고, 아니면 배지를 앞에 끼워 넣는다.

```js
const newArgs = args.slice(0);
if (typeof newArgs[offset] === 'string') {
  newArgs.splice(offset, 1,
    badgeFormat + ' ' + newArgs[offset], badgeStyle, pad + badgeName + pad, resetStyle);
} else {
  newArgs.splice(offset, 0,
    badgeFormat, badgeStyle, pad + badgeName + pad, resetStyle);
}
newArgs.unshift(console);
return bind.apply(console[methodName], newArgs);
```

마지막 줄이 포인트다. **즉시 호출하지 않고 `Function.prototype.bind`로 묶은 함수를 반환**한다. 호출 위치(콜스택)를 본체가 통제하기 위해서다 — DevTools가 "이 로그가 어디서 찍혔나"를 추적할 때 React 내부가 아니라 원래 위치로 보이게 한다. `dir`·`table`·`groupEnd` 같이 포맷 문자열을 안 받는 메서드는 배지 없이 그대로 bind하고, `assert`는 첫 인자가 조건이므로 `offset=1`로 둘째 인자부터 배지를 넣는다.

### `checkEvalAvailabilityOnceDev` — eval 가용성 사전 경고 (Debug fork)

DEV에서 React는 서버 쪽 콜스택을 클라이언트에서 재구성하기 위해 `eval`을 쓴다. 이 함수는 그게 가능한 환경인지 **한 번만** 미리 확인한다.

```js
let hasConfirmedEval = false;
export function checkEvalAvailabilityOnceDev(): void {
  if (__DEV__) {
    if (!hasConfirmedEval) {
      hasConfirmedEval = true;
      try {
        (0, eval)('null');
      } catch {
        console.error('eval() is not supported in this environment. ...');
      }
    }
  } else {
    throw new Error('checkEvalAvailabilityOnceDev should never be called in production mode. ...');
  }
}
```

`createResponse` 진입 시(약 2840행) 호출되어, 에러를 만나기 전에 미리 경고한다. Browser fork와 Node fork는 **경고 메시지 본문만 다르다** — Browser는 "CSP 헤더의 `unsafe-eval`을 확인하라", Node는 "`--disallow-code-generation-from-strings`로 시작했거나 `eval`이 패치되었을 수 있다"고 안내한다. else 분기의 throw는 프로덕션에서 이 함수가 절대 불리면 안 된다는 불변식을 강제한다.

### `injectInternals` — DevTools에 자기 자신 주입

`ReactFlightClientDevToolsHook.js`는 Flight 클라이언트를 React DevTools와 연결하는 단 하나의 함수를 노출한다.

```js
export function injectInternals(internals: Object): boolean {
  if (typeof __REACT_DEVTOOLS_GLOBAL_HOOK__ === 'undefined') {
    return false;                 // DevTools 없음
  }
  const hook = __REACT_DEVTOOLS_GLOBAL_HOOK__;
  if (hook.isDisabled) {
    return true;                  // 사용자가 명시적으로 비활성화
  }
  if (!hook.supportsFlight) {
    return true;                  // DevTools 는 있지만 Flight 미지원
  }
  try {
    hook.inject(internals);
  } catch (err) {
    if (__DEV__) {
      console.error('React instrumentation encountered an error: %o.', err);
    }
  }
  if (hook.checkDCE) {
    return true;                  // 진짜 DevTools
  } else {
    return false;                 // Fast Refresh 가 설치한 가짜 훅
  }
}
```

흐름이 방어적으로 짜여 있다. 훅 자체가 없으면 조용히 `false`. 사용자가 끈(`isDisabled`) 경우와 Flight 미지원 DevTools는 "주입은 안 했지만 정상"이므로 `true`. 실제 `inject` 호출은 try로 감싸 **초기화 중 throw가 앱을 죽이지 않게** 한다(주석: "unsafe to throw during initialization"). 마지막 `checkDCE` 분기는 진짜 DevTools와 Fast Refresh 런타임이 심은 모조 훅을 구분하는 신호다. 본체는 `injectInternals(internals)`(약 5433행)의 반환값으로 "DevTools가 붙었는지"를 안다.

### `logIOInfo` / `getIOShortName` — IO 타이밍 트랙 마킹

`logIOInfo`는 서버에서 발생한 IO(fetch 등)의 시작·종료 시각을 "Server Requests ⚛" 트랙에 그린다. 흥미로운 부분은 라벨을 30자 예산에 맞춰 줄이는 `getIOShortName`이다.

```js
const descMaxLength = 30 - name.length - envSuffix.length;
...
} else if (description.startsWith('http://') ||
           description.startsWith('https://') ||
           description.startsWith('/')) {
  // Looks like a URL. Let's see if we can extract something shorter.
  let queryIdx = description.indexOf('?');
  if (queryIdx === -1) { queryIdx = description.length; }
  ...
  const slashIdx = description.lastIndexOf('/', queryIdx - 1);
  if (queryIdx - slashIdx < descMaxLength) {
    desc = ' (…' + description.slice(slashIdx, queryIdx) + ')';   // 마지막 경로 세그먼트
  } else {
    // 가운데를 잘라 양끝만 남김
    const start = description.slice(slashIdx, slashIdx + descMaxLength / 2);
    const end = description.slice(queryIdx - descMaxLength / 2, queryIdx);
    desc = ' (' + (slashIdx > 0 ? '…' : '') + start + '…' + end + ')';
  }
}
```

URL이면 쿼리스트링을 떼고 마지막 경로 세그먼트만 남기거나(`…/users`), 그것마저 길면 양끝을 남기고 가운데를 `…`로 줄인다. full URL은 별도로 `getIOLongName`이 만들어 툴팁(`tooltipText`)에 넣는다. 색은 `getIOColor`가 함수명 첫 글자 코드의 `% 3`으로 세 가지 tertiary 톤 중 하나를 골라, 같은 트랙에서 출처가 다른 항목을 구분 가능하게 한다.

### `logComponentRender` — selfTime으로 색을 정하는 컴포넌트 마킹

```js
const selfTime = endTime - startTime;
const color =
  selfTime < 0.5  ? (isPrimaryEnv ? 'primary-light' : 'secondary-light')
  : selfTime < 50 ? (isPrimaryEnv ? 'primary' : 'secondary')
  : selfTime < 500 ? (isPrimaryEnv ? 'primary-dark' : 'secondary-dark')
  : 'error';
```

컴포넌트가 **자기 자신을 렌더하는 데** 든 시간(`selfTime`)으로 색 농도를 정한다. 빠르면 옅게, 느리면 진하게, 500ms를 넘으면 빨강(`error`)이다. `isPrimaryEnv`(렌더 환경이 루트 환경과 같은지)로 primary/secondary 색 계열을 가른다 — 한 화면에 여러 서버 환경이 섞일 수 있기 때문이다. `trackIdx`는 병렬 렌더를 시각적으로 분리하기 위한 트랙 번호이며(0~9, `trackNames`는 zero-width space로 이름 충돌을 피한 10개), `childrenEndTime`까지 포함한 구간을 측정해 자식을 품은 박스로 그린다.

## 설계 포인트 / 확장점

- **fork = 파일 교체이지 런타임 분기가 아니다.** `ReactFlightClientConfig.js`는 빌드 시 `dom-browser.js`/`dom-node.js`/`noop.js`/`custom.js` 중 하나로 통째 치환된다. 그래서 본체에는 `if (isBrowser)` 같은 분기가 없고, 트리 셰이킹으로 쓰지 않는 환경 코드가 통째 빠진다. 이것이 STYLE-GUIDE §7이 강조하는 "런타임 if 분기와 파일 교체 fork의 구분"이다.
- **shim은 fail-loud 안전장치.** 원본이 throw하므로, fork 매핑이 깨지면 조용한 `undefined` 대신 명시적 에러로 즉시 드러난다.
- **slot 단위 조합.** fork는 로직 없이 `export *`로 슬롯(Stream/Console/Debug/Bundler/DOM)을 모으는 manifest다. 새 번들러(turbopack·parcel)를 추가할 때 Console/Debug 슬롯은 재사용하고 Bundler 슬롯만 바꾸면 된다 — `findNearestExistingForkFile`의 꼬리 절단이 이 재사용을 떠받친다.
- **OSS는 컴파일타임 config, npm은 런타임 `$$$config`.** 서드파티 렌더러는 `react-server` 패키지(`custom` fork)를 통해 host config를 **인자로** 주입한다. 같은 추상을 두 바인딩 시점으로 구현한 것이다.
- **관측 계층은 플래그 게이트 + DEV 한정.** PerformanceTrack 호출은 모두 `supportsUserTiming`(= `enableProfilerTimer` && `console.timeStamp`·`performance.measure` 존재) 가드로 시작하고, 본체는 `enableProfilerTimer && enableComponentPerformanceTrack`로 호출 자체를 막는다. 프로덕션 번들에는 들어가지 않는다.
- **두 출력 경로 — `debugTask.run(performance.measure)` vs `console.timeStamp`.** `__DEV__`에 `debugTask`가 있으면 서버 콜스택 컨텍스트 안에서 정밀 측정(properties·tooltip 포함)을, 없으면 경량 `console.timeStamp`를. 이 이중화가 "프로파일은 풍부하게, 일반 마킹은 싸게"를 동시에 달성한다.

## 정리

`react-client` 본체는 환경을 모른다. 필요한 모든 환경 의존 함수를 `./ReactFlightClientConfig` 한 점에서 import하고, 그 점은 빌드 시 타깃 `shortName`에 맞는 `forks/ReactFlightClientConfig.*.js`로 통째 교체된다. 원본 shim은 교체가 깨졌을 때 fail-loud하기 위한 `throw`일 뿐이다. fork는 Stream·Console·Debug·Bundler·DOM 슬롯을 `export *`로 모으는 manifest이고, 이 챕터의 Console(`bindToConsole`)·Debug(`checkEvalAvailabilityOnceDev`) 슬롯은 Browser/Server/Node/Plain 변형으로 갈린다. 별개로 본체는 `injectInternals`로 DevTools에 자기를 붙이고, `enableComponentPerformanceTrack`가 켜지면 `ReactFlightPerformanceTrack`의 `logComponentRender`·`logIOInfo` 등으로 서버 컴포넌트·IO 타이밍을 브라우저 Performance 트랙에 user timing으로 마킹한다 — RSC가 "보이지 않는 서버 작업"을 클라이언트 개발자 도구에서 관측 가능하게 만드는 계층이다.

> 모듈 표지와 다른 챕터는 [README.md](README.md) 참고. 스트림 디코딩·모듈 로딩 슬롯은 해당 챕터에서 다룬다.
