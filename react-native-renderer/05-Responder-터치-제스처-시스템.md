# 05. Responder 시스템 — RN 고유 터치 제스처 협상

> React 19.3.0 (main 브랜치) 기준 · `packages/react-native-renderer/src/legacy-events/`

## 무엇을 / 왜

웹의 DOM 이벤트에는 "이 제스처는 지금부터 **나만** 받겠다"라고 선언하는 개념이 없다. 클릭·터치는 캡처/버블 경로를 따라 전파되고, 누구나 `stopPropagation`으로 끊을 수 있을 뿐, 하나의 진행 중인 터치를 특정 뷰가 **독점**하도록 보장하는 장치는 없다. 그런데 모바일 UI에는 이게 필수다. 스크롤 뷰 안에 버튼이 있고 그 위에서 손가락을 끌면 — 버튼이 눌린 것인가, 스크롤이 시작된 것인가? 둘 중 **하나**만 이 제스처의 주인이 되어야 한다.

이 문제를 푸는 것이 **Responder 시스템**이다. 핵심 정의는 `ResponderEventPlugin.js`의 주석에 그대로 적혀 있다.

```js
/**
 * Responder System:
 * ----------------
 *
 * - A global, solitary "interaction lock" on a view.
 * ...
 * - To be the responder means, that touches are exclusively important to that
 *   responder view, and no other view.
 */
```

"전역적이고 단 하나뿐인(global, solitary) 상호작용 잠금(interaction lock)" — 화면 전체에서 **오직 한 뷰**만이 responder가 될 수 있고, responder가 되면 그 터치는 그 뷰에게만 의미가 있다. 이 챕터는 (1) 그 단 하나의 responder를 뽑는 **협상(negotiation)** 과정, (2) 터치 시작·이동·종료의 **분류와 이력 추적**, (3) responder가 정해졌을 때 네이티브에 그 사실을 통지하는 **GlobalResponderHandler**의 경위를 다룬다.

> 이 시스템은 `legacy-events/` 디렉토리에 산다. 이름대로 React Native가 웹의 옛 합성 이벤트(SyntheticEvent) 인프라를 포크해 들고 온 코드이며, 웹의 react-dom에는 존재하지 않는 RN 고유 메커니즘이다. 이벤트가 네이티브에서 이 플러그인까지 도달하는 상위 경로(event plugin 등록·디스패치)는 다른 챕터에서 다루고, 여기서는 responder 협상 자체에 집중한다.

## 핵심 모듈 / 상태

Responder 시스템은 다섯 개의 작은 파일과, 단 두 개의 모듈 전역 변수로 돌아간다.

```
┌──────────────────────────────────────────────────────────────────────┐
│ ResponderEventPlugin.js          협상의 두뇌 (이 챕터의 중심)          │
│   ├ responderInst        ★ 현재 responder Fiber (전역 잠금, 단 하나)  │
│   ├ trackedTouchCount    ★ 화면 위 활성 터치 수                       │
│   ├ extractEvents()        이벤트 진입점 — 분류 + 협상 + 증분 이벤트   │
│   ├ setResponderAndExtractTransfer()  후보 선출 + 소유권 핸드오프      │
│   ├ canTriggerTransfer()   협상을 시도할 이벤트인가?                   │
│   ├ noResponderTouches()   놓아줄 때가 됐는가? (release 판정)          │
│   └ GlobalResponderHandler  네이티브 통지 훅 (주입 슬롯, 기본 null)    │
│                                                                        │
│ ResponderTopLevelEventTypes.js   터치 이벤트 상수 + 분류 술어          │
│   isStartish / isMoveish / isEndish, TOP_TOUCH_* , TOP_SCROLL ...      │
│                                                                        │
│ ResponderTouchHistoryStore.js    손가락별 위치·시각 이력 (touchBank)   │
│   recordTouchTrack() → recordTouchStart/Move/End                       │
│                                                                        │
│ ResponderSyntheticEvent.js       합성 이벤트 + touchHistory 필드       │
│                                                                        │
│ ReactFabricGlobalResponderHandler.js   GlobalResponderHandler 구현체   │
│   onChange() → nativeFabricUIManager.setIsJSResponder()               │
└──────────────────────────────────────────────────────────────────────┘
```

이 다섯 중에서 **상태를 들고 있는 것은 `ResponderEventPlugin.js`와 `ResponderTouchHistoryStore.js` 둘뿐**이다. `responderInst`(현재 주인)와 `trackedTouchCount`(터치 수)가 협상의 전부이고, 나머지는 이벤트 타입을 분류하거나(TopLevelEventTypes), 손가락의 궤적을 기록하거나(TouchHistoryStore), 결과를 네이티브에 알리는(GlobalResponderHandler) 보조다.

### "set"과 "responder" 이벤트의 두 부류

협상을 이해하려면 `eventTypes`에 정의된 두 부류의 이벤트를 구분해야 한다.

```js
startShouldSetResponder: {
  phasedRegistrationNames: {
    bubbled: 'onStartShouldSetResponder',
    captured: 'onStartShouldSetResponderCapture',
  },
  dependencies: startDependencies,
},
...
responderGrant: {
  registrationName: 'onResponderGrant',
  dependencies: [],
},
```

- **`...ShouldSetResponder` (질문형)** — `phasedRegistrationNames`(captured/bubbled)를 갖는다. 즉 캡처·버블 **두 단계로 트리 경로를 타고 전파**되며, 각 뷰에게 "네가 responder가 되고 싶나?"를 묻는다. `onStartShouldSetResponder` / `onMoveShouldSetResponder`가 대표다.
- **`responder...` (통보형)** — `registrationName` 하나만 갖는다. 전파 없이 **특정 뷰에게 직접(direct) 디스패치**된다. `onResponderGrant`(넌 주인이 됐다) / `onResponderRelease`(주인 자리를 놓았다) / `onResponderTerminate`(강제로 빼앗겼다) 등이 여기 속한다.

협상이란 결국 **질문형으로 후보를 찾아 → 통보형으로 결과를 알리는** 과정이다.

## 동작 흐름 ① — 단 하나의 responder를 뽑는 협상

가장 중요한 시나리오다. 터치가 시작되어(`topTouchStart`) 어떤 뷰가 responder가 되려 할 때, 그리고 **이미 다른 responder가 있을 때** 무슨 일이 벌어지는가. 모든 진입은 `extractEvents`이고, 협상의 본체는 `setResponderAndExtractTransfer`다.

```
 native touch 이벤트 (topTouchStart / topTouchMove / topScroll ...)
        │
        ▼
 ResponderEventPlugin.extractEvents(topLevelType, targetInst, nativeEvent, ...)
        │  ① trackedTouchCount 갱신 (start면 +1, end면 -1)
        │  ② ResponderTouchHistoryStore.recordTouchTrack()  ← 흐름② 참조
        │  ③ canTriggerTransfer()?  (start/move/scroll/selection만 true)
        │        └─ false → 협상 건너뜀 (extracted = null)
        ▼  true
 setResponderAndExtractTransfer(...)
        │
        │  bubbleShouldSetFrom =
        │     responderInst 없음 → targetInst (터치된 그 뷰)
        │     responderInst 있음 → LCA(responderInst, targetInst)  ← 더 "위"에서만 협상
        │
        ▼
 onStartShouldSetResponder 를 캡처/버블로 전파
 executeDispatchesInOrderStopAtTrue()  ← 처음 true 반환한 뷰가 wantsResponderInst
        │
        ├─ 아무도 true 아님 / 이미 현재 responder임 → return null (변화 없음)
        │
        ▼  wantsResponderInst 결정됨
 onResponderGrant 를 후보에게 direct 디스패치
        │  반환값 === true 이면 blockHostResponder = true (네이티브 차단 요청)
        │
        ├──────────────── 현재 responder 가 없다 ────────────────┐
        │                                                        │
        │  현재 responder 가 있다                                 │
        ▼                                                        │
 onResponderTerminationRequest 를 기존 responder 에게 direct 디스패치  │
        │  shouldSwitch = 핸들러 없음(hasDispatches false) || 반환값 truthy │
        │                                                        │
        ├─ shouldSwitch = true ─────────┐         ├─ false ──┐   │
        ▼                               │         ▼          │   │
 onResponderTerminate (기존에게)         │  onResponderReject  │   │
 grant + terminate 둘 다 추출            │  (후보에게 거절 통보)│   │
 changeResponder(후보, blockHost)        │  responderInst 유지 │   │
        │                               │         │          │   │
        └───────────────┬───────────────┘         └────┬─────┘   │
                        │                               │         │
                        ▼                               ▼         ▼
                 새 responderInst                  변화 없음   grant 추출
                                                              changeResponder
                                                              (후보, blockHost)
```

핵심은 **이미 주인이 있을 때의 "공손한 빼앗기"**다. 새 후보가 나타나도 곧장 빼앗지 않는다. 먼저 기존 responder에게 `onResponderTerminationRequest`로 "자리를 내줄 수 있겠나?"를 묻고, 기존 responder가 동의해야(`shouldSwitch`) 비로소 `onResponderTerminate`를 받고 물러난다. 거부하면 후보는 `onResponderReject`를 받고 협상은 실패한다. 단, **핸들러를 아예 등록하지 않은 경우(`!hasDispatches`)는 동의로 간주**한다 — 명시적으로 버티지 않는 한 양보가 기본이다.

또 하나의 규칙은 **잠금은 "위로만" 이동한다**는 점이다. responder가 이미 있으면 협상 시작점이 `targetInst`가 아니라 `getLowestCommonAncestor(responderInst, targetInst)` — 즉 둘의 최소 공통 조상이다. 주석의 표현으로 "increasingly higher views(점점 더 상위의 뷰)"로만 잠금을 넘긴다. 자식이 부모에게서 제스처를 가로채는 일은 막는 것이다.

## 동작 흐름 ② — 터치 분류와 증분 이벤트, 그리고 release/terminate

협상으로 주인이 정해진 뒤, `extractEvents`는 같은 호출 안에서 **추가 작업**을 한다. 모든 터치 start/move/end를 현재 responder에게 직접 전달하고, 마지막엔 놓아줄지(release) 빼앗을지(terminate)를 판정한다.

```
 extractEvents 후반부 (협상 결과 extracted 위에 덧붙임)
        │
        │  responderInst 가 존재할 때만:
        ▼
 incrementalTouch 결정 (isStartish/isMoveish/isEndish 로 분류)
        │   start → onResponderStart
        │   move  → onResponderMove     ← 현재 responder 에게 direct 디스패치
        │   end   → onResponderEnd
        │  (손가락이 추가로 닿거나 움직일 때마다 매번 발생)
        ▼
 finalTouch 판정
        │
        ├─ topTouchCancel?            → onResponderTerminate  (강제 종료)
        │
        ├─ isEndish && noResponderTouches(nativeEvent)?
        │     "현재 responder 안에서 시작된 활성 터치가 더는 없다"
        │                            → onResponderRelease    (정상 해제)
        │
        └─ 둘 다 아님 → 아직 잡고 있음 (finalTouch 없음)
        │
        ▼  finalTouch 가 있으면
 changeResponder(null)   ← 잠금 해제, responderInst = null
```

여기서 `onResponderGrant` ~ `onResponderRelease`/`onResponderTerminate`가 제스처 한 판의 **북엔드(bookend)** 역할을 한다. 그 사이에 `onResponderStart`/`Move`/`End`가 손가락 수만큼 반복적으로 끼어든다. 즉 컴포넌트 입장에서 보면 "Grant(시작) → Move 여러 번 → Release(끝)"의 깔끔한 생명주기가 보장된다.

`onResponderRelease`는 "더 잡고 있을 이유가 없을 때" 발생한다. 그 판정이 `noResponderTouches`다 — `nativeEvent.touches`(현재 화면 위 모든 활성 터치)를 훑어, 그중 하나라도 현재 responder의 **자손에서 시작된** 터치가 남아 있으면 아직 놓지 않는다. 멀티터치에서 손가락 하나를 떼도 다른 손가락이 responder 안에 남아 있으면 잠금이 유지되는 이유다.

`onResponderTerminate`는 `topTouchCancel`(OS가 제스처를 취소했거나 네이티브 스크롤이 가로챘을 때)에서 발생하며, release와 달리 협상 없이 즉시 빼앗긴다.

## 핵심 함수

### `extractEvents` — 진입점이자 오케스트레이터

`ResponderEventPlugin.js:697`. 네이티브 터치 이벤트가 도달할 때마다 호출되는 단일 진입점이다. 위 두 흐름을 한 함수 안에서 순서대로 수행한다.

```js
if (isStartish(topLevelType)) {
  trackedTouchCount += 1;
} else if (isEndish(topLevelType)) {
  if (trackedTouchCount >= 0) {
    trackedTouchCount -= 1;
  } else { ...return null; }
}

ResponderTouchHistoryStore.recordTouchTrack(topLevelType, nativeEvent);

let extracted = canTriggerTransfer(topLevelType, targetInst, nativeEvent)
  ? setResponderAndExtractTransfer(...)
  : null;
```

먼저 활성 터치 수(`trackedTouchCount`)를 갱신하고, **무조건** 터치 이력을 기록한 다음(협상 여부와 무관하게 궤적은 항상 추적된다), 협상이 필요한 이벤트일 때만(`canTriggerTransfer`) 후보 선출로 들어간다. 이후 증분 이벤트(`onResponderMove` 등)와 최종 판정(release/terminate)을 `extracted`에 누적해 반환한다. 반환된 이벤트들은 상위 이벤트 시스템이 실제 디스패치한다.

### `setResponderAndExtractTransfer` — 협상의 본체

`ResponderEventPlugin.js:536`. 후보를 뽑고, 기존 responder와 핸드오프를 협상하는 함수다. "질문형 → 통보형"의 전 과정이 여기 있다.

```js
const wantsResponderInst = executeDispatchesInOrderStopAtTrue(shouldSetEvent);
...
if (!wantsResponderInst || wantsResponderInst === responderInst) {
  return null;
}
...
const blockHostResponder = executeDirectDispatch(grantEvent) === true;
if (responderInst) {
  // onResponderTerminationRequest 로 기존에게 양보 의사를 묻는다
  const shouldSwitch =
    !hasDispatches(terminationRequestEvent) ||
    executeDirectDispatch(terminationRequestEvent);
  if (shouldSwitch) {
    ... changeResponder(wantsResponderInst, blockHostResponder);
  } else {
    ... // onResponderReject
  }
} else {
  ... changeResponder(wantsResponderInst, blockHostResponder);
}
```

`executeDispatchesInOrderStopAtTrue`는 캡처/버블 경로를 따라 디스패치하다가 **처음 `true`를 반환한 핸들러의 Fiber를 반환**한다(`EventPluginUtils.js:131`). 그게 새 주인 후보다. `onResponderGrant` 핸들러가 `true`를 반환하면 `blockHostResponder`가 켜지는데, 이 한 비트가 흐름③에서 네이티브로 전달된다.

### `canTriggerTransfer` — 협상할 이벤트 거르기

`ResponderEventPlugin.js:645`. 모든 이벤트가 협상을 유발하지는 않는다. start/move는 당연하고, scroll(`responderIgnoreScroll`이 아닐 때)과 selectionChange(화면에 터치가 있을 때)도 후보 선출을 트리거할 수 있다. 텍스트 입력이 선택 변경 시 responder를 주장해야 하는 경우 등을 위한 장치다.

### `noResponderTouches` — 놓아줄 때 판정

`ResponderEventPlugin.js:665`. `isAncestor(responderInst, targetInst)`로 "이 터치가 현재 responder 자손에서 시작됐는가"를 검사해, **하나라도 남아 있으면 `false`**(아직 release하지 않음)를 반환한다. 멀티터치 잠금 유지의 핵심 술어다.

### `ResponderTouchHistoryStore.recordTouchTrack` — 손가락별 궤적 기록

`ResponderTouchHistoryStore.js:198`. 협상과 별개로 **모든** 터치를 `touchBank`에 기록한다. 제스처 핸들러가 속도·이동량을 계산할 수 있도록 손가락별 start/current/previous 위치와 시각을 남긴다.

```js
if (isMoveish(topLevelType)) {
  nativeEvent.changedTouches.forEach(recordTouchMove);
} else if (isStartish(topLevelType)) {
  nativeEvent.changedTouches.forEach(recordTouchStart);
  touchHistory.numberActiveTouches = nativeEvent.touches.length;
  if (touchHistory.numberActiveTouches === 1) {
    touchHistory.indexOfSingleActiveTouch =
      nativeEvent.touches[0].identifier;
  }
}
```

`touchBank`는 `touch.identifier`로 인덱싱되는 배열이다(최대 20개 — `MAX_TOUCH_BANK`, 끝난 ID는 재사용된다). `recordTouchMove`는 현재 위치를 `previous`로 밀어내고 새 위치를 `current`에 넣는데, 이 previous→current 쌍이 속도 계산의 원천이다. 손가락이 하나뿐인 흔한 경우를 위해 `indexOfSingleActiveTouch`를 따로 캐싱해 매번 전체 루프를 도는 비용을 피한다.

이렇게 만들어진 `touchHistory`는 협상·증분 이벤트가 생성될 때마다 합성 이벤트에 실린다(`shouldSetEvent.touchHistory = ResponderTouchHistoryStore.touchHistory`). 합성 이벤트 쪽 슬롯은 `ResponderSyntheticEvent.js`가 단순히 정의해 둔 필드로, 풀링(pooling) 시 함께 정리되도록 인터페이스에 올려둔 것이다(네이티브 이벤트에서 읽지 않고 플러그인이 직접 채운다).

### `ReactFabricGlobalResponderHandler.onChange` — 네이티브로 통지

흐름③에 해당한다. `changeResponder`가 `responderInst`를 바꿀 때마다, 주입된 `GlobalResponderHandler`가 있으면 그 `onChange`를 호출한다.

```js
function changeResponder(nextResponderInst, blockHostResponder) {
  const oldResponderInst = responderInst;
  responderInst = nextResponderInst;
  if (ResponderEventPlugin.GlobalResponderHandler !== null) {
    ResponderEventPlugin.GlobalResponderHandler.onChange(
      oldResponderInst, nextResponderInst, blockHostResponder,
    );
  }
}
```

Fabric 구현체는 이 통지를 받아 네이티브 UI 매니저에 직접 알린다.

```js
// ReactFabricGlobalResponderHandler.js
onChange: function (from, to, blockNativeResponder) {
  if (from && from.stateNode) {            // 이전 responder 해제
    nativeFabricUIManager.setIsJSResponder(
      from.stateNode.node, false, blockNativeResponder || false);
  }
  if (to && to.stateNode) {                // 새 responder 설정
    nativeFabricUIManager.setIsJSResponder(
      to.stateNode.node, true, blockNativeResponder || false);
  }
},
```

`setIsJSResponder(node, isResponder, blockNativeResponder)`가 JS 쪽 협상 결과를 네이티브로 내려보낸다. 두 번째 인자는 이 노드가 JS responder인지 여부, 세 번째 `blockNativeResponder`가 앞서 흐름①에서 모은 그 비트다. 이게 `true`면 네이티브에게 **"이 제스처는 JS가 가져갔으니 네이티브 컴포넌트(예: 플랫폼 스크롤 뷰)는 손대지 마라"**고 차단을 지시한다. JS의 단일 잠금과 네이티브의 제스처 처리가 충돌하지 않도록 경계를 긋는 지점이다.

## 설계 포인트 / 확장점

- **fork이자 RN 전용.** 이 디렉토리(`legacy-events/`) 전체가 웹 react-dom에는 없는, RN이 옛 합성 이벤트 인프라를 들고 와 유지하는 코드다. 웹은 responder 개념 자체가 없다. 그래서 `ResponderEventPlugin`을 다룰 때 "런타임 if 분기"가 아니라 "플랫폼별 파일 교체"라는 점을 기억해야 한다.
- **GlobalResponderHandler는 주입 슬롯.** 플러그인은 `GlobalResponderHandler: null`로 시작하고, 통지처를 모른다. Fabric 빌드는 `ReactFabricInjection.js`에서 `ResponderEventPlugin.injection.injectGlobalResponderHandler(ReactFabricGlobalResponderHandler)`로 구현체를 꽂는다. 협상 로직(플랫폼 무관)과 네이티브 통지(플랫폼 종속)를 깔끔히 분리한 의존성 주입 패턴이다.
- **단일 잠금 + 단조적 이동.** `responderInst`라는 단 하나의 전역이 시스템 불변식을 표현한다. 동시에 둘이 될 수 없고, 잠금은 LCA를 통해 상위로만 이동한다. 이 두 규칙이 "누가 제스처의 주인인가"의 모호성을 제거한다.
- **양보가 기본, 버티기가 예외.** `onResponderTerminationRequest` 핸들러를 등록하지 않으면 `!hasDispatches`가 `true`라 자동으로 자리를 내준다. 적극적으로 잡고 싶은 컴포넌트만 핸들러를 달아 `false`를 반환한다.
- **이벤트 풀링.** 모든 합성 이벤트는 `ResponderSyntheticEvent.getPooled(...)`로 만들고 `.release(...)`로 되돌린다. 협상 중 만드는 질문형 이벤트(`shouldSetEvent` 등)는 즉시 release하고, 추출되어 디스패치될 이벤트만 살려 둔다 — GC 압박을 줄이는 오래된 최적화다.

## 정리

Responder 시스템은 웹에 없는 RN 고유의 "단일 상호작용 잠금"이다. 네이티브 터치가 `ResponderEventPlugin.extractEvents`에 도달하면, 플러그인은 (1) 활성 터치 수를 갱신하고 `ResponderTouchHistoryStore`에 궤적을 기록한 뒤, (2) `canTriggerTransfer`가 허락하면 `setResponderAndExtractTransfer`로 `onStartShouldSetResponder`/`onMoveShouldSetResponder`를 캡처/버블 전파해 첫 `true` 응답자를 후보로 뽑는다. (3) 기존 responder가 있으면 `onResponderTerminationRequest`로 양보를 협상하고, 동의 시 `onResponderTerminate`→`onResponderGrant`, 거부 시 `onResponderReject`를 낸다. (4) 주인이 정해지면 모든 후속 터치를 `onResponderStart/Move/End`로 직접 전달하고, `noResponderTouches`가 참이 되면 `onResponderRelease`로, 취소면 `onResponderTerminate`로 잠금을 푼다. 잠금이 바뀔 때마다 `changeResponder`가 `GlobalResponderHandler.onChange`를 호출하고, Fabric 구현체는 `nativeFabricUIManager.setIsJSResponder`로 결과와 `blockNativeResponder` 비트를 네이티브에 통지해 JS와 네이티브 제스처 처리의 경계를 긋는다.
