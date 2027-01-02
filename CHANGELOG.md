# Changelog

## [0.7.0](https://github.com/jpe-ansible/ansible-storage/compare/v0.6.0...v0.7.0) (2027-01-02)


### Features

* **pbs:** create the read-only identity of the metrics exporter ([#29](https://github.com/jpe-ansible/ansible-storage/issues/29)) ([7d6abcf](https://github.com/jpe-ansible/ansible-storage/commit/7d6abcf2f7fe3a24e1d5adbfb67ede7da68e1dad))

## [0.6.0](https://github.com/jpe-ansible/ansible-storage/compare/v0.5.3...v0.6.0) (2027-01-01)


### Features

* **object_storage:** push the store's metrics to the telemetry hub ([#27](https://github.com/jpe-ansible/ansible-storage/issues/27)) ([6d7a2f6](https://github.com/jpe-ansible/ansible-storage/commit/6d7a2f6485684c2766d9df8da55c8f72b5ec7b7c))

## [0.5.3](https://github.com/jpe-ansible/ansible-storage/compare/v0.5.2...v0.5.3) (2026-12-31)


### Bug Fixes

* **ansible:** read host facts in every run ([#25](https://github.com/jpe-ansible/ansible-storage/issues/25)) ([7993632](https://github.com/jpe-ansible/ansible-storage/commit/79936321ef3bb746adca03198bd99692f79ff623))

## [0.5.2](https://github.com/jpe-ansible/ansible-storage/compare/v0.5.1...v0.5.2) (2026-12-30)


### Bug Fixes

* **deps:** take ansible.utils from its git source ([#23](https://github.com/jpe-ansible/ansible-storage/issues/23)) ([9e16098](https://github.com/jpe-ansible/ansible-storage/commit/9e160988f05a9889220777f13944e825206892ec))

## [0.5.1](https://github.com/jpe-ansible/ansible-storage/compare/v0.5.0...v0.5.1) (2026-12-29)


### Bug Fixes

* **object_storage:** release the collection pins and name the inventory source ([#21](https://github.com/jpe-ansible/ansible-storage/issues/21)) ([643671f](https://github.com/jpe-ansible/ansible-storage/commit/643671fb411b02ee1ce57427ccdf9d236a8c8214))

## [0.5.0](https://github.com/jpe-ansible/ansible-storage/compare/v0.4.1...v0.5.0) (2026-12-27)


### Features

* **object_storage:** give Langfuse its own bucket key and the mirror plays the tag rights ([#17](https://github.com/jpe-ansible/ansible-storage/issues/17)) ([1a78848](https://github.com/jpe-ansible/ansible-storage/commit/1a788487c27ebb9f796b15888f24fcb1bb49047a))

## [0.4.1](https://github.com/jpe-ansible/ansible-storage/compare/v0.4.0...v0.4.1) (2026-12-27)


### Bug Fixes

* **object_storage:** let the inventory keys read an object by its version ([#15](https://github.com/jpe-ansible/ansible-storage/issues/15)) ([3273a7b](https://github.com/jpe-ansible/ansible-storage/commit/3273a7b94961785ce656d6e823c0fbc9a180be51))

## [0.4.0](https://github.com/jpe-ansible/ansible-storage/compare/v0.3.1...v0.4.0) (2026-12-27)


### Features

* **object_storage:** issue keys for the inventory bucket ([#13](https://github.com/jpe-ansible/ansible-storage/issues/13)) ([104ebbb](https://github.com/jpe-ansible/ansible-storage/commit/104ebbb6d867af462cc0c460646fe967a4a2f361))

## [0.3.1](https://github.com/jpe-ansible/ansible-storage/compare/v0.3.0...v0.3.1) (2026-12-25)


### Bug Fixes

* **object_storage:** keep old backup versions for 30 days everywhere ([#9](https://github.com/jpe-ansible/ansible-storage/issues/9)) ([3e3d9be](https://github.com/jpe-ansible/ansible-storage/commit/3e3d9be65cc8f1dd0ee18a9964ca583c74ea8135))

## [0.3.0](https://github.com/jpe-ansible/ansible-storage/compare/v0.2.0...v0.3.0) (2026-12-25)


### Features

* **object_storage:** deploy the object store from this repository ([#6](https://github.com/jpe-ansible/ansible-storage/issues/6)) ([d4502db](https://github.com/jpe-ansible/ansible-storage/commit/d4502db640cb4bb0a11ab5a2d6f43ddfb07676ab))

## [0.2.0](https://github.com/jpe-ansible/ansible-storage/compare/v0.1.0...v0.2.0) (2026-12-23)


### Features

* **deps:** follow the major version of our own collections ([#3](https://github.com/jpe-ansible/ansible-storage/issues/3)) ([627fb6a](https://github.com/jpe-ansible/ansible-storage/commit/627fb6a3a01f8bee57904a9223b48be3410209c9))

## 0.1.0 (2026-12-23)


### Features

* **proxmox_backup_server:** deploy the backup server from this repository ([#1](https://github.com/jpe-ansible/ansible-storage/issues/1)) ([f72ba21](https://github.com/jpe-ansible/ansible-storage/commit/f72ba210f9173a3af985a07f23a78b9582bdf542))
