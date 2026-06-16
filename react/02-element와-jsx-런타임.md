# 02. Element와 JSX 런타임 — 화면이 아니라 객체를 만든다

> React 19.3.0 (main 브랜치) 기준 · `packages/react/src/jsx/`, `packages/react/src/ReactChildren.js`

## 무엇을 / 왜

`<div className="box">hello</div>`라고 쓰면 화면에 무언가가 그려질 것 같지만, 실제로 일어나는 일은 훨씬 시시하다. **그냥 평범한 객체 하나가 만들어진다.**

```js
{ $$typeof: Symbol(react.transitional.element), type: 'div', key: null, props: { className: 'box', children: 'hello' } }
```

이 챕터의 한 가지 핵심 사실은 이것이다 — **React Element는 DOM도 컴포넌트 인스턴스도 아닌, `$$typeof`·`type`·`key`·`props`를 가진 불변(immutable) 데이터다.** 화면에 무엇을 그릴지 *기술하는* 설명서일 뿐, 그리는 행위는 나중에 reconciler와 renderer가 한다(이 챕터 밖이다 — [../react-reconciler/README.md](../react-reconciler/README.md) 참고).

그래서 `react` 패키지에서 가장 자주 호출되는 코드는 "이 객체를 만드는 함수들"이다. 그리고 그 경로가 둘로 갈린다.

1. **컴파일러용 런타임**: `jsx` / `jsxs` / `jsxDEV` — Babel·SWC·React Compiler가 JSX를 변환할 때 부르는 진입점.
2. **레거시 수동 호출**: `createElement` — 컴파일 없이 손으로 부르는 옛 API.

여기에 element를 복제하는 `cloneElement`, element 여부를 판정하는 `isValidElement`, 그리고 `props.children`이라는 임의 중첩 구조를 안전하게 순회하는 `React.Children`까지가 **"element 데이터 구조 한 묶음"**이다. 이 챕터는 그 묶음을 통째로 다룬다.

## 핵심 모듈 / 타입

다섯 파일이 협력한다. 그러나 실질적 구현은 `ReactJSXElement.js` 하나에 거의 다 들어 있고, 나머지는 **진입점·fork·소비자**다.

```
 ┌─────────────────────────────────────────────────────────────────────┐
 │  진입점 (번들러가 빌드 조건에 따라 고른다)                            │
 │                                                                       │
 │  react/jsx-runtime      → src/jsx/ReactJSX.js        (클라이언트)     │
 │  react/jsx-dev-runtime  → src/jsx/ReactJSX.js                         │
 │  react/jsx-runtime                                                    │
 │    (react-server 조건) → src/jsx/ReactJSXServer.js  (RSC 빌드)        │
 │  React.createElement / cloneElement / isValidElement                  │
 │    (ReactClient.js · ReactServer.js 가 재노출)                         │
 │  React.Children.{map,forEach,count,toArray,only}                      │
 │    (ReactChildren.js)                                                 │
 └───────────────────────────────┬─────────────────────────────────────┘
                                  │ 전부 아래로 수렴
                                  ▼
 ┌─────────────────────────────────────────────────────────────────────┐
 │  src/jsx/ReactJSXElement.js   ★ 실제 구현                             │
 │                                                                       │
 │   jsxProd ─┐                                                          │
 │   jsxDEV ──┼─▶ ReactElement(type, key, props, owner, dbgStack, dbgTask)│
 │   createElement ┘            └─ $$typeof·type·key·props 객체 생성     │
 │                                                                       │
 │   cloneElement / cloneAndReplaceKey  (기존 element → 새 element)       │
 │   isValidElement / isLazyType        ($$typeof 태그 검사)             │
 │   validateChildKeys (dev)            key 누락 검증                     │
 └───────────────────────────────┬─────────────────────────────────────┘
                                  │ cloneAndReplaceKey / isValidElement 재사용
                                  ▼
 ┌─────────────────────────────────────────────────────────────────────┐
 │  src/ReactChildren.js                                                 │
 │   mapIntoArray (재귀 순회) → map/forEach/count/toArray/only          │
 │   안정적인 key 경로(".0:1") 생성 + cloneAndReplaceKey 로 재키잉       │
 └─────────────────────────────────────────────────────────────────────┘
```

### `ReactJSX.js` vs `ReactJSXServer.js` — 내용이 같은 fork

두 파일은 현재 **바이트 단위로 동일**하다. 둘 다 아래처럼 `ReactJSXElement.js`의 함수를 빌드 모드(`__DEV__`)에 맞춰 골라 export 한다.

```js
const jsx: any = __DEV__
  ? jsxProdSignatureRunningInDevWithDynamicChildren
  : jsxProd;
const jsxs: any = __DEV__
  ? jsxProdSignatureRunningInDevWithStaticChildren
  : jsxProd;
const jsxDEV: any = __DEV__ ? _jsxDEV : undefined;
```

그런데 왜 둘로 나눠 둘까? `react/jsx-runtime`의 기본 export는 `ReactJSX.js`이지만, **`react-server` 조건**(React Server Components 빌드)에서는 `jsx-runtime.react-server.js`가 `ReactJSXServer.js`를 가리킨다. 지금은 내용이 같아도 **서버용 동작이 갈라질 자리를 미리 비워 둔 파일 교체 fork**다. 런타임 `if` 분기가 아니라 번들 조건에 따라 *파일 자체가 바뀐다*는 점이 핵심이다(STYLE-GUIDE §7의 fork 주의).

### element 객체의 두 모양 — prod vs dev

`ReactElement` 팩토리가 만드는 객체는 빌드에 따라 모양이 다르다. 이걸 모르면 dev에서 보이던 `_owner`·`_debugStack`이 prod에 없다고 당황한다.

```
   ┌─────────── PROD ───────────┐     ┌──────────────── DEV ────────────────┐
   │ $$typeof  REACT_ELEMENT_TYPE│     │ $$typeof  REACT_ELEMENT_TYPE         │
   │ type                        │     │ type                                │
   │ key                         │     │ key                                 │
   │ ref      (= props.ref)      │     │ props                               │
   │ props                       │     │ _owner                              │
   └─────────────────────────────┘     │ ref      (non-enum getter, 경고)    │
     평범한 5필드 객체                   │ _store.validated (non-enum)         │
                                        │ _debugInfo / _debugStack / _debugTask│
                                        │ → Object.freeze(props), freeze(el)  │
                                        └──────────────────────────────────────┘
```

prod 객체는 정말로 `{$$typeof, type, key, ref, props}` 다섯 필드뿐이다. dev에서는 `ref`가 **접근 시 경고를 내는 non-enumerable getter**로 바뀌고(React 19에서 `element.ref`는 제거됨 — `props.ref`가 진실의 원천), 디버깅용 필드(`_owner`, `_debugStack`, `_debugTask`, `_store.validated`)가 붙은 뒤 `Object.freeze`로 통째로 동결된다.

## 동작 흐름

### 흐름 ① — `<Foo key="x" a={1}>kids</Foo>`가 객체가 되기까지 (jsx 경로)

컴파일러는 위 JSX를 대략 `jsx(Foo, {a: 1, children: 'kids'}, "x")`로 바꾼다. key가 별도 인자로 빠지는 게 포인트다.

```
 컴파일된 코드:  jsx(Foo, {a:1, children:'kids'}, "x")
      │
      │  (__DEV__ ? jsxProdSignatureRunningInDevWithDynamicChildren : jsxProd)
      ▼
 ┌─ PROD ────────────────────┐        ┌─ DEV ──────────────────────────────┐
 │ jsxProd(type,config,key)  │        │ owner stack(Error) · debugTask 생성 │
 │                           │        │        ▼                            │
 │                           │        │ jsxDEVImpl(...)                     │
 │                           │        │  · validateChildKeys(children)      │
 │                           │        │  · key 스프레드 경고                │
 └────────────┬──────────────┘        └────────────┬───────────────────────┘
              │  공통 로직 (양쪽 동일)              │
              ▼                                     ▼
   key 확정:  maybeKey("x") 우선, 없으면 config.key (스프레드된 key)
              key = '' + maybeKey      ← 문자열로 강제 변환
              │
   props 확정: 'key' in config 아니면 → props = config  (객체 그대로 재사용!)
              그렇지 않으면 key 뺀 새 객체로 복사
              │
              ▼
   ReactElement(type, key, props, getOwner(), debugStack, debugTask)
              │
              ▼
   { $$typeof, type:Foo, key:"x", props:{a:1, children:'kids'} }   ← 완성
```

여기서 jsx 런타임만의 최적화가 드러난다. `config`에 `key`가 스프레드로 섞여 있지 않으면(`!('key' in config)`) **`config` 객체를 새 props로 복사 없이 그대로 쓴다.** 컴파일러는 호출마다 항상 새 객체를 넘긴다고 보장하기 때문에 안전하다. 손으로 부르는 `createElement`는 이 보장이 없어 항상 새 객체를 만든다(흐름 ②).

### 흐름 ② — `createElement(type, config, child1, child2, ...)` (레거시 경로)

```
 createElement('ul', {className:'list'}, <li/>, <li/>)
      │
      │  dev: validateChildKeys(각 child) · 옛 JSX transform 경고(__self 감지)
      ▼
 props = {}                              ← 항상 새 객체
 key  = config.key 있으면 '' + config.key, 없으면 null
 config 순회 → key·__self·__source 제외한 prop만 props 로 복사
      │
      ▼
 children = arguments 에서 추출 (가변 인자)
   · 인자 1개  → props.children = child
   · 인자 N개  → props.children = [child1, ..., childN]
      │
      ▼
 defaultProps 해석:  type.defaultProps 의 빠진 값 채움   ← jsx 경로엔 없음
      │
      ▼
 ReactElement('ul', null, props, getOwner(), dbgStack, dbgTask)
```

jsx 경로와의 차이가 이 흐름에 응축돼 있다.

- **children 위치**: `createElement`는 children을 *가변 인자*로 받아 직접 `props.children`에 채운다. jsx는 children이 이미 `config.children`에 들어 있다.
- **defaultProps 해석**: `createElement`만 `type.defaultProps`를 채운다. (함수 컴포넌트의 defaultProps는 폐기 수순이라, 컴파일러 대상인 jsx 런타임은 이 처리를 하지 않는다.)
- **`__self` / `__source` 필터링**: `createElement`는 이 둘을 props에서 걸러낸다. jsx 변환은 애초에 이들을 props로 넘기지 않으므로 거를 필요가 없다.
- **key 스프레드 경고 없음**: jsx 런타임은 `{...props}`로 key가 섞이면 dev 경고를 내지만, `createElement`는 내지 않는다.

### 흐름 ③ — `React.Children.map`이 중첩 children을 평탄화하며 재키잉

`props.children`은 단일 노드일 수도, 배열일 수도, 배열의 배열일 수도, 이터레이터일 수도 있다. `Children.map`은 이 임의 구조를 **깊이 우선으로 순회하며 평탄한 1차원 배열**로 만들고, 각 element에 **위치에서 유도한 안정적인 key**를 새로 박는다.

```
 children = [ <a/>, [ <b/>, <c key="k"/> ] ]
      │  mapChildren → mapIntoArray(children, result, '', '', cb)
      ▼
 mapIntoArray 재귀 (nameSoFar 로 경로 누적, SEPARATOR='.', SUBSEPARATOR=':')
   배열 진입 → nextNamePrefix = '.'  (최상위)
   ├─ i=0  <a/>     nextName='.0'      → leaf, cb 호출 → key 경로 '.0'
   └─ i=1  [..]     nextName='.1'      → 다시 배열, prefix='.1:'
        ├─ i=0  <b/>      nextName='.1:0'  → key 경로 '.1:0'
        └─ i=1  <c key="k"/> nextName='.1:1' → 명시 key 'k' → '.1:$k/...'
      ▼
 각 leaf 에서: mappedChild = callback(child)
   mappedChild 가 element 면
     → cloneAndReplaceKey(mappedChild, 누적된 key 경로)   ← 재키잉
   배열이면 → 다시 mapIntoArray 로 평탄화
      ▼
 result = [ {..key:'.0'}, {..key:'.1:0'}, {..key:'.1:$k/.1:1'} ]
```

핵심은 **key가 "트리 안에서의 위치"로 결정된다**는 점이다. 명시 key가 없으면 인덱스를 36진수로(`index.toString(36)`), 있으면 `escape`로 안전하게 감싼 값을 쓴다. 그래서 같은 입력이면 항상 같은 key 경로가 나오고, 리렌더 사이에 element의 정체성이 흔들리지 않는다 — reconciler가 이 key로 재조정(reconciliation) 시 노드를 매칭한다.

## 핵심 함수

### `ReactElement` — 모든 길이 모이는 팩토리

```js
function ReactElement(type, key, props, owner, debugStack, debugTask) {
  const refProp = props.ref;
  const ref = refProp !== undefined ? refProp : null;
  ...
  } else {
    // In prod, `ref` is a regular property and _owner doesn't exist.
    element = {
      $$typeof: REACT_ELEMENT_TYPE,
      type,
      key,
      ref,
      props,
    };
  }
  ...
  return element;
}
```

이름은 `ReactElement`지만 **클래스가 아니다.** 주석이 못 박는다 — `new`로 부르지 말고, `instanceof`로 검사하지 말고, **`$$typeof` 필드를 `Symbol.for('react.transitional.element')`와 비교하라.** `$$typeof`를 Symbol로 둔 이유는 보안이다. 서버에서 내려온 JSON은 Symbol을 표현할 수 없으므로, 공격자가 JSON으로 가짜 element를 주입해 XSS를 일으키는 것을 차단한다.

`ref`는 더 이상 별도 인자가 아니다. 항상 `props.ref`를 진실의 원천으로 삼는다(주석: "Ignore whatever was passed as the ref argument"). prod에선 평범한 필드, dev에선 접근 시 deprecation 경고를 내는 getter다.

### `jsxProd` — key 추출과 props 재사용

`jsxProd`는 프로덕션 jsx 런타임의 본체다. key를 두 출처에서 모은다.

```js
if (maybeKey !== undefined) {
  ...
  key = '' + maybeKey;
}
if (hasValidKey(config)) {
  ...
  key = '' + config.key;
}
```

`maybeKey`(컴파일러가 세 번째 인자로 넘긴 명시 key)를 먼저 보고, `config`에 스프레드로 섞여 들어온 `key`가 또 있으면 그것으로 덮는다. 어느 쪽이든 **`'' + key`로 문자열 강제 변환**한다 — key는 언제나 문자열이다. dev에서는 그 직전 `checkKeyStringCoercion`으로 "Symbol을 key로 줬다" 같은 잘못된 강제 변환을 잡아 경고한다.

`props` 결정 로직(`!('key' in config)`이면 `config` 재사용)은 흐름 ①에서 본 그대로다. 이 한 줄이 jsx 런타임이 `createElement`보다 할당을 한 번 아끼는 지점이다.

### `jsxDEV` / `jsxDEVImpl` — dev 검증과 owner 스택

dev 빌드의 `react/jsx-dev-runtime`이 부르는 진입점이다. `jsxDEV`는 먼저 **owner 스택**(`Error('react-stack-top-frame')`)과 `console.createTask` 기반 debugTask를 만든 뒤 `jsxDEVImpl`에 넘긴다. 이 스택이 나중에 경고 메시지의 "어느 컴포넌트가 이 element를 만들었나"를 복원한다.

`jsxDEVImpl`은 prod 로직(key 추출·props 구성)에 더해 두 검증을 얹는다.

```js
const children = config.children;
if (children !== undefined) {
  if (isStaticChildren) {
    if (isArray(children)) {
      for (let i = 0; i < children.length; i++) {
        validateChildKeys(children[i]);
      }
      ...
```

`isStaticChildren`은 `jsxs`(정적 children 배열, 예: `<ul>{[...]}</ul>`)와 `jsx`(동적 단일 children)를 구분하는 플래그다. 정적 배열이면 각 원소의 key 누락을 검사하고 배열을 동결한다. 또 `config`에 `key`가 직접 들어 있으면(스프레드된 key) "key를 spread로 넘기지 말고 직접 전달하라"는 경고를 낸다.

### `cloneElement` / `cloneAndReplaceKey` — 기존 element로부터 새 element

```js
export function cloneElement(element, config, children) {
  ...
  const props = assign({}, element.props);   // 원본 props 복사
  let key = element.key;                       // key 기본값은 원본 것
  let owner = !__DEV__ ? undefined : element._owner;
  if (config != null) {
    if (hasValidRef(config)) {
      owner = __DEV__ ? getOwner() : undefined;  // ref 덮으면 owner 갱신
    }
    ...
    // config 의 prop 으로 기존 props 덮어쓰기
  }
  ...
}
```

`cloneElement`는 원본 element의 `props`를 얕게 복사한 뒤 `config`로 덮어쓴다. key는 명시되지 않으면 원본을 유지하고, `ref`를 새로 주면 owner를 현재 호출자로 갱신한다(누가 이 ref를 책임지는지가 바뀌므로). element는 불변이므로 "수정"이 아니라 항상 새 객체를 만든다.

`cloneAndReplaceKey`는 그 경량 버전이다. **type·props·owner·debug 정보는 그대로 두고 key만 갈아끼운다.** 흐름 ③에서 `Children.map`이 재키잉할 때 쓰는 게 바로 이 함수다.

```js
export function cloneAndReplaceKey(oldElement, newKey) {
  const clonedElement = ReactElement(
    oldElement.type, newKey, oldElement.props,
    !__DEV__ ? undefined : oldElement._owner,
    __DEV__ && oldElement._debugStack,
    __DEV__ && oldElement._debugTask,
  );
  if (__DEV__) {
    if (oldElement._store) {
      clonedElement._store.validated = oldElement._store.validated;
    }
  }
  return clonedElement;
}
```

### `isValidElement` — 가장 자주 쓰이는 1줄 판정

```js
export function isValidElement(object) {
  return (
    typeof object === 'object' &&
    object !== null &&
    object.$$typeof === REACT_ELEMENT_TYPE
  );
}
```

reconciler, `Children`, 서드파티 라이브러리가 "이게 element냐"를 물을 때 부르는 함수다. 본질은 **`$$typeof` 태그 한 번 비교**다. 위에서 본 보안 모델(Symbol 비교)이 그대로 이 판정의 신뢰성을 떠받친다. `isLazyType`은 같은 패턴으로 `REACT_LAZY_TYPE`을 검사한다.

### `mapIntoArray` — Children 순회의 심장

`React.Children.{map,forEach,count,toArray}`는 전부 `mapChildren → mapIntoArray` 위에 얹힌 얇은 래퍼다(`forEach`는 반환을 버리고, `count`는 호출 횟수만 세고, `toArray`는 항등 함수를 넘긴다). 실제 일은 `mapIntoArray`가 재귀로 한다.

```js
if (invokeCallback) {        // leaf (element·portal·문자열·숫자·null) 에 도달
  const child = children;
  let mappedChild = callback(child);
  const childKey =
    nameSoFar === '' ? SEPARATOR + getElementKey(child, 0) : nameSoFar;
  if (isArray(mappedChild)) {
    ...
    mapIntoArray(mappedChild, array, escapedChildKey, '', c => c);  // 평탄화
  } else if (mappedChild != null) {
    if (isValidElement(mappedChild)) {
      ...
      const newChild = cloneAndReplaceKey(mappedChild, escapedPrefix + ... + childKey);
      ...
    }
    array.push(mappedChild);
  }
  return 1;
}
```

이 함수가 책임지는 것은 셋이다.

- **평탄화**: children이 배열·이터레이터·중첩 배열이면 재귀로 내려가 leaf까지 펼친다. 콜백이 *배열을 반환*해도 다시 `mapIntoArray`로 평탄화한다 — 그래서 `map`의 결과가 1차원으로 보장된다.
- **타입 처리**: `null`·`boolean`·`undefined`는 건너뛰고(없는 것처럼), 문자열·숫자·element·portal은 leaf로 콜백에 넘긴다. `REACT_LAZY_TYPE`은 `init`으로 펼쳐 재귀하고, thenable은 `resolveThenable`로 풀어 재귀한다(RSC/`use` 연동 — 이 챕터 범위 밖). 그 외 평범한 객체는 *"Objects are not valid as a React child"* 에러를 던진다.
- **안정적 key 경로 생성**: `nameSoFar`에 `.`(SEPARATOR)와 `:`(SUBSEPARATOR)로 트리 깊이를 누적해 `.1:0` 같은 경로를 만들고, leaf가 element면 `cloneAndReplaceKey`로 그 경로를 key에 박는다. 명시 key가 있으면 `escape`(`$` 접두 + `=`/`:` 치환)로 감싸 경로와 섞어도 충돌하지 않게 한다.

`onlyChild`만 예외적으로 순회하지 않는다 — `isValidElement`로 단일 element인지 검사하고, 아니면 던지고 맞으면 그대로 돌려준다.

## 설계 포인트 / 확장점

- **불변 객체 + 보안 태그.** element는 dev에서 `Object.freeze`로 동결되는 불변 데이터다. `$$typeof`를 Symbol로 둔 것은 JSON 주입 XSS 방지책이며, `isValidElement`의 신뢰성이 여기서 나온다.
- **두 생성 경로, 한 팩토리.** `jsx`(컴파일러)와 `createElement`(수동)는 입력 규약이 다르지만(children 위치·defaultProps·`__self` 필터·props 재사용) 끝은 모두 `ReactElement` 하나로 수렴한다. 차이는 "컴파일러가 보장해 주는 것"의 양이다 — jsx는 항상 새 config라 props를 재사용할 수 있다.
- **prod/dev 시그니처 분기.** `jsx`/`jsxs`는 prod에서 동일한 `jsxProd`로 축약되고, dev에서만 owner 스택·key 검증·동결을 위해 `jsxProdSignatureRunningInDev*`로 갈린다. 서드파티가 prod로 빌드된 코드를 dev 앱에 섞어 써도 경고가 살아 있도록, **dev에 "prod 시그니처의 dev 구현"을 따로 둔** 구조다.
- **파일 교체 fork (`ReactJSX` vs `ReactJSXServer`).** 내용은 같지만 `react-server` 조건에서 후자로 교체된다. 런타임 `if`가 아니라 번들 조건 분기다 — 서버용 jsx 동작이 갈라질 확장점을 미리 열어 둔 것.
- **`enableOptimisticKey` (feature flag).** `REACT_OPTIMISTIC_KEY` 라는 특수 sentinel key를 지원하는 실험 플래그. element 생성 시 문자열 강제 변환을 건너뛰고, `Children` 헬퍼에서는 일반 key로 다루지 못해 dev 경고 후 인덱스 key로 폴백한다.
- **`_store.validated` 3-상태.** dev의 key 누락 검증은 element에 `validated`(0=미검증, 1=정적 위치라 면제, 2=검증 실패)를 비enumerable로 단다. `validateChildKeys`가 정적 위치 element를 1로 표시하고, `mapIntoArray`가 key 없이 동적 배열에 들어온 element를 2로 표시해 *renderer가 나중에 "key를 주세요" 경고를 내도록* 넘긴다.

## 정리

React Element는 화면이 아니라 **`$$typeof`·`type`·`key`·`props`를 가진 불변 객체**다 — 무엇을 그릴지 기술하는 설명서일 뿐, 실제 렌더는 reconciler의 몫이다. 이 객체를 만드는 길은 둘이다. 컴파일러가 부르는 `jsx`/`jsxs`/`jsxDEV`(props 재사용·children은 config 안)와 손으로 부르는 레거시 `createElement`(항상 새 props·가변 인자 children·defaultProps 해석)이며, 둘 다 `ReactElement` 팩토리로 수렴한다. dev에서는 owner 스택·key 검증·동결이 얹히고 prod에서는 5필드 평범한 객체로 끝난다. `cloneElement`/`cloneAndReplaceKey`는 불변 원칙대로 새 객체를 찍어내고, `isValidElement`는 `$$typeof` 한 번 비교로 element를 판정한다. 마지막으로 `React.Children`은 `mapIntoArray` 재귀로 임의 중첩 children을 평탄화하면서 `.1:0` 같은 위치 기반 key 경로를 부여해, 리렌더 사이에도 흔들리지 않는 안정적 정체성을 element에 심는다.
