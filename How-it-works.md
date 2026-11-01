# How it works

A recompressor has to give back the very bytes it was given, while coding
something better than they do. PAIA does it in two ways.

## Rebuilding: GIF

A GIF image is LZW. PAIA decodes it to its palette indices, codes them
with a context-mixing model, and on extraction encodes the LZW again.
That works because LZW leaves an encoder little choice: almost all of
them emit the longest string already in the dictionary. What an encoder
does choose is stored: whether it starts with a clear code, the
dictionary size at which it clears, any code greedy matching would not
have chosen (an "exception", with its place), the end code, the bits
after it, the sub-block sizes. So any LZW stream comes back, and an
unusual encoder only costs more exceptions; each one is rebuilt and
compared before an image is taken.

The pixel model composes each animation's canvas as a viewer does
(offsets, transparency, disposal) and first asks, for each pixel, "is it
what the canvas shows (or the transparent index)?": most pixels of an
animation end there, with one binary decision.

## Walking: everything else

FLI/FLC chunks, ANI bitmaps, IFF ANIM BODYs and deltas, VP8L and VP8
streams are not rebuilt: they are walked field by field, in their own
order, as a decoder reads them, and each field's value is coded by a
model that knows what it is (a run length, a skip, a pixel, a
coefficient, a Huffman symbol...). Extracting walks the same fields and
writes each value back as the stream had it: the same bits, by
construction. Nothing about the encoder has to be guessed.

- **FLI/FLC, IFF ANIM**: structure fields to a token model, pixels to a
  model that sees the image as the chunks build it (and, for ANIM, the
  Amiga's double buffering: a delta changes the frame two back).
- **ANI**: bitmap bytes with their channel and place known.
- **VP8L**: Huffman symbols coded as values (literals with their
  neighbours, copies, cache references), the codes kept as their lengths
  were written; palette frames composed on a canvas of colours.
- **VP8**: every decision of the boolean coder, with VP8's own
  probability mixed with contexts VP8 does not use (the coefficients at
  the same place in the neighbouring blocks, as Lepton and packJPG do);
  written back with libwebp's own boolean writer.

## Shared

One arithmetic coder, integer only (the same bytes on every platform);
models built from counters, logistic mixers, adaptive probability maps
and match models (the forms of lpaq and paq8). The `.paia` container
holds the original's size, BLAKE3-128 hash and extension.
