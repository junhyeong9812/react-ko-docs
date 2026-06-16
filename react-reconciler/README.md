# react-reconciler — Fiber 재조정 엔진

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-reconciler@0.34.0`

## 한 줄 정의

`react-reconciler`는 **"바뀐 UI 기술서(element)를 받아 무엇을 어떻게 바꿀지 계산하고, 그 결과를 호스트(DOM·Native·Test)에 반영하도록 지휘하는 엔진"**이다. 화면에 직접 픽셀을 찍지는 않는다 — Fiber 트리를 만들고(render), 변경점을 모아(commit), 우선순위(lane)에 따라 일을 쪼개며, Hooks·Suspense·Context 같은 상위 개념을 전부 이 엔진이 구현한다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "React package for creating custom renderers.",
```

즉 이 패키지의 공개 얼굴은 **"커스텀 렌더러를 만드는 도구"**다. 호스트별 동작을 host config로 주입받고, 그 위에서 도는 재조정 로직만을 책임진다.

## 이 모듈이 푸는 문제

React가 `setState` 한 번에 화면을 바꾸려면, 사실 네 가지 어려운 문제를 동시에 풀어야 한다.

- **상태를 어디에 보관하나** — JSX가 만든 element는 일회용·불변이다. 렌더 사이에 state·effect·DOM 참조를 살려 두려면 별도의 장수(long-lived)·가변 트리가 필요하다. → **Fiber 트리**([01장](01-fiber-자료구조와-작업태그.md)).
- **무엇을 먼저 하나** — 타이핑(급함)이 거대한 목록 렌더(느긋함)보다 먼저 처리돼야 하고, 같은 transition은 한 배치로 묶여야 한다. → **Lane 우선순위 모델**([02장](02-lane-우선순위-모델.md)).
- **어떻게 화면을 안 끊고 그리나** — 큰 트리 계산이 메인 스레드를 독점하면 프레임이 끊긴다. 계산(render)은 중단·재시작 가능하게, 반영(commit)은 끊김 없이 동기로. → **두 단계 작업 루프**([04장](04-작업루프-render와-commit-분리.md)).
- **어떻게 호스트와 분리하나** — 같은 재조정 엔진이 DOM·Native·테스트용 트리에서 모두 돌아야 한다. → **host config fork 경계**([03장](03-진입점과-루트-스케줄링.md)).

이 위에 함수 컴포넌트의 hook 상태([07장](07-hooks-구현.md))와 데이터 로딩 중 fallback 전환([08장](08-suspense-던지기-되감기-재시도.md))이 얹힌다. reconciler는 이 모든 것을 **하나의 일관된 트리 순회 + 플래그 수집 + 커밋** 구조로 통합한다.

## 의존 관계

reconciler는 위로는 렌더러에게 API를 노출하고, 아래로는 host config와 scheduler에 의존하는 **중간 층**이다.

```
 ┌──────────────────────────────────────────────────────────────────┐
 │  렌더러 (이 패키지를 factory로 호출하는 소비자)                    │
 │    react-dom · react-native-renderer · react-art ·               │
 │    react-test-renderer · react-noop-renderer                     │
 └───────────────┬──────────────────────────────────┬───────────────┘
                 │ createContainer / updateContainer │ host config 객체 주입
                 │ (ReactFiberReconciler API)        │ (createInstance, appendChild …)
                 ▼                                   ▼
 ┌──────────────────────────────────────────────────────────────────┐
 │                       react-reconciler                            │
 │   render(beginWork/completeWork) · commit · lanes · hooks ·       │
 │   suspense · context · throw/unwind                               │
 └───────┬───────────────────────────────────┬──────────────────────┘
         │ 의존                               │ host config 경계 (빌드 시 파일 교체)
         ▼                                   ▼
 ┌───────────────┐         ┌──────────────────────────────────────────┐
 │   scheduler   │         │  src/ReactFiberConfig.js (shim)           │
 │  (0.28.0)     │         │   └ forks/ReactFiberConfig.dom.js  → DOM  │
 │ scheduleCb /  │         │     forks/ReactFiberConfig.test.js → Test │
 │ shouldYield   │         │     forks/ReactFiberConfig.noop.js → Noop │
 └───────────────┘         │     forks/ReactFiberConfig.fabric.js → RN │
                           │     forks/ReactFiberConfig.custom.js (npm)│
                           └──────────────────────────────────────────┘
                 + peerDependency: react ^19.3.0
                   (ReactSharedInternals 로 dispatcher·element 공유)
```

- **이 패키지에 의존하는 모듈(소비자)**: 모든 렌더러다. `index.js`는 빌드 시 factory 함수(`$$$reconciler`)로 감싸지고, 렌더러는 host config 객체를 넘겨 reconciler API를 돌려받는다. OSS DOM 빌드에서는 `react-dom`이 소비자다.
- **reconciler가 의존하는 것**: ① `scheduler` — 작업을 우선순위 콜백으로 쪼개 실행(`src/Scheduler.js`가 얇게 재노출). ② `react` (peer) — `ReactSharedInternals`를 통해 hook dispatcher와 element 타입을 공유. ③ **host config** — 실제 노드 생성·삽입·텍스트 변경 등 호스트 작업.
- **host config 경계**: `src/ReactFiberConfig.js`는 일부러 `throw`만 하는 빈 shim이다. 빌드 시 Rollup/Jest/Flow가 이 모듈을 `forks/ReactFiberConfig.<host>.js`로 통째 교체한다. 런타임 `if` 분기가 아니라 **파일 교체 fork**라는 점이 핵심이다(3장).

## 하위 챕터

reconciler는 React에서 가장 큰 모듈이므로 8개 챕터로 나눈다. 추천 읽는 순서는 번호 순 — 자료구조(01) → 우선순위(02) → 진입·스케줄링(03) → 작업 루프(04) → render 하강(05) → complete·commit(06) → hooks(07) → suspense(08)다.

1. [01-fiber-자료구조와-작업태그.md](01-fiber-자료구조와-작업태그.md) — Fiber 노드의 자료구조, `WorkTag`(종류)·`Flags`(할 일 비트마스크)·`TypeOfMode`(렌더 모드), current ↔ workInProgress 더블 버퍼링과 `FiberRoot`. (`ReactFiber.js`, `ReactInternalTypes.js`, `ReactWorkTags.js`, `ReactFiberFlags.js`)
2. [02-lane-우선순위-모델.md](02-lane-우선순위-모델.md) — 31비트 정수로 표현한 업데이트 우선순위. lane 비트 배치, `getNextLanes`/`getHighestPriorityLanes`, entanglement·expiration, 브라우저 `EventPriority`와의 변환. (`ReactFiberLane.js`, `ReactEventPriorities.js`)
3. [03-진입점과-루트-스케줄링.md](03-진입점과-루트-스케줄링.md) — 렌더러가 reconciler에 일을 시키는 세 경계: 진입점(`createContainer`/`updateContainer`), 루트 스케줄링(`ensureRootIsScheduled` → 마이크로태스크), host config fork 경계. (`ReactFiberReconciler.js`, `ReactFiberRootScheduler.js`, `ReactFiberConcurrentUpdates.js`, `ReactFiberConfig.js`)
4. [04-작업루프-render와-commit-분리.md](04-작업루프-render와-commit-분리.md) — reconciler의 심장 `ReactFiberWorkLoop.js`. `scheduleUpdateOnFiber` → `performWorkOnRoot` → `workLoop` → `performUnitOfWork`의 render 단계와, 중단 불가능한 commit 단계로의 경계. (`ReactFiberWorkLoop.js`, `Scheduler.js`)
5. [05-beginwork-하강과-자식재조정.md](05-beginwork-하강과-자식재조정.md) — 트리 하강(`beginWork`): WorkTag별 렌더, 자식 재조정(`reconcileChildren` — key diff·Placement/Deletion), bailout 최적화, Context 변경 전파. (`ReactFiberBeginWork.js`, `ReactChildFiber.js`, `ReactFiberNewContext.js`)
6. [06-completework와-커밋단계.md](06-completework와-커밋단계.md) — 트리 상승(`completeWork`): 호스트 인스턴스 조립(`createInstance`·`appendAllChildren`), `bubbleProperties`로 effect 플래그 수집, 그리고 mutation·layout·passive 세 커밋 하위 단계. (`ReactFiberCompleteWork.js`, `ReactFiberCommitWork.js`, `ReactFiberCommitHostEffects.js`, `ReactFiberCommitEffects.js`)
7. [07-hooks-구현.md](07-hooks-구현.md) — Hooks의 실제 구현. fiber.memoizedState에 매달린 hook 연결 리스트, 호출 순서 = 신원, mount/update dispatcher 교체, `useState`/`useReducer` 큐와 eager 평가, effect 링 리스트. (`ReactFiberHooks.js`, `ReactHookEffectTags.js`)
8. [08-suspense-던지기-되감기-재시도.md](08-suspense-던지기-되감기-재시도.md) — Suspense·Error Boundary가 공유하는 throw 경로: 던지기 → 경계 찾기(`throwException`) → 되감기(`unwindWork`) → ping/retry. (`ReactFiberThenable.js`, `ReactFiberThrow.js`, `ReactFiberSuspenseContext.js`, `ReactFiberUnwindWork.js`)

## 전체 디렉토리 구조

`src/`에는 70개가 넘는 파일이 있으므로, 챕터에서 깊게 다루는 **핵심 파일(★)**과 기능별 묶음 위주로 표기한다. 본문은 모두 **OSS DOM 빌드**(`forks/ReactFiberConfig.dom.js`)를 기준으로 설명한다.

```
packages/react-reconciler/
│
├── index.js              ★ 진입점 — 빌드 시 factory($$$reconciler)로 래핑    [3장]
├── package.json             name: "react-reconciler", version 0.34.0
│                            deps: scheduler ^0.28.0 / peer: react ^19.3.0
├── constants.js · reflection.js   외부 공개 보조 진입점
│
└── src/
    │ ── 진입 · 스케줄링 ──────────────────────────────────────
    ├── ReactFiberReconciler.js     ★ createContainer/updateContainer (렌더러 API) [3장]
    ├── ReactFiberRootScheduler.js  ★ ensureRootIsScheduled · 마이크로태스크 정리   [3장]
    ├── ReactFiberConcurrentUpdates.js  동시성 업데이트 임시 큐                     [3장]
    ├── ReactFiberWorkLoop.js       ★ 작업 루프 — render/commit 지휘 (5,600줄+)    [4장]
    ├── Scheduler.js                   scheduler 패키지 얇은 재노출
    │
    │ ── 자료구조 · 우선순위 ──────────────────────────────────
    ├── ReactFiber.js               ★ Fiber 노드 생성·복제                          [1장]
    ├── ReactFiberRoot.js              FiberRoot 생성                               [1장]
    ├── ReactInternalTypes.js       ★ Fiber/FiberRoot 타입 정의                     [1장]
    ├── ReactWorkTags.js            ★ WorkTag 상수 (FunctionComponent 등 28종)      [1장]
    ├── ReactFiberFlags.js          ★ Placement·Update·Deletion … effect 플래그      [1장]
    ├── ReactTypeOfMode.js             ConcurrentMode·StrictMode … 모드 비트         [1장]
    ├── ReactFiberLane.js           ★ Lane 비트마스크·선택·entanglement·만료        [2장]
    ├── ReactEventPriorities.js     ★ EventPriority ↔ Lane 변환                     [2장]
    │
    │ ── render 단계 (하강 → 상승) ────────────────────────────
    ├── ReactFiberBeginWork.js      ★ beginWork — WorkTag별 하강 (153KB)            [5장]
    ├── ReactChildFiber.js          ★ reconcileChildren — key diff                 [5장]
    ├── ReactFiberNewContext.js     ★ Context 값 전파/소비                          [5장]
    ├── ReactFiberCompleteWork.js   ★ completeWork — 인스턴스 조립·플래그 수집      [6장]
    ├── ReactFiberClassComponent.js    class 컴포넌트 lifecycle·updater
    ├── ReactFiberClassUpdateQueue.js  setState 업데이트 큐
    │
    │ ── commit 단계 ──────────────────────────────────────────
    ├── ReactFiberCommitWork.js     ★ 커밋 순회 — 세 하위 단계 (182KB)             [6장]
    ├── ReactFiberCommitHostEffects.js ★ DOM 삽입·삭제·속성 변경                    [6장]
    ├── ReactFiberCommitEffects.js  ★ effect·ref·lifecycle 호출                     [6장]
    ├── ReactFiberCommitViewTransitions.js  View Transitions 커밋
    │
    │ ── hooks ────────────────────────────────────────────────
    ├── ReactFiberHooks.js          ★ 모든 hook 구현·dispatcher (174KB)            [7장]
    ├── ReactHookEffectTags.js      ★ effect 태그 (Passive·Layout 등)              [7장]
    │
    │ ── suspense · throw ─────────────────────────────────────
    ├── ReactFiberThenable.js       ★ 던질 thenable 추적·재사용                     [8장]
    ├── ReactFiberThrow.js          ★ throwException — 경계 찾기                    [8장]
    ├── ReactFiberSuspenseContext.js ★ Suspense 경계 스택                           [8장]
    ├── ReactFiberUnwindWork.js     ★ 작업 스택 되감기                              [8장]
    ├── ReactFiberSuspenseComponent.js · ReactFiberOffscreenComponent.js
    ├── ReactCapturedValue.js · ReactFiberErrorLogger.js
    │
    │ ── 그 외 (보조 · 챕터 깊이 다루지 않음) ─────────────────
    ├── ReactFiberTransition.js · ReactFiberAsyncAction.js   transition/Action
    ├── ReactFiberHydrationContext.js · ReactFiberHydrationDiffs.js  하이드레이션
    ├── ReactFiberDevToolsHook.js · ReactFiberPerformanceTrack.js    DevTools·프로파일
    ├── ReactFiberStack.js · ReactFiberHostContext.js · ReactFiberCacheComponent.js
    ├── ReactFiberGestureScheduler.js · ReactFiberApplyGesture.js    제스처(실험)
    ├── (… 외 다수 보조 모듈)
    │
    ├── forks/
    │   ├── ReactFiberConfig.dom.js     ★ OSS DOM 빌드 host config (본문 기준)
    │   ├── ReactFiberConfig.test.js       react-test-renderer
    │   ├── ReactFiberConfig.noop.js       react-noop-renderer (reconciler 테스트)
    │   ├── ReactFiberConfig.fabric.js     React Native (Fabric)
    │   ├── ReactFiberConfig.art.js · .markup.js
    │   └── ReactFiberConfig.custom.js     npm 패키지용 제네릭 shim
    │
    └── __tests__/                      reconciler 동작 테스트
```

`src/ReactFiberConfig.js`(루트)는 `throw`만 하는 shim이고, 위 `forks/ReactFiberConfig.<host>.js` 중 하나가 빌드 시 그 자리를 대체한다. 각 ★ 파일이 해당 챕터에서 코드로 깊게 추적하는 대상이다.
