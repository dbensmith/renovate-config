# renovate-config

Centralized Renovate presets for `dbensmith` repositories.

## Architecture

This repository uses a two-layer preset layout:

- **Layer 1 (`default.json`):** Universal baseline that enforces `minimumReleaseAge: "1 day"`, a weekly Monday schedule (`before 6am on Monday`, `America/Edmonton`), `rebaseWhen: "conflicted"`, PR rate limits (`prConcurrentLimit: 3`, `prHourlyLimit: 2`), disabled lockfile maintenance, grouped patch/digest automerging, grouped weekly minor review PRs, Dependency Dashboard approval for major updates, and twice-weekly grouped security alerts. It avoids `config:best-practices` and blanket SemVer pinning.
- **Layer 2 (repo-type & composable presets):** Specialized presets that extend `default.json` (or compose add-on rules) for specific workloads.

## Preset Selection

| Preset | Extends Baseline | Use When | Key Behavior |
| --- | --- | --- | --- |
| `default.json` (`github>dbensmith/renovate-config`) | Yes (is baseline) | General repos with CI checks | Weekly grouped PRs, automerged patch/digest PRs, dashboard-gated majors |
| `iac.json` (`github>dbensmith/renovate-config:iac`) | Yes | OpenTofu, Ansible, Docker/Compose, homelab stacks | Includes `custom-managers`, container/Actions digest pinning, monthly lockfile maintenance, `registry.opentofu.org` routing, manual OpenTofu provider review |
| `app.json` (`github>dbensmith/renovate-config:app`) | Yes | Deployed apps, services, CLI tools | Container/Actions digest pinning, monthly lockfile maintenance, automerged `>=1.0` `devDependencies` minors |
| `dotfiles.json` (`github>dbensmith/renovate-config:dotfiles`) | Yes | Chezmoi + `mise` workstation repos | Includes `custom-managers`, chezmoi `dot_config/mise/` file patterns, Actions digest pinning, automerged `>=1.0` minors |
| `custom-managers.json` (`github>dbensmith/renovate-config:custom-managers`) | No (composable) | Repo tracks non-native `# renovate:` pins or `apm.yml` | Adds generic `# renovate:` regex manager, `apm.yml` `git-refs` manager, and `customManagers:dockerfileVersions` |
| `no-ci.json` (`github>dbensmith/renovate-config:no-ci`) | No (composable) | Repo has no automated CI checks | Disables all automerge (including vulnerability alerts) so humans review every PR |

*Note: `library.json` is omitted because no active published SemVer package repositories exist in the fleet and `default.json` already leaves SemVer ranges unpinned.*

## Consumer Snippets

### Standard Application (`app`)

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>dbensmith/renovate-config:app"]
}
```

### Infrastructure / Homelab (`iac`)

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

Most repositories in the fleet have GitHub native auto-merge disabled (`allow_auto_merge: false`) and run workflows only on `pull_request` and `push` to `main`. Because of that, `default.json` sets:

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
# renovate: datasource=npm depName=@opencode/cli
ARG OPENCODE_VERSION=2.4.2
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
    # renovate: datasource=git-refs depName=dbensmith/agent-library packageName=https://github.com/dbensmith/agent-library currentValue=main
    - dbensmith/agent-library/.apm/skills/gh-github-workflow#8b7cb4bd02b574da8f355fb376129a786c44ff40
```

### Datasources Without Release Timestamps

Datasources such as `deb`, `pyenv`, or custom HTTP manifests often omit release timestamps, which causes `minimumReleaseAge: "1 day"` to hold updates indefinitely. Add a repo-level `packageRules` override with `"minimumReleaseAgeBehaviour": "timestamp-optional"` for those specific datasources or packages.
