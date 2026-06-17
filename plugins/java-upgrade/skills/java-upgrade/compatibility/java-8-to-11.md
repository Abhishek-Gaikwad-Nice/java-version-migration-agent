# Java 8 → 11 Compatibility Matrix

Covers all breaking changes introduced in Java 9, 10, and 11. Apply this matrix whenever the hop chain includes a transition from Java 8 to Java 11 or beyond.

> **Apply [_common.md](_common.md) findings together with this file. This file is hop-specific; common rules apply unconditionally.**

---

## 1. Removed JDK APIs / Standard library packages

| Package / Class | Status | Replacement |
|---|---|---|
| `java.xml.bind` (JAXB) — `javax.xml.bind.*` | Removed from JDK in 11 | Add Jakarta XML Binding dependency: `jakarta.xml.bind:jakarta.xml.bind-api` + `org.glassfish.jaxb:jaxb-runtime` |
| `java.xml.ws` (JAX-WS) — `javax.xml.ws.*` | Removed from JDK in 11 | Add Jakarta XML Web Services: `jakarta.xml.ws:jakarta.xml.ws-api` + a runtime impl |
| `java.activation` — `javax.activation.*` | Removed from JDK in 11 | Add `jakarta.activation:jakarta.activation-api` |
| `java.corba` | Removed from JDK in 11 | No JDK replacement — must adopt a standalone CORBA library (rare in modern code) |
| `java.transaction` — `javax.transaction.*` (JTA) | Removed from JDK in 11 | Add `jakarta.transaction:jakarta.transaction-api` |
| `java.xml.ws.annotation` — `javax.annotation.*` | Removed from JDK in 11 | Add `jakarta.annotation:jakarta.annotation-api` (or `javax.annotation:javax.annotation-api` for legacy) |
| `sun.misc.BASE64Encoder` / `sun.misc.BASE64Decoder` | Removed (was never public API) | Use `java.util.Base64` |
| `sun.misc.Cleaner` | Replaced | Use `java.lang.ref.Cleaner` (Java 9+) |
| Nashorn JavaScript engine — `jdk.nashorn.*` | Deprecated in 11, removed in 15 | Use GraalVM JavaScript or another scripting engine |
| AppleScript scripting engine | Removed in 11 | (macOS-only; replace with native AppleScript invocation) |
| `javah` tool | Removed in 10 | Use `javac -h` |
| `jhat` heap analyzer | Removed in 9 | Use VisualVM, Eclipse MAT, or JDK Mission Control |

### Grep patterns

```
grep -rn "javax\.xml\.bind\."     src/main/java src/test/java
grep -rn "javax\.xml\.ws\."       src/main/java src/test/java
grep -rn "javax\.activation\."    src/main/java src/test/java
grep -rn "javax\.transaction\."   src/main/java src/test/java
grep -rn "javax\.annotation\."    src/main/java src/test/java
grep -rn "sun\.misc\.BASE64"      src/main/java src/test/java
grep -rn "jdk\.nashorn\."         src/main/java src/test/java
grep -rn "org\.omg\.CORBA\."      src/main/java src/test/java
```

Every match requires either an explicit dependency addition (Phase 4) or a code change (Phase 5).

---

## 2. Behavior changes

| Change | Effective since | Risk |
|---|---|---|
| Module system (JPMS) enforced | Java 9 | `--illegal-access=permit` is the default in 9–10, `warn` in 11. Code using deep reflection on JDK internals will emit warnings. |
| Default GC changed to G1 | Java 9 | Performance characteristics differ from CMS/Parallel. Heap sizing tuned for ParallelGC may need rework. |
| `String.intern()` performance and storage | Java 9+ | String table moved off the heap. Code relying on aggressive interning behaviour may behave differently. |
| TLS 1.3 enabled by default | Java 11 | New TLS suites available; some legacy peers may negotiate differently. |
| `Class.getResource()` for resources in unnamed packages | Java 9+ | Stricter rules for resource lookup in modular environments. |
| `Thread.destroy()` and `Thread.stop(Throwable)` | Removed | Methods removed (were already unimplemented). Code referencing them fails to compile. |
| AWT / Swing font metrics | Java 9+ | Subpixel rendering and font fallback changed; UI snapshot tests may break. |
| Default `Locale.Category.FORMAT` | Java 9+ | CLDR data is now the default (was JRE before); date/number formatting may differ. |

---

## 3. Library version floors

Pin or upgrade to at least these versions when the hop chain crosses Java 11. The agent must compare actually-used versions to these floors.

| Library | Minimum version for Java 11 |
|---|---|
| Gradle (build tool) | See [../toolchain-matrix.md](../toolchain-matrix.md) |
| Maven (build tool) | 3.5.0 (3.6+ recommended) |
| Lombok | 1.18.4 (1.18.10+ recommended) |
| Mockito | 2.23.0 (3.x recommended) |
| ByteBuddy | 1.9.0 |
| ASM | 7.0 |
| JaCoCo | 0.8.2 |
| Spring Boot | 2.1.x (2.2+ recommended) |
| Spring Framework | 5.1 |
| Jackson | 2.10 (2.11+ for cleaner module support) |
| Hibernate ORM | 5.3 |
| Apache HttpClient | 4.5.6 |
| Groovy | 2.5 |
| Kotlin (if mixed module) | 1.3.x |
| Maven Surefire / Failsafe | 2.22.0 (resolves several Java 9+ classpath issues) |

If the project's pinned version is below the floor, mark as **UPGRADE REQUIRED** with severity **Blocking** in Phase 2.

---

## 4. Library package renames / artifact moves

| Old artifact / package | New artifact / package | Notes |
|---|---|---|
| `javax.xml.bind:jaxb-api` | `jakarta.xml.bind:jakarta.xml.bind-api` + `org.glassfish.jaxb:jaxb-runtime` | Functional equivalent; package import remains `javax.xml.bind.*` for v2 line, becomes `jakarta.xml.bind.*` for v3+ |
| `com.sun.xml.bind:jaxb-impl` | `org.glassfish.jaxb:jaxb-runtime` | |
| `javax.activation:activation` | `jakarta.activation:jakarta.activation-api` (+ impl) | |
| `javax.annotation:javax.annotation-api` | `jakarta.annotation:jakarta.annotation-api` | If the project is moving to Jakarta naming convention |
| Java EE `javax.*` → Jakarta EE `jakarta.*` | (project-by-project decision) | Java 11 itself doesn't force this — Spring Boot 3, Hibernate 6, etc. will when adopted |

---

## 5. JVM flag changes

| Flag | Status in Java 11 |
|---|---|
| `-Xbootclasspath` (full path) | Removed — only `/a` and `/p` variants remain |
| `-XX:+TraceClassLoading` | Removed — use `-Xlog:class+load=info` (unified logging) |
| `-XX:+PrintGC*` flag family | Removed — use `-Xlog:gc*` |
| `-XX:PermSize` / `-XX:MaxPermSize` | Removed (PermGen gone since 8) — fully no-op in 11; logs warning |
| `-d32` | Removed (32-bit JVM dropped) |
| `--illegal-access=permit` | Default in 9–10, warn in 11 — relying on this is a ticking clock |

If any of these appear in Jib JVM flags, Dockerfile `JAVA_TOOL_OPTIONS`, or `gradle.properties` `org.gradle.jvmargs`, flag them in Phase 6.

---

## 6. Test framework concerns

- **Mockito**: 1.x will not work. 2.x works but produces warnings. 3.x is the safe target.
- **PowerMock**: Compatibility is fragile. If the project still uses PowerMock, flag as **High** — recommend migration to plain Mockito or refactoring the code-under-test to avoid static mocking.
- **JUnit 4**: Continues to work. JUnit Vintage Engine bridges JUnit 4 tests to JUnit 5 if mixing.
- **TestNG**: 7.0+ for full Java 11 support.
- **Surefire/Failsafe**: 2.22.0+ resolves the `module-info.class` handling issues in test JARs.

---

## 7. Modernization opportunities (report-only)

For Phase 10. Do not auto-apply.

| Pattern | Improvement | Available |
|---|---|---|
| Java 8 `Optional` chains | `Optional.or()`, `Optional.ifPresentOrElse()`, `Optional.stream()` | Java 9 |
| Manual stream-to-collection collection | `Collection.toArray(IntFunction)` overload | Java 11 |
| String-trimming with `trim()` | `strip()` (Unicode-aware), `stripLeading()`, `stripTrailing()` | Java 11 |
| `for (int i = 0; i < n; i++) sb.append(s);` | `String.repeat(n)` | Java 11 |
| `BufferedReader.readLine()` loop | `Reader.transferTo(Writer)` | Java 10 |
| `List` / `Map.of(k1, v1, ...)` | Immutable factory methods | Java 9 |
| Variable type declaration | `var` (local variables only) | Java 10 |
| Diamond on anonymous inner classes | Inferred | Java 9 |
