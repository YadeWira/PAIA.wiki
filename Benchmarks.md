# Benchmarks

No other recompressor of these formats was at hand to compare with
(PAIA has no predecessor), so the comparisons are with general-purpose
compressors and with archivers.

## Against general-purpose compressors

Measured on 01/11/2026 with PAIA 0.0.11 (the codec of 0.1.0), each file
alone: compressed, extracted and compared (every one came back the
same); xz `-9e` and 7-Zip `-mx9` (LZMA2) one file at a time. Sizes are
the whole output against the whole input.

| set | files | size | PAIA | xz -9e | 7-Zip |
|---|---|---|---|---|---|
| GIF, sample corpus | 62 | 26.0 MB | **42.07%** | 95.60% | 95.60% |
| GIF, optimized (ffmpeg, ImageMagick `-layers Optimize`) | 8 | 13.1 MB | **52.13%** | 98.15% | 98.12% |
| FLI/FLC | 29 | 18.1 MB | **31.07%** | 46.45% | |
| ANI | 26 | 12.9 MB | **8.16%** | 14.69% | |
| IFF ANIM | 14 | 6.1 MB | **45.08%** | 52.22% | 52.30% |
| WebP, animated (lossless, lossy with alpha) | 11 | 6.0 MB | **77.23%** | 88.99% | 88.99% |

## Against archivers

zpaq-std with PAIA's plugin (`-sat`, the codecs then named without the
`1`), on 01/11/2026, Linux x86-64:

| set | `-m3` | `-m5` | `-m3` + PAIA |
|---|---|---|---|
| 27 real files, 8.6 MB (GIF, FLI/FLC, WebP, IFF ANIM, ANI); zpaq-std 2.0.3 | 5,513,191 | 5,293,241 | **3,972,081** |
| 268 animated files, 175 MB, and 40 PNG/JPG/BMP (zpaq-std's own run, zpaq-std 2.2.0) | 116,637,511 | 110,033,006 (242 s) | **99,132,244** (111 s) |

Every file extracted identical (in zpaq-std's run, with `-t1` and `-t8`).

## Speed

GIF is measured in pixels, not bytes: a GIF holds its pixels compressed
10 to 50 times. On 10 GIFs (20.9 million pixels), one core of a Xeon E5
v4 machine with other work running: about 2.6 million pixels a second
extracting, 1 million compressing (which also decodes, to verify). The
other formats' models are Pascal only: a 2.8 MB FLIC takes 8 s to
compress and verify, a 660 KB lossy WebP 5 s. One file at a time, one
thread.

## How it was measured

- **Sets**: the sample corpus's files of each format, copied (the GIF
  set includes files that are not GIFs; the FLI/FLC and ANI rows count
  the real ones); the optimized GIFs and the animated WebPs made with
  ffmpeg, ImageMagick and gif2webp from the corpus's videos and GIFs.
- **Scripts**: `scripts/bench_dir.sh PAIA DIR WORK` (each file
  compressed, extracted, compared, and xz and 7-Zip on it),
  `scripts/quick.sh PAIA DIR` (PAIA only), `scripts/speed.sh PAIA DIR`
  (best of N, pinned to one core).
- Every model change in `doc/CODEC.md` comes with its numbers, measured
  one change at a time.
