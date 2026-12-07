# Maven Central rate limits (HTTP 429/403) in Gradle builds

- [Maven Central rate limits (HTTP 429/403) in Gradle builds](#maven-central-rate-limits-http-429403-in-gradle-builds)
  - [Symptoms](#symptoms)
  - [Why it happens](#why-it-happens)
  - [Solution](#solution)
    - [Examples](#examples)
    - [How it behaves](#how-it-behaves)
  - [Optional enhancements](#optional-enhancements)
    - [Add content filters for forks](#add-content-filters-for-forks)
    - [`foojay-resolver-convention`](#foojay-resolver-convention)
  - [What not to do](#what-not-to-do)
  - [Alternatives](#alternatives)
  - [References](#references)

## Symptoms

A Gradle build (typically a cold one - a Docker image build, an [ORT](../README.md#ort) scan, a PR that changes dependencies) fails randomly with:

```log
> Could not GET 'https://repo.maven.apache.org/maven2/com/google/code/gson/gson/2.10.1/gson-2.10.1.pom'.
   > Received status code 429 from server: Too Many Requests
```

Re-running the job usually helps, which makes the failure look like a flake. Sometimes the status is `403 Forbidden` instead - Maven Central blocks an address or a subnet

## Why it happens

- Maven Central enforces consumption limits per IP address and, since 2025, per organization across addresses. GitHub-hosted runners share IP addresses with many other jobs, so a limit can be hit before our job sends a single request. The failure then happens on the very first download
- Blocks are short at first, repeated overconsumption makes them longer (up to 30 days). Retrying makes it worse
- A cache doesn't remove the exposure: anything missing from it (a new dependency or version, a cold job) still goes to Maven Central
- The Gradle Plugin Portal answers `303 See Other` with a `repo.maven.apache.org` URL for artifacts it doesn't host (e.g. `gson`, `kotlin-stdlib`). Resolving a *plugin* hits Maven Central even if the build declares no Maven Central repository

## Solution

Add the Maven Central mirror by Google. Google keeps a public mirror of Maven Central, it is listed in [`repository-metadata.xml`](https://repo.maven.apache.org/maven2/.meta/repository-metadata.xml) of Maven Central itself:

- `https://maven-central.storage-download.googleapis.com/maven2/`
- `https://maven-central-eu.storage-download.googleapis.com/maven2/`
- `https://maven-central-asia.storage-download.googleapis.com/maven2/`

Declare it in the Gradle build files, **before** Maven Central / the Plugin Portal. Gradle asks repositories in order and moves on when one returns 404, so Maven Central only receives requests for what the mirror doesn't have yet

Declaring it in the build (and not in a CI-only init script) is deliberate: the build files are part of the Docker build context and are used by ORT, by `dependency-review` and by local builds, so every Gradle run is covered without any workflow change

### Examples

`settings.gradle` / `settings.gradle.kts` - resolves the plugins of `plugins {}` blocks, including the ones in `settings.gradle` itself
`build.gradle` / `build.gradle.kts` - resolves the dependencies of the project and its subprojects

**Groovy DSL:**

```groovy
// settings.gradle
pluginManagement {
    repositories {
        // Maven Central mirror by Google first: to avoid 429s from Maven Central, especially in CI/CD
        // The Plugin Portal serves the rest, including what the mirror doesn't have yet (it may be ~1-1.5 days behind)
        maven { url = 'https://maven-central.storage-download.googleapis.com/maven2/' }
        gradlePluginPortal()
    }
}

// build.gradle
allprojects {
    repositories {
        // Maven Central mirror by Google first: to avoid 429s from Maven Central, especially in CI/CD
        // Maven Central serves the rest, including what the mirror doesn't have yet (it may be ~1-1.5 days behind)
        maven { url = 'https://maven-central.storage-download.googleapis.com/maven2/' }
        mavenCentral()
    }
}
```

**Kotlin DSL:**

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        // Maven Central mirror by Google first: to avoid 429s from Maven Central, especially in CI/CD
        // The Plugin Portal serves the rest, including what the mirror doesn't have yet (it may be ~1-1.5 days behind)
        maven("https://maven-central.storage-download.googleapis.com/maven2/")
        gradlePluginPortal()
    }
}

// build.gradle.kts
allprojects {
    repositories {
        // Maven Central mirror by Google first: to avoid 429s from Maven Central, especially in CI/CD
        // Maven Central serves the rest, including what the mirror doesn't have yet (it may be ~1-1.5 days behind)
        maven("https://maven-central.storage-download.googleapis.com/maven2/")
        mavenCentral()
    }
}
```

### How it behaves

- Artifacts published in the last ~1-1.5 days may be missing in the mirror: it answers `404` and Gradle falls back to Maven Central
- Version ranges and dynamic versions (`1.+`, `[1.0,2.0)`, also in transitive POMs) still query Maven Central. Prefer fixed versions
- The mirror is run by Google, but has no SLA and its checksums come from the same host. Enable [dependency verification](https://docs.gradle.org/current/userguide/dependency_verification.html) if that matters
- Local builds use the mirror too

## Optional enhancements

### Add content filters for forks

Gradle asks **every** declared repository, in order, for **every** artifact. A repository that hosts only a few artifacts (a private registry, GitHub Packages) should have filters - otherwise each artifact first costs a request (and a 404) there. For example, a DIAL fork of Apache jclouds that's hosted on GitHub Packages repository:

```groovy
maven {
    url = uri("https://maven.pkg.github.com/epam/jclouds")
    credentials { /* ... */ }
    content {
        includeGroupAndSubgroups("org.apache.jclouds")
    }
}
```

### `foojay-resolver-convention`

If the build uses the `org.gradle.toolchains.foojay-resolver-convention` plugin, use version `1.0.0` or later. Older versions have internal dependencies, e.g. `gson`, which are resolved from Maven Central and can hit the rate limit. Newer versions don't have such dependencies

```groovy
// settings.gradle
plugins {
    id 'org.gradle.toolchains.foojay-resolver-convention' version '1.0.0'
}
```

## What not to do

- Don't add retries or increase Gradle's repository retry settings - Sonatype states that retrying harder makes blocks longer
- Don't point the Gradle Plugin Portal at the mirror - the mirror hosts only Maven Central, the build fails at the first plugin
- Don't declare the mirror *after* `mavenCentral()` - it would never be used for anything Maven Central has

## Alternatives

| Option                                                                                                                                                                                                                                       | Notes                                                                                                                                                                                        |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Caching repository manager (Nexus, Artifactory, AWS CodeArtifact, Google Artifact Registry, Azure Artifacts)                                                                                                                                 | Sonatype's recommendation and the most reliable option, but needs infrastructure and credentials in workflows                                                                                |
| Gradle init script rewriting Maven Central URLs to the mirror (e.g. [`maven_central_mirror.gradle`](https://github.com/saymyframe/smf_flutter_cli/blob/a61015a2afec5016f0b6614ceda96f60258e9b0e/.github/gradle/maven_central_mirror.gradle)) | No build changes, but must be installed in every job; invisible to Docker and ORT builds, which run Gradle in containers. Covers `settings.gradle` plugins only if added in `beforeSettings` |
| `org.gradle.mirror.maven.settings` (Gradle 9.8+)                                                                                                                                                                                             | Incubating, no fallback; plugin dependencies still reached Maven Central via the Plugin Portal in tests                                                                                      |
| Persisting the Gradle cache for the Docker build                                                                                                                                                                                             | Reduces traffic but doesn't remove it; the cache must be passed in from the runner, a BuildKit cache mount is empty on ephemeral runners                                                     |

## References

- [Sonatype: 429 error](https://central.sonatype.org/faq/429-error/)
- [Maven Central 403/429 in GitHub Actions - mirror with fallback for Gradle](https://saymyframe.com/blog/maven-central-403-429-github-actions-gradle)
- [Gradle: declaring repositories - repository content filtering](https://docs.gradle.org/current/userguide/declaring_repositories_basics.html#sec:repository-content-filtering)
