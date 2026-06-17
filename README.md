# Java Version Upgrade — dual-target (Claude Code + GitHub Copilot)

> **Internal Java-upgrade automation** for Gradle- and Maven-based services. Supports any source version → any newer target version (8→11, 8→17, 8→21, 11→17, 11→21, 17→21, 17→25, 21→25, …) via a modular hop-matrix architecture. The build tool is auto-detected; all build-tool-specific commands and file shapes live in a single `build-tool-matrix.md` abstraction.
>
> **Two delivery surfaces, one source of truth.** Use it in **Claude Code** as an installable plugin OR in **VS Code GitHub Copilot Chat** as a prompt file. Both invoke the same runbook and the same compatibility matrices.

📘 **Peer user guide on Confluence:** [Java Version Upgrade Agent — User Guide](https://nice-ce-cxone-prod.atlassian.net/wiki/spaces/IN/pages/3843720730/Java+Version+Upgrade+Agent+User+Guide)

---

## Architecture at a glance

```
java-version-migration-agent/
├── plugins/java-upgrade/                       ← Claude Code plugin shell
│   ├── .claude-plugin/plugin.json              ← Claude plugin manifest
│   ├── commands/java-upgrade.md                ← /java-upgrade slash command (Claude)
│   ├── agents/{discovery,verification}-agent.md ← Claude sub-agents (Task tool)
│   └── skills/java-upgrade/                    ← KNOWLEDGE LAYER (shared)
│       ├── SKILL.md                            ← Claude auto-trigger
│       ├── runbook.md                          ← phase-by-phase orchestrator
│       ├── compatibility/                      ← per-hop matrices + resolver
│       ├── build-tool-matrix.md                ← Gradle ⇄ Maven abstraction
│       ├── toolchain-matrix.md
│       ├── ci-discovery.md
│       ├── conventions.md
│       └── image-convention.md
│
├── .github/                                    ← GitHub Copilot shell
│   ├── prompts/java-upgrade.prompt.md          ← /java-upgrade in Copilot Chat
│   └── copilot-instructions.md                 ← Copilot auto-trigger
│
├── .claude-plugin/marketplace.json             ← Claude marketplace manifest
└── README.md
```

| Layer | Files | Used by Claude? | Used by Copilot? |
|---|---|---|---|
| **Knowledge — orchestrator** | [runbook.md](plugins/java-upgrade/skills/java-upgrade/runbook.md) | ✅ | ✅ |
| **Knowledge — version-pair compatibility** | [compatibility/](plugins/java-upgrade/skills/java-upgrade/compatibility/) | ✅ | ✅ |
| **Knowledge — universal patterns** | [compatibility/_common.md](plugins/java-upgrade/skills/java-upgrade/compatibility/_common.md) | ✅ | ✅ |
| **Knowledge — build tool (Gradle ⇄ Maven)** | [build-tool-matrix.md](plugins/java-upgrade/skills/java-upgrade/build-tool-matrix.md) | ✅ | ✅ |
| **Knowledge — toolchain** | [toolchain-matrix.md](plugins/java-upgrade/skills/java-upgrade/toolchain-matrix.md) | ✅ | ✅ |
| **Knowledge — CI** | [ci-discovery.md](plugins/java-upgrade/skills/java-upgrade/ci-discovery.md) | ✅ | ✅ |
| **Knowledge — conventions** | [conventions.md](plugins/java-upgrade/skills/java-upgrade/conventions.md) | ✅ | ✅ |
| **Knowledge — image** | [image-convention.md](plugins/java-upgrade/skills/java-upgrade/image-convention.md) | ✅ | ✅ |
| **Claude slash command** | [commands/java-upgrade.md](plugins/java-upgrade/commands/java-upgrade.md) | ✅ | — |
| **Claude auto-trigger** | [SKILL.md](plugins/java-upgrade/skills/java-upgrade/SKILL.md) | ✅ | — |
| **Claude sub-agents** | [agents/](plugins/java-upgrade/agents/) | ✅ | — (runs inline) |
| **Copilot slash prompt** | [.github/prompts/java-upgrade.prompt.md](.github/prompts/java-upgrade.prompt.md) | — | ✅ |
| **Copilot auto-trigger** | [.github/copilot-instructions.md](.github/copilot-instructions.md) | — | ✅ |
| **Claude marketplace** | [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) | ✅ | — |

### Why split this way?

Generalizing the original "Java 17→21" workflow to "any-to-any" required separating **orchestration** (generic phase sequence) from **knowledge** (version-pair-specific breaking changes). The orchestrator composes whatever hop files the resolver returns:

| Request | Hop chain | Matrices loaded |
|---|---|---|
| 17 → 21 | `[17→21]` | `java-17-to-21.md` |
| 11 → 21 | `[11→17, 17→21]` | both |
| 8 → 21 | `[8→11, 11→17, 17→21]` | all three |
| 17 → 25 | `[17→21, 21→25]` | both |

When the same library appears in multiple matrices with different version floors, the **highest** wins.

### Future-proofed

Adding Java 29 = one new file `compatibility/java-25-to-29.md` + one row in `_resolver.md` + one row in `toolchain-matrix.md`. **Zero changes** to the runbook, SKILL, slash command, prompt file, or sub-agents.

---

## Use in GitHub Copilot (VS Code)

There are two install modes, depending on whether you want to keep this tool repo separate or vendor it into the target repo.

### Mode A — Multi-root workspace (recommended for iteration)

#### In VS Code

1. Open both the target service repo **and** this tool repo in the same VS Code window:
   ```
   File → Add Folder to Workspace…
   ```
2. Open Copilot Chat and switch to **Agent** mode (top-left mode dropdown).
3. Type `/java-upgrade` — VS Code finds the prompt file because the tool repo is in the workspace.
4. Provide the FROM/TO versions and (if needed) the new container image when prompted.

> The prompt file references the knowledge files using `#file:` paths relative to the tool repo. VS Code resolves them automatically because the tool repo is loaded.

#### In IntelliJ IDEA (or any JetBrains IDE)

> Requires the JetBrains **GitHub Copilot** + **GitHub Copilot Chat** plugins (version that supports Agent mode and `.prompt.md` files — 2024.2+ recommended). If your Copilot plugin is older or doesn't pick up the prompt file, use **Mode B** below (vendor) and just drive it with natural language — the auto-trigger in `.github/copilot-instructions.md` still works.

1. Install the **GitHub Copilot** and **GitHub Copilot Chat** plugins (*Settings → Plugins → Marketplace*) and sign in.
2. Open the target service project. Then add this tool repo as an additional module inside the same IntelliJ project (this is the JetBrains equivalent of a VS Code multi-root workspace):
   ```
   File → New → Module from Existing Sources… → select the java-version-migration-agent folder → follow the wizard
   ```
   Both projects now appear side-by-side in the **Project** tool window.
3. Open the **GitHub Copilot Chat** tool window (right sidebar) and switch the mode dropdown to **Agent**.
4. Type `/java-upgrade` — the plugin resolves the prompt file from the added module.
5. Provide the FROM/TO versions and (if needed) the new container image when prompted.

> The `#file:` references in the prompt file resolve against any module root in the project, so no path edits are needed.

### Mode B — Vendor into target repo (recommended for distribution)

If you want a teammate to run the upgrade on a service without cloning this tool repo separately:

```powershell
# From the target service repo root:
$tool = "C:\path\to\java-version-migration-agent"
mkdir .github\prompts -Force | Out-Null
Copy-Item $tool\.github\prompts\java-upgrade.prompt.md .github\prompts\
Copy-Item $tool\.github\copilot-instructions.md .github\
Copy-Item -Recurse $tool\plugins\java-upgrade\skills\java-upgrade .github\java-upgrade-knowledge
Copy-Item -Recurse $tool\plugins\java-upgrade\agents .github\java-upgrade-knowledge\agents

# Then update the #file: paths in .github\prompts\java-upgrade.prompt.md from
#   ../../plugins/java-upgrade/skills/java-upgrade/…
# to
#   ../java-upgrade-knowledge/…
```

After that the developer just opens Copilot Chat in the target repo, types `/java-upgrade`, and runs the workflow.

### Natural language (Copilot auto-trigger)

In any repo where [.github/copilot-instructions.md](.github/copilot-instructions.md) is present, you can also just say:

> Upgrade this service from Java 8 to Java 21.

> Migrate the repo to JDK 17 using the standard al2023 base image.

Copilot picks up the instructions, loads the same runbook + matrices, and runs the same approval-gated workflow.

---

## Use in Claude Code

### Install (one-time, per developer)

```
/plugin marketplace add https://github.com/<your-org>/java-version-migration-agent
/plugin install java-upgrade@company-java-tooling
```

To update later:

```
/plugin marketplace update company-java-tooling
/plugin install java-upgrade@company-java-tooling
```

### Local testing without the marketplace

While iterating on the plugin itself:

```
/plugin install --path C:\path\to\java-version-migration-agent\plugins\java-upgrade
```

…or drop the plugin folder contents into a target repo's `.claude/{skills,commands,agents}/` for in-repo testing.

### Slash command (Claude)

```
/java-upgrade 17 21 369498121101.dkr.ecr.us-west-2.amazonaws.com/.../java/java21:al2023-v0.0
```

Omit any argument and the command will prompt you for it. Image is only needed if the repo uses Jib or a Dockerfile.

| Flag | Effect |
|---|---|
| `--no-pr` | Apply all changes/commits but skip push and PR creation |
| `--strict` | Pause for approval after every WRITE phase (default is one gate after Phase 2) |
| `--skip-local-build` | Don't run the local build (`./gradlew build` / `./mvnw install`) — rely on CI |
| `--branch <name>` | Override the branch name from `conventions.md` |
| `--target <branch>` | Override the PR base branch |
| `--ticket <id>` | Provide a ticket ID for branch/commit templates using `{TICKET}` |

### Natural language (Claude skill auto-loads)

> Upgrade this service from Java 8 to Java 21.

The skill triggers, asks for any missing inputs, and runs the same workflow.

---

## Ways to invoke the agent

You don't have to remember a specific command — the agent triggers from a slash command **or** natural-language phrasing. All of the following are equivalent and work in **GitHub Copilot Chat (VS Code or IntelliJ)** *and* **Claude Code**, as long as the agent is available in the workspace.

### Slash command

```text
/java-upgrade                                    # prompts you for FROM, TO, image
/java-upgrade 21                                 # only TO — FROM is read from your build files
/java-upgrade 17 21                              # FROM and TO
/java-upgrade 11 21 <new-base-image>             # FROM, TO, and a new container image
/java-upgrade 8 21 --no-pr                       # Claude flag: skip push & PR creation
/java-upgrade 17 25 --strict --ticket JIRA-1234  # Claude flags: per-phase gates + ticket templating
```

> Flags (`--no-pr`, `--strict`, `--skip-local-build`, `--branch`, `--target`, `--ticket`) are Claude-specific. In Copilot, mention the equivalent intent in plain English (e.g. "don't open a PR", "pause after every phase").

### Natural language (preferred for most users)

Any of these will trigger the same workflow:

- *"Upgrade this service from Java 17 to 21."*
- *"Upgrade Java version to 21."*
- *"Migrate this repo to JDK 17."*
- *"Bump Java in this project to 21."*
- *"Move this codebase to Java 25."*
- *"Run a Java upgrade from 8 to 21."*
- *"Help me migrate to Java 25 using the standard al2023 base image."*
- *"I need to upgrade Java; target version is 21."*

If you only give the **target** version, the agent reads the current Java version from your build files (Phase 1) and uses that as FROM. If anything is missing or ambiguous, it asks before doing anything.

---

## Phases (same on both platforms)

| Phase | Type | What |
|---|---|---|
| 0 | WRITE | Create feature branch (name from `conventions.md`) |
| 1 | READ | Discover build files, dependencies, CI/CD across all systems, container config |
| 2 | READ | Compatibility analysis using the loaded hop matrices + common patterns |
| — | **GATE** | **Impact Report — agent stops until you reply `approve`** |
| 3 | WRITE | Build-tool wrapper + Java toolchain/release + JaCoCo + Jib (versions from `toolchain-matrix.md`) |
| 4 | WRITE | Dependency edits — only what Phase 2 flagged, with BOM alignment |
| 5 | WRITE | Source fixes (renamed packages, missing mocks, redundant loggers) |
| 6 | WRITE | Container base image + JVM-flag cleanup (skipped if no container config) |
| 7 | WRITE | CI/CD workflow updates for the detected CI systems (skipped if none) |
| 8 | VERIFY | Full build (`./gradlew clean build` / `./mvnw clean install`), parse test results, commit/push/PR via detected git host |
| 9 | — | Post-deploy verification checklist for the team |
| 10 | ANALYSIS | Optional Java modernization opportunities (union from all loaded matrices) |
| 11 | WRITE | Generate upgrade report (location from `conventions.md`), commit to branch |

---

## Approval gate (non-negotiable, both platforms)

After Phase 2, the agent presents the **Impact Report** and prints exactly:

> **Approval required**: reply `approve` to proceed with all WRITE phases, `cancel` to abort, or list specific items you want changed/removed from the plan before I continue.

Nothing else happens until you reply. Revisions trigger another round.

---

## Configurable conventions

Defaults live in [conventions.md](plugins/java-upgrade/skills/java-upgrade/conventions.md). Override per-repo by adding `.java-upgrade/overrides.md` at the repo root. Override per-invocation via slash-command flags.

| Knob | Default                       | Override |
|---|-------------------------------|---|
| Branch name | `Upgrade-Java-Version`        | `branch.name` (templates support `{FROM}`, `{TO}`, `{TICKET}`) |
| Branch base | repo default branch           | `branch.base` |
| Commit style | plain                         | `commit.style: conventional` |
| Commit granularity | one per WRITE phase           | `commit.granularity: single` |
| Sign-off | off                           | `commit.signoff: true` |
| PR title | `upgrade Java {FROM} → {TO}`  | `pr.title` |
| PR draft | off                           | `pr.draft: true` |
| Reviewers | none                          | `pr.reviewers: alice, bob` |
| Labels | none                          | `pr.labels: deps, java-upgrade` |
| Git host CLI | autodetected (`gh`/`glab`/`az`) | `pr.tool` |
| Report filename | `JAVA_UPGRADE_REPORT.md`      | `report.filename` |

---

## Supported CI systems

Detected and updated automatically (only if files are present in the repo):

- GitHub Actions (`.github/workflows/`)
- GitLab CI (`.gitlab-ci.yml`, `.gitlab/ci/`)
- Jenkins (`Jenkinsfile`, `Jenkinsfile.*`, JCasC YAML)
- Bitbucket Pipelines (`bitbucket-pipelines.yml`)
- Azure Pipelines (`azure-pipelines.yml`, `.azure-pipelines/`)
- CircleCI (`.circleci/config.yml`)
- Buildkite (`.buildkite/pipeline.yml`)
- Drone CI (`.drone.yml`)

Build vs. promotion workflows are classified separately — promotion/deploy workflows are **not** modified. See [ci-discovery.md](plugins/java-upgrade/skills/java-upgrade/ci-discovery.md).

---

## Supported project shapes

| Trait | Supported |
|---|---|
| Single-module Gradle (Groovy or Kotlin DSL) | ✅ |
| Multi-module Gradle | ✅ |
| Single-module Maven (`pom.xml`) | ✅ |
| Multi-module Maven (reactor + parent POM) | ✅ (parent-POM-first resolution) |
| Additional source roots (`integrationTest`, `it`, etc.) | ✅ — all roots grepped |
| Mixed Java + Kotlin / Groovy modules | ✅ |
| Spring Boot 2.x / 3.x | ✅ |
| Kafka Streams services | ✅ (virtual-thread caution flagged) |
| AWS / Azure / GCP SDK projects | ✅ (BOM split detection is family-agnostic) |
| Jib containerization | ✅ (Gradle & Maven plugins) |
| Dockerfile containerization | ✅ |

---

## Pitfalls handled automatically

Detected and fixed (or flagged with remediation) by the agent on both platforms:

- Gradle cache corruption on first run (Windows)
- Foojay SSL failure on corporate networks — uses local JDK directly
- BOM version-split `ClassNotFoundException` at startup — Maven Central POM lookup if local dep tree blocked
- Renamed imports missed in test files — both src AND test grep on every rename
- Real external clients instantiated without mocking in tests — completeness scan
- Hardcoded JRE paths in Jib JVM flags — inspect new image before updating
- Deprecated/removed JVM flags per target Java version (`-Xdebug`, `-XX:+UseConcMarkSweepGC`, `--illegal-access`, `-XX:+UseBiasedLocking`, etc.)
- `mockito-inline` artifact removal in Mockito 5
- Jackson Afterburner → Blackbird (uses `sun.misc.Unsafe`)
- Micrometer `prometheus` → `prometheusmetrics` rename in 1.13+
- Java 8→11 JEE module removal (JAXB, JAX-WS, javax.annotation, etc.)
- Java 11→17 SecurityManager deprecation, RMI Activation removal
- Java 17→21 `Thread.stop/suspend/resume` runtime throw, virtual-thread Kafka Streams caution

---

## Maintaining this tool

### Add a new compatibility matrix (e.g., when Java 29 ships)

1. Copy any existing `compatibility/java-N-to-M.md` as a template.
2. Rename to `compatibility/java-25-to-29.md`.
3. Fill the seven required sections (see [compatibility/README.md](plugins/java-upgrade/skills/java-upgrade/compatibility/README.md)).
4. Add `29` to the `HOP_BOUNDARIES` list in [_resolver.md](plugins/java-upgrade/skills/java-upgrade/compatibility/_resolver.md).
5. Add a row to the table in [_resolver.md](plugins/java-upgrade/skills/java-upgrade/compatibility/_resolver.md).
6. Add the Java 29 row to [toolchain-matrix.md](plugins/java-upgrade/skills/java-upgrade/toolchain-matrix.md).
7. PR. **No changes to runbook / SKILL / slash command / prompt file / agents needed.**

### Add a new CI system

Append a section to [ci-discovery.md](plugins/java-upgrade/skills/java-upgrade/ci-discovery.md) with paths + version reference patterns. Done — runbook picks it up.

### Add a new naming convention

Add the knob + default to [conventions.md](plugins/java-upgrade/skills/java-upgrade/conventions.md). Document the override key. Reference where it's consumed in the runbook.

### Keep both shells in sync

When changing the workflow itself (not the knowledge), update **both**:

- [plugins/java-upgrade/commands/java-upgrade.md](plugins/java-upgrade/commands/java-upgrade.md) (Claude slash command)
- [.github/prompts/java-upgrade.prompt.md](.github/prompts/java-upgrade.prompt.md) (Copilot prompt)

They must remain functionally equivalent. The differences are:

| Aspect | Claude command | Copilot prompt |
|---|---|---|
| Argument syntax | `$ARGUMENTS` macro with positional args | Free-form natural language; agent parses it |
| File references | `${CLAUDE_PLUGIN_ROOT}/...` | `#file:...` workspace paths |
| Sub-agents | `Task` tool delegates to `agents/discovery-agent.md` / `verification-agent.md` | Inline — Copilot has no sub-agent tool |
| Tool catalog | `Read`, `Grep`, `Bash`, `Edit`, `Write`, `WebFetch`, `Task` | `codebase`, `search`, `editFiles`, `runCommands`, `fetch`, `problems`, etc. |

### Release a new plugin version

Bump `version` in [.claude-plugin/marketplace.json](.claude-plugin/marketplace.json) and [plugins/java-upgrade/.claude-plugin/plugin.json](plugins/java-upgrade/.claude-plugin/plugin.json). Tag the commit. Claude teammates pick it up with `/plugin marketplace update`. Copilot teammates just `git pull`.

---

## Ownership

Owned by **Data Streams**. Open an issue or contact [CXone_Platform_DataStreams@nice.com](mailto:CXone_Platform_DataStreams@nice.com) for questions, gaps in the matrices, new pitfalls hit in the wild, or new CI/convention support.
