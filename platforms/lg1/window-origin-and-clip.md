# LG1: how a window's origin and clip reach REX1, and whether anything works in 16-pixel units

What the kernel, the X server and the two GL libraries write to `XYWIN`, the screen masks and `AUX2` for one window, and what a
guest that draws in a small window (the `bongo` demo) sends. Written to answer whether a black strip 16 pixels wide along the left
edge of a 100 by 100 window is something REX1 does or a fault in a model.

Grades follow [AGENTS.md](../../AGENTS.md). **[binary]** is read in a shipped object, with address. Objects: the IRIX 6.5
`lg1.a` member `light.o` (byte offsets), `lg1mc.so` and `libgl.so` of the IP20LG1MC arch (virtual addresses) and the 6.5
`bongo` binary (checksums in [irix-files.md](../../references/irix-files.md)). "Emulator-side" marks a log of the guest's stores to the
emulated Entry board while IRIX 6.2 ran `bongo`: it shows what the software sends, not what a chip does, and carries no grade of its
own. Nothing here was measured on a board.

## Answer in brief

| Question | Answer | Grade |
|---|---|---|
| Does any code that sets a window's origin or clip work in 16-pixel units? | No. The kernel's clip routines, the X server's clip routine and the GL libraries' window code contain no rounding, mask or shift to 16, and no store whose value is a multiple of 16 by construction. The window origin and the clip rectangles are exact pixel values. | established for the routines named below; inferred for "nothing else", which rests on an offset search |
| Where does a GL window's origin come from? | The kernel: `lightValidateClip` stores `XYWIN` = (x origin << 16) \| (y origin & 0xfff) from the request the X server sends. Neither GL library stores `XYWIN`; the IRIS GL library only reads it back. | established for the kernel store and the IRIS GL read; inferred for "no GL store" (offset search) |
| Does the engine act on 16 pixels anywhere? | Only where a command's pattern row is 16 bits: the glyph command 0x300005b9 and the 16-pixel glyph pieces. No clip, origin or fill command uses 16. The nearest granularities are 4 (the quad, and the X server's left-edge workaround) and 32 (`ZPATTERN`). | established for the software; the chip's rule is inferred |
| What does `bongo` send for its window? | A 100 by 100 window at (25, 25) in the emulator-side log: `XYWIN` 0x00190019, `SMASK1X`/`SMASK1Y` both 0x007c0019, `AUX2` 0x20000ff1, a clear of window columns 0 to 99 and rows 0 to 99, then patterned shaded span rows that start at window column 0 and take pixels from it. | established as what the guest sends (emulator-side guest stores, not a board); nothing about the chip |
| So is the strip REX1 behaviour? | No part of what the guest programs explains it, and the guest draws into columns 0 to 15. A strip that exactly fits those columns is read as a model fault. | inferred; only a board could show how the chip treats these rows |

## 1. The window origin: `XYWIN`

**The kernel writes it [binary].** `lightValidateClip` (`light.o` 0xa78) takes a request record. It reads the x origin at offset 8,
the y origin at offset 12 and the window's width and height at offsets 16 and 20, keeps them in the window record (four halfwords:
x, y, width, height) and builds the word `(x << 16) | (y & 0xfff)` (0xac0 to 0xac8). It stores the word in the window's saved
context and, when that window is the one on screen, waits for `CONFIGMODE` bit 0 to clear and stores it at `XYWIN` (0x47fc,
0xb00 to 0xb08). No bias of 0x800 is added: the value is the origin. **Established.**

**The X server sends the origin [binary].** `rexValidateClip` (`lg1mc.so` 0x5f12d850 in the 6.5 object) fills a request record with
the window's x and y (halfwords at offsets 8 and 10 of its window record, read at 0x5f12d8e4 and 0x5f12d8ec) and its width and
height (offsets 12 and 14), then issues kernel request 1011 (0x5f12d94c). For a rendering-node window (bit 1 of the flag
halfword) it sends origin 0 and a size read from another record instead (0x5f12d914 to 0x5f12d938). The visible rectangles
travel as four words each, `(x1 - x origin, y1 - y origin, x2 - x1 - 1, y2 - y1 - 1)` (0x5f12da0c to 0x5f12da7c): window-relative, the
last two the largest offset from the corner, not the size. **Established.**

**The engine adds it [inferred].** A GL draw stores coordinates with 0x800 added (the clear in the bongo trace stores 0x800 and
0x863 for window columns 0 and 99; [GL context state](../../devices/rex1/gl-context-state.md#coordinates-the-window-offset-and-what-a-clear-leaves-behind)
decodes the same bias), and the X server stores plain screen coordinates with `XYWIN` = 0x08000800. Both fit one rule: screen
coordinate = stored coordinate + `XYWIN` half - 0x800, kept to 12 bits. With the trace's `XYWIN` 0x00190019 the clear of columns
0x800 to 0x863 lands on screen columns 25 to 124, which is exactly the `SMASK1` range. Inferred from that fit alone: no document
states the rule.

**The IRIS GL library reads it back as a signed value [binary].** `gl_getxywin` (`libgl.so` 0x0f13c7e0) loads `XYWIN` through the
board page it keeps in its context (0x0f13c7fc) and returns each half sign-extended from 12 bits (it sets bits 15:12 when bit 11
is set). So the GL treats the halves as two's-complement origins, and an origin of -1 is stored as 0xfff. **Established** for
the library's reading; consistent with the rule above, which wraps at 12 bits. The only other access to that offset in the IRIS GL
library is this read; no store with offset 0x47fc or 0x4ffc appears in the 6.5 `libgl.so` or `libGLcore.so` of the arch
(**inferred**, an offset search in the disassembly).

**The X server's own `XYWIN` stores.** It writes 0x08000800 and nothing else except the four-pixel workaround for the left edge
that [the window-move page](window-move.md) and the [XYWIN register
entry](../../devices/rex1/registers.md#register-xywin) describe: right-to-left copies and `PutImage` runs that start below x = 4
move the origin four lower and the coordinates four higher. **Unverified:** the branch condition ("starts below x = 4", the compare at
0x5f0e2704 in `lg1mc.so`) was not re-read for this page, and the [board page](README.md) records that the `PutImage` condition is a difference
of the source pointer's low bits and x, not "x below 4". The reading that the engine has trouble with a run that starts at the left
edge of the coordinate space, in units of 4 (the quad width), rests on that condition and is **inferred** at best. In the 6.5 `lg1mc.so` every `XYWIN` store builds its value from the halves 0x0800 and 0x07fc: `rexDrawImage` (0x5f0e25a8,
0x5f0e2714), `rexCopyRect` (0x5f128bfc, 0x5f128c58), `rexInitHW` (0x5f136650), an unnamed copy helper (0x5f1f8c8c to 0x5f1f8ddc)
and `rexCopyWindow` (0x5f1f9d3c to 0x5f1f9e98). **Established** for the stores listed.

## 2. The clip: screen masks and `AUX2`

**`SMASK1` is the window's visible bounding box [binary].** `lightComputeSmask1` (`light.o` 0x68c) takes the window record and the
clip's bounding box, flips the box's y against the window height (0x6c4 to 0x6d4), clamps each of the four values to 0..1023 in x and 0..767 in y
(the immediates 1023 and 767 at 0x6ec, 0x704, 0x71c and 0x734), intersects with the window rectangle (x to x + width - 1, y to y + height - 1) and packs maximum
in bits 25:16 and minimum in bits 9:0. It then stores `SMASK1X` (0x7c) and `SMASK1Y` (0x80) after waiting for the engine to go
idle, or into the context image when the window is not on screen. It contains no operation on the low four bits. **Established.**

**`SMASK2` to `SMASK4` take the other visible rectangles [binary].** `lightComputeSmask2to4` (0x8b4) adds the window origin to a
rectangle's corner, adds its two extents (largest offset, as the X server sends them), clamps in the same way and packs. Again no
rounding. **Established.**

**`AUX2` carries the enables [binary].** `lightValidateClip` stores `0xf1 | (1 << cid) << 8`, keeping bits 31:29, for a window that
clips by display-ID plane, and otherwise the word the request carries (offset 40), 0xff1 for one rectangle ([GL context
state](../../devices/rex1/gl-context-state.md#smask1-and-aux2) tabulates the words). **Established** for the stores; the
effect is inferred there.

**What the emulator-side `bongo` log shows (what the guest sends, not a chip).** For every patterned row of the demo: `XYWIN` 0x00190019, `SMASK1X` and `SMASK1Y` 0x007c0019
(maximum 124, minimum 25 on both axes), `AUX2` 0x20000ff1, `AUX1` 0x2c2. The window is 100 pixels square at (25, 25) and the
screen mask is the window exactly.

## 3. Where 16 does appear

Searches of the 6.5 `light.o`, `lg1mc.so`, `libgl.so` and `libGLcore.so` disassembly for an AND with 0xfff0 or -16, for 4-bit
shifts and for AND 0xf near any `XYWIN`, `SMASK` or `AUX2` store found no use on a coordinate. The hits are stack alignment, the
16-byte stride of the rectangle records in `lightValidateClip` (0xb90 to 0xbb0) and colour-map nibbles. Where 16 is a real width:

- **Pattern rows of 16 bits.** The kernel and the X server draw a glyph of up to 16 pixels with command 0x300005b9, one
  `ZPATTERN` write per row with the bits in the top 16; wider glyphs go in 16-pixel pieces ([REX1 page](../../devices/rex1/README.md)).
  Each piece's end comes from `XENDI`, so the width is a software choice, not the engine's.
- **IRIS GL patterns.** `defpattern` takes 16 by 16 or 32 by 32 patterns. The span code `__subtri_rgb` (`libgl.so` 0x0f09c6e4) rotates a
  32-bit row word left by the start pixel's low five bits (0x0f09c784 to 0x0f09c7a8) and writes it to `ZPATTERN` GO once per row, so
  a 16-bit pattern is stored twice in the word and the span can be longer than 16. **Established** for the code. Inferred (see
  [patterned rows](../../devices/rex1/span-and-pattern-rules.md#1-a-patterned-row-without-length32-and-without-xycontinue)) that the
  chip repeats the 32-bit word along a longer span: the sibling REX3 specification says the pattern "is always 32b long and repeats"
  and `LENGTH32` limits a primitive to 32 pixels (sections 3.5.4.2 and 3.8.1), but that is a different chip; every `bongo` row
  uses a command without `LENGTH32`.

## 4. What `bongo` sends (emulator-side guest stores)

`bongo` is the IRIS GL screen saver of the 6.5 media (`/usr/sbin/bongo`, saver title "Octahedra"; the IRIX 6.2 demo of the same name was
not compared). Its import table shows it calls
`noborder`, `prefposition`, `RGBmode`, `doublebuffer`, `defpattern`, `setpattern`, `backface` and `swapbuffers` and builds its
shapes with `makeobj` and `bgnpolygon`. In the trace of the Entry model (9.39 million board accesses, boot to the demo's frames) the command words it uses are:

| Command word | Times stored | What it is |
|---|---|---|
| 0x3004c329 | 1024 | clear of the window: the block fill with RGB mode, dither and the INITFRAC bit; start and end set through `XSTARTF`, `XENDF`, `YSTARTF` and `YENDF` (0x10, 0x18, 0x20, 0x28) as 0x45c00000 and 0x45c31800 |
| 0x3206c121 | 105652 | flat or shaded span; stored at SET only, then replaced by the next word |
| 0x3206c521 | 50520 | the same span with `ENZPATTERN`, run by a `ZPATTERN` GO write per row |
| 0x3004c5a9 | 317 | the clear again, while one of the demo's sparse patterns is current: the same block fill with `ENZPATTERN` and `XYCONTINUE`, stored once per clear and followed by one `ZPATTERN` write per row, 100 rows each ([clear and pattern](../../devices/rex1/span-and-pattern-rules.md#5-the-iris-gl-clear-what-it-does-with-the-current-pattern-and-what-bongo-sets-before-it)); the kernel's glyph pieces use the same word |

Each patterned row is: `XSTARTI` (0xc), `XENDF` (0x18), colours, `YSTARTI` (0x1c), then the `ZPATTERN` GO write (0x860). Across the 248834
patterned rows, 62275 have a non-zero pattern word, and the non-zero words are four: 0x11111111, 0x22222222, 0x44444444 and
0x88888888, one pixel in four, on one row in four, with the phase turning from frame to frame (the shaded face is a 6.25 per cent stipple: sixteen patterns of one pixel in each 4 by 4 cell). Rows start at window
columns 0 to 99; 824 start at column 0. Of the rows with a non-zero pattern, 3079 cover at least one of window columns 0 to 15 and
1836 set a bit there. Decoded as `XENDF` bits 22:11 and pattern bit 31 as the first pixel; both readings are inferred (the first from the
`XENDF` read-back shift of 11, the second from the [REX1 page](../../devices/rex1/README.md)).

So the guest asks for the pixels of columns 0 to 15 like any others. A 6.25 per cent stipple at 1:1 looks like speckle, so a speckled interior
is what these commands ask for; an empty strip is not.

## 5. Verdict and what would settle it

Nothing the software programs for origin or clip distinguishes columns 0 to 15, and every draw the demo sends reaches them. **Inferred:**
a strip of exactly that width is not a property of REX1 but of the drawing model: look for a pattern-row or span path that limits a
run to 16 pixels, or shifts a run by 16, when a command has no `LENGTH32`. The sibling spec's reading is that a command without
`LENGTH32` runs to `XENDI` and the pattern repeats.

Checks that decide it without a board: replay the logged rows of one frame against a model that draws every row to its `XENDF`
with the pattern repeating every 32 pixels, and count differing pixels in window columns 0 to 15; run the same rows with `XYWIN`
0x08000800 and the window at column 0 of the screen to separate an origin fault from a pattern fault. Whether the real chip draws
the whole run of a span longer than 32 pixels from one `ZPATTERN` write is **unknown**: no shipped software reads the result back,
and the REX3 specification is another chip.

**What IRIX source adds, and does not.** The standalone library's LG1 bitmap-text routine (IRIX source, `Lg1TpDrawbitmap`) draws a glyph
up to 16 pixels wide with `LENGTH32` set and one `ZPATTERN` write per row. For a wider glyph it clears `LENGTH32`, sets `XYCONTINUE` and sets `XENDI` to
the start plus 15, then 31, and so on, one 16-bit pattern word per piece, so the software itself limits each piece to 16 pixels by
`XENDI` and never depends on the chip stopping a run early. The ide LG1 diagnostics write `ZPATTERN` only as a register read-back test. Established for
those routines; neither draws, or reads back, a span longer than 32 pixels from one `ZPATTERN` write. So the question stays unknown.

## Unknown, with the routes tried

- The chip's treatment of a patterned span with no `LENGTH32`, no `XYCONTINUE` and a width over 32 (unknown; would be settled by a board read-back of one such span, or a published LG1 or REX1 specification). Routes: every `ZPATTERN` writer in the
  kernel, PROM, X server, both GL libraries and the `ide` diagnostics (the IRIS GL writes one word per row; the OpenGL library and the X server one per 32 pixels or fewer; none reads the result);
  the REX3 specification (the sibling's rule only). Next: a screenshot or framebuffer dump of an IRIS GL stippled polygon from an
  Entry board, if one is published.
- Whether the pattern is anchored to the window or the screen on the real board. The 6.5 `libgl.so` rotates the row by the window-relative
  start x because the chip starts the word at the span's first pixel (**inferred**, strongly; reading and the board test that would settle it
  are in [patterned rows](../../devices/rex1/span-and-pattern-rules.md#1-a-patterned-row-without-length32-and-without-xycontinue)).
  No pixel readback exists, so the chip's own rule stays **unknown**.
