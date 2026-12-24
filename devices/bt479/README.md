# Colour map on the Indigo Entry graphics board: Bt479 (board revision below 2) and LUT1 (revision 2 and up)

Also looked up as: Bt479 RAMDAC, LG1 colour map, Indigo Entry colour map, LUT1.

The 8-bit-index to RGB lookup that feeds the video output on the Entry board. Software reaches it only through the REX1 chip's
`RWDAC` port, with the register index in `CONFIGSEL` (see [REX1](../rex1/README.md#the-off-chip-ports)). Two variants exist,
told apart by the board revision byte the REX1 `WCLOCK` port reports (bits 2:0): below 2 the driver treats the part as a
Brooktree Bt479 (the shipped diagnostics print "Bt479 element ..."), 2 and above as the LSI Logic LUT1 (which the kernel
calls `lg2` in its tables; NetBSD calls the second board "LG2" and says the REX is the same chip family).

Grades follow [AGENTS.md](../../AGENTS.md). Sources: `lg1.a` members `light_init.o` (`initBt479`, `initLUT1`), `light_tp.o`
(`lg1_mapcolor`, `lg2_mapcolor`), `light.o` (`light_read_bt_colormaps`, `light_read_lut_colormaps`, `lightReadDisplay`), the
IP20 PROM 4.0.5D function at 0xbfc100e0 (and the helper it calls near 0xbfc0fb84), and the NetBSD sgimips `light.c` (public
driver). A photograph of an LG1 board shows a Brooktree-marked package ("Bt", established) and, separately, a package marked
`L1A6651 LUT1 REV A` (established): both appear on the board that the photo shows; which of the two a revision-below-2 board
actually populates is not settled by the photograph, so the board-revision rule above is the software's, not a hardware
fact (**inferred**). A legible photograph of a revision 0 or 1 board's colour-map package, or the Entry board's parts list, would settle it; none is held. The
model's revision switch follows the software rule, which is all shipped code can tell apart. The Bt479 data sheet is the part's entry (document L479001 Rev. E, marked preliminary, pages 4-481 to 4-499) in the 1991 Brooktree Product Databook, held in the Library;
cited below as the data sheet. It describes the part, so what it says is established for the part and inferred for this board.

## Port protocol

**Established.** Every transfer picks a register index in `CONFIGSEL` and stores the byte in `RWDAC` and then in its GO alias; reads
read the GO alias. The indices the shipped code uses:

| `CONFIGSEL` | Role (Bt479 variant) | Evidence |
|---|---|---|
| 0 | palette address, written before a run of palette bytes | `initBt479`, `lg1_mapcolor`: the index then three bytes through selector 1 |
| 1 | palette data: three consecutive bytes (red, green, blue) per entry; the address advances after the third | `initBt479` loops 256 times writing three bytes |
| 2 | pixel read mask, written 0xff (`initBt479` writes it before the palette; `lg1_mapcolor` after) | `initBt479`, `lg1_mapcolor` |
| 3 | read address; a write of 0 before a palette read | `light_read_bt_colormaps` |
| 6 | command: written after an index of 0x82 on selector 0 | below |

Index 4 and 5 are never used with the colour map by shipped code. Index 7 is not used at all.

**Reads.** The data sheet (Table 1 and the control-register text, pages 4-482, 4-483 and 4-485) lets the processor read the address register at any time without changing it (selects 0 and 3 are the part's write-mode and read-mode views of the one register), the pixel read mask directly (select 2), and a control register (select 6) at the address the address register holds, which then steps by one. Established for the part. On the Bt479 path shipped code never reads selects 0, 2 or 6: the kernel, PROM and the colour-map test read only select 1, and only the ide command that prints one chosen element (`rbt`) can read any index, printing the byte with no expected value. So these three read results are the part's behaviour, not established (inferred for the board). A model that returns 0 for a select 6 read on this variant departs from the data sheet; no shipped reader sees it. The LUT1 path does read select 6 (see [LUT1 variant](#lut1-variant-revision-2-and-up)). The X server blanks the Bt479 path by writing the pixel mask (select 2) as 0 or 0xff; it never reads it.

## Bank select (Bt479 variant)

Established as a sequence, role inferred. To change which of four 256-entry banks selectors 0 and 1 address, software writes
selector 0 with the value 0x82, then selector 6 with a bank value, then returns to selector 0 with the palette index.
`initBt479` writes the bank values 0x00 (the real palette), 0x10, 0x20 and 0x30 (each followed by 256 entries of zero); the
mapcolor routine writes 0x0f; the readback routine writes (bank << 4) | 0x0f for banks 0 to 3. The low nibble is the overlay read mask of command register 0 (0x0f enables
all four overlay inputs, 0x00 masks them off), see [command bits](command-bits.md#2-the-command-byte). The PROM's colour-set routine (0xbfc2d4e8) writes 0x0f on the Bt479 path, as `lg1_mapcolor` does; 0x3f is the mask `lg2_mapcolor` applies on the LUT1 path. On the LUT1 path the PROM writes (monitor flag | 2) to selector 6.

At the start of `initBt479` (before the palette) the first loop writes selector 0 = i then selector 6 = 0 for i in 0 to 0x7f (clears the 128 window-register addresses, **inferred** from the data sheet's address map in [command bits](command-bits.md); the data sheet is the only source for their role because shipped code never reads them back), then four writes in a row to selector 6 after selecting address
0x82: 0x00, then (monitor argument << 3) | 2, where the argument is 1 unless the monitor type (bits 5:3 of the `WCLOCK`
read) is 6 (then 0), then 0x00 twice. The four bytes are command registers 0 and 1 and the two flood registers; the data sheet's decode is on [command bits](command-bits.md).

The default palette is 256 entries of red, green, blue bytes taken from three consecutive 256-byte arrays in the driver's data
(red, then green, then blue at +0x100 and +0x200), with the entries on a repeating grayscale/colour-cube pattern; `initBt479`
and `initLUT1` both load it. The table is not reproduced here (the PROM carries its own, loaded by its colour routines).

## LUT1 variant (revision 2 and up)

Established as a sequence, role inferred. `initLUT1` selects index 6, stores one byte (2 if the monitor type is 6, otherwise 3)
through the GO alias only (this variant accepts the byte there without a prior SET store), then index 0 = 0, index 1 and writes
256 x 3 bytes. `lg2_mapcolor` reads index 6, masks it with 0x3f (clearing the top two bits, the bank), writes it back, sets the
index through selector 0, writes red, green, blue through selector 1 and 0xff to selector 2. `light_read_lut_colormaps` selects
bank n by writing (n << 6) | monitor flag | 2 to selector 6, then selector 3 = 0, then reads 0x300 bytes from selector 1.
So in this variant selector 6 bits 7:6 pick the bank and bit 1 is always set when reading. Selector 6 reads back what was written (established: `lg2_mapcolor` and the X server's `rexSetColor` and `rexBlankScreen` read it and write it back modified). The bits:

- **Bit 1, display enable: 0 blanks.** Established as the software's use. In the 6.5 `lg1mc.so`, `rexBlankScreen` (`0x5f18d6b8`) takes one flag for both variants: when it is set, the Bt479 path writes pixel mask 0 and the LUT1 path clears bit 1; when it is clear, they write mask 0xff and set bit 1.
- **Bit 0, sync on green.** Established as the software's use: 1 unless the monitor type is 6. The PROM library's LG1 init routine annotates that value as sync on green, and the ide colour-map test builds the bit from the same monitor-type test (**[source]**).
- **Bits 5:2.** **Unknown:** shipped code never sets them (`initLUT1` stores 2 or 3, the X server keeps bits 3:0 and supplies the bank in 7:6). The LSI Logic LUT1 data sheet would settle them; no copy is held.

The four banks, which program loads which, and the bank-select rule the model needs are on [Colour-map banks](banks.md).

## Power-on read-back test (PROM 4.0.5G, `0xbfc07660`)

The 4.0.5G PROM fills one colour-map bank with a byte and reads it back, as the last part of its Entry-board power-on test; the 4.0.5D image has no such code (no "Bt479 power on test failed" or "Error reading from" text). **Established** from the routine at `0xbfc07660`, read in full in the 4.0.5G image (070-8116-005), and from the loop that calls it at `0xbfc063ec` to `0xbfc06408`. The call order, what skips it and how a failure is reported are on the [REX1 page](../rex1/README.md#the-405g-power-on-test-code-reading-established-binary-405d-has-none).

- **Calls.** One call per pattern, map number 0, pattern 0x55 and then 0xaa (the loop adds 0x55 until it reaches 0xff). The routine returns the number of mismatched bytes, and the caller adds them up.
- **Control value.** It reads the board revision and monitor-type bytes that the probe stored in the PROM's board record. Revision below 2 (this page's Bt479): `CONFIGSEL` 0 and 0x82 to `RWDAC` and its GO alias, then the control value `(map << 4) | 0xf`, which is 0x0f for map 0. Revision 2 and up: no 0x82 step, and the control value is `(map << 6) | sync | 2` with `sync` = 1 unless the monitor type is 6.
- **Write.** `CONFIGSEL` 6: control value to `RWDAC` and the GO alias. `CONFIGSEL` 0: 0 to both (palette address 0). `CONFIGSEL` 1, then 256 times three SET and GO store pairs of the pattern byte (red, green and blue of one entry), so all 256 entries of the selected bank hold the pattern in all three channels.
- **Read-back.** Revision below 2: the 0x82 step again. `CONFIGSEL` 6: the same control value. `CONFIGSEL` 3: 0 to both (read address 0). `CONFIGSEL` 1, one GO read whose value is dropped (the `light_read_bt_colormaps` pattern), then 256 times a SET read and a GO read three times over. Only the GO read of each pair is kept: the SET read lands in the same byte and is overwritten. The 768 kept bytes are compared with the pattern as whole bytes (all 8 bits); each mismatch logs "Error reading from (red|green|blue) DAC address ..." at level 2 and counts one (not printed during the power-on dispatch, see the [call order](../rex1/README.md#the-405g-power-on-test-code-reading-established-binary-405d-has-none)).
- **What a model returns to pass.** Every one of the 768 GO reads must return the pattern byte written to the bank the control value selected (bank 0 for both writes and reads), so an 8-bit-wide palette store with the three-byte auto-increment of the write address, and a read address that starts at 0 after a write of 0 to `CONFIGSEL` 3. The SET reads are never compared. Because every entry holds the same byte, the test cannot tell addresses, the read pipeline's one-byte offset or an extra address step on a SET read apart: a model that is off by one entry still passes. It does fail a store narrower than 8 bits (0x55 and 0xaa are complementary) and a palette read that returns anything but the stored data.
- **State left behind.** Bank 0 holds 0xaa in every entry and the control byte is the value above; the test restores nothing, and the PROM's later colour set-up is what reloads the palette (**inferred**: the colour routines load tables and no code was seen reading the test's leftovers).

The ide diagnostic's full colour-map test (`btdactest` in the ide colour-map test, **[source]**) runs the data bytes 0, 0x55 and 0xaa over maps 0 to 3; the PROM runs map 0 with 0x55 and 0xaa only.

## Registers from the data sheet

All **established** for the part (data sheet pages 4-483 to 4-499); the board's use is inferred, see the grade notes in [command bits](command-bits.md).

- **Access.** Eight register selects (RS2:RS0), `CONFIGSEL` on this board, with the byte-wide data bus the `RWDAC` port provides. The address register is 8 bits plus two hidden bits that count red, green, blue modulo three; a write of the address register clears them, a read does not. A palette write is three bytes (red, green, blue), after the blue byte the 24-bit entry is stored and the address steps by one; a read is the same three bytes, the entry being copied to the output registers when the address is loaded and after each blue read. The address wraps from 0xff to 0x00.
- **Palette.** 1024 entries of 24 bits, in four segments of 256 chosen by command register 0 bits 7:4, plus 15 overlay colour registers and a flood colour reached through the overlay selects (RS 100, 101, 111).
- **Control registers** (RS 110, by address): windows 0 to 15 at 0x00 to 0x7f, command register 0 at 0x82, command register 1 at 0x83, flood registers at 0x84 and 0x85 (map in [command bits](command-bits.md#1-the-register-selects)). Each window has 12-bit x1, x2, y1 and y2 registers written low byte then high byte, with the four palette-select bits W3:W0 sharing the high bytes of x1 and x2.
- **Pixel read mask** (RS 010) is not reached through the address register: it is ANDed bit by bit with the eight pixel inputs.
- **Command register 0:** bits 7:4 palette segment (0000 to 0011; must be 0000 to reach the window registers), bits 3:0 overlay read mask. **Command register 1:** bits 7:6 with bit 0 the palette and window configuration, bit 5 test, bits 4:2 sync enable for blue, green, red, bit 1 8-bit (1) or 6-bit (0) colour, bit 0 windows mode.
- **Reserved addresses.** Writes are ignored; reads return invalid data. Window high-byte bits that are unused read back unknown (data sheet pages 4-493, 4-494).

## Reset state

**Established** (data sheet pages 4-493 to 4-497): the window registers, both command registers and the flood registers are "not initialized"; the data sheet gives no power-on value for them, for the palette RAM or for the address register. So no reset value exists to model: software must write them, which both the kernel and the PROM do before first use ([bring-up](#bring-up-sequence)). The pixel read mask has no stated power-on value either (**unknown**); `initBt479` and the PROM's set-up routine (4.0.5D, `0xbfc0fbc0`) both write it 0xff, so neither relies on one. The pins that fix mode are the 479/471* input (low makes the part a Bt471 with the control registers ignored) and SETUP (the blanking pedestal).

## Bring-up sequence

**Established [binary]** for what the code does, with the data sheet decode above. The kernel's `initBt479` does, in order: clear the window registers (address 0 to 0x7f, value 0); at address 0x82 write command register 0 = 0, command register 1 = `(arg << 3) | 2`, the flood registers = 0, 0; write the pixel read mask 0xff; load the default palette into segment 0 and zeros into segments 1 to 3; end at address 0x82 with segment 0 selected ([command bits](command-bits.md#2-the-command-byte), [banks](banks.md#the-access-bank)). Board revision 2 and up take the [LUT1 path](#lut1-variant-revision-2-and-up) instead.

## Byte order and width

The data bus is one byte wide with no byte-order choice: colour is always red, green, blue in that order, and each 12-bit window coordinate is written low byte first, then high byte; the x1 and x2 high bytes also carry the four palette-select bits (data sheet pages 4-482, 4-493 and 4-494). On this board each byte is one `RWDAC` store, taken from the byte lane the REX1 port defines ([the off-chip ports](../rex1/README.md#the-off-chip-ports)); 6-bit colour mode, selected by command register 1 bit 1, uses the low six data bits and zeros the top two on reads. The kernel selects 8-bit.

## Errors, timing and ordering

**Established** for the part (data sheet pages 4-482, 4-483, 4-493 to 4-499):

- The interface is asynchronous to the pixel clock. Palette and overlay transfers to the output registers happen between processor accesses, and the part holds the previous output colour while one is in progress (anti-sparkle), so a palette write during active video shows no flicker.
- The window, command and flood registers are transparent latches: writing them during active video can cause artefacts unless the data is stable for the whole write strobe, so they are written in vertical retrace. The part treats 2048 clocks of blank as vertical retrace.
- Read and write strobes should not be asserted together (data sheet page 4-499). Writes to reserved addresses are ignored.
- The board's read-then-discard sequence is the REX1 port's ([the off-chip ports](../rex1/README.md#the-off-chip-ports)); the part itself returns the first entry's red on the first read after the address is loaded, so a model of the part should not skip a byte.

**Inferred:** the discarded read is the REX1 port's one-deep read pipeline, not a colour-map behaviour. A GO read starts a read cycle on the part and returns what the previous cycle left in the port, so the discarded read does advance the part's read counter, and the byte it fetches (the first entry's red) comes back on the next GO read. The part needs no dummy read of its own: it copies the entry to its output registers when the address is loaded (data sheet page 4-482). The same discard precedes the VC1 bulk reads, where no colour map is involved ([RWVC1](../rex1/registers.md)), and the PROM library's LG1 init routine waits between a port's GO read and SET read, giving a REX read-interlock bug as the reason (**[source]**). A bus trace of the port, or the REX1 data sheet, would confirm it.

## Pixel path and windows

**Established** for the part (data sheet pages 4-484 to 4-492):

- Each clock the part latches eight pixel inputs (ANDed with the read mask), four overlay inputs (ANDed with the command register 0 mask), blank and sync, and outputs the 24-bit colour through three DACs, with composite sync and a 0 or 7.5 IRE pedestal. 6-bit and 8-bit data can be mixed; the 6-bit full-scale current is about 1.5 percent lower.
- **Normal mode** (command register 1 bit 0 clear): the 10-bit palette address is overlay inputs 3 and 2 (high) plus the pixel; overlay inputs 1 and 0 non-zero select overlay colour 1 to 3 instead (Table 5, page 4-488).
- **Windows mode** (bit 0 set): 16 rectangular windows by x1, x2, y1, y2, priority by window number (0 highest); the highest-priority window under the beam, with the pixel, addresses the palette: sixteen 4-bit palettes, sixteen 6-bit palettes or four 8-bit palettes (Table 4). Equal x1 and x2, or y1 and y2, means the window is not shown; a flood bit fills that window with the flood colour (used when moving a window). With no window covering the pixel, palette 0 (RAM `$000` to `$0FF`) is addressed by the pixel alone (data sheet page 4-484).
- Output levels follow RS-343A (75 ohm) or the PS/2 levels, set by the reference resistor and pedestal.

The kernel and X server use only normal mode with the pixel and the overlay mask enabled; windows mode and the overlay registers are never written by shipped code ([banks](banks.md#where-each-bank-is-used)). **Unknown:** how the board drives the overlay inputs; would be settled by the board schematic.

## Revisions and variants

The part is the Bt479 on board revisions below 2 and the LSI LUT1 on revision 2 and up (rule at the top of this page), with different control writes ([LUT1 variant](#lut1-variant-revision-2-and-up)). The data sheet is marked preliminary, revision E, and describes one revision. **Unknown:** differences between Bt479 silicon revisions, if any; would be settled by a later Brooktree data sheet or errata note. **Unknown:** the LUT1's behaviour beyond what shipped code uses ([LUT1 variant](#lut1-variant-revision-2-and-up)); would be settled by the LSI Logic LUT1 data sheet.

## Errata and driver workarounds

No errata are stated in the data sheet. Driver workarounds: none specific to the part were found in the kernel, PROM or X server; the discarded read before a readback ([banks](banks.md#the-access-bank)) belongs to the REX1 port protocol. **Unknown:** errata of the Bt479; would be settled by a later Brooktree data sheet or errata note.

## Wiring on the board

Seen in the code and the data sheet, **inferred** unless noted: `CONFIGSEL` carries RS2:RS0 (see [command bits](command-bits.md#1-the-register-selects)); the data bus is the `RWDAC` byte; the 479/471* pin is tied high (the control registers have an effect; the data sheet says the pin must not float, page 4-499). The pixel and overlay inputs, blank, sync and the clock come from the VC1 and the frame-buffer path ([VC1 display IDs](../vc1/did-xmap.md)); which board signal drives each is **unknown**, would be settled by the board schematic. Board position, slot and chip list: [LG1 board page](../../platforms/lg1/README.md#chips-on-the-board).

## qtest hooks

A register-contract test for a model can check: after `CONFIGSEL` 0 <- n, three writes to selector 1 and `CONFIGSEL` 3 <- n
with three reads from selector 1, the same bytes come back (inferred: this is what `light_read_bt_colormaps` assumes); a
GO read starts a read cycle and returns the byte the previous cycle fetched, while a SET read starts none and returns the last fetched byte (inferred from the dropped first GO read before every readback and the SET-then-GO pairs the PROM and ide test issue; see [the off-chip ports](../rex1/README.md#the-off-chip-ports)). So a GO read does replace the value the previous GO read latched; no shipped code reads the same component twice to test it.

## What NetBSD does

For the Bt479 NetBSD's `light.c` does not program the colour map at all; it relies on the PROM's tables and only changes the
VC1 SYS_CTL byte and fills the screen. A model that matches NetBSD therefore needs only `RWVC1`; the colour map matters for
the PROM console's visible colours and IRIX.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Registers from the data sheet](#registers-from-the-data-sheet) |
| reset values | [Reset state](#reset-state) |
| bring-up sequence | [Bring-up sequence](#bring-up-sequence) |
| interrupts | Not applicable: the part has no interrupt output (its only status output, SENSE*, reports a monitor load on the analog outputs) |
| DMA and descriptor formats | Not applicable: a byte-wide register-and-RAM slave with no DMA or descriptors |
| byte order | [Byte order and width](#byte-order-and-width) |
| error behaviour | [Errors, timing and ordering](#errors-timing-and-ordering) |
| timing and ordering | [Errors, timing and ordering](#errors-timing-and-ordering) |
| revision differences | [Revisions and variants](#revisions-and-variants) |
| software expectations (IRIX, PROM, Linux) | [Colour-map banks](banks.md#the-access-bank) |
| pixel formats and arithmetic | [Pixel path and windows](#pixel-path-and-windows) |
| algorithms | [Pixel path and windows](#pixel-path-and-windows) |
| errata and driver workarounds | [Errata and driver workarounds](#errata-and-driver-workarounds) |
| board wiring | [Wiring on the board](#wiring-on-the-board) |

Checklist: complete

## Cold read

Last read at 2891a34535bb on 2026-12-24: 3 gaps fixed, 4 hardware-only, 7 model approximations listed below. Partial: what bits 5:2 of the LUT1's selector-6 command byte do.

- Two address pointers: the model keeps separate write and read pointers; the data sheet has one address register with a read/write mode (page 4-483).
- Window registers at 0x00 to 0x7f are not stored; the model drops writes and reads zero (data sheet page 4-493).
- Windows mode, overlay and flood registers are not modelled; the display bank comes from the caller, not from overlay inputs OL3 and OL2.
- Command register 1 bits for 6-bit colour, sync enables and test mode are stored but not acted on.
- The pixel read mask starts at 0, so pixels show palette entry 0 until it is written; the data sheet gives no power-on value.
- Palette, control, address and bank state all start at zero; the data sheet gives no power-on values.
- LUT1 path: bits 7:6 pick the bank and the byte is stored; clearing bit 1 does not blank the output.
