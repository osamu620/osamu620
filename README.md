# Osamu Watanabe

I work on image compression and its international standards. In ISO/IEC JTC 1/SC 29/WG 1,
the JPEG committee, I chair the ICQ subgroup.

Here I write codecs and coding tools (JPEG 2000 and HTJ2K, JPEG, entropy coding), and I
like to take a standard all the way to fast running code: SIMD on x86-64 and Arm,
WebAssembly in the browser, and live video over the network.

## OpenHTJ2K

[**OpenHTJ2K**](https://github.com/osamu620/OpenHTJ2K) is my C++ library and
command-line toolset for HTJ2K (ISO/IEC 15444-15) and JPEG 2000 Part 1
(ISO/IEC 15444-1), under the BSD 3-Clause license.

- Encodes and decodes both, tested against the ISO/IEC 15444-4 conformance codestreams.
- Lossless HTJ2K on one thread is 9 to 12 times faster than OpenJPEG on a 4K RGB
  frame ([benchmarks](https://github.com/osamu620/OpenHTJ2K/blob/main/docs/benchmarks.md)).
- Decodes in the browser: try the [live demo](https://htj2k.osamu620.dev/).
- Streams: an RTP receiver for RFC 9828 that keeps up with 4K at 60 fps, and a
  JPIP server with foveated and gigapixel viewers.
- Packaged in [vcpkg](https://vcpkg.io/). An OpenCV backend is in review
  ([opencv/opencv#30673](https://github.com/opencv/opencv/pull/30673)).
- 56 releases in the past year. CI runs about 1,400 tests on Linux, macOS and Windows,
  on x86-64 and Arm.

## Beyond my own repositories

- [OpenEXR](https://github.com/AcademySoftwareFoundation/openexr): two fixes to its lossy
  HTJ2K compression (LJ2K), shipped in OpenEXR 3.5.0. Chunks are padded so that no seams
  show at chunk and tile boundaries
  ([#2633](https://github.com/AcademySoftwareFoundation/openexr/pull/2633)), and each
  codestream declares its padding
  ([#2640](https://github.com/AcademySoftwareFoundation/openexr/pull/2640)).
- [FFmpeg](https://github.com/FFmpeg/FFmpeg/commits?author=osamu620): work on its JPEG 2000
  decoder. HTJ2K placeholder passes, the CAP and CPF markers, and fixes to HT block
  decoding and tile-part handling shipped in FFmpeg 7.1; an integer 9/7 wavelet that passes
  the ISO/IEC 15444-4 conformance tests, in FFmpeg 8.0.
- [vcpkg](https://github.com/microsoft/vcpkg): I keep the `openhtj2k` port up to date
  (six updates merged this year).
- [OpenCV](https://github.com/opencv/opencv/pull/30673): an HTJ2K backend for `imgcodecs`,
  in review, and a CI image that tests it
  ([opencv/ci-gha-workflow#361](https://github.com/opencv/ci-gha-workflow/pull/361)).
- [OSS-Fuzz](https://github.com/google/oss-fuzz/pull/16639): continuous fuzzing for
  OpenHTJ2K, submitted.
- [OpenJPH](https://github.com/aous72/OpenJPH/pull/285): a faster AVX2 path for its HTJ2K
  decoder, proposed.
- [libench](https://github.com/sandflow/libench/pull/9): OpenHTJ2K in a codec benchmark,
  proposed.

## Other projects

| Project | What it is |
|---|---|
| [MatHTJ2K](https://github.com/osamu620/MatHTJ2K) | HTJ2K and JPEG 2000 Part 1 in MATLAB, written to explain the algorithms |
| [JPEGenc](https://github.com/osamu620/JPEGenc) | A JPEG encoder in C++ with SIMD |
| [Streaming-rANS](https://github.com/osamu620/Streaming-rANS) | An experimental streaming rANS entropy coder in C++ |

## Links

[OpenHTJ2K website](https://osamu620.github.io/OpenHTJ2K/) ·
[Live demo](https://htj2k.osamu620.dev/) ·
[X: @osamu620](https://x.com/osamu620)
