# REX1 patterned rows, INITFRAC, empty spans and unnamed commands: what the shipped software shows

Four questions about how the Entry board's REX1 turns register writes into pixels, answered from the drivers and libraries that
drive it. No REX1 document is held (a Library search for REX1 finds only the REX3 specification, a sibling chip, which this page does
not use). Nothing was measured on a board, so every statement about the chip is a reading of what software expects.

Grades follow [AGENTS.md](../../AGENTS.md). **[binary]** is read in a shipped object, with address. Objects, all from the IRIX 6.5 base
media and identified in [irix-files.md](../../references/irix-files.md): `libgl.so` of the `IP20LG1MC` arch (IRIS GL, `1ccdbf47...`),
`libGLcore.so` of the same arch (OpenGL, `7e0dcde0...`), `lg1mc.so` (X server module, `961f73ed...`), `lg1.a` (kernel; `light_tp.o`
is read here, `4b5728a5...`) and `ide.IP20` (`5ede622e...`). Addresses are virtual addresses in the libraries and offsets in `light_tp.o`.
Disassembled by hand with a MIPS objdump; no decompiler. "Model trace" is a log of the guest's stores to the emulated Entry board
while IRIX 6.2 ran the IRIS GL `bongo` saver: it shows what the guest sends, not what a chip does, and carries no grade of its own. The 6.2 copies of the libraries were
not re-read for this page; the store order and command words of the model trace match the 6.5 routines read here.

## 1. A patterned row without `LENGTH32` and without `XYCONTINUE`

Command words with `ENZPATTERN` (0x400), `STOPONX` (0x100), `QUADMODE` (0x20) and `DRAW` (1), and neither `LENGTH32` (0x10) nor
`XYCONTINUE` (0x80): `...521`, which the IRIS GL builds for polygon rows. Related words: `...5a9` (the IRIS GL stippled rectangle:
adds `XYCONTINUE` and `BLOCK`), `...5b1` (the OpenGL stippled span and the X server's bitmap pieces: adds `XYCONTINUE` and `LENGTH32`) and
`...5b9` (the glyph word: adds `BLOCK` to `...5b1`).

| Statement | Grade |
|---|---|
| The IRIS GL sends one 32-bit word per row, however wide the row is, and the row is bounded by the end register, not by 32 pixels. | established [binary] |
| The word it sends is the pattern row for the row's y, rotated left by the low five bits of the row's start x. | established [binary] |
| The chip draws `XSTARTI` to the end, repeating the word every 32 pixels, with bit 31 on the first pixel. | inferred (software expectation); no software reads the result back |
| The pattern is anchored to the span start, not to the window x and not to the screen x. | inferred, strongly |
| What the chip does if the word is not repeated (draws only the first 32 pixels, or stops) | unknown |

**What the IRIS GL does [binary].** The triangle row loops `__subtri_rgb` (`libgl.so` 0x0f09c6e4 to 0x0f09c810, read in full),
`__subtri` (0x0f09bea4 to 0x0f09bfb4) and `__subtri_sh` (0x0f0e1e3c to 0x0f0e1f28) ORs 0x400 into the span command, stores it once at the
`COMMAND` SET offset, then per row stores the start x (`XSTARTI`, 0x0c), the end (`XENDF`, 0x18, a float with the 6144.0 bias), the colours,
`YSTARTI` and one word at `ZPATTERN` GO (0x860). The word is entry `y & 31` of a 32-entry table, rotated left by `x & 31` where x is the stored
start (0x0f09c784 to 0x0f09c7a8 in `__subtri_rgb`). Nothing in the loops splits a long row or compares the width with 32. The stippled
rectangle `__sboxf` (0x0f122130 to 0x0f122340, read in full) stores the command word `0x30040129 | 0x480` (that is `...5a9`; the base
word is stored by `gl_init_wstate`, 0x0f0e36dc), the start and end x, and then writes one `ZPATTERN` GO word per row of the rectangle, again
the table entry for the row rotated left by the low five bits of the start x (the routine that turns the float start into an integer was
not read). A rectangle can be a thousand pixels wide; it gets one word per row.

**What the OpenGL library does [binary].** `__glRexFlatRGBStippledSpan` (`libGLcore.so` 0x0da4b664 to 0x0da4b74c) and
`__glRexShadeRGBStippledSpan` (0x0da4b8a8 to 0x0da4ba28), both read in full, use `...5b1`, store `XSTARTI`, `XENDI` = x + width - 1 and `YSTARTI`
once, then write one `ZPATTERN` GO word per 32 pixels (subtract 32 from the width, advance the word pointer, repeat while the width is
positive). The words come from a per-span array the library fills in advance. Each write therefore continues where the last stopped
(`XYCONTINUE`) and draws at most 32 pixels (`LENGTH32`).

**Anchoring.** The kernel glyph routine `light_drawbitmap` (`light_tp.o` 0x1c0 to 0x528) stores the glyph's left x in `XSTARTI` and the row bits
in the top half of the word, unrotated, for a glyph at any x. The X server's `rexDrawMonoImage` (`lg1mc.so` 0x5f0e12d4, 0xaa0 bytes) shifts
the first word left by the bitmap's bit offset in software and sets the first piece's `XENDI` to x minus the offset plus 31. Both put bit 31
on the first pixel of the run, whatever its absolute x. The IRIS GL then rotates by the start x to get a pattern that is the same at every
x of the window: that correction is right only if the chip starts the word at the first pixel. A chip that anchored the word to a fixed x
grid would make the rotation wrong by the start x, in every row of every stippled polygon. The rotation uses the stored x, which is the
window x plus the 0x800 bias (the library never writes `XYWIN`, see [window origin and clip](../../platforms/lg1/window-origin-and-clip.md)),
so the library's pattern is aligned to the window by its own arithmetic and the chip would have to be start-anchored for that to work.

**Repeating.** The IRIS GL stippled polygons and rectangles come out right for rows wider than 32 pixels only if the chip repeats the
word. The OpenGL library, which feeds a different word for every 32 pixels, sets `LENGTH32` and writes one word per piece. So one
reading fits both: with `LENGTH32` set a write draws at most 32 pixels, and with it clear a write draws to the end register, repeating
the word. The flag's name and the pairing are the only evidence for the second half; the sibling REX3 specification reads the same
way, but it is another chip and is not counted here. The `ide.IP20` image has no patterned-row draw: its LG1 tests are a register read-back and a
VRAM fill (the `ZPATTERN` register is written and read back, and the glyph console uses `...5b9`, `...5a1` and `...5a9`), so no diagnostic
states the expected pixels. The model trace shows only rows of 13 pixels or fewer (the saver draws small faces), so it cannot show a repeat.

**What would settle it.** A board test: store `XSTARTI` 5, `XENDI` 100, command `0x30000521`, `ZPATTERN` GO 0x80000000
and read the row back. Pixels 5, 37 and 69 lit mean repeat and start-anchored; pixel 5 alone means no repeat; pixels 32, 64 and 96 mean a
fixed grid. Run it again with `XYWIN` set to a non-zero origin to tell a window grid from a screen grid. Published framebuffer captures of an
IRIS GL stippled rectangle or polygon on an Entry board would also do.
