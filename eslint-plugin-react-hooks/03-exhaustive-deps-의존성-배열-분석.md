# 03. exhaustive-deps 의존성 배열 분석

## 무엇을 / 왜

`useEffect(fn, [a, b])`의 두 번째 인자 — 의존성 배열(dependency array) — 을 손으로 관리하는 일은 React에서 가장 흔한 버그의 원천이다. 콜백 안에서 읽는 반응형 값(props·state·그로부터 파생된 변수)을 배열에서 빠뜨리면 effect가 **낡은 값(stale closure)** 을 본다. 반대로 매 렌더마다 새로 만들어지는 객체·함수를 배열에 넣으면 effect가 **매번 다시 실행**된다.

`exhaustive-deps` 규칙은 이 두 실수를 정적으로 잡는다. 핵심은 다음 등식을 강제하는 것이다.

```
콜백이 실제로 읽는 반응형 값들의 집합  ==  의존성 배열에 선언된 값들의 집합
```

이 챕터는 규칙이 **왼쪽 집합을 어떻게 수집하고**(의존성 수집), **오른쪽 집합과 어떻게 비교하며**(missing/unnecessary 판정), 차이를 발견하면 **어떤 수정안(fix/suggestion)을 만드는지**를 `packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts` 한 파일을 따라가며 설명한다.

> 어떤 함수가 "Hook의 규칙"을 어기는지(조건문 안에서 Hook 호출 등)를 검사하는 `rules-of-hooks` 규칙은 별개의 파일(`packages/eslint-plugin-react-hooks/src/rules/RulesOfHooks.ts`)이며 [모듈 표지](./README.md)의 다른 챕터에서 다룬다. 여기서는 의존성 배열만 본다.

## 핵심 타입 / 모듈

규칙은 ESLint 룰 객체 하나(`rule`)다. `create(context)`가 방문자(visitor) 하나 — `CallExpression` — 를 반환하고, 모든 분석이 그 안에서 일어난다. 파일은 크게 세 덩어리로 읽힌다.

```
┌────────────────────────────────────────────────────────────────────┐
│ rule.create(context)                                                 │
│                                                                      │
│  visitCallExpression(node)        ← 진입점: 이게 검사 대상 Hook인가? │
│       │  getReactiveHookCallbackIndex 로 콜백 위치 판정              │
│       ▼                                                              │
│  visitFunctionWithDependencies(...)   ← 한 Hook 호출의 전체 분석     │
│       │                                                              │
│       ├─ isStableKnownHookValue        안정 값 판별(useRef/setState) │
│       ├─ isFunctionWithoutCapturedValues  순수 함수 판별             │
│       ├─ gatherDependenciesRecursively  "실제로 읽은 값" 수집        │
│       │       → dependencies: Map<string, Dependency>                │
│       └─ (선언된 배열 파싱) → declaredDependencies                   │
│                                                                      │
└──────────────────────────┬───────────────────────────────────────────┘
                           │  두 집합을 넘김
                           ▼
┌────────────────────────────────────────────────────────────────────┐
│ collectRecommendations({dependencies, declaredDependencies, ...})    │
│   DependencyTreeNode 트리를 세워 missing/unnecessary/duplicate 판정   │
│   → {suggestedDependencies, missing, unnecessary, duplicate}         │
└────────────────────────────────────────────────────────────────────┘
        보조: analyzePropertyChain · getDependency · formatDependency
              scanForConstructions · fastFindReferenceWithParent
```

세 가지 타입이 데이터의 형태를 규정한다. 파일 상단(`packages/eslint-plugin-react-hooks/src/rules/ExhaustiveDeps.ts:26-41`)에 그대로 있다.

```ts
type DeclaredDependency = {
  key: string;        // 'props.foo' 처럼 점으로 평탄화한 경로
  node: Node;
};

type Dependency = {
  isStable: boolean;                  // 배열에 없어도 되는 안정 값인가
  references: Array<Scope.Reference>; // 이 경로를 읽은 모든 참조
};

type DependencyTreeNode = {
  isUsed: boolean;               // 코드에서 실제로 쓰였나
  isSatisfiedRecursively: boolean; // 배열에 선언됐나
  isSubtreeUsed: boolean;        // 더 깊은 곳에서 쓰였나
  children: Map<string, DependencyTreeNode>;
};
```

- `Dependency`는 "콜백이 실제로 읽은" 한 경로(`dependencies` Map의 값)다. 키는 `'count'`·`'props.user.id'`처럼 멤버 체인을 점으로 이어 평탄화한 **문자열 경로**다.
- `DeclaredDependency`는 "사용자가 배열에 적은" 한 항목이다.
- `DependencyTreeNode`는 비교 단계에서만 쓰는 자료구조다. `'props.foo.bar'`·`'props.lol'` 같은 평탄 경로들을 다시 트리로 복원해, "선언이 사용을 덮는가"를 부모/자식 관계로 판정한다.

## 동작 흐름 — 한 Hook 호출이 경고가 되기까지

대표 시나리오: `useEffect(() => { setData(count); }, [])` 처럼 `count`를 읽지만 배열이 비어 있는 코드를 분석한다고 하자.

```
 CallExpression 방문
      │
      ▼
 getReactiveHookCallbackIndex(callee)      ← useEffect? useMemo? useImperativeHandle?
      │   -1 이면 관심 없는 호출 → 종료
      │   0/1 = 콜백이 몇 번째 인자인지
      ▼
 콜백·deps 노드 추출, isEffect = /Effect/ 판정
      │   callback 없음 / deps 없음 등 이른 종료 케이스 처리
      ▼
 visitFunctionWithDependencies(callback, depsNode, ...)
      │
      │  ① 콜백의 스코프 acquire → 바깥의 "pure scope"(렌더 스코프) 수집
      │     componentScope 를 찾음 (없으면 컴포넌트 밖 → 분석 포기)
      │
      │  ② gatherDependenciesRecursively(scope)
      │       콜백 안 모든 reference 순회
      │       · pure scope 에 선언된 것만 의존성 후보
      │       · getDependency + analyzePropertyChain 으로 경로 평탄화
      │       · isStable 판정해서 dependencies Map 에 적재
      │       → dependencies = { 'count' → {isStable:false, refs:[...]} }
      │       → stableDependencies = { ... }  (setState 등)
      │
      │  ③ 선언 배열 파싱 → declaredDependencies = []  (비어 있음)
      │       배열이 아니거나 spread/복잡식이면 여기서 별도 경고
      │
      ▼
 collectRecommendations({dependencies, declaredDependencies:[], ...})
      │   depTree 에 'count' 를 isUsed 로 마킹, 선언은 없음
      │   scanTreeRecursively → missingDependencies = {'count'}
      │   suggestedDependencies = ['count']
      ▼
 problemCount = missing+unnecessary+duplicate = 1 > 0
      │   (problemCount 0 이면 scanForConstructions 로 "매 렌더 새 값" 검사)
      ▼
 reportProblem({
   message: "...has a missing dependency: 'count'. Either include it...",
   suggest: [{ desc:"Update the dependencies array to be: [count]",
               fix: replaceText(depsNode, '[count]') }]
 })
```

핵심은 두 집합(`dependencies` vs `declaredDependencies`)을 만든 뒤 `collectRecommendations` 한 함수에 넘기면, 그 함수가 missing·unnecessary·duplicate·suggested를 모두 계산해 돌려준다는 구조다. 보고 메시지와 fix는 그 결과를 문자열로 포장한 것뿐이다.

## 핵심 함수

### `getReactiveHookCallbackIndex` — "이 호출을 검사할까?"

모든 `CallExpression`이 검사 대상은 아니다. 이 함수가 게이트키퍼다(`ExhaustiveDeps.ts:1990-2033`).

```ts
switch (node.name) {
  case 'useEffect':
  case 'useLayoutEffect':
  case 'useCallback':
  case 'useMemo':
    // useEffect(fn)
    return 0;
  case 'useImperativeHandle':
    // useImperativeHandle(ref, fn)
    return 1;
  default:
    if (node === calleeNode && options && options.additionalHooks) {
      ...
      return options.additionalHooks.test(name) ? 0 : -1;
    } else {
      return -1;
    }
}
```

반환값은 **"콜백이 몇 번째 인자인가"** 다. `useEffect`류는 0번, `useImperativeHandle(ref, fn)`은 1번. 관심 없는 호출(`useState` 등)은 `-1`. `getNodeWithoutReactNamespace`를 먼저 거치므로 `React.useEffect`처럼 네임스페이스가 붙어도 동일하게 인식한다. 사용자가 `additionalHooks` 정규식을 주면 커스텀 Hook도 "useEffect처럼 0번 콜백"으로 취급한다 — 이것이 `useMyCustomEffect` 같은 사내 Hook까지 규칙을 확장하는 통로다.

`visitCallExpression`은 이 인덱스로 콜백·deps 노드를 뽑은 뒤 `isEffect = /Effect($|[^a-z])/g.test(reactiveHookName)`로 effect 계열인지 표시한다(`:1343`). 이 플래그가 뒤에서 "effect는 불필요해 보이는 deps도 허용"하는 분기를 좌우한다.

### `isStableKnownHookValue` — 배열에 안 넣어도 되는 값

React가 **참조 동일성(referential identity)을 보장**하는 값들은 의존성 배열에 넣을 필요가 없다. `useState`/`useReducer`의 setter, `useRef`의 ref 객체, `useEffectEvent`의 함수가 그렇다. 이 함수가 그것을 판별한다(`:266-403`).

```ts
if (name === 'useRef' && id.type === 'Identifier') {
  // useRef() return value is stable.
  return true;
} else if (isUseEffectEventIdentifier(callee) && id.type === 'Identifier') {
  for (const ref of resolved.references) {
    if (ref !== id) {
      useEffectEventVariables.add(ref.identifier);
    }
  }
  // useEffectEvent() return value is always unstable.
  return true;
} else if (
  name === 'useState' || name === 'useReducer' || name === 'useActionState'
) {
  // Only consider second value in initializing tuple stable.
  if (id.type === 'ArrayPattern' && id.elements.length === 2 && ...) {
    if (id.elements[1] === resolved.identifiers[0]) {  // 두 번째 = setter
      ...
      return true;   // Setter is stable.
    } else if (id.elements[0] === resolved.identifiers[0]) {  // 첫 번째 = state
      ...
      return false;  // State variable itself is dynamic.
    }
  }
}
```

`const [state, setState] = useState()`에서 **두 번째 원소(setter)만 안정**으로 보고, 첫 번째(state 값)는 동적이라 false다. 이를 위해 구조분해 패턴(`ArrayPattern`)의 어느 위치가 지금 검사 중인 식별자인지(`resolved.identifiers[0]`)를 대조한다. 동시에 `setStateCallSites`·`stateVariables` 같은 WeakMap/WeakSet에 메타데이터를 적어두는데, 이건 나중에 "setCount(count+1) 대신 함수형 업데이트를 쓰라" 같은 **맞춤 조언**을 만들 때 쓰인다.

또 하나, `const foo = 42`처럼 `const`로 묶인 원시 리터럴도 안정으로 처리한다(`:299-310`). 이 두 판정은 비싸므로 `memoizeWithWeakMap`으로 변수별 결과를 캐싱한다(`:464-467`).

### `gatherDependenciesRecursively` — 실제로 읽은 값 수집

이 함수가 "콜백이 무엇을 읽는가"를 만든다(`:505-595`). 콜백 스코프부터 자식 스코프까지 재귀로 내려가며 모든 `reference`를 본다.

```ts
for (const reference of currentScope.references) {
  if (!reference.resolved) continue;
  if (!pureScopes.has(reference.resolved.scope)) continue;   // 렌더 스코프 변수만

  const referenceNode = fastFindReferenceWithParent(node, reference.identifier);
  if (referenceNode == null) continue;
  const dependencyNode = getDependency(referenceNode);
  const dependency = analyzePropertyChain(dependencyNode, optionalChains);
  ...
  if (!dependencies.has(dependency)) {
    const resolved = reference.resolved;
    const isStable =
      memoizedIsStableKnownHookValue(resolved) ||
      memoizedIsFunctionWithoutCapturedValues(resolved);
    dependencies.set(dependency, {isStable, references: [reference]});
  } else {
    dependencies.get(dependency)?.references.push(reference);
  }
}
```

두 개의 필터가 본질이다. 첫째, `reference.resolved`가 있어야 한다(전역·미해석 식별자 제외). 둘째, 그 변수가 **pure scope**(콜백 바깥, 컴포넌트 함수 본문 = 매 렌더 새로 만들어지는 스코프)에 선언돼 있어야 한다(`:512`). 콜백 안에서 만든 지역 변수나 모듈 최상위 상수는 반응형이 아니므로 의존성이 아니다.

조건을 통과한 참조는 `getDependency`→`analyzePropertyChain`으로 평탄 경로 문자열이 되고, `isStable` 여부와 함께 `dependencies` Map에 누적된다. 이 함수는 동시에 effect cleanup 안에서 `ref.current`를 읽는 흔한 실수(`currentRefsInEffectCleanup`)나 외부 변수에 대입하는 실수(`reportStaleAssignment`)도 같이 수집해 별도 경고를 낸다(`:531-549`, `:640-676`).

### `analyzePropertyChain` / `getDependency` — 멤버 체인 평탄화

의존성은 변수 이름뿐 아니라 `props.user.id` 같은 멤버 접근일 수도 있다. `getDependency`는 "어디까지가 하나의 의존성인가"의 경계를 정하고(`:1865-1893`), `analyzePropertyChain`은 그 노드를 점으로 이은 문자열로 바꾼다(`:1927-1968`).

```ts
function analyzePropertyChain(node, optionalChains): string {
  if (node.type === 'Identifier' || node.type === 'JSXIdentifier') {
    const result = node.name;
    if (optionalChains) optionalChains.set(result, false);  // 필수로 마킹
    return result;
  } else if (node.type === 'MemberExpression' && !node.computed) {
    const object = analyzePropertyChain(node.object, optionalChains);
    const property = analyzePropertyChain(node.property, null);
    const result = `${object}.${property}`;
    markNode(node, optionalChains, result);
    return result;
  } else if (node.type === 'OptionalMemberExpression' && !node.computed) {
    ...
  } else {
    throw new Error(`Unsupported node type: ${node.type}`);
  }
}
```

`props.user.id`는 `'props.user.id'`가 된다. `node.computed`(예: `props[key]`)는 정적으로 키를 알 수 없으므로 체인을 더 내려가지 않는다. 지원하지 않는 노드를 만나면 **예외를 던진다** — 호출부는 이 예외를 잡아 "복잡한 표현식은 변수로 추출하라"는 경고로 변환한다(`:823-861`). `markNode`로 옵셔널 체이닝(`?.`) 정보를 `optionalChains` Map에 따로 기록해두는데, 이는 나중에 출력 포맷(`formatDependency`)에서 `?.`를 복원하는 데 쓰인다.

### `collectRecommendations` — 비교의 심장

수집(`dependencies`)과 선언(`declaredDependencies`) 두 집합이 준비되면 이 함수가 차이를 계산한다(`:1535-1710`). 주석이 스스로를 "the meat of the logic"라 부른다. 핵심 아이디어는 평탄 경로들을 다시 트리로 세우는 것이다.

```ts
// Mark all required nodes first.  (코드에서 쓰인 것 = isUsed)
dependencies.forEach((_, key) => {
  const node = getOrCreateNodeByPath(depTree, key);
  node.isUsed = true;
  markAllParentsByPath(depTree, key, parent => { parent.isSubtreeUsed = true; });
});

// Mark all satisfied nodes.  (배열에 선언된 것 = isSatisfiedRecursively)
declaredDependencies.forEach(({key}) => {
  getOrCreateNodeByPath(depTree, key).isSatisfiedRecursively = true;
});
stableDependencies.forEach(key => {
  getOrCreateNodeByPath(depTree, key).isSatisfiedRecursively = true;
});
```

트리를 세운 뒤 `scanTreeRecursively`가 내려가며 판정한다(`:1631-1663`). 규칙의 미묘한 의미가 이 두 분기에 담겨 있다.

```ts
node.children.forEach((child, key) => {
  const path = keyToPath(key);
  if (child.isSatisfiedRecursively) {
    if (child.isSubtreeUsed) satisfyingPaths.add(path);
    // `props.foo` 가 선언됐으면 `props.foo.id` 사용은 전이적으로 만족 — 더 안 내려감
    return;
  }
  if (child.isUsed) {
    missingPaths.add(path);  // 선언이 못 덮은 사용 = 누락
    return;
  }
  scanTreeRecursively(child, missingPaths, satisfyingPaths,
    childKey => path + '.' + childKey);
});
```

- **선언이 사용을 덮으면 만족**: `props.foo`를 배열에 넣었으면 콜백이 `props.foo.id`를 읽어도 OK다. 불변성을 가정하므로 상위 경로 하나로 하위 전체가 만족된다.
- **선언이 없는데 쓰였으면 누락**(`missingDependencies`).
- 반대로 선언했지만 어디서도 만족시키지 못한 경로는 **불필요**(`unnecessaryDependencies`)이고, 이미 추천 목록에 있는 항목을 또 적었으면 **중복**(`duplicateDependencies`)이다(`:1669-1697`).

한 가지 예외가 effect다. `isEffect`이고 `.current`로 끝나지 않으며 외부 값이 아니라면, 불필요해 보여도 합당한 의존성으로 인정해 그대로 추천에 남긴다(`:1680-1696`) — "ID가 바뀔 때 스크롤을 리셋한다" 같은 정당한 over-specify를 막지 않기 위해서다.

## 설계 포인트 / 확장점

- **fix 두 종류 — 안전한 suggestion vs 위험한 autofix.** 거의 모든 보고는 `suggest`(IDE에서 사용자가 눌러야 적용되는 제안)로만 fix를 단다. 기본 `fix`(저장 시 자동 적용)는 비워둔다. `enableDangerousAutofixThisMayCauseInfiniteLoops` 옵션을 켜야만 `reportProblem`이 첫 suggestion을 `problem.fix`로 승격시킨다(`:110-123`). 의존성을 자동으로 채우면 `useEffect`가 무한 루프에 빠질 수 있어 기본은 보수적이다.

```ts
function reportProblem(problem: Rule.ReportDescriptor) {
  if (enableDangerousAutofixThisMayCauseInfiniteLoops) {
    if (Array.isArray(problem.suggest) && problem.suggest.length > 0 && problem.suggest[0]) {
      problem.fix = problem.suggest[0].fix;
    }
  }
  context.report(problem);
}
```

- **suggestion은 배열 전체를 교체한다.** 누락/불필요/중복이 섞여 있어도 fix는 항상 `fixer.replaceText(declaredDependenciesNode, '[...]')`로 **계산된 추천 목록 전체**를 적는다(`:1314-1320`). 부분 수정 대신 "정답 배열"을 통째로 제시하는 방식이라 한 번에 일관된 상태가 된다. 이미 알파벳순이던 배열만 정렬을 유지한다(`:1004-1015`).

- **problemCount가 0일 때만 도는 두 번째 검사.** missing/unnecessary/duplicate가 하나도 없으면 `scanForConstructions`가 "배열에 든 값이 매 렌더 새로 만들어지는가"를 본다(`:910-985`). `const handleChange = () => {}`를 deps에 넣으면 매 렌더 새 함수라 effect가 매번 돈다 — 이 경우 `useCallback`/`useMemo`로 감싸라는 조언을 만든다. `getConstructionExpressionType`이 객체·배열·함수·클래스·JSX 등 "참조가 매번 달라지는 식"을 분류한다(`:1714-1763`).

- **풍부한 맞춤 조언(extraWarning).** 단순히 "deps를 고쳐라"에 그치지 않고, 누락 값의 정체에 따라 추가 문장을 붙인다: `ref.current`는 유효한 deps가 아니라는 안내, `props` 전체 대신 구조분해를 쓰라는 안내, 콜백 prop이면 부모에서 `useCallback`을 쓰라는 안내, `setCount(count+1)`이면 함수형 업데이트나 `useReducer`로 바꾸라는 안내 등이다(`:1061-1288`).

- **AST 부모 링크 보정.** ESLint가 `context.getScope()`로 얻은 참조에는 `node.parent`를 채워주지 않는다. 그래서 `fastFindReferenceWithParent`가 범위(range)로 좁혀가며 BFS로 대상 노드를 찾고 그 과정에서 `parent`를 직접 세팅한다(`:2045-2079`). 멤버 체인 평탄화가 `parent`에 의존하므로 필요한 보정이다.

- **fork 아님, 옵션으로 갈린다.** 이 규칙은 환경별 fork(`forks/`·`*.www.js`)가 없는 단일 `.ts` 파일이다. 동작 분기는 룰 옵션(`additionalHooks`·`requireExplicitEffectDeps`·`experimental_autoDependenciesHooks`·`enableDangerousAutofixThisMayCauseInfiniteLoops`)과 ESLint settings(`getAdditionalEffectHooksFromSettings`, `packages/eslint-plugin-react-hooks/src/shared/Utils.ts`)로만 일어난다. 규칙은 플러그인 진입점(`packages/eslint-plugin-react-hooks/src/index.ts`)에서 `'exhaustive-deps'`라는 이름으로 등록되며 recommended 설정에서 `'warn'` 심각도다.

## 정리

`exhaustive-deps`는 한 문장으로 "콜백이 읽는 반응형 값 집합 == 선언된 배열"을 강제한다. `visitCallExpression`이 `getReactiveHookCallbackIndex`로 검사 대상 Hook과 콜백 위치를 정하면, `visitFunctionWithDependencies`가 콜백의 pure scope 참조를 `gatherDependenciesRecursively`로 훑어 "실제 사용 집합"(`dependencies`)을 만든다. 이때 `isStableKnownHookValue`로 `useRef`/setter 같은 안정 값을 골라내고, `analyzePropertyChain`으로 멤버 접근을 점-경로 문자열로 평탄화한다. 선언 배열을 파싱한 `declaredDependencies`와 함께 `collectRecommendations`에 넘기면, 평탄 경로를 트리로 복원해 missing·unnecessary·duplicate·추천 목록을 계산한다. 마지막으로 차이를 사람 친화적 메시지와 — 기본은 안전한 suggestion, 옵션 시 위험한 autofix — 배열 전체 교체 fix로 보고한다.
