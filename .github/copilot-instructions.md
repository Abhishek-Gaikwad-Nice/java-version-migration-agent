# Repository instructions for GitHub Copilot

This repository (`java-version-migration-agent`) is an internal tool that automates Java version upgrades on Gradle- and Maven-based services. The build tool is auto-detected and every build-tool-specific command/file shape is delegated to a single `build-tool-matrix.md` abstraction. It is dual-target: it works as both a **Claude Code plugin** (under [plugins/java-upgrade/](../plugins/java-upgrade/)) and a **GitHub Copilot Chat prompt** (this `.github/` folder).

When working in this repository, follow these guidelines:

## Project shape

- The **knowledge layer** lives under [plugins/java-upgrade/skills/java-upgrade/](../plugins/java-upgrade/skills/java-upgrade/). All Markdown files there are the single source of truth and must remain consumable by both Claude Code and GitHub Copilot.
- The **runbook** ([runbook.md](../plugins/java-upgrade/skills/java-upgrade/runbook.md)) is the phase-by-phase orchestrator and contains no version-specific data.
- **Compatibility matrices** ([compatibility/](../plugins/java-upgrade/skills/java-upgrade/compatibility/)) — one file per major Java hop (8→11, 11→17, 17→21, 21→25). The `_resolver.md` algorithm composes hop chains for arbitrary FROM→TO requests.
- The **Copilot prompt** is [.github/prompts/java-upgrade.prompt.md](prompts/java-upgrade.prompt.md). The **Claude slash command** is [plugins/java-upgrade/commands/java-upgrade.md](../plugins/java-upgrade/commands/java-upgrade.md). Both invoke the same runbook and matrices — keep them in sync when changing workflow.

## When the user asks to upgrade a Java version

If a user opens Copilot Chat and writes any of the following (or anything semantically equivalent):

- "Upgrade this service from Java 17 to 21"
- "Migrate the repo to JDK 11" (or 17 / 21 / 25)
- "Bump Java in this project"
- "Move this codebase to a newer Java version"
- "Run a Java upgrade from 8 to 21"
- "Help me migrate to Java 25"

…activate the `/java-upgrade` workflow defined in [.github/prompts/java-upgrade.prompt.md](prompts/java-upgrade.prompt.md). Load the runbook, the relevant hop-chain matrices, the build-tool matrix, the toolchain matrix, the CI-discovery patterns, the conventions file, and the image-convention file before doing anything else. Always run the hard approval gate after Phase 2.

## When editing the knowledge files themselves

- Do **not** add version-specific data to [runbook.md](../plugins/java-upgrade/skills/java-upgrade/runbook.md). Version-specific behaviour belongs in the corresponding `compatibility/java-N-to-M.md` file.
- Do **not** scatter build-tool-specific commands, file names, output dirs, or test-results paths (Gradle vs Maven) through the runbook or `_common.md`. Those stay build-tool-neutral and defer to [build-tool-matrix.md](../plugins/java-upgrade/skills/java-upgrade/build-tool-matrix.md). Adding a third build tool = add one column there, not edits across the runbook.
- Do **not** hardcode CI system, container image, branch naming, commit style, or PR title formats outside of [conventions.md](../plugins/java-upgrade/skills/java-upgrade/conventions.md), [ci-discovery.md](../plugins/java-upgrade/skills/java-upgrade/ci-discovery.md), and [image-convention.md](../plugins/java-upgrade/skills/java-upgrade/image-convention.md). These files are the configurable layer.
- When adding a new Java hop matrix (e.g., 25→29 in the future), update [_resolver.md](../plugins/java-upgrade/skills/java-upgrade/compatibility/_resolver.md) (`HOP_BOUNDARIES` + hop table) and [toolchain-matrix.md](../plugins/java-upgrade/skills/java-upgrade/toolchain-matrix.md). The runbook, slash command, prompt file, and SKILL.md should require no changes.
- Keep both the Claude slash command ([java-upgrade.md](../plugins/java-upgrade/commands/java-upgrade.md)) and the Copilot prompt ([java-upgrade.prompt.md](prompts/java-upgrade.prompt.md)) functionally equivalent. They differ only in invocation syntax (`${CLAUDE_PLUGIN_ROOT}/...` vs `#file:plugins/java-upgrade/skills/java-upgrade/...`) and available tools (Claude has `Task` sub-agents; Copilot runs everything inline).

## Style

- Markdown only. No source code files in this repo (it is pure orchestration and knowledge content).
- Match the existing tone: imperative, evidence-driven, "verify, don't assume".
- Use the same table / bullet conventions already present in the runbook and matrices.
