# Java 17 → 21 Compatibility Matrix

Covers all breaking changes introduced in Java 18, 19, 20, and 21. Apply this matrix whenever the hop chain includes a transition from Java 17 to Java 21 or beyond.

> **Apply [_common.md](_common.md) findings together with this file.**

This matrix is the most battle-tested in this repository — the workflow has been validated end-to-end on real production services across this hop.

---

## 1. Removed JDK APIs / Standard library packages

| Package / Class | Status | Replacement |
|---|---|---|
| `SecurityManager` — `java.lang.SecurityManager` | **Throws `UnsupportedOperationException`** at runtime in 21 when invoked. Class still present (deprecated for removal). | No JDK replacement. Permission checks must live outside the JVM. |
| `Thread.stop()` | Throws `UnsupportedOperationException` unconditionally in 21 | Use cooperative cancellation (`Thread.interrupt()` + a volatile boolean flag) |
| `Thread.suspend()` | Throws `UnsupportedOperationException` unconditionally in 21 | No replacement; redesign |
| `Thread.resume()` | Throws `UnsupportedOperationException` unconditionally in 21 | No replacement; redesign |
| `finalize()` and `Finalizer` | Further degraded — flagged for removal | Use `try-with-resources` and `Cleaner` |
| `java.lang.Compiler` | Removed in 21 | No replacement (was a no-op stub anyway) |
| 32-bit x86 Windows port | Removed in 21 | (deployment-only) |
| `javax.lang.model.SourceVersion.RELEASE_*` for ancient versions | Some removed | Use the current version constant |

### Grep patterns

```
grep -rn "java\.lang\.SecurityManager\|System\.setSecurityManager\|System\.getSecurityManager" src/main/java src/test/java
grep -rn "Thread\.stop\|Thread\.suspend\|Thread\.resume"                                       src/main/java src/test/java
grep -rn "\.finalize()\|extends Finalizer"                                                     src/main/java src/test/java
grep -rn "java\.lang\.Compiler"                                                                src/main/java src/test/java
```

---

## 2. Behavior changes

| Change | Effective since | Risk |
|---|---|---|
| `SecurityManager` operations throw | Java 21 | Any runtime call to `System.setSecurityManager(non-null)` or to `SecurityManager.check*` from custom code fails. |
| `Thread.stop/suspend/resume` throw unconditionally | Java 21 | Was deprecated for decades; finally enforced. |
| Default `Random.nextLong()` algorithm changed | Java 21 | New `RandomGenerator` is the modern API; legacy `Random` still works. |
| Virtual threads GA | Java 21 | Opt-in feature. Code using `Thread.ofVirtual()` or `Executors.newVirtualThreadPerTaskExecutor()` only runs on 21+. Not a breaking change — adoption decision. |
| Sequenced collections interfaces | Java 21 | `List.getFirst()`, `Deque.reversed()`, `LinkedHashMap.firstEntry()` etc. added. Backward compatible. |
| Pattern matching for `switch` GA | Java 21 | Opt-in. |
| Record patterns GA | Java 21 | Opt-in. |
| Generational ZGC | Java 21 | Behaviour change for tuned heap configurations using `-XX:+UseZGC` |
| `-XX:+UseG1GC` heap region size auto-tuning | Java 18+ | Manual heap region overrides may now be sub-optimal. |
| `String.indent()` / `String.formatted()` behavior | Stable from 15 (catch-up) | If still on 17 transitioning, these were preview/incubating earlier. |
| Default character set on Windows | Java 18 (JEP 400) | Defaults to UTF-8 unless overridden via `-Dfile.encoding`. Filesystem and console code may need encoding awareness. |

---

## 3. Library version floors

| Library | Minimum version for Java 21 |
|---|---|
| Gradle | See [../toolchain-matrix.md](../toolchain-matrix.md) |
| Maven | 3.9.0 |
| Lombok | 1.18.30 (1.18.32+ recommended) |
| Mockito | 5.0.0 (5.7+ recommended for full stability) |
| ByteBuddy | 1.14.0 (1.14.10+ recommended) |
| ASM | 9.6 |
| JaCoCo | 0.8.11 (0.8.12+ recommended) |
| Jib plugin | 3.4.0 (3.4.3+ recommended) |
| Spring Boot | 3.2.0 |
| Spring Framework | 6.1 |
| Jackson | 2.16 |
| Hibernate ORM | 6.3 |
| Apache HttpClient 5 | 5.2.3 |
| Micrometer | 1.12 (1.13+ if Prometheus registry is used — see renames) |
| Kafka clients | 3.6 (3.7+ recommended) |
| Kafka Streams | 3.6 (caution with virtual threads — Kafka Streams manages its own threads) |
| Groovy | 4.0.15 |
| Kotlin | 1.9.0 (use JVM target 21) |
| Maven Surefire / Failsafe | 3.2.5 |
| Gradle Shadow plugin | 8.1.1 |

---

## 4. Library package renames / artifact moves

| Old | New | Notes |
|---|---|---|
| `io.micrometer.prometheus.*` (micrometer-registry-prometheus < 1.13) | `io.micrometer.prometheusmetrics.*` (1.13+) | **Hard removal** in 1.13 — compile error, not a warning. Frequently missed in test files. |
| `com.fasterxml.jackson.module:jackson-module-afterburner` | `com.fasterxml.jackson.module:jackson-module-blackbird` | Afterburner uses `sun.misc.Unsafe`; Blackbird is the Java 9+ replacement with same API surface |
| `org.mockito:mockito-inline` | (built into `org.mockito:mockito-core` in Mockito 5) | The artifact is **removed** in Mockito 5. Dependency resolution fails until the line is deleted. |

### Grep patterns

```
grep -rn "io\.micrometer\.prometheus\."          src/main/java src/test/java
grep -rn "jackson-module-afterburner\|AfterburnerModule" src/main/java src/test/java build.gradle build.gradle.kts pom.xml
grep -rn "mockito-inline"                        build.gradle build.gradle.kts pom.xml
```

---

## 5. JVM flag changes

| Flag | Status in Java 21 |
|---|---|
| `-Xdebug` | Logs a startup warning. No-op since Java 5. Remove from all JVM flag lists. |
| `-Xrunjdwp` | Replaced by `-agentlib:jdwp=...` — old form logs warnings |
| `-XX:+UseConcMarkSweepGC` | Removed in 14 — if still present, fails to start |
| `--illegal-access=*` | Completely ignored in 17+ — silently drop |
| `-XX:+UseBiasedLocking` | Removed in 21 — fails to start if present |
| `-XX:+PrintGCDetails` and old GC log family | Removed long ago — use `-Xlog:gc*` |
| `-Xverify:none` | Deprecated in 13, removed in 21 |

The agent must scan Jib JVM flags, Dockerfile `JAVA_OPTS` / `JAVA_TOOL_OPTIONS`, and `gradle.properties` `org.gradle.jvmargs` for any of these.

---

## 6. Test framework concerns

- **Mockito**: 4.x mostly works but with warnings. **5.x is required for fully clean Java 21 mocking** (especially when using `MockedStatic`).
- **`mockito-inline` artifact**: Must be deleted from dependencies when upgrading to Mockito 5. The functionality is built into `mockito-core` 5.x. Resolution fails otherwise.
- **ByteBuddy**: 1.14+ required — Mockito's bytecode engine must support Java 21 class file format.
- **PowerMock**: Effectively unsupported on Java 21. See the **PowerMock migration rule** below — do not silently delete PowerMock test files.
- **JUnit 5**: 5.10+ for stable Java 21.
- **JUnit 4**: Continues to work via JUnit Vintage Engine.
- **Spock**: 2.4 (Groovy 4 based) for Java 21.
- **Test mock completeness**: this hop frequently surfaces tests that build real external clients (cloud SDKs, HTTP clients) without `MockedStatic` — they fail when transitive classpaths shift. See [_common.md](_common.md) section 4.
- **Virtual threads in tests**: If tests pin Kafka Streams, do NOT enable virtual threads at the executor level — Kafka Streams owns its threading model.

### 6.1 — Mandatory test-task JVM args for Mockito 5 on Java 21

When Mockito 5.x is on the test classpath and `TO_VERSION` is 21 or higher, the agent **must** add the following JVM arguments to every test task. Without them, Mockito's inline mock-maker emits noisy warnings today and will fail outright on a future JVM release (the JDK is progressively restricting dynamic agent attachment and deep reflection).

**Gradle (`build.gradle` / `build.gradle.kts`):**

```groovy
test {
  jvmArgs '-XX:+EnableDynamicAgentLoading',
          '--add-opens', 'java.base/java.lang=ALL-UNNAMED',
          '--add-opens', 'java.base/java.lang.reflect=ALL-UNNAMED'
}
```

Apply to every test source set (`test`, `integrationTest`, any custom `*Test` task). For multi-module projects, apply per-module or in a shared `subprojects { }` block. Maven equivalent goes into `maven-surefire-plugin` / `maven-failsafe-plugin` `<argLine>`.

Why each flag matters:

| Flag | Purpose |
|---|---|
| `-XX:+EnableDynamicAgentLoading` | Suppresses the JDK warning when Mockito's inline mock-maker attaches its self-attach agent at runtime. The warning becomes a fatal error in a future JVM release. |
| `--add-opens java.base/java.lang=ALL-UNNAMED` | Required for Mockito to mock final classes and override `final` method behaviour via deep reflection. |
| `--add-opens java.base/java.lang.reflect=ALL-UNNAMED` | Required by ByteBuddy for class re-definition under stricter Java 21+ encapsulation. |

The agent must not skip this rule even if the test suite currently passes — the warnings exist and the fragility is real.

### 6.2 — PowerMock migration: rewrite, do not delete

PowerMock 1.x and 2.x are incompatible with Java 11+ in any practical sense (PowerMock relies on bytecode patching APIs that are encapsulated from Java 9 onwards). When the agent finds PowerMock dependencies and PowerMock-using test files, the default action is **rewrite using Mockito 5's modern equivalents** — not delete the test files.

The transformation is deterministic:

| PowerMock pattern | Mockito 5 replacement |
|---|---|
| `PowerMockito.whenNew(X.class).withAnyArguments().thenReturn(mock)` | `try (MockedConstruction<X> mc = Mockito.mockConstruction(X.class, (m, ctx) -> { ... })) { ... }` |
| `PowerMockito.mockStatic(X.class)` + `PowerMockito.when(X.staticMethod()).thenReturn(...)` | `try (MockedStatic<X> ms = Mockito.mockStatic(X.class)) { ms.when(() -> X.staticMethod()).thenReturn(...); ... }` |
| `@RunWith(PowerMockRunner.class)` + `@PrepareForTest({...})` | Remove both annotations. Wrap the PowerMock-replaced calls in try-with-resources `MockedStatic` / `MockedConstruction` blocks instead. |
| `PowerMockito.field(SomeClass.class, "PRIVATE_FIELD").set(...)` | Prefer refactoring to dependency injection. Otherwise use `java.lang.reflect.Field` directly or a tiny reflection helper. |
| `PowerMockito.verifyNew(X.class)` | `assertEquals(1, mockedConstruction.constructed().size())` and assert on the captured instance. |

**When is deletion acceptable?** Only when **every** `@Test` annotation in the file is already commented out (the test has been dead for some time and is not being run by anyone). Even then, the agent must:

1. Confirm zero references to the file's test methods from any other test or test runner config.
2. Note the deletion in the Impact Report with a one-line justification.
3. List the lost coverage in the "Remaining Actions" section as a follow-up so the team can decide whether to rewrite later.

**Why this matters:** test code is still production code — it represents knowledge about exception paths, edge cases, and behavioural expectations. Deleting test files because the test framework is incompatible throws that knowledge away. Mockito 5 has direct, well-documented replacements for every common PowerMock pattern; the agent should use them.

---

## 7. Modernization opportunities (report-only)

For Phase 10. Do not auto-apply.

| Pattern | Improvement | Available |
|---|---|---|
| `.collect(Collectors.toList())` | `.toList()` (unmodifiable) | Java 16 (catch-up) |
| `list.get(0)` / `list.get(list.size()-1)` | `list.getFirst()` / `list.getLast()` | Java 21 |
| Multi-branch `if-else` on type | Pattern matching `switch` | Java 21 |
| Destructure record into local variables | Record patterns | Java 21 |
| `LinkedHashMap` first/last access via iterator | `firstEntry()` / `lastEntry()` / `pollFirstEntry()` | Java 21 |
| Manual thread pool for I/O-bound tasks | Virtual threads (carefully — see warning below) | Java 21 |

**Virtual threads warning**: Flag as HIGH RISK if the service uses Kafka Streams, has heavy `synchronized` blocks (pinning), or uses thread-local heavy frameworks. Virtual threads are a runtime-behaviour change, not just a syntax change.
