# IMSLP MusicXML and UniFFI source delivery

This archive supplies upstream library sources, notices and the integration's
build/conversion scripts. `manifest.json` records the download URLs and SHA256
digests. `SHA256SUMS` covers every included payload file. It contains no private
IMSLP application source, credentials, user data or application binary.

## Contents

- Verovio 6.3.0, commit `425dd7b6ba26edcecbe345c10b15586d095743d9`: the complete
  upstream archive (`sources/verovio-6.3.0.tar.gz`), including embedded
  libraries, engraving fonts, generated LibMEI code, `emscripten/` build
  scripts and copyright/license notices. The engine is LGPL-3.0-or-later;
  embedded components retain their own licenses. iOS and Android builds disable
  Humdrum support and do not modify the toolkit sources; Web (Clara) serves
  upstream's unmodified npm `verovio@6.3.0` WASM build from the same commit.
- FluidSynth 2.6.0-imslp.1 (iOS and Android): upstream 2.6.0 plus the included
  local CVE-2026-111123 patch. GCEM and Signalsmith Audio Basics are pinned to
  the release's Git tree. Signalsmith's linear, dsp and hilbert-iir
  dependencies are also archived by immutable commit and SHA256, with their
  original notices. Both platforms build it without libsndfile and without
  audio drivers: iOS as a dynamic framework, Android as a shared engine for
  API 24. Neither ships another library with it. Earlier Android builds also
  shipped libsndfile, libogg, libvorbis, FLAC and Opus to read an SF3 bank;
  the app now ships the SF2, so those libraries and their sources are no longer
  part of this bundle.
- FluidSynth 2.4.6 / fluidsynth-emscripten `v2.4.6-em-2` (Web — Clara):
  complete source archive `sources/fluidsynth-emscripten-v2.4.6-em-2.tar.gz`
  (tag commit `99bf7094cf517095b7a944ccf5f74072436bfa3f`, LGPL-2.1-or-later),
  which is a complete fork of FluidSynth 2.4.6 containing its Emscripten
  patches, its embedded OS abstraction (`src/utils/fluid_sys_embedded.*`,
  `fluid_stub_functions.h` — no GLib), and its `emscripten/` build scripts
  (`exports.txt`, `make-exports.js`, `src/post.js`). Clara serves the
  unmodified SF2-only `libfluidsynth-2.4.6.js` (WASM embedded, built without
  `libsndfile`, Ogg/Vorbis, FLAC, Opus, GLib, threads, or OS audio drivers).
  Its sole Git submodule (`test/manual`) holds optional manual-test data, not
  library code, and is not included. The npm package `js-synthesizer@1.13.0`
  (BSD-3-Clause) is used only as the packaging source for its unmodified
  `externals/libfluidsynth-2.4.6.js` (byte-identical to the
  fluidsynth-emscripten release asset) and `externals/LICENSE.fluidsynth.txt`;
  none of `js-synthesizer`'s own JS/TS wrapper code is shipped, so its own
  source is outside LGPL-2.1 corresponding source and is not included here.
- GeneralUser GS 2.0.3: original SF2 bank and its complete License v2.0.
  Android, iOS and Web (Clara) all ship the original SF2. Sample-provenance
  qualifications in the original license are retained.
- MS Basic: complete pinned MIT notice and acknowledgements. This optional
  Debug-only comparison bank is not included in a Release app. Its pinned SF3
  URL and SHA256 are in `setup_debug_ms_basic.sh`; that script converts to SF2.
- UniFFI 0.28.3: the nine locked MPL-2.0 crate archives, including build-time
  components. Their digests match the app's Cargo.lock. Each crate contains its
  source, original license notices and SPDX metadata. The complete MPL-2.0
  text is supplied separately under `build-materials/scripts/licenses/texts/`.
  Including a build-time crate here does not mean its executable code is shipped
  in the app.

FFmpeg is distributed separately through
<https://github.com/imslp/ffmpeg-kit/tree/imslp-v6.0-lgpl-16kb>.

## Verify and unpack

From the unzipped delivery directory, run `shasum -a 256 -c SHA256SUMS`.
Source archives are under `sources/`. Build materials retain their repository
paths under `build-materials/`. Use a fresh working directory when running
upstream build scripts; some scripts remove their own previous build output.
Do not run them in a directory containing unrelated work.

## Rebuild libraries

The app does not compile these libraries. It downloads the builds published
as SHA-256-pinned assets of a separate `imslp-musicxml-binaries-*` release of
[imslp/third-party-sources](https://github.com/imslp/third-party-sources/releases),
made with the build materials below.

### Verovio

Prerequisites: CMake, a C++20 toolchain; Xcode for iOS or Android NDK 27 and
Android SDK CMake 3.22.1 for Android.

Unpack `verovio-6.3.0.tar.gz`. For iOS, configure the included
`build-materials/apps/native/modules/verovio-module/ios/cmake` project with
`VEROVIO_SOURCE` pointing to the unpacked source. The exact two SDK invocations,
framework headers/module map and XCFramework packaging are documented by
`build_verovio_ios.sh`. Its checkout assertions apply when using a Git checkout;
the supplied source archive instead has the digest in `manifest.json`.

For Android, use the source's `cmake` project with the four ABI configurations
and flags from `build_verovio_android.sh`, including `BUILD_AS_ANDROID_LIBRARY=ON` and
`NO_HUMDRUM_SUPPORT=ON`. That script also identifies the packaged Bravura,
Leipzig and text metrics resources. The complete font sources and original
notices remain in the upstream archive.

### Verovio for the web (WASM)

The Clara web reader serves upstream's own WebAssembly build: the unmodified
`dist/verovio-toolkit-wasm.js` of the npm package `verovio@6.3.0`
(SHA-256 `d794119cd5ea83a3e835849945f0289c91ac2bac427f4aa312c7010a800b46bd`),
which the Verovio project published from commit
`425dd7b6ba26edcecbe345c10b15586d095743d9` — the same source as
`sources/verovio-6.3.0.tar.gz` here. Its build scripts are `emscripten/` in
that archive (the non-Humdrum toolkit); follow `emscripten/README.md` with an
Emscripten SDK. IMSLP does not rebuild it, and bit-for-bit reproduction of
upstream's npm build has not been attempted. The site serves the library beside
its LGPL and GPL texts, its fonts' OFL notices and a notice naming this source.

Platforms recorded for this source: iOS and Android (built by IMSLP), Web
(upstream's npm build, unmodified).

### FluidSynth

Before building, unpack the two submodule archives into the corresponding empty
directories in `fluidsynth-2.6.0` (strip each archive's top directory):

- `gcem/`: commit `012ae73c6d0a2cb09ffe86475f5c6fba3926e200`.
- `signalsmith-audio-basics/`: commit `012d2be17b0eb6839628f8c73687c4ccccc1bb01`.

`manifest.json` records their `unpackTo` paths and digests. Missing Signalsmith
silently disables effects that the shipped framework includes, so do not build
from the top-level GitHub archive alone. The upstream `test/manual` submodule
contains optional manual-test data, not library code, and is not included.

Use the included `tools/build_fluidsynth.py` from the score-synth module,
with Python 3.11.8+, CMake 3.24+ and Xcode (iOS/host) or Android NDK 27.1.12297006.
It reads this delivery's `manifest.json` and verifies the included archives under
`sources/`; no Git checkout or moving toolchain download is required. It applies
the local patch, enables Signalsmith reverb/limiter from the pinned sources,
and fails if those features are absent. The upstream version remains 2.6.0;
the runtime reports `2.6.0-imslp.1` to identify the local security revision.

From this delivery's root, for an iOS XCFramework:

```sh
python3 build-materials/apps/native/modules/score-synth-module/tools/build_fluidsynth.py ios --work /tmp/imslp-fluidsynth-rebuild
```

Use `host` instead of `ios` for a static ASan/UBSan test build. The JSON build
record gives the source and output directories. Compile `tests/modulator-bounds.c`
against its `src/libfluidsynth.a`, using the source `include/` and build `include/`
paths, `-fsanitize=address,undefined -fno-sanitize-recover=all -lc++ -lpthread -lm`.
Then run `tests/check-modulator-bounds.py <executable> <outside-output-directory>`.
It creates synthetic sine-wave SoundFonts and exercises the real loader, note-on,
control-change and PCM output, including PMOD, IMOD, DMOD and public API bounds.

For Android, use `android --ndk <NDK>` (CMake 3.24 or later). Each ABI is a
shared library with 16 KiB ELF alignment that links only the NDK's system
libraries and `libc++_shared`. `build_score_synth_android.sh` copies the stripped
libraries and the build's public headers into the module. The NDK/system SDK
and host tools are separate prerequisites. These instructions
do not claim bit-for-bit reproduction across toolchain versions.

### FluidSynth for the web (WASM)

The Clara web reader plays scores with upstream's unmodified WebAssembly build
`libfluidsynth-2.4.6.js` (571,798 bytes, WASM embedded, SHA-256
`42ece3b53ef3289a3b30e0e1ebb4951e9da9987ae6ca975c57a0aabc91237f66`), published
by `fluidsynth-emscripten` release `v2.4.6-em-2` (and distributed byte-for-byte
identically as `externals/libfluidsynth-2.4.6.js` in npm `js-synthesizer@1.13.0`).

Its complete corresponding source is
`sources/fluidsynth-emscripten-v2.4.6-em-2.tar.gz` (tag commit
`99bf7094cf517095b7a944ccf5f74072436bfa3f`, SHA-256
`e1c6d8d159eb824473f68c4cb86c9d76ff9a80b5714595919bd25e3acf2d8500`). It is a
complete fork of FluidSynth 2.4.6 containing the Emscripten patches, the
embedded OS abstraction (`src/utils/fluid_sys_embedded.*`,
`fluid_stub_functions.h`), and the `emscripten/` build files (`exports.txt`,
`make-exports.js`, `src/post.js`).

To rebuild from `sources/fluidsynth-emscripten-v2.4.6-em-2.tar.gz` with an
Emscripten SDK (upstream tested with Emscripten 3.1.10):

```sh
mkdir build && cd build
emcmake cmake -Denable-oss=off -Denable-libsndfile=off -DCMAKE_BUILD_TYPE=Release ..
emmake make
```

This produces `build/src/libfluidsynth-2.4.6.js` with the WASM embedded.
When `CMAKE_SYSTEM_NAME` is `Emscripten`, `CMakeLists.txt` sets `osal=embedded`
(using the in-tree embedded OS abstraction instead of GLib) and disables
threads, network and readline; `-Denable-libsndfile=off` matches the shipped
SF2-only build, which does not link or bundle `libsndfile`, Ogg/Vorbis, FLAC,
Opus, GLib or OS audio drivers. IMSLP does not rebuild this artifact, and
bit-for-bit reproduction of upstream's build has not been attempted. The site serves the library beside its LGPL-2.1 text (`COPYING.LESSER.txt`),
`GeneralUser-GS-2.0.3.sf2` with its license, and a notice naming this source.

Platforms recorded for FluidSynth sources: iOS and Android (FluidSynth
`2.6.0-imslp.1`, built by IMSLP), Web (FluidSynth `2.4.6` via
`fluidsynth-emscripten` `v2.4.6-em-2`, upstream WASM build, unmodified).

### SoundFonts and UniFFI

`build_score_synth_android.sh` and `build_score_synth_ios.sh` document the unchanged
SF2 hash and the patched source build.

`setup_debug_ms_basic.sh` pins the optional bank, its notice and host Python
decoder versions; `sf3_to_sf2.py` is included. Host decoder packages do not enter
the iOS app. The scripts' download steps can use the verified matching files
already present in this archive instead of fetching them again.

UniFFI sources can be obtained directly from each matching `.crate` archive;
they are standard tar.gz archives. No modifications to these upstream crates
are made by this source-delivery change. MPL source availability applies to the
covered files, not to unrelated proprietary application files.

## Publication and release boundary

Source bundles are distributed through the versioned Releases in
<https://github.com/imslp/third-party-sources>. Download the named source ZIP
and its accompanying `.zip.sha256` asset from the release matching the bundle's
`manifest.json`. GitHub's automatically generated repository source archive
does not contain these library sources. Keep old versions available while
corresponding app versions are distributed. The app's source entries link to
the matching published release; components outside that bundle retain their
version-specific upstream source links.

This package is not the private application's object-code/relinking kit. A
recipient's compatible-library replacement/relinking and applicable installation
route under the actual signed-store terms still need separate verification.
An iOS simulator build does not establish that route. Verovio's store metadata
credit and the selected EULA also remain release responsibilities.
