# FreePascal pitfalls

The traps met while writing PAIA, each with how it showed up and the fix.
The family's shared list is in its project rules; these are PAIA's.

| trap | how it showed up | fix |
|---|---|---|
| **Identifiers ignore case** | a parameter `prev` and a function `Prev`, a local `stride` and a function `Stride`, a method `Bit` and its parameter `bit`, a method `B` and a local `b`: "duplicate identifier", or a call parsed as something else | different names; the compiler says where |
| **A variable read before it is set** | the pixel model used `cand` before computing it: compressing and verifying in one process agreed (the same garbage), extracting in another did not | compute it first; the tests compare two builds in two processes, which catches it |
| **64-bit division in C on 32-bit targets** | `i % w` on `int64_t` linked `__divdi3`, which the C object (no runtime) does not have | no 64-bit division in the C: Pascal passes where a batch starts |
| **An external's C name** | `external name 'x'` would not link on 32-bit Windows and macOS, where C names start with `_` | `cdecl; external;` with no name: FreePascal adds the platform's underscore |
| **Exported names on macOS** | FreePascal 3.2.2 exports as written, and dlsym looks for `_name` | export `_zpaqstd_codecs_v1` by hand there (as PJA does) |
| **Paths on Windows** | from Git bash, `pwd` gives `/d/a/...` and `pwd -W` `D:/a/...`; the Windows compiler read neither (it made `D:A:\...`) | pass relative paths |
| **A DLL's heap** | FreePascal 3.2.2's heap in a DLL deletes its lock when the thread that loaded it ends | `paiaheap.pas` (PJA's) first in the plugin's uses, on Windows |
| **A build that fails quietly** | `build.sh` said "built" with the old binary in place; `set -e` does not stop at a failing `[ ] && [ ]` | delete the binaries first, and test them with `if` |
| **zsh is not bash** (the shell around it) | a glob with no match aborted a whole command line | `find`, or quotes |
