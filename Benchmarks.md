# Benchmarks

Measured on 01/11/2026 with PAIA 0.0.11. Each file compressed, extracted
and compared with the original: every one came back the same. Sizes are
of the whole output against the whole input; xz `-9e` and 7-Zip `-mx9`
(LZMA2) one file at a time, for reference.

| Set | Files | Size | PAIA | xz -9e | 7-Zip |
|---|---|---|---|---|---|
| GIF, sample corpus | 62 | 26.0 MB | **42.07%** | 95.60% | 95.60% |
| GIF, optimized (ffmpeg, ImageMagick `-layers Optimize`) | 8 | 13.1 MB | **52.13%** | 98.15% | 98.12% |
| FLI/FLC | 29 | 18.1 MB | **31.07%** | 46.45% | |
| ANI | 26 | 12.9 MB | **8.16%** | 14.69% | |
| IFF ANIM | 14 | 6.1 MB | **45.08%** | 52.22% | 52.30% |
| WebP, animated (lossless, lossy with alpha) | 11 | 6.0 MB | **77.23%** | 88.99% | 88.99% |

The sample corpus's GIFs include files that are not GIFs (MacBinary,
Maya, Paint Shop Pro, text); its `.fli` and `.ani` sets do too, and the
FLI/FLC and ANI rows count only the real ones. The optimized GIFs and the
animated WebPs were made with ffmpeg, ImageMagick and gif2webp from the
corpus's videos and GIFs.

## Speed

GIF is measured in pixels, not bytes: a GIF holds its pixels compressed
10 to 50 times. On 10 GIFs (20.9 million pixels), one core: about 2.6
million pixels a second extracting, 1 million compressing (which also
decodes, to verify). The other formats' models are Pascal only for now: a
2.8 MB FLIC takes 8 s to compress and verify, a 660 KB lossy WebP 5 s.
