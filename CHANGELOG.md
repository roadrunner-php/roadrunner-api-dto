# Changelog

## [2.6.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v2.5.0...v2.6.0) (2026-12-16)


### Features

* update API to RR 6.1.0, Temporal 1.64.6 ([#55](https://github.com/roadrunner-php/roadrunner-api-dto/issues/55)) ([ac091f5](https://github.com/roadrunner-php/roadrunner-api-dto/commit/ac091f5ba84de6925740d95b7610991ce4ea5294))

## [2.5.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v2.4.0...v2.5.0) (2026-12-11)


### Features

* update API to 6.1.0 ([#53](https://github.com/roadrunner-php/roadrunner-api-dto/issues/53)) ([b1eddb7](https://github.com/roadrunner-php/roadrunner-api-dto/commit/b1eddb7cb1c6e72acf44fbc467cfac03178e4cda))

## [2.4.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v2.3.0...v2.4.0) (2026-12-02)


### Features

* update API to 6.1.0 ([#51](https://github.com/roadrunner-php/roadrunner-api-dto/issues/51)) ([bc537f1](https://github.com/roadrunner-php/roadrunner-api-dto/commit/bc537f129cc93a4ee7be606aaf74c81109ee3916))

## [2.3.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v2.2.0...v2.3.0) (2026-11-14)


### Features

* update API to 6.1.0 ([#49](https://github.com/roadrunner-php/roadrunner-api-dto/issues/49)) ([45f94eb](https://github.com/roadrunner-php/roadrunner-api-dto/commit/45f94eb2f73fd68dc20dbc208cf749dcc2bd14d8))

## [2.2.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v2.1.0...v2.2.0) (2026-11-03)


### Features

* update API to 6.1.0 ([#47](https://github.com/roadrunner-php/roadrunner-api-dto/issues/47)) ([40211a5](https://github.com/roadrunner-php/roadrunner-api-dto/commit/40211a53ba35cf7de8b4ac56312fea563135d5a7))

## [2.1.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v2.0.0...v2.1.0) (2026-10-10)


### Features

* rename the package to roadrunner/api-dto ([5246175](https://github.com/roadrunner-php/roadrunner-api-dto/commit/5246175f5e10c745d6ac4e2cab1a335ef749a376))


### Documentation

* refresh the README ([82ff008](https://github.com/roadrunner-php/roadrunner-api-dto/commit/82ff008bffe3638c4aa4173b5c0c90ba8ba0a34c))

## [2.0.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v1.18.0...v2.0.0) (2026-10-09)


### ⚠ BREAKING CHANGES

* `RoadRunner\Centrifugal\API\DTO\V1\Command` loses `id`, `method`, `params` and `rate_limit`; `Reply` loses `id`, `result` and `rate_limit`; `UpdatePushStatusRequest::uid` is renamed to `analytics_uid`; `RateLimitRequest`, `RateLimitResponse` and `RateLimitResult` are removed, following the removal of `centrifuge.RateLimit` in RoadRunner v3.

### Features

* regenerate DTOs for API 6.0.0 ([#38](https://github.com/roadrunner-php/roadrunner-api-dto/issues/38)) ([843dfb1](https://github.com/roadrunner-php/roadrunner-api-dto/commit/843dfb19ad4d2549d674434306f2818fd0c7caa1))

## [1.18.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v1.17.0...v1.18.0) (2026-10-09)


### Features

* update API to 6.0.0 ([#36](https://github.com/roadrunner-php/roadrunner-api-dto/issues/36)) ([e991549](https://github.com/roadrunner-php/roadrunner-api-dto/commit/e9915495334a9e127a375ad6ca1a976eb140ec22))

## [1.17.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v1.16.0...v1.17.0) (2026-09-16)


### Features

* update API to 4.24.0 ([#34](https://github.com/roadrunner-php/roadrunner-api-dto/issues/34)) ([cf9a4dc](https://github.com/roadrunner-php/roadrunner-api-dto/commit/cf9a4dc1fa5764755d71b8b966d31154611bf182))

## [1.16.0](https://github.com/roadrunner-php/roadrunner-api-dto/compare/v1.15.0...v1.16.0) (2026-09-12)


### Features

* regenerate the Temporal API from v1.63.5 ([#24](https://github.com/roadrunner-php/roadrunner-api-dto/issues/24)) ([981b328](https://github.com/roadrunner-php/roadrunner-api-dto/commit/981b3280dec1445137d14a84216ee0826d7ddfd4))
* update API to 4.24.0 ([#33](https://github.com/roadrunner-php/roadrunner-api-dto/issues/33)) ([a19080a](https://github.com/roadrunner-php/roadrunner-api-dto/commit/a19080acb9f054be5b6b4931a0de58a02c9a1b2c))


### Bug Fixes

* **ci:** generate DTOs against the latest Temporal API ([ec7707b](https://github.com/roadrunner-php/roadrunner-api-dto/commit/ec7707be56ac3acdd8204000ea8c1c67d077259b))
* **ci:** make DTO generation resilient to a stale API pin ([b5e6124](https://github.com/roadrunner-php/roadrunner-api-dto/commit/b5e6124be67b02e3209eb850b54ea114d38fcb20))
* **ci:** pin protoc to v31 to match committed DTOs ([ec55aee](https://github.com/roadrunner-php/roadrunner-api-dto/commit/ec55aeee1ed69f1d5b34c7527e2825a07032b1c7))
* **ci:** pin protoc to v34 for DTO generation ([e4e61db](https://github.com/roadrunner-php/roadrunner-api-dto/commit/e4e61db5934f65f337ee9c6e8cc0580bc63873fc))
* **ci:** standardise DTO generation on protoc v34 ([11bd1d3](https://github.com/roadrunner-php/roadrunner-api-dto/commit/11bd1d332ca0ad8379edb72db5702354164f0421))
