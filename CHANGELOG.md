# Changelog

## [0.5.0](https://github.com/entur/ai/compare/v0.4.0...v0.5.0) (2026-12-22)


### Features

* **bootstrap:** merge .entur/ first, ask interactively, keep tfvars committed ([#119](https://github.com/entur/ai/issues/119)) ([0985dac](https://github.com/entur/ai/commit/0985dacb77cf02346a97e52a8a545a9fb214770f))
* **marketplace:** update entur-linje to design-system cb6827e ([#108](https://github.com/entur/ai/issues/108)) ([8226385](https://github.com/entur/ai/commit/8226385b0608c450de2a816e6a30522c54c32b06))
* **marketplace:** update entur-linje to design-system cbdcd18 ([#118](https://github.com/entur/ai/issues/118)) ([5c9a93b](https://github.com/entur/ai/commit/5c9a93b8edca4d8bf191c6dbe9a817dd1abdedba))
* **marketplace:** update entur-linje to design-system d76cb4a ([#126](https://github.com/entur/ai/issues/126)) ([ead42b9](https://github.com/entur/ai/commit/ead42b9157d099c4c987155d3117bd2cd8eb0fa3))
* **sd-hjernen:** describe the knowledge base instead of prescribing a procedure ([#122](https://github.com/entur/ai/issues/122)) ([65bcd68](https://github.com/entur/ai/commit/65bcd680ddece888d4bfee1150dc5b992829d73f))
* **skills:** add entur-pr-review skill ([#121](https://github.com/entur/ai/issues/121)) ([32a2a84](https://github.com/entur/ai/commit/32a2a848e8bf2e57adffb57135bb63477e1cba96))


### Documentation

* **go:** add Lean Go rules and a deletion pass for agent-written changes ([#115](https://github.com/entur/ai/issues/115)) ([16f9b0f](https://github.com/entur/ai/commit/16f9b0fea05328bf9780ed321e2a1fae772f6843))
* **marketplace:** describe entur-uniformen as the shared header only ([#109](https://github.com/entur/ai/issues/109)) ([d4a8bf4](https://github.com/entur/ai/commit/d4a8bf4e7bcec4797b8fa511899e571a6df912db))
* **platform:** update Cloud SQL guidance to terraform-google-sql-db v2 ([#110](https://github.com/entur/ai/issues/110)) ([a8b0fb6](https://github.com/entur/ai/commit/a8b0fb677897f4a605c30b1d9624321f467b65d0))
* **playbooks:** add Verifone docs MCP server playbook ([#111](https://github.com/entur/ai/issues/111)) ([288ddae](https://github.com/entur/ai/commit/288ddae141c9b30334d0ac7863bafa6d120c56e2))
* **playbooks:** cover Identity-Aware Proxy on the Cloud Run load balancer ([#114](https://github.com/entur/ai/issues/114)) ([be86c68](https://github.com/entur/ai/commit/be86c68de3ff1dc267d8049ab483ac0932d3deab))
* replace the IAM roles table with the Kompass iam-roles resource ([#116](https://github.com/entur/ai/issues/116)) ([82198c9](https://github.com/entur/ai/commit/82198c9fc7c2f631906a82026992fe230891d897))
* **setup-agent-config:** recommend only MCP servers approved in KI-registeret ([#112](https://github.com/entur/ai/issues/112)) ([cd22730](https://github.com/entur/ai/commit/cd22730c1de006c440063678725b72e9f7c7ebc1))

## [0.4.0](https://github.com/entur/ai/compare/v0.3.2...v0.4.0) (2026-11-27)

### Features

* **security-review:** add STRIDE and LINDDUN threat-model output ([#99](https://github.com/entur/ai/issues/99)) ([1469790](https://github.com/entur/ai/commit/1469790839d006ebcb5e619cfc03540546b8ecbb))
* **skills:** add asd-ste100 skill to the marketplace ([#94](https://github.com/entur/ai/issues/94)) ([1947ea5](https://github.com/entur/ai/commit/1947ea5ddb6e9001f583767804358ef77ea57272))
* **skills:** add migrate-typography to the entur-linje plugin ([#101](https://github.com/entur/ai/issues/101)) ([4b02d21](https://github.com/entur/ai/commit/4b02d211566b7e6e8fbc502534487dc378f6e112))
* **skills:** add sd-hjernen skill and plugin ([#103](https://github.com/entur/ai/issues/103)) ([a6c18e1](https://github.com/entur/ai/commit/a6c18e14873cb17838960e0e91b1864bd1b8827f))

### Bug Fixes

* **marketplace:** pin linked plugins and check what they ship ([#105](https://github.com/entur/ai/issues/105)) ([35a571f](https://github.com/entur/ai/commit/35a571f57f09b4586991041e0954ed8dd0b61613))

### Documentation

* add guide on how-to set up Freyja. ([#97](https://github.com/entur/ai/issues/97)) ([4730808](https://github.com/entur/ai/commit/473080879dc8322c07607c3d524a340f4bc624e0))
* **cloud-run:** CD service account needs registry read, and image_and_tag needs the registry ([#104](https://github.com/entur/ai/issues/104)) ([05c3711](https://github.com/entur/ai/commit/05c37116f13f2f0f635540db9f1ddbd827ce8e12))
* **playbooks:** move the incident response playbook to Entur Kompass ([#106](https://github.com/entur/ai/issues/106)) ([04aecd5](https://github.com/entur/ai/commit/04aecd51b379b62c1aabd57f4451ddc671a3ed98))
* **privacy:** add Entur-wide legitimate interests assessment guide ([#93](https://github.com/entur/ai/issues/93)) ([30a028e](https://github.com/entur/ai/commit/30a028ed8b8e989077ed2943663b18de34bcbfeb))
* update with detailed instructions and info on branch protection. ([#100](https://github.com/entur/ai/issues/100)) ([76c7707](https://github.com/entur/ai/commit/76c770713981680b06325542abae4fefc1b85f0a))

## [0.3.2](https://github.com/entur/ai/compare/v0.3.1...v0.3.2) (2026-09-29)

### Documentation

* info about  noise filter extension ([#90](https://github.com/entur/ai/issues/90)) ([3d0fca4](https://github.com/entur/ai/commit/3d0fca4bd7171398bd4fd2f50306942978cc39e9))
* tracing gradle otel agent ([#92](https://github.com/entur/ai/issues/92)) ([e95bce6](https://github.com/entur/ai/commit/e95bce676b2b46a703961889e7e7761db3ab4e73))

## [0.3.1](https://github.com/entur/ai/compare/v0.3.0...v0.3.1) (2026-09-21)

### Bug Fixes

* resolve all P1/P2 findings from comprehensive repository review ([#88](https://github.com/entur/ai/issues/88)) ([37a891e](https://github.com/entur/ai/commit/37a891e1786cc8285ab41dd521815b157da8477a))

## [0.3.0](https://github.com/entur/ai/compare/v0.2.1...v0.3.0) (2026-09-21)

### Features

* **skills:** add AI security review ([#85](https://github.com/entur/ai/issues/85)) ([1d3cdf0](https://github.com/entur/ai/commit/1d3cdf027ad5628d8564b9af4f8f2b05107de71d))
* **skills:** add uniformen skill to the marketplace ([#82](https://github.com/entur/ai/issues/82)) ([15e16ca](https://github.com/entur/ai/commit/15e16ca7a873beb89e83a97191341375cd505fca))
* update logging.md and tracing.md to align with newest guidelines. ([#79](https://github.com/entur/ai/issues/79)) ([2705ef6](https://github.com/entur/ai/commit/2705ef6b2752deb9553e8f2d3ea01a0b2d2c32a3))

### Documentation

* **alerting:** filter kube_* metrics on exported_namespace ([#86](https://github.com/entur/ai/issues/86)) ([bf5fdc3](https://github.com/entur/ai/commit/bf5fdc33e70dce1c0b113d677ebce9c2a1f74a46))

## [0.2.1](https://github.com/entur/ai/compare/v0.2.0...v0.2.1) (2026-09-09)

### Bug Fixes

* Update api guidelines related stuff ([#80](https://github.com/entur/ai/issues/80)) ([d86f550](https://github.com/entur/ai/commit/d86f5501a67c47c4db1c63b20175d65424731f9e))

### Documentation

* **alerting:** align PagerDuty routing with so-incident-management ([#84](https://github.com/entur/ai/issues/84)) ([80a53d6](https://github.com/entur/ai/commit/80a53d68b4d13bd2b57033433e58601787f4569b))

## [0.2.0](https://github.com/entur/ai/compare/v0.1.2...v0.2.0) (2026-08-07)

### Features

* **plugins:** add entur-linje design system plugin ([#74](https://github.com/entur/ai/issues/74)) ([58d5a79](https://github.com/entur/ai/commit/58d5a79a7cc512fb6e293f128599d53b50bf0c0f))
* **skills:** add Scala support to setup-agent-config ([#77](https://github.com/entur/ai/issues/77)) ([fd036d8](https://github.com/entur/ai/commit/fd036d8432cca6977e115e2d268f87bf343e075d))
* **skills:** add setup-agent-config skill for onboarding existing repos ([#75](https://github.com/entur/ai/issues/75)) ([f01dbac](https://github.com/entur/ai/commit/f01dbacb6fcb8e53c5746735c71d310e104d77b0))

### Documentation

* add English IT systems and software policy ([#69](https://github.com/entur/ai/issues/69)) ([7a75d3d](https://github.com/entur/ai/commit/7a75d3d7c84481570501742263865109af05d9c1))
* update self service instructions ([#70](https://github.com/entur/ai/issues/70)) ([f7413fe](https://github.com/entur/ai/commit/f7413fe8def43b26fc3052a9e968e09187cc0363))
* update tracing.md ([#76](https://github.com/entur/ai/issues/76)) ([71a443c](https://github.com/entur/ai/commit/71a443ce380284eaaa083a8b23c0e1e108e491e5))

## [0.1.2](https://github.com/entur/ai/compare/v0.1.1...v0.1.2) (2026-06-19)

### Documentation

* **guides:** align reference guidance with golden path ([#66](https://github.com/entur/ai/issues/66)) ([f937eee](https://github.com/entur/ai/commit/f937eee5523da8a97dd917975429059841fc7827))
* standardise guide metadata and fix CI/CD references ([#68](https://github.com/entur/ai/issues/68)) ([30fc89d](https://github.com/entur/ai/commit/30fc89df1d908856e8324f2e9fcc9173b663ce21))

## [0.1.1](https://github.com/entur/ai/compare/v0.1.0...v0.1.1) (2026-06-10)

### Bug Fixes

* add alerting reference ([#62](https://github.com/entur/ai/issues/62)) ([2b66982](https://github.com/entur/ai/commit/2b6698252614b6481a0ec9b6fcf99dcae171fff3))
* add incident response playbook ([#61](https://github.com/entur/ai/issues/61)) ([968a528](https://github.com/entur/ai/commit/968a528228d7666ac58e70a4b3443580b9c4c8a9))
* update PSQL cred's ([#63](https://github.com/entur/ai/issues/63)) ([e4eb933](https://github.com/entur/ai/commit/e4eb933bb285237d9793e0c5111ed3667036666f))

## [0.1.0](https://github.com/entur/ai/compare/v0.0.2...v0.1.0) (2026-06-05)

### Features

* Cloud Run - 'bronze' path ([#52](https://github.com/entur/ai/issues/52)) ([9c9df81](https://github.com/entur/ai/commit/9c9df81debabeecbbcf35ef96e1860ca3eb0f241))

### Documentation

* **cicd:** require per-job permissions on terraform workflow calls ([#50](https://github.com/entur/ai/issues/50)) ([d659076](https://github.com/entur/ai/commit/d659076caae501fe690be4eff3de952ba2450736))
* **iam-roles:** document source of truth and sync procedure ([#56](https://github.com/entur/ai/issues/56)) ([6e3f0ad](https://github.com/entur/ai/commit/6e3f0ad7b97b5866342c5d726576ff92ab3e88ae))
* **iam-roles:** mirror six new roles from upstream allowlist ([#58](https://github.com/entur/ai/issues/58)) ([3363358](https://github.com/entur/ai/commit/3363358ada4527e72883da65ed012ab24b185e2e))
* move contributing guidance to CONTRIBUTING.md ([#48](https://github.com/entur/ai/issues/48)) ([bac629f](https://github.com/entur/ai/commit/bac629f4777712031cce8b9fedc94d1a16a52db4))
* **profiler:** add profiler.md playbook and extract from observability ([#57](https://github.com/entur/ai/issues/57)) ([257b259](https://github.com/entur/ai/commit/257b25920c617ff91857061665b8bed1de92972c))
* Revise review process and documentation testing notes ([#49](https://github.com/entur/ai/issues/49)) ([fde31a5](https://github.com/entur/ai/commit/fde31a50c8b1e6cf557762a38604348fc0f98a05))
* **tracing:** add tracing.md playbook and extract from observability/logging ([#55](https://github.com/entur/ai/issues/55)) ([0f676a4](https://github.com/entur/ai/commit/0f676a42e89c7ca77fe8f72f26fa433daef49642))
* **tracing:** fix Go exporter self-loop and Cloud Run sampler advice ([#59](https://github.com/entur/ai/issues/59)) ([21f1335](https://github.com/entur/ai/commit/21f133546ee289ce772c009121ea3c4c4c425522))

## [0.0.2](https://github.com/entur/ai/compare/v0.0.1...v0.0.2) (2026-05-26)

### Bug Fixes

* switch release-please to node type so package.json is bumped ([#44](https://github.com/entur/ai/issues/44)) ([e6aad5c](https://github.com/entur/ai/commit/e6aad5cd66cec24a35d97ec593fad91d9b99f8d4))

## 0.0.1 (2026-05-26)

### Features

* 1st initial commit ([d670a3a](https://github.com/entur/ai/commit/d670a3a00ff5f614e5fb1d4030d66d04bf1199ba))
* add GCP project naming docs, comprehension tests, and bootstrap… ([#6](https://github.com/entur/ai/issues/6)) ([39f9dde](https://github.com/entur/ai/commit/39f9dde5820d7707a4c3c974ec2df3e498d2523a))
* **plugins:** clean up plugin naming and port remaining 2 skills ([#19](https://github.com/entur/ai/issues/19)) ([f97a6ae](https://github.com/entur/ai/commit/f97a6aed784de254056561fe0498b2e2d1870100))
* **plugins:** Support existing guides through plugin ([#22](https://github.com/entur/ai/issues/22)) ([80d27b7](https://github.com/entur/ai/commit/80d27b76c4ff832e5c321b1524b65b23aaa0d711))
* PoC of plugin marketplace support ([#18](https://github.com/entur/ai/issues/18)) ([d128243](https://github.com/entur/ai/commit/d128243d8016c0c5f8bb426f4257bffe9532c296))
* **tests:** add MCP knowledge-base quality test suite ([#39](https://github.com/entur/ai/issues/39)) ([f4c8a9c](https://github.com/entur/ai/commit/f4c8a9c79498995d4fe1dc2f21e58578ffe5522a))

### Bug Fixes

* **docs:** correct and extend cicd guides ([#28](https://github.com/entur/ai/issues/28)) ([a79cc74](https://github.com/entur/ai/commit/a79cc74b35d8b6a230943ec4f29992275f0c49e2))
* Pink Elephant Theory - improve AI language to use 'Always' ([#12](https://github.com/entur/ai/issues/12)) ([f299a78](https://github.com/entur/ai/commit/f299a78abfd0554f94f2e506c39d5eb7d7b82ebe))
* remove PG_USER/PG_PASSWORD from ExternalSecrets examples ([#10](https://github.com/entur/ai/issues/10)) ([a940209](https://github.com/entur/ai/commit/a940209317b73e58909f7720610e56e643c5ce77))
* specify use entur self-service ([#5](https://github.com/entur/ai/issues/5)) ([30da007](https://github.com/entur/ai/commit/30da00728bbf9609b0689c49ee599fee1c8b8df3))
* **tests:** route agents to setup-cicd-workflows skill + cleanup ([#38](https://github.com/entur/ai/issues/38)) ([7dbc558](https://github.com/entur/ai/commit/7dbc558fbe8b8b2788d0311cd4a60aec18e220e5))
* **tests:** stabilize flaky and failing scenario tests ([#30](https://github.com/entur/ai/issues/30)) ([cd33a0a](https://github.com/entur/ai/commit/cd33a0a1b5ed74fe02012d2ebeac3a272b8df800))
* url for developer guide ([#37](https://github.com/entur/ai/issues/37)) ([836f3a6](https://github.com/entur/ai/commit/836f3a62112ce08ca84d2f1c2e0a27f6a49ceea8))
