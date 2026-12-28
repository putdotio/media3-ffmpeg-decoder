# Contributing

## Build and check the decoder

Use Linux x86_64 or macOS with Java 21, the Android SDK, CMake 3.21 or newer
and the NDK version in [gradle.properties](./gradle.properties).

```bash
git clone --recurse-submodules --shallow-submodules https://github.com/putdotio/media3-ffmpeg-decoder.git
cd media3-ffmpeg-decoder
./gradlew verify
```

`verify` builds FFmpeg with Media3's `build_ffmpeg.sh`, assembles the AAR
and publishes `<media3 version>-SNAPSHOT` to Maven Local by default.
To test a specific version locally, pass `-Pversion=1.11.2+1` to `verify`.

- [License checks](./scripts/check-ffmpeg-licenses.sh) inspect the objects built for each ABI during `buildFfmpeg`. They reject GPL sources and missing third-party notices.
- [AAR checks](./scripts/check-aar.sh) verify LGPL 2.1, the pinned FFmpeg release, allowed decoders, per-ABI configure lines, 16 KB alignment, all four ABIs, renderer classes and notices.
- [Publication checks](./scripts/check-publication.sh) require a single combined license in the POM, sources and Javadoc jars, and a GPL-free `ffmpeg-source` archive matching the patched FFmpeg tree.
- [Negative controls](./scripts/check-negative-controls.sh) check that broken inputs fail for the expected reasons.

[CI](./.github/workflows/ci.yml) runs [verify-release-shape.sh](./scripts/verify-release-shape.sh)
with a release version and a throwaway signing key.

## Update dependencies

[Renovate](./renovate.json) opens submodule updates. The `media` submodule
sets the Media3 dependency and the base version of this artifact.

Keep FFmpeg on `n7.1.x` while Media3's `build_ffmpeg.sh` passes
`--disable-postproc`. FFmpeg 8 removed libpostproc.

If the license check flags a GPL source, exclude it in
[ffmpeg-lgpl-only.patch](./patches/ffmpeg-lgpl-only.patch). For a missing
third-party notice, replace `path` with the file's path relative to `ffmpeg/`
and add the output to [NOTICE](./NOTICE):

```bash
scripts/classify-license.pl --print-notices ffmpeg <<< 'path'
```

Maintainers: see [Releasing to Maven Central](./docs/releasing.md).
