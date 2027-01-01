# Releasing to Maven Central

Start the [release workflow](../.github/workflows/release.yml) on `main`.
Pushes and tags don't start it. Agents start it only when asked.

```bash
gh workflow run release.yml --repo putdotio/media3-ffmpeg-decoder --ref main
```

It releases the commit `main` points to at that moment, even if `main` moves on.
If only docs or CI changed since the last tag, it ends green and releases nothing.

You don't choose the version. It is `<media3 version>+<build>`. The Media3
version is `releaseVersion` in `media/gradle/libs.versions.toml`. The build
starts at `1` for each Media3 version, and the workflow takes the next number
after the existing tags and Maven Central versions.

The workflow builds and verifies the commit, publishes the signed AAR,
sources, Javadoc jar, `ffmpeg-source` archive and POM, then creates the
`v<version>` tag.

- **Verification failed:** nothing was published or tagged. Fix `main` and start the workflow again.
- **Publication failed:** check Maven Central before you retry. It rejects re-uploads.
- **Only the tag failed:** the version is public. Use **Re-run failed jobs** to create the tag.
  A new release refuses to start until the tag exists.
- **Canceled while publishing:** wait until Central Portal shows the deployment as published or failed.
  If it was published, an admin creates the tag on that run's commit.
  If it failed or doesn't exist, use **Re-run failed jobs**.

**Never delete or move a release tag.**

Publication reads `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD`,
`SIGNING_KEY_ID`, `SIGNING_KEY` and `SIGNING_PASSWORD` from the `release`
environment. That environment must allow the `main` branch, and the `v*` tag
ruleset must let GitHub Actions create tags.
