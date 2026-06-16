# react-refresh — Fast Refresh 런타임과 Babel 계측

> React 19.3.0 (main 브랜치) 기준 · 패키지 버전 `react-refresh@0.19.0`

## 한 줄 정의

`react-refresh`는 **실행 중인 앱에서 컴포넌트 코드를 편집·저장했을 때 페이지를 새로 고치지 않고, 가능하면 컴포넌트의 state까지 보존한 채 화면만 갈아끼우는 Fast Refresh(빠른 새로고침) 기능을 번들러에 연결하기 위한 두 조각**이다. 하나는 **빌드 시점에 소스를 계측하는 Babel 플러그인**(`react-refresh/babel`), 다른 하나는 그 계측이 호출하는 **개발 빌드 전용 런타임**(`react-refresh/runtime`)이다.

패키지 자신의 README가 성격을 그대로 요약한다.

```
This package implements the wiring necessary to integrate Fast Refresh into
bundlers. ... This package is primarily aimed at developers of bundler plugins.
```

즉 이 패키지는 최종 사용자가 직접 부르는 API가 아니라, **webpack·Vite·Metro 같은 번들러 플러그인이 Fast Refresh를 구현할 때 쓰는 배선(wiring)**이다.

## 이 모듈이 푸는 문제

"파일을 저장하면 즉시 화면에 반영되되, 입력 폼에 절반쯤 타이핑한 값이나 토글 상태 같은 컴포넌트 state는 살아남는다." 이 경험을 만들려면 두 가지를 알아야 한다.

1. **편집 전후의 같은 컴포넌트를 어떻게 짝짓는가** — 번들러가 모듈을 교체해 다시 평가하면 함수 객체는 완전히 새것이 된다. "이 새 함수가 아까 그 컴포넌트의 새 버전"이라는 안정적 식별자(persistent ID)가 필요하다.
2. **state를 살려도 되는 편집인가, 다시 마운트해야 하는 편집인가** — JSX만 고쳤으면 재렌더로 state를 보존할 수 있지만, `useState`를 하나 더 추가하는 식으로 Hook 구성이 바뀌면 state를 살릴 수 없어 재마운트(remount)해야 한다.

문제는 **이 정보를 런타임이 스스로 알아낼 수 없다**는 것이다. 함수 본문을 실행 전에 들여다보며 "이게 컴포넌트인지", "Hook을 어떤 순서로 부르는지"를 판단해야 하기 때문이다. 그래서 `react-refresh`는 책임을 둘로 쪼갠다.

- **컴파일 타임 (Babel 플러그인)**: 소스 AST를 순회하며 컴포넌트로 추정되는 정의마다 `$RefreshReg$(타입, "고유ID")` 등록 호출과 `$RefreshSig$()`가 만든 Hook 시그니처 호출을 주입한다. "무엇이 컴포넌트이고 어떤 Hook을 부르는가"라는 정적 분석은 전부 여기서 끝낸다.
- **런타임 (개발 빌드 전용)**: 주입된 호출이 실제로 부르는 구현이다. 타입을 안정 ID 기반의 `Family`로 묶고, 시그니처를 비교해 재렌더 vs 재마운트를 판정하며, 모은 변경 집합을 `react-reconciler`의 hot-reloading 헬퍼로 흘려보낸다.

런타임은 철저히 개발 전용이다. 파일 맨 위에서 프로덕션 번들에 섞이면 즉시 던진다.

```js
if (!__DEV__) {
  throw new Error(
    'React Refresh runtime should not be included in the production bundle.',
  );
}
```

## 의존 관계

```
   ┌──────────────────────────────────────────────────────────────────┐
   사용처 │  번들러 Fast Refresh 플러그인 (이 패키지의 소비자)          │
        │   @vitejs/plugin-react · @pmmmwh/react-refresh-webpack-plugin │
        │   · Metro(React Native)                                       │
        └───────────────┬───────────────────────────┬──────────────────┘
            빌드 파이프라인에 끼움                  앱에 주입
                        │                           │
            ┌───────────▼──────────┐    ┌───────────▼──────────────────┐
            │  react-refresh/babel │    │  react-refresh/runtime         │
            │  ReactFreshBabel     │    │  ReactFreshRuntime             │
            │  Plugin.js   [01장]  │    │  (개발 빌드 전용)      [02장]  │
            │                      │    │                                │
            │  $RefreshReg$ /      │───▶│  register / setSignature /     │
            │  $RefreshSig$ 호출   │주입 │  performReactRefresh ...       │
            │  주입                │    └───────────┬────────────────────┘
            └──────────┬───────────┘                │ 변경 집합 흘려보냄
                       │ 의존                        ▼
              ┌────────▼────────┐        ┌───────────────────────────────┐
              │  @babel/core    │        │  react-reconciler              │
              │  (babel.types)  │        │  ReactFiberHotReloading.js     │
              │  peer — 빌드 시  │        │  · Family 타입 정의            │
              └─────────────────┘        │  · scheduleRefresh/scheduleRoot │
                                         │  __REACT_DEVTOOLS_GLOBAL_HOOK__ │
                                         │  를 통해 root 추적              │
                                         └───────────────────────────────┘
```

- **이 패키지에 의존하는 모듈**: React 저장소 내부에는 직접 소비자가 없다. 실제 소비자는 외부 **번들러 플러그인**이다 — Babel 플러그인을 빌드 변환에 끼우고, 런타임을 앱에 주입해 `$RefreshReg$`/`$RefreshSig$` 전역을 런타임 구현에 연결한 뒤, 모듈이 교체될 때마다 `performReactRefresh()`를 부른다.
- **`react-refresh/babel`이 의존하는 것**: Babel이 넘겨주는 `babel.types`(AST 빌더)와 `babel.env()`뿐이다. 런타임 코드를 import하지 않는다 — 주입하는 것은 어디까지나 `$RefreshReg$` 같은 **전역 식별자 이름**이고(옵션으로 변경 가능), 그 이름을 런타임에 잇는 것은 번들러의 몫이다.
- **`react-refresh/runtime`이 의존하는 것**: `react-reconciler`의 `ReactFiberHotReloading.js`가 정의하는 `Family` 타입과, `__REACT_DEVTOOLS_GLOBAL_HOOK__` 전역을 가로채(`injectIntoGlobalHook`) 얻는 reconciler 헬퍼(`scheduleRefresh`·`scheduleRoot`·`setRefreshHandler`)다. React 패키지를 직접 import하지 않고 DevTools 훅 경계를 통해 reconciler와 느슨하게 결합한다.

## 하위 챕터

react-refresh는 컴파일 타임과 런타임이 명확히 갈리는 작은 모듈이라 2개의 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-babel-플러그인-컴파일타임-계측.md](01-babel-플러그인-컴파일타임-계측.md) — `ReactFreshBabelPlugin.js`가 AST를 순회하며 컴포넌트를 식별하는 휴리스틱(대문자 이름·`React.memo`/`forwardRef` 래퍼 등), `$RefreshReg$` 등록 호출과 `$RefreshSig$` Hook 시그니처 호출을 어디에 무엇으로 주입하는가, 방문자 6개와 모듈 상태(`hookCalls`·`registrationsByProgramPath`)가 traversal 사이에 정보를 나르는 구조.
2. [02-런타임-family-시그니처-리프레시.md](02-런타임-family-시그니처-리프레시.md) — `ReactFreshRuntime.js`가 `register`로 type을 안정 ID 기반 `Family`로 묶는 과정, 시그니처를 비교해 재렌더(state 보존) vs 재마운트(state 폐기)를 판정하는 로직, `performReactRefresh`가 모은 변경 집합을 reconciler 헬퍼로 흘려보내는 흐름, `injectIntoGlobalHook`이 DevTools 전역 훅을 가로채 root를 추적하는 경계.

## 전체 디렉토리 구조

```
packages/react-refresh/
│
├── package.json            name: "react-refresh", version 0.19.0
│                           main → runtime.js  (exports: ".", "/runtime", "/babel")
├── babel.js                ★ 진입점 → src/ReactFreshBabelPlugin  (빌드 변환)   [01장]
├── runtime.js              ★ 진입점 → src/ReactFreshRuntime       (앱 런타임)   [02장]
├── README.md               번들러 플러그인 작성자 대상 안내
│
├── npm/                     배포 시 사용되는 얇은 재노출 진입점
│   ├── babel.js
│   └── runtime.js
│
└── src/
    ├── ReactFreshBabelPlugin.js   ★ Babel 플러그인 — 컴포넌트 식별·계측 주입   [01장]
    ├── ReactFreshRuntime.js       ★ 개발 전용 런타임 — Family·시그니처·리프레시 [02장]
    │
    └── __tests__/
        ├── ReactFreshBabelPlugin-test.js         플러그인 출력(주입 결과) 스냅샷
        ├── ReactFresh-test.js                    런타임 동작 통합 테스트
        ├── ReactFreshIntegration-test.js         babel+런타임 end-to-end
        ├── ReactFreshMultipleRenderer-test.internal.js  복수 renderer 추적
        └── __snapshots__/                         플러그인 출력 스냅샷 저장
```

각 ★ 표시가 챕터에서 깊게 다루는 핵심 파일이다. 이 패키지에는 `forks/`·`*.www.js` 같은 환경별 fork가 없다 — 단일 구현이 모든 빌드에서 그대로 쓰이고, 개발/프로덕션 분기는 fork가 아니라 런타임의 `__DEV__` 가드와 플러그인의 `babel.env()` 환경 검사로만 처리한다.
