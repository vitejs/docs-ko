# 서버 옵션 {#server-options}

별도로 명시되지 않은 한, 이 섹션의 옵션들은 개발 환경에만 적용됩니다.

## server.host {#server-host}

- **타입:** `string | boolean`
- **기본값:** `'localhost'`

서버가 수신할 IP 주소를 지정합니다.
LAN와 공용 주소를 포함한 모든 주소를 수신하려면 이 값을 `0.0.0.0` 또는 `true`로 설정하세요.

CLI에서는 `--host 0.0.0.0` or `--host`로 설정될 수 있습니다.

::: tip 참고

Vite 대신 다른 서버가 응답하는 경우가 있습니다.

첫 번째 경우는 `localhost`를 사용하는 경우입니다. Node.js의 [`dns.setDefaultResultOrder`](https://nodejs.org/docs/latest-v24.x/api/dns.html#dnssetdefaultresultorderorder)는 DNS로 확인된 주소의 순서를 바꾸며, 브라우저는 Vite가 수신하고 있는 주소와 다른 확인된 주소를 사용할 수 있습니다. 주소가 다를 경우 Vite는 확인된 주소를 출력합니다.

두 번째 경우는 와일드카드 호스트(예: `0.0.0.0`)가 사용되는 경우입니다. 와일드카드 호스트는 명시적으로 지정된 호스트보다 우선 순위가 낮기 때문에 이러한 상황이 발생될 수 있습니다.

:::

::: tip LAN에서 WSL2의 서버에 액세스하기

WSL2에서 Vite를 실행할 때, `host: true`를 설정하는 것만으로는 LAN에서 서버에 접근할 수 없습니다.
[WSL 문서](https://learn.microsoft.com/en-us/windows/wsl/networking#accessing-a-wsl-2-distribution-from-your-local-area-network-lan)를 참고하세요.

:::

## server.allowedHosts {#server-allowedhosts}

- **타입:** `string[] | true`
- **기본값:** `[]`

Vite가 응답할 수 있는 호스트 이름 목록입니다.
기본적으로 `localhost`와 `.localhost` 하위 도메인, 그리고 모든 IP 주소가 허용됩니다.
HTTPS를 사용하는 경우 이 검사는 건너뜁니다.

문자열이 `.`으로 시작하는 경우, `.`이 제외된 호스트 이름과 모든 서브도메인을 허용합니다. 예를 들어, `.example.com`은 `example.com`, `foo.example.com`, `foo.bar.example.com`을 허용합니다. `true`로 설정하면 서버가 모든 호스트 요청에 응답합니다.

::: details 어떤 호스트가 안전한가요?

직접 IP 주소를 관리할 수 있는 호스트만 허용된 호스트 목록에 추가하는 것이 안전합니다.

예를 들어, `vite.dev` 도메인을 소유하고 있다면 `vite.dev` 및 `.vite.dev`를 목록에 추가해도 좋습니다. 해당 도메인을 소유하고 있지 않고 도메인 소유자를 신뢰할 수 없다면, 추가하지 말아야 합니다.

특히 `.com`과 같은 최상위 도메인은 절대로 목록에 추가하지 마세요. 누구나 `example.com`과 같은 도메인을 구매해 원하는 IP 주소로 연결할 수 있습니다.

:::

::: danger

`server.allowedHosts`를 `true`로 설정하면 DNS 리바인딩 공격을 통해 어떤 웹사이트에서든 개발 서버에 요청을 보낼 수 있게 되며, 소스 코드와 콘텐츠가 유출될 수 있습니다. 따라서 항상 명시적으로 호스트 목록을 지정할 것을 강력히 권장합니다. 자세한 내용은 [GHSA-vg6x-rcgg-rjx6](https://github.com/vitejs/vite/security/advisories/GHSA-vg6x-rcgg-rjx6)를 참고해 주세요.

:::

::: details 환경 변수를 통해 설정하기
`__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` 환경 변수로 허용할 호스트를 추가할 수 있습니다. 여러 호스트는 쉼표로 구분하세요(예: `host1.example.com,host2.example.com`).
:::

## server.port {#server-port}

- **타입:** `number`
- **기본값:** `5173`

서버 포트를 지정합니다. 포트가 이미 사용 중이라면, Vite는 자동으로 사용 가능한 다음 포트를 시도할 것이므로, 결과적으로 이 포트 번호가 서버의 수신 포트가 되지 않을 수도 있습니다.

## server.strictPort {#server-strictport}

- **타입:** `boolean`

포트가 이미 사용 중일 경우, 사용 가능한 다음 포트를 자동으로 시도하지 않도록 하려면 `true`로 설정하세요.

## server.https {#server-https}

- **타입:** `https.ServerOptions`

TLS + HTTP/2를 사용합니다. 값은 `https.createServer()`로 전달되는 [옵션 객체](https://nodejs.org/api/https.html#https_https_createserver_options_requestlistener)입니다.

인증서는 유효한 것이 필요합니다. 기본적으로 프로젝트에 [@vitejs/plugin-basic-ssl](https://github.com/vitejs/vite-plugin-basic-ssl) 플러그인을 추가하면 자체 서명된 인증서가 자동으로 생성되고 캐시됩니다. 다만 직접 생성한 인증서를 사용하는 것이 좋습니다.

## server.open {#server-open}

- **타입:** `boolean | string`

서버가 시작될 때 자동으로 브라우저에서 앱을 보여줍니다. 값이 문자열이면 URL의 경로명으로 사용됩니다. 원하는 특정 브라우저에서 열기를 원한다면, `process.env.BROWSER` (예: `firefox`) 환경 변수를 설정할 수 있습니다. `process.env.BROWSER_ARGS` 환경 변수를 통해 추가적인 인자를 전달할 수도 있습니다. (예: `--incognito`)

추가로 이 `BROWSER`와 `BROWSER_ARGS`는 `.env` 파일에서 설정이 가능합니다. 자세한 내용은 [`open` 패키지 문서](https://github.com/sindresorhus/open#app)를 참고해주세요.

**예제:**

```js
export default defineConfig({
  server: {
    open: '/docs/index.html',
  },
})
```

## server.proxy {#server-proxy}

- **타입:** `Record<string, string | ProxyOptions>`

개발 서버에 대한 커스텀 프록시 규칙을 구성합니다. `{ key: options }` 쌍의 객체를 전달할 수 있습니다. 경로가 해당 키로 시작하는 모든 요청은 지정된 대상으로 프록시됩니다. 키가 `^`로 시작하면 `RegExp`로 해석됩니다. `configure` 옵션은 프록시 인스턴스에 액세스하는 데 사용할 수 있습니다. 또한 프록시 규칙 중 하나라도 요청과 일치한다면, 해당 요청은 Vite에 의해 변환되지 않습니다.

참고로 [`base`](/config/shared-options.md#base)가 비상대적(Non-relative)인 경우, 각 키에 `base`를 접두사로 붙여야 합니다.

또한 [`http-proxy-3`](https://github.com/sagemathinc/http-proxy-3#options)를 확장합니다. 추가 옵션은 [여기](https://github.com/vitejs/vite/blob/main/packages/vite/src/node/server/middlewares/proxy.ts#L13)에서 확인할 수 있습니다.

특정 상황(예: 서버 내부에서 사용되는 [connect](https://github.com/senchalabs/connect) 앱에 커스텀 미들웨어 추가)에서는 개발 서버를 직접 구성해야 할 수도 있습니다. 이를 위해서는 [플러그인](/guide/using-plugins.html)을 작성하고, [configureServer](/guide/api-plugin.html#configureserver) 훅을 이용해야 합니다. 자세한 것은 각 문서를 참고해주세요.

**예제:**

```js
export default defineConfig({
  server: {
    proxy: {
      // 문자열 단축 표기:
      // http://localhost:5173/foo
      //   -> http://localhost:4567/foo
      '/foo': 'http://localhost:4567',
      // 옵션 사용:
      // http://localhost:5173/api/bar
      //   -> http://jsonplaceholder.typicode.com/bar
      '/api': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
      // 정규식 사용:
      // http://localhost:5173/fallback/
      //   -> http://jsonplaceholder.typicode.com/
      '^/fallback/.*': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/fallback/, ''),
      },
      // 프록시 인스턴스 사용
      '/api': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        configure: (proxy, options) => {
          // proxy는 'http-proxy-3'의 인스턴스입니다.
        },
      },
      // WebSocket 또는 socket.io 프록시:
      // ws://localhost:5173/socket.io
      //   -> ws://localhost:5174/socket.io
      // `rewriteWsOrigin`은 프록시를 CSRF 공격에 노출할 수 있으므로
      // 사용할 때 주의해야 합니다.
      '/socket.io': {
        target: 'ws://localhost:5174',
        ws: true,
        rewriteWsOrigin: true,
      },
    },
  },
})
```

::: warning WebSocket의 오리진 검사

Vite는 WebSocket 요청을 프록시하기 전에 오리진을 검사하지 않습니다. 프록시 대상에서 `Origin` 헤더 등을 검사해야 합니다. `rewriteWsOrigin` 옵션은 오리진을 대상 오리진으로 바꾸므로 오리진 검사를 우회한다는 점에 주의하세요.

:::

## server.cors {#server-cors}

- **타입:** `boolean | CorsOptions`
- **기본값:** `{ origin: /^https?:\/\/(?:(?:[^:]+\.)?localhost|127\.0\.0\.1|\[::1\])(?::\d+)?$/ }` (`127.0.0.1` 및 `::1` 같은 localhost 허용)

개발 서버 CORS를 설정합니다.  [옵션 객체](https://github.com/expressjs/cors#configuration-options)를 전달해 상세한 동작을 설정하거나, 모든 출처를 허용하기 위해 `true`로 설정할 수 있습니다.

::: danger

`server.cors`를 `true`로 설정하면 모든 웹사이트에서 개발 서버에 요청을 보내고 소스 코드와 콘텐츠를 다운로드할 수 있습니다. 따라서 항상 명시적으로 허용할 출처(origin) 목록을 사용할 것을 권장합니다.

:::

## server.headers {#server-headers}

- **타입:** `OutgoingHttpHeaders`

서버 응답 헤더를 지정합니다.

## server.hmr {#server-hmr}

- **타입:** `boolean | { overlay?: boolean }`

HMR 동작을 비활성화하거나 설정합니다.

서버 오류 오버레이를 사용하지 않으려면 `server.hmr.overlay`를 `false`로 설정하세요.

::: warning 사용 중단된 옵션

WebSocket 관련 옵션(`protocol`, `host`, `port`, `path`, `clientPort`, `timeout`, `server`)은 사용 중단되었습니다. 대신 [`server.ws`](#server-ws)를 사용하세요. 사용 중단된 옵션은 자동으로 동기화되므로 기존 설정은 계속 동작합니다.

:::

## server.ws {#server-ws}

- **타입:** `false | { protocol?: string, host?: string, port?: number, path?: string, timeout?: number, clientPort?: number, server?: Server }`

WebSocket 연결 옵션을 설정합니다. WebSocket 연결을 완전히 비활성화하려면 `false`로 설정하세요.

- `protocol` - WebSocket 프로토콜(`ws` 또는 `wss`)
- `host` - WebSocket 서버 호스트
- `port` - WebSocket 서버 포트
- `path` - WebSocket 경로
- `clientPort` - 클라이언트 측 포트를 재정의하여 클라이언트 코드가 찾는 포트와 다른 포트에서 WebSocket을 제공할 수 있습니다.
- `timeout` - 연결 제한 시간(밀리초 단위, 기본값: 30000)
- `server` - WebSocket 연결에 커스텀 HTTP 서버 사용

`server.ws.server` 옵션이 정의되면 Vite는 제공된 서버를 통해 WebSocket 연결 요청을 처리합니다. 미들웨어 모드가 아니라면 Vite는 기존 서버를 통해 WebSocket 연결 요청을 처리하려고 시도합니다. 이는 자체 서명된 인증서를 사용하거나 네트워크에서 Vite를 단일 포트로 제공하려는 경우 유용합니다.

```js
export default defineConfig({
  server: {
    ws: {
      protocol: 'wss',
      host: 'localhost',
      port: 3001,
    },
  },
})
```

예제는 [`vite-setup-catalogue`](https://github.com/sapphi-red/vite-setup-catalogue)를 참고해주세요.

::: tip 참고

기본적으로 Vite는 리버스 프록시가 WebSocket 프록시를 지원한다고 가정하고 동작합니다. 만약 Vite HMR 클라이언트가 WebSocket 연결에 실패하게 되면, 클라이언트는 리버스 프록시 대신 WebSocket을 Vite HMR 서버에 직접 연결합니다:

```
Direct websocket connection fallback. Check out https://vite.dev/config/server-options.html#server-ws to remove the previous connection error.
```

위와 같은 상황이 발생될 때 브라우저에 나타나는 이 오류는 무시해도 됩니다. 다만 아래의 작업들 중 하나를 통해 직접 리버스 프록시를 우회해서 오류를 나타나지 않게끔 할 수도 있습니다:

- WebSocket도 프록시하도록 리버스 프록시를 구성
- [`server.strictPort = true`](#server-strictport)로 설정하고 `server.ws.clientPort`를 `server.port`와 동일한 값으로 설정
- `server.ws.port`를 [`server.port`](#server-port)와 다른 값으로 설정

:::

## server.forwardConsole {#server-forwardconsole}

- **타입:** `boolean | { unhandledErrors?: boolean, logLevels?: ('error' | 'warn' | 'info' | 'log' | 'debug')[] }`
- **기본값:** 자동([`std-env`](https://www.npmjs.com/package/std-env)를 기반으로 AI 코딩 에이전트가 감지되면 `true`, 그렇지 않으면 `false`)

개발 중 브라우저 런타임 이벤트를 Vite 서버 콘솔로 전달합니다.

- `true`는 처리되지 않은 오류와 `console.error` / `console.warn` 로그 전달을 활성화합니다.
- `unhandledErrors`는 잡히지 않은 예외와 처리되지 않은 Promise 거부 전달을 제어합니다.
- `logLevels`는 전달할 `console.*` 호출을 제어합니다.

예를 들면 다음과 같습니다:

```js
export default defineConfig({
  server: {
    forwardConsole: {
      unhandledErrors: true,
      logLevels: ['warn', 'error'],
    },
  },
})
```

처리되지 않은 오류가 전달되면, 서버 터미널에 향상된 형식으로 로그가 표시됩니다. 예를 들면 다음과 같습니다:

```log
1:18:38 AM [vite] (client) [Unhandled error] Error: this is test error
 > testError src/main.ts:20:8
     18|
     19| function testError() {
     20|   throw new Error('this is test error')
       |        ^
     21| }
     22|
 > HTMLButtonElement.<anonymous> src/main.ts:6:2
```

## server.warmup {#server-warmup}

- **타입:** `{ clientFiles?: string[], ssrFiles?: string[] }`
- **관련 항목:** [Warm Up Frequently Used Files](/guide/performance.html#warm-up-frequently-used-files)

미리 변환하고 그 결과물을 캐시할 파일 목록입니다. 서버 시작 시 초기 페이지 로드를 개선하고 변환 워터폴(변환이 순차적으로 이루어지는 현상 - 옮긴이)을 방지합니다.

옵션의 `clientFiles`는 클라이언트에서만, `ssrFiles`는 SSR에서만 사용되는 파일 목록입니다. `root`를 기준으로 하는 파일 경로 또는 [`tinyglobby` 패턴](https://superchupu.dev/tinyglobby/comparison)의 배열을 받습니다.

Vite 개발 서버 시작 시 과부하가 걸리지 않도록 자주 사용되는 파일만 추가해주세요.

```js
export default defineConfig({
  server: {
    warmup: {
      clientFiles: ['./src/components/*.vue', './src/utils/big-utils.js'],
      ssrFiles: ['./src/server/modules/*.js'],
    },
  },
})
```

## server.watch {#server-watch}

- **타입:** `object | null`

[chokidar](https://github.com/paulmillr/chokidar/tree/3.6.0#api)에 전달할 파일 시스템 감시자(Watcher) 옵션입니다.

번들 개발 모드를 활성화하면 `watcher.usePolling`, `watcher.pollInterval`, `watcher.useDebounce`, `watcher.debounceDuration`, `include`, `exclude` 같은 [Rolldown 감시 옵션](https://rolldown.rs/reference/InputOptions.watch)도 사용할 수 있습니다. chokidar 전용 옵션은 chokidar 감시자에서 계속 사용하며, 이 감시자는 설정 파일의 디펜던시나 env 파일처럼 모듈 그래프에 속하지 않는 파일을 계속 감시합니다.

Vite 서버 감시자는 기본적으로 `root`를 감시하며, `.git/`, `node_modules/`, `test-results/`, 그리고 Vite의 `cacheDir` 및 `build.outDir` 디렉터리는 건너뜁니다. 감시하는 파일이 업데이트되면, Vite는 필요한 경우에만 HMR을 적용하고 페이지를 업데이트합니다.

`null`로 설정하면 파일을 감시하지 않습니다. [`server.watcher`](/guide/api-javascript.html#vitedevserver)는 호환되는 이벤트 이미터를 제공하지만, `add` 또는 `unwatch`를 호출해도 아무런 효과가 없습니다.

::: warning `node_modules` 디렉터리에서 파일 감시하기

현재 `node_modules` 디렉터리의 파일과 패키지는 감시할 수 없습니다. 더 많은 진행 상황과 해결 방법은 [#8619 이슈](https://github.com/vitejs/vite/issues/8619)를 참고해 주세요.

:::

::: warning Windows Subsystem for Linux (WSL) 2 에서 Vite 사용하기

WSL2에서 Vite를 실행할 때, WSL2가 아닌 타 Windows 응용 프로그램에서 파일을 편집하면 파일 시스템 변경사항 감시 기능이 정상적으로 동작하지 않습니다. 이는 [WSL2 제한사항](https://github.com/microsoft/WSL/issues/4739)으로 인한 것이며, WSL2 백엔드가 존재하는 Docker에서 실행하는 경우에도 동일합니다.

이를 해결하기 위해 아래 중 하나를 시도할 수 있습니다:

- **권고 사항:** WSL2 응용 프로그램을 사용해 파일을 편집
  - 또한 WSL2에서 Windows 파일 시스템에 접근하는 것은 느리기 때문에 프로젝트 폴더를 Windows 파일 시스템 외부로 이동시키는 것이 좋습니다. 이러한 오버헤드를 제거하면 성능이 향상됩니다.
- `{ usePolling: true }` 로 설정
  - 참고로 [`usePolling`은 CPU 사용률을 높입니다](https://github.com/paulmillr/chokidar/tree/3.6.0#performance).

:::

## server.middlewareMode {#server-middlewaremode}

- **타입:** `boolean | { server: http.Server }`
- **기본값:** `false`

미들웨어 모드로 Vite 서버를 생성합니다.

[프록시](./server-options#server-proxy)가 WebSocket을 사용하도록 설정되어 있다면 프록시를 올바르게 연결하도록 `server`를 지정해야 합니다.

- **관련 항목:** [appType](./shared-options#apptype), [SSR - 개발 서버 구성하기](/guide/ssr#setting-up-the-dev-server)

- **예제:**

```js twoslash
import express from 'express'
import { createServer as createViteServer } from 'vite'

async function createServer() {
  const app = express()

  // 미들웨어 모드로 Vite 서버를 생성합니다.
  const vite = await createViteServer({
    server: { middlewareMode: true },
    // Vite의 기본 HTML 처리 미들웨어를 포함하지 않습니다.
    appType: 'custom',
  })
  // Vite의 connect 인스턴스를 미들웨어로 사용합니다.
  app.use(vite.middlewares)

  app.use('*', async (req, res) => {
    // `appType`이 `'custom'`이므로 여기서 응답을 제공해야 합니다.
    // 참고: `appType`이 `'spa'` 또는 `'mpa'`이면 Vite는 HTML 요청과
    // 404를 처리하는 미들웨어를 포함하므로, 사용자 미들웨어가 대신
    // 적용되도록 Vite 미들웨어보다 먼저 추가해야 합니다.
  })
}

createServer()
```

## server.fs.strict {#server-fs-strict}

- **타입:** `boolean | 'extended'`
- **기본값:** `true` (Vite 2.7에서 기본적으로 활성화되도록 변경되었습니다.)

[`server.fs.allow`](#server-fs-allow)에 포함되지 않은 파일 제공을 제한합니다. `server.fs.allow`의 기본값은 작업 영역 루트입니다.

`'extended'`로 설정하면 플러그인이 `load` 훅으로 모듈을 로드할 때도 접근 권한을 검사합니다. 단, ID가 `\0`으로 시작하는 모듈은 검사에서 제외합니다.

## server.fs.allow {#server-fs-allow}

- **타입:** `string[]`

개발 서버가 제공할 수 있는 파일을 제한합니다. 프로젝트 루트 아래에 있는 파일과 `/@fs/`로 접근하는 파일 모두에 적용됩니다. `server.fs.strict`가 `true` 또는 `'extended'`로 설정된 경우, 이 목록에 포함되지 않았으며 허용된 파일에서 `import` 되는 것도 아닌 외부 파일에 접근하면 403 결과를 반환합니다.

디렉터리와 파일 모두 제공될 수 있습니다.

Vite는 잠재적인 작업 공간의 루트를 검색하여 기본값으로 사용합니다. 유효한 작업 공간은 다음 조건을 충족합니다. 그렇지 않으면 [프로젝트 루트](/guide/#index-html-and-project-root)로 대체됩니다.

- `package.json`에 `workspaces` 필드가 포함됨
- 다음 파일 중 하나를 포함함
  - `lerna.json`
  - `pnpm-workspace.yaml`

커스텀 작업 공간 루트를 지정하는 경로를 허용합니다. 절대 경로 또는 [프로젝트 루트](/guide/#index-html-and-project-root)에 대한 상대 경로일 수 있습니다. 다음은 하나의 예입니다:

```js
export default defineConfig({
  server: {
    fs: {
      // 프로젝트 루트의 한 단계 상위 파일 제공을 허용합니다.
      allow: ['..'],
    },
  },
})
```

만약 `server.fs.allow` 옵션이 지정되면, 자동으로 작업 영역의 루트를 감지하는 기능이 비활성화됩니다. 이후 기존의 동작을 확장하기 위해 `searchForWorkspaceRoot` 유틸리티가 노출됩니다:

```js
import { defineConfig, searchForWorkspaceRoot } from 'vite'

export default defineConfig({
  server: {
    fs: {
      allow: [
        // 상위 디렉터리에서 워크스페이스 루트를 찾습니다.
        searchForWorkspaceRoot(process.cwd()),
        // 사용자 정의 규칙
        '/path/to/custom/allow_directory',
        '/path/to/custom/allow_file.demo',
      ],
    },
  },
})
```

## server.fs.deny {#server-fs-deny}

- **타입:** `string[]`
- **기본값:** `['.env', '.env.*', '*.{crt,pem,key,p12,pfx,cer,der}', '.npmrc', '.yarnrc.yml', '**/.git/**']`

Vite dev 서버에서 제공되지 않기를 원하는 민감한 파일들에 대한 차단 목록입니다. 이 옵션은 [`server.fs.allow`](#server-fs-allow)보다 높은 우선 순위를 가지며, [피코매치 패턴](https://github.com/micromatch/picomatch#globbing-features)을 사용할 수 있습니다.

이 옵션을 설정하면 기본 목록이 전부 대체됩니다. 유지하고 싶은 기본 패턴이 있다면 커스텀 목록에 함께 포함해야 합니다.

::: tip 참고

이 차단 목록은 [Public 디렉터리](/guide/assets.md#the-public-directory)에 적용되지 않습니다. Public 디렉터리 내 모든 파일은 빌드 시 결과물 출력 디렉터리에 직접 복사되며, 어떠한 필터링도 거치지 않습니다.

:::

::: tip 참고

deny 필터는 모듈 id와 쿼리 매개변수를 제거한 id에 적용됩니다. 플러그인은 load 훅에서 어떤 파일이든 읽을 수 있으므로(거부된 경로로 이어지는 심볼릭 링크를 해석하는 경우 포함), Vite는 거부된 파일이 대체 경로를 통해 접근 불가능하다고 보장할 수 없습니다. 대체 경로가 있다면 deny 목록에도 함께 포함하세요.

:::

## server.origin {#server-origin}

- **타입:** `string`

개발 중 생성되는 에셋 URL의 오리진을 정의합니다.

```js
export default defineConfig({
  server: {
    origin: 'http://127.0.0.1:8080',
  },
})
```

## server.sourcemapIgnoreList {#server-sourcemapignorelist}

- **타입:** `false | (sourcePath: string, sourcemapPath: string) => boolean`
- **기본값:** `(sourcePath) => /(?:^|[\\/])node_modules(?:[\\/]|$)/.test(sourcePath)`

서버 소스 맵에서 소스 파일을 무시할지 지정합니다. Vite는 이 설정에 따라 소스 맵의 `ignoreList` 필드를 채웁니다. 이전에는 이 필드를 [`x_google_ignoreList` 소스 맵 확장](https://developer.chrome.com/articles/x-google-ignore-list/)이라고 불렀습니다.

`server.sourcemapIgnoreList`는 개발 서버에서 [`build.rolldownOptions.output.sourcemapIgnoreList`](https://rolldown.rs/reference/OutputOptions.sourcemapIgnoreList)에 해당합니다. 두 옵션의 차이는 Rolldown 함수가 `sourcePath`의 상대 경로로 호출되는 반면, `server.sourcemapIgnoreList`는 절대 경로로 호출된다는 점입니다. 개발 중에는 대부분의 모듈에서 맵과 소스가 같은 폴더에 있으므로, `sourcePath`의 상대 경로가 파일 이름 자체입니다. 이런 경우에는 절대 경로를 사용하면 편리합니다.

기본적으로 경로 세그먼트로 `node_modules`가 포함된 경로를 모두 제외합니다. 이 동작을 비활성화하려면 `false`를 전달하거나, 전체 제어를 위해 소스 경로와 소스 맵 경로를 받아 소스 경로를 무시할지 여부를 반환하는 함수를 전달할 수 있습니다.

```js
export default defineConfig({
  server: {
    // 기본값이며, 경로 세그먼트에 node_modules가 있는 모든 파일을
    // 무시 목록에 추가합니다.
    sourcemapIgnoreList(sourcePath, sourcemapPath) {
      return /(?:^|[\\/])node_modules(?:[\\/]|$)/.test(sourcePath)
    },
  },
})
```

::: tip 참고
[`server.sourcemapIgnoreList`](#server-sourcemapignorelist)와 [`build.rolldownOptions.output.sourcemapIgnoreList`](https://rolldown.rs/reference/OutputOptions.sourcemapIgnoreList)는 독립적으로 설정해야 합니다. `server.sourcemapIgnoreList`는 서버 전용 구성이며 정의된 Rolldown 옵션에서 기본값을 가져오지 않습니다.
:::
