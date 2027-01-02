# Changelog

## [1.12.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.11.0...v1.12.0) (2027-01-02)


### Features

* **templates:** add pre-push test hook, parallel ci.yml, and pin action SHAs ([#56](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/56)) ([7de0cb8](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/7de0cb8bfded36fbebef59a7469d0583f5c812b6))

## [1.11.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.10.0...v1.11.0) (2027-01-01)


### Features

* register alejandrocuba/zorphdark-blog ([#49](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/49)) ([3adc11c](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/3adc11c55d38d2712d139aa9780f4fc3929049a4))

## [1.10.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.9.2...v1.10.0) (2026-12-30)


### Features

* **husky:** sync pre-commit hook with format:check and lint ([#47](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/47)) ([5d8d9db](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/5d8d9db6e4c838fb6a95eb731bd642ab1664caa3))

## [1.9.2](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.9.1...v1.9.2) (2026-12-29)


### Bug Fixes

* **ci:** serialize release-please and retry merge when checks pass ([#45](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/45)) ([08868cd](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/08868cd2f7c2ebe836b1e56dc345e4f815a028f3))

## [1.9.1](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.9.0...v1.9.1) (2026-12-29)


### Bug Fixes

* **templates:** use RELEASE_PLEASE_TOKEN for release-please auto-merge ([#43](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/43)) ([23069c7](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/23069c7f7e2f4a351e9ce1d4d938bbd639a16631))

## [1.9.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.8.0...v1.9.0) (2026-12-27)


### Features

* sync conventional-commit PR template to target repos ([#41](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/41)) ([ee42ba6](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/ee42ba6c60846db3a1bae5f2d418ba108a27462f))

## [1.8.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.7.0...v1.8.0) (2026-12-27)


### Features

* add marketalerts to target repos ([#38](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/38)) ([707dc08](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/707dc08e6ac3186f47cd02bbd96f9030dfaa1179))

## [1.7.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.6.0...v1.7.0) (2026-12-27)


### Features

* **ci:** auto-normalize branch-style PR titles in pr-title-check ([#36](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/36)) ([dcd0750](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/dcd0750565d866531d214de4dd1618fb430feadd))

## [1.6.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.5.2...v1.6.0) (2026-12-26)


### Features

* **templates:** add Level 1 PWA guidelines to core templates ([#34](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/34)) ([f11b6eb](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/f11b6eb5a74c1dcdfe5a67d90230a4d673e4f191))

## [1.5.2](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.5.1...v1.5.2) (2026-12-26)


### Bug Fixes

* keep .wrangler/Playwright ignores and dedupe pnpm-workspace header ([#32](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/32)) ([dff4660](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/dff46604a7cf05dfadbbfe8f4358a5fe4183cb3d))

## [1.5.1](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.5.0...v1.5.1) (2026-12-26)


### Bug Fixes

* ignore CHANGELOG.md in .prettierignore template ([#30](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/30)) ([4bbc69a](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/4bbc69afd29da7e2fe4f92950bec219137d0d8b7))

## [1.5.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.4.0...v1.5.0) (2026-12-25)


### Features

* **ci:** sync opt-in Lighthouse CI workflow and harden release-please ([#28](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/28)) ([b13637b](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/b13637b930ca6d5e4b3321e77f72e8064e65a44a))

## [1.4.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.3.1...v1.4.0) (2026-12-20)


### Features

* add angularidades-website to target repos ([#25](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/25)) ([8521b37](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/8521b3779bccf6ed0a8f0434464836a03cb41b98))

## [1.3.1](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.3.0...v1.3.1) (2026-12-09)

### Bug Fixes

- **ci:** fail on sync errors and notify via issue ([#22](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/22)) ([b7059a2](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/b7059a2a8439c29b75df7714e6363c5a470daaee))

## [1.3.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.2.2...v1.3.0) (2026-12-08)

### Features

- **templates:** add anti-slop design guardrails and compact core specs ([#20](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/20)) ([c5307df](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/c5307dfab429e790ca89781c6dc3c75f33a5a1fd))

## [1.2.2](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.2.1...v1.2.2) (2026-12-07)

### Bug Fixes

- **ci:** extend auto-merge polling window to 3 minutes ([#18](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/18)) ([8cf88ad](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/8cf88aded3a1130d75546a8605652674949dc00f))

## [1.2.1](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.2.0...v1.2.1) (2026-12-07)

### Bug Fixes

- **ci:** publish github release after auto-merging release pr ([#16](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/16)) ([b3e6b34](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/b3e6b34b59fdb027db9ba309950eb234d2a4e627))

## [1.2.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.1.1...v1.2.0) (2026-12-06)

### Features

- add zelenia-labs/marketwaves to target repositories ([3ec4606](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/3ec4606f21f9fb338736bc2172f52cf2be714559))

## [1.1.1](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.1.0...v1.1.1) (2026-09-13)

### Bug Fixes

- **ci:** restore default GITHUB_TOKEN authentication in release-please ([#10](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/10)) ([e860a88](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/e860a88838c0eb1ebde27cc290430e0b3194f811))

## [1.1.0](https://github.com/alejandrocuba/repo-scaffolding-sync/compare/v1.0.0...v1.1.0) (2026-09-07)

### Features

- add command safety and destructive action guardrails to agent p… ([#7](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/7)) ([af83778](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/af83778cc6816e4f989fa330502bc3a86218e3aa))
- add yolandasantacruz/saved-pwa to synchronized repositories ([#4](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/4)) ([fc0d138](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/fc0d13812e02c9cf1fb2c991d1d1efbc3cc9e42b))
- **ci:** add fault tolerance and summary reporting to repository synchronization ([3bc1947](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/3bc1947d04f5b6e5dbe9213b88fcf562aa7c7808))
- **ci:** implement dynamic matrix strategy for scaffolding synchroni… ([#6](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/6)) ([3311818](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/3311818b0e172adccaf69f970b9cdbfeb78a8854))

### Bug Fixes

- **ci:** add job-level permissions to release-please workflow ([#5](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/5)) ([18c15b9](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/18c15b9a6398c4fa7266282e7c6e58f828f7a225))
- **ci:** avoid pnpm action version conflict and watch sync workflow in paths ([e22bcbb](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/e22bcbbb9c85bf90cef3d1255bd70fa9a597e291))
- **ci:** use SYNC_TOKEN with fallback in release-please workflow ([#8](https://github.com/alejandrocuba/repo-scaffolding-sync/issues/8)) ([a4889b0](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/a4889b012cae646e7fc2948a699b4a0f574a7b72))

## 1.0.0 (2026-09-03)

### Features

- add alejandrocuba/angularidades-ops to synchronized repositories list ([a90083d](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/a90083d96147ba2cb8efd29aece33d990edea816))
- add CSS-First guidelines to AGENTS.core.md and renumber remaini… ([92dc50e](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/92dc50e2da8c8f38c83d388f5257937a21f73ef1))
- add CSS-First guidelines to AGENTS.core.md and renumber remaining sections ([f35e28d](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/f35e28d3eb4300c4904047a2a1b7c71f66876176))
- add support for merging pnpm-workspace.yaml files and update documentation templates ([e01a1b3](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/e01a1b3a1f880f47dc73356a85cc2d4374af303a))
- add zelenia-labs repository and sync token configuration ([b194a95](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/b194a95b194b1e753d1973379aa48b8048e46235))
- conditionally sync design system files and clean up README formatting ([7d93043](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/7d93043560ad0294c910870de53e35fcb18ed18d))
- enable pnpm monorepo file synchronization and update documentation accordingly ([5539465](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/5539465dc640188fc76a023ef81a63b44f9eef28))
- implement husky git hooks, add shared prettier configuration, and update documentation templates. ([e0e1038](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/e0e1038b89abba6f8ef57abcaf31a2c9cfb89ab0))
- initialize dynamic scaffolding templates with core design specs, agent protocols, and security configurations ([c31013f](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/c31013fd11ce66eb47c22ce48e577f289885acc8))
- integrate release-please and commitlint with husky hooks and PR title validation workflows ([081dd9e](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/081dd9e18f076d5bef9845c30370b47816cc60e4))
- require SYNC_TOKEN for repository cloning in GitHub Actions environments ([7d97475](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/7d974754091dcc3080b76c069ce31be1fc9d0786))
- support repository-specific authentication tokens via SYNC*TOKEN*&lt;OWNER&gt; environment variables ([32dbb73](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/32dbb738adb83e07e6636680352b496bcfb879b0))

### Bug Fixes

- **ci:** specify pnpm version in workflow and packageManager ([5734412](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/57344125d927d1f4fb70b0ea57853a3154d3b45c))
- dynamically detect and use the target repository's default branch for PR base configuration ([61a073f](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/61a073fb6183686e3509acf6f725deef023586fd))
- quote package names with scopes in pnpm workspace allowBuilds configuration ([ad6a031](https://github.com/alejandrocuba/repo-scaffolding-sync/commit/ad6a03101fc2f0fc1dfa0de85e3eee6679096abf))
