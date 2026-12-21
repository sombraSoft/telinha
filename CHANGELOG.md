# Changelog

## [0.9.2](https://github.com/sombraSoft/telinha/compare/v0.9.1...v0.9.2) (2026-12-21)


### Bug Fixes

* **deps:** update go to v1.27.3 ([#103](https://github.com/sombraSoft/telinha/issues/103)) ([be63951](https://github.com/sombraSoft/telinha/commit/be63951512292f99987c128148e76e53d1e6eb45))
* **deps:** update go to v1.27.5 ([#120](https://github.com/sombraSoft/telinha/issues/120)) ([efa55ea](https://github.com/sombraSoft/telinha/commit/efa55ea7fb1a1ad855fbbc020b5fa26ffa1b1a5d))

## [0.9.1](https://github.com/sombraSoft/telinha/compare/v0.9.0...v0.9.1) (2026-10-12)


### Bug Fixes

* admit the whole server when ROLE_ID is [@everyone](https://github.com/everyone) ([#97](https://github.com/sombraSoft/telinha/issues/97)) ([dc30822](https://github.com/sombraSoft/telinha/commit/dc3082243d62824b3b2212b5d310740cd94eebc5))

## [0.9.0](https://github.com/sombraSoft/telinha/compare/v0.8.0...v0.9.0) (2026-10-08)


### Features

* name the page after the room, opt-in watching, about section ([#95](https://github.com/sombraSoft/telinha/issues/95)) ([19e209c](https://github.com/sombraSoft/telinha/commit/19e209ccc69c8889f10da2eca58891f6ce66a76a))

## [0.8.0](https://github.com/sombraSoft/telinha/compare/v0.7.0...v0.8.0) (2026-10-08)


### Features

* card says who is in the room, and the page tells a person's streams apart ([#50](https://github.com/sombraSoft/telinha/issues/50)) ([76bdc91](https://github.com/sombraSoft/telinha/commit/76bdc9149a5404ce30ee5407418c3b90ca83302d))
* the plain doctor shows phone test rows like the terminal UI ([#59](https://github.com/sombraSoft/telinha/issues/59)) ([37f5061](https://github.com/sombraSoft/telinha/commit/37f5061577c2d325e8ec7f56847a9007daf09d5c))


### Bug Fixes

* **deps:** update dependency caddyserver/caddy to v2.11.7 ([#81](https://github.com/sombraSoft/telinha/issues/81)) ([dc0894a](https://github.com/sombraSoft/telinha/commit/dc0894a8da096a9d94eb5944109c3a1eac7a0bc7))
* **deps:** update go to v1.27.1 ([#84](https://github.com/sombraSoft/telinha/issues/84)) ([aa56352](https://github.com/sombraSoft/telinha/commit/aa56352a07ddffab0caa3f37d646e0f93ae630d0))
* name the group after its gate role when GROUP_NAME is unset ([#71](https://github.com/sombraSoft/telinha/issues/71)) ([07cc6b5](https://github.com/sombraSoft/telinha/commit/07cc6b509613764d4b01c1aaba808b89be546a6d))
* say Discord server or machine instead of a bare server in setup and doctor ([#72](https://github.com/sombraSoft/telinha/issues/72)) ([02993d5](https://github.com/sombraSoft/telinha/commit/02993d5da3d1c1082bede91feb5ee41fdff870b7))
* the stats overlay says via TURN or to LiveKit ([#67](https://github.com/sombraSoft/telinha/issues/67)) ([ae1ae8a](https://github.com/sombraSoft/telinha/commit/ae1ae8a03d499e0df236b61d94ce7f0861a8e592))

## [0.7.0](https://github.com/sombraSoft/telinha/compare/v0.6.0...v0.7.0) (2026-10-07)


### Features

* home installs get HTTPS without ports 80 and 443 ([#33](https://github.com/sombraSoft/telinha/issues/33)) ([572080d](https://github.com/sombraSoft/telinha/commit/572080d37c707f8878f8a33765d6ee9b4dfaee9a))
* LiveKit Cloud media and TURN over TLS on port 443 ([#35](https://github.com/sombraSoft/telinha/issues/35)) ([d5c4c0e](https://github.com/sombraSoft/telinha/commit/d5c4c0efb790ac511b4797e52925971f7dd830db))
* native binaries, setup wizard, doctor and self-update ([#30](https://github.com/sombraSoft/telinha/issues/30)) ([eb8f1c8](https://github.com/sombraSoft/telinha/commit/eb8f1c8f669b9c4c5cd2454b6233067de251164d))
* run telinha as one supervised service with rendered configs ([#29](https://github.com/sombraSoft/telinha/issues/29)) ([d18269f](https://github.com/sombraSoft/telinha/commit/d18269f2bc4618deb94a97af3a109d529426bef3))
* terminal UI for setup and doctor ([#36](https://github.com/sombraSoft/telinha/issues/36)) ([e4b1a30](https://github.com/sombraSoft/telinha/commit/e4b1a303b73b099671d4405f67929420e6d07296))
* Windows tray icon and SignPath code signing ([#34](https://github.com/sombraSoft/telinha/issues/34)) ([8751771](https://github.com/sombraSoft/telinha/commit/8751771755e9d9b107f4ab0d16aa5cf117cc7b52))

## [0.6.0](https://github.com/sombraSoft/telinha/compare/v0.5.1...v0.6.0) (2026-10-05)


### Features

* **web:** add the Telinha mascot ([#27](https://github.com/sombraSoft/telinha/issues/27)) ([a4d6317](https://github.com/sombraSoft/telinha/commit/a4d63179344db1eef553c6309a2d74ac21b63a8f))

## [0.5.1](https://github.com/sombraSoft/telinha/compare/v0.5.0...v0.5.1) (2026-10-03)


### Bug Fixes

* **server:** use the server nickname in the room ([#25](https://github.com/sombraSoft/telinha/issues/25)) ([a65ae11](https://github.com/sombraSoft/telinha/commit/a65ae11082697720c39811779bbdab162e41406b))

## [0.5.0](https://github.com/sombraSoft/telinha/compare/v0.5.0-rc.1...v0.5.0) (2026-10-03)


### Bug Fixes

* **server:** take the room avatar from the member directory ([#23](https://github.com/sombraSoft/telinha/issues/23)) ([75f6042](https://github.com/sombraSoft/telinha/commit/75f6042f9517665baa6c13b70fa2d9996eb89df3))

## [0.5.0-rc.1](https://github.com/sombraSoft/telinha/compare/v0.4.0...v0.5.0-rc.1) (2026-10-03)


### Features

* room page refresh (settings menu, share dock and modal, member list) ([#21](https://github.com/sombraSoft/telinha/issues/21)) ([508198d](https://github.com/sombraSoft/telinha/commit/508198d37f7e13aaa8f8057dc08cf5f5690e538a))

## [0.4.0](https://github.com/sombraSoft/telinha/compare/v0.3.1...v0.4.0) (2026-10-03)


### ⚠ BREAKING CHANGES

* rename the slash command /tela to /telinha ([#19](https://github.com/sombraSoft/telinha/issues/19))

### Features

* rename the slash command /tela to /telinha ([#19](https://github.com/sombraSoft/telinha/issues/19)) ([5a3f34a](https://github.com/sombraSoft/telinha/commit/5a3f34a3c0abc896ed8796481b9807609731f6d9))

## [0.3.1](https://github.com/sombraSoft/telinha/compare/v0.3.0...v0.3.1) (2026-10-03)


### Bug Fixes

* **server:** log why a login failed and keep logs across deploys ([#17](https://github.com/sombraSoft/telinha/issues/17)) ([af2c823](https://github.com/sombraSoft/telinha/commit/af2c8238cfeb0f6d67ec9c83ed1cc80fa1fd784f))

## [0.3.0](https://github.com/sombraSoft/telinha/compare/v0.3.0-rc.1...v0.3.0) (2026-10-03)


### Documentation

* note the channel permissions the live card needs ([#15](https://github.com/sombraSoft/telinha/issues/15)) ([8a8d826](https://github.com/sombraSoft/telinha/commit/8a8d826a1e0bf9c58b934e33a973c6deb49c054a))

## [0.3.0-rc.1](https://github.com/sombraSoft/telinha/compare/v0.2.0...v0.3.0-rc.1) (2026-10-03)


### Features

* /tela rooms close themselves and keep their card live ([#13](https://github.com/sombraSoft/telinha/issues/13)) ([640f7ab](https://github.com/sombraSoft/telinha/commit/640f7ab3779ba818a22493550748c400eb2ff9d9))

## [0.2.0](https://github.com/sombraSoft/telinha/compare/v0.2.0-rc.1...v0.2.0) (2026-10-02)


### Documentation

* explain codec choice and the HEVC frame crop ([#11](https://github.com/sombraSoft/telinha/issues/11)) ([c32019b](https://github.com/sombraSoft/telinha/commit/c32019b0eb5e9410baaa57ef647377e989f7b670))

## [0.2.0-rc.1](https://github.com/sombraSoft/telinha/compare/v0.1.1...v0.2.0-rc.1) (2026-10-02)


### Features

* Bun-native server and Svelte 5 room page ([#7](https://github.com/sombraSoft/telinha/issues/7)) ([a15bb6b](https://github.com/sombraSoft/telinha/commit/a15bb6b1a8c96abf0097ed8625076071b4358492))

## [0.1.1](https://github.com/sombraSoft/telinha/compare/v0.1.0...v0.1.1) (2026-10-02)


### Bug Fixes

* **deploy:** refresh host scripts after a deploy ([#5](https://github.com/sombraSoft/telinha/issues/5)) ([4825604](https://github.com/sombraSoft/telinha/commit/4825604cd0a788d9285cabb86e9675bde8953a1e))
* **deploy:** silence tela-pin status when nothing is pinned ([#4](https://github.com/sombraSoft/telinha/issues/4)) ([0287940](https://github.com/sombraSoft/telinha/commit/028794079e00381dd07762bc0f4856101030e93b))

## 0.1.0 (2026-10-02)


### Features

* telinha repo with CI, GHCR images and pull-based CD ([df3e504](https://github.com/sombraSoft/telinha/commit/df3e504061bc150e51d6bd6d558c6eaf6c1f9312))


### Miscellaneous Chores

* restart versioning at 0.1.0 ([e552232](https://github.com/sombraSoft/telinha/commit/e552232e84761765ceed7dfbe83f7354ab2ec5ac))
