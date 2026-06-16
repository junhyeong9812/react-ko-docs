# 01. Fiber 노드와 작업 태그 — UI를 트리로 모델링하기

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-reconciler`

## 무엇을 / 왜

React가 화면을 그리려면 "지금 UI가 어떤 모양인지"를 메모리 안에 들고 있어야 한다. JSX(`<App/>`)는 `React.createElement`를 거쳐 가벼운 **ReactElement** 객체가 되는데, 이건 "이번 렌더에서 무엇을 그리고 싶은가"를 나타내는 **불변(immutable)·일회용** 기술서일 뿐이다. element에는 부모/형제 링크도, 호스트 인스턴스(실제 DOM 노드)도, "이번에 무슨 변경이 필요한가" 같은 작업 상태도 없다.

reconciler는 이 element들을 받아 **Fiber**라는 별도의 노드 트리로 옮겨 적는다. Fiber 하나는 화면의 한 단위(컴포넌트·DOM 요소·텍스트·Fragment 등)에 대응하며, element와 달리 **장수(long-lived)하고 가변(mutable)**이다. 이 챕터는 그 Fiber 노드의 자료구조와, 한 노드 안에 함께 담기는 세 가지 분류 정보 — `WorkTag`(노드의 종류), `Flags`(이번에 할 작업의 비트마스크), `TypeOfMode`(노드가 속한 렌더 모드) — 를 다룬다. 그리고 이 트리가 두 벌로 존재하는 **더블 버퍼링(double buffering)** 구조와 그 진입점인 `FiberRoot`까지 본다.

이 장의 자료구조는 이후 모든 챕터(`beginWork`/`completeWork`, commit, Hooks, Lanes)가 끊임없이 참조하는 토대다. "왜 element만으로는 안 되는가"에 답하는 것부터 시작한다.

핵심 질문 세 가지:

1. element는 일회용 기술서인데, 어떻게 React는 렌더 사이에 상태(state·effect·DOM 참조)를 유지하는가? → 가변·장수 Fiber 트리.
2. 화면을 멈추지 않고(중단 가능 렌더링) 새 트리를 만들면서, 어떻게 현재 화면을 안전하게 유지하는가? → current ↔ workInProgress 더블 버퍼링.
3. 28종이 넘는 컴포넌트 종류와 수십 개의 effect를 어떻게 한 노드에 효율적으로 담는가? → 정수 `tag` + 비트마스크 `flags`/`mode`.

## 핵심 타입 / 모듈

이 장이 다루는 파일과 책임은 다음과 같다. 전부 `packages/react-reconciler/src/` 아래에 있다.

```
┌─────────────────────────────────────────────────────────────────────┐
│ ReactInternalTypes.js   Fiber·FiberRoot·Dispatcher 의 Flow 타입 정의   │  [자료구조 명세]
│                         ─ "필드가 무엇이고 무슨 의미인가"의 단일 출처    │
│                                                                       │
│ ReactFiber.js           Fiber 인스턴스를 만드는 팩토리 모음            │  [생성·복제]
│   · FiberNode / createFiberImplObject   ─ 빈 노드 한 개 생성          │
│   · createWorkInProgress                ─ alternate 더블 버퍼링       │
│   · createFiberFromElement/TypeAndProps ─ element → 올바른 tag 결정    │
│   · createHostRootFiber                 ─ 트리 꼭대기 노드            │
│                                                                       │
│ ReactWorkTags.js        WorkTag 상수 (FunctionComponent=0 … =31)       │  [노드의 "종류"]
│ ReactFiberFlags.js      Flags 비트 (Placement·Update·Passive …)        │  [이번에 할 "작업"]
│ ReactTypeOfMode.js      TypeOfMode 비트 (ConcurrentMode·StrictMode …)  │  [노드의 "모드"]
│                                                                       │
│ ReactFiberRoot.js       FiberRootNode / createFiberRoot               │  [트리의 진입점]
│   · 트리 전체의 컨테이너·스케줄 상태·current 포인터 보유              │
└─────────────────────────────────────────────────────────────────────┘
```

세 분류 파일(`ReactWorkTags`·`ReactFiberFlags`·`ReactTypeOfMode`)은 전부 그냥 상수 묶음이다. 하지만 이 상수들이 Fiber 노드 한 개의 `tag`·`flags`·`mode` 필드에 들어가 "이 노드가 무엇이고, 이번에 무슨 일을 하며, 어떤 규칙을 따르는가"를 압축 표현한다. 자료구조의 의미는 거의 전부 이 세 파일에 있다.

### Fiber 노드의 필드 — 네 묶음

`ReactInternalTypes.js`의 `Fiber` 타입(89~210행)을 의미별로 네 묶음으로 나눠 보면 전체 그림이 잡힌다.

```js
export type Fiber = {
  // ── ① 정체성(Instance): 모든 버전이 공유하는 "이 노드는 무엇인가" ──
  tag: WorkTag,        // 노드의 종류 (FunctionComponent / HostComponent / ...)
  key: ReactKey,       // 형제 사이 재조정용 식별자
  elementType: any,    // element.type 원본 (재조정 동일성 비교용)
  type: any,           // 해소된 함수/클래스 (lazy·forwardRef 등은 elementType과 다름)
  stateNode: any,      // 이 fiber의 로컬 상태 — HostComponent면 실제 DOM, HostRoot면 FiberRoot

  // ── ② 트리 링크: 자식 우선 단일 연결 리스트 ──
  return: Fiber | null,   // 부모 (스택 프레임의 복귀 주소에 해당)
  child: Fiber | null,    // 첫 자식
  sibling: Fiber | null,  // 다음 형제
  index: number,

  // ── ③ 입력/출력(작업 데이터) ──
  pendingProps: any,    // 이번에 들어온 props (작업 전)
  memoizedProps: any,   // 지난 출력에 쓰인 props (작업 후)
  updateQueue: mixed,   // state 업데이트·effect 큐
  memoizedState: any,   // 확정된 state (함수 컴포넌트면 Hooks 연결 리스트)
  dependencies: Dependencies | null, // 구독 중인 context 등

  // ── ④ 작업 분류·effect·스케줄 ──
  mode: TypeOfMode,        // 이 노드가 속한 렌더 모드 (부모에게서 상속)
  flags: Flags,            // 이번 커밋에서 이 노드에 할 작업 (Placement·Update …)
  subtreeFlags: Flags,     // 자식 서브트리에 작업이 있는지 (commit 시 가지치기용)
  deletions: Array<Fiber> | null, // 삭제 예정 자식들
  lanes: Lanes,            // 이 노드의 보류 작업 우선순위
  childLanes: Lanes,       // 서브트리의 보류 작업 우선순위
  alternate: Fiber | null, // 더블 버퍼링 짝 (current ↔ workInProgress)
};
```

①은 "이 노드가 무엇인가"라는 **정체성**이다. 주석(95~98행)이 설명하듯 이 묶음은 개념적으로 하나의 "Instance"이고, 한 컴포넌트의 두 버전(current/workInProgress)이 **공유**하는 정보다. ②는 트리 구조인데, 흔한 "자식 배열" 대신 `child`(첫 자식) → `sibling`(다음 형제) → `return`(부모)으로 이어지는 **단일 연결 리스트**다. 이 모양 덕분에 reconciler는 트리를 재귀 호출 없이 포인터 이동만으로 깊이우선 순회할 수 있고, 그래서 작업을 언제든 멈췄다가(`return`을 따라 거슬러 올라가) 이어갈 수 있다 — 중단 가능 렌더링의 물리적 토대다.

③은 작업의 입력/출력이다. `pendingProps`(들어온 것)와 `memoizedProps`(처리해 출력한 것)를 나눠 들고 있어서, 둘이 같으면 "변한 게 없다"고 보고 작업을 건너뛸(bailout) 수 있다. ④가 이 챕터의 나머지 절들이 파고드는 분류·effect·스케줄 정보다.

### 단일 노드 = 트리, 트리 = 두 벌

구조를 한 장으로 보면 이렇다. 한 노드가 `child`/`sibling`/`return`으로 트리를 이루고, 각 노드가 `alternate`로 자기 짝을 가리킨다.

```
        FiberRoot (ReactFiberRoot.js)
        ├ containerInfo: 실제 DOM 컨테이너
        ├ current ───────────────┐  (지금 화면에 반영된 트리의 루트)
        └ pendingLanes 등 스케줄 상태│
                                   ▼
   current 트리 (화면)         workInProgress 트리 (작업 중)
   HostRoot(tag=3)  ◀── alternate ──▶  HostRoot'
     │ child                              │ child
     ▼                                    ▼
   App(FunctionComponent) ◀─ alternate ─▶ App'
     │ child                              │ child
     ▼                                    ▼
   div(HostComponent) ─ sibling ─▶ ...    div'
     │ stateNode = 실제 <div>             │ stateNode = (대개) 같은 <div>
     ▼ child
   "hello"(HostText)
```

핵심은 **트리가 두 벌**이라는 것이다. 왼쪽 current는 지금 화면에 반영돼 있는, 손대면 안 되는 트리다. 오른쪽 workInProgress는 다음 화면을 만드는 작업장이다. 두 트리의 대응 노드는 `alternate`로 서로를 가리킨다. 작업이 끝나 커밋되면 `FiberRoot.current`가 workInProgress 쪽으로 **포인터만 휙 바뀌고**, 두 트리의 역할이 뒤바뀐다. 이게 다음 절의 더블 버퍼링이다.

## 동작 흐름

### 흐름 1 — element 한 개가 Fiber가 되기까지

`<MyButton color="red" />` 같은 element가 처음 화면에 올라갈 때, reconciler는 재조정 중에 `createFiberFromElement`를 부른다. 이 함수가 element를 뜯어 **어떤 tag의 Fiber를 만들지** 결정하는 과정이 `createFiberFromTypeAndProps`다.

```
 createFiberFromElement(element, mode, lanes)
      │  type = element.type,  key = element.key,  props = element.props
      ▼
 createFiberFromTypeAndProps(type, key, props, owner, mode, lanes)
      │
      │  type 이 무엇이냐로 fiberTag 를 결정한다:
      │   ├ 'function' 이고 prototype.isReactComponent  → ClassComponent
      │   ├ 'function' (그 외)                          → FunctionComponent
      │   ├ 'string' ('div' 등)                         → HostComponent
      │   │        (단 supportsResources/Singletons 빌드면
      │   │         HostHoistable / HostSingleton 으로 분기)
      │   ├ REACT_FRAGMENT_TYPE 등 심볼                 → 전용 createFiberFrom…() 위임
      │   ├ object 면 $$typeof 로:
      │   │   REACT_CONTEXT_TYPE  → ContextProvider
      │   │   REACT_FORWARD_REF_TYPE → ForwardRef
      │   │   REACT_MEMO_TYPE     → MemoComponent
      │   │   REACT_LAZY_TYPE     → LazyComponent (type 미해소 → null)
      │   └ 그 외(잘못된 타입)    → Throw  (에러를 던지는 가짜 자식)
      ▼
 createFiber(fiberTag, props, key, mode)   ← 빈 노드 생성 (FiberNode / object)
      │  fiber.elementType = type
      │  fiber.type        = resolvedType
      │  fiber.lanes       = lanes
      ▼
   완성된 Fiber 반환
```

여기서 중요한 점 두 가지. 첫째, **`elementType`과 `type`을 따로 둔다**(742~743행). `elementType`은 element가 준 원본(예: `React.lazy(...)`의 lazy 래퍼)이고, `type`은 실제로 실행할 해소된 함수/클래스다. lazy는 아직 해소 전이라 `type`이 `null`로 남는다(678행). 둘을 나눠 두기에 재조정 시 동일성 비교는 안정적인 `elementType`으로, 실행은 `type`으로 할 수 있다.

둘째, **잘못된 타입도 throw하지 않고 `Throw` tag의 Fiber로 만든다**(730행). 주석(725~729행)이 설명하듯, 타입 오류를 개념적으로 "begin 단계에서 던지는 자식"으로 모델링하면, 에러 스택이 부모가 아니라 그 JSX 호출 지점을 가리키게 만들 수 있다. 오류조차 트리 안의 노드로 표현하는 — Fiber가 "모든 것을 노드로" 모델링한다는 철학이 드러나는 대목이다.

### 흐름 2 — current ↔ workInProgress 더블 버퍼링

업데이트가 일어나면(`setState` 등) reconciler는 current 트리를 건드리지 않고, 그 짝인 workInProgress 트리를 새로 만들어 작업한다. 노드 단위로 그 짝을 만들거나 재사용하는 것이 `createWorkInProgress`다.

```
 setState → 렌더 시작 → 루트부터 노드별로:
 createWorkInProgress(current, pendingProps)
      │
      ├─ current.alternate === null ?  (이 노드의 짝이 아직 없음 — 첫 업데이트)
      │     │ YES
      │     ▼
      │   createFiber(current.tag, props, current.key, current.mode)  ← 새 짝 할당
      │     wip.stateNode = current.stateNode   (DOM 등 인스턴스는 공유)
      │     wip.alternate = current;  current.alternate = wip;   ← 양방향 연결
      │
      └─ current.alternate !== null ?  (짝이 이미 있음 — 재사용)
            │ YES
            ▼
          wip.pendingProps = pendingProps
          wip.flags = NoFlags;  wip.subtreeFlags = NoFlags;  wip.deletions = null
            (지난 작업의 effect 흔적을 지움)
      │
      ▼  (공통) current 로부터 베껴 온다:
   wip.flags = current.flags & StaticMask    ← static effect 만 보존, 나머지 리셋
   wip.child / memoizedProps / memoizedState / updateQueue = current.*
   wip.dependencies = { …current.dependencies }  ← 얕은 복제 (렌더 중 변형되므로 공유 금지)
      ▼
   workInProgress 반환 → beginWork 가 이 노드를 가공
```

이 함수의 핵심은 **두 노드를 오가며 메모리를 풀(pool)처럼 재활용**한다는 것이다. 주석(330~334행)이 직접 말한다 — "어차피 트리는 최대 두 버전만 필요하니, 안 쓰는 '다른 쪽' 노드를 풀에 두고 재사용한다. 첫 업데이트 때 게으르게(lazily) 만들어, 한 번도 변하지 않는 노드에는 짝을 만들지 않는다." 즉 모든 노드가 항상 두 벌 있는 게 아니라, **업데이트가 닿은 노드에만** 짝이 생긴다.

재사용 분기(356~383행)에서 `flags`·`subtreeFlags`·`deletions`를 리셋하는 이유는, 이 짝이 **지난번 커밋에 쓰였던 낡은 작업 흔적**을 들고 있기 때문이다. 그걸 비워야 이번 렌더의 새 effect를 깨끗하게 기록할 수 있다. 단 `StaticMask`에 속한 비트(387행)는 보존한다 — `PassiveStatic`(이 노드가 passive effect를 쓴다) 같은 "렌더 무관 정적 사실"은 매 렌더 새로 계산할 필요가 없기 때문이다. `dependencies`는 렌더 중 변형되므로 공유하지 않고 얕게 복제한다(398~411행).

```
 ── 커밋 직후 포인터 스왑 (개념) ──
 before commit:  FiberRoot.current ─▶ [트리 A] ◀alternate▶ [트리 B] ◀ workInProgress
 after  commit:  FiberRoot.current ─────────────────────▶ [트리 B]
                 [트리 A] 는 이제 alternate(다음 작업장)로 강등
```

이 스왑 한 번으로 "지금까지 만든 새 트리"가 곧바로 "화면 트리"가 된다. 화면은 항상 완성된 트리만 보고, 절반쯤 만들다 만 workInProgress는 절대 노출되지 않는다 — 이것이 React가 렌더를 중간에 버리거나(throwaway) 다시 시작해도 화면이 깨지지 않는 이유다. (커밋·스왑의 실제 코드는 commit 단계 챕터에서 다룬다.)

## 핵심 함수

### `createFiberFromTypeAndProps` — element를 올바른 노드 종류로 분류

`ReactFiber.js` 561~751행. element의 `type` 한 값을 보고 28종 WorkTag 중 무엇으로 만들지 결정하는 거대한 분기다. 위 "흐름 1"의 분류 로직이 여기 들어 있다. 함수형/클래스 구분은 `shouldConstruct`(307~310행)로 `prototype.isReactComponent` 유무를 본다.

```js
} else if (typeof type === 'string') {
  if (supportsResources && supportsSingletons) {
    const hostContext = getHostContext();
    fiberTag = isHostHoistableType(type, pendingProps, hostContext)
      ? HostHoistable
      : isHostSingletonType(type)
        ? HostSingleton
        : HostComponent;
  } ...
```

`'div'` 같은 문자열 type은 기본적으로 `HostComponent`다. 다만 **호스트 설정(host config)**이 자원 호이스팅(`<title>`·`<link>` 등을 `<head>`로 끌어올리기)이나 싱글톤(`<html>`·`<body>`)을 지원하는 빌드 — 즉 react-dom — 에서는 `HostHoistable`·`HostSingleton`으로 더 잘게 나눈다. `supportsResources`/`supportsSingletons`는 런타임 if가 아니라 **빌드 시 fork되는 `ReactFiberConfig`에서 온 상수**라, react-native 같은 다른 renderer에서는 이 분기가 통째로 죽는다. 이 host config 경계는 reconciler 전반을 관통하는 주제로, 별도 챕터에서 다룬다.

### `createWorkInProgress` — 더블 버퍼링 짝 생성/재사용

`ReactFiber.js` 327~444행. 위 "흐름 2"의 본체다. 한 줄로 요약하면 "current 노드를 받아, 그 alternate를 (없으면 만들고 있으면 리셋해서) 반환하되, 정체성·트리 링크·memoized 데이터는 current에서 가져오고 effect는 비운다." current를 절대 변형하지 않는 것이 불변식이다 — 그래야 작업 중에도 화면 트리가 안전하다.

### `createHostRootFiber` — 트리 꼭대기와 모드 결정

`ReactFiber.js` 536~558행. 트리 전체의 루트가 될 `HostRoot`(tag=3) Fiber를 만든다. 여기서 **트리 전체의 `mode`가 결정**되고, 이후 모든 자식 Fiber가 이 모드를 상속한다.

```js
let mode: number;
if (disableLegacyMode || tag === ConcurrentRoot) {
  mode = ConcurrentMode;
  if (isStrictMode === true) {
    mode |= StrictLegacyMode | StrictEffectsMode;
  }
} else {
  mode = NoMode;
}
if (__DEV__ || (enableProfilerTimer && isDevToolsPresent)) {
  mode |= ProfileMode;
}
return createFiber(HostRoot, null, null, mode);
```

`createRoot()`(ConcurrentRoot)로 만든 트리는 `ConcurrentMode` 비트가 켜지고, `<StrictMode>`로 감쌌으면 `StrictLegacyMode | StrictEffectsMode`가 OR로 합쳐진다. 비트마스크라서 **여러 모드를 한 정수에 겹쳐 담는다**. DEV거나 프로파일링이 켜지면 `ProfileMode`도 추가된다. 자식 노드는 `createWorkInProgress`/`createFiberFrom…`에서 부모의 `mode`를 그대로 물려받으므로, 모드는 사실상 루트에서 한 번 정해져 트리 전체에 흐른다(`<StrictMode>` 하위처럼 중간에 비트가 더해지는 경우만 예외 — 614~619행).

### `createFiberRoot` — 트리의 진입점 만들기

`ReactFiberRoot.js` 157~236행. Fiber 트리 자체가 아니라, 그 트리를 담는 **컨테이너이자 스케줄 상태 보관소**인 `FiberRoot`를 만든다. `FiberRoot`는 Fiber가 아니다 — `ReactInternalTypes.js`의 `BaseFiberRootProperties`(212행~)를 보면 `containerInfo`(실제 DOM 컨테이너), `pendingLanes`/`suspendedLanes` 등 우선순위 상태, `callbackNode`(scheduler 작업 핸들), 그리고 에러 핸들러(`onUncaughtError` 등)를 들고 있는 별도 객체다.

```js
const uninitializedFiber = createHostRootFiber(tag, isStrictMode);
root.current = uninitializedFiber;
uninitializedFiber.stateNode = root;
```

가장 중요한 네 줄(210~212행)이 **순환 연결(cyclic construction)**을 만든다. `FiberRoot.current`는 HostRoot Fiber를 가리키고, 그 HostRoot Fiber의 `stateNode`는 다시 `FiberRoot`를 가리킨다. 그래서 코드 어디서든 Fiber 하나만 잡으면 `return`을 타고 루트 Fiber까지 올라가 `stateNode`로 `FiberRoot`(스케줄 상태)에 닿을 수 있고, 반대로 `FiberRoot`에서 `current`로 화면 트리에 닿을 수 있다. 마지막으로 초기 state(`{element, isDehydrated, cache}`)를 HostRoot의 `memoizedState`에 심고 업데이트 큐를 초기화하면(226~233행), 첫 `render(<App/>)` 호출이 이 큐에 들어와 첫 렌더가 시작된다.

## 설계 포인트 / 확장점

### 왜 정수 tag와 비트마스크인가

`WorkTag`는 `0 | 1 | … | 31`의 정수다(`ReactWorkTags.js`). 문자열이 아니라 정수인 이유는 분기 성능이다 — `beginWork`/`completeWork`는 매 노드마다 `switch (fiber.tag)`로 갈라지는데, 정수 switch는 JS 엔진이 점프 테이블로 최적화하기 쉽다. 같은 이유로 `Flags`·`TypeOfMode`는 비트 하나씩 차지하는 마스크다. 덕분에 "이 노드에 Placement와 Update를 둘 다 해야 한다"를 `flags |= Placement | Update` 한 번으로, "Layout effect 계열이 있나"를 `flags & LayoutMask` 한 번의 AND로 검사한다.

`ReactFiberFlags.js`의 주석이 이 압축의 긴장을 그대로 보여준다 — "we're about to run out of bits"(42~44행). 31비트(JS 정수 비트 연산의 안전 범위) 안에 effect를 욱여넣다 보니, **상호 배타적인 flag끼리는 비트를 재사용**한다. 예컨대 `Hydrate = Callback`, `ScheduleRetry = StoreConsistency`(45~51행)는 같은 비트값인데, 한 Fiber에서 두 의미가 동시에 쓰일 일이 없으니 안전하다. 같은 비트가 노드 종류에 따라 다른 뜻이 되는 — 메모리 절약을 위한 의도된 오버로딩이다.

### static flag — "이번 렌더"와 "노드의 영속 성질"의 분리

`Flags` 중 `…Static` 계열(`PassiveStatic`·`LayoutStatic`·`RefStatic` 등, 66~87행)은 보통 effect와 성격이 다르다. 주석(66~70행)이 설명하듯, 이번 렌더에 업데이트가 없어도 "이 노드는 passive effect를 가진 종류다" 같은 **렌더 무관 사실**을 표시한다. 이 비트들만 모은 게 `StaticMask`(137~145행)이고, `createWorkInProgress`가 짝을 리셋할 때 `current.flags & StaticMask`로 이 비트만 살린다(387행). 덕분에 언마운트 시 트리를 다 뒤지지 않고도 "여기 정리할 passive effect가 있을 수 있다"를 static flag만으로 빠르게 알 수 있다.

### subtreeFlags — commit 단계의 가지치기

`flags`가 "이 노드 자신에게 할 일"이라면 `subtreeFlags`는 "내 자손 어딘가에 할 일이 있다"는 요약이다. complete 단계에서 자식 flags가 부모로 bubble-up되며 쌓인다. commit 때 `subtreeFlags & MutationMask`가 0이면 그 서브트리 전체를 건너뛸 수 있어, effect가 없는 가지를 통째로 가지치기한다. `BeforeMutationMask`·`MutationMask`·`LayoutMask`·`PassiveMask`(97~132행)가 각 커밋 하위 단계에서 어떤 비트를 보고 트리를 내려갈지 정하는 마스크들이다 — 자세한 사용은 commit 챕터에서 다룬다.

### fork 구조 vs 런타임 분기 주의

이 장의 파일들에는 두 종류의 분기가 섞여 있어 혼동하기 쉽다. `enableObjectFiber`·`enableProfilerTimer` 같은 **feature flag**(`shared/ReactFeatureFlags.js`)는 빌드 시 상수로 박혀 dead-code가 제거되는 **런타임 if**다. 예컨대 `createFiber`는 `enableObjectFiber ? createFiberImplObject : createFiberImplClass`(303~305행)로 갈리는데, 둘 다 같은 파일 안에 있다 — Hermes(React Native 엔진)는 객체 리터럴이 더 빠르고, V8은 생성자 함수가 더 빠른 것에 대응하는 선택이다. 반면 `supportsResources` 같은 값은 `ReactFiberConfig`에서 오는데, 이건 **파일 자체가 renderer별로 교체되는 fork**(`forks/ReactFiberConfig.dom.js` 등)다. "런타임 if로 갈리는 flag"와 "파일이 통째로 바뀌는 fork"를 구별해야 어느 빌드에서 무엇이 사는지 추적할 수 있다.

`createFiberRoot`의 `FiberRootNode` 생성자(50~155행)에 `if (enableTransitionTracing)`·`if (enableProfilerTimer …)` 같은 조건부 필드가 잔뜩 붙은 것도 같은 맥락이다 — 모든 빌드가 모든 필드를 갖는 게 아니라, 켜진 기능에 해당하는 필드만 초기화된다. 그래서 `ReactInternalTypes.js`가 `FiberRoot`를 `BaseFiberRootProperties`에 `TransitionTracingOnlyFiberRootProperties` 등을 spread로 합쳐 정의한다(386~392행) — "어떤 필드가 어느 기능 전용인가"를 타입 수준에서 갈라 둔 것이다.

## 정리

Fiber는 일회용·불변인 ReactElement를 받아 만드는 **장수·가변 노드**로, 한 노드가 정체성(`tag`/`type`/`key`/`stateNode`) · 트리 링크(`child`/`sibling`/`return`) · 작업 데이터(`pendingProps`/`memoizedState`) · 분류와 effect(`mode`/`flags`/`lanes`)를 한 객체에 담는다. `createFiberFromTypeAndProps`가 element의 type을 보고 28종 `WorkTag` 중 하나로 분류하고, `mode`(`TypeOfMode` 비트)와 `flags`(`Flags` 비트)가 "이 노드가 어떤 규칙을 따르고 이번에 무슨 작업을 하는가"를 비트마스크로 압축한다. 트리는 `current`(화면)와 `workInProgress`(작업장) 두 벌로 존재하며, `createWorkInProgress`가 `alternate` 링크로 둘을 오가며 노드를 풀처럼 재사용한다. 작업이 끝나면 `FiberRoot.current` 포인터를 스왑해 새 트리를 한 번에 화면으로 승격시킨다 — 절반 만든 트리는 결코 노출되지 않는다. 이 더블 버퍼링과 비트마스크 분류가 React의 중단 가능·우선순위 기반 렌더링을 떠받치는 자료구조적 토대다.

다음 단계의 주제로 이어진다.

- 이 노드들을 실제로 가공하는 `beginWork`/`completeWork` 렌더 루프 → 렌더 단계 챕터.
- `lanes`/`childLanes`로 표현되는 우선순위 모델 → Lanes 챕터.
- `flags`/`subtreeFlags`가 실제 DOM 변경으로 바뀌는 commit 단계 → commit 챕터.
- 작업을 쪼개 양보하는 하부 엔진은 [../scheduler/README.md](../scheduler/README.md) 참고.
