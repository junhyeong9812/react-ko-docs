# 03. with-selector 변형 — 셀렉터 메모이제이션과 동시성 안전성

> React 19.3.0 (main 브랜치) 기준 · `use-sync-external-store@1.7.0`
> 대상 소스: `packages/use-sync-external-store/src/useSyncExternalStoreWithSelector.js`

## 무엇을 / 왜

기본 `useSyncExternalStore`는 외부 스토어의 **스냅샷 전체**를 구독한다. 스토어가 바뀌면 컴포넌트가 리렌더되고, "스냅샷이 같은가"는 `getSnapshot()`이 반환한 값을 `Object.is`로 비교해 판정한다. 그런데 실제 컴포넌트는 보통 스토어의 **일부만** 본다. `{user, cart, theme}` 스토어에서 `theme`만 쓰는 컴포넌트는 `cart`가 바뀔 때마다 불필요하게 리렌더된다.

`useSyncExternalStoreWithSelector`는 여기에 두 인자를 더해 이 문제를 푼다.

- `selector(snapshot) => selection` — 스냅샷에서 관심 있는 부분만 뽑아낸다.
- `isEqual?(a, b) => boolean` — 두 selection이 "개념적으로 같은지" 직접 정의한다. (예: 배열의 얕은 비교)

목표는 단순하다. **selection이 실질적으로 바뀌지 않았으면 리렌더하지 않는다(bailout).** 하지만 이걸 안전하게 구현하려면 두 가지 함정을 피해야 한다.

1. **selector를 매 비교마다 다시 부르면 비싸다.** 특히 selector가 매번 새 객체/배열을 만들면(`state => [...state.items]`) 참조가 항상 달라져 `Object.is`로는 영원히 같다고 판정할 수 없다. → 스냅샷별로 selection을 **메모이즈**해야 한다.
2. **동시성 렌더링에서는 같은 훅의 사본이 여러 개 동시에 존재할 수 있다.** 메모 상태를 `useRef`처럼 사본 간 공유되는 곳에 두면, 한 사본이 다른 사본의 캐시를 오염시킨다. → 메모 상태는 **각 메모 인스턴스에 갇힌 클로저 변수**여야 한다.

이 챕터는 이 파일이 `useMemo` 클로저로 1번을, 클로저의 지역성으로 2번을 동시에 해결하는 방식을 따라간다. 기본 훅 자체의 동작(tearing 방지·`useEffect` 검증 루프)은 [README.md](./README.md)와 기본 훅 챕터에 맡기고, 여기서는 "selector 계층이 그 위에 어떻게 얹히는가"에 집중한다.

## 핵심 모듈 / 상태

이 변형은 새 구독 메커니즘을 만들지 않는다. 대신 **selector로 감싼 `getSnapshot`을 합성**한 뒤, 그것을 그대로 기본 `useSyncExternalStore`에 넘긴다. 즉 selector 계층은 기본 훅 **위에 얹힌 어댑터**다.

```
   useSyncExternalStoreWithSelector(subscribe, getSnapshot,
                                    getServerSnapshot, selector, isEqual)
        │
        │  ┌─────────────────────────────────────────────────────────┐
        │  │ instRef : useRef<Inst>      "직전에 렌더된 selection"     │
        │  │   { hasValue, value }       (렌더 간 유지 · useEffect로  │
        │  │                              커밋 후 갱신)                │
        │  └─────────────────────────────────────────────────────────┘
        │
        │  ┌─────────────────────────────────────────────────────────┐
        │  │ useMemo([getSnapshot, getServerSnapshot,                  │
        │  │          selector, isEqual])                              │
        │  │   ── 이 클로저 안에 갇힌 지역 변수 ──                     │
        │  │      hasMemo, memoizedSnapshot, memoizedSelection         │
        │  │   → memoizedSelector(nextSnapshot)                        │
        │  │   → getSnapshotWithSelector / getServerSnapshotWith…      │
        │  └───────────────────────────┬─────────────────────────────┘
        │                              │ (감싼 getSnapshot)
        ▼                              ▼
   const value = useSyncExternalStore(subscribe,
                                      getSelection,        ← 합성된 getSnapshot
                                      getServerSelection)
        │
        ▼
   useEffect(() => { inst.hasValue = true; inst.value = value }, [value])
   useDebugValue(value);  return value;
```

상태가 사는 **두 장소**를 구분하는 게 이 파일을 읽는 열쇠다.

- `inst` (`useRef`) — **렌더 사이를 가로질러** "마지막으로 화면에 커밋된 selection"을 기억한다. `useEffect`에서만 갱신되므로, 실제로 커밋이 성공한 값만 들어온다.
- `hasMemo`/`memoizedSnapshot`/`memoizedSelection` (`useMemo` 클로저 지역 변수) — **이 메모 인스턴스 안에서만** "이번 스냅샷에 대한 selection 캐시"를 기억한다. 의존성 배열이 바뀌면 클로저가 통째로 새로 만들어지면서 캐시도 초기화된다.

## 동작 흐름

대표 시나리오: selector가 매번 새 배열을 만들고, `isEqual`로 얕은 비교를 한다고 하자. 스토어가 한 번 갱신될 때 `memoizedSelector`가 어떤 경로를 타는지 본다.

```
 store가 바뀜 → React가 getSelection() 호출
        │
        ▼
 memoizedSelector(nextSnapshot = getSnapshot())
        │
        ├─ hasMemo === false ?  (이 메모 인스턴스의 첫 호출)
        │     │ yes
        │     ▼
        │   hasMemo = true
        │   nextSelection = selector(nextSnapshot)        ← selector 1회 실행
        │   isEqual 있고 inst.hasValue 면:
        │     isEqual(inst.value, nextSelection) ?
        │        yes → memoizedSelection = inst.value      ← 직전 참조 재사용
        │              return inst.value                   ┄ 리렌더 회피
        │        no  → memoizedSelection = nextSelection
        │              return nextSelection
        │
        └─ hasMemo === true ?  (같은 메모 인스턴스의 재호출)
              │
              ▼
            is(prevSnapshot, nextSnapshot) ?               ← 스냅샷 동일?
               │ yes → return prevSelection                ┄ selector 호출 X
               │ no
               ▼
            nextSelection = selector(nextSnapshot)         ← selector 실행
            isEqual 있고 isEqual(prevSelection, nextSelection) ?
               │ yes → memoizedSnapshot = nextSnapshot     ← 스냅샷만 갱신
               │       return prevSelection                ┄ bailout(참조 보존)
               │ no
               ▼
            memoizedSnapshot = nextSnapshot
            memoizedSelection = nextSelection
            return nextSelection
```

이 흐름의 핵심은 **두 종류의 "같음"을 다르게 처리**한다는 점이다.

- **스냅샷이 같음** (`is(prevSnapshot, nextSnapshot)`): selector를 아예 부르지 않고 이전 selection을 그대로 돌려준다. selector 호출 비용 자체를 없앤다.
- **스냅샷은 다르지만 selection이 같음** (`isEqual(prevSelection, nextSelection)`): selector는 불렀지만(새 스냅샷이니 불가피), 결과가 개념적으로 같으니 **이전 selection 참조**를 돌려준다. 이게 React에게 "값이 안 바뀌었다"고 신호해 리렌더를 막는다.

두 번째 경우에 `memoizedSnapshot`만 새 스냅샷으로 갱신하는 한 줄(`memoizedSnapshot = nextSnapshot`)이 미묘하지만 중요하다. selection 참조는 옛것을 유지하되, 스냅샷 포인터는 최신으로 옮겨 **낡은 스냅샷 객체가 GC되지 못하고 계속 살아 있는 것을 막는다.** 소스 주석이 정확히 이 의도를 적어 둔다.

## 핵심 함수

### `memoizedSelector` — 스냅샷별 selection 캐시

`useMemo` 콜백 안에서 만들어지는 이 클로저가 이 파일의 심장이다. 먼저 클로저가 잡는 지역 변수와 그 선언 위치의 주석을 보자.

```js
const [getSelection, getServerSelection] = useMemo(() => {
  // Track the memoized state using closure variables that are local to this
  // memoized instance of a getSnapshot function. Intentionally not using a
  // useRef hook, because that state would be shared across all concurrent
  // copies of the hook/component.
  let hasMemo = false;
  let memoizedSnapshot;
  let memoizedSelection: Selection;
  const memoizedSelector = (nextSnapshot: Snapshot) => {
```

주석이 설계 의도를 그대로 말한다. **`useRef`를 일부러 쓰지 않는다.** ref는 한 fiber에 하나뿐이라 동시성 렌더링에서 같은 컴포넌트의 여러 사본이 공유한다. 반면 `useMemo` 콜백은 의존성이 바뀔 때마다 새로 실행되어 **새 클로저(=새 `hasMemo`/`memoizedSnapshot`/`memoizedSelection`)**를 만든다. 즉 메모 캐시는 "이 `getSnapshot` 인스턴스"에 갇혀, 다른 렌더 사본의 캐시를 건드리지 않는다.

첫 호출 분기(`!hasMemo`)는 캐시가 비어 있을 때다.

```js
if (!hasMemo) {
  // The first time the hook is called, there is no memoized result.
  hasMemo = true;
  memoizedSnapshot = nextSnapshot;
  const nextSelection = selector(nextSnapshot);
  if (isEqual !== undefined) {
    // Even if the selector has changed, the currently rendered selection
    // may be equal to the new selection. We should attempt to reuse the
    // current value if possible, to preserve downstream memoizations.
    if (inst.hasValue) {
      const currentSelection = inst.value;
      if (isEqual(currentSelection, nextSelection)) {
        memoizedSelection = currentSelection;
        return currentSelection;
      }
    }
  }
  memoizedSelection = nextSelection;
  return nextSelection;
}
```

여기서 `useMemo` 클로저(지역)와 `inst`(ref, 렌더 간 유지)가 협력한다. 의존성 배열에 `selector`나 `isEqual`이 들어 있으므로, **selector 함수가 인라인으로 새로 만들어져 바뀌면 `useMemo`가 새 클로저를 만들고 `hasMemo`는 다시 `false`**가 된다. 그러면 selection을 새로 계산하게 되는데, 그 결과가 직전에 커밋된 `inst.value`와 `isEqual`로 같다면 **새 참조 대신 옛 참조(`inst.value`)를 돌려준다.** 주석대로 "하위 메모이제이션(예: `React.memo`로 감싼 자식)을 보존"하기 위해서다. selector 함수가 매 렌더 새로 생성돼도 결과가 같으면 자식이 리렌더되지 않는다.

재호출 분기(`hasMemo === true`)는 같은 메모 인스턴스가 두 번째 이후 불릴 때다.

```js
const prevSnapshot: Snapshot = memoizedSnapshot as any;
const prevSelection: Selection = memoizedSelection as any;

if (is(prevSnapshot, nextSnapshot)) {
  // The snapshot is the same as last time. Reuse the previous selection.
  return prevSelection;
}

const nextSelection = selector(nextSnapshot);

if (isEqual !== undefined && isEqual(prevSelection, nextSelection)) {
  // The snapshot still has changed, so make sure to update to not keep
  // old references alive
  memoizedSnapshot = nextSnapshot;
  return prevSelection;
}

memoizedSnapshot = nextSnapshot;
memoizedSelection = nextSelection;
return nextSelection;
```

위 동작 흐름도의 오른쪽 절반이 이 코드다. `is`(= `Object.is`)로 스냅샷 동일성을 먼저 싸게 검사해 selector 호출을 건너뛰고, 스냅샷이 달라졌을 때만 selector를 부른 뒤 `isEqual`로 bailout을 판정한다. 테스트 `'memoized selectors are only called once per update'`가 이 경로를 검증한다 — selector가 렌더 중 바뀌지 않으면 업데이트당 한 번만 실행된다.

### `getSnapshotWithSelector` / `getServerSnapshotWithSelector` — 합성

```js
const maybeGetServerSnapshot =
  getServerSnapshot === undefined ? null : getServerSnapshot;
const getSnapshotWithSelector = () => memoizedSelector(getSnapshot());
const getServerSnapshotWithSelector =
  maybeGetServerSnapshot === null
    ? undefined
    : () => memoizedSelector(maybeGetServerSnapshot());
return [getSnapshotWithSelector, getServerSnapshotWithSelector];
}, [getSnapshot, getServerSnapshot, selector, isEqual]);
```

selector 계층의 출력은 결국 **"selector를 통과시킨 새 `getSnapshot`"** 두 개다(클라이언트용·서버용). 둘 다 `memoizedSelector`를 거치므로 메모이제이션이 자동으로 끼어든다. `getServerSnapshot`이 없으면 서버 버전은 `undefined`로 둬서 기본 훅이 SSR 경로를 타지 않게 한다. 의존성 배열 `[getSnapshot, getServerSnapshot, selector, isEqual]`이 바로 "이 중 하나라도 바뀌면 메모 캐시를 버린다"는 계약이다.

### `useSyncExternalStore` 위임 + `useEffect` 동기화

```js
const value = useSyncExternalStore(
  subscribe,
  getSelection,
  getServerSelection,
);

useEffect(() => {
  // $FlowFixMe[incompatible-type] changing the variant using mutation isn't supported
  inst.hasValue = true;
  // $FlowFixMe[incompatible-type]
  inst.value = value;
}, [value]);
```

합성한 `getSelection`을 기본 [`useSyncExternalStore`](./README.md)에 넘기면, tearing 방지·구독·`getServerSnapshot` SSR 처리는 전부 기본 훅이 담당한다. 이 변형이 추가로 하는 일은 `useEffect` 한 개뿐 — **커밋이 성공한 뒤** `inst`에 최종 `value`를 적는다. 의존성이 `[value]`이므로 selection이 실제로 바뀐 커밋에서만 갱신된다. 이 `inst.value`가 다음 렌더에서 첫 호출 분기의 "직전 selection 참조 재사용" 비교 대상이 된다. 즉 `useRef`(커밋된 값)와 `useMemo` 클로저(렌더 중 캐시)가 역할을 나눠 가진다.

## 설계 포인트 / 확장점

- **메모 상태의 두 계층 분리.** "이 메모 인스턴스 안의 캐시"(`useMemo` 클로저)와 "커밋 간 유지되는 마지막 selection"(`useRef`)을 분리한 것이 핵심 설계다. 전자는 동시성 사본 격리를 위해 클로저여야 하고, 후자는 렌더를 가로질러야 하므로 ref여야 한다. 둘을 섞으면(예: 캐시까지 ref에 두면) 동시성에서 사본 간 오염이 난다.
- **`useRef`를 의도적으로 회피.** 보통 "렌더 간 가변 상태"는 ref로 잡지만, 여기서는 selector 캐시를 ref에 두는 게 **버그**다. 주석이 명시하듯 ref는 동시 렌더 사본이 공유하기 때문. 이건 동시성 모드에서 "렌더는 순수해야 하고, 사본별 상태는 격리돼야 한다"는 React 규칙의 구체적 적용 사례다.
- **두 단계 bailout.** ① `Object.is`로 스냅샷 비교(싸다, selector 안 부름) → ② `isEqual`로 selection 비교(selector는 불렀지만 참조 보존). 비싼 비교를 뒤로 미루는 전형적인 빠른 경로/느린 경로 구조다.
- **참조 보존이 곧 성능.** bailout은 단지 "이 컴포넌트의 리렌더 회피"에 그치지 않는다. 옛 selection **참조를 그대로** 돌려주므로, 그 값을 prop으로 받는 `React.memo` 자식들도 연쇄적으로 리렌더를 건너뛴다. 테스트 `'compares selection to rendered selection even if selector changes'`가 인라인 selector + 얕은 비교로 자식 리스트가 통째로 스킵되는 것을 보여준다.
- **fork가 아니라 합성.** 이 변형은 환경별 교체본(fork)이 아니라 기본 훅을 호출하는 **별도 진입점**이다. OSS 빌드에서 `with-selector` 진입점(`packages/use-sync-external-store/with-selector.js`)이 이 `src/useSyncExternalStoreWithSelector.js`를 그대로 재노출한다. 한편 `use-sync-external-store/shim/with-selector`는 같은 selector 로직을 **shim 버전 기본 훅** 위에 합성해 React 16/17에서도 동작시킨다 — selector 계층 코드는 공유하고 바닥의 `useSyncExternalStore`만 갈아끼우는 구조다. (shim 자체는 기본 훅 챕터 참고.)
- **`named import`를 피하는 이유.** 파일 상단 `const {useRef, useEffect, useMemo, useDebugValue} = React;` 주석대로, Rollup의 CommonJS interop 동적 디스패치 때문에 named import를 일부러 안 쓴다. 동작 의미와 무관한 빌드상의 제약이다.

## 정리

`useSyncExternalStoreWithSelector`는 기본 `useSyncExternalStore` 위에 **selector + isEqual 어댑터**를 얹은 합성 훅이다. `useMemo` 클로저가 `selector`로 감싼 새 `getSnapshot`을 만들고, 그 클로저 안 지역 변수(`hasMemo`/`memoizedSnapshot`/`memoizedSelection`)로 스냅샷별 selection을 캐시한다. 캐시를 `useRef`가 아니라 클로저에 둔 것은, 동시성 렌더링에서 같은 훅의 여러 사본이 ref를 공유해 서로의 캐시를 오염시키는 것을 막기 위해서다. 비교는 두 단계 — `Object.is`로 스냅샷이 같으면 selector조차 안 부르고, 스냅샷은 달라도 `isEqual`로 selection이 같으면 **이전 참조를 보존해** 리렌더와 하위 메모이제이션을 함께 건너뛴다(이때 스냅샷 포인터만 갱신해 낡은 객체를 놓아준다). 커밋된 최종 selection은 `useEffect`로 `inst`에 적어, 다음 렌더의 참조 재사용 비교 기준으로 삼는다.
