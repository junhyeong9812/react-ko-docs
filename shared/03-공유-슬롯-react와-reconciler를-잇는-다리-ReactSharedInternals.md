# 03. 공유 슬롯 — react와 reconciler를 잇는 다리 (ReactSharedInternals)

> React 19.3.0 (main 브랜치) 기준

## 무엇을 / 왜

React 앱은 한 덩어리처럼 보이지만 실제로는 **여러 npm 패키지가 런타임에 합쳐진 것**이다. `react`(isomorphic 코어)는 `useState`·`createElement` 같은 API의 *껍데기*만 들고 있고, 그 훅이 실제로 무슨 일을 하는지(상태를 fiber에 매달고, 업데이트를 스케줄하는 일)는 `react-reconciler`/`react-dom`이 안다. 문제는 이 둘이 서로 다른 패키지라 직접 import로 묶을 수 없다는 점이다 — `react`가 `react-dom`을 import하면 순환 의존이 되고, 어떤 렌더러가 붙을지도 빌드 시점엔 모른다.

그래서 React는 **가변 슬롯을 하나 만들어 두고, 렌더러가 거기에 자기 구현을 꽂는다.** 지금 활성인 훅 디스패처(`H`), 비동기 캐시 디스패처(`A`), 진행 중인 트랜지션(`T`) 같은 "현재 상태"를 이 슬롯에 담는다. `react`의 `useState`는 슬롯에서 디스패처를 꺼내 위임만 하고, `react-reconciler`는 렌더 단계에 진입할 때 그 슬롯을 자기 디스패처로 갈아 끼운다.

이 챕터는 그 공유 슬롯이 **패키지 경계를 어떻게 넘는지**를 다룬다.

- `packages/shared/ReactSharedInternals.js` — `react`의 슬롯을 shared 코드에서 쓸 수 있게 재노출.
- `packages/shared/ReactDOMSharedInternals.js` — `react-dom`의 호스트 슬롯을 재노출.
- `packages/shared/ReactInstanceMap.js` — 공개 인스턴스 ↔ 내부 fiber 매핑(또 다른 형태의 다리).
- `packages/shared/ReactVersion.js` + `ensureCorrectIsomorphicReactVersion` — **단일 React 인스턴스·버전 일치**를 강제해 이 다리가 무너지지 않게 막는 안전장치.
- `packages/shared/ReactDOMFragmentRefShared.js` — DOM/Fabric 두 config가 공유하는 작은 로직 한 조각(공유 패턴의 또 다른 예).

이름이 길고 무서운 `__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE`가 이 다리의 정문이다. 이름 자체가 "이건 공개 API가 아니다, 버전을 못 올리는 사용자에게 경고하라"는 경고문이다.

## 핵심 모듈 / 구조

shared의 이 파일들은 **로직이 거의 없는 재노출 shim(얇은 위임층)**이다. 핵심은 "누가 슬롯을 소유하고, 누가 그것을 빌려 쓰는가"라는 방향이다.

```
   소유자 (실제 객체를 만든다)                재노출 shim (shared)            소비자
 ┌──────────────────────────────┐
 │ react 패키지                  │
 │  ReactSharedInternalsClient   │     ┌────────────────────────────┐   ┌────────────────────┐
 │   { H, A, T, S, G, ... }      │     │ shared/ReactSharedInternals│   │ react/ReactHooks    │
 │  export as                    │────▶│   import * as React        │──▶│  resolveDispatcher  │
 │  __CLIENT_INTERNALS_DO_NOT_   │     │   = React.__CLIENT_...      │   │  → .H 꺼내 위임      │
 │  USE...(ReactClient.js)       │     └────────────────────────────┘   ├────────────────────┤
 └──────────────────────────────┘                                       │ react-reconciler    │
                                                                        │  ReactFiberHooks    │
 ┌──────────────────────────────┐                                       │  ReactFiberWorkLoop │
 │ react-dom 패키지              │     ┌────────────────────────────┐   │  → .H/.A/.T 갈아끼움│
 │  Internals { d, p,            │     │ shared/ReactDOMSharedInter-│   └────────────────────┘
 │    findDOMNode }              │────▶│  nals                      │──▶  react-dom 내부 모듈
 │  export as __DOM_INTERNALS... │     │   import * as ReactDOM      │     (호스트 디스패처 d 사용)
 │  (react-dom/index.js)         │     │   = ReactDOM.__DOM_...      │
 └──────────────────────────────┘     └────────────────────────────┘
```

세 가지를 구분해서 보자.

- **소유자**: 진짜 객체(`{H, A, T, ...}`)는 `react`의 `ReactSharedInternalsClient.js`가, 호스트 객체(`{d, p, findDOMNode}`)는 `react-dom`의 `ReactDOMSharedInternals.js`가 만든다. 객체는 **한 번** 만들어지고 절대 재할당되지 않는다(필드만 바뀐다).
- **재노출 shim**: `packages/shared/`의 동명 파일들은 그 객체를 `import * as React`로 가져와 `default`로 다시 내보낼 뿐이다. shared 코드(reconciler가 의존하는)가 `react`를 직접 import하지 않고도 슬롯에 닿게 해주는 우회로다.
- **소비자**: `react`의 훅 껍데기와 `react-reconciler`/`react-dom` 내부가 슬롯을 읽고 쓴다.

## 동작 흐름

### 흐름 1 — 훅 호출이 슬롯을 통해 올바른 구현에 닿는 길

`function App() { const [s] = useState(0) }`이 렌더 중에 실행될 때, `useState`가 어떻게 "지금 이 렌더의 디스패처"를 찾아가는지 따라가 보자.

```
 [마운트 전] react-dom이 createRoot → 렌더 시작
      │
      ▼
 react-reconciler (ReactFiberWorkLoop.renderWithHooks 부근)
   ReactSharedInternals.H = HooksDispatcherOnMount   ← 슬롯에 구현을 "꽂는다"
      │     (shared/ReactSharedInternals = react의 같은 객체)
      ▼
 App() 실행 → useState(0) 호출
      │
      ▼
 react/ReactHooks.js
   resolveDispatcher() {
     const dispatcher = ReactSharedInternals.H;   ← 슬롯에서 "꺼낸다"
     return dispatcher;                            (방금 reconciler가 꽂은 그 객체)
   }
   return dispatcher.useState(0);                  ← 실제 구현으로 위임
      │
      ▼
 [렌더 종료] reconciler가 슬롯을 ContextOnlyDispatcher로 되돌림
   ReactSharedInternals.H = prevDispatcher;        ← 렌더 밖에서 훅 호출 시 에러용
```

핵심은 **양쪽이 `H`라는 같은 슬롯을 본다**는 것이다. reconciler가 `ReactSharedInternals.H = ...`로 쓴 값을, react의 `useState`가 같은 프레임 안에서 `ReactSharedInternals.H`로 읽는다. 둘 다 shared shim을 거쳐 `react` 패키지의 **동일한 객체**를 가리키기 때문에 가능하다 — 만약 `react`가 메모리에 두 벌 있으면 reconciler가 꽂은 슬롯과 react가 읽는 슬롯이 달라져, `dispatcher === null`이 되어 그 악명 높은 "Invalid hook call" 에러가 난다(흐름 3에서 다시).

### 흐름 2 — react-dom이 시동될 때 버전을 검사하는 길

`react-dom/client`를 import하는 순간 가장 먼저 일어나는 일 중 하나가 버전 검사다.

```
 import { createRoot } from 'react-dom/client'
      │
      ▼
 react-dom/src/client/ReactDOMClient.js (모듈 최상단, import 시점)
   ensureCorrectIsomorphicReactVersion();
      │
      ▼
 shared/ensureCorrectIsomorphicReactVersion.js
   isomorphicReactPackageVersion = React.version   ← react 패키지가 들고 있는 버전
   reactDOMPackageVersion        = shared/ReactVersion ('19.3.0')  ← react-dom에 박힌 버전
      │
      ├─ 같으면 → 통과, 계속 진행
      └─ 다르면 → throw "Incompatible React versions: ..."
                   (https://react.dev/warnings/version-mismatch)
```

`react`와 `react-dom`은 **서로의 내부 객체 모양(`H`/`A`/`T`/`d`/`p`)에 강하게 결합**돼 있다. 슬롯의 필드 이름이나 의미가 버전 사이에 바뀌면, 한 버전이 꽂은 값을 다른 버전이 엉뚱하게 해석한다. 그래서 두 패키지의 버전 문자열이 **글자 하나까지 같아야** 한다고 강제하고, 다르면 앱을 아예 시작하지 못하게 던진다.

## 핵심 함수

### `ReactSharedInternals` (default export) — 한 줄짜리 다리

```js
// packages/shared/ReactSharedInternals.js
import * as React from 'react';

const ReactSharedInternals =
  React.__CLIENT_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE;

export default ReactSharedInternals;
```

로직은 없다. 하는 일은 "`react` 패키지가 비공개로 노출한 슬롯 객체를, shared 네임스페이스에서 `default`로 다시 꺼내 쓸 수 있게 한다"가 전부다. `react-reconciler`와 `react-dom` 내부는 `react`를 직접 import하지 않고(빌드 그래프상 isomorphic 코어에 의존하지 않는 게 원칙) 이 shared 경로로만 슬롯에 닿는다. `import * as React`로 받은 뒤 한 번 디스트럭처링해 상수에 담아두므로, 소비자 코드에서 `ReactSharedInternals.H`처럼 짧게 접근한다.

실제 객체의 정의는 `react` 쪽에 있다.

```js
// packages/react/src/ReactSharedInternalsClient.js (발췌)
export type SharedStateClient = {
  H: null | Dispatcher,       // ReactCurrentDispatcher for Hooks
  A: null | AsyncDispatcher,  // ReactCurrentCache for Cache
  T: null | Transition,       // ReactCurrentBatchConfig for Transitions
  S: null | onStartTransitionFinish,
  G: null | onStartGestureTransitionFinish,
  // ... DEV 전용: actQueue, thrownErrors, getCurrentStack 등
};

const ReactSharedInternals: SharedStateClient = {
  H: null, A: null, T: null, S: null,
} as any;
```

한 글자 필드 이름(`H`/`A`/`T`...)은 우연이 아니다. 이 객체는 빌드 후에도 그대로 런타임에 남아 패키지 경계를 넘으므로, 프로퍼티 이름이 곧 코드 크기이자 minify로 줄일 수 없는 **공개 계약**이다. 주석이 옛 이름(`ReactCurrentDispatcher` 등)을 병기해 둔 이유다 — 이전엔 객체별로 길게 나뉘어 있던 것을 한 객체의 짧은 필드로 합쳤다. `react-dom` 쪽 슬롯(`ReactDOMSharedInternals.js`가 재노출하는 `Internals`)도 같은 철학으로 `d`(호스트 디스패처)·`p`(현재 업데이트 우선순위)·`findDOMNode` 세 필드만 가진다.

### `resolveDispatcher` — 소비자 쪽에서 슬롯을 꺼내는 지점

```js
// packages/react/src/ReactHooks.js (발췌)
function resolveDispatcher() {
  const dispatcher = ReactSharedInternals.H;
  if (__DEV__) {
    if (dispatcher === null) {
      console.error(
        'Invalid hook call. Hooks can only be called inside of the body of a ' +
        'function component. ...\n' +
        '1. You might have mismatching versions of React and the renderer ...\n' +
        '3. You might have more than one copy of React in the same app\n' + ...
      );
    }
  }
  // 렌더 단계 밖에서 접근하면 null 접근 에러로 자연히 터진다. 핫패스라 직접 throw하지 않는다.
  return dispatcher as any as Dispatcher;
}
```

`useState`·`useContext` 등 거의 모든 훅이 첫 줄에서 이 함수를 부른다. 슬롯의 `H`가 `null`이면(렌더 밖이거나, react가 두 벌이거나) DEV에서는 진단 메시지를, 프로덕션에서는 다음 줄의 `dispatcher.useState(...)`에서 null 접근 TypeError를 낸다. 주석이 명시하듯 **일부러 직접 throw하지 않는다** — 모든 훅 호출마다 도는 핫패스라 인라이닝을 방해하지 않으려는 의도다. 이 한 함수가 "공유 슬롯이 제대로 채워졌는가"를 검증하는 사실상의 런타임 관문이다.

### `ensureCorrectIsomorphicReactVersion` — 단일 인스턴스·버전 일치 강제

```js
// packages/shared/ensureCorrectIsomorphicReactVersion.js
import reactDOMPackageVersion from 'shared/ReactVersion';
import * as IsomorphicReactPackage from 'react';

export function ensureCorrectIsomorphicReactVersion() {
  const isomorphicReactPackageVersion = IsomorphicReactPackage.version;
  if (isomorphicReactPackageVersion !== reactDOMPackageVersion) {
    throw new Error(
      'Incompatible React versions: The "react" and "react-dom" packages must ' +
        'have the exact same version. Instead got:\n' +
        `  - react:      ${isomorphicReactPackageVersion}\n` +
        `  - react-dom:  ${reactDOMPackageVersion}\n` +
        'Learn more: https://react.dev/warnings/version-mismatch',
    );
  }
}
```

`react-dom`의 모든 진입점(`client/ReactDOMClient.js`, 각 `server/ReactDOMFizz*.js`)이 import 시점에 이 함수를 호출한다. 비교 대상은 두 가지다. 하나는 `import * as React`로 가져온 **실제 react 인스턴스의 `version`**(곧 `shared/ReactVersion`의 문자열, `ReactClient.js`가 `ReactVersion as version`으로 내보낸다), 다른 하나는 react-dom 빌드 시점에 자기 안에 박아 넣은 `shared/ReactVersion`이다. `!==`로 엄격 비교해 조금이라도 다르면 던진다. 이것이 "글자 하나까지 같은 버전" 규칙을 코드로 못 박은 자리다.

### `ReactVersion` — 단일 버전 출처

```js
// packages/shared/ReactVersion.js
export default '19.3.0';
```

파일 상단 주석이 사연을 설명한다 — 이 모듈은 런타임에 버전을 노출할 뿐 아니라 **릴리스 스크립트와 빌드 과정에서도 import**되는 특별한 placeholder이고, DevTools가 릴리스 간 work tag 변화를 추적하는 기준점이기도 하다. 현재는 이 상수가 단일 출처지만, 주석의 TODO는 장차 빌드가 버전을 주입하고 `ReactVersions.js`를 단일 출처로 삼겠다는 방향을 적어 둔다. 흐름 2의 버전 검사가 의미를 가지려면 `react`와 `react-dom`이 **같은 이 파일에서 같은 문자열을 굽는다**는 전제가 필요하다.

### `ReactInstanceMap.get/set` — 공개 인스턴스 ↔ 내부 fiber 다리

```js
// packages/shared/ReactInstanceMap.js
export function get(key) {
  return key._reactInternals;
}
export function set(key, value) {
  key._reactInternals = value;
}
```

이것도 패키지 경계를 잇는 다리지만 방향이 다르다. 사용자가 손에 쥔 **공개 인스턴스**(클래스 컴포넌트의 `this`)에서 React의 **내부 표현(fiber)**으로 거슬러 가는 매핑이다. 모듈 주석이 의도를 분명히 한다 — 공개 메서드가 "사용자가 보는 인스턴스"를 인자로 받아 내부 메서드로 되돌릴 수 있게 한다. 구현은 진짜 `Map`이 아니라 인스턴스 객체에 `_reactInternals` 프로퍼티를 직접 매다는 방식이다. 그래서 주석은 **"이 모듈은 현재 stateless라고 가정한다. 진짜 Map이 되면 깨진다"**고 못 박는다 — 모듈 전역 상태가 없어야 서버/동시 렌더링 등에서 안전하기 때문이다. `react-reconciler`의 `ReactFiberClassComponent`·`ReactFiberReconciler`가 이 두 함수로 인스턴스에 fiber를 매달고 다시 찾는다.

### `compareDocumentPositionForEmptyFragment` — config 간 공유의 또 다른 예

```js
// packages/shared/ReactDOMFragmentRefShared.js (발췌)
export function compareDocumentPositionForEmptyFragment<TPublicInstance>(
  fragmentFiber: Fiber,
  parentHostInstance: TPublicInstance,
  otherNode: TPublicInstance,
  getPublicInstance: (fiber: Fiber) => TPublicInstance,
): number {
  const parentResult = parentHostInstance.compareDocumentPosition(otherNode);
  // 자식이 없는 Fragment의 위치는 부모와 다음 형제로 추정한다
  ...
  const nextSiblingFiber = getNextSiblingHostFiber(fragmentFiber);
  ...
  result |= Node.DOCUMENT_POSITION_IMPLEMENTATION_SPECIFIC;
  return result;
}
```

이 파일은 H/A 슬롯과는 무관하지만 shared의 또 다른 역할 — **여러 host config가 한 로직을 공유**하는 자리 — 를 보여준다. 파일 상단 주석대로 "DOM과 Fabric config가 공유하는 Fragment Ref 로직"이다. 자식이 없는 Fragment에 대해 `compareDocumentPosition`(DOM의 노드 위치 비교 API)을 흉내 내야 할 때, 부모 host 인스턴스와 다음 형제 host fiber(`getNextSiblingHostFiber`)로 위치를 추정한다. `getPublicInstance`를 인자로 받는 점이 핵심이다 — DOM이냐 Fabric이냐에 따라 fiber→공개 인스턴스 변환이 다르므로, **그 차이를 콜백으로 주입받아** 같은 알고리즘을 양쪽에서 재사용한다. shared의 전형적 패턴(공통 알고리즘 + 환경 차이는 주입)이다.

## 설계 포인트 / 확장점

- **재할당 금지, 필드 변경만.** 공유 슬롯 객체 자체(`ReactSharedInternals`, `Internals`)는 앱 수명 동안 한 번만 생성된다. reconciler는 `ReactSharedInternals.H = ...`처럼 **필드만** 바꾼다. 객체 참조가 고정이어야 양쪽 패키지가 같은 메모리를 보기 때문이다 — 객체를 통째로 갈아치우면 다리가 끊긴다.
- **`__..._DO_NOT_USE...` 명명이 곧 정책.** 길고 위협적인 이름은 minify로 줄지 않게 남겨 둔 의도적 마찰이다. "이건 공개 API가 아니며, 의존하면 버전 업그레이드를 막는다"는 경고를 식별자에 박아 넣었다. shared의 짧은 별칭(`ReactSharedInternals`)은 이 정문을 한 번 통과한 뒤 내부에서 편히 쓰기 위한 것이다.
- **client / server / DOM 세 갈래 슬롯.** `react`는 환경별로 슬롯을 분리한다 — client는 `ReactSharedInternalsClient`(`__CLIENT_INTERNALS...`), 서버 컴포넌트 빌드는 `ReactSharedInternalsServer`(`__SERVER_INTERNALS...`, `ReactServer.js`가 export)다. shared의 `ReactSharedInternals.js`는 그중 client 슬롯을 재노출한다. `react-dom`의 `Internals`는 별개의 **호스트** 슬롯(`d`/`p`/`findDOMNode`)으로, 호스트 환경(DOM)에 묶인 디스패처를 담는다. fork 파일 교체가 아니라 **어느 진입점을 export하느냐**로 갈린다는 점에 주의한다(`ReactClient.js` vs `ReactServer.js`).
- **버전 검사 = 다리의 안전장치.** 슬롯이 패키지 경계를 넘어 동작하려면 양쪽이 같은 필드 계약을 공유해야 한다. `ensureCorrectIsomorphicReactVersion`은 그 계약이 깨질 수 있는 가장 흔한 원인(버전 불일치·react 중복 설치)을 import 시점에 fail-fast로 막는다. `resolveDispatcher`의 DEV 경고(`#3 more than one copy of React`)와 한 쌍을 이룬다.
- **feature flag로 슬롯이 자란다.** `enableGestureTransition`이 켜지면 client 슬롯에 `G` 필드가, `__DEV__`에서는 `actQueue`·`thrownErrors`·`getCurrentStack` 등이 추가된다(`ReactSharedInternalsClient.js`). 슬롯은 고정 스키마가 아니라 빌드 구성에 따라 모양이 달라지는 합의 지점이다.

## 정리

shared의 이 파일들은 코드량은 한 줄~수 줄에 불과하지만 React 멀티패키지 구조의 척추다. `ReactSharedInternals.js`/`ReactDOMSharedInternals.js`는 `react`·`react-dom`이 비공개로 내보낸 가변 슬롯 객체(`{H, A, T, ...}` / `{d, p, findDOMNode}`)를 shared 네임스페이스로 재노출해, `react-reconciler`가 `react`를 직접 import하지 않고도 같은 메모리를 읽고 쓰게 한다. reconciler가 렌더 진입 시 `H`에 디스패처를 꽂으면 `react`의 `resolveDispatcher`가 그것을 꺼내 위임하는 것이 훅이 동작하는 메커니즘이다. `ReactInstanceMap`은 같은 "다리" 개념을 공개 인스턴스→fiber 방향으로 적용한 것이고, `ReactDOMFragmentRefShared`는 여러 host config가 공통 알고리즘을 나눠 쓰는 자리다. 이 다리가 무너지지 않게 `ReactVersion`이 단일 버전 출처를, `ensureCorrectIsomorphicReactVersion`이 import 시점의 엄격한 버전 일치 검사를 담당해 **단일 React 인스턴스**를 강제한다.
