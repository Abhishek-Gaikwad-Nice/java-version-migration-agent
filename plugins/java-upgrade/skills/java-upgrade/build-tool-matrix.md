# Build-Tool Matrix — Gradle vs Maven Abstraction

> The runbook and the universal patterns in [compatibility/_common.md](compatibility/_common.md) are written in **build-tool-neutral** language. This file is the single place that maps each neutral concept to the concrete Gradle **and** Maven realization.
>
> The agent detects the build tool in Phase 1, then resolves every build-tool-specific operation through the tables below. Adding a third build tool later (e.g., Bazel, sbt) means adding one column here — the runbook does not change.

---

## 1. Build-tool detection

Detect the build tool from the files present at the repo root (and recursively for multi-module). If **both** a Gradle and a Maven build exist, ask the user which one is authoritative; never edit both.

| Build tool | Primary marker files | Wrapper | Module/aggregator file |
|---|---|---|---|
| **Gradle** | `build.gradle`, `build.gradle.kts` | `gradlew`, `gradlew.bat`, `gradle/wrapper/gradle-wrapper.properties` | `settings.gradle(.kts)` lists subprojects |
| **Maven** | `pom.xml` | `mvnw`, `mvnw.cmd`, `.mvn/wrapper/maven-wrapper.properties` | parent `pom.xml` with `<modules>` |

If neither marker is present, stop and report — this agent upgrades Gradle and Maven projects only.

---

## 2. Operation lookup table

Every command the runbook issues is expressed neutrally (left column). Resolve it to the row for the detected build tool.

| Neutral operation | Gradle | Maven |
|---|---|---|
| **Print tool version** | `./gradlew --version` | `./mvnw --version` |
| **Compile main only** | `./gradlew clean compileJava --no-daemon` | `./mvnw -q clean compile` |
| **Compile main + test (no run)** | `./gradlew clean build -x test --no-daemon` | `./mvnw -q clean test-compile` |
| **Full build + tests** | `./gradlew clean build --no-daemon` | `./mvnw clean install` |
| **Resolve dependency tree** | `./gradlew dependencies --configuration runtimeClasspath --no-daemon` | `./mvnw dependency:tree -Dverbose` |
| **Evaluate configuration (plugin sanity)** | `./gradlew tasks --no-daemon` | `./mvnw validate` |
| **List effective settings** | `./gradlew properties --no-daemon` | `./mvnw help:effective-pom` |
| **Build container image (if Jib)** | `./gradlew jib ... --no-daemon` | `./mvnw com.google.cloud.tools:jib-maven-plugin:build ...` |

If a wrapper is absent, fall back to the system tool (`gradle` / `mvn`) and flag in the Impact Report that no wrapper is committed (a wrapper should be added for reproducible builds).

---

## 3. Key file & location map

| Neutral concept | Gradle | Maven |
|---|---|---|
| **Root build file** | `build.gradle` / `build.gradle.kts` | `pom.xml` |
| **Submodule build file** | `<module>/build.gradle(.kts)` | `<module>/pom.xml` |
| **Settings / aggregator** | `settings.gradle(.kts)` | parent `pom.xml` `<modules>` |
| **Properties file** | `gradle.properties` | `pom.xml` `<properties>` block (or `.mvn/maven.config`) |
| **Build output directory** | `build/` | `target/` |
| **Unit test results (XML)** | `build/test-results/test/*.xml` | `target/surefire-reports/TEST-*.xml` |
| **Integration test results (XML)** | `build/test-results/<root>/*.xml` | `target/failsafe-reports/TEST-*.xml` |
| **Extra source roots** | `sourceSets { ... }` in build file | `build-helper-maven-plugin` `<sources>` or `src/it/java` (failsafe) |
| **Wrapper distribution pin** | `gradle/wrapper/gradle-wrapper.properties` | `.mvn/wrapper/maven-wrapper.properties` |

Note: `src/main/java`, `src/test/java`, and standard package layout are identical between Gradle and Maven, so every source grep in `_common.md` applies unchanged to both.

---

## 4. Java version declaration

This is the central edit of Phase 3.2. The neutral instruction is *"set the Java language/release level to `TO_VERSION` everywhere it is declared."*

### Gradle — preferred form (Toolchain API)

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(<TO_VERSION>)
    }
}
```

Remove now-redundant `sourceCompatibility` / `targetCompatibility` lines. Apply to every module's build file.

Also update any `gradle.properties` keys (`javaVersion`, `javaSourceCompatibility`, …) and `ext { javaVersion = JavaVersion.VERSION_XX }` blocks.

### Maven — preferred form (`<release>`)

Set the release level on the parent POM `<properties>` so every child inherits it:

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
</properties>
```

`<maven.compiler.release>` supersedes the older pair:

```xml
<!-- legacy form — replace with maven.compiler.release -->
<maven.compiler.source>17</maven.compiler.source>
<maven.compiler.target>17</maven.compiler.target>
```

If the project configures the compiler plugin explicitly, set `<release>` there too and remove `<source>`/`<target>`:

```xml
<plugin>
  <groupId>org.apache.maven.plugins</groupId>
  <artifactId>maven-compiler-plugin</artifactId>
  <configuration>
    <release>21</release>
  </configuration>
</plugin>
```

**Parent-POM-first rule (Maven):** in multi-module reactors and corporate platform-parent setups, the Java level and dependency/plugin management almost always live in the parent POM. Update the parent POM first; child modules inherit. Only set a child override when the child genuinely needs to differ (rare — flag it).

### Project-wide search (both tools)

Run the parameterized grep from runbook Phase 3.2 to catch every stray reference (`gradle.properties`, `pom.xml`, `ext` blocks, CI YAML, `*.properties`). Missing one causes build/runtime version drift.

---

## 5. Dependency & plugin declaration shapes

| Neutral concept | Gradle | Maven |
|---|---|---|
| **Explicit version pin** | `implementation 'g:a:1.2.3'` | `<dependency><version>1.2.3</version></dependency>` |
| **BOM import** | `implementation platform('g:bom:V')` | `<dependencyManagement>` + `<scope>import</scope>` |
| **Remove pin (let BOM manage)** | delete the `:version` from the coordinate | delete the `<version>` element from the dependency |
| **Plugin declaration** | `plugins { id 'x' version 'V' }` / `apply false` | `<build><plugins><plugin>` / `<pluginManagement>` |
| **Test JVM args** | `test { jvmArgs '...' }` | `maven-surefire-plugin` `<argLine>` (and failsafe for IT) |
| **Annotation processor** | `annotationProcessor 'g:a:V'` | `maven-compiler-plugin` `<annotationProcessorPaths>` |

All universal rules in `_common.md` (BOM split detection §1, BOM-managed-preference §11, plugin compat scan §13, deprecated API replacement §14, dead-code cleanup §16) apply to **both** tools — only the declaration syntax differs, and it is mapped here.

---

## 6. Wrapper regeneration

A version bump must regenerate the **wrapper scripts**, not only the properties pin. (See `_common.md` §17, Pitfall 12.)

### Gradle

```bash
./gradlew wrapper --gradle-version=<RECOMMENDED> --distribution-type=bin
./gradlew wrapper --gradle-version=<RECOMMENDED> --distribution-type=bin
```

Run twice: first downloads the distribution, second regenerates `gradlew`, `gradlew.bat`, and `gradle-wrapper.jar`.

### Maven

```bash
./mvnw -N wrapper:wrapper -Dmaven=<RECOMMENDED_MAVEN_VERSION>
```

This regenerates `mvnw`, `mvnw.cmd`, and `.mvn/wrapper/maven-wrapper.properties`. If no wrapper exists yet, generate one:

```bash
mvn -N wrapper:wrapper -Dmaven=<RECOMMENDED_MAVEN_VERSION>
```

Verify after either tool: the wrapper scripts changed on disk, the properties file points to the new version, and the "print tool version" command reports it.

---

## 7. Build directory / test-results parsing

Phase 8.3 aggregates test results. Use the location for the detected build tool from §3.

### Gradle (`build/test-results/test/*.xml`)

```powershell
Get-ChildItem "build/test-results/test/*.xml" | ForEach-Object { [xml]$x = Get-Content $_; $x.testsuite } |
  Measure-Object -Property tests,failures,errors -Sum | Select-Object Property, Sum
```

### Maven (`target/surefire-reports/TEST-*.xml`)

```powershell
Get-ChildItem "target/surefire-reports/TEST-*.xml" -Recurse | ForEach-Object { [xml]$x = Get-Content $_; $x.testsuite } |
  Measure-Object -Property tests,failures,errors -Sum | Select-Object Property, Sum
```

For multi-module Maven, recurse every module's `target/surefire-reports/` (and `target/failsafe-reports/` for integration tests).

---

## 8. How the runbook uses this file

1. **Preconditions** — detect the build tool (§1); confirm the wrapper and tool-version command succeed.
2. **Phase 1 (Discovery)** — read the build files named in §3; enumerate plugins/dependencies using the shapes in §5.
3. **Phase 3 (Toolchain)** — regenerate the wrapper (§6); set the Java level (§4); look up the tool's minimum version in [toolchain-matrix.md](toolchain-matrix.md).
4. **Phase 4 (Dependencies)** — apply pin/BOM edits using the §5 shapes; resolve splits with the §2 dependency-tree command.
5. **Phase 8 (Validation)** — run the §2 full-build command; parse results from the §7 location.

## Updating this file

When adding a new build tool, add a column to every table here and a row to the detection table in §1. Do not scatter build-tool conditionals through the runbook or `_common.md` — they must stay neutral and defer to this file.
