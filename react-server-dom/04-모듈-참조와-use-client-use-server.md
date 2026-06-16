# 04. 모듈 참조와 use client·use server 계약

## 무엇을 / 왜

React Server Components(RSC)의 핵심 트릭은 **"서버와 클라이언트가 같은 코드를 import 하지만, 실제로 같은 코드가 실행되지는 않는다"**는 점이다. 서버 컴포넌트가 `import { Counter } from './Counter'`를 해도, `Counter`의 진짜 구현은 서버에서 단 한 줄도 돌지 않는다. 서버가 손에 쥐는 것은 **"이 위치의 클라이언트 모듈을 가리키는 참조(reference)"**일 뿐이고, 진짜 실행은 브라우저에서 일어난다.

반대 방향도 있다. 클라이언트가 서버 액션(`'use server'` 함수)을 호출하면, 그 함수 본문은 클라이언트에 없다. 클라이언트가 쥐는 것은 **서버 함수를 가리키는 참조**이고, 호출은 네트워크를 타고 서버로 간다.

이 챕터는 이 두 종류의 참조가 **어떻게 표시되고, 어떻게 와이어를 건너며, 누가 그 표시를 만드는가**를 다룬다. 구체적으로 네 가지 질문에 답한다.

1. 객체/함수를 "참조"로 표시하는 약속은 무엇인가? → `$$typeof`·`$$id`·`$$async`·`$$bound` 네 필드 (`ReactFlightWebpackReferences.js`).
2. 서버에서 클라이언트 모듈을 `.` 으로 파고들면 왜 에러가 나는가? → `Proxy` 트랩 (`createClientModuleProxy`).
3. 참조가 와이어를 건널 때 어떤 모양인가? → `[ID, CHUNKS, NAME, async]` 튜플 (`ReactFlightImportMetadata.js`).
4. 누가 이 표시를 코드에 심는가? → 빌드 타임 `ReactFlightWebpackPlugin`과 런타임 node-register·node-loader.

> 참조를 **만드는 쪽**(서버 직렬화)과 **읽는 쪽**(클라이언트 deserialize)의 와이어 프로토콜 자체는 [Flight 직렬화 챕터](./03-flight-직렬화.md)에서 다룬다. 이 챕터는 "참조 객체 그 자체의 계약"에 집중한다.

## 핵심 모듈 / 타입

참조 계약은 작은 파일 하나(`ReactFlightWebpackReferences.js`)에 응축돼 있고, 그 주변을 빌드 도구와 런타임 가로채기가 둘러싼다.

```
                  react-server-dom-webpack/src/
 ┌──────────────────────────────────────────────────────────────────────┐
 │                                                                        │
 │   ReactFlightWebpackReferences.js   ★ 참조의 본질 계약                  │
 │   ├ registerClientReference()   객체에 $$typeof/$$id/$$async 심기       │
 │   ├ registerServerReference()   함수에 $$typeof/$$id/$$bound 심기       │
 │   ├ createClientModuleProxy()   모듈 전체를 가리키는 Proxy 생성         │
 │   └ proxyHandlers / getReference()  서버에서 접근 차단·위임하는 트랩    │
 │                                                                        │
 │   shared/ReactFlightImportMetadata.js   ★ 와이어 튜플 모양              │
 │   └ [ID=0, CHUNKS=1, NAME=2, async=1?]  +  isAsyncImport()             │
 │                                                                        │
 ├──────────────── 누가 위 표시를 코드에 심는가 ──────────────────────────┤
 │                                                                        │
 │   ReactFlightWebpackPlugin.js     빌드 타임 (webpack)                   │
 │   └ 'use client' 파일 스캔 → client-manifest + ssr-manifest emit        │
 │                                                                        │
 │   ReactFlightWebpackNodeRegister.js   런타임 (require 가로채기, CJS)    │
 │   └ Module._compile 후킹 → 'use client'면 Proxy로 교체                  │
 │                                                                        │
 │   ReactFlightWebpackNodeLoader.js     런타임 (ESM loader 훅)           │
 │   └ load/transformSource 후킹 → register* 호출 코드를 소스에 주입       │
 │                                                                        │
 └──────────────────────────────────────────────────────────────────────┘
            │ 만들어진 참조·매니페스트를 소비하는 쪽
            ▼
   server/ReactFlightServerConfigWebpackBundler.js   (resolveClientReferenceMetadata → 튜플)
   client/ReactFlightClientConfigBundlerWebpack.js   (튜플 → 실제 모듈 require)
```

### 두 참조 타입의 형태

`ReactFlightWebpackReferences.js` 맨 위에 두 참조 타입의 골격이 그대로 적혀 있다.

```js
export type ServerReference<T: Function> = T & {
  $$typeof: symbol,
  $$id: string,
  $$bound: null | Array<ReactClientValue>,
  $$location?: Error,
};

// eslint-disable-next-line no-unused-vars
export type ClientReference<T> = {
  $$typeof: symbol,
  $$id: string,
  $$async: boolean,
};
```

두 타입의 공통점과 차이가 계약의 전부다.

- **`$$typeof`** — 이 객체가 어떤 참조인지 알려주는 브랜드(brand). `Symbol.for('react.client.reference')` 또는 `Symbol.for('react.server.reference')`. `Symbol.for`(전역 심볼 레지스트리)를 쓰므로 번들 경계·realm이 달라도 같은 심볼로 식별된다.
- **`$$id`** — 모듈을 식별하는 문자열. 보통 `파일URL#exportName` 형태(`createClientModuleProxy`는 export 이름 없이 모듈 전체).
- **`$$async`** (client 전용) — 이 모듈이 async ESM 모듈(최상위 await 등)인지. 클라이언트에서 Promise로 언래핑해야 하는지를 가른다.
- **`$$bound`** (server 전용) — 서버 액션에 `.bind()`로 미리 채워진 인자 배열. 클라이언트→서버 호출 시 이 인자들이 함께 직렬화된다.
- **`$$location`** (server, `__DEV__`) — 액션이 정의된 위치를 가리키는 `Error` 스택. 개발 모드 디버깅용.

브랜드 심볼과 판별 함수는 바로 아래에 있다.

```js
const CLIENT_REFERENCE_TAG = Symbol.for('react.client.reference');
const SERVER_REFERENCE_TAG = Symbol.for('react.server.reference');

export function isClientReference(reference: Object): boolean {
  return reference.$$typeof === CLIENT_REFERENCE_TAG;
}
```

Flight 서버는 값을 직렬화하다가 `isClientReference`/`isServerReference`가 참이면, 그 값을 통째로 직렬화하는 대신 **참조로** 인코딩한다. 즉 이 두 함수가 "직렬화할 것인가, 참조로 넘길 것인가"의 분기점이다.

## 동작 흐름

세 개의 독립적인 흐름이 맞물린다. (1) 빌드 타임에 매니페스트를 만드는 흐름, (2) 서버 렌더 중 클라이언트 참조가 와이어 튜플로 변하는 흐름, (3) 서버에서 클라이언트 모듈을 잘못 건드렸을 때 차단되는 흐름.

### 흐름 A — 빌드 타임: 'use client' 스캔 → 매니페스트 emit

```
 webpack 빌드 시작
   │
   │  compiler.hooks.beforeCompile
   ▼
 resolveAllClientFiles()                        ← 파일시스템 전체에서 'use client' 탐색
   │  clientReferences 디렉토리를 contextModule로 해석
   │  각 파일을 읽어 hasUseClientDirective(source) 검사
   │    └ source.indexOf('use client') 빠른 거부 → acorn 파싱 → 최상단 디렉티브 확인
   │  통과한 파일 = ClientReferenceDependency 목록
   ▼
 compiler.hooks.thisCompilation (parser.hooks.program)
   │  Flight 클라이언트 런타임 모듈(client.browser.js)을 찾으면
   │  그 모듈에 위 의존성들을 AsyncDependenciesBlock 으로 매단다
   │  → webpack이 각 client 파일을 별도 청크로 분리
   ▼
 compilation.hooks.processAssets (PROCESS_ASSETS_STAGE_REPORT)
   │  모든 청크 그룹을 순회하며 client 파일이 속한 청크 id/파일명 수집
   │  recordModule(id, module): resolvedClientFiles 에 있는 모듈만 기록
   ▼
 emitAsset 2개:
   ├ react-client-manifest.json   { href: {id, chunks, name:'*'} }     ← 서버가 읽음
   └ react-ssr-manifest.json      { moduleLoading, moduleMap }          ← SSR 소비자가 읽음
```

플러그인은 **두 개의 매니페스트**를 만든다. `client-manifest`는 "어떤 클라이언트 모듈이 어느 청크에 있는가"를 서버에게 알려주고(서버가 참조를 튜플로 바꿀 때 참고), `ssr-manifest`는 SSR 런타임이 그 모듈을 실제로 로드하는 데 쓴다.

### 흐름 B — 서버 렌더: ClientReference → 와이어 튜플

서버가 트리를 직렬화하다 `$$typeof === CLIENT_REFERENCE_TAG`인 값을 만나면, 그 참조의 `$$id`로 매니페스트를 뒤져 와이어 튜플을 만든다. 이 변환이 `server/ReactFlightServerConfigWebpackBundler.js`의 `resolveClientReferenceMetadata`다.

```
 서버 직렬화 중 isClientReference(value) === true
   │
   ▼
 resolveClientReferenceMetadata(manifest, clientReference)
   │  modulePath = clientReference.$$id
   │  resolvedModuleData = manifest[modulePath]    ← 흐름 A가 emit한 항목
   │  (못 찾으면 '#' 뒤 export 이름을 떼어내 '*' 항목으로 재시도)
   │
   ▼
 async 여부에 따라 튜플 길이 결정
   ├ async → [id, chunks, name, 1]   (4-튜플)
   └ 동기 → [id, chunks, name]       (3-튜플)
```

핵심 코드는 함수 끝의 두 줄이다.

```js
  if (resolvedModuleData.async === true || clientReference.$$async === true) {
    return [resolvedModuleData.id, resolvedModuleData.chunks, name, 1];
  } else {
    return [resolvedModuleData.id, resolvedModuleData.chunks, name];
  }
```

`async`일 때만 4번째 슬롯에 `1`을 넣는다. **"4번째 멤버가 있다 = async다"**라는 약속이 여기서 만들어지고, 클라이언트의 `isAsyncImport`(아래)가 이 약속을 그대로 읽는다. 매니페스트의 `async`와 참조의 `$$async`가 서로 어긋나면(예: async ESM 모듈을 CJS 프록시로 로드) 함수 중간에서 명시적으로 에러를 던진다 — 번들러 버그를 조용히 통과시키지 않는다.

### 흐름 C — 서버에서 클라이언트 모듈을 건드림 → 차단

서버 컴포넌트가 클라이언트 모듈의 export를 `import`만 하고 props로 넘기면 정상이다. 그런데 `Counter.something`처럼 **파고들면** 에러가 나야 한다. 그 차단을 `createClientModuleProxy`가 만든 `Proxy` 트랩이 한다.

```
 (server-only 코드)  clientModule.foo
   │
   ▼  Proxy get 트랩 → getReference(target, 'foo')
   │
   ├ 'foo' 가 알려진 메타 키($$typeof/$$id/$$async/name/...)인가?
   │     예 → 해당 메타값 반환 (Flight 런타임이 읽는 통로)
   │     아니오 ↓
   │
   ├ '__esModule' ? → ESM 호환 흉내 + default 를 "호출하면 throw" 참조로 셋업
   ├ 'then'       ? → async 모듈이면 언래핑 참조 반환 / 아니면 throw
   ├ Symbol       ? → "Symbol export는 지원 안 함" throw
   │
   └ 그 외 이름 'foo' → registerClientReferenceImpl(throw 함수, id#foo)
         이 참조를 deepProxyHandlers 로 한 번 더 감싼다
         → foo 를 "렌더"하면 클라이언트에서 동작, "호출/도트인"하면 throw
```

핵심은 두 종류의 트랩이 있다는 점이다. **바깥 프록시**(`proxyHandlers`)는 모듈 객체 전체를, **안쪽 프록시**(`deepProxyHandlers`)는 거기서 꺼낸 개별 export를 감싼다. 안쪽 프록시는 더 공격적이어서, 알려진 메타 키가 아닌 그 어떤 접근도 즉시 throw 한다.

## 핵심 함수

### `registerClientReferenceImpl` — 객체를 클라이언트 참조로 봉인

모든 클라이언트 참조 생성의 바닥에 이 함수가 있다.

```js
function registerClientReferenceImpl<T>(
  proxyImplementation: any,
  id: string,
  async: boolean,
): ClientReference<T> {
  return Object.defineProperties(proxyImplementation, {
    $$typeof: {value: CLIENT_REFERENCE_TAG},
    $$id: {value: id},
    $$async: {value: async},
  });
}
```

하는 일은 단순하다. 임의의 객체/함수에 세 개의 메타 필드를 **non-enumerable·non-writable**(기본값)로 못 박는다. `$$typeof`가 박히는 순간 그 객체는 Flight에게 "나는 직렬화하지 말고 참조로 보내라"는 신호가 된다. 공개 API인 `registerClientReference`는 여기에 `id + '#' + exportName`을 만들어 위임할 뿐이다(`async`는 `false`).

### `registerServerReference` — 함수를 서버 액션으로 봉인 + `.bind` 재정의

서버 액션은 클라이언트로 참조를 보내야 하고, 부분 적용(`.bind`)도 지원해야 한다.

```js
export function registerServerReference<T: Function>(
  reference: T,
  id: string,
  exportName: null | string,
): ServerReference<T> {
  const $$typeof = {value: SERVER_REFERENCE_TAG};
  const $$id = {
    value: exportName === null ? id : id + '#' + exportName,
    configurable: true,
  };
  const $$bound = {value: null, configurable: true};
  return Object.defineProperties(
    reference as any,
    __DEV__
      ? ({ $$typeof, $$id, $$bound, $$location: {...}, bind: {value: bind, ...}, toString: serverReferenceToString } ...)
      : ({ $$typeof, $$id, $$bound, bind: {value: bind, ...}, toString: serverReferenceToString } ...),
  );
}
```

`$$bound`는 처음엔 `null`이다. 흥미로운 건 함수의 `bind`를 **직접 재정의**한다는 점이다. 기본 `Function.prototype.bind`를 쓰면 새 함수에서 `$$id`·`$$typeof`가 사라져 참조가 끊긴다. 그래서 커스텀 `bind`가 새 함수에도 메타를 다시 심고, 인자를 `$$bound`에 누적한다.

```js
function bind(this: ServerReference<any>): any {
  const newFn = FunctionBind.apply(this, arguments);
  if (this.$$typeof === SERVER_REFERENCE_TAG) {
    ...
    const args = ArraySlice.call(arguments, 1);
    const $$bound = {value: this.$$bound ? this.$$bound.concat(args) : args};
    return Object.defineProperties(newFn as any, {...$$typeof, $$id, $$bound, bind...});
  }
  return newFn;
}
```

`bind(null, a)(b)`를 하면 `$$bound`가 `[a, b]`로 누적되고, 클라이언트가 이 액션을 호출할 때 누적된 인자가 함께 전송된다. 개발 모드에서 `this`(첫 인자)에 `null`/`undefined`가 아닌 값을 주면 경고한다 — 서버 액션은 `this`를 바인딩할 수 없다.

### `createClientModuleProxy` + `getReference` — 차단과 위임의 트랩

```js
export function createClientModuleProxy<T>(
  moduleId: string,
): ClientReference<T> {
  const clientReference: ClientReference<T> = registerClientReferenceImpl(
    {} as any,
    // Represents the whole Module object instead of a particular import.
    moduleId,
    false,
  );
  return new Proxy(clientReference, proxyHandlers);
}
```

빈 객체 `{}`에 모듈 전체를 가리키는 `$$id`를 박고 `Proxy`로 감싼다. 이게 `'use client'` 모듈이 서버에서 `require`될 때 모듈 객체를 **대체**하는 값이다(흐름은 node-register 참조). 실제 차단 로직은 `getReference`에 있는데, 알려지지 않은 이름에 대한 마지막 분기가 본질이다.

```js
  let cachedReference = target[name];
  if (!cachedReference) {
    const reference: ClientReference<any> = registerClientReferenceImpl(
      function () {
        throw new Error(
          `Attempted to call ${String(name)}() from the server but ${String(name)} is on the client. ` +
            `It's not possible to invoke a client function from the server, it can ` +
            `only be rendered as a Component or passed to props of a Client Component.`,
        );
      } as any,
      target.$$id + '#' + name,
      target.$$async,
    );
    Object.defineProperty(reference as any, 'name', {value: name});
    cachedReference = target[name] = new Proxy(reference, deepProxyHandlers);
  }
  return cachedReference;
```

export 하나를 꺼내면, 그건 **"호출하면 throw 하는 함수"**에 `$$id = 모듈#export`를 박은 참조다. 이 값을 props로 넘겨 클라이언트 컴포넌트로 **렌더**하면 정상 동작하지만, 서버에서 직접 **호출**하면 위 throw가 터진다. 한 번 만든 참조는 `target[name]`에 캐시해 같은 export가 항상 같은 참조가 되게 한다. 그리고 이 개별 참조를 다시 `deepProxyHandlers`로 감싸, `clientModule.foo.bar`처럼 더 깊이 파고드는 것도 막는다(`deepProxyHandlers.get`의 default 분기가 `Cannot access ... on the server`를 throw).

`'then'` 케이스는 특히 미묘하다. 서버 컴포넌트가 클라이언트 모듈을 `await` 하면(thenable로 오인) 막아야 한다. 동기 모듈이면 `.then`을 "참조를 resolve 하는 thenable"로 흉내 내 `use()`가 동작하게 하고, async 모듈이면 무한 재귀(typeof then === 'function' feature test)를 피하려고 `undefined`를 반환한다.

### `isAsyncImport` — 와이어 튜플의 async 판별

`shared/ReactFlightImportMetadata.js`는 튜플의 의미를 상수로 고정한다.

```js
export const ID = 0;
export const CHUNKS = 1;
export const NAME = 2;
// export const ASYNC = 3;

export function isAsyncImport(metadata: ImportMetadata): boolean {
  return metadata.length === 4;
}
```

- **ID(0)** — 번들러가 모듈을 로드할 때 쓰는 id(`__webpack_require__(id)`).
- **CHUNKS(1)** — `[chunkId, chunkFilename, chunkId, chunkFilename, ...]`로 **이중 인덱싱된** 배열. 이 모듈을 실행하기 전에 받아야 하는 청크들이다.
- **NAME(2)** — 모듈 내 export 이름(`'*'`는 모듈 객체 전체).
- **async(3)** — 슬롯 자체를 인덱싱하지 않는다. 주석대로 "현재 async일 때만 4번째 멤버를 넣으므로", **길이가 4인지**로 async를 판별한다. 4번째 슬롯을 직접 읽지 않는 이유는 Flow가 배열 범위 초과 접근을 싫어하기 때문이다.

이 약속의 **생산자**는 흐름 B의 `resolveClientReferenceMetadata`(서버), **소비자**는 `client/ReactFlightClientConfigBundlerWebpack.js`의 `resolveClientReference`/`preloadModule`이다. 즉 이 5줄짜리 파일이 서버와 클라이언트가 공유하는 단일 진실원(single source of truth) 역할을 한다.

### `_compile` 후킹 — 런타임에서 디렉티브 가로채기 (CJS)

빌드 도구를 쓰지 않는 Node 서버를 위해, `ReactFlightWebpackNodeRegister.js`는 CommonJS `require` 자체를 가로챈다.

```js
Module.prototype._compile = function (this: any, content, filename): void {
  if (content.indexOf('use client') === -1 &&
      content.indexOf('use server') === -1) {
    return originalCompile.apply(this, arguments);   // 빠른 경로: 디렉티브 없으면 원본 그대로
  }
  ...
  if (useClient) {
    const moduleId: string = url.pathToFileURL(filename).href as any;
    this.exports = createClientModuleProxy(moduleId);   // 모듈 전체를 Proxy로 교체
  }
  if (useServer) {
    originalCompile.apply(this, arguments);             // 실제로 컴파일한 뒤
    ...
    // export된 함수들을 registerServerReference로 봉인
    registerServerReference(value as any, moduleId, key);
  }
};
```

전략이 양방향으로 다르다. `'use client'` 파일은 **컴파일조차 하지 않고** 모듈 객체를 통째로 `createClientModuleProxy`로 갈아끼운다(서버에서 클라이언트 코드가 절대 실행되지 않도록). 반면 `'use server'` 파일은 정상 컴파일한 뒤, export된 함수들을 순회하며 `registerServerReference`로 봉인한다(서버→서버 import는 실제로 호출되지만, 참조로 노출되어야 클라이언트가 부를 수 있으므로). 한 파일에 두 디렉티브가 동시에 있으면 에러다.

### ESM loader 훅 — 소스에 register 호출을 주입 (ESM)

ESM에서는 모듈 객체를 통째로 바꿀 수 없다. 그래서 `ReactFlightWebpackNodeLoader.js`는 `Module._compile`을 후킹하는 대신 **소스 텍스트를 변환**한다. `load`/`transformSource` 훅에서 `transformModuleIfNeeded`를 거치는데, `'use client'`면 `transformClientModule`이 모든 export를 `registerClientReference(throw함수, url, name)` 호출로 **재작성**한다.

```js
  let newSrc =
    'import {registerClientReference} from "react-server-dom-webpack/server";\n';
  for (let i = 0; i < names.length; i++) {
    const name = names[i];
    ...
    newSrc += 'export const ' + name + ' = ';
    newSrc += 'registerClientReference(function() {';
    newSrc += 'throw new Error(' + JSON.stringify(`Attempted to call ${name}()...`) + ');';
    newSrc += '},';
    newSrc += JSON.stringify(url) + ',';
    newSrc += JSON.stringify(name) + ');\n';
  }
```

즉 원본 클라이언트 코드를 통째로 버리고, "각 export = 호출하면 throw하는 참조"로 이뤄진 새 모듈을 만든다. `'use server'`(`transformServerModule`)는 반대로 원본 소스를 **유지**한 채 끝에 `registerServerReference(export, url, name)` 호출을 덧붙인다. 이 과정에서 소스맵을 정교하게 다시 계산해(`readMappings`/`createMappingsSerializer`) 디버깅 위치가 어긋나지 않게 한다. 또 `export *`를 만나면 대상 모듈을 다시 로드해 export 이름을 모아온다(`parseExportNamesInto`).

## 설계 포인트 / 확장점

- **참조 = 데이터 + 브랜드.** 함수/객체에 `$$typeof` 심볼을 박는 것만으로 "직렬화 대상"과 "참조"가 갈린다. 별도 레지스트리·클래스가 없다. `Symbol.for`를 쓰므로 번들·realm 경계를 넘어도 식별이 유지된다.
- **차단은 코드가 아니라 Proxy.** 서버에서 클라이언트 모듈을 잘못 쓰는 것을 막는 로직이 정적 분석이 아니라 런타임 `Proxy` 트랩에 있다. 덕분에 "렌더는 허용, 호출/도트인은 throw"라는 미묘한 정책을 export 단위로 동적 적용할 수 있다. 알려진 메타 키만 통과시키고 나머지는 throw하는 **화이트리스트** 방식이다.
- **와이어 튜플의 길이가 곧 플래그.** async 여부를 별도 boolean 슬롯이 아니라 **튜플 길이(3 vs 4)**로 표현한다. 바이트를 아끼고(동기 모듈이 절대다수), Flow의 범위 초과 접근 경고도 피한다. 단점은 "암묵적 약속"이라 `ReactFlightImportMetadata.js` 주석이 그 위험을 명시한다.
- **빌드 타임 vs 런타임 — 같은 계약, 다른 주입 지점.** 같은 `registerClientReference`/`createClientModuleProxy` 계약을 webpack 플러그인(빌드 시 청크 분리 + 매니페스트)과 node-register/node-loader(런타임 require/import 가로채기)가 각각 다르게 심는다. 번들러를 쓰면 플러그인이, 안 쓰면 Node 훅이 같은 표시를 만든다.
- **fork 주의.** 이 패키지는 `react-server-dom-webpack`이고, `react-server-dom-turbopack`·`react-server-dom-parcel`·`react-server-dom-esm`이 형제로 존재한다. 참조 계약(`$$typeof`/튜플)은 공유 개념이지만, **매니페스트를 만드는 빌드 통합과 청크 로딩 방식**이 번들러마다 다르다. `ReactFlightWebpackPlugin`은 webpack 전용이고, `isServer: true`(서버 컴파일러)는 아직 미구현(`'TODO: Implement the server compiler.'` throw)이다.
- **node-loader의 `--conditions react-server`.** ESM loader는 resolve 시 `react-server` 조건을 강제 주입하지만, 플래그 없이 실행하면 한 번 경고한다. 이 조건이 서버 빌드와 클라이언트 빌드가 같은 패키지에서 다른 진입점을 고르게 하는 스위치다(패키지 exports 맵의 `react-server` 조건).

## 정리

RSC에서 "서버와 클라이언트가 같은 import를 공유하되 한쪽에서만 실행된다"는 마법은, 객체에 `$$typeof`·`$$id`·`$$async`(클라이언트) 또는 `$$bound`(서버)를 박아 **참조로 표시**하는 단순한 계약 위에 서 있다. `registerClientReference`/`registerServerReference`가 이 표시를 심고, `createClientModuleProxy`의 `Proxy` 트랩이 "서버에서 클라이언트 모듈을 호출·도트인하면 throw, 렌더·전달은 허용"이라는 정책을 export 단위로 집행한다. 서버가 이 참조를 직렬화할 때는 `resolveClientReferenceMetadata`가 매니페스트를 참조해 `[ID, CHUNKS, NAME, async?]` 와이어 튜플로 압축하고, 길이 4가 곧 async라는 약속을 `isAsyncImport`가 클라이언트에서 되읽는다. 이 표시를 코드에 심는 주체는 빌드 타임의 `ReactFlightWebpackPlugin`(`'use client'` 스캔 → 청크 분리 → 두 매니페스트 emit)과, 번들러 없는 환경의 `node-register`(CJS `_compile` 후킹)·`node-loader`(ESM 소스 재작성)다.
