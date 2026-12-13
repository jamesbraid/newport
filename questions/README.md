<!-- keep -->
# Open questions

Questions the binaries and sources read so far do not yet answer. No hardware is available, so each one is answered from software or published material.

Each entry gives the owning file, the routes already tried and the next route to try. Open questions are listed above. An answered question moves to the Answered section below, with a one-line answer and a link to the page that holds it.

## LG1 (Entry graphics board)

### REX1 pixel-memory probe outcomes

Bits 21, 16 and 1 of the probe commands and `AUX1` bit 8 are named and decoded (inferred) on the [REX1 page](../devices/rex1/README.md#the-pixel-memory-probe-commands): COLORAUX, COLORCOMP and COLORCOMPGT in the shipped header, so the second write is a one-sided colour compare. Open: which compare sense outcomes 0 (REX revision A) and 1 (revision B) are, and what they mean for the board. Routes tried: kernel, both PROMs and the `ide` board-info copy (same routine); no object reads info byte
0x29 afterwards; the `ide` VRAM test uses only the fill, point and glyph commands; the X server module (IRIX 5.3 and 6.5) never issues bit 16 and reads only the other board-info fields. Next: `gfxinfo` output on a real machine, if a transcript exists in a public archive.

### LSMODE repeat of 0

The X server's stippled fills (spans and rectangles) store 0 in both repeat bytes of `LSMODE` and need one pixel per pattern bit; the IRIX 6.2 OpenGL library stores a line-stipple factor of 256 as 0 and needs 256 ([LSMODE](../devices/rex1/true-lines.md#lsmode-length-and-repeat)). Both cannot hold for one counter. The byte roles are now read as 7:0 live counter and 15:8 reload factor (inferred, from the published REX3 specification's LSMODE and the writers; [LSADVLAST](../devices/rex1/true-lines.md#lsadvlast-command-bit-12) is inferred the same way and leaves no open question). The reading that fits every writer is a repeat honoured in line draws only, with 0 meaning 256 there; it differs from "0 means 1" only for a line drawn with both bytes 0, which is a GL factor of 256. Routes tried: every `LSMODE` writer in the 5.3 and 6.2 `lg1mc.so` and the 6.2 `libGLcore.so` and `libgl.so` (none writes unequal bytes), the ide REX test register test (patterns with equal bytes only), the wide-line code (it issues the stipple-save opcode and rewrites both bytes alike), the kernel context save, the 4.0.5G PROM (no writer), the REX3 specification (factor 1 to 255; repeat for lines only), the Linux and NetBSD Newport headers (names only), the ide Newport sources (a length-only write with repeat 0, never read back). Next: the 6.5 X server module for a write with unequal bytes; a published description of the REX1 stipple unit, if one exists; published output from a real Entry board of a stippled OpenGL line with a repeat factor of 256.

### CONFIGMODE bit 31, bits 22:21, and the FIFO interrupt condition

`initRex` and the pixel DMA path store 0x807fe000; `lightPcxSwap` saves bit 31 inverted. The X server stores 0xc0180000 | (level << 13) and 0x80180000 | (level << 13) (levels 7 to 31), so bits 17:13 are a level and bits 20:19 are constant ([REX1 register list](../devices/rex1/registers.md)); what bit 31 does, what bits 22:21 do (the kernel sets them, the server does not), and which count crosses the level to raise the interrupt on GIO line 0 are not settled. Routes tried: every kernel and X server user. Next: the ide `lg1_*` tests and any GIO specification section on the FIFO.

### VC1 timing-program grammar and register fields

Owning file: `devices/vc1/README.md` and `devices/vc1/timing-tables.md`. No VC1 data sheet is held. The frame table's three-byte records and the line programs' four-byte
trailers are now read ([structure](../devices/vc1/timing-tables.md#how-the-tables-are-put-together-read-2026-11-29), inferred); the display-id line records were already settled. Open: the
grammar inside a line program, the unit of a line count, the frame table's trailing bytes, and the register fields. Routes tried: the Library by name and by part number
`L1A6654`, the kernel and PROM tables, the shipped diagnostics' strings, and the Express `VC1.h` in the public gr2 repository (its word format does not fit the Entry byte
stream). Next: the LSI Logic VC1 data sheet if it can be found outside the Library.

### REX1 chip part number and colour-map part on a revision below 2 board

Only photographs exist (Library `photos/`): the REX part number is not legible. Next: a higher-resolution photograph of an LG1
board, or the board's parts list if SGI published one.

### Shaded drawing: SHADECONTINUE and INITFRAC

Owning files: [shaded drawing](../devices/rex1/shaded-drawing.md), [GL context state](../devices/rex1/gl-context-state.md) and [true lines](../devices/rex1/true-lines.md). What is open is a hardware behaviour the IRIX 6.2 GL expects but whose arithmetic no shipped software contains (the dither, command bit 25, the `AUX1` fraction and range bits, `AWEIGHT`, the physical buffer nibbles and how the screen masks combine are settled as unknown (final) on the owning pages, the dither in its own entry below; out-of-range colours have an inferred sibling reading there; the outside polarity is a software expectation there):

Unknown (final): no shipped binary, published specification or capture decides the effect of `SHADECONTINUE`, `INITFRAC`, `LRQPOLY`, `AWEIGHT` or the colour clamp. Only a framebuffer read of a line or shaded row from an Entry board would show it, and no hardware measurement is planned.

- The effect of `SHADECONTINUE` (the reading "continue the colour between 32-pixel pieces" is a name-based inference) and of `INITFRAC`.

`INITFRAC` narrowed 2026-11-29: the IRIS GL sets it in all seven command words it keeps, including lines and polygon rows that write fractions, and the OpenGL library never does, so it neither enables written fractions nor replaces them (reading and the discriminating draw in [span and pattern rules](../devices/rex1/span-and-pattern-rules.md#2-initfrac-command-bit-18-0x40000)). The remaining reading, that it matters only for state a previous draw left behind, has no software that depends on it. No hardware measurement is planned.

Added 2026-11-29 from emulator-side guest stores of the IRIS GL `bongo` saver on the Entry model (what the guest sends, not a board): its polygon rows use the words 0x3206c121 and 0x3206c521 (shade, dither, RGB mode, LRQPOLY and INITFRAC set, SHADECONTINUE clear), with `AUX1` 0x2c2 on every patterned row and 0x2e6 and 0x2fa alternating (523 and 520 stores): the OpenGL values (0x202, 0x226, 0x23a) plus bits 7:6 (COLORCOMPLT and COLORCOMPEQ), and no command sets bit 16, so the compare is read as unused. In those guest stores, of 5.3 million colour-register stores, 199875 (3.8 per cent) carry an integer part outside the 512 to 767 window that encodes 0 to 255, so the chip sees under- and overshoot from the host and its clamp or wrap rule matters; no software states it. Still unknown for the same reasons below.

Added 2026-12-04: the ide source's one `INITFRAC` writer is its line draw (integer start, slope, no fraction register written); its point, block, shaded span and polygon rows leave the flag clear and draw colours from a written start and slopes. That points the flag at the minor-axis start fraction and away from colour fractions, weakly ([span and pattern rules](../devices/rex1/span-and-pattern-rules.md#2-initfrac-command-bit-18-0x40000)). No hardware measurement is planned.

Routes tried: every `__glRex*` routine for the span, triangle-row, point, line, clear and copy paths in the 6.2 `libGLcore.so` of the IP20LG1MC arch, the constants of the 6.2 `libgl.so`, the ide diagnostics' REX, VRAM and pattern tests and the ide GL test (source tree), the 6.2 `lg1.a` context code, `lg1mc.so` for the command words, and the public Linux Newport header by name (the file body was not retrievable). Routes not run: the IRIS GL (`libgl.so`) polygon and line code for the same board, which was read only for its command words and context set-up (2026-11-25); the 5.3 and 6.5 builds of the same library if the media hold one for this board; published Newport (REX3) documentation, used only for names unless the register layouts are shown to match. No hardware measurement is planned.

### REX1 dither: matrix, phase, amplitude, and the `AUX1` fraction and range bits

Owning file: [shaded drawing](../devices/rex1/shaded-drawing.md#2-colour-to-pixel-truncation-or-dither). Known: the chip dithers in hardware when command bit 15 is set (header name, the GL's use, and a 1991 remark by an SGI employee that REX dithers 24-bit colour into the colour map); the position dependence is inferred, and so is the absence of a visible wrap on a carry. Weakly inferred: the matrix is the REX3 4 by 4 Bayer matrix, from lineage (shared register shapes, command-bit names and order) against known differences (REX3 scales and rounds in hardware, REX1's GL does both itself). Unknown (final): no shipped binary, published specification or capture decides whether that is REX1's matrix, whether its phase is window-relative or screen-absolute, the compare rule, the amplitude, which fraction bits feed it, or what `FRACTION1:0` and `DITHERRANGE` control (REX3 has no counterpart). Only a read of a dithered fill on an Entry board would show them, and no hardware measurement is planned. Routes tried: the REX3 specification (sections 3.8.2, 3.8.3, 5.4.3.2, the DRAWMODE tables), NetBSD, OpenBSD and Linux Newport headers (names only), MAME's Entry-board model (no drawing dither), the `ide` LG1 sources, both PROMs, the 5.3, 6.2 and 6.5 kernels, X server modules and `Xsgi`, the 6.2 and 6.5 OpenGL and IRIS GL libraries of the Entry arch (the generic software table is the same matrix; the Entry board never reaches it), the Library's Usenet archive (one 1991 remark, no table), the Indigo owner's guide (no dither text). Not searched: a published framebuffer dump or high-magnification screenshot of a dithered fill from an Indigo Entry board. No hardware measurement is planned.

### Rows whose end is before their start

Owning file: [span and pattern rules](../devices/rex1/span-and-pattern-rules.md#3-a-row-whose-end-is-before-its-start). Open: whether REX1 draws no pixel or one for an end exactly one before the start (the IRIS GL `bongo` model trace sends it for 34,695 of 248,834 patterned rows and the X server skips it), and whether the fraction of `XENDF` takes part in the stop test. Routes tried: the X server span, triangle and polygon code, the kernel and PROM, both GL libraries' span and triangle-row routines, the `ide.IP20` image (no span draw), the model trace of `bongo`. Next: tally the low 11 bits of the end for the rows whose integer end is one before the start; a framebuffer capture of a thin IRIS GL or OpenGL triangle from an Entry board.

### REX1 pattern phase of a stippled draw

Owning file: [span and pattern rules](../devices/rex1/span-and-pattern-rules.md#5-the-iris-gl-clear-what-it-does-with-the-current-pattern-and-what-bongo-sets-before-it). Open: whether the engine anchors a `ZPATTERN` word at the span start and repeats it (the IRIS GL's pre-rotation by the start x fits that), and whether the library's window-relative phase is the one the `defpattern` manual page's screen-aligned tiles describe. Routes tried: both GL libraries' stippled span and rectangle routines, the `clear` path, `bongo`'s pattern setup, the X server's bitmap routines, the ide image, the REX3 specification (not counted). Next: a published framebuffer capture of an IRIS GL stippled rectangle or `clear` from an Entry board; a board test with `XYWIN` zero and non-zero.

### REX1 behaviour for a command value the header does not name

Owning file: [span and pattern rules](../devices/rex1/span-and-pattern-rules.md#4-a-command-value-the-header-does-not-name). Open: what the engine does with an opcode of 4 to 7 (the header names 4 to 6 as `REX_ANTITOP`, `REX_ANTIBOT`, `REX_ANTIAUX`, and no object read issues them) or any other value no software sends: ignore it, never clear busy, or answer with a bus error. Routes tried: the command words of the kernel, PROM, X server, both GL libraries and the `ide.IP20` image, the model-trace summaries of `bongo` and the OpenGL `ivview` torus (opcodes 0 and 1 only; not an exhaustive search of every constant). Added 2026-12-04: both IP20 PROMs' nine command words and every command store in the ide LG1 shell, its DMA tests and the standalone graphics library use opcodes 0, 1 and 3 only. Next: a published description of the anti-aliased line opcodes, or a board test.

### XYMOVE in the PROM copy routine

The X server's copy routine settles the sign for the X server (source minus destination, in stored coordinates; [REX1](../devices/rex1/registers.md)). The PROM routine at 0xbfc2d9f8 stores the differences of its two coordinate pairs in an order that matches only if its second pair is the source, and no caller was found in the 4.0.5D console code. Routes tried: table-entry callers in 0xbfc2f000-0xbfc41000. Next: other firmware callers of the draw table, the 4.0.5G console.

### X server and kernel: the colour source, the logic-operation nibble and what `AUX2` bits 11:0 do

The X server fills with command 0x329 and takes colour, mask and operation from `XSTATE`; the kernel and PROM fill with 0x30000329 and take the colour from `COLORREDI`; the X server's glyph path fills a background with 0x30000329 using only `XSTATE`. The one consistent reading is that `XSTATE` bits 7:0 and `COLORREDI` are the same state, but the effect of a non-zero nibble in both places (the PutImage path sets both) and of `XSTATE` bit 29 in the copy words is not read. 0x328 and 0xf11 are settled as not being commands: the line code ORs 0x328 and 0x121 into a word holding the operation and DRAW, and ORs 0xf11 into `AUX2` ([board page review](../platforms/lg1/README.md#review-2026-11-23-of-this-section)); whether `AUX2` bits 11:0 do what the shipped header's names for them say (screen mask enables and polarity, CID match nibbles), are not read. The slope registers' arithmetic (`MINORSLOPE`, the colour slopes, `XSAVE`, `XYMOVE`) is now read for the IRIX 6.2 GL on [true lines](../devices/rex1/true-lines.md) and [shaded drawing](../devices/rex1/shaded-drawing.md); the X server's own sloped loops are not. Added 2026-11-29: `rexDrawSolidRects` (6.5 `lg1mc.so`, which starts at 0x5f0e1de8 and is 0x1ac bytes long; the shift is at 0x5f0e1e70, 0x88 bytes in) shifts its fourth argument into bits 31:24 of the register at offset 8 with no table (`XSTATE` is the name used on these pages for that offset; it is unverified here, as no header naming it was read for this), and the copy paths store operation 3 with bit 29 (0x23ff0000), so the X server's numbering is the caller's raster-operation code; whether the callers pass X11's `GX` order (copy is 3 there, which fits) was not traced. Emulator-side guest stores of a desktop session and the `bongo` saver (what the guest sends, not a board) show only operation 3 issued (1,116,023 commands with nibble 3, 438 with `XSTATE` 3), so no run so far exercises another. The table beyond replace stays unknown.

Routes tried: the X server's draw routines (5.3 and 6.5). Next: read the sloped-segment loops of `rexLineSS`, `rexSolidZeroSeg` and `rexFillTriangle` in full.

### Per-window colour map and buffer: how the VC1 turns its tables into pixels

The X server loads window-id line and frame tables into the VC1 SRAM and writes a mode word per id into the display-mode window ([board page](../platforms/lg1/README.md#x-server-the-colour-map-vc1-and-cursor)); the table formats, the mode-word bank field and the per-DID banks are now on [display IDs and the mode table](../devices/vc1/did-xmap.md) and [colour-map banks](../devices/bt479/banks.md). Still unknown: what the chip does with mode-word bits 0, 9:8 and 14:12 and the odd half of the table, whether the index offset adds or replaces, how pop-up pixels reach bank 3, and whether the second plane group is ever displayed (value 3 is named `CIDPLANES` in the shipped header). Also unknown: whether VC1 register 0x80 is a data latch (the retrace handler needs it to behave as one) and what generates the retrace pulse. The pixel DMA's GIO address (the CPU physical address of `RWAUX1` GO) and mode word (0x50 or 0x52, written to `dma_mode` by `MCdma`) are decoded on the board page review. Routes tried: every kernel and X server user; the `ide` VC1 test strings. Next: the Express VC1 headers under the exposure note above.

## REX3 and Newport from a little-endian CPU

### Which bytes REX3 takes from a store on a little-endian CPU

Owning file: [REX3 byte lanes](../devices/rex3/byte-lanes.md). Open: for `DCBDATA0` writes of more than one byte, for packed `HOSTRW0`
pixels of 12 bits or fewer and for unpacked 8-bit pixels, which of three rules REX3 follows when the CPU is little-endian (address
order with the endian bit honoured, fixed big-endian lanes, or a byte reversal in the chip); the page tabulates what a driver stores
under each. Also open: that the MC sets the byte-count cycle's little-endian bit from its CPU bit for a programmed-I/O access, and that
the MC and multiplexer specifications describe the Indy and Indigo2 parts. Routes tried: the REX3, GIO64, MC and multiplexer
specifications in full text; the IRIX 6.5.7 Newport sources (no endian branch); the 6.5 IP22 kernel's `DCBDATA0` and `HOSTRW0`
access sizes (big-endian only); Linux and NetBSD (big-endian only); the Library's Usenet and mailing-list archives by keyword.
Not tried: the OpenBSD and MAME Newport code (not in the Library; big-endian machines, so unlikely to help); the REX3 specification's page images beyond
page 79; the Newport hardware header and the helper-macro headers the PROM library uses (not in the source tree or media; if an Indy PROM or `ide` image carries them as debug information they would show whether the little-endian build changes the byte-member names); the 6.5.22 IP22 kernel (not in the local media). Next: a published description of REX3's GIO pad logic or a
run of any little-endian CPU against a real REX3, if a transcript exists in a public archive.

### Newport 24-bit board: remaining gaps

Owning file: [Newport board](../platforms/newport/README.md). Open: the visual each entry of the X server's per-depth tables names (the arrays
are filled at run time in `rex3Init`); the contents of Bt445 (the Brooktree Bt445 data sheet is an image-only scan that has not been read page by
page); whether a board with revision 2 or higher can report 24 planes with bit 7 set. Routes tried: the PROM source, the IP22 kernel's
`newport_init.o`, the `ng1.so` data tables and `rex3Install24Map`, the Library by part name. Next: decompile `rex3Init` and `rex3Probe` in
`ng1.so` for the visual arrays; read the Bt445 scan page by page from images. (The Indigo2 board-revision source and the colour-map specification
were answered 2026-12-10: see the [board page](../platforms/newport/README.md#how-software-finds-the-depth) and [CMAP](../devices/cmap/README.md).)

### Stock Indy PROM bring-up: Bt445 registers and the address-11 clock chip

Owning file: [the PROM bring-up](../platforms/newport/prom-bringup.md). Open: what the 40-odd Bt445 index and data writes mean (the data sheet is an image-only scan), what the address-11 serial load (56 bits, board revisions 1 to 5) programs, what the PROM keeps from the VC2 configuration word at record +0x2a, the panel transfers, and what each monitor ID strap means. Routes tried: the REX3, VC2, XMAP9 and MC specifications, the CMAP page, both PROM images. Next: read the Bt445 scan page by page; a published board-revision-1 to 5 schematic or clock-chip data sheet would settle it.

### What the Indigo2's display-bus device at address 0xA is

Owning file: [Newport board](../platforms/newport/README.md). The IRIX 6.5.22 IP22 driver reads the board revision from bits 7:5 of one byte at
display-bus address 0xA, register 0 (mode word `0x00844501`), then writes 4, waits 10 ms and writes 7. The REX3 specification marks addresses 0xA to
0xE undefined for Newport. Open: what the device is, what 4 then 7 do, and whether a raw 7 means "no device". Routes tried: the REX3, XMAP9, VC2
and colour-map documents, the kernel object, the Library by name. Next: the IRIX `ide` Newport sources for the Indigo2 board-version read
(`lg3_version`), and the Indigo2 Newport board photographs in the Library for a part near the display connector.

Partly answered: where the board revision is read, and how the PROM maps the value (raw 7 is board revision 1, raw 0 is 2), are on the [Newport board page](../platforms/newport/README.md#how-software-finds-the-depth) and in [PROM bring-up, phase C](../platforms/newport/prom-bringup.md#phase-c-per-board-entry-and-board-information-probe). Still open: what the device is (Linux's header names address 10 as an LG3 board-version chip, one source, name only), what the 4 and the 7 writes do, and whether a raw 7 means no device.

### Where red's integer sits in the shade registers in RGB mode, and the slopes' bit positions

Owning file: [REX3 colour sources](../devices/rex3/colour-and-patterns.md). The specification's register table prints `o12.11` for `colorred` and `o8.11` for green, blue and alpha, with the note "RGB red = o8.15"; the slopes print as signed magnitude in and two's complement out with no bit numbers. The 24-bit placement of a pixel in `colori` and `colorback` is answered ([red in bits 7:0](../devices/rex3/colour-and-patterns.md#what-the-shipped-x-server-writes-at-depth-24), from the X server's writers). Still open: the shade iterators. Routes tried, all without a non-zero shade write: `ng1.so` and the `IP22NG1` server (zero at initialisation only), the kernel textport, `ng1.a`, both PROM images, the specification text. The Newport OpenGL core is not in the held media. Next: that library, from any release that holds it.

## VC2 cursor

### Cursor X origin on each board revision

Owning file: [VC2](../devices/vc2/README.md#where-the-constant-29-comes-from). IRIX adds 29 to X and 31 to Y; Linux uses 29, and 21 on board
revision 3. The PROM library's timing tables put the cursor-position channel 18 state-run units (36 pixels) ahead of the visible line for
boards below revision 3 and 14 units for revision 3, an 8-pixel difference that matches Linux. The IRIX kernel carries the same tables
and selects them by the same rule, yet its position routine adds 29 on every revision. Open: whether IRIX is 8 pixels off on revision 3 or
the lead does not set the origin alone, and the exact relation between the lead and the origin (the specification asks for a lead of 20
units and gives an origin of 31 pixels). Routes tried: the VC2 and XMAP9 specifications, `newportPositionCursor`, `initVC2`,
`newportInitInfo`, the kernel's and the PROM library's tables, Linux and NetBSD. Next: a published report or capture of cursor
placement on a revision 3 board.

### What the VC2 does with an out-of-range cursor position

Owning file: [VC2](../devices/vc2/README.md#open). The specification's maximum for X is 2047 in the text and 4095 in the register table
(Y 2047). IRIX sends `x - hotx + 29` with no clamp and masks it to 16 bits, so a pointer at x = 0 with a large hot spot gives a wrapped
value. Routes tried: the specification in full text, the kernel routine, the ide `ng1vc2cursor` command (writes raw values). Next: any
published note on the VC2 cursor counter; otherwise unknown with no shipped software depending on it.

### 64 x 64 x 1 cursor and crosshair colour codes

Owning file: [VC2](../devices/vc2/README.md#open). The specification does not say which two-bit cursor code a set pixel of the one-plane
64 x 64 glyph produces, or which code the crosshair drives (its block diagram feeds the crosshair to input "01"). Only the ide command
`ng1vc2cursormode` selects either. Routes tried: the specification (text and the cursor-generation figure), the PROM library, the ide
sources, the kernel and X server (neither sets the 64 x 64 bit; the X server sets the crosshair bit). Next: the image-only parts of the
specification at higher resolution; any published screenshot of the crosshair.

### X server glyph buffer rows and the third cursor colour

Owning file: [VC2](../devices/vc2/README.md#glyph-format). `rex3DisplayCursor` fills at most 32 rows from the cursor bitmaps; whether the
rest of its 256-byte buffer is cleared first, and what sets the flag byte in the extra colour record that selects the three-colour
glyph, were not read. Routes tried: `rex3DisplayCursor`, `rex3InstallCursor`. Next: decode the cursor realize routine (`nfbRealizeCursor`)
that allocates the buffer.

## REX3 host pixels

### Which host depth the X server sets for each visual

Owning file: [REX3 host pixels](../devices/rex3/host-pixels.md#open). All six image routines OR `RWPACKED` into a per-visual `DRAWMODE1`
base word at offset 20 of a per-format record found through a table in the screen record; the records are filled elsewhere. Routes tried: the six routines, `rex3Init`, the visual setup
by string and constant search. Next: decode the code that fills those records (the 24-bit visual setup).

## Masked INT2 local0 bits and the Indigo board summary (2026-12-09)

- **Does a masked local0 bit still show in the status word, or only on the output line?** Unknown here. [rex1/README.md](../devices/rex1/README.md) says `lightFIFO` clears the mask bit, waits for the status bit to fall and re-enables the mask, and says nothing about what a masked bit does to the status read. A reading that the mask gates only the CPU output, and that IRIX ANDs the status with the mask in software, is plausible but not established: `lightInitInfo` writing the status back with bit 4 cleared is one lead. Routes tried: the page's FIFO section and the `lightFIFO` description. Next route: read the status-read and `lightFIFO` code in the IRIX 6.2 LG1 objects in full and check each use of the status against the mask, then grade the result.
- **Status of each Indigo graphics board in one place.** No page here holds it. LG1 window, probe and the 1024 by 768 by 8 mode are established ([platforms/lg1](../platforms/lg1/README.md)). REX1 has an unknown dither range (`ditherrange`, [rex1/registers.md](../devices/rex1/registers.md)), and logic-op and out-of-range colour behaviour are unknown; that is the first blocker for a bit-exact REX1. GR2, HQ2 and GE7 are in the gr2 repository, where their probe and window facts are graded; the HQ2 instruction set is partly unknown there. Next route: a short board table linking each repository's page, written once those pages are on main.

## Answered

None yet. Entries that are only partly answered stay above, with the partial answer linked.

