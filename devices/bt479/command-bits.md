# Bt479 on the Entry board: register selects and the command writes

Also looked up as: Bt479 RAMDAC, LG1 colour map, Indigo Entry colour map (the LSI LUT1 replaces it on board revision 2 and up).

What can be said about the Bt479's register-select codes and the bytes `initBt479` sends to its control port, without a Bt479 data
sheet. The port protocol, bank select and read-back test are on the [colour map page](README.md) and [banks](banks.md); this page
adds the fit with the Brooktree family's published register map and a reading of the monitor-dependent command byte.

Grades follow [AGENTS.md](../../AGENTS.md). **[binary]** is read in the IRIX 6.5 `lg1.a` (checksum in
[irix-files.md](../../references/irix-files.md)), member `light_init.o`, byte offsets. **[sibling]** is the published Brooktree
Bt475/Bt477 data sheet (SHA-256 `4716b4436620b58e884aceaff6b1329f2fec5bd7e5bb088a800f4b4846b92b5c`, held in the gr2 repository,
Table 1 and the command register pages), a different part of the same family: it can confirm a reading but supplies no Bt479 fact. **[public]**
is OpenBSD `sys/arch/sgi/gio/grtworeg.h` (the sgi branch, last changed in commit `ae2439850d09`, file SHA-256 `507e1a8a...890c`),
which names the same part on the Express board. No Bt479 data sheet is held: the Library holds none (searched by part number and by
maker, 2026-11-29).

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| What are the Bt479 command bits on Entry? | The kernel stores four consecutive bytes after address 0x82: 0x00, the command byte `(arg << 3) \| 2`, 0x00, 0x00 (arg 1 for every monitor type except 6, giving 0x0a, or 0x02 for type 6), then the pixel read mask 0xff. Read against the published Bt475/Bt477 command register, 0x0a is 8-bit palette data with sync on green and 0x02 is 8-bit with no sync. The video diagnostic's header calls address 0x82 "command register 0". The meaning of each bit of the Bt479's own bytes is unknown; the data sheet is the Bt479 section (page 4-481) of the 1991 Brooktree Product Databook, which the Library does not hold. | bytes established; bit meanings inferred from a sibling part, unknown for the Bt479 |
| Which register select does each `CONFIGSEL` value choose? | 0 write address, 1 palette data, 2 pixel read mask, 3 read address, 4, 5 and 7 overlay (never used), 6 command; see the table below. | inferred |

## Answer in brief

| Question | Answer | Grade |
|---|---|---|
| What are `CONFIGSEL` values 0 to 7 for the Bt479? | The eight register-select codes (RS2:RS0) of the Bt47x family: 0 write address, 1 palette data, 2 pixel read mask, 3 read address, 4 overlay write address, 5 overlay data, 6 command, 7 overlay read address. Every use in the kernel and PROM fits; 4, 5 and 7 are never used. | inferred |
| What command byte does the kernel send? | `(arg << 3) \| 2`, with arg 1 for every monitor type except 6 and 0 for type 6: 0x0a, or 0x02 for type 6. The LUT1 variant (`initLUT1`, `light_init.o` 0x19c to 0x208) branches on the argument and stores 3 for 1 and 2 for 0; it does not compute `arg \| 2`. | established |
| What does that byte do? | Read against the Bt475/Bt477 command register it is "8-bit palette data, with sync on green" (0x0a) or "8-bit, no sync" (0x02). Whether the Bt479 has the same register is not shown. | inferred |
| What are the four stores after address 0x82? | Four consecutive writes to the command port after the address register is set to 0x82: 0x00, the command byte, 0x00, 0x00. They address four different bytes starting at 0x82, with the address advancing after each write. | inferred |

## 1. The register selects

`CONFIGSEL` picks the Bt479 register for each `RWDAC` byte ([port protocol](README.md#port-protocol)). The assignments the shipped code
uses are 0 (address, written before a run of palette bytes), 1 (palette data), 2 (read mask), 3 (read address) and 6 (command).
**[sibling]** Table 1 of the Bt475/Bt477 data sheet assigns exactly these codes to the part's three select inputs: 000 address
register in write mode, 001 palette data, 010 pixel read mask, 011 address register in read mode, 100 overlay write address,
101 overlay data, 110 command register, 111 overlay read address. **[public]** OpenBSD's `grtworeg.h` lists eight Bt479 registers
at offsets 0x00 to 0x1c in steps of four (write address, colour-map data, mask, read address, overlay write address, overlay data,
control, overlay read address), the same eight in the same order. Three independent orderings agree, so the `CONFIGSEL` value is
read as the register-select code passed through unchanged. **Inferred**: nothing shipped states it, and no Bt479 data sheet confirms the
Bt479 follows the family.

## 2. The command byte

**Where the argument comes from [binary].** `lightInit` (`light_init.o` 0xb64 to 0xc04) tests the monitor type (the byte at offset 43
of its board record, bits 5:3 of the `WCLOCK` read). For a board revision below 2 it calls `initBt479` with 1 in the delay slot,
except when the type is 6, where it calls it with 0 (0xb8c, 0xb94 and 0xbf4 to 0xbfc). For revision 2 and up it calls `initLUT1` the
same way (0xb74 to 0xbe8). **Established.**

**What `initBt479` does with it [binary].** It first writes address i and then 0 to the command port for i = 0 to 0x7f (0x22c to
0x254). It then sets the address to 0x82 (`CONFIGSEL` 0, `RWDAC` 0x82) and writes `CONFIGSEL` 6 four times with `RWDAC` 0x00,
`(arg << 3) | 2` (0x0a or 0x02), 0x00 and 0x00 (0x260 to 0x29c), and writes 0xff to the pixel mask. Only after that does it load
the 256 palette entries and the bank clears, and it ends with address 0x82 and one 0 (bank 0, 0x424 to 0x434). `initLUT1` branches on the argument and stores the constant 3 for
1 or 2 for 0 (0x19c to 0x208). **Established** for the stores. That the value 0x82 written with `CONFIGSEL` 0 is an address, and that the four
writes land on consecutive bytes from it, is not shown by the code: **inferred**, as below.

**Reading the byte [sibling].** The Bt475/Bt477 command register has bit 6 reserved (must be 1), bit 5 setup select, bits 4, 3 and 2 sync
enable for blue, green and red, bit 1 the 6-bit or 8-bit select (Bt477 only) and bit 0 sleep. In that layout 0x0a is "sync on green, 8-bit
data" and 0x02 is "8-bit data, no sync". That fits the board: the driver writes 8-bit palette bytes, SGI monitors take sync on green, and
type 6 is the one monitor type whose value differs by a single sync-enable bit in both variants (bit 3 here, bit 0 on the LUT1). It is **inferred** because
the register with bit 6 reserved-high is not the one written: 0x0a has bit 6 clear, so either the Bt479's register differs from the
Bt475/Bt477's or the byte is another register's.

**Why the four writes are four bytes [inferred].** If all four writes landed on one register, the two zero writes after the command
byte would erase it and the driver's monitor test would have no effect. The other uses of address 0x82 write one byte, the bank value
`(bank << 4) | 0x0f` ([banks](banks.md)), and then return to address 0. So the reading is that 0x82 addresses a block of
extended control bytes: byte 0x82 holds the bank, the next holds the command byte, and the address advances after each write as it
does for palette data. The Bt475/Bt477 data sheet has no address 0x82 (no extended registers), so this layout belongs to the Bt479
alone and rests only on the write order.

## Unknown, with the routes tried

- The meaning of each bit of the bytes at 0x82 and the three after it, the low nibble 0x0f of the bank byte, and whether the 128 stores
  of the address and 0 that precede the command sequence clear anything. Routes tried: `initBt479`, `lg1_mapcolor`, the colour-map read
  routines, both PROMs, the Bt475/Bt477 data sheet, OpenBSD (names only; no Express code writes the control register of a Bt479), the Library by
  part number and maker. Next: a Bt479 data sheet, if it can be found outside the Library.
