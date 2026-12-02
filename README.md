# terraform-provider-oras

[![CI](https://github.com/vmvarela/terraform-provider-oras/actions/workflows/ci.yml/badge.svg)](https://github.com/vmvarela/terraform-provider-oras/actions/workflows/ci.yml)
[![License: MPL-2.0](https://img.shields.io/badge/License-MPL--2.0-blue.svg)](https://opensource.org/licenses/MPL-2.0)
![Status: experimental](https://img.shields.io/badge/status-experimental-orange)
![Terraform: 1.17 alpha](https://img.shields.io/badge/terraform-1.17%20alpha-blue)

Store Terraform state in an OCI-compatible registry using the ORAS protocol — tested against
ghcr.io and Zot; other registries are untested and behavior is registry-specific. If your team
already runs one, you can skip a dedicated state backend and keep state next to your container images.

Experimental: implements Terraform's `statestore.StateStore` plugin interface, available only in
Terraform 1.17 alpha builds (pinned in `.terraform-version`). Set
`TF_ENABLE_PLUGGABLE_STATE_STORAGE=1` at runtime.

```hcl
terraform {
  required_providers {
    # Pin the exact stable version. Pre-release versions (e.g. 0.1.6-alpha)
    # additionally require an exact pin: Terraform's range operators (~>, >=, …)
    # never select pre-releases.
    oras = { source = "registry.terraform.io/vmvarela/oras", version = "0.1.8" }
  }

  state_store "oras_oci" {
    provider     = oras
    url          = "oci://ghcr.io/myorg/infra-tfstate"
    compression  = true
    lock_ttl     = "15m"
    max_versions = 10
  }
}

provider "oras" {}
```

```bash
export TF_ENABLE_PLUGGABLE_STATE_STORAGE=1
export GHCR_TOKEN=ghp_xxxxxxxxxxxx
terraform init && terraform apply
```

Full configuration reference, storage layout, and locking semantics: [`docs/index.md`](docs/index.md).
Tested Terraform and registry versions: [`docs/guides/compatibility.md`](docs/guides/compatibility.md).
Provider/engine boundary and consistency model: [`docs/architecture.md`](docs/architecture.md).
The registry-facing state engine is [`vmvarela/oras-state`](https://github.com/vmvarela/oras-state), pinned as a normal Go module dependency.
Credential resolution: [`docs/guides/authentication.md`](docs/guides/authentication.md).
Failed state writes and non-renewing leases: [`docs/guides/state-recovery.md`](docs/guides/state-recovery.md).
An apply can change infrastructure before an expired lease prevents saving state;
preserve recovery state and inspect the remote snapshot before retrying.

## Workspace layout upgrade

This branch moves the **legacy layout** to full SHA-256 workspace identifiers,
including `default`. Repositories still using the legacy layout are rejected
until explicitly migrated to a separate empty repository. Stop all writers and
follow the [workspace migration guide](docs/guides/workspace-migration.md)
before upgrading. Repositories already using the hashed layout need no
migration: a workspace without a marker is adopted on the next write. Do not
mix old and new provider versions against the same repository.

Starting with the v0.6.0 engine, `wsmeta-` is reserved for workspace markers.
A pre-existing unrelated tag such as `wsmeta-backup` fails preflight; move it
out of the reserved namespace before upgrading. Valid hashed state needs no migration.

## HTTP and TLS configuration

HTTPS with certificate verification remains the default. Use `plain_http = true`
for local HTTP registries, `ca_file` for private CAs, or `tls_skip_verify = true`
to explicitly disable verification while retaining HTTPS. Legacy `insecure`
is deprecated and preserves its existing behavior; remove it before using
either new option. See [transport upgrade instructions](docs/guides/authentication.md#upgrade-from-insecure).

## Development

```bash
make test                           # provider unit tests, no external deps
make coverage                       # tests + coverage gate (default 80%, COVERAGE_THRESHOLD=N to change)
make lint
make install                        # build + install to ~/.terraform.d/... (VERSION= overrides the mirror dir)
make dev-override                   # generate .terraformrc.dev pointing at this checkout
export TF_CLI_CONFIG_FILE=$PWD/.terraformrc.dev
```

[`examples/main.tf`](examples/main.tf) is a runnable local example against Zot over plain HTTP.

## When to use this

Worth it if you already run an OCI registry — especially GHCR from GitHub Actions, where state
lands beside your images and `GITHUB_TOKEN` already authenticates.

If you don't, the built-in backends (S3, GCS, Azure Blob, Consul) are simpler and more mature.
