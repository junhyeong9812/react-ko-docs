# 05. 동시성과 서버 경계 API — startTransition · act · cache

> React 19.3.0 (main 브랜치) 기준 · `packages/react/src/`

## 무엇을 / 왜

`react` 패키지의 대부분 API(`createElement`, `useState`, `Context` 등)는 **선언만 하고 동작은 reconciler에게 맡긴다.** 그런데 이 챕터가 다루는 세 API — `startTransition` · `act` · `cache` — 는 성격이 다르다. 이들은 reconciler·서버 런타임과 **공유 슬롯(shared slot)을 직접 조작**해서, "지금부터 일어나는 일은 이런 맥락이다"를 런타임에 통지한다.

그 공유 슬롯이 `shared/ReactSharedInternals`다(4장에서 본 `H`·`A`·`T`·`S`·`G` 필드). `react` 패키지와 reconciler·서버는 서로를 직접 import하지 않는다 — 대신 이 단일 객체의 필드를 통해 느슨하게 연결된다. 세 API의 본질은 다음과 같다.

- **`startTransition(scope)`**: `ReactSharedInternals.T`에 Transition 객체를 꽂고 `scope()`를 실행한 뒤, `ReactSharedInternals.S` 콜백으로 reconciler에 "transition이 끝났다"를 알린다. 중첩·async action·view transition type 처리가 여기 모여 있다.
- **`act(callback)`**: dev 전용으로 `ReactSharedInternals.actQueue`를 만들어, reconciler가 작업을 플랫폼 스케줄러 대신 이 큐에 쌓게 한다. 테스트가 작업을 결정론적으로 플러시할 수 있게 된다.
- **`cache(fn)`**: client 빌드에서는 noop, server(React Server Components) 빌드에서는 `ReactSharedInternals.A`(AsyncDispatcher)를 통해 per-request 캐싱을 한다. 같은 이름이 빌드별로 다른 파일로 fork된다.

세 API 모두 "공유 슬롯을 세팅 → 콜백 실행 → 정리"라는 같은 골격을 공유한다. 이 챕터는 그 골격을 따라간다.

## 핵심 모듈 / 공유 슬롯

먼저 무대가 되는 `ReactSharedInternals`의 필드를 정리한다. 정의는 `packages/react/src/ReactSharedInternalsClient.js`에 있다.

```
ReactSharedInternals  (shared/ReactSharedInternals → client/server fork)
┌────────────────────────────────────────────────────────────────────┐
│  H : null | Dispatcher          현재 Hooks dispatcher        (4장)    │
│  A : null | AsyncDispatcher     현재 Cache dispatcher    ← cache 가 봄 │
│  T : null | Transition          현재 transition 맥락  ← startTransition│
│  S : null | onStartTransition…  transition 완료 콜백  (reconciler 주입)│
│  G : null | onStartGesture…     gesture transition 완료 콜백          │
│                                                                      │
│  ─ DEV 전용 ─                                                         │
│  actQueue          : null | Array<RendererTask>   ← act 가 만듦       │
│  asyncTransitions  : number     실행 중 async transition 수 (경고용)   │
│  isBatchingLegacy / didScheduleLegacyUpdate       legacy act 재현용   │
│  didUsePromise     : boolean    이번 배치에서 use() 호출 여부          │
│  thrownErrors      : Array<mixed>  act 안에서 잡힌 에러 모음          │
└────────────────────────────────────────────────────────────────────┘
```

이 챕터의 세 주인공이 손대는 필드를 색칠하면 이렇다.

```
        ┌──────────────────────┐         set T / read S,G
        │  startTransition()    │ ───────────────────────────▶  T, S, G
        │  ReactStartTransition │
        └──────────────────────┘

        ┌──────────────────────┐         create / flush
        │  act()  (DEV only)    │ ───────────────────────────▶  actQueue,
        │  ReactAct             │                                thrownErrors
        └──────────────────────┘

        ┌──────────────────────┐         read A.getCacheForType
        │  cache()  (server)    │ ───────────────────────────▶  A
        │  ReactCacheImpl       │
        └──────────────────────┘
```

세 API가 슬롯을 **세팅**하면, 그 값을 **소비**하는 쪽은 다른 패키지다 — `S`/`G`는 `react-reconciler`가 주입하고, `actQueue`는 reconciler가 작업을 밀어 넣으며, `A`(AsyncDispatcher)는 `react-server`(Flight/Fizz)가 채운다. `react` 패키지는 슬롯을 통해 통지할 뿐, 실제 일은 슬롯 너머에서 일어난다.

## 동작 흐름 1 — startTransition

`packages/react/src/ReactStartTransition.js`의 `startTransition`은 "이 스코프 안에서 일어나는 state 갱신은 긴급하지 않은 전환(transition)으로 처리하라"고 표시한다. 전체 흐름은 **세팅 → 실행 → 통지 → 복원**의 4단계다.

```
 startTransition(scope, options)
      │
      │ ① 이전 맥락 백업 + 새 맥락 생성
      │    prevTransition = ReactSharedInternals.T
      │    currentTransition = {}   (types/gesture/name… 플래그별 채움)
      │    ReactSharedInternals.T = currentTransition
      ▼
 ② scope() 실행  ─────────▶  이 안의 setState 들이 T 맥락을 본다
      │                       (reconciler 가 T≠null 이면 transition lane 사용)
      │    returnValue = scope()
      ▼
 ③ 완료 통지:  onFinish = ReactSharedInternals.S
      │    if (onFinish !== null) onFinish(currentTransition, returnValue)
      │         └─▶ reconciler: markTransitionStarted, async면 entangle…
      │
      │    returnValue 가 thenable 이면 (async action):
      │      DEV: asyncTransitions++  / then(release, release)
      │      then(noop, reportGlobalError)   ← 에러는 전역 보고
      ▼
 ④ finally: 맥락 복원
      │    중첩이면 inner 의 types 를 부모로 이관 (entangle)
      │    ReactSharedInternals.T = prevTransition
      ▼
    종료
```

### 핵심 라인 — 슬롯 세팅과 복원

```js
export function startTransition(
  scope: () => void,
  options?: StartTransitionOptions,
): void {
  const prevTransition = ReactSharedInternals.T;
  const currentTransition: Transition = {} as any;
  ...
  ReactSharedInternals.T = currentTransition;

  try {
    const returnValue = scope();
    const onStartTransitionFinish = ReactSharedInternals.S;
    if (onStartTransitionFinish !== null) {
      onStartTransitionFinish(currentTransition, returnValue);
    }
    ...
  } catch (error) {
    reportGlobalError(error);
  } finally {
    ...
    ReactSharedInternals.T = prevTransition;
  }
}
```

위 코드의 골격이 곧 "공유 슬롯을 직접 조작하는 상위 API"의 전형이다.

- **백업 → 세팅 → finally 복원**: `prevTransition`을 잡아두고 `T`를 새 맥락으로 바꾼 뒤, `finally`에서 반드시 `prevTransition`으로 되돌린다. 이 try/finally 짝 덕분에 `scope()`가 던져도 슬롯이 오염된 채 남지 않는다. 중첩 호출이 깔끔하게 복원되는 것도 이 스택형 백업·복원 덕분이다.
- **`ReactSharedInternals.S`로 통지**: `S`는 `react` 패키지가 채우는 값이 아니다. `react-reconciler/src/ReactFiberTransition.js`가 마운트 시점에 주입한다.

```js
// packages/react-reconciler/src/ReactFiberTransition.js
const prevOnStartTransitionFinish = ReactSharedInternals.S;
ReactSharedInternals.S = function onStartTransitionFinishForReconciler(
  transition: Transition,
  returnValue: mixed,
) {
  markTransitionStarted();
  if (
    typeof returnValue === 'object' &&
    returnValue !== null &&
    typeof returnValue.then === 'function'
  ) {
    ...
    entangleAsyncAction(transition, thenable);
  }
  ...
};
```

reconciler는 `S`를 set하기 전 기존 값(`prevOnStartTransitionFinish`)을 보관했다가 자기 콜백 끝에서 다시 호출한다 — 여러 reconciler가 한 페이지에 공존할 수 있으므로 **콜백을 체인**으로 잇는다. `startTransition` 입장에서 보면, 자기는 `S`가 무엇을 하는지 모른 채 그저 "끝났다"를 통지할 뿐이고, 실제 transition lane 표시·async action entangle은 reconciler 몫이다. 이것이 `react`와 `react-reconciler`를 분리하는 경계다.

### async transition — 반환값이 Promise일 때

`scope()`가 async 함수면 `returnValue`는 thenable이다. `startTransition`은 두 가지를 한다.

```js
if (
  typeof returnValue === 'object' &&
  returnValue !== null &&
  typeof returnValue.then === 'function'
) {
  if (__DEV__) {
    ReactSharedInternals.asyncTransitions++;
    returnValue.then(releaseAsyncTransition, releaseAsyncTransition);
  }
  returnValue.then(noop, reportGlobalError);
}
```

- DEV에서 `asyncTransitions` 카운터를 올렸다가 promise가 settle되면 `releaseAsyncTransition`으로 내린다. 이 카운터는 뒤에서 `addTransitionType`이 "지금 async transition 안인가"를 판단하는 데 쓰인다("async gap" 처리).
- `returnValue.then(noop, reportGlobalError)`로 **action의 거부(rejection)를 전역 에러로 보고**한다. transition action에서 던진 에러가 조용히 삼켜지지 않도록 하는 안전장치다.

### view transition types — 중첩 시 부모로 이관

`enableViewTransition` 플래그가 켜지면 transition은 `types` 배열(`TransitionTypes = Array<string>`)을 가진다. 중첩 호출에서 inner transition은 부모의 set을 공유하고, `finally`에서 부모로 되돌려준다.

```js
} finally {
  warnAboutTransitionSubscriptions(prevTransition, currentTransition);
  if (prevTransition !== null && currentTransition.types !== null) {
    // inner 에서 새 types set 을 만들었다면 부모로 이관한다 (개념적으로 entangle)
    ...
    prevTransition.types = currentTransition.types;
  }
  ReactSharedInternals.T = prevTransition;
}
```

`types`를 채우는 공개 API가 `addTransitionType`이다(`packages/react/src/ReactTransitionType.js`). 이 함수는 현재 `T`의 `types` 배열에 문자열을 push하되, **`T`가 null이면(= async gap에 있으면) 암묵적으로 `startTransition`으로 자기를 감싼다.**

```js
export function addTransitionType(type: string): void {
  if (enableViewTransition) {
    const transition = ReactSharedInternals.T;
    if (transition !== null) {
      const transitionTypes = transition.types;
      if (transitionTypes === null) {
        transition.types = [type];
      } else if (transitionTypes.indexOf(type) === -1) {
        transitionTypes.push(type);
      }
    } else {
      // We're in the async gap. Simulate an implicit startTransition around it.
      ...
      startTransition(addTransitionType.bind(null, type));
    }
  }
}
```

"async gap"이란 `await` 이후처럼 동기 스코프를 빠져나와 `T`가 이미 복원돼 버린 시점이다. 이때 type을 추가하려면 새 transition을 열어 그 안에서 추가해야 하므로, `startTransition(addTransitionType.bind(null, type))`으로 자기 자신을 재귀 호출한다. view transition·gesture transition의 상세 동작은 reconciler 영역이므로 여기서는 "slot에 어떻게 쌓이는가"까지만 다룬다.

> `startGestureTransition`은 같은 파일에 있고 골격이 동일하다 — `T`를 세팅하고 `ReactSharedInternals.G` 콜백으로 통지하되, 반환값으로 **취소 함수**를 돌려준다는 점만 다르다(`G`가 null이면 `noop` 반환). gesture는 async를 허용하지 않으며(DEV에서 thenable 반환 시 경고), `enableGestureTransition` 플래그가 꺼져 있으면 export 자체가 막힌다.

## 동작 흐름 2 — act (테스트용 플러시)

`packages/react/src/ReactAct.js`의 `act`는 **dev 전용** 테스트 헬퍼다. 프로덕션 빌드에서는 첫 줄부터 막힌다.

```js
export function act<T>(callback: () => T | Thenable<T>): Thenable<T> {
  if (__DEV__) {
    ...
  } else {
    throw new Error('act(...) is not supported in production builds of React.');
  }
}
```

핵심 아이디어: 평소 reconciler는 작업을 `scheduler`(macrotask)로 비동기 실행한다. 하지만 테스트는 "갱신을 일으키고 → 결과를 즉시 단언"하고 싶다. `act`는 `ReactSharedInternals.actQueue`를 non-null로 만들어, **reconciler가 작업을 플랫폼 스케줄러 대신 이 배열에 push하도록 신호**한다. 그러면 `act`가 그 큐를 직접 플러시해 작업을 동기적으로(또는 제어된 비동기로) 끝낼 수 있다.

```
 act(callback)
      │ ① 스코프 진입
      │    actScopeDepth++             (act 는 중첩 가능)
      │    prevActQueue = ReactSharedInternals.actQueue
      │    queue = actQueue = (prevActQueue ?? [])   ← 최외곽이면 새 배열
      ▼
 ② result = callback()                ← 이 안의 갱신들이 queue 로 들어감
      │
      ├─ result 가 thenable? ──────────── yes ───────────────┐
      │                                                       │
      │ no (동기 콜백)                                         ▼
      ▼                                          ③b thenable.then 안에서:
 ③a 최외곽이면 flushActQueue(queue)                   popActScope
      │    queue 비었으면 actQueue = null                   최외곽이면 flushActQueue
      │    아직 남았으면(suspend) await 경고 예약            + queueMacrotask(
      ▼                                                       recursivelyFlushAsyncActWork)
 ④ thrownErrors 있으면 모아서 throw / 없으면 thenable 반환
```

### 큐 생성과 중첩 추적

```js
const prevActQueue = ReactSharedInternals.actQueue;
const prevActScopeDepth = actScopeDepth;
actScopeDepth++;
const queue = (ReactSharedInternals.actQueue =
  prevActQueue !== null ? prevActQueue : []);
```

`act`는 중첩될 수 있다(`act(() => act(() => ...))`). 그래서 진입할 때마다 `actScopeDepth`를 올리고, **이미 큐가 있으면 재사용하고 없을 때만 새 배열**을 만든다. 큐를 `null`로 되돌리는 것은 `prevActScopeDepth === 0`인 **최외곽 스코프**를 빠져나갈 때뿐이다. 이렇게 해서 안쪽 `act`가 끝나도 바깥 `act`가 여전히 작업을 모을 수 있다.

### flushActQueue — 큐 비우기와 suspend 처리

실제로 큐를 실행하는 곳은 `flushActQueue`다. `RendererTask`는 `boolean => RendererTask | null` 타입 — 작업을 실행하고 "더 할 일(continuation)"을 반환하거나, 끝났으면 `null`을 반환한다(2장 scheduler의 continuation과 같은 발상).

```js
function flushActQueue(queue: Array<RendererTask>) {
  if (__DEV__) {
    if (!isFlushing) {
      isFlushing = true;            // 재진입 방지
      let i = 0;
      try {
        for (; i < queue.length; i++) {
          let callback: RendererTask = queue[i];
          do {
            ReactSharedInternals.didUsePromise = false;
            const continuation = callback(false);
            if (continuation !== null) {
              if (ReactSharedInternals.didUsePromise) {
                // 컴포넌트가 suspend 했다. 메인 스레드에 양보한다.
                queue[i] = callback;
                queue.splice(0, i);
                return;
              }
              callback = continuation;
            } else {
              break;
            }
          } while (true);
        }
        queue.length = 0;           // 큐 전체를 비웠다
      } catch (error) {
        queue.splice(0, i + 1);     // 던지면 나머지는 큐에 남긴다
        ReactSharedInternals.thrownErrors.push(error);
      } finally {
        isFlushing = false;
      }
    }
  }
}
```

- **continuation 루프**: 한 작업이 continuation을 반환하면 같은 자리에서 계속 호출한다. 단, 그사이 **`didUsePromise`가 true면**(컴포넌트가 `use()`로 suspend) 메인 스레드에 양보한다 — 이미 처리한 작업은 `queue.splice(0, i)`로 떼어내고 남은 것은 큐에 두어, 다음 매크로태스크에서 이어 플러시한다.
- **에러 격리**: 작업이 던지면 그 작업까지(`i + 1`) 제거하고 나머지는 큐에 남긴 채 `thrownErrors`에 에러를 모은다. `act`는 마지막에 `thrownErrors`를 모아 한 번에 던진다(`aggregateErrors` → 둘 이상이면 `AggregateError`).
- **`isFlushing` 가드**: 플러시 도중 다시 플러시가 호출되는 재진입을 막는다.

### 비동기 act — recursivelyFlushAsyncActWork

콜백이 async거나 동기 콜백이라도 작업이 suspend되면, `act`는 thenable을 반환하고 **호출자가 `await`**하기를 기대한다. await되면 `recursivelyFlushAsyncActWork`가 매크로태스크마다 큐를 재플러시한다.

```js
function recursivelyFlushAsyncActWork<T>(returnValue, resolve, reject) {
  if (__DEV__) {
    const queue = ReactSharedInternals.actQueue;
    if (queue !== null) {
      if (queue.length !== 0) {
        try {
          flushActQueue(queue);
          queueMacrotask(() =>
            recursivelyFlushAsyncActWork(returnValue, resolve, reject),
          );
          return;
        } catch (error) {
          ReactSharedInternals.thrownErrors.push(error);
        }
      } else {
        ReactSharedInternals.actQueue = null;   // 큐가 비었다. 종료.
      }
    }
    ...
  }
}
```

큐가 빌 때까지 "플러시 → 다음 매크로태스크 예약"을 반복한다. 마이크로태스크에서 새 작업이 더 스케줄될 수 있으므로(예: resolved promise의 ping), 매크로태스크 한 번을 기다렸다가 다시 확인하는 것이다. 큐가 완전히 비면 `actQueue = null`로 스코프를 닫고 `resolve`한다. `await`하지 않으면 경고가 뜨는 이유도 여기 있다 — 큐를 비우는 동력이 `await`이 호출하는 thenable의 `then`이기 때문이다(`didAwaitActCall` 플래그로 미await을 감지해 `console.error`).

## 동작 흐름 3 — cache (client/server fork)

`cache`는 같은 이름이지만 **빌드별로 다른 파일로 교체**되는 대표적 fork다. 진입 엔트리가 어느 파일을 import하느냐로 갈린다.

```
 react 엔트리                       import 대상                동작
 ─────────────────────────────────────────────────────────────────────────
 ReactClient.js (브라우저/클라이언트) → ReactCacheClient.js  →  noopCache (기본)
 ReactServer.js (RSC, 서버)           → ReactCacheServer.js  →  ReactCacheImpl (실제)
```

### client fork — 기본은 noop

`packages/react/src/ReactCacheClient.js`:

```js
import {disableClientCache} from 'shared/ReactFeatureFlags';
import {cache as cacheImpl, cacheSignal as cacheSignalImpl} from './ReactCacheImpl';

function noopCache<A: Iterable<mixed>, T>(fn: (...A) => T): (...A) => T {
  // 클라이언트(서버 컴포넌트 환경이 아닌 곳)에서 `cache`는 캐싱하지 않는다.
  return function () {
    return fn.apply(null, arguments);
  };
}

export const cache: typeof noopCache = disableClientCache
  ? noopCache
  : cacheImpl;
```

OSS 기본 플래그(`shared/ReactFeatureFlags.js`)에서 `disableClientCache = true`이므로, 클라이언트의 `cache(fn)`는 **`fn`을 그대로 호출하는 래퍼**다. 캐싱은 없지만 반환 형태(새 참조·`length`가 0·`displayName` 미보존)는 실제 구현과 똑같이 맞춘다. 주석이 밝히듯, 클라이언트 캐싱은 미래 메이저 버전 과제이고, 지금은 **Shared Component가 서버에서 per-request 캐싱을 쓰되 클라이언트에서 깨지지 않도록** API 모양만 제공한다. `cacheSignal`도 클라이언트에서는 `null`을 반환한다.

### server fork — 실제 구현으로 직결

`packages/react/src/ReactCacheServer.js`는 단 한 줄이다.

```js
export {cache, cacheSignal} from './ReactCacheImpl';
```

서버(RSC) 빌드에서는 플래그 분기 없이 곧장 `ReactCacheImpl`을 노출한다.

### ReactCacheImpl — per-request 캐시 트리

`packages/react/src/ReactCacheImpl.js`의 `cache`가 진짜 캐싱 로직이다. 핵심은 **`ReactSharedInternals.A`(AsyncDispatcher)에서 per-request 캐시 루트를 받아, 인자들을 따라 내려가는 트리**를 만든다는 것.

```js
export function cache<A: Iterable<mixed>, T>(fn: (...A) => T): (...A) => T {
  return function () {
    const dispatcher = ReactSharedInternals.A;
    if (!dispatcher) {
      // dispatcher 가 없으면 캐싱하지 않고 그냥 호출한다.
      return fn.apply(null, arguments);
    }
    const fnMap: WeakMap<any, CacheNode<T>> =
      dispatcher.getCacheForType(createCacheRoot);
    const fnNode = fnMap.get(fn);
    ...
  };
}
```

동작을 단계로 보면 이렇다.

```
 cached(fn)(...args) 호출
      │
      │ dispatcher = ReactSharedInternals.A
      │   ├─ null  → fn(...args)  (캐시 안 함, 그냥 실행)
      │   └─ 있음 ─┐
      ▼           ▼
 fnMap = dispatcher.getCacheForType(createCacheRoot)   ← 요청별 WeakMap
      │   (Flight: 이 Request 의 cache Map / Fizz: 비슷한 per-request 맵)
      ▼
 cacheNode = fnMap.get(fn) ?? 새 CacheNode
      │
      │ for arg of args:        ← 인자들을 따라 트리를 내려간다
      │   ├ object/function → cacheNode.o (WeakMap) 따라가기
      │   └ primitive       → cacheNode.p (Map) 따라가기
      ▼
 최종 cacheNode 의 상태(s) 확인
      ├ TERMINATED (1) → 저장된 v 반환            (캐시 히트)
      ├ ERRORED   (2) → 저장된 에러 throw          (에러도 캐시)
      └ UNTERMINATED(0) → fn(...args) 실행 →
              성공: s=TERMINATED, v=결과 저장 후 반환
              실패: s=ERRORED,    v=에러 저장 후 throw
```

`CacheNode`는 세 상태(`UNTERMINATED`/`TERMINATED`/`ERRORED`)를 가진 트리 노드다. 객체·함수 인자는 `o`(WeakMap)에, 원시값 인자는 `p`(Map)에 넣어 인자 시퀀스를 경로로 삼는다. 같은 `fn`을 같은 인자들로 두 번 호출하면 같은 leaf 노드에 도달해 캐시된 값을 돌려준다. **에러까지 캐시**한다는 점이 특징이다 — 같은 입력은 같은 결과(혹은 같은 에러)를 보장한다.

핵심은 캐시의 수명이다. `getCacheForType`이 돌려주는 캐시는 **요청(request) 단위**다. 서버 fork를 채우는 쪽이 `react-server`의 `DefaultAsyncDispatcher`다(`packages/react-server/src/flight/ReactFlightAsyncDispatcher.js`).

```js
function resolveCache(): Map<Function, mixed> {
  const request = resolveRequest();
  if (request) {
    return getCache(request);   // 이 Flight Request 에 매달린 Map
  }
  return new Map();
}

export const DefaultAsyncDispatcher: AsyncDispatcher = {
  getCacheForType<T>(resourceType: () => T): T {
    const cache = resolveCache();
    let entry: T | void = cache.get(resourceType) as any;
    if (entry === undefined) {
      entry = resourceType();           // 없으면 한 번 만들어
      cache.set(resourceType, entry);   // 요청 캐시에 저장
    }
    return entry;
  },
  cacheSignal(): null | AbortSignal {
    const request = resolveRequest();
    if (request) {
      return request.cacheController.signal;
    }
    return null;
  },
} as any;
```

즉 `cache`가 부르는 `dispatcher.getCacheForType(createCacheRoot)`는, 현재 Flight Request에 매달린 Map에서 `createCacheRoot`로 만든 WeakMap을 꺼내온다. **한 요청 안에서는 같은 WeakMap을 공유**하므로 캐시가 살아 있고, 요청이 끝나면 Request 객체와 함께 통째로 사라진다 — 그래서 "per-request 캐싱"이다. `cacheSignal()`은 그 요청의 `cacheController.signal`(AbortSignal)을 돌려줘, 요청이 취소되면 진행 중인 캐시 작업을 중단할 수 있게 한다.

## 핵심 함수 정리

| 함수 | 파일 | 하는 일 |
|------|------|---------|
| `startTransition` | `ReactStartTransition.js` | `T` 슬롯에 transition 맥락을 세팅하고 `scope()` 실행 후 `S` 콜백으로 reconciler에 통지, async/중첩/types를 처리하고 finally에서 `T` 복원 |
| `addTransitionType` | `ReactTransitionType.js` | 현재 `T.types`에 view transition type 추가, async gap이면 암묵적 `startTransition`으로 감쌈 |
| `act` | `ReactAct.js` | DEV에서 `actQueue`를 만들어 reconciler 작업을 가로채고 `flushActQueue`로 동기/제어된 비동기 플러시 |
| `flushActQueue` | `ReactAct.js` | 큐의 `RendererTask`들을 continuation 루프로 실행, suspend(`didUsePromise`) 시 양보, 에러는 `thrownErrors`에 격리 |
| `cache` (impl) | `ReactCacheImpl.js` | `A` 디스패처의 per-request 캐시 루트에서 인자 트리를 따라 결과/에러를 메모이즈 |

## 설계 포인트 / 확장점

- **공유 슬롯 = 패키지 간 디커플링 메커니즘.** `react`는 reconciler·server를 import하지 않는다. 대신 `ReactSharedInternals`의 필드를 set/read해서 통지한다. `startTransition`은 `S`를 호출만 하고 그 내용은 모르며(reconciler가 주입), `cache`는 `A`를 읽기만 하고 그 채움은 server가 한다. 이 단일 객체가 "런타임 의존성 주입" 역할을 한다.
- **try/finally로 슬롯 무결성 보장.** `T`를 바꾸는 모든 경로는 `finally`에서 이전 값을 복원한다. 중첩과 예외에도 슬롯이 누수되지 않는 것이 동시성 정확성의 토대다.
- **fork 두 층위를 구분하라.** `cache`는 **파일 교체 fork**(client→`ReactCacheClient`, server→`ReactCacheServer`)와 **런타임 가드**(`disableClientCache` 플래그, `ReactSharedInternals.A` null 체크)가 겹친다. 클라이언트가 noop인 것은 빌드 선택이고, server impl도 dispatcher가 없으면(`A === null`) 캐싱을 건너뛴다. 둘은 다른 층위다.
- **`act`는 dev 전용·`__DEV__` 가드.** 프로덕션에서는 throw한다. 테스트가 플랫폼 스케줄러를 우회해 결정론적으로 작업을 비우게 하는 장치이므로, 출시 번들에 들어갈 이유가 없다. `RendererTask`의 continuation 패턴은 [scheduler 2장](../scheduler/02-스케줄링-루프와-시간분할.md)의 협력적 분할과 같은 발상이다.
- **feature flag로 확장점이 갈린다.** `enableViewTransition`(types), `enableGestureTransition`(`G` 슬롯·`startGestureTransition`), `enableTransitionTracing`(`name`/`startTime`)이 transition 객체의 모양을 바꾼다. 본문은 OSS 기본을 기준으로 했고, 각 플래그가 켜질 때 추가되는 필드만 짚었다.

## 정리

`startTransition` · `act` · `cache`는 모두 `ReactSharedInternals`의 공유 슬롯을 직접 만지는 상위 API다. `startTransition`은 `T`에 transition 맥락을 꽂고 `scope()`를 돌린 뒤 `S` 콜백으로 reconciler에 통지하며(중첩·async action·view transition types를 처리하고 finally에서 복원), `act`는 dev 전용 `actQueue`를 만들어 reconciler 작업을 가로채 테스트에서 결정론적으로 플러시한다. `cache`는 빌드별 fork로, 클라이언트에서는 noop이고 서버(RSC)에서는 `A`(AsyncDispatcher)의 per-request 캐시 트리로 메모이즈한다. 세 API의 공통 골격은 "슬롯 백업 → 세팅 → 콜백 실행 → 통지/플러시 → 복원"이며, 실제 일은 언제나 슬롯 너머의 reconciler·server 런타임이 한다 — 이 경계가 `react` 패키지를 환경 독립적으로 유지하는 핵심이다.
