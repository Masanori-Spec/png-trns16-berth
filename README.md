# PngTrns16Berth

[配布ZIPをダウンロード](./PngTrns16Berth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Exact expansion of 16-bit truecolor PNG transparency keys, preserving RGB samples and restoring the original file.**

PNG requires a tRNS key in an RGB16 image to be compared using all 16 bits per channel. Two colors can share the same upper eight bits without being the same key. A lower-depth reader or conversion path can lose the intended transparent pixels. Write RGBA16 explicitly: each RGB sample stays exactly as encoded and alpha is 0 only for an exact match of all three key words, 65535 otherwise. Even invisible RGB and lower-bit distinctions are preserved.

## Use
Python 3.9+ standard library only.

~~~sh
python3 png_trns16_berth.py audit keyed.png
python3 png_trns16_berth.py normalize keyed.png new-output
python3 png_trns16_berth.py restore new-output/candidate.png new-output/receipt.json restored.png
~~~

PASS indicates the strict storage invariants hold, not that all viewers or compositors behave identically. HOLD (exit 2) prevents conversion when the supported subset cannot be established. Output directory and restored file must not exist; no originals overwritten. Works offline without executing or sending any input.

## Supported subset
- Static PNG, RGB16 (color type 2), one six-byte tRNS key, noninterlaced; standard compression/filter modes; filters 0–4; CRC/length/order, bounded zlib data and final IEND checked.
- Up to 1,048,576 pixels, individual dimensions ≤16,384; input/candidate ≤16 MiB; ≤1,024 chunks.
- Optional pre-IDAT, unique pHYs (positive counts, unit 0 or 1), bKGD (three 16-bit words), gAMA (positive bounded value), sRGB (intent 0–3) and cHRM restricted to standard sRGB chromaticities. sRGB plus gAMA must agree with canonical 45455. These chunks retain exact payload bytes, CRC and relative order.
- Output RGBA16 color type 6, same dimensions. RGB exactly copied in storage order and alpha generated from full sample equality. tRNS is removed; filtered/recompressed IDAT is emitted as one standard stream with filter 0. Other supported chunks unchanged.
- Receipt records the original tRNS key, its relative insertion position, compressed original IDAT bytes in base64 and original split lengths (including zero-length chunks), original and candidate hashes, RGB/code counts. **Receipt contains compressed original image data**: keep private, together with candidate, and retain original until verified. Rebuilding and verifying a receipt restores the complete original file. It is not a signature or proof of ownership. Restore checks a deterministic regenerated candidate, so a different zlib encoding version may HOLD rather than silently accept.
- APNG, other color types and bit depths, already-alpha images, interlace, palettes, ICC, text, sBIT, unknown or duplicate chunks, inconsistent color metadata, oversized files, invalid filters, trailing/malformed streams or data: HOLD. No speculative recovery.

## Existing alternatives
ImageMagick already handles the measured original RGB16 transparency key correctly and can create PNG with alpha; Pillow can work with RGBA. This focused utility performs a byte-preserving RGB16 conversion, explicit full-width equality, allowed metadata retention and exact original-IDAT reconstruction rather than a general re-encode. KeyAlphaBerth is a PDF 1.3 binary-mask planner/generator for smaller sample depths, not an existing PNG16 repair. SampleDepthBerth concerns sample-depth information; PngOrientBerth concerns orientation. This project does not claim novel transparency mathematics.

## Verification
- Independent construction-first oracle: 1,227 files, 269,461 pixels; per channel all 65,536 sample values, 12,198 transparent pixels, 37,007 opaque pixels sharing the key's upper bytes. All five filters, all ten zlib levels, 1,780 metadata chunks preserved, 4,333 original IDAT chunks and 660,531 original bytes exactly recovered. HOLD 43 conversions / 25 restores.
- Preflight: 3×2 ordinary RGB16+tRNS image and independent RGBA16 reference; Pillow 13.0.0 RGB→RGBA conversion left intended transparent key pixels opaque; normal RGBA worked. ImageMagick 7.1.1-43 Q16 read original and normal reference as exactly the same full RGBA16 codes, including two transparent and three low-byte neighbors. This observed reader-specific difference does not imply all readers fail.
- Native formal: 24 normal RGBA16 candidate/reference pairs. ImageMagick Q16 and FFmpeg 7.1.6-0+deb13u1 each 48 reads / 2,760 pixels, exact 16-bit RGBA big-endian. Pillow 13.0.0 each pair read as an exact 8-bit preview (48 reads, 2,760 pixels), not a 16-bit verification. Total 144 reads, 8,280 pixels; the 16-bit subset alone 96 reads, 5,520 pixels. Native formal paths receive normal candidate/reference only, no HOLD or source PNG.
- Six CLI audit/normalize/restore/no-overwrite checks.

No claim about color-managed display, application-wide import, animation or physically calibrated images. All fixtures generated synthetic, static, no external asset or audio.

Replay (Pillow, ImageMagick Q16 and FFmpeg installed):
~~~sh
sh tests/verify_release.sh replay
~~~
Independent oracle only:
~~~sh
python3 tests/oracle.py oracle-fresh
~~~
Evidence bytes include native version strings. Changing environment may change results or evidence strings. See docs/verification.md and docs/sources.md.

MIT License.
