# Changelog

## [1.6.1](https://github.com/ministryofjustice/devsecops-actions/compare/v1.6.0...v1.6.1) (2026-12-14)


### Bug Fixes

* **deps:** reduce development dependency vulnerabilities ([#295](https://github.com/ministryofjustice/devsecops-actions/issues/295)) ([74ec8f1](https://github.com/ministryofjustice/devsecops-actions/commit/74ec8f1fc7c940d60308af5b2591705dacff5d70))
* **deps:** resolve Scorecard vulnerability findings ([#294](https://github.com/ministryofjustice/devsecops-actions/issues/294)) ([d00b30c](https://github.com/ministryofjustice/devsecops-actions/commit/d00b30c58615576cc1c818d885f90ed4d290ffcf))
* **deps:** update axios to 1.21.1 and rebuild bundle ([#288](https://github.com/ministryofjustice/devsecops-actions/issues/288)) ([704502c](https://github.com/ministryofjustice/devsecops-actions/commit/704502ccd1f8a68454632187ef2d4687f9fd36d7))
* **deps:** update vulnerable commitlint dependencies ([#292](https://github.com/ministryofjustice/devsecops-actions/issues/292)) ([7c86f22](https://github.com/ministryofjustice/devsecops-actions/commit/7c86f22a3428052e84e0f4713368fd5a48d24f97))
* **deps:** update vulnerable development dependencies ([#293](https://github.com/ministryofjustice/devsecops-actions/issues/293)) ([880a961](https://github.com/ministryofjustice/devsecops-actions/commit/880a9611981c657552cd2d55127d3a9aeadc2251))
* **deps:** upgrade renovate to address critical vulnerabilities ([#290](https://github.com/ministryofjustice/devsecops-actions/issues/290)) ([38b314c](https://github.com/ministryofjustice/devsecops-actions/commit/38b314c738cdb8a440b16fa4b0e1e4ec662bb458))

## [1.6.0](https://github.com/ministryofjustice/devsecops-actions/compare/v1.5.0...v1.6.0) (2026-04-29)


### Features

* **224:** added always() ([#228](https://github.com/ministryofjustice/devsecops-actions/issues/228)) ([1bbb075](https://github.com/ministryofjustice/devsecops-actions/commit/1bbb075a85db86bf878878bd170f21a895896d9d))
* **224:** update dependency-review-action ([#234](https://github.com/ministryofjustice/devsecops-actions/issues/234)) ([a600477](https://github.com/ministryofjustice/devsecops-actions/commit/a600477f79bedf31163091fad08150ab8b0b5be0))
* **parallel:** parallel SCA steps execution ([#236](https://github.com/ministryofjustice/devsecops-actions/issues/236)) ([79b9f7c](https://github.com/ministryofjustice/devsecops-actions/commit/79b9f7c4bd0d3cb85d4f7a289a515a666d38322e))


### Bug Fixes

* **205:** added yarn and node audit arguments ([#210](https://github.com/ministryofjustice/devsecops-actions/issues/210)) ([b19ee3b](https://github.com/ministryofjustice/devsecops-actions/commit/b19ee3bbc4c501e5c71f01edc67e90587c57c093))
* **alert-56:** pin safe-chain-test in bash script - slsa.yml ([#196](https://github.com/ministryofjustice/devsecops-actions/issues/196)) ([34a192f](https://github.com/ministryofjustice/devsecops-actions/commit/34a192f8802a705d53e2a1aa882de483e5d20f34))
* **commit:** remove redundant checkout ([#200](https://github.com/ministryofjustice/devsecops-actions/issues/200)) ([07d5768](https://github.com/ministryofjustice/devsecops-actions/commit/07d5768889c79128d82c07c00418df3ef66b4453))
* **exclusion:** remove axios from exclusion list ([#237](https://github.com/ministryofjustice/devsecops-actions/issues/237)) ([b68f065](https://github.com/ministryofjustice/devsecops-actions/commit/b68f06598355021511df55a612610e7deda935df))
* **GHSA-xq3m-2v4x-88gg:** updated renovate npm package ([#219](https://github.com/ministryofjustice/devsecops-actions/issues/219)) ([877a668](https://github.com/ministryofjustice/devsecops-actions/commit/877a6683738d4643f16c2c306e908bb5ef5487c2))
* **pnpm-audit:** added disable-pnpm-audit argument ([#217](https://github.com/ministryofjustice/devsecops-actions/issues/217)) ([6f6b291](https://github.com/ministryofjustice/devsecops-actions/commit/6f6b2913e021ced3d7561961771909e823b9fc89))

## [1.5.0](https://github.com/ministryofjustice/devsecops-actions/compare/v1.4.0...v1.5.0) (2026-04-09)

### Features

- **10-sca-slsa:** add SLSA check ([#176](https://github.com/ministryofjustice/devsecops-actions/issues/176)) ([4cd163b](https://github.com/ministryofjustice/devsecops-actions/commit/4cd163be7859cd130800d6719d925318826038ea))
- **10:** SLSA action update ([#178](https://github.com/ministryofjustice/devsecops-actions/issues/178)) ([e3c63a5](https://github.com/ministryofjustice/devsecops-actions/commit/e3c63a5986ea6e7d57d38b7f72e5b8cf08dc7020))
- **185:** added node-version-file support ([#186](https://github.com/ministryofjustice/devsecops-actions/issues/186)) ([805c9da](https://github.com/ministryofjustice/devsecops-actions/commit/805c9da24fe7083e24b8435a626463b25951d278))
- **deps:** update actions/create-github-app-token action to v3 ([#153](https://github.com/ministryofjustice/devsecops-actions/issues/153)) ([732eafa](https://github.com/ministryofjustice/devsecops-actions/commit/732eafab5bd77c754ed1e2e5892f12b7a3451431))
- **deps:** update actions/upload-artifact action to v7 ([#152](https://github.com/ministryofjustice/devsecops-actions/issues/152)) ([c483c09](https://github.com/ministryofjustice/devsecops-actions/commit/c483c097be69d1ff79df6e3f1dffa5e6b6a1fbd3))
- **deps:** update pre-commit hook ministryofjustice/devsecops-hooks to v1.6.0 ([#162](https://github.com/ministryofjustice/devsecops-actions/issues/162)) ([be464b9](https://github.com/ministryofjustice/devsecops-actions/commit/be464b9bc7bca7f959a55e5c5afe206fd3eaeb97))
- **deps:** update renovate: github-actions ([#145](https://github.com/ministryofjustice/devsecops-actions/issues/145)) ([0ee15f7](https://github.com/ministryofjustice/devsecops-actions/commit/0ee15f79ebcf8703dd8b64473276b1d0b81c37ae))
- **github:** codeql query pack ([#193](https://github.com/ministryofjustice/devsecops-actions/issues/193)) ([41b6f62](https://github.com/ministryofjustice/devsecops-actions/commit/41b6f62a7e6b54124d82164769e8d60115b1df4f))
- **npm-cache:** enable npm caching in CI ([#159](https://github.com/ministryofjustice/devsecops-actions/issues/159)) ([5eb2a5a](https://github.com/ministryofjustice/devsecops-actions/commit/5eb2a5ac8cc28b5d33e7c36c6963b44db5f78118))

### Bug Fixes

- **gitattribute:** removed safe-chain-\* from .gitattribute ([#189](https://github.com/ministryofjustice/devsecops-actions/issues/189)) ([9401414](https://github.com/ministryofjustice/devsecops-actions/commit/9401414c182f56a7d62b30660098cde52359c31d))

## [1.4.0](https://github.com/ministryofjustice/devsecops-actions/compare/v1.3.0...v1.4.0) (2026-02-26)

### Features

- **100-github-repo:** eslint checks ([#101](https://github.com/ministryofjustice/devsecops-actions/issues/101)) ([0cc6bf3](https://github.com/ministryofjustice/devsecops-actions/commit/0cc6bf3d13b627714c2a12447894bb5b8519b867))
- **100-github-scan:** latest build ([#106](https://github.com/ministryofjustice/devsecops-actions/issues/106)) ([582b43a](https://github.com/ministryofjustice/devsecops-actions/commit/582b43adf072ef7d15af8e33e78a6997509e25b0))
- **100-github:** github archival repository scan ([#104](https://github.com/ministryofjustice/devsecops-actions/issues/104)) ([bd0e7ec](https://github.com/ministryofjustice/devsecops-actions/commit/bd0e7ec506118a2c3a567c887dc3d4e1398ffc49))
- **100-github:** github archival repository scan CLI ([bd0e7ec](https://github.com/ministryofjustice/devsecops-actions/commit/bd0e7ec506118a2c3a567c887dc3d4e1398ffc49))
- **114:** new inputs sca workflow ([#115](https://github.com/ministryofjustice/devsecops-actions/issues/115)) ([3e9745e](https://github.com/ministryofjustice/devsecops-actions/commit/3e9745e3fadc4a3ed17e715e86dd017f153a6528))
- **125-commit-validation:** added commit validation ([#126](https://github.com/ministryofjustice/devsecops-actions/issues/126)) ([6bc0d6e](https://github.com/ministryofjustice/devsecops-actions/commit/6bc0d6edd646d61efbdf4650943a73c0329dc3b1))
- **88-min-age:** add min-age to dependencies ([#89](https://github.com/ministryofjustice/devsecops-actions/issues/89)) ([25e4e6c](https://github.com/ministryofjustice/devsecops-actions/commit/25e4e6cb037f9558e5f6182abc34bcf4c1463125))
- **92-cruft-update:** cruft autoupdate action ([#93](https://github.com/ministryofjustice/devsecops-actions/issues/93)) ([833d116](https://github.com/ministryofjustice/devsecops-actions/commit/833d116f0aa88d474e005dfb24adb09d551dacd6))
- **94-renovate:** updated renovate configuration with schedules ([#95](https://github.com/ministryofjustice/devsecops-actions/issues/95)) ([01551a8](https://github.com/ministryofjustice/devsecops-actions/commit/01551a8bc057499a88f0231d62f7677eca91d372))
- **94-renovate:** updated renovate configuration with schedules ([#97](https://github.com/ministryofjustice/devsecops-actions/issues/97)) ([7610919](https://github.com/ministryofjustice/devsecops-actions/commit/761091931de3d903297423c9fc0c100a574069a1))
- **github-archive:** pinned to correct SHA commit and updated documentation ([#108](https://github.com/ministryofjustice/devsecops-actions/issues/108)) ([1635a54](https://github.com/ministryofjustice/devsecops-actions/commit/1635a5498c7c3a01a533c4249c42a4987e6a0eed))
- **readme:** updated readme ([#110](https://github.com/ministryofjustice/devsecops-actions/issues/110)) ([c63171f](https://github.com/ministryofjustice/devsecops-actions/commit/c63171f8a2ed7855875da04cced4af690ab62de3))

### Bug Fixes

- **96-renovate:** fixed renovate configuration ([#99](https://github.com/ministryofjustice/devsecops-actions/issues/99)) ([f61d7e6](https://github.com/ministryofjustice/devsecops-actions/commit/f61d7e6eab5919a88f79d14ef01770b855179963))
- **GHSA-38c4-r59v-3vqw:** updated to 14.1.1 ([#113](https://github.com/ministryofjustice/devsecops-actions/issues/113)) ([b526312](https://github.com/ministryofjustice/devsecops-actions/commit/b5263128db61367785a01d8e841c828f4447805c))
- **hash:** updated hash ([#120](https://github.com/ministryofjustice/devsecops-actions/issues/120)) ([2a30e9a](https://github.com/ministryofjustice/devsecops-actions/commit/2a30e9a70be413b55b325207b4cbddf5f05d29f0))
- **renovate:** added renovate to package.json ([#117](https://github.com/ministryofjustice/devsecops-actions/issues/117)) ([53b8d81](https://github.com/ministryofjustice/devsecops-actions/commit/53b8d817efc8172b998f3f357e1f94bc3f51af66))
- **renovate:** update renovate version ([#122](https://github.com/ministryofjustice/devsecops-actions/issues/122)) ([03584c4](https://github.com/ministryofjustice/devsecops-actions/commit/03584c49c5095d52721315564bb6b5cfeae86fb1))
- **sca-input:** dependency-check-suppression-file argument ([#118](https://github.com/ministryofjustice/devsecops-actions/issues/118)) ([ed5f0cc](https://github.com/ministryofjustice/devsecops-actions/commit/ed5f0ccf80ccb6628639b29882d9ec3b0281ce44))

## [1.3.0](https://github.com/ministryofjustice/devsecops-actions/compare/v1.2.0...v1.3.0) (2026-01-21)

### Features

- **10-sca-codeql:** added CodeQL to SCA action ([#29](https://github.com/ministryofjustice/devsecops-actions/issues/29)) ([ef75571](https://github.com/ministryofjustice/devsecops-actions/commit/ef755713387840fdf560bdfa734bfbc10fe92505))
- **10-sca-docker:** abstract steps ([#36](https://github.com/ministryofjustice/devsecops-actions/issues/36)) ([9693710](https://github.com/ministryofjustice/devsecops-actions/commit/96937106ea5c53ada8df8317c8bf7f25bc06430f))
- **10-sca-owasp:** added owasp dependency check ([#35](https://github.com/ministryofjustice/devsecops-actions/issues/35)) ([c210b12](https://github.com/ministryofjustice/devsecops-actions/commit/c210b12f1bd77564cee5c5f5c7306cd63dc89867))
- **10-sca-sbom:** add SBOM generation ([#43](https://github.com/ministryofjustice/devsecops-actions/issues/43)) ([561edc5](https://github.com/ministryofjustice/devsecops-actions/commit/561edc5f835c9a2c2d71f3f8b62fd89dd97d3176))
- **10-sca:** added OSSF scan ([#40](https://github.com/ministryofjustice/devsecops-actions/issues/40)) ([5186b13](https://github.com/ministryofjustice/devsecops-actions/commit/5186b131f37675057794aa09ec83811f9685b6ec))
- **10-sca:** docker image SBOM generation ([#50](https://github.com/ministryofjustice/devsecops-actions/issues/50)) ([c9550fe](https://github.com/ministryofjustice/devsecops-actions/commit/c9550fe864b914e9339f875e911c1a29355085d8))
- **10-sca:** trufflehog scan ([#32](https://github.com/ministryofjustice/devsecops-actions/issues/32)) ([4811594](https://github.com/ministryofjustice/devsecops-actions/commit/48115941ff3a62a8ef9dfbf0dc761b96453411af))

### Bug Fixes

- **59-allow-private-repositories:** allow private repositories ([#61](https://github.com/ministryofjustice/devsecops-actions/issues/61)) ([c14501d](https://github.com/ministryofjustice/devsecops-actions/commit/c14501d4d2798d1422be86e14d2bb20743468ae9))
- **hash:** sbom script execution ([#72](https://github.com/ministryofjustice/devsecops-actions/issues/72)) ([8e88918](https://github.com/ministryofjustice/devsecops-actions/commit/8e88918398c7aa5c0b496844e2af3917f49ed252))
- **hash:** updated to stable hash ([#68](https://github.com/ministryofjustice/devsecops-actions/issues/68)) ([04d0595](https://github.com/ministryofjustice/devsecops-actions/commit/04d0595db59fef4ee3d7f6c35575d13c58a5f628))
- **recursive:** moved one level up ([#65](https://github.com/ministryofjustice/devsecops-actions/issues/65)) ([6579119](https://github.com/ministryofjustice/devsecops-actions/commit/6579119e5278e26654aac244c1dd0693bb2dfef8))

## [1.2.0](https://github.com/ministryofjustice/devsecops-actions/compare/v1.1.0...v1.2.0) (2025-12-29)

### Features

- **10-sca:** added moj central secret scanning ([#22](https://github.com/ministryofjustice/devsecops-actions/issues/22)) ([0b3f4ac](https://github.com/ministryofjustice/devsecops-actions/commit/0b3f4ac24b5d9c672abd29529ecc990c3adf5a24))

### Bug Fixes

- **sca:** update to v1.1.0 ([#20](https://github.com/ministryofjustice/devsecops-actions/issues/20)) ([1ead3ca](https://github.com/ministryofjustice/devsecops-actions/commit/1ead3ca5ee18d10570b98c123a7d45ba881b2f79))

## [1.1.0](https://github.com/ministryofjustice/devsecops-actions/compare/v1.0.0...v1.1.0) (2025-12-29)

### Features

- **10-sca:** add SCA actions ([8ede862](https://github.com/ministryofjustice/devsecops-actions/commit/8ede86215b0cfd8619e71a2de5a34e626d76b52d))
- **10-sca:** add SCA actions ([e296053](https://github.com/ministryofjustice/devsecops-actions/commit/e296053d49b466916c386930b537ab37c6efc1a4))
- **10-sca:** add SCA actions ([8969573](https://github.com/ministryofjustice/devsecops-actions/commit/8969573dae1df43e6f86b3966c71362604f6863a))
- **10-sca:** add SCA actions ([a64b413](https://github.com/ministryofjustice/devsecops-actions/commit/a64b413d175ce9a54df615cd60f2463d157facfa))
- **10-sca:** add SCA actions ([6a8a9b1](https://github.com/ministryofjustice/devsecops-actions/commit/6a8a9b1473d19014451c69024105a5d00630b818))
- **10-sca:** add SCA actions ([0e7a7ad](https://github.com/ministryofjustice/devsecops-actions/commit/0e7a7ad1d316a6570ca4c5aedae6a11f06e0a755))
- **10-sca:** add SCA actions ([fab9273](https://github.com/ministryofjustice/devsecops-actions/commit/fab92731d4d865b6ca2d24226b314babf6d1887f))
- **10-sca:** add SCA actions ([eeb7493](https://github.com/ministryofjustice/devsecops-actions/commit/eeb7493d3fba66d11019697fcd2c51402ae57e20))
- **10-sca:** add SCA actions ([65aa7b9](https://github.com/ministryofjustice/devsecops-actions/commit/65aa7b9485daa1ac218c2893c9a22e4ff47c5946))
- **10-sca:** add SCA actions ([#12](https://github.com/ministryofjustice/devsecops-actions/issues/12)) ([1e99225](https://github.com/ministryofjustice/devsecops-actions/commit/1e99225ddc0faa60ba9be97c453ec172395cd4a0))
- **10-sca:** updated documentation ([cd27697](https://github.com/ministryofjustice/devsecops-actions/commit/cd27697d88fc61243e54e6aa6761b8a25ec478ce))
- **dependency-workflow:** updated hash ([8398980](https://github.com/ministryofjustice/devsecops-actions/commit/8398980548b6e38755f8b9cd9e4e2447d59766e6))

### Bug Fixes

- **10-sca:** added repositories attribute to renovate ([#13](https://github.com/ministryofjustice/devsecops-actions/issues/13)) ([a2c9fe5](https://github.com/ministryofjustice/devsecops-actions/commit/a2c9fe513afa45f3d9259347a0172e1177d231c6))
- **53-integrate:** integrate MoJ SCA action ([#14](https://github.com/ministryofjustice/devsecops-actions/issues/14)) ([ec539d4](https://github.com/ministryofjustice/devsecops-actions/commit/ec539d49082ca1872df350bb96d06a1acee7eeca))
- **53-integrate:** remove workflow_dispatch ([3b98831](https://github.com/ministryofjustice/devsecops-actions/commit/3b98831098fbc80390bd9c531f4b9e29c6d22a62))
- **dependency-workflow:** updated hash ([9d49428](https://github.com/ministryofjustice/devsecops-actions/commit/9d494285c6893013d8ead1b25cd2d3a59387cbac))
- **non-pull-request:** updated sca action to default to base branch ([#18](https://github.com/ministryofjustice/devsecops-actions/issues/18)) ([4f675df](https://github.com/ministryofjustice/devsecops-actions/commit/4f675df755725aebc1048eb76fc966e1985ab665))
- **workflow:** remove workflow_dispatch ([53f16f5](https://github.com/ministryofjustice/devsecops-actions/commit/53f16f57995bca9ddd38a39375d63f8cfe73d507))

## 1.0.0 (2025-12-23)

### Features

- **52-dependency:** added dependency review configuration file input ([5bf6f21](https://github.com/ministryofjustice/devsecops-actions/commit/5bf6f21b29cf1ed4fbf57379b9e7b22d23378a8a))
