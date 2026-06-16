# 01. createResource와 Suspense 기반 읽기

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-cache@2.0.0-alpha.0`
> 대상 소스: `packages/react-cache/src/ReactCacheOld.js`, `packages/react-cache/index.js` (보조: `packages/react-cache/src/LRU.js`)

## 무엇을 / 왜

데이터를 비동기로 가져오는 컴포넌트는 곤란한 문제를 안고 있다. `fetch`는 Promise를 돌려주는데, 컴포넌트의 `render`는 동기 함수다. 렌더가 도는 그 순간에는 데이터가 아직 없을 수 있다. 전통적으로는 이 빈 시간을 `useEffect` + `useState`로 메우고, 로딩 플래그를 직접 들고 다니며 분기했다.

`react-cache`는 이 문제를 **"렌더 함수 안에서 동기적으로 값을 읽는 것처럼 쓰되, 값이 아직 없으면 그 자리에서 멈춘다"**는 방식으로 푼다. 핵심은 두 가지다.

- **자원(resource) 추상화**: `unstable_createResource(fetch)`로 자원을 하나 만들면, `resource.read(input)`이 마치 동기 함수처럼 값을 돌려준다 — 단, 아직 로딩 중이면 값 대신 **Promise를 throw**한다.
- **Suspense 연동**: 던져진 Promise는 가장 가까운 `<Suspense>` 경계가 잡아 fallback을 보여 주고, Promise가 resolve되면 React가 그 컴포넌트를 다시 렌더한다. 이번엔 캐시에 값이 있으니 `read`가 정상적으로 값을 반환한다.

이 챕터는 `read`/`preload`가 호출되면 내부에서 무슨 일이 일어나는지를 따라간다. fetch 결과 thenable을 Pending/Resolved/Rejected **3-상태 Result**로 추적하는 구조, 그 상태에 따라 throw하거나 값을 반환하는 메커니즘, 그리고 렌더 단계 밖 호출을 막는 가드(`SharedInternals.H`)와 `entries` Map 캐시 구조가 초점이다.

> **위상부터 짚고 간다.** 이 패키지는 **레거시**다. 파일 이름 자체가 `ReactCacheOld.js`이고, 소스 주석도 "we're going to retire this package anyway"라고 못 박는다(`ReactCacheOld.js` 53행). 오늘날 같은 일은 React 빌트인 `cache()`(React Server Components)와 `use(promise)` 훅이 한다. 그러니 이 챕터는 "지금 쓰라"가 아니라 "Suspense-for-data의 원형(原型)이 어떻게 생겼나"를 읽는 자료다. LRU 캐시 정리 메커니즘은 [02장](02-LRU-캐시와-수명관리.md)에서 따로 다룬다.

## 핵심 타입 / 모듈

이 패키지는 파일 두 개로 이뤄진 아주 작은 모듈이다. `index.js`는 한 줄짜리 재노출이다.

```js
// packages/react-cache/index.js
export * from './src/ReactCacheOld';
```

실제 내용물은 전부 `ReactCacheOld.js`에 있다. 그 안의 등장인물은 다음과 같다.

```
┌──────────────────────────────────────────────────────────────────────┐
│  ReactCacheOld.js                                                      │
│                                                                        │
│  ── 상태 표현 ──────────────────────────────────────────────          │
│   Result<V> = PendingResult | ResolvedResult<V> | RejectedResult       │
│      status: 0(Pending) → 1(Resolved) | 2(Rejected)                    │
│      value : thenable  →  실제 값       | 에러                         │
│                                                                        │
│  ── 캐시 저장소 (모듈 전역) ────────────────────────────────          │
│   entries: Map< Resource, Map<key, lruEntry> >                         │
│      resource 별로 → input key 별로 → Result를 담은 LRU 엔트리         │
│   lru = createLRU(500)        최대 500개, 초과분은 IdlePriority로 정리  │
│                                                                        │
│  ── 렌더 가드 ──────────────────────────────────────────────          │
│   SharedInternals = React.__CLIENT_INTERNALS_DO_NOT_USE...             │
│   readContext(Ctx) → SharedInternals.H.readContext(Ctx)                │
│      H(=Hooks dispatcher)가 null이면 → "render 밖 호출" 에러           │
│                                                                        │
│  ── 공개 API ───────────────────────────────────────────────          │
│   unstable_createResource(fetch, hashInput?) → { read, preload }       │
│   unstable_setGlobalCacheLimit(limit)                                  │
└──────────────────────────────────────────────────────────────────────┘
```

`Result`는 단순한 합집합 타입이지만, 이 패키지의 모든 동작이 여기서 갈린다. `status` 필드 하나(0/1/2)가 "지금 던질 것인가, 값을 줄 것인가, 에러를 던질 것인가"를 결정한다.

```js
// ReactCacheOld.js 20-45행
type PendingResult  = { status: 0, value: Suspender };   // Suspender = thenable
type ResolvedResult<V> = { status: 1, value: V };
type RejectedResult = { status: 2, value: mixed };
type Result<V> = PendingResult | ResolvedResult<V> | RejectedResult;

const Pending = 0;
const Resolved = 1;
const Rejected = 2;
```

눈여겨볼 점은 세 상태가 **같은 객체를 in-place로 변이(mutate)**하면서 전이된다는 것이다. 새 객체로 교체하지 않는다. fetch가 시작될 때 `{status: Pending, value: thenable}` 객체를 만들어 캐시에 넣고, 나중에 thenable이 resolve되면 **바로 그 객체의** `status`와 `value`만 바꾼다(아래 `accessResult`에서 확인). 캐시에 들어간 참조는 그대로 두고 내용만 갱신하는 방식이라, 한 번 캐시된 엔트리를 가리키는 모든 곳이 자동으로 최신 상태를 본다.

## 동작 흐름 — read 한 번이 Suspense를 일으키고 되돌아오는 길

대표 시나리오: 어떤 컴포넌트가 렌더 중에 `resource.read(userId)`를 호출한다. 같은 `userId`로는 처음 호출하는 상황이다.

```
 [1차 렌더]  Component render() 안에서
   resource.read(userId)
      │
      │  readContext(CacheContext)      ← 렌더 단계인지 가드 (H !== null 확인)
      │  key = hashInput(userId)        ← 캐시 키 산출 (기본: 값 그대로)
      ▼
   accessResult(resource, fetch, userId, key)
      │  entries.get(resource).get(key)  →  undefined (처음이므로)
      │  thenable = fetch(userId)         →  fetch 시작 (Promise)
      │  newResult = { status: Pending, value: thenable }
      │  thenable.then( ...resolve/reject 시 newResult를 in-place 변이... )
      │  lru.add(newResult) → entries에 저장
      │  return newResult   (status: Pending)
      ▼
   switch (result.status)
      └─ case Pending:  throw result.value   ←── thenable을 던진다!
                              │
                              ▼
              ┌───────────────────────────────────┐
              │  가장 가까운 <Suspense> 가 잡는다   │
              │  fallback UI 표시                  │
              │  던져진 thenable.then(재시도) 등록 │
              └───────────────────────────────────┘
                              │
   ─ ─ ─ (시간 경과: fetch 완료) ─ ─ ─
                              │ thenable resolve
                              │  → newResult.status = Resolved
                              │  → newResult.value  = 응답 값
                              ▼
              React가 컴포넌트를 다시 렌더 (Suspense 재시도)

 [2차 렌더]  Component render()  ← 동일 코드 재실행
   resource.read(userId)
      │  accessResult(...) → 캐시 hit! lru.access(entry) 반환
      ▼
   switch (result.status)
      └─ case Resolved:  return result.value   ←── 동기적으로 값 반환
                              │
                              ▼
                     정상 렌더링 완료
```

이 그림의 핵심은 **같은 코드(`read(userId)`)가 두 번 실행되는데 첫 번째는 throw, 두 번째는 return**한다는 점이다. 컴포넌트 코드는 분기 없이 "값을 읽어 쓴다"고만 적혀 있고, 로딩/완료의 구분은 전부 `read` 내부의 status 분기와 Suspense가 흡수한다. Rejected 경로도 대칭적이다 — fetch가 실패하면 status가 Rejected가 되고, 다음 `read`는 값 대신 에러를 throw해서 가장 가까운 에러 경계(Error Boundary)가 잡게 한다.

## 핵심 함수

### `unstable_createResource` — 자원 팩토리

```js
// ReactCacheOld.js 145-187행
export function unstable_createResource<I, K: string | number, V>(
  fetch: I => Thenable<V>,
  maybeHashInput?: I => K,
): Resource<I, V> {
  const hashInput: I => K =
    maybeHashInput !== undefined ? maybeHashInput : (identityHashFn as any);

  const resource = {
    read(input: I): V { /* ... */ },
    preload(input: I): void { /* ... */ },
  };
  return resource;
}
```

`createResource`는 `fetch`(입력 → thenable)와 선택적 `hashInput`(입력 → 캐시 키)을 받아 `{read, preload}` 객체를 돌려준다. `fetch`는 자원마다 고정이지만 `input`은 호출마다 다르다 — 그래서 캐시는 "어떤 자원의, 어떤 input에 대한 결과인가" 2단으로 키를 나눈다(뒤의 `entries` 참조).

`hashInput`을 주지 않으면 `identityHashFn`이 input을 그대로 키로 쓴다. 그래서 input이 객체 같은 비원시값이면 참조 동일성으로만 캐시가 맞아, dev 빌드에서 경고를 낸다(`identityHashFn`, 65-84행) — 객체를 키로 쓰려면 직접 hash 함수를 넘기라는 안내다. 반환된 `resource`는 클로저로 자기 자신을 참조하므로, `read`/`preload` 안에서 `accessResult(resource, ...)`에 그 자원을 캐시의 1단 키로 넘길 수 있다.

### `resource.read` — 3-상태 분기의 본체

```js
// ReactCacheOld.js 153-176행
read(input: I): V {
  // react-cache currently doesn't rely on context, but it may in the
  // future, so we read anyway to prevent access outside of render.
  readContext(CacheContext);
  const key = hashInput(input);
  const result: Result<V> = accessResult(resource, fetch, input, key);
  switch (result.status) {
    case Pending: {
      const suspender = result.value;
      throw suspender;          // ← thenable을 던져 Suspense 유발
    }
    case Resolved: {
      const value = result.value;
      return value;             // ← 캐시된 값을 동기 반환
    }
    case Rejected: {
      const error = result.value;
      throw error;              // ← 에러를 던져 Error Boundary 유발
    }
    default:
      return undefined as any;  // Should be unreachable
  }
}
```

`read`는 세 가지 일만 한다. (1) `readContext(CacheContext)`로 **렌더 단계에서 호출됐는지 확인**한다(주석대로 지금은 context 값을 쓰진 않지만, 가드 목적으로 일부러 읽는다). (2) `accessResult`로 Result를 얻는다. (3) `status`에 따라 throw/return/throw로 갈린다.

이 세 갈래가 react-cache의 전부다. Pending이면 `value`에 들어 있는 thenable을 던지고, Resolved면 `value`(값)를 반환하고, Rejected면 `value`(에러)를 던진다. 같은 `value` 필드가 status에 따라 thenable·값·에러로 의미가 바뀐다 — 이래서 Result는 객체 교체 없이 in-place 변이로도 안전하게 전이될 수 있다.

### `accessResult` — 캐시 조회와 thenable 추적

```js
// ReactCacheOld.js 93-133행
function accessResult<I, K, V>(resource, fetch, input, key): Result<V> {
  let entriesForResource = entries.get(resource);
  if (entriesForResource === undefined) {
    entriesForResource = new Map();
    entries.set(resource, entriesForResource);
  }
  const entry = entriesForResource.get(key);
  if (entry === undefined) {
    const thenable = fetch(input);
    thenable.then(
      value => {
        if (newResult.status === Pending) {
          const resolvedResult: ResolvedResult<V> = newResult as any;
          resolvedResult.status = Resolved;
          resolvedResult.value = value;
        }
      },
      error => {
        if (newResult.status === Pending) {
          const rejectedResult: RejectedResult = newResult as any;
          rejectedResult.status = Rejected;
          rejectedResult.value = error;
        }
      },
    );
    const newResult: PendingResult = {
      status: Pending,
      value: thenable,
    };
    const newEntry = lru.add(newResult, deleteEntry.bind(null, resource, key));
    entriesForResource.set(key, newEntry);
    return newResult;
  } else {
    return lru.access(entry) as any;
  }
}
```

이 함수가 캐시의 심장이다. 두 갈래로 나뉜다.

- **캐시 미스 (`entry === undefined`)**: `fetch(input)`을 호출해 thenable을 얻고, 거기에 `.then(resolve, reject)` 콜백을 단다. 그 다음 `{status: Pending, value: thenable}` 객체(`newResult`)를 만들어 LRU에 등록하고 반환한다. thenable이 나중에 완료되면 콜백이 **바로 그 `newResult` 객체를** in-place로 변이한다 — Pending→Resolved 또는 Pending→Rejected. `if (newResult.status === Pending)` 가드는 이미 다른 경로로 상태가 바뀐 경우(혹은 중복 settle)를 막는다.
- **캐시 히트 (`entry !== undefined`)**: `lru.access(entry)`를 호출한다. 이건 단순 조회가 아니라 **"방금 썼음"을 LRU에 기록**해 해당 엔트리를 최근 사용 목록의 맨 앞으로 올리는 부수효과를 갖는다(`LRU.js`의 doubly-linked list 재배치). 그래서 자주 읽히는 자원은 캐시에서 잘 안 쫓겨난다.

여기서 **클로저 호이스팅 트릭**을 주목하자. `thenable.then(...)`의 콜백은 `newResult`를 참조하는데, `newResult`는 `.then` 등록보다 *아래에* 선언돼 있다. JS 함수 선언/`var`가 아니라 `const`지만, `.then` 콜백은 **나중에(thenable 완료 시) 실행**되므로 그 시점엔 `newResult`가 이미 초기화돼 있어 문제없다. fetch가 동기적으로 즉시 resolve되는 극단적 경우라도, `.then` 콜백은 마이크로태스크로 미뤄지므로 항상 `newResult` 선언 이후에 돈다.

`lru.add`의 두 번째 인자 `deleteEntry.bind(null, resource, key)`는 **이 엔트리가 LRU에서 쫓겨날 때 호출될 정리 콜백**이다. `entries` Map에서 해당 `resource→key`를 지워, LRU와 `entries` Map의 일관성을 맞춘다(상세는 [02장](02-LRU-캐시와-수명관리.md)).

### `readContext` — 렌더 단계 밖 호출을 막는 가드

```js
// ReactCacheOld.js 47-62행
const SharedInternals =
  React.__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE;

function readContext(Context: ReactContext<mixed>) {
  const dispatcher = SharedInternals.H;
  if (dispatcher === null) {
    throw new Error(
      'react-cache: read and preload may only be called from within a ' +
        "component's render. They are not supported in event handlers or " +
        'lifecycle methods.',
    );
  }
  return dispatcher.readContext(Context);
}
```

`read`/`preload`는 **반드시 컴포넌트의 render 중에만** 불려야 한다. throw로 Suspense를 일으키는 메커니즘이 render 단계에서만 의미가 있기 때문이다. 이벤트 핸들러나 lifecycle 메서드에서 throw해 봐야 Suspense는 동작하지 않는다.

이 가드의 정체는 `SharedInternals.H`다. `H`는 React 내부 공유 상태(`ReactSharedInternalsClient`)의 **현재 Hooks dispatcher** 슬롯으로, `SharedStateClient` 타입 정의(`packages/react/src/ReactSharedInternalsClient.js`)에 `H: null | Dispatcher // ReactCurrentDispatcher for Hooks`로 적혀 있다. React는 **렌더를 시작할 때 `H`에 dispatcher를 꽂고, 렌더가 끝나면 다시 `null`로 비운다.** 따라서 `H === null`이라는 것은 "지금 어떤 컴포넌트의 render 안이 아니다"라는 신호다. react-cache는 이 슬롯을 들여다보는 것만으로 호출 위치를 검사한다 — 별도 플래그 없이, React가 이미 들고 있는 상태를 빌려 쓰는 영리한 방법이다.

주석(53행)대로 이 에러는 prod에서 minify 코드로 치환되지 않는다 — 어차피 곧 폐기될 패키지라 에러 코드 등록을 생략했다. `dispatcher.readContext(Context)` 호출 자체는 정상 dispatcher의 context 읽기 경로를 그대로 탄다.

### `resource.preload` — throw 없는 사전 채우기

```js
// ReactCacheOld.js 178-184행
preload(input: I): void {
  readContext(CacheContext);
  const key = hashInput(input);
  accessResult(resource, fetch, input, key);
}
```

`preload`는 `read`와 거의 같지만 **status 분기와 throw가 없다.** `accessResult`만 호출하고 반환값을 버린다. 즉 "캐시에 없으면 fetch를 시작해 두기만 하고, 멈추지(suspend)는 않는다". 부모 컴포넌트가 자식이 곧 필요로 할 데이터를 미리 요청해 두는 용도다 — 자식이 실제로 `read`할 때쯤이면 이미 Pending이거나 Resolved여서 워터폴(폭포식 순차 요청)을 줄인다. 단, `preload`도 `readContext` 가드를 그대로 통과하므로 render 단계에서만 부를 수 있다.

## 설계 포인트 / 확장점

- **3-상태 + in-place 변이.** Result는 객체를 교체하지 않고 같은 객체의 `status`/`value`만 바꾼다. 캐시에 박힌 참조가 그대로 살아 있어, fetch 완료가 추가 캐시 쓰기 없이 즉시 반영된다. `if (status === Pending)` 가드가 중복 settle을 막는다.
- **throw를 제어 흐름으로 사용.** 값 대신 thenable/에러를 던지는 것이 react-cache(그리고 초기 Suspense)의 핵심 관용구다. 컴포넌트는 로딩 분기를 쓰지 않고, "멈춤"은 Suspense가, "에러"는 Error Boundary가 잡는다. 오늘날 `use(promise)` 훅이 이 throw 패턴을 표준화·내재화했다.
- **2단 캐시 키 (`entries`).** `Map<Resource, Map<key, entry>>`로 자원별·input별 결과를 분리 저장한다. 자원 단위로 캐시를 통째로 비우기 쉽고, `hashInput`으로 input→key 변환을 커스터마이즈할 수 있다(객체 키 지원).
- **`H` 슬롯을 빌린 가드.** 별도 "렌더 중 여부" 플래그를 두지 않고 React의 Hooks dispatcher 슬롯(`SharedInternals.H`)이 null인지로 호출 위치를 검사한다. React 내부 상태에 의존하는 만큼, 이건 공개 API가 아니라 내부 결합의 산물이다.
- **LRU 정리는 별개 관심사.** 캐시가 무한히 커지지 않도록 `createLRU(500)`이 IdlePriority scheduler 콜백으로 오래된 엔트리를 비운다. `deleteEntry` 콜백이 LRU와 `entries` Map을 동기화한다 — 이 수명 관리는 [02장](02-LRU-캐시와-수명관리.md)에서 다룬다.
- **레거시 위상 (fork 아님).** 파일명 `ReactCacheOld.js`·주석·`@alpha` 버전·`peerDependencies: react ^17`이 모두 이 패키지가 은퇴 예정임을 가리킨다. 환경별 교체 fork(`*.www.js` 등)가 있는 게 아니라, 패키지 전체가 React 빌트인 `cache()`/`use()`로 **대체된** 옛 실험이다. 새 코드의 참고 대상이 아니라 "Suspense-for-data가 처음에 어떻게 생겼나"의 역사적 표본으로 읽는다.

## 정리

`unstable_createResource(fetch)`는 `{read, preload}` 자원을 만든다. `read(input)`은 먼저 `readContext`로 render 단계인지 가드한 뒤(`SharedInternals.H`가 null이면 에러), `accessResult`로 캐시를 조회한다. 캐시 미스면 `fetch`를 시작하고 `{status: Pending, value: thenable}` Result를 만들어 LRU에 넣은 뒤, thenable의 `.then` 콜백이 완료 시 그 객체를 in-place로 Resolved/Rejected로 바꾸도록 등록한다. 반환된 Result의 status에 따라 `read`는 Pending이면 thenable을 throw해 Suspense를 유발하고, Resolved면 값을 동기 반환하며, Rejected면 에러를 throw한다. 같은 `read(input)` 코드가 1차 렌더에서 멈췄다가 fetch 완료 후 재렌더에서 값을 돌려주는 흐름이 Suspense 기반 데이터 읽기의 원형이다. `preload`는 같은 경로를 throw 없이 돌려 캐시만 미리 채운다. 다만 이 패키지는 빌트인 `cache()`/`use()`로 대체된 레거시다.
