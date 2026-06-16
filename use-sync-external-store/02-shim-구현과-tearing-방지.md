# 02. shim 구현 — tearing이 왜 생기고 어떻게 막는가

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `use-sync-external-store@1.7.0`

## 무엇을 / 왜

이 패키지의 존재 이유는 한 문장이다. **React 18부터 내장된 `useSyncExternalStore` 훅을, 그 훅이 없는 React 16/17에서도 쓸 수 있게 흉내(shim) 내는 것.** `package.json`의 description이 그대로 말한다.

```json
"description": "Backwards compatible shim for React's useSyncExternalStore. Works with any React that supports hooks.",
```

문제는 16/17에는 `useSyncExternalStore`라는 전용 API가 **아예 없다**는 점이다. 그래서 shim은 가진 도구만으로 — `useState`·`useLayoutEffect`·`useEffect` 세 훅과 직접 짠 비교 함수 `checkIfSnapshotChanged` 하나로 — 외부 스토어 구독을 재구성해야 한다.

이 챕터는 그 재구성을 한 줄씩 해부한다. 핵심 질문은 셋이다.

1. 내장 API 없이, **외부 스토어가 바뀌면 컴포넌트를 어떻게 다시 그리나?** (구독 → 강제 리렌더)
2. 구독을 거는 그 순간에도 스토어가 바뀔 수 있다 — **놓친 변경(missed update)과 tearing을 어떻게 막나?** (세 군데의 interleaved mutation 검사)
3. 이 영리한 트릭이 **왜 동시성 렌더링에서는 통하지 않고**, 그래서 18+에서는 왜 내장 API가 필요한가?

분기 선택(내장 API ↔ shim, client ↔ server)이 어디서 일어나는지는 [README.md](README.md)와 1장이 다룬다. 이 챕터는 그 분기의 끝, **client shim 본체**(`useSyncExternalStoreShimClient.js`)와 그 짝인 **server shim**(`useSyncExternalStoreShimServer.js`)에 집중한다.

### tearing이란

```
┌──────────────────────────────────────────────────────────────────┐
│  tearing(찢어짐) — 한 번의 화면 갱신 안에서, 같은 외부 스토어를     │
│  읽는 여러 컴포넌트가 서로 다른 값을 보여 화면이 "찢어지는" 현상.   │
│                                                                    │
│    store.value = 1                                                 │
│    ┌─ <A>  렌더 → reads 1 ──┐                                      │
│    │   (이 사이 store.value = 2 로 mutate)                         │
│    └─ <B>  렌더 → reads 2 ──┘                                      │
│    → 화면에 A는 "1", B는 "2" — 같은 소스인데 불일치               │
│                                                                    │
│  동기 렌더에서는 렌더가 한 번에 끝나 이 틈이 거의 없다.            │
│  동시성 렌더에서는 렌더가 중단·재개되며 길게 늘어져 틈이 커진다.   │
└──────────────────────────────────────────────────────────────────┘
```

shim이 "많은 React 규칙을 어긴다"고 파일 상단 주석이 스스로 경고하는 이유가 여기 있다. shim은 **업데이트가 항상 동기(synchronous)라는 전제** 위에서만 안전하다. 그 전제를 코드로 풀어 보자.

## 핵심 모듈 / 상태

shim은 파일 두 개로 끝난다. 하나는 브라우저(client)용, 하나는 서버 렌더(server)용이다.

```
packages/use-sync-external-store/src/
│
├── useSyncExternalStoreShim.js          분기 선택 (built-in? server? client?)  [1장]
│      const shim = isServerEnvironment ? server : client;
│      export = builtInAPI !== undefined ? builtInAPI : shim;
│
├── useSyncExternalStoreShimClient.js  ★ 이 챕터의 본체 — 구독·tearing 검사
│      ├ useSyncExternalStore()   클라이언트 구현
│      └ checkIfSnapshotChanged() 스냅샷 변경 감지 (try/catch 포함)
│
└── useSyncExternalStoreShimServer.js  ★ 서버용 — getSnapshot() 한 줄
```

client shim이 자기 상태를 담는 그릇은 **`useState` 훅 슬롯 하나뿐**이다. 거기에 `inst`라는 가변(mutable) 객체를 숨겨 둔다.

```
┌──────────────────────────────────────────────────────────────────┐
│  useState 슬롯 하나로 두 가지를 동시에 한다                         │
│                                                                    │
│   const [{inst}, forceUpdate] = useState({inst: {value,           │
│                                                  getSnapshot}})    │
│                                                                    │
│   forceUpdate ─ 리렌더를 강제하는 setter (값은 안 씀)              │
│   inst        ─ { value, getSnapshot } 가변 객체                   │
│                  · value:       마지막으로 커밋된 스냅샷           │
│                  · getSnapshot: 마지막 getSnapshot 함수            │
│                                                                    │
│   보통은 useRef에 둘 mutable 객체를, useState 슬롯에 끼워 메모리   │
│   한 칸을 아낀다. setter는 리렌더 트리거로만 쓴다.                 │
└──────────────────────────────────────────────────────────────────┘
```

`inst.value`/`inst.getSnapshot`은 **commit 단계(layout effect)에서 갱신**된다. tearing 검사가 구독 시점에 "직전에 커밋된 값"과 "지금 스토어 값"을 비교해야 하기 때문이다 — 그래서 직전 값을 ref처럼 들고 있어야 한다.

## 동작 흐름 — 구독부터 리렌더까지

대표 시나리오: 컴포넌트가 client shim을 호출해 외부 스토어를 구독하고, 이후 스토어가 바뀌어 화면이 갱신되는 전 과정이다.

```
 render 단계
   │  value = getSnapshot()          ← (A) 매 렌더 스토어 직접 읽기 (규칙 위반)
   │  [{inst}, forceUpdate] = useState({inst:{value, getSnapshot}})
   │  return value                   ← 읽은 값을 그대로 반환
   ▼
 ─ ─ ─ React가 DOM 커밋 ─ ─ ─
   ▼
 useLayoutEffect (commit/layout 단계, 동기)
   │  inst.value = value             ← (B) inst를 최신으로 갱신
   │  inst.getSnapshot = getSnapshot
   │  if (checkIfSnapshotChanged(inst))   ← 검사 ①: 렌더~커밋 사이 변했나?
   │      forceUpdate({inst})        → 즉시 한 번 더 렌더
   ▼
 useEffect (passive 단계, 비동기)
   │  if (checkIfSnapshotChanged(inst))   ← 검사 ②: 구독 직전에 변했나?
   │      forceUpdate({inst})
   │  unsubscribe = subscribe(handleStoreChange)  ← 이제야 구독
   ▼
 ┌──────────────── (이후 스토어가 바뀔 때마다) ────────────────┐
 │ store mutate → handleStoreChange()                          │
 │     if (checkIfSnapshotChanged(inst))  ← 검사 ③: 구독 중 변경│
 │         forceUpdate({inst})  → 리렌더 → (A)에서 새 값 읽음   │
 └─────────────────────────────────────────────────────────────┘
```

핵심은 **검사가 세 군데**라는 점이다. ③(구독 핸들러)만으로는 부족하다 — 구독을 거는 사이(render → layout → passive effect)에 스토어가 바뀌면 그 변경은 핸들러가 등록되기 전이라 영영 놓친다. 그 틈을 ①과 ②가 메운다.

### 검사가 세 군데인 이유

```
   render          layout effect      passive effect       이후
   value=          inst 갱신          subscribe 등록       handler
   getSnapshot()   + 검사①            + 검사②              + 검사③
   │               │                  │                    │
   └── 틈1 ────────┴──── 틈2 ─────────┴──── (구독됨) ───────┘
       검사①이 커버      검사②가 커버      검사③이 커버
```

`useLayoutEffect`는 동시성 모드에서 "항상" 이런 interleaved mutation을 만날 수 있고, **동기 모드에서도** 앞선 다른 effect가 스토어를 mutate할 수 있다 — 그래서 layout 단계의 검사①을 생략할 수 없다. 소스 주석이 그대로 말한다.

```js
// Whenever getSnapshot or subscribe changes, we need to check in the
// commit phase if there was an interleaved mutation. In concurrent mode
// this can happen all the time, but even in synchronous mode, an earlier
// effect may have mutated the store.
```

## 핵심 함수

### `useSyncExternalStore` (client) — 매 렌더 직접 읽기

가장 먼저, **렌더마다 스토어를 직접 읽는다.** 보통 React에서는 금기다(렌더는 순수해야 한다). shim이 이걸 해도 되는 건 오직 "업데이트가 동기"라는 전제 덕분이다.

```js
// Read the current snapshot from the store on every render. Again, this
// breaks the rules of React, and only works here because of specific
// implementation details, most importantly that updates are
// always synchronous.
const value = getSnapshot();
```

읽은 `value`를 함수 끝에서 그대로 `return value` 한다. 즉 화면에 들어가는 값은 큐에 쌓인 state가 아니라 **렌더 순간의 스토어 실값**이다. 동기 렌더에서는 렌더가 한 틱에 끝나므로 이 "직접 읽기"가 곧 일관된 최신값이 된다.

이어서 상태 슬롯과 강제 리렌더 장치를 만든다.

```js
// To force a re-render, we call forceUpdate({inst}). That works because the
// new object always fails an equality check.
const [{inst}, forceUpdate] = useState({inst: {value, getSnapshot}});
```

`forceUpdate({inst})`는 매번 **새 객체**를 넘긴다 — React의 bailout 동등성 검사(`Object.is`)를 항상 실패시켜 리렌더를 보장하는 트릭이다. `inst`는 같은 참조를 유지하므로, 안에 든 `value`/`getSnapshot`을 다른 곳에서 mutate해도 같은 객체를 본다.

그 다음이 layout effect와 passive effect다 — 위 흐름도의 검사①·②·③이 여기 있다.

```js
useLayoutEffect(() => {
  inst.value = value;
  inst.getSnapshot = getSnapshot;
  if (checkIfSnapshotChanged(inst)) {        // 검사①
    forceUpdate({inst});
  }
}, [subscribe, value, getSnapshot]);

useEffect(() => {
  if (checkIfSnapshotChanged(inst)) {        // 검사②: 구독 직전
    forceUpdate({inst});
  }
  const handleStoreChange = () => {
    if (checkIfSnapshotChanged(inst)) {      // 검사③: 구독 중
      forceUpdate({inst});
    }
  };
  return subscribe(handleStoreChange);
}, [subscribe]);
```

두 effect의 의존성 배열이 다른 점을 보라. layout effect는 `[subscribe, value, getSnapshot]` — `value`가 바뀔 때마다(즉 매 렌더 사실상) `inst`를 다시 최신으로 동기화한다. passive effect는 `[subscribe]` — 구독은 `subscribe` 함수가 바뀔 때만 다시 건다. `subscribe`가 반환한 정리 함수(unsubscribe)를 그대로 return해 구독 해제까지 위임한다.

### `checkIfSnapshotChanged` — 변경 감지와 예외 흡수

세 검사가 모두 부르는 함수다. 직전에 커밋된 `inst.value`와 지금 `getSnapshot()` 결과를 비교한다.

```js
function checkIfSnapshotChanged<T>(inst: {
  value: T,
  getSnapshot: () => T,
}): boolean {
  const latestGetSnapshot = inst.getSnapshot;
  const prevValue = inst.value;
  try {
    const nextValue = latestGetSnapshot();
    return !is(prevValue, nextValue);
  } catch (error) {
    return true;
  }
}
```

두 가지가 미묘하다.

- **`inst`에서 읽는다**: 클로저에 잡힌 `value`/`getSnapshot`이 아니라 `inst.value`/`inst.getSnapshot`을 본다. layout effect가 `inst`를 최신으로 유지하므로, 오래된 클로저가 아니라 "가장 최근 커밋된 스냅샷"과 비교하게 된다.
- **`catch`에서 `true` 반환**: `getSnapshot()`이 던지면 "변경됨"으로 간주해 강제 리렌더를 일으킨다. 렌더 단계에서 같은 예외를 다시 만나 정상적인 React 에러 경계로 전파시키려는 의도다 — 검사 함수가 에러를 삼켜 버리지 않는다.

비교에 쓰는 `is`는 `shared/objectIs`(= `Object.is` 폴리필)다. 그래서 `getSnapshot`은 **같은 값이면 같은 참조를 돌려주도록 캐시**해야 한다. 안 그러면 매번 "변경됨"으로 판정돼 무한 리렌더에 빠진다. DEV 빌드는 이를 잡아 경고한다.

```js
const cachedValue = getSnapshot();
if (!is(value, cachedValue)) {
  console['error'](
    'The result of getSnapshot should be cached to avoid an infinite loop',
  );
  ...
}
```

### server shim — `getSnapshot()` 한 줄

서버 렌더용 구현은 본체가 정말 한 줄이다.

```js
export function useSyncExternalStore<T>(
  subscribe: (() => void) => () => void,
  getSnapshot: () => T,
  getServerSnapshot?: () => T,
): T {
  return getSnapshot();
}
```

왜 이게 전부일까. **서버에는 구독할 이유가 없다.** SSR은 HTML 문자열을 한 번 그려 내보내고 끝이라, effect도 돌지 않고(구독 자체가 안 일어남) 스토어가 도중에 바뀌어도 반영할 곳이 없다. 그러니 "지금 값"을 한 번 읽어 반환하면 충분하다 — `subscribe`도, tearing 검사도 필요 없다.

눈에 띄는 건 `getServerSnapshot`을 **받기만 하고 쓰지 않는다**는 점이다. 내장 18+ API는 hydration 중이면 `getServerSnapshot`을 쓰지만, shim은 그럴 수 없다. 주석이 이유를 못 박는다.

```js
// Note: The shim does not use getServerSnapshot, because pre-18 versions of
// React do not expose a way to check if we're hydrating. So users of the shim
// will need to track that themselves and return the correct value
// from `getSnapshot`.
```

즉 16/17에는 "지금 hydration 중인가?"를 알 방법이 없다. 그래서 shim 사용자는 서버/하이드레이션 분기를 **스스로 추적해 `getSnapshot` 안에서 알맞은 값을 반환**해야 한다. shim의 client·server 선택은 `isServerEnvironment`(= `!canUseDOM`)로만 갈린다([README.md](README.md) 참고).

## 설계 포인트 / 확장점

- **모든 트릭의 토대는 "업데이트는 동기"라는 전제.** 파일 상단 주석이 직접 못 박는다.

  ```js
  // The most important assumption
  // is that updates are always synchronous, because concurrent rendering is
  // only available in versions of React that also have a built-in
  // useSyncExternalStore API. And we only use this shim when the built-in API
  // does not exist.
  ```

  동기 렌더에서는 render → commit 사이가 한 틱이라 "매 렌더 직접 읽기"가 일관된 값을 주고, tearing 틈이 매우 좁다. **동시성 렌더에서는 렌더가 중단·재개되며 길어져** 그 사이 스토어가 바뀌면 컴포넌트마다 다른 값을 읽어 화면이 찢어진다. shim의 `useState`+`useEffect` 트릭으로는 렌더 도중 일관성을 강제할 수 없다 — 그래서 18+는 reconciler 안에 박힌 내장 `useSyncExternalStore`(렌더 동안 일관 스냅샷을 보장)가 필요하고, 이 패키지는 **내장 API가 있으면 그쪽을 쓰고 shim은 비활성**된다.

- **`useState` 슬롯 재활용.** 보통 `useRef`에 둘 가변 객체를 `useState` 슬롯에 끼워 훅 한 칸을 아낀다. setter는 값 전달용이 아니라 **순수 리렌더 트리거**로만 쓰고, 새 객체로 항등성 검사를 강제로 깬다.

- **검사 세 군데로 구독 틈 메우기.** render·layout·passive effect로 이어지는 구독 절차에는 두 개의 틈이 있고, 그 사이 mutation은 구독 핸들러가 못 잡는다. layout 검사①·구독 직전 검사②가 이 틈을 막아 **놓친 업데이트**를 복구한다(검사 발견 시 `forceUpdate`).

- **배칭은 소비자 책임.** shim에는 cross-renderer 배칭 API가 없다. 한 이벤트에서 여러 스토어가 바뀌면 구독 콜백이 각각 `forceUpdate`를 불러 리렌더가 쪼개질 수 있다. 소스 TODO가 이를 인정하며, 소비자가 구독 이벤트를 `unstable_batchedUpdates`로 감싸길 권한다.

  ```js
  // TODO: Because there is no cross-renderer API for batching updates, it's
  // up to the consumer of this library to wrap their subscription event
  // with unstable_batchedUpdates. ...
  ```

- **fork가 아니라 런타임/빌드 분기.** client·server는 파일이 둘이지만, 어느 쪽을 쓸지는 `useSyncExternalStoreShim.js`의 `isServerEnvironment` **런타임 값**으로 정해진다(파일 교체 fork 아님). `package.json`의 `exports`는 `./shim`의 `react-native` 조건만 별도 진입점(`shim/index.native.js`)으로 가른다 — 이쪽이 진짜 fork다. DEV 경고용 `React.startTransition !== undefined` 검사도 같은 파일에 있는데, 이는 useSyncExternalStore 없는 구식 18 alpha를 잡아내는 런타임 분기다.

- **`with-selector` 변형.** 선택자(selector)로 스토어의 일부만 구독하는 `useSyncExternalStoreWithSelector`는 이 shim 위에 얹히는 별도 모듈이다([README.md](README.md)의 목차 참고 — 이 챕터 범위 밖).

## 정리

client shim은 내장 API 없이 외부 스토어 구독을 **세 조각으로 재구성**한다. (1) 매 렌더 `getSnapshot()`을 직접 읽어 반환하고, (2) `useState` 슬롯에 숨긴 `inst` 가변 객체로 "마지막 커밋값"을 들고 있으며, (3) `useEffect`에서 `subscribe`로 구독해 변경 시 `forceUpdate`로 리렌더한다. 구독을 거는 사이의 틈(render→layout→passive)에서 놓칠 수 있는 mutation은 layout effect·구독 직전·구독 핸들러 **세 군데의 `checkIfSnapshotChanged`**가 메워 tearing과 missed update를 막는다. 이 모든 트릭은 "업데이트가 항상 동기"라는 전제 위에서만 안전하며, 동시성 렌더링이 필요한 18+에서는 reconciler 내장 API가 그 자리를 대신한다. server shim은 구독할 이유가 없어 `getSnapshot()` 한 번으로 끝나고, hydration 추적은 소비자에게 맡긴다.
