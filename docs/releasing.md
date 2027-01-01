# Releasing to Maven Central

Pushing a `v*` tag starts the [release job](../.github/workflows/ci.yml).
It publishes only after **Verify AAR** passes on the tagged commit.
A failed check uses up the build number, so first run the
[CI workflow](../.github/workflows/ci.yml) by hand on `main`.

Use `v<media3 version>+<build>`. Read `releaseVersion` from
`media/gradle/libs.versions.toml` at that commit. Start at `1` for each
Media3 version and increment for each new build. [Gradle](../build.gradle.kts)
rejects a mismatched version, zero or leading zeros.

Maven Central rejects re-uploads. **Never delete or re-push a release tag.**
Use a new build number even after a failed attempt.

Set `COMMIT` to the commit SHA and `TAG` to the unused tag name:

```bash
git fetch origin main --tags &&
  git merge-base --is-ancestor "$COMMIT" origin/main &&
  git tag "$TAG" "$COMMIT" &&
  git push origin "refs/tags/$TAG"
```

The release job checks that the commit is on `main`, runs `verify` with the tagged
version, then signs and publishes the AAR, sources, Javadoc jar,
`ffmpeg-source` archive and POM. It reads `MAVEN_CENTRAL_USERNAME`,
`MAVEN_CENTRAL_PASSWORD`, `SIGNING_KEY_ID`, `SIGNING_KEY` and
`SIGNING_PASSWORD` from the protected `release` environment.
