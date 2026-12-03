---
title: Vite 8.4가 출시되었습니다!
author:
  name: The Vite Team
date: 2026-11-26
sidebar: false
head:
  - - meta
    - property: og:type
      content: website
  - - meta
    - property: og:title
      content: Vite 8.4 발표
  - - meta
    - property: og:image
      content: https://vite.dev/og-image-announcing-vite8-4.webp
  - - meta
    - property: og:url
      content: https://vite.dev/blog/announcing-vite8-4
  - - meta
    - property: og:description
      content: Vite 8.4 릴리스 발표

  - - meta
    - name: twitter:card
      content: summary_large_image
---

# Vite 8.4가 출시되었습니다! {#vite-8-4-is-out}

_2026년 11월 26일_

![Vite 8.4 발표 커버 이미지](/og-image-announcing-vite8-4.webp)

빠른 링크:

- [문서](/)
- 번역: [简体中文](https://cn.vite.dev/), [日本語](https://ja.vite.dev/), [Español](https://es.vite.dev/), [한국어](https://ko.vite.dev/), [Deutsch](https://de.vite.dev/)
- [GitHub 변경 사항](https://github.com/vitejs/vite/blob/main/packages/vite/CHANGELOG.md)

[vite.new](https://vite.new)를 사용해 Vite 8.4를 온라인에서 체험하거나, `pnpm create vite`를 실행해 선호하는 프레임워크로 Vite 앱을 로컬에서 스캐폴딩하세요. 자세한 정보는 [시작하기 가이드](/guide/)를 확인하세요.

Vite 개선에 참여해 주시기를 바랍니다. [Vite Core에 기여한 1,300명 이상의 사람](https://github.com/vitejs/vite/graphs/contributors)과 함께하거나, Vite의 디펜던시, 생태계 플러그인과 프로젝트에 기여할 수 있습니다. 자세한 내용은 [기여 가이드](https://github.com/vitejs/vite/blob/main/CONTRIBUTING.md)에서 확인하세요. 시작하기 좋은 방법은 [이슈 분류](https://github.com/vitejs/vite/issues), [PR 리뷰](https://github.com/vitejs/vite/pulls), 열린 이슈를 기반으로 한 테스트 PR 전송, [Discussions](https://github.com/vitejs/vite/discussions)나 Vite Land의 [도움말 포럼](https://discord.com/channels/804011606160703521/1019670660856942652)에서 다른 사람을 돕는 것입니다. 질문이 있다면 [Discord 커뮤니티](https://chat.vite.dev)에 참여해 [#contributing 채널](https://discord.com/channels/804011606160703521/804439875226173480)에서 Vite 팀과 이야기하세요.

[Bluesky](https://bsky.app/profile/vite.dev) 또는 [X](https://twitter.com/vite_js)에서 Vite를 팔로우하여 최신 소식을 받고 Vite로 개발하는 사람들과 소통하세요.

## 기능 {#features}

### 허용 목록 기반 파일 제공 검사 {#allow-list-based-file-serve-check}

[`server.fs`](/config/server-options#server-fs-strict) 파일 제공 검사는 공격자가 개발 서버에 접근할 수 있는 상황에서 파일이 제공되지 않도록 막는 보안 기능입니다. Vite 2.7에서 처음 도입된 이후 여러 해에 걸쳐 개선되었습니다. 이 검사는 사용자와 Vite가 민감한 파일을 나열해야 하는 차단 목록 기반 방식이었습니다. 진입점을 명시적으로 지정하지 않아도 된다는 점이 Vite의 특징 중 하나이므로, 처음에는 이 방식이 합리적이었습니다.

차단 목록 방식의 특성상, 파일 시스템과 HTTP 파싱의 특이한 동작을 악용하는 우회 방법을 매번 막아야 합니다. 생태계에서 호환성 문제가 덜 생기도록 차단 목록 방식을 보완해 왔지만, 공격이 늘어나는 상황을 고려해 Vite 8.4는 더 엄격한 허용 목록 기반 검사를 도입합니다. 플러그인이 로드한 모듈에도 검사를 적용하는 `server.fs.strict: 'extended'`가 추가되었으며, 이제 Vite는 `import`뿐 아니라 CSS의 `url()` 같은 다른 방식으로 참조된 모듈도 허용 목록에 등록합니다.

이제 `server.fs.strict: 'extended'`와 `server.fs.allow: []`를 함께 설정하면 허용 목록 기반 방식을 선택해 사용할 수 있습니다. 이 방식은 진입점에서 직간접적으로 참조하는 파일만 허용합니다. 다음 메이저 릴리스에서 이 방식을 기본으로 적용할 계획입니다.

플러그인이 `import`가 아닌 방식으로 에셋을 참조하는 모듈을 생성한다면 [`this.environment.addSafeModule`](/guide/api-environment-plugins#registering-safe-modules)을 호출할 수 있습니다. 그러면 사용자가 참조된 모듈을 `server.fs.allow`에 추가하지 않아도 됩니다.

### 동적 임포트 다시 가져오기 {#refetching-dynamic-imports}

올해 7월, 브라우저가 동적 임포트에서 실패한 모듈 요청을 재시도할 수 있도록 [HTML 명세가 업데이트되었습니다](https://github.com/whatwg/html/pull/10327). 새 동작은 Chrome 156+, Firefox 155+, Safari Technology Preview 252에 구현되어 있습니다. Vite 8.4는 동적 임포트를 다시 실행할 때 동적 청크의 CSS도 다시 가져오도록 동적 임포트용 프리로드 헬퍼를 개선했습니다.

```js
export const onClick = async () => {
  // 이전: 요청이 한 번 실패하면 두 번째 클릭에서도
  //       이 임포트에서 오류가 발생했습니다
  //
  // 이후: 첫 번째 요청이 실패했더라도 두 번째 클릭의
  //       요청이 성공하면 임포트도 성공합니다
  //       (브라우저가 지원하는 경우)
  const SuccessComponent = await import('./Success.ts')
  render(SuccessComponent)
}
```

### CSS `url()`의 서브패스 임포트 {#subpath-imports-in-css-url}

Vite는 이전부터 [서브패스 임포트(subpath imports)](https://nodejs.org/docs/latest-v26.x/api/packages.html#subpath-imports)를 지원해 왔지만, CSS `url()`에서는 지원하지 않았습니다. 해시 URL과 충돌하기 때문이었습니다.

이제 Vite는 먼저 서브패스 임포트로 해석을 시도하고, 해석에 실패하면 해시 URL 그대로 처리합니다.

서브패스 임포트는 Node.js와 TypeScript에서 지원하므로, 이제 [`resolve.alias`](/config/shared-options#resolve-alias)나 [tsconfig paths](/config/shared-options#resolve-tsconfigpaths) 대신 서브패스 임포트 사용을 권장합니다.

### 중복 CLI 프로세스 감지 {#duplicate-cli-process-detection}

이제 Vite는 중복된 CLI 프로세스를 감지합니다. 개발 서버가 실행 중인 프로젝트에서 비슷한 옵션으로 개발 서버를 다시 실행하면, Vite는 중복 실행을 막기 위해 오류 메시지를 출력하고 종료합니다:

```
Found another Vite dev process for this project at http://localhost:5173/ (PID 12345).
Pass --bypass-lock to bypass this check.
```

### Wasm 소스 단계 임포트 {#wasm-source-phase-import}

이제 Vite에서 Wasm [소스 단계 임포트](https://github.com/tc39/proposal-source-phase-imports)를 지원합니다. 소스 단계 임포트로 wasm 파일을 임포트해 `WebAssembly.Module` 값을 얻을 수 있습니다:

```ts
import source mod from './mod.wasm'

const instance = await WebAssembly.instantiate(mod, {
  './imports.js': { someFunc: () => {} },
})
```

이 구문은 [현재 베타](https://devblogs.microsoft.com/typescript/announcing-typescript-7-1-beta/)인 TypeScript 7.1에서 지원될 예정입니다. TypeScript 7.1 정식 버전이 나오면 [Vite 전용 `.wasm?init` 기능](/guide/features#manual-initialization) 대신 이 방식을 권장할 예정입니다.

자세한 내용은 [가이드](/guide/features#esm-integration)를 참고하세요.

### 매우 실험적인 SSR 번들 개발 모드 {#highly-experimental-bundled-dev-mode-for-ssr}

매우 실험적인 단계이지만 이제 SSR에서 번들 개발 모드를 사용할 수 있습니다. 메타 프레임워크에서 번들 개발 모드를 지원하기 위한 기반이며, 앞으로도 계속 개발할 예정입니다.

## 기타 변경 사항 {#other-changes}

그 밖의 기능과 버그 수정은 [변경 사항](https://github.com/vitejs/vite/blob/v8.4.0/packages/vite/CHANGELOG.md)에서 확인하세요.

## 감사의 말 {#acknowledgments}

Vite 8.4는 기여자 커뮤니티, 생태계 유지보수자, [Vite 팀](/team) 덕분에 만들어졌습니다. Vite는 [Bolt](https://bolt.new/) 및 [Nuxt Labs](https://nuxtlabs.com/)와의 파트너십으로 [VoidZero](https://voidzero.dev)가 제공합니다. 또한 [Vite의 GitHub Sponsors](https://github.com/sponsors/vitejs)와 [Vite의 Open Collective](https://opencollective.com/vite)의 후원자들에게도 감사드립니다.
