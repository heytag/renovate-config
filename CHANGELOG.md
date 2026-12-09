# Changelog

## [0.0.16](https://github.com/heytag/renovate-config/compare/v0.0.15...v0.0.16) (2026-12-09)


### Bug Fixes

* **composer:** ignore PHP platform requirement in lockfile updates ([#67](https://github.com/heytag/renovate-config/issues/67)) ([3bd3fb4](https://github.com/heytag/renovate-config/commit/3bd3fb40973b60b01344fd9e24fa13ffc863d9db))

## [0.0.15](https://github.com/heytag/renovate-config/compare/v0.0.14...v0.0.15) (2026-12-09)


### Features

* add customManagers regex preset for workflow version pinning ([347f4b3](https://github.com/heytag/renovate-config/commit/347f4b3bcb922a0d5a53bb21c255af5a212f2e98))
* add internalChecksFilter none, fix trivy-action lookup, enable v-tag prefix ([3cd4d2e](https://github.com/heytag/renovate-config/commit/3cd4d2e8323507019d2c3de90b5327acd91bedc0))
* add internalChecksFilter none, fix trivy-action lookup, enable v-tag prefix ([702d94a](https://github.com/heytag/renovate-config/commit/702d94a76aa36112316df7201a9deef9c800d382))
* **automerge:** extend automerge to bun and docker-compose managers ([5c2f75a](https://github.com/heytag/renovate-config/commit/5c2f75a8422eb4a0f893a27020f994dbf14501e6))
* **default:** auto-merge renovatebot/github-action immediately ([#62](https://github.com/heytag/renovate-config/issues/62)) ([2123670](https://github.com/heytag/renovate-config/commit/21236709c894e158cc829a3c62df9ee6f165386a))
* delay automerge by 3 days via minimumReleaseAge ([6b8126b](https://github.com/heytag/renovate-config/commit/6b8126b900493b4cf51e9eaa8e08c0b46a991c94))
* delay automerge by 3 days via minimumReleaseAge ([5ab3e67](https://github.com/heytag/renovate-config/commit/5ab3e678b2f280e8f82610235c7e9a0c40f8b7ad))
* **go:** group oTel/go-jose/golang.org/google.golang.org and enable gomodTidy globally ([#51](https://github.com/heytag/renovate-config/issues/51)) ([2a8da96](https://github.com/heytag/renovate-config/commit/2a8da96a8fb3bd1d09117c53a8be4fa251b971d8))
* initial Renovate runner and shared config preset ([1fec967](https://github.com/heytag/renovate-config/commit/1fec967a10b4cd4ae39d726b6196cd403e5eac99))
* **kirby:** group major updates into one PR and bump range constraint ([#59](https://github.com/heytag/renovate-config/issues/59)) ([b6f6b50](https://github.com/heytag/renovate-config/commit/b6f6b50fd6337e995a3c8c75abb5c1a2a6bc9f8c))
* **preset:** add Dockerfile ARG custom manager for registry-variable FROM lines ([5609320](https://github.com/heytag/renovate-config/commit/5609320cf60482b6848ea7ede1984ab83f26f26b))
* **preset:** add nextjs preset; activate vulnerability alerts ([#44](https://github.com/heytag/renovate-config/issues/44)) ([4834e99](https://github.com/heytag/renovate-config/commit/4834e99807d0e96a8f41ca998a0c498a9856a254))
* **preset:** auto-merge heytag/renovate-config updates immediately in all consuming repos ([0f48da6](https://github.com/heytag/renovate-config/commit/0f48da6be90b5836769e61029d6a2a549f0efe61))
* **preset:** auto-merge heytag/renovate-config updates immediately in all consuming repos ([#29](https://github.com/heytag/renovate-config/issues/29)) ([7e8a73e](https://github.com/heytag/renovate-config/commit/7e8a73e5c91cf6abcad43a11e202473d42535adf))
* **preset:** auto-rebase open PRs when base branch advances ([6a4e8b7](https://github.com/heytag/renovate-config/commit/6a4e8b7db3f2d3fc84b5370077c9f323b739ca78))
* **preset:** auto-rebase open PRs when base branch advances ([#36](https://github.com/heytag/renovate-config/issues/36)) ([3d54e54](https://github.com/heytag/renovate-config/commit/3d54e54c009ebab49bbe479caf3cfaaf265e4578))
* **presets:** add postgres, crowdsec, grafana presets; expand kirby with KQL ([2c37e3e](https://github.com/heytag/renovate-config/commit/2c37e3e27f80b1f212497ccb017846990c9f474f))
* **regex:** add custom manager for renovate-version -slim image pins ([d24448b](https://github.com/heytag/renovate-config/commit/d24448b76a017adee26fbeea3a352aa7db8ac65c))
* **regex:** add custom manager for renovate-version -slim image pins ([#55](https://github.com/heytag/renovate-config/issues/55)) ([b23953d](https://github.com/heytag/renovate-config/commit/b23953d03645cbac2a12401fd7b2b611531b8e1a))
* **renovate:** add versioning, semantic commits, dashboard, and sGTM schedule ([46fbc44](https://github.com/heytag/renovate-config/commit/46fbc44903391a4d6d95c11c0b6c46185edae4bf))
* **renovate:** add versioning, semantic commits, dashboard, and sGTM schedule ([9f832f2](https://github.com/heytag/renovate-config/commit/9f832f27d6352a69617058ce60e72922af407b73))
* **renovate:** enable gitSubmodules manager for claude-conventions sync ([a7efe89](https://github.com/heytag/renovate-config/commit/a7efe89e378a07fc7a3a30396f772c6f8fe4a371))
* **renovate:** enable gitSubmodules manager for claude-conventions sync ([36ddbaf](https://github.com/heytag/renovate-config/commit/36ddbaff28b84ebebdc7dfd253f96c8ae289e215))
* run daily with catch-all patch automerge ([d83f265](https://github.com/heytag/renovate-config/commit/d83f265c0d81d39d4bcb4cbe2bb63fffe28b6f02))
* run daily with catch-all patch automerge ([cc91af6](https://github.com/heytag/renovate-config/commit/cc91af6d5de32efb39e629ba965cce38dd709b4b))
* **terraform:** add terraform preset for infrastructure repos ([#52](https://github.com/heytag/renovate-config/issues/52)) ([1d18f26](https://github.com/heytag/renovate-config/commit/1d18f265496bb17f9da07e416d41d280eedadb9c))
* **terraform:** auto-merge minor/patch provider updates, keep major as manual ([#53](https://github.com/heytag/renovate-config/issues/53)) ([aa36aa5](https://github.com/heytag/renovate-config/commit/aa36aa596ca254610e879425d146e8fb7bfdbeca))
* track version pins in action.yml default values ([eb1d413](https://github.com/heytag/renovate-config/commit/eb1d4133b0d1cce78e391257132cb899913de1e6))
* track version pins in action.yml default values ([531cf27](https://github.com/heytag/renovate-config/commit/531cf27ef20377441fdb5052b2a5bb558b9d3797))


### Bug Fixes

* automerge only via Renovate after green checks ([5d7e04c](https://github.com/heytag/renovate-config/commit/5d7e04cee590e74de187cc2ef9f0047e3b9c06ba))
* automerge only via Renovate after green checks ([a1834a2](https://github.com/heytag/renovate-config/commit/a1834a272e78333999104ef6a961c2b9396e928c))
* **ci:** fix deprecated matchPackagePatterns, version mismatch, checkout@v4→v7 ([be1ead7](https://github.com/heytag/renovate-config/commit/be1ead7af1c95329efc1daad644631e42288d15e))
* **ci:** stop creating a duplicate v-prefixed tag on release ([8d5aa59](https://github.com/heytag/renovate-config/commit/8d5aa59cdbb8e442bebb75473f3e22b7e34ba600))
* **ci:** stop creating a duplicate v-prefixed tag on release ([d731ca0](https://github.com/heytag/renovate-config/commit/d731ca07bdc63fdbbede18c02161e2f6e3a61641))
* **ci:** switch Renovate to reusable workflow from ci-actions ([#64](https://github.com/heytag/renovate-config/issues/64)) ([301415d](https://github.com/heytag/renovate-config/commit/301415d8b845a7a524c45a7a88948a7249fd1e5c))
* **ci:** trigger validate on release-please branch pushes ([#20](https://github.com/heytag/renovate-config/issues/20)) ([7ddb913](https://github.com/heytag/renovate-config/commit/7ddb9134035e62d2c523dcc079b08d612e3bdd51))
* **ci:** update validate paths after moving configs to .github/ ([3ea7545](https://github.com/heytag/renovate-config/commit/3ea75452cc659dcd04ea2691eeefff0ea22afb31))
* **ci:** use --package renovate flag to resolve renovate-config-validator binary ([7b5e015](https://github.com/heytag/renovate-config/commit/7b5e01508d69fad625d502f26daf5329ba298dc1))
* **config:** disable minimumReleaseAge status check ([#31](https://github.com/heytag/renovate-config/issues/31)) ([24f2ad0](https://github.com/heytag/renovate-config/commit/24f2ad017f218f90da39c517e54f543aa2c0a6b9))
* **config:** remove deprecated gitSubmodules option (removed in Renovate v38+) ([0b20445](https://github.com/heytag/renovate-config/commit/0b2044509d7eb745a82b2b7222a99dffa0f99afd))
* **config:** strip renovate-config-v prefix in extractVersionTemplate; drop component from tags ([#21](https://github.com/heytag/renovate-config/issues/21)) ([8dd324b](https://github.com/heytag/renovate-config/commit/8dd324bad043c951c99cb8ecfbca34be0a1972d0))
* **docker:** ignore internal STACKIT base images, bump to 1.0.1 ([481b893](https://github.com/heytag/renovate-config/commit/481b893eec6876a8de9e94c0f0a89bcb4c05bda7))
* **docker:** ignore STACKIT registry for frankenphp-kirby-base, track via github-releases ([#66](https://github.com/heytag/renovate-config/issues/66)) ([a872faf](https://github.com/heytag/renovate-config/commit/a872faff3962cf0627a5c7b536e2eda3b4d28bbd))
* **preset:** unanchor base-image regex and disable dashboard autoclose ([3303c13](https://github.com/heytag/renovate-config/commit/3303c131c656aa3252a63538515a9366bbc1f2ea))
* **regex:** constrain workflow version match to semver-like values ([f0a633d](https://github.com/heytag/renovate-config/commit/f0a633df44f1d9288113288c436e3d3089b1da28))
* **regex:** exclude 'uses:' fields from workflow version manager ([445db85](https://github.com/heytag/renovate-config/commit/445db85013d1d274c1d8d46c5fbea4d9cf520344))
* **regex:** exclude 'uses:' fields from workflow version manager ([#38](https://github.com/heytag/renovate-config/issues/38)) ([0290b47](https://github.com/heytag/renovate-config/commit/0290b473448965ce8b103b12c7b93e4c304c5819))
* **regex:** remove slim custom manager — Renovate dropped -slim tags after v37 ([4d20d01](https://github.com/heytag/renovate-config/commit/4d20d01a4b1d648354b3377c3130b2b707cb4896))
* **regex:** remove slim custom manager ([#57](https://github.com/heytag/renovate-config/issues/57)) ([83ad63a](https://github.com/heytag/renovate-config/commit/83ad63a56d09a082aad6d22c713606de245adeb6))

## [0.0.13](https://github.com/heytag/renovate-config/compare/v0.0.12...v0.0.13) (2026-12-07)


### Features

* **default:** auto-merge renovatebot/github-action immediately ([#62](https://github.com/heytag/renovate-config/issues/62)) ([2123670](https://github.com/heytag/renovate-config/commit/21236709c894e158cc829a3c62df9ee6f165386a))

## [0.0.12](https://github.com/heytag/renovate-config/compare/v0.0.11...v0.0.12) (2026-12-07)


### Features

* **kirby:** group major updates into one PR and bump range constraint ([#59](https://github.com/heytag/renovate-config/issues/59)) ([b6f6b50](https://github.com/heytag/renovate-config/commit/b6f6b50fd6337e995a3c8c75abb5c1a2a6bc9f8c))

## [0.0.11](https://github.com/heytag/renovate-config/compare/v0.0.10...v0.0.11) (2026-12-03)


### Bug Fixes

* **regex:** remove slim custom manager — Renovate dropped -slim tags after v37 ([4d20d01](https://github.com/heytag/renovate-config/commit/4d20d01a4b1d648354b3377c3130b2b707cb4896))
* **regex:** remove slim custom manager ([#57](https://github.com/heytag/renovate-config/issues/57)) ([83ad63a](https://github.com/heytag/renovate-config/commit/83ad63a56d09a082aad6d22c713606de245adeb6))

## [0.0.10](https://github.com/heytag/renovate-config/compare/v0.0.9...v0.0.10) (2026-12-03)


### Features

* **regex:** add custom manager for renovate-version -slim image pins ([d24448b](https://github.com/heytag/renovate-config/commit/d24448b76a017adee26fbeea3a352aa7db8ac65c))
* **regex:** add custom manager for renovate-version -slim image pins ([#55](https://github.com/heytag/renovate-config/issues/55)) ([b23953d](https://github.com/heytag/renovate-config/commit/b23953d03645cbac2a12401fd7b2b611531b8e1a))

## [0.0.9](https://github.com/heytag/renovate-config/compare/v0.0.8...v0.0.9) (2026-12-02)


### Features

* **terraform:** auto-merge minor/patch provider updates, keep major as manual ([#53](https://github.com/heytag/renovate-config/issues/53)) ([aa36aa5](https://github.com/heytag/renovate-config/commit/aa36aa596ca254610e879425d146e8fb7bfdbeca))

## [0.0.8](https://github.com/heytag/renovate-config/compare/v0.0.7...v0.0.8) (2026-12-02)


### Features

* **go:** group oTel/go-jose/golang.org/google.golang.org and enable gomodTidy globally ([#51](https://github.com/heytag/renovate-config/issues/51)) ([2a8da96](https://github.com/heytag/renovate-config/commit/2a8da96a8fb3bd1d09117c53a8be4fa251b971d8))
* **presets:** add postgres, crowdsec, grafana presets; expand kirby with KQL ([2c37e3e](https://github.com/heytag/renovate-config/commit/2c37e3e27f80b1f212497ccb017846990c9f474f))
* **terraform:** add terraform preset for infrastructure repos ([#52](https://github.com/heytag/renovate-config/issues/52)) ([1d18f26](https://github.com/heytag/renovate-config/commit/1d18f265496bb17f9da07e416d41d280eedadb9c))

## [0.0.7](https://github.com/heytag/renovate-config/compare/v0.0.6...v0.0.7) (2026-11-29)


### Features

* **preset:** add nextjs preset; activate vulnerability alerts ([#44](https://github.com/heytag/renovate-config/issues/44)) ([4834e99](https://github.com/heytag/renovate-config/commit/4834e99807d0e96a8f41ca998a0c498a9856a254))

## [0.0.6](https://github.com/heytag/renovate-config/compare/v0.0.5...v0.0.6) (2026-11-17)


### Features

* **preset:** add Dockerfile ARG custom manager for registry-variable FROM lines ([5609320](https://github.com/heytag/renovate-config/commit/5609320cf60482b6848ea7ede1984ab83f26f26b))


### Bug Fixes

* **preset:** unanchor base-image regex and disable dashboard autoclose ([3303c13](https://github.com/heytag/renovate-config/commit/3303c131c656aa3252a63538515a9366bbc1f2ea))
* **regex:** constrain workflow version match to semver-like values ([f0a633d](https://github.com/heytag/renovate-config/commit/f0a633df44f1d9288113288c436e3d3089b1da28))
* **regex:** exclude 'uses:' fields from workflow version manager ([445db85](https://github.com/heytag/renovate-config/commit/445db85013d1d274c1d8d46c5fbea4d9cf520344))
* **regex:** exclude 'uses:' fields from workflow version manager ([#38](https://github.com/heytag/renovate-config/issues/38)) ([0290b47](https://github.com/heytag/renovate-config/commit/0290b473448965ce8b103b12c7b93e4c304c5819))

## [0.0.5](https://github.com/heytag/renovate-config/compare/v0.0.4...v0.0.5) (2026-11-03)


### Features

* **preset:** auto-rebase open PRs when base branch advances ([6a4e8b7](https://github.com/heytag/renovate-config/commit/6a4e8b7db3f2d3fc84b5370077c9f323b739ca78))
* **preset:** auto-rebase open PRs when base branch advances ([#36](https://github.com/heytag/renovate-config/issues/36)) ([3d54e54](https://github.com/heytag/renovate-config/commit/3d54e54c009ebab49bbe479caf3cfaaf265e4578))

## [0.0.4](https://github.com/heytag/renovate-config/compare/v0.0.3...v0.0.4) (2026-10-28)


### Bug Fixes

* **config:** disable minimumReleaseAge status check ([#31](https://github.com/heytag/renovate-config/issues/31)) ([24f2ad0](https://github.com/heytag/renovate-config/commit/24f2ad017f218f90da39c517e54f543aa2c0a6b9))

## [0.0.3](https://github.com/heytag/renovate-config/compare/v0.0.2...v0.0.3) (2026-10-28)


### Features

* **preset:** auto-merge heytag/renovate-config updates immediately in all consuming repos ([0f48da6](https://github.com/heytag/renovate-config/commit/0f48da6be90b5836769e61029d6a2a549f0efe61))
* **preset:** auto-merge heytag/renovate-config updates immediately in all consuming repos ([#29](https://github.com/heytag/renovate-config/issues/29)) ([7e8a73e](https://github.com/heytag/renovate-config/commit/7e8a73e5c91cf6abcad43a11e202473d42535adf))

## [0.0.2](https://github.com/heytag/renovate-config/compare/v0.0.1...v0.0.2) (2026-10-28)


### Features

* add customManagers regex preset for workflow version pinning ([347f4b3](https://github.com/heytag/renovate-config/commit/347f4b3bcb922a0d5a53bb21c255af5a212f2e98))
* add internalChecksFilter none, fix trivy-action lookup, enable v-tag prefix ([3cd4d2e](https://github.com/heytag/renovate-config/commit/3cd4d2e8323507019d2c3de90b5327acd91bedc0))
* add internalChecksFilter none, fix trivy-action lookup, enable v-tag prefix ([702d94a](https://github.com/heytag/renovate-config/commit/702d94a76aa36112316df7201a9deef9c800d382))
* **automerge:** extend automerge to bun and docker-compose managers ([5c2f75a](https://github.com/heytag/renovate-config/commit/5c2f75a8422eb4a0f893a27020f994dbf14501e6))
* delay automerge by 3 days via minimumReleaseAge ([6b8126b](https://github.com/heytag/renovate-config/commit/6b8126b900493b4cf51e9eaa8e08c0b46a991c94))
* delay automerge by 3 days via minimumReleaseAge ([5ab3e67](https://github.com/heytag/renovate-config/commit/5ab3e678b2f280e8f82610235c7e9a0c40f8b7ad))
* initial Renovate runner and shared config preset ([1fec967](https://github.com/heytag/renovate-config/commit/1fec967a10b4cd4ae39d726b6196cd403e5eac99))
* **renovate:** add versioning, semantic commits, dashboard, and sGTM schedule ([46fbc44](https://github.com/heytag/renovate-config/commit/46fbc44903391a4d6d95c11c0b6c46185edae4bf))
* **renovate:** add versioning, semantic commits, dashboard, and sGTM schedule ([9f832f2](https://github.com/heytag/renovate-config/commit/9f832f27d6352a69617058ce60e72922af407b73))
* **renovate:** enable gitSubmodules manager for claude-conventions sync ([a7efe89](https://github.com/heytag/renovate-config/commit/a7efe89e378a07fc7a3a30396f772c6f8fe4a371))
* **renovate:** enable gitSubmodules manager for claude-conventions sync ([36ddbaf](https://github.com/heytag/renovate-config/commit/36ddbaff28b84ebebdc7dfd253f96c8ae289e215))
* run daily with catch-all patch automerge ([d83f265](https://github.com/heytag/renovate-config/commit/d83f265c0d81d39d4bcb4cbe2bb63fffe28b6f02))
* run daily with catch-all patch automerge ([cc91af6](https://github.com/heytag/renovate-config/commit/cc91af6d5de32efb39e629ba965cce38dd709b4b))
* track version pins in action.yml default values ([eb1d413](https://github.com/heytag/renovate-config/commit/eb1d4133b0d1cce78e391257132cb899913de1e6))
* track version pins in action.yml default values ([531cf27](https://github.com/heytag/renovate-config/commit/531cf27ef20377441fdb5052b2a5bb558b9d3797))


### Bug Fixes

* automerge only via Renovate after green checks ([5d7e04c](https://github.com/heytag/renovate-config/commit/5d7e04cee590e74de187cc2ef9f0047e3b9c06ba))
* automerge only via Renovate after green checks ([a1834a2](https://github.com/heytag/renovate-config/commit/a1834a272e78333999104ef6a961c2b9396e928c))
* **ci:** fix deprecated matchPackagePatterns, version mismatch, checkout@v4→v7 ([be1ead7](https://github.com/heytag/renovate-config/commit/be1ead7af1c95329efc1daad644631e42288d15e))
* **ci:** stop creating a duplicate v-prefixed tag on release ([8d5aa59](https://github.com/heytag/renovate-config/commit/8d5aa59cdbb8e442bebb75473f3e22b7e34ba600))
* **ci:** stop creating a duplicate v-prefixed tag on release ([d731ca0](https://github.com/heytag/renovate-config/commit/d731ca07bdc63fdbbede18c02161e2f6e3a61641))
* **ci:** trigger validate on release-please branch pushes ([#20](https://github.com/heytag/renovate-config/issues/20)) ([7ddb913](https://github.com/heytag/renovate-config/commit/7ddb9134035e62d2c523dcc079b08d612e3bdd51))
* **ci:** update validate paths after moving configs to .github/ ([3ea7545](https://github.com/heytag/renovate-config/commit/3ea75452cc659dcd04ea2691eeefff0ea22afb31))
* **ci:** use --package renovate flag to resolve renovate-config-validator binary ([7b5e015](https://github.com/heytag/renovate-config/commit/7b5e01508d69fad625d502f26daf5329ba298dc1))
* **config:** remove deprecated gitSubmodules option (removed in Renovate v38+) ([0b20445](https://github.com/heytag/renovate-config/commit/0b2044509d7eb745a82b2b7222a99dffa0f99afd))
* **config:** strip renovate-config-v prefix in extractVersionTemplate; drop component from tags ([#21](https://github.com/heytag/renovate-config/issues/21)) ([8dd324b](https://github.com/heytag/renovate-config/commit/8dd324bad043c951c99cb8ecfbca34be0a1972d0))
* **docker:** ignore internal STACKIT base images, bump to 1.0.1 ([481b893](https://github.com/heytag/renovate-config/commit/481b893eec6876a8de9e94c0f0a89bcb4c05bda7))

## [1.3.1](https://github.com/heytag/renovate-config/compare/v1.3.0...v1.3.1) (2026-10-28)


### Bug Fixes

* **config:** strip renovate-config-v prefix in extractVersionTemplate; drop component from tags ([#21](https://github.com/heytag/renovate-config/issues/21)) ([8dd324b](https://github.com/heytag/renovate-config/commit/8dd324bad043c951c99cb8ecfbca34be0a1972d0))

## [1.3.0](https://github.com/heytag/renovate-config/compare/renovate-config-v1.2.0...renovate-config-v1.3.0) (2026-10-28)


### Features

* add customManagers regex preset for workflow version pinning ([347f4b3](https://github.com/heytag/renovate-config/commit/347f4b3bcb922a0d5a53bb21c255af5a212f2e98))
* add internalChecksFilter none, fix trivy-action lookup, enable v-tag prefix ([3cd4d2e](https://github.com/heytag/renovate-config/commit/3cd4d2e8323507019d2c3de90b5327acd91bedc0))
* add internalChecksFilter none, fix trivy-action lookup, enable v-tag prefix ([702d94a](https://github.com/heytag/renovate-config/commit/702d94a76aa36112316df7201a9deef9c800d382))
* **automerge:** extend automerge to bun and docker-compose managers ([5c2f75a](https://github.com/heytag/renovate-config/commit/5c2f75a8422eb4a0f893a27020f994dbf14501e6))
* delay automerge by 3 days via minimumReleaseAge ([6b8126b](https://github.com/heytag/renovate-config/commit/6b8126b900493b4cf51e9eaa8e08c0b46a991c94))
* delay automerge by 3 days via minimumReleaseAge ([5ab3e67](https://github.com/heytag/renovate-config/commit/5ab3e678b2f280e8f82610235c7e9a0c40f8b7ad))
* initial Renovate runner and shared config preset ([1fec967](https://github.com/heytag/renovate-config/commit/1fec967a10b4cd4ae39d726b6196cd403e5eac99))
* **renovate:** add versioning, semantic commits, dashboard, and sGTM schedule ([46fbc44](https://github.com/heytag/renovate-config/commit/46fbc44903391a4d6d95c11c0b6c46185edae4bf))
* **renovate:** add versioning, semantic commits, dashboard, and sGTM schedule ([9f832f2](https://github.com/heytag/renovate-config/commit/9f832f27d6352a69617058ce60e72922af407b73))
* **renovate:** enable gitSubmodules manager for claude-conventions sync ([a7efe89](https://github.com/heytag/renovate-config/commit/a7efe89e378a07fc7a3a30396f772c6f8fe4a371))
* **renovate:** enable gitSubmodules manager for claude-conventions sync ([36ddbaf](https://github.com/heytag/renovate-config/commit/36ddbaff28b84ebebdc7dfd253f96c8ae289e215))
* run daily with catch-all patch automerge ([d83f265](https://github.com/heytag/renovate-config/commit/d83f265c0d81d39d4bcb4cbe2bb63fffe28b6f02))
* run daily with catch-all patch automerge ([cc91af6](https://github.com/heytag/renovate-config/commit/cc91af6d5de32efb39e629ba965cce38dd709b4b))
* track version pins in action.yml default values ([eb1d413](https://github.com/heytag/renovate-config/commit/eb1d4133b0d1cce78e391257132cb899913de1e6))
* track version pins in action.yml default values ([531cf27](https://github.com/heytag/renovate-config/commit/531cf27ef20377441fdb5052b2a5bb558b9d3797))


### Bug Fixes

* automerge only via Renovate after green checks ([5d7e04c](https://github.com/heytag/renovate-config/commit/5d7e04cee590e74de187cc2ef9f0047e3b9c06ba))
* automerge only via Renovate after green checks ([a1834a2](https://github.com/heytag/renovate-config/commit/a1834a272e78333999104ef6a961c2b9396e928c))
* **ci:** fix deprecated matchPackagePatterns, version mismatch, checkout@v4→v7 ([be1ead7](https://github.com/heytag/renovate-config/commit/be1ead7af1c95329efc1daad644631e42288d15e))
* **ci:** stop creating a duplicate v-prefixed tag on release ([8d5aa59](https://github.com/heytag/renovate-config/commit/8d5aa59cdbb8e442bebb75473f3e22b7e34ba600))
* **ci:** stop creating a duplicate v-prefixed tag on release ([d731ca0](https://github.com/heytag/renovate-config/commit/d731ca07bdc63fdbbede18c02161e2f6e3a61641))
* **ci:** trigger validate on release-please branch pushes ([#20](https://github.com/heytag/renovate-config/issues/20)) ([7ddb913](https://github.com/heytag/renovate-config/commit/7ddb9134035e62d2c523dcc079b08d612e3bdd51))
* **ci:** update validate paths after moving configs to .github/ ([3ea7545](https://github.com/heytag/renovate-config/commit/3ea75452cc659dcd04ea2691eeefff0ea22afb31))
* **ci:** use --package renovate flag to resolve renovate-config-validator binary ([7b5e015](https://github.com/heytag/renovate-config/commit/7b5e01508d69fad625d502f26daf5329ba298dc1))
* **config:** remove deprecated gitSubmodules option (removed in Renovate v38+) ([0b20445](https://github.com/heytag/renovate-config/commit/0b2044509d7eb745a82b2b7222a99dffa0f99afd))
* **docker:** ignore internal STACKIT base images, bump to 1.0.1 ([481b893](https://github.com/heytag/renovate-config/commit/481b893eec6876a8de9e94c0f0a89bcb4c05bda7))
