# REX3 colour sources: shade registers, background colour and the 24-bit formats

Which register supplies the colour of a drawn pixel, what the shade iterators hold, how a stippled or copied pixel gets its colour at draw depth 24, and what rounding the pixel path applies. Scope: REX3 on the Indy and Indigo2, big-endian CPU.

Grades follow [AGENTS.md](../../AGENTS.md). Review 2026-12-10. Source: the REX3 Specification, revision 1.0, 13 August 1993 (sha256 `9abe890d1a806ed67c26647e9b7ab309072d4d2a8faf2c75af52cc1530b33917`), read as page text: table 7 (PDF pages 21 and 22), the DRAWMODE tables (PDF pages 23 and 25) and sections 3.8 to 3.10 (PDF pages 70 to 78). A statement the specification makes is **established** (published) and is a designer's statement, not a measurement. Nothing was run on a board.

## The shade registers

The table's notation (PDF page 20): `o` is an overflow bit, `s` a sign bit, a number in parentheses a place holder for unused bits, `sm` signed magnitude and `2c` two's complement; for the COLOR registers the binary point is the one of 24-bit mode.

| Register | Offset | Printed write and read format | Printed meaning |
|---|---|---|---|
| `colorred` | `0x200` | `o12.11` both ways; second write view `o12.9` | Red or colour-index shade, full state. Notes: colour index `o8.11` or `o4.11`, "RGB red = o8.15" |
| `coloralpha`, `colorgrn`, `colorblue` | `0x204`, `0x208`, `0x20c` | `o8.11` | Full state of that shade |
| `slopered`, `slopered1` | `0x210`, `0x22c` | write `s(7)12.11` (`s(7)13.11` for `slopered1`), read `13.11` | Slope; a write with `s` set converts signed magnitude to two's complement and the sign always lands in the most significant bit of the read field |
| `slopealpha`, `slopegrn`, `slopeblue` | `0x214`, `0x218`, `0x21c` | write `s(11)8.11`, read `9.11` | Same rule |
| `colorx` | `0x228` | write `12.11` | Colour-index shade, zeroes the overflow bit |
| `colori` | `0x224` | write 24 bits | Packed BGR or colour index, zeroes the fractions; DRAWMODE1 RGBMODE must be set first |

Established as printed. Inferred: reading `o12.11` as bit 23 overflow, bits 22:11 integer and bits 10:0 fraction, and `o8.11` as bit 19, bits 18:11 and bits 10:0 (the widths add up to the 24 and 20 bits the formats show, but the table does not draw bit numbers), and putting the slope's sign flag in bit 31 of the written word. Unknown: where red's 8-bit integer sits in RGB mode, because the note "RGB red = o8.15" disagrees with the `o8.11` printed for green, blue and alpha; and the slopes' bit positions beyond the sign. No shipped code that writes a shaded value was found in the kernel archive (`ng1.a` only zeroes, saves and restores these words); the X server module `ng1.so` was not searched for shaded writes.

The iterators keep one overflow bit per component, so a component is handled over a normalised range of minus one half to plus one and a half and is clamped every step before it reaches the pixel path (section 3.8, PDF page 70). Colour-index iterators are clamped only when the clamp bit of DRAWMODE0 (bit 21) is set.

## Rounding and dither

When dither is off, RGB components narrower than 8 bits are rounded to the nearest value and 8-bit components are not rounded; colour index is incremented when the most significant fraction bit is 1 (antialiased colour index: by 16 when bit 3 of the iterated integer is 1; antialiased 4-bit not rounded). The rounding sits in the dither block, before the logic-op block, so the logic op's source is rounded and its destination and result are not (section 3.8.3, PDF page 74). With dither on, REX3 uses the 4 by 4 Bayer matrix `0 8 2 10 / 12 4 14 6 / 3 11 1 9 / 15 7 13 5`, indexed by the two low bits of the window x and y, and dithers only 1 to 4-bit RGB components and colour index; 24-bit RGB is not dithered (section 3.8.2, PDF pages 72 and 73). Established (published).

## Where a pixel's colour comes from

- DRAWMODE0 `COLORHOST` and `ALPHAHOST` pick the shade iterators (0) or the `HOSTRW` pair (1); `SHADE` makes the iterators step (section 3.8, PDF page 70). With `COLORHOST` 0 and `ALPHAHOST` 1 the alpha comes from `HOSTRW` and blends the iterated RGB.
- A stippled draw uses `LSPATTERN` or `ZPATTERN` (most significant bit first). A transparent pattern masks the pixels whose bit is 0. An opaque one (`LSOPAQUE`, `ZOPAQUE`) substitutes `colorback` for them. With both patterns on, the background replaces the pixel unless both bits are 1, and the pixel is written when `(LSOPAQUE + LSPATTERN) & (ZOPAQUE + ZPATTERN)` is bitwise true (section 3.8.1, PDF page 71). `colorback` is also the blend destination when `BACKBLEND` is set. Established (published).
- A screen-to-screen copy (`OPCODE` 3, block or span addressing) reads the frame buffer; no colour register takes part and the logic op combines source and destination. `LO_DST` is treated as a copy, not a no-op, when the double-buffer source differs from the destination (section 3.7, PDF page 70). Blending and the logic op are mutually exclusive (PDF page 75). Established (published).
- The 24-bit true-colour format is PLANES 1, DRAWDEPTH 3, RGBMODE 1 (table 23, PDF page 77). Host pixels at HOSTDEPTH 32 are 8-8-8-8 with red least significant and blue (or alpha) most significant, values right-aligned in each field (section 3.10, PDF page 78). `colorback` is labelled "AGBR" in table 7 while HOSTDEPTH 32 and `colori` are read as ABGR; the letters are not reconciled, so the byte of `colorback` that holds red at depth 24 is **inferred** to be bits 7:0 from the host-pixel order, not stated.
- The cursor is not drawn by REX3. Its pixels come from the VC2 glyph and reach the colour map at address `(cursor MSB << 5) | code`, `0x1ce0` to `0x1ce3` with the PROM's `0xe7` ([XMAP9](../xmap9/README.md)).

## Blend factors

`SFACTOR` 0 to 5 is zero, one, the normalised destination colour, one minus it, the normalised source alpha, one minus it; `DFACTOR` is the same list with the normalised source colour at 2 and 3. A factor is normalised by adding its most significant bit to the 8-bit value and dividing by 256; that 0xff is then exactly 1.0, (255 + 1) / 256, is derived from that rule rather than stated. With `BLENDALPHA` clear, the alpha channel uses a source factor of one where the source factor is the source alpha (section 3.8.5, PDF pages 74 and 75). Established (published). Not stated: how the products are rounded.
