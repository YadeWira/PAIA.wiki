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

On 27 real files (8.6 MB): `-m5` 5.29 MB, `-m3` with PAIA's codecs 3.97
MB; on zpaq-std's own 175 MB of animated files, 10% smaller than `-m5`
in less than half the time ([[Benchmarks]]).

## Next

The ZPAQL decoders, first GIF's, with PJA's compiler (`tools/zpaql`),
within zpaq-std's limits: H at most 2^26 words, a small M, the PCOMP
well under 64 KB, several files a block.
