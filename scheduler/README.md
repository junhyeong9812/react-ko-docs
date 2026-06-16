# scheduler — 협력적 작업 스케줄러

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `scheduler@0.28.0`

## 한 줄 정의

`scheduler`는 **메인 스레드를 독점하지 않도록 콜백을 우선순위·만료 시각에 따라 쪼개서 실행하는 협력적(cooperative) 스케줄러**다. "지금 당장 할 일", "나중에 해도 되는 일"을 우선순위로 구분하고, 5ms 단위로 브라우저에 제어권을 양보(yield)하면서 작업을 조금씩 진행시킨다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "Cooperative scheduler for the browser environment.",
```

## 이 모듈이 푸는 문제

브라우저의 JavaScript는 단일 스레드다. 한 번 긴 작업이 메인 스레드를 잡으면, 그동안 클릭·입력·애니메이션·페인트가 전부 멈춘다. React가 큰 트리를 재조정(reconciliation)할 때 이 문제가 그대로 드러난다 — 렌더가 16ms를 넘기면 프레임이 끊긴다.

`scheduler`는 이 문제를 **"한 번에 다 하지 않는다"**는 방식으로 푼다.

- **우선순위(priority)**: 사용자 입력 응답 같은 급한 일과, 화면 밖 콘텐츠 준비 같은 느긋한 일을 다섯 단계로 나눈다. 급한 일에는 짧은 timeout을, 느긋한 일에는 긴 timeout을 준다.
- **만료 시각(expirationTime) 기반 정렬**: 모든 작업을 "언제까지는 끝나야 하는가"로 환산해 최소 힙(min heap)에 넣고, 가장 급한 것부터 꺼낸다.
- **시간 분할(time slicing)**: 작업을 실행하다 한 프레임 예산(기본 5ms)을 넘기면 멈추고 브라우저에 제어권을 넘긴다. 입력·페인트를 처리한 뒤 다음 메시지 이벤트에서 이어서 실행한다.
- **만료 시 강제 실행**: timeout을 넘긴 작업은 시간 분할을 무시하고 즉시 끝까지 실행해 굶주림(starvation)을 막는다.

즉 scheduler는 **"무엇을 먼저, 얼마나 오래 실행하고, 언제 양보할지"**만 책임지는 작은 엔진이다. 실제로 무슨 일을 하는지(렌더·커밋)는 콜백을 넘기는 호출자의 몫이다.

## 의존 관계

```
   ┌─────────────────────────────────────────────────────────┐
   사용처 │  react-reconciler (핵심 소비자)                   │
        │    src/Scheduler.js 가 unstable_* 를 얇게 재노출    │
        │    → react-dom / react-native-renderer / react-art │
        └───────────────────────────┬─────────────────────────┘
                                     │ scheduleCallback / shouldYield / now
                          ┌──────────▼──────────┐
                          │     scheduler        │
                          │  (이 패키지)          │
                          └──────────┬──────────┘
                                     │ 의존 (런타임 외부 의존성 없음)
        ┌────────────────────────────┼────────────────────────────┐
        ▼                            ▼                            ▼
  브라우저 호스트 API          빌드 시 주입               (없음)
  performance.now()           feature flag·             순수 JS,
  MessageChannel /            __DEV__ / __VARIANT__      외부 npm 의존성 0
  setImmediate / setTimeout
```

- **이 패키지에 의존하는 모듈**: `react-reconciler`가 핵심 소비자다. `packages/react-reconciler/src/Scheduler.js`에서 `Scheduler.unstable_scheduleCallback`·`unstable_shouldYield`·`unstable_now` 등을 간단한 이름(`scheduleCallback`·`shouldYield`·`now`)으로 다시 export하고, 그 위에 `react-dom`·`react-native-renderer` 등 모든 렌더러가 얹힌다.
- **scheduler가 의존하는 것**: 런타임 npm 의존성이 없다. 대신 호스트 환경의 `performance.now()`, 그리고 작업을 다음 매크로태스크로 넘기기 위한 `MessageChannel`/`setImmediate`/`setTimeout` 중 하나에 의존한다. 어느 것을 쓸지는 환경을 보고 런타임에 정한다(3장).
- **외부로 노출되는 API**: 모든 export 이름에 `unstable_` 접두사가 붙어 있다. 공개 안정 API가 아니라 React 내부 전용이라는 신호다.

## 하위 챕터

scheduler는 작은 모듈이므로 3개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-우선순위와-타이밍.md](01-우선순위와-타이밍.md) — 다섯 우선순위 레벨(`SchedulerPriorities.js`)과 각 레벨의 timeout, `startTime`/`expirationTime`/`sortIndex`가 계산되는 방식, 즉시 작업과 지연 작업(delay)의 구분.
2. [02-스케줄링-루프와-시간분할.md](02-스케줄링-루프와-시간분할.md) — `unstable_scheduleCallback`이 호출된 뒤 task 큐 등록 → `requestHostCallback` → `performWorkUntilDeadline` → `workLoop` → `shouldYieldToHost`로 이어지는 핵심 실행 흐름과 5ms 시간 분할, continuation·만료 처리.
3. [03-최소힙과-fork-구조.md](03-최소힙과-fork-구조.md) — `SchedulerMinHeap.js`의 두 큐(taskQueue/timerQueue) 자료구조, Native·Mock·PostTask fork가 각각 어떤 빌드에서 왜 쓰이는지, 그리고 환경별 feature flag.

## 전체 디렉토리 구조

```
packages/scheduler/
│
├── index.js                 ★ 기본 진입점 → forks/Scheduler  (브라우저 OSS)
├── index.native.js             → forks/SchedulerNative        (React Native)
├── unstable_mock.js            → forks/SchedulerMock          (테스트)
├── unstable_post_task.js       → forks/SchedulerPostTask      (실험적)
├── package.json             name: "scheduler", version 0.28.0
│
└── src/
    ├── SchedulerPriorities.js      ★ 우선순위 상수 (NoPriority..IdlePriority)  [1장]
    ├── SchedulerFeatureFlags.js    ★ OSS 기본 플래그 (frameYieldMs=5 등)       [3장]
    ├── SchedulerMinHeap.js         ★ push/pop/peek — 배열 기반 최소 힙        [3장]
    ├── SchedulerProfiling.js          Int32Array 이벤트 로그 (프로파일링)
    │
    ├── forks/
    │   ├── Scheduler.js            ★ 메인 구현 — 큐·workLoop·시간 분할       [2장]
    │   ├── SchedulerMock.js            가상 시간 기반 테스트용 구현
    │   ├── SchedulerNative.js          네이티브 C++ 스케줄러로 위임/폴백
    │   ├── SchedulerPostTask.js        브라우저 scheduler.postTask 기반
    │   │
    │   ├── SchedulerFeatureFlags.www.js          www 빌드 플래그 (frameYieldMs=10)
    │   ├── SchedulerFeatureFlags.www-dynamic.js  www 테스트용 __VARIANT__ 토글
    │   └── SchedulerFeatureFlags.native-fb.js     RN(메타 내부) 빌드 플래그
    │
    └── __tests__/                  Scheduler / Mock / PostTask / Profiling 테스트
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 **OSS 기본 fork인 `forks/Scheduler.js`**를 기준으로 설명하고, 나머지 fork는 3장에서 차이점만 짚는다.
