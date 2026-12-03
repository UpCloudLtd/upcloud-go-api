# Changelog

All notable changes to the v9 major version of this project will be documented in this file.
See updating [Changelog example here](https://keepachangelog.com/en/1.0.0/)

This changelog tracks v9 pre-releases while v9 is developed on the `v9` branch.
It will be merged into the root `CHANGELOG.md` when v9 becomes stable and lands on `main`.

## [Unreleased]

## [9.0.0-alpha.0.0.118.0] - 2026-12-03

### Added

- container registry: `ContainerRegistryServiceModify.ConfiguredStatus` can be set to `started` to start a registry that the platform has stopped, for example when the account ran out of credits.
- container registry: `ContainerRegistryOperationalStateStopped` operational state.
- managed database: PostgreSQL version `19`.
- managed database: `DatabaseServicePropertiesPg.PgCron.MaxRunningJobs` to configure the maximum number of concurrently running pg_cron jobs.
- managed database: `DatabaseServicePropertiesValkey.ValkeyModulesEnabled` to enable the `json`, `bloom` and `search` Valkey modules.

### Changed

- **Breaking**, managed database: `DatabaseNodeProgressUpdateResponse.Current`, `Max` and `Min` change from `*int32` to `*int64`.
- container registry: restarting a stopped registry with `RestartContainerRegistry` starts it again.

## [9.0.0-alpha.0.0.117.0] - 2026-12-01

### Changed

- go: minimum Go version is 1.26.11.
- generator: upgrade oapi-codegen to v2.9.0. Client templates follow its
  upstream v2.9.0 templates. Local edits live in
  `generator/config/templates/patches`.
- gateway: `GatewayLabelCreateRequest.Value` drops its pointer.
- generator: nullable fields use `nullable.Nullable[T]`. An unset optional field is omitted.
  An explicit null sends JSON `null`. Callers that set a pointer must change.
- network peering: `NetworkPeering.CreatedAt` and `NetworkPeering.UpdatedAt` change from pointers to `nullable.Nullable`.
- Run `make test-public-api` to compare the public API with the checked-in baseline.

## [9.0.0-alpha.0.0.108.0] - 2026-10-05

### Changed

- Initial v9 alpha release.

[Unreleased]: https://github.com/UpCloudLtd/upcloud-go-api/compare/v9.0.0-alpha.0.0.118.0...HEAD
[9.0.0-alpha.0.0.118.0]: https://github.com/UpCloudLtd/upcloud-go-api/compare/v9.0.0-alpha.0.0.117.0...v9.0.0-alpha.0.0.118.0
[9.0.0-alpha.0.0.117.0]: https://github.com/UpCloudLtd/upcloud-go-api/compare/v9.0.0-alpha.0.0.108.0...v9.0.0-alpha.0.0.117.0
[9.0.0-alpha.0.0.108.0]: https://github.com/UpCloudLtd/upcloud-go-api/releases/tag/v9.0.0-alpha.0.0.108.0
