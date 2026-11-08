# Reporting bugs

PAIA has no `paia report` yet (the family's command that writes a report
without the file's contents). Until it does, open an
[issue](https://github.com/YadeWira/PAIA/issues) with:

- `paia --version`, the platform (OS, 32 or 64 bits), and the release
  archive or how it was built;
- the command line, and what it printed (with `codec failed`, the file
  was stored as it is: no data was lost, but it is a bug);
- the exit code;
- if you can share it, the file; if not, what it is (format, size, the
  tool that made it).

## Before reporting

- `paia t` the `.paia`: is it damaged, or does it check?
- Try the same file with another build or platform: every one must
  write the same `.paia`.

## Exit codes

0 ok, 1 a file failed, 2 a wrong command line (the family's 3, a bug,
comes with `report`).
