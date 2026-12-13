# REX1 patterned rows, INITFRAC, empty spans, unnamed commands and the IRIS GL clear: what the shipped software shows

Also looked up as: LG1 Entry GL, REX1 (Entry), REX1.5 (the name in MAME's LG1 model), the Indigo Entry graphics GL chip; stipple rows, `ZPATTERN`, `INITFRAC`, opcodes 4 to 7.

Five questions about how the Entry board's REX1 turns register writes into pixels, answered from the drivers and libraries that
drive it. Section 5 is the newest: why the IRIS GL `clear` can arrive as patterned rows. No REX1 document is held (a Library search for REX1 finds only the REX3 specification, a sibling chip, which this page does
not use). Nothing was measured on a board, so every statement about the chip is a reading of what software expects.

Grades follow [AGENTS.md](../../AGENTS.md). **[binary]** is read in a shipped object, with address. Objects, all from the IRIX 6.5 base
media and identified in [irix-files.md](../../references/irix-files.md): `libgl.so` of the `IP20LG1MC` arch (IRIS GL, `1ccdbf47...`),
`libGLcore.so` of the same arch (OpenGL, `7e0dcde0...`), `lg1mc.so` (X server module, `961f73ed...`), `lg1.a` (kernel; `light_tp.o`
is read here, `4b5728a5...`) and `ide.IP20` (`5ede622e...`). Section 5 also reads the 6.5 `usr/sbin/bongo` (`0b195eb8...`, a stripped n32
executable; its functions are named here by address) and the IRIS GL manual pages `clear`, `setpattern` and `defpattern` of the same media (see
[irix-files.md](../../references/irix-files.md)), and the sections below use the two IP20 PROMs by address. Addresses are virtual addresses in the
libraries and the demo, and offsets in `light_tp.o`. IRIX source was read for sections 2 and 4 (the ide LG1 diagnostic shell's draw routines and the
command stores of the ide and standalone-library graphics code); it is cited only as "the ide source", in our own words.
Disassembled by hand with a MIPS objdump; no decompiler. "Model trace" is a log of the guest's stores to the emulated Entry board
while IRIX 6.2 ran the IRIS GL `bongo` saver: it shows what the guest sends, not what a chip does, and carries no grade of its own. The 6.2 copies of the libraries were
not re-read for this page; the store order and command words of the model trace match the 6.5 routines read here.

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| A patterned row without `LENGTH32` and without `XYCONTINUE`: does it cover `XSTARTI` to `XENDI` with the 32-bit word repeating, and what anchors the pattern? | Yes, inferred: software stores one word per row however wide the row is, rotated by the row's start x, so the chip must repeat the word every 32 pixels from `XSTARTI` with bit 31 on the first pixel; the pattern is anchored to the span start, not to window x or screen x. [Section 1](#1-a-patterned-row-without-length32-and-without-xycontinue) | inferred, strongly; the repeat itself has no read-back to confirm it |
| What does `INITFRAC` (bit 18) do? | Unknown whether it resets colour fractions at span start or keeps the stored ones. Software facts: the IRIS GL sets it in every command word (including rows that write fractions), the OpenGL library never sets it, the ide GL test sets it only on its line draw, which writes no fraction. Would be settled by drawing a sloped line and a shaded row with stale fractions left in the accumulators, with the bit set and clear. [Section 2](#2-initfrac-command-bit-18-0x40000) | unknown |
| What are the line first-pixel and overflow rules, and what do `LRQPOLY` and `SHADECONTINUE` do? | The line first-pixel rule (a pixel is lit when the line leaves its diamond; count zero draws nothing) is the library's own arithmetic, on [true lines](true-lines.md#which-line-is-x-major-where-it-starts-and-ends); the chip's rule is inferred. Colour overflow: [shaded drawing](shaded-drawing.md#3-the-colour-dda), chip behaviour unknown. `SHADECONTINUE`: colour continues between 32-pixel pieces (inferred from where it is set). `LRQPOLY`: unknown, no software depends on it. | line rule inferred; `SHADECONTINUE` inferred; `LRQPOLY` unknown |
| A span with start greater than end (`XSTARTI` 0x836, `XENDI` 0x835): empty row or one pixel? | Unknown. The X server never sends it; the IRIS GL does, with fractions on the end. Weak reading: no pixel when the end is exactly one before the start. Would be settled by storing `XSTARTI` 20, `XENDI` 19, running a plain span and reading the row back. [Section 3](#3-a-row-whose-end-is-before-its-start) | unknown |
| What does REX1 do with a command word whose command field is not documented (ignore, hang, bus error)? | No shipped software issues one, so none depends on a response: every command word in the kernel, PROMs, X server, both GL libraries and the IRIX ide and standalone graphics source has opcode 0, 1, 2 or 3. A model should log the access, change no pixel and clear busy (a stated approximation). Unknown: the chip's response (ignore, hang or bus error); would be settled by a REX1 data sheet, or by a board test storing opcodes 4 to 7 with a start and end set and watching busy and a pixel read-back. [Section 4](#4-a-command-value-the-header-does-not-name) | unknown: the chip's response; software expectation: never issued |
| What do opcodes 4 to 7 do? | Nothing issues them. The shipped header names 4, 5 and 6 `ANTITOP`, `ANTIBOT`, `ANTIAUX`, which read as anti-aliased line pieces; 7 has no name. No software depends on their effect. | software expectation: never issued; names established |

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

## 2. `INITFRAC` (command bit 18, 0x40000)

**Unknown: no shipped software or published source depends on what it does.** What software does with it is established, and it rules out
the simplest reading.

**Who sets it [binary].** The IRIS GL sets it in every command word it keeps for the board. `gl_init_wstate` (`libgl.so` 0x0f0e36dc to
0x0f0e3a18) stores seven base words in the window state: the point 0x30040001, the line 0x30040801, the plain span 0x32040121, the stippled
span 0x300405a1, the block fill 0x30040129, the image word 0x30240089 and the read word 0x0004008b. The routines that build a command
from them (`_line2d`, `__subtri_rgb`, `__sboxf` and the others read for this page) only OR in more bits. The OpenGL library builds its words
from the constants 0x3000, 0x3002, 0x3012, 0x3020, 0x3028 and 0x3200 in the upper half and none has bit 18; in the model trace of the OpenGL
`ivview` torus under IRIX 6.2, no command word carries it. The kernel, the PROM and the X server never set it, and no command word with it turns up among the immediates of the `ide.IP20` image held here (the shell the [true lines](true-lines.md) page cites from source is not in that image). In the model
trace of `bongo` (IRIS GL), every command word the library sends has it: 0x3206c121, 0x3206c521, 0x3004c329 and 0x3004c5a9.

**What each library stores before such a command [binary].** The two libraries write colours the same way, as floats biased so that the
mantissa is the register value, with the fraction in it (IRIS GL `__subtri_rgb`: `COLORRED`, `COLORGREEN` and `COLORBLUE` at 0x3c, 0x44 and
0x4c every row; OpenGL `__glRexFlatRGBSpan` 0x0da4b59c and `__glRexShadeRGBSpan` 0x0da4b74c: the same three registers with the 6144.0 bias).
They differ in the coordinates:

| Routine | Command | Coordinate registers written |
|---|---|---|
| IRIS GL `__subtri_rgb`, `__subtri`, `__subtri_sh` | `...c521`, `...c121` etc., bit 18 set | `XSTARTI` (integer), `XENDF` (float with fraction), `YSTARTI` |
| IRIS GL `__sboxf` | `0x30040129`, `0x300405a9` | `XSTARTF`, `XENDF`, and `YSTARTF`, `YENDF` or `YSTARTI`, `YENDI` by a context flag (0x0f122130 to 0x0f122340) |
| IRIS GL `_line2d` (0x0f097e38 to 0x0f097fcc) | `0x30040801` with 0x140 or 0x200 | `XSTARTF`, `YSTARTF` and `XENDF` (`YENDF` for a y-major line), then `MINORSLOPE` at its GO alias |
| IRIS GL clear in the model trace of `bongo` | `0x3004c329` | `XSTARTF`, `XENDF`, `YSTARTF`, `YENDF` = 0.0 and 99.0 after removing the 6144.0 bias (0x45c00000, 0x45c31800) |
| OpenGL `__glRexFlatRGBSpan`, `__glRexFillRGBSubTriangle` (0x0db04258) | no bit 18 | `XSTARTI`, `XENDI` = right edge - 1, `YSTARTI` |
| OpenGL clear (inside the export `__glSetDrawBuffer`, 0x0da481b0 to 0x0da4821c) | `0x4329`, `0xc329` | `XSTARTI`, `YSTARTI`, `XENDI`, `YENDI` |
| OpenGL lines | no bit 18 | `XSTARTI` and `YSTARTF` (x-major), `XENDI`, `MINORSLOPE`; see [true lines](true-lines.md) |

So the earlier summary that the IRIS GL writes "integer start registers only" and the OpenGL library "writes `XSTARTF` or `YSTARTF`
instead" is wrong in both halves: the IRIS GL lines, block fills and polygon rows write fraction registers, and the OpenGL spans,
triangle rows and clears write integer ones.

**What follows.**

- The flag is not needed to make the chip use a fraction the host writes. The OpenGL library writes `YSTARTF` for its lines and fractional
  colours for every shaded row with the flag clear, and ships. **Inferred.**
- It does not simply replace the written fractions with a default at the start of the draw. The IRIS GL sets it on lines that write
  `XSTARTF` and `YSTARTF`, and on Gouraud rows whose colours carry a fraction, and those writes would be wasted work. A narrower reading
  survives: it affects only a fraction the host did not write (for example the minor-axis or colour accumulators a previous draw
  left behind). Nothing read separates that from "no effect on pixels". **Inferred**, and weak.
- It is not required for an integer-only draw: the kernel, the PROM and the X server draw rectangles, spans, points and lines with
  integer writes and the flag clear.
- The word is set on points, block fills and image words, which have no minor axis, so the effect cannot be limited to lines.

**What the ide source adds (2026-12-04).** The ide LG1 diagnostic shell has five draw routines: point, line, block, shaded span and shaded polygon rows. Exactly one sets
`INITFRAC`: the line. It writes only the integer start (`XSTARTI`, `YSTARTI`) and the integer end, sets the slope register to the slope plus or minus 256.0 and
issues `...|INITFRAC|XMAJOR|STOPONX` (or `STOPONY`). The point, the block fill, the shaded span (`SHADE`, with colour start and slopes written before every
row) and the polygon rows built on it leave it clear. **Established** for the source. Two readings follow, neither graded above inferred:

- *Does it reset colour fractions at span start?* **Inferred: not as a requirement.** The ide shaded rows write a colour start and slopes for every row and
  draw without the flag, and so do the OpenGL rows. No software shows a colour fraction being reset by it, and the IRIS GL sets it on rows that write colours
  with a fraction. The chip's rule is **unknown** (final).
- *What it is for.* The one draw in that shell that sets it is the line from an integer start, where no register write gives the minor axis its start fraction. **Inferred, weak:** the flag makes the engine take a defined start fraction for the coordinate registers the host did not write;
  the OpenGL library, which writes `YSTARTF` itself, can leave it clear. The IRIS GL setting it on everything (including clears whose start is a whole
  number) is then harmless. `AUX1` `FRACTION1:0` (see [GL context state](gl-context-state.md)) may name the value taken; both GL libraries set `FRACTION1` and clear
  `FRACTION0` in every context, so the one value they use is the only one software shows. The kernel, both PROMs and the X server never set `INITFRAC`
  (both PROMs were rechecked on 2026-12-04: no `lui` of a command-word upper half with bit 2 set, see section 4).

**What would settle it.** Draw a shaded row or a sloped line that leaves non-zero fractions in the accumulators, then draw a second one
that rewrites only the integer start and colour registers, once with the flag set and once clear, and compare the pixels (a line's
minor-axis pixel, or a dithered colour). The question is a final unknown; no hardware measurement is planned.

## 3. A row whose end is before its start

The case is `XSTARTI` one more than the end's integer part: a start of 0x836 with an end of 0x835 plus a fraction. Whether the chip draws no
pixels or one pixel for it is **unknown: no shipped software reads the result back.** The software is split on whether it sends such rows,
and none shows it relies on either result.

| Software | What it does with a row whose end is one before the start | Grade |
|---|---|---|
| X server `rexFillTriangle` (`lg1mc.so` 0x5f100020, 0xb1c bytes; the row loops at 0x5f100460 to 0x5f100a10 read, not the whole function) | Computes the end as the right edge minus one (0x5f100460) and skips the three stores when the right edge equals the start (0x5f100464, 0x5f100894, 0x5f1008ec, 0x5f100984). When the right edge is left of the start it compares first (`slt` at 0x5f10093c and 0x5f1009c8) and takes another branch that stores the right edge as the start (**inferred**: which register holds the other end was not traced). It never sends an end before the start. | established [binary] for the skip |
| X server `rexSolidSpans` (0x5f0e3094) | Stores `XENDI` = x + width - 1 with no width test. X span widths are at least one, so it never meets the case. | established [binary] |
| OpenGL `__glRexFillRGBSubTriangle` (`libGLcore.so` 0x0db04258 to 0x0db04324, read in full) | Stores `XENDI` = right edge - 1 and runs the command on every row of the triangle, with no comparison of the two edges. A row with equal edges goes out with the end one before the start. | established [binary] |
| OpenGL `__glRexFlatRGBSpan` (0x0da4b59c) | `XENDI` = x + width - 1 with no width test. The stippled variants (0x0da4b664, 0x0da4b8a8) skip only the `ZPATTERN` writes when the width is zero or less. | established [binary] |
| IRIS GL `__subtri_rgb`, `__subtri`, `__subtri_sh` | Per row: the start from an integer edge walker, the end from a float edge walker, no comparison between them. | established [binary] |
| IRIS GL `__sboxf`, the rectangle and `clear` routine (0x0f122130 to 0x0f12233c, read in full) | Compares the two x values and swaps them when the second is smaller, so a rectangle or clear never sends an x end before the start. The library also puts the two y values in order first (0x0f1221a4 to 0x0f1221c8), so in practice its patterned row loop steps upward. | established [binary] |
| IRIS GL `bongo` in the model trace | Of 248,834 patterned rows, 34,695 have the end's integer part one before the start and 4,830 two before (together 15.9 per cent). | established as what the guest sends (model trace, not a board); the integer part only |

**Reading.** The OpenGL triangle loop turns a half-open edge pair into an inclusive start and end, so an empty row is an end one before the
start, and the library does not filter it. The X server filters exactly that case. A filter is also what a programmer writes to save
three register stores, so it does not show the chip's behaviour. If the chip drew one pixel for such rows, every OpenGL triangle row
with equal edges would carry a stray pixel, and the IRIS GL, which sends such rows for 15.9 per cent of the `bongo` rows, would carry many more. Both libraries shipped
as the Entry board's main drawing path. That leans towards "no pixels" for an end exactly one before the start, weakly: **inferred**.

**Denominator (2026-12-04).** The 248,834 patterned rows are the model trace's `ZPATTERN` writes. Section 5 shows that the 317 patterned clears of that trace
write 100 rows each, 31,700 rows with start 0 and end 99, so they are in the count and cannot be among the 39,525 short rows. The log is not held, so whether
the earlier tally included them is unverified; if it did, the share of the polygon rows (217,134) is 18.2 per cent, not 15.9. The reading below does not depend on it.

**The end has a fraction.** The IRIS GL writes the end through `XENDF`, with 11 fraction bits (0x835 plus a fraction in the case above), and the
start through `XSTARTI`. Nothing shows whether the chip compares the pixel position with the whole end value, with its integer part or with a rounded
value. The 15.9 per cent figure counts the integer part, so a row with an end of 0x835.c (rounds to 0x836) may be a one-pixel row to the
chip. The statistics kept only the integer part and the log itself is not held. A tally of the end's low 11 bits for the rows whose integer part is one before the
start would show whether the library's rounding keeps those fractions below one half.

**Also unknown.** An end two or more before the start: only the model trace contains it (the IRIS GL `bongo` rows above, integer part two before),
and the chip's stop test might run on past the end if it only tests for equality. The X server's four-pixel workaround for right-to-left copies near x = 0
([window moves](../../platforms/lg1/window-move.md); its branch condition is unverified) may mean the engine's edge handling is more than a
single comparison there; the reason is not known.

**What would settle it.** Store `XSTARTI` 20, `XENDI` 19, `YSTARTI` 5, command `0x30000121` (a plain span) at SET and run it with a GO store of
`COMMAND`, with the pixels of row 5 cleared first, and read the row back. Repeat with `XENDI` 18 and 17, with the end written to `XENDF` as 19.25 and 19.75,
and with `STOPONX` clear.

## 4. A command value the header does not name

**Unknown: no shipped software or published source depends on what REX1 does** (ignores it, stops, or answers the bus with an error).
No software evidence was found, and the routes tried are listed so the next reader does not repeat them.

What is named. The low three bits of `COMMAND` are an opcode. The shipped header names 0 `REX_NOP`, 1 `REX_DRAW`, 2 `REX_LSPATSAVE`, 3 `REX_LDPIXEL`,
4 `REX_ANTITOP`, 5 `REX_ANTIBOT` and 6 `REX_ANTIAUX` (names and values only; see [getimage and stipple](getimage-and-stipple.md)). Opcode 7 has no
name. The logic operation in bits 31:28 takes all sixteen values from the X server, so none of them is unnamed. Bit 24 (`ZCONTINUE`) is
defined by NetBSD and set by nothing read.

What is issued. The command words listed on the [REX1 page](README.md), the [board page](../../platforms/lg1/README.md#x-server-the-drawing-commands-it-issues)
and above all have opcode 0, 1, 2 or 3. In the two model-trace summaries checked (the command histogram of the IRIS GL `bongo` saver and the per-command list of the OpenGL `ivview`
torus) every stored command word has opcode 0 or 1; the opcode 2 and 3 words come from the code. No routine read stores an opcode of 4, 5, 6 or 7: the immediates were checked for the command
builders named on this page and the pages it links, not by a search of every constant in the objects, so this is **not exhaustive**. The
`ide.IP20` image tests `COMMAND` only through the register read-back path (patterns to the SET offset, a zero store at the GO alias to run
whatever the latched command is), and none of the command words found in it has an opcode of 4 or above.

**Added 2026-12-04.** The two IP20 PROMs (070-8116-004 and -005, same result) build command words with a `lui` of an upper half in the 0x3000
to 0x3021 range followed by an `ori`. The nine words found in the 4.0.5G image (file offsets 0x12940 to 0x12994 and 0x333a8 to 0x33850) are command words the PROM builds with `lui` and `ori`: 0x30200021, 0x30210021, 0x30200023, 0x30000329,
0x30000001, 0x300005b9, 0x300005a9, 0x300005a1 and 0x30080329 (the scroll copy). Here the opcode is the low three bits of the command word. All nine have opcode 0, 1 or 3, and none has bit 18. Another 43 words in 0x30000000 to 0x3021ffff sit in record tables; some have opcode 6 or 7 or bit 18 set, and whether they are command words is unknown. **Established** for those nine words, **not exhaustive** (a word built without `lui`, or
from a table, would not be found). The ide source's command stores (every `set.command` and `go.command` in the LG1 diagnostic shell, its DMA tests and the
standalone graphics library, found by a text search) use only `REX_NOP`, `REX_DRAW` and `REX_LDPIXEL` as opcodes; the anti-aliased opcodes appear in no shipped
source or binary read, only as names in the header. The IRIS GL `clear` and rectangle routine (section 5) builds its words from the base word by ORing 0x200 or 0x480,
so it adds no opcode either. **Established** for that routine.

Nothing in the software reacts to a hung or erroring engine in a way that names a cause. The kernel and the PROM treat a board whose busy bit never
clears as absent, and the kernel's FIFO timeout kills the offending process; neither is tied to any particular command word.

**What would settle it.** On a board, with the power-cycle risk accepted by the owner: store opcodes 4, 5, 6 and 7 at `COMMAND` with a start and
end set, run each with a GO store, and read `CONFIGMODE` bit 0 until clear (or 300,000 reads), then draw a known rectangle and read it back. A
hang shows as busy that never clears; an ignored command as busy clearing and no pixels; a bus error as a GIO error on the store or the read.

**For a model.** Until then a model should treat these values as an unimplemented command and make it visible: log the access, change no
pixel, clear busy, raise no bus error. That is a stated approximation, not a hardware fact.

## 5. The IRIS GL `clear`: what it does with the current pattern, and what `bongo` sets before it

An emulator run of the IRIS GL `bongo` saver on the Entry model shows `clear` arriving as `0x3004c5a9` with 100 rows, every fourth row
carrying a non-zero pattern word, so one pixel in sixteen is cleared and older frames stay on screen. The question is whether the library or the demo is at
fault. Neither is: the command words are what the library sends for a clear while a sparse pattern is current, and `bongo` makes one current on purpose.

| Statement | Grade |
|---|---|
| The `clear` manual page says the current polygon fill pattern and write mask affect it; the `defpattern` page says patterns also affect the filling of the window when `clear` is called and pattern 0 is the solid default; the `setpattern` page says an undefined index selects it. | established (published, IRIX 6.5 base media manual pages) |
| The Entry `libgl.so` implements that: `clear` runs the stippled-rectangle routine `__sboxf`, which takes a solid path (`0x...329`, no pattern) only when the context's pattern table pointer is null, and otherwise the patterned path (`0x...5a9`, one `ZPATTERN` word per row). | established [binary] |
| The pattern table pointer is null for pattern 0, for an undefined index and for a user pattern whose rows are all ones; any other pattern makes it point at a 32-entry table. | established [binary] |
| `bongo` defines sixteen patterns of 16 by 16, each with one pixel in sixteen set, and calls `setpattern` with one of them before every `clear` between its frame 1025 and frame 3583; it uses pattern 0 for frames 1 to 1024 and 3584 to 4096. | established [binary] |
| So the library would be wrong to issue a solid clear in the sparse phase, and the 100 patterned rows are correct output. | established for the library's behaviour; the manual page is the specification |
| The demo means this as a fade: it runs single-buffered in that phase and each frame erases a different sixteenth of the pixels, so a pixel is erased once in sixteen frames and the old frames thin out. | inferred (the reading of its code; nothing documents the intent) |
| Which sixteenth of the window pixels the chip clears, and whether the pattern phase is the window's or the screen's. | unknown, see the end of this section |

**Where the pattern word comes from [binary].** `defpattern` is `gl_g_defpattern` (`libgl.so` 0x0f109c0c). For size 16 it makes a record whose table has 32 words: each
16-bit mask row is copied into both halves of a 32-bit word, and mask row i lands in entries 15 - i and 31 - i. It ANDs all rows; if the result is 0xffff the record's
table pointer (record + 8) is set to null, otherwise to the table (record + 12). Size 32 builds each table word from two mask halfwords; size 64 is rejected with an error.
`setpattern` is `gl_setpattern` (0x0f109aa0, reached through `gl_i_setpattern` 0x0f109ecc): index 0, or an index with no record, selects the default record at
0x0f15e960, whose table pointer is null in the file image; any other index copies its record's table pointer into the context word at offset 0x370.
`clear` is the dispatcher `__GLclear` (0x0f096d40), which picks `gl_i_clear` (0x0f0a5080), `gl_c_clear` (0x0f0a50bc) or `gl_d_clear` (0x0f0c1ec4) from two global mode flags; `gl_i_clear` passes the current context to `_clear` (0x0f0a7cb0), and only that variant was read. `_clear` clears bit 0x40 of the
context's flag halfword at 0x180 for the call (the stores read show `__sboxf` then takes its float-coordinate path, hence the `XSTARTF`/`YSTARTF` stores in the trace), builds the two corners
from a geometry record of the context at offset 0x178 (the `0.0` and `99.0` of the trace, with the 6144.0 bias added), and calls `__sboxf` (0x0f122130 to 0x0f12233c, read in full).
`__sboxf` loads the context's base command word (offset 0x1a4; 0x3004c129 in the trace: the block fill 0x30040129 plus the dither and RGB-mode bits) and, if the table
pointer at 0x370 is null, stores the base word ORed with 0x200 (`STOPONY`) at the `COMMAND` GO offset 0x800: `0x3004c329`, which is the solid clear. If it is not
null it writes zero to 0x800 (a no-op that latches the coordinates), stores the base word ORed with 0x480 (`ENZPATTERN` and `XYCONTINUE`) at the `COMMAND` SET offset: `0x3004c5a9`, then
writes one word to `ZPATTERN` GO (0x860) for each row from the start y to the end y, stepping by one in the direction of the end: entry (y & 31) of the table,
rotated left by (start x & 31). Both come from `_ITRUNC` (0x0f0a28cc), which takes bits 22:11 of the biased float, so they are the window-relative coordinate plus 0x800.
For the clear the start x is 0 and the rotation is 0, so the row word is the table entry for the row. The command word is stored once per clear, not once per row.

**What `bongo` does [binary].** `init_objects` (0x10002040) calls `defpattern` sixteen times (loop 0x10002260 to 0x100022f8): pattern n = 1 to 16, size 16, with mask
rows built from two data tables: a halfword table at 0x10015098 (0x1111, 0x4444, 0x8888, 0x2222) and a word table at 0x100150a0 (0, 2, 1, 3). Pattern n sets four of the sixteen mask rows,
rows W[(n-1) >> 2] + 0, 4, 8 and 12, to H[(n-1) & 3] (W the word table, H the halfword table), and leaves the other twelve zero: one set pixel in every 4 by 4 cell, 16 of 256 pixels. The sixteen
patterns use each of the sixteen cell positions once, so together they cover every pixel. The `bongo` rows of the model trace, with their four non-zero words 0x11111111,
0x22222222, 0x44444444 and 0x88888888 on one row in four, are these tables: one row in four times one pixel in four is 6.25 per cent of the pixels ([window page](../../platforms/lg1/window-origin-and-clip.md#4-what-bongo-sends-emulator-side-guest-stores)).
`run` (0x100035bc) is called once per frame and ends with `swapbuffers`. It increments a frame counter (at 0x10015c0c) first and branches on it:

| Counter n | What `run` does before drawing | Pattern for that frame's clear and faces |
|---|---|---|
| 1 to 1023 | `cpack(0)`, `clear()` (0x10003e74) | 0, solid; double-buffered |
| 1024 | `cpack(0)`, `clear()` (0x1000413c), `singlebuffer()` (0x10004148), `gconfig()`, `setpattern(1)` (0x10004190) | the clear is solid; `setpattern(1)` follows it; single-buffered |
| 1025 to 3583 | `setpattern((n & 15) + 1)`, `cpack(0)`, `clear()` (0x10003f84, 0x100041c0, 0x10003fec, 0x1000404c) | pattern (n & 15) + 1, cycling 1 to 16; single-buffered |
| 3584 | `doublebuffer()`, `setpattern(0)`, `gconfig()`, `cpack(0)`, `clear()`, then it resets its object state (0x10004228 to 0x10004304) | 0, solid; double-buffered |
| 3585 to 4095 | `cpack(0)`, `clear()` (0x100040b0) | 0, solid |
| 4096 | `cpack(0)`, `clear()`, counter set back to 1022 (0x10004330 to 0x1000433c) | 0, solid; the cycle restarts two frames before 1024 |

The import slots were matched to names through the stubs of the dynamic table (symbol numbers 0x43 `defpattern`, 0x55 `clear`, 0x56 `setpattern`, 0x45 `cpack`,
0x57 `singlebuffer`, 0x3c `gconfig`, 0x3a `doublebuffer`). The counter and the branch targets were read in full; the state words the branches also set
(object tables and a few flags) were not traced and are not needed here. The saver's `defaults` entry runs it as `/usr/sbin/haven -n /usr/sbin/bongo`. The held 6.5 binary
is `usr/sbin/bongo`; no `/usr/demos/bin/bongo` is held, and the IRIX 6.2 demo of the same name (the model trace's guest) was not compared.

**Counts against the model trace.** The trace holds 1024 solid clears (`0x3004c329`) and 317 stores of `0x3004c5a9`. The first number is the counter reaching 1024, whose
clear is still solid; the second is 317 sparse-phase clears, frames 1025 to 1341, of 100 rows each (31,700 `ZPATTERN` writes). The earlier note that these 317 words are
"glyph-style pattern rows" was wrong and is corrected on the window page. **Inferred** for the frame numbers (the trace is not held;
the match of 1024 is the evidence).

**What this means for the emulator.** A model that draws the 100 patterned rows with only the set pixels of each word (repeating every 32 pixels from the start x, the inferred reading of section 1) shows what the library asks for.
The old frames that remain are the demo's design, and a solid clear in the sparse phase would be a model fault. Rows of the clear start at window column 0 and end at 99, so
the word is not rotated and the pixel positions follow the table: the same positions in every clear that uses the same pattern, shifting from frame to frame as the pattern index
cycles.

**What the code leaves open.** The library computes the row index and the rotation from window-relative coordinates (the window origin comes from `XYWIN`, which the library never
writes). The `defpattern` manual page says the tiles are aligned to the left and bottom edges of the screen. The two agree for a window at an origin that is a multiple of 32
pixels in x and y, or if the chip adds the window origin to the pattern phase itself; neither is shown, so a window at (25, 25), as in the trace, may be drawn with a
different phase from the manual's. **Unknown**; this is a phase question and does not change the density or the "one row in four". The direction in which mask row 0 maps to the
screen (the table is stored in reverse row order against the y that the library steps) is also unknown. A board test would settle both: with `XYWIN` zero and then non-zero,
draw one patterned row with a start x of 0 and 5 and read back where the set pixels fall.

## Still unknown, and what would settle it

| Question | Grade now | What would settle it |
|---|---|---|
| Does `clear` honour the current pattern? (answer 1) | established: the manual, the library and `bongo` agree, sections 1 and 5 | nothing further for the software side |
| How the chip turns one `ZPATTERN` word into a span longer than 32 pixels, and whether the phase is the span start, the window or the screen | unknown (repeat from the span start is inferred) | the board test at the end of section 1 and the `XYWIN` variant at the end of section 5; a published framebuffer capture of an IRIS GL stippled rectangle or `clear` from an Entry board |
| Whether the library's window-relative pattern phase matches the manual's screen-aligned tiles, and which screen row mask row 0 lands on | unknown | the same tests |
| What `INITFRAC` does (answer 2); whether it resets colour fractions at a span start | unknown (final); no software depends on it, and the ide source's use only on the line draw points at the minor-axis start fraction, not at colour (inferred, weak) | a line and a shaded row drawn with stale fractions left in the accumulators, with the flag set and clear, then compared (end of section 2) No hardware measurement is planned. |
| What a row with its end before its start draws (answer 3) | unknown; no pixel for an end exactly one before is the weak reading | the `XSTARTI` 20, `XENDI` 19 test at the end of section 3, and a tally of the low 11 bits of `XENDF` for the trace rows whose integer end is one before the start (the log is not held) |
| What opcodes 4 to 7 do (answer 4) | unknown; no shipped software or source issues them | the opcode test at the end of section 4, or a published description of the anti-aliased line opcodes |
| What the IP12 (R3000 Indigo) Entry library and the 6.2 `bongo` do | not read: no IP12 Entry-arch `libgl.so` and no `/usr/demos/bin/bongo` is held | extract the Entry-arch libraries and the demo from IRIX 5.3 or 6.2 media; the 6.5 routines here are the expected same code (their command words match the 6.2 model trace) |
