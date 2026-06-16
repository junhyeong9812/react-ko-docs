# 01. ReactFreshBabelPlugin — 컴포넌트와 Hook 시그니처 계측

> React 19.3.0 (main 브랜치) 기준 · 패키지 `react-refresh`
> 대상 소스: `packages/react-refresh/src/ReactFreshBabelPlugin.js`

## 무엇을 / 왜

Fast Refresh(빠른 새로고침)는 "파일을 저장하면 컴포넌트의 **상태를 유지한 채** 코드만 갈아끼우는" 기능이다. 이게 동작하려면 두 가지를 런타임이 알아야 한다.

1. **이 모듈에 어떤 컴포넌트들이 있는가** — 편집 전후의 같은 컴포넌트를 짝지으려면 안정적인 식별자(persistent ID)가 필요하다.
2. **컴포넌트의 Hook 구성이 바뀌었는가** — `useState`를 하나 더 추가하는 것 같은 변화는 상태를 살릴 수 없으니 컴포넌트를 다시 마운트(remount)해야 한다.

이 정보를 **런타임이 알아낼 방법은 없다.** 함수 본문을 보고 "이게 컴포넌트인지", "Hook을 몇 개 부르는지"를 실행 전에 판단해야 하기 때문이다. 그래서 React Refresh는 **빌드 시점(컴파일 타임)에 Babel 플러그인으로 소스를 계측(instrument)**한다. 개발 빌드에서만 켜지는 이 플러그인이 소스 AST를 순회하며 컴포넌트로 추정되는 정의마다 두 종류의 호출을 주입한다.

- `$RefreshReg$(컴포넌트, "고유ID")` — **등록(registration)**. "이 모듈에 이런 컴포넌트가 있다"고 런타임에 신고한다.
- `$RefreshSig$()` 가 만든 시그니처 함수 — **Hook 시그니처(signature)**. 컴포넌트가 부르는 Hook 목록을 문자열 키로 압축해 "구성이 바뀌었는지" 비교할 수 있게 한다.

이 두 전역 함수의 실제 구현은 런타임 쪽(`ReactFreshRuntime.js`, [02장]에서 다룸)에 있다. 이 챕터는 **"플러그인이 어떻게 컴포넌트를 찾아내고, 어디에 무엇을 끼워 넣는가"**에 집중한다.

플러그인은 `babel.js`가 그대로 재노출하는 단일 default export 함수다.

```js
// packages/react-refresh/babel.js
export {default} from './src/ReactFreshBabelPlugin';
```

진입부는 환경 가드부터 친다. 프로덕션 빌드에 이 변환이 새어 들어가면 안 되기 때문이다.

```js
export default function (babel, opts = {}) {
  if (typeof babel.env === 'function') {
    // Only available in Babel 7.
    const env = babel.env();
    if (env !== 'development' && !opts.skipEnvCheck) {
      throw new Error(
        'React Refresh Babel transform should only be enabled in development environment. ...',
      );
    }
  }
  const {types: t} = babel;
  const refreshReg = t.identifier(opts.refreshReg || '$RefreshReg$');
  const refreshSig = t.identifier(opts.refreshSig || '$RefreshSig$');
```

`development` 환경이 아니면 던진다(`skipEnvCheck`로만 우회 가능). 주입할 함수 이름은 옵션으로 바꿀 수 있게 `refreshReg`/`refreshSig` 식별자로 미리 만들어 둔다 — 기본값이 `$RefreshReg$`·`$RefreshSig$`다.

## 핵심 모듈 / 상태

플러그인은 Babel 표준 형태인 `{ visitor: {...} }` 객체를 반환한다. 그 안에 **방문자(visitor) 6개**, **헬퍼 함수 다발**, 그리고 **traversal 사이에 정보를 나르는 모듈 상태**가 얽혀 있다.

```
┌──────────────────────────────────────────────────────────────────────┐
│ ReactFreshBabelPlugin  (default export 함수가 반환하는 plugin 객체)     │
│                                                                        │
│  ── 모듈 상태 (방문자들이 공유) ───────────────────────────────────     │
│   hookCalls                WeakMap<함수노드, [{callee,name,key}...]>    │
│                            → Program.enter 가 채우고, exit 들이 읽음    │
│   registrationsByProgramPath  Map<programPath, [{handle,persistentID}]> │
│                            → 등록 후보를 모았다가 Program.exit 에 방출  │
│   seenForRegistration / seenForSignature / seenForOutro  (WeakSet)      │
│                            → 같은 노드를 두 번 변형하지 않도록 가드      │
│   hasForceResetCommentByFile  WeakMap  (@refresh reset 캐시)            │
│                                                                        │
│  ── 컴포넌트 탐지 헬퍼 ─────────────────────────────────────────────    │
│   isComponentishName(name)      첫 글자 대문자인가                       │
│   findInnerComponents(...)      ★ HOC 체인을 뚫고 컴포넌트 정의를 찾음   │
│   findHOCCallPathsAbove(path)   감싸고 있는 hoc(...) 호출들을 위로 추적   │
│                                                                        │
│  ── Hook 시그니처 헬퍼 ────────────────────────────────────────────     │
│   HookCallsVisitor              ★ use* 호출을 수집(트리 변형 금지)       │
│   getHookCallsSignature(fn)     수집된 호출 → {key, customHooks}        │
│   isBuiltinHook(name)           내장 Hook 화이트리스트                   │
│   createArgumentsForSignature() ★ $RefreshSig$ 호출의 인자 생성+해싱     │
│   hasForceResetComment(path)    @refresh reset 주석 탐지                │
│                                                                        │
│  ── visitor (실제 변형) ───────────────────────────────────────────     │
│   Program.enter        → HookCallsVisitor 로 사전 순회                   │
│   ExportDefaultDeclaration / FunctionDeclaration / VariableDeclaration  │
│                        → 등록(registration) 주입                        │
│   FunctionDeclaration.exit / (Arrow|FunctionExpression).exit            │
│                        → 시그니처(_s) 주입                              │
│   Program.exit         → 모아둔 등록문을 모듈 끝에 일괄 방출             │
└──────────────────────────────────────────────────────────────────────┘
```

핵심은 **"수집과 방출의 시점 분리"**다. Hook 호출 정보와 등록 후보는 순회 중간에 모듈 상태(`hookCalls`, `registrationsByProgramPath`)에 쌓이고, 실제 코드 주입은 더 나중 시점(`exit`)에 일어난다. 왜 이렇게 나누는지가 이 플러그인의 설계 핵심이다.

## 동작 흐름 — 한 파일이 변환되는 전체 경로

대표 입력으로 Hook을 쓰는 함수 선언 하나를 보자. 테스트 스냅샷이 보여주는 실제 입력/출력이다.

```js
// 입력
export default function App() {
  const [foo, setFoo] = useState(0);
  React.useEffect(() => {});
  return <h1>{foo}</h1>;
}
```

```js
// 출력 (ReactFreshBabelPlugin-test.js.snap, emitFullSignatures 옵션 기준)
var _s = $RefreshSig$();
export default function App() {
  _s();                                              // ① 함수 안 첫 줄
  const [foo, setFoo] = useState(0);
  React.useEffect(() => {});
  return <h1>{foo}</h1>;
}
_s(App, "useState{[foo, setFoo](0)}\nuseEffect{}");  // ② 함수 바깥 시그니처 등록
_c = App;                                            // ③ 등록 핸들 대입
var _c;
$RefreshReg$(_c, "App");                             // ④ 모듈 끝 일괄 등록
```

이 출력이 만들어지는 순서가 곧 방문자 실행 순서다.

```
 ┌─ Program.enter ─────────────────────────────────────────────┐
 │  path.traverse(HookCallsVisitor)                             │
 │    use* 호출을 전부 미리 훑어 hookCalls(WeakMap)에 기록        │
 │    "useState{[foo, setFoo](0)}", "useEffect{}" ...           │
 │    ※ 트리를 절대 변형하지 않음 (빠르게, 구조분해 변환 전에)    │
 └───────────────────────────────┬─────────────────────────────┘
                                  │  (Babel 본 순회 시작)
                                  ▼
 ┌─ FunctionDeclaration.enter ─────────────────────────────────┐
 │  isComponentishName('App')?  → 대문자 시작 O                 │
 │  findInnerComponents('App', path, cb)                       │
 │    cb → createRegistration(programPath, 'App')              │
 │         → handle = _c 생성, registrationsByProgramPath에 push │
 │    insertAfter:  _c = App;        ← ③ 등록 핸들 대입 주입      │
 └───────────────────────────────┬─────────────────────────────┘
                                  ▼
 ┌─ FunctionDeclaration.exit ──────────────────────────────────┐
 │  getHookCallsSignature(App노드)  → {key:"useState{...}\n...",│
 │                                     customHooks:[]}          │
 │  sigCallID = _s 생성, scope.parent.push(var _s = $RefreshSig$())│
 │  body 맨 앞에 _s();           주입   ← ① 첫 렌더 신호          │
 │  함수 뒤에 _s(App, "key");    주입   ← ② 타입↔시그니처 연결    │
 └───────────────────────────────┬─────────────────────────────┘
                                  ▼
 ┌─ Program.exit ──────────────────────────────────────────────┐
 │  registrationsByProgramPath.get(programPath)에 쌓인 후보들    │
 │  var _c;                       주입                          │
 │  $RefreshReg$(_c, "App");      주입   ← ④ 모듈 끝 일괄 등록    │
 └─────────────────────────────────────────────────────────────┘
```

세 갈래(등록·시그니처·일괄 방출)가 어떻게 한 함수에 다 적용되는지 짚어 보자.

- **등록(②③④)**: `enter`에서 컴포넌트를 찾으면 `_c` 같은 핸들을 만들어 정의 직후에 `_c = App` 대입을 끼우고, 핸들/ID 짝을 모듈 상태에 모은다. 모듈 순회가 끝나는 `Program.exit`에서 그 짝들을 한꺼번에 `$RefreshReg$(_c, "App")`로 방출한다.
- **시그니처(①②)**: `exit`에서 그 함수가 Hook을 부르면(Program.enter가 미리 채워둔 `hookCalls` 조회) `_s = $RefreshSig$()`를 만들고, **함수 안 첫 줄**과 **함수 바깥** 두 곳에 호출을 나눠 심는다.

## 핵심 함수

### `findInnerComponents` — 컴포넌트 탐지 휴리스틱

플러그인의 두뇌다. "이 AST 노드가 컴포넌트(또는 컴포넌트를 감싼 HOC)인가?"를 노드 타입별로 재귀적으로 판정하고, 컴포넌트를 찾으면 콜백을 부른다. 콜백 시그니처는 `(persistentID, targetExpr, targetPath)`다.

```js
function findInnerComponents(inferredName, path, callback) {
  const node = path.node;
  switch (node.type) {
    case 'Identifier': {
      if (!isComponentishName(node.name)) {
        return false;
      }
      // export default hoc(Foo)
      // const X = hoc(Foo)
      callback(inferredName, node, null);
      return true;
    }
    case 'FunctionDeclaration': {
      callback(inferredName, node.id, null);
      return true;
    }
    case 'ArrowFunctionExpression': {
      if (node.body.type === 'ArrowFunctionExpression') {
        return false;
      }
      callback(inferredName, node, path);
      return true;
    }
    case 'FunctionExpression': {
      callback(inferredName, node, path);
      return true;
    }
```

기초 케이스들이다. 이름이 컴포넌트풍(`isComponentishName` — 첫 글자가 `A`~`Z`)인 식별자, 함수 선언, 화살표/함수 표현식은 곧장 컴포넌트로 본다. 단 **화살표가 또 화살표를 반환하면**(`() => () => ...`) 커링된 팩토리로 보고 거른다. 콜백의 세 번째 인자 `targetPath`가 `null`이면 "정의 자리에서 이미 등록될 것이니 여기서 감싸지 말라"는 신호다(아래 등록 방문자에서 분기).

```js
    case 'CallExpression': {
      const argsPath = path.get('arguments');
      if (argsPath === undefined || argsPath.length === 0) {
        return false;
      }
      const calleePath = path.get('callee');
      switch (calleePath.node.type) {
        case 'MemberExpression':
        case 'Identifier': {
          const calleeSource = calleePath.getSource();
          const firstArgPath = argsPath[0];
          const innerName = inferredName + '$' + calleeSource;
          const foundInside = findInnerComponents(innerName, firstArgPath, callback);
          if (!foundInside) {
            return false;
          }
          // const Foo = hoc1(hoc2(() => {}))
          // export default memo(React.forwardRef(function() {}))
          callback(inferredName, node, path);
          return true;
        }
```

**HOC 체인 처리**가 여기다. `memo(forwardRef(() => {}))` 같은 호출을 만나면 **첫 번째 인자로 재귀**해서 안쪽 컴포넌트를 먼저 찾는다. 이때 이름에 `$호출이름`을 덧붙여(`Baz$memo` 같은) 안쪽 익명 함수에도 의미 있는 persistent ID를 만든다. 안에서 컴포넌트를 찾았을 때만(`foundInside`) 바깥 호출 결과도 컴포넌트로 등록한다 — 그래서 `Baz`와 `Baz$memo`가 둘 다 등록되는 출력이 나온다.

```js
    case 'VariableDeclarator': {
      const init = node.init;
      ...
      switch (init.type) {
        case 'ArrowFunctionExpression':
        case 'FunctionExpression':
          break;                          // 컴포넌트 정의로 추정
        case 'CallExpression': {
          const callee = init.callee;
          if (calleeType === 'Import') return false;
          else if (calleeType === 'Identifier') {
            if (callee.name.indexOf('require') === 0) return false;
            else if (callee.name.indexOf('import') === 0) return false;
            // Neither require nor import. Might be a HOC.
          }
          ...
        }
        case 'TaggedTemplateExpression':
          break;                          // styled.div`...`
        default:
          return false;
      }
```

`const X = ...` 형태에선 우변 종류로 가른다. `require('A')`/`import('D')` 같은 모듈 로딩은 **컴포넌트가 아니라고 명시적으로 배제**한다(테스트의 "does not consider require-like methods to be HOCs"가 이걸 검증). 화살표·함수 표현식·태그드 템플릿(`styled.div`)·정체불명의 호출(HOC 가능성)만 통과시킨다.

```js
      // See if this identifier is used in JSX. Then it's a component.
      const binding = path.scope.getBinding(name);
      ...
      const refParent = ref.parent;
      if (refParent.type === 'JSXOpeningElement') {
        isLikelyUsedAsType = true;
      } else if (refParent.type === 'CallExpression') {
        switch (fnName) {
          case 'createElement':
          case 'jsx':
          case 'jsxDEV':
          case 'jsxs':
            isLikelyUsedAsType = true;
            break;
        }
      }
      if (isLikelyUsedAsType) {
        // const X = ... + later <X />
        callback(inferredName, init, initPath);
        return true;
      }
```

내부 재귀로 못 가린 변수는 **마지막 휴리스틱**으로 판정한다 — 그 식별자가 나중에 `<X />`(JSXOpeningElement)나 `createElement(X)`/`jsx(X)` 호출의 타입으로 쓰이면 컴포넌트로 본다. 이름 대문자 규칙만으로 부족한 경계 사례를 JSX 사용 여부로 보강하는 셈이다. 정리하면 탐지 신호는 **① 이름 대문자 + ② 함수/HOC 형태 + ③ JSX에서 타입으로 사용** 세 축이다.

### `HookCallsVisitor`와 `getHookCallsSignature` — Hook 수집과 시그니처 키

`HookCallsVisitor`는 `Program.enter`에서 **본 순회와 별개로 한 번 더** 돌리는 가벼운 방문자다. `use[A-Z]`로 시작하는 호출을 찾아 어느 함수에 속하는지와 함께 `hookCalls` WeakMap에 적재한다.

```js
const HookCallsVisitor = {
  CallExpression(path) {
    const callee = path.node.callee;
    // Note: this visitor MUST NOT mutate the tree in any way.
    let name = null;
    switch (callee.type) {
      case 'Identifier':      name = callee.name; break;            // useState(...)
      case 'MemberExpression': name = callee.property.name; break;  // React.useState(...)
    }
    if (name === null || !/^use[A-Z]/.test(name)) {
      return;
    }
    const fnScope = path.scope.getFunctionParent();
    if (fnScope === null) return;
    const fnNode = fnScope.block;
    ...
    let key = '';
    if (path.parent.type === 'VariableDeclarator') {
      key = path.parentPath.get('id').getSource();   // "[foo, setFoo]"
    }
    if (name === 'useState' && args.length > 0) {
      key += '(' + args[0].getSource() + ')';        // 초기값까지 키에
    } else if (name === 'useReducer' && args.length > 1) {
      key += '(' + args[1].getSource() + ')';
    }
    hookCallsForFn.push({callee: path.node.callee, name, key});
  },
};
```

세 가지가 중요하다. 첫째, **트리를 절대 변형하지 않는다** — 그래서 본 변형 방문자들이 분해(destructuring) 변환으로 `const [foo, setFoo] = ...`를 망가뜨리기 **전에** 좌변 소스(`[foo, setFoo]`)를 원본 그대로 키에 담을 수 있다. 이것이 별도 사전 순회를 두는 이유다(주석이 명시). 둘째, `useState`·`useReducer`는 **초기값까지 키에 포함**한다 — 초기값을 바꾸면 상태를 리셋해야 하므로 시그니처가 달라져야 한다. 셋째, 키는 단순 호출 순서가 아니라 **좌변 바인딩 형태**까지 반영한다.

수집된 호출은 함수 단위로 `getHookCallsSignature`가 시그니처 객체로 빚는다.

```js
function getHookCallsSignature(functionNode) {
  const fnHookCalls = hookCalls.get(functionNode);
  if (fnHookCalls === undefined) {
    return null;
  }
  return {
    key: fnHookCalls.map(call => call.name + '{' + call.key + '}').join('\n'),
    customHooks: fnHookCalls
      .filter(call => !isBuiltinHook(call.name))
      .map(call => t.cloneDeep(call.callee)),
  };
}
```

`key`는 `useState{[foo, setFoo](0)}\nuseEffect{}`처럼 호출별로 `이름{키}`를 줄바꿈으로 이어 붙인 문자열이다. 이 문자열이 바뀌면 "Hook 구성이 바뀌었다"는 뜻이다. `customHooks`는 내장 Hook 화이트리스트(`isBuiltinHook` — `useState`부터 `useActionState`·`useOptimistic`까지 전부 나열)에 없는 **사용자 정의 Hook의 callee**만 추려 보관한다. 사용자 Hook은 본문이 바뀌면 그 시그니처도 따라 바뀌어야 하므로, 런타임이 추적할 수 있게 따로 넘긴다.

### `createArgumentsForSignature` — 시그니처 호출의 인자 만들기 + 해싱

`exit` 방문자가 함수 바깥에 심을 `_s(App, ...)` 호출의 **인자 배열**을 이 함수가 만든다.

```js
function createArgumentsForSignature(node, signature, scope) {
  const {key, customHooks} = signature;
  let forceReset = hasForceResetComment(scope.path);
  const customHooksInScope = [];
  customHooks.forEach(callee => {
    let bindingName; /* callee 가 Identifier면 그 이름, MemberExpression이면 object 이름 */
    if (scope.hasBinding(bindingName)) {
      customHooksInScope.push(callee);
    } else {
      // Hook is out of scope. Since it could have been edited, remount.
      forceReset = true;
    }
  });

  let finalKey = key;
  if (typeof require === 'function' && !opts.emitFullSignatures) {
    finalKey = require('crypto').createHash('sha1').update(key).digest('base64');
  }

  const args = [node, t.stringLiteral(finalKey)];
  if (forceReset || customHooksInScope.length > 0) {
    args.push(t.booleanLiteral(forceReset));
  }
  if (customHooksInScope.length > 0) {
    args.push(
      t.functionExpression(null, [],
        t.blockStatement([
          t.returnStatement(t.arrayExpression(customHooksInScope)),
        ]),
      ),
    );
  }
  return args;
}
```

만들어지는 인자는 최대 4개다.

1. **타입 노드**(`node`) — 시그니처를 연결할 컴포넌트(또는 HOC 결과) 자신.
2. **키 문자열**(`finalKey`) — 기본적으로 `key`를 **SHA-1 → base64**로 해싱한다. 해싱하는 이유는 주석대로 "결정적으로 짧게" 만들기 위해서다 — `useState` 초기값에 코드가 들어 있어도 키가 비대해지지 않고, `cx()` 같은 www 변환이 문자열 일부를 건드리는 사고도 막는다. 테스트가 읽기 쉽도록 `emitFullSignatures` 옵션을 주면 해싱을 건너뛴다(그래서 스냅샷에 원본 키가 보인다).
3. **forceReset 불리언**(선택) — 무조건 리마운트할지.
4. **`() => [customHook들]` 함수**(선택) — 사용자 정의 Hook들을 런타임이 나중에 들여다볼 수 있게 게으르게(lazy) 반환하는 함수.

여기서 미묘한 안전장치 하나: 사용자 Hook의 **바인딩이 현재 스코프에 없으면**(`!scope.hasBinding`) 그 Hook을 배열에 넣을 수 없으니, 대신 `forceReset = true`로 올려 버린다. "추적 못 하는 의존성이 바뀌었을 수도 있으니 차라리 리마운트하자"는 보수적 선택이다.

### 시그니처 주입 — `_s`가 두 번 불리는 이유

`FunctionDeclaration.exit`와 `'ArrowFunctionExpression|FunctionExpression'.exit`가 실제 주입을 한다. 핵심은 **시그니처 호출이 둘로 쪼개진다**는 점이다.

```js
const sigCallID = path.scope.generateUidIdentifier('_s');
path.scope.parent.push({id: sigCallID, init: t.callExpression(refreshSig, [])});

// The signature call is split in two parts. One part is called inside the function.
// This is used to signal when first render happens.
path.get('body').unshiftContainer('body',
  t.expressionStatement(t.callExpression(sigCallID, [])));   // 함수 안: _s();

// The second call is around the function itself.
// This is used to associate a type with a signature.
insertAfterPath.insertAfter(
  t.expressionStatement(
    t.callExpression(sigCallID,
      createArgumentsForSignature(id, signature, insertAfterPath.scope)),
  ),
);                                                            // 함수 밖: _s(App, "key", ...)
```

- **함수 안의 `_s()`** — 인자가 없다. 컴포넌트가 실제로 **렌더될 때** 호출되어 "이 타입이 지금 첫 렌더 중"임을 런타임에 알린다.
- **함수 밖의 `_s(타입, 키, ...)`** — **타입과 시그니처 키를 연결**한다. 이 호출이 도는 시점에 런타임은 "App이라는 타입은 이런 Hook 시그니처를 가진다"고 기록한다.

화살표/함수 표현식 케이스엔 추가 분기가 둘 있다. 본문이 표현식(implicit return)이면 먼저 `{ return ... }` 블록으로 감싸 `_s()`를 넣을 자리를 만들고, **HOC로 감싸인 경우**(`let Foo = hoc(() => {})`)엔 `findHOCCallPathsAbove`로 위쪽 hoc 호출들을 찾아 안쪽 함수와 HOC 결과 **양쪽을 `_s(...)`로 감싼다** — 스냅샷의 `_s5(memo(_c3 = _s5(() => {...}, "..."))...)`가 그 결과다.

### `hasForceResetComment` — `@refresh reset` 전체 리셋

사용자가 파일 어딘가에 `/* @refresh reset */` 주석을 두면 그 파일의 모든 컴포넌트를 편집 시 무조건 리마운트한다(상태 유지를 강제로 끈다).

```js
function hasForceResetComment(path) {
  const file = path.hub.file;
  let hasForceReset = hasForceResetCommentByFile.get(file);
  if (hasForceReset !== undefined) {
    return hasForceReset;
  }
  hasForceReset = false;
  const comments = file.ast.comments;
  for (let i = 0; i < comments.length; i++) {
    if (comments[i].value.indexOf('@refresh reset') !== -1) {
      hasForceReset = true;
      break;
    }
  }
  hasForceResetCommentByFile.set(file, hasForceReset);
  return hasForceReset;
}
```

파일 전체 주석을 스캔하되, 결과를 `hasForceResetCommentByFile` WeakMap에 **파일 단위로 캐시**한다 — 컴포넌트마다 다시 훑지 않기 위해서다. 이 값이 `createArgumentsForSignature`의 `forceReset` 초기값이 되어 시그니처 세 번째 인자(`true`)로 흘러든다.

### `Program.exit` — 등록문 일괄 삽입

`enter` 단계들이 `createRegistration`으로 모아 둔 핸들/ID 짝을 모듈 끝에서 한 번에 방출한다.

```js
exit(path) {
  const registrations = registrationsByProgramPath.get(path);
  if (registrations === undefined) return;
  ...
  registrationsByProgramPath.delete(path);
  const declarators = [];
  path.pushContainer('body', t.variableDeclaration('var', declarators));   // var _c, _c2 ...
  registrations.forEach(({handle, persistentID}) => {
    path.pushContainer('body',
      t.expressionStatement(
        t.callExpression(refreshReg, [handle, t.stringLiteral(persistentID)]),  // $RefreshReg$(_c, "App")
      ),
    );
    declarators.push(t.variableDeclarator(handle));
  });
}
```

`var _c, _c2, ...` 선언 하나와 `$RefreshReg$(_c, "App")` 호출들을 모듈 **맨 끝에** 붙인다. 정의 자리에 바로 등록하지 않고 끝으로 모는 이유는, 정의 직후엔 `_c = App` **대입만** 해두고(함수의 추론된 이름 `App`을 보존하기 위해 — `let Foo = () => {}`에서 `Foo`라는 이름이 깨지면 안 된다) 실제 등록은 모든 핸들이 대입된 뒤 한꺼번에 처리하기 위해서다.

## 설계 포인트 / 확장점

- **개발 빌드 전용.** 진입부의 `env !== 'development'` 가드가 프로덕션 누출을 막고, 짝이 되는 런타임(`ReactFreshRuntime.js`)도 `!__DEV__`면 즉시 던진다. 이 계측은 번들 크기·성능 비용이 있으므로 dev에서만 존재한다.
- **수집과 변형의 시점 분리.** `Program.enter`의 `HookCallsVisitor`는 **트리를 변형하지 않는 사전 순회**다. 분해 변환 같은 다른 플러그인이 좌변을 망가뜨리기 전에 Hook 시그니처 원자료를 확보한다 — 이 한 번의 추가 순회가 성능 대비 정확성을 사는 트레이드오프다.
- **idempotency 가드.** `seenForRegistration`/`seenForSignature`/`seenForOutro` WeakSet은 "다른 Babel 플러그인이 부모 노드를 교체해 같은 노드를 두 번 방문"하는 상황에서 **중복 변형을 막는다**. 각 변형 직전에 `add`하고, 이미 있으면 조용히 빠진다.
- **휴리스틱의 한계는 의도된 것.** 익명 default export(`export default function() {}`, `export default () => ...`)는 이름을 추론할 수 없어 등록을 **건너뛴다**(테스트 주석: "You should name your components"). 컴포넌트 탐지는 본질적으로 추측이라 false positive/negative를 감수하고, 이름 대문자·JSX 사용·HOC 형태라는 보수적 신호만 쓴다.
- **커스터마이징 훅.** `refreshReg`/`refreshSig` 옵션으로 주입 함수 이름을, `emitFullSignatures`로 키 해싱 여부를, `skipEnvCheck`로 환경 가드를 끌 수 있다. 번들러(예: React Native Metro, webpack의 react-refresh 통합)가 자기 런타임 전역 이름에 맞춰 조정하는 지점이다.
- **TypeScript namespace 지원.** `FunctionDeclaration`/`VariableDeclaration` 방문자는 `TSModuleBlock`/`TSModuleDeclaration`을 거슬러 올라가 `namespace Foo { export ... }` 안의 컴포넌트도 `Foo$Bar` 식으로 prefix를 붙여 등록한다.

## 정리

ReactFreshBabelPlugin은 개발 빌드에서 소스 AST를 순회하며 컴포넌트로 추정되는 정의에 두 종류의 계측을 심는다. `findInnerComponents`가 **이름 대문자 + 함수/HOC 형태 + JSX 사용**이라는 휴리스틱으로 컴포넌트(와 HOC 체인)를 찾아내면, 정의 직후엔 `_c = App` 대입만 두고 `Program.exit`에서 `$RefreshReg$(_c, "App")`로 **일괄 등록**한다. 한편 `HookCallsVisitor`가 사전 순회로 모은 `use*` 호출을 `getHookCallsSignature`가 `useState{...}\nuseEffect{}` 같은 키로 압축하고, `createArgumentsForSignature`가 이를 (보통 SHA-1 해싱해) 시그니처 인자로 빚는다. 그 결과 컴포넌트마다 함수 안엔 `_s()`(첫 렌더 신호), 함수 밖엔 `_s(타입, 키, forceReset?, customHooks?)`(타입↔시그니처 연결)가 들어간다. 이렇게 주입된 `$RefreshReg$`·`$RefreshSig$`를 런타임이 받아 편집 전후 컴포넌트를 짝짓고 상태 유지/리마운트를 결정한다 — 그 런타임 쪽은 [02장](./02-런타임-패밀리-추적과-리마운트-판정.md)에서 다룬다.
