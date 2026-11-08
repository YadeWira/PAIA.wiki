# Platforms

| OS | architectures | state |
|---|---|---|
| Linux | x86-64, arm64, x86 | CI on every commit; releases |
| macOS | arm64 (Apple silicon) | CI on every commit; releases |
| Windows | x64, x86 | CI on every commit; releases |

## What CI checks on every platform

`.github/test.sh`, on each of the six:

- the command built three ways: with the C pixel model, without it
  (Pascal only), and with range and overflow checks;
- BLAKE3 against the official vectors;
- every sample of `tests/` compressed by the three builds, which must
  write the same `.paia`, then extracted and compared byte for byte; and
  none of them may fall back to storing a sample because of an error of
  its own;
- the files that the 0.1.0 release wrote (`tests/paia010/`), extracted
  and compared;
- the zpaq-std plugin, built.

Then the last job compares the hash of all the `.paia` files across the
six platforms: they are the same bytes everywhere. Linux x86-64 also runs
`run_tests.sh` (damaged files, the checked build against the release
build).

## What each release carries

The command for the six platforms, checked by the same script first,
and `SHA256SUMS` ([[Installing]]).
