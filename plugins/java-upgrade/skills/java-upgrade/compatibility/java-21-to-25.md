# Java 21 → 25 Compatibility Matrix

Covers all breaking changes introduced in Java 22, 23, 24, and 25. Apply this matrix whenever the hop chain includes a transition from Java 21 to Java 25.

> **Apply [_common.md](_common.md) findings together with this file.**

> **Stability note**: this matrix targets Java 25 (LTS, released September 2025). Java 23 and 24 were short-lived intermediate releases — entries here that mention "deprecated in 23/24" describe the trajectory; the agent should **verify against current release notes** for the exact target the user picks within this range.

---

## 1. Removed JDK APIs / Standard library packages

| Package / Class | Status | Replacement |
|---|---|---|
| `SecurityManager` and all `java.security.Policy` machinery | **Permanently degraded** in 24+; calls effectively no-op or throw | No JDK replacement — permission checks belong outside the JVM |
| `Subject.doAs` / `Subject.getSubject` | Permanently throw in 24 unless `-Djava.security.manager=allow` opted in | Use `Subject.callAs` (added in 18 as preview, GA in 23+) |
| `java.lang.ref.Reference.refersTo(null)` legacy semantics | Behavior tightened | (Code already passing non-null should be unaffected) |
| `finalize()` / `Object.finalize()` | Method itself **removed for `Object`** in 21 (already), still present but no-op overrides allowed; further degraded each release | Use `Cleaner` + `try-with-resources` |
| `Locale` legacy 3-letter language codes (`iw`, `ji`, `in`) | Normalized to canonical (`he`, `yi`, `id`) | If your code compares language codes literally, switch to `Locale.LanguageRange` or canonical codes |
| Sun-internal `sun.security.*` non-public APIs | Increasingly inaccessible without explicit `--add-opens` | Migrate to standard `java.security.*` APIs |

### Grep patterns

```
grep -rn "java\.lang\.SecurityManager\|System\.setSecurityManager\|System\.getSecurityManager" src/main/java src/test/java
grep -rn "javax\.security\.auth\.Subject\.doAs\|Subject\.getSubject"                            src/main/java src/test/java
grep -rn "sun\.security\."                                                                      src/main/java src/test/java
grep -rn "\.finalize()"                                                                         src/main/java src/test/java
```

---

## 2. Behavior changes

| Change | Effective since | Risk |
|---|---|---|
| Permanently disabling the Security Manager | Java 24 | Apps that opted in via `-Djava.security.manager=allow` see a deprecation warning; in a future release the flag itself is removed |
| Stricter encapsulation enforcement | Java 22+ | Even `--add-opens` may need more explicit qualifiers for transitive reflection |
| Module imports (preview) | Java 23+ | Opt-in language feature; no breaking change |
| Compact source files / instance main methods (preview) | Java 21 preview, GA path in 25 | Opt-in language feature |
| `String.format` performance improvements | Java 22+ | Backward compatible |
| ZGC: only generational mode supported | Java 23 | If using `-XX:+UseZGC` without `-XX:+ZGenerational`, behavior changes to generational by default in 23+; legacy non-generational removed |
| `-XX:+UseShenandoahGC` continues to be supported | through 25 | (no change, just confirming) |
| Foreign Function & Memory API (FFM) GA | Java 22 | Apps still using `sun.misc.Unsafe` for off-heap memory should migrate. Unsafe is on the path to removal. |
| `java.util.zip.ZipInputStream` stricter on malformed entries | Java 22+ | May surface latent bugs in code reading untrusted ZIPs |
| Default JVM stack size on some platforms | Tweaked across 22–24 | Code with deep recursion may need explicit `-Xss` tuning |
| Markdown in Javadoc | Java 23+ | Tooling-only; no runtime impact |

---

## 3. Library version floors

> Java 25 was released Sept 2025. As ecosystem support is still maturing in mid-2026, **verify the current stable version** of each library against its release notes before pinning. The floors below reflect what supports Java 25 as of June 2026.

| Library | Minimum version for Java 25 |
|---|---|
| Gradle | See [../toolchain-matrix.md](../toolchain-matrix.md) |
| Maven | 3.9.6 |
| Lombok | 1.18.34 (verify current) |
| Mockito | 5.12 (verify current) |
| ByteBuddy | 1.15 (verify current) |
| ASM | 9.7 |
| JaCoCo | 0.8.13 (verify current — older versions cannot parse Java 25 bytecode) |
| Jib plugin | 3.4.4 (verify current) |
| Spring Boot | 3.4 (verify current — Spring Boot 3.4+ supports Java 25 baseline) |
| Spring Framework | 6.2 |
| Jackson | 2.18 |
| Hibernate ORM | 6.6 |
| Apache HttpClient 5 | 5.4 |
| Micrometer | 1.14 |
| Kafka clients | 3.8 |
| Groovy | 4.0.21 |
| Kotlin | 2.0 (use JVM target 25 once supported by Kotlin compiler) |
| Maven Surefire / Failsafe | 3.3 |
| Gradle Shadow plugin | 9.0 |

**The agent must verify each floor above against Maven Central / vendor release notes for the actual library used.** These are starting estimates, not authoritative pins.

---

## 4. Library package renames / artifact moves

No widespread renames in this hop comparable to the Micrometer `prometheus → prometheusmetrics` move in 17→21. Most ecosystem churn in this window is internal optimization, not API rearrangement.

That said, if the project is also adopting:

- **Spring Boot 3.4 from 3.2/3.3** — review Spring's own migration guide for incremental changes (mostly internal).
- **Hibernate 6.5/6.6 from 6.3/6.4** — review JPA query handling changes.

These are not Java-25-mandated; they are co-occurring ecosystem moves to flag in the Impact Report.

---

## 5. JVM flag changes

| Flag | Status in Java 25 |
|---|---|
| `-XX:+UseZGC` (non-generational) | Removed in 23 — only `-XX:+ZGenerational` mode exists. If old flag combos present, fails to start. |
| `-Djava.security.manager=allow` | Deprecated for removal — emits warning at startup |
| `-XX:SoftRefLRUPolicyMSPerMB` defaults | Tweaked — may affect GC pause profiles |
| `-XX:+UseParallelOldGC` | Removed in 22 |
| `-XX:+AlwaysLockClassLoader` | Removed in 22 |
| Various `-XX:+Trace*` flags | Removed in favor of `-Xlog:` unified logging |

Scan Jib JVM flags, Dockerfile `JAVA_OPTS`, and `gradle.properties` for any of these.

---

## 6. Test framework concerns

- **Mockito**: 5.12+ for Java 25 (verify current). Earlier 5.x versions may have ByteBuddy class-format gaps.
- **ByteBuddy**: 1.15+ for Java 25 class format.
- **JUnit 5**: 5.11+ for Java 25 stability.
- **TestNG**: 7.10+ for Java 25.
- **Surefire/Failsafe**: 3.3+ for Java 25.
- **Test JVM `--add-opens`**: Stricter encapsulation may require additional `--add-opens` for tests that use deep reflection (e.g., to inspect private fields with PowerMock-like patterns). Recommend refactoring such tests rather than expanding `--add-opens` indefinitely.
- **Test execution under virtual threads**: JUnit 5.10+ supports `@Execution(CONCURRENT)` with virtual threads — only relevant when the project opts in.

---

## 7. Modernization opportunities (report-only)

For Phase 10. Do not auto-apply. These are **preview features** in some releases — verify GA status against the actual target version before recommending.

| Pattern | Improvement | Available |
|---|---|---|
| Top-level `main` in scripts | Compact source files + instance main methods | Preview through 24, GA candidate 25 |
| Verbose package imports | Module imports (`import module java.base`) | Preview from 23+ |
| Off-heap memory via `sun.misc.Unsafe` or `ByteBuffer.allocateDirect` | Foreign Function & Memory API (`java.lang.foreign`) | GA in 22 |
| Manual scoped variable propagation | Scoped values (`ScopedValue<T>`) | Preview through 24; verify GA in 25 |
| Structured concurrency with custom executor wiring | `StructuredTaskScope` | Preview; verify GA status |
| Manual `IntStream.range` for matrix work | Vector API (`jdk.incubator.vector`) | Incubator — production use cautiously |

When any of these are flagged, the agent must check the actual JEP status for the target version and report whether the feature is GA, preview (requires `--enable-preview`), or incubating.
