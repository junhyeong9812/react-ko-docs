# 02. rules-of-hooks와 제어흐름 분석

## 무엇을 / 왜

React의 Hook은 단 두 가지 규칙을 지켜야 한다. **(1) 최상위에서만 호출한다** — 조건문·반복문·콜백·중첩 함수 안에서 부르지 않는다. **(2) React 함수 안에서만 호출한다** — 컴포넌트 함수나 커스텀 Hook 함수 안에서만 부른다. 이 규칙이 깨지면 Hook의 호출 순서가 렌더마다 달라지고, React 내부의 Hook 연결 리스트가 어긋나 버그가 난다.

`rules-of-hooks` 규칙은 이 둘을 **정적으로**, 즉 코드를 실행하지 않고 잡아낸다. 단순히 "if 안에 `useState`가 있나"를 AST로 훑는 게 아니다. 진짜 어려운 부분은 다음 같은 코드다.

```js
function MyComponent() {
  if (cond) return null;   // 이른 반환(early return)
  const [x] = useState(0); // 여기 도달하지 못하는 경로가 있다 → 조건부 호출
}
```

`useState`는 어떤 if 블록 **안**에 있지 않지만, 그 앞의 이른 반환 때문에 "항상 실행되지는 않는다." AST 모양만 봐서는 알 수 없고, **제어 흐름(control flow)** 을 따져야 한다. 그래서 이 규칙은 ESLint의 **코드 경로 분석기(Code Path Analyzer, CFG)** 위에서 동작한다.

이 챕터는 `packages/eslint-plugin-react-hooks/src/rules/RulesOfHooks.ts`를 따라가며, "Hook 호출을 어떻게 수집하고, 제어 흐름 그래프 위에서 조건부/반복/콜백 호출을 어떻게 판정하는가"를 한 줄로 연결한다. 의존성 배열을 검사하는 `exhaustive-deps`는 별개의 규칙이며 [모듈 표지](./README.md)에서 안내하는 다른 챕터가 다룬다.

## 핵심 모듈 / 상태

규칙은 ESLint `Rule.RuleModule` 객체 하나다. 핵심은 `create()`가 반환하는 **방문자(visitor)** 들과, 그 방문자들이 공유하는 모듈 상태다.

```
packages/eslint-plugin-react-hooks/src/
├── rules/RulesOfHooks.ts        ← 이 챕터의 주역
│     · isHook / isHookName       Hook 호출 식별
│     · CallExpression 방문자      Hook을 "세그먼트별 맵"에 수집
│     · onCodePathEnd 콜백         함수 단위로 CFG 분석 (판정의 심장)
│     · countPathsFromStart/ToEnd 경로 수 세기 (조건부 판정의 핵심)
│
└── code-path-analysis/          ← ESLint에서 fork한 CFG 엔진
      · code-path-analyzer.js     AST를 훑으며 세그먼트/경로를 만든다
      · code-path.js              CodePath: initialSegment·finalSegments·thrownSegments
      · code-path-segment.js      CodePathSegment: prevSegments·nextSegments·reachable
```

`create()` 안에서 규칙이 들고 다니는 상태는 다음과 같다.

```ts
let lastEffect: CallExpression | null = null;
const codePathReactHooksMapStack: Array<
  Map<Rule.CodePathSegment, Array<Node>>
> = [];
const codePathSegmentStack: Array<Rule.CodePathSegment> = [];
const useEffectEventFunctions = new WeakSet();
```

- `codePathSegmentStack` — 지금 방문 중인 **코드 경로 세그먼트** 스택. CFG 위의 "현재 위치"다. 세그먼트는 분기 없이 일직선으로 실행되는 코드 덩어리다.
- `codePathReactHooksMapStack` — **함수(코드 경로)마다 하나씩** 쌓이는 맵의 스택. 각 맵은 `세그먼트 → 그 안에서 호출된 Hook 노드들`이다. 함수가 끝날 때(`onCodePathEnd`) 이 맵을 통째로 분석한다.
- `lastEffect` / `useEffectEventFunctions` — `useEffectEvent`(실험적 Hook) 전용 추적 상태. 이 챕터 끝에서 짧게만 짚는다.

두 스택이 **스택**인 이유는 함수가 중첩되기 때문이다. `function A() { const f = () => { useX() } }`처럼 코드 경로 안에 코드 경로가 생기면, 안쪽이 push되고 끝나면 pop된다.

## 동작 흐름 — 한 파일을 린트할 때 벌어지는 일

ESLint가 AST를 깊이우선으로 순회하는 동안, 규칙은 모든 노드의 진입/이탈에서 분석기를 두드린다. 그 결과 코드 경로(함수)가 끝나는 순간 누적된 Hook들을 한꺼번에 판정한다.

```
 ESLint AST 순회
      │  '*'(node)        → analyzer.enterNode(node)
      │  '*:exit'(node)   → analyzer.leaveNode(node)
      ▼
 CodePathAnalyzer (code-path-analysis/)
      │  세그먼트가 시작/끝날 때, 경로가 시작/끝날 때 이벤트 발생
      │
      ├─ onCodePathStart  → codePathReactHooksMapStack.push(new Map())
      ├─ onCodePathSegmentStart(seg) → codePathSegmentStack.push(seg)
      │
      │   (이 사이에 CallExpression 방문자가 돈다)
      │   CallExpression(node):
      │     if (isHook(node.callee))
      │        현재 맵[현재 세그먼트].push(node.callee)   ← Hook 수집
      │
      ├─ onCodePathSegmentEnd → codePathSegmentStack.pop()
      │
      ▼
 onCodePathEnd(codePath, codePathNode)      ← 함수 하나가 끝남
      │  reactHooksMap = codePathReactHooksMapStack.pop()
      │  if (맵이 비었으면) return                 ← Hook 없는 함수는 무시
      │
      │  [1] 경로 수 계산기 3종 준비
      │      countPathsFromStart / countPathsToEnd / shortestPathLengthToStart
      │  [2] allPathsFromStartToEnd = countPathsToEnd(initialSegment)
      │  [3] 이 코드 경로가 컴포넌트/Hook인지 판정
      │      (isDirectlyInsideComponentOrHook 등)
      │  [4] 맵의 (세그먼트, Hook들)마다:
      │        · cyclic? (반복문 안인가)
      │        · pathsFromStartToEnd = fromStart(seg) * toEnd(seg)
      │        · 각 Hook마다 규칙 위반을 context.report()
      ▼
 ESLint가 보고된 문제를 출력
```

핵심은 **수집과 판정의 분리**다. 방문자는 Hook을 "어느 세그먼트에서 호출됐는지"만 기록하고, 실제 위반 판정은 함수가 끝나 CFG 전체 모양이 확정된 `onCodePathEnd`에서 한 번에 한다. 이른 반환처럼 "뒤에 가서야 드러나는" 조건성은 끝나봐야 알 수 있기 때문이다.

### 1단계 — Hook 호출 식별

먼저 "무엇이 Hook 호출인가"를 정해야 한다. 규칙은 이름 규약으로 판단한다.

```ts
function isHookName(s: string): boolean {
  return s === 'use' || /^use[A-Z0-9]/.test(s);
}

function isHook(node: Node): boolean {
  if (node.type === 'Identifier') {
    return isHookName(node.name);
  } else if (
    node.type === 'MemberExpression' &&
    !node.computed &&
    isHook(node.property)
  ) {
    const obj = node.object;
    const isPascalCaseNameSpace = /^[A-Z].*/;
    return obj.type === 'Identifier' && isPascalCaseNameSpace.test(obj.name);
  } else {
    return false;
  }
}
```

`use`로 시작하고 그다음이 대문자나 숫자인 식별자(`useState`, `use2D`)만 Hook으로 본다. 정규식 주석이 강조하듯 `user` 같은 이름은 일부러 제외한다 — 소문자가 이어지면 Hook이 아니다. `use` 단독도 허용한다(React의 `use(promise)` API). `React.useState`처럼 `MemberExpression`이면, 속성이 Hook 이름이고 객체가 `PascalCase` 네임스페이스일 때 Hook으로 본다(`computed`면, 즉 `React[x]`면 제외).

### 2단계 — 세그먼트별로 Hook 수집

`CallExpression` 방문자는 호출식의 `callee`가 Hook이면, 그 호출을 **지금 위치한 세그먼트** 아래에 쌓는다.

```ts
CallExpression(node) {
  if (isHook(node.callee)) {
    // Add the hook node to a map keyed by the code path segment. We will
    // do full code path analysis at the end of our code path.
    const reactHooksMap = last(codePathReactHooksMapStack);
    const codePathSegment = last(codePathSegmentStack);
    let reactHooks = reactHooksMap.get(codePathSegment);
    if (!reactHooks) {
      reactHooks = [];
      reactHooksMap.set(codePathSegment, reactHooks);
    }
    reactHooks.push(node.callee);
  }
  ...
}
```

`last(...)`는 스택 꼭대기를 꺼내는 헬퍼다. 즉 "현재 함수의 맵"에서 "현재 세그먼트" 칸을 찾아 Hook 노드를 push한다. 주석이 말하듯 여기서는 **판정하지 않는다** — 전체 코드 경로 분석은 경로가 끝날 때 한다.

### 3단계 — `onCodePathEnd`: 판정의 심장

함수 하나의 CFG가 완성되면 이 콜백이 돈다. 머리말 주석이 전체 불변식을 한 문장으로 요약한다.

```ts
// Process our code path.
//
// Everything is ok if all React Hooks are both reachable from the initial
// segment and reachable from every final segment.
onCodePathEnd(codePath: any, codePathNode: Node) {
  const reactHooksMap = codePathReactHooksMapStack.pop();
  if (reactHooksMap?.size === 0) {
    return;
  }
  ...
```

**"모든 Hook이 시작 세그먼트에서 도달 가능하고, 모든 최종 세그먼트에서도 도달 가능하면 OK."** 풀어 말하면 — Hook이 함수의 **모든 실행 경로 위에** 놓여 있어야 한다. 어떤 경로에서는 실행되고 어떤 경로에서는 건너뛰어지면, 그게 바로 "조건부 호출"이다. 이 도달성 판정을 구현하는 방법이 **경로 수 세기**다.

Hook이 하나도 없는 함수면 즉시 빠져나간다(대부분의 함수가 여기서 걸러진다 — 비용 최적화).

### 4단계 — 경로 수로 조건성 판정하기

핵심 아이디어: **함수 전체의 경로 수**와 **이 Hook을 지나는 경로 수**를 비교한다. 같으면 무조건 실행, 적으면 일부 경로에서만 실행 = 조건부다.

```ts
// Count all code paths to the end of our component/hook. Also primes
// the `countPathsToEnd` cache.
const allPathsFromStartToEnd = countPathsToEnd(codePath.initialSegment);
```

`allPathsFromStartToEnd`는 함수 시작에서 끝까지 가는 전체 경로 수다. 그리고 각 Hook이 있는 세그먼트마다:

```ts
const pathsFromStartToEnd =
  countPathsFromStart(segment) * countPathsToEnd(segment);
```

이 곱이 **이 세그먼트를 _통과해서_ 시작→끝으로 가는 경로 수**다. 곱셈이 핵심인데, 소스 주석의 예시가 그 이유를 정확히 설명한다(아래는 주석 내용을 옮긴 것이다).

```
function MyComponent() {
  if (a) { /* Segment 1 */ } else { /* Segment 2 */ }
  /* Segment 3 */
  if (b) { /* Segment 4 */ } else { /* Segment 5 */ }
}
```

여기 전체 경로는 4개(a·b의 참/거짓 조합)다. Segment 3에 도달하는 경로는 시작에서 2가지(1 또는 2), Segment 3에서 끝까지도 2가지(4 또는 5)다. **단순히 `countPathsToEnd(seg)`만 보면 2**가 나와 전체 4와 다르다고 오판한다 — Segment 3는 분명 무조건 실행되는데도! 그래서 "여기까지 온 경로 수(2) × 여기서 끝까지 갈 경로 수(2) = 4"로 곱해야 전체와 같아진다. 판정식은 단순하다.

```ts
if (
  !cycled &&
  pathsFromStartToEnd !== allPathsFromStartToEnd &&
  !isUseIdentifier(hook) && // `use(...)` can be called conditionally.
  !isInsideDoWhileLoop(hook) // wrapping do/while loops are checked separately.
) {
  const message =
    `React Hook "${getSourceCode().getText(hook)}" is called ` +
    'conditionally. React Hooks must be called in the exact ' +
    'same order in every component render.' +
    (possiblyHasEarlyReturn
      ? ' Did you accidentally call a React Hook after an early return?'
      : '');
  context.report({node: hook, message});
}
```

`pathsFromStartToEnd !== allPathsFromStartToEnd`이면, 이 Hook을 거치지 않는 경로가 존재한다 = 조건부 호출이다. 예외 둘: `use()`는 조건부 호출이 허용되고, do/while은 따로 검사한다.

`possiblyHasEarlyReturn`은 메시지를 친절하게 만드는 보조 판정이다. 최종 세그먼트 중 이 Hook보다 시작에 더 가까운 게 있으면(= 더 짧은 경로로 함수가 끝나는 출구가 있으면) "이른 반환 뒤에 Hook을 부른 것 아니냐"고 덧붙인다. 이때 `shortestPathLengthToStart`가 쓰인다.

### 5단계 — 반복문: 사이클 검출

조건부 호출만큼 위험한 게 **반복문 안의 Hook**이다. 같은 Hook이 렌더마다 다른 횟수로 불리면 순서가 깨진다. 반복문은 CFG에서 **사이클(cycle)** 로 나타난다 — 어떤 세그먼트가 자기 자신으로 되돌아오는 경로다.

`countPathsFromStart`/`countPathsToEnd`는 경로를 세는 김에 사이클을 검출해 `cyclic` 집합을 채운다.

```ts
// If `pathList` includes the current segment then we've found a cycle!
// We need to fill `cyclic` with all segments inside cycle
if (pathList.has(segment.id)) {
  const pathArray = [...pathList];
  const cyclicSegments = pathArray.slice(pathArray.indexOf(segment.id) + 1);
  for (const cyclicSegment of cyclicSegments) {
    cyclic.add(cyclicSegment);
  }
  return BigInt('0');
}
```

지금까지 지나온 세그먼트(`pathList`)에 현재 세그먼트가 또 나타나면 사이클이다. 되돌아온 지점부터 현재까지의 세그먼트를 모두 `cyclic`에 넣는다. (경로 수가 사이클에서 무한대로 발산하지 않도록 `BigInt('0')`을 반환해 끊는다. 경로 수를 `bigint`로 세는 이유도 이것 — 분기가 많은 함수에서 경로 수가 폭발해 일반 `number` 정밀도를 넘을 수 있다.)

판정은 다음과 같다.

```ts
// Report an error if a hook may be called more then once.
// `use(...)` can be called in loops.
if ((cycled || isInsideDoWhileLoop(hook)) && !isUseIdentifier(hook)) {
  context.report({
    node: hook,
    message:
      `React Hook "${getSourceCode().getText(hook)}" may be executed ` +
      'more than once. Possibly because it is called in a loop. ' +
      'React Hooks must be called in the exact same order in ' +
      'every component render.',
  });
}
```

세그먼트가 사이클에 속하거나(`cycled`) do/while 안이면 "여러 번 실행될 수 있다"고 보고한다. do/while은 본문이 최소 한 번 실행돼 일반 사이클 검출과 모양이 달라, `isInsideDoWhileLoop`로 AST를 거슬러 올라가며 따로 잡는다.

### 6단계 — "올바른 함수 안인가": 두 번째 규칙

조건성·반복과 별개로, **Hook이 React 함수 안에서 불렸는지**도 본다. 이 코드 경로가 컴포넌트/Hook인지 먼저 판정한다.

```ts
const codePathFunctionName = getFunctionName(codePathNode);

const isSomewhereInsideComponentOrHook =
  isInsideComponentOrHook(codePathNode);
const isDirectlyInsideComponentOrHook = codePathFunctionName
  ? isComponentName(codePathFunctionName) || isHook(codePathFunctionName)
  : isForwardRefCallback(codePathNode) || isMemoCallback(codePathNode);
```

`isDirectlyInsideComponentOrHook`이 참이면(함수 이름이 대문자로 시작하는 컴포넌트거나 `use`로 시작하는 Hook, 또는 `forwardRef`/`memo`의 콜백) 정상 위치다. 이때는 위의 조건부/반복 검사를 적용하고, 추가로 **async 함수면** Hook을 부를 수 없다고 보고한다.

그렇지 않으면 위치별로 메시지를 갈라 보고한다.

- 클래스 메서드/필드 안 → "클래스 컴포넌트에서는 Hook을 부를 수 없다"
- 이름은 있는데 컴포넌트도 Hook도 아닌 함수(`function helper()`) → "대문자/`use`로 시작해야 한다"
- `Program`(최상위) → "최상위에서 부를 수 없다"
- 그 외(익명 콜백 등) → 컴포넌트/Hook 안 어딘가이긴 하면(`isSomewhereInsideComponentOrHook`) "콜백 안에서 부를 수 없다"

`getFunctionName`은 이 판정의 토대로, 익명 함수의 "정적 이름"을 추론한다. `const useHook = () => {}`, `{useHook() {}}`, `useHook = () => {}` 같은 형태에서 ECMAScript 사양의 `IsAnonymousFunctionDefinition()` 규칙을 흉내 내 이름을 끌어낸다 — 그래야 화살표 함수로 정의한 커스텀 Hook도 올바르게 인식한다.

## 핵심 함수

| 함수 | 하는 일 |
|------|---------|
| `isHook` / `isHookName` | 호출식 callee가 Hook 이름 규약(`use` + 대문자/숫자, 또는 `Namespace.useX`)에 맞는지 |
| `CallExpression` 방문자 | Hook 호출을 `세그먼트 → Hook[]` 맵에 수집(판정은 미룸) |
| `onCodePathEnd` | 함수 CFG 완성 시점에 누적된 모든 Hook을 일괄 판정·보고 |
| `countPathsFromStart` / `countPathsToEnd` | 세그먼트를 통과하는 경로 수를 `bigint`로 세고, 동시에 `cyclic` 채움 |
| `getFunctionName` / `isInsideComponentOrHook` | 코드 경로가 올바른 React 함수인지(두 번째 규칙) 판정 |

특히 `countPathsFromStart`/`countPathsToEnd`는 **메모이제이션**(`.cache`)으로 같은 세그먼트를 재방문할 때 즉시 반환한다. `thrownSegments`(throw로 끊긴 세그먼트)는 경로 수 0으로 처리해, 예외로 빠지는 경로는 "정상 완료 경로"에서 제외한다.

## 설계 포인트 / 확장점

- **AST가 아니라 CFG로 판정한다.** "if 블록 안인가"라는 구문적 질문 대신 "모든 실행 경로에 놓여 있는가"라는 의미적 질문을 푼다. 그래서 이른 반환, `&&`/`||` 단축 평가, `try/catch`처럼 블록 밖에 있어도 조건부인 경우를 잡는다. 대가는 ESLint Code Path Analyzer라는 무거운 엔진 의존이다.

- **포크된 CFG 엔진.** `code-path-analysis/`는 [ESLint 본체의 분석기를 fork](packages/eslint-plugin-react-hooks/src/code-path-analysis/README.md)한 것이다. README가 밝히듯, Hermes 파서가 만드는 **Component Syntax**(`component MyComponent()`, `hook useX()` 같은 선언)를 세그먼트로 다루기 위해 손을 댔다. 이 fork는 빌드 무관하게 항상 쓰인다(환경별 교체가 아니라 ESLint 의존을 내재화한 fork).

- **`use()`는 예외다.** React의 `use(promise)`는 조건부·반복·콜백 호출이 모두 **허용**된다(다른 Hook과 순서 규약이 다름). 대신 `try/catch` 안에서는 금지된다 — `isUseIdentifier(hook) && isInsideTryCatch(hook)`이면 별도로 보고한다. 곳곳의 `!isUseIdentifier(hook)` 가드가 이 특례를 구현한다.

- **`bigint` 경로 수.** 분기가 많은 함수는 경로 수가 지수적으로 폭발한다. `number`로는 정밀도를 잃어 조건성 판정이 틀어질 수 있어, 경로 수를 `BigInt`로 센다.

- **`additionalHooks`/`useEffectEvent` 확장.** 규칙은 `additionalHooks`(사용자 설정 정규식)로 효과(effect) Hook을 추가 인식하고, 실험적 `useEffectEvent`로 만든 함수가 잘못 전달·할당되는 것을 `lastEffect`와 `useEffectEventFunctions`(WeakSet)로 별도 추적한다. 이는 본 규칙(조건부/반복/위치)과 결이 다른 보조 검사이며, effect 의존성 일반은 별도 규칙인 `exhaustive-deps`([모듈 표지](./README.md) 참조)가 담당한다.

## 정리

`rules-of-hooks`는 Hook의 두 규칙 — "최상위에서만"과 "React 함수에서만" — 을 정적으로 강제한다. `CallExpression` 방문자가 Hook 호출을 **세그먼트별로 수집**만 해두고, 함수의 제어 흐름 그래프가 완성되는 `onCodePathEnd`에서 일괄 판정한다. 핵심 트릭은 경로 수 세기다. **`countPathsFromStart(seg) * countPathsToEnd(seg)`** 가 함수 전체 경로 수와 같으면 무조건 실행, 적으면 조건부 호출이다. 반복문은 경로 세기 중 검출한 **사이클**로, 잘못된 호출 위치는 `getFunctionName`·`isInsideComponentOrHook`으로 잡는다. 이 모든 판정이 AST 모양이 아니라 **CFG 위의 도달성**에 기반한다는 점이 이 규칙의 본질이다.
