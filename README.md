# hook-slack

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-slack?label=version&color=blue)](https://github.com/SemRels/hook-slack/releases/latest)
[![CI](https://github.com/SemRels/hook-slack/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-slack/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-slack)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-slack/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-slack)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-slack)](https://api.reuse.software/info/github.com/SemRels/hook-slack)

Posts a release announcement to Slack using an incoming webhook.

This plugin is distributed as the standalone Go binary
`semrel-plugin-hook-slack`. semrel starts the binary and talks to it over the
semrel gRPC plugin protocol (see [Protocol](#protocol)); it is not meant to be
run directly. Install the binary in `~/.semrel/plugins/` or anywhere on your
`$PATH`.

## Installation

```sh
semrel plugin install @semrel/hook-slack
```

This installs the binary from the registry and records its checksums in
`.semrel.lock`. See the [plugin documentation] for configuration, prerequisites,
and dry-run behavior.

### Binary

```bash
go install github.com/SemRels/hook-slack/cmd/plugin@latest
```

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the
GitHub Container Registry on every release:

```bash
docker pull ghcr.io/semrels/hook-slack:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include
a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/hook-slack:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/hook-slack/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```


## Configuration

```yaml
plugins:
  - uses: "@semrel/hook-slack"
    phase: release
    args:
      webhook_url: "https://hooks.slack.com/services/xxx/yyy/zzz"
      channel: "#releases"
      username: "semrel"
      icon_emoji: ":rocket:"
      max_retries: "3"
      retry_delay: "2s"
```

## Options

Every option can be set as an entry under `args` in `.semrel.yaml`. You can
also set the environment variable shown in the table (for example as a CI
secret) instead of using `args`; an `args` entry takes precedence over the
environment variable.

| Argument | Environment variable | Required | Description | Default |
| --- | --- | --- | --- | --- |
| `webhook_url` | `SEMREL_PLUGIN_WEBHOOK_URL` | Required | Slack incoming webhook URL. | None |
| `channel` | `SEMREL_PLUGIN_CHANNEL` | Optional | Slack channel override for the message. | Webhook default |
| `username` | `SEMREL_PLUGIN_USERNAME` | Optional | Display name for the webhook sender. | `semrel` |
| `icon_emoji` | `SEMREL_PLUGIN_ICON_EMOJI` | Optional | Emoji icon for the webhook sender. | `:rocket:` |
| `max_retries` | `SEMREL_PLUGIN_MAX_RETRIES` | Optional | Retries on transient network failures and HTTP 5xx responses. | `3` |
| `retry_delay` | `SEMREL_PLUGIN_RETRY_DELAY` | Optional | Delay between retry attempts. | `2s` |

## Retry behavior

The plugin retries transient failures caused by network errors or HTTP `5xx`
responses. HTTP `2xx` and `4xx` responses are not retried. Each retry attempt is
logged to standard error.

## Release context used

The plugin reads these fields of the gRPC `ReleaseContext` sent by semrel
(never from the process environment):

| Field | Description |
| --- | --- |
| `version` | Resolved release version for the current run. |
| `tag_name` | Git tag name semrel will create or publish. |
| `next_version` | Next version computed by semrel for the release. |
| `changelog` | Generated changelog text for the release. |
| `dry_run` | Whether semrel is running in dry-run mode. |

## Testing

Call the plugin through semrel instead of running the binary with `SEMREL_*`
environment variables:

```sh
semrel plugin call ./bin/plugin --phase release --version 1.2.3 \
  --arg webhook_url=https://hooks.slack.com/services/xxx/yyy/zzz --dry-run
```

With `--dry-run` the plugin prints the Slack payload (webhook URL masked)
instead of sending it. Add `--json` to see the full gRPC response.

## Example behavior

The plugin sends a formatted Slack message with the release tag and changelog
summary. In dry-run mode it prints the payload instead of calling the webhook.

## Protocol

The plugin speaks only the semrel gRPC plugin protocol (ADR-001) and serves
`HooksPlugin.OnSuccess` (`OnFail` is a no-op). It requires a semrel core with
gRPC plugin support (SemRels/semrel#432); the legacy env/stdout/exit-code
protocol is no longer supported. Running the binary directly prints a hint
and exits with code 2; `--version` and `--info` print the plugin version and
metadata. `SEMREL_PLUGIN_*` environment variables remain a valid settings
source.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-slack/
