# The zpaq-std plugin

`pas/plugin/paia_zpaqstd.pas`: PAIA as a [zpaq-std](https://github.com/YadeWira/zpaq-std)
plugin for codecs for specific formats. The details are in
[doc/PLUGIN.md](https://github.com/YadeWira/PAIA/blob/main/doc/PLUGIN.md).

**Experimental, for `-sat` only**: the codecs have no ZPAQL decoder yet,
so their blocks open only with this plugin, and `-sae` and `-sa` cannot
use them.

## Installing

Built from source for now:

```sh
pas/plugin/build.sh out          # out/paia.so (paia.dylib, paia.dll)
# put it next to zpaq-std as codecs/paia.so, then
zpaq-std a test.zpaq files -sat:paia:paiagif1:paiaflc1:paiaani1:paiaanim1:paiawebp1
```

## The codecs

| index | codec | takes | stream | ZPAQL |
|---|---|---|---|---|
| 0 | `paiagif1` | GIF (also after a MacBinary header) | 8 | none yet |
| 1 | `paiaflc1` | FLI and FLC | 8 | none yet |
| 2 | `paiaani1` | ANI | 8 | none yet |
| 3 | `paiaanim1` | IFF ANIM | 8 | none yet |
| 4 | `paiawebp1` | WebP | 8 | none yet |

Each takes a file by its bytes only. The names carry a version, as
every codec of the family does: a new stream, or another ZPAQL decoder,
comes as a new name (`paiagif2`...), never a change to an old one; no
name ends in `z`, `o` or `8`. A name is frozen when a release first ships
it with a ZPAQL decoder.

## Sizes

On a mixed folder (124 animated files among 105 others, 111.8 MB), the
same method on both sides: `-m1` 81.0 MB alone, 52.1 MB with PAIA's
codecs; `-m5` 70.2 MB alone, 48.5 MB with them, and faster
([[Benchmarks]]).

## Next

The ZPAQL decoders, first GIF's, with PJA's compiler (`tools/zpaql`),
within zpaq-std's limits: H at most 2^26 words, a small M, the PCOMP
well under 64 KB, several files a block.

## `+rcmd`: what PAIA does not take

From zpaq-std 2.9.0, `-sa:...+rcmd` or `-rcmd` sends the files of a
codec's format that it does not take (a damaged or truncated file, say)
to the method the codec recommends, and leaves the rest to `-m`/`-ma`.
PAIA's codecs recommend `-m1` for GIF and WebP (what PAIA leaves of them
is LZW or VP8 data already: `-m5` gains 2.5 % and 0.2 % there, at 300
times the time) and `-m5` for FLI/FLC, ANI and IFF ANIM (8 % of an ANI
against 9.6 % with `-ma:lzma:9`). No `-ma` codec was worth it on any of
the five. How it was measured, and the table: `doc/PLUGIN.md` in the
repository.
