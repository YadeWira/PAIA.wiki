# PAIA

PAIA (packAnimatedImage Algorithm) recompresses **animated images**
without loss: on the sample corpus, GIF to 45% of its size, FLI/FLC to
31%, ANI to 8%, IFF ANIM to 45%, WebP to 85% (xz -9e: 97%, 46%, 15%,
52%, 95%; [[Benchmarks]]). The original comes back **byte for byte**, verified
before anything is written. FreePascal, with the GIF pixel model's core
in C; no libraries. The latest release is
[0.1.0](https://github.com/YadeWira/PAIA/releases/tag/v0.1.0).

```sh
paia a anim.gif          # -> anim.paia
paia x anim.paia         # -> anim.gif, the same file byte for byte
```

## The family

PAIA belongs to a family of recompressors that share that rule.

| Sibling | Formats | Successor of |
|---|---|---|
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| **PAIA** | animated images (GIF, WebP, FLI/FLC, ANI, IFF ANIM) | (new) |

## Pages

- [[Installing]]: the release archives, checking them
- [[Using paia|Using-paia]]: the commands, switches and exit codes
- [[What PAIA handles|What-PAIA-handles]]: which formats and parts of them, and what goes as bytes
- [[Benchmarks]]: sizes against xz, 7-Zip and zpaq-std, and speed
- [[Safety and robustness|Safety-and-robustness]]: damaged files, verification, writing
- [[Reporting bugs|Reporting-bugs]]: what to send
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: PAIA's codecs in zpaq-std archives
- [[Library and 7-Zip|Library-and-7-Zip]]: not yet
- [[Platforms]]: what is built and tested where
- [[Building]]: from source, and the tests
- [[Source layout|Source-layout]]: which file does what
- [[FreePascal pitfalls|FreePascal-pitfalls]]: the traps met on the way
- [[How it works|How-it-works]]: a short tour
- [[Releases]]: what changed in each version
- [[FAQ]]

The reference is in the repository's `doc/`:
[CLI.md](https://github.com/YadeWira/PAIA/blob/main/doc/CLI.md),
[CODEC.md](https://github.com/YadeWira/PAIA/blob/main/doc/CODEC.md) (the
models, with every measurement),
[PLUGIN.md](https://github.com/YadeWira/PAIA/blob/main/doc/PLUGIN.md) and
[STABILITY.md](https://github.com/YadeWira/PAIA/blob/main/doc/STABILITY.md):
no format is frozen yet, but every `.paia` a release has written opens
in every later version.
