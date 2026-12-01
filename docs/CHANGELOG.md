## [2.0.1](https://github.com/Alpha018/nestjs-redisom/compare/v2.0.0...v2.0.1) (2026-12-01)


### Bug Fixes

* **docs:** restore the README footer and move the standardized footer to the wiki ([8e58846](https://github.com/Alpha018/nestjs-redisom/commit/8e588468383e45ca89585700cb998f7c889e5772))

# [2.0.0](https://github.com/Alpha018/nestjs-redisom/compare/v1.2.0...v2.0.0) (2026-10-24)


* feat(deps)!: upgrade to NestJS 12 and refresh dev dependencies ([22be698](https://github.com/Alpha018/nestjs-redisom/commit/22be69893c29584aba80d71bf43e649552ad3cce))


### Bug Fixes

* **deps:** resync package-lock.json with package.json ([5826bf3](https://github.com/Alpha018/nestjs-redisom/commit/5826bf394fb802d1c639c2a71f3076ce614897e1))


### BREAKING CHANGES

* requires Node.js >= 20.19.0 and @nestjs/* ^12.

# [1.2.0](https://github.com/Alpha018/nestjs-redisom/compare/v1.1.1...v1.2.0) (2026-08-21)


### Bug Fixes

* **deps:** resync package-lock.json with package.json ([e1010b1](https://github.com/Alpha018/nestjs-redisom/commit/e1010b1ddb0b5b1a50705e687ec3037d45863591))


### Features

* **query:** add fieldPath helper for type-safe nested field lookups ([9fbaeba](https://github.com/Alpha018/nestjs-redisom/commit/9fbaeba61bf8c7a9d62a17009b53b5812ed8f957))
* **schema:** allow custom separator for flattened nested field names ([759abe7](https://github.com/Alpha018/nestjs-redisom/commit/759abe732b92ed3f1c9fbca6b3b49c212e1fc04f))

## [1.1.1](https://github.com/Alpha018/nestjs-redisom/compare/v1.1.0...v1.1.1) (2026-07-20)


### Bug Fixes

* add explicit rootDir to tsconfig for TypeScript 6 compatibility ([2ceee46](https://github.com/Alpha018/nestjs-redisom/commit/2ceee46ccd17d0ea6c922e34ea22b1eed70f8c3c))

# [1.1.0](https://github.com/Alpha018/nestjs-redisom/compare/v1.0.2...v1.1.0) (2026-03-11)


### Features

* **cluster:** integrate Redis Cluster support, strict typings, and unified error handling ([994c3e9](https://github.com/Alpha018/nestjs-redisom/commit/994c3e9d77c3d5458ff88fa53a67f49168b1e2c1))

## [1.0.2](https://github.com/Alpha018/nestjs-redisom/compare/v1.0.1...v1.0.2) (2026-01-02)


### Bug Fixes

* update dependency versions and add comprehensive documentation ([9058134](https://github.com/Alpha018/nestjs-redisom/commit/9058134237c7b31d7010f27e28f949de5faf54c2))

## [1.0.1](https://github.com/Alpha018/nestjs-redisom/compare/v1.0.0...v1.0.1) (2025-12-30)


### Bug Fixes

* add comments to explain Redis OM decorators and utils ([7c145c0](https://github.com/Alpha018/nestjs-redisom/commit/7c145c0c89ba344e331c1b554e78a4a45d86af71))

# 1.0.0 (2025-12-29)


### Features

* add support for nested typed objects and integrate e2e tests ([ab71a50](https://github.com/Alpha018/nestjs-redisom/commit/ab71a5067e0d9569df72543cf4fb1ef02a7815c4))
* enhance schema and prop decorators, add complex e2e tests ([a9e1ab7](https://github.com/Alpha018/nestjs-redisom/commit/a9e1ab735e39ef132d46e047e87f962dccaae4c9))
* enhance test setup and Redis TLS configuration ([ad61562](https://github.com/Alpha018/nestjs-redisom/commit/ad61562628fcf5b3b168587b9bf89f81c97fa174))
* **redis-om:** implement library core, decorators, and documentation ([f2a558c](https://github.com/Alpha018/nestjs-redisom/commit/f2a558c66debb2eadfe1b9db75fb3af21e2205ac))
