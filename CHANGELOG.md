# Changelog

## [9.3.0](https://github.com/cccteam/github-workflows/compare/v9.2.0...v9.3.0) (2026-12-23)


### Features

* **golang-ci:** cache tests that read files, add test-cache input ([#223](https://github.com/cccteam/github-workflows/issues/223)) ([573b6d3](https://github.com/cccteam/github-workflows/commit/573b6d3e09b39c3ce4f5eb9c030181c85f06b398))
* **golang-ci:** read the golangci-lint version from a file ([#225](https://github.com/cccteam/github-workflows/issues/225)) ([27f1e58](https://github.com/cccteam/github-workflows/commit/27f1e585c1bbd0c84a81c905f53c1aa8fcd8511f))

## [9.2.0](https://github.com/cccteam/github-workflows/compare/v9.1.0...v9.2.0) (2026-12-11)


### Features

* **terraform-ci:** let each client own its Checkov skip list ([#218](https://github.com/cccteam/github-workflows/issues/218)) ([d865921](https://github.com/cccteam/github-workflows/commit/d8659211b9fe33190d53e4a55ab5413952087a56))

## [9.1.0](https://github.com/cccteam/github-workflows/compare/v9.0.0...v9.1.0) (2026-12-09)


### Features

* **terraform-ci:** let GHAS handle Checkov findings, and add a shared skip list ([#216](https://github.com/cccteam/github-workflows/issues/216)) ([688a9c5](https://github.com/cccteam/github-workflows/commit/688a9c576989bf79ba76e9f74b6219cc65948292))

## [9.0.0](https://github.com/cccteam/github-workflows/compare/v8.3.1...v9.0.0) (2026-11-24)


### ⚠ BREAKING CHANGES

* **terraform-ci:** report environment folder drift, format with OpenTofu, and remove working_dirs and terraform_version ([#206](https://github.com/cccteam/github-workflows/issues/206))

### Features

* **terraform-ci:** report environment folder drift, format with OpenTofu, and remove working_dirs and terraform_version ([#206](https://github.com/cccteam/github-workflows/issues/206)) ([0e1c999](https://github.com/cccteam/github-workflows/commit/0e1c9991315519078ae2ee79d0ad00be492de02f))


### Documentation

* **golang-security-scan:** update the header comment to cover semgrep, latest-release scanning and SARIF upload ([#209](https://github.com/cccteam/github-workflows/issues/209)) ([ae3a141](https://github.com/cccteam/github-workflows/commit/ae3a1410ffdec2fb0a45f7af1ae95b3ff5a09e76))

## [8.3.1](https://github.com/cccteam/github-workflows/compare/v8.3.0...v8.3.1) (2026-11-10)


### Performance Improvements

* **golang-ci:** cache only the build cache, and save on a pull request only when nothing was restored ([#204](https://github.com/cccteam/github-workflows/issues/204)) ([2977f30](https://github.com/cccteam/github-workflows/commit/2977f30919a4ffcc66be46f298e85d61fc491dc4))

## [8.3.0](https://github.com/cccteam/github-workflows/compare/v8.2.3...v8.3.0) (2026-11-05)


### Features

* **terraform-ci:** generate docs only for modules, so root configurations and OpenTofu syntax no longer fail the job ([#199](https://github.com/cccteam/github-workflows/issues/199)) ([c5a3793](https://github.com/cccteam/github-workflows/commit/c5a3793ba2086093f41029683186811e48171a9a))


### Bug Fixes

* **golang-ci:** the test job runs testcontainers without its reaper, so a suite starting several containers no longer races its start ([#196](https://github.com/cccteam/github-workflows/issues/196)) ([3952089](https://github.com/cccteam/github-workflows/commit/3952089cb0d712ad976f019aac015a03bba93698))

## [8.2.3](https://github.com/cccteam/github-workflows/compare/v8.2.2...v8.2.3) (2026-10-09)


### Bug Fixes

* the Semgrep job marks the workspace a safe git directory, so its baseline lookups work inside the container ([#194](https://github.com/cccteam/github-workflows/issues/194)) ([b4ac2b8](https://github.com/cccteam/github-workflows/commit/b4ac2b83af56cc390e43827e04d58babef4d5e0d))

## [8.2.2](https://github.com/cccteam/github-workflows/compare/v8.2.1...v8.2.2) (2026-10-09)


### Bug Fixes

* a push to the base branch skips the title check and diffs Semgrep against the head it replaced ([#191](https://github.com/cccteam/github-workflows/issues/191)) ([569861c](https://github.com/cccteam/github-workflows/commit/569861c6a3c7e1d8c4ed7c95c544ecbfcd76aa2f))
* the security scan's Semgrep findings open a Semgrep Report issue like the other scanners', and its image is pinned by digest ([#192](https://github.com/cccteam/github-workflows/issues/192)) ([7e086b0](https://github.com/cccteam/github-workflows/commit/7e086b04852756208b7421087236b7b7bd1f7e6b))

## [8.2.1](https://github.com/cccteam/github-workflows/compare/v8.2.0...v8.2.1) (2026-10-08)


### Bug Fixes

* **golang-ci:** a comma-joined build tag names its cache lineage with + instead, since a cache key may not hold a comma ([#188](https://github.com/cccteam/github-workflows/issues/188)) ([7690536](https://github.com/cccteam/github-workflows/commit/76905366eec7681503e9518e387d47550bcef72f))

## [8.2.0](https://github.com/cccteam/github-workflows/compare/v8.1.0...v8.2.0) (2026-10-08)


### Features

* **golang-ci:** per-job Go and lint caches warmed from the default branch; govulncheck, mockgen and Semgrep pinned ([#186](https://github.com/cccteam/github-workflows/issues/186)) ([6935350](https://github.com/cccteam/github-workflows/commit/693535036e2a48a68d2711920c662a499359a512))

## [8.1.0](https://github.com/cccteam/github-workflows/compare/v8.0.0...v8.1.0) (2026-10-07)


### Features

* **golang-ci:** diff against the pull request's base branch, or the branch base-branch names ([#180](https://github.com/cccteam/github-workflows/issues/180)) ([cb75608](https://github.com/cccteam/github-workflows/commit/cb75608341769761844e449f5987767b739d1ee6))

## [8.0.0](https://github.com/cccteam/github-workflows/compare/v7.0.0...v8.0.0) (2026-10-07)


### ⚠ BREAKING CHANGES

* the check names lose the module. A ruleset that required "golang-ci / Run tests and builds (./pkg)" and the like must require instead golang-ci / detect-modules, Check for go generate changes, Run tests and builds[ (tag)], Go Vulnerability Check, Run Semgrep Scan and Run golangci-lint[ (tag)]. detect-modules must be required: a skipped job counts as a success for a required check, and the dependents of a failed job are skipped.

### Features

* golang-ci runs one job per check over the changed modules ([#182](https://github.com/cccteam/github-workflows/issues/182)) ([7252de2](https://github.com/cccteam/github-workflows/commit/7252de2b06cde642b90411740b9ccf51261315b3))

## [7.0.0](https://github.com/cccteam/github-workflows/compare/v6.1.3...v7.0.0) (2026-07-22)


### ⚠ BREAKING CHANGES

* execute-trivy-scan has been removed entirely rather than kept as a backward-compatible alias for execute-grype-scan. Callers that still pass this input (true or false) will fail with an "Unexpected input(s)" error and must remove it, switching to execute-grype-scan if they need image scanning.

### Features

* golang-ci sarif uploads + migrate GH app auth to use client id ([#176](https://github.com/cccteam/github-workflows/issues/176)) ([97460a2](https://github.com/cccteam/github-workflows/commit/97460a2b1042f7ff0694ed1a7c61daea10471894))

## [6.1.3](https://github.com/cccteam/github-workflows/compare/v6.1.2...v6.1.3) (2026-07-15)


### Bug Fixes

* filter TFLint SARIF results missing locations before upload ([#174](https://github.com/cccteam/github-workflows/issues/174)) ([259a540](https://github.com/cccteam/github-workflows/commit/259a540f34a51e45386076deff686cba531c0646))

## [6.1.2](https://github.com/cccteam/github-workflows/compare/v6.1.1...v6.1.2) (2026-06-26)


### Bug Fixes

* add issues read permission to closes-issue-check workflow ([#171](https://github.com/cccteam/github-workflows/issues/171)) ([0e18082](https://github.com/cccteam/github-workflows/commit/0e180826197700768dda821327266b3b7c555321))

## [6.1.1](https://github.com/cccteam/github-workflows/compare/v6.1.0...v6.1.1) (2026-05-08)


### Bug Fixes

* Use proper go version for govulncheck ([#168](https://github.com/cccteam/github-workflows/issues/168)) ([455b774](https://github.com/cccteam/github-workflows/commit/455b7740ac196c45be226cee459c1196230c72c3))

## [6.1.0](https://github.com/cccteam/github-workflows/compare/v6.0.0...v6.1.0) (2026-05-05)


### Features

* **security-scan:** add Checkov security scan workflow ([#167](https://github.com/cccteam/github-workflows/issues/167)) ([f5b0f47](https://github.com/cccteam/github-workflows/commit/f5b0f47a4fef3c0bccd32bbd362d0d85f124a64a))


### Bug Fixes

* **angular-ci:** Use bun ci in angular-ci to enforce frozen lockfile ([#165](https://github.com/cccteam/github-workflows/issues/165)) ([c84c75f](https://github.com/cccteam/github-workflows/commit/c84c75f26779369d692ecc931b6fff512aedd103))

## [6.0.0](https://github.com/cccteam/github-workflows/compare/v5.24.0...v6.0.0) (2026-05-01)


### ⚠ BREAKING CHANGES

* **angular-ci:** Migrate from `npm` to `bun` for package management. This changes the public interface, requiring a new input for bun version instead of node.

### Features

* **angular-ci:** Migrate from `npm` to `bun` for package management. This changes the public interface, requiring a new input for bun version instead of node. ([c525266](https://github.com/cccteam/github-workflows/commit/c525266075514aefeaf9e5834f1b4fd4d25fbdba))

## [5.24.0](https://github.com/cccteam/github-workflows/compare/v5.23.2...v5.24.0) (2026-03-31)


### Features

* Schema protection ([#139](https://github.com/cccteam/github-workflows/issues/139)) ([2dd73fd](https://github.com/cccteam/github-workflows/commit/2dd73fdc82b99ed35629365ef860db5476742d94))

## [5.23.2](https://github.com/cccteam/github-workflows/compare/v5.23.1...v5.23.2) (2026-03-26)


### Bug Fixes

* prevent SBOM artifact name collision for same-named Dockerfiles ([#156](https://github.com/cccteam/github-workflows/issues/156)) ([e07c944](https://github.com/cccteam/github-workflows/commit/e07c944db92734f376e1c0b447e680c0f5eea0a9))

## [5.23.1](https://github.com/cccteam/github-workflows/compare/v5.23.0...v5.23.1) (2026-03-25)


### Bug Fixes

* **grype:** correct SARIF upload reference and improve SBOM process ([#154](https://github.com/cccteam/github-workflows/issues/154)) ([22b06c7](https://github.com/cccteam/github-workflows/commit/22b06c73cfb3dccc190b53d4fc284d9bfa201623))

## [5.23.0](https://github.com/cccteam/github-workflows/compare/v5.22.2...v5.23.0) (2026-03-25)


### Features

* enhance CI workflows and permissions management ([#152](https://github.com/cccteam/github-workflows/issues/152)) ([261d538](https://github.com/cccteam/github-workflows/commit/261d53890ec0809716102e5ce73c7d81256b3800))

## [5.22.2](https://github.com/cccteam/github-workflows/compare/v5.22.1...v5.22.2) (2026-03-20)


### Bug Fixes

* Make trivy execution optional and pin all actions to commit SHAs ([#150](https://github.com/cccteam/github-workflows/issues/150)) ([d7fbae6](https://github.com/cccteam/github-workflows/commit/d7fbae674127b7aedbb8a38488858fc0bfc44dd4))

## [5.22.1](https://github.com/cccteam/github-workflows/compare/v5.22.0...v5.22.1) (2026-03-20)


### Bug Fixes

* Update trivy to v0.35.0 ([#148](https://github.com/cccteam/github-workflows/issues/148)) ([082372d](https://github.com/cccteam/github-workflows/commit/082372df038eda74d39ff77c3264f333a3326de9))

## [5.22.0](https://github.com/cccteam/github-workflows/compare/v5.21.0...v5.22.0) (2026-03-10)


### Features

* **codeql:** add CodeQL analysis workflow template ([#145](https://github.com/cccteam/github-workflows/issues/145)) ([e46571d](https://github.com/cccteam/github-workflows/commit/e46571d70e80e294e5da40c2f36683c039291923))

## [5.21.0](https://github.com/cccteam/github-workflows/compare/v5.20.2...v5.21.0) (2026-03-06)


### Features

* update Trivy Action post-Trivy-takedown-incident ([#143](https://github.com/cccteam/github-workflows/issues/143)) ([adec471](https://github.com/cccteam/github-workflows/commit/adec471296e0ae3b2626d796084d4c3b97d3b2c0))

## [5.20.2](https://github.com/cccteam/github-workflows/compare/v5.20.1...v5.20.2) (2026-03-04)


### Dependencies

* update critical github actions dependencies ([#141](https://github.com/cccteam/github-workflows/issues/141)) ([c6d7eab](https://github.com/cccteam/github-workflows/commit/c6d7eab80fc74471edfbfacc6b5a2b1269e33128))

## [5.20.1](https://github.com/cccteam/github-workflows/compare/v5.20.0...v5.20.1) (2026-01-21)


### Bug Fixes

* **workflows:** correct conditions for custom Dockerfile inputs ([#137](https://github.com/cccteam/github-workflows/issues/137)) ([9710b57](https://github.com/cccteam/github-workflows/commit/9710b57f4e8bfa8cc71f4c22dc7d42fb8658c9de))

## [5.20.0](https://github.com/cccteam/github-workflows/compare/v5.19.3...v5.20.0) (2026-01-21)


### Features

* **workflows:** add support for custom Dockerfile paths in build step ([#135](https://github.com/cccteam/github-workflows/issues/135)) ([2c588eb](https://github.com/cccteam/github-workflows/commit/2c588ebdcd38cb03c67f8f36a45be42c2299f4c0))

## [5.19.3](https://github.com/cccteam/github-workflows/compare/v5.19.2...v5.19.3) (2026-01-20)


### Bug Fixes

* **workflows:** refine changed files detection logic ([#133](https://github.com/cccteam/github-workflows/issues/133)) ([8960b24](https://github.com/cccteam/github-workflows/commit/8960b2402f83cb901c721ab29cbd3294113a69cb))

## [5.19.2](https://github.com/cccteam/github-workflows/compare/v5.19.1...v5.19.2) (2026-01-13)


### Bug Fixes

* **workflows:** enhance Terraform CI to skip jobs if no changes detected ([#131](https://github.com/cccteam/github-workflows/issues/131)) ([4700099](https://github.com/cccteam/github-workflows/commit/4700099e2457ad26d32fdfcee44a6942dfb16e4b))

## [5.19.1](https://github.com/cccteam/github-workflows/compare/v5.19.0...v5.19.1) (2026-01-09)


### Bug Fixes

* **workflows:** improve SARIF file upload conditions ([#129](https://github.com/cccteam/github-workflows/issues/129)) ([f493752](https://github.com/cccteam/github-workflows/commit/f493752d945f6b0b3bd7bce3884053a882733e04))

## [5.19.0](https://github.com/cccteam/github-workflows/compare/v5.18.1...v5.19.0) (2026-01-07)


### Features

* **workflows:** update action versions for consistency ([#127](https://github.com/cccteam/github-workflows/issues/127)) ([b8e27c0](https://github.com/cccteam/github-workflows/commit/b8e27c0ced9e222ca8161040c8796b63a380d561))

## [5.18.1](https://github.com/cccteam/github-workflows/compare/v5.18.0...v5.18.1) (2025-12-15)


### Bug Fixes

* resolve terraform-docs ([#124](https://github.com/cccteam/github-workflows/issues/124)) ([9de1168](https://github.com/cccteam/github-workflows/commit/9de1168bc239ad82f445bd27e4cbc4e1f47d455d))

## [5.18.0](https://github.com/cccteam/github-workflows/compare/v5.17.2...v5.18.0) (2025-12-08)


### Features

* Support security scan on go monorepo ([#121](https://github.com/cccteam/github-workflows/issues/121)) ([b609c29](https://github.com/cccteam/github-workflows/commit/b609c298faaca368e08ecfe96dd029954b79b8c7))

## [5.17.2](https://github.com/cccteam/github-workflows/compare/v5.17.1...v5.17.2) (2025-12-03)


### Bug Fixes

* initialize tflint per directory in CI workflow ([#119](https://github.com/cccteam/github-workflows/issues/119)) ([828c84a](https://github.com/cccteam/github-workflows/commit/828c84a181d854dd90cb1f3c2ee536eaef984326))

## [5.17.1](https://github.com/cccteam/github-workflows/compare/v5.17.0...v5.17.1) (2025-11-24)


### Bug Fixes

* Fix bug in slack-github-action Post Message ([#115](https://github.com/cccteam/github-workflows/issues/115)) ([594ade8](https://github.com/cccteam/github-workflows/commit/594ade88716ae3363524821bcad395b9c8905a96))

## [5.17.0](https://github.com/cccteam/github-workflows/compare/v5.16.0...v5.17.0) (2025-11-24)


### Features

* allow configurable release-please file path ([#112](https://github.com/cccteam/github-workflows/issues/112)) ([338df21](https://github.com/cccteam/github-workflows/commit/338df210624053800823da1098924243bbbeb4e8))

## [5.16.0](https://github.com/cccteam/github-workflows/compare/v5.15.0...v5.16.0) (2025-11-20)


### Features

* **ci:** enhance Terraform CI workflow ([#109](https://github.com/cccteam/github-workflows/issues/109)) ([7bab4dd](https://github.com/cccteam/github-workflows/commit/7bab4dd35d1666abf12a63c79b02513200800897))

## [5.15.0](https://github.com/cccteam/github-workflows/compare/v5.14.1...v5.15.0) (2025-11-19)


### Features

* **release:** update README and workflow for GitHub App authentication ([#108](https://github.com/cccteam/github-workflows/issues/108)) ([90dc952](https://github.com/cccteam/github-workflows/commit/90dc952a53e3ae9b710df9557a38bc5cf9c1c6b6))

## [5.14.1](https://github.com/cccteam/github-workflows/compare/v5.14.0...v5.14.1) (2025-11-18)


### Bug Fixes

* **tflint:** handle deleted files in TFLint run ([#106](https://github.com/cccteam/github-workflows/issues/106)) ([738bcd0](https://github.com/cccteam/github-workflows/commit/738bcd009be50ca7555cf39a5b6d1c5eb3bd0753))

## [5.14.0](https://github.com/cccteam/github-workflows/compare/v5.13.1...v5.14.0) (2025-11-14)


### Features

* **security:** add Semgrep security scan workflow with SARIF upload ([#97](https://github.com/cccteam/github-workflows/issues/97)) ([36daefa](https://github.com/cccteam/github-workflows/commit/36daefae3b68c6aa0f611db6193dfd498fabf86f))

## [5.13.1](https://github.com/cccteam/github-workflows/compare/v5.13.0...v5.13.1) (2025-11-14)


### Bug Fixes

* checkov ignores ([#103](https://github.com/cccteam/github-workflows/issues/103)) ([ab5f235](https://github.com/cccteam/github-workflows/commit/ab5f235214ce50fd2807c9fb826e389be4f183a9))

## [5.13.0](https://github.com/cccteam/github-workflows/compare/v5.12.4...v5.13.0) (2025-11-12)


### Features

* Build all go packages in the working dir and below ([#100](https://github.com/cccteam/github-workflows/issues/100)) ([86239fd](https://github.com/cccteam/github-workflows/commit/86239fdf53d7bba3f765dc127f97c61de702439f))

## [5.12.4](https://github.com/cccteam/github-workflows/compare/v5.12.3...v5.12.4) (2025-09-04)


### Code Refactoring

* Skip doing the work when no changes detected in a module instead of not running the action. ([#94](https://github.com/cccteam/github-workflows/issues/94)) ([b6b59e3](https://github.com/cccteam/github-workflows/commit/b6b59e3c52d5f09b67c25ec7626dff1f7d347902))

## [5.12.3](https://github.com/cccteam/github-workflows/compare/v5.12.2...v5.12.3) (2025-08-22)


### Bug Fixes

* Add runner configuration option to Angular CI ([#91](https://github.com/cccteam/github-workflows/issues/91)) ([34b1685](https://github.com/cccteam/github-workflows/commit/34b168568b0dfbd30d1785849e60bf372ff7d3c0))

## [5.12.2](https://github.com/cccteam/github-workflows/compare/v5.12.1...v5.12.2) (2025-08-22)


### Bug Fixes

* Fix detect-modules for situation where no release-please config exists ([#89](https://github.com/cccteam/github-workflows/issues/89)) ([ea7dc08](https://github.com/cccteam/github-workflows/commit/ea7dc08cb4ded3b6976dd2a560cf4202ea94d9ce))


### Code Upgrade

* **deps:** Bump the github-actions group across 1 directory with 9 updates ([#88](https://github.com/cccteam/github-workflows/issues/88)) ([adf9936](https://github.com/cccteam/github-workflows/commit/adf993665b91abc75101de22b1a2c5e29c5c0065))
* golangci-lint will now need to be upgraded to 2.0+ ([#88](https://github.com/cccteam/github-workflows/issues/88)) ([adf9936](https://github.com/cccteam/github-workflows/commit/adf993665b91abc75101de22b1a2c5e29c5c0065))

## [5.12.1](https://github.com/cccteam/github-workflows/compare/v5.12.0...v5.12.1) (2025-08-11)


### Documentation

* Fix ' in commands description in Angular CI workflow ([#86](https://github.com/cccteam/github-workflows/issues/86)) ([e61ba6e](https://github.com/cccteam/github-workflows/commit/e61ba6e77e7cf98fb4af692bbe842b24990eef5c))

## [5.12.0](https://github.com/cccteam/github-workflows/compare/v5.11.0...v5.12.0) (2025-08-11)


### Features

* **workflow:** Add Angular Check workflow for project checks ([#84](https://github.com/cccteam/github-workflows/issues/84)) ([ccc2cb9](https://github.com/cccteam/github-workflows/commit/ccc2cb9450cc358404825f6983333fc09f94ef32))

## [5.11.0](https://github.com/cccteam/github-workflows/compare/v5.10.0...v5.11.0) (2025-07-23)


### Features

* Support config as a semantic PR title type ([#80](https://github.com/cccteam/github-workflows/issues/80)) ([663a3f0](https://github.com/cccteam/github-workflows/commit/663a3f0bb0081a9ac1c1244201b56ac2004bb0fe))

## [5.10.0](https://github.com/cccteam/github-workflows/compare/v5.9.0...v5.10.0) (2025-06-23)


### Features

* Update README to enhance workflow organization and clarity ([#77](https://github.com/cccteam/github-workflows/issues/77)) ([699a6a6](https://github.com/cccteam/github-workflows/commit/699a6a6bcddc5e55ed891de751e861052b48fe75))

## [5.9.0](https://github.com/cccteam/github-workflows/compare/v5.8.0...v5.9.0) (2025-06-16)


### Features

* Add reusable secret scanning workflow with TruffleHog ([#74](https://github.com/cccteam/github-workflows/issues/74)) ([0f0abbb](https://github.com/cccteam/github-workflows/commit/0f0abbb193ab0e9385c96ed5af1d25d5c3492d0a))

## [5.8.0](https://github.com/cccteam/github-workflows/compare/v5.7.0...v5.8.0) (2025-06-16)


### Features

* **workflows:** Add Checkov and TFLint for Terraform code scanning ([#72](https://github.com/cccteam/github-workflows/issues/72)) ([b367b9a](https://github.com/cccteam/github-workflows/commit/b367b9a55b9ff7e5ba49401ad98df683fb1f0033))

## [5.7.0](https://github.com/cccteam/github-workflows/compare/v5.6.1...v5.7.0) (2025-06-13)


### Features

* Add Terraform format check and Trivy scan workflows ([#70](https://github.com/cccteam/github-workflows/issues/70)) ([f13cf73](https://github.com/cccteam/github-workflows/commit/f13cf7396a9b92b9394f088a6fdd9bf8eb75b8dc))

## [5.6.1](https://github.com/cccteam/github-workflows/compare/v5.6.0...v5.6.1) (2025-05-29)


### Bug Fixes

* Add missing -f flag in docker build ([#68](https://github.com/cccteam/github-workflows/issues/68)) ([cc62d16](https://github.com/cccteam/github-workflows/commit/cc62d16536d199cd63d2740a17a110b46732e128))

## [5.6.0](https://github.com/cccteam/github-workflows/compare/v5.5.1...v5.6.0) (2025-05-14)


### Features

* Add runs-on input for CI reusable workflow ([#65](https://github.com/cccteam/github-workflows/issues/65)) ([4b8a71c](https://github.com/cccteam/github-workflows/commit/4b8a71c48ef516479ea070ffdc013678255c18e1))
* Add runs-on input for Docker and security scan reusable workflow ([#67](https://github.com/cccteam/github-workflows/issues/67)) ([ca01f2d](https://github.com/cccteam/github-workflows/commit/ca01f2d33668c1119a80b04b504eb3137e936999))

## [5.5.1](https://github.com/cccteam/github-workflows/compare/v5.5.0...v5.5.1) (2025-03-25)


### Bug Fixes

* update token reference ([#62](https://github.com/cccteam/github-workflows/issues/62)) ([c689c56](https://github.com/cccteam/github-workflows/commit/c689c565eecd183cb785b35521359cd7e5f788f6))

## [5.5.0](https://github.com/cccteam/github-workflows/compare/v5.4.1...v5.5.0) (2025-03-25)


### Features

* terraform-docs + trunk auto-upgrade workflow additions ([#60](https://github.com/cccteam/github-workflows/issues/60)) ([b0b4d46](https://github.com/cccteam/github-workflows/commit/b0b4d4614ebfbc5d36812cc8d68be9342fa35d19))

## [5.4.1](https://github.com/cccteam/github-workflows/compare/v5.4.0...v5.4.1) (2025-03-19)


### Code Upgrade

* Update the security scan for changes to aquasecurity/trivy-action ([#57](https://github.com/cccteam/github-workflows/issues/57)) ([4cf5933](https://github.com/cccteam/github-workflows/commit/4cf5933354890e6534ab4468f4a58c7fc104bbbb))

## [5.4.0](https://github.com/cccteam/github-workflows/compare/v5.3.0...v5.4.0) (2025-03-17)


### Features

* Add monorepo support for all CI actions ([#53](https://github.com/cccteam/github-workflows/issues/53)) ([d1019ed](https://github.com/cccteam/github-workflows/commit/d1019ed4279ef9308fefc4fc8621f85538a25b27))

## [5.3.0](https://github.com/cccteam/github-workflows/compare/v5.2.0...v5.3.0) (2025-02-10)


### Features

* Add new branch type to Github Workflow check for Infrastructure changes ([590ec9f](https://github.com/cccteam/github-workflows/commit/590ec9f1e8a06dee19562b96cd26546a9cc4cee9))

## [5.2.0](https://github.com/cccteam/github-workflows/compare/v5.1.0...v5.2.0) (2024-09-06)


### Features

* Add Trunk Check Workflow Template for Terraform Repositories ([0a05667](https://github.com/cccteam/github-workflows/commit/0a05667421d06607a84b84aa95b6c12d9f2ae9df))

## [5.1.0](https://github.com/cccteam/github-workflows/compare/v5.0.0...v5.1.0) (2024-08-06)


### Features

* Add an optional 'golangci-lint-only-new-issues' input (default false) ([#42](https://github.com/cccteam/github-workflows/issues/42)) ([1722298](https://github.com/cccteam/github-workflows/commit/1722298732113220495eef910e48236467e5ff2e))

## [5.0.0](https://github.com/cccteam/github-workflows/compare/v4.1.0...v5.0.0) (2024-07-26)


### ⚠ BREAKING CHANGES

* fetch go version from go.mod instead of external go-version input

### Features

* fetch go version from go.mod instead of external go-version input ([4160e61](https://github.com/cccteam/github-workflows/commit/4160e61261edfa2bc7ee4f0e699c5e25cb78503c))

## [4.1.0](https://github.com/cccteam/github-workflows/compare/v4.0.0...v4.1.0) (2024-06-13)


### Features

* Optionally specify govulncheck version to use ([cc76a3d](https://github.com/cccteam/github-workflows/commit/cc76a3dec819fda64393f0a520c94676063070c9))


### Bug Fixes

* Conditions for security scan results reporting ([#36](https://github.com/cccteam/github-workflows/issues/36)) ([cc76a3d](https://github.com/cccteam/github-workflows/commit/cc76a3dec819fda64393f0a520c94676063070c9))
* Use latest stable Go version to install govulncheck ([cc76a3d](https://github.com/cccteam/github-workflows/commit/cc76a3dec819fda64393f0a520c94676063070c9))


### Code Refactoring

* Simplify use of Go version from go mod file ([cc76a3d](https://github.com/cccteam/github-workflows/commit/cc76a3dec819fda64393f0a520c94676063070c9))

## [4.0.0](https://github.com/cccteam/github-workflows/compare/v3.0.0...v4.0.0) (2024-06-12)


### ⚠ BREAKING CHANGES

* Removal of 'go-version' as an input to security-scan.yml causes a breaking change

### Bug Fixes

* Removal of 'go-version' as an input to security-scan.yml causes a breaking change ([b147c8c](https://github.com/cccteam/github-workflows/commit/b147c8cc4b609220bdf026113825de3353a6493d))
* Retrieve Go version from go mod file for govulncheck ([b147c8c](https://github.com/cccteam/github-workflows/commit/b147c8cc4b609220bdf026113825de3353a6493d))

## [3.0.0](https://github.com/cccteam/github-workflows/compare/v2.0.2...v3.0.0) (2024-05-10)


### ⚠ BREAKING CHANGES

* New required secret DEPENDABOT_ALERTS_TOKEN causes a breaking change ([#24](https://github.com/cccteam/github-workflows/issues/24))

### Features

* Add semantic pull request title workflow ([#26](https://github.com/cccteam/github-workflows/issues/26)) ([ef4ea81](https://github.com/cccteam/github-workflows/commit/ef4ea81b2b03c300b58b9170018dca31bdfb2c7f))
* New required secret DEPENDABOT_ALERTS_TOKEN causes a breaking change ([#24](https://github.com/cccteam/github-workflows/issues/24)) ([cafa49b](https://github.com/cccteam/github-workflows/commit/cafa49bb95a4adad6a5183f102e0c12a0f4a846e))
* Optionally scan the latest release & include Dependabot security alerts ([#24](https://github.com/cccteam/github-workflows/issues/24)) ([cafa49b](https://github.com/cccteam/github-workflows/commit/cafa49bb95a4adad6a5183f102e0c12a0f4a846e))

## [2.0.2](https://github.com/cccteam/github-workflows/compare/v2.0.1...v2.0.2) (2024-03-12)


### Bug Fixes

* Run go generate check from the proper directory ([#21](https://github.com/cccteam/github-workflows/issues/21)) ([71495dd](https://github.com/cccteam/github-workflows/commit/71495dd41dbb18721329c595fd6f53ea074c67fb))

## [2.0.1](https://github.com/cccteam/github-workflows/compare/v2.0.0...v2.0.1) (2024-02-26)


### Code Upgrade

* Upgrade linter to v1.56 ([#18](https://github.com/cccteam/github-workflows/issues/18)) ([7629ae1](https://github.com/cccteam/github-workflows/commit/7629ae16b7208a50a5c2b95bfd9454c4d42cbf76))

## [2.0.0](https://github.com/cccteam/github-workflows/compare/v1.1.0...v2.0.0) (2024-02-20)


### ⚠ BREAKING CHANGES

* Accept Slack channel ID as secret in golang-security-scan yml ([#16](https://github.com/cccteam/github-workflows/issues/16))

### Features

* Accept Slack channel ID as secret in golang-security-scan yml ([#16](https://github.com/cccteam/github-workflows/issues/16)) ([367894f](https://github.com/cccteam/github-workflows/commit/367894f218454c70ac9b23a5834f69cd64d0a6ce))
* Include scanner output in Issue body ([#13](https://github.com/cccteam/github-workflows/issues/13)) ([6b4613b](https://github.com/cccteam/github-workflows/commit/6b4613b174190dcd05641d00e6d49b459bc73fe9))

## [1.1.0](https://github.com/cccteam/github-workflows/compare/v1.0.1...v1.1.0) (2024-02-09)


### Features

* Add workflow for building and scanning a Docker image ([#14](https://github.com/cccteam/github-workflows/issues/14)) ([89e7e0a](https://github.com/cccteam/github-workflows/commit/89e7e0ada4970ca87320714651a33289dc65f8e9))

## [1.0.1](https://github.com/cccteam/github-workflows/compare/v1.0.0...v1.0.1) (2024-02-03)


### Bug Fixes

* Do not ignore unfixed in security scan ([#11](https://github.com/cccteam/github-workflows/issues/11)) ([141661b](https://github.com/cccteam/github-workflows/commit/141661bb9d1eb3adbfe406b8bf0ee6605baf9933))

## [1.0.0](https://github.com/cccteam/github-workflows/compare/v0.0.1...v1.0.0) (2024-01-30)


### Features

* Add support for golangci-lint timeout ([#7](https://github.com/cccteam/github-workflows/issues/7)) ([c882fce](https://github.com/cccteam/github-workflows/commit/c882fceee8143eb708275654ad02f4ac00228849))


### Bug Fixes

* Execute alert-related jobs even if trivyscan is skipped ([#6](https://github.com/cccteam/github-workflows/issues/6)) ([3b982e9](https://github.com/cccteam/github-workflows/commit/3b982e982ecad4ef1216d1cbed7e671598f04008))
