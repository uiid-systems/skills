# Changelog

## [0.4.1](https://github.com/uiid-systems/skills/compare/v0.4.0...v0.4.1) (2026-12-19)


### Bug Fixes

* **uiid:** open the project graph on narrow terminals ([36a65c8](https://github.com/uiid-systems/skills/commit/36a65c8320e11368b3e78f41df23536f5231705f))
* **uiid:** open the project graph on narrow terminals ([874b293](https://github.com/uiid-systems/skills/commit/874b293674f14fad22c4677a1e3cfad1d25c71a6))
* **uiid:** report a pane that cannot be shown and cover the narrow layout ([2d0de5f](https://github.com/uiid-systems/skills/commit/2d0de5fc3e12a02b955e5301be3c04b29154ab4f))

## [0.4.0](https://github.com/uiid-systems/skills/compare/v0.3.2...v0.4.0) (2026-12-19)


### ⚠ BREAKING CHANGES

* **uiid:** review and build without the agent-skills plugin ([#21](https://github.com/uiid-systems/skills/issues/21))
* **uiid:** uiid:build-linear-project is now uiid:build-project, uiid:create-profile is removed, and .claude/uiid.yml is no longer read.

### Features

* **uiid:** rename the Linear project skills to build-project and graph-project and drop the repo profile ([#20](https://github.com/uiid-systems/skills/issues/20)) ([9ed348a](https://github.com/uiid-systems/skills/commit/9ed348a527be714f7943348fbccc6d89853adc78))
* **uiid:** review and build without the agent-skills plugin ([#21](https://github.com/uiid-systems/skills/issues/21)) ([d1ff9b3](https://github.com/uiid-systems/skills/commit/d1ff9b341e197bff91a484c8e8342eb4e483d802))

## [0.3.2](https://github.com/uiid-systems/skills/compare/v0.3.1...v0.3.2) (2026-12-19)


### Features

* **uiid:** add a skill that creates a repo profile ([d2c7f84](https://github.com/uiid-systems/skills/commit/d2c7f841b7120fdbf4c8794b8f5fb7b6f8aac0cd))
* **uiid:** add a skill that creates a repo profile ([b1195cf](https://github.com/uiid-systems/skills/commit/b1195cfe9b6c8ef9516bc52e820e4a75660b9bb9))


### Bug Fixes

* **uiid:** close gaps in how create-profile repairs a profile ([b7c551c](https://github.com/uiid-systems/skills/commit/b7c551cb522bbd2bf5fc86d58d351d34184e4e04))

## [0.3.1](https://github.com/uiid-systems/skills/compare/v0.3.0...v0.3.1) (2026-12-19)


### Features

* **uiid:** build a single milestone of a Linear project ([b1cf56b](https://github.com/uiid-systems/skills/commit/b1cf56b0c34d99b6cafedeb3d0f4eacfe254c3a2))
* **uiid:** build a single milestone of a Linear project ([f0c4a04](https://github.com/uiid-systems/skills/commit/f0c4a04c7e75057efb7fc300945d053ed09982bc))


### Bug Fixes

* **uiid:** confirm a milestone matched only by its order ([045b39b](https://github.com/uiid-systems/skills/commit/045b39b76604213351ba55c2f355a9cde6ce5bb6))
* **uiid:** confirm a milestone matched only by its order ([9eeff94](https://github.com/uiid-systems/skills/commit/9eeff94be9869378a7f62f9e4482b6a853ba2425))

## [0.3.0](https://github.com/uiid-systems/skills/compare/v0.2.1...v0.3.0) (2026-11-25)


### ⚠ BREAKING CHANGES

* **uiid:** invoke /uiid:build-linear-project instead of /uiid:build-project, and add a .claude/uiid.yml profile to the repo first.

### Features

* **uiid:** draft a profile for a repo that has none before building ([b08a4d5](https://github.com/uiid-systems/skills/commit/b08a4d58c2982e08a11dbe0d825bae96a43a8611))
* **uiid:** draft a profile for a repo that has none before building ([fa0ad82](https://github.com/uiid-systems/skills/commit/fa0ad8286c17fa0ff8eeaa7d7f3a2ec937651690))
* **uiid:** rename build-project to build-linear-project and read repo rules from a profile ([40bed6b](https://github.com/uiid-systems/skills/commit/40bed6b72eeb7fa232c47c63ae9cc15b090d3793))


### Bug Fixes

* **uiid:** describe the plugin without naming one repo ([3c82379](https://github.com/uiid-systems/skills/commit/3c8237935ad315e3751be58dc8061d8308234607))

## [0.2.1](https://github.com/uiid-systems/skills/compare/v0.2.0...v0.2.1) (2026-11-25)


### Features

* **uiid:** let triage-findings read any posted review and the repo's tests ([40bdd38](https://github.com/uiid-systems/skills/commit/40bdd384cbda688e0a341ced5ff79a1b6381c54d))

## [0.2.0](https://github.com/uiid-systems/skills/compare/v0.1.0...v0.2.0) (2026-11-25)


### ⚠ BREAKING CHANGES

* **uiid:** invoke /uiid:graph-linear-project instead of /uiid:graph-project.

### Features

* **uiid:** add a local mode to review-pr with one shared comment format ([cb082ed](https://github.com/uiid-systems/skills/commit/cb082edebc77e6c8fb22f10c67ef66ac69782dfc))
* **uiid:** add a local mode to review-pr with one shared comment format ([95b401b](https://github.com/uiid-systems/skills/commit/95b401b383c1cdfadfbd2ba8660fcf7eaf9e8994))
* **uiid:** rename graph-project to graph-linear-project ([8a011c3](https://github.com/uiid-systems/skills/commit/8a011c37ec480baf7162bc0de1e262aa11bb4e29))

## 0.1.0 (2026-11-25)


### Continuous Integration

* **repo:** add release-please and cut v0.1.0 ([a551a2d](https://github.com/uiid-systems/skills/commit/a551a2dd3f0adb51a303d8d02da4605b8369458e))
