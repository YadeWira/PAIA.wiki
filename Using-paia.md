# Using paia

The manual is [doc/CLI.md](https://github.com/YadeWira/PAIA/blob/main/doc/CLI.md).

```
paia a [options] FILE...    compress each FILE into FILE's name with .paia
paia x [options] FILE...    extract each .paia into its name with the original's extension
paia t [options] FILE...    test: extract in memory and check, write nothing
paia --version
```

| switch | |
|---|---|
| `-o DIR` | write into DIR instead of next to each input |
| `-f` | overwrite an output that exists |
| `-q` | quiet: only errors |

```sh
paia a anim.gif                 # -> anim.paia
paia x anim.paia                # -> anim.gif
paia a -o packed *.gif *.webp   # many at once, into packed/
paia t packed/*.paia            # check them
```

## What to expect

- **No overwrite without `-f`**: an output that exists is an error.
- **The extension is kept**: `anim.gif` comes back as `anim.gif`, from
  `anim.paia`.
- **Any file can be given**: PAIA finds the image data it takes by the
  content, whatever the name, and codes everything else as plain bytes.
  A file it would not make smaller is stored as it is: 37 bytes more,
  and its extension's.
- **`a` verifies before writing**: it decompresses its own result and
  compares it with the input; if they differ (a bug), it stores the
  file as it is and says `codec failed`.

## Exit codes

| code | |
|---|---|
| 0 | every file went well |
| 1 | a file failed (missing, damaged, an output that exists) |
| 2 | a wrong command line |

## Not yet

The family's commands `list`, `info`, `report`, `bench` and `selftest`,
the switches `--stats`, `--json`, `--cpu` and `-th` (threads), exit
code 3 for a bug and the signal codes, and durable writes (fsync) are
not in PAIA yet; they are the next step for its command.
