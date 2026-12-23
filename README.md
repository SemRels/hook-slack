# hook-slack

[![Latest Release](https://img.shields.io/github/v/release/SemRels/hook-slack?label=version&color=blue)](https://github.com/SemRels/hook-slack/releases/latest)
[![CI](https://github.com/SemRels/hook-slack/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/hook-slack/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/hook-slack)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/hook-slack/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/hook-slack)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/hook-slack)](https://api.reuse.software/info/github.com/SemRels/hook-slack)

Posts a release announcement to Slack using an incoming webhook.

This plugin is distributed as the standalone Go binary
`semrel-plugin-hook-slack`. Semrel executes the binary as a subprocess, provides
plugin configuration through `SEMREL_PLUGIN_*` environment variables, provides
release context through `SEMREL_*` environment variables, reads standard output,
and treats exit code `0` as success and any non-zero exit code as failure.
Install the binary in `~/.semrel/plugins/` or anywhere on your `$PATH`.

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

Every option can be set as an entry under `args` in `.semrel.yaml`. semrel
passes each entry to the plugin as the environment variable shown in the table,
so you can also set that variable directly (for example in your CI environment)
instead of using `args`.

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

## `SEMREL_*` release context used

| Variable | Description |
| --- | --- |
| `SEMREL_VERSION` | Resolved release version for the current run. |
| `SEMREL_TAG_NAME` | Git tag name semrel will create or publish. |
| `SEMREL_NEXT_VERSION` | Next version computed by semrel for the release. |
| `SEMREL_CHANGELOG` | Generated changelog text for the release. |
| `SEMREL_DRY_RUN` | Whether semrel is running in dry-run mode. |

## Example behavior

The plugin sends a formatted Slack message with the release tag and changelog
summary. In dry-run mode it prints the payload instead of calling the webhook.

## Protocol

The plugin speaks the gRPC plugin protocol (ADR-001) with semrel cores that
support it and serves `HooksPlugin.OnSuccess` (`OnFail` is a no-op). With older
cores it falls back to the environment-variable protocol, so behavior is
unchanged. In gRPC mode, settings missing from the release context (for
example `SEMREL_PLUGIN_WEBHOOK_URL`) are still read from the environment.

## License

Apache-2.0

[plugin documentation]: https://www.semrel.io/plugins/hooks/hook-slack/
