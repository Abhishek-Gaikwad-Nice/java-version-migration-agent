# Common Patterns — Apply to Every Java Upgrade

This file captures **methodology and checks that apply to every Java version upgrade**, regardless of the FROM/TO pair. The agent loads this file once per run, in addition to the version-pair matrices selected by [_resolver.md](_resolver.md).

Nothing in this file is hop-specific. If a check only applies to certain version pairs, it belongs in a `java-N-to-M.md` matrix, not here.

---

## 1. BOM transitive split detection (universal)

This is the single most common cause of runtime `ClassNotFoundException` after **any** dependency upgrade. The agent must check proactively, not after the fact.

For **every library being upgraded**, perform this procedure end-to-end before finalizing the Impact Report. Do not stop after one hop — follow the chain.

### Procedure

1. **Identify BOM families in the project.** A "family" is any group of artifacts that share a group-ID prefix and are version-aligned via a single BOM (declared with `platform('group:bom:VERSION')` in Gradle or `<scope>import</scope>` in Maven). Derive the list from the project's actual dependency declarations — do not rely on a hardcoded set.
2. **For each upgraded library, fetch its POM** and read every entry under `<dependencies>`. Check whether any transitive coordinate belongs to a BOM family already pinned in the project.
3. **Compare versions**: if the transitive version in the POM is **higher** than what the pinned BOM resolves, the project has a **BOM split** — at runtime, older classes from the BOM-resolved jar will be invoked by newer code paths, causing `NoSuchMethodError`, `NoClassDefFoundError`, or `ClassNotFoundException`.
4. **Resolve the split** by raising the BOM pin to a release that ships the required sibling version or higher.
5. **Repeat** — bumping a BOM may pull yet another family upward. Walk until no further splits remain.

### When `./gradlew dependencies` cannot run locally

When the local dependency tree cannot be resolved (missing private-registry auth, no network, etc.), **fetch the POM directly from Maven Central** and inspect `<dependencies>`. This is not optional — skipping it shifts split detection to the deploy environment.

```
POM URL pattern:
https://repo1.maven.org/maven2/<group-id-with-slashes>/<artifact-id>/<version>/<artifact-id>-<version>.pom
```

---

## 2. JDK-internal API usage (universal grep)

Run these greps on **every** upgrade. If any match exists in `src/main/java` or `src/test/java`, flag for review:

```
grep -r "sun\.misc\."   src/main/java src/test/java
grep -r "com\.sun\."    src/main/java src/test/java
grep -r "sun\.reflect\." src/main/java src/test/java
grep -r "jdk\.internal\." src/main/java src/test/java
```

Severity depends on the hop chain — consult the matrix files for the specific behaviour change. As a baseline:

- Any usage of `sun.misc.Unsafe` is a long-term risk regardless of target version
- `com.sun.*` classes may compile but emit `--illegal-access` warnings on Java 9+, and silently break on Java 17+
- `jdk.internal.*` requires `--add-opens` flags that are increasingly restricted

---

## 3. Both `src/main/java` AND `src/test/java` always (universal)

Every source-file grep must be run against `src/test/java` as well as `src/main/java`. Test files routinely use the same renamed packages and are the most-missed source of post-upgrade compilation failures.

This applies equally to integration test source roots: `src/integrationTest/java`, `src/it/java`, `src/test-integration/java`, and any other test source root declared in the project's `sourceSets`.

---

## 4. Test mock completeness scan (universal)

For every test class that mocks any external client (cloud SDK, HTTP client, database driver), check that **every** external client builder/factory in the same class is also mocked. An unmocked `Builder.builder()` or `Client.create()` in an otherwise-mocked test class fails at runtime as soon as a dependency upgrade changes the transitive classpath layout.

Search command:

```
grep -rn "\.builder()\|\.create()\|\.newInstance()" src/test/java
```

For each result, verify the same file contains a `MockedStatic<ClassName>` or `mock(ClassName.class)` for the class whose static method is being called. If not, flag as **High** severity.

---

## 5. Verify, never assume (universal rule)

When a risk pattern matches in the codebase, do **not** conclude its behaviour based on prior knowledge or general assumption. Always verify against the actual upgraded library's release notes for the target version:

1. Detect the pattern via grep or read.
2. Fetch the library's changelog/release notes for the target version (Maven Central POM, GitHub releases, or vendor docs).
3. Search the release notes for "removed", "renamed", "deprecated for removal", "breaking change".
4. Classify the finding based on what the release notes actually say:
   - Package/class **removed** → compile error → fix in Phase 5 (severity High)
   - Package/class **renamed/moved** → compile error → fix in Phase 5 (severity High)
   - **Deprecated** but still present → warning only → document in report (severity Medium)
   - **Behaviour change** (silent) → runtime risk → fix in Phase 5 if applicable (severity High or Medium)

Phrases like "this is probably still supported", "deprecated usually still works", or "should be fine" are not acceptable conclusions. Either cite the release notes, or treat the pattern as a flag and confirm.

---

## 6. Read both src AND test imports on every package rename

When a matrix file says "package X was renamed to Y", the agent must grep both `src/main/java` and every test source root for `X`, not just `src/main/java`. This is so common a failure mode that it gets its own rule.

---

## 7. Logger deduplication (low-severity hygiene)

If a class has a Lombok logger annotation (`@Slf4j`, `@Log4j2`, `@CommonsLog`) AND also imports `org.slf4j.Logger` / `org.slf4j.LoggerFactory` (or the equivalent for the chosen logger), the explicit imports are redundant. Modern JDKs emit warnings for unused imports. Only fix if the build flags it — do not chase this proactively, as it expands the change surface unnecessarily.

---

## 8. Multi-source-root awareness

Many projects declare additional source roots beyond `src/main/java` and `src/test/java`:

- `src/integrationTest/java`, `src/it/java`, `src/test-integration/java`
- `src/main/groovy`, `src/main/kotlin` (for mixed-language modules — Java upgrade still affects them via JVM target)
- `src/generated/java` (autogenerated — usually re-generated by build tasks, but check)

Phase 1 discovery must list every source root the project declares — via Gradle `sourceSets` or, for Maven, the `build-helper-maven-plugin` `<sources>` / `maven-failsafe-plugin` `src/it/java` convention (see [../build-tool-matrix.md](../build-tool-matrix.md) §3). Phase 5 grep/import fixes must apply to every Java source root, not just the default two.

---

## 9. Multi-module awareness

In multi-module projects, build files exist at the root and inside every subproject/reactor-module — `build.gradle(.kts)` for Gradle, `pom.xml` for Maven. Every Java-version-declaring file must be updated. Discovery must enumerate all of them, and Phase 3 (Toolchain Upgrade) must apply changes to every one.

- **Gradle:** the Java toolchain block in the root `build.gradle` is **not** automatically inherited unless the root uses `subprojects { ... }` or `allprojects { ... }`. Read the actual root file to determine whether per-subproject changes are required.
- **Maven:** the Java level and dependency/plugin management set in the parent POM **are** inherited by children. Update the parent POM first; only add a child override when a module genuinely must differ. See the parent-POM-first rule in [../build-tool-matrix.md](../build-tool-matrix.md) §4.

---

## 10. CI/CD pipelines beyond the build job

The agent updates the Java version reference in build workflows (Phase 7). Some additional pipeline patterns require attention:

- **Reusable workflows** (`uses: org/repo/.github/workflows/build.yml@tag` or GitLab `include:` blocks) — the version-bump in the caller is only effective if the callee supports the new Java version. Always flag for team review.
- **Container build workflows** that reference the base image directly (not just via `gradle.properties`) — covered by Phase 6 if the file is on disk; flag separately if it's a CI-only environment variable.
- **Release/tag workflows** that compile and publish artifacts — these are build workflows even if they only run on tags.
- **Promotion/deploy-only workflows** that copy or re-tag existing images — do **not** update Java version in these. They never compile code.

See [../ci-discovery.md](../ci-discovery.md) for the full list of CI systems and their discovery patterns.


---

## 11. Prefer BOM-managed versions over explicit pins (universal)

When the project already imports a framework BOM that **manages** a library being upgraded (Spring Boot, Quarkus, Micronaut, Helidon, Vert.x, Jakarta EE platforms, AWS SDK, Google Cloud, Azure, etc.), the default action is:

1. **Remove the explicit `version`** from the declaration.
2. Let the BOM provide the version.
3. Document the resulting version in the Impact Report so the change is auditable.

Why this matters:

- The BOM's curator (Spring team, AWS team, etc.) has already tested the chosen version against every sibling in the family. Pinning manually defeats that guarantee.
- An explicit pin that matches today's BOM version becomes a silent drift point tomorrow when someone bumps the framework BOM.
- Conflicting explicit pins are a common source of latent `NoSuchMethodError` after a framework upgrade (this rule and §1 are complementary — §1 handles upward splits, this rule handles unnecessary explicit pinning).

### When to keep an explicit pin

Keep the explicit version **only** when:

1. The BOM does not manage that artifact at all (verify by reading the BOM's POM, not by assumption).
2. The target Java version requires a floor **higher** than what the active framework BOM ships. In that case:
   - Pin to the minimum compatible version (per the relevant hop matrix file).
   - Add a comment in the build file: `// Pin above BOM until <framework> <version> is adopted`.
   - Add an item to the Impact Report's "Flagged for Team Review" section recommending a framework BOM bump as a follow-up.
3. The project explicitly forbids the BOM-managed version for security/CVE reasons (the project will already have a comment or a `constraints` block — preserve it).
### Invalid justifications for keeping a pin

The following are **not** valid reasons to retain an explicit version pin when the BOM already manages the artifact:

- "Minimize change surface" — removing a redundant pin **is** the minimal-risk action; keeping it creates silent drift.
- "It matches today's BOM version anyway" — that is precisely the condition under which it should be removed.
- "The test suite still passes with the pin" — passing tests do not justify unnecessary configuration debt.

If the agent decides to keep a pin, it must cite one of the three numbered reasons above. Any other justification is incorrect.
### Verification step

For every library the agent removes an explicit pin from:

1. Fetch the framework BOM POM from Maven Central.
2. Confirm the artifact is listed in `<dependencyManagement>` and the resolved version satisfies any Java-version floor declared in the matrix files.
3. Record the BOM-resolved version in the Impact Report (e.g., `X.Y.Z (BOM-managed)`) so reviewers can see what will actually be on the classpath.

This verification is mandatory — do not remove a pin without confirming the BOM provides a satisfactory replacement.

### Scope — apply to every explicit pin, not selectively

The agent must evaluate **every** dependency with an explicit version string discovered in Phase 1 against this rule — not just the ones flagged for upgrade by the hop matrix. If the BOM manages it and the BOM-resolved version satisfies the Java-version floor, remove the pin. Common examples that are frequently overlooked:

- Logging libraries (`slf4j-api`, `logback-*`, `jcl-over-slf4j`, `log4j-*`) — almost always managed by the framework BOM.
- Test libraries (`junit-jupiter`, `junit-vintage-engine`, `assertj-core`, `hamcrest`) — managed by the framework BOM's test scope.
- Utility libraries (`jackson-*`, `snakeyaml`, `micrometer-*`) — managed by the framework BOM.

Do not skip pins just because they "aren't related to the Java upgrade." A stale explicit pin on a BOM-managed library is technical debt that compounds — this upgrade is the right time to clean it up.

---

## 12. Framework compatibility gate — hard stop (universal)

Before proceeding past Phase 2, the agent **must** verify that the project's primary application framework supports the target Java version. If it does not, the agent halts immediately — no approval gate, no WRITE phases, no partial work.

### Why this is a hard stop

A framework that does not support the target Java version will fail in ways that a Java-upgrade agent cannot fix:

- **Namespace migrations** (e.g., javax.* → jakarta.* across the entire codebase) — hundreds of files, every import, every annotation, every configuration key.
- **Removed internal APIs** — the framework's own internals (reflection proxying, bytecode generation, class loading) rely on JDK internals that are strongly encapsulated in newer Java versions. The framework simply crashes at startup.
- **Configuration schema changes** — property names, YAML structure, auto-configuration class names, conditional annotations all change between major framework versions.
- **Dependency ecosystem shifts** — a framework major upgrade replaces dozens of transitive dependencies simultaneously (servlet API, persistence API, security API, etc.).

These are fundamentally different from a Java version upgrade. They require:

- A dedicated migration guide (the framework vendor publishes one)
- Application-wide code changes (not just build files)
- Business-logic-adjacent testing (not just compile+startup)
- Their own PR, review cycle, and rollback plan

Mixing a framework major upgrade into a Java version upgrade creates an unmanageable blast radius and a PR that no reviewer can meaningfully evaluate.

### Detection procedure

During Phase 1 discovery:

1. **Identify the primary application framework** and its current version from the build files:
   - Spring Boot: org.springframework.boot plugin version or spring-boot-starter-parent BOM
   - Quarkus: io.quarkus plugin version or quarkus-bom platform
   - Micronaut: io.micronaut.application plugin version or micronaut-bom platform
   - Helidon: io.helidon BOM version
   - Jakarta EE: runtime server version or jakarta.platform BOM
   - If none of the above, skip this check (the project is framework-free or uses a lightweight framework that doesn't constrain Java version).

2. **Determine the framework's Java compatibility range.** Each framework version declares a minimum and maximum supported Java version. The agent must verify this — do not guess. Check the framework's release notes or compatibility matrix:
   - Fetch the framework's official documentation or release announcement for the detected version.
   - Look for "supported Java versions", "requires JDK", or "tested with" statements.

3. **Compare**: if TO_VERSION exceeds the framework's maximum supported Java version, this is a **blocking incompatibility**.

### Agent response on incompatibility

Print the following and **terminate the run** (do not present an Impact Report, do not offer to proceed):

---

> **⛔ Incompatible framework version detected.**
>
> - **Framework**: <name> <current-version>
> - **Supports Java**: <min> to <max>
> - **Requested target**: Java <TO_VERSION>
>
> The current framework version does not support Java <TO_VERSION>. This is not something the Java upgrade agent can resolve — a framework major version upgrade is a separate, larger migration that involves:
>
> - Namespace/package changes across the entire codebase
> - Configuration schema and property renames
> - Dependency ecosystem replacement (servlet API, persistence API, etc.)
> - Dedicated testing beyond compile+startup
>
> **Recommended approach:**
>
> 1. Upgrade <framework> to a version that supports Java <TO_VERSION> in a **separate PR first** (follow the framework's official migration guide).
> 2. Validate that the framework upgrade is stable in production.
> 3. Then re-run /java-upgrade to complete the Java version bump on top of the modernized framework.
>
> Alternatively, if a framework upgrade is not feasible right now, consider upgrading Java only as far as the current framework supports (e.g., Java <max> instead of <TO_VERSION>).

---

### Do NOT offer to combine the upgrades

The agent must never offer to "do both in one PR" or "upgrade the framework as part of this run." The scope of a framework major upgrade is outside the agent's domain — it touches business logic, integration contracts, and deployment configuration that cannot be safely automated by a Java-version-upgrade tool.

### Edge case: framework supports TO_VERSION but with deprecation warnings

If the framework technically supports the target Java version but its own release notes mark that framework version as "end of life" or "maintenance only" for the target Java version, **proceed with the Java upgrade** but add a note to the Impact Report's "Flagged for Team Review" section recommending a framework version bump as a follow-up. Do not block.

---

## 13. Build-tool plugin compatibility scan (universal)

When the Java upgrade requires bumping the build tool across a **major version boundary** (e.g., Gradle 7 → 8, Maven 3 → 4), every plugin declared in the project must be verified for compatibility with the new build-tool version. Incompatible plugins cause immediate build failures that block the entire upgrade.

### Procedure

1. **Enumerate every plugin** declared in the build files — Gradle `build.gradle` / `build.gradle.kts` `plugins { }` and `apply false` entries, or Maven `<build><plugins>` and `<pluginManagement>`. For multi-module projects, check every subproject/child build file as well.
2. **For each plugin**, determine whether its pinned version is compatible with the target build-tool version:
   - Check the plugin's official documentation, changelog, or repository for a compatibility statement.
   - If the plugin has a newer version that supports the target build-tool version, plan an upgrade to that version.
   - If the plugin is unmaintained and has no compatible version, plan one of the resolution actions below.
3. **Resolution actions** (choose based on the plugin's role):
   - **Upgrade**: bump the plugin to a compatible version. This is the default action.
   - **Replace**: if the plugin is unmaintained, replace its functionality with direct dependencies or a maintained alternative (e.g., a Lombok plugin → direct `compileOnly` + `annotationProcessor` dependencies).
   - **Comment out with rationale**: if the plugin provides non-essential functionality (static analysis, documentation generation) and no compatible version exists, comment out the plugin declaration and its `apply from:` line with a comment explaining why and recommending a replacement. Add to the Impact Report's "Flagged for Team Review" section.
   - **Remove entirely**: if the plugin is defined but never applied or referenced anywhere in the project.

### Completeness requirement

The scan must cover **every single plugin** in the project — including plugins with `apply false` that are applied later via `apply from:` scripts. Do not stop after finding the first few incompatible plugins. A common failure mode is catching 3 out of 4 incompatible plugins because the 4th "looked fine" without verification. Verify each one independently.

Also check the `apply from:` lines in the root `build.gradle` (Gradle) or `<pluginManagement>` and imported parent POMs (Maven) — if a plugin is incompatible, **both** the plugin declaration AND its corresponding apply/management entry must be addressed (comment out, remove, or replace).

### What counts as "incompatible"

- The plugin's published metadata declares a maximum build-tool version below the target.
- The plugin uses internal APIs removed in the new build-tool version (will fail at configuration time).
- The plugin's repository shows no release activity for over 2 years and the last release predates the target build-tool version.

### Verification

After applying all plugin changes, run build-tool configuration evaluation (e.g., `./gradlew tasks --no-daemon` or `mvn validate`). If configuration fails, identify the failing plugin and apply the next resolution action.

---

## 14. Deprecated build-tool API replacement (universal)

When the build tool is upgraded across a major version, deprecated APIs from the old version are often **removed** in the new version. Build scripts using these removed APIs will fail at configuration or execution time.

### Procedure

1. **Before applying the build-tool upgrade**, scan all build scripts for APIs deprecated in the old version that are removed in the new version — Gradle (`build.gradle`, `settings.gradle`, all files under `gradle/`, all subproject build files) or Maven (parent and child `pom.xml`, any imported build POMs).
2. **Replace each deprecated API call** with its modern equivalent. Common Gradle patterns to search for:
   - Property assignment style changes (e.g., method calls → property assignment operators).
   - Report configuration API changes (e.g., `.enabled` → `.required`, `.destination` → `.outputLocation`).
   - Archive task property changes (e.g., method-style `classifier` → property-style `archiveClassifier`).
   - Build directory references (e.g., string-interpolated `$buildDir` → the build tool's lazy directory API like `layout.buildDirectory`).
   - Task configuration method changes (e.g., eager task configuration → lazy task registration).
   Common Maven patterns (when crossing Maven 3 → 4 or bumping plugin majors):
   - Removed/renamed plugin configuration parameters (consult the plugin's release notes).
   - `<source>`/`<target>` → `<release>` on `maven-compiler-plugin`.
   - Deprecated lifecycle bindings or `maven-*-plugin` goals removed in the new major.
3. **Do not leave deprecated APIs** even if they still "work" in the target version with a warning. They will break in the next major version and create technical debt.

### Evidence requirement

For each replacement, cite the build tool's migration guide or release notes for the specific deprecation. Do not guess equivalents — verify from official documentation.

---

## 15. Container image path — verify, never fabricate (universal)

When a build file, JVM flag, or configuration references a **filesystem path inside a container image** (e.g., `/usr/lib/jvm/java-17-zulu-openjdk-jre/conf/security/java.security`), and the image is being changed as part of the upgrade:

### Rule

**Never invent a new path.** JRE installation paths differ by vendor, distribution, and packaging convention. Guessing produces runtime failures (file not found → security provider fails → application crashes at startup).

### Procedure

1. **Identify path references** — grep build files and Dockerfiles for patterns containing the old Java version segment in a filesystem path (e.g., `/java-17`, `/jdk-17`, `/jre-17`).
2. **Determine the new path** using one of these methods (in priority order):
   - **Inspect the actual image**: `docker run --rm <NEW_IMAGE> find /usr/lib/jvm -maxdepth 1 -type d` (or equivalent for the path in question).
   - **Preserve vendor naming**: if you cannot inspect the image, keep the same vendor/distribution segment and only swap the version number (e.g., `java-17-zulu-openjdk-jre` → `java-21-zulu-openjdk-jre`). This is a reasonable default when the same vendor's image is being used at a higher version.
   - **Flag for team verification**: if the base image vendor is changing (e.g., Zulu → Corretto, or a custom corporate image), add to the Impact Report's "Remaining Actions" section: `Verify path <X> exists inside <NEW_IMAGE>`.
3. **Never mix vendors** — if the existing path says "zulu" and the new image is still from the same vendor, keep "zulu" in the path. If the image vendor is changing, you cannot assume the internal directory structure matches.

### What this prevents

- Silent failure: security properties file not found → JVM falls back to defaults → FIPS/TLS/keystore misconfiguration → production incident.
- Debug difficulty: the container starts fine but crypto operations fail at runtime under specific code paths.

---

## 16. Stale artifact and dead-code cleanup (universal)

During Phase 1 discovery, the agent must identify artifacts that serve no purpose in the project. Leaving them creates confusion, maintenance burden, and occasional build failures (especially for sunset external resources).

### What to look for

1. **Dead variables** — build-file variables that are defined but never referenced anywhere in the project. Gradle: `ext { ... }` properties; Maven: custom `<properties>` keys. Search all build files and scripts for each variable/property name. If zero references exist outside the definition itself, remove it.
2. **Orphan Dockerfiles** — if the project uses Jib (or another image-building tool) as its primary container strategy, check whether any `Dockerfile` in the repository is actually referenced by CI or the build. If a Dockerfile references a drastically older Java version (e.g., Java 8 when the project is on 17+), it is almost certainly stale. Flag for removal or confirm with the team.
3. **Sunset repositories** — repository declarations pointing to services that have been shut down or deprecated (e.g., JCenter/Bintray, JFrog OSS public). Gradle `repositories { }` or Maven `<repositories>` / `<pluginRepositories>`. These cause:
   - SSL errors on fresh clones (expired certificates).
   - HTTP 404/410 errors during dependency resolution.
   - Non-deterministic builds (works from cache, fails from clean).
   
   Remove or comment out with a rationale. If the project depends on artifacts only available from that repository, flag as a blocking issue and identify an alternative source.
4. **Globally-excluded dependencies still declared** — if a dependency is both declared AND globally excluded (Gradle `all*.exclude group:` / Maven `<exclusions>` everywhere it appears), the declaration is dead code. Remove it.
5. **Commented-out legacy alternatives** — commented-out `sourceImage`, `FROM`, or dependency lines referencing very old versions that are clearly not coming back. Remove to reduce noise (these confuse future readers and the agent itself).

### Action rule — remove now, do not defer

If the agent identifies a dead variable, orphan file, sunset repository, or globally-excluded dependency during this upgrade run, it must **remove it in this PR** — not flag it as a "follow-up PR" item. Rationale:

- The agent already has full project context and has verified zero references.
- A "follow-up" that removes dead code is never prioritised by the team — the debt persists indefinitely.
- Removing dead code in the same PR as the upgrade keeps the diff self-contained and reviewable.

The only exception is when the dead artifact **might** be referenced by an external system the agent cannot verify (e.g., an orphan Dockerfile that might be used by a deployment pipeline not visible in the repo). In that case, add to the Impact Report's "Flagged for Team Review" section — but still comment it out in-place with a rationale.

### Verification

For each removal, confirm zero references exist by grepping the entire project. Record removals in the Impact Report under a "Cleanup" section so reviewers understand what was removed and why.

---

## 17. Known pitfalls (universal)

Real-world failure modes the agent must always check, regardless of the FROM→TO hop chain. These are version-agnostic patterns extracted from production migrations.

### Pitfall 1 — Gradle cache corruption on first run (Windows)
**Symptom**: `Could not move temporary workspace ... to immutable location`
**Fix**:
```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.gradle\caches\<NEW_GRADLE_VERSION>\groovy-dsl"
./gradlew clean build --no-daemon
```

### Pitfall 2 — Toolchain JDK not found (Foojay SSL on corporate network)
**Symptom**: `Some toolchain resolvers had internal failures: foojay (PKIX path building failed)`
**Cause**: Gradle tried to download the JDK; corporate SSL interception blocked it.
**Fix**: Use the JDK detection commands in the runbook Preconditions; set `JAVA_HOME` directly so Gradle bypasses Foojay.

### Pitfall 3 — Runtime ClassNotFoundException in container (BOM version split)
**Symptom**: All local tests pass; container crashes at startup.
**Cause**: Some sub-modules of a BOM family resolved to a newer version than the BOM pin.
**Fix**: Always run the BOM split check per section 1. Fetch POMs from Maven Central if the local dep tree is unavailable.

### Pitfall 4 — Import fix missed in test files
**Symptom**: Main compiles; tests fail with `package X does not exist`.
**Fix**: Always grep `src/main/java` AND every test source root together (section 6).

### Pitfall 5 — Unmocked external client builder in a partially-mocked test
**Symptom**: One test fails with `ClassNotFoundException` while siblings pass.
**Fix**: Apply the same `MockedStatic` pattern used by the other tests in the class (section 4).

### Pitfall 6 — Hardcoded JRE path not updated in container
**Symptom**: Security library or FIPS config fails to load in container.
**Fix**: Inspect the new image (`docker run --rm IMAGE ls /usr/lib/jvm/`) for the actual new path before updating. Never fabricate a path using a different vendor name than the image uses (section 15).

### Pitfall 7 — BOM split missed because local build was blocked
**Symptom**: CI passes; container crashes at startup.
**Fix**: Even when `./gradlew dependencies` cannot run locally, fetch POMs from Maven Central per section 1.

### Pitfall 8 — Incompatible plugin left active after build-tool upgrade
**Symptom**: Build fails at configuration time with `Could not create task` / `Cannot access class` / plugin class not found.
**Fix**: Every plugin must be checked for compatibility with the new build-tool version per section 13. Unmaintained plugins with no compatible version must be replaced or commented out — never left active.

### Pitfall 9 — Sunset repository causes non-deterministic build failures
**Symptom**: Build works from Gradle cache but fails on clean clone with HTTP 404, SSL errors, or timeouts.
**Fix**: Remove references to sunset/deprecated repositories (JCenter, etc.) per section 16.

### Pitfall 10 — Mockito 5 inline mock-maker warnings/failures on Java 21+
**Symptom**: Tests pass with warnings like `WARNING: A Java agent has been loaded dynamically` or `WARNING: Native access from module ... will be denied in a future release`.
**Cause**: Mockito 5's self-attach agent and deep reflection require explicit JVM permissions on Java 21+ that are currently warnings and will become errors.
**Fix**: Add the mandatory test-task JVM args (`-XX:+EnableDynamicAgentLoading`, `--add-opens java.base/java.lang=ALL-UNNAMED`, `--add-opens java.base/java.lang.reflect=ALL-UNNAMED`) per the relevant matrix file's "Test framework concerns" section.

### Pitfall 11 — PowerMock tests deleted instead of rewritten
**Symptom**: Test coverage drops sharply after the upgrade; exception-path tests for security/encryption/serialization are gone.
**Cause**: PowerMock is incompatible with modern Java; the agent (or engineer) deleted the test files instead of rewriting on Mockito 5 equivalents.
**Fix**: Use `MockedConstruction` for `whenNew(...)` patterns and `MockedStatic` for `mockStatic(...)` patterns. Deletion is acceptable only when every `@Test` in the file is already commented out — and even then, log the lost coverage as a follow-up action.

### Pitfall 12 — Wrapper scripts not regenerated after build-tool version bump
**Symptom**: Build works on the engineer's machine but fails on a fresh clone with cryptic shell errors (`syntax error near unexpected token`, `cygpath: command not found`, Windows path issues).
**Cause**: Only the wrapper properties file was edited; the wrapper scripts still come from the old build-tool version.
**Fix**: Regenerate the wrapper scripts, not just the properties file — Gradle: run `./gradlew wrapper --gradle-version=X` **twice**; Maven: run `./mvnw -N wrapper:wrapper -Dmaven=X`. See [../build-tool-matrix.md](../build-tool-matrix.md) §6.

### Pitfall 13 — Required dependency floor not yet published (multi-repo fleet)
**Symptom**: A sibling/in-house library must be bumped to a version that supports the target Java, but that version does not exist in the artifact repository (Maven Central, internal Nexus/Artifactory, CI cache) yet — the upstream repo hasn't cut a release.
**Cause**: In a fleet upgrade the libraries are upgraded before the services that consume them, so the consumer can reference a floor that is still unreleased.
**Fix**: As a **temporary, non-production** bridge, build the upstream library from source locally and consume the resulting snapshot:
1. Clone the upstream library repo and check out the upgrade branch.
2. Build + install it to the local artifact cache using the upstream repo's own build tool — Gradle: `./gradlew publishToMavenLocal`; Maven: `./mvnw clean install` (produces e.g. `1.0.0-SNAPSHOT` in `~/.m2/repository`).
3. Pin that snapshot version in the consumer **only as a placeholder**, and record it in the Impact Report as a blocking follow-up.
**Rule**: A locally-built snapshot must **never** be merged into a release branch. Flag it loudly so the consumer PR is held until the upstream release version is published, then swap the placeholder for the real version. Prefer ordering the rollout library-first (see [../conventions.md](../conventions.md) "Fleet rollout sequencing") so this bridge is rarely needed.