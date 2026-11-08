# Using paia

The manual is [doc/CLI.md](https://github.com/YadeWira/PAIA/blob/main/doc/CLI.md):
every switch, the `--json` fields, and why each choice. The command is the
family's (the same as PJA's `pja` and PPA's `ppa`), with PAIA's formats.

```
paia a [options] FILE...     compress:  anim.gif -> anim.paia
paia x [options] FILE...     extract:   anim.paia -> anim.gif (the original's extension)
paia list FILE...            what each .paia holds
paia t FILE...               test each .paia: extract and verify in memory, write nothing
paia info FILE...            the structure of each file, and what PAIA does with it
paia report [FILE]           a bug report, and a link to open an issue with it
paia bench FILE...           how fast this machine runs a, a --no-verify and x on them
paia selftest                the samples inside the binary, on every path of the model
paia --version, -V           the build, the compilers, the system
```

| switch | |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output |
| `-th N`, `--threads=N` | threads (the processors, up to 8): several files at once |
| `--max-output=SIZE` | `x`, `t`: refuse a declared original above SIZE (256M; 0 = no limit) |
| `--keep-corrupt` | `x`: keep an output that does not verify as `NAME.corrupt` |
| `--no-verify` | `a`: do not decompress the stream to check it (about twice as fast; the same `.paia`) |
| `--no-sync` | do not wait for each output to reach the disk |
| `--clean-temps` | delete what an interrupted run left where this one writes |
| `-n`, `--dry-run` | everything but writing |
| `-q`, `--quiet` | only errors |
| `--stats`, `--json` | where each file's time went; a JSON object a file |
| `--cpu=pascal\|c` | the model's path (the same bytes; for comparing or chasing a bug) |

```sh
paia a anim.gif                     # -> anim.paia
paia x anim.paia                    # -> anim.gif, the same file byte for byte
paia a -o packed/ *.gif *.webp      # many at once, into packed/
paia t packed/*.paia                # check them
paia info anim.gif                  # its images, and what paia a would make of it
```

## What to expect

- **No overwrite without `-f`**, and two inputs of one run never share an
  output.
- **The extension is kept**: `Anim.GIF` comes back as `Anim.GIF`.
- **Any file can be given**: PAIA finds the image data it takes by the
  content, whatever the name, and codes everything else as plain bytes;
  `a`'s line says what it took (`(5 of 5 GIF images)`). A file it would
  not make smaller is stored as it is: 33 bytes more, and its
  extension's.
- **Nothing is written that did not verify**: `a` decompresses its own
  result and compares; `x` checks the size and the BLAKE3-128 hash. Each
  output is a temporary flushed to the disk before it takes its name
  ([[Safety and robustness|Safety-and-robustness]]).

## Exit codes

| code | |
|---|---|
| 0 | every file went through |
| 1 | a file failed (missing, damaged, an output that exists) |
| 2 | a wrong command line |
| 3 | a bug in PAIA: see [[Reporting bugs|Reporting-bugs]] |
| 130, 143, 129, 141 | ended by SIGINT, SIGTERM, SIGHUP, SIGPIPE (its temporaries deleted) |
