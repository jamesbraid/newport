# VC2 video controller: the hardware cursor (Newport graphics)

Also looked up as: Newport VC2, the Indy and Indigo2 XL video controller, NG1 VC2.

The VC2 is the Newport board's video controller. It generates the video timing, a per-pixel display ID for the XMAP9 and the cursor.
It does this by reading three tables from a 64 KB external RAM that the host fills over REX3's display bus. This page covers the
cursor and the registers a driver needs to show one: the RAM, the glyph format, the position and enable registers, the colours
and the hot spot. The video-timing and display-ID tables are not written up here; the stock Indy PROM's register writes, table loads and RAM layout are in [the PROM bring-up](../../platforms/newport/prom-bringup.md).

Grades follow [AGENTS.md](../../AGENTS.md). Nothing was run on a board or in an emulator.

Sources (hashes and paths in [irix-files.md](../../references/irix-files.md)):

- the VC2 Specification, revision 2.0, 17 May 1993 (text read in full, the cursor-table figure
  read as an image);
- the REX3 and XMAP9 specifications, for the bus and the colour-map address;
- the IRIX 6.5.7 source tree's PROM library (the PROM library's Newport init routine, the PROM library's timing tables,
  the PROM library's VC1 cursor code), the ide diagnostics (the ide VC2 test) and, for
  macro values the Newport tree lacks, the MCO board diagnostics' copy of the VC2 constants
  (the MCO diagnostic header, which says it copies the kernel's VC2 header);
- the 6.5 base media IP22 kernel archive `ng1.a` (`newport.o`: `newportPositionCursor`, `newportPrivate`; `newport_init.o`: `initVC2`,
  `initNg1Cursor`, `vc2LoadSRAM`, `newportInit`), disassembled and read for those functions;
- the X server module `ng1.so` (`rex3DisplayCursor`, `rex3InstallCursor`, `rex3CursorOn`, `rex3DrawImage*`);
- the IP22 PROM image `ip22prom-5.3revE.bin`: the cursor and display-enable routines at 0xbfc1d8c0 and 0xbfc1d2bc (the chips PROM map places the second inside its `Ng1RegisterInit` label, 0xbfc1d1ac to 0xbfc1d444);
- Linux v7.2-rc7 `include/video/newport.h` and `drivers/video/console/newport_con.c`, and NetBSD `sys/arch/sgimips/gio/newport.c`
  and `newportreg.h` (revisions in the irix-files page).

The Newport colour-map (CMAP) specification is not held. The Mosel MS622424 data sheet is held, and the [colour-map page](../cmap/README.md) takes it as the board's part by inference, so what the colour map does with the cursor colours rests on that data sheet and on software.

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| What does a real Indy return for the VC2 configuration read (revision bits 7:5, temporary high byte, soft reset) and the CMAP revision register? | Published `gfxinfo` transcripts of real Indys print the decoded revisions: VC2 revision A in every transcript found, with REX3 revision B, XMAP9 revision A, and CMAP revision C or D and Bt445 revision A or D (board revision 3 or 6), for example the R5000 Indy at [hardware.majix.org](https://hardware.majix.org/computers/sgi.indy/indy5k.shtml): "NG1 revision 6, REX3 revision B, VC2 revision A, MC revision C, xmap9 revision A, cmap revision D, bt445 revision D". Taking the printed letter as the code plus 'A', VC2 reads revision code 0 (matching the specification's 000 for the first revision). No transcript shows the raw configuration word, so its temperature field and the reset-state bits are unknown, as is which bit range the software keeps: the PROM and the standalone Newport library both keep `(config >> 2) & 0xf`, while the specification and a diagnostic header put the revision at bits 7:5. Unknown: the raw configuration word an Indy returns (revision field position, temperature byte, reset-state bits); would be settled by a published transcript that prints the raw VC2 register 0x1f (a hardware diagnostic dump), or by a read of index 0x1f on an Indy. The CMAP revision register is bits 2:0 chip revision and bits 7:4 board-revision straps on the first chip and the monitor type on the second ([colour map page](../cmap/README.md)). | revision letters observed (published transcripts); raw read value unknown |
| What are the configuration register's low bits? | Bit 0 normal operation (0 holds soft reset), bit 1 slow clock, bit 2 cursor error, bit 3 display-ID error, bit 4 video-timing error, per the diagnostic header; the PROM writes 0x0001 to release reset. The specification gives the same bits 0 to 4 and puts the revision code in bits 7:5, so bits 5 to 7 are revision bits, not flags. A diagnostic's printed decode of bits 3 to 6 reads them as two display-ID underflow flags, a video-timing underflow flag and one revision bit; it contradicts both the specification and that diagnostic's own header, and no shipped software reads those bits except that diagnostic, so the specification governs. | established (specification, with the header and the kernel's use of bits 0 and 1); the diagnostic's decode is a mistake |
| How does the cursor y term enter the position? | The kernel writes `y - hoty - (b164 - b168) + 31` to the Cursor Y register (index 3) and `x - hotx + 29` to index 2; the two bookkeeping words start equal and `b164` is rewritten as 1024 minus a timing field, so the term is 0 for a 1024-line mode and shifts the cursor with the visible-line offset otherwise. [Position](#position) | established for the code; purpose inferred |

## Answer

| Question | Answer | Grade |
|---|---|---|
| Glyph size and planes | 32 x 32 pixels, 2 bit planes, 128 sixteen-bit words. A second mode, 64 x 64 x 1 plane (256 words), exists. | **established** (specification); the 64 x 64 mode is used by one ide diagnostic only |
| Bit order | Each row is two 16-bit words, left half first. In a word, the leftmost column is bit 15. The plane for pixel-code bit 0 comes first (words 0 to 63), then the plane for bit 1 (words 64 to 127). | **established**: the specification's figure (columns 0 to 15 printed under bit labels 15 to 0), and the same layout in the PROM glyph, the kernel and the X server |
| Where the glyph lives | VC2 RAM word address **0x500**, set through the Cursor Entry Pointer (index 1). Same in the PROM, the kernel, the X server and the ide diagnostic. Linux defines the constant (`VC2_CGLYPH_ADDR`) but loads its glyph at whatever the entry pointer already holds. | **established** |
| How it is loaded | Index 7 (RAM Address) is written with 0x500, then each 16-bit word is stored to the RAM data register (CRS 3); the address auto-increments after every word. | **established** (specification, kernel, PROM, X server, Linux) |
| Cursor position | Index 2 (X) then index 3 (Y), written in that order; the Y write copies X into Current Cursor X, and the pair takes effect at the next vertical blanking. Position is the glyph's top-left corner and is measured from a point left of and above the visible screen. IRIX adds **29** to X and **31** to Y after subtracting the hot spot. | **established** for the registers, order and IRIX constants; the origin of 29 is **inferred** |
| Enable and mode | Display Control Register (index 0x10): bit 4 cursor function, bit 7 Cursor Enable, bit 8 crosshair instead of glyph, bit 9 64 x 64 glyph. | **established** (specification, plus macro values from the MCO header and the kernel's `0x9b` constant) |
| Colours | The VC2 drives a 2-bit code per pixel. The XMAP9 turns it into colour-map address `(CRS3 << 5) \| code`; IRIX sets CRS 3 to 0xE7, so **0x1CE0 to 0x1CE3**. Code 0 is transparent. | **established** for the address; that code 1 is the bit-0 plane and 2 the bit-1 plane is **inferred** |
| Hot spot | Not in hardware. The kernel subtracts a per-board hot spot, set by the X server through kernel request 21001, from the pointer position. | **established** |

## The cursor RAM and how to reach it

The VC2 is on the display bus at `DCBADDR` 0. Its RAM is 32K words of 16 bits (specification: "64 K bytes, organized as 32Kx16"). The
specification says all words are big-endian pairs of bytes: first byte (high) then second byte (low), and a host access to RAM or to a
16-bit register must send both bytes, high first. **Established** (specification section 3.3).

| What | Display-bus setup | Grade |
|---|---|---|
| Write a register | `DCBMODE` = **0x0084100b**: `DCBADDR` 0, `DCBCRS` 0, `ENCRSINC`, `DATAWIDTH` 3, `ENASYNCACK`, chip-select setup 1 and hold 1. Then one word store to `DCBDATA0` of `(index << 24) \| (value << 8)`: the first byte goes to the index register (CRS 0), the next two to CRS 1 and 2 as the value. | **established**: the kernel (`newportPositionCursor`, `initVC2`), the X server, the PROM and Linux issue this; the specification describes the three-byte transfer |
| Read a register | `DCBMODE` 0x00841009 (one byte, CRS 0, auto-increment), byte store of the index at `DCBDATA0`+3; then `DCBMODE` 0x0084101a (two bytes, CRS 1, auto-increment) and a halfword load of the value. | **established** (kernel `newportInit` reads the control register this way, PROM at 0xbfc1d2bc) |
| Write RAM | Index 7 written with the start address as above. Then `DCBMODE` = **0x00841032** (`DCBCRS` 3, `DATAWIDTH` 2, no auto-increment), and one halfword store at `DCBDATA0`+2 per 16-bit word. | **established** (kernel `vc2LoadSRAM`, X server `rex3InstallCursor`, PROM routine at 0xbfc1cd44, Linux `newport_reset`) |
| Flow control | The kernel's `vc2LoadSRAM` checks REX3 `STATUS` bit 4 (backend busy) before it starts and after every 16 words, spinning until it clears. | **established** for the kernel; the specification gives the display-bus FIFO depth no role here, so the interval is **inferred** to track that FIFO |
| Stall inside the chip | A write that needs the chip's internal controller (the low byte of a register other than index and configuration, or of a RAM word) is acknowledged, and the chip then withholds the acknowledge of the next access until the controller has committed it; the high byte of a read waits for the controller too. Index and configuration accesses are served by the bus interface alone when no write is pending. The controller serves video-timing refills and cursor line and frame processing before host requests, and display-ID requests after them; end-of-line processing for video timing and display IDs goes ahead of everything. | **established** (specification p. 27 to 29, 34 and 35). Unknown: the length of the stall in clocks; would be settled by the VC2 state tables (not held) or a measurement on a board |

Byte positions for the byte and halfword stores follow the big-endian rule in [byte lanes](../rex3/byte-lanes.md). On a little-endian
CPU the lane rule is **unknown** there; [byte lanes](../rex3/byte-lanes.md#the-little-endian-question) says what would settle it.

Other facts from the specification: a write to RAM Address (index 7) resets the high-byte/low-byte phase, the chip must have its soft
reset released (Configuration register bit 0 set) before any register but index and configuration is touched, and the Cursor Entry
Pointer must be on a 128-word boundary for the 32 x 32 glyph and a 256-word boundary for 64 x 64. All **established**. 0x500 meets
both.

### RAM map the IRIX software uses

Word addresses, **established** for the values written. The bounds of each table are the software's, not the chip's.

| Words | Contents | Written by |
|---|---|---|
| 0x0000 to 0x03ff | video-timing line table | PROM, kernel |
| 0x0400 to 0x04ff | video-timing frame table | PROM, kernel |
| **0x0500 to 0x057f** | **cursor glyph (128 words)** | PROM, kernel, X server |
| 0x0600 | display-ID frame table (DID Entry Pointer, index 5) | PROM, kernel |
| 0x0f00 | one halfword, the display control value `newportInit` has just written (outside every table; purpose unknown) | kernel |
| 0x1000 | display-ID line table | PROM, kernel |

A 64 x 64 glyph (256 words, [Glyph format](#glyph-format)) would run from 0x0500 to 0x05ff; this map puts nothing else in the extra half, 0x0580 to 0x05ff.

## Glyph format

**Established** (specification section 3.4.2 figure and text; the PROM, kernel and X server fill the buffer the same way).

32 x 32 x 2:

- Row *r* (0 at the top) of the bit-0 plane is words `2r` and `2r+1` from the Cursor Entry Pointer. Word `2r` holds columns 0 to 15, with
  column 0 in bit 15; word `2r+1` holds columns 16 to 31.
- Row *r* of the bit-1 plane is words `64 + 2r` and `64 + 2r + 1`.
- Equivalent byte view for a big-endian memory image loaded two bytes at a time: 128 bytes of plane 0, each row four bytes with the
  leftmost pixel in bit 7 of the first byte, then 128 bytes of plane 1.
- Pixel code = `(plane-1 bit << 1) | plane-0 bit`, **inferred** (see [Colours](#colours)). Code 0 shows the frame buffer.
- The specification's internal note says the chip reads each row's four words at offsets +0, +1, +0x40 and +0x41 from a running pointer,
  which is the same layout.

64 x 64 x 1: four words per row (columns 0 to 15, 16 to 31, 32 to 47, 48 to 63; column 0 in bit 15 of the first), 64 rows, 256 words
(specification figure). Only the ide diagnostic `ng1vc2cursormode` writes the mode; it loads 256 words at 0x500 and sets
control bit 9. Which pixel code a set bit gives is **unknown** (see [open](#open)). The specification's block diagram shows the same two-bit output for both sizes and gives no 64 x 64 path; the diagnostic loads a glyph and sets the mode bit, loads no colours and prints nothing about the result, so no shipped code settles it.

Glyph evidence beyond the figure, **established** for what each writer stores unless marked:

- The PROM's arrow (16 x 16, rows of two bytes in `vc1_ptr_bits` and `vc1_ptr_ol_bits` in the PROM library's VC1 cursor code) is stored with the
  first byte at the row start in each plane, and its hot spot is column 3, row 1 (the PROM's cursor header). That point is the arrow's tip, with the
  outline on both sides of it, only when the leftmost column is the most significant bit; this agrees with the figure. Plane 0 holds the
  fill and plane 1 the outline, so the fill is code 1 and the outline code 2 (**inferred**, with the code mapping above).
- Linux sets words 92 and 94 to 0xff00 and clears the rest of 128: plane 1, rows 14 and 15, columns 0 to 7. It is an eight-pixel
  underline in colour code 2 (**inferred**, with the code mapping above) for an 8 x 16 character cell, positioned with Y + 31, which again fits column 0 = bit 15.
- The X server builds the glyph in a 256-byte buffer when a cursor is first realized (`nfbRealizeCursor`, 6.5 `ng1.so` 0x5e8c15f4; `rex3DisplayCursor` calls it through the screen's function table the first time a cursor is shown). The buffer is zeroed first (a fill with value 0 and length 256 at 0x5e8c1674), then `min(height, 32)` rows are written with the leftmost pixel in bit 31 and the right edge masked to the cursor width, so rows below a shorter cursor stay code 0. Plane 0 is `source AND mask` and plane 1 is `NOT source AND mask`, so a source-set pixel is code 1 and a mask-only pixel is code 2. **Established** [binary] for the planes; the code names rest on the **inferred** mapping. The builder has no second layout (no plane 0 = source, plane 1 = source XOR mask form), so the 6.5 server never builds a code 3 glyph (the 6.2 build is not held and was not compared). The cursor record's third-colour pointer (offset 4) is zero after realizing, and `rex3DisplayCursor` then sends zero for the third colour. What else sets that pointer was not found: **unknown**; the 6.2 `ng1.so` is not held. `rex3InstallCursor` then loads the 128 words (256 bytes) at 0x500 with the cursor switched off, restores the control word and reports the hot spot.

## Position

**Established** (specification section 3.1.6, kernel `newportPositionCursor` at `newport.o` +0x524; the PROM's cursor initialisation at 0xbfc1d8c0 loads the glyph and colours and writes both position registers as zero).

- Registers: Cursor X Location (index 2), Cursor Y Location (index 3). 16 bits each.
- Write X, then Y. The Y write copies the X value into Current Cursor X (index 4, read-only to the host) and the pair is then taken
  during the next vertical blanking, so a position change alone does not need the cursor disabled. The specification asks for the
  cursor to be disabled when the pointer (Cursor Entry Pointer) or mode changes together with the position.
- Glyph mode: the position is the glyph's upper-left corner. Crosshair mode: the position is the crosshair's centre (the specification;
  no shipped code sets a crosshair position other than through the same registers).
- Crosshair shape: the chip drives the crosshair when its pixel counter matches X (on every line) or its vertical line counter matches Y
  (along the whole line), and zeros elsewhere, so it is a full-height column and a full-width row (**established**, specification p. 25);
  the fixed code is 01 on both pixel outputs (**established**, block diagram p. 37). The row is one line thick. Unknown: whether the
  column is one pixel wide or two (the outputs carry two pixels a clock); would be settled by a board running the ide crosshair mode or
  the chip's VHDL source (not held).
- The origin is **31 pixels left of and 31 lines above** the visible screen (specification p. 13). A glyph at (0, 0) therefore shows only its
  bottom-right pixel in the screen's top-left corner, and a glyph at (31, 31) is fully visible in the corner. The offset exists so a
  cursor can sit partly off the top and left. The specification adds that the X origin can only sit an odd number of pixels from the
  screen's left edge (specification p. 14; 29, 31 and 21 all are), and its timing text asserts `VPOS_VC` 32 lines and `HPOS_VC` from the next line before the
  first visible line, which is the 31-line Y origin.
- The kernel's routine takes pointer position (x, y) and writes `x - hotx + 29` to index 2, then `y - hoty - (b164 - b168) + 31` to
  index 3, each masked to 16 bits and sent as the three-byte register write above. It reads `DCBMODE` first, waits for the display bus to
  be idle, and writes the old `DCBMODE` back afterwards. Both bookkeeping words `b164` and `b168` start as `(TOPSCAN + 1) & 0x3ff`; the
  kernel's video-timing routine later rewrites `b164` as `1024 - (a timing field)`. For the usual 1024-line frame buffer and a 1024-line
  mode that term is zero. **Established** for the code; that the term compensates a changed `TOPSCAN` (vertical pan) is **inferred**.
- While a per-board word (`+148`) is non-zero the routine stores (x, y) at `+140` and `+144`, adds one to the word and returns without
  touching the VC2. `newportInitialize` and `newportSetVideoTiming` set the word to 1 around their work and clear it; the pixel DMA
  code clears it and then calls the routine with the saved position. **Established** for the code, **inferred** for the purpose (keeping
  cursor writes off the display bus during those operations).
- **Established** for Linux's code: Linux positions the console cursor at `col * 8 + 29` and `row * 16 + 31` (21 instead of 29 on board revision 3).

### Where the constant 29 comes from

The specification's origin is 31 pixels left of the visible area, but both IRIX and Linux add 29 to X on most boards. The offset is a
property of the video-timing table, which sets where the internal cursor-position channel `HPOS_VC` starts. In the PROM library's
timing tables the visible line of every mode asserts `HPOS_VC` before `VIS_LN_VC` by:

- **18** state-run units (2 pixels each) in the unsuffixed tables, which the PROM uses for boards below revision 3, and in the `_r4`
  tables (board revision above 3 with a Bt445 revision above 0xa);
- **14** units in the `_r3` tables, which the PROM uses for board revision 3 and for later boards with an older Bt445 revision. That is
  8 pixels less.

The PROM library's Newport init routine picks the set from the board and Bt445 revisions in this way. Linux's switch from 29 to 21 on board revision 3 is the same 8
pixels. **Established** for the table contents and the selection (decoded from the PROM library's timing tables for every table: 18 or 14, and 17 in one
case, `n1024_70_r3`) and for Linux's constant.

The kernel carries the same data. Its `newport_init.o` holds all 19 frame and line tables byte for byte as in the PROM library's timing tables, three sets of seven table
pointers, and `newportInitInfo` picks the set by the same rule (board revision below 3: unsuffixed; 3: `_r3`; above 3: `_r4` if the Bt445
revision is above 0xa, else `_r3`). **Established** (table bytes compared and the selection read in full). So on a revision 3 board IRIX programs the 14-unit
tables and still writes `x - hotx + 29`: `newportPositionCursor` has no revision term, and the hot spot words are set only by the
21001 request (and restored by a context swap). IRIX therefore uses one offset for both leads, where Linux switches by 8 pixels. That the 8 pixels are the
difference in the cursor origin is **inferred** from Linux alone and is not supported by IRIX; either IRIX is 8 pixels off on revision 3
or the lead does not set the origin by itself. The specification's own relation (below) predicts the Linux shift, which makes IRIX 8 pixels off on a revision 3 board the simpler reading, but it is only **inferred** and no source reports how IRIX looks there. Which is **unknown**: Linux's comment on the revision-3 case says only that the author does not know which revisions are affected, so it reads as an observation on a revision 3 board; a revision 3 board running IRIX, or the VC2 state tables, would settle it. The specification's own figure for the lead is 20 units (31 pixels
plus 4 half-rate cycles of pipe delay), which neither set matches. Decoding every shipped table (19) gives a lead of 18 units in the unsuffixed
and `_r4` tables, 14 in the `_r3` ones and 17 in `n1024_70_r3`, so one unit is two pixels and a four-unit step is the 8 pixels of Linux's change.

## Hot spot

**Established** (kernel `newportPrivate` request 21001 in `newport.o`, X server `rex3InstallCursor` and `rex3DisplayCursor`, which print
`ng1InstallCursor: SET_CURSOR_HOTSPOT failed`).

- The hardware has no hot-spot concept. The position registers always take the glyph's top-left.
- The X server passes the cursor's `xhot` and `yhot` as two unsigned 16-bit values in a four-byte structure with request 21001. The kernel
  stores them in the board record (at `+136`, `+138`) and immediately repositions the cursor from the last pointer position it saw, so a
  cursor image change takes effect without waiting for the mouse.
- Every later position update subtracts them as shown above. The X server's crosshair path passes (0, 0).
- Neither side adjusts for the board revision: `rex3InstallCursor` passes its two hot-spot arguments to request 21001 unchanged (6.5 `ng1.so`
  0x5e8bc60c to 0x5e8bc728), and the 6.5.22 IP22 kernel stores them unchanged and adds a fixed 29 (`ng1.a` member `newport.o` +0x1724 and
  +0x590, sha256 of `ng1.a` `2aa65c265760170447a5fccd1ea7ecfe43dff39d1a1aeb6c84217549bbc74b0c`). **Established** [binary].
- The X server does not write the VC2 position registers. `newportPositionCursor` is also referenced from a data table in `newport.o`
  (offset 0x60 of `.data`), **inferred** to be the board's cursor-position entry that the generic graphics layer calls with the pointer
  position.

## Enable and mode

Display Control Register, index 0x10, 16 bits (specification section 3.1.3; all bits clear at power-up). Macro values are from the
MCO diagnostics' copy of the kernel header; the Newport tree names the macros without values. The values agree with the `0x9b` the
PROM and kernel write.

| Bit | Name | Meaning | IRIX use |
|---|---|---|---|
| 0 | VINTR enable | vertical interrupt | set at init |
| 1 | display (blackout off) | 0 forces blanking to the DAC | set at init; the X server's `rex3BlankScreen` clears it to blank and sets it to unblank |
| 2 | video timing enable | enables the timing tables; clearing it resets the timing FIFO and drives the timing channels to their default state (specification p. 12) | kernel `initVC2` writes 4 first (0x44 for an interlaced mode) |
| 3 | DID function enable | | set at init |
| 4 | **cursor function enable** | the VC2 reads cursor data; when clear, "undefined" cursor values | set at init; the X server sets and clears it with bit 7 |
| 5 | gensync enable | with GENSYNC asserted, resets video timing to the start of frame without flushing its FIFO (specification p. 12) | kernel `initVC2` sets it when timing-table flag 0x08 is set, and adds bit 10 when flag 0x10 is set as well |
| 6 | interlace | the host sets it to give the monitor type (specification p. 12) | set from a timing flag |
| 7 | **Cursor Enable** | 0 drives zeros on the cursor lines, 1 drives the cursor; takes effect at once, not at the next retrace | set at init; the X server sets and clears it with bit 4 |
| 8 | **cursor mode** | 0 glyph, 1 crosshair | X server sets it for the crosshair cursor, clears it for a glyph |
| 9 | **cursor size** | 0 32 x 32 x 2, 1 64 x 64 x 1 (glyph mode only; specification section 3.1.3, PDF p.12) | only the ide `ng1vc2cursormode` command |
| 10 | genlock select | 0 Gen0, 1 Gen1 | |

**Established** for each use:

- PROM: reads the control register, ORs **0x9b** (bits 0, 1, 3, 4 and 7) and writes it back (0xbfc1d2bc to 0xbfc1d2f4; the source names
  the same five). Then the glyph is loaded and the position set to (0, 0), so the cursor is on but entirely off screen.
- Kernel: `initVC2` calls `initNg1Cursor` (glyph, pointer 0x500, position (0, 0), colours) first. `newportInit` then does the same read, OR
  0x9b and write.
- X server `rex3CursorOn` sets or clears **0x90** in a software copy of the register and writes the whole copy. `rex3InstallCursor` clears
  0x90 before loading a glyph and restores the copy afterwards. `rex3DisplayCursor` sets bit 8 in the copy (and writes it, with the
  hot spot reset to 0, 0) when the cursor shown is the X server's special cross-hair cursor, and clears bit 8 otherwise. That the
  compared cursor is the cross-hair one is **inferred**: the module owns the string `_SGI_CROSSHAIR_CURSOR` and the code does the
  comparison before any glyph work.
- A routine inside the symbol range of `rex3CopyWindow` (it issues kernel request 21006, which looks like a video-mode change)
  ORs **0x9f** into the control register: bit 2 as well. **Inferred** to be a display re-initialisation.
- No write of bit 9 was found in `ng1.so`, the kernel or the PROM, other than in the ide command. The X server module was searched for
  display-bus writes to the VC2 control register (all users of `DCBMODE` 0x0084100b); `rex3CopyWindow`'s range was only read around
  those writes.

The Cursor Entry Pointer (index 1) is latched at vertical blanking, so the glyph never changes mid-frame. Cursor error flag: bit 2 of the
Configuration register (index 0x1f) goes high if cursor processing misses the start of a line; no shipped code was seen to read it.

## Colours

**Established** (XMAP9 specification section 3.4.4, Table 3k; the PROM, kernel and X server writes).

- The VC2 sends two cursor bits per pixel on `CURA` and `CURB` (even and odd pixel). The XMAP9 gives the cursor priority over every other layer
  and ignores window display IDs for it. A code of zero passes the frame buffer through. Otherwise it makes the 13-bit colour-map address
  `(CRS 3 << 5) | (0 << 2) | code`, with CRS 3 the "cursor colour-map MSB" register, which the XMAP9 never modifies. IRIX sets it to **0xE7**
  (PROM `Ng1XmapInit` and kernel `initXMAP9`), so the four cursor entries are colour-map addresses **0x1CE0, 0x1CE1, 0x1CE2 and 0x1CE3**.
- **Inferred**: code 1 is the pixel whose bit-0 plane bit is set, 2 the bit-1 plane, 3 both. The specification's output names pair
  `CUR[1:0]` with the two planes in the figure only by their labels.

| Writer | Entries written | Values |
|---|---|---|
| PROM `Ng1CursorInit`, kernel `initNg1Cursor` | 0x1CE0, 0x1CE1, 0x1CE2 (the address is written once and the three colours follow) | black, red (0xff, 0, 0), white; the PROM passes foreground red and background white |
| X server `rex3DisplayCursor` | 0x1CE1, 0x1CE2, 0x1CE3, each with its own address write | the cursor's foreground colour, background colour, and a third colour from the cursor's extra record or black |

Colours are the high byte of each 16-bit X colour. Entry 0x1CE0 is not touched by the X server, which agrees with code 0 being
transparent. A flag in the board record (`+1228`) chooses the path: with it set the three bytes go out as red, green, blue; with it
clear the server writes one luminance value (a weighted sum of the three, truncated) in all three bytes. **Established** for the code; the flag's meaning
(grey display) is **inferred**.

### Colour-map access

Both colour-map chips are written at once with `DCBADDR` 1 (`DCB_CMAP_ALL` in Linux). `DCBMODE` 0x008480b1 (CRS 3, one byte,
no acknowledge, chip-select width 4) and a byte store of **7** at `DCBDATA0`+3; `DCBMODE` 0x1084808a (CRS 0 with auto-increment, two bytes,
`SWAPENDIAN`) and a halfword store of the address at `DCBDATA0`+2; `DCBMODE` 0x008480a3 (CRS 2, three bytes) and a word store of
`red << 24 | green << 16 | blue << 8`. Then a byte store of **3** to CRS 3. The kernel and the PROM do the 7 once, write the address once
and send the three colours back to back before the 3. The X server (`rex3DisplayCursor`) repeats the whole 7, address, colour, 3 sequence
for each of its three entries. **Established** (kernel `initNg1Cursor`, X server, and the PROM routine at 0xbfc1d9ac to 0xbfc1dac0). The PROM source comments say writing the table needs the
composite blanking disabled and calls 7 that state, and 3 the normal one ("trip on half full"), so CRS 3 is the colour-map command
register with a bit that holds blanking off during a load: **inferred** from comments for what the board wires to the forced input, and **established** for the register itself by the Mosel MS622424 data sheet, which the [colour-map page](../cmap/README.md#host-access) takes as the board's part by inference (command values 7 and 3). The address increments after each blue byte, **established** by the same data sheet (the PROM and kernel rely on it for entries 0x1CE0 to 0x1CE2).

## What a model has to do

1. Keep the VC2's 32K-word RAM and its registers (index 0 to 0x10 and 0x1f), the index latch and the two-byte phase flag. A write to index
   7 resets the phase.
2. Honour three-byte register writes and the byte-pair reads and writes through CRS 1, 2 and 3.
3. When control bits 4 and 7 are both set, in glyph mode with bit 9 clear, draw the 32 x 32 glyph with its top-left at screen pixel
   `(X - 31, Y - 31)` per the specification. The shipped IRIX and Linux code behaves as if the X origin were 29 on most boards (21 on
   board revision 3); a model that follows the specification should use 31, or use 29 as IRIX does and accept a 2-pixel difference.
   Linux's 21 on revision 3 is not matched by IRIX (see where the constant 29 comes from). Read both planes from the entry pointer; code 0
   shows the frame buffer and codes 1 to 3 give the colour-map entry `(XMAP9 CRS 3 << 5) + code`.
4. In crosshair mode draw a full-height column and a full-width row through (X, Y) in code 1
   ([Position](#position)); the column's width is a model's choice.
5. Keep position and pointer latched until the next vertical blanking.

## Register map

**Established** (VC2 specification rev. 2.0, 17 May 1993, p. 10 to 15; the Library copy is the Newport VC2 specification PDF). Registers are reached over the display bus at `DCBADDR` 0 with the index register at CRS 0, the high byte of the selected register at CRS 1 and the low byte at CRS 2; RAM data is CRS 3. The index is 5 bits.

| Index | Register | Bits | Host use |
|---|---|---|---|
| (CRS 0) | Index | 4:0 | selects the register below |
| 0x00 | Video Entry Pointer | 16 | RAM address of the video-timing frame table; programmed |
| 0x01 | Cursor Entry Pointer | 16 | RAM address of the cursor glyph; programmed; latched at vertical blanking |
| 0x02 | Cursor X Location | 16 | programmed; write before Y |
| 0x03 | Cursor Y Location | 16 | programmed; the write copies X to index 4 |
| 0x04 | Current Cursor X | 16 | read only for the host |
| 0x05 | DID Entry Pointer | 16 | RAM address of the display-ID frame table; programmed |
| 0x06 | Scanline Length | bits 15:5 | visible pixels per line, for display-ID generation (bits 4:0 reserved); at most 2046 |
| 0x07 | RAM Address | 16 | address for host RAM access, auto-increments |
| 0x08 to 0x0a, 0x0c to 0x0f | running pointers and counters of the video-timing, cursor and display-ID blocks | 16 | diagnostic only; never written in normal operation |
| 0x0b | Vertical Line Counter | 16 | read; starts 31 lines before the visible frame |
| 0x10 | Display Control | 16 | [Enable and mode](#enable-and-mode) |
| 0x1f | Configuration | 16 | bit 0 soft reset (0 resets), bit 1 slow clock, bit 2 cursor error, bit 3 display-ID error, bit 4 video-timing error, bits 7:5 revision, bits 15:8 temporary high byte (read only: the high byte of the last CRS 1 access to registers 0x00 to 0x10) |

All registers except the index are 16 bits; the configuration and index registers answer after power-up, every other register and the RAM only after the soft reset is released. The specification's register table gives 4095 as the Cursor X maximum but its text says the maximum allowable value is 2047; this page takes 2047 as the limit (see [Open](#open)). The three error flags are set by the chip and cleared by writing 0.

## Reset state and revisions

- **System reset** (power-on): resets the whole chip, including the soft-reset bit, which comes up 0, so the VC2 starts in soft reset. The slow-clock bit clears (soft reset clears it too, p. 11). Display Control clears: video timing, display-ID and cursor functions are off and the screen is blacked out. The video-timing channels come up high, which is inactive for the active-low channels; a channel programmed active high powers up active. **Established** (specification p. 11, 12, 16 and 19). Every other register, the internal register file and the external RAM are not stated to have a value: "the programmer should not assume the state of any registers". Unknown value beyond these; would be settled by a read after power-on, which no software does (every user writes before use).
- **Soft reset** (configuration bit 0 cleared): resets everything except the display-bus interface and the programmable registers (specification p. 15), but it does clear the slow-clock bit, which lives in the configuration register (specification p. 11). Hold soft reset whenever the pixel clock changes. Registers other than index and configuration, and the RAM, must not be touched while it is asserted: the VC2 does not answer and may hang the display bus too. The PROM and the standalone library both clear it before the Bt445 clock changes and set it afterwards ([PROM steps 34 and 46](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)). **Established** (specification p. 11 and 15; PROM and library code).
- **Revision.** Configuration bits 7:5, `000` for the first revision (specification). Published `gfxinfo` transcripts show VC2 revision A on every Indy found, matching `000` ([quick answers](#quick-answers)). The part is the Toshiba TC160G gate array, SGI part 099-8918-001, vendor part number S0895, 144-pin quad flat pack (specification p. 2). No differences between revisions are described anywhere read; the PROM keeps bits 5:2 of the word instead of 7:5, so what it stores in its board record is [unknown](../../platforms/newport/prom-bringup.md#unknowns).

## Bring-up sequence

**Established** (specification p. 15 and 16) and matched by the PROM ([steps 29 to 55](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)):

1. Program the RAMDAC clock for the monitor.
2. Set the slow-clock bit if the pixel clock is under 70 MHz and release the soft reset (together is allowed). The chip is ready.
3. Load the video-timing tables into RAM and write the Video Entry Pointer.
4. Set Video Timing Enable (and the interlace bit for an interlaced monitor). Video starts about 32 pixel clocks later. VINTR enable, blackout off and gensync can follow now or later.
5. Load the display-ID tables, write the DID Entry Pointer and the Scanline Length.
6. Set DID Function Enable.
7. Set Cursor Function Enable (the cursor comes up in glyph mode, disabled); load the glyph and position at any time.

To change monitor: clear the cursor, DID, video-timing, vertical-interrupt, gensync and display enables, soft-reset, redo steps 1 to 4, then re-enable DID and cursor. The tables and registers keep their values. A minimum delay between clearing the soft reset and a clock change may be needed (the specification does not give one). The PROM's final Display Control value is `0x009f`.

## Interrupts

- **Source.** The vertical interrupt is a video-timing channel (`VERT_INT_REX_N`, channel 0, state C) that the timing table drives; it reaches the REX3 only while Display Control bit 0 (VINTR enable) is set (specification p. 12 and 19). `VERT_STAT_GIO_N` (channel 4) is a separate vertical-status line to the GIO bus. Where in the frame the table raises the channel is a property of the table, not of the chip.
- **Latch and acknowledge.** The REX3 latches the falling edge in its `STATUS` register and ORs it with the Video Option's interrupt; reading `STATUS` clears it, `USER_STATUS` does not ([REX3 interrupts](../rex3/README.md#interrupts)). The VC2 itself has no status bit for it.
- **Board line.** The retrace interrupt appears on GIO line 2, local interrupt 1 bit 7, on the Indy and Indigo2 ([chips repository](https://github.com/jamesbraid/chips/blob/main/platforms/ip22/graphics-reset-and-retrace-latch.md#the-retrace-latch)).
- The VC2 raises nothing for its three error flags.

## Table formats

The VC2 is not a bus master; it reads three tables in its own RAM, which the host fills ([RAM map](#ram-map-the-irix-software-uses)). The cursor glyph is in [Glyph format](#glyph-format). **Established** for both tables below (specification p. 17 to 22, read as text and as the printed figures); the PROM's frame and line tables ([where the tables live](../../platforms/newport/prom-bringup.md#where-the-tables-live)) were not decoded against this grammar.

**Video timing** (entry pointer, index 0). Terms: a *state* is the value of 21 timing channels in three groups of seven (A = channels 20 to 14, B = 13 to 7, C = 6 to 0; the specification's channel table lists channel 7 under C, which cannot be right: its own definition is state B = channels 13 to 7 and state C = channels 6 to 0, the table names six channels for B's seven slots and eight for C's seven, so the group range governs and channel 7 is in B, **inferred**); a *state run* is a state and a duration; a *line* is a list of state runs; a *line sequence* is a circular chain of lines. Each duration counts 2-pixel clocks, at most 127.

- *Frame table:* a list of two-word entries, each a RAM pointer to a line sequence and a count of lines (individual lines, not cycles of the sequence); a count of 0 ends the frame and the generator restarts at the top.
- *Line table:* per state run, one or two 16-bit words. First word: bit 15 end-of-line flag, bits 14:8 duration, bit 7 set when no second word follows (clear when state B and C follow), bits 6:0 state A. Second word, when present: bit 15 equal to the first word's end flag, bits 14:8 state B, bit 7 always 1, bits 6:0 state C. If B and C do not change, the second word is left out. After the last run of a line comes one word, the RAM pointer of the next line in the sequence; a line may point to itself, and the existing tables always do. A typical monitor takes about 150 words, NTSC or PAL about 300.

**Display ID** (entry pointer, index 5). A frame table of one 16-bit pointer per scanline, ended by `0xffff`, each pointing at a scanline record: a list of 16-bit transitions, bits 15:5 the X position and bits 4:0 the display ID in force from there, the first X being 0 and the last record an X of 2047 as the end marker. Records need not be contiguous or in order, may be longer than the screen (the chip stops at the Scanline Length register or the end marker) and may be shared between lines or monitors by changing only the entry pointer and the scanline length. Generation uses a 64 by 21 FIFO of two display IDs and an 11-bit duration. The PROM's single record `0x0000, 0xffe0` (X 0, ID 0, then the end marker) is the smallest instance ([step 52](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)).

## Errors, timing and ordering

All **established** (specification p. 11 to 16, 24 and 25) unless marked.

- **Clocks.** The cursor, display-ID and video-timing back end and the display-bus interface run at half the pixel clock (at most 70 MHz); the master controller runs at a quarter of it for pixel clocks of 70 MHz or more and at half below. The slow-clock bit tells the chip which.
- **Display-bus accesses.** The chip synchronises the chip select and answers with an acknowledge, so the protocol is asynchronous (REX3 `ENASYNCACK`). RAM and register words are two bytes, most significant first, and must not be split ([RAM and register access](#the-cursor-ram-and-how-to-reach-it)). While a write is being committed the chip withholds the acknowledge for the next access, so back-to-back accesses stall rather than fail ([stall inside the chip](#the-cursor-ram-and-how-to-reach-it)). A write to RAM Address resets the byte phase.
- **FIFO underflow.** The video-timing FIFO (16 words of 28 bits, refilled when it falls below 12) and display-ID FIFO (64 by 21 bits, refilled below 58) are refilled from RAM during operation. An empty read is an error: for video timing the chip recovers once the FIFO refills; for display IDs it recovers at the next vertical retrace. The flags are configuration bits 4 and 3. Too many display-ID transitions on a line, or a table too slow to read, cause it.
- **Cursor error.** Configuration bit 2: the cursor position channel arrived before the line's cursor data was ready. The next line's glyph
  row is read when `HPOS_VC` deasserts, so the deadline is the horizontal blanking up to its next assertion (p. 11 and 35). Unknown: how many
  clocks the read takes under video-timing load; would be settled by the VC2 state tables.
- **Table writes during use.** Changing display-ID entries while the chip reads them may give wrong IDs for a frame; the next vertical retrace flushes the FIFO and corrects it. The Cursor Entry Pointer and the cursor position are latched at vertical blanking, so a change shows on the next frame and never tears; disable the cursor when pointer, mode and position change together. The DID Entry Pointer takes effect after the next vertical retrace. Cursor Enable and the blackout bit act at once.
- **Bad programming.** A video-timing enable before a valid table and entry pointer, or any enable before its tables, may leave the chip in an unknown state or hang it and the display bus. The board's reset input resets the whole chip, including the bus interface and Display Control, which soft reset leaves alone (**established**, p. 30). Clearing the soft-reset bit is a configuration write that the bus interface takes by itself, so it recovers the chip as long as no earlier write is still pending; with one pending the write stalls like any other (**inferred** from the write state machine, p. 29), and only the board reset remains. Display Control keeps its enable bits through a soft reset, so a bad enable is still set on release. That the Indy's memory-controller graphics reset ([PROM step 1](../../platforms/newport/prom-bringup.md)) drives that input is **inferred**.
- **Pixel clock range.** 12 to 140 MHz (an NTSC clock of 12.27 MHz at the low end).

## Wiring on the Newport board

- **Position.** `DCBADDR` 0, with a 32K by 16 static RAM (expandable to 64K by 16) on the chip's own memory bus and the clock input at half the pixel clock. Reset and genlock inputs come from the board.
- **Outputs** (specification p. 19; the specification calls the channel assignment "presumed" for the Newport and Guinness boards):

| Channel | Name | Goes to |
|---|---|---|
| 20, 19 | `CBLANK_DAC_N`, `CSYNC_DAC_N` | RAMDAC |
| 3, 2, 1 | composite, horizontal, vertical sync for the monitor | monitor connector |
| 18 | `TX_REQ_REX_N` | REX3, VRAM transfer request (two requests skip a line in interlace) |
| 10 | `SET_TSC_REX_N` | REX3, vertical sync that clears its line counter |
| 0 | `VERT_INT_REX_N` | REX3 vertical interrupt |
| 4 | `VERT_STAT_GIO_N` | GIO vertical status |
| 17, 16 | `SER_EN_RO_N`, `DSPLY_EN_RO_N` | the RO1 reorganiser chips (three copies each) |
| 9 | `CBLANK_CMAP_N` | the colour maps ([CMAP](../cmap/README.md#wiring-on-the-newport-board)) |
| 6 | `CBLANK_XMAP_N` | the XMAP9 pair |
| 8, 7 | `EOF_AB_N`, `HBLANK_AB_N` | the video option |
| 13, 12, 15, 14, 11 | `VPOS_VC_N`, `EOF_VC_N`, `HPOS_VC_N`, `VIS_LN_VC_N`, `ODDFIELD_VC_N` | inside the VC2 (cursor position, display-ID flush, vertical counter); odd-field also to a stereo monitor |
| 5 | spare | none |

- Cursor bits (two per pixel, two pixels wide) and display IDs (five bits, two pixels wide) go to the XMAP9 pair ([XMAP9](../xmap9/README.md#wiring-on-the-newport-board)). Cursor-position lead and the 29-pixel offset by board revision are in [where the constant 29 comes from](#where-the-constant-29-comes-from).
- Polarity and function of every channel are programmable per table. The channel bits of every shipped table were decoded: in all 19 tables the visible line asserts the visible-line and RO1 display-enable channels (14 and 16) on the same count, after the cursor-position channel (15) by the lead above; the XMAP9 blanking (6) follows one count later and the colour-map blanking (9) moves with it (in the two Mitsubishi high-resolution tables XMAP9 blanking moves with the visible-line channel and the colour map one count after); the RAMDAC blanking (20) follows, and the sync channels (19, 3, 2) pulse once per line. That is the behaviour the listed assignment gives each channel, so the assignment is **inferred** to hold for the shipped tables; only a schematic or the state tables would prove it. The spare channel 5 switches with the horizontal sync in some revision 3 tables (the 70 Hz 1024 and the 1280 ones), which the specification's table does not explain.

## Errata and driver workarounds

- No errata list or revision history comes with the specification. Unknown: errata of the first revision; would be settled by a later specification revision or the VC2 state tables, neither held.
- **Cursor X offset:** Linux subtracts 8 pixels (21 instead of 29) on board revision 3 where IRIX does not ([cursor origin](#where-the-constant-29-comes-from), [open](#open)). Established; which is right is unknown.
- **Configuration index:** Linux's header defines the configuration register as index 0x20 where the specification and NetBSD use 0x1f; with a 5-bit index 0x20 would select the Video Entry Pointer, so the revision Linux prints is unreliable ([open](#open)).
- **Soft-reset discipline:** every shipped driver releases the soft reset before any other VC2 access and holds it across clock changes, the avoidance of the hang above. The kernel polls `STATUS` bit 4 every 16 RAM words ([RAM and register access](#the-cursor-ram-and-how-to-reach-it)).
- **Display-ID updates:** the specification says a display-ID table edited while the chip reads it costs at most one frame, because the next vertical retrace flushes the FIFO. Unknown: whether any shipped software relies on it; would be settled by a search of the X server and kernel for table writes outside blanking.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Register map](#register-map) |
| reset values | [Reset state and revisions](#reset-state-and-revisions) |
| bring-up sequence | [Bring-up sequence](#bring-up-sequence) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [Table formats](#table-formats) |
| byte order | [The cursor RAM and how to reach it](#the-cursor-ram-and-how-to-reach-it) |
| error behaviour | [Errors, timing and ordering](#errors-timing-and-ordering) |
| timing and ordering | [Errors, timing and ordering](#errors-timing-and-ordering) |
| revision differences | [Reset state and revisions](#reset-state-and-revisions) |
| software expectations (IRIX, PROM, Linux) | [What a model has to do](#what-a-model-has-to-do) |
| pixel formats and arithmetic | [Glyph format](#glyph-format) and [Colours](#colours) |
| algorithms | [Table formats](#table-formats) and [Position](#position) |
| errata and driver workarounds | [Errata and driver workarounds](#errata-and-driver-workarounds) |
| board wiring | [Wiring on the Newport board](#wiring-on-the-newport-board) |

Checklist: complete

## Open

Entered in [questions](../../questions/README.md#vc2-cursor).

- **Origin of the X offset for each board.** Both IRIX and Linux use 29, Linux 21 on board revision 3, and the PROM tables for revision 3
  put the position channel 8 pixels later. Unknown: whether IRIX's cursor sits 8 pixels off on revision 3 (the kernel's tables are the `_r3` set there, [above](#where-the-constant-29-comes-from)),
  and the exact relation between the position-channel lead and the cursor origin. Would settle it: a revision 3 board running IRIX,
  or a published description of the VC2's internal pixel counter.
- **Out-of-range position.** The kernel's routine sends a 16-bit value with no clamp; the specification allows a maximum of 2047 for X (specification p. 14, matching the 11-bit X field of the display-ID records; the register table's 4095 is read as the 16-bit register's range, **inferred**) and 2047 for Y (register table p. 10). The chip starts the glyph when its pixel counter, cleared each horizontal blanking, equals the X register (**established**, specification p. 37,
  block diagram), so a value the counter never reaches should draw nothing (**inferred**). Unknown: how many bits the comparators
  take, and so what a larger or negative (wrapped) value does.
  IRIX can produce such values: a pointer at x = 0 with a hot spot of 31 gives -2 before the 16-bit mask. Would settle it: a board test that
  writes X values above 2047 and values just below zero (0xfffe) and watches where the glyph appears, or the VC2 state tables, which are not held.
- **64 x 64 x 1 colour.** Which two-bit code a set bit in the one plane drives, and which of `CURA` and `CURB` bit it uses. The
  specification does not say. Only the ide diagnostic uses the mode. Would settle it: a board running that diagnostic and a look at which
  of the cursor colour-map entries 0x1CE1 to 0x1CE3 the glyph shows, or the VC2 state tables (not held).
- **Crosshair column width.** One pixel or two ([Position](#position)). The ide command that selects the mode loads no colours; the X
  server loads the three cursor colours whenever it changes the cursor. A board running either would settle it, as would the chip's VHDL source (not held).
- **Third cursor colour in the X server.** What sets the third-colour pointer in the cursor record (zero after realizing). Would settle it: the 6.2 `ng1.so` or any caller that stores to that record.
- **Configuration revision.** The VC2 revision comes from index 0x1f bits 7 to 5 (000 for the first revision per the specification);
  Linux prints the field, but its header defines the register as 0x20 where the specification and NetBSD use 0x1f; a 5-bit index would
  read the Video Entry Pointer instead, so the revision Linux prints is **inferred** to be unreliable. Differences between revisions are
  not described anywhere read.

## Cold read

Last read at f847a1d64c54 on 2026-12-24: 3 gaps fixed, 10 hardware-only, 8 model approximations listed below. Partial: whether IRIX's cursor sits 8 pixels off on board revision 3, and whether the position lead rather than the 29 sets the origin; how many bits the position comparators take, so where an out-of-range position lands; which code a 64 x 64 set bit drives; whether the crosshair column is one pixel wide or two; register and RAM values after power-on beyond those the page settles; how many clocks a withheld acknowledge lasts; how many clocks cursor line processing takes before the error flag sets; the lane rule on a little-endian CPU; and the raw configuration word an Indy returns.

- X origin: use 29 as IRIX does on every revision; the specification says 31. Partial: the board revision 3 offset and the lead-or-29 question above.
- Out-of-range position: draw nothing when X or Y exceeds 2047. Partial: what a wrapped (negative) value does.
- 64 x 64 x 1 mode: draw the one plane as code 1. Partial: which code a set bit drives.
- Crosshair: draw the column one pixel wide. Partial: whether it is one pixel or two.
- Power-on state: start unspecified registers and RAM at zero. Partial: values after power-on beyond the page's settled ones.
- Error flags: never set configuration bits 2 to 4, and never hang on an enable before its tables.
- Acknowledge: complete each access at once. Partial: the length of a withheld acknowledge.
- Byte lanes: use the big-endian rule.
