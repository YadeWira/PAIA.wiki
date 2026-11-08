# FAQ

**Is it lossless?**
Yes: `paia x` gives back the original file byte for byte, and `paia a`
checks that before writing the `.paia`; extracting checks the size and
the BLAKE3-128 hash.

**Is a `.paia` the same on every platform?**
Yes: every platform and build writes the same bytes, and CI checks it on
every commit (Linux x86-64, arm64, x86, macOS arm64, Windows x64, x86).

**What about files that are not animated images?**
Any file can be given: what PAIA does not take goes through as bytes
(orders 0 to 3 and a match model), and a file it cannot shrink is stored
as it is, 33 bytes larger and its extension's.

**What about damaged files?**
A damaged input is taken apart as far as it parses, and the rest goes as
bytes: it still comes back the same. A damaged `.paia` is refused.

**Threads?**
One file at a time, one thread, for now. The codec has no global state,
so the zpaq-std plugin runs several files at once.

**Old format files?**
PAIA has no predecessor; every `.paia` a release has written opens in
every later version.

**Encryption?**
No: leave that to the tools made for it.

**macOS won't open it?**
The binary is not signed: after checking its hash,
`xattr -d com.apple.quarantine paia` ([[Installing]]).

**How do I report a bug?**
[[Reporting bugs|Reporting-bugs]].
