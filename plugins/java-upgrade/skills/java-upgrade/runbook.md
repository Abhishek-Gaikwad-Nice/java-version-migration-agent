# Java Version Upgrade Runbook — Generic Orchestrator

> **Reusable, discovery-driven workflow** for upgrading the Java version in any Gradle- or Maven-based service from any version to any version.
> Knowledge is split into companion files (compatibility matrices, build-tool matrix, toolchain matrix, CI patterns, conventions). This file orchestrates them — it contains no version-specific or build-tool-specific data. Every concrete command or file path is resolved through [build-tool-matrix.md](build-tool-matrix.md).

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

Load these files **once** at the start of every run. They are the source of truth for everything version-specific, build-tool-specific, or convention-specific. The runbook itself never hardcodes values they cover.

1. **Compatibility matrices** — resolve the hop chain using [compatibility/_resolver.md](compatibility/_resolver.md), then load every matrix file in the chain plus [compatibility/_common.md](compatibility/_common.md).
2. **Build-tool matrix** — [build-tool-matrix.md](build-tool-matrix.md) maps every neutral operation/file/command in this runbook to its concrete Gradle **and** Maven form. Detect the build tool first (see Preconditions), then resolve all build-tool-specific steps through this file.
3. **Toolchain matrix** — [toolchain-matrix.md](toolchain-matrix.md) for Gradle / Maven / JaCoCo / Jib minimums keyed by `TO_VERSION`.
4. **CI discovery patterns** — [ci-discovery.md](ci-discovery.md) for CI system file paths and version-reference patterns.
5. **Conventions** — [conventions.md](conventions.md) for branch/commit/PR/report formatting. Apply any `.java-upgrade/overrides.md` from the repo on top of the defaults.
6. **Image convention** — [image-convention.md](image-convention.md) for `NEW_BASE_IMAGE` validation and auto-derivation rules.

Echo the detected **build tool**, the resolved hop chain, the effective build-tool/JaCoCo/Jib minimums, the effective conventions, and the list of CI files found at the top of the Phase 1 report so the user can sanity-check.

---

## PRECONDITIONS

Stop and report if any of these fail:

- [ ] **Build tool detected** — a Gradle build (`build.gradle` / `build.gradle.kts`) **or** a Maven build (`pom.xml`) exists at the project root. Use [build-tool-matrix.md](build-tool-matrix.md) §1 to detect. If both exist, ask the user which is authoritative. If neither exists, stop.
- [ ] The build tool's wrapper exists (Gradle: `gradle/wrapper/gradle-wrapper.properties`; Maven: `.mvn/wrapper/maven-wrapper.properties`). If absent, note it — a wrapper should be added — but do not block.
- [ ] The "print tool version" command for the detected tool (build-tool-matrix §2) runs successfully.
- [ ] The current Java version declared in the build files matches `FROM_VERSION` (Gradle: `sourceCompatibility`/`targetCompatibility`/`toolchain`; Maven: `maven.compiler.release`/`source`/`target` or compiler-plugin config).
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
git checkout -b <branch.name>                 # default: Upgrade-Java-Version
git branch --show-current                      # verify
```

If the conventions interpolate `{TICKET}` and no value is configured, prompt the user once for it.

All file changes from Phase 3 onward commit to this branch.

---

## PHASE 1 — Discovery (READ-ONLY)

**Produce a structured report. Make no modifications.**

### 1.1 — Build files

Resolve the build tool's file set from [build-tool-matrix.md](build-tool-matrix.md) §3, then read fully (note absence rather than skipping silently):

**Gradle:**

- `build.gradle` / `build.gradle.kts`
- `settings.gradle` / `settings.gradle.kts`
- `gradle.properties`
- `gradle/wrapper/gradle-wrapper.properties`
- Every file under `gradle/scripts/` if present (e.g., `dependencies.gradle`, `tests.gradle`, `jib.gradle`, `sonar.gradle`)
- Every subproject `build.gradle` if multi-module (see [compatibility/_common.md](compatibility/_common.md) section 9)
- Every additional source root declared in `sourceSets` (see [compatibility/_common.md](compatibility/_common.md) section 8)

**Maven:**

- Root / parent `pom.xml` (including the `<properties>`, `<dependencyManagement>`, `<pluginManagement>`, and `<build><plugins>` blocks)
- Every child module `pom.xml` listed under `<modules>` (see [compatibility/_common.md](compatibility/_common.md) section 9)
- Any imported BOM POMs (`<scope>import</scope>`)
- `.mvn/wrapper/maven-wrapper.properties`, `.mvn/maven.config`, `.mvn/jvm.config` if present
- Extra source roots declared via `build-helper-maven-plugin` or the `src/it/java` failsafe convention (section 8)
- **Parent-POM-first note:** if the project inherits from a corporate/platform parent POM, record its coordinates and version — the Java level and dependency management usually live there and must be upgraded first (build-tool-matrix §4).

Extract and report (build-tool-neutral):

- The exact syntax of the Java version declaration (and which file declares it)
- Build-tool version (Gradle wrapper version / Maven version from wrapper or parent)
- Every plugin and its pinned version — **note whether any are unmaintained or have known build-tool version constraints**
- Every dependency with an **explicit hardcoded version** (do not list BOM-managed entries — those have no version string in source)
- Container configuration: `Dockerfile` location (recursive search), Jib config location, `sourceImage`/`baseImage` in properties, hardcoded JRE paths in any JVM flag
- Dead artifacts: variables/properties defined but never referenced, globally-excluded dependencies still declared, commented-out legacy configurations (see [compatibility/_common.md](compatibility/_common.md) section 16)

### 1.2 — CI/CD files

Use [ci-discovery.md](ci-discovery.md) to enumerate every CI system's file paths. For each file found, classify it as **build**, **test-only**, or **promotion** per that file's rules. Report the file path, classification, and the exact Java version reference key/value found.

If no CI files are found across all systems, note: *"No CI/CD files found — Phase 7 will be skipped."*

### 1.3 — Project structure

- Single-module or multi-module (with sub-project / reactor-module names)
- Packaging: `bootJar` / `jar` / library / WAR / other (Gradle) or `<packaging>jar|war|pom</packaging>` (Maven)
- Source roots: every entry declared in `sourceSets` (Gradle) or via `build-helper`/failsafe convention (Maven), Java + Groovy + Kotlin if mixed
- **Project type (mandatory, blocking)** — classify the artifact as exactly one of:
  - **Deployable service** — produces a runnable application or container image. Signals (any one): a `Dockerfile`, Kubernetes/Helm manifests, a Jib/container config, an executable packaging (Spring Boot `bootJar`/`bootWar`, an application `main` class wired through an application/shadow/assembly/`spring-boot` plugin), or `<packaging>war</packaging>`.
  - **Library / shared artifact** — published as a JAR/POM for other projects to consume. Signals: plain `jar` packaging or `<packaging>jar|pom</packaging>` with **no** container config and **no** executable entrypoint.

  This classification drives whether Phase 6 (container image) runs. It **must** resolve to exactly one type. If the signals are ambiguous or conflicting (e.g., a `jar` library that also ships a Dockerfile), do **not** guess — record it as a blocking item and ask the user to confirm the intended type before leaving Phase 1. Leaving the project type unresolved is a blocking error.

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

Also assign an **overall risk classification** for the upgrade as a whole, using a build-tool-neutral rubric:

| Risk | Criteria (any one matches) |
|---|---|
| **Low** | All pinned dependencies already satisfy the target floors; no removed/deprecated API matches in src or test; no build-tool/plugin major bump required. |
| **Medium** | Dependency or plugin upgrades required but all have compatible published versions; mechanical source fixes only; no environment mismatch. |
| **High** | A `BLOCKING` dependency with no compatible version; removed-API usage needing real code changes; or a detected mismatch between the local, CI, and container Java versions. |

Each change in the prioritized list carries its own per-item severity **and** a short risk note (what could break and how it was verified).

---

## APPROVAL GATE (hard stop)

Present a consolidated **Impact Report** to the user with:

- Effective conventions (branch, commit, PR, report) from [conventions.md](conventions.md)
- Resolved hop chain and matrix files loaded
- Project type (deployable service | library / shared artifact) — and whether Phase 6 will run
- Toolchain decisions (Gradle/JaCoCo/Jib target versions)
- All dependency upgrades planned (artifact, old → new, reason, severity, risk note, evidence URL)
- **Test-dependency changes called out separately** — every change to a test-scoped library (e.g. JUnit 4→5, Mockito, `mockito-inline` removal, AssertJ, ByteBuddy, the test-runtime engine) gets its own first-class line, because a test-stack change is the most common cause of a green compile that later breaks tests. List artifact, old → new, and what reviewers must re-verify. State `None` explicitly if no test dependency changes.
- All source file edits planned (path, summary, severity)
- All container/Jib/Dockerfile edits planned
- All CI workflow edits planned
- Files-to-be-modified count and the **overall risk classification (Low / Medium / High)** with one-line rationale

End with this exact prompt:

> **Approval required**: reply `approve` to proceed with all WRITE phases, `cancel` to abort, or list specific items you want changed/removed from the plan before I continue.

**Do not proceed past this gate without explicit `approve` (case-insensitive).** If the user provides edits, revise the plan and re-present.

---

## PHASE 3 — Toolchain Upgrade (WRITE)

Apply **only** these changes. Use [toolchain-matrix.md](toolchain-matrix.md) to pick the recommended versions and [build-tool-matrix.md](build-tool-matrix.md) for the exact commands and declaration syntax of the detected build tool.

### 3.1 — Build-tool wrapper

The wrapper upgrade must **regenerate the wrapper scripts**, not just edit the version pin in the properties file. Shipped wrapper scripts from older tool versions can fail on edge cases (newer POSIX shells, Windows path handling, classpath escaping). Always run the wrapper regeneration commands from [build-tool-matrix.md](build-tool-matrix.md) §6.

**Gradle** — run twice (first downloads the distribution; second regenerates `gradlew`, `gradlew.bat`, `gradle-wrapper.jar`):

```bash
./gradlew wrapper --gradle-version=<RECOMMENDED_FROM_TOOLCHAIN_MATRIX> --distribution-type=bin
./gradlew wrapper --gradle-version=<RECOMMENDED_FROM_TOOLCHAIN_MATRIX> --distribution-type=bin
```

**Maven** — regenerates `mvnw`, `mvnw.cmd`, and `.mvn/wrapper/maven-wrapper.properties`:

```bash
./mvnw -N wrapper:wrapper -Dmaven=<RECOMMENDED_FROM_TOOLCHAIN_MATRIX>
```

Verify after running:

- [ ] The wrapper properties file points to the new version.
- [ ] The wrapper jar (Gradle) was modified (binary changed). *(Maven has no wrapper jar in newer wrapper distributions — skip this check for Maven.)*
- [ ] The wrapper scripts (`gradlew`/`gradlew.bat` or `mvnw`/`mvnw.cmd`) were modified (script bodies regenerated).
- [ ] The "print tool version" command (build-tool-matrix §2) reports the new version.

If the wrapper task cannot run locally (no JDK, network restrictions), the agent must explicitly flag this in the Impact Report under "Issues Encountered" — do **not** silently fall back to editing only the properties file. That produces a broken wrapper that fails on first clean clone.

### 3.2 — Java version declaration

Replace whatever form the Java version declaration uses with the modern form for the detected build tool, per [build-tool-matrix.md](build-tool-matrix.md) §4.

**Gradle** — Toolchain API:

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(<TO_VERSION>)
    }
}
```

Remove now-redundant `sourceCompatibility` / `targetCompatibility` lines. Apply to **every** `build.gradle` declaring a Java version (multi-module).

**Maven** — `<maven.compiler.release>` on the parent POM `<properties>` (children inherit):

```xml
<properties>
    <maven.compiler.release><TO_VERSION></maven.compiler.release>
</properties>
```

Remove now-redundant `<maven.compiler.source>` / `<maven.compiler.target>` and any `<source>`/`<target>` in an explicit `maven-compiler-plugin` config (replace with `<release>`). **Update the parent POM first** — child modules inherit; only override a child when it genuinely must differ.

**Also update every other file that declares or references the Java version number** — this commonly includes:

- Properties: Gradle `gradle.properties` keys (`javaVersion`, `javaSourceCompatibility`, …) or Maven `<properties>` custom keys interpolated into the build.
- `ext { ... }` blocks (Gradle): variables like `javaVersion = JavaVersion.VERSION_XX`.
- Subproject `build.gradle` / child `pom.xml` files that set the Java level independently.
- Any `.properties` or `.yml` file that a CI or build script reads for the Java version.

Search the entire project for `FROM_VERSION` in the context of Java declarations:

```bash
grep -rn "${FROM_VERSION}\|VERSION_${FROM_VERSION}\|java${FROM_VERSION}\|jdk-${FROM_VERSION}\|jdk${FROM_VERSION}" . \
  --include="*.gradle" --include="*.kts" --include="*.properties" --include="*.xml" --include="*.yml" --include="*.yaml"
```

Every match that represents a Java version declaration must be updated to `TO_VERSION`. Missing even one causes runtime/build inconsistencies.

### 3.3 — JaCoCo (if present)

Update the JaCoCo version only if the current value is below the minimum in [toolchain-matrix.md](toolchain-matrix.md). Gradle: `jacoco { toolVersion = "<MIN>" }`. Maven: `jacoco-maven-plugin` `<version>`. Do not downgrade.

### 3.4 — Jib plugin (if present)

Update plugin version per [toolchain-matrix.md](toolchain-matrix.md). Gradle coordinate `com.google.cloud.tools.jib`; Maven coordinate `com.google.cloud.tools:jib-maven-plugin`. Do not downgrade.

### 3.5 — Local JDK configuration + compile check

If JDK `TO_VERSION` was discovered in Preconditions, set it for the session (PowerShell `$env:JAVA_HOME = "..."` / bash `export JAVA_HOME=...`) and run the **"compile main only"** command from [build-tool-matrix.md](build-tool-matrix.md) §2:

```bash
# Gradle
./gradlew clean compileJava --no-daemon
# Maven
./mvnw -q clean compile
```

If JDK was not found locally, **skip this step entirely** and proceed to Phase 4. CI will validate compilation on push.

---

## PHASE 4 — Dependency Updates (WRITE)

Apply only the upgrades flagged in Phase 2. Use the declaration shapes for the detected build tool from [build-tool-matrix.md](build-tool-matrix.md) §5. The patterns are build-tool-neutral:

- **Pattern A** — Explicit version upgrade (bump the version string / `<version>` element).
- **Pattern B** — Remove version pin to let a BOM manage it (when the BOM in the project covers the artifact at a compatible version).
- **Pattern C** — Replace artifact (e.g., `jackson-module-afterburner` → `jackson-module-blackbird` on 17→21).
- **Pattern D** — Raise BOM version to align all sub-modules (BOM split fix).
- **Pattern E** — Remove an artifact entirely (e.g., `mockito-inline` on Mockito 5 upgrade).

After applying, run the **"resolve dependency tree"** command from [build-tool-matrix.md](build-tool-matrix.md) §2 (`./gradlew dependencies ...` or `./mvnw dependency:tree -Dverbose`) and scan for `old -> new` / omitted-for-conflict lines within every BOM family present. Resolve every split before proceeding. If the local dependency tree cannot run, perform the Maven Central POM lookup per [compatibility/_common.md](compatibility/_common.md) section 1.

---

## PHASE 5 — Source Code Fixes (WRITE)

Re-read the Phase 2 findings before starting. For every UPGRADE REQUIRED / High / Medium item that involves source changes, confirm it is queued for this phase. Do not chase items not flagged by Phase 2.

Apply only:

- Renamed-package import fixes (in **both** `src/main/java` and every test source root)
- Mock-completeness fixes (add the missing `MockedStatic<T>` using the same pattern existing in the test class)
- Redundant logger import removals (only if the build flagged them)

After applying:

```bash
# Gradle
./gradlew clean build -x test --no-daemon
# Maven
./mvnw -q clean test-compile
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
grep -rE "java-?(${FROM_VERSION})|jdk-?(${FROM_VERSION})" gradle/ build.gradle build.gradle.kts pom.xml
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

### 8.1 — Capture the pre-upgrade test baseline

Before trusting any post-upgrade failure, establish which tests were **already** failing on `FROM_VERSION` so the report never blames the upgrade for pre-existing red tests. Use whichever is cheapest and available, in order:

1. A known-green CI status on the base branch (cite the run), or
2. A quick build on the base commit with the **old** JDK (`git stash` any changes, run the build tool's test task, record the failing set), or
3. If neither is feasible, mark the baseline as `UNKNOWN` and treat every failure as upgrade-induced until proven otherwise.

Record the baseline failing set (test class + method) for use in 8.3.

### 8.2 — Full build

```bash
java -version   # confirm correct version active
# Gradle
./gradlew clean build --no-daemon
# Maven
./mvnw clean install
```

### 8.3 — Aggregate test results

Use the test-results location for the detected build tool from [build-tool-matrix.md](build-tool-matrix.md) §7 (Gradle: `build/test-results/test/*.xml`; Maven: `target/surefire-reports/TEST-*.xml`, recursed per module).

```powershell
# Windows — Gradle
Get-ChildItem "build/test-results/test/*.xml" | ForEach-Object { [xml]$x = Get-Content $_; $x.testsuite } | Measure-Object -Property tests,failures,errors -Sum | Select-Object Property, Sum
# Windows — Maven
Get-ChildItem "target/surefire-reports/TEST-*.xml" -Recurse | ForEach-Object { [xml]$x = Get-Content $_; $x.testsuite } | Measure-Object -Property tests,failures,errors -Sum | Select-Object Property, Sum
```

```bash
# Linux/macOS — set GLOB to the build tool's results path (build/test-results/test/*.xml or **/target/surefire-reports/TEST-*.xml)
python3 -c "
import glob, sys, xml.etree.ElementTree as ET
t=f=e=0
for fp in glob.glob(sys.argv[1], recursive=True):
    r=ET.parse(fp).getroot(); t+=int(r.get('tests',0)); f+=int(r.get('failures',0)); e+=int(r.get('errors',0))
print(f'Tests: {t}, Failures: {f}, Errors: {e}')
" "$GLOB"
```

Expected: zero failures, zero errors. Diagnose any failure before proceeding.

**Triage every failure against the 8.1 baseline** and report two disjoint buckets:

- **Pre-existing** — the same test (class + method) was already failing on `FROM_VERSION`, or is unrelated to the upgrade. Leave unchanged; document it in the report so reviewers aren't surprised. Do **not** edit code to chase these.
- **Upgrade-induced** — a test that passed on the baseline but fails now, or any new compilation/runtime failure caused by the JDK or a bumped dependency. These must be fixed (behaviour-preserving) before the PR, or escalated as blocking if a fix isn't safe.

If the baseline is `UNKNOWN`, label the bucket `unverified` and recommend the reviewer confirm against CI history. The build is only considered green when there are zero **upgrade-induced** failures.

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
2. **Dependency Changes** — every modified dependency with old/new versions and reason. **Split test-scoped dependencies into their own labelled subsection** ("Test-dependency changes") with, per entry, what behaviour/API changed and what reviewers should re-verify; write `None` if there were no test-dependency changes.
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
| Build files (every module: `build.gradle*` or `pom.xml`) | 3 | Java level `<TO_VERSION>`; plugin versions |
| Wrapper props (`gradle-wrapper.properties` or `maven-wrapper.properties`) + scripts | 3 | Build tool `<recommended>` |
| JaCoCo config (if present) | 3 | `<min-from-toolchain-matrix>` |
| Dependency declarations (per Phase 2) | 4 | Per Phase 2 only |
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

_This runbook is a generic orchestrator. Build-tool-specific commands and file paths live in [build-tool-matrix.md](build-tool-matrix.md). Version-specific knowledge lives in [compatibility/](compatibility/) and [toolchain-matrix.md](toolchain-matrix.md). Conventions live in [conventions.md](conventions.md). CI discovery patterns live in [ci-discovery.md](ci-discovery.md). Container image rules live in [image-convention.md](image-convention.md). Update those files — not this one — when adding new Java versions, build tools, libraries, CI systems, or team conventions._
