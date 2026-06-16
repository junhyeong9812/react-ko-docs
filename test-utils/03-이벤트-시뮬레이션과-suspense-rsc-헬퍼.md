# 03. 이벤트 시뮬레이션과 Suspense/RSC 헬퍼

## 무엇을 / 왜

앞 챕터들이 `act`·콘솔 mock 등 "렌더링과 경고를 통제하는" 테스트 인프라를 다뤘다면([../test-utils/README.md](./README.md) 참고), 이 챕터는 그보다 한 층 아래, **입력과 비동기 데이터를 흉내 내는** 두 개의 작은 패키지를 본다.

1. `packages/dom-event-testing-library` — "사용자가 손가락으로 눌렀다"는 한 줄의 고수준 제스처를, 브라우저가 실제로 발생시키는 **저수준 DOM 이벤트의 완전한 시퀀스**로 풀어내 dispatch한다. pointer/mouse/touch API의 차이, 에뮬레이트된 마우스 이벤트, 멀티터치까지 재현한다.
2. `packages/react-suspense-test-utils` — Fiber·스케줄러 없이, 순수 함수 호출만으로 **Suspense의 throw-a-promise 프로토콜을 돌려주는** 미니 러너다. RSC(React Server Components)나 캐시 기반 데이터 로딩 코드를 단위 테스트하기 위한 것이다.

둘 다 "실제 React 런타임을 띄우지 않고도, React가 의존하는 환경의 한 조각만 충실하게 모사한다"는 같은 철학을 공유한다. 왜 이런 게 필요한가? 제스처 인식기(gesture recognizer)나 Suspense 캐시는 **브라우저/런타임의 미묘한 동작 규약**에 의존하는데, 그 규약을 매 테스트에서 손으로 재현하면 지루하고 틀리기 쉽다. 두 라이브러리는 그 규약을 한 곳에 모아 둔 것이다.

## 핵심 모듈 / 구조

### dom-event-testing-library

```
packages/dom-event-testing-library/
├─ index.js              공개 API: createEventTarget(고수준 진입점) + 재노출
├─ domEventSequences.js  ★ 제스처 1개 → 저수준 이벤트 N개로 펼침 (핵심 로직)
├─ domEvents.js          개별 native 이벤트 객체 mock 생성 (pointerdown, mouseup …)
├─ touchStore.js         활성 터치 추적 state machine (멀티터치용)
├─ domEnvironment.js     PointerEvent 지원 여부 / platform(mac·windows) 토글
├─ testHelpers.js        describeWithPointerEvent / testWithPointerType (matrix 러너)
└─ constants.js          buttonType / buttonsType 비트마스크 + 기본 크기 상수
```

호출 계층은 위에서 아래로 단방향이다.

```
   테스트 코드
      │  target.pointerdown({ pointerType: 'touch' })
      ▼
 createEventTarget(node)          ← index.js: node를 감싼 고수준 핸들 객체
      │  domEventSequences.pointerdown(node, payload)
      ▼
 domEventSequences.pointerdown    ← "down 제스처"가 만드는 이벤트 시퀀스를 결정
      │  hasPointerEvent()? / pointerType==='touch'? 로 분기
      │  touchStore.addTouch(touch)         (터치면 상태 갱신)
      │  domEvents.pointerover/​touchstart/… (각 native 이벤트 객체 생성)
      ▼
 node.dispatchEvent(event)        ← 실제 DOM(JSDOM)에 차례로 발사
```

`createEventTarget`이 노출하는 메서드는 두 부류다. `click`·`keydown`처럼 **단일 이벤트 한 발**을 쏘는 "Simple events"와, `pointerdown`·`contextmenu`처럼 `domEventSequences`에 위임해 **여러 이벤트를 펼치는** "PointerEvent abstraction"이다.

```js
const createEventTarget = node => ({
  node,
  click(payload) {
    node.dispatchEvent(domEvents.click(payload));   // 단일 발사
  },
  // node dispatches down events
  pointerdown(payload) {
    domEventSequences.pointerdown(node, payload);    // 시퀀스로 위임
  },
  ...
});
```

`click`류는 직접 `domEvents`로 객체를 만들어 한 번 `dispatchEvent`하지만, `pointerdown`류는 `domEventSequences`에 노드와 payload를 넘겨 "그 제스처에 맞는 이벤트 다발"을 대신 쏘게 한다. 이 위임이 라이브러리의 가치 전부다 — 테스트는 "포인터를 눌렀다"만 말하고, 그게 실제로 몇 개의 이벤트인지는 라이브러리가 안다.

### react-suspense-test-utils

```
packages/react-suspense-test-utils/
├─ index.js                       export * from './src/ReactSuspenseTestUtils'
├─ src/ReactSuspenseTestUtils.js  ★ waitForSuspense() 단 하나의 함수
└─ npm/index.js                   배포본 진입점 (cjs 번들 require)
```

이 패키지는 사실상 함수 하나(`waitForSuspense`)다. README가 못 박듯 **실험적·불안정**이며 실제 앱에서 쓰면 안 된다("The API will change wildly between versions").

## 동작 흐름 1 — touch `pointerdown`이 실제로 쏘는 이벤트들

`target.pointerdown({ pointerType: 'touch' })` 한 줄이 환경에 따라 어떻게 펼쳐지는지가 이 라이브러리의 핵심이다. `domEventSequences.pointerdown`은 두 축으로 분기한다: ① `pointerType`이 mouse냐 touch냐, ② `hasPointerEvent()` — 즉 환경에 PointerEvent API가 있느냐.

```
 pointerdown(target, {pointerType:'touch'})
      │
      ├─ pointerType === 'mouse' ───────────────┐
      │     hasPointerEvent? → pointerover,       │  (마우스 경로: 이 흐름의 분기)
      │       pointerenter                        │
      │     mouseover, mouseenter                 │
      │     hasPointerEvent? → pointerdown        │
      │     mousedown                             │
      │     (activeElement!==target)? → focus     │
      │                                           │
      └─ else (touch/pen) ───────────────────────┤
            hasPointerEvent?                      │
              → pointerover, pointerenter,        │  ← PointerEvent 있는 환경
                pointerdown                       │
            touch = createTouch(target, payload)  │
            touchStore.addTouch(touch)            │  ← 멀티터치 상태에 등록
            touchstart(touchEventPayload)         │  ← 항상 발사
            hasPointerEvent? → gotpointercapture  │
                                                  ▼
                              node.dispatchEvent(...) 순차 실행
```

실제 코드는 분기 구조가 그대로 드러난다.

```js
export function pointerdown(target, defaultPayload) {
  const dispatch = arg => target.dispatchEvent(arg);
  const pointerType = getPointerType(defaultPayload);

  const payload = {
    button: buttonType.primary,
    buttons: buttonsType.primary,
    pointerId: defaultPointerId,
    pointerType,
    ...defaultPayload,
  };

  if (pointerType === 'mouse') {
    ...
  } else {
    if (hasPointerEvent()) {
      dispatch(domEvents.pointerover(payload));
      dispatch(domEvents.pointerenter(payload));
      dispatch(domEvents.pointerdown(payload));
    }
    const touch = createTouch(target, payload);
    touchStore.addTouch(touch);
    const touchEventPayload = createTouchEventPayload(target, touch, payload);
    dispatch(domEvents.touchstart(touchEventPayload));
    if (hasPointerEvent()) {
      dispatch(domEvents.gotpointercapture(payload));
    }
  }
}
```

핵심을 짚어 보자.

- **payload 기본값 병합**: `button: primary`, `buttons: primary`, `pointerId: 1` 같은 현실적 기본값을 깔고 그 위에 사용자 payload를 spread한다. 그래서 테스트는 바꾸고 싶은 필드만 적으면 된다.
- **`hasPointerEvent()` 가드**: PointerEvent를 지원하는 환경에서만 `pointerover/enter/down`·`gotpointercapture`를 추가로 쏜다. PointerEvent가 없는 구형 환경에서는 그것들을 건너뛰고 touch 이벤트만 발사한다 — 즉 **같은 제스처라도 환경에 맞는 이벤트 집합**이 나간다.
- **`touchstart`는 항상 발사**: PointerEvent 유무와 무관하게 touch 시퀀스의 본체다. 발사 전 `touchStore.addTouch`로 이 터치를 활성 목록에 등록하는 게 중요하다(아래 흐름 2).

`pointerup`(touch)은 더 화려하다 — `pointerup → lostpointercapture → pointerout → pointerleave`(PointerEvent 환경) 뒤에 `touchend`, 그리고 **브라우저가 터치 해제 후 만들어내는 에뮬레이트 마우스 이벤트** `mouseover → mousemove → mousedown → mouseup → click`까지 줄줄이 쏜다. README가 경고하는 "에뮬레이트 마우스 이벤트로 인한 콜백 이중 호출 버그"를 테스트에서 재현하기 위해서다.

## 동작 흐름 2 — 멀티터치와 touchStore

touch 이벤트는 단발이 아니라 **표면 위 모든 활성 포인터의 스냅샷**(`touches`, `targetTouches`)을 함께 실어야 현실적이다. `touchStore`가 이 상태를 관리하는 작은 state machine이다.

```
 pointerdown(id:1) ─ addTouch ─▶ activeTouches: { target → {1: touch1} }
 pointerdown(id:2) ─ addTouch ─▶ activeTouches: { target → {1:…, 2:…} }
        │
        │  touchstart 발사 시 payload 구성:
        │    changedTouches: [이번 touch]          (방금 바뀐 것)
        │    targetTouches : getTargetTouches(t)   (이 target의 모든 활성 터치)
        │    touches       : getTouches()          (표면 전체의 활성 터치)
        ▼
 pointerup(id:1) ─ removeTouch ─▶ { target → {2:…} }
 ...
 afterEach: resetActivePointers() → touchStore.clear()  (다음 테스트 누수 방지)
```

`createTouchEventPayload`가 발사 직전 이 스냅샷을 읽어 넣는다.

```js
function createTouchEventPayload(target, touch, payload) {
  ...
  return {
    ...
    changedTouches: [touch],
    targetTouches: touchStore.getTargetTouches(target),
    timeStamp,
    touches: touchStore.getTouches(),
  };
}
```

`activeTouches`는 `Map<target, Map<identifier, touch>>`의 2단 구조다. target별로 나눠 두므로 `getTargetTouches`(한 노드의 터치)와 `getTouches`(전체)를 모두 싸게 구한다. `addTouch`는 같은 identifier가 이미 있으면 덮어쓰지 않고 `console.error`로 항의하고(터치 시작 누락 방어), `updateTouch`/`removeTouch`도 "시작 없는 이동/종료"를 에러로 잡는다 — **테스트가 제스처 규약을 어기면 즉시 드러나도록** 한 안전장치다.

테스트가 중간에 실패하면 터치가 해제되지 않은 채 끝날 수 있으므로, `resetActivePointers`(= `touchStore.clear`)를 `afterEach`에서 호출해 다음 테스트로의 상태 누수를 막는다.

## 동작 흐름 3 — waitForSuspense의 throw-promise 루프

Suspense의 데이터 로딩 규약은 "데이터가 아직 없으면 **Promise를 throw**하고, 그 Promise가 resolve되면 같은 코드를 다시 호출한다"는 것이다. `waitForSuspense`는 Fiber 없이 이 retry 루프만 순수하게 돌린다.

```
 waitForSuspense(fn)
      │  cache = new Map()  (이번 실행 동안의 자료 캐시)
      │  testDispatcher = { getCacheForType, cacheSignal, getOwner }
      ▼
 new Promise((resolve, reject) => retry())
      │
      ▼
 retry():
   ReactSharedInternals.A = testDispatcher   ← 비동기 dispatcher 주입
   try:
     result = fn()                           ← 사용자 코드 실행
     resolve(result)                          ─▶ 성공: 데이터가 다 있었다
   catch (thrownValue):
     thrownValue.then 이 함수? ──yes─▶ thrownValue.then(retry, retry)  ↺ 재시도
                              └─no──▶ reject(thrownValue)   (진짜 에러)
   finally:
     ReactSharedInternals.A = prevDispatcher  ← 반드시 원복
```

코드 전체가 짧으므로 핵심만 본다.

```js
export function waitForSuspense<T>(fn: () => T): Promise<T> {
  const cache: Map<Function, mixed> = new Map();
  const testDispatcher: AsyncDispatcher = {
    getCacheForType<R>(resourceType: () => R): R {
      let entry: R | void = cache.get(resourceType) as any;
      if (entry === undefined) {
        entry = resourceType();
        cache.set(resourceType, entry);
      }
      return entry;
    },
    cacheSignal(): null { return null; },
    getOwner(): null { return null; },
  };
  return new Promise((resolve, reject) => {
    function retry() {
      const prevDispatcher = ReactSharedInternals.A;
      ReactSharedInternals.A = testDispatcher;
      try {
        const result = fn();
        resolve(result);
      } catch (thrownValue) {
        if (typeof thrownValue.then === 'function') {
          thrownValue.then(retry, retry);
        } else {
          reject(thrownValue);
        }
      } finally {
        ReactSharedInternals.A = prevDispatcher;
      }
    }
    retry();
  });
}
```

세 가지가 본질이다.

- **`ReactSharedInternals.A` 주입**: `A`는 React가 현재 활성 "비동기 dispatcher"를 담아 두는 슬롯이다(`AsyncDispatcher` 타입 — `packages/react-reconciler/src/ReactInternalTypes.js`). 실제 런타임에서는 reconciler가 채우지만, 여기서는 테스트용 `testDispatcher`를 끼워 넣어 `getCacheForType` 같은 캐시 API가 동작하게 만든다. `finally`에서 **반드시 이전 값으로 원복**해 전역 오염을 막는다.
- **throw가 thenable이면 재시도**: 던져진 값에 `.then`이 있으면 Suspense의 "아직 로딩 중" 신호로 간주하고, 그 Promise가 끝나면(`resolve든 reject든 똑같이 retry`) `fn`을 통째로 다시 호출한다. thenable이 아니면 진짜 에러로 보고 `reject`한다.
- **요청 범위 캐시**: `cache`는 `waitForSuspense` 호출 1회 동안만 사는 `Map`이다. `getCacheForType`은 `resourceType` 함수를 키로 결과를 메모이즈해, 같은 자원을 재시도마다 새로 만들지 않는다. resolve된 다음 회차에서 캐시 히트가 나야 코드가 throw 없이 끝까지 진행돼 `resolve`에 도달한다.

이 함수가 RSC/실험 기능 테스트에 쓰이는 이유는, 서버 컴포넌트 류 코드가 흔히 "캐시에서 읽다가 없으면 promise throw" 패턴을 쓰기 때문이다. 전체 렌더 파이프라인을 띄우지 않고 그 패턴만 검증할 수 있다.

## 핵심 함수 요약

- **`createEventTarget(node)`** (`index.js`) — DOM 노드를 감싸 `click`·`pointerdown`·`tap`·`setBoundingClientRect` 등 고수준 메서드를 붙인 핸들을 반환한다. 단일 이벤트는 직접, 제스처는 `domEventSequences`에 위임.
- **`domEventSequences.pointerdown/​pointerup/​contextmenu/…`** — 하나의 제스처를 `pointerType`×`hasPointerEvent()` 매트릭스에 맞는 native 이벤트 시퀀스로 펼쳐 순서대로 dispatch. 라이브러리의 두뇌.
- **`createPointerEvent`/`createMouseEvent`/`createTouchEvent`** (`domEvents.js`) — `document.createEvent('CustomEvent')` 위에 `Object.defineProperty`로 필드를 박아 native 이벤트를 흉내 낸다. 각 타입이 받는 필드를 **명시적으로 화이트리스트**해, 엉뚱한 속성이 섞이거나 `screenX` 같은 추론 값이 임의 변경되는 것을 막는다.
- **`touchStore.addTouch/​getTouches/​clear`** — 멀티터치 스냅샷을 위한 활성 터치 레지스트리. 규약 위반은 `console.error`로 즉시 노출.
- **`waitForSuspense(fn)`** — Fiber 없이 throw-a-promise retry 루프를 돌려 Suspense형 코드를 단위 테스트.

## 설계 포인트 / 확장점

- **환경 매트릭스 = 일급 개념.** `domEnvironment.setPointerEvent(bool)`은 `global.PointerEvent`와 `setPointerCapture`/`releasePointerCapture` prototype을 통째로 켜고 끈다. `testHelpers.describeWithPointerEvent`/`testWithPointerType`는 이를 이용해 **같은 테스트 본문을 PointerEvent 유/무 × mouse/touch/pen 조합으로 자동 반복**한다(`describe.each`/`test.each`). 제스처 코드의 환경 분기 버그가 한 번에 드러난다.

```js
export function testWithPointerType(message, testFn) {
  const table = hasPointerEvent()
    ? ['mouse', 'touch', 'pen']
    : ['mouse', 'touch'];
  test.each(table)(`${message}: %s`, pointerType => {
    testFn(pointerType);
  });
}
```

PointerEvent가 있으면 pen까지 3종, 없으면 2종만 도는 게 핵심 — 환경이 지원하지 않는 조합은 애초에 돌리지 않는다.

- **platform 토글.** `domEnvironment.platform`은 `jest.spyOn(navigator, 'platform', 'get')`으로 mac/windows를 스푸핑한다. `contextmenu` 시퀀스가 mac에서만 `ctrl+click`에 contextmenu를 내는 등, **플랫폼별 OS 관습**을 테스트하기 위함이다.
- **button/buttons 비트마스크는 별도 상수로.** `constants.js`의 `buttonType`(어떤 버튼이 방금 눌림/떼임, `none=-1`)과 `buttonsType`(현재 눌린 버튼 비트마스크, `none=0`)은 의미가 다르다. mouse/pointer/touch 간 button 의미 차이가 버그의 단골이라 한 곳에 정의해 일관성을 강제한다.
- **`ReactSharedInternals.A` 슬롯에 의존.** `waitForSuspense`는 React 내부 dispatcher 슬롯을 직접 갈아끼운다. 이는 안정 API가 아니며, 그래서 패키지 README가 강하게 "불안정·앱 사용 금지"를 경고한다. fork는 없고 단일 구현이다.
- **JSDOM 위에서 동작.** 두 라이브러리 모두 jest + JSDOM 환경(`global.PointerEvent`, `document.createEvent`, `FocusEvent`)을 전제한다. 실제 React 렌더러가 아니라 **환경 한 조각만** mock한다는 점에서, `act`/콘솔 mock 같은 렌더링 인프라(다른 챕터 참조)와 역할이 구분된다.

## 정리

`dom-event-testing-library`는 "사용자가 눌렀다"는 한 줄을 브라우저가 실제로 발생시키는 저수준 이벤트 시퀀스로 펼치는 도구다. `createEventTarget`이 진입점이고, `domEventSequences`가 `pointerType`(mouse/touch/pen)×`hasPointerEvent()`(환경) 매트릭스에 따라 어떤 native 이벤트를 어떤 순서로 쏠지 결정하며, `domEvents`가 개별 이벤트 객체를, `touchStore`가 멀티터치 스냅샷 상태를 책임진다. `domEnvironment`+`testHelpers`는 이 모든 조합을 자동 반복하게 해 환경 분기 버그를 드러낸다. 한편 `react-suspense-test-utils`의 `waitForSuspense`는 Fiber 없이 throw-a-promise retry 루프와 요청 범위 캐시만 순수하게 돌려, RSC·실험 기능의 Suspense형 데이터 로딩을 단위 테스트하게 해 주는(불안정한) 미니 러너다. 두 패키지의 공통점은 **React 런타임 전체가 아니라 그것이 의존하는 환경의 한 조각만 충실히 모사한다**는 것이다.
