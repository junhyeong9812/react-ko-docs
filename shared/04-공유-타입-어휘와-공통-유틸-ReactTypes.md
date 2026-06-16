# 04. 공유 타입 어휘와 공통 유틸 — ReactTypes

> React 19.3.0 (main 브랜치) 기준 · `packages/shared/`

## 무엇을 / 왜

React는 하나의 패키지가 아니다. `react`(코어), `react-reconciler`(재조정 엔진), `react-dom`·`react-native-renderer`(렌더러), `react-server`·`react-client`(Flight) 등 십수 개의 패키지가 같은 객체를 주고받으며 협력한다. 이때 두 가지가 반드시 일치해야 한다.

1. **타입 어휘**: "엘리먼트란 무엇인가", "Context란 무엇인가", "Suspense에 던져지는 Promise란 무엇인가"를 모든 패키지가 **똑같은 Flow 타입**으로 이해해야 한다. reconciler가 만든 `ReactContext`를 renderer가 다른 모양으로 안다면 경계에서 깨진다.
2. **기본 연산의 동작**: `Object.assign`·`Array.isArray`·`Object.is` 같은 내장 전역은 환경(구형 브라우저, 번들러, 폴리필 유무)에 따라 미묘하게 다르거나 없을 수 있다. 또 호출부마다 `Object.assign`을 직접 쓰면 압축(minify) 후 코드가 커지고 모킹·인라이닝이 어렵다.

`packages/shared/`의 작은 파일들이 이 두 문제를 푼다. `ReactTypes.js`는 **전 패키지가 import 하는 단일 타입 사전(辭典)**이고, `assign.js`·`isArray.js`·`objectIs.js` 등은 **내장 전역을 모듈 한 겹으로 감싼 얇은 래퍼**다. 이 챕터는 "왜 굳이 한 줄짜리 파일로 감쌌는가"와 "타입 어휘가 어떻게 패키지들을 묶는가"에 집중한다.

`shared`가 export 하는 심볼·런타임 진입점(`ReactSharedInternals` 등)은 이 모듈의 다른 챕터에서 다룬다 — 여기서는 **타입과 순수 유틸**만 본다.

## 핵심 모듈 / 타입

`packages/shared/`에서 이 챕터가 다루는 파일들의 책임을 먼저 펼쳐 보자.

```
packages/shared/
│
├── ReactTypes.js        ★ 전 패키지 공유 Flow 타입 사전 (런타임 코드 0줄)
│     ├─ ReactNode / ReactNodeList / ReactText / ReactEmpty   엘리먼트 트리 어휘
│     ├─ ReactContext / ReactProvider / ReactConsumer          Context 어휘
│     ├─ Wakeable / Thenable<T> (Pending/Fulfilled/Rejected)   Suspense 어휘
│     ├─ Usable<T> / ReactFormState / RefObject                use()·폼·ref
│     └─ Suspense·SuspenseList·ViewTransition·Profiler Props    내장 컴포넌트 props
│
├── assign.js            const assign = Object.assign        (Object.assign 래퍼)
├── isArray.js           Array.isArray + Flow type guard      (배열 판별)
├── objectIs.js          Object.is + 인라인 폴리필            (SameValue 동등)
├── hasOwnProperty.js    Object.prototype.hasOwnProperty      (안전한 소유 검사)
├── getPrototypeOf.js    const getPrototypeOf = Object.getPrototypeOf
├── shallowEqual.js      얕은 비교 — objectIs + hasOwnProperty 조합
└── noop.js              export default function noop() {}    (빈 함수)
```

여기엔 두 부류가 섞여 있다. **타입만 있고 런타임 산출물이 없는 파일**(`ReactTypes.js` — 전부 `export type`/`interface`라 컴파일하면 사라진다)과, **내장 전역을 한 겹 감싼 런타임 유틸**(나머지 전부)이다. 그래서 `import type {ReactNode} from 'shared/ReactTypes'`는 번들에 한 바이트도 추가하지 않는다.

### 타입 어휘의 계층

`ReactTypes.js`의 타입들은 서로 합성된다. 핵심 골격은 "엘리먼트 트리 → Context → 비동기" 세 갈래다.

```
                       ReactNode  (렌더 가능한 한 노드)
                          │
   ┌──────────┬───────────┼────────────┬───────────────┬──────────────┐
   ▼          ▼           ▼            ▼               ▼              ▼
React$Element ReactPortal ReactText ReactFragment  ReactProvider  ReactConsumer
 <any>                    (str|num)      │           <any>          <any>
                                         │
                          ReactEmpty | Iterable<React$Node>
                          (null|void|bool)

   ReactNodeList = ReactEmpty | React$Node      ← children 자리의 표준 타입
   (한 노드 ReactNode 와 달리 "비었거나 한 React$Node" — 자식 슬롯 표현)

   ReactContext<T> ──Provider──▶ ReactContext<T>   (자기 참조)
        │   _currentValue : T            ← 현재 Provider 값 (primary 렌더러)
        │   _currentValue2: T            ← secondary 렌더러용 (이중 렌더러)
        └── Consumer ──▶ ReactConsumerType<T> { _context: ReactContext<T> }

   Thenable<T> = Untracked | Pending | Fulfilled | Rejected   (status 태그)
        ▲
        │ extends
   ThenableImpl<T>  ◀── Wakeable (then 만 있는 최소 부분집합 — Suspense가 throw)
```

`ReactNodeList`가 `children` 자리에 거의 항상 쓰이는 표준 타입이라는 점을 기억하면, 위 `SuspenseProps`·`ActivityProps`·`ProfilerProps` 등 내장 컴포넌트 props 타입이 전부 `children?: ReactNodeList`를 갖는 이유가 보인다.

## 동작 흐름 — 타입과 유틸이 패키지 경계를 건너는 길

이 챕터의 대상은 "실행되는 알고리즘"이라기보다 **빌드 시점에 어떻게 합쳐지는가**다. 두 흐름을 본다.

### 흐름 A — 타입이 컴파일에서 사라지는 길

```
 react-reconciler/src/ReactFiberNewContext.js
      │  import type {ReactContext} from 'shared/ReactTypes';
      ▼
 Flow 타입 체크 단계
      │  ReactContext<T> 의 _currentValue·Provider 모양을 검증
      │  (renderer·코어·Flight 가 같은 정의를 봤는지 보장)
      ▼
 Babel: @flow 타입 strip
      │  import type / export type → 통째로 제거
      ▼
 번들 산출물
      └─ ReactTypes 로부터 온 코드: 0 바이트
```

`ReactTypes.js`는 `@flow` 주석과 `export type`/`interface`만 들어 있다. 런타임 값이 단 하나도 없으므로(예: `const`나 `function` 없음) 타입 스트립 후 완전히 증발한다. 그래서 "모든 패키지가 import 하는 거대한 공유 파일"인데도 번들 크기에 영향이 없다.

### 흐름 B — 내장 전역이 래퍼를 거치는 길

```
 react/src/ReactBaseClasses.js
      │  import assign from 'shared/assign';
      │  assign(Component.prototype, { ... })
      ▼
 shared/assign.js
      │  const assign = Object.assign;   ← 모듈 로드 시 한 번 캡처
      ▼
 번들러(minify·inlining)
      │  · 'assign' 식별자는 압축 가능, 'Object.assign'은 불가
      │  · 한 곳만 보므로 동작 일관·테스트 모킹 1곳
      ▼
 런타임: Object.assign 호출
```

차이는 미묘하지만 의도는 분명하다. (1) 압축기는 지역 식별자 `assign`은 한 글자로 줄이지만 멤버 표현식 `Object.assign`은 못 줄인다 — 수백 호출부면 누적된다. (2) 폴리필·동작이 환경마다 갈릴 때 한 파일만 바꾸면 된다. (3) 테스트가 한 모듈만 모킹하면 전 패키지에 반영된다.

## 핵심 함수 / 타입

### `ReactContext<T>` — 왜 값 슬롯이 두 개인가

```js
export type ReactContext<T> = {
  $$typeof: symbol | number,
  Consumer: ReactConsumerType<T>,
  Provider: ReactContext<T>,
  _currentValue: T,
  _currentValue2: T,
  _threadCount: number,
  // DEV only
  _currentRenderer?: Object | null,
  _currentRenderer2?: Object | null,
  ...
};
```

Context 객체는 자기 자신이 `Provider`다(`Provider: ReactContext<T>` 자기 참조 — 19부터 `<Context>`를 직접 Provider로 쓸 수 있게 된 것의 타입 표현). 주목할 건 값 슬롯이 `_currentValue`와 `_currentValue2` **둘**이라는 점이다. React는 한 트리를 둘 이상의 renderer가 동시에 렌더할 수 있고(예: react-dom + react-art), 각 renderer가 자기 스택을 독립적으로 push/pop 해야 하므로 슬롯을 분리해 둔다. `_threadCount`는 몇 개의 renderer가 이 Context를 쓰는지 센다. `_currentRenderer`/`_currentRenderer2`는 DEV에서 "두 renderer가 같은 슬롯을 충돌 사용하지 않는지" 경고하기 위한 표식이다.

### `Wakeable` vs `Thenable<T>` — Suspense가 throw 하는 것

```js
export interface Wakeable {
  then(onFulfill: () => mixed, onReject: () => mixed): void | Wakeable;
}
...
export type Thenable<T> =
  | UntrackedThenable<T>
  | PendingThenable<T>
  | FulfilledThenable<T>
  | RejectedThenable<T>;
```

`Wakeable`은 "값을 돌려줄 필요 없이 `then`만 있으면 된다"는 **최소 부분집합**이다 — Suspense 경계가 컴포넌트가 throw 한 것을 받아 "끝나면 다시 깨워줘"라고만 쓰기 때문이다. 반면 `Thenable<T>`는 값을 해소(resolve)하는 Promise의 부분집합이고, `status` 필드(`'pending'`/`'fulfilled'`/`'rejected'`)로 태그된 유니온이다. React는 이 `status`/`value`/`reason`을 thenable에 직접 기록해 캐시처럼 쓴다(다시 throw 됐을 때 동기적으로 값을 꺼내기 위함). `Usable<T> = Thenable<T> | ReactContext<T>`가 바로 `use()` 훅이 받을 수 있는 두 종류를 묶은 타입이다.

### `objectIs` — 폴리필을 인라인한 동등 비교

```js
function is(x: any, y: any) {
  return (
    (x === y && (x !== 0 || 1 / x === 1 / y)) || (x !== x && y !== y) // eslint-disable-line no-self-compare
  );
}

const objectIs: (x: any, y: any) => boolean =
  // $FlowFixMe[method-unbinding]
  typeof Object.is === 'function' ? Object.is : is;
```

React의 동등 비교(상태 변경 감지, `useState`·`useMemo`의 의존성 비교 등)는 `===`가 아니라 **`Object.is`(SameValue) 의미**를 쓴다. 이유는 두 경계 케이스다 — `+0`과 `-0`은 `===`로 같지만 구분해야 하고(`1 / x === 1 / y`로 `Infinity` vs `-Infinity` 판별), `NaN`은 `===`로 다르지만 같다고 봐야 한다(`x !== x && y !== y` — 자기 자신과 다른 유일한 값이 `NaN`). 파일 상단 주석이 밝히듯 **소비자가 자기 폴리필을 싣지 않아도 되도록** 폴리필을 인라인했고, 런타임에 네이티브 `Object.is`가 있으면 그것을 쓰고 없으면 `is`로 폴백한다.

### `isArray` — 런타임 + Flow 타입 가드

```js
declare function isArray<T>(
  v: T,
  // eslint-disable-next-line
): v is T extends $ReadOnlyArray<mixed> ? T : empty;

const isArrayImpl = Array.isArray;

function isArray(a: mixed): boolean {
  return isArrayImpl(a);
}
```

런타임 본체는 그냥 `Array.isArray` 호출이다. 진짜 가치는 위의 `declare function` 시그니처다 — Flow에게 "`isArray(x)`가 `true`면 `x`는 배열로 좁혀진다(type refinement)"고 알려주는 **타입 가드**다. `Array.isArray`를 직접 쓰면 Flow가 이 정제를 못 해서 호출부마다 캐스팅이 필요한데, 이 래퍼가 그걸 한 곳에서 해결한다. 모듈 로드 시 `Array.isArray`를 `isArrayImpl`로 캡처해 두는 것도 `assign`과 같은 압축·일관성 의도다.

### `shallowEqual` — 얕은 비교의 표준 구현

```js
import is from './objectIs';
import hasOwnProperty from './hasOwnProperty';

function shallowEqual(objA: mixed, objB: mixed): boolean {
  if (is(objA, objB)) {
    return true;                       // 같은 참조거나 SameValue면 끝
  }
  if (
    typeof objA !== 'object' || objA === null ||
    typeof objB !== 'object' || objB === null
  ) {
    return false;                      // 한쪽이라도 객체가 아니면 다름
  }
  const keysA = Object.keys(objA);
  const keysB = Object.keys(objB);
  if (keysA.length !== keysB.length) {
    return false;                      // 키 개수부터 다르면 다름
  }
  for (let i = 0; i < keysA.length; i++) {
    const currentKey = keysA[i];
    if (
      !hasOwnProperty.call(objB, currentKey) ||
      // $FlowFixMe[incompatible-use] lost refinement of `objB`
      !is(objA[currentKey], objB[currentKey])
    ) {
      return false;                    // B에 없는 키거나 값이 다르면 다름
    }
  }
  return true;
}
```

`shallowEqual`은 두 객체를 **한 단계만** 비교한다 — 각 키의 값을 `objectIs`로 비교할 뿐, 값이 객체면 그 안까지 들어가지 않는다. 동작 순서는 위에서 아래로 점점 비싼 검사다. (1) `is`로 동일 참조/원시값 단락(short-circuit), (2) 객체 여부 검사, (3) 키 개수 비교, (4) A의 각 키가 B에도 **자기 소유 프로퍼티로** 존재하고 값이 SameValue인지. 여기서 `hasOwnProperty.call(objB, ...)`를 쓰는 이유는 다음 함수에서 설명한다.

이 함수가 React에서 차지하는 자리는 크다. `React.PureComponent`/`shouldComponentUpdate` 기본 동작과 `React.memo`의 기본 비교가 전부 이 함수다.

- `react-reconciler/src/ReactFiberClassComponent.js`의 `checkShouldComponentUpdate`는 `PureComponent`일 때 `!shallowEqual(oldProps, newProps) || !shallowEqual(oldState, newState)`로 리렌더 여부를 정한다.
- `react-reconciler/src/ReactFiberBeginWork.js`의 `SimpleMemoComponent` 경로는 `compare = compare !== null ? compare : shallowEqual`로, `React.memo`에 비교 함수를 안 넘기면 `shallowEqual`을 기본값으로 쓴다.

즉 "props가 얕게 같으면 리렌더를 건너뛴다"는 React의 흔한 최적화가 바로 이 한 함수에 모여 있다.

### `hasOwnProperty` — 왜 메서드를 떼어 보관하는가

```js
// $FlowFixMe[method-unbinding]
const hasOwnProperty = Object.prototype.hasOwnProperty;
```

`obj.hasOwnProperty(key)`를 직접 부르지 않고 `Object.prototype`에서 떼어내 `hasOwnProperty.call(obj, key)`로 쓰는 이유가 있다. 첫째, 객체가 그 메서드를 **가려버릴(shadow)** 수 있다 — `{hasOwnProperty: 'foo'}` 같은 데이터나 `Object.create(null)`로 만든 prototype 없는 객체에는 `obj.hasOwnProperty`가 없거나 호출 불가다. props·state·JSON 입력은 임의의 키를 가질 수 있으므로 prototype 메서드를 빌려 쓰는 게 안전하다. 둘째, `shallowEqual`처럼 `for...in`이 아닌 `Object.keys` + `hasOwnProperty.call`을 조합하면 상속된 키는 보지 않고 자기 소유 키만 정확히 비교한다.

### `getPrototypeOf` / `noop` — 가장 작은 래퍼들

`getPrototypeOf`는 `Object.getPrototypeOf`의 단순 별칭이다. Flight 직렬화(`ReactFlightServer.js` 등)에서 "이 객체가 평범한 plain object인지" 판별할 때 prototype을 `Object.prototype`이나 `null`과 비교하는 식으로 쓰인다 — 직접 객체를 통한 접근이 아니라 모듈 래퍼를 거쳐 일관·압축 이점을 얻는다.

`noop`는 빈 함수 하나다. "콜백 자리에 아무것도 안 하는 함수가 필요한" 곳에서 매번 `() => {}`를 새로 만들지 않고 **공유 인스턴스 하나**를 재사용하기 위함이다(할당 절약 + 동일 참조 비교 가능).

## 설계 포인트 / 확장점

- **타입은 런타임 비용 0.** `ReactTypes.js`는 의도적으로 값이 하나도 없는 "순수 타입 파일"이다. 그래서 어느 패키지가 import 해도 번들에 영향이 없고, 모든 패키지가 같은 모양의 객체를 주고받는다는 **단일 출처**가 된다. fork도 분기도 없다 — 이 파일만은 전 빌드 공통이다.
- **내장 전역을 감싸는 패턴은 일관 정책이다.** `assign`·`isArray`·`objectIs`·`hasOwnProperty`·`getPrototypeOf`는 전부 "내장을 모듈 로드 시 한 번 캡처해 default export" 하는 같은 모양이다. 이유는 셋 — ① 압축(멤버 표현식은 못 줄이지만 지역 식별자는 줄인다), ② 환경별 폴백/폴리필을 한 곳에서(`objectIs`가 대표), ③ Flow 타입 가드 부여(`isArray`가 대표). 이건 우연이 아니라 `packages/shared/`의 명시적 컨벤션이다.
- **`objectIs`는 React 동등 의미의 단일 출처.** `useState`의 bailout, `useMemo`/`useEffect`의 의존성 비교, `shallowEqual` 내부까지 모두 이 SameValue 비교를 공유한다. `+0/-0`·`NaN` 처리가 한 곳에 있으므로 React 전체의 "값이 바뀌었나" 판단이 일관된다.
- **`shallowEqual`은 깊지 않다 — 의도된 한계.** 한 단계만 비교하므로 중첩 객체를 매번 새로 만들면 PureComponent·memo의 최적화가 무력화된다. 이건 버그가 아니라 "참조 안정성을 호출자가 책임진다"는 React의 일관된 계약이다.
- **fork 주의.** 이 챕터의 파일들은 환경별 fork(`*.www.js` 등)가 없는 진짜 공통 파일이다. 다만 `assign` 등이 감싸는 내장 전역의 **실제 구현**은 런타임 환경이 제공하므로, 구형 환경 호환은 빌드 타깃과 폴리필 설정에 달려 있다(코드 자체의 if 분기는 `objectIs`의 네이티브/폴백 선택뿐이다).

## 정리

`packages/shared/`의 이 파일들은 "전 패키지가 공유하는 어휘와 기본 연산"을 한 곳에 모은다. `ReactTypes.js`는 `ReactNode`·`ReactNodeList`(엘리먼트 트리), `ReactContext`/`Provider`/`Consumer`(Context, 이중 렌더러를 위한 `_currentValue2` 포함), `Wakeable`/`Thenable<T>`(Suspense·`use()`) 같은 타입을 정의하는 **런타임 비용 0의 단일 타입 사전**이다. `assign`·`isArray`·`objectIs`·`hasOwnProperty`·`getPrototypeOf`·`noop`은 내장 전역을 모듈 한 겹으로 감싸 압축·일관·폴백·타입 가드를 얻는 얇은 래퍼들이며, 그 위에서 `shallowEqual`이 `objectIs` + `hasOwnProperty`를 조합해 `PureComponent`·`React.memo`의 기본 얕은 비교를 구현한다. 작고 눈에 안 띄지만, 이 사전과 래퍼가 React 패키지들을 같은 언어로 말하게 묶는 바닥층이다.
