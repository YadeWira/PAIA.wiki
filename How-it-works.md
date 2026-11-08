# How it works

A recompressor has to give back the very bytes it was given while coding
something better than they do. PAIA's tour, in four steps:

1. **Take the file apart.** Each format module finds, by content, the
   image data it takes (GIF images, FLIC chunks, ANI bitmaps, IFF ANIM
   frames, WebP streams); the rest of the file is plain bytes.
2. **Prove the exact rebuild.** GIF: the LZW is decoded to pixels and
   encoded again, and compared, before the image is taken. Everything
   else is walked field by field, so it comes back by construction.
3. **Model and code**, with one arithmetic coder and context-mixing
   models (counters, mixers, adaptive probability maps, match models).
4. **Verify and wrap.** The whole file is decompressed and compared;
   the `.paia` adds the original's size, BLAKE3-128 hash and extension.

## Rebuilding: GIF

LZW leaves an encoder little choice: almost all of them emit the longest
string already in the dictionary. What an encoder does choose is stored:
whether it starts with a clear code, the dictionary size at which it
clears, any code greedy matching would not have chosen (an "exception",
with its place), the end code, the bits after it, the sub-block sizes.
So any LZW stream comes back; an unusual encoder only costs more
exceptions. The pixel model composes each animation's canvas as a viewer
does and first asks, for each pixel, "is it what the canvas shows (or the
transparent index)?": most pixels of an animation end there, with one
binary decision.

## Walking: the other formats

- **FLI/FLC, IFF ANIM**: structure fields to a token model, pixels to a
  model that sees the image as the chunks build it (ANIM: the Amiga's
  double buffering, a delta changing the frame two back).
- **ANI**: bitmap bytes with their channel and place known.
- **VP8L**: Huffman symbols coded as values (literals with their
  neighbours, copies, cache references), the codes kept as their lengths
  were written; palette frames composed on a canvas of colours.
- **VP8**: every decision of the boolean coder, with VP8's own
  probability mixed with contexts VP8 does not use (the coefficients at
  the same place in the neighbouring blocks, as Lepton and packJPG do);
  written back with libwebp's own boolean writer.

The models, their contexts and every measurement are in
[doc/CODEC.md](https://github.com/YadeWira/PAIA/blob/main/doc/CODEC.md);
the file and stream layouts in `pas/paiacli.pas` and `pas/paiacodec.pas`,
and what of them is read forever in
[STABILITY.md](https://github.com/YadeWira/PAIA/blob/main/doc/STABILITY.md).
