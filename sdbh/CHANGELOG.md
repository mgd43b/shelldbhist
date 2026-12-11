# Changelog

## [1.0.7](https://github.com/mgd43b/shelldbhist/compare/v1.0.6...v1.0.7) (2026-12-11)


### Bug Fixes

* bundle SQLite so Linux release builds link ([#183](https://github.com/mgd43b/shelldbhist/issues/183)) ([8ae4724](https://github.com/mgd43b/shelldbhist/commit/8ae4724d3438c8b2e369012437ba469ab13b5215))

## [1.0.6](https://github.com/mgd43b/shelldbhist/compare/v1.0.5...v1.0.6) (2026-12-11)


### Miscellaneous Chores

* release 1.0.6 ([#181](https://github.com/mgd43b/shelldbhist/issues/181)) ([1d3991b](https://github.com/mgd43b/shelldbhist/commit/1d3991b7da2ccfd9efc391dfca29a81115ec8312))

## [1.0.5](https://github.com/mgd43b/shelldbhist/compare/v1.0.4...v1.0.5) (2026-10-22)


### Miscellaneous Chores

* release 1.0.5 ([#162](https://github.com/mgd43b/shelldbhist/issues/162)) ([c686280](https://github.com/mgd43b/shelldbhist/commit/c686280898d2fe300784187ce5afd7952b767564))

## [1.0.4](https://github.com/mgd43b/shelldbhist/compare/v1.0.3...v1.0.4) (2026-07-05)


### Bug Fixes

* exit quietly on SIGPIPE instead of panicking when stdout closes ([#126](https://github.com/mgd43b/shelldbhist/issues/126)) ([fe7d4ff](https://github.com/mgd43b/shelldbhist/commit/fe7d4ff25ca0ca5e05cbe4723b3cb3f03316ae8c))

## [1.0.3](https://github.com/mgd43b/shelldbhist/compare/v1.0.2...v1.0.3) (2026-07-05)


### Bug Fixes

* **db:** adapt row_hash hex encoding for sha2 0.11 ([#124](https://github.com/mgd43b/shelldbhist/issues/124)) ([fdef37d](https://github.com/mgd43b/shelldbhist/commit/fdef37d32df0dbf61a77fd61c9b2bc5d86fea33f))

## [1.0.2](https://github.com/mgd43b/shelldbhist/compare/v1.0.1...v1.0.2) (2026-02-04)


### Bug Fixes

* fzf command extraction now outputs fallback when pattern not found ([#71](https://github.com/mgd43b/shelldbhist/issues/71)) ([9d054a5](https://github.com/mgd43b/shelldbhist/commit/9d054a5375fdcb21801ca6c5de5906d8fb399e9e))

## [1.0.1](https://github.com/mgd43b/shelldbhist/compare/v1.0.0...v1.0.1) (2026-02-03)


### Bug Fixes

* use xargs -I{} to pass multi-word commands to preview ([#69](https://github.com/mgd43b/shelldbhist/issues/69)) ([02a43f9](https://github.com/mgd43b/shelldbhist/commit/02a43f9896e0b09527c37cd9054c7d4bb055f104))

## [1.0.0](https://github.com/mgd43b/shelldbhist/compare/v0.14.2...v1.0.0) (2026-01-19)


### ⚠ BREAKING CHANGES

* Windows is no longer supported.

### Features

* drop Windows support ([#65](https://github.com/mgd43b/shelldbhist/issues/65)) ([8362030](https://github.com/mgd43b/shelldbhist/commit/8362030013bceee608b027bbd7894a2d35214e41))


### Bug Fixes

* detect fzf on PATH in doctor ([#63](https://github.com/mgd43b/shelldbhist/issues/63)) ([ebb38fc](https://github.com/mgd43b/shelldbhist/commit/ebb38fc889dbb4819449e7f73ccffac102b06e27))

## [0.14.2](https://github.com/mgd43b/shelldbhist/compare/v0.14.1...v0.14.2) (2026-01-19)


### Bug Fixes

* make which() respect absolute paths ([#61](https://github.com/mgd43b/shelldbhist/issues/61)) ([76b70e8](https://github.com/mgd43b/shelldbhist/commit/76b70e89830eccdfede17d7373c821897c2cb2e1))

## [0.14.1](https://github.com/mgd43b/shelldbhist/compare/v0.14.0...v0.14.1) (2026-01-19)


### Bug Fixes

* add SDBH_DB environment variable support for database path override ([03b048b](https://github.com/mgd43b/shelldbhist/commit/03b048bb9632e8628b75c458c5c428e0c11e3823))

## [0.14.0](https://github.com/mgd43b/shelldbhist/compare/v0.13.0...v0.14.0) (2026-01-19)


### Features

* implement complete garbage detection system with CLI and config ([291ff2b](https://github.com/mgd43b/shelldbhist/commit/291ff2b0f495a0a8af56cf37e3c4ed24b07f4ef4))

## [0.13.0](https://github.com/mgd43b/shelldbhist/compare/v0.12.0...v0.13.0) (2026-01-17)


### Features

* add delete command with flexible ID parsing and preview ([65847f8](https://github.com/mgd43b/shelldbhist/commit/65847f834a86e5f2164ba729fb5b859550b7334b))
* implement Command Templates System ([3e5f9ea](https://github.com/mgd43b/shelldbhist/commit/3e5f9ea91983463669f3139ed380a5d0976627d0))
* implement command templates system infrastructure ([892fdcf](https://github.com/mgd43b/shelldbhist/commit/892fdcfb5e39e371d3f1e12d78ee74473dd6a62d))


### Bug Fixes

* correct delete test assertions to match actual output ([dd71189](https://github.com/mgd43b/shelldbhist/commit/dd7118939b90736a8eb3a8f29d21f4fcc5cf2a7d))
* **db:** ensure performance indexes are created automatically on clean installs ([4f00a6c](https://github.com/mgd43b/shelldbhist/commit/4f00a6c30f75e0129fb7b2f9f24e794ffa1d07a3))
* eliminate release workflow race condition and simplify tag resolution ([23b569d](https://github.com/mgd43b/shelldbhist/commit/23b569d874a72c5ec5f3241583210d18fa5b88bc))
* resolve dialoguer 0.12.0 dependency breaking tests ([1c36a72](https://github.com/mgd43b/shelldbhist/commit/1c36a72601cd609ff3a612e396f2223464de754e))
* update template_file_operations_error_handling test for dialoguer 0.12.0 ([f322a6a](https://github.com/mgd43b/shelldbhist/commit/f322a6af7e79d5b1c78c9a36d77614b8798bf3e1))

## [0.12.0](https://github.com/mgd43b/shelldbhist/compare/v0.11.0...v0.12.0) (2025-12-31)


### Features

* complete Phase 3 UI/UX polish and performance optimizations ([5f0e45f](https://github.com/mgd43b/shelldbhist/commit/5f0e45f81732e4718e07d2ace54801148a8780ad))
* implement enhanced preview features for fzf integration ([d886aca](https://github.com/mgd43b/shelldbhist/commit/d886aca2b8eceee7d42cfbb4d557b4b7afe13771))
* Major test coverage expansion - 54.60% → 65.39% (+10.79%) ([f409864](https://github.com/mgd43b/shelldbhist/commit/f4098644f7f8f8604ba1cad5dd2853eee103704f))

## [0.11.0](https://github.com/mgd43b/shelldbhist/compare/v0.10.0...v0.11.0) (2025-12-31)


### Features

* add enhanced preview system with context-aware command analysis ([af7c758](https://github.com/mgd43b/shelldbhist/commit/af7c758367996674a79710ba6ea0a90d8f6e1362))
* add fzf support to stats commands ([793cfe4](https://github.com/mgd43b/shelldbhist/commit/793cfe46ecac15f73835fb7faf5bff4195e629a5))


### Bug Fixes

* prefix unused parameters with underscores to fix clippy warnings ([980c57b](https://github.com/mgd43b/shelldbhist/commit/980c57b02e003bc5df2b8859cb245c207465d293))
* update tests to match enhanced preview implementation ([0e7513e](https://github.com/mgd43b/shelldbhist/commit/0e7513e5c3b43f6b2ec8e1146ef7a4beea3d09b8))

## [0.10.0](https://github.com/mgd43b/shelldbhist/compare/v0.9.0...v0.10.0) (2025-12-31)


### Features

* add fzf preview pane with command details ([91b7821](https://github.com/mgd43b/shelldbhist/commit/91b7821bc8c08ec8568c16b99c4d5f8886fb3f8a))
* add multi-select support for fzf commands ([0d8f6f9](https://github.com/mgd43b/shelldbhist/commit/0d8f6f9c0f874699715d592367abb348dba18f6b))
* complete Ctrl+R history integration documentation ([3bb4cb4](https://github.com/mgd43b/shelldbhist/commit/3bb4cb497ef127a43f1a077730a17592a4c82944))
* comprehensive test coverage expansion and documentation ([3676be2](https://github.com/mgd43b/shelldbhist/commit/3676be2ae4d8e10cd3fee041b447c72bd14e9b90))
* implement custom fzf configuration system ([4dd7df8](https://github.com/mgd43b/shelldbhist/commit/4dd7df8a0317c09f044f52693ce8fe221fe8c2c3))

## [0.9.0](https://github.com/mgd43b/shelldbhist/compare/v0.8.0...v0.9.0) (2025-12-31)


### Features

* add fzf integration for interactive command selection ([15f4870](https://github.com/mgd43b/shelldbhist/commit/15f48709aa321b0093a472ac1051eda11ac4eec3))

## [0.8.0](https://github.com/mgd43b/shelldbhist/compare/v0.7.0...v0.8.0) (2025-12-24)


### Features

* add database schema inspection command ([0c7ac90](https://github.com/mgd43b/shelldbhist/commit/0c7ac90556e8430b704c7f4006d400991555fad4))
* add database schema inspection command ([bfc1294](https://github.com/mgd43b/shelldbhist/commit/bfc1294de1b7b1bd9f8bd7c866e32a4846f46b46))
* improve sdbh list command ([#13](https://github.com/mgd43b/shelldbhist/issues/13)) ([6070502](https://github.com/mgd43b/shelldbhist/commit/607050279c0a4386b6bc588c05009b2f5478ae1b))
* initial sdbh rust implementation ([69640a4](https://github.com/mgd43b/shelldbhist/commit/69640a4513836e42645c4e46faf0fd9076c0b474))
* **search:** add time filtering via --since-epoch/--days ([b003bec](https://github.com/mgd43b/shelldbhist/commit/b003bec0982cf623902b897a9007c23cdc149cbd))


### Bug Fixes

* bash history parsing with extra spaces ([ac78f3a](https://github.com/mgd43b/shelldbhist/commit/ac78f3adf8a8bc39439e8b72dbe6bec1fc359604))
* **cli:** clarify search supports time filtering ([058b589](https://github.com/mgd43b/shelldbhist/commit/058b589840c255fa501f7e307e796dea1307df0a))
* import skips corrupted rows ([ac083bc](https://github.com/mgd43b/shelldbhist/commit/ac083bcbc856be6828b3ae39ba31cb913c396596))

## [0.7.0](https://github.com/mgd43b/shelldbhist/compare/v0.6.0...v0.7.0) (2025-12-24)


### Features

* add database schema inspection command ([0c7ac90](https://github.com/mgd43b/shelldbhist/commit/0c7ac90556e8430b704c7f4006d400991555fad4))

## [0.6.0](https://github.com/mgd43b/shelldbhist/compare/v0.5.0...v0.6.0) (2025-12-24)


### Features

* add database schema inspection command ([bfc1294](https://github.com/mgd43b/shelldbhist/commit/bfc1294de1b7b1bd9f8bd7c866e32a4846f46b46))

## [0.5.0](https://github.com/mgd43b/shelldbhist/compare/v0.4.0...v0.5.0) (2025-12-24)


### Features

* improve sdbh list command ([#13](https://github.com/mgd43b/shelldbhist/issues/13)) ([6070502](https://github.com/mgd43b/shelldbhist/commit/607050279c0a4386b6bc588c05009b2f5478ae1b))
* initial sdbh rust implementation ([69640a4](https://github.com/mgd43b/shelldbhist/commit/69640a4513836e42645c4e46faf0fd9076c0b474))
* **search:** add time filtering via --since-epoch/--days ([b003bec](https://github.com/mgd43b/shelldbhist/commit/b003bec0982cf623902b897a9007c23cdc149cbd))


### Bug Fixes

* bash history parsing with extra spaces ([ac78f3a](https://github.com/mgd43b/shelldbhist/commit/ac78f3adf8a8bc39439e8b72dbe6bec1fc359604))
* **cli:** clarify search supports time filtering ([058b589](https://github.com/mgd43b/shelldbhist/commit/058b589840c255fa501f7e307e796dea1307df0a))
* import skips corrupted rows ([ac083bc](https://github.com/mgd43b/shelldbhist/commit/ac083bcbc856be6828b3ae39ba31cb913c396596))

## [0.4.0](https://github.com/mgd43b/shelldbhist/compare/v0.3.0...v0.4.0) (2025-12-24)


### Features

* improve sdbh list command ([#13](https://github.com/mgd43b/shelldbhist/issues/13)) ([6070502](https://github.com/mgd43b/shelldbhist/commit/607050279c0a4386b6bc588c05009b2f5478ae1b))

## [0.3.0](https://github.com/mgd43b/shelldbhist/compare/v0.2.1...v0.3.0) (2025-12-21)


### Features

* initial sdbh rust implementation ([69640a4](https://github.com/mgd43b/shelldbhist/commit/69640a4513836e42645c4e46faf0fd9076c0b474))
* **search:** add time filtering via --since-epoch/--days ([b003bec](https://github.com/mgd43b/shelldbhist/commit/b003bec0982cf623902b897a9007c23cdc149cbd))


### Bug Fixes

* bash history parsing with extra spaces ([ac78f3a](https://github.com/mgd43b/shelldbhist/commit/ac78f3adf8a8bc39439e8b72dbe6bec1fc359604))
* **cli:** clarify search supports time filtering ([058b589](https://github.com/mgd43b/shelldbhist/commit/058b589840c255fa501f7e307e796dea1307df0a))
* import skips corrupted rows ([ac083bc](https://github.com/mgd43b/shelldbhist/commit/ac083bcbc856be6828b3ae39ba31cb913c396596))

## [0.2.1](https://github.com/mgd43b/shelldbhist/compare/v0.2.0...v0.2.1) (2025-12-21)


### Bug Fixes

* **cli:** clarify search supports time filtering ([058b589](https://github.com/mgd43b/shelldbhist/commit/058b589840c255fa501f7e307e796dea1307df0a))

## [0.2.0](https://github.com/mgd43b/shelldbhist/compare/v0.1.5...v0.2.0) (2025-12-21)


### Features

* **search:** add time filtering via --since-epoch/--days ([b003bec](https://github.com/mgd43b/shelldbhist/commit/b003bec0982cf623902b897a9007c23cdc149cbd))

## [0.1.6](https://github.com/mgd43b/shelldbhist/compare/sdbh-v0.1.5...sdbh-v0.1.6) (2025-12-21)


### Features

* initial sdbh rust implementation ([69640a4](https://github.com/mgd43b/shelldbhist/commit/69640a4513836e42645c4e46faf0fd9076c0b474))


### Bug Fixes

* bash history parsing with extra spaces ([ac78f3a](https://github.com/mgd43b/shelldbhist/commit/ac78f3adf8a8bc39439e8b72dbe6bec1fc359604))
* import skips corrupted rows ([ac083bc](https://github.com/mgd43b/shelldbhist/commit/ac083bcbc856be6828b3ae39ba31cb913c396596))
