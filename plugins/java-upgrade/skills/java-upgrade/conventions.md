# Conventions — Branch, Commit, PR, Report

Every team uses different naming and formatting conventions. This file defines the defaults the agent uses, and the points at which a team can override them.

The agent reads this file once at the start of every run. If the repo contains a `.java-upgrade/overrides.md` file (relative to the repo root), those overrides take precedence over the defaults here. This allows per-repo customization without forking the plugin.

---

## Branch naming

| Setting | Default                                | Override key |
|---|----------------------------------------|---|
| Feature branch name | `Upgrade-Java-Version`                 | `branch.name` |
| Branch from | repository default branch (autodetected) | `branch.base` |
| Allow upgrade on existing branch (no new branch) | `false`                                | `branch.in_place` |

### Default behaviour

```
git checkout <default-branch>
git pull origin <default-branch>
git checkout -b Upgrade-Java-Version
```

### Override examples (in `.java-upgrade/overrides.md`)

```
branch.name: java-{FROM}-to-{TO}
branch.base: develop
```

The agent interpolates `{FROM}` and `{TO}` from the actual upgrade inputs. So `java-17-to-21` becomes the branch name.

If the team uses ticket-prefixed branches (`PROJ-1234/java-upgrade`), the agent should prompt the user once at the start of the run for the ticket ID and inject it:

```
branch.name: {TICKET}/java-{FROM}-to-{TO}
```

The agent will ask for `{TICKET}` interactively at run start.

---

## Commit message format

| Setting | Default | Override key |
|---|---|---|
| Style | Plain block (header line + bullet list) | `commit.style` |
| Header template | `upgrade Java {FROM} to {TO}` | `commit.header` |
| Body template | (the bullet list from the runbook) | `commit.body` |
| Sign-off (`Signed-off-by:` line) | `false` | `commit.signoff` |

### Conventional Commits override

Teams enforcing Conventional Commits can override:

```
commit.style: conventional
commit.header: "build(deps)!: upgrade Java {FROM} to {TO}"
commit.signoff: true
```

The `!` after the scope marks it as breaking-change-aware for downstream consumers — appropriate for a library; omit for an application.

### Atomic vs. squashed commits

| Setting | Default | Override key |
|---|---|---|
| Commit strategy | one commit per WRITE phase (Phase 3, 4, 5, 6, 7, 11) | `commit.granularity` |

Default produces 6 commits maximum on the feature branch. Override `commit.granularity: single` to produce one squashed commit with the same body content.

---

## Pull request

| Setting | Default | Override key |
|---|---|---|
| PR title | `upgrade Java {FROM} → {TO}` | `pr.title` |
| PR target branch | `branch.base` (same as branch base) | `pr.target` |
| Auto-add reviewers | none (manual assignment) | `pr.reviewers` (comma list of usernames) |
| Auto-add labels | none | `pr.labels` (comma list) |
| Draft PR | `false` | `pr.draft` |
| PR body template | uses the runbook's PR description block | `pr.body` |
| PR creation tool | `gh` CLI if available, otherwise show manual URL | `pr.tool` (`gh` / `glab` / `bb` / `manual`) |

### Multi-platform PR support

| Platform | CLI tool | Detection |
|---|---|---|
| GitHub | `gh pr create` | Default if `git remote -v` shows `github.com` |
| GitLab | `glab mr create` | If remote shows `gitlab.com` or any `gitlab.*` host |
| Bitbucket | (no first-party CLI — agent prints the web URL to open) | If remote shows `bitbucket.org` |
| Azure DevOps | `az repos pr create` | If remote shows `dev.azure.com` or `visualstudio.com` |

The agent autodetects from `git remote get-url origin` and picks the matching tool. If no matching tool is installed, falls back to printing the manual web URL.

---

## Upgrade report

| Setting | Default | Override key |
|---|---|---|
| Report filename | `JAVA_UPGRADE_REPORT.md` | `report.filename` |
| Report location | repo root | `report.path` |
| Include in PR description | `true` (PR body references the file) | `report.in_pr` |
| Commit report in its own commit | `true` | `report.separate_commit` |
| Sign-off on report commit | inherits `commit.signoff` | n/a |

---

## Sourcing overrides at run time

The agent processes overrides in this precedence order (later wins):

1. Defaults in this file.
2. Repo-level overrides in `.java-upgrade/overrides.md` if present.
3. Inline overrides passed as flags to `/java-upgrade` (e.g., `--branch java-upgrade --target develop`).
4. Interactive overrides the user provides when the agent asks (e.g., when no ticket ID is configured but `{TICKET}` is in a template).

The Phase 1 discovery report must echo the **effective** conventions at the top so the user can sanity-check before approval.

---

## Override file format

The override file is a simple key-value Markdown block (parsed by the agent, no special tooling). Place it at `.java-upgrade/overrides.md` in the target repo.

Example `.java-upgrade/overrides.md`:

```markdown
# Java upgrade overrides for this repository

branch.name: java-{FROM}-to-{TO}
branch.base: develop

commit.style: conventional
commit.header: "build(deps): upgrade Java {FROM} to {TO}"
commit.granularity: single
commit.signoff: true

pr.title: "build(deps): upgrade Java {FROM} → {TO}"
pr.target: develop
pr.reviewers: alice, bob
pr.labels: deps, java-upgrade
pr.draft: true

report.filename: docs/upgrades/java-{FROM}-to-{TO}.md
```

Keys not listed in the override file fall back to the defaults in this file. The agent must tolerate unknown keys (forward compatibility) and emit a warning rather than failing.

---

## Fleet rollout sequencing (multi-repo)

This agent upgrades **one repository per run**. When a whole fleet of related repositories is being moved to a new Java version, the order in which they are upgraded matters, because consumers reference the floors their dependencies publish. Recommended ordering (advisory, build-tool-neutral):

1. **Core / parent / platform artifact first** — the shared build configuration that other repos inherit (e.g., a Maven parent POM, a Gradle convention/`platform` BOM, or a shared build-logic plugin). Aligning Java level + dependency management here lets every downstream repo inherit it.
2. **Shared / utility libraries next** — internal libraries consumed by services. Publish their upgraded versions so services have a real floor to depend on.
3. **Deployable services last** — they consume the now-published library versions and own the container/CI/runtime changes.

Within a single repo the same principle applies top-down: a multi-module reactor/aggregator upgrades its parent/root module before its children (see [build-tool-matrix.md](build-tool-matrix.md) §4 parent-first rule).

| Setting | Default | Override key |
|---|---|---|
| Fleet ordering | core/parent → shared libs → services | `fleet.order` (comma-separated tiers, advisory only) |

Following this order keeps the "required floor not yet published" bridge (see [compatibility/_common.md](compatibility/_common.md) Pitfall 13) a rare exception rather than the norm.

---

## Adding a new convention point

If a future requirement needs a new configurable knob:

1. Add it to the appropriate table above with a sensible default.
2. Reference it in the runbook where it's consumed.
3. Document the override key.

Do not hardcode new conventions inside the runbook or commands — every new naming/formatting decision should live here.
