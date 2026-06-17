# CI/CD Discovery — Multi-Platform Patterns

The agent reads this file during Phase 1.2 (CI/CD Discovery) and again in Phase 7 (CI/CD Update). It defines where to look for Java version references across every CI system the company commonly uses.

The discovery is **opt-in by file presence** — if a CI system's files are not in the repo, that system is skipped entirely.

---

## CI systems and their file patterns

### GitHub Actions

| Path | Type |
|---|---|
| `.github/workflows/*.yml` | Workflow files |
| `.github/workflows/*.yaml` | Workflow files |
| `.github/actions/*/action.yml` | Composite actions (may pin Java) |
| `.github/dependabot.yml` | Dependency bot config (no Java version, but check for ecosystem hints) |

**Java version keys to search for:**

```
java-version: "21"
java-version: 21
java-version: '21'
JAVA_VERSION: 21
JDK_VERSION: 21
code-version: "21"        # company-internal naming
jdk-version: "21"
distribution: temurin     # paired with java-version
```

**Action types that typically pin Java:**

- `actions/setup-java@v4` — official, uses `java-version:`
- `graalvm/setup-graalvm@v1` — uses `java-version:`
- Internal company actions — naming varies; grep for `version:` near the action `uses:` line

### GitLab CI

| Path | Type |
|---|---|
| `.gitlab-ci.yml` | Main pipeline config |
| `.gitlab/ci/*.yml` | Includes / template files |
| `.gitlab/ci/*.gitlab-ci.yml` | Same |

**Java version patterns:**

```
image: eclipse-temurin:21-jdk
image: openjdk:21
JAVA_VERSION: "21"
variables:
  JAVA_VERSION: "21"
```

Note GitLab pipelines may reference Java via the container image (`image:` line) rather than an explicit version key. Both must be updated.

### Jenkins

| Path | Type |
|---|---|
| `Jenkinsfile` | Pipeline (declarative or scripted) |
| `Jenkinsfile.*` | Multi-pipeline variants |
| `.jenkins/*.groovy` | Shared pipeline scripts |
| `jenkins/jobs/*.yaml` | Job DSL or JCasC (Configuration as Code) |

**Java version patterns:**

```groovy
tools {
    jdk 'jdk-21'                  // tool definition name
}
withMaven(jdk: 'jdk-21') { ... }
withGradle(jdk: 'jdk-21') { ... }
env.JAVA_HOME = '/opt/jdk/21'
sh 'docker run eclipse-temurin:21-jdk ...'
```

The Java version in Jenkins is often a **tool installation name** rather than a raw version string (e.g., `jdk-21`, `temurin-21`, `corretto-21`). The agent must list the patterns found and ask the user to confirm the correct new value.

### Bitbucket Pipelines

| Path | Type |
|---|---|
| `bitbucket-pipelines.yml` | Pipeline config |

**Java version patterns:**

```yaml
image: maven:3.9.6-eclipse-temurin-21
image: gradle:8.10-jdk21
JAVA_VERSION: "21"
```

### Azure Pipelines

| Path | Type |
|---|---|
| `azure-pipelines.yml` | Main pipeline |
| `azure-pipelines.*.yml` | Variant pipelines |
| `.azure-pipelines/*.yml` | Pipeline includes |
| `.pipelines/*.yml` | Alternate convention |

**Java version patterns:**

```yaml
- task: JavaToolInstaller@0
  inputs:
    versionSpec: '21'
    jdkSourceOption: 'PreInstalled'
javaVersion: '21'
```

### CircleCI

| Path | Type |
|---|---|
| `.circleci/config.yml` | Pipeline config |

**Java version patterns:**

```yaml
docker:
  - image: cimg/openjdk:21.0
executors:
  java:
    docker:
      - image: eclipse-temurin:21-jdk
```

### Buildkite

| Path | Type |
|---|---|
| `.buildkite/pipeline.yml` | Pipeline config |
| `.buildkite/*.yml` | Includes |

**Java version patterns:**

```yaml
plugins:
  - docker#v5.0.0:
      image: eclipse-temurin:21-jdk
```

### Drone CI

| Path | Type |
|---|---|
| `.drone.yml` | Pipeline config |
| `.drone.yaml` | Pipeline config |

### Generic container-based CI

Any CI system that runs the build in a container with a `<jdk-image>:<version>` reference can be detected by scanning for these image-name patterns regardless of file location:

```
eclipse-temurin:<version>
openjdk:<version>
amazoncorretto:<version>
azul/zulu-openjdk:<version>
mcr.microsoft.com/openjdk/jdk:<version>
ghcr.io/graalvm/jdk:<version>
gradle:<gradle-version>-jdk<java-version>
maven:<maven-version>-eclipse-temurin-<java-version>
```

---

## Build workflow vs. promotion workflow

The agent must classify each discovered workflow into one of three categories before deciding to update it.

| Category | Examples | Java version update needed? |
|---|---|---|
| **Build** — compiles code or produces an artifact | runs `gradle build`, `mvn package`, `jib`, `docker build` of an app, `sbt assembly` | **Yes** — update Java version |
| **Test-only** — runs tests on an already-built artifact | runs `gradle test` / `mvn test` against checked-out sources but does not publish | **Yes** — update Java version (it still compiles) |
| **Promotion / deploy** — copies, re-tags, or deploys an existing artifact | `aws ecr put-image`, `helm upgrade`, ArgoCD sync, `docker tag && docker push` of an upstream image | **No** — do not modify Java version. Promotion workflows do not compile code. |

The agent reports the classification for each workflow in the Phase 1 discovery report, then asks the user to confirm before modifying anything in Phase 7 if any classification is ambiguous.

---

## CI worker JDK availability — inline install fallback

Many CI pipelines do **not** declare the Java version inside the workflow file — instead, they rely on the JDK that is pre-installed on the build worker / agent / runner. Common examples:

- Jenkins pipelines that just call `./gradlew build` after `java -version` (using whatever the worker label provides).
- Self-hosted GitHub Actions runners without `actions/setup-java`.
- Internal Docker-builder images where the JDK is baked in at image-build time.
- Pipelines that delegate to a corporate shared library's `getBaseImage()` / `getJdkVersion()` method.

In these cases, the agent has two paths:

### Option A — Coordinate with the platform team (preferred)

Flag a "Remaining Action" item asking the platform/devops team to ensure the new JDK is installed on the worker, or to bump the shared-library version that selects the base image. This is the cleanest long-term solution because the JDK becomes a managed infrastructure concern.

### Option B — Inline JDK install in the pipeline (fallback)

When Option A is not feasible (platform team unavailable, urgent upgrade, single-use pipeline), the agent **may** add a vetted inline JDK install snippet to the pipeline script. Use this pattern:

```sh
# Inline JDK install — fallback when the worker JDK cannot be upgraded centrally
JDK_DIR=/tmp/jdk-<TO_VERSION>-<vendor>
JDK_TARBALL_URL=<official-vendor-download-url-for-linux-x64-tarball>
JDK_SHA256=<sha256-from-vendor-checksums-page>

if [ ! -x "$JDK_DIR/bin/java" ]; then
  curl -sSL "$JDK_TARBALL_URL" -o /tmp/jdk.tar.gz
  echo "$JDK_SHA256  /tmp/jdk.tar.gz" | sha256sum -c -
  mkdir -p "$JDK_DIR"
  tar -xzf /tmp/jdk.tar.gz -C "$JDK_DIR" --strip-components=1
  rm -f /tmp/jdk.tar.gz
fi
export JAVA_HOME="$JDK_DIR"
export PATH="$JAVA_HOME/bin:$PATH"
java -version
```

Apply this snippet to every shell step in the pipeline that invokes the build tool, **not just the first one** — each `sh '''...'''` block in a Jenkins pipeline (and equivalent in other CI systems) runs in a fresh shell and loses environment exports.

**Hard rules when using inline install:**

1. **Vendor and URL must be parameterised**, not hardcoded by the agent. Ask the user or use the same vendor segment present in the project's container base image (if any) to stay consistent.
2. **Always include the SHA-256 checksum verification line** — unverified downloads in a build pipeline are a supply-chain risk.
3. **Always idempotent** — the `if [ ! -x ... ]` guard prevents re-downloading on every build.
4. **Always flag for team review** — inline install is a fallback, not a target state. Add a "Remaining Action" recommending the platform team move the JDK provisioning to the worker image so the snippet can be removed in a follow-up.
5. **Never embed credentials, internal mirror URLs, or company-specific paths** in the snippet — the agent must use the public vendor download URL.

---

## Reusable workflows / shared libraries

Many companies maintain a shared "build template" workflow that individual repos `uses:` (GitHub Actions), `include:` (GitLab), or `extends:` (Bitbucket). When such a reference is found:

```yaml
# GitHub Actions
uses: my-org/build-templates/.github/workflows/java-build.yml@v3

# GitLab
include:
  - project: 'my-org/ci-templates'
    file: '/templates/java.gitlab-ci.yml'
    ref: v3

# Bitbucket
- step:
    template: my-org/java-template:v3
```

The agent must:

1. Update the Java version parameter passed to the reusable workflow if one is configurable.
2. **Flag for team review**: the reusable workflow's pinned `@version` may need to point to a newer release that supports `TO_VERSION`. The agent cannot verify this without reading the external repo, so it must surface this as a manual confirmation item.

---

## What to do when no CI files are found

If a full scan of all paths above yields zero matches, log this in the Phase 1 report:

> *"No CI/CD workflow files found in this repository. Phase 7 (CI/CD Update) will be skipped. If this repository is built via a centralized CI system whose configuration lives elsewhere, please ensure the Java version reference there is updated manually."*

Then skip Phase 7 entirely.

---

## Adding a new CI system

When the company adopts a new CI platform, add a section to this file with:

1. The canonical file paths.
2. The typical Java version reference patterns (key names, image conventions).
3. Whether the system uses tool-installation names (like Jenkins) or version strings.

Then the agent picks it up on the next run with no other changes needed.
