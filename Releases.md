# Releases

Each release has the command for Linux (x86-64, arm64, x86), macOS (Apple
silicon) and Windows (x64, x86), built and checked by CI on its own
platform (every sample of the repository back byte for byte, the same
`.paia` three ways), with `SHA256SUMS`:

```sh
sha256sum -c --ignore-missing SHA256SUMS
tar xzf paia-0.1.0-linux-x86_64.tar.gz
paia-0.1.0-linux-x86_64/paia --version
```

Until 1.0.0 the format may change between versions: a `.paia` made by
one 0.x version may not open in a later one (it is refused, not
misread). From 1.0.0 on, every `.paia` opens in every later version.

## 0.1.0 (01/11/2026)

[The first release](https://github.com/YadeWira/PAIA/releases/tag/v0.1.0),
a proof of concept: GIF, FLI/FLC, ANI, IFF ANIM and WebP (VP8, VP8L,
lossless alpha). Stream version 8, container version 1. Sizes in
[[Benchmarks]].
