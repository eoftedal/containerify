# Changelog

## [4.1.1] - 2026-12-07

### Changed

- Upgraded `tar` from 7 to 8. `--layerOwner` was adapted to tar 8's entry API, and it still sets uid/gid and pins timestamps for reproducible builds.
- Dependency updates (`cross-spawn`, `brace-expansion`, `js-yaml`, `@humanfs/node`).

## [4.1.0] - 2026-07-21

### Added

- `--toOciLayout <path>` to export a spec-compliant [OCI Image Layout](https://github.com/opencontainers/image-spec/blob/main/image-layout.md), packed as a single tar file (the convention `skopeo`/`crane` call `oci-archive`). Unlike `--toTar`/`--toDocker`, this always emits genuinely OCI-typed media types in `index.json` and the `blobs/sha256/*` manifest, even when the pulled base image used Docker v2 media types.

## [4.0.0] - 2026-07-02

### Breaking changes

- **Requires Node.js >= 22.** Older Node versions are no longer supported (`engines` is set accordingly).
- **`--layerOwner` changes image digests.** It previously had no effect at all with tar 7 (the uid/gid were never applied) and forced epoch timestamps. It now correctly sets the uid/gid and honors `--setTimeStamp` / `--preserveTimeStamp`, so images built with `--layerOwner` get different - and now reproducible - digests than before.
- **A registry-less `--from` / `--to` now errors.** Values such as `--from node:alpine` (no registry host) previously produced a broken URL; they now fail fast with a clear message. Use `--fromImage` / `--toImage` for images without a registry host.
- **Corrupt base-image layers now abort the build.** Downloaded (and cached) layers are verified against their digest, and a mismatch throws instead of being silently reused.

### Added

- `--writePrefixedDigestTo` to write the resulting image digest with the `sha256:` prefix (`--writeDigestTo` still writes bare hex).
- Additional `--platform` architecture mappings: `ppc64le`, `s390x`, `riscv64`.

### Fixed

- Replaced the undeclared `minizlib` dependency with Node's built-in `zlib`, so installs work under strict/pnpm setups.
- `--toDocker` combined with `--toTar` no longer crashes with `EEXIST` on the temporary `totar` directory.
- Network/socket errors are now propagated through the normal rejection paths instead of throwing an uncaught exception that killed the process and skipped cleanup.
- Layer cache entries are fully written before being reused, and downloaded layers are verified against their digest (on both download and cache hit), preventing silent reuse of truncated/corrupt layers.
- `getUploadUrl` no longer rejects after already resolving on a valid `202` response.
- Config-file auto-detection now reads `containerify.json` from `--folder` instead of the current working directory.
- Health-check (and other dashed) options are now accepted from the config file (keys are matched using commander's attribute names).
- `--customContent` and `--extraContent` paths are validated relative to `--folder`.
- `--from docker.io/node:alpine` (and other official images) now resolve to the `library/` namespace; a registry-less `--from node:alpine` now fails with a clear error.
- `--buildFolder` is now honored as the working directory (previously parsed and documented but ignored).
- `--layerOwner` now actually applies the given uid/gid (it was a no-op with tar 7, whose `onWriteEntry` runs before the entry header exists) and no longer silently discards `--setTimeStamp` / `--preserveTimeStamp` or produces non-reproducible layers.
- `addEnvsLayer` no longer double-applies environment variables or crashes on base images without an existing `Env` list.
- The `authorization` header is stripped when a request is redirected to a different host (replaces the AWS-specific presigned-URL workaround).
- The temporary build directory is now removed even when a build fails.

### Changed

- Removed the `fs-extra` runtime dependency; runtime dependencies are now just `commander` and `tar`.
- `npm run check` now also runs `prettier --check .`.

## [3.5.1] - 2026-07-01

### Bugfix

- Typo in healthcheck related args

## [3.5.0] - 2026-06-30

### Added

- Support for `--expose` to expose container ports. Can be specified multiple times. Accepts port-only (defaults to tcp) or port/protocol (e.g. `8080/tcp`, `53/udp`).
- Support for `--healthcheck-cmd` to set a health check command. Additional options `--healthcheck-interval`, `--healthcheck-timeout`, `--healthcheck-start-period`, `--healthcheck-start-interval`, and `--healthcheck-retries` require `--healthcheck-cmd` to be set.

## [3.4.1] - 2026-06-30

### Changed

- Documented the `--writeDigestTo` option in the README.

## [3.4.0] - 2026-06-30

### Added

- Support for `--additionalTag` to tag the target image with multiple tags. Can be specified more than once. As suggested by @benmatthews

## [3.3.2] - 2026-02-07

### Chore

- Update dependencies

## [3.3.1] - 2025-03-20

### Added

- Support for --writeDigestTo to write the final digest to given file

## [3.2.1] - 2025-03-20

### Changed

- Prohibit setting both --setTimeStamp and --preserveTimeStamp
- Make better use of Commander package

## [3.2.0] - 2025-03-19

### Added

- Option to preserve original timestamps

### Fixed

- Automatically base64 encode more GitHub token types

## [3.1.2] - 2025-02-10

### Bugfix

- Docker redirects to AWS signed URL did not complete

## [3.1.1] - 2024-01-28

### Fixed

- Use processed token instead of raw supplied auth to get upload URL

## [3.1.0] - 2024-01-27

### Added

- Allow pushing without a token (`--allowNoPushAuth`) to registries that allow it

### Fixed

- Fixed an error with failed push (using a token) when pulling without a token

## [3.0.1] - 2024-01-18

### Fixed

- Allow pulling from registries without a token

## [3.0.0] - 2024-01-17

### Added

- Support for specifying registry+image in one parameter (`--to` and `--from` as opposed to `--toRegistry` + `--toImage` etc)
- Support for cross mounting of base imagelayers: https://docker-docs.uclv.cu/registry/spec/api/#cross-repository-blob-mount . This should save space in registries and be more efficient.
- Support for GitLab CI-tokens

### Fixed

- Uses `application/content-stream` as Content-Type when POSTing layers to registry as Github++ doesn't like us posting the actual media type and the docker description also suggests `application/content-stream` (https://docker-docs.uclv.cu/registry/spec/api/#monolithic-upload)
- Handle relative URLs when posting to /blobs/uploads/

## [2.6.1] - 2023-11-12

### Added

- Option for optimistic remote registry cache checking. i.e. treat redirects as layer existing

### Fixed

- Follow redirects when checking for existing layers in remote registry

## [2.6.0] - 2023-10-11

### Added

- You can now specify the destination path for `customContent` as `--customContent local-path:/path/in/container`

## [2.5.2] - 2023-10-11

### Fixed

- Reverting 2.5.1, but allowing `ENTRYPOINT`, `WORKDIR` and `USER` to be explicitely set when using `customContent`

## [2.5.1] - 2023-10-11

### Fixed

- Layers for `ENTRYPOINT`, `WORKDIR` and user information are now being added when using `customContent`

## [2.5.0] - 2023-07-07

### Added

- Option to import created image directly into local docker registry
- Bumping dependencies

## [2.4.0] - 2023-06-21

- Internal refactoring

## [2.3.0] - 2023-06-21

- Internal refactoring

## [2.2.0] - 2023-05-02

- Adding provenance build

## [2.1.0] - 2023-04-10

### Added

- Allow specifying a cache folder to cache base layers which should speed up consecutive builds
- Support for customContent from config file
- Support for extraContent from config file

## [2.0.1] - 2023-03-14

### Repository renamed

- Rename GitHub repo from `doqr` to `containerify`

## [2.0.0] - 2023-03-13

### Breaking change

- Rename from `doqr` to `containerify`

## [1.1.0] - 2023-03-04

### Added

- Support for OCI Image Index (application/vnd.oci.image.index.v1)
- Support for OCI Image Manifest (application/vnd.oci.image.manifest.v1)
- Support for Docker Manifest List (application/vnd.docker.distribution.manifest.list.v2)
- Option for selecting preferred platform (OS and architecture) similar to Docker

### Improvement

- Add `doqr` version in manifest history `created_by` field

## [1.0.4] - 2023-02-07

### Fixed

- Don't add extra trailing slash if already present in `fromRegisty` or `toRegistry`
- Clarify error message with label defined with both `--label` and `--labels`
- Create parent directory for tar-image if not existing
- Trim whitespace around labels and env-variables

## [1.0.3] - 2022-02-06

### Improvement

- Improve error message when empty node_modules layer

## [1.0.2] - 2022-02-06

### Bugfix

- setTimeStamp broken after TypeScript migration

## [1.0.1] - 2022-02-06

### Fix

- Remove debug residue

## [1.0.0] - 2022-02-06

### Rewrite

- Rewritten to TypeScript

## [0.6.0] - 2022-02-03

### Added

- Support for config as .json-file

## [0.5.0] - 2022-01-19

### Added

- Support for adding environment variables similar to labels

### Fixed

- Don't try to add labels if none are specified

## [0.4.2] - 2023-01-19

### Fixed

- Initialize `config.container_config` in case it's `undefined`

## [0.4.1] - 2022-03-24

### Dependency update / security

- Update minimist due to vuln in 1.2.5: https://github.com/advisories/GHSA-xvch-5gv4-984h

## [0.4.0] - 2021-04-12

### Added

- Allow specifying multiple labels by using `--label` multiple times

## [0.3.2] - 2021-04-12

### Fixed

- Update help and readme

## [0.3.1] - 2021-02-10

### Fixed

- Unwanted debug logging

## [0.3.0] - 2021-02-10

### Added

- Possible to add additional files/folders to specified destinations in the image with `--extraContent`

## [0.2.0] - 2020-08-05

### Added

- Support for setting the owner of the work folder (gid:uid)

## [0.1.0] - 2020-03-30

### Added

- Support custom layer (drops default entrypoint, user, workdir, node_modules layer and app layer). Only adds the specified files

## [0.0.11] - 2020-03-30

### Modified

- Don't include .git and .gitignore if in same folder

## [0.0.10] - 2020-03-08

### Modified

- Updated the README with improved example and missing option for the timestamp

## [0.0.9] - 2020-03-08

### Removed

- Removed files from npm package and simplified package.json to use defaults

## [0.0.8] - 2020-03-08

### Added

- Ability to set a specific timestamp on all files/tars/configs to support hermetic builds. Typically one would use the git commit time (`--setTimeStamp=$(git show -s --format="%aI" HEAD)`). If omitted, the timestamp is set to epoch 0. [`420e248`](https://github.com/eoftedal/doqr/commit/420e248e4daf5470e91834f11a52633a566f5783)
