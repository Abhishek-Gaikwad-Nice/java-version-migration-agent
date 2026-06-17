# Java Compatibility Matrices

This folder is the **knowledge base** the Java upgrade agent consults when planning a version jump. The runbook orchestrates the workflow; these files supply the version-pair-specific facts.

## Files in this folder

| File | Purpose |
|---|---|
| [_resolver.md](_resolver.md) | How the agent picks which matrix files apply to a given `FROM_VERSION → TO_VERSION` jump |
| [_common.md](_common.md) | Methodology and patterns that apply to **every** Java upgrade regardless of version pair |
| `java-N-to-M.md` | Concrete breaking changes, removed APIs, library version floors, and source/runtime risks for a single major-version hop |

## Why split per major hop?

A single 8→21 upgrade is not one set of breaking changes — it is **three** sets stacked on top of each other:

- 8→11 introduced JEE module removal, `sun.misc.BASE64Encoder` removal, the module system, TLS 1.3 default.
- 11→17 brought strong encapsulation by default, removed RMI Activation/Nashorn, deprecated SecurityManager.
- 17→21 added virtual threads, made SecurityManager throw on usage, removed `Thread.stop/suspend/resume` behavior.

The matrix files capture **each hop in isolation**. The resolver composes the union when the user requests a multi-hop jump (e.g., 8→21 applies all three).

## How the agent uses these files

1. Parse `FROM_VERSION` and `TO_VERSION` from user input.
2. Open [_resolver.md](_resolver.md) and produce the **hop chain** (e.g., `8 → 21` → `[8→11, 11→17, 17→21]`).
3. For each hop in the chain, read the matching `java-N-to-M.md` file in full.
4. Also read [_common.md](_common.md) once — its patterns apply unconditionally.
5. Read [../toolchain-matrix.md](../toolchain-matrix.md) once — pick toolchain minimums for `TO_VERSION`.
6. Apply the **union** of all findings during Phase 1, 2, 4, 5 of the runbook.

## Adding a new matrix (e.g., when Java 29 ships)

1. Copy any existing `java-N-to-M.md` as a template.
2. Rename to `java-25-to-29.md`.
3. Fill in the seven required sections (see the template's section headings).
4. Update [_resolver.md](_resolver.md) — add `25 → 29` to the hop table.
5. Update [../toolchain-matrix.md](../toolchain-matrix.md) with the Gradle/Maven/JaCoCo/Jib minimums for Java 29.
6. Open a PR. No code changes anywhere else are needed — the runbook picks it up automatically.

## What each matrix file MUST contain

Every `java-N-to-M.md` file must have these seven sections, in this order:

1. **Removed JDK APIs / Standard library packages** — compile-time breaks
2. **Behavior changes** — runtime breaks (`UnsupportedOperationException`, default values changed, etc.)
3. **Library version floors for this hop** — `library → minimum version that supports the TO side of this hop`
4. **Library package renames / artifact moves** — for the agent's source-code grep pass
5. **JVM flag changes** — flags removed, deprecated, or behavior-changed
6. **Test framework concerns** — Mockito/ByteBuddy/JUnit constraints introduced by this hop
7. **Modernization opportunities (optional, report-only)** — new language features available after this hop

This structure is what the resolver and runbook expect. Do not invent new top-level sections — extend existing ones if needed.

## Verification responsibility

These matrices encode **known** breaking changes. They do not replace the runbook's "verify every pattern match against actual release notes" rule. The agent must still:

- Verify each finding against the actual upgraded library's release notes before flagging it as `High`.
- Treat the matrices as a **starting checklist**, not a complete one. New libraries and new breaking changes appear constantly — the matrices are updated reactively as the company hits new issues in real upgrades.

If you ran an upgrade and hit a breaking change that **was not** in the matrix for that hop, add it now via PR. The matrices are living documents owned by Platform Engineering.
