# Development

## Building

```shell
./gradlew              # default tasks: spotlessApply build
./gradlew build        # compile, test, check formatting, changelog, coverage
./gradlew spotlessApply
```

The build uses a JDK 25 toolchain (provisioned by Gradle if missing). The main sources are compiled with
`--release 8`, so the modules work on Java 8, while tests are compiled with `--release 17`, as JUnit 6 requires it.
`module-info.java` lives in `src/main9/java` of each module and is compiled with Java 9 into `META-INF/versions/9` of a
multi-release JAR, so the modules are JPMS modules on Java 9+. Tests run on the JVM that Gradle itself runs on, so
starting Gradle on Java 17, 21 or 25 verifies the modules on that runtime - which is what CI does.

Main sources are therefore limited to Java 8: no `List.of`, `var`, records, switch expressions or pattern matching.

`jsenml-facade` is resolved from Maven Central. To build against its local changes, run `./gradlew publishToMavenLocal`
in it, set its version in `gradle/libs.versions.toml` and add `mavenLocal()` to the repositories in
`settings.gradle.kts`.

## Project layout

*   `jsenml-json-jackson2`, `jsenml-cbor-jackson2` - one module per representation, each with its codec, provider and
    Jackson 2 module.
*   `build-logic/` - convention plugins shared by the modules: Java setup, ErrorProne with NullAway, Kover, publishing.
*   `build.gradle.kts` - the root build: Spotless, aggregated coverage and the changelog tasks.
*   `CHANGELOG.md` - notable changes, see [Changelog](#changelog).
*   `docs/` - these pages.

Versions of all dependencies are in `gradle/libs.versions.toml`.

## Code quality

*   **Formatting:** Spotless with google-java-format for Java. Run `spotlessApply` instead of formatting by hand; `build`
    fails on unformatted code.
*   **Static analysis:** Error Prone with NullAway. Packages are `@NullMarked` (JSpecify), nullable types are annotated
    explicitly.
*   **Coverage:** Kover, aggregated from all modules into `build/reports/kover`.
*   **Javadoc:** every public type and method is documented, including overrides.

## Testing

JUnit 6 and AssertJ; test methods are named `givenX_whenY_thenZ`. Behavior that every backend shares is tested by
`AbstractSenmlJsonCodecTest` and `AbstractSenmlCborCodecTest`, copied together with `RfcExamples` from `jsenml-facade`.
Change them there and update the copies here.

## CI

GitHub Actions:

*   `ci.yml` - on pushes and pull requests to `main` and `release/**` branches, weekly and manually: Gradle on Java 17,
    21 and 25 (compilation always uses the JDK 25 toolchain, tests run on the Java Gradle runs on). Pushes run only when
    code, build files or the changelog change. Pull requests of Dependabot are approved and set to auto-merge (squash)
    once the build passes.
*   `wiki.yml` - publishes `docs/` to the wiki on pushes to `main` that change `docs/`, see below.
*   `release.yml` - publishes the modules when a tag `vX.Y.Z` is pushed, see [Releasing](#releasing).

Dependabot updates GitHub Actions and direct Gradle dependencies, skipping major versions and the Gradle wrapper.

## Changelog

Notable changes are listed in [`CHANGELOG.md`](https://github.com/jsenml/jsenml-jackson2/blob/main/CHANGELOG.md) in
the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format and managed with the
[Gradle Changelog Plugin](https://github.com/JetBrains/gradle-changelog-plugin). Add an item to the matching group of
the `[Unreleased]` section in the same change as the behavior it describes. Every entry starts with a capital letter and
ends with a period, an exclamation mark or a question mark, also when wrapped to more lines; `verifyChangelog`, which
`check` (and so `build`) depends on, fails with the line number of an entry that does not.

[Releasing](#releasing) starts with turning `[Unreleased]` into the released version, committed before tagging:

```shell
./gradlew -Pversion=<version> patchChangelog
```

The task adds a `## [<version>] - <date>` section with the unreleased items, leaves a new empty `[Unreleased]` section
and updates the comparison links at the end of the file. The command is the same for every release, also when nothing
was added to `[Unreleased]`: the plugin skips a release without notes, so the build then supplies the note
`- No notable changes.` under `### Changed`. Notes written in `[Unreleased]`, or given explicitly with `--release-note`,
are never replaced. Notes of a version are printed by:

```shell
./gradlew getChangelog --project-version=<version> --no-header --console=plain -q
./gradlew getChangelog --unreleased --no-header --console=plain -q
```

The version has to be given explicitly (`-Pversion`) for `patchChangelog`, as `gradle.properties` holds only the
snapshot version of the next release (e.g. `1.0.0-SNAPSHOT`): releases pass the version with `-Pversion`.

## Releasing

Release the modules after `jsenml-facade`, which they depend on.

1.  Set the released version of `jsenml-facade` in `gradle/libs.versions.toml` and commit it.
2.  Run `./gradlew -Pversion=X.Y.Z patchChangelog`, which turns `[Unreleased]` into `[X.Y.Z] - YYYY-MM-DD`, see
    [Changelog](#changelog).
3.  Commit the changelog with the message `Release X.Y.Z` and push it. Wait for the CI of that commit to pass.
4.  Create the annotated tag `vX.Y.Z` with the message `Release X.Y.Z` using
    [`tools/tagrelease`](https://github.com/jsenml/jsenml-jackson2/blob/main/tools/tagrelease) (`./tools/tagrelease
    X.Y.Z`), which checks the format, and push it: `git push origin vX.Y.Z`. This starts the `Release` workflow
    (`release.yml`), see [Publishing](#publishing).
5.  Publish the uploaded deployment by hand in the [Central Portal](https://central.sonatype.com/publishing/deployments).
6.  Set `version` in `gradle.properties` to the next snapshot, e.g. `1.0.1-SNAPSHOT`, commit it with the message
    `Update snapshot version` and push.
7.  After a release made on a maintenance branch, merge or cherry-pick its `CHANGELOG.md` entry to `main`.

A pre-release is a tag with a suffix, e.g. `v1.0.0-M1` or `v1.1.0-RC1`; it is published the same way. The workflow runs
for tags matching `vX.Y.Z` and `vX.Y.Z-suffix` only and publishes the tag name without the `v` as the version, so the
version in `gradle.properties` does not matter for it. It does not create a GitHub release or change the changelog.

Pushing a tag is a point of no return for the version: a published version cannot be replaced in Maven Central. If the
workflow fails before the upload, fix the cause, delete the tag (`git push --delete origin vX.Y.Z`, `git tag -d vX.Y.Z`)
and tag again.

## Publishing

`./gradlew publishToMavenLocal` installs the modules to the local Maven repository.

Releases are uploaded to the Maven Central Portal by the [`nmcp`](https://github.com/GradleUp/nmcp) settings plugin,
configured in `settings.gradle.kts`, which uploads all modules as one deployment:

```shell
./gradlew -Pversion=<version> -Psign nmcpPublishAggregationToCentralPortal
```

The task reads the Central Portal user token from `PUBLISHING_USERNAME` and `PUBLISHING_PASSWORD`, and the PGP key used
with `-Psign` from `SIGNING_KEY` and `SIGNING_PASSWORD`. The publishing type is `USER_MANAGED`, so the uploaded
deployment is published manually in the Central Portal.

The `Release` workflow runs this task with the version taken from the tag, using these four values as the secrets
`PUBLISHING_USERNAME`, `PUBLISHING_PASSWORD`, `SIGNING_KEY` and `SIGNING_PASSWORD` of the GitHub environment `release`,
which has to be created in the repository settings. Add required reviewers there to approve each upload.

## Architecture decisions

Decisions not to do something that looks obvious, and why, are recorded in `docs/adr/`:

*   [1. Keep the Jackson 2 backends][adr-1]

Read them before proposing one of these changes; if a decision changes, add a new record instead of editing the old one.

## Documentation

*   `README.md` - a short overview with a few minimal use cases.
*   `docs/` - the full documentation, published to the GitHub wiki by the `wiki.yml` workflow: `docs/README.md` becomes
    the wiki's Home page, `_Sidebar.md` and `_Footer.md` its sidebar and footer, and `./Page.md` links are rewritten to
    wiki links. Link files outside `docs/` with absolute GitHub URLs, as the wiki has no access to the repository tree.

The sync is one-way: every publish replaces the wiki with `docs/`. Before the first publish, create any page in the
wiki manually, as the wiki's Git repository exists only after that. Update the pages in the same change as the behavior
they describe.

[adr-1]: https://github.com/jsenml/jsenml-jackson2/blob/main/docs/adr/0001-keep-jackson-2.md
