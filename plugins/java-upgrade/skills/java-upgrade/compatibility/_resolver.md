# Hop Resolver — Picking the Right Matrix Files

The agent uses this file to translate a user's `FROM_VERSION → TO_VERSION` request into a list of compatibility matrix files to load.

## The Rule

The current matrices are organized by **LTS-to-LTS hops** plus the active in-flight non-LTS range. Each hop file describes the breaking changes introduced **between the start and end of that hop, inclusive of every release in between**.

| Hop file | Covers releases | Notes |
|---|---|---|
| [java-8-to-11.md](java-8-to-11.md) | Java 8 → Java 9, 10, 11 | Module system arrival, JEE module removal |
| [java-11-to-17.md](java-11-to-17.md) | Java 11 → 12, 13, 14, 15, 16, 17 | Strong encapsulation default, Nashorn/RMI Activation removal, records/sealed |
| [java-17-to-21.md](java-17-to-21.md) | Java 17 → 18, 19, 20, 21 | Virtual threads, SecurityManager removal, sequenced collections |
| [java-21-to-25.md](java-21-to-25.md) | Java 21 → 22, 23, 24, 25 | Module imports, compact source files, further finalize() removal |

## Resolving `FROM` and `TO` to a hop chain

Treat `FROM_VERSION` and `TO_VERSION` as integers. Build the **hop chain** by finding the ordered list of hop files whose ranges, in sequence, cover the gap.

### Algorithm

```
HOP_BOUNDARIES = [8, 11, 17, 21, 25]   # extend when a new hop file is added

def resolve(FROM, TO):
    if TO <= FROM:
        ERROR — this agent only upgrades; downgrades are out of scope.
    chain = []
    cursor = FROM
    while cursor < TO:
        # Find the next boundary strictly greater than cursor.
        next_boundary = smallest b in HOP_BOUNDARIES such that b > cursor
        if next_boundary is None or next_boundary > TO:
            next_boundary = TO   # final partial hop (e.g., 17 → 19 lands on 17→21 file)
        hop_file = the file that covers (cursor, next_boundary]
        chain.append(hop_file)
        cursor = next_boundary
    return chain
```

### Worked examples

| Request | Hop chain | Files loaded |
|---|---|---|
| 17 → 21 | `[17→21]` | java-17-to-21.md |
| 11 → 17 | `[11→17]` | java-11-to-17.md |
| 8 → 11 | `[8→11]` | java-8-to-11.md |
| 8 → 17 | `[8→11, 11→17]` | java-8-to-11.md + java-11-to-17.md |
| 8 → 21 | `[8→11, 11→17, 17→21]` | all three |
| 11 → 21 | `[11→17, 17→21]` | java-11-to-17.md + java-17-to-21.md |
| 17 → 25 | `[17→21, 21→25]` | java-17-to-21.md + java-21-to-25.md |
| 11 → 19 | `[11→17, 17→21]` | both — 19 is inside the 17→21 file's range |
| 17 → 18 | `[17→21]` | the 17→21 file covers any release in (17, 21] |
| 21 → 25 | `[21→25]` | java-21-to-25.md |

### Partial hops

When `TO_VERSION` falls **inside** a hop's range (e.g., `17 → 19`), still load the entire hop file. Breaking changes introduced between 17 and 19 are documented in that file. The agent may note in the Impact Report that some entries in the matrix (e.g., "Java 21 virtual threads") are *not relevant* for a 17→19 stop — but the file is the canonical source for everything in (17, 21].

### Cross-hop loads

When multiple hop files load, **the agent must apply the union of their findings**. The same library may appear in multiple matrices with progressively higher version floors — always pick the **highest** floor across the chain.

Example: a `8 → 21` jump might require:
- `mockito-core ≥ 3.x` from `java-8-to-11.md`
- `mockito-core ≥ 4.x` from `java-11-to-17.md`
- `mockito-core ≥ 5.x` from `java-17-to-21.md`

Final required floor: **`mockito-core ≥ 5.x`** (the highest across the chain).

## Output format the agent must produce

After resolving, the agent emits a one-line confirmation that the user can sanity-check:

```
Hop chain resolved: FROM_VERSION → TO_VERSION
  Loading: <matrix-file-1>, <matrix-file-2>, ...
  Also loading: _common.md, ../toolchain-matrix.md
```

## Toolchain decisions

Gradle, JaCoCo, and Jib version minimums depend **only on `TO_VERSION`** (not on the hop chain). The agent reads those from [../toolchain-matrix.md](../toolchain-matrix.md), keyed by `TO_VERSION`.

## Future Java releases

When Java 29 (the next LTS after 25) ships, add:

1. A `java-25-to-29.md` file in this folder.
2. Append `29` to `HOP_BOUNDARIES` above.
3. Add the new row to the table at the top of this file.
4. Add the Java 29 toolchain row to `../toolchain-matrix.md`.

The agent code path needs no changes — it iterates whatever boundaries this file declares.
