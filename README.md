# publisher-oci

[![Latest Release](https://img.shields.io/github/v/release/SemRels/publisher-oci?label=version&color=blue)](https://github.com/SemRels/publisher-oci/releases/latest)
[![CI](https://github.com/SemRels/publisher-oci/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/publisher-oci/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/publisher-oci)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/publisher-oci/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/publisher-oci)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/publisher-oci)](https://api.reuse.software/info/github.com/SemRels/publisher-oci)

OCI publisher plugin for semrel. It publishes release artifacts to OCI
registries using `oras push`. semrel starts it as a gRPC plugin and calls its
`PublisherPlugin.Publish` RPC (see [Protocol](#protocol)).

## Protocol

This plugin speaks only the semrel gRPC plugin protocol
([ADR-001](https://github.com/SemRels/semrel/blob/main/docs/adr/ADR-001-grpc-plugin-transport.md),
hashicorp/go-plugin). It requires a semrel core with gRPC plugin support
([SemRels/semrel#432](https://github.com/SemRels/semrel/pull/432)). The legacy
env/stdout/exit-code protocol is no longer supported: running the binary
directly only answers `--version` and `--info`; otherwise it prints a hint and
exits with code 2.

## Repository Layout

```text
cmd/plugin/              Plugin entry point
internal/plugin/         Business logic scaffold
internal/grpc/           gRPC transport scaffold
proto/v1                 Symlink to the SemRel protobuf contract
.github/workflows/       CI, release, and security automation
```

## Installation

```sh
semrel plugin install @semrel/publisher-oci
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

Published binaries are distributed through releases and synchronized to
`registry.semrel.io`.

## Development

```bash
go build ./cmd/plugin
go test ./...
```

Call the plugin through semrel instead of running the binary directly:

```sh
semrel plugin call ./plugin --phase release --version 1.2.3 \
  --arg ref=ghcr.io/semrels/myapp:{version} --arg artifact=dist/myapp.tgz --dry-run
```

## Configuration

Configure in `.semrel.yaml`:

```yaml
plugins:
  - uses: "@semrel/publisher-oci"
    phase: release
    args:
      ref: ghcr.io/semrels/myapp:{version}
      artifacts: dist/myapp-linux-amd64,dist/myapp-linux-arm64
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes `args` to the plugin in the gRPC release context. You can also set the
environment variable shown in the table (for example in your CI environment)
instead of using `args`; an entry in `args` takes precedence.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `ref` | `SEMREL_PLUGIN_REF` | Required | Destination reference. Supports the `{version}` token. | None |
| `artifacts` | `SEMREL_PLUGIN_ARTIFACTS` | Optional | Comma-separated list of artifacts to push. | None |
| `artifacts_json` | `SEMREL_PLUGIN_ARTIFACTS_JSON` | Optional | JSON array of artifacts, used as a fallback for `artifacts`. | None |
| `artifact` | `SEMREL_PLUGIN_ARTIFACT` | Optional | Single artifact, used as a fallback. | None |

Release context (fields of the gRPC release context):

| Field | Description |
| --- | --- |
| `version` / `next_version` | Required release version. |
| `dry_run` | Whether semrel is running in dry-run mode; `oras` is not run. |

After a publication the `Publish` response lists the resolved reference in
`published`.

Dependencies:

- `oras` must be installed and available on `PATH`.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/publishers/publisher-oci/
