# What PAIA handles

Files are recognized by their content, never by their name.

## Modeled

| format | what is taken | since |
|---|---|---|
| **GIF** | every image of every GIF stream in the file (after a MacBinary header, two GIFs one after the other...), with complete sub-blocks; any LZW encoder; each animation's canvas composed (offsets, transparency, disposal, interlacing) | 0.1.0 |
| **FLI / FLC** | 8-bit FLICs: BYTE_RUN, DELTA_FLI, DELTA_FLC, COPY, BLACK chunks | 0.1.0 |
| **ANI** | the uncompressed bitmaps (1 to 32 bits a pixel) of the ICO/CUR frames | 0.1.0 |
| **IFF ANIM** | the first frame's BODY (ByteRun1 or not) and Byte Vertical Delta (method 5) frames, double buffered | 0.1.0 |
| **WebP** | VP8L frames (lossless) and the lossless alpha of lossy ones, still or animated, palette frames on a canvas of colours; VP8 key frames (lossy) | 0.1.0 |

A frame that repeats an earlier one (the same data) is stored as a
reference to it, in every format.

## As bytes

Whatever is not in the table goes through as bytes (orders 0 to 3 and a
match model), and comes back the same:

- GIF images whose sub-blocks are cut short, minimum code sizes above 8;
- FLIC palettes, stamps, prefix chunks, 16-bit FLICs (FLH/FLX), unknown chunks;
- ANI frames kept as PNG, headers, other chunks;
- IFF ANIM delta methods other than 5 (3, 74...), masked or deep ILBMs;
- WebP metadata (EXIF, XMP, ICC), and any stream that does not walk as a decoder reads it.

Not taken yet, though in scope: animated AVIF, HEIF image sequences, BPG,
FLIF. APNG, MNG and JNG belong to [PPA](https://github.com/YadeWira/PPA);
JPEG XL is set aside.

## Every case is checked

GIF's LZW is rebuilt from the pixels and compared with the original
before an image is taken; the other formats are coded field by field in
their own order, so they come back by construction. Then every file is
decompressed and compared before the `.paia` is written; one that would
not come back is stored as it is. The test samples (`tests/`) cover every
kind of chunk and frame, truncated files, files that are not images and
repeated frames; the sample corpus sets are in [[Benchmarks]].
