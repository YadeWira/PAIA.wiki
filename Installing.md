# Installing

Each [release](https://github.com/YadeWira/PAIA/releases) has the
command for six platforms, built and checked by CI on each one (every
sample of the repository compressed three ways to the same `.paia`, and
back byte for byte):

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `paia-<version>-linux-x86_64.tar.gz` | built on Ubuntu 24.04 |
| Linux arm64 | `paia-<version>-linux-arm64.tar.gz` | built on Ubuntu 24.04 (arm) |
| Linux x86 | `paia-<version>-linux-x86.tar.gz` | 32 bits |
| macOS (Apple silicon) | `paia-<version>-macos-arm64.tar.gz` | not signed: see below |
| Windows x64 | `paia-<version>-windows-x64.zip` | not signed |
| Windows x86 | `paia-<version>-windows-x86.zip` | 32 bits; not signed |

Each holds `paia` (`paia.exe`), `README.md`, `LICENSE`, `NOTICE` and
`CLI.md`, the command's manual.

## Checking the archive

`SHA256SUMS`, in the same release, has every archive's hash:

```sh
sha256sum -c --ignore-missing SHA256SUMS          # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS      # macOS
```

## macOS

The binary is not signed, so macOS quarantines it on download. After
checking its hash: `xattr -d com.apple.quarantine paia`.

## After installing

```sh
paia --version
paia selftest
```

`selftest` compresses the samples inside the binary on every path of the
model this build has, checks that each gives the expected bytes, and
extracts them back.

The zpaq-std plugin is built from source for now:
[[The zpaq-std plugin|The-zpaq-std-plugin]]. There is no library yet.
