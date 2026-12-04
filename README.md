# renovate-config

Shared Renovate presets. Consume them with `extends` from any repository's `renovate.json`.

## Architecture

This repository uses a two-layer preset layout:

- **Layer 1 (`default.json`):** Universal baseline that enforces `minimumReleaseAge: "1 day"`, a weekly early-Monday schedule (`before 6am on Monday`; the time zone is set in `default.json`), `rebaseWhen: "conflicted"`, PR rate limits (`prConcurrentLimit: 3`, `prHourlyLimit: 2`), disabled lockfile maintenance, grouped patch/digest automerging, grouped weekly minor review PRs, Dependency Dashboard approval for major updates, and twice-weekly grouped security alerts. It avoids `config:best-practices` and blanket SemVer pinning.
- **Layer 2 (repo-type & composable presets):** Specialized presets that extend `default.json` (or compose add-on rules) for specific workloads.

## Preset Selection

| Preset | Extends Baseline | Use When | Key Behavior |
| --- | --- | --- | --- |
| `default.json` (`github>dbensmith/renovate-config`) | Yes (is baseline) | General repos with CI checks | Weekly grouped PRs, automerged patch/digest PRs, dashboard-gated majors |
| `iac.json` (`github>dbensmith/renovate-config:iac`) | Yes | OpenTofu, Ansible, Docker/Compose, infrastructure stacks | Includes `custom-managers`, container/Actions digest pinning, monthly lockfile maintenance, `registry.opentofu.org` routing, manual OpenTofu provider review |
| `app.json` (`github>dbensmith/renovate-config:app`) | Yes | Deployed apps, services, CLI tools | Container/Actions digest pinning, monthly lockfile maintenance, automerged `>=1.0` `devDependencies` minors |
| `dotfiles.json` (`github>dbensmith/renovate-config:dotfiles`) | Yes | Chezmoi + `mise` workstation repos | Includes `custom-managers`, chezmoi `dot_config/mise/` file patterns, Actions digest pinning, automerged `>=1.0` minors |
| `custom-managers.json` (`github>dbensmith/renovate-config:custom-managers`) | No (composable) | Repo tracks non-native `# renovate:` pins or `apm.yml` | Adds generic `# renovate:` regex manager, `apm.yml` `git-refs` manager, and `customManagers:dockerfileVersions` |
| `no-ci.json` (`github>dbensmith/renovate-config:no-ci`) | No (composable) | Repo has no automated CI checks | Disables all automerge (including vulnerability alerts) so humans review every PR |

*Note: there is no `library.json` preset. `default.json` already leaves SemVer ranges unpinned, which suits published libraries.*

## Consumer Snippets

### Standard Application (`app`)

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dbensmith/renovate-config:app"]
}
```

### Infrastructure (`iac`)

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dbensmith/renovate-config:iac"]
}
```

### Dotfiles Without CI (`dotfiles` + `no-ci`)

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>dbensmith/renovate-config:dotfiles",
    "github>dbensmith/renovate-config:no-ci"
  ]
}
```

### Baseline Without CI (`default` + `no-ci`)

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>dbensmith/renovate-config",
    "github>dbensmith/renovate-config:no-ci"
  ]
}
```

## CI Workflow Triggers and Automerge

The presets assume GitHub native auto-merge is disabled (`allow_auto_merge: false`) and that CI runs only on `pull_request` and `push` to `main`. Because of that, `default.json` sets:

- `"automergeType": "pr"`
- `"platformAutomerge": false`

Renovate opens PRs, waits for PR status checks to pass, and merges them directly.

### Opting Into Branch Automerge

To save PR churn with `"automergeType": "branch"`, update the repository's CI workflow triggers to run on `renovate/**` pushes as well:

```yaml
on:
  push:
    branches:
      - main
      - "renovate/**"
  pull_request:
```

Then override `"automergeType": "branch"` in the repository's `renovate.json`.

### Repositories Without CI

Repositories with no CI checks (or deploy-only push workflows) must compose `github>dbensmith/renovate-config:no-ci` after their base preset so Renovate never automerges unverified updates.

## Onboarding a Repository

Use these steps to add a repository or to move an existing Renovate config onto these presets.

### 1. Inspect the repository

1. Read `.github/workflows/*.yml`. Note whether checks run on `pull_request`, on `push` to `renovate/**`, only on `push` to the default branch, or not at all.
2. Check GitHub auto-merge: `gh api repos/<owner>/<repo> --jq '{allow_auto_merge, default_branch, private}'`.
3. Read the existing `renovate.json`, `renovate.json5` or `.github/renovate.json`.
4. List the ecosystems: infrastructure (`tofu/`, Ansible, Compose, `Containerfile`), workstation (`mise`, chezmoi templates), Python, Node, and any `# renovate:` annotations.

### 2. Choose `extends`

1. Pick one base preset from [Preset Selection](#preset-selection).
2. Add `github>dbensmith/renovate-config:custom-managers` when the base is `app` or the baseline and the repository has `# renovate:` annotations or `apm.yml` commit pins.
3. Add `github>dbensmith/renovate-config:no-ci` last when no CI check gates pull requests. Deploy-only `push` workflows do not count.

### 3. Keep repository-specific settings local

Keep these in the repository's own `renovate.json`, not in the shared presets:

- `customDatasources` and custom `customManagers` (for example CDN URLs, unannotated workflow inputs, or `apm.yml` PyPI packages).
- `ignorePaths` and disabled managers for files owned by an upstream fork.
- `minimumReleaseAgeBehaviour: "timestamp-optional"` for datasources without release timestamps.
- Deliberate `rangeStrategy: "pin"`, `allowedVersions` caps, and manual-review rules for `0.x` packages.
- Narrow `managerFilePatterns` or `ignorePaths` where dormant files carry `# renovate:` markers.

Keep `"$schema": "https://docs.renovatebot.com/renovate-schema.json"`. Keep `automergeType: "pr"` and `platformAutomerge: false` unless CI also runs on `renovate/**` pushes (see [Opting Into Branch Automerge](#opting-into-branch-automerge)).

### 4. Validate

```bash
npx --yes --package renovate -- renovate-config-validator --strict renovate.json
```

Custom manager regexes must be RE2-compatible: no lookaheads, lookbehinds, or backreferences.

### Public repository boundary

This repository is public. Never add private repository names, internal hostnames, internal domains, or credentials to it. Settings that would expose them belong in the consuming repository.

## Filtering Low/Moderate CVEs at the Source

Renovate has no native severity threshold to ignore Low or Moderate CVEs. To keep low-severity alerts from opening PRs:

1. Open the repository on GitHub and go to **Settings > Code security**.
2. Create a **Dependabot rule** (auto-triage rule) to dismiss Low and Moderate alerts automatically.

Renovate reads GitHub's Dependabot alert feed (`vulnerabilityAlerts`), so dismissed alerts stop generating Renovate security PRs.

## Custom Manager Annotation Examples

Extend `github>dbensmith/renovate-config:custom-managers` (included automatically by `iac` and `dotfiles`) to track pinned versions with `# renovate:` comments.

### YAML (`group_vars`, workflows, `mise-version.yml`)

```yaml
# renovate: datasource=github-releases depName=opentofu/opentofu
opentofu_version: "1.13.10"

# renovate: datasource=github-releases depName=jdx/mise extractVersion=^v(?<version>.+)$
version: 2026.11.10
```

### Containerfile / Dockerfile

```dockerfile
# renovate: datasource=npm depName=example-cli
ARG EXAMPLE_CLI_VERSION=2.4.2
```

### Shell (`.sh` / `.sh.tmpl`)

```bash
# renovate: datasource=pypi depName=uv
UV_VERSION=0.13.10 sh "$UPDATER_SCRIPT"
```

### PowerShell (`.ps1` / `.ps1.tmpl`)

```powershell
# renovate: datasource=github-releases depName=PowerShell/PowerShell extractVersion=^v(?<version>.+)$
$PowerShellVersion = "7.5.0"
```

### APM Skills (`apm.yml`)

```yaml
dependencies:
  apm:
    # renovate: datasource=git-refs depName=example-org/agent-skills packageName=https://github.com/example-org/agent-skills currentValue=main
    - example-org/agent-skills/.apm/skills/example-skill#0123456789abcdef0123456789abcdef01234567
```

### Datasources Without Release Timestamps

Datasources such as `deb`, `pyenv`, or custom HTTP manifests often omit release timestamps, which causes `minimumReleaseAge: "1 day"` to hold updates indefinitely. Add a repo-level `packageRules` override with `"minimumReleaseAgeBehaviour": "timestamp-optional"` for those specific datasources or packages.
