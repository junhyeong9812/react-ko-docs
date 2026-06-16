# test-utils — React 코어 내부 테스트 인프라

> React 19.3.0 (main 브랜치) 기준 · 소스: `packages/internal-test-utils`, `packages/jest-react`, `packages/dom-event-testing-library`, `packages/react-suspense-test-utils`

## 한 줄 정의

`test-utils`는 **React 자신을 테스트하기 위한 내부 전용 도구 모음**이다. 비동기 렌더를 결정적으로 흘려보내는 `act`/`waitFor` 헬퍼, 모든 `console.error/warn`을 가로채 "전부 단언했는가"를 강제하는 mock, 렌더 결과를 JSX로 비교하는 jest 매처, 브라우저 제스처와 Suspense throw-a-promise 프로토콜을 흉내 내는 작은 라이브러리까지를 한데 묶는다.

핵심은 이 도구들이 **앱 개발자용이 아니라 React 코어 테스트 스위트 전용**이라는 점이다. `internalAct.js`의 상단 주석이 성격을 그대로 못박는다.

```js
// This version of `act` is only used by our tests. Unlike the public version
// of `act`, it's designed to work identically in both production and
// development.
```

`react-dom/test-utils`나 `@testing-library/react` 같은 **공개** 테스트 도구와 혼동하면 안 된다. 여기 있는 것들은 `internal-test-utils`처럼 `"private": true`로 npm에 배포되지 않거나(`jest-react`만 별도 배포), React 저장소 내부 `scripts/jest/`에 의해서만 로드된다.

## 이 모듈이 푸는 문제

React 코어 테스트는 일반 앱 테스트보다 까다로운 세 가지 요구를 동시에 가진다.

- **비동기 렌더의 결정성**: 렌더·커밋은 스케줄러 콜백이 "나중에" 실행될 때 일어나고, 시간 분할(time slicing)로 잘게 쪼개진다. 테스트가 결과를 보려면 그 사이 작업을 끝까지 또는 정확히 N개의 yield까지 흘려보내야 한다. → `act`/`waitFor`/`waitForAll`이 mock 스케줄러(`scheduler/unstable_mock`)의 flush를 감싸 해결한다.
- **개발 모드 경고의 계약화**: `__DEV__` 경고 문구는 React의 공개 계약이다. "어떤 경고를, 몇 번, 정확히 어떤 문구로" 찍는지를 문자열 단위로 고정해야 하고, 경고를 **깜빡 잊고 단언하지 않으면 테스트가 실패**해야 한다. → `consoleMock.js`가 모든 `console.*`를 전역 배열에 모으고, `afterEach`에 가드를 건다.
- **런타임/브라우저 규약의 충실한 모사**: 제스처 인식기나 Suspense 캐시는 브라우저·런타임의 미묘한 동작 규약에 의존한다. 매 테스트에서 손으로 재현하면 틀리기 쉽다. → `dom-event-testing-library`가 고수준 제스처를 저수준 DOM 이벤트 시퀀스로, `react-suspense-test-utils`가 throw-a-promise 프로토콜을 순수 함수 호출로 풀어 준다.

즉 이 모듈은 **"React의 비동기·경고·환경 규약을 테스트에서 결정적으로 통제"**하는 한 가지 책임에 집중한다.

## 의존 관계

이 도구들은 jest 설정(`scripts/jest/setupTests.js`)에 의해 모든 코어 테스트에 자동으로 주입된다. 테스트 코드는 대부분 이 사실을 의식하지 않고 전역 매처와 헬퍼만 쓴다.

```
   React 코어 테스트들 (packages/**/__tests__/*-test.js)
   ───────────────────────────────────────────────────────────
        │ act() / waitForAll() / assertLog() / assertConsoleErrorDev()
        │ expect(ReactNoop).toMatchRenderedOutput(<App/>)
        ▼
   ┌───────────────────────────────────────────────────────────┐
   │ scripts/jest/setupTests.js          (전역 부트스트랩)        │
   │   patchConsoleMethods({includeLog})  ← console 가로채기 설치 │
   │   afterEach(assertConsoleLogsCleared) ← "전부 단언했나" 가드 │
   │ scripts/jest/matchers/reactTestMatchers.js                  │
   │   jest-react 매처를 expect()에 등록                          │
   └───────────────┬───────────────────────────────────────────┘
                   │ require / import
   ┌───────────────┼───────────────────────────────────────────┐
   ▼               ▼                ▼                ▼
 internal-      jest-react     dom-event-        react-suspense-
 test-utils                    testing-library   test-utils
   │               │                │                │
   ▼               ▼                ▼                ▼
 scheduler/      react-test-     (브라우저 DOM     react-reconciler
 unstable_mock   renderer ·      이벤트 mock,      ReactSharedInternals
 react ·         ReactNoop       외부 의존 0)      (.A 디스패처 교체)
 react-dom
```

- **이 모듈을 쓰는 쪽**: `react`, `react-dom`, `react-reconciler`, `ReactNoop` 등 거의 모든 패키지의 `__tests__`. 직접 import가 아니라 jest 전역 설정을 통해 주입된다.
- **이 모듈이 의존하는 것**: `internal-test-utils`는 `scheduler/unstable_mock`(가상 시간·수동 flush)과 React 본체에 의존한다. `jest-react`는 `react-test-renderer`에, `react-suspense-test-utils`는 `react-reconciler`의 `ReactSharedInternals.A`(async 디스패처 슬롯)를 교체하는 방식에 의존한다. `dom-event-testing-library`는 외부 런타임 의존성이 없는 순수 mock이다.
- **배포 경계**: `jest-react`(`0.17.0`)만 npm에 배포되는 공개 패키지다. 나머지 셋은 `"private": true` 또는 저장소 내부 전용이다.

## 하위 챕터

읽는 순서는 번호 순을 추천한다.

1. [01-act와-스케줄러-mock-기반-검증.md](01-act와-스케줄러-mock-기반-검증.md) — `internalAct.js`의 `act`/`serverAct`와 `ReactInternalTestUtils.js`의 `waitFor`/`waitForAll`/`waitForThrow`/`assertLog`가 mock 스케줄러를 어떻게 흘려보내며, "끝까지" vs "정확히 N yield까지" 두 모드가 어떻게 갈리는지.
2. [02-console-단언과-jest-react-매처.md](02-console-단언과-jest-react-매처.md) — `consoleMock.js`의 `patchConsoleMethods`/`createLogAssertion`/`assertConsoleLogsCleared`가 경고를 1급 검증 대상으로 강제하는 구조와, `jest-react`의 `toMatchRenderedOutput` 매처 및 yield 로그 비움 가드.
3. [03-이벤트-시뮬레이션과-suspense-rsc-헬퍼.md](03-이벤트-시뮬레이션과-suspense-rsc-헬퍼.md) — `dom-event-testing-library`가 고수준 제스처를 저수준 native 이벤트 시퀀스로 펼치는 방식과, `react-suspense-test-utils`의 `waitForSuspense`가 Fiber 없이 throw-a-promise 프로토콜을 돌리는 미니 러너.

## 전체 디렉토리 구조

```
packages/
│
├── internal-test-utils/            ★ 코어 테스트 인프라 본체 (private)
│   ├── index.js                       → ReactInternalTestUtils 재노출
│   ├── ReactInternalTestUtils.js   ★ waitFor/waitForAll/waitForThrow/
│   │                                  assertLog/assertConsole*Dev/
│   │                                  simulateEventDispatch 공개 표면
│   ├── internalAct.js              ★ act / serverAct (prod·dev 동일 동작)
│   ├── consoleMock.js              ★ console 가로채기 + 단언 가드 (19KB)
│   ├── shouldIgnoreConsoleError.js    소음 필터 (무시할 에러 패턴)
│   ├── shouldIgnoreConsoleWarn.js     소음 필터 (무시할 경고 패턴)
│   ├── simulateBrowserEventDispatch.js  실 DOM 이벤트 디스패치 시뮬레이션
│   ├── debugInfo.js                   getDebugInfo (RSC 디버그 정보 정규화)
│   ├── enqueueTask.js                 매크로태스크 큐잉 헬퍼
│   ├── ReactJSDOM.js / ReactJSDOMUtils.js  jsdom 래퍼
│   ├── package.json                   "private": true, name: internal-test-utils
│   └── __tests__/                     이 인프라 자체의 테스트 (84KB)
│
├── jest-react/                     ★ 렌더 결과 JSX 비교 매처 (npm 배포)
│   ├── index.js                       → src/JestReact 재노출
│   ├── npm/index.js                   배포용 진입점
│   ├── src/JestReact.js            ★ toMatchRenderedOutput 등 매처
│   └── package.json                   version 0.17.0, MIT, react^19 peer
│
├── dom-event-testing-library/      ★ 제스처 → DOM 이벤트 시퀀스 (private)
│   ├── index.js                       createEventTarget (고수준 진입점)
│   ├── domEventSequences.js        ★ 제스처 1개 → 저수준 이벤트 N개로 펼침
│   ├── domEvents.js                   개별 native 이벤트 객체 mock
│   ├── touchStore.js                  활성 터치 추적 상태기계 (멀티터치)
│   ├── domEnvironment.js              PointerEvent 지원/platform 토글
│   ├── testHelpers.js                 describeWithPointerEvent matrix 러너
│   ├── constants.js                   buttonType/buttonsType 비트마스크
│   └── __tests__/                     스냅샷 테스트
│
└── react-suspense-test-utils/      ★ throw-a-promise 미니 러너 (private)
    ├── index.js                       → src/ReactSuspenseTestUtils 재노출
    ├── npm/index.js                   배포용 진입점
    ├── src/ReactSuspenseTestUtils.js  ★ waitForSuspense (디스패처 교체+재시도)
    └── package.json

scripts/jest/                       (소비 측 — 자동 주입 지점)
├── setupTests.js                      patchConsoleMethods · afterEach 가드
└── matchers/reactTestMatchers.js      jest-react 매처를 expect()에 등록
```

★ 표시는 각 패키지에서 먼저 읽으면 좋은 핵심 파일이다.
