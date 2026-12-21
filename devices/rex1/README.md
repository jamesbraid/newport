# REX1 raster engine (Indigo Entry graphics board, LG1)

Also looked up as: LG1 raster engine, REX1 (Entry), the Indigo Entry graphics chip.

REX1 is the drawing chip on the Indigo's Entry graphics board. It takes coordinate, colour and command writes from the CPU over
GIO32 and fills, copies and plots pixels in an 8-bit-per-pixel 1024 by 768 frame buffer, and it is also the access path to the
board's video controller ([VC1](../vc1/README.md)), colour map ([Bt479 / LUT1](../bt479/README.md)) and pixel clock. The register
list is in [registers.md](registers.md) (source `registers.toml`); this page is the working model a QEMU implementer needs.
Board-level facts (slot, probing, interrupts, what the PROM and IRIX do) are in the [LG1 board page](../../platforms/lg1/README.md).

Grades follow [AGENTS.md](../../AGENTS.md). Sources, in the order used: the IRIX 6.5 IP20 boot object `lg1.a`
(members `light.o`, `light_init.o`, `light_tp.o`, `light_retrace.o`, `light_dma.o`, decompiled in Ghidra through the retools
submodule and cross-read as MIPS assembly), the IP20 PROMs 070-8116-004 (4.0.5D) and 070-8116-005 (4.0.5G), the IRIX `ide`
diagnostic for the IP20 (the REX register test and its register-name strings), and the NetBSD sgimips `light.c`/`lightreg.h` (a
public driver; established). MAME's `light.cpp` was read afterwards as a note from another project; its offsets and
command values agree with what is written here and it supplied none of the established facts. The one exception is the offset and name of `DIAGVRAM`, which rest on it alone and are graded unknown; a REX1 data sheet or a register read on a real board would settle them. The chip's revision as read by software:
`WCLOCK` bits 2:0, see below. Nothing was measured on a board.

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| What are the LG1 reset values? | Unknown: no shipped software reads a register before writing it. The standalone init writes `XYWIN` 0x08000800 (the 0x800 bias in both axes), `CONFIGMODE` 0x807fe000, `AUX2` 0x20000000, a no-op `COMMAND` GO and `AUX1` 0, and the board is rejected unless `XYWIN` then reads 0x08000800, so the init, not the reset, is what software relies on. The [generated register list](registers.md) carries "unknown" in its reset column for the same reason. Would be settled by a read of the registers after a hardware reset, or a data sheet. | unknown |
| What are the wide-glyph piece bounds? | 16-pixel pieces; every piece but the last is 0x300005a1 with `XENDI` the piece's last column, the last is 0x300005a9 with `XENDI` the glyph's right column. [Glyph rows and wide-glyph pieces](#glyph-rows-and-wide-glyph-pieces) | established (IRIX source, kernel `light_drawbitmap`) |
| What do `XYWIN` and the screen masks do? | `XYWIN` is the window origin added to the coordinates (with the 0x800 bias); `SMASK1` is the clip rectangle in screen coordinates, enabled by `AUX2` bit 0 with polarity bit 4. See [window origin and clip](../../platforms/lg1/window-origin-and-clip.md#answer-in-brief) and [GL context state](gl-context-state.md#smask1-and-aux2). | origin established for the writers; clip inferred |

## Identity and what software can learn

- **Chip marking, observed** in a photograph of an LG1 board (Library
  `photos/sgistuff-indigo/indigo-lg1a-1001.jpg`): the large LSI Logic gate-array package on the right-hand half of the board
  (beside eight small memory parts) is marked "LSI LOGIC", "REX1.5", "REV. A" (**established**, read at high magnification, text upside down on the board as photographed). The part number line above it reads L1A6761 or a near misprint of it: treat the digits as **unknown**; a sharper photograph of that package, a parts list for the board or an LSI Logic data sheet for the part would settle them. The software name "REX" (lightProbe's board info, the ide test's "REX register r/w test") is **established**.
- **Revision as software sees it.** `WCLOCK` read with `CONFIGSEL` = 4: bits 2:0 are a board revision. The kernel takes
  `rev < 2` to be an LG1 (Bt479 colour map, first clock table, `htp` function table `lg1_htp_fncs`) and `rev >= 2` an LG2
  (LUT1 colour map, second clock table, `lg2_htp_fncs`). Bits 5:3 are a monitor type (6 selects a variant of the colour map
  command word) and bit 6 set means no video option: software stores 1 in a "video installed" word when the bit is clear
  ([board configuration byte](../../platforms/lg1/board-config-byte.md): readers and what a model returns). NetBSD agrees about the
  `rev < 2` rule. **Established** for the three fields as software uses them; that the bit is a strap for the optional video board
  is **inferred**.
  Values a real board returns: **unknown**; a `WCLOCK` read on a real LG1 or LG2 board, or a `gfxinfo` transcript, would settle them.
- A second "head": a second board at the next 0x8000 (`0x1f3f8000`). Established that both addresses are probed; whether a
  real second board works with IRIX: the kernel keeps a per-board table of two entries, so the code path exists.

## Address model

Established. The board occupies at least 32K of the GIO graphics slot (NetBSD maps 0x7fff bytes; the kernel maps 0x5000 bytes
to a user process, so the register file ends below 0x5000). Three kinds of location:

1. **Drawing registers** at 0x000 to 0x08c, 32 bits each (see the register list).
2. **Configuration registers** at 0x4790 to 0x47ff.
3. **GO aliases**: every register at `x` is also at `x + 0x800`.

A write to a SET address (`x`) stores the value and does nothing else. A write to the GO address stores the value and then
runs the command word that is currently in `COMMAND`. A *read* of a GO address also runs the command (without a store): the
PROM's board probe reads GO address 0x800 after storing a no-op command at 0x000, and NetBSD's rectangle fill ends with a read
of the command GO address. For the off-chip ports the GO alias is the "do it" strobe: writes to GO transfer the byte, a read of
GO starts a read cycle (see below). A qtest can discriminate: a drawing register written at SET draws nothing, the same
register written at GO draws; reading GO draws too.

**Byte lanes.** Every access is a 32-bit load or store; the kernel and the X server driver issue only 32-bit loads and stores at the configuration
offsets 0x4790 to 0x47ff and their GO aliases (0x4f90 to 0x4fff), and the PROM and kernel use only 32-bit accesses everywhere. Values are big-endian words as the CPU sees them.

## Busy handling

Established. The engine has a busy flag at `CONFIGMODE` bit 0. Before every drawing sequence the kernel and the PROM spin
reading it until it clears. The probe polls it up to 300000 times with a one microsecond delay each, and treats a board whose
busy bit never clears as absent (`lightProbe`). Cursor and retrace code also wait for `CONFIGMODE` bits 28:24 to clear, which is
**inferred** to be a count of commands still in the board's FIFO. The X server polls a second five-bit count, bits 12:8, before a burst of
stores and waits for it to fall to 21 minus its FIFO level setting, 14 at the default (inferred to be the FIFO fill level; [`CONFIGMODE`](registers.md#register-configmode)). A model that completes drawing synchronously (busy always
reads 0, both counts 0) satisfies all shipped code; one that counts queued commands must let every count drain, and the depth and drain rate are unknown.

The kernel has a FIFO-full interrupt on GIO line 0 (INT2 local 0 bit 0): `lightFIFO` clears the mask bit, spins until the status
bit falls (up to 300000 microseconds), counts it in a statistics field and re-enables the mask; a timeout prints "lg1: REX fifo
timeout." and kills the offending process. Established that this is the only user. What raises the interrupt (the REX FIFO
above a threshold; the driver exposes the thresholds `mg1_hiwater` = 0 and `mg1_lowater` = 4 as global variables that nothing
in this object reads) is **inferred**. A model may never assert it.

## Drawing model

All established from what the shipped code issues; the chip's behaviour for commands the code never issues is unknown, and only a REX1 data sheet or a board test would settle it.

- **Coordinates.** XSTARTI, YSTARTI, XENDI, YENDI are 12-bit integers; software stores 767 minus its own y, and its own y counts up
  from the bottom, so the stored value is the row counted from the top: display row = stored y, origin top-left (**inferred**;
  the evidence is under [Y origin](#y-origin)). `XYWIN` is initialised to 0x08000800 and a board answering anything else in that register is rejected by
  NetBSD's match routine. `SMASK1X/1Y` clip to a rectangle of 10-bit fields; `SMASK2` to `SMASK4` hold further rectangles of a partly covered window, which `AUX2` enables ([screen masks and `AUX2`](gl-context-state.md#smask1-and-aux2)).
- **Colour.** Foreground is an 8-bit index in `COLORREDI`. Background in `COLORBACK` is used only by NetBSD with ZOPAQUE.
- **Write mask.** `RWMASK` (0xff from the probe in init) is the pixel write mask the ide graphics shell loads; the X server never writes it and keeps its mask in `XSTATE` bits 23:16 (see [tile fill](tile-fill.md)). While the desktop draws it holds 0: the kernel's context load writes it from a zero image, and the hardware is inferred not to gate host-data pixel writes with it ([colour-map install](../../platforms/lg1/colormap-install.md#4-rwmask)). The PROM never stores `XSTATE`: no store at offset 0x8 of the board was found in the 4.0.5D or 4.0.5G board-info, initialisation, fill, point, glyph and copy routines, while the same search did find the `RWMASK` store (0xff at offset 0x78) and the `AUX1` stores, so it could hit. Its draws therefore run with `XSTATE` as it stands: unknown at reset and, in 4.0.5G, the 0xaaaaaaaa that the power-on register test leaves there, a mask of 0xaa against `RWMASK` 0xff (**inferred**; [the write-mask rule](gl-context-state.md)). `AUX2`'s top three bits are one plane-group code (`lightSetDestinationPlanes`): 0 none, 1 pixel planes, 2 overlay planes, 3 CID planes, names from the shipped header (**established** as names; effect **inferred**, see [overlay planes and bank 3](../../platforms/lg1/desktop-and-overlays.md)).
- **Logic op.** Bits 31:28 of the command. The kernel, PROM and NetBSD issue only 3 (replace); the X server and the GL libraries issue all sixteen X raster operations, or leave the nibble empty and take the operation from `XSTATE` bits 27:24 (inferred; [span and pattern rules](span-and-pattern-rules.md)). The table of what the sixteen do is not from a manual.

### Commands the software issues (kernel, PROM and NetBSD)

| Word | Meaning | Issuer |
|---|---|---|
| `0x00000000` | no-op; latches coordinates | PROM and NetBSD before a glyph, board probe |
| `0x30000329` | solid rectangle XSTARTI..XENDI by YSTARTI..YENDI in the foreground colour | kernel `light_sboxfi`, PROM clear/fill, NetBSD fill |
| `0x30080329` | rectangle copy: destination is the rectangle, source is displaced by `XYMOVE` | PROM scroll, NetBSD copy |
| `0x30000001` | one pixel at XSTARTI, YSTARTI | kernel `light_pnt2i`, PROM |
| `0x300005b9` | glyph row up to 16 wide; each write to `ZPATTERN` GO draws one row, y steps toward YENDI | kernel `light_drawbitmap`, PROM |
| `0x300005a1` / `0x300005a9` | wide glyph: pieces of up to 16 pixels, last piece (`a9`) ends the row | kernel `light_drawbitmap` |
| `0x30200021`, `0x30210021`, `0x30200023` | pixel-memory write, write and read through `RWAUX1`, decoded [below](#the-pixel-memory-probe-commands) | kernel `lightInitInfo`, PROM board info (0xbfc0fa00), ide board info |

The X server issues more command words (0x329 and 0x80329 with the operation and colour in `XSTATE`, 0x1, 0x121, 0x921, 0x200121, 0x2000a9, 0x2000ab, 0x5a1 to 0x5b9 and others) and reads back more state; they are tabulated with their callers on the [board page](../../platforms/lg1/README.md#x-server-the-drawing-commands-it-issues) and the words are CMD_ constants in the [register list](registers.md).

**Inferred: dither matrix.** REX1's own ordered-dither matrix is unknown ([shaded drawing](shaded-drawing.md#2-colour-to-pixel-truncation-or-dither)). The sgi-origami engine dithers with REX3's 4 by 4 Bayer matrix, which is also the table the generic software path of the IRIX library holds, so no shipped software tells it from the chip's. A REX1 data sheet or a captured frame of a dithered fill from a board would replace it.

The IRIX 6.2 OpenGL library's shaded draws (colour modes, dither, the slope registers), its buffer, mask and clip state and its lines are on [shaded drawing](shaded-drawing.md), [GL context state](gl-context-state.md) and [true lines](true-lines.md).

Pixel result, where the code makes it clear: the rectangle commands set every pixel in the closed range [XSTARTI, XENDI] x
[YSTARTI, YENDI] to the colour (NetBSD's comment says the end coordinates are inclusive; the PROM clear writes XENDI = 1023 and
YENDI = 767 through the stored 767 - y form). A pattern draw with ENZPATTERN and XYCONTINUE writes one row per `ZPATTERN` GO
write: pattern bit 31 maps to the start x, bit 30 to x+1, and so on up to the span end; one-bits are painted with the
foreground colour; zero-bits leave the pixel unchanged (no ZOPAQUE) in the shipped kernel and PROM, and take `COLORBACK` with
ZOPAQUE (NetBSD only). After each `ZPATTERN` write y moves one row toward `YENDI` (see [Y origin](#y-origin)) and x returns to the start (the `XYCONTINUE` state). Established for the shipped use. The PROM and kernel glyph writers set `YENDI` to 0, so rows toward the edge stop there; what the engine does with a `ZPATTERN` write after the last row the range allows, including past stored row 0 or 767, is unknown, and no shipped caller was found that sends one (not checked for every caller). A board test of one extra `ZPATTERN` write past `YENDI` would settle it.

The PROM's copy routine (0xbfc2d9f8 in 4.0.5D, read in full; **established** for the arithmetic) loads `XSTARTI` from its fourth argument and `XENDI` as that plus the width, stores `YSTARTI` and `YENDI` as 767 minus the rows (start above end when the y delta is positive), then the command 0x30080329 at SET and `XYMOVE` at GO: the x delta masked to 12 bits in bits 27:16 and the y delta masked to 16 bits in 15:0, where the x delta is the fourth argument minus the second and the y delta the fifth minus the third. The IRIX source of the standalone text port, the library the PROM links (`lg1_tp.c` for the board, `htport.c` for the console), settles which pair is which. The block-move function there takes (old x, old y, new x, new y, width, height), draws the rectangle at the new position and builds both deltas as new minus old, with the same masks as the PROM routine: the second and third arguments are the source, the fourth and fifth the destination (**established** [source] for the arithmetic, which matches the 0xbfc2d9f8 stores above; the source tree is a later release than the PROM, so the match is by arithmetic and not by address). Its only caller is the console's one-line scroll, which passes the same x for old and new, so the PROM's x delta is always 0 and its sign is never exercised. The y delta is new minus old in the text port's up-counting y, which is source minus destination in stored coordinates, the X server's sign. The function's own x delta is destination minus source, the opposite of the X server's; no shipped caller reaches it. The X server and NetBSD fix both axes as source minus destination, and the model follows them.

The copy: source x and y are the destination's plus the `XYMOVE` halves (source minus destination, settled by the X server's copy routine, which also runs the engine from `YSTARTI` to a smaller `YENDI` when the source is above the destination); the copy direction is chosen by software so
overlapping copies work (the PROM and NetBSD arrange start and end y so that the engine runs the right way; the X server's window move sends start above end on either axis and orders its boxes as well, see [window moves](../../platforms/lg1/window-move.md)), so the model must walk each axis from start toward end, not in ascending order, and read source pixels as they stand.

### Glyph rows and wide-glyph pieces

**[source, established]** The standalone graphics library's text port (IRIX source, the same code the PROM links) draws a glyph by one `ZPATTERN` GO store per bitmap row, the 16-bit row halfword left-justified in the top half of the word, bit 31 the leftmost pixel. It sets `XENDI` before the command so the engine knows the x direction. A glyph up to 16 pixels wide is one command, 0x300005b9, with `XENDI` = x + width - 1. A wider glyph is drawn in 16-pixel pieces from left to right: each piece except the last uses 0x300005a1 with `XENDI` = the piece's last column (the piece's left x + 15, then 16 more for each further piece); the last piece uses 0x300005a9 (the `BLOCK` form) with `XENDI` = the glyph's right column. The kernel's `light_drawbitmap` uses the same two words (above). Each piece stores its own `XSTARTI`.

### Y origin

Stored y is the display row counted from the top of the screen (origin top-left, display row = stored y). Grade: **inferred**
(every software fact below is established; the hardware origin follows from them, and no manual or measurement states it). The REX1 data sheet, or a frame captured from a real Entry board showing which way its first glyph row lands, would confirm it; neither is held.

1. **The PROM's console y counts up.** The repaint loop (0xbfc30154, 4.0.5D) starts a pass at the window's base y plus rows times
   line pitch plus 2 and subtracts the pitch before each row, so the first (top) text row has the largest y. Established.
2. **Glyph rows go bottom first.** The draw-bitmap routine (0xbfc2d684) stores `YSTARTI` = 767 - (y - the glyph's y origin) and
   `YENDI` = 0, then the 0x300005b9 command and one `ZPATTERN` write per row. The font bitmaps list rows from the bottom of
   the glyph: decoded from font 0 (bitmap 0xbfc542c0), the 'A' record's first three rows are the two feet and its last row
   the apex, and the 'g' record (y origin -4) starts with the bottom of its descender, four rows below the baseline.
   So glyph row n sits at console y = baseline - 4 + n, one console row higher each time. Established.
3. **Consequence.** Console y up and stored y = 767 - console y give stored y smallest at the top of the screen. Rows in a glyph
   therefore go to lower stored y, which is why `YENDI` = 0 sits below every `YSTARTI`: the engine advances rows toward
   `YENDI`. (The older wording "y steps down" is wrong as a fixed direction.)
4. **NetBSD agrees (public driver, established).** `light.c` (d894b81) passes unflipped row numbers: glyph `YSTARTI` =
   row x font height, `YENDI` = that plus height minus one, bitmap rows top first, and its block copy picks `YSTARTI` and
   `YENDI` by copy direction. Its stored y rises from row to row (`YENDI` above `YSTARTI`), the opposite of the PROM's, so the step
   direction must follow the order of the two registers and cannot be fixed. A model that always steps to higher stored y draws
   the PROM glyphs upside down; one that always steps to lower stored y does the same to NetBSD's.
5. **The kernel takes the same path.** `light_sboxfi` and `light_pnt2i` store 767 minus the caller's y. The callers belong to
   the IRIX graphics manager, whose y counts up from the bottom; that convention was not traced further.

A model therefore needs: display row = stored y, rows of a glyph or pattern advance from `YSTARTI` toward `YENDI`, and rectangles
span the closed range between the two whichever order they are in (`light_sboxfi` stores `YSTARTI` <= `YENDI`).

### The pixel-memory probe commands

0x30200021, 0x30210021 and 0x30200023 are issued by the kernel (`lightInitInfo`, `light_init.o` 0x10f40), the PROM's board-info
routine (0xbfc0fa00 in 4.0.5D, the command stores at 0xbfc0fa9c, 0xbfc0fac8 and 0xbfc0fae8; 4.0.5G has it at 0xbfc12940 onward)
and the IP20 `ide` board-info routine (0xa85694f8 onward). The kernel runs it only when `CONFIGMODE` bits 7:4 read 0 (otherwise
it stores those bits plus one); the PROM and `ide` run it unconditionally. All three words were read in full.

| Bit | 0x30200021 | 0x30210021 | 0x30200023 | Meaning |
|---|---|---|---|---|
| 31:28 = 3 | yes | yes | yes | logic op source-replace (established) |
| 21 | yes | yes | yes | COLORAUX in the shipped header (also set in PutImage, GetImage and the tile fill); **inferred** host data through `RWAUX1` |
| 16 | no | yes | no | COLORCOMP in the shipped header; with `AUX1` = 0x100 (COLORCOMPGT) exactly one pixel pair of four is replaced, a colour compare (**inferred**) |
| 5 | yes | yes | yes | QUAD (inferred, as for rectangles) |
| 2:0 | 1 | 1 | 3 | opcode: DRAW (1), then LDPIXEL (3), a read of pixels to the host (established, [getimage-and-stipple.md](getimage-and-stipple.md#opcode-3-in-the-other-software)) |
| 3, 7, 8, 9, 10, 19, 23 | no | no | no | no BLOCK, XYCONTINUE, STOPONX/Y, ENZPATTERN, LOGICSRC or ZOPAQUE |

The sequence, identical in all three programs (established; the effects are inferred from the compare constants):

1. `RWMASK` = 0xff; command 0x30200021 stored at SET; `XSTARTI` 0, `YSTARTI` 0, `XENDI` 3, `YENDI` 0. In the kernel `AUX1` is 0 from `initRex`, which runs first. The PROM runs this routine before its own
   `initRex`-equivalent (call order 0xbfc102a8: board info 0xbfc0fa00, clock and colour map, then 0xbfc0fd00), so its first two writes see the
   chip's reset `AUX1`, `AUX2`, `XYWIN` and `CONFIGMODE` (reset values unknown): the model must accept the probe with the registers at reset, and `AUX1`'s reset value must not
   change the first write's result (a reset of 0 is the safe choice). The four probe pixels stay in the frame buffer until the console's full-screen fill (0xbfc2f9f4, inferred) covers them.
2. Write 0x01081020 to the `RWAUX1` GO alias (0x870): runs the command; the four bytes 01 08 10 20 go to the four pixels of stored
   row 0, x 0 to 3 (the top row in the origin above). One word, one quad, one pixel per byte; byte order assumed high byte = pixel 0.
3. Store 0x30210021; `AUX1` = 0x100; write 0x09090909 to the `RWAUX1` GO alias: runs it. Only one pixel pair takes the 09.
4. Store 0x30200023; read the `RWAUX1` GO alias: runs the read and returns the pixels. The PROM and `ide` read twice and compare the
   second value; the kernel compares fresh reads. 0x01080909 stores outcome 0 in byte 0x29 of the board info, 0x09091020 stores 1,
   anything else 0xff (all-replaced 0x09090909 and none-replaced 0x01081020 are both 0xff).

Purpose: inferred to tell which of two pixel-memory arrangements, or none, the board has, in the same info byte that the board
reports itself through `CONFIGMODE` bits 7:4 on boards that can. No object read afterwards uses the byte (the kernel copies it out
through the board-info call), and which arrangement each outcome means is unknown (a `gfxinfo` transcript from boards with each outcome, or the data sheet, would settle it). The PROM software names outcome 0x01080909 REX revision A and 0x09091020 revision B (see `CMD_PIXMEM_BIT16` in the [register list](registers.md)); what the revisions differ in is unknown (a REX1 data sheet or a photograph of a revision B board beside the revision A one would settle it). A model needs RWAUX1 as a data port for these
three words, one 4-pixel quad at stored row 0 and the pair-select behaviour of the second write; outcome 0 or 1 both satisfy every
shipped reader, so choosing one is inferred to state. The sgi-origami engine takes outcome 0: the pair write replaces only the last two pixels of the quad. Its limitation is that command bit 16 and `AUX1` bit 8 are not modelled as a compare. A REX1 data sheet naming the compare, or a board-info consumer that reads the stored byte (none is known), would settle which arrangement each outcome means.

### What each shipped routine does per call

| Routine | Register writes |
|---|---|
| `light_sboxfi(x0, y0, x1, y1)` | busy wait; `YENDI` = 767 - y0; `YSTARTI` = 767 - y1; `XSTARTI` = x0; `XENDI` = x1; command 0x30000329 at GO (for y0 <= y1 the stored YSTARTI <= YENDI) |
| `light_pnt2i(x, y)` | busy wait; `XSTARTI`, `YSTARTI` = 767 - y; command 0x30000001 at SET, then a read of the GO alias runs it |
| `light_color(c)` | busy wait; `COLORREDI` = c |
| `light_drawbitmap` | busy wait; XSTARTI, YSTARTI, XENDI = x + w - 1, YENDI = 0; GO command 0; command 0x300005b9 (or `a1/a9` pieces); one `ZPATTERN` GO write per row |

## The off-chip ports

Established. `WCLOCK`, `RWDAC` and `RWVC1` share `CONFIGSEL` as the register index. A write stores the byte in the port and in
its GO alias. A single-byte read is a GO read whose value is dropped, a wait, then a read of the SET alias (the PROM, NetBSD and the kernel's
cursor and VC1 code); a run of bytes is one dropped GO read and then one GO read per byte (the kernel's colour-map, display-mode and scan read-back).
Every sequence fits a one-deep pipeline: a GO read returns the byte the previous GO read fetched and starts the next fetch, and a SET read returns
the last fetched byte (**inferred**; [RWVC1](registers.md#register-rwvc1), [VC1 read cycle](../vc1/README.md#readback-and-the-retrace-handler)). A port that returned the new byte
from a GO read would lose the first byte of every run. The three chips' registers are in their own pages; here only the REX side is modelled:

| Port | SET / GO | Behind it | Index values seen |
|---|---|---|---|
| `WCLOCK` | 0x47e4 / 0x4fe4 | clock program (write) and board config byte (read) | write with 2; read with 4 |
| `RWDAC` | 0x47e8 / 0x4fe8 | colour map | 0, 1, 2, 3, 6 |
| `RWVC1` | 0x47f0 / 0x4ff0 | video controller | 0 to 6 |

The offsets are given here because this page is prose; the generated register list names the registers.

## Board initialisation and probe, in order

Established for the kernel (`lightInit`, `lightInitInfo`, `initRex`, `rexClear`, `initClock`, `initBt479` / `initLUT1`, `initVC1`)
and, by matching register-store patterns instead of a function-by-function reading, **inferred** for the PROM
(0xbfc0fa00 .. 0xbfc10320 in 4.0.5D):

1. **Reset the board** (optional): clear then set MC `cpuctrl0` bit 10 (graphics reset, active low, each held 5 microseconds).
   The kernel does this only when `lightInit`'s third argument is nonzero; the PROM pulses it on the console path (per the
   chips repository's `platforms/ip20/address-map.md`, which describes the MC side).
2. `initRex`: wait idle; `XYWIN` = 0x08000800; `CONFIGMODE` = 0x807fe000; `AUX2` = 0x20000000; `COMMAND` GO write 0; `AUX1` = 0.
3. `rexClear`: wait idle, write `AUX2` = 0x40000000, wait idle, then `COMMAND` = 0x00000329 (an empty logic-operation nibble, so the operation comes from `XSTATE`), `XSTATE` = 0x03ff0000, `XSTARTI` = 0, `YSTARTI` = 0, `XENDI` = 0x3ff, and `YENDI` = 0x2ff written at its
   GO alias to run it; then the same again with `AUX2` = 0x20000000. So both destination plane groups are cleared. `XSTATE` = 0x03ff0000 reads as operation 3 (replace) in bits 27:24, all eight planes in bits 23:16 and colour 0 in bits 7:0 (inferred; [register list](registers.md#register-xstate)).
4. `lightInitInfo`: read the board revision byte and monitor type, read the VC1 revision, run the pixel-memory probe described
   under `RWAUX1`, test the graphics-DMA interrupt with a short DMA to memory, then hand the result to the driver framework.
5. `initClock`: write the 17 clock bytes.
6. `initBt479` or `initLUT1` according to the revision, then `initVC1` (unless the VC1 revision read gave zero).

A model that needs only the PROM console can skip steps 1 and 5 and 6 in terms of side effects, but it must (a) answer the
probe with 0x033c0000 at XSTART, (b) present busy = 0, (c) return a sensible board revision, monitor type and VC1 revision, and
(d) accept the colour map and VC1 writes without error. The kernel additionally requires the VC1 revision to be nonzero or it
skips the VC1 initialisation.

## The 4.0.5G power-on test (code reading established [binary]; 4.0.5D has none)

PROM 4.0.5G (070-8116-005) runs a register test on the Entry board before the System Maintenance Menu; 4.0.5D does not (its image holds neither the 0x55555555 pattern nor the "REX power on test failed" text, and its Entry
boot in the model shows no graphics diagnostic failure). The dispatch is at `0xbfc036c0`: `0xbfc037ac` resets the graphics slot and probes for an Express (`0xbfc124b0`) then an Entry (`0xbfc131d0`); an Entry runs the routine at
`0xbfc05f88`, which returns -1 on any mismatch, and a negative result makes the caller report "Graphics diagnostic *FAILED*, Check or replace: Graphics board". The detailed messages ("REX power on test failed",
"VC1 power on test failed", "Bt479 power on test failed") are not printed during this call (see the call order below).

The REX part (`0xbfc05f88` to `0xbfc06264`) runs twice, with the pattern 0x55555555 and then 0xaaaaaaaa. For each register it stores the whole pattern at the write offset, stores 0 at the GO alias
(`+0x800`, the `COMMAND` GO alias, for every row but XSTATE) three times to flush the write, reads the read offset and compares with `(pattern & mask) << shift`:

| Name the PROM prints | Write | Read | Mask | Shift |
|---|---|---|---|---|
| RWVC1 | 0x47f0 | 0x47f0 | 0xff | 0 |
| CONFIGSEL | 0x47ec | 0x47ec | 0x7 | 0 |
| RWDAC | 0x47e8 | 0x47e8 | 0xff | 0 |
| WCLOCK | 0x47e4 | 0x47e4 | 0xff | 0 |
| XYWIN | 0x47fc | 0x47fc | 0x0fff0fff | 0 |
| RWAUX2 | 0x074 | 0x074 | 0xffffffff | 0 |
| **AUX1** | 0x004 | 0x004 | **0x3ff** | 0 |
| XSTATE (whole word, compared at `0xbfc05f04`) | 0x008 | 0x008 | 0xffffffff | 0 |
| XSTARTI | 0x00c | 0x014 (XSTART) | 0xfff | 15 |
| YSTARTI | 0x01c | 0x024 (YSTART) | 0xfff | 15 |
| XENDI | 0x084 | 0x018 (XENDF) | 0xfff | 11 |
| YENDI | 0x088 | 0x028 (YENDF) | 0xfff | 11 |
| COLORREDI | 0x038 | 0x03c | 0xff | 11 |
| ZPATTERN | 0x060 | 0x060 | 0xffffffff | 0 |

The XSTATE row (`0xbfc05f04`) flushes differently: it stores 0 three times at `+0x814`, the GO alias of `XSTART` (0x014), not of `XSTATE` (whose own alias is 0x808). A GO-alias store also runs the latched command, so the flush is the same (read in the 4.0.5G image, **established** [binary]).

**AUX1 keeps ten bits (established).** The power-on routine writes 0x55555555 and 0xaaaaaaaa to every row's register and expects 0x155 and 0x2aa back, so `AUX1` keeps only its low ten bits; the PROM shipped on working boards, which must pass this test. The VC1 read-back test (helper `0xbfc07400`, width table `0xbfc072b0`, 14 internal registers and entry 0 of window 1, each written
with 0x5555 and 0xaaaa) was read in full against the 4.0.5G image and the ide source and its widths are listed and graded on the
[VC1 page](../vc1/README.md#read-back-widths-the-prom-and-ide-power-on-tests): a model that keeps the VC1 registers as plain bytes fails
the 11, 12 and 3-bit rows.

**Call order and what skips what (read in full in 4.0.5G, established [binary]).** The power-on routine in `0xbfc03020` (called once from the main start-up routine at `0xbfc01630`, which the cold-reset path jumps to at `0xbfc005c0` with no branch around it; the exception vectors take another route) calls the dispatch at `0xbfc036c0` with no test of `diagmode` or `console` before it. `console` (starting with d) only picks whether "Running power-on diagnostics..." is printed before or after the graphics step. `diagmode` (starting with M or v) sets the log level word at `0xa8740c3c` to 3, but only after the dispatch returns (`0xbfc030c4`, `0xbfc030d0`): the same word is cleared in the delay slot of the call to the dispatch (`0xbfc030a4`), and the logging routine (`0xbfc03440`) returns without printing a message whose level is above the word (`0xbfc034f0`). So the "power on test failed" messages (level 3) and the "Error reading from" messages (level 2) are not printed during the dispatch under any `diagmode` (**inferred**: no other store to the word was found by address, a store through a pointer was not excluded). The caller still learns of a failure from the dispatch result below. So on a normal power-on the Entry tests run whenever the probe finds an Entry board; with no board the dispatch returns 1 before any test (the caller tests only bit 1 of the result, at `0xbfc030dc`, and reports the failure only when it is set, so 1 reports nothing; **established** [binary]), and an Express board takes a different routine (`0xbfc07130`, with its own "GR2: Dac test" text; not read). For an Entry board the routine at `0xbfc05f88` runs three parts in a row and leaves at the first failure:

1. The REX part, twice (0x55555555, 0xaaaaaaaa). At `0xbfc06264` a nonzero error count logs "REX power on test failed." (level 3) and returns -1: the VC1 and DAC parts do not run.
2. The VC1 part (the loop of `0xbfc06290` to `0xbfc063c4`, patterns 0x5555 then 0xaaaa). At `0xbfc063c8` a nonzero count logs "VC1 power on test failed." and returns -1: the DAC part does not run.
3. The DAC part (`0xbfc063ec` to `0xbfc06408`): the routine at `0xbfc07660` for pattern 0x55 and then 0xaa, always with map 0. A nonzero total logs "Bt479 power on test failed." and returns -1; zero returns 0. What it writes and reads is on the [colour map page](../bt479/README.md#power-on-read-back-test-prom-405g-0xbfc07660); the model must give back the byte it was given on all 768 palette reads, and the test cannot tell addresses apart.

The dispatch turns -1 into the result 2 (the "Graphics diagnostic *FAILED*" text above). When the routine returns 0 or more, the dispatch also calls `0xbfc2cc40`, the graphics-console set-up, and returns 2 if that returns 0 (the instruction after its test, in the branch delay slot, clears the dispatch result when the test passes, so a zero return falls through to the result 2). That set-up runs its work once (a guard word at `0xa8740d74`): it calls the probe walker at `0xbfc2cad0`, which steps through the PROM's table of graphics probes at `0xbfc46390` (12 bytes an entry, the probe function at offset 8), keeps the first board a probe returns, and returns -1 when none does, and on success it calls the text-port start-up at `0xbfc2c718`; so the result 2 here means no probe found a board, not that a register test failed (**established** [binary] for the control flow; the probe functions behind the table and the text-port start-up were not read). The DAC part takes the board revision from the probe's record, so one routine serves the Bt479 (revision below 2) and the LUT1 (revision 2 and up) boards.

## What IRIX does after init

Established from `lightPositionCursor`, `lightSetDisplayMode`, `lightSetDestinationPlanes`, `lightPcxSwap`, `lightRetrace*`,
`Lg1PixelDma`. Cursor and display-mode writes go through `RWVC1` as described in [VC1](../vc1/README.md). A window context
switch (`lightPcxSwap`) saves 40 words of drawing and screen-mask registers of the outgoing window into its context and loads the
incoming window's, writing the drawing registers at their SET offsets and `CONFIGMODE` last. Pixel DMA (`Lg1PixelDma`) programs the
MC's virtual DMA engine to move user pixels to the board, with `CONFIGMODE` = 0x807fe000 held for the transfer and restored
afterwards; the board side of that DMA (which register the MC writes into) is not read, see the open questions.

## Comparison with the NetBSD driver (public driver, established)

NetBSD's `light.c` agrees with every register offset and command value above that it uses, and adds three things: it probes by
reading `XYWIN` (0x08000800), it names the board revision register `WCLOCKREV` and the selector `CFGSEL`, and it uses ZOPAQUE
glyphs. It never programs the colour map. All differences with this page are noted in the register list; none contradicts it.

## Reset state and revisions

- **Reset values.** Unknown: no shipped software reads a register before writing it (the register list's reset column is "unknown" for that reason). The standalone init is what software relies on: it writes `XYWIN`, `CONFIGMODE`, `AUX2`, a no-op `COMMAND` and `AUX1`, and rejects the board unless `XYWIN` reads back 0x08000800 ([Board initialisation](#board-initialisation-and-probe-in-order)). Would be settled by a REX1 data sheet, which is not held (searched the Library by part name), or by reading the registers straight after power-on, which the project does not plan.
- **Revision.** The board revision is read from `WCLOCK` bits 2:0 ([Identity](#identity-and-what-software-can-learn)); below 2 the colour map is a Bt479, 2 and up a LUT1. The pixel-memory probe does not depend on it ([probe commands](#the-pixel-memory-probe-commands)). The REX1's own silicon revision is not readable by any shipped code; the photographed part number is not legible ([open question](../../questions/README.md#rex1-chip-part-number-and-colour-map-part-on-a-revision-below-2-board)).

## Interrupts

One FIFO interrupt on GIO line 0 (INT2 local 0 bit 0) and, as an input to the CPU from the video side, the retrace on GIO line 2 (local 1 bit 7). The handlers, what the FIFO handler waits for and what a model may omit are in [busy handling](#busy-handling) and the board page's [kernel interrupts](../../platforms/lg1/README.md#kernel-interrupts). **Established** for the handlers; what raises the FIFO interrupt (a threshold on the command FIFO) is **inferred**. `CONFIGMODE` bits 17:13 and 22:18 are two five-bit FIFO levels: the standalone init's own comment says its store of 31 in both disables the interrupts (IRIX source, **established** as the comment; that the bits are these fields is **inferred**). Which field raises the interrupt and which count it crosses is **unknown** and the REX1 data sheet would settle it ([question](../../questions/README.md#configmode-bit-31-and-which-fifo-level-raises-the-interrupt)). The kernel's DMA self-test uses a memory-controller interrupt, not a REX1 one.

## DMA and descriptor formats

REX1 has no descriptor format. Pixel DMA is the memory controller's virtual-DMA engine moving user pixels to the board's host-data port, with `CONFIGMODE` held at 0x807fe000 for the transfer ([What IRIX does after init](#what-irix-does-after-init)); the MC's self-test DMA is in the board page's [probe and initialisation](../../platforms/lg1/README.md#kernel-probe-and-initialisation). **Established** for what the kernel programs. The memory controller writes into `RWAUX1` GO (0x870): the descriptor's board word is the physical address of that register (0x1f3f0870 for the first head, 0x1f3f8870 for the second), and the X server supplies the 0x870 ([pixel DMA on the board page](../../platforms/lg1/README.md#independent-check-of-this-section)). The DMA engine's own register behaviour is the memory controller's.

## Errors, timing and ordering

- **Busy.** `CONFIGMODE` bit 0 is the engine's busy flag, polled before each group of stores; bits 28:24 are inferred to count queued commands ([busy handling](#busy-handling)). A write to a GO address runs the command in `COMMAND` and a read of a GO address runs it too ([address model](#address-model)).
- **Odd inputs.** An unnamed command value, an empty row and a patterned row without `LENGTH32` are in [span and pattern rules](span-and-pattern-rules.md#4-a-command-value-the-header-does-not-name); no bus error or interrupt is known for any of them. **Unknown:** the chip's response; would be settled by a REX1 data sheet or a board test.
- **Ordering.** `CONFIGMODE` is written last when a window context is restored, and the context-toggle register is stored between two saves of ten registers, inferred to select a second copy ([register list](registers.md)).

## Wiring on the Entry board

The REX1 is the LSI Logic gate array on the GIO32 half of the board; the frame buffer is eight memory parts beside it, and the colour map, VC1 and clock sit behind its three ports ([chips on the board](../../platforms/lg1/README.md#chips-on-the-board), [slot and addresses](../../platforms/lg1/README.md#where-it-sits-gio-and-addresses), [off-chip ports](#the-off-chip-ports)). The MC graphics-reset bit that pulses the board is in [the initialisation steps](#board-initialisation-and-probe-in-order). **Unknown:** the pin-level wiring (byte lanes to the frame buffer, interrupt pins); would be settled by the board schematic.

## Errata and driver workarounds

Driver workarounds seen in IRIX: the X server loads `XENDI` four higher and shifts `XYWIN` for a leftward copy that starts below x 4 ([LG1 window moves](../../platforms/lg1/window-move.md)); the PROM and kernel wait for `CONFIGMODE` bit 0 before every group of stores; no workaround is known for `INITFRAC`: no shipped software or published source depends on what it does, and the board test that would settle it is on [span and pattern rules](span-and-pattern-rules.md#2-initfrac-command-bit-18-0x40000). Whether the copy workaround hides a chip fault is **inferred** only. No chip errata are held. Unknown: REX1 errata; would be settled by the data sheet or an LSI Logic note.

## Open

How patterned rows, `INITFRAC`, rows whose end is before their start and unnamed command values behave is on [span and pattern rules](span-and-pattern-rules.md).
Filed in [questions/README.md](../../questions/README.md): which compare sense the pixel-memory probe's two outcomes are (command bit 16 and `AUX1` bit 8 are the header's COLORCOMP and COLORCOMPGT; no shipped object reads the recorded outcome, so the meaning is **unknown** and a `gfxinfo` transcript from a real board or the chip data sheet would settle it); what `CONFIGMODE` bit 31 is (read as the video clock selection, above and in the register list) and which FIFO level raises the interrupt; the digits of the REX chip's part number; the
format of `RWAUX1`'s memory-probe outcome.

## Independent check

Independent review of the register map and drawing model against `lg1.a` (`light.o`, `light_init.o`, `light_tp.o`), the 4.0.5D PROM
and the IP20 `ide` image, re-disassembled from the shipped objects. Verdicts per claim:

- **Probe (CONFIRMED).** `lightProbe` and the PROM probe (0xbfc0f9a8) store 0x12345678 at +0xc, 0 at +0x0, read +0x800, read +0x14 and
  compare with 0x033c0000. 0x678 << 15 = 0x033c0000. The ide test confirms the derivation directly: it writes +0xc and reads +0x14
  expecting (value & 0xfff) << 15. Correction: the PROM probe calls a one-instruction return between the GO read and the compare, so it
  has no real delay, as already written. Whether XSTARTI at +0xc itself reads back is **unknown**: neither the probe nor the ide test reads it; a read on a real board would settle it.
- **SET/GO and busy (CONFIRMED).** `light_pnt2i` and the PROM fill (0xbfc2d5c0, 4.0.5D) and point (0xbfc2d620) routines store the command at SET and then *read* the GO alias;
  the kernel's `light_sboxfi` and the glyph paths write GO, and the PROM copy (0xbfc2d9f8) runs by its store of `XYMOVE` at the GO alias 0x834. Busy is `CONFIGMODE` (0x47f8) bit 0 in every routine. The kernel's `lightProbe` wait is 300000 iterations of a
  1 microsecond delay and comes before the probe stores.
- **Commands (CONFIRMED).** 0x30000329, 0x30080329 (PROM copy at 0xbfc2d9f8: command at SET, XYMOVE written at 0x834), 0x30000001,
  0x300005b9 and the 0x300005a1/0x300005a9 piece loop are as listed. **WRONG** in the first version: the `light_sboxfi` row had the y stores swapped.
  The code stores `YSTARTI` = 767 - y1 and `YENDI` = 767 - y0 (arguments x0, y0, x1, y1), the PROM fill does the same, so YSTARTI <= YENDI for y0 <= y1.
  The kernel's `light_pnt2i` also reads the GO alias after storing the command at SET.
- **CONFIGSEL port sharing (CONFIRMED).** WCLOCK, RWDAC and RWVC1 use it. The board revision, monitor type and bit 6 are read with CONFIGSEL 4 (GO read, 1 microsecond,
  SET read); bit 6 clear stores 1 in the info word at +0x2c (the model returns bit 6 set; see the [board configuration byte](../../platforms/lg1/board-config-byte.md)). The VC1 revision read is CONFIGSEL 3 after the address counter was set to 5. `initClock` writes the selector through its
  GO alias (0x4fec). Not a fault: `lightInit` runs `rexClear` twice, the second after `lightInitInfo`, whose pixel-memory probe leaves pixels behind.
- **Offsets named only by the ide test (UPGRADED to established).** The ide test at 0xa853d968 calls a helper (0xa853d670) with the write offset, the read-back offset, the
  name, a mask and a shift, and all 41 offsets are now read directly. Every inferred offset was right. Findings that change the model: XSTARTF (0x10), XENDF
  (0x18), YSTARTF (0x20), YENDF (0x28) are not fractions; the test reads XSTART/YSTART back after writing XSTARTI/XSTARTF and reads XENDF/YENDF back after
  writing XENDI/YENDI (shift 11, mask 0xfff), and COLORREDI/GREENI/BLUEI (0x38/0x40/0x48) read back through COLORRED/GREEN/BLUE (0x3c/0x44/0x4c)
  as (value & 0xff) << 11. The slope registers (0x50 to 0x58) read back sign-adjusted (bit 19 copied to bit 20). The six SMASK2 to SMASK4 words are named
  by the ide test's own offsets (0x4790 to 0x47a4), and are now all in the register list. After each write the test stores 0 at 0x800 three times (a no-op command at GO),
  so a model that derives read-back values at GO time passes; one that derives them on every write passes too.
- **Start-up (CONFIRMED)** for the kernel stores in `initRex`, `rexClear`, `initClock`, `lightInitInfo`; the PROM `initRex`-equivalent matches store for store.
- **Not settled.** `CONFIGMODE` bit 31 inversion and bits 22:13, command bits 21 and 16, the `RWAUX1` outcome meanings.

## What the IRIX 6.5 IP20 kernel does with each REX1 register

Read from `light.o`, `light_init.o` and `light_tp.o` in the IRIX 6.5 base media IP20 kernel archive `lg1.a` (sha256 in [irix-files.md](../../references/irix-files.md), the 4b5728a5 entry), by disassembling the routines named. Addresses are offsets into each member's text. The context switch `lightPcxSwap` (`light.o` 0xd64 to 0x1210) loads the register base from word 0x78 of the board record, waits for `CONFIGMODE` (0x47f8) bit 0 to clear and then saves or loads 33 registers one word at a time (CONFIGMODE with its top bit flipped); ten of them are saved twice. This is the kernel's expectation of the chip, not a hardware measurement. Register names are those of [registers.md](registers.md).

| Offset | Register | Reading |
|---|---|---|
| 0x0 | COMMAND | Established. The command word. A store at the plain address loads it without starting a draw, and the kernel starts its draws through the go aliases 0x800 and 0x888. `lightPcxSwap` (`light.o`) saves it at 0xed4 into context slot 124 and restores it at 0x10bc. `rexClear` (`light_init.o` 0xb0) stores 0x329 (draw, block, set-up) at 0x100 and 0x15c for its two passes, `light_pnt2i` stores 0x30000001 at 0x1b4 and `light_drawbitmap` stores the glyph commands 0x300005b9, 0x300005a1 and 0x300005a9 at 0x244, 0x3b8 and 0x3e8 (`light_tp.o`). |
| 0x4 | AUX1 | Established. The auxiliary mode word. `lightPcxSwap` (`light.o`) saves it at 0xe7c into context slot 80 and restores it at 0x1064; `initRex` (`light_init.o` 0x7ec) zeroes it at 0x830 and `lightAux1Register` (`light.o` 0x1a84) loads it at 0x1aa4 and stores a modified copy at 0x1b10. |
| 0x8 | XSTATE | Established. The state word that `rexClear` loads with 0x03ff0000 at 0x104 and 0x160, the same value before each of its two clear passes. `lightPcxSwap` neither saves nor restores it. |
| 0xc | XSTARTI | Established. The integer x start. `rexClear` zeroes it at 0x108 and 0x164, `light_sboxfi` stores the left edge at 0x170, `light_pnt2i` stores the point's x at 0x1ac and `light_drawbitmap` stores the glyph's left edge at 0x220; the plain register is not part of a saved context. |
| 0x14 | XSTART | Established. The x start, held in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdb4 into context slot 0 before and at 0xe2c into slot 40 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0xfb0 and 0x1024). |
| 0x18 | XENDF | Established. The x end as the engine holds it (integer in bits 22:11, as the register list says); the header's name says fraction, but the ide test shows a write to `XENDI` reading back here shifted left 11, so it is not a separate fraction field. `lightPcxSwap` (`light.o`) saves it at 0xe6c into context slot 72 and restores it at 0xf7c The kernel's own draws program the integer end 0x84, so only the context switch touches this one. |
| 0x1c | YSTARTI | Established. The integer y start. `rexClear` zeroes it at 0x10c and 0x168, `light_sboxfi` stores `767 - y1` (its `y1` argument, the larger y) at 0x16c, `light_pnt2i` stores `767 - y` at 0x1b0 and `light_drawbitmap` stores the glyph's edge at 0x224. The software's y counts up from the bottom of a 768-row screen; the stored value is the display row from the top ([Y origin](#y-origin)). |
| 0x24 | YSTART | Established. The y start, held in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdbc into context slot 4 before and at 0xe34 into slot 44 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0xfb8 and 0x102c). |
| 0x28 | YENDF | Established. The y end as the engine holds it (integer in bits 22:11; not a separate fraction, see XENDF). `lightPcxSwap` (`light.o`) saves it at 0xe74 into context slot 76 and restores it at 0xf84. The text port programs the integer end 0x88 instead, so only the context switch touches this one. |
| 0x2c | XSAVE | Established. The x save word, held in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdf4 into context slot 32 before and at 0xe9c into slot 96 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x1084 and 0xff0). |
| 0x30 | MINORSLOPE | Established. The minor slope of a line. `lightPcxSwap` (`light.o`) saves it at 0xea4 into context slot 100 and restores it at 0x108c It is read at 0xea4, right after XSAVE's second copy (0x2c) and ahead of 0x34. |
| 0x34 | XYMOVE | Established. The copy-displacement word. `lightPcxSwap` (`light.o`) saves it at 0xeac into context slot 104 and restores it at 0x1094. It is read at 0xeac, right after MINORSLOPE (0x30) and ahead of COLORBACK (0x5c). |
| 0x38 | COLORREDI | Established. The integer red colour. `light_color` (`light_tp.o`) stores the text-port colour to it at 0x134 after waiting for `CONFIGMODE` bit 0 to clear. |
| 0x3c | COLORRED | Established. The red colour, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdc4 into context slot 8 before and at 0xe3c into slot 48 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x1034 and 0xfc0). |
| 0x44 | COLORGREEN | Established. The green colour, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdcc into context slot 12 before and at 0xe44 into slot 52 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x103c and 0xfc8). |
| 0x4c | COLORBLUE | Established. The blue colour, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdd4 into context slot 16 before and at 0xe4c into slot 56 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x1044 and 0xfd0). |
| 0x50 | SLOPERED | Established. The red slope. `lightPcxSwap` (`light.o`) saves it at 0xe54 into context slot 60 and restores it at 0x104c. It opens the run of three slope words, read at 0xe54 right after the second COLORBLUE copy (0x4c). |
| 0x54 | SLOPEGREEN | Established. The green slope. `lightPcxSwap` (`light.o`) saves it at 0xe5c into context slot 64 and restores it at 0x1054. It is the middle of the three slope words, read at 0xe5c. |
| 0x58 | SLOPEBLUE | Established. The blue slope. `lightPcxSwap` (`light.o`) saves it at 0xe64 into context slot 68 and restores it at 0x105c. It closes the run of three slope words, read at 0xe64 and followed by XENDF (0x18). |
| 0x5c | COLORBACK | Established. The background colour. `lightPcxSwap` (`light.o`) saves it at 0xeb4 into context slot 108 and restores it at 0x109c. It is read at 0xeb4, straight after XYMOVE (0x34) and before AWEIGHT (0x6c). |
| 0x60 | ZPATTERN | Established. The z or glyph pattern word, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdec into context slot 28 before and at 0xe94 into slot 92 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x107c and 0xfe8). |
| 0x64 | LSPATTERN | Established. The line-stipple pattern, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xddc into context slot 20 before and at 0xe84 into slot 84 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x106c and 0xfd8). |
| 0x68 | LSMODE | Established. The line-stipple mode, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xde4 into context slot 24 before and at 0xe8c into slot 88 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x1074 and 0xfe0). |
| 0x6c | AWEIGHT | Established. The anti-alias weight. `lightPcxSwap` (`light.o`) saves it at 0xebc into context slot 112 and restores it at 0x10a4. It is read at 0xebc, between COLORBACK (0x5c) and the second copy of RWAUX1 (0x70). |
| 0x70 | RWAUX1 | Established. The first read-write auxiliary word, in two banks. `lightPcxSwap` (`light.o`) saves it twice, at 0xdfc into context slot 36 before and at 0xec4 into slot 116 after the `TOGGLECTXT` (0x47f4) store at 0xe04, and restores both copies (at 0x10ac and 0xff8). |
| 0x78 | RWMASK | Established. The write mask. `lightPcxSwap` (`light.o`) saves it at 0xecc into context slot 120 and restores it at 0x10b4; `lightInitInfo` (`light_init.o` 0x834) stores 0xff at 0x974 for its board probe. |
| 0x7c | SMASK1X | Established. The x extent of screen mask 1. `lightPcxSwap` (`light.o`) saves it at 0xedc into context slot 128 and restores it at 0x10c4; `lightComputeSmask1` (`light.o` 0x68c) stores the context's copy at 0x884. |
| 0x80 | SMASK1Y | Established. The y extent of screen mask 1. `lightPcxSwap` (`light.o`) saves it at 0xee4 into context slot 132 and restores it at 0x10cc; `lightComputeSmask1` builds the context's copy at 0x888. |
| 0x84 | XENDI | Established. The integer x end. `rexClear` stores 1023 at 0x110 and 0x16c, `lightInitInfo` stores 3 at 0x988, `light_sboxfi` stores the right edge at 0x174 and `light_drawbitmap` stores the glyph's edge at 0x22c, 0x24c, 0x3c4 and 0x3ec. |
| 0x88 | YENDI | Established. The integer y end; the draws that use it start through the command go alias 0x800 or through 0x888. `light_sboxfi` stores `767 - y0` at 0x168, `light_drawbitmap` stores the glyph's end at 0x230 and `lightInitInfo` zeroes it at 0x98c. |
| 0x7fc | (read at 0x7fc) | Established. `vc1LoadSRAM` (`light_init.o` 0x440) loads the word at offset 0x7fc after every byte it writes to the VC1 data port (0x490), discarding the result; the load is the only access to that offset in the kernel and its purpose, flushing or delaying the write, is inferred. |
| 0x800 | COMMAND go | Established. The go alias of the command word: a store both loads the command and starts the primitive. `initRex` stores zero at 0x828, `lightPcxSwap` stores zero at 0xf88 after restoring the first bank, `light_sboxfi` stores 0x30000329 at 0x17c to start its fill and `light_drawbitmap` stores its glyph command at 0x238. |
| 0x860 | ZPATTERN go | Established. The go alias of `ZPATTERN`: `light_drawbitmap` (`light_tp.o`) stores each row of the glyph bitmap there, 34 stores at 0x278 to 0x3b0, and each store draws one pattern row. |
| 0x870 | RWAUX1 go | Established. The go alias of `RWAUX1`: `lightInitInfo` stores two probe words to it at 0x990 and 0x99c, loads it back at 0x9a4 and 0x9a8 and compares the second read with 0x01080909 (0x9ac to 0x9b4); the comparison is the pixel-memory probe (see [the probe commands](#the-pixel-memory-probe-commands)), inferred from where its result goes. |
| 0x888 | YENDI go | Established. The go alias of `YENDI`: `rexClear` stores 767 (the last of 768 rows) at 0x114 and 0x170, which starts each of its two 1024-by-768 clear passes. |
| 0x4790 | SMASK2X | Established. The 2 x extent word of screen masks 2 to 4, one of six that sit apart from the main register block. `lightPcxSwap` (`light.o`) saves it at 0xf0c into context slot 136 and restores it at 0x10f4, after a wait on `CONFIGMODE` bit 0 (0x10d0 and its twins). |
| 0x4794 | SMASK2Y | Established. The 2 y extent word of screen masks 2 to 4, one of six that sit apart from the main register block. `lightPcxSwap` (`light.o`) saves it at 0xf14 into context slot 140 and restores it at 0x10fc, after a wait on `CONFIGMODE` bit 0 (0x10d0 and its twins). |
| 0x4798 | SMASK3X | Established. The 3 x extent word of screen masks 2 to 4, one of six that sit apart from the main register block. `lightPcxSwap` (`light.o`) saves it at 0xf1c into context slot 144 and restores it at 0x1104, after a wait on `CONFIGMODE` bit 0 (0x10d0 and its twins). |
| 0x479c | SMASK3Y | Established. The 3 y extent word of screen masks 2 to 4, one of six that sit apart from the main register block. `lightPcxSwap` (`light.o`) saves it at 0xf24 into context slot 148 and restores it at 0x110c, after a wait on `CONFIGMODE` bit 0 (0x10d0 and its twins). |
| 0x47a0 | SMASK4X | Established. The 4 x extent word of screen masks 2 to 4, one of six that sit apart from the main register block. `lightPcxSwap` (`light.o`) saves it at 0xf2c into context slot 152 and restores it at 0x1114, after a wait on `CONFIGMODE` bit 0 (0x10d0 and its twins). |
| 0x47a4 | SMASK4Y | Established. The 4 y extent word of screen masks 2 to 4, one of six that sit apart from the main register block. `lightPcxSwap` (`light.o`) saves it at 0xf34 into context slot 156 and restores it at 0x111c, after a wait on `CONFIGMODE` bit 0 (0x10d0 and its twins). |
| 0x47a8 | AUX2 | Established. The second auxiliary word. `lightPcxSwap` (`light.o`) saves it at 0xf54 into context slot 164 and restores it at 0x116c; `initRex` stores 0x20000000 at 0x824, `rexClear` stores 0x40000000 at 0xdc before its first pass and 0x20000000 at 0x138 before its second, and `lightSetDestinationPlanes` and `lightValidateClip` also store to it (0x12c4 and 0xb28). |
| 0x47e4 | WCLOCK | Established. The clock-chip serial port. `initClock` (`light_init.o` 0x77c) stores select value 2 through the go alias of `CONFIGSEL` at 0x78c, then sends 17 table bytes to this register and to its go alias (0x7ac and 0x7b4); the table, at offset 0x600 or 0x618 of the module's data, is chosen by whether its second argument is below 2. |
| 0x47e8 | RWDAC | Established. The DAC data port. `initBt479` (`light_init.o`), `lg1_mapcolor` and `lg2_mapcolor` write palette and control bytes to it (35, 7 and 7 store sites); the register each byte reaches is picked by a `CONFIGSEL` store, whose values are named in the REX1 register page (0 DAC address, 1 palette, 2 pixel mask, 3 read address, 6 system control). |
| 0x47ec | CONFIGSEL | Established. The select register for the DAC and VC1 ports. `initBt479` writes 0x6 at 0x24c, `initLUT1` writes 0x6 and 0x1 (0x1b0 and 0x1c8), `lightPositionCursor` writes 0x4 and 0x5 (low and high address), `lightSetDisplayMode` writes 0x5, 0x4 and 0x1, and the read-back routines `lightReadDisplay` and `light_read_*` repeat those selectors before they read. |
| 0x47f0 | RWVC1 | Established. The VC1 data port: `vc1LoadSRAM` (0x440), `initVC1` (0x4ac) and `initLg1Cursor` write bytes of the video controller's SRAM and cursor setup to it (`vc1LoadSRAM` the address bytes at 0x460 and 0x46c, then the data bytes), and `lightPositionCursor` and `lightRetraceHandler` store the cursor position and mode words through it. |
| 0x47f4 | TOGGLECTXT | Established. The context toggle. `lightPcxSwap` stores zero to it at 0xe04, between the first and second save of ten registers, and at 0xffc, between the two restores, polling `CONFIGMODE` bit 0 each time. Inferred: the register selects a second copy of those ten registers, since each is saved to two slots on either side of the store. |
| 0x47f8 | CONFIGMODE | Established. The configuration and status word. Bit 0 is polled until clear before a group of REX1 stores in `lightPcxSwap`, `rexClear`, `light_sboxfi`, `light_pnt2i`, `light_color`, `light_drawbitmap` and `initRex`. `initRex` stores 0x807fe000 at 0x820 and `Lg1PixelDma` stores the same word at 0xae0; `lightPcxSwap` saves it with bit 31 flipped into slot 168 at 0xf3c to 0xf48 and restores it at 0x1194. |
| 0x47fc | XYWIN | Established. The window origin word. `initRex` stores 0x08000800 at 0x81c, `lightValidateClip` stores the window's own origin at 0xb00, and `lightPcxSwap` saves it at 0xf4c into slot 160 and restores it at 0x1144. |
| 0x4fe4 | WCLOCK go | Established. The go alias of `WCLOCK`: `initClock` writes each of its 17 clock bytes here straight after the plain-address store (0x7b4 and 0x7e0). The loop reaches it twice, once for each of its two tables, at the first store of each pair (0x7b4 and 0x7e0). |
| 0x4fe8 | RWDAC go | Established. The go alias of the DAC port: `initBt479`, `initLUT1`, `lg1_mapcolor`, `lg2_mapcolor` and the `light_read_*` routines write or read each palette and control byte through it after the plain-address store: `lg1_mapcolor` stores 0x82 at 0x44 and 0xf at 0x50 through it. |
| 0x4fec | CONFIGSEL go | Established. The go alias of `CONFIGSEL`: `vc1LoadSRAM` writes 5, 4 and 2 here (the high and low address selectors, then 2) at 0x458, 0x468 and 0x478, `initVC1` writes 6, 5 and 4 and `initLg1Cursor` 5 and 4, and `initClock` writes 2 at 0x78c. |
| 0x4ff0 | RWVC1 go | Established. The go alias of `RWVC1`: each byte `vc1LoadSRAM`, `initVC1` and `initLg1Cursor` send to the VC1 data port goes to the plain address and then here (0x464 and 0x470 in `vc1LoadSRAM`), and `lightSetDisplayMode` writes its four words through it at 0x1240 to 0x1254. |

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [registers.md](registers.md) |
| reset values | Unknown: the reset value of each LG1 register, since the standalone init writes `XYWIN`, `CONFIGMODE`, `AUX2`, `COMMAND` and `AUX1` before any shipped software reads one; would be settled by a REX1 data sheet or a register read straight after power-on |
| bring-up sequence | [Board initialisation and probe, in order](#board-initialisation-and-probe-in-order) |
| interrupts | [Interrupts](#interrupts) |
| DMA and descriptor formats | [DMA and descriptor formats](#dma-and-descriptor-formats) |
| byte order | [Address model](#address-model) |
| error behaviour | [Errors, timing and ordering](#errors-timing-and-ordering) |
| timing and ordering | [Busy handling](#busy-handling) |
| revision differences | [Reset state and revisions](#reset-state-and-revisions) |
| software expectations (IRIX, PROM, Linux) | [What IRIX does after init](#what-irix-does-after-init) |
| pixel formats and arithmetic | [Shaded drawing: colour to pixel](shaded-drawing.md#2-colour-to-pixel-truncation-or-dither) |
| algorithms | [True lines: how the steps accumulate](true-lines.md#how-the-steps-accumulate) |
| errata and driver workarounds | [Errata and driver workarounds](#errata-and-driver-workarounds) |
| board wiring | [Wiring on the Entry board](#wiring-on-the-entry-board) |

Checklist: complete

## Cold read

Last read at a74db074cfee on 2026-12-21: 13 gaps fixed, 6 hardware-only, 22 model approximations listed below.

- Reset values: the model resets `XSTATE` to 0x00ff0000, `AUX2` to 0x20000000 and `XYWIN` to 0x08000800 and every other register to 0; the page leaves all reset values unknown.
- `XSTARTI` (offset 0xc) reads back its 12-bit value; the page says whether it reads back at all is unknown.
- `CONFIGMODE`: the model counts queued commands in bits 12:8 (31 deep, one entry drains each 200 ns) and always reads bits 28:24 as 0; the page leaves the depth and drain rate unknown.
- The model raises the GIO line 0 interrupt while the FIFO is full; the page says which level raises it is unknown and that a model may never assert it.
- The write mask is `RWMASK` | `XSTATE` 23:16 for every draw, host data included; the page grades this inferred and the hardware rule unknown (the 4.0.5G PROM case above is the one shipped conflict).
- The pixel-memory probe returns outcome 0 and does not model the colour compare; the page grades the choice inferred.
- The retrace pulse runs at 1/60 s while video is on, and `WCLOCK` reads with bit 6 set; the page has no source for the first and infers the second.
- The QEMU manual says the PROM clears the board with the empty-nibble command 0x329 and `XSTATE` at reset; the 4.0.5D and 4.0.5G fill routines store 0x30000329 (the kernel's `rexClear` and the X server use 0x329).
- Opcode-3 pixel reads without bit 21 (0x23, 0xa3, 0x63, 0xe3, 0xeb) are refused as unimplemented; the model runs a pixel read only through the host-data path, and no test covers them. The page says the GL and ide readers leave bit 21 clear.
- A dashed sloped line with the stipple-advance bit (word 0x3801), and opaque dashes carrying `LSOPAQUE`, are refused; the model's line mask matches only the plain line words.
- `DITHER` (AUX1 bit 15) applies to RGB draws only; the page says it applies to colour-index draws too, with the effect there unknown.
- The model's dither phase is window-relative; the page leaves the phase unknown.
- `MINORSLOPE` stores and reads back all 32 bits; the ide test expects the 17-bit two's-complement result. The line step applies the 17-bit rule.
- A write to `XSTARTI` or `YSTARTI` replaces the whole 27-bit start word and clears the fraction; the page is silent.
- `AUX2` plane groups 0 and 2 (none and overlay) are dropped; only groups 1 and 3 are kept.
- A `ZPATTERN` or `LSPATTERN` GO write after y has reached `YENDI` redraws `YENDI`; the page says the behaviour is unknown.
- GetImage ignores the `AUX2` plane group and the `AUX1` source-buffer bits (0x30); the page says the read goes over the selected group and buffer.
- Host-data commands (PutImage, tile fill, GetImage) are not steered by `AUX1` `DOUBLEBUF` or `DBLDST`, and their mask is not narrowed to four bits; the tile-fill and GL-context pages infer nibble steering.
- Clip ID nibble 0 is treated as 0xf (untested), and nibbles other than 0xf on screen masks 2 to 4 are not applied; the model logs the second case once.
- Any access that is not 32 bits wide gets a bus error; the page says only that every shipped access is 32 bits.
- A pixel-memory command runs from any GO alias and takes its write data from the stored `RWAUX1`.
- The model manual lists wide lines as not modelled, but a GO store to `YSTARTF` or `XSTARTF` re-runs the latched line, so the copies of a wide line would run unchanged; no test shows it.
