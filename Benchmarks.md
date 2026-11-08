# Benchmarks

Measured on 08/11/2026 with PAIA at commit 0c383ee (the codec of 0.1.0,
stream version 8), on a machine with two Xeon E5-2697A v4 (64 threads),
Linux x86-64. Every file of every tool was extracted and compared: all
came back byte for byte.

## The sets

The sample corpus's files of each format, recognized by their content
(never by their name), each file once:

| set | files | size | what is in it |
|---|---|---|---|
| GIF | 39 | 36.9 MB | animations and stills from many encoders, ffmpeg's and ImageMagick's optimized ones among them |
| FLI/FLC | 28 | 18.0 MB | Autodesk Animator and later FLICs, 8 bits |
| ANI | 26 | 12.9 MB | animated cursors and icons |
| IFF ANIM | 14 | 6.1 MB | Amiga animations, method 5 deltas |
| WebP | 17 | 14.4 MB | lossless, lossy, lossy with alpha, still and animated |

## Against other compressors

One file at a time, one thread each, 16 files at once. The other tools
that recompress GIF and give it back byte for byte: precomp 0.4.8
(schnaader/precomp-cpp at a11b077, its default: LZMA after
recompressing the GIFs whose LZW it can rebuild) and paq8px v217 `-8`
(hxim/paq8px at c84f576, a context-mixing compressor that decodes a GIF's
LZW when it can). The rest at their strongest: xz `-9e`, 7-Zip `-mx9`
(LZMA2), zstd `--ultra -22 --long=27`, brotli `-q 11 -w 24`, bzip3,
zpaq `-m5`. Each set's whole output against its input.

| set | precomp | paq8px | xz | 7-Zip | zstd | brotli | bzip3 | zpaq | PAIA |
|---|---|---|---|---|---|---|---|---|---|
| GIF | 84.72% | 48.68% | 96.72% | 96.70% | 96.77% | 95.84% | 95.79% | 94.99% | **44.74%** |
| FLI/FLC | 50.66% | 33.18% | 46.44% | 46.44% | 49.25% | 46.12% | 42.08% | 38.53% | **31.00%** |
| ANI | 19.12% | **4.50%** | 14.69% | 14.61% | 18.69% | 16.52% | 14.77% | 12.15% | 8.16% |
| IFF ANIM | 55.04% | **43.85%** | 52.22% | 52.30% | 54.48% | 51.65% | 54.34% | 50.10% | 45.08% |
| WebP | 95.48% | 94.93% | 95.45% | 95.45% | 95.21% | 95.16% | 95.68% | 95.37% | **85.45%** |

Speed on all five sets (88.4 MB), in MB/s of the original, each file
timed on its own (16 at once):

| | precomp | paq8px | xz | 7-Zip | zstd | brotli | bzip3 | zpaq | PAIA |
|---|---|---|---|---|---|---|---|---|---|
| compress | 2.36 | 0.003 | 1.45 | **4.89** | 1.99 | 0.29 | 2.45 | 0.13 | 0.13 |
| decompress | 11.47 | 0.003 | 27.39 | 22.10 | **47.94** | 35.96 | 2.07 | 0.13 | 0.27 |

- **GIF**: the general-purpose compressors save 3 to 5%, as LZW leaves
  little; precomp saves 15%, on the GIFs whose LZW it rebuilds; paq8px
  51%, PAIA 55%.
- **ANI and IFF ANIM**: paq8px's image models do better than PAIA's on
  these bitmaps (4.50% against 8.16%, 43.85% against 45.08%), at about
  2.6 KB/s and 2.5 GB of memory a file.
- **WebP**: the others save about 5% at most, PAIA 15%: it decodes VP8L and VP8 and
  codes their decisions.
- PAIA compresses at zpaq `-m5`'s speed and extracts twice as fast; the
  verification `a` does doubles its time (`--no-verify` skips it).

## Against archivers

One archive per set, 8 threads; every file extracted and compared. Size,
then the time to write / extract. zpaq-std 2.7.0: `-m5`, and `-m3` with
PAIA's plugin (`-sat:paia:paiagif1:paiaflc1:paiaani1:paiaanim1:paiawebp1`);
7-Zip 25.01 `-mx9`.

| set | zpaq-std + PAIA | 7-Zip | zpaq-std -m5 |
|---|---|---|---|
| GIF (39) | **44.82%**, 56.9 / 23.2 s | 96.61%, 6.6 / 0.9 s | 94.53%, 435.2 / 330.6 s |
| FLI/FLC (28) | **31.60%**, 21.5 / 10.0 s | 46.41%, 3.7 / 0.4 s | 38.69%, 67.9 / 69.2 s |
| ANI (26) | **7.15%**, 19.9 / 9.5 s | 9.15%, 2.8 / 0.1 s | 7.90%, 35.0 / 31.1 s |
| IFF ANIM (14) | **45.23%**, 8.6 / 4.6 s | 52.17%, 1.0 / 0.2 s | 49.76%, 25.4 / 26.1 s |
| WebP (17) | **85.55%**, 28.8 / 11.0 s | 95.44%, 1.2 / 0.2 s | 95.21%, 82.5 / 82.0 s |

In a solid archive the cursors share their frames, which 7-Zip and
zpaq-std find too (9.15% and 7.90%, against 14.61% and 12.15% a file);
PAIA keeps a repeated frame once within a file only.

## Speed of PAIA alone

GIF is measured in pixels, not bytes: a GIF holds its pixels compressed 10
to 50 times. On 10 GIFs (20.9 million pixels), one core: about 2.6
million pixels a second extracting, 1 million compressing (which also
decodes, to verify). The other formats' models are Pascal only.

## How it was measured

The scripts are in the repository, `scripts/compare/` (its README says
what each needs): `one.sh` runs one file through one tool and compares,
`summ.py` adds the lines up, `archivers.sh` makes the archives. Older
measurements, one model change at a time, are in `doc/CODEC.md`;
`scripts/bench_dir.sh`, `quick.sh` and `speed.sh` are PAIA's own.
