# Changelog

All notable changes to milpa/desktop-app are documented here. This project adheres to
[Semantic Versioning](https://semver.org/) and [Keep a Changelog](https://keepachangelog.com/).

## [0.55.1](https://github.com/getmilpa/desktop-app/compare/v0.55.0...v0.55.1) (2026-12-16)


### Bug Fixes

* the default endpoint is a placeholder, not a lab machine's name (greenhouse evidence/1144) ([#111](https://github.com/getmilpa/desktop-app/issues/111)) ([ebb4747](https://github.com/getmilpa/desktop-app/commit/ebb4747276b644d3b71424d1f3370e1ff47b89f5))

## [0.55.0](https://github.com/getmilpa/desktop-app/compare/v0.54.0...v0.55.0) (2026-09-07)


### ⚠ BREAKING CHANGES

* this package is abandoned in favour of milpa/agent-workspace. Every Milpa\DesktopApp\ class is Milpa\AgentWorkspace\. See UPGRADING.md.

### Miscellaneous Chores

* renamed to milpa/agent-workspace ([#108](https://github.com/getmilpa/desktop-app/issues/108)) ([5aad3c2](https://github.com/getmilpa/desktop-app/commit/5aad3c28e8cebb1cf43d2a7a419a5715b61e0d4a))

## [0.54.0](https://github.com/getmilpa/desktop-app/compare/v0.53.1...v0.54.0) (2026-09-07)


### Features

* the Settings action declares that it does not save ([#106](https://github.com/getmilpa/desktop-app/issues/106)) ([b17181c](https://github.com/getmilpa/desktop-app/commit/b17181c4cc8717b9730619b30e4691b2c23ba388))

## [0.53.1](https://github.com/getmilpa/desktop-app/compare/v0.53.0...v0.53.1) (2026-09-07)


### Bug Fixes

* the live endpoint receives the principal the gate left on the request ([#104](https://github.com/getmilpa/desktop-app/issues/104)) ([6b9f394](https://github.com/getmilpa/desktop-app/commit/6b9f394bcc3876a6144db28ad45ed49de3e52d70))

## [0.53.0](https://github.com/getmilpa/desktop-app/compare/v0.52.2...v0.53.0) (2026-09-06)


### Features

* the Desktop declares the components it brings ([#102](https://github.com/getmilpa/desktop-app/issues/102)) ([9d4958b](https://github.com/getmilpa/desktop-app/commit/9d4958b5ddf15f47608d9b6acde19b7f51f2a36e))

## [0.52.2](https://github.com/getmilpa/desktop-app/compare/v0.52.1...v0.52.2) (2026-09-06)


### Bug Fixes

* the Desktop's settings and session store live at the app root, never at the working directory ([#99](https://github.com/getmilpa/desktop-app/issues/99)) ([589e13b](https://github.com/getmilpa/desktop-app/commit/589e13b1d5ac8f6ae0219d92953f5924f6d07fb7))

## [0.52.1](https://github.com/getmilpa/desktop-app/compare/v0.52.0...v0.52.1) (2026-09-06)


### Bug Fixes

* the inbox reads the graph's name from the key the engine actually sends ([#97](https://github.com/getmilpa/desktop-app/issues/97)) ([a7013c2](https://github.com/getmilpa/desktop-app/commit/a7013c2afaa6e3c5880f9085f2ac0a3bbfe93733))

## [0.52.0](https://github.com/getmilpa/desktop-app/compare/v0.51.0...v0.52.0) (2026-09-06)


### Features

* the decisions inbox answers a declared graph, not only an agent's session ([#95](https://github.com/getmilpa/desktop-app/issues/95)) ([e4f9236](https://github.com/getmilpa/desktop-app/commit/e4f9236e1ac76fe3d9d2e57befb07424add3ee48))

## [0.51.0](https://github.com/getmilpa/desktop-app/compare/v0.50.0...v0.51.0) (2026-09-06)


### Features

* **views:** the Agent is composed inside the panel — the iframe of 0210 is deleted ([#93](https://github.com/getmilpa/desktop-app/issues/93)) ([acab135](https://github.com/getmilpa/desktop-app/commit/acab1358768124c8f2a229792ec0e7e727c6e63c))

## [0.50.0](https://github.com/getmilpa/desktop-app/compare/v0.49.0...v0.50.0) (2026-09-06)


### Features

* **views:** no behaviour left inline — the conversation, the composer, the turn and every screen are declared modules ([#91](https://github.com/getmilpa/desktop-app/issues/91)) ([ded9fef](https://github.com/getmilpa/desktop-app/commit/ded9fef495be757027f8db7e5aee829c7a739d02))

## [0.49.0](https://github.com/getmilpa/desktop-app/compare/v0.48.0...v0.49.0) (2026-09-06)


### Features

* **views:** the shell emits one runtime through LiveBoot, and eight surfaces become client modules ([#89](https://github.com/getmilpa/desktop-app/issues/89)) ([ec9a43c](https://github.com/getmilpa/desktop-app/commit/ec9a43c4b3fc138a0886d364d0263e7151c2dcdf))

## [0.48.0](https://github.com/getmilpa/desktop-app/compare/v0.47.0...v0.48.0) (2026-09-05)


### Features

* **desktop:** the Desktop as the admin's guest — embed mode and the Agent section ([#87](https://github.com/getmilpa/desktop-app/issues/87)) ([67fddfe](https://github.com/getmilpa/desktop-app/commit/67fddfe3998833b6668d9f2bd4368381fac2163d))

## [0.47.0](https://github.com/getmilpa/desktop-app/compare/v0.46.0...v0.47.0) (2026-09-05)


### Features

* **desktop:** the Desktop behind the same door — desktop.middleware, assets exempt, a shell that knows it was shut ([#85](https://github.com/getmilpa/desktop-app/issues/85)) ([835e629](https://github.com/getmilpa/desktop-app/commit/835e6295bcff0538153a48968525bd9e14515f68))

## [0.46.0](https://github.com/getmilpa/desktop-app/compare/v0.45.0...v0.46.0) (2026-09-04)


### Features

* composer commands — /goal, /mode, /help and user-invocable skills; the mode chip reaches the session ([#83](https://github.com/getmilpa/desktop-app/issues/83)) ([dd849a1](https://github.com/getmilpa/desktop-app/commit/dd849a101657e6369e6fd69a458ec3aaac15cbb7))

## [0.45.0](https://github.com/getmilpa/desktop-app/compare/v0.44.0...v0.45.0) (2026-09-04)


### Features

* the Desktop declares the Mercure hub it needs (StackProviderInterface) ([#81](https://github.com/getmilpa/desktop-app/issues/81)) ([f05a449](https://github.com/getmilpa/desktop-app/commit/f05a4494feda6c968b3d71db30699cb625a8418e))

## [0.44.0](https://github.com/getmilpa/desktop-app/compare/v0.43.0...v0.44.0) (2026-09-04)


### Features

* specialist agent roles, and a live preview of declared screens ([#79](https://github.com/getmilpa/desktop-app/issues/79)) ([b9c803e](https://github.com/getmilpa/desktop-app/commit/b9c803eccb81a423133437038b8296b2cee435af))

## [0.43.0](https://github.com/getmilpa/desktop-app/compare/v0.42.0...v0.43.0) (2026-09-04)


### Features

* a Skills surface — the skills the agent carries, and who may invoke each ([#77](https://github.com/getmilpa/desktop-app/issues/77)) ([dc9784d](https://github.com/getmilpa/desktop-app/commit/dc9784da6544f129dcd4897432c8d924da632e79))

## [0.42.0](https://github.com/getmilpa/desktop-app/compare/v0.41.0...v0.42.0) (2026-09-04)


### Features

* desktop polish — theme persists, inbox goes live, export shows the token budget, interrupted runs are flagged ([#75](https://github.com/getmilpa/desktop-app/issues/75)) ([773aa38](https://github.com/getmilpa/desktop-app/commit/773aa38da429f4ac28f09cc65232220ba3169856))

## [0.41.0](https://github.com/getmilpa/desktop-app/compare/v0.40.0...v0.41.0) (2026-09-04)


### Features

* the Decisions pane is a live cross-session inbox of parked questions ([#73](https://github.com/getmilpa/desktop-app/issues/73)) ([7a434eb](https://github.com/getmilpa/desktop-app/commit/7a434ebc23d342101e3f10e8fbda2d6c8a89af31))

## [0.40.0](https://github.com/getmilpa/desktop-app/compare/v0.39.0...v0.40.0) (2026-09-04)


### Features

* the Capabilities pane shows installed + available, and installs with a click ([#71](https://github.com/getmilpa/desktop-app/issues/71)) ([6a9ed93](https://github.com/getmilpa/desktop-app/commit/6a9ed93011f467865f52cd5d3428942068e0ee3f))

## [0.39.0](https://github.com/getmilpa/desktop-app/compare/v0.38.1...v0.39.0) (2026-09-04)


### Features

* conversation message pass — verdict rides the tool row, agent gets a system-toned bubble ([#70](https://github.com/getmilpa/desktop-app/issues/70)) ([06dc720](https://github.com/getmilpa/desktop-app/commit/06dc720fc846ed6700e25e61c5915eb3b787ce16))
* the thinking block breathes while the model reasons, then settles ([#68](https://github.com/getmilpa/desktop-app/issues/68)) ([e8802ac](https://github.com/getmilpa/desktop-app/commit/e8802ac14f29df4d794a1ff36fc4e93a9e710795))

## [0.38.1](https://github.com/getmilpa/desktop-app/compare/v0.38.0...v0.38.1) (2026-09-04)


### Bug Fixes

* the composer field is seamless inside its box — one border, one authority ([#66](https://github.com/getmilpa/desktop-app/issues/66)) ([6d32ac1](https://github.com/getmilpa/desktop-app/commit/6d32ac1ad172ec69761f8f8fe39ebaa7ff186a9b))

## [0.38.0](https://github.com/getmilpa/desktop-app/compare/v0.37.1...v0.38.0) (2026-09-04)


### Features

* the status bar shows the real provider token count, not an estimate ([#64](https://github.com/getmilpa/desktop-app/issues/64)) ([ac62a2c](https://github.com/getmilpa/desktop-app/commit/ac62a2c293216cb025ac967167e2e3e8a307de73))

## [0.37.1](https://github.com/getmilpa/desktop-app/compare/v0.37.0...v0.37.1) (2026-09-04)


### Bug Fixes

* the token counter shows a labeled estimate, not a frozen zero ([#62](https://github.com/getmilpa/desktop-app/issues/62)) ([faa54e7](https://github.com/getmilpa/desktop-app/commit/faa54e7aa0bd46cf828660565d73287a3b5d690e))

## [0.37.0](https://github.com/getmilpa/desktop-app/compare/v0.36.0...v0.37.0) (2026-09-04)


### Features

* legible tool calls + a result-claim message ([#60](https://github.com/getmilpa/desktop-app/issues/60)) ([220f6e6](https://github.com/getmilpa/desktop-app/commit/220f6e647ffdf5b0751a9c8e78332c7cc1b8c860))

## [0.36.0](https://github.com/getmilpa/desktop-app/compare/v0.35.0...v0.36.0) (2026-09-04)


### Features

* session counters are shared signals, projected live to every UI element ([#58](https://github.com/getmilpa/desktop-app/issues/58)) ([eb2ff6f](https://github.com/getmilpa/desktop-app/commit/eb2ff6f4eec6fe861a858c3b4ac2e972297fbbbc))

## [0.35.0](https://github.com/getmilpa/desktop-app/compare/v0.34.0...v0.35.0) (2026-09-04)


### Features

* the conversation is a component; minimalist composer with a token count ([#56](https://github.com/getmilpa/desktop-app/issues/56)) ([f174eb0](https://github.com/getmilpa/desktop-app/commit/f174eb028ea85fa6d3e00351058dbc627b5a8108))

## [0.34.0](https://github.com/getmilpa/desktop-app/compare/v0.33.0...v0.34.0) (2026-09-04)


### Features

* every conversation message is a Milpa Component (user, tool, task, system) ([#54](https://github.com/getmilpa/desktop-app/issues/54)) ([23cb7ec](https://github.com/getmilpa/desktop-app/commit/23cb7ec5b08de9db353b08e1ce9740289ad92e7c))

## [0.33.0](https://github.com/getmilpa/desktop-app/compare/v0.32.0...v0.33.0) (2026-09-04)


### Features

* the agent message is a component with foot tools (copy, regenerate) ([#52](https://github.com/getmilpa/desktop-app/issues/52)) ([e42ff9d](https://github.com/getmilpa/desktop-app/commit/e42ff9d16c0f8ea288f287918f95aa238bc87c35))

## [0.32.0](https://github.com/getmilpa/desktop-app/compare/v0.31.0...v0.32.0) (2026-09-04)


### Features

* the thinking block is a real Milpa Component (conversation-as-components arc) ([#50](https://github.com/getmilpa/desktop-app/issues/50)) ([5ecbe5e](https://github.com/getmilpa/desktop-app/commit/5ecbe5e3f66ee2cb9f3f5ef5f8479c3b7d9f8860))

## [0.31.0](https://github.com/getmilpa/desktop-app/compare/v0.30.0...v0.31.0) (2026-09-04)


### Features

* run agent turns over HTTP with a live, collapsible thinking block ([#48](https://github.com/getmilpa/desktop-app/issues/48)) ([0075eaa](https://github.com/getmilpa/desktop-app/commit/0075eaaf6a044e67dcd3a6ac9414337bc9130b03))

## [0.30.0](https://github.com/getmilpa/desktop-app/compare/v0.29.0...v0.30.0) (2026-09-03)


### Features

* the consent gate is a pure Milpa Component (shell migration complete) ([#46](https://github.com/getmilpa/desktop-app/issues/46)) ([2f8db42](https://github.com/getmilpa/desktop-app/commit/2f8db4210d513f396e1df9f1a43842b6bef38d94))

## [0.29.0](https://github.com/getmilpa/desktop-app/compare/v0.28.0...v0.29.0) (2026-09-03)


### Features

* the Context tab is a pure Milpa Component ([#44](https://github.com/getmilpa/desktop-app/issues/44)) ([6bd02fa](https://github.com/getmilpa/desktop-app/commit/6bd02fac6231b2bbb4a2824c419e2f199f81315f))

## [0.28.0](https://github.com/getmilpa/desktop-app/compare/v0.27.0...v0.28.0) (2026-09-03)


### Features

* the Activity tab is a pure Milpa Component ([#42](https://github.com/getmilpa/desktop-app/issues/42)) ([aad14fa](https://github.com/getmilpa/desktop-app/commit/aad14fa78619134b5ab6afb3b4c9f1b2621b43b9))

## [0.27.0](https://github.com/getmilpa/desktop-app/compare/v0.26.0...v0.27.0) (2026-09-03)


### Features

* the Work board is a pure Milpa Component ([#40](https://github.com/getmilpa/desktop-app/issues/40)) ([886b5ca](https://github.com/getmilpa/desktop-app/commit/886b5ca4da8a8e2a13395e69ed8e7f253dd33cb3))

## [0.26.0](https://github.com/getmilpa/desktop-app/compare/v0.25.0...v0.26.0) (2026-09-03)


### Features

* the main tablist is a pure Milpa Component ([#38](https://github.com/getmilpa/desktop-app/issues/38)) ([cda7189](https://github.com/getmilpa/desktop-app/commit/cda71899ab67fcae1c25adce69b97c1c1996f0d7))

## [0.25.0](https://github.com/getmilpa/desktop-app/compare/v0.24.0...v0.25.0) (2026-09-03)


### Features

* the topbar is a pure Milpa Component ([#36](https://github.com/getmilpa/desktop-app/issues/36)) ([c32f23d](https://github.com/getmilpa/desktop-app/commit/c32f23dd422f2319c723133a25b9ee605ce1b3f2))

## [0.24.0](https://github.com/getmilpa/desktop-app/compare/v0.23.0...v0.24.0) (2026-09-03)


### Features

* the sidebar is a pure Milpa Component ([#34](https://github.com/getmilpa/desktop-app/issues/34)) ([69bb6ff](https://github.com/getmilpa/desktop-app/commit/69bb6ff38b1e7c49cb2ae8104a9175d1dc819dfd))

## [0.23.0](https://github.com/getmilpa/desktop-app/compare/v0.22.0...v0.23.0) (2026-09-03)


### Features

* **live:** persistent, derived and linked signals in the Desktop ([#32](https://github.com/getmilpa/desktop-app/issues/32)) ([f56cf3f](https://github.com/getmilpa/desktop-app/commit/f56cf3f70bb227ae863184715daa42aad89b57d9))

## [0.22.0](https://github.com/getmilpa/desktop-app/compare/v0.21.0...v0.22.0) (2026-09-03)


### Features

* **live:** the composer mode and the topbar mode are one shared signal ([#30](https://github.com/getmilpa/desktop-app/issues/30)) ([290cda4](https://github.com/getmilpa/desktop-app/commit/290cda4cbcd28f0ee11bcf2a91991c27e7b3f269))

## [0.21.0](https://github.com/getmilpa/desktop-app/compare/v0.20.0...v0.21.0) (2026-09-03)


### Features

* **live:** the composer uses the framework's remote field runtime (no Desktop JS) ([#28](https://github.com/getmilpa/desktop-app/issues/28)) ([e1512cd](https://github.com/getmilpa/desktop-app/commit/e1512cdef20a214e005db559ef338a5f81a3dd0d))

## [0.20.0](https://github.com/getmilpa/desktop-app/compare/v0.19.0...v0.20.0) (2026-09-03)


### Features

* **live:** wire the composer to the live endpoint — blur validates and re-paints a sibling (end to end) ([#26](https://github.com/getmilpa/desktop-app/issues/26)) ([39103bb](https://github.com/getmilpa/desktop-app/commit/39103bb76e3c1233c1638b4fed7b897ed31422fd))

## [0.19.0](https://github.com/getmilpa/desktop-app/compare/v0.18.0...v0.19.0) (2026-09-03)


### Features

* **live:** the composer component emits before/after render events for plugins to extend ([#24](https://github.com/getmilpa/desktop-app/issues/24)) ([aa85104](https://github.com/getmilpa/desktop-app/commit/aa85104cb38dea2e471b107bc52445e51419cad1))

## [0.18.0](https://github.com/getmilpa/desktop-app/compare/v0.17.0...v0.18.0) (2026-09-03)


### Features

* **shell:** the composer field is a milpa/live component — Milpa Components as the UI substrate ([#22](https://github.com/getmilpa/desktop-app/issues/22)) ([684a04d](https://github.com/getmilpa/desktop-app/commit/684a04d7fa77ea638f38ad3b7e866fd53147a81f))

## [0.17.0](https://github.com/getmilpa/desktop-app/compare/v0.16.0...v0.17.0) (2026-09-03)


### Features

* **shell:** sticky composer, a typed message stream, real state, and session export ([#20](https://github.com/getmilpa/desktop-app/issues/20)) ([32464ad](https://github.com/getmilpa/desktop-app/commit/32464adb06cf615c99b8bcd08c4cde2d83f6ea9c))

## [0.16.0](https://github.com/getmilpa/desktop-app/compare/v0.15.0...v0.16.0) (2026-09-03)


### Features

* **shell:** wire the shell's interaction layer and brand it ([#18](https://github.com/getmilpa/desktop-app/issues/18)) ([157a8a2](https://github.com/getmilpa/desktop-app/commit/157a8a2e63a3e06c8b3ed6699bd3db2526da00bb))

## [0.15.0](https://github.com/getmilpa/desktop-app/compare/v0.14.0...v0.15.0) (2026-09-03)


### Features

* the composer's floating Context and Session panels (wireframe 3a, evidence/0485) ([2c13270](https://github.com/getmilpa/desktop-app/commit/2c13270caaef7b332a2b7b25f1e022c10830f2b0))

## [0.14.0](https://github.com/getmilpa/desktop-app/compare/v0.13.0...v0.14.0) (2026-09-03)


### Features

* work board drag-drop persists a card's new status to the session (evidence/0484) ([386b102](https://github.com/getmilpa/desktop-app/commit/386b102e98f9524f1a2e16a6cabb6285a3e9f06f))

## [0.13.0](https://github.com/getmilpa/desktop-app/compare/v0.12.0...v0.13.0) (2026-09-03)


### Features

* mutation and persistence — save settings, create sessions, round-trip to disk (evidence/0483) ([91a1a12](https://github.com/getmilpa/desktop-app/commit/91a1a12adeb87492a65c4c634389505ed2adb661))

## [0.12.0](https://github.com/getmilpa/desktop-app/compare/v0.11.0...v0.12.0) (2026-09-03)


### Features

* all wireframe screens on real data — Auth, Work board, Audit, sessions, counters (evidence/0482) ([c1e8519](https://github.com/getmilpa/desktop-app/commit/c1e85190fb2159c25127d5d5c6a010f7285155c6))

## [0.11.0](https://github.com/getmilpa/desktop-app/compare/v0.10.0...v0.11.0) (2026-09-03)


### Features

* the data seam — screens read real runtime data, and a Capabilities screen (evidence/0481) ([08f1700](https://github.com/getmilpa/desktop-app/commit/08f1700e3b03d93373b3eeee36d0fcfade639330))

## [0.10.0](https://github.com/getmilpa/desktop-app/compare/v0.9.0...v0.10.0) (2026-09-03)


### Features

* the Settings screen — same shell, mui components (wireframe 2c, evidence/0480) ([a96f41f](https://github.com/getmilpa/desktop-app/commit/a96f41f4b2ff2f7a0bbc77ebe718bf10e6eb23e6))

## [0.9.0](https://github.com/getmilpa/desktop-app/compare/v0.8.0...v0.9.0) (2026-09-03)


### Features

* implement the canonical Desktop wireframes with the real @milpa/design system (evidence/0479) ([5ed5120](https://github.com/getmilpa/desktop-app/commit/5ed5120b8f150ff6e6ae0b2217c4460682016226))

## [0.8.0](https://github.com/getmilpa/desktop-app/compare/v0.7.0...v0.8.0) (2026-09-03)


### Features

* the Milpa Desktop dashboard — the whole UI as reactive Milpa components (evidence/0478) ([e6312ff](https://github.com/getmilpa/desktop-app/commit/e6312ff46b98feee31dae77f0bc296ded2fbeff5))

## [0.7.0](https://github.com/getmilpa/desktop-app/compare/v0.6.0...v0.7.0) (2026-09-03)


### Features

* the consent gate as a reactive component — agent asks, human approves at a real origin (evidence/0477) ([8ad3547](https://github.com/getmilpa/desktop-app/commit/8ad35479e38fda033e09ca51aa29def8eedf52f9))

## [0.6.0](https://github.com/getmilpa/desktop-app/compare/v0.5.0...v0.6.0) (2026-09-03)


### Features

* the shell is a reactive renderer — a client component runtime driven by the live feed (evidence/0476) ([a302db6](https://github.com/getmilpa/desktop-app/commit/a302db68bb9f2de7ece5d633ee2516c901c66d77))

## [0.5.0](https://github.com/getmilpa/desktop-app/compare/v0.4.0...v0.5.0) (2026-09-03)


### Features

* wire the live feed to a Mercure hub — the poll is gone when a hub is configured (evidence/0475) ([599203a](https://github.com/getmilpa/desktop-app/commit/599203a9995e28f1f1892c743dd3760ab88adf96))

## [0.4.0](https://github.com/getmilpa/desktop-app/compare/v0.3.0...v0.4.0) (2026-09-03)


### Features

* the live feed is a continuous SSE stream, not short-poll (evidence/0473) ([769a3d6](https://github.com/getmilpa/desktop-app/commit/769a3d6914fcefa6f4712cdc741b0763153be575))

## [0.3.0](https://github.com/getmilpa/desktop-app/compare/v0.2.0...v0.3.0) (2026-09-03)


### Features

* a live event feed — plugins push shell changes to the browser over SSE ([dd5aba3](https://github.com/getmilpa/desktop-app/commit/dd5aba320beda47d5e7eb9d1276bb04a338e37b5))

## [0.2.0](https://github.com/getmilpa/desktop-app/compare/v0.1.1...v0.2.0) (2026-09-03)


### Features

* the shell is extensible — other plugins contribute UI through an event ([ac50b9b](https://github.com/getmilpa/desktop-app/commit/ac50b9b53900f454db9424041d0ace9182ecf212))

## [0.1.1](https://github.com/getmilpa/desktop-app/compare/v0.1.0...v0.1.1) (2026-09-03)


### Bug Fixes

* the plugin declares #[PluginMetadata] so the runtime can boot it ([b5361d5](https://github.com/getmilpa/desktop-app/commit/b5361d53346b6ef13240adfebd4b11d116718755))

## 0.1.0 (2026-09-03)


### Features

* milpa/desktop-app — a Milpa app serves its own shell (decisions/0188) ([4fb0e78](https://github.com/getmilpa/desktop-app/commit/4fb0e78c0447be35c466a4fa3722dc7d1d4c04c4))


### Miscellaneous Chores

* release milpa/desktop-app as 0.1.0 ([12a3598](https://github.com/getmilpa/desktop-app/commit/12a35986847c5a2bebc08595fe81ad97723df63d))

## [Unreleased]

### Added
- First slice (greenhouse decisions/0188): `DesktopAppPlugin` — a plugin that SERVES the app's own
  shell over HTTP at `GET /desktop`, so an Electron or browser host loads the UI at a real origin
  instead of a `file://` renderer. The served shell shares its origin with the app's `/webauthn/*`
  doors, so the passkey ceremony runs in-origin. `ShellController` serves the shell; the reactive
  event bus (websockets / milpa/mercure), the UI events other plugins hook, and the full renderer
  migration are the named arc.
