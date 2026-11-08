# Library and 7-Zip

**Not yet.** PAIA has no C library and no 7-Zip codec today.

As in the rest of the family, it will be `libpaia`: a C interface
(`paia.h`) and, in the same file, a codec for
[7-Zip](https://7-zip.org) and 7-Zip-zstd, used as a filter in front of
LZMA2 (`-m0=PAIA -m1=LZMA2`). Its method IDs will be PAIA's
experimental ones, `03 7F 40` to `03 7F 4F` (the family's decade for
PAIA), until 1.0.0 brings IDs of its own
([STABILITY.md](https://github.com/YadeWira/PAIA/blob/main/doc/STABILITY.md)).

Meanwhile, `pas/paiacodec.pas`'s `Compress` and `Decompress` are the
in-memory interface for Pascal programs: no global state but read-only
tables, so several threads may call them at once. `Compress` does not
verify its result: decompress it and compare, as the command does.
