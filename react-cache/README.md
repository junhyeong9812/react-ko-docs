# react-cache — 실험적/레거시 Suspense 데이터 캐시

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-cache@2.0.0-alpha.0` (private, alpha)

## 한 줄 정의

`react-cache`는 **비동기 `fetch`의 결과를 "렌더 안에서 동기적으로 읽는 것처럼" 쓰게 해 주는 작은 Suspense 연동 캐시**다. 값이 아직 없으면 `read()`가 Promise를 throw해서 가장 가까운 `<Suspense>` 경계가 fallback을 보여 주고, 한 번 가져온 값은 LRU(Least Recently Used) 정책으로 메모리에 캐싱한다.

`package.json`의 description이 성격을 그대로 요약한다.

```json
"description": "A basic cache for React applications",
```

> **위상부터 짚는다 — 이 패키지는 레거시다.** 핵심 파일 이름 자체가 `ReactCacheOld.js`이고, 소스 주석도 *"we're going to retire this package anyway"*라고 못 박는다(`ReactCacheOld.js` 53행). 공개 API는 전부 `unstable_` 접두사가 붙어 있고 버전은 `2.0.0-alpha.0`이다. 오늘날 같은 일은 React 빌트인 `cache()`(React Server Components)와 `use(promise)` 훅이 한다. 따라서 이 모듈은 "지금 쓰라"가 아니라 **"Suspense-for-data의 원형(原型)이 어떻게 생겼나"를 읽는 자료**다.

## 이 모듈이 푸는 문제

데이터를 비동기로 가져오는 컴포넌트는 근본적인 모순을 안고 있다. `fetch`는 Promise를 돌려주는데, 컴포넌트의 `render`는 동기 함수다. 렌더가 도는 그 순간에는 데이터가 아직 없을 수 있다. 전통적으로는 이 빈 시간을 `useEffect` + `useState`로 메우고 로딩 플래그를 직접 들고 다니며 분기했다.

`react-cache`는 이 문제를 세 가지 메커니즘으로 푼다.

- **자원(resource) 추상화** — `unstable_createResource(fetch)`로 자원을 만들면, `resource.read(input)`이 마치 동기 함수처럼 값을 돌려준다. 단, 아직 로딩 중이면 값 대신 **Promise(thenable)를 throw**한다.
- **3-상태 Result로 thenable 추적** — fetch 결과를 Pending(0) → Resolved(1) | Rejected(2) 세 상태로 추적한다. `status` 하나가 "던질 것인가, 값을 줄 것인가, 에러를 던질 것인가"를 결정한다.
- **read 경로를 막지 않는 LRU 축출** — 캐시가 무한정 커지면 메모리 누수다. 그래서 기본 500개를 넘으면 가장 오래된 항목부터 버리되, 그 축출을 scheduler의 `IdlePriority`로 **한가할 때 비동기로 미룬다**.

여기에 더해, 렌더 단계 밖에서의 오용을 막는 가드(`SharedInternals.H`)를 둔다 — 이벤트 핸들러나 라이프사이클에서 `read`/`preload`를 부르면 곧바로 에러를 던진다.

## 의존 관계

```
   ┌──────────────────────────────────────────────────────────┐
   사용처 │  앱 코드 (실험적) — resource.read(input)            │
        │    던져진 Promise는 가장 가까운 <Suspense>가 잡는다  │
        └───────────────────────────┬──────────────────────────┘
                                     │ unstable_createResource / read / preload
                          ┌──────────▼──────────┐
                          │     react-cache      │
                          │  (이 패키지)          │
                          │  ReactCacheOld.js     │
                          │  └─ LRU.js            │
                          └─────┬───────────┬─────┘
                                │           │
                  read 가드 ▼            ▼ 축출 예약
            ┌────────────────────┐   ┌────────────────────┐
            │       react         │   │     scheduler       │
            │  __CLIENT_INTERNALS │   │  unstable_schedule  │
            │  _DO_NOT_USE...(H)  │   │  Callback /         │
            │  Hooks dispatcher   │   │  IdlePriority       │
            └────────────────────┘   └────────────────────┘
```

- **이 패키지에 의존하는 모듈**: 없다(React 코어 내부에서 쓰지 않는다). 앱 코드가 직접 `unstable_createResource`를 호출하는 실험적 패키지였다. `peerDependencies`는 `react ^17.0.0`.
- **react-cache가 의존하는 것**: 단 둘이다. ① `react` — `React.__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE`의 Hooks dispatcher(`H`)를 읽어 "render 밖 호출"을 막는다. ② `scheduler` — `LRU.js`가 `unstable_scheduleCallback`과 `unstable_IdlePriority`만 가져와 축출을 한가할 때로 미룬다. `LRU.js`는 React에 의존하지 않는 순수 자료구조 모듈이다.
- **공개 API**: `unstable_createResource(fetch, hashInput?)`, `unstable_setGlobalCacheLimit(limit)`. 모두 `unstable_` 접두사 — React 내부/실험 전용이라는 신호다.

## 하위 챕터

react-cache는 파일 두 개짜리 아주 작은 모듈이므로 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-createResource와-Suspense-읽기.md](01-createResource와-Suspense-읽기.md) — `unstable_createResource`가 돌려주는 `{ read, preload }`, fetch 결과를 Pending/Resolved/Rejected **3-상태 Result**로 추적하는 구조, `read`가 상태에 따라 throw/return하는 메커니즘, `entries` Map 캐시 레이아웃과 `SharedInternals.H` 렌더 가드. (`ReactCacheOld.js`)
2. [02-LRU-캐시-축출.md](02-LRU-캐시-축출.md) — `createLRU`의 **원형 이중 연결 리스트**(circular doubly-linked list), `access`/`add`의 head로 이동(move-to-front), 한도(기본 500) 초과 시 scheduler `IdlePriority`로 read 경로를 막지 않고 가장 오래된 항목부터 버리는 비동기 축출. (`LRU.js`)

## 전체 디렉토리 구조

```
packages/react-cache/
│
├── index.js                 ★ 진입점 — export * from './src/ReactCacheOld'
├── package.json             name: "react-cache", version 2.0.0-alpha.0 (private)
│
└── src/
    ├── ReactCacheOld.js      ★ 본체 — createResource / read / preload,
    │                            3-상태 Result, entries Map, 렌더 가드   [1장]
    ├── LRU.js                ★ 순수 LRU 자료구조 — 원형 이중 연결 리스트,
    │                            scheduler IdlePriority 축출              [2장]
    │
    └── __tests__/
        └── ReactCacheOld-test.internal.js   Suspense 읽기·캐시·축출 테스트
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 이 패키지에는 fork(`forks/`·`*.www.js`·`*.native-fb.js`)가 없다 — 환경 분기 없이 단일 구현이며, 환경 의존성은 전부 `scheduler`와 `react` 내부로 위임한다.
