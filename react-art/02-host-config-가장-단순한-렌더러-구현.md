# 02. Host Config — 가장 단순한 ART 렌더러 구현

## 무엇을 / 왜

`react-reconciler`는 Fiber 트리를 만들고 재조정(reconciliation)하는 일만 한다. **실제 화면(DOM·네이티브 뷰·캔버스)에 무엇을 어떻게 그리는가는 모른다.** 그 빈칸을 채우는 계약이 **host config**다. 재조정기는 "인스턴스를 만들어라", "이 자식을 붙여라", "이 prop이 바뀌었으니 갱신해라" 같은 동사들을 호출하고, 그 동사의 구현은 렌더러가 제공한다.

이 챕터는 ART 렌더러가 그 계약을 어떻게 채우는지 본다. 대상 파일은 단 하나, `packages/react-art/src/ReactFiberConfigART.js`다. 이 파일이 흥미로운 이유는 **host config의 거의 최소 구현**이기 때문이다 — react-dom의 host config가 수천 줄인 데 비해, ART는 600여 줄로 끝난다. 그 비결은 두 가지다.

1. **mutation 모드**(`supportsMutation = true`)를 택해, 노드 트리를 제자리에서 직접 변형한다. persistence 모드의 복잡한 트리 복제가 필요 없다.
2. **계약의 대부분을 비워둔다**(noop·shim). 하이드레이션·영속성·뷰 트랜지션·Suspense 커밋 등 ART가 쓰지 않는 능력은 `ReactFiberConfigWithNo*` 모듈에서 통째로 가져오거나 빈 함수로 둔다.

그 결과 ART는 `react-dom` 옆에 공존할 수 있는 **secondary 렌더러**(`isPrimaryRenderer = false`)가 된다. host config를 "최소한으로 채우면 어디까지 가능한가"를 보여주는 가장 좋은 교본이다.

> reconciler ↔ host config 경계의 일반론은 [../react-reconciler/README.md](../react-reconciler/README.md)를, ART의 `Surface` 컴포넌트와 `createContainer` 진입점은 이 모듈의 다른 챕터를 참고하라. 여기서는 **이미 만들어진 Fiber 트리가 ART 노드 트리로 번역되는 지점**만 본다.

## 핵심 모듈 / 타입

ART의 host config는 세 종류의 협력자 위에 서 있다.

```
┌──────────────────────────────────────────────────────────────────────┐
│  react-reconciler  (호출자)                                            │
│    createInstance / appendChild / insertBefore / removeChild /         │
│    commitUpdate ...  ← host config 계약의 "동사"들을 호출               │
└───────────────────────────────┬────────────────────────────────────────┘
                                 │ import * (빌드 시 ReactFiberConfig 로 치환)
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│  ReactFiberConfigART.js   (이 챕터)                                     │
│                                                                         │
│   ① 직접 구현      createInstance, appendChild, insertBefore,           │
│                    removeChild, commitUpdate, append/insert/removeChild │
│                    (...Container 변형), hide/unhideInstance ...         │
│                                                                         │
│   ② applyProps 체인  applyNodeProps                                     │
│                       → applyRenderableNodeProps                        │
│                          → applyShapeProps / applyTextProps             │
│                       → applyGroupProps / applyClippingRectangleProps   │
│                                                                         │
│   ③ 빈칸 채우기    export * from ReactFiberConfigWithNoPersistence       │
│                    export * from ReactFiberConfigWithNoHydration        │
│                    export * from ...WithNoScopes / NoTestSelectors /    │
│                                   NoMicrotasks / NoResources /          │
│                                   NoSingletons                          │
│                    + 수십 개의 noop / throw 함수                         │
└───────────────────────────────┬────────────────────────────────────────┘
                                 │ Mode.Group(), instance.inject(), ...
                                 ▼
┌──────────────────────────────────────────────────────────────────────┐
│  art 패키지  (외부 npm — Mode = art/modes/current)                      │
│    Mode.Group / Shape / Text / ClippingRectangle  (노드 생성자)         │
│    node.inject(parent) / .eject() / .injectBefore(sibling)  (트리 변형) │
│    node.fill() / .stroke() / .draw() / .transformTo() ...  (그리기)     │
└──────────────────────────────────────────────────────────────────────┘
```

여기서 헷갈리기 쉬운 두 가지를 짚는다.

- **"instance"의 정체.** ART에서 host instance는 DOM 노드가 아니라 **`art` 패키지의 노드 객체**(`Mode.Group()` 등이 만든 것)다. host config는 이 객체에 `_applyProps` 같은 프로퍼티를 덧붙여 쓴다.
- **`TYPES`와 `Mode`.** `TYPES`(`packages/react-art/src/ReactARTInternals.js`)는 `'Group'`·`'Shape'`·`'Text'`·`'ClippingRectangle'` 네 문자열이고, `Mode`는 `art/modes/current` — Canvas·SVG·VML 중 환경에 맞는 백엔드다. host config는 `TYPES`로 분기해 `Mode`의 생성자를 고른다.

## 동작 흐름 1 — 마운트: Fiber 하나가 ART 노드가 되기까지

`<Shape d={path} fill="red" />` 하나가 처음 화면에 붙는 과정을 따라가자. 재조정기는 새 host 컴포넌트를 만날 때 `createInstance`를, 부모에 붙일 때 `appendInitialChild`(초기 마운트) 또는 `appendChild`(커밋)를 호출한다.

```
 reconciler: 새 host fiber (type="Shape")
      │
      ▼
 createInstance("Shape", props, handle)
      │  switch(type):
      │    case TYPES.SHAPE:
      │       instance = Mode.Shape()            ← art 노드 생성
      │       instance._applyProps = applyShapeProps   ← 타입별 적용 함수를 "장착"
      │  if (!instance) throw "...does not support the type"
      │  instance._applyProps(instance, props)   ← 초기 props 1회 적용
      ▼
 (props 적용 체인)
   applyShapeProps
      └─ applyRenderableNodeProps
            └─ applyNodeProps   ← transform/opacity/visible/이벤트
            └─ fill / stroke
      └─ instance.draw(path, w, h)   ← 실제 경로 그리기
      │
      ▼
 appendInitialChild(parent, instance)  /  appendChild(parent, instance)
      │  instance.inject(parent)        ← art 트리에 부모-자식 연결
      ▼
 화면에 반영
```

핵심은 `createInstance`가 **"노드 생성 + 적용 함수 장착 + 1회 적용"** 세 가지를 한 번에 한다는 점이다.

```js
export function createInstance(type, props, internalInstanceHandle) {
  let instance;

  switch (type) {
    case TYPES.CLIPPING_RECTANGLE:
      instance = Mode.ClippingRectangle();
      instance._applyProps = applyClippingRectangleProps;
      break;
    case TYPES.GROUP:
      instance = Mode.Group();
      instance._applyProps = applyGroupProps;
      break;
    case TYPES.SHAPE:
      instance = Mode.Shape();
      instance._applyProps = applyShapeProps;
      break;
    case TYPES.TEXT:
      instance = Mode.Text(
        props.children,
        props.font,
        props.alignment,
        props.path,
      );
      instance._applyProps = applyTextProps;
      break;
  }

  if (!instance) {
    throw new Error(`ReactART does not support the type "${type}"`);
  }

  instance._applyProps(instance, props);

  return instance;
}
```

`switch`가 `TYPES`별로 **두 가지를 짝짓는다**: ① 어떤 `Mode` 생성자를 부를지, ② 그 노드에 어떤 `_applyProps` 함수를 박아둘지. 이 `_applyProps`가 마운트 때만이 아니라 **나중의 갱신(`commitUpdate`)에서도 재사용**되는 것이 ART host config의 중심 설계다(아래 흐름 2). `switch`의 어느 case에도 안 맞으면 `instance`가 `undefined`로 남아 `throw`된다 — ART가 지원하는 네 타입 밖이면 마운트가 실패한다.

`Text`만 생성자에 `props.children`(문자열)·`font`·`alignment`·`path`를 넘기는데, ART의 텍스트 노드는 생성 시점에 그릴 글자를 알아야 하기 때문이다. 나머지 타입은 빈 노드를 만든 뒤 `_applyProps`로 채운다.

마지막 줄 `instance._applyProps(instance, props)`는 **두 번째 인자만 주고 세 번째(prevProps)는 생략**한다. 적용 함수들의 시그니처가 `(instance, props, prevProps = {})`라서, 마운트에서는 `prevProps`가 빈 객체가 된다 → 모든 prop이 "이전 값과 다르다"로 판정돼 전부 처음 적용된다.

## 동작 흐름 2 — 갱신과 트리 변형: mutation 모드의 동사들

재조정기가 변경을 발견하면 **커밋 단계**에서 host config의 mutation 동사들을 부른다. ART가 mutation 모드임을 선언하는 한 줄이 이 모든 동사의 전제다.

```js
export const supportsMutation = true;
```

`supportsMutation = true`이면 재조정기는 트리를 복제하지 않고 **기존 노드를 제자리에서 변형**하는 경로(`appendChild`/`insertBefore`/`removeChild`/`commitUpdate`)를 쓴다. ART는 그 동사들을 `art` 노드의 메서드 호출로 그대로 번역한다.

```
 커밋 단계 (mutation effects)
 ─────────────────────────────────────────────────────────────
  자식 추가     appendChild(parent, child)
                  └ child.parentNode === parent ? child.eject() : —
                  └ child.inject(parent)            ← 끝에 붙임

  자식 삽입     insertBefore(parent, child, beforeChild)
                  └ child === beforeChild ? throw : —
                  └ child.injectBefore(beforeChild) ← 형제 앞에 끼움

  자식 제거     removeChild(parent, child)
                  └ destroyEventListeners(child)    ← 구독 해제 먼저
                  └ child.eject()                   ← 트리에서 분리

  prop 갱신     commitUpdate(instance, type, oldProps, newProps)
                  └ instance._applyProps(instance, newProps, oldProps)
                                                     ▲ 마운트 때 박아둔 그 함수
```

`appendChild`는 이미 같은 부모에 붙어 있던 노드를 옮길 때를 대비해 먼저 `eject`(분리)한 뒤 다시 `inject`한다. 단순 추가가 아니라 **"이 위치로 이동"**까지 한 함수로 처리하는 셈이다.

```js
export function appendChild(parentInstance, child) {
  if (child.parentNode === parentInstance) {
    child.eject();
  }
  child.inject(parentInstance);
}
```

`commitUpdate`가 이 챕터의 백미다 — 갱신을 위한 별도 로직이 없다. **마운트 때 `createInstance`가 박아둔 `_applyProps`를 그대로 다시 부르되, 이번엔 `oldProps`를 함께 넘긴다.**

```js
export function commitUpdate(instance, type, oldProps, newProps) {
  instance._applyProps(instance, newProps, oldProps);
}
```

마운트에서는 `prevProps`가 비어 전부 적용됐지만, 갱신에서는 `oldProps`가 채워져 들어오므로 적용 함수 안의 `prevProps.fill !== props.fill` 같은 비교가 의미를 갖는다 → **바뀐 prop만 art 노드에 다시 그린다.** "마운트 = prevProps 없는 commitUpdate"라는 한 가지 형태로 생성과 갱신을 통일한 것이다.

## 동작 흐름 3 — `_applyProps` 체인: prop이 art 호출로 번역되는 길

`_applyProps`로 묶인 네 함수는 **공통 → 특수** 순서로 겹겹이 쌓인 호출 체인이다. 안쪽일수록 모든 노드가 공유하는 속성을, 바깥쪽일수록 타입 고유의 속성을 적용한다.

```
 applyClippingRectangleProps ─┐
 applyGroupProps ─────────────┤   (+ width/height 세팅)
                              │
 applyShapeProps ─┐           │
 applyTextProps ──┤           │
                  ▼           │
   applyRenderableNodeProps   │  ← fill / stroke (그릴 수 있는 노드 공통)
                  │           │
                  ▼           ▼
              applyNodeProps      ← transform / opacity / visible / 이벤트
                                    (모든 노드 공통, 좌표계의 기반)
```

가장 안쪽 `applyNodeProps`가 모든 노드의 토대다. 위치·회전·스케일을 하나의 행렬로 합성해 노드의 변환(transform)을 갱신하고, 커서·투명도·표시 여부, 그리고 이벤트 리스너를 적용한다.

```js
function applyNodeProps(instance, props, prevProps = {}) {
  const scaleX = getScaleX(props);
  const scaleY = getScaleY(props);

  pooledTransform
    .transformTo(1, 0, 0, 1, 0, 0)
    .move(props.x || 0, props.y || 0)
    .rotate(props.rotation || 0, props.originX, props.originY)
    .scale(scaleX, scaleY, props.originX, props.originY);
  ...
  if (
    instance.xx !== pooledTransform.xx ||
    ...
  ) {
    instance.transformTo(pooledTransform);
  }
  ...
  for (const type in EVENT_TYPES) {
    addEventListeners(instance, EVENT_TYPES[type], props[type]);
  }
}
```

눈여겨볼 두 가지. 첫째, `pooledTransform`은 **모듈 전역에 단 하나** 만들어둔 `Transform` 객체다(`const pooledTransform = new Transform()`). 매 prop 적용마다 새 행렬을 할당하지 않고 이 풀(pool) 하나를 `transformTo(1,0,0,1,0,0)`로 리셋해 재사용한다 — 마운트·갱신이 자주 일어나는 렌더러에서 GC 압력을 줄이는 흔한 기법이다. 둘째, 계산된 행렬이 현재 노드의 행렬(`instance.xx` 등)과 **다를 때만** `transformTo`를 호출한다. 불필요한 art 호출을 건너뛰는 자체 diff다.

`applyRenderableNodeProps`는 그 위에 채우기(fill)와 외곽선(stroke)을 더한다 — `Shape`·`Text`처럼 실제로 칠해지는 노드만의 속성이다. `prevProps.fill !== props.fill`로 바뀌었을 때만 `instance.fill(...)` / `instance.stroke(...)`를 부른다.

가장 바깥의 `applyShapeProps`·`applyTextProps`는 타입 고유의 "그리기"를 담당한다. `Shape`는 경로(`props.d` 또는 자식 문자열)와 크기가 바뀌었을 때 `instance.draw(path, ...)`를, `Text`는 문자열·폰트·정렬·경로가 바뀌었을 때 `instance.draw(string, ...)`를 부른다. 둘 다 `instance._prevPath`·`instance._currentString` 같은 **노드에 직접 캐시한 이전 값**과 비교해 변화가 없으면 다시 그리지 않는다.

```js
function applyShapeProps(instance, props, prevProps = {}) {
  applyRenderableNodeProps(instance, props, prevProps);

  const path = props.d || childrenAsString(props.children);
  ...
  if (
    path !== prevPath ||
    path.delta !== prevDelta ||
    prevProps.height !== props.height ||
    prevProps.width !== props.width
  ) {
    instance.draw(path, props.width, props.height);

    instance._prevDelta = path.delta;
    instance._prevPath = path;
  }
}
```

`applyGroupProps`·`applyClippingRectangleProps`는 그릴 게 없으므로 `applyNodeProps`만 부른 뒤 `width`/`height`만 세팅한다. 컨테이너 성격의 노드라 자식 배치에만 관여한다.

## 핵심 함수 정리

| 함수 | 계약상 역할 | ART의 구현 |
|------|------------|------------|
| `createInstance` | host 인스턴스 생성 | `TYPES`로 `Mode` 생성자 분기 + `_applyProps` 장착 + 초기 적용 |
| `commitUpdate` | prop 변경 반영 | `_applyProps(instance, newProps, oldProps)` 재호출 한 줄 |
| `appendChild` / `insertBefore` / `removeChild` | 트리 변형 (mutation) | `inject` / `injectBefore` / `eject` art 메서드로 번역 |
| `applyNodeProps` | (내부) 공통 prop 적용 | pooled transform 합성 + diff 후 `transformTo`, 이벤트 등록 |
| `appendInitialChild` | 초기 마운트 시 자식 연결 | `child.inject(parent)` (문자열 자식이면 throw) |

`appendInitialChild`는 마운트 경로 전용이라 따로 있지만, 본질은 `appendChild`와 같은 `inject`다. 다만 문자열 자식이 흘러들어오면 명시적으로 던진다 — `Text`의 문자열은 host instance가 아니라 `createTextInstance`에서 문자열 그대로 반환되어 별도로 처리되기 때문이다.

```js
export function appendInitialChild(parentInstance, child) {
  if (typeof child === 'string') {
    throw new Error('Text children should already be flattened.');
  }
  child.inject(parentInstance);
}
```

## 설계 포인트 / 확장점

### 1) 빈칸은 "가져오기"로 메운다 — `WithNo*` 조합

ART가 쓰지 않는 능력 묶음은 직접 noop을 나열하지 않고 reconciler가 제공하는 공용 모듈을 통째로 re-export한다.

```js
export * from 'react-reconciler/src/ReactFiberConfigWithNoPersistence';
export * from 'react-reconciler/src/ReactFiberConfigWithNoHydration';
export * from 'react-reconciler/src/ReactFiberConfigWithNoScopes';
export * from 'react-reconciler/src/ReactFiberConfigWithNoTestSelectors';
export * from 'react-reconciler/src/ReactFiberConfigWithNoMicrotasks';
export * from 'react-reconciler/src/ReactFiberConfigWithNoResources';
export * from 'react-reconciler/src/ReactFiberConfigWithNoSingletons';
```

각 모듈은 `supportsX = false` 플래그와, 호출되면 안 되는 함수들을 `shim`(던지는 함수)으로 채워 내보낸다. 예를 들어 `ReactFiberConfigWithNoPersistence`는 이렇게 생겼다.

```js
function shim(...args: any): empty {
  throw new Error(
    'The current renderer does not support persistence. ' +
      'This error is likely caused by a bug in React. ' +
      'Please file an issue.',
  );
}

export const supportsPersistence = false;
export const cloneInstance = shim;
...
```

여기서 **`supportsMutation = true`(ART가 직접 선언) ↔ `supportsPersistence = false`(WithNoPersistence가 제공)**가 짝을 이룬다. 재조정기는 이 두 플래그를 보고 mutation 경로를 타기로 결정하므로, persistence 쪽 함수(`cloneInstance` 등)는 애초에 호출되지 않는다 → shim이 던질 일이 없다. shim은 "쓰면 안 되는 걸 썼다"는 버그 신호일 뿐이다.

### 2) 나머지는 인라인 noop / 의도적 throw

`WithNo*`로 묶이지 않은 나머지 미사용 계약은 파일 안에서 직접 빈 함수로 둔다. 종류가 다양하다.

- **순수 noop**: `prepareForCommit`·`resetAfterCommit`·`commitMount`·`commitTextUpdate`·`detachDeletedInstance` 등 — ART에 대응 동작이 없어 그냥 빈 함수. `prepareForCommit`은 계약상 반환값이 필요해 `return null`만 한다.
- **항등 반환**: `getPublicInstance(instance) → instance`, `createTextInstance(text) → text`, `cloneMutableInstance(instance) → instance` — 변환 없이 그대로 돌려준다.
- **고정값 반환**: `finalizeInitialChildren → false`(커밋 직후 `commitMount` 불필요), `maySuspendCommit → false`, `preloadInstance → true`(항상 로드됨 취급), `wasInstanceInViewport → true` 등 — 해당 기능을 끄는 쪽으로 상수를 박는다.
- **의도적 throw**: `cloneRootViewTransitionContainer`·`getCurrentGestureOffset`는 `throw new Error('Not implemented.')` / `'... not yet supported in react-art.'` — "언젠가 구현할 수 있지만 아직 없다"는 영역이다.

뷰 트랜지션·제스처 관련 export(`applyViewTransitionName`·`startViewTransition`·`measureInstance` …)가 대거 noop·`null` 반환인 것도 같은 맥락이다. 이들은 react-dom의 최신 기능을 위한 계약이고, ART는 그 표면만 채워 **계약을 만족시키되 아무 일도 하지 않는다.**

### 3) secondary 렌더러로서의 정체성

```js
// The ART renderer is secondary to the React DOM renderer.
export const isPrimaryRenderer = false;

// The ART renderer shouldn't trigger missing act() warnings
export const warnsIfNotActing = false;
```

`isPrimaryRenderer = false`는 ART가 **react-dom과 한 페이지에 공존**하는 부차 렌더러임을 선언한다. 이 플래그가 중요한 이유는 context 같은 공유 상태 때문이다 — `HostTransitionContext`의 `_currentValue`/`_currentValue2` 두 슬롯이 primary/secondary 렌더러용으로 나뉘는데, secondary 렌더러는 두 번째 슬롯을 쓴다. 즉 한 React 앱 안에서 DOM과 ART가 같은 context를 각자의 슬롯으로 읽을 수 있다.

우선순위 관련 함수들(`getCurrentUpdatePriority`·`resolveUpdatePriority`)은 모듈 전역 `currentUpdatePriority` 하나로 단순 구현하고, 기본값으로 `DefaultEventPriority`를 돌려준다. ART는 정교한 입력 우선순위 분류가 필요 없기 때문이다.

### 4) fork 관점 — 이 파일은 무엇으로 치환되는가

스타일 가이드 §7대로, 재조정기는 빌드 시 `react-reconciler/src/forks/ReactFiberConfig.js`를 **렌더러별 host config로 교체**한다. ART 빌드에서는 그 자리에 바로 이 `ReactFiberConfigART.js`가 들어간다. 즉 이 파일은 "런타임 if 분기"가 아니라 **파일 교체 fork**의 결과물이다. `art/modes/current`(`Mode`)도 마찬가지로 Canvas/SVG/VML 백엔드 중 하나로 치환되는 fork 지점이지만, host config 입장에서는 `Mode.Group()` 같은 동일 인터페이스만 보면 된다.

## 정리

ART의 host config는 host config를 **최소로 채우는 법**의 교본이다. `createInstance`가 `TYPES`별로 `Mode` 노드와 `_applyProps` 함수를 짝지어 장착하고, 그 `_applyProps`를 마운트(`prevProps` 없음)와 갱신(`commitUpdate` → `oldProps` 동반)에서 똑같이 재사용해 "생성과 갱신"을 하나의 형태로 통일한다. prop 적용은 `applyNodeProps`(공통 transform·이벤트) → `applyRenderableNodeProps`(fill·stroke) → `applyShape/TextProps`(그리기)로 겹겹이 쌓인 체인이며, 각 단계가 `prevProps`·노드 캐시와 비교해 바뀐 것만 art 호출로 번역한다. 트리 변형은 `supportsMutation = true` 덕분에 `inject`/`injectBefore`/`eject` 세 메서드로 끝난다. 그 밖의 계약(영속·하이드레이션·뷰 트랜지션·Suspense 커밋)은 `ReactFiberConfigWithNo*` 모듈 re-export와 수십 개의 noop·throw로 비워, `isPrimaryRenderer = false`인 가벼운 secondary 렌더러를 완성한다.
