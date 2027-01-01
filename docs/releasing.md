# Releasing to Maven Central

The [release workflow](../.github/workflows/release.yml) runs on every push to
`main`. It releases when something that ships has changed since the last tag:

- the `media` and `ffmpeg` submodules, and `.gitmodules`
- `patches/`, `gradle.properties`, `LICENSE` and `NOTICE`
- `scripts/`, except the checks that don't ship
- `build.gradle.kts`, except plugin versions and task cache inputs

The list lives in the workflow's `Decide whether to release` step. Docs, CI,
checks, the Gradle wrapper and plugin updates don't start a release. They go
out with the next one. When there is nothing to release, the run ends green
and says so.

## Start one by hand

To try again after a failure, without waiting for the next push:

```bash
gh workflow run release.yml --repo putdotio/media3-ffmpeg-decoder --ref main
```

To release although nothing on the list changed, for example to ship a build
with a fixed Android plugin:

```bash
gh workflow run release.yml --repo putdotio/media3-ffmpeg-decoder --ref main -f rebuild=true
```

If a rebuild fails, pass `-f rebuild=true` again when you retry it.

## Version

You don't choose the version. It is `<media3 version>+<build>`. The Media3
version is `releaseVersion` in `media/gradle/libs.versions.toml`. The build
starts at `1` for each Media3 version, and the workflow takes the next number
after the existing tags and Maven Central versions.

Releases run one at a time. Each run releases its own commit. If a later
release already includes that commit, the run releases nothing.

## When a release fails

The workflow builds and verifies the commit, publishes the signed AAR,
sources, Javadoc jar, `ffmpeg-source` archive and POM, then creates the
`v<version>` tag.

- **Verification failed:** nothing was published or tagged. Fix `main`. The next push tries again, even if it changes only docs.
- **Publication failed or was canceled:** wait until Central Portal shows the deployment as published or failed.
  If it was published, an admin creates the tag on that run's commit.
  If it failed or doesn't exist, [start a new run](#start-one-by-hand). A rerun would reuse a version that a later run may have taken.
- **Only the tag failed:** the version is public. Use **Re-run failed jobs** to create the tag.
  A new release refuses to start until the tag exists.

A failed run posts to the Slack channel in the `SLACK_ALERTS_CHANNEL_ID`
repository variable.

**Never delete or move a release tag.**

Publication reads `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`,
`SIGNING_KEY_ID`, `SIGNING_KEY` and `SIGNING_PASSWORD` from the `release`
environment. That environment must allow the `main` branch, and the `v*` tag
ruleset must let GitHub Actions create tags.
