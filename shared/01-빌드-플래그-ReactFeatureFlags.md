# 01. 빌드별 동작 분기의 단일 출처 — ReactFeatureFlags

> React 19.3.0 (main 브랜치) 기준

## 무엇을 / 왜

React 한 코드베이스는 여러 모습으로 빌드된다. 오픈소스(OSS) 안정판·실험판, Meta 내부 웹(www), React Native(메타 내부 / OSS), 테스트 렌더러, 프로파일링 빌드까지 — 같은 소스에서 출발하지만 **켜진 기능이 제각각**이다. www에서는 legacy context가 아직 살아 있어야 하고, React Native는 legacy mode를 유지해야 하며, OSS 안정판에서는 그 둘 다 꺼야 한다.

이 "빌드마다 다른 동작"을 한 곳에 모은 단일 출처가 `packages/shared/ReactFeatureFlags.js`다. 안에는 오직 `enable*`/`disable*` 불리언 상수들만 들어 있다. 핵심은 이 파일이 **런타임 설정이 아니라 컴파일타임 상수**라는 점이다. 코드 어디에도 `if (config.flags.enableX)` 같은 동적 조회가 없다. 대신 빌드 시점에:

1. 어떤 빌드냐에 따라 이 파일이 **통째로 다른 fork 파일로 교체(alias)**되고,
2. 교체된 파일의 상수 값이 코드에 인라인된 뒤,
3. 죽은 분기(`if (false) {...}`)가 번들에서 통째로 제거(tree-shaking / dead-code elimination)된다.

그래서 OSS 안정 번들에는 www 전용 코드가 한 줄도 들어가지 않는다. 이 챕터는 그 메커니즘 — **"런타임 if 분기가 아니라 파일 교체 fork"** — 를 끝까지 따라간다.

> scheduler 패키지도 똑같은 방식의 `SchedulerFeatureFlags.js`를 별도로 가진다. 그쪽 플래그(`frameYieldMs` 등)는 [../scheduler/03-최소힙과-fork-구조.md](../scheduler/03-최소힙과-fork-구조.md)에서 다루므로 여기서는 `shared`의 플래그에 집중한다.

## 핵심 모듈 / 파일

`ReactFeatureFlags`는 "정본 1개 + 환경별 교체본 N개" 구조다. 정본은 import 경로(`shared/ReactFeatureFlags`)로만 참조되고, 빌드 설정이 그 경로를 실제 파일로 연결한다.

```
                         코드에서는 항상 이 경로로만 import
                         import {enableX} from 'shared/ReactFeatureFlags'
                                          │
                                          │  빌드 시 (bundleType, entry)로 갈림
            ┌─────────────────────────────┼─────────────────────────────┐
            ▼                             ▼                             ▼
  packages/shared/              packages/shared/forks/        (그 외 OSS 빌드)
  ReactFeatureFlags.js          ReactFeatureFlags.www.js       → 교체 안 함,
  ★ 정본 (OSS 기본)              ReactFeatureFlags.native-fb.js   정본 그대로 사용
   @flow strict                 ReactFeatureFlags.native-oss.js
   순수 export const            ReactFeatureFlags.test-renderer.js
                                ReactFeatureFlags.www-dynamic.js  (테스트용 __VARIANT__)
                                ReactFeatureFlags.readonly.js     (번들 테스트용 freeze)
```

각 파일의 책임:

| 파일 | 어느 빌드 | 성격 |
|------|-----------|------|
| `ReactFeatureFlags.js` | OSS(www/RN 아닌 모든 것) | **정본.** 다른 모든 fork가 맞춰야 하는 기준. |
| `forks/ReactFeatureFlags.www.js` | Meta www | 일부는 정적, 일부는 GK(런타임 토글)에서 동적 주입 |
| `forks/ReactFeatureFlags.native-fb.js` | RN (메타 내부) | 일부는 RN 내부 플래그에서 동적, 나머지 정적 |
| `forks/ReactFeatureFlags.native-oss.js` | RN (오픈소스) | 전부 정적. "canary 정렬 후 삭제 예정" 임시 파일 |
| `forks/ReactFeatureFlags.test-renderer.js` | react-test-renderer | 테스트 렌더러 전용 정적 값 |
| `forks/ReactFeatureFlags.www-dynamic.js` | www **테스트** | 모든 플래그 = `__VARIANT__` (GK 시뮬레이션) |
| `forks/ReactFeatureFlags.readonly.js` | 번들 테스트 | 정본을 `Object.freeze`로 감싼 읽기 전용 사본 |

### 정본의 모양 — 그냥 export const

정본 `packages/shared/ReactFeatureFlags.js`는 함수도 객체도 없이 상수 선언의 나열이다. 세 가지 종류가 섞여 있다.

```js
// 1) 고정된 리터럴 — 빌드 무관하게 항상 같은 값
export const disableLegacyMode: boolean = true;
export const enableViewTransition: boolean = true;

// 2) 컴파일타임 상수에 묶인 값 — 빌드 종류가 값을 정함
export const enableLegacyCache = __EXPERIMENTAL__;
export const enableProfilerTimer = __PROFILE__;

// 3) 다른 플래그에서 파생된 값
export const enableSchedulingProfiler: boolean =
  !enableComponentPerformanceTrack && __PROFILE__;
```

`__EXPERIMENTAL__`·`__PROFILE__`·`__DEV__`는 평범한 변수가 아니라 **빌드가 주입하는 전역 상수**다(뒤에서 설명). 파일 첫 줄의 `@flow strict`도 의미가 있다 — 정본만 strict 모드이고, fork들은 `@flow`다. 정본은 외부 의존이 없는 순수 상수 집합이라 strict가 가능하다.

핵심은 이 값들이 **모듈 평가 시점에 단 한 번 결정되고 다시는 안 바뀐다**는 것이다. 그래서 소비 측에서 `if (disableLegacyMode)`라고 쓰면, 번들러 입장에서 `disableLegacyMode`는 빌드 시점에 이미 `true` 또는 `false`로 확정된 상수다.

## 동작 흐름 — import 한 줄이 번들에서 분기가 되기까지

소비 코드는 빌드 종류를 전혀 모른다. 항상 같은 한 줄을 쓴다. 예를 들어 `packages/react-reconciler/src/ReactFiberReconciler.js`:

```js
import {
  disableLegacyMode,
  ...
} from 'shared/ReactFeatureFlags';
...
if (!disableLegacyMode && container.tag === LegacyRoot) {
```

이 한 줄이 OSS 번들에서는 통째로 사라지고, RN 번들에서는 살아남는다. 그 갈림이 일어나는 3단계를 따라가 보자.

```
 [소비 코드]
 import {disableLegacyMode} from 'shared/ReactFeatureFlags'
 if (!disableLegacyMode && container.tag === LegacyRoot) { ... }
        │
        │  ── 빌드 시작 (rollup) ──
        ▼
 ① 모듈 경로 교체  (use-forks-plugin.js  resolveId 훅)
        │  forks.js 가 (bundleType, entry) 로 fork 파일을 고른다
        │   · OSS 기본        → 교체 없음, 정본 ReactFeatureFlags.js
        │   · FB_WWW_*        → forks/ReactFeatureFlags.www.js
        │   · RN_FB_*         → forks/ReactFeatureFlags.native-fb.js
        │   · native/fabric + RN_OSS_* → forks/ReactFeatureFlags.native-oss.js
        │   · react-test-renderer      → forks/ReactFeatureFlags.test-renderer*.js
        ▼
 ② 상수 인라인  (rollup @rollup/plugin-replace)
        │  __DEV__ / __PROFILE__ / __EXPERIMENTAL__ 를 리터럴로 치환
        │  → disableLegacyMode 는 이미 fork 안에서 true/false 확정
        ▼
 ③ 죽은 코드 제거  (closure / terser DCE)
        │  OSS:  disableLegacyMode=true  → if(!true && ...) → if(false) → 블록 삭제
        │  RN-fb: disableLegacyMode=false → if(!false && ...) → if(...) → 분기 유지
        ▼
 [번들 결과]
   OSS 번들:  LegacyRoot 분기 코드 없음 (트리쉐이킹됨)
   RN 번들:   LegacyRoot 분기 코드 살아 있음
```

런타임에는 어떤 비교도 남지 않는다. "분기"는 빌드 산출물에 **존재하거나 존재하지 않거나** 둘 중 하나다. 이것이 feature flag를 런타임 설정 객체가 아니라 컴파일타임 상수로 둔 이유다 — 안 쓰는 기능의 코드·번들 크기를 0으로 만들기 위해서다.

### 1단계 — 모듈 교체: forks.js + use-forks-plugin.js

교체 규칙은 `scripts/rollup/forks.js`가 선언한다. `'./packages/shared/ReactFeatureFlags.js'` 키에 (bundleType, entry)를 받아 fork 경로를 돌려주는 함수가 달려 있다.

```js
// scripts/rollup/forks.js
'./packages/shared/ReactFeatureFlags.js': (bundleType, entry) => {
  switch (entry) {
    case 'react-native-renderer/fabric':
      switch (bundleType) {
        case RN_FB_DEV: /* ... */
          return './packages/shared/forks/ReactFeatureFlags.native-fb.js';
        case RN_OSS_DEV: /* ... */
          return './packages/shared/forks/ReactFeatureFlags.native-oss.js';
        ...
      }
    case 'react-test-renderer':
      ...
      return './packages/shared/forks/ReactFeatureFlags.test-renderer.js';
    default:
      switch (bundleType) {
        case FB_WWW_DEV: /* ... */
          return './packages/shared/forks/ReactFeatureFlags.www.js';
        case RN_FB_DEV: /* ... */
          return './packages/shared/forks/ReactFeatureFlags.native-fb.js';
      }
  }
  return null;   // ← null = 교체 안 함 = 정본 그대로 (OSS의 길)
},
```

여기서 가장 중요한 줄은 마지막 `return null`이다. OSS 빌드(www도 RN도 아닌 경우)는 어떤 fork도 고르지 않으므로 **정본 `ReactFeatureFlags.js`가 그대로 쓰인다.** 즉 정본은 "OSS fork"를 겸한다. 스타일 가이드가 말하는 "OSS 기본 fork 기준으로 설명한다"가 이 구조에서 나온다.

이 규칙을 실제로 적용하는 것은 `scripts/rollup/plugins/use-forks-plugin.js`의 rollup `resolveId` 훅이다.

```js
// scripts/rollup/plugins/use-forks-plugin.js
resolveId(importee, importer) {
  ...
  if (resolvedImportee && resolvedForks.has(resolvedImportee)) {
    // We found a fork!
    const fork = resolvedForks.get(resolvedImportee);
    if (fork instanceof Error) {
      throw fork;
    }
    return fork;   // ← import 대상 모듈 ID를 fork 파일로 바꿔치기
  }
  return null;
},
```

`resolveId`는 rollup이 "이 import가 가리키는 실제 파일이 뭐냐"를 물을 때 호출하는 훅이다. 누군가 `shared/ReactFeatureFlags`를 import하면, 플러그인이 그 경로를 절대 경로로 풀고 fork 맵에 있는지 본다. 있으면 **정본 대신 fork 파일의 ID를 반환** — rollup은 이후 그 fork만 번들에 포함한다. 이것이 "런타임 분기가 아니라 파일 교체"의 실체다. 같은 `import` 문이 빌드마다 다른 파일로 연결된다.

> 주석이 짚듯, 정본을 import할 수 없는 환경(예: `ReactDOMSharedInternals` 미선언)에서는 fork 값이 문자열이 아니라 `Error` 객체다. 그 모듈이 실제로 쓰이려는 순간에만 throw해서, 잘못된 의존을 빌드 단계에서 잡는다.

### 2단계 — 상수 인라인: __DEV__ / __PROFILE__ / __EXPERIMENTAL__

fork가 정해졌어도 `enableLegacyCache = __EXPERIMENTAL__` 같은 값은 아직 심볼이다. 이걸 리터럴로 바꾸는 것이 `scripts/rollup/build.js`의 `replace` 플러그인이다.

```js
// scripts/rollup/build.js
replace({
  preventAssignment: true,
  values: {
    __DEV__: isProduction ? 'false' : 'true',
    __PROFILE__: isProfiling || !isProduction ? 'true' : 'false',
    'process.env.NODE_ENV': isProduction ? "'production'" : "'development'",
    __EXPERIMENTAL__,
  },
}),
```

이 단계 후 `enableLegacyCache = __EXPERIMENTAL__`는 실험 빌드에서 `enableLegacyCache = true`, 안정 빌드에서 `enableLegacyCache = false`로 굳는다. 그러면 1단계에서 고른 fork의 정적 리터럴들과 합쳐져, 모든 플래그가 빌드별로 확정된 `true`/`false` 상수가 된다.

### 3단계 — 죽은 코드 제거 (DCE)

마지막은 minifier(프로덕션은 Google Closure Compiler) 차례다. `if (false)`, `false && expr`, `!true` 같은 식은 정적으로 결과가 정해지므로 죽은 분기를 통째로 들어낸다. 이 단계가 있어야 비로소 "안 쓰는 기능 = 번들 0바이트"가 완성된다. flag를 const 리터럴로 둔 이유가 여기서 회수된다 — minifier가 상수 폴딩으로 가지를 칠 수 있어야 하기 때문이다.

## 핵심 메커니즘 (파일별로)

### www / native-fb fork — 정적 + 동적 혼합 재export

www와 native-fb는 단순 정적 파일이 아니다. 일부 플래그는 빌드 후에도 **런타임에 토글**되어야 한다(Meta의 GK = gatekeeper, RN의 내부 feature flag). 그래서 이 두 fork는 "동적 모듈에서 일부를 가져와 재export + 나머지는 정적"의 혼합 구조다.

```js
// packages/shared/forks/ReactFeatureFlags.www.js
const dynamicFeatureFlags: DynamicFeatureFlags = require('ReactFeatureFlags');

export const {
  alwaysThrottleRetries,
  disableLegacyContextForFunctionComponents,
  ...
  enableParallelTransitions,
} = dynamicFeatureFlags;        // ← GK가 정하는 동적 값들

// 나머지는 정적 — dead code elimination이 가능하도록
export const enableProfilerTimer = __PROFILE__;
export const enableLegacyCache: boolean = true;
...
```

여기서 `require('ReactFeatureFlags')`는 정본이 아니라 **www 런타임이 제공하는 내부 모듈**이다(타입만 `./ReactFeatureFlags.www-dynamic`로 본다). native-fb는 같은 패턴으로 `ReactNativeInternalFeatureFlags`에서 가져온다.

```js
// packages/shared/forks/ReactFeatureFlags.native-fb.js
import * as dynamicFlagsUntyped from 'ReactNativeInternalFeatureFlags';
const dynamicFlags: DynamicExportsType = dynamicFlagsUntyped as any;

// We destructure each value before re-exporting to avoid a dynamic look-up on
// the exports object every time a flag is read.
export const {
  alwaysThrottleRetries,
  enableEffectEventMutationPhase,
  ...
} = dynamicFlags;

// The rest of the flags are static for better dead code elimination.
export const disableClientCache: boolean = true;
...
```

주석 두 줄이 설계 의도를 그대로 말해 준다. (1) 값을 **구조분해로 한 번만 꺼내** 모듈 상수에 박는다 — 플래그를 읽을 때마다 `exports.foo`를 동적 조회하지 않기 위해서다. (2) 나머지는 정적 리터럴로 둬서 DCE가 작동하게 한다. 즉 "런타임에 바뀌어야 하는 최소한"만 동적이고, 나머지는 OSS와 똑같이 컴파일타임에 굳힌다.

여기서 빌드별 값 차이가 드러난다. 정본은 `disableLegacyMode = true`지만 native-fb는 `disableLegacyMode = false`다 — RN은 아직 legacy mode를 끄지 못한다. 같은 식별자, 다른 파일, 다른 값이다.

### www-dynamic — 테스트에서 GK를 흉내내는 __VARIANT__

www의 동적 플래그는 프로덕션에선 GK가 정하지만, **테스트에서는 양쪽 값을 다 검증**해야 한다. 그 역할이 `ReactFeatureFlags.www-dynamic.js`다.

```js
// packages/shared/forks/ReactFeatureFlags.www-dynamic.js
// Use __VARIANT__ to simulate a GK. The tests will be run twice: once
// with the __VARIANT__ set to `true`, and once set to `false`.

export const alwaysThrottleRetries: boolean = __VARIANT__;
export const disableLegacyContextForFunctionComponents: boolean = __VARIANT__;
export const enableObjectFiber: boolean = __VARIANT__;
...
```

모든 플래그가 `__VARIANT__` 하나로 묶여 있다. `scripts/jest/setupEnvironment.js`가 `global.__VARIANT__ = !!process.env.VARIANT`로 이 값을 세팅하므로, 테스트 러너는 `VARIANT=1`과 비설정 두 번을 돌려 GK가 켜진/꺼진 두 모집단을 모두 커버한다. www 테스트 셋업(`scripts/jest/setupTests.www.js`)이 이 모듈을 실제 www-dynamic 값으로 mock해서 연결한다.

### readonly — 번들 테스트가 기본값을 "읽기만" 하는 창구

```js
// packages/shared/forks/ReactFeatureFlags.readonly.js
// This is only used by bundle tests so they can *read* the default feature flags.
const ReactFeatureFlags = require('../ReactFeatureFlags');
// Forbid writes because this wouldn't work with bundle tests.
module.exports = Object.freeze({...ReactFeatureFlags});
```

소스 테스트는 플래그를 직접 덮어쓰며 동작을 검증할 수 있지만, **이미 빌드된 번들**을 테스트할 때는 플래그가 코드에 인라인돼 있어 덮어써도 소용이 없다. readonly fork는 그 사실을 `Object.freeze`로 못박는다 — 정본을 그대로 복사하되 쓰기를 금지해서, 번들 테스트가 "기본값이 무엇인지" 읽기만 하도록 한다. `scripts/jest/config.build.js`가 `shared/ReactFeatureFlags`를 이 파일로 매핑한다.

### Flow magic — fork가 정본과 같은 export를 갖는지 강제

fork가 정본의 플래그를 하나라도 빠뜨리거나 타입이 어긋나면, 그 플래그를 쓰는 코드가 빌드에서 깨진다. 이를 컴파일타임에 막는 것이 fork 파일 끝의 한 줄이다.

```js
// 여러 fork 파일 공통의 마지막 줄
// Flow magic to verify the exports of this file match the original version.
null as any as ExportsType as FeatureFlagsType as ExportsType;
```

`ExportsType`은 이 fork 자신의 export 타입, `FeatureFlagsType`은 정본의 export 타입이다. `ExportsType → FeatureFlagsType → ExportsType`으로 왕복 캐스팅이 가능하다는 것은 두 타입이 서로 호환된다는 뜻이고, Flow는 어느 한쪽이라도 export가 어긋나면 여기서 에러를 낸다. 런타임에 아무 일도 하지 않는(`null`) 순수 타입 어서션으로, **fork들이 정본과 같은 모양을 유지하도록 강제하는 계약**이다. www-dynamic과 readonly는 정본의 부분집합·CJS 사본이라 이 줄이 없다.

## 설계 포인트 / 확장점

- **단일 출처 + 파일 교체.** 플래그의 "이름·타입·기본값"의 정본은 `ReactFeatureFlags.js` 하나다. 빌드별 차이는 코드 안 `if`가 아니라 **fork 파일 선택**으로 표현된다. 런타임 if 분기와 혼동하면 안 된다 — 번들에는 선택된 한 fork의 값만 인라인되고 나머지는 존재하지 않는다.
- **flag를 const 리터럴로 두는 이유 = tree-shaking.** 동적 설정 객체였다면 minifier가 가지를 칠 수 없다. const 불리언이어야 `if (false)` 폴딩 → DCE가 작동해 안 쓰는 기능이 0바이트가 된다.
- **동적이 꼭 필요한 곳만 동적.** www/native-fb는 GK·내부 플래그로 런타임 토글되는 최소 집합만 구조분해 재export하고, 그것도 모듈 상수에 한 번 박아 매 읽기의 동적 조회를 없앤다. 나머지는 정적으로 두어 DCE를 살린다.
- **테스트는 두 모드를 다 돈다.** `__VARIANT__`(www-dynamic)와 `__EXPERIMENTAL__`/`__DEV__`(setupEnvironment) 조합으로, 플래그 켠 빌드와 끈 빌드를 같은 소스로 검증한다. 새 플래그를 추가할 때 테스트가 양쪽에서 통과하도록 `@gate` pragma를 다는 흐름이 여기에 얹힌다(저장소의 `feature-flags` 스킬 참고).
- **임시 fork의 신호.** `native-oss.js` 상단 주석("canary 정렬 후 이 파일 삭제 예정")처럼, fork 자체가 마이그레이션 부채를 드러내는 곳이기도 하다. 정본 상단의 "Land or remove / Killswitch / Ongoing experiments" 섹션 구분도 같은 맥락 — 플래그마다 수명과 제거 난이도를 분류해 둔다.

### 새 플래그를 추가하려면

1. 정본 `ReactFeatureFlags.js`에 `export const enableX: boolean = false`를 적절한 섹션에 추가한다.
2. **모든 fork**(www·native-fb·native-oss·test-renderer 등)에 같은 export를 추가한다 — 안 그러면 Flow magic 줄이 에러를 낸다.
3. www에서 GK로 토글하려면 www-dynamic에도 `__VARIANT__`로 추가한다.
4. 소비 코드는 `import {enableX} from 'shared/ReactFeatureFlags'` 후 `if (enableX)`로 쓴다 — 동적 조회를 만들지 않는다.

## 정리

`ReactFeatureFlags`는 React가 한 소스에서 여러 빌드를 뽑기 위한 **컴파일타임 분기의 단일 출처**다. 정본 `packages/shared/ReactFeatureFlags.js`는 `enable*`/`disable*` 불리언 상수만 담고, OSS 빌드는 이 정본을 그대로 쓴다. www·native-fb·native-oss·test-renderer 빌드는 `scripts/rollup/forks.js`의 규칙과 `use-forks-plugin.js`의 `resolveId` 훅을 통해 import 경로가 **다른 fork 파일로 통째 교체**된다. `replace` 플러그인이 `__DEV__`/`__PROFILE__`/`__EXPERIMENTAL__`를 리터럴로 굳히고, minifier의 DCE가 `if (false)` 분기를 들어내 안 쓰는 기능을 번들에서 0으로 만든다. www/native-fb는 GK·내부 플래그로 런타임 토글이 필요한 최소 집합만 구조분해 재export하고, www-dynamic의 `__VARIANT__`는 테스트가 켠/끈 두 모드를 모두 검증하게 하며, readonly는 번들 테스트가 기본값을 읽기만 하도록 freeze한다. 모든 fork는 끝줄의 Flow 캐스팅으로 정본과 같은 export 형태를 유지하도록 강제된다. 요점은 하나다 — 이것은 런타임 if 분기가 아니라 **빌드 시 파일 교체 + 상수 인라인 + 죽은 코드 제거**다.
