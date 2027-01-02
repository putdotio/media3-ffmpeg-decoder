<div align="center">
  <p>
    <img src="assets/icon.png" width="72" alt="put.io boncuk">
  </p>

  <h1>media3-ffmpeg-decoder</h1>
</div>

[AndroidX Media3](https://github.com/androidx/media)'s FFmpeg audio decoder, built with an LGPL build of FFmpeg and published to Maven Central.

```kotlin
implementation("io.put:media3-ffmpeg-decoder:1.11.2+1")
```

The version is `<media3 version>+<build>`. It exposes Media3's `FfmpegAudioRenderer` and `FfmpegLibrary`. The Media3 dependency is the same version.

| | |
| --- | --- |
| Decoders | `ffmpegDecoders` in [gradle.properties](./gradle.properties) |
| ABIs | arm64-v8a, armeabi-v7a, x86_64, x86 |
| Min SDK | `ffmpegMinSdk` in [gradle.properties](./gradle.properties) |
| 16 KB pages | Every library is aligned to 16 KB |

See [Contributing](./CONTRIBUTING.md) to build and check the decoder.
Report security issues privately under the [put.io security policy](https://github.com/putdotio/.github/blob/main/SECURITY.md).

## License

This project is [Apache-2.0](./LICENSE), the license of Media3's module.

The AAR bundles FFmpeg, which is LGPL-2.1-or-later. FFmpeg is built without `--enable-gpl`, `--enable-nonfree` and `--enable-version3`. On arm64, [patches/ffmpeg-lgpl-only.patch](./patches/ffmpeg-lgpl-only.patch) removes FFmpeg's GPL AC-3 NEON assembly, so the ac3 and eac3 decoders run the C implementation. Each AAR carries the exact FFmpeg commit, per-ABI configure lines, LGPL text, FFmpeg's `LICENSE.md` and the third-party notices under `META-INF/media3-ffmpeg-decoder/`. The corresponding source is published next to the AAR on Maven Central as `media3-ffmpeg-decoder-<version>-ffmpeg-source.tar.xz`: the FFmpeg tree that was built, the patch, the JNI wrapper, the build scripts and a `BUILD.txt` with the commands to rebuild FFmpeg and relink `libffmpegJNI.so`. See [NOTICE](./NOTICE).

## Shipping this in an app

An app that bundles this AAR carries FFmpeg under the LGPL. To stay compliant:

- Keep the notices. Show the contents of `META-INF/media3-ffmpeg-decoder/` (`NOTICE`, `LICENSE`, `COPYING.LGPLv2.1`, `FFMPEG-LICENSE.md`) in your app's licenses screen or docs, or ship them next to it.
- Offer the matching source: the `ffmpeg-source` archive of the exact version you ship, from Maven Central or your own host.
- Do not strip the notices with packaging excludes. `packaging { resources { excludes } }` must not match `META-INF/media3-ffmpeg-decoder/**`, including broad patterns like `META-INF/*` or `META-INF/**`.
- Do not prevent users from replacing `libffmpegJNI.so` with one they rebuilt from that archive. `BUILD.txt` has the commands.
