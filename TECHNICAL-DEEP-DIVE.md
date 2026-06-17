# Technical Deep-Dive — Java Version Upgrade Agent

---

## What We Built

A knowledge-driven AI agent that performs Java version upgrades end-to-end on any Gradle- or Maven-based service. It's not a script, not a build-tool plugin, not a one-off prompt — it's a structured system of rules, compatibility matrices, and verification procedures that an AI assistant follows precisely. The build tool is auto-detected, and every build-tool-specific command or file shape is resolved through a single `build-tool-matrix.md` abstraction.

It works in **GitHub Copilot** (VS Code) and **Claude Code** — same knowledge base, two delivery channels. Any engineer on the team can run it by typing `"upgrade Java 17 to 21"` in their IDE.

---

## Highlights

**Any-to-any Java version.** Supports 8→11, 11→17, 17→21, 21→25 — or any combination. Request Java 8→21 and it automatically chains three hop matrices, resolving version conflicts with a "highest floor wins" rule. No limits on source or target version.

**Two delivery channels, one knowledge base.** Works in both GitHub Copilot (VS Code) and Claude Code. Same rules, same matrices, same verification logic — any engineer on the team can trigger it by typing "upgrade Java 17 to 21" in their IDE.

**10–30 minutes instead of 2–5 days.** A manual Java upgrade takes a senior engineer days of research, testing, and review. The agent does the same work in minutes — the engineer only reviews the Impact Report and approves. Across a 20-service fleet, that's 40–100 engineering days saved per Java LTS cycle.

**Agent outperformed a senior engineer.** In real-world testing (PR #245), the agent caught a leaked AWS credential in `gradle.properties` that the manual upgrade missed. It also produced better dependency documentation with explicit matrix citations.

**Battle-tested and self-improving.** 16 universal rules extracted from real production failures across 5 iterative test runs on 3 different services. Every gap found → rule added → permanently fixed. The knowledge compounds — it only gets better with use.

**Zero code, fully extensible.** The entire system is pure Markdown. Adding a new Java version means 1 new file + 1 line change. Adding a new rule means appending to `_common.md`. The LLM is the runtime — no builds, no deployments, no dependencies.

---

## The Five Layers

### 1. Runbook
A phase-by-phase orchestrator (discovery → analysis → approval → execution → validation). The AI follows it like a senior engineer would follow a checklist.

### 2. Compatibility Matrices
One file per Java hop (`8→11`, `11→17`, `17→21`, `21→25`). Each contains library version floors, package renames, removed APIs, and deprecated flags. For multi-hop upgrades (e.g., `8→21`), it chains all intermediate matrices automatically.

### 3. Universal Rules
16 battle-tested rules extracted from real upgrade failures:

| # | Rule | What it prevents |
|---|---|---|
| 1 | BOM transitive split detection | ClassNotFoundException at runtime from misaligned sibling versions |
| 2 | JDK-internal API grep | `sun.misc.*`, `com.sun.*`, `jdk.internal.*` — illegal access failures |
| 3 | src + test coverage | Missing test source roots in greps → compile failures in CI |
| 4 | Test mock completeness scan | Unmocked `Builder.builder()` in partially-mocked tests |
| 5 | Verify, never assume | No "probably still works" — cite release notes or flag |
| 6 | Both src AND test on renames | Renamed package found in main but missed in test |
| 7 | Logger deduplication | Lombok `@Slf4j` + manual Logger import → unused import warnings |
| 8 | Multi-source-root awareness | `integrationTest`, `groovy`, `kotlin` roots not scanned |
| 9 | Multi-module awareness | Root toolchain not inherited → subproject still on old version |
| 10 | CI beyond build jobs | Reusable workflows, release pipelines, promotion-only jobs |
| 11 | BOM-managed preference | Remove explicit pins when BOM covers the artifact — full scope, not selective |
| 12 | Framework compatibility gate | Spring Boot doesn't support target Java → hard stop, don't proceed |
| 13 | Plugin compatibility scan | Every plugin checked for build-tool compat, completeness enforced |
| 14 | Deprecated build-tool APIs | `$buildDir`, `.enabled`, `classifier()` → modern equivalents |
| 15 | Container path verify | Never fabricate JRE paths — inspect image or preserve vendor naming |
| 16 | Stale artifact cleanup | Dead vars, orphan Dockerfiles, sunset repos — remove now, don't defer |

### 4. Verification at Every Step
The agent doesn't guess. It fetches POMs from Maven Central, greps actual source files, checks release notes, and runs builds. **"Verify, never assume"** is a hard rule baked into every phase.

### 5. Hard Approval Gate
The agent presents a full **Impact Report** and stops. No code is written until the engineer reviews and approves. Full human oversight, zero surprise changes.

---

## How to Use It

### GitHub Copilot (VS Code)

Type naturally in Copilot Chat:
> "Upgrade this service from Java 17 to 21"

Activated via `.github/prompts/java-upgrade.prompt.md` (mode: `agent`). Uses `#file:` references to load all knowledge files inline. Any phrase semantically equivalent to *"upgrade Java X to Y"* triggers it.

### Claude Code

Run the slash command:
> `/java-upgrade`

Activated via `plugins/java-upgrade/commands/java-upgrade.md`. Uses `${CLAUDE_PLUGIN_ROOT}/...` path expansion and supports `Task` sub-agents for parallelism.

### What Happens Next

1. Agent asks for `FROM_VERSION` and `TO_VERSION` (if not provided)
2. Runs discovery (build files, CI config, container images, source code)
3. Presents a full **Impact Report** and waits for approval
4. Executes all changes upon approval
5. Runs validation and generates `JAVA_UPGRADE_REPORT.md`

Both channels consume the identical knowledge layer. Functional equivalence is a hard maintenance requirement — if you update one entry point, update the other.

---

## What the Agent Actually Does (End-to-End)

**Discovery (READ-ONLY)** — Scans your project's build files, plugins, dependencies, CI pipelines, and container configs. Nothing is modified.

**Analysis (READ-ONLY)** — Loads the relevant hop-chain matrices, applies all 16 universal rules, detects BOM splits, flags incompatible plugins, checks framework support. Still read-only.

**Impact Report + Approval Gate** — Presents everything it plans to change, with reasons and evidence. **Waits for your explicit approval.** No code is written until you say "go."

**Execution (after approval)** — Applies all changes in one pass:

- Upgrades the build-tool wrapper (Gradle: full regeneration of scripts + jar; Maven: `mvnw` wrapper refresh)
- Sets the Java toolchain/release to the target version (Gradle toolchain block or Maven `<maven.compiler.release>` / parent POM)
- Updates every file referencing the old Java version (`gradle.properties`, ext blocks, `pom.xml` properties, YAML, etc.)
- Bumps dependencies to their required version floors
- Removes redundant version pins that BOMs already manage
- Replaces or removes incompatible plugins
- Fixes deprecated build-tool APIs (`$buildDir` → `layout.buildDirectory`, etc.)
- Migrates test infrastructure (PowerMock → Mockito 5, adds JVM args for Java 21+)
- Updates Dockerfiles / Jib configs / container base images
- Updates CI pipeline Java version references (Jenkins, GitHub Actions, etc.)
- Removes dead code (stale variables, orphan files, sunset repositories)
- Detects security issues (leaked credentials, etc.)

**Validation** — Runs the build locally if JDK is available; reports results. CI-reliant otherwise.

**Delivery** — Commits, pushes, and creates the PR.

**Audit Report** — Generates `JAVA_UPGRADE_REPORT.md` — the full audit trail of everything done and why.

---

## Architecture

**Key design decisions:**

- **No code in this repo.** Pure Markdown. The LLM is the runtime.
- **Separation of concerns:** The runbook never contains version-specific data. Version-specific behaviour lives only in matrix files. Adding Java 25→29 means one new matrix + one line in `_resolver.md` — the runbook doesn't change.
- **Hop-chaining:** Request Java 8→21? The resolver composes `[8→11, 11→17, 17→21]`, loads all three matrices, takes the union of findings with "highest floor wins" for version conflicts.
- **Dual-target delivery:** Same knowledge base, two shells. Copilot uses `#file:` references + agent mode. Claude uses `$CLAUDE_PLUGIN_ROOT` paths + Task sub-agents.
- **Build-tool abstraction:** The runbook and universal rules never branch on Gradle vs Maven. Every concrete command, file name, output dir, and test-results path is resolved through `build-tool-matrix.md`. Adding a third build tool = one new column there.

```
┌─────────────────────────────────────────────────────────┐
│                    DELIVERY LAYER                        │
│                                                          │
│   GitHub Copilot                    Claude Code          │
│   .github/prompts/                  plugins/java-upgrade/│
│   java-upgrade.prompt.md            commands/            │
│   (mode: agent, #file: refs)        java-upgrade.md      │
└───────────────────────┬─────────────────────────────────┘
                        │ both consume ↓
┌───────────────────────┴─────────────────────────────────┐
│                   KNOWLEDGE LAYER                        │
│                                                          │
│   runbook.md              ← Phase orchestrator (generic) │
│   compatibility/                                         │
│     _resolver.md          ← Hop-chain compositor         │
│     _common.md            ← 16 rules + pitfalls digest  │
│     java-8-to-11.md       ← Hop-specific matrix          │
│     java-11-to-17.md      ← Hop-specific matrix          │
│     java-17-to-21.md      ← Hop-specific matrix          │
│     java-21-to-25.md      ← Hop-specific matrix          │
│   build-tool-matrix.md    ← Gradle ⇄ Maven abstraction  │
│   toolchain-matrix.md     ← Gradle/Maven/JaCoCo/Jib floors│
│   ci-discovery.md         ← CI system detection patterns │
│   conventions.md          ← Branch/commit/PR formatting  │
│   image-convention.md     ← Container image rules        │
└─────────────────────────────────────────────────────────┘
```

---

## File-by-File Breakdown

| File | Purpose |
|---|---|
| `runbook.md` | The master orchestrator. Contains the 11-phase workflow (discovery → analysis → approval gate → execution → validation → report). Completely version-agnostic — no hardcoded Java versions, library names, or team-specific conventions. Think of it as the "how to do an upgrade" playbook that never changes when new Java versions come out. |
| `compatibility/_resolver.md` | The hop-chain algorithm. Given FROM and TO, determines which intermediate hops are needed (e.g., 8→21 requires [8→11, 11→17, 17→21]), loads all relevant matrix files, and defines the conflict resolution rule: highest floor wins. |
| `compatibility/_common.md` | The 16 universal rules that apply to every upgrade regardless of version pair, plus a consolidated known-pitfalls digest (section 17). Encodes failure patterns discovered from real production incidents. The most frequently updated file — every real-world test adds knowledge here. |
| `compatibility/java-8-to-11.md` | Hop matrix for Java 8→11. Module system impact (JPMS), removed `javax.*` packages that moved to standalone JARs, `sun.misc.Unsafe` access changes, minimum library versions (e.g., Lombok ≥1.18.4), Gradle 5+ requirement. |
| `compatibility/java-11-to-17.md` | Hop matrix for Java 11→17. Strong encapsulation of JDK internals (`--illegal-access=deny` default), SecurityManager deprecation, `javax.annotation` removal, Nashorn removal, `--add-opens` for reflection-heavy frameworks, Gradle 7.3+ floor. |
| `compatibility/java-17-to-21.md` | Hop matrix for Java 17→21. SecurityManager removal, `Thread.stop/suspend/resume` removal, Finalize deprecation for removal, Lombok ≥1.18.30, Mockito 5, ByteBuddy ≥1.14, virtual threads opportunity, Gradle 8.5+ floor. |
| `compatibility/java-21-to-25.md` | Hop matrix for Java 21→25. Primitive type patterns, value classes preview graduation, further `sun.misc` removals, Sequenced Collections API changes, Gradle/library floors for class file version 69. |
| `toolchain-matrix.md` | Lookup table keyed by TO_VERSION specifying minimum Gradle wrapper, Maven + plugin, JaCoCo, and Jib versions. Keeps version numbers out of the runbook. |
| `ci-discovery.md` | Detection patterns for every CI system (Jenkins, GitHub Actions, GitLab CI, Azure DevOps, CircleCI, Buildkite, Drone, TravisCI). Lists file paths, pipeline classification (build vs promotion vs deploy-only), and exact key/value patterns. |
| `conventions.md` | All team-configurable formatting: branch naming, commit style, PR title/labels/reviewers/draft, report filename, commit granularity. Defines defaults and the override mechanism (`.java-upgrade/overrides.md` in target repo). |
| `image-convention.md` | Rules for deriving and validating container base images. Corporate ECR registries, vendor/version segment patterns, auto-derivation from FROM→TO substitution, when to prompt user vs auto-resolve. |
| `SKILL.md` | Claude Code plugin manifest — describes capabilities, activation triggers, and file loading. Not used by Copilot (Copilot uses `java-upgrade.prompt.md` instead). Both point to the same knowledge layer. |

---

## How the Multi-Hop Chain Works

For a `Java 8 → 21` upgrade, `_resolver.md` decomposes the request into:

```
8 → 11  (java-8-to-11.md)
     ↓
11 → 17 (java-11-to-17.md)
     ↓
17 → 21 (java-17-to-21.md)
```

Rules from all three matrices are applied. Where multiple matrices set a floor for the same library, **the highest floor wins**.

---


## Capabilities

| Area | What the Agent Does |
|---|---|
| **Java version** | Any-to-any: 8→11, 11→17, 17→21, 21→25, or multi-hop (8→21) via hop-chaining |
| **Build tool** | Auto-detected Gradle **or** Maven; full major upgrade — wrapper regen, deprecated API/plugin replacements, DSL / POM migrations |
| **Plugins** | Every plugin verified for compatibility; unmaintained ones replaced with modern alternatives |
| **Dependencies** | Matrix-driven version floors + BOM split detection via POM fetch + redundant pin removal |
| **Containers** | Dockerfiles, Jib configs, JVM flag paths, base images — verifies, never fabricates |
| **CI/CD** | Jenkins, GitHub Actions, GitLab CI, Azure DevOps, CircleCI, Buildkite — updates build/test jobs only |
| **Source code** | Package renames, mock framework upgrades — only what Phase 2 analysis flags |
| **Multi-module** | Monorepos with shared build scripts, per-module overrides, subproject inheritance, Maven reactor + parent-POM-first resolution |
| **Dead code** | Unused vars, orphan files, sunset repos — cleaned in the same PR, not deferred |
| **Validation** | Local build if JDK available; CI-reliant otherwise; test result parsing |
| **Audit trail** | Generates `JAVA_UPGRADE_REPORT.md` with every change, reason, evidence URL |
| **Approval** | Hard gate — full Impact Report presented before any write operation |
| **Configurable** | Branch names, commit style, PR format, report location — overridable per repo via `.java-upgrade/overrides.md` |
| **Extensible** | New Java hop = 1 file + 1 line. New CI system = 1 file edit. New rule = append to `_common.md` |

---

## Why This Is Better

### vs. Manual Upgrades

| Dimension | Manual | Agent |
|---|---|---|
| Time per service | 2–5 days | 10–30 minutes (review + approve) |
| Knowledge required | Senior engineer with migration experience | Any engineer on the team |
| Consistency | Varies by person, mood, deadline pressure | Same 16 rules applied identically every time |
| Missed items per PR | Typically 3–8 (from our real testing) | Rules enforce completeness — misses caught by checklist |
| Knowledge retention | In one person's head | Encoded in version-controlled Markdown |
| Fleet scalability | Linear (N services × days) | Near-constant (knowledge built once, applied N times) |

### vs. Generic AI Prompting ("ChatGPT, upgrade my Java")

| Dimension | Generic prompt | This Agent |
|---|---|---|
| Determinism | Varies per run, hallucinations common | Same runbook, same rules, reproducible |
| Failure patterns | Doesn't know your org's pitfalls | 16 rules from real production failures |
| BOM split detection | Never checks | Mandatory — fetches POMs, walks transitive chains |
| Container paths | Fabricates (we proved this in testing) | Rule §15 — verify or preserve vendor naming, never invent |
| Completeness | Misses plugins, leaves dead code, skips CI | Checklists enforce every area is covered |
| Improvement over time | Doesn't learn from failures | Each test → gap identified → rule added → permanent fix |

---

## Efficiency Math

- **Senior engineer:** 2–5 days per service × cost/day
- **Agent:** 10–30 minutes of engineer time (review Impact Report + approve)
- **For 20 services per Java LTS cycle:** 40–100 engineering days saved
- **Knowledge investment:** ~3 days to build the layer (already done)
- **ROI break-even:** First service upgraded

**Compound improvement model:** 5 iterations completed. Each closed 3–5 failure modes. The knowledge compounds — once a rule exists, it applies to every future run across every service in the organization.

---

## What It Explicitly Does NOT Do

- **Framework major upgrades** (Spring Boot 2→3, javax→jakarta) — hard stops with a message
- **Business logic changes** — zero by design
- **Source modernization** (records, pattern matching, virtual threads) — reports only, never applies
- **Proprietary plugin internals** — flags for team review, doesn't guess

---

## Extending the System

### Adding a new Java hop (e.g., 25 → 29)

1. Create `compatibility/java-25-to-29.md` following the existing matrix format
2. Update `_resolver.md` — add `25` to `HOP_BOUNDARIES` and add the new hop row to the hop table
3. Update `toolchain-matrix.md` with Gradle/Maven/JaCoCo/Jib floors for Java 29
4. No changes needed to `runbook.md`, `SKILL.md`, the slash command, or the Copilot prompt

### Adding a new universal rule

Add a new numbered section to `compatibility/_common.md`. The runbook's Phase 2 reference line will automatically include it on the next run.


