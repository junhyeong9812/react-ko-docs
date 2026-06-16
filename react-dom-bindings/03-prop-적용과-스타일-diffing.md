# 03. prop 적용과 스타일 diffing

> React 19.3.0 (main 브랜치) 기준 · `packages/react-dom-bindings/src/client`

## 무엇을 / 왜

reconciler가 Fiber 트리를 다 계산하고 나면, 커밋 단계에서 실제 DOM 노드에 변경을 반영해야 한다. 그 "반영"의 본체가 이 챕터의 주제다. JSX에 쓴 `<div className="box" style={{color:'red'}} onClick={...}>`는 결국 어딘가에서 `element.setAttribute('class', 'box')`, `element.style.color = 'red'` 같은 호스트(DOM) 명령으로 번역되어야 한다.

이 번역을 담당하는 곳이 `ReactDOMComponent.js`의 두 진입점이다.

- **`setInitialProperties`** — 노드를 처음 만들 때, props 전체를 DOM에 한 번에 바른다(mount).
- **`updateProperties`** — props가 바뀌었을 때, **이전 props와 다음 props를 비교(diff)**해 바뀐 것만 DOM에 반영한다(update).

그리고 두 함수가 공통으로 호출하는 prop별 디스패처가 **`setProp`**이며, 그중 `style` prop은 `CSSPropertyOperations.js`의 **`setValueForStyles`**로 위임된다. 스타일은 객체(`{color, marginTop, ...}`)라서 prop 한 개 안에서 또 한 겹의 diff가 일어난다 — 이 "diff 안의 diff"가 이 챕터에서 가장 흥미로운 부분이다.

> 이벤트 핸들러(`onClick` 등)의 실제 위임 등록과 합성 이벤트 시스템은 [이벤트 시스템 챕터](./README.md)에서 다룬다. 여기서는 `setProp`이 이벤트 prop을 만났을 때 "무엇을 하지 않는지"만 짚는다. 하이드레이션 시의 prop 비교(`diffHydratedProperties`)도 별도 챕터의 영역이므로 링크로 넘긴다.

## 핵심 모듈 / 타입

```
 react-reconciler (커밋 단계)
        │  finalizeInitialChildren / commitUpdate  (호스트 설정 경계)
        ▼
 ReactFiberConfigDOM.js
        │  setInitialProperties(el, type, props)        ← mount
        │  updateProperties(el, type, oldProps, newProps) ← update
        ▼
 ReactDOMComponent.js
   ┌──────────────────────────────────────────────────────────────┐
   │ setInitialProperties  : props 전부를 순회 → setProp(.., null)  │
   │ updateProperties      : last/next 두 번 순회 → setProp(.., prev)│
   │ setProp(el, tag, key, value, props, prevValue)                 │
   │   switch(key):                                                 │
   │     'style'        → setValueForStyles      (CSSPropertyOps)   │
   │     'className'    → setValueForKnownAttribute('class', ..)    │
   │     'dangerouslySetInnerHTML' → el.innerHTML = ..              │
   │     'onClick'/'on*' → 이벤트 등록만, 시각 변화 없음 (return)    │
   │     default        → setValueForAttribute   (DOMPropertyOps)   │
   └───────────────┬───────────────────────────┬──────────────────┘
                   ▼                           ▼
   CSSPropertyOperations.js          DOMPropertyOperations.js
     setValueForStyles                 setValueForAttribute
     setValueForStyle                  setValueForKnownAttribute
       └ isUnitlessNumber                setValueForNamespacedAttribute
       └ hyphenateStyleName(DEV)         setValueForPropertyOnCustomComponent
       └ shorthandToLonghand(DEV 경고)
```

세 파일의 역할 분담이 명확하다.

- **`ReactDOMComponent.js`** — "어떤 prop을 어떻게 처리할지"를 아는 거대한 `switch`. tag별 특수 처리(`input`/`select`/`img` 등)와 generic 경로를 모두 품는다.
- **`CSSPropertyOperations.js`** — `style` 객체 하나를 DOM `node.style`에 바르는 전담 모듈. 단위 자동 부여(`px`)와 shorthand 경고가 여기 있다.
- **`DOMPropertyOperations.js`** — 평범한 속성을 `setAttribute`/`removeAttribute`로 안전하게 쓰는 저수준 헬퍼. 값 타입에 따라 속성을 지울지 정하는 규칙(`shouldRemoveAttribute`)이 들어 있다.

## 동작 흐름 1 — mount: `setInitialProperties`

reconciler는 새 호스트 노드를 만든 뒤 `ReactFiberConfigDOM.js`의 `finalizeInitialChildren`(또는 `createInstance` 경로)에서 `setInitialProperties`를 부른다. 이전 값이 없으므로 diff는 없다 — props를 그냥 전부 바른다.

```
 finalizeInitialChildren(el, type, props)
        │
        ▼
 setInitialProperties(el, type, props)
        │  switch(tag):
        │    'div'|'span'|... → break       (빠른 경로, 특수 처리 없음)
        │    'img'           → src/srcSet 를 "맨 마지막"에 설정
        │    'input'|'select'|'textarea'|'option' → 제어 컴포넌트 특수 처리
        │    custom element  → setPropOnCustomElement 로 순회
        │    default         → (아래 generic 루프로)
        ▼
 for (propKey in props):
     if (propValue == null) continue;       ← null/undefined prop은 건너뜀
     setProp(el, tag, propKey, propValue, props, /* prevValue */ null)
```

핵심은 마지막 generic 루프다. tag별 특수 분기에 걸리지 않는 평범한 요소는 결국 이 루프로 떨어진다.

```js
  for (const propKey in props) {
    if (!props.hasOwnProperty(propKey)) {
      continue;
    }
    const propValue = props[propKey];
    if (propValue == null) {
      continue;
    }
    setProp(domElement, tag, propKey, propValue, props, null);
  }
```

`prevValue` 자리에 `null`을 넘기는 것이 mount의 표식이다. 즉 "이전 값은 없다, 그냥 새로 발라라". `propValue == null`(null 또는 undefined)인 prop은 아예 호출하지 않는다 — 없는 속성을 굳이 지울 필요가 없기 때문이다.

`img`의 특수 처리는 흥미로운 실전 디테일이다. 주석에 따르면 Safari/Firefox는 `src`/`srcSet`가 설정되는 즉시 이미지를 가져오기 시작하므로, `crossorigin`·`sizes` 같은 요청을 바꾸는 속성이 먼저 적용되도록 **`src`/`srcSet`를 일부러 가장 마지막에** 바른다.

```js
      if (hasSrcSet) {
        setProp(domElement, tag, 'srcSet', props.srcSet, props, null);
      }
      if (hasSrc) {
        setProp(domElement, tag, 'src', props.src, props, null);
      }
```

## 동작 흐름 2 — update: `updateProperties`의 2-패스 diff

props가 바뀐 노드는 커밋 단계의 `commitUpdate`를 거친다.

```js
export function commitUpdate(
  domElement: Instance,
  type: string,
  oldProps: Props,
  newProps: Props,
  internalInstanceHandle: Object,
): void {
  // Diff and update the properties.
  updateProperties(domElement, type, oldProps, newProps);

  // Update the props handle so that we know which props are the ones with
  // with current event handlers.
  updateFiberProps(domElement, newProps);
}
```

`updateProperties` 뒤에 `updateFiberProps`로 노드에 현재 props를 다시 매달아 둔다 — 이벤트 시스템이 dispatch 시점에 "이 노드의 현재 핸들러가 뭔지" 찾을 때 이 핸들을 쓴다(이벤트 챕터 참조).

이전 React는 별도의 "update payload"(바뀐 prop 배열)를 렌더 단계에서 미리 계산해 커밋에 넘겼지만, 현재 구조는 **커밋 시점에 `lastProps`/`nextProps`를 직접 비교**한다. generic 요소의 diff는 두 번의 순회로 이뤄진다.

```js
  for (const propKey in lastProps) {
    const lastProp = lastProps[propKey];
    if (
      lastProps.hasOwnProperty(propKey) &&
      lastProp != null &&
      !nextProps.hasOwnProperty(propKey)
    ) {
      setProp(domElement, tag, propKey, null, nextProps, lastProp);
    }
  }
  for (const propKey in nextProps) {
    const nextProp = nextProps[propKey];
    const lastProp = lastProps[propKey];
    if (
      nextProps.hasOwnProperty(propKey) &&
      nextProp !== lastProp &&
      (nextProp != null || lastProp != null)
    ) {
      setProp(domElement, tag, propKey, nextProp, nextProps, lastProp);
    }
  }
```

두 루프의 책임이 다르다.

```
 ┌─ 패스 1: lastProps 순회 ── "사라진 prop 제거" ──────────────┐
 │  lastProp != null  &&  nextProps 에 그 key 가 없음           │
 │    → setProp(.., value=null, prevValue=lastProp)            │
 │      (value=null 이 곧 "이 속성을 지워라" 신호)              │
 └────────────────────────────────────────────────────────────┘
 ┌─ 패스 2: nextProps 순회 ── "추가/변경된 prop 적용" ─────────┐
 │  nextProp !== lastProp  (참조 비교로 변경 감지)             │
 │  && (nextProp != null || lastProp != null)                  │
 │    → setProp(.., value=nextProp, prevValue=lastProp)        │
 └────────────────────────────────────────────────────────────┘
```

- **패스 1**은 "이전엔 있었는데 지금 없는" prop만 골라 `value=null`로 `setProp`을 불러 제거한다. `nextProps`에도 있는 prop은 건너뛴다 — 그건 패스 2가 처리한다.
- **패스 2**는 `nextProp !== lastProp` 참조 비교로 바뀐 것만 적용한다. 같으면 DOM을 건드리지 않는다(불필요한 변형 방지). `prevValue`로 `lastProp`을 함께 넘기는 점이 mount와 다르다 — `style` 처리가 이 이전 값을 받아 안쪽 diff에 쓴다.

`input`·`select`·`textarea`·`option` 같은 제어(controlled) 요소는 이 generic 루프 앞의 tag별 분기에서 `value`/`checked`/`defaultValue`를 따로 모아 특수 처리한다(제어 컴포넌트 챕터의 영역이므로 여기선 넘긴다). custom element는 `setProp` 대신 `setPropOnCustomElement`로 분기해, prop을 가능하면 DOM **property**(속성 객체 필드)로 직접 할당한다.

## 핵심 함수

### `setProp` — prop별 디스패처

`setProp`은 prop 하나를 받아 "어떤 DOM 연산으로 번역할지"를 거대한 `switch(key)`로 결정한다. 대표적인 분기 몇 개만 보자.

```js
    case 'style': {
      setValueForStyles(domElement, value, prevValue);
      return;
    }
```

`style`은 통째로 `CSSPropertyOperations`에 위임한다. `prevValue`(이전 style 객체)를 같이 넘기는 게 핵심 — 안쪽 diff가 가능해진다.

```js
    case 'className':
      setValueForKnownAttribute(domElement, 'class', value);
      break;
```

`className`은 DOM 속성명 `class`로 바꿔 쓴다. `htmlFor`→`for`도 비슷하게 별칭(alias) 처리된다.

```js
    case 'onClick': {
      // TODO: This cast may not be sound for SVG, MathML or custom elements.
      if (value != null) {
        if (__DEV__ && typeof value !== 'function') {
          warnForInvalidEventListener(key, value);
        }
        trapClickOnNonInteractiveElement(domElement as any as HTMLElement);
      }
      return;
    }
```

여기서 prop 적용과 이벤트 시스템의 경계가 드러난다. `onClick` 핸들러 **함수 자체는 DOM에 설정되지 않는다.** React는 핸들러를 루트에 위임(delegation)해 둔 상태이므로, 여기선 비인터랙티브 요소에서도 클릭이 동작하도록 `trapClickOnNonInteractiveElement`로 트랩만 걸고 `return`한다. generic `default` 분기에서도 `on*` 패턴 prop은 "시각에 영향 없음"으로 보고 그냥 `return`한다.

```js
    case 'dangerouslySetInnerHTML': {
      if (value != null) {
        if (typeof value !== 'object' || !('__html' in value)) {
          throw new Error(
            '`props.dangerouslySetInnerHTML` must be in the form `{__html: ...}`. ...',
          );
        }
        const nextHtml: any = value.__html;
        if (nextHtml != null) {
          if (props.children != null) {
            throw new Error(
              'Can only set one of `children` or `props.dangerouslySetInnerHTML`.',
            );
          }
          domElement.innerHTML = nextHtml;
        }
      }
      break;
    }
```

`dangerouslySetInnerHTML`은 `{__html}` 형태를 강제하고 `children`과 동시 사용을 막은 뒤 `innerHTML`에 직접 쓴다. 이름의 "dangerous"가 코드에서도 그대로 — 어떤 sanitize도 하지 않는다.

그 외 평범한 속성은 generic `default`로 떨어진다.

```js
      } else {
        const attributeName = getAttributeAlias(key);
        setValueForAttribute(domElement, attributeName, value);
      }
```

마지막으로 `setProp`은 함수 끝에서 `trackHostMutation()`을 호출한다(시각 변화가 없는 분기는 위에서 early return으로 빠져나가 이를 건너뛴다). 이 호출은 reconciler의 변형 추적(`ReactFiberMutationTracking`)에 "이 커밋에서 실제 DOM이 바뀌었다"고 알리는 신호다.

### `setValueForAttribute` — 값 타입에 따른 속성 제거 규칙

generic 속성의 최종 종착지다. 여기서 "어떤 값일 때 속성을 지울지"라는 규칙(코드 주석의 `shouldRemoveAttribute`)이 구현된다.

```js
export function setValueForAttribute(
  node: Element,
  name: string,
  value: mixed,
) {
  if (isAttributeNameSafe(name)) {
    // If the prop isn't in the special list, treat it as a simple attribute.
    // shouldRemoveAttribute
    if (value === null) {
      node.removeAttribute(name);
      return;
    }
    switch (typeof value) {
      case 'undefined':
      case 'function':
      case 'symbol':
        node.removeAttribute(name);
        return;
      case 'boolean': {
        const prefix = name.toLowerCase().slice(0, 5);
        if (prefix !== 'data-' && prefix !== 'aria-') {
          node.removeAttribute(name);
          return;
        }
      }
    }
    ...
    node.setAttribute(
      name,
      enableTrustedTypesIntegration ? (value as any) : '' + (value as any),
    );
  }
}
```

`null`/`undefined`/함수/심볼은 속성을 **제거**한다. `boolean`은 미묘하다 — `data-`/`aria-` 접두사 속성만 `"true"`/`"false"` 문자열로 남기고, 그 외 boolean은 제거한다(HTML boolean 속성은 존재 여부로 의미가 정해지기 때문). 통과한 값은 문자열로 강제 변환해 `setAttribute`로 쓴다. `isAttributeNameSafe`로 속성명을 먼저 검증해 주입을 막는 것도 이 함수의 안전장치다. 이것이 update 패스 1에서 `value=null`을 넘기면 "속성 제거"로 동작하는 이유다.

### `setValueForStyles` — style prop 안의 diff

스타일은 prop 하나(`style`)가 객체라서, prop 레벨 diff(`updateProperties`)를 통과한 뒤 **객체 안에서 또 한 번 diff**가 일어난다. 이것이 `CSSPropertyOperations.js`의 핵심이다.

```js
  if (prevStyles != null) {
    ...
    for (const styleName in prevStyles) {
      if (
        prevStyles.hasOwnProperty(styleName) &&
        (styles == null || !styles.hasOwnProperty(styleName))
      ) {
        // Clear style
        const isCustomProperty = styleName.indexOf('--') === 0;
        if (isCustomProperty) {
          style.setProperty(styleName, '');
        } else if (styleName === 'float') {
          style.cssFloat = '';
        } else {
          style[styleName] = '';
        }
        trackHostMutation();
      }
    }
    for (const styleName in styles) {
      const value = styles[styleName];
      if (styles.hasOwnProperty(styleName) && prevStyles[styleName] !== value) {
        setValueForStyle(style, styleName, value);
        trackHostMutation();
      }
    }
  } else {
    for (const styleName in styles) {
      if (styles.hasOwnProperty(styleName)) {
        const value = styles[styleName];
        setValueForStyle(style, styleName, value);
      }
    }
  }
```

구조가 `updateProperties`와 똑같은 2-패스 diff다.

```
 prevStyles != null  (= update) ?
   ├─ 패스 1: prevStyles 순회 → next 에 없는 항목은 빈 문자열('')로 클리어
   │           '--*' 커스텀 속성은 style.setProperty(name,'')
   │           'float' 는 style.cssFloat = ''   (float 은 JS 예약어 회피)
   │           그 외는 style[name] = ''
   └─ 패스 2: styles 순회 → prevStyles[name] !== value 인 것만 setValueForStyle
 prevStyles == null  (= mount) ?
   └─ styles 전부를 setValueForStyle 로 한 번에 적용
```

빈 문자열 `''` 할당이 곧 "이 스타일 제거"라는 점이 핵심이다. `float`를 `cssFloat`로 바꿔 쓰는 이유는 `float`가 옛 JS 예약어라 `CSSStyleDeclaration`에서 `cssFloat`로 노출되기 때문이다.

### `setValueForStyle` 과 `isUnitlessNumber` — 숫자에 `px` 붙이기

개별 스타일 한 항목을 `node.style`에 바르는 함수다. React가 `style={{width: 10}}`을 `width: 10px`로 바꿔주는 마법이 여기에 있다.

```js
  if (value == null || typeof value === 'boolean' || value === '') {
    if (isCustomProperty) {
      style.setProperty(styleName, '');
    } else if (styleName === 'float') {
      style.cssFloat = '';
    } else {
      style[styleName] = '';
    }
  } else if (isCustomProperty) {
    style.setProperty(styleName, value);
  } else if (
    typeof value === 'number' &&
    value !== 0 &&
    !isUnitlessNumber(styleName)
  ) {
    style[styleName] = value + 'px'; // Presumes implicit 'px' suffix for unitless numbers
  } else {
    if (styleName === 'float') {
      style.cssFloat = value;
    } else {
      ...
      style[styleName] = ('' + value).trim();
    }
  }
```

값 종류별로 분기한다. `null`/`boolean`/`''`은 제거, `--*` 커스텀 속성은 `setProperty`, 그리고 **숫자이면서 0이 아니고 단위 없는 속성이 아닐 때만** `+ 'px'`를 붙인다. 마지막 조건이 `isUnitlessNumber`다.

```js
const unitlessNumbers = new Set([
  'animationIterationCount',
  'aspectRatio',
  ...
  'flex',
  'flexGrow',
  ...
  'lineHeight',
  'opacity',
  'order',
  'zIndex',
  'zoom',
  'fillOpacity', // SVG-related properties
  ...
]);
export default function (name: string): boolean {
  return unitlessNumbers.has(name);
}
```

`opacity: 0.5`, `zIndex: 10`, `lineHeight: 1.5` 같은 속성은 단위가 없는 게 정상이므로 이 Set에 들어 있어 `px`를 붙이지 않는다. 그 외 숫자(`width: 10`)는 `10px`가 된다. `0`은 단위가 무의미하므로 어떤 속성이든 `px`를 붙이지 않는다.

## 설계 포인트 / 확장점

- **2-패스 diff의 일관성.** prop 레벨(`updateProperties`)과 style 레벨(`setValueForStyles`)이 똑같은 "패스1=제거, 패스2=변경 적용" 구조를 쓴다. 제거는 `value=null`(속성) 또는 `''`(스타일), 변경 적용은 참조 비교(`!==`)로 걸러내 불필요한 DOM 변형을 피한다.

- **`setProp`은 거대한 화이트리스트 switch.** prop 이름마다 동작이 정해져 있고, 특수 처리되지 않은 것만 generic `setValueForAttribute`로 떨어진다. 이벤트(`on*`)는 시각 변화가 없으므로 일찍 `return`해 `trackHostMutation`을 건너뛴다 — 변형 추적의 정확도를 위한 의도된 early return이다.

- **`px` 자동 부여는 화이트리스트의 반대.** 단위 있는 속성을 나열하는 대신 **단위 없는 속성**(`isUnitlessNumber`)을 모아두고, 그 밖의 숫자에 일괄로 `px`를 붙인다. CSS 속성 대다수가 길이라는 현실에 맞춘 선택이다.

- **DEV 전용 안전망.** `validateShorthandPropertyCollisionInDev`는 `font`(shorthand)와 `fontVariant`(longhand)를 같이 쓸 때 발생하는 덮어쓰기 버그를 경고한다(`shorthandToLonghand` 맵 사용). `createDangerousStringForStyles`/`hyphenateStyleName`은 SSR 결과와 클라이언트 스타일을 비교하는 하이드레이션 검증에서만 쓰인다. 이들은 모두 `if (__DEV__)`로 묶여 프로덕션 번들에서 제거된다.

- **호스트 설정(host config) 경계.** reconciler는 `setInitialProperties`/`updateProperties`를 직접 알지 못한다. `ReactFiberConfigDOM.js`가 `finalizeInitialChildren`·`commitUpdate`라는 호스트 설정 인터페이스로 이들을 노출하고, reconciler는 그 인터페이스만 호출한다(forks 구조의 DOM 측 구현). 같은 자리에 react-native·react-art는 다른 구현을 끼운다.

## 정리

mount는 `setInitialProperties`가 props를 전부 순회해 `setProp(.., prevValue=null)`로 한 번에 바르고, update는 `updateProperties`가 `lastProps`/`nextProps`를 2-패스로 비교해(패스1 제거·패스2 변경 적용) 바뀐 prop만 `setProp`에 넘긴다. `setProp`은 prop 이름별 거대한 switch로, `style`은 `setValueForStyles`로, `className`은 `class` 속성으로, 이벤트는 등록만 하고 시각 변화 없이 빠지며, 나머지는 `setValueForAttribute`로 안전하게 `setAttribute`/`removeAttribute`된다. `style`은 객체이므로 한 겹 더 들어가 `setValueForStyles`가 같은 2-패스 diff를 수행하고, `setValueForStyle`이 단위 없는 속성(`isUnitlessNumber`)이 아닌 숫자에 `px`를 자동 부여한다. 이벤트 위임·제어 컴포넌트·하이드레이션 prop 비교는 각각 별도 챕터에서 이어진다.
