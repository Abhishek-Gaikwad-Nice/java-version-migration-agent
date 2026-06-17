# Toolchain Matrix — Gradle, Maven, JaCoCo, Jib Minimums by Java Target

The agent reads this file to decide what version of each build tool / plugin is required given the user's `TO_VERSION`. These thresholds depend **only** on `TO_VERSION` — they are independent of `FROM_VERSION` and of the hop chain.

The agent first detects the build tool (see [build-tool-matrix.md](build-tool-matrix.md) §1), then reads the **Gradle** or **Maven** table below accordingly. The JaCoCo and Jib tables apply to both tools (the plugin coordinate differs; the version floor does not).

The agent matches the user's `TO_VERSION` to a row in each table. If `TO_VERSION` is between rows (e.g., 19), use the next-higher row's minimum that covers it (the "minimum" column reflects "supports this Java level").

---

## Gradle minimums

| `TO_VERSION` | Minimum Gradle | Recommended Gradle | Notes |
|---|---|---|---|
| 8 | 4.10 | 6.9 | Gradle 7+ requires Java 8+ to run; OK to use newer Gradle to build Java 8 bytecode via toolchain |
| 11 | 5.0 | 6.9.x or 7.6.x | First-class Java 11 toolchain support arrived in 5.x; 6.x stabilized it |
| 17 | 7.3 | 7.6.x or 8.5+ | 7.3 added preview Java 17 support; 7.5+ stable; 8.x has best support |
| 19 | 7.6 | 8.5 | Same Gradle line as 17 generally works |
| 20 | 8.1 | 8.5 | |
| 21 | 8.5 | 8.10.2 or newer | First-class Java 21 toolchain support |
| 22 | 8.7 | 8.10.2 | |
| 23 | 8.10 | 8.11+ | |
| 24 | 8.12 | 8.13+ | |
| 25 | 8.14 | 8.14 or newer | Java 25 LTS — verify current latest Gradle |

When `TO_VERSION` is **strictly higher** than the rows above, recommend the latest Gradle release available at run time. The agent should fetch https://services.gradle.org/distributions/ if uncertain.

---

## JaCoCo minimums (test coverage)

| `TO_VERSION` | Minimum JaCoCo `toolVersion` | Reason |
|---|---|---|
| 8 | 0.8.0 | (baseline) |
| 11 | 0.8.2 | Bytecode parsing for Java 11 |
| 17 | 0.8.7 | Sealed classes bytecode support |
| 21 | 0.8.11 | Java 21 bytecode support via updated ASM |
| 22 | 0.8.12 | |
| 23 | 0.8.12 | |
| 24 | 0.8.13 | (verify current — JaCoCo updates trail Java releases by a few months) |
| 25 | 0.8.13 | (verify current) |

If the project does not use JaCoCo at all, this entire matrix is skipped.

---

## Jib plugin minimums (container builds)

| `TO_VERSION` | Minimum Jib plugin | Reason |
|---|---|---|
| 8–11 | 2.8.0 | (baseline) |
| 17 | 3.2.1 | Gradle compatibility and Java 17 base images |
| 21 | 3.4.0 | Java 21 base image manifest support (3.4.3+ recommended for stability) |
| 22 | 3.4.3 | |
| 23 | 3.4.4 | (verify current) |
| 24 | 3.4.4 | (verify current) |
| 25 | Latest available | (verify current) |

If the project uses Jib for both Maven and Gradle, the same minimums apply — the Maven plugin coordinate is `com.google.cloud.tools:jib-maven-plugin`.

---

## Maven minimums

Applies when the detected build tool is Maven. The agent updates the Maven wrapper (`./mvnw -N wrapper:wrapper -Dmaven=<RECOMMENDED>`) and the companion plugins below.

| `TO_VERSION` | Minimum Maven | Recommended Maven | Notes |
|---|---|---|---|
| 8 | 3.3 | 3.8.x | |
| 11 | 3.5.0 | 3.8.x | |
| 17 | 3.8.1 | 3.8.8 or 3.9.x | First-class Java 17 build support |
| 21 | 3.9.0 | 3.9.6 or newer | |
| 22 | 3.9.0 | 3.9.6+ | |
| 23 | 3.9.4 | 3.9.9+ | (verify current) |
| 24 | 3.9.6 | 3.9.9+ | (verify current) |
| 25 | 3.9.6 | latest 3.9.x or 4.x | Java 25 LTS — verify current latest Maven |

Companion plugins to bump alongside Maven (these are the ones that most often block a Java upgrade):

| Plugin | Min for Java 17 | Min for Java 21 | Min for Java 25 |
|---|---|---|---|
| `maven-compiler-plugin` | 3.10.0 | 3.11.0 | 3.13.0+ |
| `maven-surefire-plugin` | 3.0.0 | 3.2.5 | 3.3+ |
| `maven-failsafe-plugin` | 3.0.0 | 3.2.5 | 3.3+ |
| `maven-shade-plugin` | 3.4.0 | 3.5.0 | 3.6.0+ |
| `maven-enforcer-plugin` | 3.1.0 | 3.4.0 | 3.5+ |

When the project inherits from a **corporate/platform parent POM**, the parent typically pins these plugin versions centrally — upgrade the parent POM version first (see [build-tool-matrix.md](build-tool-matrix.md) §4, parent-POM-first rule) and only override a child when necessary.

When `TO_VERSION` is **strictly higher** than the rows above, recommend the latest stable Maven release available at run time. Verify against https://maven.apache.org/download.cgi if uncertain.

---

## How the runbook uses this file

When applying **Phase 3 (Toolchain Upgrade)**, the agent:

1. Reads this file and detects the build tool ([build-tool-matrix.md](build-tool-matrix.md) §1).
2. **Gradle:** looks up `TO_VERSION` in the **Gradle** table → applies the *recommended* version to the wrapper via `./gradlew wrapper --gradle-version=<RECOMMENDED>`. **Maven:** looks up `TO_VERSION` in the **Maven** table → updates the wrapper via `./mvnw -N wrapper:wrapper -Dmaven=<RECOMMENDED>` and bumps the companion compiler/surefire/failsafe plugins. Falls back to minimum if recommended is unreleased.
3. If JaCoCo is present, looks up `TO_VERSION` in the **JaCoCo** table → updates the version (Gradle `jacoco { toolVersion }` / Maven `jacoco-maven-plugin`). Does not downgrade.
4. If Jib is present, looks up `TO_VERSION` in the **Jib** table → updates the plugin version (Gradle `com.google.cloud.tools.jib` / Maven `jib-maven-plugin`).
5. If the project's current values are already >= the minimums in this file, **do not modify them** — the user may have intentionally pinned newer versions.

## Updating this file

When a new Java release ships:

1. Add a row to the Gradle table once the first Gradle version with toolchain support is released.
2. Add a row to the Maven table once a Maven release (and `maven-compiler-plugin` version) advertising support for the new Java release lands.
3. Add a row to JaCoCo once a release advertising support for the new Java bytecode lands.
4. Add a row to Jib once a release ships with the new Java base image manifest support.
5. Bump the "recommended" cells of older rows opportunistically as new stable releases land.

This file is owned by Platform Engineering. PR with the source URL of any version claim you add (e.g., link to the Gradle release notes or the JaCoCo changelog entry).
