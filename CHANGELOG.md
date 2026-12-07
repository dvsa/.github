# Changelog

## [7.2.0](https://github.com/dvsa/.github/compare/v7.1.1...v7.2.0) (2026-12-07)


### Features

* **terraform:** add shared version-file reader ([#142](https://github.com/dvsa/.github/issues/142)) ([7661d4e](https://github.com/dvsa/.github/commit/7661d4e0fb016ac989667ae7466270afa75be47e))


### Bug Fixes

* install Terraform in static workflows ([#139](https://github.com/dvsa/.github/issues/139)) ([eb84d00](https://github.com/dvsa/.github/commit/eb84d00e57d7e8baf888b889b5348cf641992313))


### Miscellaneous

* **terraform:** upgrade composites to setup-terraform v4 ([#141](https://github.com/dvsa/.github/issues/141)) ([b43b78d](https://github.com/dvsa/.github/commit/b43b78d1a7d437b1deb3d2665593c68c2cdbe7d2))

## [7.1.1](https://github.com/dvsa/.github/compare/v7.1.0...v7.1.1) (2026-11-27)


### Bug Fixes

* **terraform-static:** install Terraform before fmt check ([#133](https://github.com/dvsa/.github/issues/133)) ([093dd80](https://github.com/dvsa/.github/commit/093dd80ad48bb513ffeeaeae69756b27e1201324))

## [7.1.0](https://github.com/dvsa/.github/compare/v7.0.0...v7.1.0) (2026-11-10)


### Features

* add reusable workflows to update SSM parameter and restart ECS container ([#130](https://github.com/dvsa/.github/issues/130)) ([4dceea6](https://github.com/dvsa/.github/commit/4dceea66509d2d67333605ed24093fe66bfa0508))

## [7.0.0](https://github.com/dvsa/.github/compare/v6.2.0...v7.0.0) (2026-10-27)


### ⚠ BREAKING CHANGES

* use the project's .nvmrc when no node-version is given ([#127](https://github.com/dvsa/.github/issues/127))

### Features

* use the project's .nvmrc when no node-version is given ([#127](https://github.com/dvsa/.github/issues/127)) ([09cae38](https://github.com/dvsa/.github/commit/09cae381562e364de9b3c7a5f39f539aa6915423))


### Miscellaneous

* add .editorconfig ([#111](https://github.com/dvsa/.github/issues/111)) ([eb60cbf](https://github.com/dvsa/.github/commit/eb60cbfb68d1f8ffdb57766004c9fc4d01044c46))
* prepare v7 for release ([#129](https://github.com/dvsa/.github/issues/129)) ([452757a](https://github.com/dvsa/.github/commit/452757a8817db11fd79c1edfa7f600ab8e2614c2))


### Build System

* **deps:** bump actions/setup-java from 5 to 6 ([#121](https://github.com/dvsa/.github/issues/121)) ([41d9225](https://github.com/dvsa/.github/commit/41d9225d583e8837d52cc20ae12745352edfbd52))

## [6.2.0](https://github.com/dvsa/.github/compare/v6.1.2...v6.2.0) (2026-09-17)


### Features

* update cache action to latest ([#125](https://github.com/dvsa/.github/issues/125)) ([75be4c6](https://github.com/dvsa/.github/commit/75be4c649de7603ee0d0e3ebada9a8d4b61dec31))
* update graphql-action to latest ([#124](https://github.com/dvsa/.github/issues/124)) ([0405a84](https://github.com/dvsa/.github/commit/0405a84f1ee58df6f7683952af4b204274f607ee))

## [6.1.2](https://github.com/dvsa/.github/compare/v6.1.1...v6.1.2) (2026-09-08)


### Bug Fixes

* conventional commits workflow ([#122](https://github.com/dvsa/.github/issues/122)) ([f980d21](https://github.com/dvsa/.github/commit/f980d21d822a8db9a946259fb7cdc5b0df5293a8))

## [6.1.1](https://github.com/dvsa/.github/compare/v6.1.0...v6.1.1) (2026-08-19)


### Miscellaneous

* bump surefire-report-summary action and test workflow to Node 24 ([#98](https://github.com/dvsa/.github/issues/98)) ([a226fa5](https://github.com/dvsa/.github/commit/a226fa52aa83be9007b7c068cd22bf3b81afc929))

## [6.1.0](https://github.com/dvsa/.github/compare/v6.0.0...v6.1.0) (2026-08-18)


### Features

* make maven step optional ([#118](https://github.com/dvsa/.github/issues/118)) ([c0033c8](https://github.com/dvsa/.github/commit/c0033c818828a377779a55e6c0bb77584125ecf7))

## [6.0.0](https://github.com/dvsa/.github/compare/v5.3.0...v6.0.0) (2026-08-12)


### ⚠ BREAKING CHANGES

* update upload and download artifact actions to latest ([#109](https://github.com/dvsa/.github/issues/109))
* update setup-node action to latest ([#106](https://github.com/dvsa/.github/issues/106))
* update cache action to latest ([#107](https://github.com/dvsa/.github/issues/107))
* update configure-aws-credentials action to latest ([#104](https://github.com/dvsa/.github/issues/104))
* Use latest versions ([#105](https://github.com/dvsa/.github/issues/105))
* update checkout action to latest ([#102](https://github.com/dvsa/.github/issues/102))

### Features

* update cache action to latest ([#107](https://github.com/dvsa/.github/issues/107)) ([cd4376d](https://github.com/dvsa/.github/commit/cd4376d2da470ad1c9dede211bb2f7cd1af3b891))
* update checkout action to latest ([#102](https://github.com/dvsa/.github/issues/102)) ([cf66f6e](https://github.com/dvsa/.github/commit/cf66f6e938a7549370e13f1b6aa63d63bbb46788))
* update configure-aws-credentials action to latest ([#104](https://github.com/dvsa/.github/issues/104)) ([46c8078](https://github.com/dvsa/.github/commit/46c80788e650a39579364f7a1170dec3abb7a741))
* update setup-node action to latest ([#106](https://github.com/dvsa/.github/issues/106)) ([f74c186](https://github.com/dvsa/.github/commit/f74c186aa2da201c75c684b4efa9d28900f6ad05))
* update upload and download artifact actions to latest ([#109](https://github.com/dvsa/.github/issues/109)) ([60784bf](https://github.com/dvsa/.github/commit/60784bf9234fc195aa8c0d8401b7089f7f09d536))
* Use latest versions ([#105](https://github.com/dvsa/.github/issues/105)) ([57cdcc3](https://github.com/dvsa/.github/commit/57cdcc3ac1c22794feffade93d930109cfff6796))


### Miscellaneous

* Prepare v6 for release ([#108](https://github.com/dvsa/.github/issues/108)) ([378869d](https://github.com/dvsa/.github/commit/378869d09e09d666f1c487ae1d5487b65aae556d))


### Build System

* **deps:** bump 1arp/create-a-file-action from 0.4.5 to 0.4.6 ([#116](https://github.com/dvsa/.github/issues/116)) ([863384f](https://github.com/dvsa/.github/commit/863384fee6db412e9246ce0964baa6ae3ce6cdc9))
* **deps:** bump actions/setup-java from 4 to 5 ([#115](https://github.com/dvsa/.github/issues/115)) ([72819e2](https://github.com/dvsa/.github/commit/72819e2488bccc6fa16c06e11d588112901ba39f))
* **deps:** bump github/codeql-action from 2 to 4 ([#113](https://github.com/dvsa/.github/issues/113)) ([53722da](https://github.com/dvsa/.github/commit/53722da9b49fbe632bb42317154c12e9320d9bca))
* **deps:** bump googleapis/release-please-action from 4 to 5 ([#112](https://github.com/dvsa/.github/issues/112)) ([b880f3d](https://github.com/dvsa/.github/commit/b880f3d7d78e944d423451fa3f834f3a4e90c3b3))
* **deps:** bump terraform-linters/setup-tflint from 4 to 6 ([#117](https://github.com/dvsa/.github/issues/117)) ([f1c4077](https://github.com/dvsa/.github/commit/f1c407727bf8569fd3c7bd2f3bb9981f49bd4728))
* **deps:** bump tj-actions/changed-files from 45 to 47 ([#114](https://github.com/dvsa/.github/issues/114)) ([a28df4f](https://github.com/dvsa/.github/commit/a28df4fe74491b02a0c919d01f454c3636b93d49))


### Continuous Integration

* setup dependabot ([#110](https://github.com/dvsa/.github/issues/110)) ([d92ee4e](https://github.com/dvsa/.github/commit/d92ee4e9b11d693bf7db33e26c36268b602bacf5))

## [5.3.0](https://github.com/dvsa/.github/compare/v5.2.0...v5.3.0) (2026-08-10)


### Features

* update references to latest major ([#101](https://github.com/dvsa/.github/issues/101)) ([f6d4d75](https://github.com/dvsa/.github/commit/f6d4d754f1017c80a7df7f18b6687edde534b16e))


### Bug Fixes

* Release Please configuration ([#99](https://github.com/dvsa/.github/issues/99)) ([12960c8](https://github.com/dvsa/.github/commit/12960c8c987034e65121510b845f81ffa525f85a))

## [5.2.0](https://github.com/dvsa/.github/compare/v5.1.0...v5.2.0) (2026-05-14)


### Features

* remove empty line in README.md ([#96](https://github.com/dvsa/.github/issues/96)) ([e5c5262](https://github.com/dvsa/.github/commit/e5c5262eb26d4fb73db130c31057f0bbdff043ee))

## [5.1.0](https://github.com/dvsa/.github/compare/v5.0.11...v5.1.0) (2026-05-13)


### Features

* setup release please ([#93](https://github.com/dvsa/.github/issues/93)) ([db31872](https://github.com/dvsa/.github/commit/db318726e17cd58ea0cc9f73fdc60d80866db0a5))
