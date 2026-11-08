# Building

FreePascal 3.2 and a C compiler (gcc or clang):

```sh
pas/build.sh          # pas/build/paia (Pascal + C), paia-pure (Pascal only), paia-checked
./run_tests.sh        # every test
sh .github/test.sh    # what CI runs (FPC=, CC=, PAIA_OUT= choose the tools and the folder)
```

- `paia`: the release build (`-dPAIA_FAST`), with the C pixel model
  (`pas/paiapix.c`, built by `pas/build_c.sh`: no library, no runtime,
  `-fwrapv`, no position-independent code on 32-bit x86).
- `paia-pure`: the same without C (`-dPAIA_PURE`): the same bytes.
- `paia-checked`: range and overflow checks, Pascal only: the reference.

## 32-bit Linux

```sh
scripts/fpc-i386.sh /tmp/fpc-i386        # a 32-bit FreePascal from Debian's packages
FPC=/tmp/fpc-i386/fpc CC="clang -m32" PAIA_OUT=build/ci32 sh .github/test.sh
```

## Windows

CI builds with FreePascal 3.2.2's win32 and win64 installer and MSYS2's
MinGW-w64 clang (x64) or gcc (x86), from Git bash, with relative paths
(see [[FreePascal pitfalls|FreePascal-pitfalls]]).

## The plugin

`pas/plugin/build.sh <out dir>`: the zpaq-std plugin for the platform it
runs on ([[The zpaq-std plugin|The-zpaq-std-plugin]]).

## The tests

| | what it covers |
|---|---|
| `run_tests.sh` | BLAKE3; every sample through the checked and the release builds (the same `.paia`), extracted and compared; a byte damaged in each `.paia` (refused, or the original); `a` never ending with an error of its own; the files of 0.1.0; the command from the outside (`tests/cli.sh`, 133 cells) |
| `.github/test.sh` | the three builds, `selftest` of each, the samples, the files of 0.1.0, the stream hash for CI's cross-platform check, the plugin |

The samples are all made for PAIA (`tests/README.md`): by ImageMagick,
ffmpeg, gif2webp and cwebp, and by `tests/tools/mk*.py` for the formats
no tool at hand writes (FLI/FLC, ANI, IFF ANIM).
