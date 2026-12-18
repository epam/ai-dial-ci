# SCA (Software Composition Analysis)

- [SCA (Software Composition Analysis)](#sca-software-composition-analysis)
  - [Schedule](#schedule)
  - [Scheduled scan](#scheduled-scan)
    - [What is scanned](#what-is-scanned)
    - [Inputs](#inputs)
    - [Gradle projects](#gradle-projects)
    - [Excluding paths from the scan](#excluding-paths-from-the-scan)
    - [Results](#results)
  - [Backport](#backport)
    - [How it works](#how-it-works)
    - [Prerequisites](#prerequisites)
    - [Policy](#policy)
    - [Code owners](#code-owners)
    - [Inputs and secrets](#inputs-and-secrets)
    - [Stopping the backport](#stopping-the-backport)

Two reusable workflows keep dependencies and images of a repository free of known vulnerabilities. The scan logic of both lives in [ai-dial-sec-sca](https://github.com/epam/ai-dial-sec-sca).

See the [README](../README.md#sca) for ready-to-use caller workflows.

## Schedule

Both workflows run once a day, at night (UTC), in this order:

| Workflow       | Example cron (UTC) | Time  |
| -------------- | ------------------ | ----- |
| Scheduled scan | `17 1 * * *`       | 01:17 |
| Backport       | `47 3 * * *`       | 03:47 |

- **Scan first, backport later.** The backport reads the `sca-report` artifact of the latest scan. The gap (about 2.5 hours) is a margin so that the scan, including image targets, is finished even when the runners are busy or the scan is retried. Running them at the same time makes the backport use the artifact of the previous day or, if it is older than `scan-max-age-hours` (48 by default), run its own scan
- **Not at the start of the hour.** GitHub [delays scheduled runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) under high load, which includes the start of every hour, and may drop queued jobs. Use odd minutes, e.g. `17` and `47`, not `0`
- **Different time per repository.** Shift both crons by some minutes (keeping the gap) so that repositories of the organization do not start at once
- **Default branch only.** Scheduled workflows are read from the latest commit of the default branch
- **Inactive public repositories.** GitHub disables scheduled workflows after 60 days without repository activity; re-enable them in the **Actions** tab

## Scheduled scan

`sca_scheduled.yml` scans a repository for known vulnerabilities in its dependencies and images and publishes a report. It is a report, not a gate: findings never fail the run, only a target that could not be scanned does.

No secrets are needed: `GITHUB_TOKEN` is used to read the repository and its releases and to pull images from GHCR.

### What is scanned

- the default branch: source and the `development` tag of each image;
- the latest releases: the newest patch of each of the last `release-lines` minor versions (2 by default) and a newer release candidate, if there is one. Source at the git tag and the image with the same tag.

[Trivy](https://trivy.dev/) scans every target; the packages it finds and the OS packages of the images are also checked against [OSV](https://osv.dev/). Nothing is filtered: all severities, unfixed vulnerabilities and dev dependencies are reported. Gradle projects get lockfiles generated during the scan.

### Inputs

| Input                      | Type    | Default                      | Description                                                                           |
| -------------------------- | ------- | ---------------------------- | ------------------------------------------------------------------------------------- |
| `images`                   | string  | `""`                         | Image names without registry, one per line. Empty: source only                        |
| `registry`                 | string  | `ghcr.io`                    | Registry of the images. Only `ghcr.io` is accessed with a login                       |
| `repository`               | string  | calling repository           | Repository to scan (`owner/name`), e.g. when the workflow runs in a fork              |
| `release-lines`            | number  | `2`                          | How many latest minor versions to scan                                                |
| `osv-image-scan`           | boolean | `true`                       | OSV scan of the image OS packages. Turn off if the image does not fit the runner disk |
| `scan-tag`                 | string  | `""`                         | Manual run: scan only this git tag                                                    |
| `force-image-scan`         | boolean | `false`                      | Manual run: run the OSV image scan even if `osv-image-scan` is off                    |
| `java-version`             | string  | `21`                         | Deprecated, no effect (a non-default value prints a warning). See below               |
| `java-distribution`        | string  | `temurin`                    | Deprecated, no effect (a non-default value prints a warning). See below               |
| `trivy-version`            | string  | `v0.75.0`                    | Trivy version                                                                         |
| `trivy-db-repository`      | string  | mirrors of `trivy-db:2`      | Trivy DB repositories, comma-separated                                                |
| `trivy-java-db-repository` | string  | mirrors of `trivy-java-db:1` | Trivy Java DB repositories, comma-separated                                           |
| `retention-days`           | number  | `90`                         | Retention of the `sca-report` artifact                                                |
| `runs-on`                  | string  | `["ubuntu-24.04"]`           | JSON list of runner labels. The runner needs docker for the image scan                |

### Gradle projects

Temurin 11, 17, 21 and 25 are installed, and for every scanned ref the lockfile step of the engine picks the newest of them that the Gradle of the ref's wrapper can run on. A repository that needs a specific Gradle JVM declares it in `gradle/gradle-daemon-jvm.properties`. A ref without a parseable wrapper Gradle version fails with that reason.

### Excluding paths from the scan

To keep paths that are not shipped (tests, examples) out of the scan, list them in `trivy.yaml` in the repository root:

```yml
scan:
  skip-dirs:
    - test
    - docs/examples
```

### Results

To find the results, open the repository's **Actions** tab, select the **SCA Scan** workflow and open a run. The run summary opens with two tables, one row per branch or tag: the unique vulnerabilities by severity and the vulnerable packages to update, each with how many have a fix. Below are the packages per version with the fixed versions, the dependency chain and where each was seen (source or image), collapsed. The `sca-report` artifact contains the same summary, `report.json` for tools and the raw scanner reports.

A target status in the report can be `ok` (scanned), `failed` (not scanned, the reason is shown, the run fails) or `not_applicable` (nothing to scan, e.g. the image has no such tag). To retry failed targets, use "Re-run failed jobs".

## Backport

`sca_backport.yml` carries security fixes from the development branch to the supported release lines.

### How it works

It runs daily and acts per lane only on need (a new fixable id, a closing development commit, a base digest change): critical findings go out at once, routine ones on the policy `schedule` weekday. Per supported release line (`X.Y`) it keeps up to two draft pull requests: an image lane (base image and OS packages) and a dependency lane (dependency updates). Each pull request lists the CVE ids it closes. The repository CI gates the pull requests and the code owners merge them.

The workflow writes only `sca-backport/**` branches, their pull requests and labels, using a GitHub App token; the caller permissions are read-only.

### Prerequisites

- the daily [scheduled scan](#scheduled-scan) in the repository, whose `sca-report` artifact is the findings source;
- the `dial-sca-fixer` GitHub App installed on the repository and the organization secret `SCA_BACKPORT_APP_PRIVATE_KEY` (its private key) available to it;
- the workflow pushes commits to `sca-backport/**` branches, so ensure there's NO branch protection rule or ruleset (e.g. one with a wildcard pattern) that applies to them, otherwise add a dedicated exclusion or a bypass.

### Policy

The policy lives in `.github/sca-backport.toml`. Start with `dry_run = true`: the run does everything except writing branches, pull requests and labels.

```toml
# .github/sca-backport.toml: policy of the security backport (reviewed by CODEOWNERS)
enabled = true      # false or absent: the repo is not touched
dry_run = true      # first runs: everything except branch, PR and label writes
schedule = "mon"    # weekday (UTC) of the routine run

# allowed_registries = ["registry.npmjs.org", "pypi.org", "files.pythonhosted.org"]
# base_registry = "registry.example.com"

# [lines."1.2"]
# eol = 2027-06-30
# exclude = false
# [lines."1.2".toolchain]
# node = "20"
```

### Code owners

Make the policy and the caller workflow owned by the team, so that nobody changes them without review:

`CODEOWNERS`

```text
/.github/sca-backport.toml  @OWNER_TEAM
/.github/workflows/sca-backport.yml  @OWNER_TEAM
```

### Inputs and secrets

| Name                                           | Kind    | Default                                   | Description                                                                          |
| ---------------------------------------------- | ------- | ----------------------------------------- | ------------------------------------------------------------------------------------ |
| `lines`                                        | input   | the policy window                         | Comma list of `X.Y`; a subset of the window, never an extension                      |
| `force`                                        | input   | `false`                                   | On-demand run: act at once, skip the hash and schedule checks                        |
| `dry-run`                                      | input   | `false`                                   | Can only force a dry run on; `dry_run` in the policy is the other source             |
| `dev-branch`                                   | input   | `development`                             | Branch the picks come from                                                           |
| `scan-workflow`                                | input   | `sca-scan.yml`                            | Workflow file of the daily scan whose artifact is the findings source                |
| `scan-artifact`                                | input   | `sca-report`                              | Artifact name (`report.json`, schema 4)                                              |
| `scan-max-age-hours`                           | input   | `48`                                      | An older artifact, or a window line absent from it, means an own scan instead        |
| `min-release-age-days`                         | input   | `3`                                       | Minimum registry age of a version a pick introduces                                  |
| `trivy-version`                                | input   | empty                                     | Trivy version for manifest-level scans; empty means the version pinned in the engine |
| `trivy-sha256`                                 | input   | empty                                     | Checksum of the Trivy archive when `trivy-version` is not the engine pin             |
| `app-client-id`                                | input   | none                                      | Client ID of the GitHub App (not the App ID)                                         |
| `app-slug`                                     | input   | none                                      | Slug of the App; its bot identity `<app-slug>[bot]` marks the fixer's own commits    |
| `app-private-key`                              | secret  | none                                      | Private key of the App                                                               |
| `GPR_USERNAME`, `GPR_PASSWORD`                 | secrets | `github.actor` and the job `GITHUB_TOKEN` | Package registry read; set only for registries the workflow token cannot read        |
| `BASE_REGISTRY_USER`, `BASE_REGISTRY_PASSWORD` | secrets | none                                      | Private base image registry; without them such images are left as is                 |

### Stopping the backport

To stop the backport in a repository, set `enabled = false` in the policy or disable the caller workflow on the Actions tab
