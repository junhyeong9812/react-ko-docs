# console 단언과 jest-react 매처

> 모듈: `internal-test-utils`, `jest-react`
> 소스: `packages/internal-test-utils/`, `packages/jest-react/`, `scripts/jest/`

## 1. 무엇을 / 왜

React 코어 테스트는 "이 코드가 **어떤** `console.error`/`console.warn`을, **몇 번**, **정확히 어떤 문구로** 찍는가"를 1급 검증 대상으로 다룬다. 개발 모드(`__DEV__`) 경고는 React의 공개 계약(contract)이기 때문이다. 잘못된 props, 키 누락, hooks 규칙 위반 같은 상황에서 나오는 경고 문구가 바뀌면 사용자에게 영향이 가므로, 테스트가 문자열 단위로 이를 고정한다.

그런데 일반적인 `jest.spyOn(console, 'error')` 방식에는 함정이 있다. 경고를 **깜빡 잊고 단언하지 않으면** 테스트가 조용히 통과한다. React는 이 문제를 다음 두 축으로 막는다.

- **console 가로채기 + "전부 단언했는지" 강제**: 모든 `console.error/warn/log` 호출을 전역 배열에 모으고, 각 테스트가 끝날 때 "모인 게 남아 있으면 실패"시킨다. 그래서 경고를 무시할 수 없다.
- **전용 단언 헬퍼**: `assertConsoleErrorDev` / `assertConsoleWarnDev` / `assertConsoleLogDev` 가 "기대한 메시지 배열"과 "실제 모인 로그"를 정규화 후 비교한다.

`jest-react`는 별개의 작은 패키지로, 렌더 결과를 JSX로 비교하는 매처(`toMatchRenderedOutput`)와 그 단언 직전에 "yield 로그가 비어 있는지" 확인하는 가드를 제공한다.

이 챕터는 위 두 영역을 다룬다. `act`/`waitForAll`/`assertLog` 같은 **스케줄러 yield 로그 기반 비동기 헬퍼**는 별도 챕터에서 다룬다(아래 [정리](#6-정리)의 링크 참고).

## 2. 핵심 모듈 / 함수

```
                      packages/internal-test-utils/
                      ┌──────────────────────────────────────────────┐
                      │  consoleMock.js                               │
                      │  ┌────────────────────────────────────────┐   │
   console.error ────▶│  │ patchConsoleMethods()                  │   │
   console.warn  ────▶│  │   → console.error/warn/log 교체        │   │
   console.log   ────▶│  │   → loggedErrors / loggedWarns /       │   │
                      │  │     loggedLogs (global 배열)에 push     │   │
                      │  └────────────────────────────────────────┘   │
                      │  ┌────────────────────────────────────────┐   │
                      │  │ createLogAssertion(method, name, clear) │   │
                      │  │   → assertConsole*Dev 함수 생성         │   │
                      │  └────────────────────────────────────────┘   │
                      │  assertConsoleLogsCleared()  ← afterEach 가드  │
                      └───────────────┬──────────────────────────────┘
                                      │ shouldIgnoreConsoleError.js
                                      │ shouldIgnoreConsoleWarn.js  (소음 필터)
                                      ▼
   ReactInternalTestUtils.js ── export ── assertConsoleErrorDev
                                          assertConsoleWarnDev
                                          assertConsoleLogDev

                      packages/jest-react/
                      ┌──────────────────────────────────────────────┐
                      │  src/JestReact.js                             │
                      │   unstable_toMatchRenderedOutput(root, jsx)   │
                      │   assertYieldsWereCleared(root)               │
                      │   captureAssertion(fn)                        │
                      └───────────────┬──────────────────────────────┘
                                      │ expect.extend
                                      ▼
                      scripts/jest/matchers/reactTestMatchers.js
                       toMatchRenderedOutput  ← 테스트에서 expect(...)로 사용
```

역할 요약:

| 위치 | 심볼 | 책임 |
|------|------|------|
| `consoleMock.js` | `patchConsoleMethods` | `console.error/warn/(log)`를 수집기로 교체 |
| `consoleMock.js` | `createLogAssertion` | `assertConsole*Dev` 단언 함수를 생성하는 팩토리 |
| `consoleMock.js` | `assertConsoleLogsCleared` | 단언 안 된 로그가 남으면 테스트 실패 |
| `consoleMock.js` | `resetAllUnexpectedConsoleCalls` | `beforeEach`에서 수집 배열 비우기 |
| `ReactInternalTestUtils.js` | `assertConsoleErrorDev` 등 | 위 팩토리로 만든 공개 단언 헬퍼 |
| `JestReact.js` | `unstable_toMatchRenderedOutput` | 렌더 결과 JSON을 JSX로 변환해 `toEqual` 비교 |
| `JestReact.js` | `captureAssertion` | 매처 안에서 다른 매처를 호출하는 트릭 |
| `reactTestMatchers.js` | `toMatchRenderedOutput` | `expect.extend`로 등록되는 실제 매처 |

## 3. 동작 흐름

### 3.1 console 단언의 한 사이클 (테스트 1개)

React 테스트 환경은 `scripts/jest/setupTests.js`가 한 번 설치한다. 핵심 세 줄을 실파일에서 인용한다(`packages/`가 아니라 `scripts/`임에 주의).

```js
// scripts/jest/setupTests.js
patchConsoleMethods({includeLog: !!process.env.CI});
beforeEach(resetAllUnexpectedConsoleCalls);
afterEach(assertConsoleLogsCleared);
```

- `patchConsoleMethods`: 테스트 파일 로드 시 **한 번** `console.error`/`warn`을 교체한다. `console.log`는 CI에서만 교체한다(로컬 디버깅 시 `console.log`로 찍어볼 수 있게).
- `beforeEach(resetAllUnexpectedConsoleCalls)`: 매 테스트 시작 전 수집 배열을 비운다.
- `afterEach(assertConsoleLogsCleared)`: 매 테스트 끝에 "아직 단언 안 된 로그가 남았는지" 검사한다.

이 셋이 만드는 한 사이클을 그리면 다음과 같다.

```
 test 시작
   │  beforeEach → loggedErrors/Warns/Logs = []  (비움)
   ▼
 컴포넌트 렌더 → React가 console.error('Warning: ...') 호출
   │
   ▼  patchConsoleMethod 가 가로챔
   ├─ shouldIgnoreConsoleError? ── yes ─▶ 버림 (배열에 안 들어감)
   ├─ shouldIgnoreConsoleWarn?  (warn만)
   ├─ owner stack 있으면 format += '%s', args.push(stack)
   └─ loggedErrors.push([format, ...args])
   │
   ▼
 테스트 본문: assertConsoleErrorDev(['Warning: ...'])
   │  → loggedErrors 를 clearErrors()로 꺼내 비교 + 비움
   ▼
 afterEach → assertConsoleLogsCleared()
   ├─ 남은 게 0 ──▶ 통과
   └─ 남은 게 있음 ─▶ "console.error was called without
                        assertConsoleErrorDev" 로 테스트 실패
```

요점: 경고를 일으켰는데 `assertConsoleErrorDev`로 소비하지 않으면, `afterEach`에서 잡혀 **반드시 실패**한다. "단언을 깜빡하면 통과"라는 함정이 구조적으로 막힌다.

### 3.2 가로채기 시 일어나는 일

`patchConsoleMethod`가 만드는 교체 함수의 핵심을 인용한다.

```js
// packages/internal-test-utils/consoleMock.js
const patchConsoleMethod = (methodName, logged) => {
  const newMethod = function (format, ...args) {
    if (shouldIgnoreConsoleError(format, args)) {
      return;
    }
    if (methodName === 'warn' && shouldIgnoreConsoleWarn(format)) {
      return;
    }
    // Append Component Stacks. Simulates a framework or DevTools appending them.
    if (
      typeof format === 'string' &&
      (methodName === 'error' || methodName === 'warn')
    ) {
      const React = require('react');
      if (React.captureOwnerStack) {
        const stack = React.captureOwnerStack();
        if (stack) {
          format += '%s';
          args.push(stack);
        }
      }
    }
    logged.push([format, ...args]);
  };
  console[methodName] = newMethod;
  return newMethod;
};
```

- 첫 두 분기는 **소음 필터**다. jsdom이 토해내는 uncaught error 재출력, "ReactDOM.render was removed in React 19" 같은 마이그레이션 안내처럼 테스트마다 단언하기 번거로운 로그를 버린다. 판정은 `shouldIgnoreConsoleError.js` / `shouldIgnoreConsoleWarn.js`가 한다.
- 세 번째 분기가 중요하다. `error`/`warn`이면 `React.captureOwnerStack()`으로 **소유자 스택(owner stack)을 직접 덧붙인다**. 실제 프레임워크나 DevTools가 경고 끝에 컴포넌트 스택을 붙이는 동작을 흉내 낸 것이다. format 끝에 `%s`를 더하고 args에 스택을 push하므로, 단언 시 메시지에 스택이 포함된다.
- 저장은 가공 없이 `[format, ...args]` 배열 그대로 push한다. 실제 비교용 문자열 조립은 단언 시점에 `util.format(format, ...args)`로 미룬다.

### 3.3 `toMatchRenderedOutput` 흐름 (jest-react)

`expect(ReactNoop).toMatchRenderedOutput(<div />)` 한 줄이 부르는 경로다.

```
 expect(root).toMatchRenderedOutput(expectedJSX)
   │
   ▼ scripts/jest/matchers/reactTestMatchers.js : toMatchRenderedOutput
   ├─ root.getChildrenAsJSX 있으면 (react-noop)
   │     → assertYieldsWereCleared(Scheduler)   // yield 로그 비었나?
   │     → captureAssertion(() => expect(getChildrenAsJSX()).toEqual(expectedJSX))
   └─ 없으면 (react-test-renderer)
         → JestReact.unstable_toMatchRenderedOutput(root, expectedJSX)
              → assertYieldsWereCleared(root)
              → root.toJSON() → JSX 형태로 변환 → toEqual 비교
```

여기서 두 가지 설계가 보인다. ① 렌더 결과를 비교하기 **전에** "스케줄러 yield 로그가 깨끗한지" 먼저 검사한다(아래 §4). ② JSON 트리를 그대로 비교하지 않고 `REACT_ELEMENT_TYPE` 형태의 가짜 JSX로 변환한 뒤 `toEqual`로 비교해, 실패 시 jest가 JSX diff를 보여주게 한다.

## 4. 핵심 함수

### `createLogAssertion(consoleMethod, matcherName, clearObservedErrors)`

`assertConsoleErrorDev` 등 세 단언 헬퍼는 전부 이 팩토리로 만들어진다. `ReactInternalTestUtils.js`에서:

```js
// packages/internal-test-utils/ReactInternalTestUtils.js
export const assertConsoleLogDev = createLogAssertion('log', 'assertConsoleLogDev', clearLogs);
export const assertConsoleWarnDev = createLogAssertion('warn', 'assertConsoleWarnDev', clearWarnings);
export const assertConsoleErrorDev = createLogAssertion('error', 'assertConsoleErrorDev', clearErrors);
```

반환된 단언 함수는 `if (__DEV__)`로 통째로 감싸여 있다. 프로덕션 빌드 테스트에서는 경고가 제거되므로 단언이 **no-op**이 된다 — 같은 테스트 코드를 dev/prod 양쪽에서 돌리기 위함이다.

단언 함수가 하는 검사를 정리하면:

1. **인자 형태 검증**: `expectedMessages`가 배열이 아니거나, 두 번째 옵션 인자가 객체가 아니면 친절한 에러를 던진다("Did you forget to wrap the messages into an array?").
2. **정규화 후 1:1 순서 비교**: 모인 로그를 인덱스 순서대로 기대 메시지와 맞춘다. 더 많으면 `unexpectedLogs`(예상 못 한 로그), 모자라면 `missingExpectedLogs`(안 나온 기대 로그)로 모아 각각 실패시킨다.
3. **`%s` 개수 검증**: format 문자열의 `%s|%c|%o` 개수와 실제 args 개수가 다르면 실패한다. 새 경고를 만들 때 흔한 실수를 잡는다.

```js
// packages/internal-test-utils/consoleMock.js — %s 개수 체크
let argIndex = 0;
String(format).replace(/%s|%c|%o/g, () => argIndex++);
if (argIndex !== args.length) {
  if (format.includes('%c%s')) {
    // 배지(badge) 출력은 의도적으로 포맷이 어긋날 수 있어 예외
  } else {
    logsMismatchingFormat.push({format, args, expectedArgCount: argIndex});
  }
}
```

4. **중복 컴포넌트 스택 검사**: 마지막 두 인자가 모두 컴포넌트 스택처럼 보이면(`logsWithExtraComponentStack`) 실패한다. 스택이 두 번 붙는 옛 버그를 방지한다.

### 메시지 정규화 — `normalizeCodeLocInfo` / `\n    in <stack>`

테스트가 파일 경로·줄번호에 의존하면 깨지기 쉽다. 그래서 비교 전에 스택의 위치 정보를 마스킹한다.

```js
// packages/internal-test-utils/consoleMock.js
return str.replace(/\n +(?:at|in) ([^(\[\n]+)[^\n]*/g, function (m, name) {
  name = name.trim();
  ...
  name = name.replace(/.*\/([^\/]+):\d+:\d+/, '**/$1:**:**');
  return '\n    in ' + name + ' (at **)';
});
```

`at Component (/path/file.js:123:45)`(V8 형식)든 `in Component (at file.js:123)`(React 형식)든 모두 `in Component (at **)`로 통일한다. 덕분에 기대 메시지에는 줄번호를 적지 않고 `\n    in Component (at **)`라고만 쓰면 된다.

자바스크립트 `Error` 스택을 기대할 때는 특별 플레이스홀더 `\n    in <stack>`를 쓴다. 단언 로직은 이 플레이스홀더가 **에러 스택 전용**임을 강제한다 — 실제 메시지가 `Error:`로 시작하는 진짜 스택이 아니면 "컴포넌트 스택에 `\n    in <stack>`를 잘못 썼다"는 오용 에러(`stackTracePlaceholderMisuses`)를 던진다. 반대로 에러 스택이 있는데 기대 메시지에 플레이스홀더가 없으면 `unexpectedIncludingErrorStack`로 잡는다. 즉 스택의 유무까지 단언 대상이다.

또 `expandEnvironmentPlaceholders`는 `[Server] Error:`처럼 적은 환경 배지를 실제 ANSI 이스케이프(`[0m[7m ...`)로 펼쳐, Flight(서버 컴포넌트) 환경 배지를 읽기 쉬운 문법으로 단언할 수 있게 한다.

### `assertConsoleLogsCleared()`

`afterEach`에 걸리는 안전망이자, `act`/매처 안에서도 호출되는 "로그 청결" 가드다.

```js
// packages/internal-test-utils/consoleMock.js
export function assertConsoleLogsCleared() {
  const logs = clearLogs();
  const warnings = clearWarnings();
  const errors = clearErrors();
  if (logs.length > 0 || errors.length > 0 || warnings.length > 0) {
    ...
    message += `\nYou must call one of the assertConsoleDev helpers between each act call.`;
    const error = Error(message);
    Error.captureStackTrace(error, assertConsoleLogsCleared);
    throw error;
  }
}
```

남은 로그가 있으면 종류별로 diff를 만들어 "어떤 메시지를 단언 없이 흘렸는지" 보여주고, "각 `act` 호출 사이에 `assertConsoleDev` 헬퍼를 호출하라"고 안내한다. `Error.captureStackTrace(error, assertConsoleLogsCleared)`로 스택에서 이 헬퍼 프레임을 잘라내, 테스트 작성자가 자기 코드 위치를 바로 보게 한다(코드 전반에서 반복되는 패턴이다).

### `captureAssertion(fn)` / `assertYieldsWereCleared(root)` (jest-react)

`unstable_toMatchRenderedOutput`은 내부에서 또 다른 jest 매처(`toEqual`)를 쓴다. 매처 안에서 매처를 호출하면 실패 스택이 엉키므로, `captureAssertion`이 이를 try/catch로 감싼다.

```js
// packages/jest-react/src/JestReact.js
function captureAssertion(fn) {
  try {
    fn();
  } catch (error) {
    return {pass: false, message: () => error.message};
  }
  return {pass: true};
}
```

`fn()`(= `expect(actualJSX).toEqual(expectedJSX)`)이 던진 에러를 잡아 jest 매처 규약인 `{pass, message}` 객체로 변환한다. 그러면 실패 메시지가 **테스트 파일의 원래 `expect` 위치**를 가리킨다.

`assertYieldsWereCleared`는 비교 전에 스케줄러 yield 로그(`Scheduler.unstable_clearLog()`)가 비었는지 확인하고, 비어 있지 않으면 "`assertLog(...)`를 먼저 부르라"고 실패시킨다. 그 다음 `assertConsoleLogsCleared()`까지 호출한다 — 렌더 결과 비교 전에 **yield 로그와 console 로그가 모두 소비됐음**을 보장하는 이중 가드다.

## 5. 설계 포인트 / 확장점

- **fail-closed(기본 실패) 설계**: 핵심은 `afterEach`의 `assertConsoleLogsCleared`다. 단언을 깜빡하면 통과가 아니라 **실패**가 기본값이다. console 검증을 "옵트인"이 아니라 "옵트아웃(소음 필터로만 제외)"으로 뒤집었다.
- **수집 배열은 전역에 둔다**: `loggedErrors = global.__loggedErrors = global.__loggedErrors || []`. 주석이 설명하듯, `jest.resetModules` 후 모듈이 다시 평가돼도 배열 참조가 바뀌지 않게 하기 위함이다. 패치된 `console`과 단언 헬퍼가 같은 배열을 보도록 보장한다.
- **`__DEV__` 게이트로 dev/prod 공용**: 단언 함수 전체가 `if (__DEV__)`다. 프로덕션 빌드 테스트에서는 자동 no-op이라 같은 테스트를 두 채널에서 돌릴 수 있다. `shouldIgnoreConsoleError`도 dev/prod 분기를 둔다.
- **owner stack 주입 위치**: 컴포넌트 스택을 React가 아니라 **테스트 하네스가 흉내 내어** 붙인다(`patchConsoleMethod` 내 `React.captureOwnerStack`). 그래서 React 17 등 `captureOwnerStack`이 없는 버전과의 호환을 위해 존재 여부를 먼저 확인한다.
- **두 곳에 중복된 `captureAssertion`/`assertYieldsWereCleared`**: 같은 로직이 `jest-react/src/JestReact.js`와 `scripts/jest/matchers/reactTestMatchers.js`에 모두 있다. 후자는 `react-noop`처럼 `getChildrenAsJSX`를 가진 렌더러를 우선 처리하고, 없을 때만 `JestReact`로 위임한다(reactTestMatchers.js의 분기). 매처가 `expect.extend`로 실제 등록되는 곳은 `scripts/jest/setupTests.js`다.
- **소음 필터의 확장 지점**: 새 마이그레이션 안내나 noisy 로그가 생기면 `shouldIgnoreConsoleError.js` / `shouldIgnoreConsoleWarn.js`에 패턴을 추가한다. 단언을 일일이 고치는 대신 여기서 일괄 제외한다.

## 6. 정리

이 챕터의 두 축은 **"모든 console 호출은 단언되거나 명시적으로 무시돼야 한다"**는 강제 장치(`consoleMock.js`)와, **렌더 결과를 JSX diff로 비교**하는 jest-react 매처(`JestReact.js`)다. `patchConsoleMethods`가 `console.error/warn`을 전역 배열 수집기로 바꾸고, `createLogAssertion`이 만든 `assertConsoleErrorDev`/`assertConsoleWarnDev`/`assertConsoleLogDev`가 정규화·`%s` 개수·스택 유무까지 검사하며 비교하고, `afterEach`의 `assertConsoleLogsCleared`가 남은 로그를 fail-closed로 잡는다. `toMatchRenderedOutput`은 비교 전 yield/console 로그 청결을 가드한 뒤 `captureAssertion`으로 깔끔한 실패 메시지를 만든다.

여기서 반복 등장한 **스케줄러 yield 로그**(`Scheduler.unstable_clearLog`)와 이를 다루는 `assertLog` / `waitForAll` / `waitFor` / `act` 같은 비동기 헬퍼는 `ReactInternalTestUtils.js`의 또 다른 절반이다. 이는 별도 챕터에서 다룬다.

- 모듈 표지: [`./README.md`](./README.md)
- `act`·`waitForAll`·`assertLog` 등 스케줄러 yield 기반 헬퍼: 같은 모듈의 다른 챕터 참고
- 스케줄러 mock과 yield 로그의 동작 원리: [`../scheduler/README.md`](../scheduler/README.md)
