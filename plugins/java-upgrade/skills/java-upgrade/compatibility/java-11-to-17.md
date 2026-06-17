# Java 11 → 17 Compatibility Matrix

Covers all breaking changes introduced in Java 12, 13, 14, 15, 16, and 17. Apply this matrix whenever the hop chain includes a transition from Java 11 to Java 17 or beyond.

> **Apply [_common.md](_common.md) findings together with this file.**

---

## 1. Removed JDK APIs / Standard library packages

| Package / Class | Status | Replacement |
|---|---|---|
| Nashorn JavaScript engine — `jdk.nashorn.*`, `javax.script.ScriptEngine("nashorn")` | Removed in 15 | GraalVM JavaScript, or a different scripting engine |
| RMI Activation — `java.rmi.activation.*` | Removed in 17 | No JDK replacement (rarely used) |
| Solaris/SPARC ports | Removed in 15 | (deployment-only concern; not source) |
| Pack200 / `pack200`, `unpack200` tools | Removed in 14 | Use standard JAR compression |
| Telia AB CA root cert | Removed in 12 | (truststore-only; affects servers expecting it) |
| `Applet` API — `java.applet.*` | Deprecated for removal since 9, **still present** in 17 but unsupported | Migrate off (no replacement; applets are dead) |
| Concurrent Mark Sweep GC (`-XX:+UseConcMarkSweepGC`) | Removed in 14 | Use G1 (default) or ZGC |
| `SecurityManager` — `java.lang.SecurityManager` | **Deprecated for removal** in 17 | Plan migration; no JDK replacement (custom permission checks must be moved out of the JVM layer) |
| `Subject.doAs`, `Subject.getSubject` | Deprecated for removal in 17 | Use `Subject.callAs` going forward (added in 18, GA in later) |

### Grep patterns

```
grep -rn "jdk\.nashorn\."                           src/main/java src/test/java
grep -rn "java\.rmi\.activation\."                  src/main/java src/test/java
grep -rn "java\.applet\."                           src/main/java src/test/java
grep -rn "java\.lang\.SecurityManager\|System\.setSecurityManager" src/main/java src/test/java
grep -rn "javax\.security\.auth\.Subject\.doAs"     src/main/java src/test/java
```

---

## 2. Behavior changes

| Change | Effective since | Risk |
|---|---|---|
| Strong encapsulation by default | Java 16 | `--illegal-access` is no longer permitted — runtime `InaccessibleObjectException` for unauthorized deep reflection. Code that previously got away with reflective access to JDK internals will break. |
| `--illegal-access` flag itself ignored | Java 17 | Adding it to JVM flags has no effect — must use `--add-opens` per package. |
| Default text encoding can be UTF-8 | Java 17 (configurable via `-Dfile.encoding=UTF-8` or `JEP 400` defaults) | Filesystem and string conversion behaviour may differ on systems that previously defaulted to platform encoding. |
| `sun.misc.Unsafe.defineClass` removed | Java 17 | Libraries doing dynamic class generation via Unsafe must migrate to `MethodHandles.Lookup.defineClass`. |
| Random number generators (JEP 356) | Java 17 | New `RandomGenerator` interface; legacy `Random` still works but new code can use the API. |
| `Cleaner` thread changes | Java 14+ | Background cleaner timing is more aggressive — code holding native resources without proper cleanup may surface latent bugs. |
| `LookAndFeel` defaults (AWT/Swing) | Various | Visual differences in desktop UIs — flag for UI snapshot tests. |
| Pattern matching for `instanceof` | GA Java 16 | Existing `instanceof` + cast pattern still works; new syntax is opt-in. |
| Records | GA Java 16 | Opt-in language feature; doesn't break existing code. |
| Sealed classes | GA Java 17 | Opt-in. |

---

## 3. Library version floors

| Library | Minimum version for Java 17 |
|---|---|
| Gradle | See [../toolchain-matrix.md](../toolchain-matrix.md) |
| Maven | 3.8.1 |
| Lombok | 1.18.22 (1.18.24+ recommended) |
| Mockito | 4.0.0 (4.5+ recommended for stability) |
| ByteBuddy | 1.12.0 |
| ASM | 9.2 |
| JaCoCo | 0.8.7 |
| Spring Boot | 2.5.x (2.6+ recommended; 2.7 is last on Java 8/11 baseline) |
| Spring Framework | 5.3.14 |
| Jackson | 2.13 |
| Hibernate ORM | 5.6 (6.x recommended if Jakarta EE 9 already adopted) |
| Apache HttpClient 5 | 5.1 |
| Apache HttpClient 4 | 4.5.13 |
| Groovy | 3.0.8 (4.x recommended) |
| Kotlin | 1.6.0 (use JVM target 17) |
| Maven Surefire / Failsafe | 3.0.0-M5 |
| Gradle Shadow plugin | 7.1.2 |
| OpenSAML (if used) | 4.x |

---

## 4. Library package renames / artifact moves

| Old | New | Notes |
|---|---|---|
| `javax.persistence.*` | `jakarta.persistence.*` | Triggered by Hibernate 6 / Spring Boot 3 — Java 17 itself doesn't force, but commonly adopted together |
| `javax.servlet.*` | `jakarta.servlet.*` | Same — adopted with Spring Boot 3 / Jakarta EE 9 |
| `javax.validation.*` | `jakarta.validation.*` | Same |
| `org.springframework.boot.actuate.endpoint.web.WebEndpointResponse` | (relocated) | Spring Boot internal — only flag if directly imported |

The `javax → jakarta` rename is project-decision, not Java-17-mandated. Flag in Phase 2 only if the project is *also* upgrading to Jakarta EE 9-baseline libraries in the same change.

---

## 5. JVM flag changes

| Flag | Status |
|---|---|
| `--illegal-access=warn` / `=permit` / `=debug` | Ignored in 17 — must use explicit `--add-opens` |
| `-XX:+UseConcMarkSweepGC` | Removed in 14 — switch to G1 or ZGC |
| `-XX:+AggressiveOpts` | Removed in 12 |
| `-XX:+PrintGCDetails` (legacy) | Removed — must use `-Xlog:gc*` |
| `-XX:CompileThreshold` | Behaviour changed with tiered compilation always on |
| `-XX:+UseBiasedLocking` | Disabled by default in 15 |

If old GC flags appear in `gradle.properties`, `Dockerfile` `JAVA_OPTS`, or Jib JVM flags, flag in Phase 6.

---

## 6. Test framework concerns

- **Mockito**: 3.x mostly works but can fail with strong encapsulation on Java 17. **4.0+ required for clean Java 17 support.**
- **ByteBuddy (Mockito's bytecode engine)**: 1.12+ required for Java 17 class file format.
- **PowerMock**: No clean Java 17 support. Strongly recommend migration off PowerMock.
- **`mockito-inline`**: Still a separate artifact in Mockito 4. Becomes built-in in Mockito 5 (see java-17-to-21.md).
- **JUnit 5**: 5.7+ for Java 17; 5.8+ for cleaner support of `--add-opens` in test JVM.
- **JUnit 4**: Continues to work but receiving only critical fixes.
- **TestNG**: 7.5+ for Java 17.
- **EasyMock**: 5.0+ for Java 17.
- **Spock**: 2.1+ (Groovy 3 based) for Java 17.

---

## 7. Modernization opportunities (report-only)

For Phase 10. Do not auto-apply.

| Pattern | Improvement | Available |
|---|---|---|
| Multi-line `String` concatenation | Text blocks (`"""..."""`) | Java 15 |
| `if (x instanceof Foo) { Foo f = (Foo) x; ... }` | Pattern matching for `instanceof` | Java 16 |
| Simple data-carrier classes | `record` | Java 16 |
| Long `switch` statements | Switch expressions (arrows, yield) | Java 14 |
| Manual `Map.Entry` building | `Map.entry(k, v)` | Java 9 (catch-up) |
| `Files.readString` / `writeString` | (catch-up from 8→11 era) | Java 11 |
| `Optional.isEmpty()` | (catch-up) | Java 11 |
| Closed-class inheritance hierarchies | `sealed` / `non-sealed` / `permits` | Java 17 |
| `Stream.toList()` | Replaces `.collect(Collectors.toList())` | Java 16 |
