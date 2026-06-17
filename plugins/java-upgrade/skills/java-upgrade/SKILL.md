---
name: java-upgrade
description: Use this skill when the user asks to upgrade, migrate, or bump the Java version of a Gradle- or Maven-based project — including phrases like "upgrade Java 8 to 11", "migrate to JDK 17", "Java 17 to 21", "move this service to a newer Java", "bump the Java version", "upgrade JDK in this repo", "Java version migration", or any phrasing that implies changing the Java toolchain version of a Gradle or Maven service. Supports any version pair (Java 8→11, 8→17, 8→21, 11→17, 11→21, 17→21, 17→25, 21→25, etc.). Also triggers when the user mentions changing the base container image to a newer Java version. Do NOT use for non-Java projects or for Java upgrades that have already been completed.
license: Internal
---

# Java Version Upgrade Skill — Any-to-Any (Gradle & Maven)

This skill encapsulates a standardized, discovery-driven Java version upgrade workflow for any Gradle- or Maven-based Java service. It supports **any source version to any target version** (8→11, 8→21, 11→17, 17→21, 17→25, 21→25, …) via a modular compatibility-matrix architecture, and is **build-tool-agnostic** — every concrete command and file path is resolved through `build-tool-matrix.md`. Owned by Platform Engineering; the mandatory path for Java version upgrades across company repositories.

## When you (Claude) should activate this skill

Activate when the user expresses intent to upgrade the Java version of a Gradle- or Maven-based service. Typical triggers:

- "Upgrade this service from Java 17 to 21"
- "Migrate the repo to JDK 11" (or 17 / 21 / 25)
- "I need to bump Java in this project"
- "Move this codebase to a newer Java version"
- "Run a Java upgrade from 8 to 21"
- "Help me migrate to Java 25"

When activated, follow the runbook strictly. Do not improvise alternative orderings or skip phases.

## Required inputs

| Parameter | Example | Notes |
|---|---|---|
| `FROM_VERSION` | `17` | Current Java major version. Verify it matches what the build files declare (`build.gradle` or `pom.xml`). |
| `TO_VERSION` | `21` | Target Java major version. Must be greater than `FROM_VERSION` (no downgrades). |
| `NEW_BASE_IMAGE` | (per repo) | New container base image. Only required if Phase 1 finds Jib, a Dockerfile, or a `sourceImage` property. |

If the user did not supply all three, ask for them one at a time.

For `NEW_BASE_IMAGE`, the canonical pattern, validation rules, and auto-derivation logic live in:

```
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/image-convention.md
```

If the repo already declares a `sourceImage` matching the canonical `.../java/javaN:...` shape, **propose the auto-derived new image** for the user to confirm rather than asking blind. If no container configuration exists, skip the image input entirely and note it in the Impact Report.

## Files you must load at the start of every run

This skill's behaviour is data-driven. **Read these files before doing anything else** so the workflow is correctly parameterized for the user's specific FROM/TO pair and the repo's specific conventions:

| File | Purpose |
|---|---|
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/runbook.md` | The phase-by-phase orchestrator (Phases 0–11) |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/build-tool-matrix.md` | Maps every neutral command/file/path to its concrete Gradle **and** Maven form — load before any build-tool-specific step |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/compatibility/_resolver.md` | Determines which hop matrices to load for this FROM→TO |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/compatibility/_common.md` | Universal patterns (BOM splits, mock completeness, src+test grep) |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/compatibility/java-N-to-M.md` | One file per hop in the resolved chain — load every file the resolver returns |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/toolchain-matrix.md` | Gradle / Maven / JaCoCo / Jib minimum versions keyed by `TO_VERSION` |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/ci-discovery.md` | File paths and patterns for every supported CI system |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/conventions.md` | Branch / commit / PR / report conventions and overrides |
| `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/image-convention.md` | Container image canonical pattern |
| `<repo-root>/.java-upgrade/overrides.md` *(optional)* | Per-repo overrides for conventions; if present, applies on top of `conventions.md` |

### Worked example: hop chain resolution

Given user inputs `FROM_VERSION=8`, `TO_VERSION=21`:

1. Open `_resolver.md` and apply the algorithm → chain = `[java-8-to-11.md, java-11-to-17.md, java-17-to-21.md]`.
2. Load all three matrix files plus `_common.md` and `build-tool-matrix.md`.
3. Look up `TO_VERSION=21` in `toolchain-matrix.md` → Gradle 8.10.2 / Maven 3.9.6 (recommended), JaCoCo 0.8.11, Jib 3.4.3.
4. Apply the **union** of every matrix's findings during Phase 2.

For `FROM=17, TO=21` only `java-17-to-21.md` loads. For `FROM=17, TO=25` two files load: `java-17-to-21.md` and `java-21-to-25.md`.

## Approval gate (non-negotiable)

After Phases 1 and 2, present a single consolidated **Impact Report** and stop. End with the exact prompt:

> **Approval required**: reply `approve` to proceed with all WRITE phases, `cancel` to abort, or list specific items you want changed/removed from the plan before I continue.

No WRITE phase executes before the user replies `approve` (case-insensitive). If they reply with edits, revise the plan and prompt again.

## Sub-agents

For context efficiency, delegate to these specialized sub-agents (defined under `${CLAUDE_PLUGIN_ROOT}/agents/`):

- **`discovery-agent`** — performs Phase 1 + Phase 2, consults all loaded matrices, returns structured findings.
- **`verification-agent`** — performs Phase 8 (build + test verification), returns pass/fail with diagnostic context.

Use the `Task` tool to invoke them.

## Non-negotiable rules

1. **Discovery-first.** Read actual project files. Do not assume what libraries, plugins, conventions, or CI systems are present.
2. **Hop-chain composition.** For multi-hop jumps (e.g., 8→21), apply the **union** of every matrix file in the chain. When the same library appears in multiple matrices, pick the **highest** version floor.
3. **Verify, never assume.** Every "deprecated", "still compiles", or "no change needed" conclusion must cite specific release-notes evidence. The runbook's "Verify, never assume" section is mandatory.
4. **Hard stop at the approval gate.** No WRITE phases run before `approve`.
5. **Both src AND test trees.** Every source-pattern grep runs against `src/main/java` **and** every test source root.
6. **No `git add -A`.** Stage only the files listed in the Summary Table.
7. **No business logic changes.** Only build configs, dependencies, container configs, CI workflows, and source files flagged by Phase 2 are eligible.
8. **Conventions are configurable.** Respect `conventions.md` defaults, overlay any `.java-upgrade/overrides.md` in the target repo, and accept inline flag overrides from the slash command.
9. **Build tool is auto-detected.** Detect Gradle (`build.gradle`/`.kts` + `gradlew`) or Maven (`pom.xml` + `mvnw`) per `build-tool-matrix.md` §1, then resolve every concrete command, file shape, and test-results path from that file. Never hardcode Gradle-only or Maven-only commands in this skill.

## Relationship to the `/java-upgrade` slash command

The slash command `/java-upgrade [FROM] [TO] [IMAGE]` is the explicit, scriptable entry point. This skill is the auto-loading natural-language entry point. **Both invoke the same runbook + the same matrices + the same approval gate.** Behaviour is identical.
