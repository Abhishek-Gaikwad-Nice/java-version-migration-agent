# Container Base Image Convention

This document describes the standardized container image naming convention used at the company. The Java upgrade skill and `/java-upgrade` command both consult this file when validating or auto-deriving the `NEW_BASE_IMAGE` input.

## Canonical pattern

```
<account-id>.dkr.ecr.<region>.amazonaws.com/nice-base-container-images/language-base-images/java/java<MAJOR>:<os>-v<image-version>
```

### Real example

```
369498121101.dkr.ecr.us-west-2.amazonaws.com/nice-base-container-images/language-base-images/java/java21:al2023-v0.0
```

| Segment | Example value | Notes |
|---|---|---|
| `<account-id>` | `369498121101` | Numeric AWS account ID. Same across regions for shared base images. |
| `<region>` | `us-west-2` | ECR region. Use the region closest to the consumer pipeline. |
| `<MAJOR>` | `21` | Java major version. **Must match `TO_VERSION`.** |
| `<os>` | `al2023` | Underlying OS — currently Amazon Linux 2023. |
| `<image-version>` | `0.0` | Patch tag for the base image itself, not Java. |

## Validation rules used by the skill / slash command

When the user provides `NEW_BASE_IMAGE`, the agent must check:

1. **Shape match** — the value matches the canonical pattern (regex below). If not, ask the user to confirm or correct.
2. **Java version match** — the `javaN` segment in the path equals `TO_VERSION`. If `TO_VERSION=21` but the image says `java17`, **stop and warn** before proceeding.
3. **Tag presence** — the `:<os>-v<image-version>` portion is non-empty.

### Recommended regex (for orchestrator use, not enforcement)

```
^\d{12}\.dkr\.ecr\.[a-z0-9-]+\.amazonaws\.com/nice-base-container-images/language-base-images/java/java(\d+):[a-z0-9-]+-v\d+\.\d+$
```

Capture group 1 is the Java major version — compare to `TO_VERSION`.

## Auto-derivation

When the existing repo declares a `sourceImage` (or equivalent Jib `from.image` / Dockerfile `FROM` value) that matches the canonical pattern, the agent should **auto-derive** the new image by replacing only the `javaN` segment:

```
old: ...language-base-images/java/java17:al2023-v0.0
new: ...language-base-images/java/java21:al2023-v0.0   (only the version segment changed)
```

When auto-derived, **always confirm with the user** rather than silently using it. Example confirmation prompt:

> Your repo currently uses `java17:al2023-v0.0`. Based on `TO_VERSION=21`, I propose:
> `369498121101.dkr.ecr.us-west-2.amazonaws.com/nice-base-container-images/language-base-images/java/java21:al2023-v0.0`
> Reply `yes` to use this, or paste the exact image reference you want.

## When the image is not needed

Skip `NEW_BASE_IMAGE` entirely if Phase 1 discovery finds:

- No `Dockerfile` in the repository tree
- No Jib plugin configured in any build file (Gradle `build.gradle`/`build.gradle.kts` or Maven `pom.xml`)
- No `sourceImage` / `baseImage` / similar property in the build properties (Gradle `gradle.properties` or Maven `pom.xml` `<properties>`)

In that case, Phase 6 (Container Image Update) is skipped end-to-end and the report should explicitly state: **"No container configuration found — base image change not applicable."**

## Future variants

If the company introduces new base-image families (e.g., `language-base-images/java-fips/...`, `language-base-images/java-graal/...`), append them to this document **and** extend the validation regex. The agent reads this file at runtime, so updates here propagate to every consumer automatically.
