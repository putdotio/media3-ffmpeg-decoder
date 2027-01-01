# Releasing to Maven Central

A commit on `main` whose subject starts with `release:` starts the
[release workflow](../.github/workflows/release.yml). Other commits don't.
Agents push a release commit only when asked.

To release what is on `main`:

```bash
git switch main &&
  git pull --ff-only &&
  git commit --allow-empty -m "release: publish the decoder" &&
  git push origin main
```

You don't choose the version. It is `<media3 version>+<build>`. The Media3
version is `releaseVersion` in `media/gradle/libs.versions.toml`. The build
starts at `1` for each Media3 version, and the workflow takes the next number
after the existing tags and Maven Central versions.

The workflow builds and verifies that commit, publishes the signed AAR,
sources, Javadoc jar, `ffmpeg-source` archive and POM, then creates the
`v<version>` tag.

- **Verification failed:** nothing was published or tagged. Fix `main` and push a new release commit.
- **Publication failed:** check Maven Central before you retry. It rejects re-uploads.
- **Only the tag failed:** the version is public. Use **Re-run failed jobs** to create the tag.

**Never delete or move a release tag.**

Publication reads `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`,
`SIGNING_KEY_ID`, `SIGNING_KEY` and `SIGNING_PASSWORD` from the `release`
environment. That environment must allow the `main` branch, and the `v*` tag
ruleset must let GitHub Actions create tags.
