# Building

FreePascal 3.2 and a C compiler (gcc or clang):

```sh
pas/build.sh          # pas/build/paia (Pascal + C), paia-pure (Pascal only), paia-checked
./run_tests.sh        # every test
```

`paia-checked` is built with range and overflow checks and uses the
Pascal model only; `paia` uses the C copy of the GIF pixel model. The
tests compress every sample with both and demand the same `.paia`, extract
and compare, damage a byte and demand a refusal (or the original, when
the byte was the coder's padding), and fail if the codec ever falls back
to storing a sample because of an error of its own.

The samples (`tests/`) are all generated for PAIA: by ImageMagick,
ffmpeg, gif2webp and cwebp, and, for the formats no tool at hand writes
(FLI/FLC, ANI, IFF ANIM), by the scripts in `tests/tools/`.
