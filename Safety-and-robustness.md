# Safety and robustness

| | PAIA |
|---|---|
| a bit flipped in a `.paia` | refused (size or BLAKE3-128 hash), unless it was in the arithmetic coder's padding, where the original still comes back, as the hash proves |
| a truncated `.paia` | refused |
| damaged or hostile input files | taken apart within their own bounds: what does not parse goes as bytes; the zpaq-std plugin went through 300 damaged and truncated files with no failure |
| a codec bug | `a` decompresses and compares before writing; the file is then stored as it is (`codec failed`) |
| a `.paia` from a later version | refused as "unknown stream version", never misread |
| a `.paia` from an earlier release | read: tests check it on every platform |
| killed while writing | the output is written under a temporary name and renamed: never a half file under the final name |
| an output that exists | an error, unless `-f` |
| the same bytes everywhere | every platform and build writes the same `.paia` (CI) |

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
- **Not yet**: fsync of the file and its folder, cleaning up temporary
  files after a signal, `--clean-temps` (the family's durable writes).
