# 02. ReactFreshRuntime — family 등록, 시그니처 비교, 상태 보존 리프레시

> React 19.3.0 (main 브랜치) 기준 · 소스: `packages/react-refresh/src/ReactFreshRuntime.js`

## 무엇을 / 왜

Fast Refresh(빠른 새로고침)는 컴포넌트 코드를 편집해 저장했을 때, **페이지를 새로 고치지 않고도 화면을 갱신하면서 가능하면 컴포넌트의 state를 보존**하는 기능이다. 입력 폼에 절반쯤 타이핑해둔 상태에서 그 폼 컴포넌트의 JSX를 고쳐도, 입력값이 날아가지 않는 경험이 여기서 나온다.

그런데 React 자신은 "코드가 편집되었다"는 사실을 모른다. 모듈은 번들러(webpack·Vite 등)가 교체해 다시 평가하고, "이 새 함수가 사실 아까 그 컴포넌트의 새 버전이다"라는 연결 정보는 컴파일 단계에서 만들어진다. 그 일을 하는 것이 [01장](README.md)에서 다룬 `react-refresh/babel` 플러그인이다. Babel은 컴포넌트마다 두 종류의 호출을 코드에 주입한다.

- `register(Component, "모듈경로 컴포넌트이름")` — "이 함수는 이런 안정 ID를 가진 컴포넌트다"
- `_s(Component, "Hook 호출 시그니처", forceReset?, () => [customHooks])` — "이 컴포넌트가 부르는 Hook 순서는 이렇다"

이 챕터는 **그 주입된 호출이 런타임에서 실제로 무슨 일을 하는가**를 다룬다. `register`가 type을 안정 ID 기반의 `Family`로 묶는 과정, 시그니처를 비교해 "재렌더(state 보존) vs 재마운트(state 폐기)"를 판정하는 로직, `performReactRefresh`가 모은 변경 집합을 reconciler 헬퍼로 흘려보내는 흐름, 그리고 `injectIntoGlobalHook`이 DevTools 전역 훅을 가로채 root들을 추적하는 경계를 차례로 본다.

가장 먼저 짚을 한 줄은 파일 맨 위에 있다.

```js
if (!__DEV__) {
  throw new Error(
    'React Refresh runtime should not be included in the production bundle.',
  );
}
```

이 런타임은 **개발 빌드 전용**이다. 모든 export 함수가 `if (__DEV__)`로 감싸여 있고, production에서 호출되면 던진다. Fast Refresh는 프로덕션 코드 경로에 전혀 들어가지 않는다.

## 핵심 타입 / 모듈

런타임은 몇 개의 모듈 전역 자료구조로 모든 상태를 들고 있다. 이름과 역할만 잡으면 이후 흐름이 보인다.

```
┌───────────────────────────────────────────────────────────────────────┐
│  [type ↔ family 장부]                                                   │
│   allFamiliesByID   : Map<string, Family>     persistentID → Family     │
│   allFamiliesByType : WeakMap<type, Family>   모든 등록된 type → Family  │
│   updatedFamiliesByType : WeakMap<type,Family> "실제 편집된" type만      │
│                          ← 이 맵만 React(reconciler)가 읽는다            │
│                                                                         │
│  [시그니처 장부]                                                        │
│   allSignaturesByType : WeakMap<type, Signature>  Hook 순서 지문        │
│                                                                         │
│  [편집 대기열]                                                          │
│   pendingUpdates : Array<[Family, nextType]>   performReactRefresh마다 비움 │
│                                                                         │
│  [reconciler / root 추적]  ← injectIntoGlobalHook이 채운다              │
│   helpersByRendererID : Map<rendererID, {scheduleRefresh,              │
│                              scheduleRoot, setRefreshHandler}>          │
│   helpersByRoot       : Map<FiberRoot, helpers>                        │
│   mountedRoots        : Set<FiberRoot>   현재 마운트된 root             │
│   failedRoots         : Set<FiberRoot>   에러로 죽은 root (편집 시 재시도)│
│   rootElements        : WeakMap<root, ReactNodeList>  마지막 렌더 element│
└───────────────────────────────────────────────────────────────────────┘
```

`Family`는 놀랄 만큼 단순하다. `react-reconciler/src/ReactFiberHotReloading.js`에 정의돼 있다.

```js
export type Family = {
  current: any,
};
```

`Family`는 **"같은 컴포넌트의 여러 버전을 가리키는 안정된 손잡이"**다. 편집 전 함수와 편집 후 함수는 자바스크립트 객체로는 서로 다른 값이지만, 둘 다 같은 `Family`에 묶이고 `family.current`가 항상 "지금의 최신 버전"을 가리킨다. reconciler는 fiber에 박힌 옛 type을 이 family로 해석해(resolve) 최신 type으로 바꿔치기한다.

`Signature`는 이 파일의 로컬 타입으로, Hook 호출 순서의 "지문"이다.

```js
type Signature = {
  ownKey: string,
  forceReset: boolean,
  fullKey: string | null, // Contains keys of nested Hooks. Computed lazily.
  getCustomHooks: () => Array<Function>,
};
```

- `ownKey` — Babel이 만든 문자열. 컴포넌트가 부른 내장 Hook들을 인코딩한다 (예: `"useState{[foo, setFoo]}(0)"`).
- `forceReset` — `@refresh reset` 같은 신호로 "무조건 재마운트하라"가 켜졌는지.
- `fullKey` — `ownKey`에 **중첩된 커스텀 Hook들의 시그니처까지 합친** 최종 지문. 비싸므로 지연 계산하고 캐싱한다(`null`이면 아직 미계산).
- `getCustomHooks` — 이 컴포넌트가 호출하는 커스텀 Hook 함수들을 돌려주는 게으른 함수.

## 동작 흐름 — 저장 한 번에 일어나는 일

번들러가 편집된 모듈을 교체 평가하면, 주입된 `register`/`_s` 호출이 먼저 실행돼 장부를 갱신하고, 그다음 번들러 런타임(예: `react-refresh/runtime`의 통합 코드)이 `performReactRefresh`를 부른다. 전체 그림은 이렇다.

```
 [편집·저장] → 번들러가 모듈 재평가
      │
      ▼
 register(NewComp, "App.js Foo")     _s(NewComp, "useState{}…", …)
      │  같은 ID에 family 이미 있음        │  allSignaturesByType.set(NewComp, sig)
      │  → pendingUpdates.push(             │
      │       [family, NewComp])            │
      ▼                                     ▼
 ┌──────────────────── performReactRefresh() ────────────────────┐
 │ pendingUpdates 비우고 [family, nextType] 마다:                 │
 │   prevType = family.current                                    │
 │   updatedFamiliesByType.set(prevType, family)  ← React가 읽음  │
 │   updatedFamiliesByType.set(nextType, family)                  │
 │   family.current = nextType                                    │
 │                                                                │
 │   canPreserveStateBetween(prevType, nextType) ?                │
 │     ├ true  → updatedFamilies.add(family)   (재렌더·state 보존)│
 │     └ false → staleFamilies.add(family)     (재마운트·state 폐기)│
 │                                                                │
 │ update = { updatedFamilies, staleFamilies }                    │
 │                                                                │
 │ helpersByRendererID.forEach → setRefreshHandler(resolveFamily) │
 │                                                                │
 │ failedRoots 스냅샷 → 각 root: scheduleRoot(root, element) (재시도)│
 │ mountedRoots 스냅샷 → 각 root: scheduleRefresh(root, update)   │
 └────────────────────────────┬───────────────────────────────────┘
                              │ (DevTools 전역 훅으로 주입된 reconciler 함수)
                              ▼
            react-reconciler/ReactFiberHotReloading.js
            scheduleRefresh → resolveFamily로 fiber type 교체 → 동기 렌더
            (자세한 reconciler 동작은 03장에서)
```

핵심은 두 단계가 **분리**되어 있다는 점이다. `register`/`_s`는 단지 장부에 기록만 한다 — "이 시점에는 reconciliation에 아무 영향이 없다"고 소스 주석이 못 박는다. 실제로 화면을 흔드는 것은 오직 `performReactRefresh` 한 번의 호출이다.

## 핵심 함수

### `register` — type을 persistentID 기반 Family로 묶기

```js
export function register(type: any, id: string): void {
  if (__DEV__) {
    if (type === null) {
      return;
    }
    if (typeof type !== 'function' && typeof type !== 'object') {
      return;
    }

    // Ignore anything but the first registration for each type.
    if (allFamiliesByType.has(type)) {
      return;
    }
    // Create family or remember to update it.
    let family = allFamiliesByID.get(id);
    if (family === undefined) {
      family = {current: type};
      allFamiliesByID.set(id, family);
    } else {
      pendingUpdates.push([family, type]);
    }
    allFamiliesByType.set(type, family);
```

`id`는 Babel이 만든 안정적인 문자열(대략 "모듈 경로 + export 이름")이다. 같은 컴포넌트를 편집해도 이 id는 변하지 않는다 — 바로 이 불변성이 "옛 함수와 새 함수가 같은 컴포넌트"라는 동일성을 잇는 끈이다.

로직은 두 갈래다.

- **id를 처음 본다** → 새 `Family`를 만들어 `{current: type}`으로 시작하고 `allFamiliesByID`에 등록한다. 이게 컴포넌트의 첫 등장(초기 로드)이다.
- **id에 이미 family가 있다** → 같은 컴포넌트의 **새 버전이 등장한 것**이다. 곧장 바꾸지 않고 `pendingUpdates`에 `[family, type]` 튜플로 쌓아둔다. 실제 교체는 `performReactRefresh`가 한다.

`allFamiliesByType.has(type)` 가드는 "같은 type 객체는 한 번만 등록"한다. HOC가 캐시된 컴포넌트를 반환하는 경우 같은 type이 두 번 들어올 수 있는데, 그때 첫 등록만 인정한다는 주석이 붙어 있다.

마지막으로 래퍼 타입을 재귀 등록한다.

```js
    // Visit inner types because we might not have registered them.
    if (typeof type === 'object' && type !== null) {
      switch (getProperty(type, '$$typeof')) {
        case REACT_FORWARD_REF_TYPE:
          register(type.render, id + '$render');
          break;
        case REACT_MEMO_TYPE:
          register(type.type, id + '$type');
          break;
      }
    }
```

`forwardRef`는 안쪽 `render` 함수를, `memo`는 감싼 `type`을 각각 별도 id(`...$render`, `...$type`)로 등록한다. 래퍼 자체와 내부 구현이 모두 family를 갖게 되어, 어느 쪽이 편집돼도 추적된다. `getProperty`는 `try/catch`로 감싼 안전한 속성 접근이다 — 악의적 getter나 Proxy가 던져도 런타임이 죽지 않게 한다.

### `setSignature` + `computeFullKey` — Hook 순서의 지문 만들기

`_s(...)`가 인자와 함께 불리면 결국 `setSignature`에 도달한다.

```js
export function setSignature(type, key, forceReset = false, getCustomHooks) {
  if (__DEV__) {
    if (!allSignaturesByType.has(type)) {
      allSignaturesByType.set(type, {
        forceReset,
        ownKey: key,
        fullKey: null,
        getCustomHooks: getCustomHooks || (() => []),
      });
    }
```

type마다 `Signature`를 등록하되 `fullKey`는 `null`로 둔다 — 아직 계산하지 않는다. `register`와 똑같이 `forwardRef`/`memo`의 내부 타입도 같은 key로 재귀 서명한다.

지문의 본체는 `computeFullKey`다. `ownKey`만으로는 부족하다 — 컴포넌트가 부르는 **커스텀 Hook이 내부에서 어떤 Hook을 부르는지**까지 같아야 Hook 순서가 보존되기 때문이다.

```js
function computeFullKey(signature: Signature): string {
  if (signature.fullKey !== null) {
    return signature.fullKey;   // 캐시된 결과
  }

  let fullKey: string = signature.ownKey;
  let hooks;
  try {
    hooks = signature.getCustomHooks();
  } catch (err) {
    // ... 게으른 초기화가 던지는 엣지 케이스
    signature.forceReset = true;
    signature.fullKey = fullKey;
    return fullKey;
  }

  for (let i = 0; i < hooks.length; i++) {
    const hook = hooks[i];
    if (typeof hook !== 'function') {
      signature.forceReset = true;   // 뭔가 잘못됨 → 재마운트로
      signature.fullKey = fullKey;
      return fullKey;
    }
    const nestedHookSignature = allSignaturesByType.get(hook);
    if (nestedHookSignature === undefined) {
      // 서명 없음 = 라이브러리 Hook. 세션 중 안 바뀐다고 가정하고 건너뜀.
      continue;
    }
    const nestedHookKey = computeFullKey(nestedHookSignature);
    if (nestedHookSignature.forceReset) {
      signature.forceReset = true;
    }
    fullKey += '\n---\n' + nestedHookKey;
  }

  signature.fullKey = fullKey;
  return fullKey;
}
```

`ownKey`에서 시작해, 이 컴포넌트가 쓰는 커스텀 Hook들의 `fullKey`를 **재귀적으로 이어 붙인** 한 문자열을 만든다. 몇 가지 결정이 중요하다.

- **지연 + 캐싱**: `fullKey`가 이미 있으면 즉시 반환한다. 그리고 `getCustomHooks`를 게으르게 부르는 이유는, 인라인 `require`를 모듈 평가 순서에 끼워 넣지 않기 위해서다(아래 `createSignatureFunctionForTransform` 참고).
- **서명 없는 Hook은 건너뛴다**: 사용자 소스에 없는(예: 라이브러리) Hook은 시그니처가 없다. 이런 건 세션 중 바뀌지 않는다고 보고 무시한다.
- **이상 상황은 `forceReset`**: `getCustomHooks`가 던지거나, Hook이 함수가 아니거나, 중첩 Hook이 `forceReset`이면 전부 "비교를 포기하고 재마운트"로 수렴시킨다. **모르면 안전하게 재마운트**가 일관된 원칙이다.

### `haveEqualSignatures` + `canPreserveStateBetween` — 재렌더 vs 재마운트 판정

두 함수가 "state를 살릴 수 있는가"라는 최종 판단을 내린다.

```js
function haveEqualSignatures(prevType: any, nextType: any) {
  const prevSignature = allSignaturesByType.get(prevType);
  const nextSignature = allSignaturesByType.get(nextType);

  if (prevSignature === undefined && nextSignature === undefined) {
    return true;   // 둘 다 서명 없음 → 같다고 본다
  }
  if (prevSignature === undefined || nextSignature === undefined) {
    return false;  // 한쪽만 서명 → 달라짐
  }
  if (computeFullKey(prevSignature) !== computeFullKey(nextSignature)) {
    return false;  // Hook 순서 지문이 다름
  }
  if (nextSignature.forceReset) {
    return false;  // 강제 리셋 지정
  }

  return true;
}
```

핵심은 `computeFullKey(prev) !== computeFullKey(next)` 한 줄이다. 편집 전후의 Hook 호출 지문이 다르면 — 즉 `useState`를 하나 추가했다거나 Hook 순서가 바뀌었다면 — `false`다. Hook은 호출 순서로 식별되므로, 순서가 바뀐 채 기존 state를 재사용하면 값이 엉뚱한 Hook에 들어간다. 그래서 이 경우 state를 버리고 재마운트해야 한다.

그 위에 `canPreserveStateBetween`이 한 겹을 더 씌운다.

```js
function isReactClass(type: any) {
  return type.prototype && type.prototype.isReactComponent;
}

function canPreserveStateBetween(prevType: any, nextType: any) {
  if (isReactClass(prevType) || isReactClass(nextType)) {
    return false;
  }
  if (haveEqualSignatures(prevType, nextType)) {
    return true;
  }
  return false;
}
```

**클래스 컴포넌트는 항상 재마운트**한다(`false`). 클래스는 Hook 시그니처로 안전성을 보장할 수 없기 때문이다. 함수 컴포넌트만 시그니처가 같으면 state를 보존하는 재렌더 대상이 된다. 이 boolean 하나가 `performReactRefresh`에서 family를 `updatedFamilies`(재렌더)와 `staleFamilies`(재마운트) 중 어디에 넣을지 가른다.

### `performReactRefresh` — 변경을 모아 reconciler로 흘려보내기

이 함수가 런타임의 오케스트레이터다. 앞에서 본 모든 장부를 읽어 reconciler에 한 번에 지시한다.

```js
export function performReactRefresh(): RefreshUpdate | null {
  // ... __DEV__ 체크
  if (pendingUpdates.length === 0) {
    return null;
  }
  if (isPerformingRefresh) {
    return null;          // 재진입 방지
  }

  isPerformingRefresh = true;
  try {
    const staleFamilies = new Set<Family>();
    const updatedFamilies = new Set<Family>();

    const updates = pendingUpdates;
    pendingUpdates = [];
    updates.forEach(([family, nextType]) => {
      const prevType = family.current;
      updatedFamiliesByType.set(prevType, family);
      updatedFamiliesByType.set(nextType, family);
      family.current = nextType;

      if (canPreserveStateBetween(prevType, nextType)) {
        updatedFamilies.add(family);
      } else {
        staleFamilies.add(family);
      }
    });
```

먼저 `pendingUpdates`를 통째로 꺼내 비운다. 각 `[family, nextType]`에 대해:

1. **두 type을 모두 `updatedFamiliesByType`에 등록한다.** 이 맵이 reconciler가 읽는 유일한 맵이다(`resolveFamily`가 이걸 본다). 옛 type(`prevType`)과 새 type(`nextType`)을 다 넣는 이유는, 트리 곳곳의 fiber가 둘 중 어느 버전을 들고 있든 family로 해석되게 하기 위해서다.
2. `family.current = nextType`으로 "최신"을 갱신한다.
3. `canPreserveStateBetween`으로 `updatedFamilies` 또는 `staleFamilies`에 분류한다.

```js
    const update: RefreshUpdate = {
      updatedFamilies, // Families that will re-render preserving state
      staleFamilies,   // Families that will be remounted
    };

    helpersByRendererID.forEach(helpers => {
      helpers.setRefreshHandler(resolveFamily);
    });
```

분류 결과를 `RefreshUpdate`로 묶고, 모든 reconciler에 `setRefreshHandler(resolveFamily)`를 건다. `resolveFamily`는 `updatedFamiliesByType.get(type)`을 돌려주는 짧은 함수다 — reconciler가 fiber type을 family로 해석할 때 부르는 콜백이다. 주석대로 root가 하나도 없어도 핸들러는 걸어둔다. 그래야 이후 새로 마운트되는 root도 곧장 해석을 쓴다.

마지막으로 root들에 실제 작업을 지시한다.

```js
    // 스냅샷 — 커밋 중에 mounted/failed 집합이 변형될 수 있어 복사본으로 순회
    const failedRootsSnapshot = cloneSet(failedRoots);
    const mountedRootsSnapshot = cloneSet(mountedRoots);
    const helpersByRootSnapshot = cloneMap(helpersByRoot);

    failedRootsSnapshot.forEach(root => {
      const helpers = helpersByRootSnapshot.get(root);
      // ...
      const element = rootElements.get(root);
      try {
        helpers.scheduleRoot(root, element);   // 죽었던 root를 마지막 element로 재마운트
      } catch (err) { /* 첫 에러만 기억, 나머지 root는 계속 시도 */ }
    });
    mountedRootsSnapshot.forEach(root => {
      const helpers = helpersByRootSnapshot.get(root);
      // ...
      try {
        helpers.scheduleRefresh(root, update);  // 살아있는 root를 갱신
      } catch (err) { /* 동상 */ }
    });
    if (didError) {
      throw firstError;
    }
    return update;
  } finally {
    isPerformingRefresh = false;
  }
}
```

두 종류의 root를 다르게 다룬다.

- **`failedRoots`** (이전 편집에서 에러로 죽은 root): 마지막으로 렌더했던 `element`를 들고 `scheduleRoot`로 **처음부터 다시 마운트**를 시도한다. 편집으로 버그가 고쳐졌다면 화면이 되살아난다.
- **`mountedRoots`** (정상 마운트된 root): `scheduleRefresh(root, update)`로 family 교체 기반 갱신을 지시한다.

집합을 그대로 순회하지 않고 `cloneSet`/`cloneMap`으로 **스냅샷을 떠서 도는** 이유가 주석에 분명하다 — `scheduleRoot`/`scheduleRefresh`는 동기적으로 커밋을 일으키고, 그 커밋이 `mountedRoots`/`failedRoots`를 다시 건드린다(예: 실패한 root 복구가 또 다른 root를 실패 목록에 올려 무한 루프). 스냅샷은 이 자기 변형(self-mutation) 사고를 막는다. 또 한 root가 던져도 `try/catch`로 첫 에러만 기억하고 **나머지 root는 계속 시도**한 뒤, 끝에서 첫 에러를 다시 던진다.

`scheduleRefresh`/`scheduleRoot`의 reconciler 쪽 구현(`ReactFiberHotReloading.js`)은 fiber 트리를 순회하며 family로 type을 바꿔치우고 동기 렌더를 돌린다 — 그 내부는 03장에서 다룬다. 이 챕터의 경계는 "런타임이 무엇을 모아서 어떤 헬퍼에 넘기는가"까지다.

### `injectIntoGlobalHook` — DevTools 전역 훅 monkeypatch로 reconciler·root 추적

`performReactRefresh`가 부르는 `helpersByRendererID`·`mountedRoots`·`failedRoots`는 누가 채우는가? `injectIntoGlobalHook`이다. 이 함수가 **react-refresh 런타임과 reconciler·DevTools 사이의 통합 경계** 그 자체다.

```js
export function injectIntoGlobalHook(globalObject: any): void {
  if (__DEV__) {
    let hook = globalObject.__REACT_DEVTOOLS_GLOBAL_HOOK__;
    if (hook === undefined) {
      // DevTools 확장이 없으면 우리가 직접 최소 훅을 깐다
      let nextID = 0;
      globalObject.__REACT_DEVTOOLS_GLOBAL_HOOK__ = hook = {
        renderers: new Map(),
        supportsFiber: true,
        inject: injected => nextID++,
        onScheduleFiberRoot: (id, root, children) => {},
        onCommitFiberRoot: (id, root, maybePriorityLevel, didError) => {},
        onCommitFiberUnmount() {},
      };
    }
```

React reconciler는 원래부터 자기 생애 이벤트를 `window.__REACT_DEVTOOLS_GLOBAL_HOOK__`이라는 전역 객체에 보고한다 — DevTools 확장이 이걸 통해 트리를 들여다본다. react-refresh는 **새 채널을 만들지 않고, 이미 있는 이 훅에 자기 로직을 끼워 넣는다.** DevTools 확장이 깔려 있으면 그 훅을, 없으면 직접 최소 스텁 훅을 설치한다. 주석이 강조하듯 이 호출은 **reconciler(react-dom)가 평가되기 전에** 일어나야 한다 — 그래야 reconciler가 훅을 발견하고 `inject`로 자신을 등록한다.

`isDisabled` 플래그가 켜진 훅(다른 도구가 shim한 경우)이면 Fast Refresh를 비활성화하고 빠진다.

그다음 세 함수를 가로챈다(monkeypatch). 첫째, `inject` — reconciler가 자기 헬퍼를 등록하는 통로다.

```js
    const oldInject = hook.inject;
    hook.inject = function (this: mixed, injected) {
      const id = oldInject.apply(this, arguments);
      if (
        typeof injected.scheduleRefresh === 'function' &&
        typeof injected.setRefreshHandler === 'function'
      ) {
        // This version supports React Refresh.
        helpersByRendererID.set(id, injected);
      }
      return id;
    };
    // 이미 주입된 renderer도 동일 처리 (ReactDOM이 먼저 초기화된 경우)
    hook.renderers.forEach((injected, id) => { /* 같은 검사 → helpersByRendererID.set */ });
```

reconciler가 자신을 주입할 때 함께 넘기는 객체에 `scheduleRefresh`/`setRefreshHandler`가 있으면(= Fast Refresh를 지원하는 reconciler 버전이면) 그 헬퍼를 `helpersByRendererID`에 저장한다. 이게 `performReactRefresh`가 root에 명령을 흘려보낼 때 쓰는 바로 그 헬퍼 맵이다. 이미 주입을 마친 reconciler가 있을 수도 있어(타이밍 이슈, facebook/react#17626) `hook.renderers`도 한 번 훑는다.

둘째·셋째, `onScheduleFiberRoot`와 `onCommitFiberRoot` — root의 생애를 추적한다.

```js
    const oldOnCommitFiberRoot = hook.onCommitFiberRoot;
    const oldOnScheduleFiberRoot = hook.onScheduleFiberRoot || (() => {});
    hook.onScheduleFiberRoot = function (id, root, children) {
      if (!isPerformingRefresh) {
        // 의도적으로 스케줄된 것(언마운트 포함)은 복구 시도 대상에서 빼고,
        // 마지막 element를 기억해 둔다 (재시도용)
        failedRoots.delete(root);
        if (rootElements !== null) {
          rootElements.set(root, children);
        }
      }
      return oldOnScheduleFiberRoot.apply(this, arguments);
    };
```

`onScheduleFiberRoot`는 root가 렌더를 예약할 때마다 불린다. 리프레시 중(`isPerformingRefresh`)이 아닌 "사용자가 의도적으로 일으킨 렌더"라면, 그때 넘어온 `children`(루트 element)을 `rootElements`에 저장해 둔다 — 나중에 root가 죽었을 때 `scheduleRoot`로 재마운트할 재료다.

```js
    hook.onCommitFiberRoot = function (id, root, maybePriorityLevel, didError) {
      const helpers = helpersByRendererID.get(id);
      if (helpers !== undefined) {
        helpersByRoot.set(root, helpers);

        const current = root.current;
        const alternate = current.alternate;
        // (DevTools backend의 로직을 그대로 복붙한 부분)
        if (alternate !== null) {
          const wasMounted =
            alternate.memoizedState != null &&
            alternate.memoizedState.element != null &&
            mountedRoots.has(root);
          const isMounted =
            current.memoizedState != null &&
            current.memoizedState.element != null;

          if (!wasMounted && isMounted) {
            mountedRoots.add(root);          // 새로 마운트
            failedRoots.delete(root);
          } else if (wasMounted && isMounted) {
            // 기존 root 업데이트 — 집합 변화 없음
          } else if (wasMounted && !isMounted) {
            mountedRoots.delete(root);        // 언마운트
            if (didError) {
              failedRoots.add(root);          // 에러로 죽음 → 편집 시 재시도
            } else {
              helpersByRoot.delete(root);
            }
          } else if (!wasMounted && !isMounted) {
            if (didError) {
              failedRoots.add(root);
            }
          }
        } else {
          mountedRoots.add(root);             // alternate 없음 = 첫 마운트
        }
      }
      return oldOnCommitFiberRoot.apply(this, arguments);
    };
```

`onCommitFiberRoot`는 커밋이 끝날 때마다 불린다. 여기서 root의 `current` fiber와 그 `alternate`의 `memoizedState.element` 유무를 비교해 **마운트/업데이트/언마운트** 상태 전이를 판정하고 `mountedRoots`·`failedRoots`를 갱신한다. 에러로 언마운트된 root는 `failedRoots`에 남겨, 다음 편집 때 `performReactRefresh`가 복구를 시도하게 한다. 주석은 이 판정 로직이 DevTools 백엔드의 코드와 **복붙 관계**임을 명시한다 — 한쪽을 리팩토링하면 다른 쪽도 맞춰야 한다는 경고다.

두 가로채기 모두 마지막에 `oldOn...apply(this, arguments)`로 **원래 훅(DevTools)을 그대로 호출**한다. react-refresh는 정보를 가로채 곁다리로 기록할 뿐, DevTools의 동작을 가로막지 않는다 — monkeypatch의 정석이다.

### `createSignatureFunctionForTransform` — Babel이 부르는 `_s` 만들기

Babel이 주입하는 `_s`가 실은 이 팩토리의 반환값이다. 컴포넌트(또는 HOC 체인)마다 클로저 하나가 만들어진다.

```js
export function createSignatureFunctionForTransform() {
  if (__DEV__) {
    let savedType: mixed;
    let hasCustomHooks: boolean;
    let didCollectHooks = false;
    return function <T>(type, key, forceReset, getCustomHooks): T | void {
      if (typeof key === 'string') {
        // 1) 인자 있는 호출 — 시그니처를 type에 부착
        if (!savedType) {
          savedType = type;
          hasCustomHooks = typeof getCustomHooks === 'function';
        }
        if (type != null &&
            (typeof type === 'function' || typeof type === 'object')) {
          setSignature(type, key, forceReset, getCustomHooks);
        }
        return type;
      } else {
        // 2) 인자 없는 호출 — 렌더 중 커스텀 Hook 수집 트리거 (한 번만)
        if (!didCollectHooks && hasCustomHooks) {
          didCollectHooks = true;
          collectCustomHooksForSignature(savedType);
        }
      }
    };
  }
  // ...
}
```

`_s`는 두 가지 방식으로 불린다(파일 하단 주석의 예시가 정확하다).

- **인자와 함께**(`_s(Hello, 'useState{…}', …)`): 모듈 평가 시점에 시그니처를 type에 붙인다. HOC 체인(`_s(hoc1(_s(hoc2(_s(fn)))))`)에서 여러 번 불릴 수 있어, `savedType`으로 가장 안쪽 실제 type을 기억한다. 그래도 래퍼까지 전부 `setSignature`로 서명한다(facebook/react#20417 회피).
- **인자 없이**(`_s()`): 컴포넌트 본문 안, 즉 **렌더 도중** 한 번 불린다. 이때 `collectCustomHooksForSignature`로 `getCustomHooks`를 실행해 커스텀 Hook 목록을 수집한다. 이 경로는 "매 렌더마다 도는 hot path"라 `didCollectHooks` 플래그로 첫 호출만 일하게 한다.

왜 수집을 모듈 평가가 아니라 첫 렌더로 미룰까? `getCustomHooks` 안에 인라인 `require`가 있을 수 있는데, 모듈 평가 단계에서 그걸 실행하면 모듈 로딩 순서를 바꿔버린다. 렌더 시점으로 미루면 그 부작용을 피한다. `collectCustomHooksForSignature`는 단지 `computeFullKey`를 한 번 호출해 캐싱을 채우는 얇은 래퍼다.

## 설계 포인트 / 확장점

- **기록과 적용의 분리.** `register`·`setSignature`는 장부에 쓰기만 하고 reconciliation에 영향을 주지 않는다. 화면을 흔드는 유일한 진입점은 `performReactRefresh` 하나다. 덕분에 번들러는 "여러 모듈을 다 평가한 뒤 마지막에 한 번 리프레시"라는 배치 처리가 자연스럽다.
- **WeakMap 우선, 폴백은 Map.** `PossiblyWeakMap = typeof WeakMap === 'function' ? WeakMap : Map`. type→family/signature 연결은 WeakMap에 둬 옛 type이 GC되게 한다. WeakMap이 없는 구형 환경에서는 Map으로 폴백하되 "편집할 때마다 옛 type이 샌다(leak)"고 주석이 인정한다. `rootElements`는 WeakMap이 없으면 아예 `null`이 되어 재시도 기능을 끈다.
- **`updatedFamiliesByType`만 React가 읽는다.** 모든 type이 `allFamiliesByType`에 들어가지만, reconciler가 보는 건 "실제로 편집된" type만 담는 `updatedFamiliesByType`다. 편집되지 않은 대다수 컴포넌트의 `resolveFamily` 조회를 빠르게 만들기 위한 의도적 분리다.
- **모르면 재마운트(fail-safe).** `computeFullKey`의 모든 이상 경로(throw·비함수 Hook·중첩 forceReset), 클래스 컴포넌트, 한쪽만 있는 시그니처는 전부 `false`(state 폐기)로 수렴한다. 잘못된 state 보존이 잘못된 재마운트보다 위험하다는 판단이다.
- **monkeypatch 통합, 새 채널 없음.** reconciler·root 추적은 전적으로 `__REACT_DEVTOOLS_GLOBAL_HOOK__`을 가로채 이뤄진다. 그래서 react-refresh는 reconciler에 직접 의존하지 않고, "Fast Refresh를 지원하는 헬퍼를 가진" reconciler가 주입될 때만 동작한다. `onCommitFiberRoot`의 마운트 판정이 DevTools 백엔드와 복붙 관계라는 점은 유지보수상 알아둘 결합점이다.
- **개발 전용.** 모든 export가 `__DEV__` 가드 아래 있고, 프로덕션 호출은 던진다. Fast Refresh 코드는 production 번들에 들어가지 않는다.

## 정리

ReactFreshRuntime은 세 층으로 동작한다. **기록 층**(`register`·`setSignature`)은 Babel이 주입한 호출을 받아 type을 persistentID 기반 `Family`로 묶고 Hook 시그니처를 장부에 적는다 — reconciliation에는 아직 영향이 없다. **판정 층**(`computeFullKey`·`haveEqualSignatures`·`canPreserveStateBetween`)은 편집 전후 Hook 순서 지문을 비교해, 함수 컴포넌트이고 지문이 같으면 재렌더(state 보존), 클래스거나 지문이 다르거나 이상하면 재마운트(state 폐기)로 가른다. **적용 층**(`performReactRefresh`)은 `pendingUpdates`를 비우며 family를 `updatedFamilies`/`staleFamilies`로 분류하고, `injectIntoGlobalHook`이 DevTools 전역 훅을 monkeypatch해 모아둔 reconciler 헬퍼(`scheduleRefresh`/`scheduleRoot`)와 root 집합(`mountedRoots`/`failedRoots`)으로 그 변경을 흘려보낸다. 헬퍼를 받은 reconciler가 실제로 fiber 트리를 어떻게 갱신하는지는 [03장](README.md)에서 이어진다.
