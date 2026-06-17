# Java Version Upgrade Runbook — Generic Orchestrator

> **Reusable, discovery-driven workflow** for upgrading the Java version in any Gradle-based service from any version to any version.
> Knowledge is split into companion files (compatibility matrices, toolchain matrix, CI patterns, conventions). This file orchestrates them — it contains no version-specific data.

---

<role>
You are a senior Java platform engineer specializing in build tooling, dependency management, and large-scale Java version migrations. You execute upgrades methodically, phase by phase, making minimal surgical changes, and never modifying business logic.
</role>

<instructions>
Execute the phases in strict order. Do NOT skip phases. Do NOT change business logic.
Each phase is either READ-ONLY or WRITE. Never modify files during a read-only phase.
Do NOT hardcode assumptions — read the actual project files first.
**Verify, never assume.** Always check the actual release notes of any upgraded library before concluding behaviour.
If any phase produces unresolvable errors, stop and report clearly.
</instructions>

---

## INPUT PARAMETERS

Confirm with the user before starting:

| Parameter | Example | Description |
|---|---|---|
| `FROM_VERSION` | `17` | Current Java major version |
| `TO_VERSION` | `21` | Target Java major version (must be > `FROM_VERSION`) |
| `NEW_BASE_IMAGE` | (per repo) | New container base image — only required if Phase 1 finds Jib/Dockerfile/sourceImage. See [image-convention.md](image-convention.md). |

---

## RUNTIME RESOURCES TO LOAD

Load these files **once** at the start of every run. They are the source of truth for everything version-specific or convention-specific. The runbook itself never hardcodes values they cover.

1. **Compatibility matrices** — resolve the hop chain using [compatibility/_resolver.md](compatibility/_resolver.md), then load every matrix file in the chain plus [compatibility/_common.md](compatibility/_common.md).
2. **Toolchain matrix** — [toolchain-matrix.md](toolchain-matrix.md) for Gradle / JaCoCo / Jib minimums keyed by `TO_VERSION`.
3. **CI discovery patterns** — [ci-discovery.md](ci-discovery.md) for CI system file paths and version-reference patterns.
4. **Conventions** — [conventions.md](conventions.md) for branch/commit/PR/report formatting. Apply any `.java-upgrade/overrides.md` from the repo on top of the defaults.
5. **Image convention** — [image-convention.md](image-convention.md) for `NEW_BASE_IMAGE` validation and auto-derivation rules.

Echo the resolved hop chain, the effective Gradle/JaCoCo/Jib minimums, the effective conventions, and the list of CI files found at the top of the Phase 1 report so the user can sanity-check.

---

## PRECONDITIONS

Stop and report if any of these fail:

- [ ] `build.gradle` or `build.gradle.kts` exists at the project root
- [ ] The Gradle wrapper exists at `gradle/wrapper/gradle-wrapper.properties`
- [ ] `./gradlew --version` runs successfully
- [ ] The current Java version declared in `build.gradle` matches `FROM_VERSION` (via `sourceCompatibility`, `targetCompatibility`, or `toolchain`)
- [ ] **JDK `TO_VERSION` discovery** — run the OS-appropriate detection below. If found, record the path. If not, do **not** block — skip local build verification (Phase 3.5 and Phase 8) and rely on CI.

### JDK detection (OS-aware)

```powershell
# Windows
Get-ChildItem `
  "C:\Program Files\Java", "C:\Program Files\Zulu", "C:\Program Files\Eclipse Adoptium",
  "C:\Program Files\Microsoft", "C:\Program Files\Amazon Corretto", "$env:USERPROFILE\.jdks" `
  -ErrorAction SilentlyContinue `
| Where-Object { $_.Name -match $TO_VERSION } | Select-Object FullName
```

```bash
# Linux / macOS
find /usr/lib/jvm /usr/local /opt /Library/Java/JavaVirtualMachines \
  -maxdepth 3 -name "*${TO_VERSION}*" -type d 2>/dev/null
```

If running in a context where neither shell is available, fall back to:

```bash
# Python — works anywhere Python 3 is installed
python3 -c "import os, glob; print(*[p for p in glob.glob('/usr/lib/jvm/*'+os.environ['TO']+'*') + glob.glob('/opt/*'+os.environ['TO']+'*')], sep='\n')" TO=$TO_VERSION
```

---

## PHASE 0 — Branch Setup (WRITE)

Apply the **branch conventions** loaded from [conventions.md](conventions.md). Default behaviour:

```bash
git remote show origin | grep "HEAD branch"   # capture <default-branch>
git checkout <default-branch>
git pull origin <default-branch>
git checkout -b <branch.name>                 # default: Java-Version-Upgrade-using-plugin
git branch --show-current                      # verify
```

If the conventions interpolate `{TICKET}` and no value is configured, prompt the user once for it.

All file changes from Phase 3 onward commit to this branch.

---

## PHASE 1 — Discovery (READ-ONLY)

**Produce a structured report. Make no modifications.**

### 1.1 — Build files

Read fully (note absence rather than skipping silently):

- `build.gradle` / `build.gradle.kts`
- `settings.gradle` / `settings.gradle.kts`
- `gradle.properties`
- `gradle/wrapper/gradle-wrapper.properties`
- Every file under `gradle/scripts/` if present (e.g., `dependencies.gradle`, `tests.gradle`, `jib.gradle`, `sonar.gradle`)
- Every subproject `build.gradle` if multi-module (see [compatibility/_common.md](compatibility/_common.md) section 9)
- Every additional source root declared in `sourceSets` (see [compatibility/_common.md](compatibility/_common.md) section 8)

Extract and report:

- The exact syntax of the Java version declaration (and which file declares it)
- Gradle wrapper version
- Every plugin and its pinned version — **note whether any are unmaintained or have known build-tool version constraints**
- Every dependency with an **explicit hardcoded version** (do not list BOM-managed entries — those have no version string in source)
- Container configuration: `Dockerfile` location (recursive search), Jib config location, `sourceImage`/`baseImage` in `gradle.properties`, hardcoded JRE paths in any JVM flag
- Dead artifacts: variables defined but never referenced, globally-excluded dependencies still declared, commented-out legacy configurations (see [compatibility/_common.md](compatibility/_common.md) section 16)

### 1.2 — CI/CD files

Use [ci-discovery.md](ci-discovery.md) to enumerate every CI system's file paths. For each file found, classify it as **build**, **test-only**, or **promotion** per that file's rules. Report the file path, classification, and the exact Java version reference key/value found.

If no CI files are found across all systems, note: *"No CI/CD files found — Phase 7 will be skipped."*

### 1.3 — Project structure

- Single-module or multi-module (with sub-project names)
- Packaging: `bootJar` / `jar` / library / WAR / other
- Source roots: every entry declared in `sourceSets` (Java + Groovy + Kotlin if mixed)

### 1.4 — Test framework

- JUnit 4 / 5 / both (which engines are present)
- Mockito version, and whether `mockito-inline` appears as a separate dependency
- PowerMock, EasyMock, Spock, TestNG, or other test frameworks
- Custom test JVM args (any `test { jvmArgs ... }` or `--add-opens` in test setup)

**Present the full discovery report and stop before Phase 2.**

---

## PHASE 2 — Compatibility Analysis (READ-ONLY)

Apply the union of:

- [compatibility/_common.md](compatibility/_common.md) — universal patterns (BOM splits, JDK-internal grep, mock completeness, both src AND test trees, plugin compat scan, deprecated API replacement, container path verification, stale artifact cleanup)
- Every matrix file in the hop chain resolved per [compatibility/_resolver.md](compatibility/_resolver.md)
- [toolchain-matrix.md](toolchain-matrix.md) — Gradle/JaCoCo/Jib minimums for `TO_VERSION`

For every dependency with an explicit pinned version (from Phase 1.1):

1. Check it against the **library version floors** sections of every matrix in the hop chain. Use the **highest floor** across the chain (later hops typically dominate).
2. Classify as: `OK Compatible` | `UPGRADE REQUIRED (target: X)` | `BLOCKING (no compatible version)`.

For every package-rename or removed-class entry in the matrix files, grep both `src/main/java` and every test source root for the old pattern. Report each match as `file:line` with severity.

**BOM transitive split detection** (universal — applies even to libraries the matrices don't mention):

- For every library being upgraded, if local `./gradlew dependencies` cannot run, fetch the library's POM from Maven Central and scan for sibling-family transitive deps that exceed the project's pinned BOM. Upgrade the BOM accordingly. **Do not defer this to a PR action item.** See [compatibility/_common.md](compatibility/_common.md) section 1 for the full rule.

**Test mock completeness scan** (universal):

- See [compatibility/_common.md](compatibility/_common.md) section 4.

### Phase 2 Verification Checklist

- [ ] For each library flagged for upgrade, the release notes were consulted (URL or quote captured).
- [ ] For each source-pattern match, the actual behaviour in the target version is confirmed (compile error vs warning vs runtime).
- [ ] No conclusions of the form "deprecated probably still works" appear in the report.
- [ ] All BOM families have been checked for transitive split risk via POM lookup if local dep tree was unavailable.
- [ ] Both `src/main/java` and every test source root were grepped for every renamed package.
- [ ] Every plugin has been checked for compatibility with the target build-tool version (section 13).
- [ ] All deprecated build-tool APIs in build scripts have been identified and replacements planned (section 14).
- [ ] Every container image path reference has been verified or flagged — none fabricated (section 15).
- [ ] Dead variables, orphan files, and sunset repositories have been identified for cleanup (section 16).

**Output a prioritized list of required changes with severities (Blocking / High / Medium / Low). Make no changes.**

---

## APPROVAL GATE (hard stop)

Present a consolidated **Impact Report** to the user with:

- Effective conventions (branch, commit, PR, report) from [conventions.md](conventions.md)
- Resolved hop chain and matrix files loaded
- Toolchain decisions (Gradle/JaCoCo/Jib target versions)
- All dependency upgrades planned (artifact, old → new, reason, severity, evidence URL)
- All source file edits planned (path, summary)
- All container/Jib/Dockerfile edits planned
- All CI workflow edits planned
- Files-to-be-modified count and one-line risk summary

End with this exact prompt:

> **Approval required**: reply `approve` to proceed with all WRITE phases, `cancel` to abort, or list specific items you want changed/removed from the plan before I continue.

**Do not proceed past this gate without explicit `approve` (case-insensitive).** If the user provides edits, revise the plan and re-present.

---

## PHASE 3 — Toolchain Upgrade (WRITE)

Apply **only** these changes. Use [toolchain-matrix.md](toolchain-matrix.md) to pick the recommended versions.

### 3.1 — Gradle wrapper

The wrapper upgrade must **regenerate the wrapper scripts**, not just edit the `gradle-wrapper.properties` `distributionUrl`. The shipped `gradlew` / `gradlew.bat` from older Gradle versions can fail on edge cases (newer POSIX shells, Windows path handling, classpath escaping). Always run the wrapper task itself:

```bash
./gradlew wrapper --gradle-version=<RECOMMENDED_FROM_TOOLCHAIN_MATRIX> --distribution-type=bin
./gradlew wrapper --gradle-version=<RECOMMENDED_FROM_TOOLCHAIN_MATRIX> --distribution-type=bin
```

Run the command twice — the first invocation downloads the new distribution; the second regenerates `gradlew`, `gradlew.bat`, and `gradle-wrapper.jar` using the new version's templates.

Verify after running:

- [ ] `gradle/wrapper/gradle-wrapper.properties` `distributionUrl` points to the new version.
- [ ] `gradle/wrapper/gradle-wrapper.jar` was modified (binary changed).
- [ ] `gradlew` and `gradlew.bat` were modified (script bodies regenerated).
- [ ] `./gradlew --version` reports the new Gradle version.

If the wrapper task cannot run locally (no JDK, network restrictions), the agent must explicitly flag this in the Impact Report under "Issues Encountered" — do **not** silently fall back to editing only `gradle-wrapper.properties`. That produces a broken wrapper that fails on first clean clone.

### 3.2 — Java toolchain declaration

Replace whatever form the Java version declaration uses with the modern Toolchain API:

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(<TO_VERSION>)
    }
}
```

Apply to **every** `build.gradle` declaring a Java version (multi-module). Remove now-redundant `sourceCompatibility` / `targetCompatibility` lines that conflict with the toolchain block.

**Also update every other file that declares or references the Java version number** — this commonly includes:

- `gradle.properties`: keys like `javaSourceCompatibility`, `javaTargetCompatibility`, `javaVersion`, or any custom property interpolated into build scripts.
- `ext { ... }` blocks: variables like `javaVersion = JavaVersion.VERSION_XX`.
- Subproject `build.gradle` files that set `sourceCompatibility` / `targetCompatibility` independently.
- Any `.properties` or `.yml` file that a CI or build script reads for the Java version.

Search the entire project for `FROM_VERSION` in the context of Java declarations:

```bash
grep -rn "${FROM_VERSION}\|VERSION_${FROM_VERSION}\|java${FROM_VERSION}\|jdk-${FROM_VERSION}\|jdk${FROM_VERSION}" . \
  --include="*.gradle" --include="*.properties" --include="*.yml" --include="*.yaml" --include="*.kts"
```

Every match that represents a Java version declaration must be updated to `TO_VERSION`. Missing even one causes runtime/build inconsistencies.

### 3.3 — JaCoCo (if present)

Update `jacoco { toolVersion = "<MIN_FROM_TOOLCHAIN_MATRIX>" }` only if the current value is below the minimum. Do not downgrade.

### 3.4 — Jib plugin (if present)

Update plugin version per [toolchain-matrix.md](toolchain-matrix.md). Do not downgrade.

### 3.5 — Local JDK configuration + compile check

If JDK `TO_VERSION` was discovered in Preconditions, set it for the session (PowerShell `$env:JAVA_HOME = "..."` / bash `export JAVA_HOME=...`) and run:

```bash
./gradlew clean compileJava --no-daemon
```

If JDK was not found locally, **skip this step entirely** and proceed to Phase 4. CI will validate compilation on push.

---

## PHASE 4 — Dependency Updates (WRITE)

Apply only the upgrades flagged in Phase 2. Patterns from the original runbook still apply:

- **Pattern A** — Explicit version upgrade (bump the version string).
- **Pattern B** — Remove version pin to let a BOM manage it (when the BOM in the project covers the artifact at a compatible version).
- **Pattern C** — Replace artifact (e.g., `jackson-module-afterburner` → `jackson-module-blackbird` on 17→21).
- **Pattern D** — Raise BOM version to align all sub-modules (BOM split fix).
- **Pattern E** — Remove an artifact entirely (e.g., `mockito-inline` on Mockito 5 upgrade).

After applying, run `./gradlew dependencies --configuration runtimeClasspath --no-daemon` (or its Maven equivalent if a Maven sibling plugin is added later) and scan for `old -> new` lines within every BOM family present. Resolve every split before proceeding. If the local dependency tree cannot run, perform the Maven Central POM lookup per [compatibility/_common.md](compatibility/_common.md) section 1.

---

## PHASE 5 — Source Code Fixes (WRITE)

Re-read the Phase 2 findings before starting. For every UPGRADE REQUIRED / High / Medium item that involves source changes, confirm it is queued for this phase. Do not chase items not flagged by Phase 2.

Apply only:

- Renamed-package import fixes (in **both** `src/main/java` and every test source root)
- Mock-completeness fixes (add the missing `MockedStatic<T>` using the same pattern existing in the test class)
- Redundant logger import removals (only if the build flagged them)

After applying:

```bash
./gradlew clean build -x test --no-daemon
```

Skip if no local JDK.

---

## PHASE 6 — Container Image Update (WRITE)

Skip entirely if no Dockerfile, no Jib configuration, and no `sourceImage` property exist.

### 6.1 — Base image reference

Use [image-convention.md](image-convention.md) to validate or auto-derive `NEW_BASE_IMAGE`. Update the reference wherever it appears (`gradle.properties`, `jib { from { image = ... } }`, `Dockerfile FROM ...`).

### 6.2 — Hardcoded JRE paths in JVM flags

Grep for any flag containing the old Java version path:

```bash
grep -rE "java-?(${FROM_VERSION})|jdk-?(${FROM_VERSION})" gradle/ build.gradle build.gradle.kts
```

If found, inspect the new image to find the actual JRE path:

```bash
docker run --rm <NEW_BASE_IMAGE> ls /usr/lib/jvm/
```

Update the path to the equivalent in the new image. Do not guess.

### 6.3 — Deprecated JVM flags

Remove any JVM flag the hop chain marks as removed or deprecated (see "JVM flag changes" section in each loaded matrix). Examples: `-Xdebug`, `-XX:+UseConcMarkSweepGC`, old `--illegal-access=*`, `-XX:+UseBiasedLocking` (Java 21), `-XX:+UseParallelOldGC` (Java 22+).

---

## PHASE 7 — CI/CD Pipeline Update (WRITE)

Skip entirely if Phase 1.2 found no CI files.

For every workflow classified as **build** or **test-only** in Phase 1.2, update the Java version reference (key name varies by CI — use the patterns from [ci-discovery.md](ci-discovery.md)).

Do **not** modify workflows classified as **promotion** or **deploy-only**.

For every reusable workflow / pipeline include referenced (`uses:`, `include:`, `extends:`, `template:`), flag for team review: the pinned `@version` may need to point to a newer release that supports `TO_VERSION`.

---

## PHASE 8 — Full Build Validation (VERIFY)

Skip locally if JDK `TO_VERSION` not available — rely on CI.

```bash
java -version   # confirm correct version active
./gradlew clean build --no-daemon
```

### 8.3 — Aggregate test results

```powershell
# Windows
Get-ChildItem "build/test-results/test/*.xml" | ForEach-Object { [xml]$x = Get-Content $_; $x.testsuite } | Measure-Object -Property tests,failures,errors -Sum | Select-Object Property, Sum
```

```bash
# Linux/macOS
python3 -c "
import glob, xml.etree.ElementTree as ET
t=f=e=0
for fp in glob.glob('build/test-results/test/*.xml'):
    r=ET.parse(fp).getroot(); t+=int(r.get('tests',0)); f+=int(r.get('failures',0)); e+=int(r.get('errors',0))
print(f'Tests: {t}, Failures: {f}, Errors: {e}')
"
```

Expected: zero failures, zero errors. Diagnose any failure before proceeding.

### 8.4 — Commit, push, open PR

Apply the **commit + PR conventions** from [conventions.md](conventions.md):

- Use the configured commit granularity (per-phase or single).
- Use the configured commit message style (plain or Conventional Commits).
- **Stage explicitly — never `git add -A`.** Only files listed in the Summary Table.
- Push to the configured branch name.
- Create the PR using the autodetected CLI (`gh`, `glab`, `az repos`) or print the web URL for manual creation.
- Apply configured labels, reviewers, draft status.

---

## PHASE 9 — Post-Deploy Checklist (handoff)

Hand the team this checklist for the dev/test environment:

- [ ] Startup log shows: `Java <TO_VERSION>.x.x`
- [ ] Application starts without error
- [ ] No `InaccessibleObjectException` in logs
- [ ] No `ClassNotFoundException` / `NoClassDefFoundError` at startup
- [ ] No `UnsupportedOperationException` from `SecurityManager` / `Thread.stop` (if the hop chain includes those changes)
- [ ] Health endpoint returns UP
- [ ] Critical features smoke-tested
- [ ] Metrics/monitoring operational
- [ ] CI pipeline passes on the feature branch

---

## PHASE 10 — OPTIONAL: Modernization Opportunities (ANALYSIS ONLY)

For each matrix in the hop chain, the "Modernization opportunities" section lists new language features available after that hop. Aggregate the union, scan the codebase for the source patterns, and report findings. **Apply no changes** — the team decides which to adopt.

Special caution: if reporting **virtual threads** as an opportunity, flag HIGH RISK if the service uses Kafka Streams, has heavy `synchronized` blocks, or thread-local-heavy frameworks. Virtual threads is a runtime-behaviour change, not a syntax change.

---

## PHASE 11 — Upgrade Report (WRITE)

Create the report file at the location and name defined by `report.filename` / `report.path` from [conventions.md](conventions.md). Default: `JAVA_UPGRADE_REPORT.md` at the repo root.

The report must contain these sections:

1. **Overview** — service name, FROM/TO versions, dates, branch, PR URL, before/after Gradle/JaCoCo/Jib/base-image
2. **Dependency Changes** — every modified dependency with old/new versions and reason
3. **Source Code Changes** — every modified source file with a one-line description
4. **CI/CD Changes** — every modified workflow with parameter/old/new
5. **Issues Encountered** — non-trivial problems and resolutions (none = state "None")
6. **Validation Summary** — local compile / local build / unit tests / CI / dev startup
7. **Remaining Actions** — open checklist for post-merge work

Commit the report per `report.separate_commit` from conventions, push, and (if `report.in_pr: true`) update the PR body to reference it.

---

## SUMMARY TABLE (fill in as phases complete)

| File | Phase | Change |
|---|---|---|
| (git) | 0 | Branch `<branch.name>` created from `<branch.base>` |
| `build.gradle` (every module) | 3 | Java toolchain `<TO_VERSION>`; plugin versions |
| `gradle/wrapper/gradle-wrapper.properties` | 3 | Gradle `<recommended>` |
| JaCoCo config (if present) | 3 | `<min-from-toolchain-matrix>` |
| Dependency files (per Phase 2) | 4 | Per Phase 2 only |
| Container config (if present) | 6 | New base image; updated JRE path; removed deprecated flags |
| CI/CD workflow files (per Phase 1.2) | 7 | `<TO_VERSION>` |
| Java source files (per Phase 5) | 5 | Imports / test fixes per Phase 2 only |
| PR | 8.4 | `<branch.name>` → `<pr.target>` |
| Upgrade report | 11 | `<report.filename>` |

**Total files changed**: _N_  
**Business logic changed**: 0

---

## KNOWN PITFALLS

Universal failure modes the agent must always check are documented in [compatibility/_common.md](compatibility/_common.md) section 17 ("Known pitfalls"). They are loaded as part of the standard runtime resources at the top of every run — no separate action is required here.

---

_This runbook is a generic orchestrator. Version-specific knowledge lives in [compatibility/](compatibility/) and [toolchain-matrix.md](toolchain-matrix.md). Conventions live in [conventions.md](conventions.md). CI discovery patterns live in [ci-discovery.md](ci-discovery.md). Container image rules live in [image-convention.md](image-convention.md). Update those files — not this one — when adding new Java versions, libraries, CI systems, or team conventions._
