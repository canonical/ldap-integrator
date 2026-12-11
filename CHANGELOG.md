# Changelog

## [1.3.2](https://github.com/canonical/ldap-integrator/compare/v1.3.1...v1.3.2) (2026-12-11)


### Bug Fixes

* update charm dependent libs ([55c3fca](https://github.com/canonical/ldap-integrator/commit/55c3fca8d9286ce6e2084621a638274aed16aec5))

## [1.3.1](https://github.com/canonical/ldap-integrator/compare/v1.3.0...v1.3.1) (2026-07-17)


### Bug Fixes

* ci permissions ([32e842e](https://github.com/canonical/ldap-integrator/commit/32e842e4a03bb51f189509a7a3597c55f3be1d26))
* ci permissions ([#189](https://github.com/canonical/ldap-integrator/issues/189)) ([2adda14](https://github.com/canonical/ldap-integrator/commit/2adda146a1031a98927bc439e1c880ba8c1e12f9))

## [1.3.0](https://github.com/canonical/ldap-integrator/compare/v1.2.0...v1.3.0) (2026-07-16)


### Features

* add arm64 support ([#187](https://github.com/canonical/ldap-integrator/issues/187)) ([fc88a4a](https://github.com/canonical/ldap-integrator/commit/fc88a4ac9e69ad2d30a441e72f49b26bf4401cca))
* support arm64 ([4c95327](https://github.com/canonical/ldap-integrator/commit/4c953270ca8bb940888b4c9bfcf7aa6c870e2477))
* update tf module to comply with CC008 specification ([5ee9d17](https://github.com/canonical/ldap-integrator/commit/5ee9d17001aa1462de91fb028412d004610f2698))
* update tf module to comply with CC008 specification ([#182](https://github.com/canonical/ldap-integrator/issues/182)) ([df0af23](https://github.com/canonical/ldap-integrator/commit/df0af237c8b8addc399bd79c210608d83ce2db7c))

## [1.2.0](https://github.com/canonical/ldap-integrator/compare/v1.1.0...v1.2.0) (2026-02-20)


### Features

* bump charm base to 24.04 ([c4647c3](https://github.com/canonical/ldap-integrator/commit/c4647c326d5ac1243947781f8f17e929a3fb4aab))
* bump charm base to 24.04 ([#164](https://github.com/canonical/ldap-integrator/issues/164)) ([6ad8eb4](https://github.com/canonical/ldap-integrator/commit/6ad8eb40147165f0ae7dacc608830eaef01315af))


### Bug Fixes

* use correct syntax for setting config defaults and remove `auth_method` option ([08df187](https://github.com/canonical/ldap-integrator/commit/08df18718f22afa69e8dd863ba79c6c2127d5dbe))
* use correct syntax for setting config defaults and remove `auth_method` option ([07ecbe6](https://github.com/canonical/ldap-integrator/commit/07ecbe66c732dd35e175de0eef4874e3934bc386))

## [1.1.0](https://github.com/canonical/ldap-integrator/compare/v1.0.0...v1.1.0) (2026-01-12)


### Features

* add automation for generating terraform module documentation ([dc3b581](https://github.com/canonical/ldap-integrator/commit/dc3b5813f956541a15e744bd6b6bcecdb439b49f))
* add integration tests for machine clouds ([fe540c6](https://github.com/canonical/ldap-integrator/commit/fe540c62e252442c4c6e5faf025d0e26fc650db1))
* add integration tests for machine clouds ([95317e6](https://github.com/canonical/ldap-integrator/commit/95317e6607d10508cac1f974e23e78036b8135ce))
* add terraform module ([08268fc](https://github.com/canonical/ldap-integrator/commit/08268fc15ac42757518a17375212cf67c9637dcf))
* add terraform module ([ec9f31e](https://github.com/canonical/ldap-integrator/commit/ec9f31e4c3d3a50102ebfa4136b45410a3f3b3ba))
* **ci:** test ldap-integrator on both k8s and machine clouds ([f1828df](https://github.com/canonical/ldap-integrator/commit/f1828df098dc023df41ca775891a0e39ba429ae5))
* consolidate `urls` and `ldaps_urls` into one configuration option ([19f650c](https://github.com/canonical/ldap-integrator/commit/19f650ccac0ab38238df8e1a92fb99dbf25dd068))
* consolidate `urls` and `ldaps_urls` into one configuration option ([78d2f32](https://github.com/canonical/ldap-integrator/commit/78d2f32c9ad106edaa984cba38e0edfbe86fa4b5))
* initial commit ([6a282db](https://github.com/canonical/ldap-integrator/commit/6a282db491997bc3579e506293535560c589d23e))
* make `ldap` endpoint one-to-many ([8381b75](https://github.com/canonical/ldap-integrator/commit/8381b75adec5be6c47cd247a5137c6a0dc04baad))
* make `ldap` endpoint one-to-many ([06d9cea](https://github.com/canonical/ldap-integrator/commit/06d9cea6c5c7c0837dad7dd909566105e54d0423))
* migrate integration tests from `pytest-operator` to `jubilant` ([a9e9dc5](https://github.com/canonical/ldap-integrator/commit/a9e9dc51c41b605f61c3f35571a3a3c7bd3be245))
* migrate unit tests from `pytest-operator` to `jubilant` ([e60f1c0](https://github.com/canonical/ldap-integrator/commit/e60f1c08a753ef7591738ddcfeb7b6e7b626daf4))
* migrate unit tests from legacy `Harness` library to `ops-scenario` ([eca5af2](https://github.com/canonical/ldap-integrator/commit/eca5af25e0faa9246de4f07c195f80dba20aefd4))
* migrate unit tests from legacy `Harness` library to `ops-scenario` ([78ae6d6](https://github.com/canonical/ldap-integrator/commit/78ae6d64762006e0dfd390d462b9772e67ba273d))
* update "requires-python" to 3.10 ([0c1043f](https://github.com/canonical/ldap-integrator/commit/0c1043fad40b13037d495c8199e886ad37a59e2e))


### Bug Fixes

* add tests ([1507114](https://github.com/canonical/ldap-integrator/commit/15071145ef0b8554f310096922d4dbf45c377d6c))
* apply lint rules to integration/test_charm.py ([77b0feb](https://github.com/canonical/ldap-integrator/commit/77b0febbbd94f4ae8f1461b341d16fba73f3dfc3))
* implement ldap integration ([7ae4da7](https://github.com/canonical/ldap-integrator/commit/7ae4da7eec214e7e5137fb77c311ec4ad11f52ab))
* remove `starttls` from required keys set ([64b8eee](https://github.com/canonical/ldap-integrator/commit/64b8eeeae7d3489407085b7d0bba76901176fcc6))
* tiobe analysis ([28d47cf](https://github.com/canonical/ldap-integrator/commit/28d47cf03b5ba0e9e55641443a64ac5fc7bdb735))
* tiobe analysis ([e72ecc0](https://github.com/canonical/ldap-integrator/commit/e72ecc090dbeed510be31cc272f54ceb5321071c))
* use juju secret for password ([4caed6b](https://github.com/canonical/ldap-integrator/commit/4caed6b4b012c8a5d4c99b8cd7c772db9abecddb))
