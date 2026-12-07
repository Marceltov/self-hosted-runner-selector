# self-hosted-runner-selector

[![Pairs with github-runner](https://img.shields.io/badge/pairs_with-github--runner-2088FF?logo=githubactions&logoColor=white)](https://github.com/MarcelBruckner-Homelab/github-runner)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A GitHub composite action that picks a **self-hosted** runner when a matching
one is online and falls back to a **GitHub-hosted** runner when none are — so a
job never queues for up to 24h against an offline self-hosted runner.

> 🔗 **Pairs with [`github-runner`](https://github.com/MarcelBruckner-Homelab/github-runner)** —
> a self-hosted GitHub Actions runner fleet with per-runner Docker-in-Docker
> isolation. Register your runners there; use this action so consumer workflows
> fall back to GitHub-hosted runners instead of queuing when the fleet is offline.

It checks the runners API and outputs a ready-to-use `runs-on` value: your
self-hosted labels when a matching runner is up, your fallback labels otherwise.
One tiny `choose-runner` job runs the selector, then every real job
auto-configures its own `runs-on` from that output — no duplicated jobs, no
per-runner `if:` gates.

## Usage

```yaml
jobs:
  choose-runner:
    runs-on: ubuntu-latest
    timeout-minutes: 2
    outputs:
      runner: ${{ steps.select.outputs.runner }}
    steps:
      - id: select
        uses: MarcelBruckner-Homelab/self-hosted-runner-selector@v1
        with:
          org: <ORG_NAME>                    # or: repository: owner/repo (defaults to current)
          primary-labels: self-hosted,docker # probed AND used as runs-on when available
          fallback-labels: ubuntu-latest     # runs-on when no primary is online
          token: ${{ secrets.RUNNER_CHECK_TOKEN }}

  build:
    needs: choose-runner
    runs-on: ${{ fromJson(needs.choose-runner.outputs.runner) }}
    steps:
      - uses: actions/checkout@v4
      - run: docker compose build
```

**Targeting a specific machine or OS** is just a matter of labels: set
`primary-labels: self-hosted,macOS,unity` to require a Mac,
`self-hosted,Linux,docker` to require a Linux box, or `self-hosted,docker` to
accept any runner in the fleet. Matching is AND-semantics — a runner must carry
*all* of the `primary-labels` — and that same set is what gets emitted as
`runs-on`, so availability and scheduling never drift apart.

## Inputs

| Input | Default | Purpose |
|-------|---------|---------|
| `token` | — (required) | PAT that can read runner status (see [Token](#token)). |
| `primary-labels` | `self-hosted` | Comma-separated; a runner must carry **all** of them. Becomes `runs-on` when available. |
| `fallback-labels` | `ubuntu-latest` | Comma-separated; the `runs-on` used when no primary is online. |
| `primaries-required` | `1` | Choose the primary only when at least this many matching runners are online. |
| `repository` | current repo | `owner/repo` to query. Ignored when `org` is set. |
| `org` | `''` | Organization to query instead of a repository. |

## Outputs

| Output | Description |
|--------|-------------|
| `runner` | A `fromJson`-ready `runs-on` array — the primary labels when available, else the fallback labels. |
| `online` | `"true"` if enough matching primaries are online, else `"false"`. Handy for a later step that wants to know which runner it landed on. |
| `count` | Number of matching primaries currently online. |

Anything that goes wrong — missing token, API error, no match — resolves to the
**fallback**, so a job never queues against an offline runner.

## Token

The action reads runner status through the GitHub API, which needs a
**read-only** PAT (kept separate from any read/write token used to register
runners). Store it as the repository or organization secret `RUNNER_CHECK_TOKEN`
and scope the fine-grained PAT to just a status read:

- querying **organization** runners (`org:` input): **Organization permissions →
  Self-hosted runners: Read-only**
- querying **repository** runners (`repository:` input): **Repository permissions
  → Administration: Read-only**

A read-only token means a leaked check secret can't register or remove runners.
The token is passed via an environment variable and never logged; inputs are
referenced as shell variables (not interpolated into the script), so crafted
label values can't inject commands.

## Versioning

Pin to a moving major tag for non-breaking updates (`@v1`) or an exact release
for reproducibility (`@v1.0.0`). Publishing to the GitHub Marketplace is
optional — the action is fully usable from any public repo by ref without a
listing.

## Credits

The label-array-as-`runs-on` output model is inspired by
[`mikehardy/runner-fallback-action`](https://github.com/mikehardy/runner-fallback-action)
(MIT). This is an independent implementation — a composite action built on
`gh` + `jq` (both preinstalled on GitHub-hosted runners), with a read-only
token and `online`/`count` outputs.

## License

[MIT](LICENSE)

## Contributing

CI runs actionlint on the workflows, ShellCheck on the action's script (taken out of `action.yml` with `yq`), and the action itself without a token, which must fall back to `ubuntu-latest`.
