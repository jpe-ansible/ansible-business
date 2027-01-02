# Changelog

## [0.7.9](https://github.com/jpe-ansible/ansible-business/compare/v0.7.8...v0.7.9) (2027-01-02)


### Bug Fixes

* **load_inventory:** resolve only the application inventory ([#55](https://github.com/jpe-ansible/ansible-business/issues/55)) ([56af89c](https://github.com/jpe-ansible/ansible-business/commit/56af89c79b6f16ed1ebf0dc25a4c8837f2adc2a8))

## [0.7.8](https://github.com/jpe-ansible/ansible-business/compare/v0.7.7...v0.7.8) (2027-01-02)


### Performance Improvements

* **deps:** pin community.proxmox by commit ([#48](https://github.com/jpe-ansible/ansible-business/issues/48)) ([b3a92ac](https://github.com/jpe-ansible/ansible-business/commit/b3a92acef4e814e519c9682ab07917621ad42419))

## [0.7.7](https://github.com/jpe-ansible/ansible-business/compare/v0.7.6...v0.7.7) (2027-01-02)


### Bug Fixes

* **roles:** give every role one name and one home ([#43](https://github.com/jpe-ansible/ansible-business/issues/43)) ([a2a6694](https://github.com/jpe-ansible/ansible-business/commit/a2a6694ba9f49a791713f9e34524b632d5b0a65c))

## [0.7.6](https://github.com/jpe-ansible/ansible-business/compare/v0.7.5...v0.7.6) (2026-12-30)


### Bug Fixes

* **deps:** install every collection from its git source ([#35](https://github.com/jpe-ansible/ansible-business/issues/35)) ([16d14db](https://github.com/jpe-ansible/ansible-business/commit/16d14dbdb8501a01b63e4645cacd12d00c55f429))

## [0.7.5](https://github.com/jpe-ansible/ansible-business/compare/v0.7.4...v0.7.5) (2026-12-26)


### Performance Improvements

* **ci:** cache and parallelize Ansible contract checks ([#28](https://github.com/jpe-ansible/ansible-business/issues/28)) ([31a2c71](https://github.com/jpe-ansible/ansible-business/commit/31a2c718d81935cd5da856d0a4966bd5b785da6c))

## [0.7.4](https://github.com/jpe-ansible/ansible-business/compare/v0.7.3...v0.7.4) (2026-12-25)


### Bug Fixes

* **inventory:** always reach a container through its node ([#26](https://github.com/jpe-ansible/ansible-business/issues/26)) ([3c39336](https://github.com/jpe-ansible/ansible-business/commit/3c393365d5b6318888a289cc18f11031981d0021))

## [0.7.3](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.7.2...v0.7.3) (2026-12-23)


### Bug Fixes

* **deps:** use twenty collection 0.4.3 ([#24](https://github.com/jpe-ansible/ansible-homelab-apps/issues/24)) ([0e4e9fb](https://github.com/jpe-ansible/ansible-homelab-apps/commit/0e4e9fb11043242886afbfaaa8ef1eb47e93531f))

## [0.7.2](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.7.1...v0.7.2) (2026-12-22)


### Bug Fixes

* **deps:** use twenty collection 0.4.2 ([#22](https://github.com/jpe-ansible/ansible-homelab-apps/issues/22)) ([6f7bf51](https://github.com/jpe-ansible/ansible-homelab-apps/commit/6f7bf5180f291715666747b480af511154f71380))

## [0.7.1](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.7.0...v0.7.1) (2026-12-22)


### Bug Fixes

* **ai_trader:** find the route by its hyphenated name ([#20](https://github.com/jpe-ansible/ansible-homelab-apps/issues/20)) ([f468faa](https://github.com/jpe-ansible/ansible-homelab-apps/commit/f468faa1e646036a1830c6f718ccc47a2e88713d))
* **connection:** manage containers without a terminal ([#21](https://github.com/jpe-ansible/ansible-homelab-apps/issues/21)) ([3aa3d57](https://github.com/jpe-ansible/ansible-homelab-apps/commit/3aa3d57106cee371b255db4717aac9fa33176684))
* **deps:** use ai-trader collection 0.5.0 ([#18](https://github.com/jpe-ansible/ansible-homelab-apps/issues/18)) ([6e9f30c](https://github.com/jpe-ansible/ansible-homelab-apps/commit/6e9f30c905ebbbea32f9f90ab7f2505b2cd0dd30))

## [0.7.0](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.6.0...v0.7.0) (2026-12-22)


### Features

* **ai_trader:** deploy AI-Trader on its own guest ([#14](https://github.com/jpe-ansible/ansible-homelab-apps/issues/14)) ([c2590ee](https://github.com/jpe-ansible/ansible-homelab-apps/commit/c2590ee01c21d02c04229b3eda3f52c4867dd0a1))


### Bug Fixes

* **lint:** use the production profile ([#16](https://github.com/jpe-ansible/ansible-homelab-apps/issues/16)) ([2fad16e](https://github.com/jpe-ansible/ansible-homelab-apps/commit/2fad16e9eda6d4dafb3fe0088558cbfffb0ccfd4))
* **site:** forward logs over UDP ([#17](https://github.com/jpe-ansible/ansible-homelab-apps/issues/17)) ([06de698](https://github.com/jpe-ansible/ansible-homelab-apps/commit/06de69839ed4d677560c28f95e21ec6812bd8d96))

## [0.6.0](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.5.0...v0.6.0) (2026-12-22)


### Features

* **site:** pull images through the registry cache and packages over HTTPS ([#12](https://github.com/jpe-ansible/ansible-homelab-apps/issues/12)) ([615ee77](https://github.com/jpe-ansible/ansible-homelab-apps/commit/615ee77261ee5d6b484ff9b03b493381f4e79d4a))

## [0.5.0](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.4.0...v0.5.0) (2026-12-19)


### Features

* **baseline:** route guest apt through the platform package cache ([#10](https://github.com/jpe-ansible/ansible-homelab-apps/issues/10)) ([7d1351e](https://github.com/jpe-ansible/ansible-homelab-apps/commit/7d1351e4b0ede74ca9044c4b46390fd58e6242db))

## [0.4.0](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.3.0...v0.4.0) (2026-12-19)


### Features

* **baseline:** ship logs, host metrics and container metrics from every app guest ([#8](https://github.com/jpe-ansible/ansible-homelab-apps/issues/8)) ([6019799](https://github.com/jpe-ansible/ansible-homelab-apps/commit/60197998e9753cceecc455397e64a0f5443acf97))

## [0.3.0](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.2.0...v0.3.0) (2026-12-19)


### Features

* **twenty:** local storage, logger email and exact pins ([#3](https://github.com/jpe-ansible/ansible-homelab-apps/issues/3)) ([1c0ee5d](https://github.com/jpe-ansible/ansible-homelab-apps/commit/1c0ee5d7ce791a39b5c9f410921e8d864e2b1401))

## [0.2.0](https://github.com/jpe-ansible/ansible-homelab-apps/compare/v0.1.0...v0.2.0) (2026-12-17)


### Features

* **apps:** add scoped application orchestration and Twenty ([#1](https://github.com/jpe-ansible/ansible-homelab-apps/issues/1)) ([3dc372c](https://github.com/jpe-ansible/ansible-homelab-apps/commit/3dc372cab77cf69a57364d31c14615b9303ad626))
