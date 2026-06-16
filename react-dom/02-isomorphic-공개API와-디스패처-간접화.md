# 02. ReactDOM 공개 API와 디스패처 간접화 — flushSync·createPortal·preload는 어디로 가나

## 무엇을 / 왜

`react-dom`을 `import`하면 우리는 `createPortal`, `flushSync`, `preload`, `preinit`, `prefetchDNS`, `version` 같은 함수를 받는다. 그런데 이 함수들은 묘한 위치에 있다. 실제로 "DOM에 `<link>`를 꽂는" 일이나 "루트를 동기 flush 하는" 일은 `react-dom-bindings`(클라이언트) 또는 서버 렌더러가 한다. 그렇다면 메인 진입점이 내보내는 이 isomorphic(클라이언트·서버 공용) 함수들은 누가 일을 시킬 대상을 모르는 채로 어떻게 동작하는가?

답은 **HostDispatcher라는 간접 계층**이다. isomorphic 코드는 `react-dom-bindings`를 직접 `import`하지 않는다. 대신 `ReactDOMSharedInternals.d`라는 디스패처 객체에 위임하고, 그 디스패처의 슬롯은 **클라이언트/서버 렌더러가 런타임에 채워 넣는다**. 채워지기 전에는 아무것도 안 하는 noop이 들어 있다.

이 챕터는 그 구조를 따라간다.

1. 메인 진입점(`index.js`)이 무엇을 내보내고, 그것이 어디서 조립되는가.
2. `ReactDOMSharedInternals`의 `d`(디스패처)·`p`(업데이트 우선순위) 두 필드와, 그 단일 글자 키(`f/r/D/C/L/m/X/S/M`)의 정체.
3. `preload` 류 Float 함수가 디스패처로 위임하면서 왜 "조용히 실패(optimistic)"하는가.
4. `flushSync`가 transition과 update priority를 갈아끼워 어떻게 동기 flush를 강제하는가.

루트 생성(`createRoot`/`hydrateRoot`)이나 디스패처 슬롯의 **실제 구현**(DOM에 무엇을 어떻게 꽂는지)은 다른 챕터의 몫이다. 여기서는 "공개 API → 디스패처 경계"까지만 본다.

## 핵심 모듈 / 구조

진입점부터 디스패처까지의 파일 관계를 먼저 그린다.

```
   import 'react-dom'
        │
        ▼
 packages/react-dom/index.js                 ← 패키지 공개 표면(진입점)
   │  re-export
   ├─▶ __DOM_INTERNALS_DO_NOT_USE...  ──────────────┐
   │     (= ReactDOMSharedInternals 기본 export)     │
   └─▶ createPortal · flushSync · version            │
        prefetchDNS · preconnect · preload · ...     │
        requestFormReset · useFormState/Status       │
        unstable_batchedUpdates                       │
        │  (전부 아래 파일에서 조립)                   │
        ▼                                             │
 packages/react-dom/src/shared/ReactDOM.js            │  isomorphic 조립층
   │   createPortal → react-reconciler ReactPortal     │
   │   flushSync    → ./ReactDOMFlushSync              │
   │   preload 등   → ./ReactDOMFloat                  │
   │   version      → shared/ReactVersion              │
   │                                                   │
   │  이 함수들은 전부 아래 객체의 슬롯으로 위임한다     │
   ▼                                                   │
 packages/react-dom/src/ReactDOMSharedInternals.js  ◀─┘
   ┌──────────────────────────────────────────────┐
   │ Internals = {                                  │
   │   d: HostDispatcher   ← 채워지기 전엔 noop들    │
   │   p: EventPriority    ← currentUpdatePriority   │
   │   findDOMNode: null                            │
   │ }                                              │
   └───────────────────▲────────────────────────────┘
                        │ 런타임에 .d 를 덮어쓴다(누가?)
        ┌───────────────┼───────────────────────────┐
        │               │                           │
  client 번들        Fizz 서버                Flight 서버
  ReactFiberConfigDOM ReactFizzConfigDOM   ReactDOMFlightServerHostDispatcher
  (.js:4874)          (ReactFizzConfigDOM)  (HostDispatcher)
```

핵심은 점선 화살표가 가리키는 **단일 객체** `Internals`다. isomorphic 함수는 이 객체의 `d`를 통해서만 바깥세상(실제 렌더러)과 통신한다. 그래서 `react-dom`의 공개 함수는 어떤 렌더러가 로드돼 있든(클라이언트든 서버든, 혹은 둘 다든) 같은 코드로 동작한다.

### `index.js` — 패키지의 공개 표면

```js
export {default as __DOM_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE} from './src/ReactDOMSharedInternals';
export {
  createPortal,
  flushSync,
  prefetchDNS,
  preconnect,
  preload,
  preloadModule,
  preinit,
  preinitModule,
  requestFormReset,
  unstable_batchedUpdates,
  useFormState,
  useFormStatus,
  version,
} from './src/shared/ReactDOM';
```

`index.js`는 두 줄짜리 재노출(re-export)일 뿐이다. 주목할 것은 첫 줄이다. **`Internals` 객체 자체를 `__DOM_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE`라는 이름으로 공개 export 한다.** 이름이 협박조인 이유가 있다. 이건 사용자용 API가 아니라, `react-dom-bindings`가 디스패처를 채워 넣기 위해 **공식 패키지 경계를 통해** 접근하는 통로다(아래 "간접화의 핵심" 절).

나머지 isomorphic API는 모두 `src/shared/ReactDOM.js`에서 조립된 것을 그대로 통과시킨다.

### `src/shared/ReactDOM.js` — isomorphic 조립층

이 파일이 공개 함수들의 실제 출처다. 각각이 어디서 오는지만 추리면 다음과 같다.

```js
import {isValidContainer} from 'react-dom-bindings/src/client/ReactDOMContainer';
import {createPortal as createPortalImpl} from 'react-reconciler/src/ReactPortal';
import {flushSync} from './ReactDOMFlushSync';

import {
  prefetchDNS, preconnect, preload, preloadModule, preinit, preinitModule,
} from './ReactDOMFloat';
```

- `createPortal` — 컨테이너 유효성만 확인하고 `react-reconciler`의 포털 생성 함수로 위임한다.
- `flushSync` — `./ReactDOMFlushSync`에서.
- `prefetchDNS`/`preconnect`/`preload`/`preloadModule`/`preinit`/`preinitModule` — `./ReactDOMFloat`에서.
- `version` — `shared/ReactVersion`을 `version`이라는 이름으로 재노출.
- `unstable_batchedUpdates` — 아래에서 보듯 더 이상 일을 하지 않는다.

`createPortal`만 이 파일에 본문이 있다.

```js
function createPortal(
  children: ReactNodeList,
  container: Element | DocumentFragment,
  key: ?string = null,
): React$Portal {
  if (!isValidContainer(container)) {
    throw new Error('Target container is not a DOM element.');
  }
  // $FlowFixMe[incompatible-type] The Flow type is opaque ...
  return createPortalImpl(children, container, null, key);
}
```

컨테이너가 진짜 DOM 노드인지 `isValidContainer`로 검사한 뒤, 실제 포털 객체 생성은 reconciler의 `createPortalImpl`이 한다. 즉 `createPortal`은 디스패처를 거치지 않는다 — 포털은 "DOM에 부수효과를 내는" 동작이 아니라 reconciler가 이해하는 순수한 노드 디스크립터를 만드는 일이기 때문이다. (이 챕터에서 디스패처를 안 타는 유일한 함수다.)

`unstable_batchedUpdates`는 이제 빈 껍데기다.

```js
function batchedUpdates<A, R>(fn: (a: A) => R, a: A): R {
  // batchedUpdates is now just a passthrough noop
  return fn(a);
}
```

자동 일괄처리(automatic batching)가 기본이 된 이후, `unstable_batchedUpdates`는 그냥 함수를 즉시 호출하는 통과(passthrough)로 남았다. 하위호환용 자리만 지킨다.

## 간접화의 핵심 — `ReactDOMSharedInternals`와 HostDispatcher

### `Internals` 객체와 디스패처 슬롯

`src/ReactDOMSharedInternals.js`가 이 챕터의 심장이다. 전체가 짧다.

```js
const DefaultDispatcher: HostDispatcher = {
  f /* flushSyncWork */: noop,
  r /* requestFormReset */: requestFormReset,
  D /* prefetchDNS */: noop,
  C /* preconnect */: noop,
  L /* preload */: noop,
  m /* preloadModule */: noop,
  X /* preinitScript */: noop,
  S /* preinitStyle */: noop,
  M /* preinitModuleScript */: noop,
};

const Internals: ReactDOMInternals = {
  d /* ReactDOMCurrentDispatcher */: DefaultDispatcher,
  p /* currentUpdatePriority */: NoEventPriority,
  findDOMNode: null,
};

export default Internals;
```

`Internals`는 단 세 필드를 가진다.

- **`d`** (ReactDOMCurrentDispatcher): HostDispatcher 객체. isomorphic 함수들이 위임할 슬롯 묶음.
- **`p`** (currentUpdatePriority): 현재 이벤트가 만드는 업데이트의 우선순위. 초기값은 `NoEventPriority`(`0`). `flushSync`가 이 값을 갈아끼운다(뒤에서).
- **`findDOMNode`**: legacy `findDOMNode` 구현이 꽂히는 자리(초기 `null`).

단일 글자 키와 그 옆 주석의 짝이 눈에 띈다. `f`는 `flushSyncWork`, `D`는 `prefetchDNS`, `L`은 `preload`… 이런 식이다. **왜 한 글자인가?** 이 객체는 빌드 시 프로퍼티 이름이 minify되지 않는 export 경계에 노출되므로, 직접 짧은 이름을 박아 번들 크기를 줄인다. 전체 매핑은 `src/shared/ReactDOMTypes.js`의 `HostDispatcher` 타입이 단일 출처다.

```js
export type HostDispatcher = {
  f /* flushSyncWork */: () => boolean | void,
  r /* requestFormReset */: (form: HTMLFormElement) => void,
  D /* prefetchDNS */: (href: string) => void,
  C /* preconnect */: (href: string, crossOrigin?: ?CrossOriginEnum) => void,
  L /* preload */: (href: string, as: string, options?: ?PreloadImplOptions) => void,
  m /* preloadModule */: (href: string, options?: ?PreloadModuleImplOptions) => void,
  S /* preinitStyle */: (href: string, precedence: ?string, options?: ?PreinitStyleOptions) => void,
  X /* preinitScript */: (src: string, options?: ?PreinitScriptOptions) => void,
  M /* preinitModuleScript */: (src: string, options?: ?PreinitModuleScriptOptions) => void,
};
```

### DefaultDispatcher의 noop 폴백 — 왜 안전한가

채워지기 전 `d`에 들어 있는 `DefaultDispatcher`는 거의 전부 `noop`(`shared/noop.js` — 그냥 `function noop() {}`)이다. 예외는 `r`(requestFormReset)뿐인데, 이건 noop이 아니라 **에러를 던지는** 함수다.

```js
function requestFormReset(element: HTMLFormElement) {
  throw new Error(
    'Invalid form element. requestFormReset must be passed a form that was ' +
      'rendered by React.',
  );
}
```

이 비대칭이 설계 의도를 드러낸다.

- **Float 힌트(D/C/L/m/X/S/M)와 flushSyncWork(f)** 는 noop이다. 이 함수들은 "있으면 좋은" 최적화 힌트거나, 렌더러가 없으면 할 일도 없는 작업이다. 렌더러가 아직 디스패처를 안 채웠다면(예: 모듈 최상단에서 `preload()`를 부른 경우, 혹은 서버에서 클라이언트 전용 호출을 한 경우) **조용히 아무 일도 안 하는 게 정답**이다.
- **requestFormReset(r)** 은 "React가 렌더한 form을 리셋해달라"는 명확한 요구다. 렌더러가 없는데 이걸 부른 건 분명한 사용 오류이므로 던진다.

> FB 내부 빌드 fork(`src/ReactDOMSharedInternalsFB.js`)에서는 `r`도 noop이고, `Internals`에 `Events` 배열 필드가 추가되며, `NoEventPriority`를 직접 정의하지 않고 `react-reconciler`에서 import 한다. OSS fork(`ReactDOMSharedInternals.js`)는 isomorphic 코드가 reconciler에 의존하지 않도록 `NoEventPriority`를 자체적으로 `0`으로 박아둔다. 본문은 OSS fork 기준이다.

### 간접화를 완성하는 두 번째 파일 — `shared/ReactDOMSharedInternals.js`

여기서 흔히 헷갈리는 두 파일을 구분해야 한다.

| 파일 | 역할 |
|------|------|
| `packages/react-dom/src/ReactDOMSharedInternals.js` | `Internals` 객체를 **정의**한다. `react-dom` 패키지 안. |
| `packages/shared/ReactDOMSharedInternals.js` | 그 객체를 **공개 패키지 경계를 통해 가져와** 다시 export 한다. |

두 번째 파일의 전부는 다음과 같다.

```js
import * as ReactDOM from 'react-dom';

const ReactDOMSharedInternals =
  ReactDOM.__DOM_INTERNALS_DO_NOT_USE_OR_WARN_USERS_THEY_CANNOT_UPGRADE;

export default ReactDOMSharedInternals;
```

`react-dom-bindings`와 isomorphic 코드(`ReactDOMFloat`·`ReactDOMFlushSync`)는 전부 `shared/ReactDOMSharedInternals`를 import해서 같은 `Internals` 인스턴스를 본다. 왜 `react-dom/src/...`를 직접 import하지 않고 한 단계 건너뛰는가? **`react-dom-bindings`는 `react-dom`의 내부 파일 구조를 알면 안 되기 때문이다.** 공개 패키지(`react-dom`)의 export 한 곳(`__DOM_INTERNALS...`)으로만 접근하면, 빌드에서 여러 사본이 생기더라도 "공식 통로"는 하나로 유지된다. 그래서 export 이름이 그렇게 위협적인 것이다 — 이건 사람용이 아니라 패키지 간 핸드셰이크용이다.

### 누가 `.d`를 채우는가

디스패처 슬롯은 렌더러가 로드되며 덮어쓴다. 클라이언트 번들에서는 `react-dom-bindings/src/client/ReactFiberConfigDOM.js`가 한다.

```js
ReactDOMSharedInternals.d /* ReactDOMCurrentDispatcher */ = {
  f /* flushSyncWork */: disableLegacyMode
    ? flushSyncWork
    : previousDispatcher.f /* flushSyncWork */,
  r: requestFormReset,
  D /* prefetchDNS */: prefetchDNS,
  C /* preconnect */: preconnect,
  L /* preload */: preload,
  m /* preloadModule */: preloadModule,
  X /* preinitScript */: preinitScript,
  S /* preinitStyle */: preinitStyle,
  M /* preinitModuleScript */: preinitModuleScript,
};
```

서버(Fizz)의 `ReactFizzConfigDOM.js`도 똑같이 `.d`를 덮어쓰되, 직전 디스패처를 `previousDispatcher`로 붙잡아 **`f`와 `r`은 이전 것을 그대로 잇는다**. 여러 렌더러(예: 한 프로세스에서 Fizz + Flight)가 공존할 수 있으므로, 슬롯 교체는 파괴가 아니라 **체이닝**이다. 클라이언트 `flushSyncWork`도 이 협력을 그대로 보여준다.

```js
function flushSyncWork() {
  if (disableLegacyMode) {
    const previousWasRendering = previousDispatcher.f(); /* flushSyncWork */
    const wasRendering = flushSyncWorkOnAllRoots();
    // Since multiple dispatchers can flush sync work during a single flushSync call
    // we need to return true if any of them were rendering.
    return previousWasRendering || wasRendering;
  } else {
    throw new Error('flushSyncWork should not be called from builds that support legacy mode. ...');
  }
}
```

이전 디스패처의 `f`를 먼저 부르고 자기 루트를 flush한 뒤, **둘 중 하나라도 렌더 중이었으면** `true`를 반환한다. 이 반환값은 잠시 뒤 `flushSync`의 경고에 쓰인다.

## 동작 흐름

### 흐름 1 — `preload(href, {as})` 한 번의 여정

가장 단순한 위임 경로를 따라가자. 사용자가 `preload('/a.js', {as: 'script'})`를 부른다.

```
 preload('/a.js', {as:'script'})        ← src/shared/ReactDOMFloat.js
      │
      │ [DEV] href/options/as 형태 검사 → 틀리면 console.error (던지진 않음)
      ▼
 타입 가드: href는 string? options는 object? options.as는 string?
      │  └─ 하나라도 실패 ─▶  조용히 return (optimistic bailout)
      ▼ (통과)
 crossOrigin = getCrossOriginStringAs(as, options.crossOrigin)
      ▼
 ReactDOMSharedInternals.d.L(href, as, { crossOrigin, integrity, nonce, ... })
      │           └ 'L' = preload 슬롯
      ▼
   ┌─────────────── d 슬롯이 무엇이냐에 따라 ───────────────┐
   │                                                        │
 렌더러 미로드                          클라이언트/서버 로드됨
 d = DefaultDispatcher                   d = 렌더러가 채운 디스패처
 L = noop                                L = 실제 preload 구현
      │                                        │
      ▼                                        ▼
 아무 일 없음(silent)                  DOM에 <link rel=preload> 큐잉
                                       또는 서버 헤더/스트림에 반영
```

`ReactDOMFloat.js`의 `preload` 본문 끝부분이 위임 지점이다.

```js
  if (
    typeof href === 'string' &&
    typeof options === 'object' &&
    options !== null &&
    typeof options.as === 'string'
  ) {
    const as = options.as;
    const crossOrigin = getCrossOriginStringAs(as, options.crossOrigin);
    ReactDOMSharedInternals.d /* ReactDOMCurrentDispatcher */
      .L(/* preload */ href, as, {
        crossOrigin,
        integrity: typeof options.integrity === 'string' ? options.integrity : undefined,
        // ... nonce, type, fetchPriority, referrerPolicy, imageSrcSet, imageSizes, media
      });
  }
  // We don't error because preload needs to be resilient to being called in a variety of scopes
  // and the runtime may not be capable of responding. The function is optimistic and not critical
  // so we favor silent bailout over warning or erroring.
```

맨 아래 주석이 Float 함수 7개에 **거의 그대로 반복**된다. 이게 optimistic 설계의 선언이다. preload·preinit 류는 "리소스를 미리 받아두면 좋다"는 힌트일 뿐 정확성에 필수가 아니므로, 다양한 스코프(렌더 중·렌더 밖·서버·미들웨어)에서 안전하게 호출돼야 한다. 그래서 **런타임이 응답할 수 없으면(디스패처가 noop이면) 경고도 에러도 없이 조용히 빠진다.** 단, DEV에서는 인자 형태가 틀리면 `console.error`로 알려준다 — 동작은 optimistic하되, 개발자 실수는 짚어준다.

### 흐름 2 — `flushSync(fn)`가 동기 flush를 강제하는 메커니즘

`flushSync`는 위임 외에 한 가지 일을 더 한다: **fn을 실행하는 동안 transition과 update priority를 갈아끼워, fn 안에서 일어난 업데이트가 동기적으로 flush되도록 만든다.** `src/shared/ReactDOMFlushSync.js`의 `flushSyncImpl`이 그 본체다.

```
 flushSync(fn)
      │
      │ 저장: previousTransition = ReactSharedInternals.T
      │       previousUpdatePriority = ReactDOMSharedInternals.p
      ▼
 try ┌────────────────────────────────────────────┐
     │ ReactSharedInternals.T = null   ← transition 끔  │
     │ ReactDOMSharedInternals.p = DiscreteEventPriority │ ← 동기 우선순위 강제
     │ return fn ? fn() : undefined                      │  (fn 안의 setState는
     └────────────────────────────────────────────┘      이제 discrete로 스케줄)
      ▼ finally
     ┌────────────────────────────────────────────┐
     │ T = previousTransition  (원복)               │
     │ p = previousUpdatePriority  (원복)           │
     │ wasInRender = d.f()   ← flushSyncWork 호출    │ ← 실제 동기 flush 실행
     │ if (__DEV__ && wasInRender) console.error(...) │
     └────────────────────────────────────────────┘
```

코드로 보면:

```js
function flushSyncImpl<R>(fn: (() => R) | void): R | void {
  const previousTransition = ReactSharedInternals.T;
  const previousUpdatePriority = ReactDOMSharedInternals.p;

  try {
    ReactSharedInternals.T = null;
    ReactDOMSharedInternals.p /* ReactDOMCurrentUpdatePriority */ =
      DiscreteEventPriority;
    if (fn) {
      return fn();
    } else {
      return undefined;
    }
  } finally {
    ReactSharedInternals.T = previousTransition;
    ReactDOMSharedInternals.p = previousUpdatePriority;
    const wasInRender =
      ReactDOMSharedInternals.d /* ReactDOMCurrentDispatcher */
        .f(); /* flushSyncWork */
    if (__DEV__) {
      if (wasInRender) {
        console.error(
          'flushSync was called from inside a lifecycle method. React cannot ' +
            'flush when React is already rendering. ...',
        );
      }
    }
  }
}
```

세 동작이 핵심이다.

1. **transition 끄기(`T = null`)**: `ReactSharedInternals.T`는 현재 transition 컨텍스트다. `flushSync` 안에서는 transition으로 시작한 업데이트라도 동기로 처리돼야 하므로 일시적으로 `null`로 만든다.
2. **업데이트 우선순위 격상(`p = DiscreteEventPriority`)**: 앞서 본 `Internals.p`가 여기서 바뀐다. fn 안에서 발생하는 `setState`는 reconciler가 `resolveUpdatePriority()`로 우선순위를 정할 때 이 값을 본다(`react-dom-bindings/.../ReactDOMUpdatePriority.js`의 `resolveUpdatePriority`는 `p`가 `NoEventPriority`가 아니면 그대로 쓴다). `DiscreteEventPriority`는 클릭 같은 이산 이벤트에 쓰는 가장 동기적인 등급이라, fn 안의 업데이트가 Sync 차선(lane)에 실린다.
3. **finally에서 실제 flush(`d.f()`)**: 우선순위만 바꿨다고 화면이 갱신되진 않는다. `finally`에서 디스패처의 `f`(=`flushSyncWork`)를 호출해 **쌓인 Sync 작업을 그 자리에서 끝까지 처리한다.** 이게 "flushSync가 돌아오면 DOM이 이미 갱신돼 있다"는 보장의 출처다.

`finally`로 감싼 이유도 분명하다. fn이 던지더라도 transition·priority는 반드시 원복되고 flush도 시도된다 — 전역 상태(`T`, `p`)를 오염시킨 채 빠져나가지 않는다. `d.f()`의 반환값(`wasInRender`, 흐름 1에서 본 체이닝된 boolean)이 `true`면 "렌더 중에 flushSync를 불렀다"는 뜻이라 DEV 경고를 띄운다 — 라이프사이클 메서드 안에서의 호출 같은 안티패턴을 잡는다.

마지막으로 이 export는 빌드에 따라 갈린다.

```js
export const flushSync: typeof flushSyncImpl = disableLegacyMode
  ? flushSyncImpl
  : flushSyncErrorInBuildsThatSupportLegacyMode;
```

`disableLegacyMode`가 켜진 모던 빌드에서만 진짜 `flushSyncImpl`을 내보낸다. legacy 모드를 지원하는 빌드인데 이 파일이 로드됐다면 그것 자체가 버그이므로, 호출 시 던지는 가드 함수를 대신 내보낸다. (legacy 경로의 flushSync는 reconciler 쪽 `flushSyncFromReconciler`가 담당한다.)

## 핵심 함수

- **`createPortal(children, container, key)`** (`shared/ReactDOM.js`) — 컨테이너가 유효한 DOM 노드인지 `isValidContainer`로 확인하고, reconciler의 `createPortalImpl`로 포털 노드를 만든다. 이 챕터에서 유일하게 디스패처를 거치지 않는 공개 함수.
- **`preload(href, options)`** 및 형제들 (`shared/ReactDOMFloat.js`) — DEV 인자 검증 → 최소 타입 가드 → `ReactDOMSharedInternals.d`의 해당 슬롯(`L`/`D`/`C`/`m`/`S`/`X`/`M`)으로 위임. 통과하지 못하면 조용히 bailout하는 optimistic 함수.
- **`flushSyncImpl(fn)`** (`shared/ReactDOMFlushSync.js`) — `ReactSharedInternals.T = null` + `ReactDOMSharedInternals.p = DiscreteEventPriority`로 fn을 감싸 동기 우선순위를 강제하고, `finally`에서 디스패처 `f`(`flushSyncWork`)를 호출해 실제 동기 flush를 수행·복원한다.
- **`flushSyncWork()`** (`client/ReactFiberConfigDOM.js`) — 디스패처 `f` 슬롯의 클라이언트 구현. 이전 디스패처의 `f`를 체이닝하고 `flushSyncWorkOnAllRoots()`를 호출, 어느 한 쪽이라도 렌더 중이었는지를 boolean으로 돌려준다.
- **`Internals` 객체** (`src/ReactDOMSharedInternals.js`) — `d`(디스패처)·`p`(업데이트 우선순위)·`findDOMNode`를 담은 단일 가변 상태 컨테이너. 모든 위임과 우선순위 조작이 이 한 객체를 경유한다.

## 설계 포인트 / 확장점

- **디스패처 간접화 = "구현 주입" 패턴.** isomorphic 코드는 인터페이스(`HostDispatcher` 타입)만 알고, 구현은 렌더러가 런타임에 `Internals.d`에 주입한다. 덕분에 `react-dom`은 클라이언트·Fizz·Flight 중 **무엇이 로드됐는지 몰라도** 같은 공개 API를 제공한다. reconciler가 host config로 호스트와 분리되는 것과 같은 사상의, 한 단계 더 바깥 버전이다.
- **공개 export를 핸드셰이크 통로로 사용.** 구현 주입을 패키지 내부 경로가 아니라 `react-dom`의 공개 export(`__DOM_INTERNALS_...`)와 `shared/ReactDOMSharedInternals.js`를 거쳐 한다. 패키지 경계를 깨지 않으면서 단일 인스턴스를 공유하기 위한 우회다. 이름의 협박은 "사용자가 만지면 업그레이드 못 한다"는 진심 경고.
- **단일 글자 키는 번들 최적화.** minify가 닿지 않는 export 객체의 프로퍼티를 직접 `f/r/D/C/L/m/X/S/M`으로 줄였다. 가독성은 옆 주석(`/* preload */`)으로 보전한다. 매핑의 단일 출처는 `ReactDOMTypes.js`.
- **optimistic vs. strict 폴백의 의도적 비대칭.** Float 힌트와 flushSyncWork는 `noop`(없으면 그냥 안 함), requestFormReset만 throw(없는데 부르면 오용). "정확성에 필수가 아닌 것은 조용히, 명백한 오용은 시끄럽게"라는 규칙이 DefaultDispatcher 한 객체에 인코딩돼 있다.
- **fork 주의.** `src/ReactDOMSharedInternals.js`(OSS)와 `src/ReactDOMSharedInternalsFB.js`(메타 내부)는 파일 교체 fork다. FB fork는 `Events` 필드 추가, `r` 기본값 noop, `NoEventPriority`를 reconciler에서 import — OSS는 isomorphic 독립성을 위해 `0`을 직접 박는다. `flushSync`의 `disableLegacyMode` 분기나 Float의 `__DEV__` 블록은 런타임 if 분기이지 fork가 아니다. 둘을 혼동하지 말 것.

## 정리

`react-dom`의 isomorphic 공개 API(`createPortal`·`flushSync`·`preload` 계열·`version`)는 `index.js`가 `src/shared/ReactDOM.js`에서 조립한 결과를 재노출한 것이다. 이 함수들은 `react-dom-bindings`를 직접 import하지 않고, `ReactDOMSharedInternals`의 단일 `Internals` 객체 — 특히 디스패처 `d`(HostDispatcher)와 우선순위 `p` — 를 경유해 일을 위임한다. `d`의 슬롯은 처음엔 noop(optimistic) 폴백이고, 클라이언트/서버 렌더러가 로드되며 실제 구현으로 덮어쓴다(체이닝). `preload` 류는 타입 가드를 통과할 때만 슬롯을 호출하고 아니면 조용히 빠지며, `flushSync`는 transition을 끄고 `p`를 `DiscreteEventPriority`로 격상한 뒤 `finally`에서 디스패처 `f`(`flushSyncWork`)를 불러 동기 flush를 강제·복원한다. 즉 이 챕터의 전부는 **"공개 함수 → 단일 디스패처 객체 → 렌더러가 채운 구현"** 이라는 한 줄의 간접화로 요약된다.
