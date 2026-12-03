# dts-resolver

[![npm version][npm-version-src]][npm-version-href]
[![npm downloads][npm-downloads-src]][npm-downloads-href]
[![Unit Test][unit-test-src]][unit-test-href]

Resolves TypeScript declaration files for dependencies, powered by [oxc-resolver](https://oxc.rs/docs/guide/usage/resolver.html).

> [!WARNING]
> **This package is deprecated.** [oxc-resolver](https://github.com/oxc-project/oxc-resolver) now has a built-in declaration file resolver that follows TypeScript's resolution. Use `resolveDtsSync` from oxc-resolver (v11.25.0 or later) instead.

## Migration

```ts
import { ResolverFactory } from 'oxc-resolver'

const resolver = new ResolverFactory({
  // optional, for `paths` and project references
  tsconfig: { configFile: '/path/to/tsconfig.json', references: 'auto' },
})

// the first argument is the importing file
resolver.resolveDtsSync('/path/to/src/index.ts', 'fast-glob').path
// .../node_modules/fast-glob/out/index.d.ts
```

## Install

```bash
npm i dts-resolver
```

## Usage (deprecated)

```ts
import { createResolver } from 'dts-resolver'

const resolver = createResolver({
  // optional
  cwd: process.cwd(),
})

resolver('fast-glob') // .../node_modules/fast-glob/out/index.d.ts
```

## Sponsors

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/sxzz/sponsors/sponsors.svg">
    <img src='https://cdn.jsdelivr.net/gh/sxzz/sponsors/sponsors.svg'/>
  </a>
</p>

## License

[MIT](./LICENSE) License © 2025-PRESENT [Kevin Deng](https://github.com/sxzz)

<!-- Badges -->

[npm-version-src]: https://img.shields.io/npm/v/dts-resolver.svg
[npm-version-href]: https://npmjs.com/package/dts-resolver
[npm-downloads-src]: https://img.shields.io/npm/dm/dts-resolver
[npm-downloads-href]: https://www.npmcharts.com/compare/dts-resolver?interval=30
[unit-test-src]: https://github.com/sxzz/dts-resolver/actions/workflows/unit-test.yml/badge.svg
[unit-test-href]: https://github.com/sxzz/dts-resolver/actions/workflows/unit-test.yml
