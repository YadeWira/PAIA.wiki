# PAIA

PAIA (packAnimatedImage Algorithm) recompresses **animated images**
without loss: GIF, WebP, FLI/FLC, ANI and IFF ANIM files shrink, and
`paia x` gives back the original **byte for byte**. It is written in
FreePascal, with the hottest part of the GIF model in C, and no
libraries. It is a **proof of concept**; the first release is
[0.1.0](https://github.com/YadeWira/PAIA/releases/tag/v0.1.0). As in
the whole family, the formats freeze at 1.0.0: until then a file made by
a 0.x version may not open in a later one; from 1.0.0 on, what is
published can be read forever.

```sh
paia a anim.gif          # -> anim.paia
paia x anim.paia         # -> anim.gif, the same file byte for byte
paia t anim.paia         # extract in memory and check
```

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and
`x` checks the size and the BLAKE3 hash the `.paia` carries.

## The family

PAIA belongs to a family of recompressors that share that rule.

| Sibling | Formats | Successor of |
|---|---|---|
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| **PAIA** | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [PJA](https://github.com/YadeWira/PJA) | JPEG and JPEG-LS | [packJPG](https://github.com/YadeWira/packJPG) |

## Pages

- [[What PAIA handles|What-PAIA-handles]]: which formats, which parts of them, and what goes as bytes
- [[Benchmarks]]: sizes against xz and 7-Zip, format by format, and speed
- [[How it works|How-it-works]]: the two ways PAIA takes a format apart and puts it back
- [[Releases]]: downloading the command, and what changed in each version
- [[Building]]: from source, and running the tests

The codec's full notes, with the history of every measurement, are in
[doc/CODEC.md](https://github.com/YadeWira/PAIA/blob/main/doc/CODEC.md).
