# Source layout

| file or folder | what it does |
|---|---|
| `pas/paiacli.pas` | the command, and the `.paia` file (header, hash, extension) |
| `pas/paiacodec.pas` | the codec stream: finds what each format module takes, codes the plain bytes and the records |
| `pas/paiaarith.pas` | the arithmetic coder, counters, mixer, adaptive probability maps, match model |
| `pas/paiamodel.pas` | the plain-bytes model, and GIF's pixel model (Pascal, and the C path's dispatch) |
| `pas/paiapix.c` | GIF's pixel model in C, the same operations as the Pascal |
| `pas/paiagif.pas` | GIF: finding the images, the LZW taken apart and rebuilt |
| `pas/paiafli.pas` | FLI and FLC chunks, field by field |
| `pas/paiadib.pas` | ANI bitmaps, and the bitmap model the others share |
| `pas/paiaiff.pas` | IFF ANIM BODY and Byte Vertical Delta frames |
| `pas/paiawebp.pas` | WebP VP8L streams (and lossless alpha), and the canvas of colours |
| `pas/paiavp8.pas`, `paiavp8tables.inc` | WebP VP8 frames: the boolean coder's decisions; libwebp's tables |
| `pas/paiablake3.pas` | BLAKE3 (from PJA) |
| `pas/paia.inc` | the options every unit shares (range and overflow checks) |
| `pas/build.sh`, `pas/build_c.sh` | the three builds; the C object |
| `pas/plugin/` | the zpaq-std plugin (`paia_zpaqstd.pas`, `paiaheap.pas` for Windows, `build.sh`) |
| `pas/tests/` | BLAKE3's test and vectors |
| `tests/` | the samples; `tests/paia010/`, files the 0.1.0 release wrote; `tests/tools/`, the sample writers |
| `scripts/` | benchmarks (`bench_dir.sh`, `quick.sh`, `speed.sh`), the 32-bit FreePascal (`fpc-i386.sh`) |
| `doc/` | CLI, CODEC, PLUGIN, STABILITY, FORMATS, releases' notes |
| `.github/` | CI (`test.sh`, `workflows/ci.yml`) and releases (`workflows/release.yml`) |
