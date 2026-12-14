# Bt479 on the Entry board: register selects and the command writes

Also looked up as: Bt479 RAMDAC, LG1 colour map, Indigo Entry colour map (the LSI LUT1 replaces it on board revision 2 and up).

The Bt479's register-select codes and the bytes `initBt479` sends to its control port, read against the Brooktree data sheet. The
port protocol, bank select and read-back test are on the [colour map page](README.md) and [banks](banks.md); the data sheet's own
register map is on the [colour map page](README.md#registers-from-the-data-sheet).

Grades follow [AGENTS.md](../../AGENTS.md). **[binary]** is read in the IRIX 6.5 `lg1.a` (checksum in
[irix-files.md](../../references/irix-files.md)), member `light_init.o`, byte offsets. **[data sheet]** is the Bt479 entry (document
L479001 Rev. E, marked preliminary) of the 1991 Brooktree Product Databook, pages 4-481 to 4-499, held in the Library. It describes the
part, not this board: that the board's wiring makes the part behave this way is **inferred** wherever a statement below rests on
both. **[public]** is OpenBSD `sys/arch/sgi/gio/grtworeg.h` (the sgi branch, last changed in commit `ae2439850d09`, file SHA-256
`507e1a8a...890c`), which names the same part on the Express board.

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| What are the Bt479 command bits on Entry? | The kernel stores four consecutive bytes after address 0x82: 0x00, the command byte `(arg << 3) \| 2`, 0x00, 0x00 (arg 1 for every monitor type except 6, giving 0x0a, or 0x02 for type 6), then the pixel read mask 0xff. The data sheet puts command register 0 at address 0x82, command register 1 at 0x83 and the two flood registers at 0x84 and 0x85, so the four bytes are those four registers in order. Command register 1 bit 3 is sync on green, bit 1 selects 8-bit rather than 6-bit colour and bit 0 selects windows mode; 0x0a is therefore 8-bit colour, sync on green, normal palette, and 0x02 is the same with no sync. | part behaviour established [data sheet]; board use inferred |
| Which register select does each `CONFIGSEL` value choose? | The value is the part's RS2:RS0 code: 0 write address, 1 palette data, 2 pixel read mask, 3 read address, 4 overlay write address, 5 overlay data, 6 control registers, 7 overlay read address. | codes established [data sheet], every use fits; the wiring of `CONFIGSEL` to RS inferred |

## Answer in brief

| Question | Answer | Grade |
|---|---|---|
| What are `CONFIGSEL` values 0 to 7 for the Bt479? | The eight register-select codes in Table 1 of the data sheet (page 4-485): 0 write address, 1 palette data, 2 pixel read mask, 3 read address, 4 overlay write address, 5 overlay data, 6 control registers, 7 overlay read address. Every use in the kernel and PROM fits; 4, 5 and 7 are never used. | inferred wiring |
| What command byte does the kernel send? | `(arg << 3) \| 2`, with arg 1 for every monitor type except 6 and 0 for type 6: 0x0a, or 0x02 for type 6. The LUT1 variant (`initLUT1`, `light_init.o` 0x19c to 0x208) branches on the argument and stores 3 for 1 and 2 for 0; it does not compute `arg \| 2`. | established [binary] |
| What does that byte do? | Command register 1 (data sheet pages 4-496 and 4-497): bit 3 is sync enable on green, bit 1 selects 8-bit colour data, bit 0 selects the 1024-colour palette (0) or windows mode (1). 0x0a is 8-bit, sync on green, normal palette mode; 0x02 is 8-bit, no sync. | part established [data sheet]; board use inferred |
| What are the four stores after address 0x82? | Command register 0 (0x00: palette segment 0, overlay read mask 0), command register 1 (the byte above), flood register low (0x00) and flood register high (0x00): no window is flooded. The address register steps by one after each control-register write, so the four writes land on four registers. | part established [data sheet]; the writes established [binary] |

## 1. The register selects

`CONFIGSEL` picks the Bt479 register for each `RWDAC` byte ([port protocol](README.md#port-protocol)). The assignments the shipped code
uses are 0 (address, written before a run of palette bytes), 1 (palette data), 2 (read mask), 3 (read address) and 6 (command).
**[data sheet]** Table 1 (page 4-485) assigns exactly these codes to the part's three select inputs: 000 address register in write
mode, 001 colour palette RAM, 010 pixel read mask, 011 address register in read mode, 100 overlay write address, 101 overlay
registers, 110 control registers, 111 overlay read address. **[public]** OpenBSD's `grtworeg.h` lists eight Bt479 registers at
offsets 0x00 to 0x1c in steps of four in that order. The `CONFIGSEL` value is therefore the RS code passed through unchanged;
**inferred** for the board, because no board document states the wiring.

The control registers (RS 110) are reached through the address register: write the address, then read or write bytes, and the address
advances after each byte (data sheet page 4-483). Their map (Table 2, page 4-486):

| Address | Register |
|---|---|
| 0x00 to 0x7f | windows 0 to 15, eight bytes each: x1 low, x1 high, x2 low, x2 high, y1 low, y1 high, y2 low, y2 high |
| 0x80, 0x81 | reserved |
| 0x82 | command register 0 |
| 0x83 | command register 1 |
| 0x84, 0x85 | flood register low (windows 0 to 7), high (windows 8 to 15) |

## 2. The command byte

**Where the argument comes from [binary].** `lightInit` (`light_init.o` 0xb64 to 0xc04) tests the monitor type (the byte at offset 43
of its board record, bits 5:3 of the `WCLOCK` read). For a board revision below 2 it calls `initBt479` with 1 in the delay slot,
except when the type is 6, where it calls it with 0 (0xb8c, 0xb94 and 0xbf4 to 0xbfc). For revision 2 and up it calls `initLUT1` the
same way (0xb74 to 0xbe8). **Established.**

**What `initBt479` does with it [binary].** It first writes address i and then 0 to the command port for i = 0 to 0x7f (0x22c to
0x254). It then sets the address to 0x82 (`CONFIGSEL` 0, `RWDAC` 0x82) and writes `CONFIGSEL` 6 four times with `RWDAC` 0x00,
`(arg << 3) | 2` (0x0a or 0x02), 0x00 and 0x00 (0x260 to 0x29c), and writes 0xff to the pixel mask. Only after that does it load
the 256 palette entries and the bank clears, and it ends with address 0x82 and one 0 (bank 0, 0x424 to 0x434). `initLUT1` branches on the argument and stores the constant 3 for
1 or 2 for 0 (0x19c to 0x208). **Established** for the stores. That the value 0x82 written with `CONFIGSEL` 0 is an address from which the four writes land on consecutive control registers is read from the data sheet, below.

**Reading the byte [data sheet].** Command register 1 (pages 4-496 and 4-497): bits 7:6 and bit 0 select the palette and window
configuration, bit 5 is a test enable, bits 4, 3 and 2 are the sync enables for blue, green and red, bit 1 selects 8-bit rather than 6-bit
colour data and bit 0 is the 1024-colour palette (0) or windows (1) select. In that layout 0x0a (bits 3 and 1) is sync on green with 8-bit
colour in the normal palette mode, and 0x02 is 8-bit colour with no sync. That fits the board: the driver writes 8-bit palette bytes, SGI
monitors take sync on green, and type 6 is the one monitor type with no sync on green. An earlier reading of this byte, from the
Bt475/Bt477 command register, is superseded: that part's register has a different layout.

**Why the four writes are four bytes [data sheet].** The address register steps by one after each control-register write, and addresses
0x82 to 0x85 are command register 0, command register 1 and the two flood registers. So 0x00 is command register 0, the command byte is
command register 1, and the two zero bytes clear the flood registers so that no window is filled with the flood colour. The loop that
precedes it, which stores 0 at each address from 0 to 0x7f, clears the eight bytes of each of the sixteen windows (the data sheet says those
registers are not initialised); a window with x1 equal to x2 is not displayed.

**Bank bytes [data sheet].** Command register 0 bits 7:4 pick which 256-entry quarter of the 1024-entry palette the processor reaches
(0000 for 0x000 to 0x0ff, then 0001, 0010 and 0011); they must be 0000 to reach the window registers. Bits 3:0 are the overlay read mask,
ANDed with the four overlay inputs before they select an overlay colour. So `(bank << 4) | 0x0f` is the bank with all four overlay inputs
enabled, and the kernel's start-up values 0x00 to 0x30 are the bank with the overlay inputs masked off.

## Unknown, with the routes tried

- Whether the board ties the part's 479/471* select pin high. With it low the control registers have no effect (data sheet page 4-483); the
  shipped code depends on them, so high is **inferred**. Would be settled by the board schematic, which is not held.
- How the displayed bank (as against the access bank above) reaches the part. In the normal 1024-colour mode the data sheet addresses the RAM
  with overlay inputs 3 and 2 as the two high address bits and the pixel as the low eight (Table 5, page 4-488), which would make the per-window
  bank two overlay pins. That the board wires the VC1's bank bits there is **inferred**, not read. Would be settled by the board schematic.
- The LUT1 that replaces the part on board revision 2 and up: no data sheet is held (searched by part number, `L1A6651`). Would be settled by the LSI Logic LUT1 data sheet, if it can be found.
