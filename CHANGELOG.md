# Changelog

## 3.1.0 (2026-12-17)

### Features

* migrate from ESLint/Prettier to Biome ([#487](https://github.com/caffco/async-busboy/issues/487)) ([7469724](https://github.com/caffco/async-busboy/commit/7469724dc2699a0fe9046ad188b11e339e72a475))

# 3.0.2

Fixed:

- Move `@types/busboy` to dependencies.

# 3.0.1

Changed:

- Improved test coverage.
- Applied linter fixes.

# 3.0.0

BREAKING CHANGES:

- There are no intentional breaking changes.
- Internal `busboy` dependency upgraded to v1.6.0.
- Major version is bumped to prevent potential breaking changes introduced by `busboy` 1.6.0.

# 2.0.1

Changed:

- Unify code style.
- Move type infor from JSDocs to TypeScript.

# 2.0.0

BREAKING CHANGES:

- There are no intentional breaking changes.
- Package is now published as ESM and CJS.
- Major version is bumped to prevent potential breaking changes introduced by the ESM/CJS publishing split.

# 1.0.3

Changed:

- Port tests to Vitest.

# 1.0.2

Changed:

- Upgraded all dependencies while keeping semver.

# 1.0.1

First version, identical to `async-busboy@1.0.1`
