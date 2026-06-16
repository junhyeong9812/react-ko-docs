# 01. 공개 API와 Surface — 리액트 트리를 ART에 꽂는 진입점

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-art@19.3.0`

## 무엇을 / 왜

`react-art`는 [ART](https://github.com/sebmarkbage/art)라는 벡터 그래픽 라이브러리(Canvas·SVG·VML을 한 API로 추상화한 것) 위에 React 컴포넌트 레이어를 씌운 렌더러다. 즉 `<Group>`·`<Shape>`·`<Text>` 같은 JSX를 쓰면 그것이 실제 ART 노드로 그려진다. 이 챕터는 그 패키지의 **진입점 두 파일** — `packages/react-art/src/ReactART.js`와 `packages/react-art/src/ReactARTInternals.js` — 만 다룬다.

핵심 질문은 하나다. **react-dom처럼 `ReactDOM.render(<App/>, domNode)`로 명시적 마운트를 하지 않는데, 어떻게 React 트리가 ART에 연결되는가?** 답은 `Surface` 컴포넌트에 숨어 있다. `Surface`는 평범한 클래스 컴포넌트처럼 보이지만, 자신의 생명주기 메서드 안에서 **react-reconciler에 새 컨테이너 루트를 만들고 자식들을 그 루트에 동기 커밋한다.** 다시 말해 `Surface`는 컴포넌트인 동시에 **미니 렌더러 진입점**이다. 이 "브리지" 구조를 이해하는 것이 이 챕터의 목표다.

호스트 노드를 실제로 만들고 갱신하는 host config(`ReactFiberConfigART.js`)는 다음 챕터에서 다루므로 여기서는 링크로만 넘긴다.

## 핵심 모듈 / 타입

진입점은 단 두 파일이고, 노출하는 것은 컴포넌트(또는 타입 문자열)와 fill 객체 몇 개뿐이다.

```
┌─────────────────────────────────────────────────────────────────┐
│  packages/react-art/src/ReactART.js   (공개 API + Surface 브리지) │
│                                                                   │
│   export ─┬─ Surface     ← React.Component (브리지, 자체 루트)     │
│           ├─ Text        ← React.Component (문자열 자식 래퍼)      │
│           ├─ Group       = TYPES.GROUP      ('Group' 문자열)       │
│           ├─ Shape       = TYPES.SHAPE      ('Shape' 문자열)       │
│           ├─ ClippingRectangle = TYPES.CLIPPING_RECTANGLE          │
│           ├─ Path        = Mode.Path        (ART 경로 빌더)        │
│           ├─ Transform   = art/core/transform                     │
│           └─ LinearGradient / RadialGradient / Pattern (fill 객체) │
│                                                                   │
│   Mode.setCurrent(FastNoSideEffects)   ← ART 렌더 모드 선택        │
│   injectIntoDevTools()                 ← DevTools 연결            │
└───────────────────────────┬───────────────────────────────────────┘
                            │ import { TYPES, childrenAsString }
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│  packages/react-art/src/ReactARTInternals.js  (보조 상수/유틸)    │
│                                                                   │
│   TYPES        = { CLIPPING_RECTANGLE, GROUP, SHAPE, TEXT }       │
│   EVENT_TYPES  = { onClick→'click', onMouseMove→'mousemove', ... } │
│   childrenAsString(children)  → 자식을 문자열로 평탄화            │
└─────────────────────────────────────────────────────────────────┘
```

여기서 가장 중요한 구분은 **"진짜 컴포넌트"와 "타입 문자열"**이다.

- `Surface`와 `Text`는 `React.Component`를 상속한 **실제 클래스 컴포넌트**다. 추가 동작(루트 생성·문자열 변환)이 필요해서 코드가 있다.
- `Group`·`Shape`·`ClippingRectangle`은 컴포넌트가 아니라 **그냥 문자열**이다. `Group`은 말 그대로 `'Group'`이라는 문자열을 export한 것이다. JSX에서 `<Group>`을 쓰면 `React.createElement('Group', ...)`이 되고, reconciler는 이 문자열 타입을 호스트 컴포넌트로 취급한다. 그 문자열을 실제 ART 노드로 바꾸는 일은 host config의 `createInstance`가 `switch (type)`으로 처리한다(2장).

### TYPES — 호스트 타입의 단일 출처

```js
// packages/react-art/src/ReactARTInternals.js
export const TYPES = {
  CLIPPING_RECTANGLE: 'ClippingRectangle',
  GROUP: 'Group',
  SHAPE: 'Shape',
  TEXT: 'Text',
};
```

이 객체가 react-art의 호스트 타입 문자열을 한곳에 모은 **단일 출처**다. `ReactART.js`는 이걸 그대로 공개 API로 재노출하고, host config(`ReactFiberConfigART.js`)는 같은 상수를 import해 `createInstance`의 `switch`에서 분기 키로 쓴다. 즉 공개 컴포넌트 이름과 내부 분기 키가 **같은 상수**라서 어긋날 수 없다.

```js
// packages/react-art/src/ReactART.js (재노출)
export const ClippingRectangle = TYPES.CLIPPING_RECTANGLE;
export const Group = TYPES.GROUP;
export const Shape = TYPES.SHAPE;
export const Path = Mode.Path;
export {LinearGradient, Pattern, RadialGradient, Surface, Text, Transform};
```

`Path`만 결이 다르다. `Path`는 React 컴포넌트도 타입 문자열도 아니라 **ART가 제공하는 경로 빌더(`Mode.Path`)**다. `<Shape d={...}/>`의 `d` prop을 만들 때 쓰는 헬퍼이지, 트리에 꽂는 노드가 아니다.

## 동작 흐름 — `<Surface>`가 마운트되면 일어나는 일

대표 시나리오: 어떤 react-dom 앱 안에 `<Surface width={300} height={150}><Group>...</Group></Surface>`가 들어 있다고 하자. react-dom이 이 `Surface`를 마운트하는 순간부터를 따라간다.

```
 react-dom 트리                              react-art 내부 (자체 루트)
 ─────────────                              ────────────────────────────
 <Surface> 마운트
      │
      │ render() 호출
      ▼
 ┌──────────────────────────┐
 │ <Tag ref={...} .../>      │  ← Mode.Surface.tagName (canvas/svg 등)
 │  실제 DOM 노드는 비어 있음 │     자식(children)은 여기서 렌더하지 않음!
 └────────────┬─────────────┘
              │ DOM 커밋 후 ref 채워짐
              ▼
 componentDidMount()
   1. this._surface = Mode.Surface(+w, +h, tagRef)   ← ART surface 생성
   2. createContainer(_surface, ...) ───────────────▶  ┌────────────────────┐
        this._mountNode = 새 FiberRoot                  │ react-reconciler   │
   3. updateContainerSync(children, _mountNode, this)──▶│  FiberRoot         │
        SyncLane 으로 자식 트리 스케줄                   │  (ART 컨테이너)     │
   4. flushSyncWork() ──────────────────────────────▶  │  동기 렌더+커밋     │
        지금 즉시 렌더+커밋 → ART 노드 생성             └─────────┬──────────┘
                                                                  │
                                                                  ▼
                                                       ReactFiberConfigART
                                                       createInstance('Group')
                                                       → Mode.Group() ...
                                                       → _surface 위에 그림
```

여기서 결정적인 점: `Surface.render()`는 **자신의 자식을 렌더하지 않는다.** 빈 placeholder 태그(`<Tag/>`) 하나만 돌려준다. 자식(`this.props.children`)은 react-dom 트리가 아니라, `componentDidMount`에서 만든 **별도의 ART 컨테이너 루트** 안으로 들어간다. 이렇게 두 개의 독립된 reconciler 루트(상위는 DOM 루트, 하위는 ART 루트)가 `Surface`라는 한 컴포넌트에서 이어 붙는다.

### 왜 "동기" 커밋인가

`componentDidMount`·`componentDidUpdate`·`componentWillUnmount` 세 곳 모두 동일한 두 줄로 끝난다.

```js
// We synchronously flush updates coming from above so that they commit together
// and so that refs resolve before the parent life cycles.
updateContainerSync(this.props.children, this._mountNode, this);
flushSyncWork();
```

주석이 이유를 직접 말한다. 위(부모 DOM 트리)에서 내려온 갱신을 **동기적으로 함께 커밋**해서 (1) 부모와 ART 자식의 갱신이 한 프레임에 묶이고, (2) **부모의 생명주기가 끝나기 전에 ART 쪽 ref가 채워지도록** 하기 위함이다. 만약 자식 트리를 동시성 모드로 느긋하게 커밋하면, 부모 `componentDidUpdate`가 끝난 시점에 ART 노드의 ref가 아직 `null`일 수 있다. `updateContainerSync`(SyncLane) + `flushSyncWork`(즉시 flush) 조합이 이 타이밍을 보장한다.

`componentWillUnmount`은 같은 패턴으로 `null`을 커밋한다 — 자식 트리를 빈 트리로 갱신하면 reconciler가 ART 노드들을 정리(언마운트)한다.

## 핵심 함수

### `Surface.componentDidMount` — 루트 생성과 첫 커밋

```js
componentDidMount() {
  const {height, width} = this.props;

  this._surface = Mode.Surface(+width, +height, this._tagRef);

  this._mountNode = createContainer(
    this._surface,
    disableLegacyMode ? ConcurrentRoot : LegacyRoot,
    null, false, false, '',
    defaultOnUncaughtError,
    defaultOnCaughtError,
    defaultOnRecoverableError,
    defaultOnDefaultTransitionIndicator,
    null,
  );
  updateContainerSync(this.props.children, this._mountNode, this);
  flushSyncWork();
}
```

세 함수가 react-reconciler에서 직접 import된 **브리지 API**다(`react-reconciler/src/ReactFiberReconciler.js`).

- `createContainer(containerInfo, tag, ...)` — 새 `FiberRoot`를 만든다. 첫 인자 `this._surface`가 **컨테이너 정보**로, 이 루트의 모든 호스트 작업이 이 ART surface 위에서 일어난다. `tag`는 루트 모드 선택인데, `disableLegacyMode` 플래그에 따라 `ConcurrentRoot` 또는 `LegacyRoot`를 고른다. 뒤따르는 4개의 `defaultOn*Error`/`defaultOnDefaultTransitionIndicator`는 reconciler가 제공하는 기본 에러·전환 핸들러를 그대로 가져다 쓴 것이다(react-art가 따로 커스텀하지 않음).
- `updateContainerSync(element, container, parentComponent)` — 주어진 element(`this.props.children`)를 그 컨테이너에 **SyncLane으로** 스케줄한다. 세 번째 인자로 `this`(Surface 인스턴스)를 넘기는데, 이는 context 등을 위해 **부모 컴포넌트**를 연결하는 용도다 — 그래서 ART 자식 트리도 상위 DOM 트리의 context를 이어받는다.
- `flushSyncWork()` — 방금 스케줄한 동기 작업을 **지금 즉시** 렌더·커밋한다. 이 호출이 반환될 때면 ART 노드가 이미 만들어져 있다.

### `Surface.componentDidUpdate` — resize와 재커밋

```js
componentDidUpdate(prevProps, prevState) {
  const props = this.props;
  if (props.height !== prevProps.height || props.width !== prevProps.width) {
    this._surface.resize(+props.width, +props.height);
  }
  updateContainerSync(this.props.children, this._mountNode, this);
  flushSyncWork();
  if (this._surface.render) {
    this._surface.render();
  }
}
```

업데이트 시에는 surface를 새로 만들지 않고 기존 `this._mountNode`를 **재사용**해 자식을 다시 커밋한다. width/height가 바뀌었으면 먼저 ART surface를 `resize`하고, 커밋이 끝난 뒤 일부 ART 모드(예: Canvas)가 요구하는 `this._surface.render()`로 실제 픽셀을 그린다. `this._surface.render`가 함수일 때만 부른다 — SVG 모드처럼 즉시 반영되는 모드는 이 메서드가 없다.

### `Text.render`와 `childrenAsString` — 문자열만 받는 텍스트

`Group`·`Shape`와 달리 `Text`가 진짜 컴포넌트인 이유는, 자식을 **문자열로 평탄화**해야 하기 때문이다.

```js
// ReactART.js — Text
render() {
  const T = TYPES.TEXT;            // 'Text' 호스트 타입
  return (
    <T {...this.props} ref={t => (this._text = t)}>
      {childrenAsString(this.props.children)}
    </T>
  );
}
```

```js
// ReactARTInternals.js
export function childrenAsString(children) {
  if (!children) {
    return '';
  } else if (typeof children === 'string') {
    return children;
  } else if (children.length) {
    return children.join('');
  } else {
    return '';
  }
}
```

`<Text>`의 자식은 컴포넌트로 렌더되는 게 아니라 ART 텍스트 노드의 문자열 인자가 되어야 한다. 그래서 `Text`는 자식을 `childrenAsString`으로 이어 붙인 단일 문자열로 바꿔 `'Text'` 호스트 타입에 넘긴다. 코드 주석이 짚듯 **"문자열로 렌더되는 자식만 가질 수 있다"** — `<Text>` 안에 다른 컴포넌트를 중첩할 수 없다는 제약이 이 변환에서 비롯된다. `childrenAsString`은 host config의 `Shape`에서 `d`(path) 문자열을 만들 때도 재사용된다(2장).

### `EVENT_TYPES` — 이벤트 prop 매핑 테이블

```js
// ReactARTInternals.js
export const EVENT_TYPES = {
  onClick: 'click',
  onMouseMove: 'mousemove',
  onMouseOver: 'mouseover',
  onMouseOut: 'mouseout',
  onMouseUp: 'mouseup',
  onMouseDown: 'mousedown',
};
```

`EVENT_TYPES`는 진입점 파일에서 직접 쓰이지 않고 **host config로 넘어가는 데이터**다. `<Shape onClick={fn}/>`처럼 쓴 React식 prop 이름(`onClick`)을 ART 노드의 네이티브 이벤트 이름(`'click'`)으로 바꾸는 매핑표로, `ReactFiberConfigART.js`가 인스턴스를 만들 때 이 표를 순회하며 리스너를 단다. react-art의 이벤트가 합성 이벤트 시스템(react-dom의 그것)이 아니라 **ART 노드에 직접 거는 단순한 리스너**라는 점이 여기서 드러난다.

## 설계 포인트 / 확장점

- **Surface = 컴포넌트이자 렌더러 진입점(브리지).** react-art에는 `render(element, container)` 같은 별도 공개 진입 함수가 없다. 대신 `Surface`가 자기 생명주기 안에서 `createContainer`로 자체 루트를 열어, "react-dom 트리 안에 박힌 react-art 트리"라는 중첩 렌더러 구조를 만든다. 이는 react-reconciler가 **호스트 비종속**(`ReactFiberConfig.*`로 호스트를 갈아끼움)이기에 가능한, 커스텀 렌더러 작성 패턴의 가장 작은 실례다.
- **타입 문자열 재노출 패턴.** 대부분의 "컴포넌트"가 사실 `TYPES`의 문자열이다. 코드를 가질 필요가 없는 호스트 원소(Group/Shape/ClippingRectangle)는 컴포넌트로 감싸지 않고 타입 문자열을 그대로 export해, 분기 처리를 전부 host config의 `createInstance`로 모은다. 공개 이름과 내부 분기 키가 같은 `TYPES` 상수라 동기화 문제가 없다.
- **`Mode.setCurrent`로 고르는 ART 렌더 모드.** 모듈 최상단에서 ART의 출력 백엔드를 한 번 선택한다.

  ```js
  import Mode from 'art/modes/current';
  import FastNoSideEffects from 'art/modes/fast-noSideEffects';
  Mode.setCurrent(
    // Change to 'art/modes/dom' for easier debugging via SVG
    FastNoSideEffects,
  );
  ```

  기본은 `fast-noSideEffects`(Canvas 기반, 부수효과 최소화)지만, 주석대로 `'art/modes/dom'`으로 바꾸면 SVG로 출력돼 디버깅이 쉬워진다. 이것은 **빌드 fork가 아니라 모듈 로드 시 한 번 실행되는 런타임 설정**이다 — `Surface.render()`가 쓰는 `Mode.Surface.tagName`(canvas/svg)과 host config가 만드는 노드 종류가 모두 이 선택을 따른다.
- **`injectIntoDevTools()` 한 줄.** 모듈 로드 시 호출되어 React DevTools가 ART 트리도 인식하게 한다. react-reconciler가 제공하는 표준 훅으로, 커스텀 렌더러가 DevTools에 자신을 등록하는 공통 방법이다.
- **fill 객체(`LinearGradient`/`RadialGradient`/`Pattern`).** 이들은 트리에 꽂는 노드가 아니라 `<Shape fill={new LinearGradient(...)}/>`처럼 **prop 값으로 쓰는 헬퍼**다. 생성자가 인자를 `this._args`로 저장해 뒀다가, host config가 노드에 채색할 때 `applyFill(node)`를 불러 `node.fillLinear(...)` 등 ART API로 위임한다. 주석이 `API design not finalized`라 명시한, 아직 실험적인 표면이다.

## 정리

`react-art`의 진입점은 두 파일이다. `ReactARTInternals.js`는 호스트 타입 문자열(`TYPES`)·이벤트 매핑(`EVENT_TYPES`)·문자열 평탄화(`childrenAsString`)라는 보조 데이터를 단일 출처로 모으고, `ReactART.js`는 그것을 공개 API로 재노출하면서 두 개의 진짜 컴포넌트(`Surface`·`Text`)만 코드로 구현한다. 핵심은 `Surface`다 — 평범한 컴포넌트처럼 보이지만 `componentDidMount/Update/WillUnmount`에서 `createContainer`로 **자체 ART 컨테이너 루트**를 만들고, `updateContainerSync`(SyncLane) + `flushSyncWork`로 자식 트리를 **동기 커밋**해 react-reconciler에 연결한다. 이 동기 브리지가 부모 DOM 트리와 ART 자식 트리의 갱신·ref 타이밍을 한 프레임에 묶는다. 문자열 타입을 실제 ART 노드로 바꾸는 일과 `EVENT_TYPES`·fill 객체가 실제로 소비되는 host config는 다음 챕터에서 다룬다 (`packages/react-art/src/ReactFiberConfigART.js`).
