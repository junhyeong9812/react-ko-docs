# 04. 컴포넌트 래퍼 — forwardRef·memo·lazy와 클래스 베이스

> React 19.3.0 (main 브랜치) 기준 · `packages/react/src/`

## 무엇을 / 왜

`React.forwardRef`, `React.memo`, `React.lazy`는 이름만 보면 "컴포넌트를 감싸 동작을 바꿔주는 함수"처럼 보인다. 하지만 이 셋은 **렌더링을 전혀 하지 않는다.** 호출해도 컴포넌트가 실행되지 않고, ref가 전달되지 않으며, 메모이제이션 비교도 일어나지 않는다.

이들이 실제로 하는 일은 한 가지다 — **`$$typeof` 심볼로 "꼬리표"를 단 평범한 객체 하나를 만들어 반환**하는 것. 그 객체는 "나는 forwardRef다", "나는 memo다"라고 자기 종류만 선언할 뿐이고, 실제 해석과 실행은 전부 `react-reconciler`(Fiber)가 나중에 맡는다. 즉 `react` 패키지의 이 파일들은 **서술(description)만 만드는 공장**이고, 동작은 소비자에게 위임한다.

이 챕터는 그 공통 패턴을 세 래퍼에서 확인하고, 특히

- `lazy`의 `Uninitialized → Pending → Resolved/Rejected` **상태머신**(`_payload`/`_init`),
- `Component`/`PureComponent` 베이스 클래스가 `setState`를 어떻게 **`ReactNoopUpdateQueue`에 위임했다가 렌더러가 진짜 updater를 주입**하는지

를 깊게 다룬다. 같은 "서술만 만들고 해석은 위임한다"는 사고가 함수형 래퍼와 클래스 베이스 양쪽에 똑같이 흐른다는 점이 이 챕터의 핵심이다.

> `createElement`가 이 객체들을 `type`으로 받아 어떻게 element를 만드는지는 [03. createElement와 JSX](./03-createElement와-JSX.md) 영역이고, reconciler가 `$$typeof`를 보고 어떤 Fiber로 변환하는지의 세부는 `react-reconciler`의 몫이다. 여기서는 `react` 패키지가 만드는 객체의 모양과 의미까지만 본다.

## 핵심 모듈 / 타입

다섯 개의 작은 파일이 두 부류로 나뉜다. 위 셋은 함수형 래퍼(서술 객체 공장), 아래 둘은 클래스 베이스다.

```
packages/react/src/
│
├── ReactForwardRef.js     forwardRef()  → {$$typeof: REACT_FORWARD_REF_TYPE, render}
├── ReactMemo.js           memo()        → {$$typeof: REACT_MEMO_TYPE, type, compare}
├── ReactLazy.js           lazy()        → {$$typeof: REACT_LAZY_TYPE, _payload, _init}
│                          └─ lazyInitializer: 상태머신 (Uninit→Pending→Resolved/Rejected)
│
├── ReactBaseClasses.js    Component / PureComponent
│                          └─ setState/forceUpdate → this.updater 에 위임
└── ReactNoopUpdateQueue.js  마운트 전 기본 updater (전부 no-op + DEV 경고)

         $$typeof 심볼의 출처
         shared/ReactSymbols.js
         REACT_FORWARD_REF_TYPE = Symbol.for('react.forward_ref')
         REACT_MEMO_TYPE        = Symbol.for('react.memo')
         REACT_LAZY_TYPE        = Symbol.for('react.lazy')
```

`$$typeof`에 쓰이는 심볼은 모두 `Symbol.for(...)`로 만든다(`packages/shared/ReactSymbols.js`). `Symbol.for`는 전역 심볼 레지스트리에서 같은 키면 같은 심볼을 돌려주므로, 번들이 여러 개여도(예: 라이브러리와 앱이 각자 React를 가져와도) **문자열 키만 같으면 동일 심볼**로 인식된다. 이것이 "이 객체가 진짜 React forwardRef인가"를 신뢰성 있게 판별하는 토대다.

세 래퍼가 공유하는 "꼬리표 객체"의 모양을 한눈에 비교하면 다음과 같다.

```
 forwardRef(render)                memo(type, compare)              lazy(ctor)
 ┌───────────────────────┐        ┌───────────────────────┐       ┌───────────────────────┐
 │ $$typeof: FORWARD_REF │        │ $$typeof: MEMO        │       │ $$typeof: LAZY        │
 │ render: <fn>          │        │ type:    <comp>       │       │ _payload: {…상태…}    │
 └───────────────────────┘        │ compare: <fn>|null    │       │ _init:   lazyInit     │
                                  └───────────────────────┘       └───────────────────────┘
   "이 함수에 ref를            "이 컴포넌트를 props가          "이 thenable을 풀어서
    두 번째 인자로 줘라"         얕게 같으면 건너뛰어라"          나오는 컴포넌트를 써라"
```

세 객체 모두 **렌더 로직을 담지 않는다.** `render`/`type`/`_init`은 "나중에 reconciler가 무엇을 호출/비교/해석해야 하는지"에 대한 데이터일 뿐이다.

## 동작 흐름 — 서술 객체가 만들어지고 해석되기까지

세 래퍼의 생애는 동일한 2막 구조다. **1막(react 패키지)**에서 꼬리표 객체가 만들어지고, **2막(reconciler)**에서 `$$typeof`를 보고 해석된다.

```
 [1막: react 패키지 — 서술 생성]            [2막: react-reconciler — 해석/실행]

 forwardRef(render)                          element.type.$$typeof === FORWARD_REF
   └▶ {$$typeof: FORWARD_REF, render} ──┐      └▶ Fiber.tag = ForwardRef(11)
                                        │         render(props, ref) 호출
 memo(Comp, compare)                    │
   └▶ {$$typeof: MEMO, type, compare} ──┼──▶  element.type.$$typeof === MEMO
                                        │         └▶ Fiber.tag = MemoComponent(14)
                                        │            또는 SimpleMemoComponent(15)
                                        │            compare(prev, next) || shallowEqual → bailout?
 lazy(ctor)                             │
   └▶ {$$typeof: LAZY,            ──────┘      element.type.$$typeof === LAZY
        _payload, _init: lazyInit}               └▶ Fiber.tag = LazyComponent(16)
                                                    resolveLazy → _init(_payload) → 실 컴포넌트
                                                    풀린 컴포넌트로 tag 재지정
```

`react` 패키지(1막)에는 **분기나 실행이 전혀 없다.** 단지 객체를 만들 뿐이다. 2막에서 `react-reconciler`가 `element.type.$$typeof`를 보고 Fiber의 `tag`(작업 종류)를 정한다. 그 매핑은 `packages/react-reconciler/src/ReactWorkTags.js`에 상수로 정의돼 있다.

```js
export const ForwardRef = 11;
export const MemoComponent = 14;
export const SimpleMemoComponent = 15;
export const LazyComponent = 16;
```

여기서 핵심은 **`react`와 `react-reconciler`의 책임 경계**다. `react`는 "이게 무엇인지"라는 데이터(꼬리표 + 페이로드)만 만들고, "그래서 무엇을 하는지"라는 행동은 전부 reconciler가 결정한다. 덕분에 같은 forwardRef 객체가 DOM 렌더러든 Native 렌더러든 Test 렌더러든 그대로 흘러갈 수 있다 — 해석하는 쪽만 다를 뿐이다.

## 핵심 함수

### `forwardRef` / `memo` — 거의 같은 두 줄

두 함수의 본질은 각각 객체 리터럴 하나다. `forwardRef`(`packages/react/src/ReactForwardRef.js`):

```js
const elementType = {
  $$typeof: REACT_FORWARD_REF_TYPE,
  render,
};
...
return elementType;
```

`render`는 `(props, ref) => React$Node` 시그니처의 함수다. forwardRef는 이 함수를 **그냥 객체 안에 넣어둔다.** ref를 props로 합치거나 호출하는 일은 일어나지 않는다. 나중에 reconciler가 `ForwardRef` 태그를 처리할 때 `render(props, ref)`를 직접 호출하면서 두 번째 인자로 ref를 넘겨준다 — "ref 전달"이라는 forwardRef의 의미는 사실 reconciler 쪽에 구현돼 있고, 여기서는 그 약속을 담은 데이터만 만든다.

`memo`(`packages/react/src/ReactMemo.js`)도 모양이 같다.

```js
const elementType = {
  $$typeof: REACT_MEMO_TYPE,
  type,
  compare: compare === undefined ? null : compare,
};
```

`type`은 감쌀 컴포넌트, `compare`는 선택적 비교 함수다. 인자를 주지 않으면 `null`로 저장한다. 이 `null`이 의미가 있다 — reconciler가 `compare`가 `null`이면 **기본 얕은 비교(`shallowEqual`)로 대체**한다. `react` 패키지는 "기본값을 쓰라"는 신호로 `null`만 남기고, 실제 기본 비교 함수는 reconciler가 소유한다.

```js
// packages/react-reconciler/src/ReactFiberBeginWork.js (updateMemoComponent)
let compare = Component.compare;
compare = compare !== null ? compare : shallowEqual;
if (compare(prevProps, nextProps) && current.ref === workInProgress.ref) {
  return bailoutOnAlreadyFinishedWork(current, workInProgress, renderLanes);
}
```

두 파일 모두 나머지 코드는 `__DEV__` 블록(잘못된 사용 경고와 `displayName` getter/setter 정의)뿐이다. 예컨대 `forwardRef`는 `memo`를 잘못 감싸면 경고하고(`forwardRef(memo(...))` 대신 `memo(forwardRef(...))`를 쓰라고), `render`가 함수가 아니거나 인자 개수가 0/2가 아니면 경고한다. 이 경고들은 프로덕션 빌드에서 통째로 제거되므로 런타임 동작에는 영향이 없다.

> **memo의 두 가지 Fiber 태그.** reconciler는 memo를 `MemoComponent`(14)와 `SimpleMemoComponent`(15) 둘로 나눠 처리한다. 감싼 `type`이 평범한 함수 컴포넌트이고 `compare`도 없으면 더 가벼운 `SimpleMemoComponent` 경로(`updateSimpleMemoComponent`)로 빠져, 별도의 자식 Fiber 없이 바로 얕은 비교 후 bailout한다. 이 최적화 판정도 전부 reconciler 쪽이며, `react` 패키지가 만드는 객체는 한 종류뿐이다.

### `lazy` — 상태를 품은 서술 객체

`lazy`(`packages/react/src/ReactLazy.js`)는 다른 둘보다 한 단계 깊다. 단순히 꼬리표만 다는 게 아니라, **시간에 따라 변하는 상태(payload)**를 함께 담는다.

```js
export function lazy<T>(
  ctor: () => Thenable<{default: T, ...}>,
): LazyComponent<T, Payload<T>> {
  const payload: Payload<T> = {
    _status: Uninitialized,
    _result: ctor,
  };

  const lazyType: LazyComponent<T, Payload<T>> = {
    $$typeof: REACT_LAZY_TYPE,
    _payload: payload,
    _init: lazyInitializer,
  };
  ...
  return lazyType;
}
```

여기서 두 필드의 역할이 핵심이다.

- **`_payload`** — 상태 가방. 처음엔 `{_status: -1(Uninitialized), _result: ctor}`로, `_result`에 사용자가 준 로더 함수(`() => import('./X')`)를 담는다. 상태가 진행되면 `_result`의 의미가 "로더 → 진행 중 thenable → 해결된 모듈 → 에러"로 바뀐다(**한 필드, 네 의미**).
- **`_init`** — 페이로드를 한 단계 전진시키고 현재 결과를 꺼내는 함수(`lazyInitializer`). reconciler는 이 객체의 내부 구조를 모른 채 `_init(_payload)`만 호출하면 된다.

reconciler가 lazy를 만나면 결국 이 한 줄로 귀결된다(`packages/react-reconciler/src/ReactFiberThenable.js`의 `resolveLazy`):

```js
const payload = lazyType._payload;
const init = lazyType._init;
return init(payload);
```

즉 reconciler는 `_payload`가 무슨 상태인지 신경 쓰지 않고 `_init`을 부른다. 상태 전이의 전 책임은 `lazyInitializer` 안에 캡슐화돼 있다.

### `lazyInitializer` — Uninitialized→Pending→Resolved/Rejected 상태머신

이 함수가 이 챕터에서 가장 중요하다. `_status` 상수 네 개가 상태 집합이다.

```js
const Uninitialized = -1;
const Pending = 0;
const Resolved = 1;
const Rejected = 2;
```

`lazyInitializer`는 호출될 때마다 현재 `_status`를 보고 적절히 행동한다. 전체 상태 전이를 흐름도로 그리면 다음과 같다.

```
 init(payload) 호출 (reconciler가 lazy Fiber를 만날 때마다)
        │
        ▼
 _status === Uninitialized(-1)? ──── no ──┐
        │ yes                              │
        ▼                                  │
   ctor() 호출 → thenable 획득             │
   thenable.then(onResolve, onReject) 등록 │
        │                                  │
        │ (then 콜백은 비동기 — 지금은 안 옴)│
        ▼                                  │
   여전히 Uninitialized면                  │
   _status = Pending(0)                    │
   _result = thenable                      │
        │                                  │
        ├──────────────────────────────────┤
        ▼                                  ▼
 _status === Resolved(1)?            _status 검사 (전이 후/재호출 시)
   yes │                                   │
       ▼                  ┌────────────────┼────────────────┐
   moduleObject =         ▼                ▼                ▼
   _result            Pending(0)       Resolved(1)      Rejected(2)
   return                 │                │                │
   moduleObject.default   │ throw          │ return         │ throw
       │                  │ _result        │ default        │ _result
       ▼                  │ (=thenable)    ▼                ▼
   ✅ 실 컴포넌트 반환    │             ✅ 컴포넌트      ❌ 에러 전파
                          ▼
                    ⏸ Suspense가 thenable을
                       catch → 폴백 표시
```

함수의 끝부분(`_status` 분기)을 보면 두 출구만 있다.

```js
if (payload._status === Resolved) {
  const moduleObject = payload._result;
  ...
  return moduleObject.default;
} else {
  throw payload._result;
}
```

- **Resolved이면** `_result.default`(동적 import의 default export)를 **반환**한다. reconciler는 이 반환값을 진짜 컴포넌트로 삼는다.
- **그 외(Pending/Rejected)이면** `_result`를 **던진다(throw).** Pending이면 `_result`는 진행 중인 thenable이고, 이걸 던지면 가장 가까운 Suspense 경계가 잡아서 폴백을 보여주고 thenable이 풀리면 재시도한다. Rejected이면 `_result`는 에러이고, 던지면 에러 경계(Error Boundary)까지 전파된다.

여기서 React Suspense의 "던지기로 일시중단(suspend)을 표현한다"는 핵심 관습이 드러난다. `lazyInitializer`는 "아직 준비 안 됨"을 **return이 아니라 throw**로 신호하고, 그 throw의 의미 해석(폴백 표시·재시도)은 상위의 Suspense가 맡는다.

상태 전이 부분(`Uninitialized`일 때)에서 눈여겨볼 설계가 두 가지 있다.

```js
const ctor = payload._result;
const thenable = ctor();
thenable.then(
  moduleObject => {
    if (payload._status === Pending || payload._status === Uninitialized) {
      const resolved: ResolvedPayload<T> = payload as any;
      resolved._status = Resolved;
      resolved._result = moduleObject;
      ...
    }
  },
  error => {
    if (payload._status === Pending || payload._status === Uninitialized) {
      const rejected: RejectedPayload = payload as any;
      rejected._status = Rejected;
      rejected._result = error;
      ...
    }
  },
);
if (payload._status === Uninitialized) {
  const pending: PendingPayload = payload as any;
  pending._status = Pending;
  pending._result = thenable;
}
```

첫째, `then` 콜백 안에서 `_status`가 아직 Pending/Uninitialized일 때만 전이한다. 이미 다른 상태로 갔으면 덮어쓰지 않는다 — 동시성 환경에서 같은 lazy가 여러 번 초기화돼도 결과가 꼬이지 않게 하는 가드다. 둘째, `then` 등록을 **먼저** 하고 그 뒤에 `_status = Pending`을 찍는다. 동기적으로 즉시 resolve되는 thenable이라면 `then` 콜백이 이미 Resolved로 만들어놨을 수 있으므로, 마지막 `if (payload._status === Uninitialized)` 검사로 "아직 안 풀렸을 때만" Pending으로 표시한다.

또 하나, 주석이 강조하듯 `ctor()`가 던지거나 thenable이 없으면 **상태를 Uninitialized로 둔 채 다음 호출에서 다시 시도**한다. 즉 초기 로딩 실패가 곧바로 영구 실패가 되지 않고, 다음 렌더에서 재시도된다(`_status`를 전진시키지 않으니 다시 `ctor()`부터 시작).

> `_debugInfo`/`_ioInfo`와 관련한 `__DEV__ && enableAsyncDebugInfo` 블록은 비동기 디버깅(언제 lazy 요청이 시작/완료됐는지 기록)을 위한 부가 정보이며, 상태머신의 본질과는 무관하다. 프로덕션에서는 전부 제거된다.

### `Component` / `PureComponent` — updater 위임과 주입

클래스 베이스(`packages/react/src/ReactBaseClasses.js`)도 "행동을 직접 하지 않고 위임한다"는 같은 사고를 따른다. 생성자는 단순하다.

```js
function Component(props, context, updater) {
  this.props = props;
  this.context = context;
  this.refs = emptyObject;
  // We initialize the default updater but the real one gets injected by the
  // renderer.
  this.updater = updater || ReactNoopUpdateQueue;
}
```

핵심은 `this.updater`다. 사용자가 `class extends React.Component`로 정의한 컴포넌트는 자기 인스턴스를 직접 만들지 않는다 — reconciler가 마운트 시점에 인스턴스를 생성하면서 **진짜 updater를 세 번째 인자로 주입**한다. 그 전(또는 렌더러 밖에서 단독 생성된 경우)에는 인자가 없으니 `ReactNoopUpdateQueue`가 기본값으로 들어간다. 그래서 `setState`/`forceUpdate`의 구현은 베이스 클래스에 없고, **updater에 그대로 넘긴다.**

```js
Component.prototype.setState = function (partialState, callback) {
  if (
    typeof partialState !== 'object' &&
    typeof partialState !== 'function' &&
    partialState != null
  ) {
    throw new Error(
      'takes an object of state variables to update or a ' +
        'function which returns an object of state variables.',
    );
  }
  this.updater.enqueueSetState(this, partialState, callback, 'setState');
};

Component.prototype.forceUpdate = function (callback) {
  this.updater.enqueueForceUpdate(this, callback, 'forceUpdate');
};
```

`setState`가 직접 하는 일은 인자 타입 검증뿐이고, 실제 큐잉은 `this.updater.enqueueSetState(...)`로 위임한다. 마운트 후라면 이 updater는 reconciler가 주입한 진짜 큐(스케줄링까지 연결된)이고, 마운트 전이라면 `ReactNoopUpdateQueue`다.

```
   setState() ──▶ this.updater.enqueueSetState(this, ...)
                            │
            ┌───────────────┴────────────────┐
            ▼                                ▼
   마운트 전 (기본값)               마운트 후 (렌더러 주입)
   ReactNoopUpdateQueue            classComponentUpdater
   → warnNoop (DEV 경고만)         → enqueueUpdate + scheduleUpdateOnFiber
   → 아무 일도 안 일어남            → 실제 리렌더 예약
```

reconciler가 클래스 컴포넌트와 함수 컴포넌트를 구별하는 표식도 이 파일에 있다.

```js
Component.prototype.isReactComponent = {};
...
pureComponentPrototype.isPureReactComponent = true;
```

`isReactComponent`는 빈 객체지만 **존재 자체가 신호**다 — reconciler는 어떤 컴포넌트의 `prototype.isReactComponent`가 있으면 "new로 인스턴스화하는 클래스 컴포넌트"로, 없으면 함수 컴포넌트로 판정한다. 앞서 본 `mountLazyComponent`에서 풀린 컴포넌트의 종류를 가르는 분기가 바로 이것이다.

```js
// packages/react-reconciler/src/ReactFiberBeginWork.js (mountLazyComponent)
let Component = resolveLazy(lazyComponent);
workInProgress.type = Component;
if (typeof Component === 'function') {
  if (isFunctionClassComponent(Component)) {   // prototype.isReactComponent 검사
    workInProgress.tag = ClassComponent;
    ...
  } else {
    workInProgress.tag = FunctionComponent;
    ...
  }
}
```

`PureComponent`는 `Component`를 거의 그대로 복제하되 `isPureReactComponent = true`만 더한다. 이 플래그가 있으면 reconciler가 `shouldComponentUpdate`를 직접 구현하지 않은 경우 **props/state를 얕게 비교해 자동으로 bailout**한다(memo의 클래스 버전인 셈). 프로토타입 연결은 `ComponentDummy`를 거쳐 한 번의 프로토타입 점프를 줄이고, `assign(pureComponentPrototype, Component.prototype)`으로 `setState`/`forceUpdate`를 복사해 추가 점프 없이 쓰도록 했다.

### `ReactNoopUpdateQueue` — 마운트 전의 안전한 no-op

`ReactNoopUpdateQueue`(`packages/react/src/ReactNoopUpdateQueue.js`)는 베이스 클래스의 기본 updater다. 모든 메서드가 **아무 일도 하지 않고**, DEV에서는 경고만 한다.

```js
const ReactNoopUpdateQueue = {
  isMounted: function (publicInstance) {
    return false;
  },
  enqueueForceUpdate: function (publicInstance, callback, callerName) {
    warnNoop(publicInstance, 'forceUpdate');
  },
  enqueueReplaceState: function (publicInstance, completeState, callback, callerName) {
    warnNoop(publicInstance, 'replaceState');
  },
  enqueueSetState: function (publicInstance, partialState, callback, callerName) {
    warnNoop(publicInstance, 'setState');
  },
};
```

이 객체가 존재하는 이유는 **null 검사를 흩뿌리지 않기 위해서**다. `setState`는 항상 `this.updater.enqueueSetState(...)`를 부를 수 있고(`this.updater`가 절대 `undefined`가 아니므로), 마운트 전이면 그게 조용히 무시된다. `warnNoop`은 "아직 마운트되지 않은 컴포넌트에 setState를 호출했다"는 흔한 실수를 컴포넌트 이름과 함께 한 번만 경고한다(`didWarnStateUpdateForUnmountedComponent`로 중복 억제). 이는 전형적인 **널 오브젝트 패턴(Null Object Pattern)**이다 — "아무 것도 안 하는 유효한 구현"을 기본값으로 두어 호출부를 단순하게 유지한다.

## 설계 포인트 / 확장점

- **공통 패턴: 서술과 해석의 분리.** forwardRef·memo·lazy는 모두 `$$typeof` 꼬리표 객체만 만들고, "그래서 무엇을 하는가"는 `react-reconciler`가 `ReactWorkTags`로 매핑해 실행한다. `react` 패키지에는 렌더링·비교·ref 전달 로직이 없다. 이 경계 덕분에 같은 객체가 모든 렌더러(DOM/Native/Test)에서 동일하게 통한다.
- **`Symbol.for`로 번들 경계를 넘는 식별.** `$$typeof` 심볼은 전역 레지스트리 기반이라, React 인스턴스가 여러 개 섞여도 문자열 키만 같으면 같은 종류로 인식된다. 유효성 판별(`isValidElementType` 등)의 신뢰성이 여기서 나온다.
- **lazy: 한 필드 네 의미 + throw로 일시중단 표현.** `_payload._result`는 로더→thenable→모듈→에러로 의미가 변한다. 준비 안 됨을 return이 아니라 **throw**로 신호해 Suspense가 잡게 하고, 상태 전이는 `then` 콜백의 `_status` 가드로 동시성 안전을 확보한다. 초기화 실패는 상태를 전진시키지 않아 다음 렌더에서 재시도된다.
- **클래스 베이스: updater 위임 + 주입.** `setState`/`forceUpdate`는 `this.updater`에 위임만 하고, 진짜 동작은 렌더러가 마운트 시 주입하는 updater에 있다. 마운트 전 기본값 `ReactNoopUpdateQueue`(널 오브젝트)가 호출부의 null 검사를 없앤다. `isReactComponent`/`isPureReactComponent`는 값이 아니라 **존재로** 클래스 종류를 알리는 마커다.
- **fork 주의.** 이 다섯 파일은 모두 OSS 단일 구현으로 환경별 fork가 없다(`forks/`·`*.www.js` 변형이 없다). `__DEV__` 블록은 런타임 if 분기이지 fork가 아니며, 프로덕션 빌드에서 죽은 코드로 제거된다. 환경에 따라 갈리는 것은 이 객체들을 **해석하는** reconciler/렌더러 쪽이다.

## 정리

`forwardRef`·`memo`·`lazy`는 렌더링하지 않는다. 셋 다 `$$typeof`(각각 `REACT_FORWARD_REF_TYPE`/`REACT_MEMO_TYPE`/`REACT_LAZY_TYPE`)로 태깅된 평범한 객체 하나를 만들어 반환할 뿐이고, 그 객체의 `render`/`type`/`_init`을 "무엇을 호출·비교·해석할지"의 데이터로 삼아 `react-reconciler`가 나중에 `ReactWorkTags`로 매핑해 실행한다. `lazy`는 여기에 `Uninitialized→Pending→Resolved/Rejected` 상태머신을 더해, `_init(_payload)` 한 번의 호출로 상태를 전진시키고 준비됨이면 모듈을 반환·아니면 thenable/에러를 throw해 Suspense에 위임한다. 클래스 베이스 `Component`/`PureComponent`도 같은 사고를 따른다 — `setState`는 `this.updater`에 위임하고, 마운트 전엔 no-op인 `ReactNoopUpdateQueue`가, 마운트 후엔 렌더러가 주입한 진짜 updater가 그 자리를 채운다. 함수형 래퍼든 클래스든, `react` 패키지는 **"무엇인지"만 서술하고 "무엇을 하는지"는 소비자에게 넘긴다**는 한 가지 원칙으로 일관된다.
