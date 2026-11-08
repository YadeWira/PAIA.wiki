# Safety and robustness

| | PAIA |
|---|---|
| a bit flipped in a `.paia` | refused (size or BLAKE3-128 hash), unless it was in the arithmetic coder's padding, where the original still comes back, as the hash proves |
| a truncated `.paia` | refused |
| damaged or hostile input files | taken apart within their own bounds: what does not parse goes as bytes; the zpaq-std plugin went through 300 damaged and truncated files with no failure |
| a codec bug | `a` decompresses and compares before writing; the file is then stored as it is, and the run ends with 3 (a bug) |
| any other bug | caught, reported with what to do (`paia report`), exit 3; nothing half written |
| a `.paia` from a later version | refused as "unknown stream version", never misread |
| a `.paia` from an earlier release | read: tests check it on every platform |
| killed while writing | the output is a temporary, flushed to the disk, renamed, its folder flushed: never a half file under the final name. SIGINT, SIGTERM, SIGHUP and SIGPIPE delete the temporaries; what a `kill -9` or a power cut leaves is named by the next run, and `--clean-temps` deletes it |
| a power cut | an output is whole or not there |
| an output that exists | an error, unless `-f`; a symbolic link with its name is never written through |
| a huge declared size | refused before decoding (`--max-output`, 256 MB by default) |
| the same bytes everywhere | every platform and build writes the same `.paia` (CI) |

## Against the other tools that recompress GIF

Measured on 08/11/2026 (`scripts/compare/flips.py` and `fuzz.py`), on
five small GIFs of the GIF set (3 to 4 KB) for the flips and seven for the
damaged inputs; precomp 0.4.8 and paq8px v217 `-8` as in
[[Benchmarks]].

| | PAIA | precomp | paq8px |
|---|---|---|---|
| 1,000 single-bit flips in the compressed file: a wrong GIF given back without an error | **0** | 198 | 960 |
| the same flips: a wrong GIF left under the output's name, error or not | **0** | 971 | 996 |
| the same flips: refused, nothing written | 996 | 1 | 4 |
| 1,000 damaged GIFs (1 to 8 random bytes changed) taken that do not come back | **0** | 0 | 0 |
| checks the original's size and hash when extracting | **yes** (BLAKE3) | no | no |
| decompresses its whole output and compares before writing | **yes** | no (only each stream it rebuilds) | no |
| a symbolic link at the output's name | replaced with `-f`, refused without; never written through | asks, and writes nothing without an answer | **written through** |
| killed (`kill -9`) while compressing an 8 MB GIF | nothing under the output's name | an empty file there | an empty file there |

PAIA's 4 other flips fell in the arithmetic coder's padding: the original
came back, as the hash proved. Of paq8px's wrong files, 34 took over two
minutes to decode a 3 KB GIF.

## By design

- **Verified before written**, both ways: the original's size and hash
  travel in the `.paia`; extracting checks both before writing.
- **Bounds before decoding**: the declared size is checked against the
  payload and the user's limit before anything is decoded, and is the
  decoder's cap.
- **Range and overflow checks**: the checked build has them everywhere,
  and the tests demand that it writes the same `.paia` as the release
  build.

## What PAIA does not do

- **No repair**: a damaged `.paia` is refused, not mended.
- **No authentication or encryption**: the hash finds damage, not
  tampering by someone who rewrites the hash too.
