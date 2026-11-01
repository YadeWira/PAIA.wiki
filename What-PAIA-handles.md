# What PAIA handles

Files are recognized by their content, never by their name. Whatever
PAIA does not take goes through as bytes (with a generic model of orders
0 to 3 and a match model), and every file comes back the same either way.

| Format | Taken | As bytes |
|---|---|---|
| **GIF** | every image of every GIF stream in the file (after a MacBinary header, two GIFs one after the other...), whose sub-blocks are complete; any LZW encoder | truncated images; minimum code sizes above 8 |
| **FLI / FLC** | 8-bit FLICs: BYTE_RUN, DELTA_FLI, DELTA_FLC, COPY, BLACK chunks | palettes, stamps, prefix chunks, 16-bit FLICs (FLH/FLX), unknown chunks |
| **ANI** | the uncompressed bitmaps (1 to 32 bits) of the ICO/CUR frames | PNG frames, headers, every other chunk |
| **IFF ANIM** | the first frame's BODY (ByteRun1 or not) and Byte Vertical Delta (method 5) frames | other delta methods (3, 74...), masked or deep ILBMs |
| **WebP** | VP8L frames (lossless), the lossless alpha of lossy ones, VP8 key frames (lossy), still or animated | other chunks (metadata, ICC) |

Repeated frames (the same data again, as a held frame or a cursor that
comes back) are stored as a reference to the earlier one, in every
format.

Not taken yet, though in scope: animated AVIF, HEIF image sequences, BPG,
FLIF. APNG, MNG and JNG belong to [PPA](https://github.com/YadeWira/PPA);
JPEG XL is set aside.
