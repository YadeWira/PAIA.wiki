# Reporting bugs

When PAIA meets a bug, the run ends with exit code 3 and says so:
`This is a bug in PAIA. Please run: paia report FILE and open an issue`.

```sh
paia report anim.gif
```

prints a plain-text report and a link that opens a new
[issue](https://github.com/YadeWira/PAIA/issues) with it filled in:

- PAIA's version and commit, the compilers, the target, the system, the
  processor and the model's path;
- the command line, each path cut to its name;
- the file's size, its BLAKE3-128, its structure (images, chunks,
  streams: sizes and places) and what PAIA does with it.

**Not in it**: no pixels, no metadata contents, no folder names. Check it
before sending. `-o report.txt` writes it to a file; `--with-file` also
copies the file beside it, to attach only if you choose to (GitHub takes a
`.gif` as it is; zip any other first). `paia report` without a file gives
the system part alone.

## Before reporting

- `paia selftest`: does this build pass its own checks on this machine?
- `paia t` the `.paia`: is it damaged, or does it check?
- `paia --cpu=pascal ...`: does the same happen without the C model?

## Exit codes

0 ok, 1 a file failed, 2 a wrong command line, 3 a bug in PAIA.
