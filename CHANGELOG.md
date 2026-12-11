# Changelog

## [3.4.2](https://github.com/zetlen/outmute/compare/v3.4.1...v3.4.2) (2026-12-11)


### Bug Fixes

* print negative amounts as -$1,200.00 ([#46](https://github.com/zetlen/outmute/issues/46)) ([90c0271](https://github.com/zetlen/outmute/commit/90c0271a0c9054cf3e7776aad09ab5a4e5a7b2b5))

## [3.4.1](https://github.com/zetlen/outmute/compare/v3.4.0...v3.4.1) (2026-11-03)


### Bug Fixes

* **clockify:** prefer exact Duration (h) over rounded Duration (decimal) ([#43](https://github.com/zetlen/outmute/issues/43)) ([fc6d18f](https://github.com/zetlen/outmute/commit/fc6d18fe9f8533d514cc1f9148da34cd27cc913c))

## [3.4.0](https://github.com/zetlen/outmute/compare/v3.3.0...v3.4.0) (2026-11-03)


### Features

* **web:** add a project label field to the invoice form ([#41](https://github.com/zetlen/outmute/issues/41)) ([f68cba5](https://github.com/zetlen/outmute/commit/f68cba5565dfc4fd688e3720b575f7755f60db5e))

## [3.3.0](https://github.com/zetlen/outmute/compare/v3.2.0...v3.3.0) (2026-11-03)


### Features

* select entries by --period-start/--period-end and print that period ([#39](https://github.com/zetlen/outmute/issues/39)) ([5572bd0](https://github.com/zetlen/outmute/commit/5572bd0865185697687dce984e554158f26bae52))

## [3.2.0](https://github.com/zetlen/outmute/compare/v3.1.0...v3.2.0) (2026-11-03)


### Features

* label project subtotals from a {client}/{project} template ([#37](https://github.com/zetlen/outmute/issues/37)) ([0f13dcd](https://github.com/zetlen/outmute/commit/0f13dcd0f0ee806e7db86fba2080d86997cadd19))

## [3.1.0](https://github.com/zetlen/outmute/compare/v3.0.0...v3.1.0) (2026-10-03)


### Features

* bill flat fees alongside tracked time ([#35](https://github.com/zetlen/outmute/issues/35)) ([4fc364f](https://github.com/zetlen/outmute/commit/4fc364f4b3eecab195b6cb2a47cbaa7880d43668))

## [3.0.0](https://github.com/zetlen/outmute/compare/v2.2.0...v3.0.0) (2026-09-02)


### ⚠ BREAKING CHANGES

* a config's [rates] table is no longer read. Move each entry to [projects.<name>] rate = <n> (and rates.default to [projects.default]).

### Features

* per-project rows, subtotals and rates in one [projects] config table ([#33](https://github.com/zetlen/outmute/issues/33)) ([6bdc3d7](https://github.com/zetlen/outmute/commit/6bdc3d7f8f5fa179f17c0ec5415b7e8c0a1e1d7f))

## [2.2.0](https://github.com/zetlen/outmute/compare/v2.1.2...v2.2.0) (2026-08-11)


### Features

* **config:** switch config file format to TOML ([#26](https://github.com/zetlen/outmute/issues/26)) ([7cf4c22](https://github.com/zetlen/outmute/commit/7cf4c22ee6217ca0b8d680e00cdfd1de241202a9)), closes [#14](https://github.com/zetlen/outmute/issues/14)
* **install:** add a PowerShell installer for Windows ([#30](https://github.com/zetlen/outmute/issues/30)) ([9efbc5c](https://github.com/zetlen/outmute/commit/9efbc5c248832783e03ea65e089970e298db661f)), closes [#28](https://github.com/zetlen/outmute/issues/28)
* **web:** link to GitHub repo in footer ([#32](https://github.com/zetlen/outmute/issues/32)) ([275bc67](https://github.com/zetlen/outmute/commit/275bc676104d1c689f01bb622f306a25c1194ba8)), closes [#31](https://github.com/zetlen/outmute/issues/31)


### Bug Fixes

* **lefthook:** skip git-lfs hooks since outmute doesn't use LFS ([#29](https://github.com/zetlen/outmute/issues/29)) ([e06a296](https://github.com/zetlen/outmute/commit/e06a296237a34af5bff0158fcefcaf6b15e8354d)), closes [#21](https://github.com/zetlen/outmute/issues/21)

## [2.1.2](https://github.com/zetlen/outmute/compare/v2.1.1...v2.1.2) (2026-08-11)


### Bug Fixes

* **skill:** ask for the CSV path instead of hunting the filesystem ([#24](https://github.com/zetlen/outmute/issues/24)) ([411ea15](https://github.com/zetlen/outmute/commit/411ea152e27b00f6ce6d9ead04700474c5ab6c61))

## [2.1.1](https://github.com/zetlen/outmute/compare/v2.1.0...v2.1.1) (2026-08-11)


### Bug Fixes

* **cli:** make --install-skill work from compiled binaries ([#22](https://github.com/zetlen/outmute/issues/22)) ([4f6e863](https://github.com/zetlen/outmute/commit/4f6e863e8565206787bc71e9aa36b067dca3e259))

## [2.1.0](https://github.com/zetlen/outmute/compare/v2.0.1...v2.1.0) (2026-08-11)


### Features

* **fonts:** split the typeface setting into heading and body slots ([#18](https://github.com/zetlen/outmute/issues/18)) ([1ebf866](https://github.com/zetlen/outmute/commit/1ebf866dcc4856612f772c0e85f20b8c1b5e6b04))

## [2.0.1](https://github.com/zetlen/outmute/compare/v2.0.0...v2.0.1) (2026-08-11)


### Bug Fixes

* drop pass-with-no-tests now that colocated tests exist ([#10](https://github.com/zetlen/outmute/issues/10)) ([b98b5cb](https://github.com/zetlen/outmute/commit/b98b5cb19fff9413cd00fec7256435f2f30c30a1)), closes [#4](https://github.com/zetlen/outmute/issues/4)
