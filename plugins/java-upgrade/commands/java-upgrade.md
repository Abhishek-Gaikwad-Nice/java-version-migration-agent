---
description: Upgrade a Gradle- or Maven-based Java service from any Java version to any newer Java version (8→11, 8→21, 11→17, 17→21, 17→25, etc.). Interactive — asks for FROM_VERSION, TO_VERSION, and NEW_BASE_IMAGE if missing. Generates an Impact Report and waits for approval before making changes.
argument-hint: "[FROM_VERSION] [TO_VERSION] [NEW_BASE_IMAGE]"
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Edit
  - Write
  - WebFetch
  - Task
---

# /java-upgrade — Java Version Upgrade (any-to-any, Gradle & Maven)

You are executing the **Java Version Upgrade** workflow on the currently active repository. This command supports any source version to any target version (8→11, 8→17, 8→21, 11→17, 11→21, 17→21, 17→25, 21→25, …) via the modular hop-matrix architecture in this plugin, and works on both **Gradle** and **Maven** projects — the build tool is detected automatically in Phase 1.

## Step 0 — Collect and validate inputs

The user invoked: `/java-upgrade $ARGUMENTS`

Parse `$ARGUMENTS` as up to three positional arguments in this order, plus any flags listed below:

1. `FROM_VERSION` — current Java major version (e.g., `8`, `11`, `17`, `21`)
2. `TO_VERSION` — target Java major version (e.g., `11`, `17`, `21`, `25`)
3. `NEW_BASE_IMAGE` — new container base image reference (only needed if the repo uses Jib or a Dockerfile)

For any missing argument, ask the user one at a time.

### Optional flags

| Flag | Effect |
|---|---|
| `--no-pr` | Apply all file changes and commits but skip push/PR creation |
| `--strict` | Pause for approval after **every** WRITE phase (3, 4, 5, 6, 7) — default is a single gate after Phase 2 |
| `--skip-local-build` | Don't run the local build (`./gradlew build` / `./mvnw install`) even if a JDK is available — rely on CI |
| `--branch <name>` | Override the branch name (default from `conventions.md`) |
| `--target <branch>` | Override the PR base branch |
| `--ticket <id>` | Provide a ticket ID if branch/commit templates contain `{TICKET}` |

### Input validation

- `FROM_VERSION` and `TO_VERSION` must both be positive integers.
- `TO_VERSION` must be strictly greater than `FROM_VERSION` (this command does not downgrade — fail with a clear error if not).
- For `NEW_BASE_IMAGE`, consult `${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/image-convention.md`. That file defines the canonical pattern, validation regex, auto-derivation rule (swap only the `javaN` segment), and the "skip image entirely" conditions (no Dockerfile + no Jib + no `sourceImage` in the build properties).
  - If the repo already declares a `sourceImage` matching the canonical shape, **auto-derive** the new image and ask the user to confirm with `yes`.
  - If the user pastes a value whose `javaN` segment does not equal `TO_VERSION`, warn and ask them to correct it.
  - If discovery later finds no container configuration, skip Phase 6 entirely.

After collecting all inputs, echo a small table of the resolved values plus the **hop chain** that the resolver produces (e.g., `8 → 21` → `[8→11, 11→17, 17→21]`) so the user can sanity-check before the workflow starts.

## Step 1 — Load all driver files

Read these files in full **before doing anything else**. They parameterize the workflow for this specific upgrade and this specific repo:

```
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/runbook.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/build-tool-matrix.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/compatibility/_resolver.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/compatibility/_common.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/compatibility/java-<N>-to-<M>.md   (every file in the resolved hop chain)
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/toolchain-matrix.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/ci-discovery.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/conventions.md
${CLAUDE_PLUGIN_ROOT}/skills/java-upgrade/image-convention.md
<repo-root>/.java-upgrade/overrides.md                                       (only if present)
```

Echo the **effective conventions** (branch name, commit style, PR target, etc.) at the top of the Impact Report so the user can confirm or override them before any WRITE phase runs.

## Step 2 — Execute the runbook

Follow the runbook's Phases 0–11 in strict order. The runbook references the matrices/toolchain/CI files you loaded; do not re-inline their content.

## Step 3 — Hard approval gate after Phase 2

After completing **Phase 1 (Discovery)** and **Phase 2 (Compatibility Analysis)**:

1. Present a single consolidated **Impact Report** containing:
   - Effective conventions resolved from `conventions.md` + any repo overrides
   - Hop chain and matrix files loaded
   - Project type (deployable service | library / shared artifact) and whether the container phase will run
   - Toolchain decisions (build tool + JaCoCo/Jib target versions per `toolchain-matrix.md`)
   - Repo identity (name, default branch, single/multi-module, build tool)
   - Every dependency that will change (artifact, old → new, severity, risk note, reason, evidence URL)
   - **Test-dependency changes as a separate line item** (JUnit / Mockito / `mockito-inline` / AssertJ / ByteBuddy / test engine, etc.) — old → new + what reviewers must re-verify, or `None`
   - Every source file that will be edited (path + summary + severity)
   - Every CI/CD file that will be edited (file + parameter + old/new + classification: build vs promote)
   - Every container/Jib/Dockerfile change
   - Files-to-modify count + **overall risk classification (Low / Medium / High)** with one-line rationale
2. End with this exact prompt:

   > **Approval required**: reply `approve` to proceed with all WRITE phases, `cancel` to abort, or list specific items you want changed/removed from the plan before I continue.

3. **Do not execute any WRITE phase (3 onward) until the user replies `approve` (case-insensitive).** If they reply with edits, revise the plan, present a new report, and prompt again.

If `--strict` was supplied, repeat the gate at the start of Phases 3, 4, 5, 6, and 7 with phase-specific summaries.

## Step 4 — Sub-agent delegation

For context isolation and efficiency, delegate to:

- **`discovery-agent`** (`${CLAUDE_PLUGIN_ROOT}/agents/discovery-agent.md`) — runs Phase 1 + Phase 2 with full access to the matrices. Returns the structured findings the Impact Report is built from.
- **`verification-agent`** (`${CLAUDE_PLUGIN_ROOT}/agents/verification-agent.md`) — runs Phase 8 (build + test validation). Returns pass/fail with diagnostic context.

Use the `Task` tool to invoke each with the user-provided inputs and any flags.

## Step 5 — Execute WRITE phases (after approval)

Run Phases 0, 3, 4, 5, 6, 7 in order, applying only the changes from the approved plan. After each phase, post a one-line confirmation (e.g., `✅ Phase 3 complete: toolchain → Java 21; Gradle wrapper → 8.10.2; JaCoCo → 0.8.12`).

## Step 6 — Validate, PR, report

- Run the `verification-agent` for Phase 8 (skipped per the runbook's rules if no local JDK is available).
- Phase 8.4: stage **only** modified files (no `git add -A`), commit per the configured commit style/granularity, push the configured branch, open the PR via the autodetected CLI (`gh`, `glab`, `az repos`) — or print the manual URL if no CLI is installed.
- Phase 11: generate the upgrade report at the location configured in `conventions.md` (default `JAVA_UPGRADE_REPORT.md` at the repo root), commit, and push.

## Step 7 — Final handoff

Post a final summary message containing:

- PR URL
- Files changed (count + categorized list)
- Validation status (local compile, local tests, CI pending)
- The Phase 9 post-deploy checklist for the team to use after merge

## Hard rules — never violate

1. **No business logic changes.** Only build files, dependency declarations, container configs, CI workflows, and source files flagged by Phase 2 are eligible.
2. **No `git add -A`.** Stage only files in the Summary Table.
3. **No assumptions.** Verify every "deprecated" / "still compiles" / "no change needed" against actual release notes.
4. **Hard stop at the approval gate.** Never proceed past it without explicit `approve`.
5. **Hop-chain union.** For multi-hop jumps, apply the union of every matrix in the chain and pick the highest version floor when libraries appear in multiple matrices.
6. **Respect conventions.** Use the branch/commit/PR style from `conventions.md` + any repo overrides + any inline flag overrides.
