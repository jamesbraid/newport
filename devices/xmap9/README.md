# XMAP9 mode and overlay mapper (Newport graphics)

Also looked up as: Newport XMAP9, XMAP, the mode mapper, the display-mode table chip, LSI L1A7726 (SGI part 099-8913-001).

The pair of chips on the Newport board that sit between the frame buffer and the colour maps. For every pixel they pick what is
shown (cursor, pop-up, overlay, video, pixel or underlay), read the window's display mode from a 32-entry mode table indexed by the
display ID the VC2 supplies, and turn the frame buffer's bit-interleaved pixel into either a 24-bit RGB value or a 13-bit
colour-map index. One XMAP9 handles the even pixels and one the odd, each at half the pixel clock.

Grades follow [AGENTS.md](../../AGENTS.md). Sources: the XMAP9 Specification, revision 2.1, 29 October 1993 (sha256
`01f286964acbf1a843483eaad0f4448221e686bc1ef5f7c76ef12bfc02fa64a1`, read in full as text; the bit-interleave tables were read from the
extracted text, not from page images), the PROM source's Newport files, the IRIX 6.5 IP22 kernel's `newport_init.o` (function
`initXMAP9`, read in full), the ide diagnostics' visual table, and the public Linux and NetBSD drivers. Where this page says a
field name from the ide table is a given XMAP9 field, that is **inferred** from the name and the specification's bit positions: the
header that gives the macro values (`sys/xmap9.h`) is not in the source tree. Board-level depth handling is on the
[Newport board page](../../platforms/newport/README.md); the PROM's own write order (configuration, MSB registers, the 32-entry mode table and its pixel-clock-dependent bus timing) is in [the PROM bring-up](../../platforms/newport/prom-bringup.md).

## Registers

**Established** (specification; the two public drivers and the PROM use the same CRS numbers). Reached over REX3's display bus at
`DCBADDR` 4 (both chips; write only), 5 (chip 0) and 6 (chip 1), with the register in `DCBCRS`:

| CRS | Access | Register |
|---|---|---|
| 0 | read-write, 8 bits | Configuration. Bit 7 video option on, bit 6 Express (not Starter) video, bits 5:4 RGB map for video, bit 3 slow display-bus timing, **bit 2 8-bit system (0 is a 24-bit system)**, bit 1 odd-pixel chip, bit 0 pop-up planes on. Zero after reset; the chip never changes it |
| 1 | read, 3 bits | Revision, counting from 0 |
| 2 | read, 3 bits | Mode FIFO entries free, as a Gray code: 0 full, 1 one free, 3 two free, 2 three (empty). May be off by one; the chip has one more entry than it reports |
| 3 | read-write, 8 bits | Cursor colour-map MSB: bits 12:5 of the colour-map address of the cursor's four entries |
| 4 | read-write, 8 bits | Pop-up colour-map MSB, same form |
| 5 | write 32 bits, read 8 | Mode table: a write is the entry number (5 bits) in the first byte, then the three bytes of the 24-bit entry, most significant first, as one four-byte transfer; reads are one byte at a time through CRS 7 |
| 7 | read-write, 8 bits | Mode table address, for reads: bit 7 read-port select, bits 6:2 entry, bits 1:0 byte: 0 selects bits 7:0, 1 bits 15:8, 2 bits 23:16 (the specification's translation table, page 15; its prose calls bits 23:16 "byte 0", so a reader who takes the field as the byte number gets the order backwards) |

Mode writes go through a FIFO and take effect in blanking; a read right after a write may return stale data for about ten pixel
clocks, so the host writes another entry or talks to another chip first.

**Established** (PROM source and the IRIX kernel, both read): the even chip is written with the odd-pixel bit clear and the odd chip
with it set; the cursor MSB is 0xE7 and the pop-up MSB 0; the display-bus protocol is retimed by the pixel clock (below 60 MHz the
slowest timings, 60 to 119 a middle set, 120 and up the fast ones).

## Mode table

32 entries, 24 bits each (**established**, specification; written as the four-byte transfer above). Field names are the
specification's:

| Bits | Field | Meaning |
|---|---|---|
| 23:19 | Aux MSB colour-map | Top five address bits for overlay and underlay colours (always colour index) |
| 18:16 | Aux pixel mode | 0 off, 1 full underlay, 2 full overlay, 6 double-buffered overlay, 7 overlay and underlay together |
| 15 | Alpha enable | Express video: alpha with 12-bit RGB or double-buffered 8-bit RGB |
| 14 | Video dither bypass | |
| 13:12 | Video mode | 0 off, 1 overlay, 2 underlay, 3 replace pixel |
| 11:10 | Pixel size | 0 4 bits, 1 8 bits, 2 12 bits, 3 24 bits (not for colour index) |
| 9:8 | Pixel mode | 0 colour index, 1 to 3 RGB with colour-map ramp 0, 1 or 2 |
| 7:3 | MSB colour-map | Top five bits of the colour-map address in colour-index modes |
| 2 | Gamma bypass | Skip the DAC's gamma correction for these pixels |
| 1 | Overlay buffer select | |
| 0 | Buffer select | Which half of a double-buffered 4-bit or 12-bit pixel is shown |

Modes that exist (**established**, specification table 3f). Colour index: 4-bit and 12-bit, each with buffer 0 or 1, and 8-bit.
RGB: 4-bit and 12-bit, each with buffer 0 or 1, 8-bit, and 24-bit. For the video option: 8-bit RGB with 4-bit alpha (buffer 0 or
1) and 12-bit RGB with 8-bit alpha. The 24-bit size and every 12-bit mode exist only in a 24-bit system (specification table 3d);
an 8-bit system's frame buffer supplies only bits 7:0 of the pixel (`Pix_In` bits 23:8 are ignored, table 2a) and so only the 4-bit,
8-bit and double-buffered 4+4 forms. The IRIX diagnostics refuse their 24-bit-only visuals on a board that reports fewer planes
([visual table](#the-visuals-the-irix-diagnostics-program), below).

What the PROM and kernel write: **established** that the PROM source writes entry *i* = `XM9_PIXSIZE_8` (8-bit colour index,
bits 11:10 = 1, so 0x400) for all 32 entries in both depths; the kernel's `initXMAP9` writes one entry, number 0, the same value,
and leaves the rest to the X server.

### Colour-map addresses the chip produces

**Established** (specification tables 3g, 3h, 3j to 3l; the specification says all XMAP9 output goes through the colour map, there
is no bypass):

- Colour index, 13-bit address: 8-bit is the mode entry's MSB field in bits 12:8 and the pixel in 7:0; 4-bit is the MSB field in 12:8,
  zeros in 7:4 and the pixel in 3:0 (buffer 1 uses pixel bits 7:4); 12-bit is MSB bit 4 in bit 12 and the pixel in 11:0 (buffer 1 uses
  pixel bits 23:12). The upper 11 bits of the 24-bit output are ignored by the colour map in colour-index mode, so the map is 8K entries.
- RGB: all 24 bits are sent, tagged 01, 10 or 11 for ramp 0, 1 or 2. The colour-map data sheet (the 8K by 24 part, see the
  [colour map](../cmap/README.md) page) gives each tag a five-bit prefix, 11101, 11110 or 11111, put in front of each 8-bit channel
  value, so the red, green and blue values each address the 8K map at `0x1D00 + value`, `0x1E00 + value` or `0x1F00 + value` for ramps 0,
  1 and 2. **Established** for that part; that the colour maps on the board are that part is **inferred** (the page says why). NetBSD
  writes an identity ramp at `0x1f00 + i` and uses ramp 2 for its 24-bit mode: **established** as that driver's expectation.
- 8-bit RGB (3-3-2) and 4-bit RGB expand by replicating bits so full-scale input gives full-scale output (table 3h).
- Cursor: colour-map address `(CRS3 << 5) | cursor bits`; with the PROM's 0xE7 that is 0x1CE0 to 0x1CE3. The formula is **established**
  (specification table 3k, printed page 15: address bits 12:5 from the cursor register, bits 4:2 zero, bits 1:0 the cursor code) and holds in
  both the 8-bit and the 24-bit system, because the cursor and pop-up planes are colour-index data sent through the same colour map
  whatever the pixel depth (section 3.4.4; the colour-map prefix is not involved). The constant 0xE7 is **established** as the value the PROM and the IRIX kernel write (the [registers section](#registers)); the chip does not fix it, so the 0x1CE0 base is the software's choice.
  Pop-up: `(CRS4 << 5) | pop-up bits` (table 3l), 0x0000 to 0x0003 with the PROM's 0.

## Aux planes, pop-up and the 8-bit system

**Established** (specification tables 3e, 3i): a 24-bit system has 8 aux bits (overlay, underlay, or 4 and 4) and 2 separate pop-up
bits. An 8-bit system has two bits only, which are the pop-up bits and the aux bits at once. With pop-up on (configuration bit 0) an
8-bit system has no overlay or underlay: every Aux pixel mode is ignored. With pop-up off its two bits drive the "2-bit" overlay
and underlay modes (and the 1-bit double-buffered forms). A 24-bit system with pop-up off ignores the pop-up inputs. The mode is
chip-wide, not per window. The PROM and kernel turn pop-up on in both depths.

## The visuals the IRIX diagnostics program

**Source** (IRIX 6.5.7 the ide visuals code, read in full; `ng1_setvisual` refuses a
24-bit-only visual when the board reports other than 24 planes). Fields read as above (**inferred** reading of the macro names:
`X9_8BIT` pixel size 1, `X9_RGB0` pixel mode 1, `X9_CMAP(n)` MSB colour-map, `X9_AMAP(n)` aux MSB, `X9_OLAY` aux mode 2, `X9_BB` buffer
select 1). `DRAWMODE1` depths are the diagnostics' choice of `DRAWDEPTH` / `HOSTDEPTH`.

| Visual | Needs 24 | Draw / host depth | `WRMASK` | Entry | Pixel size, mode |
|---|---|---|---|---|---|
| ci8 | no | 8 / 8 | 0xff | 0 | 8-bit, CI, map 0 |
| ci12 | yes | 12 / 12 | 0xfff | 1 | 12-bit, CI |
| rgba20 | yes | 12 / 32, RGBA planes | 0xfff | 2 | 12-bit, RGB ramp 1 |
| ovl8 | yes | 8 / 8, overlay planes | 0xffff00 | 3 | 8-bit, overlay, aux MSB 16 |
| rgb8 | no | 8 / 8, RGB mode | 0xff | 4 | 8-bit, RGB ramp 1 |
| rgb24 | yes | 24 / 32, RGB mode | 0xffffff | 5 | 24-bit, RGB ramp 0 |
| rgb12 front, back | yes | 12 / 12, RGB mode, back reads buffer 1 | 0xfff, 0xfff000 | 6 | 12-bit, RGB ramp 1, back adds buffer select |
| ci12 front, back | yes | 12 / 12 | 0xfff, 0xfff000 | 7 | 12-bit, CI |
| rgba12 front, back | yes | 12 / 12, RGBA planes, RGB mode | 0xfff, 0xfff000 | 8 | 12-bit, RGB ramp 1 |
| ci4 front, back | no | 4 / 4 | 0xf, 0xf0 | 9 | 4-bit, CI |
| rgb4 front, back | no | 4 / 4, RGB mode | 0xf, 0xf0 | 10 | 4-bit, RGB ramp 1 |
| pup2 | no | 4 / 4, pop-up planes | 0xcc | none | no display ID |
| cid2 | no | 4 / 4, CID planes | 0x33 | none | no display ID |

The write masks 0xcc and 0x33 for the pop-up and CID planes, with the PROM's `REX3_PUP_WRMASK` 0xcc, `REX3_CID_WRMASK` 0x33 and
overlay mask 0xffff00, show the aux planes are interleaved bit-pairs of one plane group: **inferred**.

## Reset state and revisions

- **Configuration.** All zero after reset and never changed by the chip, so a reset chip is a 24-bit system, even-pixel path, pop-up off, fast display-bus timing, video option off, Starter mode, colour-index video map. **Established** (XMAP9 specification rev. 2.1, p. 13).
- **Mode FIFO.** Reports 3 entries free (empty) at reset; the chip has a fourth entry it does not count. **Established** (p. 13).
- **Not stated.** The mode table's contents and the two colour-map MSB registers at reset. Unknown; would be settled by a later specification revision or a board read (none held). Software writes all of them before use: the PROM loads all 32 entries and both MSB registers, the kernel entry 0 and both MSB registers ([PROM bring-up, steps 58 to 60](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)).
- **Revision.** CRS 1 reads a 3-bit hardwired number that "starts at 0" (specification p. 13). Published `gfxinfo` transcripts of Indys print XMAP9 revision A, code 0 if the letter is the code plus 'A' ([VC2 quick answers](../vc2/README.md#quick-answers)); no other revision was seen. What changed between spins is not stated. The specification does say the XMAP9 drops many modes of the earlier XMAP5 (24-bit mode entries instead of 32).

## Selection order and dithering

**Established** (specification section 3.3, p. 16, and section 4.3, p. 23; block diagram p. 25). For each pixel the chip picks one source, first match wins:

1. cursor data, if non-zero;
2. pop-up data, if non-zero;
3. overlay data, if the window's mode enables overlay and the data is non-zero;
4. video, if the mode has video overlay on and the video key is set;
5. video, if the mode is video replace and the key is set;
6. the frame-buffer pixel, if the mode is not video replace and the pixel is non-zero;
7. video, if the mode has video underlay on and the key is set;
8. underlay data, if enabled;
9. otherwise video when the mode is video replace (whatever the key says: the last resort the specification names "consistent with XMAP5/7"), else the pixel.

Cursor and pop-up data are global: they ignore the window's display ID. The video path out of the chip is always 24-bit RGB; the video select block offers full 24-bit, spatially dithered 12-bit or truncated 12-bit (section 5.4, p. 27). The spatial dither takes its position from the blanking signal and the even/odd-pixel bit (section 4.3, p. 23). In Starter mode the colour map's 24-bit output is dithered to 4 bits per colour with a 4 by 4 spatial matrix unless the mode entry's bypass bit 14 is set (section 3.4.7, p. 22; the bit, p. 14): each colour is first scaled by 15/16, then dithered against a 4-bit weight chosen by screen position (block diagram, p. 28), and the matrix position restarts at the end of blanking on each line (section 6.5.5, p. 31). **Established.** Unknown: the 16 matrix values, their order and the exact rounding of the scale and compare; would be settled by the XMAP9 netlist or a captured Starter-mode video output of a known ramp (neither held). No software loads them: the register summary (specification table 3a, p. 11), which lists the host-accessible registers, has no matrix register, so the matrix is fixed in the chip (**inferred**).

## Frame-buffer pixel layouts

**Established** (specification Table 3d and 3e, p. 17 and 18, from the extracted text). The chip sees the pixel with its colour bits interleaved, most significant bit first. In a 24-bit system the 24-bit RGB layout, written as colour and bit number from `Pix_In` bit 23 down to bit 0, is B0 R0 G0, B1 R1 G1, B2 R2 G2, B3 R3 G3, B4 R4 G4, B5 R5 G5, B6 R6 G6, B7 R7 G7 (so green bit 7 is bit 0 and an 8-bit RGB pixel in bits 7:0 is the top three red, three green and two blue bits, 3-3-2). A 12-bit RGB buffer is the top four bits of each colour in the same interleave: buffer 1 in bits 23:12 and buffer 0 in bits 11:0, each B4 R4 G4 B5 R5 G5 B6 R6 G6 B7 R7 G7. A 12-bit colour-index buffer is index bits 11 to 0 in bits 11:0 (buffer 1 in 23:12). An 8-bit index is bits 7:0; two 4-bit indices put buffer 1 in bits 7:4 and buffer 0 in bits 3:0. The aux inputs are separate: a 24-bit system has 8 aux and 2 pop-up bits (4 and 4 for two 4-bit overlay buffers); an 8-bit system has the two pop-up bits only. Layouts with alpha (RGBA 4448, 3324 double buffered) are in the table and not repeated here. How the host's 32-bit pixel word turns into this interleave is REX3's job ([host pixels](../rex3/host-pixels.md)).

**Established** who does the colour-bit interleave: REX3 writes it and the XMAP9 undoes it. REX3's framebuffer format table is the same plane-bit layout, selected by the `Planes`, `Drawdepth` and `RGBmode` fields (REX3 specification rev. 1.0, section 3.9, tables 22 and 23, pp. 76 and 77), and the XMAP9 gathers each colour back out of the interleaved bits, for example 24-bit red from `Pix_In` bits 1, 4, 7, 10, 13, 16, 19 and 22, most significant first (XMAP9 specification table 3h, p. 19). On the way, each RO1 chip (three in a 24-bit system) merges 4 overlay bits with 8 colour bits per pixel and rotates the even and the odd pixels of each group of eight by 0 to 3 places, following two scan-line bits from REX3, to undo REX3's scan-line stagger; their specification describes no reordering of bits within a pixel (RO1 specification, section 2.0; sha256 `d34e27959a9f30a152a86dd0536c58573aa06881ac05d3c3ff33efe369696937`).

## Errors, timing and ordering

- **Mode FIFO.** A mode write is a four-byte transfer (entry number in the first byte, then the 24-bit entry most significant byte first), queued and applied only in blanking. The host must keep the FIFO from overflowing, either by reading CRS 2 before each write or by pacing; the spec does not say what an overflow does. Unknown; would be settled by a later specification revision. The PROM reads CRS 2 before every entry (waits until `(byte & 3) == 2`), the kernel waits for an empty FIFO. CRS 2 is Gray coded and may be off by one, always on the safe side.
- **Visible delay.** Data written to the table reaches the RAM about ten half-rate pixel clocks after the chip-select edge, even when blanked (1.6 microseconds at an NTSC clock). A read right after a write may return old data; write another entry or use another chip first. **Established** (p. 15).
- **Other registers.** Writable at any time and effective at once, even mid-frame; the change is clean (no transitory addresses). The colour-map MSB registers are never changed by the chip (p. 11 to 13).
- **Display-bus timing.** Configuration bit 3 selects the write timing the chip accepts: fast mode (the reset default) takes a chip-select low time under three half-rate clocks and four clocks plus 5 ns between falling edges; slow mode one clock and two clocks plus 5 ns. Slow mode on a fast monitor cannot be met by the 33 MHz bus; recover by rewriting the configuration byte, switching to a slow monitor, or resetting (p. 12 and 13). The PROM retimes with the pixel clock: [DCBMODE table](../../platforms/newport/prom-bringup.md#dcbmode-words-the-prom-uses).
- **Write to both chips.** `DCBADDR` 4 writes both XMAP9s with a shared chip select; reads need `DCBADDR` 5 or 6. A mode read writes the entry and byte to the index register (CRS 7), then reads CRS 5 once per byte. The index register is never modified by the chip.
- **Errors.** None signalled: the chip has no status flag other than the FIFO count, and no error response is described for a reserved mode (mode-table combinations the specification does not list). Unknown; would be settled by a later specification revision.

## Wiring on the Newport board

- **Two chips**, one per half-rate pixel path: chip 0 handles even pixels (`DCBADDR` 5, configuration bit 1 clear), chip 1 odd pixels (`DCBADDR` 6, bit 1 set). Part: LSI Logic L1A7726, SGI part 099-8913-001, 208-pin quad flat pack, a 1.0 micron gate array (specification p. 2). **Established.**
- **Inputs.** Pixel, aux and pop-up bits from the RO1 reorganiser chips (the frame buffer has no direct path to the XMAP9); cursor bits, display ID and composite blanking from the VC2 at half the pixel clock (the VC2's `CBLANK_XMAP_N` channel, channel 6, VC2 specification p. 19); the colour map's 24-bit output back for the video path. **Established** (specification pp. 23, 24).
- **Outputs.** 24-bit pixel, two-bit tag and the gamma-bypass line to the colour maps and RAMDAC ([CMAP](../cmap/README.md#wiring-on-the-newport-board)); video bus to the Video Option board at a quarter of the pixel clock, 24-bit bidirectional with three controls (p. 24).
- **Board variants.** The 8-bit and 24-bit boards differ only in configuration bit 2 and the planes populated ([Newport board](../../platforms/newport/README.md#what-changes-between-an-8-bit-and-a-24-bit-board)).

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers](#registers) |
| reset values | [Reset state and revisions](#reset-state-and-revisions) |
| bring-up sequence | [PROM bring-up, steps 58 to 60](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10) |
| interrupts | Not applicable: the chip has no interrupt output; the FIFO count is polled |
| DMA and descriptor formats | Not applicable: a display-bus slave with no bus master; the mode table is written by the host |
| byte order | [Registers](#registers) and [REX3 byte lanes](../rex3/byte-lanes.md#what-the-drivers-do-on-a-big-endian-cpu) |
| error behaviour | [Errors, timing and ordering](#errors-timing-and-ordering) |
| timing and ordering | [Errors, timing and ordering](#errors-timing-and-ordering) |
| revision differences | [Reset state and revisions](#reset-state-and-revisions) |
| software expectations (IRIX, PROM, Linux) | [The visuals the IRIX diagnostics program](#the-visuals-the-irix-diagnostics-program) |
| pixel formats and arithmetic | [Frame-buffer pixel layouts](#frame-buffer-pixel-layouts) and [Colour-map addresses the chip produces](#colour-map-addresses-the-chip-produces) |
| algorithms | [Selection order and dithering](#selection-order-and-dithering) |
| errata and driver workarounds | [Errors, timing and ordering](#errors-timing-and-ordering) |
| board wiring | [Wiring on the Newport board](#wiring-on-the-newport-board) |

Checklist: complete

## Cold read

Last read at 2891a34535bb on 2026-12-24: 0 gaps fixed, 5 hardware-only, 0 model approximations listed below. Partial: the 16 values and order of the Starter-mode video dither matrix and the rounding of its 15/16 scale and compare.
