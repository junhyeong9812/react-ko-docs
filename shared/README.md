# shared — React 전 패키지의 공유 토대

> React 19.3.0 (main 브랜치) 기준 · 내부 패키지 `shared@0.0.0` (`private: true`, npm 미배포)

## 한 줄 정의

`shared`는 **React를 이루는 십수 개 패키지가 똑같이 합의해야 하는 것들** — 빌드별 기능 플래그, 노드 종류를 가르는 심볼, 패키지 경계를 잇는 공유 슬롯, 공통 Flow 타입 어휘, 에러·경고 진단 인프라 — 을 한곳에 모아 둔 내부 토대 패키지다. 실행되는 "기능"은 거의 없고, **모두가 import 하는 공통 어휘와 규약**이 본체다.

`package.json`이 이 패키지의 성격을 그대로 드러낸다.

```json
{
  "private": true,
  "name": "shared",
  "version": "0.0.0"
}
```

`private: true`에 버전이 `0.0.0`이다. 즉 npm에 배포되는 패키지가 아니라, 빌드 시점에 다른 패키지들 안으로 인라인되는 **소스 레벨 공유 모듈**이다. 코드에서는 항상 `import {...} from 'shared/...'` 경로로 참조되고, 빌드 설정이 그 경로를 실제 파일로 연결한다.

## 이 모듈이 푸는 문제

React는 한 덩어리처럼 보이지만 실제로는 `react`(코어)·`react-reconciler`(재조정 엔진)·`react-dom`·`react-native-renderer`(렌더러)·`react-server`/`react-client`(Flight) 등 여러 npm 패키지가 런타임에 합쳐진 결과다. 이 패키지들이 협력하려면 **서로 어긋나면 안 되는 합의 사항**들이 있다. `shared`는 그 합의를 다섯 갈래로 모은다.

- **빌드마다 다른 동작을 한 곳에서** — OSS 안정/실험판, Meta www, React Native, 테스트 렌더러는 같은 소스에서 출발하지만 켜진 기능이 다르다. `ReactFeatureFlags.js`가 그 분기의 단일 출처다. 런타임 `if`가 아니라 **빌드 시 파일 통째 교체(fork)**로 죽은 분기를 번들에서 제거한다(1장).
- **"이 객체가 무엇인가"를 한 번의 비교로** — 트리를 도는 코드는 끊임없이 "이건 Element인가, Fragment인가, memo 래퍼인가"를 묻는다. `ReactSymbols.js`의 `$$typeof` 심볼 규약이 이를 `===` 한 번으로 가른다(2장).
- **순환 의존 없이 패키지 경계를 넘기** — `react`의 `useState`는 껍데기뿐이고 실제 구현은 reconciler에 있다. 둘을 직접 import로 묶으면 순환이 된다. `ReactSharedInternals.js`의 **가변 슬롯**에 렌더러가 자기 구현을 꽂는 방식으로 이를 푼다(3장).
- **같은 타입 사전, 같은 기본 연산** — 모든 패키지가 `ReactContext`·`Thenable` 같은 타입을 **똑같은 Flow 타입**으로 이해해야 하고, `Object.assign`·`Object.is` 같은 내장은 한 겹 래퍼로 감싸 환경 차이를 흡수한다(4장).
- **빌드별로 완전히 다른 진단** — dev의 친절한 경고와 prod의 압축된 `Minified React error #418`은 같은 코드에서 나오지만 거치는 인프라가 다르다. 그 압축·컴포넌트 스택 재구성·전역 에러 보고를 `shared`가 담당한다(5장).

즉 `shared`는 **"모두가 동의해야 하는 것"의 단일 출처**다. 여기서 합의가 깨지면 패키지 경계 전체가 무너진다.

## 의존 관계

```
   ┌───────────────────────────────────────────────────────────────────┐
사용처 │  거의 모든 React 패키지가 이 모듈을 import 한다                │
   │   react · react-reconciler · react-dom(-bindings) ·                │
   │   react-native-renderer · react-server · react-client · ...        │
   └───────────────────────────────┬───────────────────────────────────┘
                                    │  import {...} from 'shared/...'
                                    │  (빌드 설정이 경로 → 실제 파일 연결)
                         ┌──────────▼──────────┐
                         │       shared         │
                         │   (이 패키지)         │
                         └──────────┬──────────┘
                                    │ 의존 (런타임 npm 의존성 없음)
        ┌───────────────────────────┼───────────────────────────────┐
        ▼                           ▼                               ▼
  react 패키지의 슬롯           빌드 시 주입                    호스트 환경
  ReactSharedInternals         __DEV__ / bundleType /         performance.now()
  (3장 — 다리의 반대편)         fork alias (1장)               Error.captureStackTrace
                                                              (5장 — 스택 추적)
```

- **이 모듈에 의존하는 모듈**: 사실상 React 모노레포의 거의 모든 패키지다. `shared`는 의존 그래프의 가장 아래에 있다.
- **`shared`가 의존하는 것**: 런타임 npm 의존성이 0이다. 대신 ① `react` 패키지가 소유한 내부 슬롯(`ReactSharedInternals`)을 **재노출**하고(3장 — 다리의 한쪽 끝은 `react`에 있다), ② 빌드 시 주입되는 `__DEV__`·`bundleType`·fork alias에 의존하며, ③ 진단 인프라는 호스트의 `performance.now()`·V8의 `Error.captureStackTrace` 같은 환경 API를 사용한다.
- **fork 구조**: `forks/` 아래에 `ReactFeatureFlags.*.js`(빌드별 플래그 교체본)와 `DefaultPrepareStackTrace.*.js`(DOM 환경별 스택 추적)가 있다. 본문은 **OSS 기본 fork**를 기준으로 설명하고, 각 챕터에서 어느 빌드가 어느 fork를 쓰는지 짚는다.

## 하위 챕터

`shared`는 작은 파일 여러 개의 집합이라, 주제별로 5개 챕터로 나눈다. 추천 읽는 순서는 번호 순이다.

1. [01-빌드-플래그-ReactFeatureFlags.md](01-빌드-플래그-ReactFeatureFlags.md) — `ReactFeatureFlags.js`가 빌드별 동작 분기의 단일 출처가 되는 메커니즘. "런타임 `if`가 아니라 **파일 통째 교체(fork alias) + 상수 인라인 + 죽은 분기 제거**"를 OSS·www·native fork를 따라가며 설명한다.
2. [02-Element-타입-태그와-컴포넌트-식별-ReactSymbols.md](02-Element-타입-태그와-컴포넌트-식별-ReactSymbols.md) — `ReactSymbols.js`의 `$$typeof` 심볼 레지스트리와 왜 `Symbol.for(...)`여야 하는지(번들 경계·iframe·직렬화 안전성), `getIteratorFn`, 그리고 `type`을 사람이 읽는 이름으로 푸는 `getComponentNameFromType`.
3. [03-공유-슬롯-react와-reconciler를-잇는-다리-ReactSharedInternals.md](03-공유-슬롯-react와-reconciler를-잇는-다리-ReactSharedInternals.md) — 디스패처(`H`)·캐시(`A`)·트랜지션(`T`) 슬롯이 패키지 경계를 넘는 방식. `ReactSharedInternals`·`ReactDOMSharedInternals`·`ReactInstanceMap`·`ReactVersion`(버전 일치 강제)·`ReactDOMFragmentRefShared`.
4. [04-공유-타입-어휘와-공통-유틸-ReactTypes.md](04-공유-타입-어휘와-공통-유틸-ReactTypes.md) — 전 패키지가 import 하는 단일 Flow 타입 사전 `ReactTypes.js`(`ReactNode`·`ReactContext`·`Thenable`·`Usable` 등)와, 내장 전역을 한 겹 감싼 `assign.js`·`isArray.js`·`objectIs.js`·`hasOwnProperty.js`·`shallowEqual.js` 같은 순수 유틸이 왜 필요한가.
5. [05-에러-경고와-스택-추적-개발도구.md](05-에러-경고와-스택-추적-개발도구.md) — 빌드별 진단 인프라. prod 에러 압축(`formatProdErrorMessage`), dev 컴포넌트/오너 스택 재구성(`ReactComponentStackFrame`·`ReactOwnerStackFrames`·`DefaultPrepareStackTrace`), 재실행 부작용 차단(`ConsolePatchingDev`), 전역 에러 재보고(`reportGlobalError`), 직렬화 진단(`ReactSerializationErrors`).

## 전체 디렉토리 구조

`shared`에는 진입점 `index.js`가 없다. 각 파일이 `shared/<파일명>` 경로로 직접 import 된다. 아래는 주제(챕터)별로 묶은 실제 구조다.

```
packages/shared/
│
├─ [1장 · 빌드 플래그]
│   ReactFeatureFlags.js              ★ OSS 기본 플래그 (enable*/disable* 상수)
│   forks/
│     ReactFeatureFlags.www.js              Meta www 빌드
│     ReactFeatureFlags.www-dynamic.js      www 테스트용 __VARIANT__ 토글
│     ReactFeatureFlags.native-fb.js        RN (메타 내부)
│     ReactFeatureFlags.native-fb-dynamic.js
│     ReactFeatureFlags.native-oss.js       RN (OSS)
│     ReactFeatureFlags.test-renderer.js / .www.js / .native-fb.js
│     ReactFeatureFlags.eslint-plugin.www.js
│     ReactFeatureFlags.readonly.js
│
├─ [2장 · Element 타입 식별]
│   ReactSymbols.js                   ★ $$typeof / REACT_*_TYPE 심볼 + getIteratorFn
│   ReactElementType.js                  ReactElement의 Flow 타입
│   getComponentNameFromType.js       ★ type → 사람이 읽는 이름
│
├─ [3장 · 공유 슬롯 (패키지 경계 다리)]
│   ReactSharedInternals.js           ★ react 코어 슬롯 재노출 (H/A/T/...)
│   ReactDOMSharedInternals.js           react-dom 호스트 슬롯 재노출
│   ReactInstanceMap.js                  공개 인스턴스 ↔ 내부 fiber 매핑
│   ReactVersion.js                      '19.3.0' — 버전 일치 강제
│   ReactDOMFragmentRefShared.js         DOM/Fabric 공유 로직 조각
│
├─ [4장 · 타입 어휘 + 순수 유틸]
│   ReactTypes.js                     ★ 전 패키지 공유 Flow 타입 사전 (런타임 0줄)
│   assign.js                            Object.assign 래퍼
│   isArray.js                           Array.isArray 래퍼
│   objectIs.js                          Object.is (폴리필 포함)
│   getPrototypeOf.js / hasOwnProperty.js / noop.js
│   shallowEqual.js                      얕은 비교
│
├─ [5장 · 에러·경고·스택 추적]
│   formatProdErrorMessage.js         ★ 긴 메시지 → "#code + URL"
│   CheckStringCoercion.js               '' + value 강제변환 진단
│   reportGlobalError.js                 잡은 에러를 전역 uncaught처럼 재보고
│   ConsolePatchingDev.js                재실행 시 콘솔 노이즈 억제
│   ReactComponentStackFrame.js       ★ 컴포넌트 스택 재구성
│   ReactOwnerStackFrames.js / ReactOwnerStackReset.js   오너 스택
│   ReactComponentInfoStack.js
│   DefaultPrepareStackTrace.js / DefaultPrepareStackTraceV8.js
│   forks/
│     DefaultPrepareStackTrace.dom-node.js / .dom-edge.js / .markup.js
│   ReactSerializationErrors.js          Flight 직렬화 에러 진단
│   normalizeConsoleFormat.js
│   ReactPerformanceTrackProperties.js   Performance 트랙 속성
│   ReactIODescription.js / ReactFlightPropertyAccess.js
│   binaryToComparableString.js
│
├─ [기타 · 환경/런타임 보조]
│   ExecutionEnvironment.js              canUseDOM 등 환경 감지
│   enqueueTask.js                       다음 태스크로 작업 넘기기
│
├─ package.json                       name: "shared", private, version 0.0.0
└─ __tests__/                         위 모듈들의 단위 테스트
```

각 ★ 표시가 해당 챕터에서 깊게 다루는 핵심 파일이다. `forks/`의 교체본들은 본문에서 OSS 기본 파일을 기준으로 설명한 뒤 차이점만 짚는다.
