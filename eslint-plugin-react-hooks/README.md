# eslint-plugin-react-hooks — Hook 규칙 정적 검사기

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `eslint-plugin-react-hooks@7.0.0`
> 소스: `packages/eslint-plugin-react-hooks/src/`

## 한 줄 정의

`eslint-plugin-react-hooks`는 **Hook을 잘못 쓴 코드를 실행 전에 정적으로 잡아내는 ESLint 플러그인**이다. 핵심은 손으로 짠 두 규칙 — Hook을 조건문·반복문 안에서 부르지 못하게 막는 `rules-of-hooks`, 그리고 `useEffect`/`useCallback` 등의 의존성 배열을 콜백이 실제로 읽는 값과 일치시키는 `exhaustive-deps` — 이다. 여기에 React Compiler가 생성하는 규칙들이 같은 플러그인 안에 합쳐져 함께 노출된다.

`package.json`의 description이 이 패키지의 성격을 그대로 요약한다.

```json
"description": "ESLint rules for React Hooks",
```

## 이 모듈이 푸는 문제

Hook은 "함수일 뿐"이지만, React 런타임은 **렌더마다 Hook이 같은 순서로 같은 횟수만큼 호출된다**는 전제 위에서 내부 상태를 연결 리스트로 추적한다. 이 전제는 타입 시스템으로 표현되지 않고 런타임에야 깨진다 — 그래서 버그가 프로덕션에서 터진다. 또 `useEffect`의 의존성 배열은 "콜백이 읽는 반응형 값의 집합"과 손으로 동기화해야 하는데, 이 동기화 실수가 stale closure(낡은 값)와 무한 재실행의 원천이다.

이 플러그인은 이 두 부류의 실수를 **코드를 실행하지 않고** 잡는다.

- **rules-of-hooks**: Hook 호출이 **항상·무조건** 실행되는 경로에 있는지 검사한다. 단순 AST 매칭으로는 부족하다 — `if (cond) return null;` 같은 이른 반환 뒤의 Hook은 어떤 if 블록 *안*에 있지 않아도 조건부 호출이다. 그래서 ESLint의 **코드 경로 분석기(Code Path Analyzer, CFG)** 를 fork해 제어 흐름 위에서 판정한다.
- **exhaustive-deps**: 콜백이 실제로 읽는 반응형 값을 스코프 분석으로 수집해 의존성 배열과 비교하고, 누락(missing)·불필요(unnecessary)·중복(duplicate)을 가려내 자동 수정안(fix/suggestion)까지 제시한다.
- **React Compiler 규칙 브리지**: 컴파일러가 정의한 LintRule들을 ESLint 규칙 형식으로 변환해 같은 플러그인에서 함께 노출하고, `recommended` 묶음에 끼워 넣는다.

즉 이 패키지는 **"Hook 사용이 React의 암묵적 계약을 지키는가"를 빌드 타임에 검증**하는 작은 정적 분석기다.

## 의존 관계

```
            사용처 (개발자의 ESLint 설정)
   ┌──────────────────────────────────────────────────────────┐
   │  .eslintrc / eslint.config.js                             │
   │    plugins: ['react-hooks']                               │
   │    extends: 'plugin:react-hooks/recommended'  (또는 flat)  │
   └───────────────────────────┬──────────────────────────────┘
                               │ ESLint가 default export를 읽음
                    ┌──────────▼───────────┐
                    │   src/index.ts        │  ★ 진입점
                    │   { rules, configs }  │
                    └──────────┬───────────┘
          ┌───────────────────┼────────────────────────┐
          ▼                   ▼                         ▼
   손으로 짠 규칙 둘      컴파일러 규칙 브리지        ESLint 런타임
   RulesOfHooks.ts       shared/ReactCompiler.ts    (peerDependency)
   ExhaustiveDeps.ts        │                        eslint ^3 ~ ^10
          │                 │ allRules
          ▼                 ▼
   code-path-analysis/  babel-plugin-react-compiler
   (ESLint CFG fork)    (LintRule 정의 출처)
```

- **이 플러그인을 쓰는 쪽**: 최종 사용자는 ESLint다. 개발자가 설정 파일에서 `react-hooks` 플러그인을 켜고 `recommended`(legacy) 또는 `flat`(flat config) 묶음을 확장하면, ESLint가 `src/index.ts`의 default export에서 `rules`와 `configs`를 읽어 검사를 돌린다.
- **이 플러그인이 의존하는 것**: 런타임 의존성으로 `eslint`는 **peerDependency**(`^3.0.0 ~ ^10.0.0`)다 — 직접 번들하지 않고 사용자 프로젝트의 ESLint에 얹힌다. `rules-of-hooks`는 ESLint의 코드 경로 분석 엔진을 Component Syntax 지원을 위해 `code-path-analysis/`로 **fork**해 들고 있다. 컴파일러 규칙은 `babel-plugin-react-compiler`가 정의한 LintRule을 변환해 끌어온다.
- **외부로 노출되는 것**: 단 하나의 default export — `{ meta, rules, configs }` 모양의 plugin 객체다. 사용자가 직접 호출하는 함수 API는 없고, ESLint가 규약대로 이 객체를 소비한다.

## 하위 챕터

eslint-plugin-react-hooks는 세 개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-플러그인-진입점과-규칙-등록.md](01-플러그인-진입점과-규칙-등록.md) — `src/index.ts` 한 파일을 따라가며 ESLint가 받는 plugin 객체가 어떻게 조립되는가를 푼다. 손으로 짠 두 규칙과 컴파일러 생성 규칙이 `rules`로 합쳐지는 방식, `recommended`·`recommended-latest`·`flat` 세 설정 묶음의 차이와 `flat`만 나중에 따로 조립되는 이유.
2. [02-rules-of-hooks와-제어흐름-분석.md](02-rules-of-hooks와-제어흐름-분석.md) — `RulesOfHooks.ts`가 Hook 호출을 세그먼트별로 수집하고, fork된 코드 경로 분석기(CFG) 위에서 `onCodePathEnd`·`countPathsFromStart/ToEnd`로 조건부·반복·콜백 호출을 판정하는 핵심 알고리즘.
3. [03-exhaustive-deps-의존성-배열-분석.md](03-exhaustive-deps-의존성-배열-분석.md) — `ExhaustiveDeps.ts`가 콜백이 실제로 읽는 반응형 값을 스코프 분석으로 수집하고, `DependencyTreeNode` 트리로 선언된 배열과 비교해 missing/unnecessary/duplicate를 판정하며 fix/suggestion을 생성하는 흐름.

## 전체 디렉토리 구조

```
packages/eslint-plugin-react-hooks/
│
├── package.json            name: "eslint-plugin-react-hooks", version 7.0.0
│                           peerDependencies: eslint ^3 ~ ^10
│
└── src/
    ├── index.ts                  ★ 진입점 — plugin 객체 { rules, configs } 조립  [1장]
    │
    ├── rules/
    │   ├── RulesOfHooks.ts        ★ 손으로 짠 규칙: rules-of-hooks (CFG 기반)     [2장]
    │   └── ExhaustiveDeps.ts      ★ 손으로 짠 규칙: exhaustive-deps (의존성 분석) [3장]
    │
    ├── shared/
    │   ├── ReactCompiler.ts       ★ 컴파일러 LintRule → ESLint 규칙 변환·묶음     [1장]
    │   │                            allRules / recommendedRules / recommendedLatestRules
    │   ├── RunReactCompiler.ts       컴파일러 실제 구동 + LRU 캐시
    │   ├── ReactFeatureFlags.d.ts    실험 플래그 타입 선언 (eprh_*)
    │   └── Utils.ts                  ESLint settings에서 추가 effect hook 읽기
    │
    ├── code-path-analysis/        ESLint CFG 엔진의 fork (Component Syntax 지원)  [2장]
    │   ├── code-path-analyzer.js     AST를 훑으며 세그먼트/경로를 만든다
    │   ├── code-path.js              CodePath: initialSegment·finalSegments 등
    │   ├── code-path-segment.js      CodePathSegment: prev/next·reachable
    │   ├── code-path-state.js        분기·반복·try 상태 추적
    │   ├── fork-context.js           분기 지점의 세그먼트 합류 관리
    │   ├── id-generator.js           세그먼트/경로 ID 발급
    │   ├── assert.js                 내부 불변식 단언
    │   ├── README.md                 fork 출처·변경점 설명
    │   └── LICENSE                   ESLint 원본 라이선스 (fork 고지)
    │
    └── types/                     앰비언트 타입 선언 (.d.ts)
        ├── estree.d.ts               ESTree AST 노드 타입
        ├── global.d.ts               전역 타입 보강
        ├── hermes-eslint.d.ts        hermes-eslint 통합 타입
        └── hermes-parser.d.ts        hermes-parser 타입
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 본문은 `src/`의 TypeScript 소스(빌드 전 원본)를 기준으로 설명하며, 배포 산출물(`cjs/`·`index.js`)은 빌드 결과물이므로 다루지 않는다. `code-path-analysis/`는 ESLint에서 fork한 코드라 OSS 원본과의 차이(Component Syntax 지원)만 2장에서 짚는다.
