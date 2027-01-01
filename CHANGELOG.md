## [0.9.0](https://github.com/slice-soft/ss-pipeline/compare/v0.8.0...v0.9.0) (2026-02-26)


### Features

* add validate pr title ([#51](https://github.com/slice-soft/ss-pipeline/issues/51)) ([bfd7007](https://github.com/slice-soft/ss-pipeline/commit/bfd700770c1269baf0a487e59b2e2fac6708294e))

## [0.38.0](https://github.com/slice-soft/ss-pipeline/compare/v0.37.0...v0.38.0) (2027-01-01)


### Features

* **publish-itch:** add a reusable workflow to publish to itch.io ([#152](https://github.com/slice-soft/ss-pipeline/issues/152)) ([b01653a](https://github.com/slice-soft/ss-pipeline/commit/b01653a21560f31d47bafd2aecefcfdda9def8d0))

## [0.37.0](https://github.com/slice-soft/ss-pipeline/compare/v0.36.0...v0.37.0) (2026-12-09)


### Features

* **close-issues-on-release:** close issues referenced by PRs merged into release ([#150](https://github.com/slice-soft/ss-pipeline/issues/150)) ([5d46fb5](https://github.com/slice-soft/ss-pipeline/commit/5d46fb589538ee4ded57fb8ccaaf29de93ff6acf))

## [0.36.0](https://github.com/slice-soft/ss-pipeline/compare/v0.35.0...v0.36.0) (2026-12-09)


### Features

* **create-release:** open the merge-main-into-release PR after a stable rc-strategy release ([9ef60f8](https://github.com/slice-soft/ss-pipeline/commit/9ef60f84c22f5b575b2fe585f985fa59d8ce9575))
* **create-release:** open the merge-main-into-release PR after a stable release ([#148](https://github.com/slice-soft/ss-pipeline/issues/148)) ([9ef60f8](https://github.com/slice-soft/ss-pipeline/commit/9ef60f84c22f5b575b2fe585f985fa59d8ce9575))

## [0.35.0](https://github.com/slice-soft/ss-pipeline/compare/v0.34.0...v0.35.0) (2026-12-06)


### Features

* **pages-deploy:** PR previews with sticky URL comment + GitHub Packages auth ([#146](https://github.com/slice-soft/ss-pipeline/issues/146)) ([718a872](https://github.com/slice-soft/ss-pipeline/commit/718a8729f5c9006de3976ba00a6d897073f72217))

## [0.34.0](https://github.com/slice-soft/ss-pipeline/compare/v0.33.0...v0.34.0) (2026-12-06)


### Features

* reusable workflow to post issues to Discord ([#142](https://github.com/slice-soft/ss-pipeline/issues/142)) ([8a1f5bf](https://github.com/slice-soft/ss-pipeline/commit/8a1f5bfe48fcf06e4d77ee4ff44535cdccd6d308))


### Bug Fixes

* **tf-plan:** do not fail the check when the plan comment fails ([#141](https://github.com/slice-soft/ss-pipeline/issues/141)) ([0d1d15a](https://github.com/slice-soft/ss-pipeline/commit/0d1d15a40e45ddb2a40285bdd7cc56fc59fcd3aa))

## [0.33.0](https://github.com/slice-soft/ss-pipeline/compare/v0.32.1...v0.33.0) (2026-12-06)


### Features

* pass optional TF_DISCORD_TOKEN to terraform plan and apply ([#139](https://github.com/slice-soft/ss-pipeline/issues/139)) ([4310f8f](https://github.com/slice-soft/ss-pipeline/commit/4310f8f5a04d3e3e1dac0196b748a77beaee5a6a))

## [0.32.1](https://github.com/slice-soft/ss-pipeline/compare/v0.32.0...v0.32.1) (2026-12-05)


### Bug Fixes

* **search-console-sitemap:** drop contents: read so callers only grant id-token: write ([#137](https://github.com/slice-soft/ss-pipeline/issues/137)) ([7a5b848](https://github.com/slice-soft/ss-pipeline/commit/7a5b8481f77ebee8f38cd5706d412c2efaa8a809))

## [0.32.0](https://github.com/slice-soft/ss-pipeline/compare/v0.31.0...v0.32.0) (2026-12-05)


### Features

* **search-console-sitemap:** add a reusable workflow to submit sitemaps to Google Search Console ([#135](https://github.com/slice-soft/ss-pipeline/issues/135)) ([260e8e2](https://github.com/slice-soft/ss-pipeline/commit/260e8e26a463e78c4b0631ed3b8843780aa5a9cf))

## [0.31.0](https://github.com/slice-soft/ss-pipeline/compare/v0.30.0...v0.31.0) (2026-12-04)


### Features

* **worker-deploy:** add a reusable workflow to deploy Cloudflare Workers ([#133](https://github.com/slice-soft/ss-pipeline/issues/133)) ([4c748a6](https://github.com/slice-soft/ss-pipeline/commit/4c748a6205aab45f378a9121411fe3305b83049a))

## [0.30.0](https://github.com/slice-soft/ss-pipeline/compare/v0.29.0...v0.30.0) (2026-12-04)


### Features

* **publish-node-ghpkg:** publish to the npm registry too, chosen by a registry input ([#131](https://github.com/slice-soft/ss-pipeline/issues/131)) ([498d139](https://github.com/slice-soft/ss-pipeline/commit/498d139341a1e2ef5fdadebfe26477323f14d9b3))

## [0.29.0](https://github.com/slice-soft/ss-pipeline/compare/v0.28.1...v0.29.0) (2026-11-30)


### Features

* **publish-godot-asset-store:** package store-ready zips and open a manual publish issue ([#129](https://github.com/slice-soft/ss-pipeline/issues/129)) ([d6fd8cd](https://github.com/slice-soft/ss-pipeline/commit/d6fd8cd54b86a90a2f881cf15103eeced0a09ce4))

## [0.28.1](https://github.com/slice-soft/ss-pipeline/compare/v0.28.0...v0.28.1) (2026-11-30)


### Bug Fixes

* **release-go-library:** wait out the proxy's negative cache ([#127](https://github.com/slice-soft/ss-pipeline/issues/127)) ([55b962d](https://github.com/slice-soft/ss-pipeline/commit/55b962d82c7362152248ec8bd1234d13a083cfcd))

## [0.28.0](https://github.com/slice-soft/ss-pipeline/compare/v0.27.3...v0.28.0) (2026-11-30)


### Features

* **ci-go:** version matrix and go directive guard ([#125](https://github.com/slice-soft/ss-pipeline/issues/125)) ([ad4428a](https://github.com/slice-soft/ss-pipeline/commit/ad4428ae40455e9c437071614600b0321cc8b0fb))

## [0.27.3](https://github.com/slice-soft/ss-pipeline/compare/v0.27.2...v0.27.3) (2026-11-28)


### Bug Fixes

* **create-release:** sync the rc manifest with stable versions before rc releases ([#123](https://github.com/slice-soft/ss-pipeline/issues/123)) ([aaaf603](https://github.com/slice-soft/ss-pipeline/commit/aaaf603e7476d8f06d96a238a5b3f35eaa94a200))

## [0.27.2](https://github.com/slice-soft/ss-pipeline/compare/v0.27.1...v0.27.2) (2026-11-25)


### Bug Fixes

* **desktop-python:** drop the macOS Intel build and move arm64 to macos-15 ([#121](https://github.com/slice-soft/ss-pipeline/issues/121)) ([02a4a71](https://github.com/slice-soft/ss-pipeline/commit/02a4a7169df34a0c6e84f8249260cc540be9441c))

## [0.27.1](https://github.com/slice-soft/ss-pipeline/compare/v0.27.0...v0.27.1) (2026-11-21)


### Bug Fixes

* **pages-deploy:** replace removed cloudflare/pages-action with wrangler-action ([#119](https://github.com/slice-soft/ss-pipeline/issues/119)) ([ae99274](https://github.com/slice-soft/ss-pipeline/commit/ae992747fd9ad62a16b4a119f65c8db8604f67fa))

## [0.27.0](https://github.com/slice-soft/ss-pipeline/compare/v0.26.0...v0.27.0) (2026-08-10)


### Features

* **gitflow:** make the promotion chain optional and fix the caller example ([#117](https://github.com/slice-soft/ss-pipeline/issues/117)) ([b6a871f](https://github.com/slice-soft/ss-pipeline/commit/b6a871f32ba093b8d31bd624a5b33708c5539300))

## [0.26.0](https://github.com/slice-soft/ss-pipeline/compare/v0.25.1...v0.26.0) (2026-07-24)


### Features

* **gitflow:** remove promote-release + release-source guard, add gitflow PR validation ([#115](https://github.com/slice-soft/ss-pipeline/issues/115)) ([2a16e10](https://github.com/slice-soft/ss-pipeline/commit/2a16e10bec84f1e59a256c29b3e367572dcd47d5))

## [0.25.1](https://github.com/slice-soft/ss-pipeline/compare/v0.25.0...v0.25.1) (2026-04-29)


### Bug Fixes

* update GitHub token usage in publish workflow ([#113](https://github.com/slice-soft/ss-pipeline/issues/113)) ([e603bb3](https://github.com/slice-soft/ss-pipeline/commit/e603bb39e8bb023d74c201ce3d47518470915c94))

## [0.25.0](https://github.com/slice-soft/ss-pipeline/compare/v0.24.0...v0.25.0) (2026-04-29)


### Features

* add release workflow for Stencil Web Components Library ([#111](https://github.com/slice-soft/ss-pipeline/issues/111)) ([3f1f58c](https://github.com/slice-soft/ss-pipeline/commit/3f1f58cd0c215edab3e7001f3dd14910eaee5b7b))


### Bug Fixes

* regenerate version major ([#109](https://github.com/slice-soft/ss-pipeline/issues/109)) ([ba064fd](https://github.com/slice-soft/ss-pipeline/commit/ba064fd78100a4737f3d5e20a90dbf8979edf010))
* regenerate version major ([#110](https://github.com/slice-soft/ss-pipeline/issues/110)) ([5a5f89e](https://github.com/slice-soft/ss-pipeline/commit/5a5f89e90f71b47c91ed6d10f6339734cb9863ed))

## [0.24.0](https://github.com/slice-soft/ss-pipeline/compare/v0.23.0...v0.24.0) (2026-04-27)


### Features

* add reusable workflow for publishing Node.js packages to GitHub Packages ([#107](https://github.com/slice-soft/ss-pipeline/issues/107)) ([53fb744](https://github.com/slice-soft/ss-pipeline/commit/53fb744c151dd59f602e52f28724da2aee9fd951))

## [0.23.0](https://github.com/slice-soft/ss-pipeline/compare/v0.22.1...v0.23.0) (2026-04-22)


### Features

* add reusable workflow for Go library releases with proxy verification ([#105](https://github.com/slice-soft/ss-pipeline/issues/105)) ([1f10d5c](https://github.com/slice-soft/ss-pipeline/commit/1f10d5ce4b6339286d4e869e0f5297e1a953c27d))

## [0.22.1](https://github.com/slice-soft/ss-pipeline/compare/v0.22.0...v0.22.1) (2026-04-17)


### Bug Fixes

* update regex for RC tag detection in promote-release workflow ([#103](https://github.com/slice-soft/ss-pipeline/issues/103)) ([ea8e828](https://github.com/slice-soft/ss-pipeline/commit/ea8e828a248de7fbb6f17dd54a21964835a50f25))

## [0.22.0](https://github.com/slice-soft/ss-pipeline/compare/v0.21.0...v0.22.0) (2026-04-15)


### Features

* enhance workflows with new release strategies and validation for RC promotion ([#101](https://github.com/slice-soft/ss-pipeline/issues/101)) ([14c8c04](https://github.com/slice-soft/ss-pipeline/commit/14c8c041a740abd420aa7d2ceda7ad6f91056c5c))

## [0.21.0](https://github.com/slice-soft/ss-pipeline/compare/v0.20.0...v0.21.0) (2026-04-10)


### Features

* update CI workflow to use test command input instead of script path ([#99](https://github.com/slice-soft/ss-pipeline/issues/99)) ([33711e7](https://github.com/slice-soft/ss-pipeline/commit/33711e72e012b4535ff1c8015e04835d8d2cca2c))

## [0.20.0](https://github.com/slice-soft/ss-pipeline/compare/v0.19.0...v0.20.0) (2026-04-10)


### Features

* enhance release workflow to include optional root-level files ([#96](https://github.com/slice-soft/ss-pipeline/issues/96)) ([035f369](https://github.com/slice-soft/ss-pipeline/commit/035f369bd7cffdfeeff16f7aa63d5d4f6e3860de))

## [0.19.0](https://github.com/slice-soft/ss-pipeline/compare/v0.18.0...v0.19.0) (2026-04-10)


### Features

* add CI workflow for headless Godot tests ([#94](https://github.com/slice-soft/ss-pipeline/issues/94)) ([962b13e](https://github.com/slice-soft/ss-pipeline/commit/962b13e29d6c127719307c223c44200625685a35))

## [0.18.0](https://github.com/slice-soft/ss-pipeline/compare/v0.17.1...v0.18.0) (2026-04-09)


### Features

* add reusable Terraform state migration workflow ([#92](https://github.com/slice-soft/ss-pipeline/issues/92)) ([d83777e](https://github.com/slice-soft/ss-pipeline/commit/d83777ebf0b985b9a4a36526979685252b1bbf7d))

## [0.17.1](https://github.com/slice-soft/ss-pipeline/compare/v0.17.0...v0.17.1) (2026-04-09)


### Bug Fixes

* update Terraform init command to include backend bucket configuration ([#90](https://github.com/slice-soft/ss-pipeline/issues/90)) ([9564260](https://github.com/slice-soft/ss-pipeline/commit/9564260e5a33a134c60f3491a8e5656d4e1717f5))

## [0.17.0](https://github.com/slice-soft/ss-pipeline/compare/v0.16.2...v0.17.0) (2026-04-06)


### Features

* add reusable Terraform documentation workflow with PR creation ([#88](https://github.com/slice-soft/ss-pipeline/issues/88)) ([4677001](https://github.com/slice-soft/ss-pipeline/commit/46770013e4f0df7c3233d711c195943278a0b9cc))

## [0.16.2](https://github.com/slice-soft/ss-pipeline/compare/v0.16.1...v0.16.2) (2026-04-06)


### Bug Fixes

* add cache dependency path for npm in pages-deploy.yml ([#86](https://github.com/slice-soft/ss-pipeline/issues/86)) ([4f4696d](https://github.com/slice-soft/ss-pipeline/commit/4f4696dbb9dd815f052505f41cd00b484cb99551))

## [0.16.1](https://github.com/slice-soft/ss-pipeline/compare/v0.16.0...v0.16.1) (2026-04-06)


### Bug Fixes

* update workflow reference in pages-deploy.yml to point to the correct repository ([#84](https://github.com/slice-soft/ss-pipeline/issues/84)) ([f6ffcd4](https://github.com/slice-soft/ss-pipeline/commit/f6ffcd428ccf61b3f7d5d172856826e261670845))

## [0.16.0](https://github.com/slice-soft/ss-pipeline/compare/v0.15.0...v0.16.0) (2026-04-06)


### Features

* add reusable workflow for deploying to Cloudflare Pages ([#82](https://github.com/slice-soft/ss-pipeline/issues/82)) ([f0233e2](https://github.com/slice-soft/ss-pipeline/commit/f0233e2d401ca93d7d0b41f7a2c461fd9f665f17))

## [0.15.0](https://github.com/slice-soft/ss-pipeline/compare/v0.14.0...v0.15.0) (2026-04-04)


### Features

* add Cloudflare variables to Terraform workflows ([#80](https://github.com/slice-soft/ss-pipeline/issues/80)) ([2ba9b56](https://github.com/slice-soft/ss-pipeline/commit/2ba9b567d280afcfc12933525d02c34990d4249c))

## [0.14.0](https://github.com/slice-soft/ss-pipeline/compare/v0.13.0...v0.14.0) (2026-03-29)


### Features

* add reusable workflow to run scripts and create pull requests ([#78](https://github.com/slice-soft/ss-pipeline/issues/78)) ([c7d3594](https://github.com/slice-soft/ss-pipeline/commit/c7d3594b7eeedaca3ed21a99946f68665cdc187b))

## [0.13.0](https://github.com/slice-soft/ss-pipeline/compare/v0.12.3...v0.13.0) (2026-03-28)


### Features

* add workflow to package and upload Godot addons ([#76](https://github.com/slice-soft/ss-pipeline/issues/76)) ([744ba62](https://github.com/slice-soft/ss-pipeline/commit/744ba62978d5a19839ebab60a1eb366e5f2504c1))

## [0.12.3](https://github.com/slice-soft/ss-pipeline/compare/v0.12.2...v0.12.3) (2026-03-14)


### Bug Fixes

* translate code ([#74](https://github.com/slice-soft/ss-pipeline/issues/74)) ([10e2a4e](https://github.com/slice-soft/ss-pipeline/commit/10e2a4ec13630f23848dc3de9f15e3e7ce68505d))

## [0.12.2](https://github.com/slice-soft/ss-pipeline/compare/v0.12.1...v0.12.2) (2026-03-14)


### Bug Fixes

* workflow terrfaorm action ([#72](https://github.com/slice-soft/ss-pipeline/issues/72)) ([1730e3d](https://github.com/slice-soft/ss-pipeline/commit/1730e3d72244a67b661316a72b2214a504431eb4))

## [0.12.1](https://github.com/slice-soft/ss-pipeline/compare/v0.12.0...v0.12.1) (2026-03-13)


### Bug Fixes

* add terrafrom reusable workflows ([#70](https://github.com/slice-soft/ss-pipeline/issues/70)) ([9bbc8ee](https://github.com/slice-soft/ss-pipeline/commit/9bbc8ee6b399351a23574a68c68ef30eb701057a))

## [0.12.0](https://github.com/slice-soft/ss-pipeline/compare/v0.11.2...v0.12.0) (2026-03-13)


### Features

* add reusable Terraform Plan and Apply workflows ([#68](https://github.com/slice-soft/ss-pipeline/issues/68)) ([b43a388](https://github.com/slice-soft/ss-pipeline/commit/b43a3883ad28178811b109bbc019863d01a35568))

## [0.11.2](https://github.com/slice-soft/ss-pipeline/compare/v0.11.1...v0.11.2) (2026-02-28)


### Bug Fixes

* remove 'v' prefix from versioned file uploads to Cloudflare R2 ([#64](https://github.com/slice-soft/ss-pipeline/issues/64)) ([9225dea](https://github.com/slice-soft/ss-pipeline/commit/9225dea60042665d85f4c17002e1673c1f86cd36))

## [0.11.1](https://github.com/slice-soft/ss-pipeline/compare/v0.11.0...v0.11.1) (2026-02-28)


### Bug Fixes

* update AWS CLI configuration for R2 credentials ([#62](https://github.com/slice-soft/ss-pipeline/issues/62)) ([7d1fef4](https://github.com/slice-soft/ss-pipeline/commit/7d1fef4e3bb3e61612a4e4496d730fd473f86195))

## [0.11.0](https://github.com/slice-soft/ss-pipeline/compare/v0.10.1...v0.11.0) (2026-02-28)


### Features

* add workflows to  system desing ([#60](https://github.com/slice-soft/ss-pipeline/issues/60)) ([5507fb6](https://github.com/slice-soft/ss-pipeline/commit/5507fb6d4743bca24b1832cec89eadbdc2366820))

## [0.10.1](https://github.com/slice-soft/ss-pipeline/compare/v0.10.0...v0.10.1) (2026-02-27)


### Bug Fixes

* send Homebrew tap token to GoReleaser ([#58](https://github.com/slice-soft/ss-pipeline/issues/58)) ([1a73901](https://github.com/slice-soft/ss-pipeline/commit/1a739016940303097b642e3e12b6ee3954c4699d))

## [0.10.0](https://github.com/slice-soft/ss-pipeline/compare/v0.9.1...v0.10.0) (2026-02-27)


### Features

* add release CLI binary workflow ([#56](https://github.com/slice-soft/ss-pipeline/issues/56)) ([6f3e2a1](https://github.com/slice-soft/ss-pipeline/commit/6f3e2a1fa7191b13df00fda777eb8284a3b86318))

## [0.9.1](https://github.com/slice-soft/ss-pipeline/compare/v0.9.0...v0.9.1) (2026-02-26)


### Bug Fixes

* remove sonar and upgrade checkout ([#54](https://github.com/slice-soft/ss-pipeline/issues/54)) ([f965148](https://github.com/slice-soft/ss-pipeline/commit/f965148cb72fa2839d489650ce5eb137f14d6c35))

## [0.8.0](https://github.com/slice-soft/ss-pipeline/compare/v0.7.2...v0.8.0) (2026-02-26)


### Features

* changelog and release notes ([#45](https://github.com/slice-soft/ss-pipeline/issues/45)) ([1164b30](https://github.com/slice-soft/ss-pipeline/commit/1164b3070c0b0839d677b4bcf2028ae677392644))
* changelog and release notes ([#46](https://github.com/slice-soft/ss-pipeline/issues/46)) ([744c851](https://github.com/slice-soft/ss-pipeline/commit/744c851a39fdcb7ca8aec521b58e165208af3728))
* changelog and release notes ([#47](https://github.com/slice-soft/ss-pipeline/issues/47)) ([fea68dc](https://github.com/slice-soft/ss-pipeline/commit/fea68dcdd60cac48347a0853825f5efd6ffb4c0d))
* changelog and release notes ([#48](https://github.com/slice-soft/ss-pipeline/issues/48)) ([02c4ffa](https://github.com/slice-soft/ss-pipeline/commit/02c4ffa22d5296adffc7c54a20d31a381025bdd4))
* changelog and release notes ([#49](https://github.com/slice-soft/ss-pipeline/issues/49)) ([c3e8c0c](https://github.com/slice-soft/ss-pipeline/commit/c3e8c0c37c3c5e2d5c0b61d62adee2a7c487e92d))

## [0.7.2](https://github.com/slice-soft/ss-pipeline/compare/v0.7.1...v0.7.2) (2026-02-25)


### Bug Fixes

* remove unnecessary SCM provider parameter from SonarCloud Scan ([#44](https://github.com/slice-soft/ss-pipeline/issues/44)) ([7e2702c](https://github.com/slice-soft/ss-pipeline/commit/7e2702cf34e754005210477369f301ea49a8fab6))


## [0.7.1](https://github.com/slice-soft/ss-pipeline/compare/v0.7.0...v0.7.1) (2026-02-25)


### Bug Fixes

* enhance SonarCloud Scan with additional SCM and pull request parameters ([9c68ec9](https://github.com/slice-soft/ss-pipeline/commit/9c68ec981468b1e2bc516ac84fabbb53e82d7446))



# [0.7.0](https://github.com/slice-soft/ss-pipeline/compare/v0.6.1...v0.7.0) (2026-02-25)


### Features

* add run-sonar input to CI Go workflow for conditional Sonar analysis ([15522c6](https://github.com/slice-soft/ss-pipeline/commit/15522c644c039fc00be418200b5411086fb18294))



## [0.6.1](https://github.com/slice-soft/ss-pipeline/compare/v0.6.0...v0.6.1) (2026-02-25)


### Bug Fixes

* update linguist-analysis job to use the correct path for analyze-code.yml ([e6d75c0](https://github.com/slice-soft/ss-pipeline/commit/e6d75c082620b7231d851e48d37487ea8af99bf4))
* update release pipeline to use the correct path for create-release.yml ([17f938f](https://github.com/slice-soft/ss-pipeline/commit/17f938f8a6693b066bd383daab67ec90d11802bb))
* update sonar job to use the correct path for sonar.yml ([033717a](https://github.com/slice-soft/ss-pipeline/commit/033717ae232d26e2c811079946834b1717c4d38e))
* update validate-label job to use the correct path for validate-pr.yml ([7401e36](https://github.com/slice-soft/ss-pipeline/commit/7401e36aeef443c7e8a648c644dcc3671172d47a))
* update workflow references to use version v0 for validate-pr.yml and create-release.yml ([6d93a1b](https://github.com/slice-soft/ss-pipeline/commit/6d93a1bb930cb1f79f8564fbff174cb006d0b2c4))
* update workflow references to use version v0 instead of main ([5777f5a](https://github.com/slice-soft/ss-pipeline/commit/5777f5a197a531d938e2fea10d10ef9d9b023c5b))



# [0.6.0](https://github.com/slice-soft/ss-pipeline/compare/v0.5.0...v0.6.0) (2026-02-25)


### Features

* standardize job names in CI Go workflow ([27c39e0](https://github.com/slice-soft/ss-pipeline/commit/27c39e084b85bf90caef8ed63d26d84eed386758))
