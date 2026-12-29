# FFmpeg for VJDeck

Builds the FFmpeg shared libraries and `ffmpeg` CLI that [VJDeck](https://github.com/vjdeck/app)
bundles, and publishes them as release assets. VJDeck's `scripts/fetch-ffmpeg.sh` downloads one
pinned release (tag and SHA-256 of each zip) when a checkout is bootstrapped, and every VJDeck
build includes it.

## Releases

Each release has one zip per architecture. VJDeck's Apple silicon app uses `arm64`; its separate
Intel app uses `x86_64`. Neither is universal.

| Asset | Contents |
| --- | --- |
| `FFmpeg-<version>-arm64.zip` | `lib/` (6 dylibs), `bin/ffmpeg`, `include/` (with `module.modulemap`), `notices/` |
| `FFmpeg-<version>-x86_64.zip` | The same for x86_64 |

Tags are `v<FFmpeg version>-r<n>`, where `n` counts VJDeck builds of that FFmpeg version (a
configure change or a dav1d update bumps it). Never delete or replace a release asset: VJDeck
commits pin their SHA-256.

`v9.1-r1` packages the binaries previously committed to the VJDeck repository, built by
`scripts/build-ffmpeg.sh` with the configuration below.

`v9.1-r2` adds the uncompressed (PCM) audio decoders beyond 16-bit integer and 32-bit float
little-endian: 8, 24 and 32-bit integer, 64-bit float, and the big-endian forms.

## What is built

- FFmpeg 9.1 shared libraries: libavcodec, libavformat, libavfilter, libavutil, libswresample,
  libswscale, plus the `ffmpeg` CLI. Only the decoders, demuxers, parsers, and filters VJDeck uses
  are enabled; VideoToolbox acceleration is on.
- dav1d 1.5.5, built as a static library and linked into `libavcodec.dylib`. There is no separate
  dav1d dylib.
- Install names are `@rpath/<lib>.dylib`. The CLI also gets the rpath
  `@executable_path/../Frameworks`, for its place in `VJDeck.app/Contents/Resources/ffmpeg`.
- macOS 13.0 or later.

## Building

Use an Apple silicon Mac with Xcode Command Line Tools and Homebrew. Install the build tools with
`brew install meson ninja nasm pkg-config`. The script also uses `clang`, `make`, `sysctl`,
`install_name_tool`, `otool`, `curl`, `tar`, `shasum` and `ditto`.

```sh
scripts/build-ffmpeg.sh                # arm64
scripts/build-ffmpeg.sh --arch x86_64  # x86_64, cross-compiled
```

Each run writes `out/FFmpeg-<version>-<arch>/` and `out/FFmpeg-<version>-<arch>.zip`, and prints
the zip's SHA-256. `FFMPEG_BUILD_DIR` (default `.ffmpeg-build`) and `FFMPEG_OUTPUT_DIR` (default
`out`) must be absolute paths when set. `FFMPEG_BUILD_DIR` must contain no whitespace, because
FFmpeg splits its compiler and linker flags on whitespace.

| Source | URL | SHA-256 |
| --- | --- | --- |
| FFmpeg 9.1 | <https://ffmpeg.org/releases/ffmpeg-9.1.tar.xz> | `1a4d394ae63d190a526cd052eb4415c156b5c5e2df37efab41a7de0b8fde2433` |
| dav1d 1.5.5 | <https://downloads.videolan.org/pub/videolan/dav1d/1.5.5/dav1d-1.5.5.tar.xz> | `ca96b1d0ba3f01f55de7231d775892b64994ba061aaeeaaa4f662a390b3abf9e` |

The script verifies both archives before extracting them, including cached copies. An HTTP
failure, partial download, or digest mismatch stops the build. `--prepare-sources` downloads and
extracts the sources without compiling.

### Checking a build

```sh
v=9.1
otool -D out/FFmpeg-$v-arm64/lib/libavcodec.dylib    # @rpath/libavcodec.dylib
otool -L out/FFmpeg-$v-arm64/lib/libavcodec.dylib    # no Homebrew libdav1d.dylib
DYLD_LIBRARY_PATH="$PWD/out/FFmpeg-$v-arm64/lib" \
  out/FFmpeg-$v-arm64/bin/ffmpeg -hide_banner -decoders | grep libdav1d
for f in out/FFmpeg-$v-x86_64/lib/*.dylib out/FFmpeg-$v-x86_64/bin/ffmpeg; do
  echo "$(lipo -archs "$f") $f"                     # x86_64 only
done
arch -x86_64 -e DYLD_LIBRARY_PATH="$PWD/out/FFmpeg-$v-x86_64/lib" \
  out/FFmpeg-$v-x86_64/bin/ffmpeg -hide_banner -decoders | grep libdav1d
```

On an Apple silicon Mac the x86_64 check runs under Rosetta. `arch` drops `DYLD_*` variables
from the environment, so pass them with `-e`.

`tests/build-ffmpeg-source-tests.sh` checks the source pins without compiling: it downloads the
pinned sources to a temporary directory, confirms that corrupt cached archives are rejected, and
removes the directory afterward. `--path-only` checks only the build path guard.

## Publishing a new build

1. Change the pins or configure flags in `scripts/build-ffmpeg.sh` and commit.
2. Build both architectures and check them as above.
3. Create the release from that commit:
   ```sh
   gh release create v9.1-r2 out/FFmpeg-9.1-arm64.zip out/FFmpeg-9.1-x86_64.zip \
     -R vjdeck/ffmpeg --target main --title v9.1-r2 --notes "..."
   ```
4. In VJDeck, update `FFMPEG_RELEASE` and both SHA-256 values in `scripts/fetch-ffmpeg.sh`. The
   script reads the FFmpeg version (and so the zip names) from the tag. If FFmpeg or dav1d
   changed, also update the version in the license notices and credits.

## License

FFmpeg is licensed under the LGPL-2.1-or-later as configured here (no GPL or nonfree components);
dav1d is BSD-2-Clause. Both notices ship in each zip's `notices/`. VJDeck links FFmpeg dynamically,
so the libraries can be replaced (LGPL-2.1 §6(b)). The scripts in this repository are licensed
under the LGPL-2.1 (`LICENSE`).
