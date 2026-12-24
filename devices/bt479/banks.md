# Colour-map banks on the Entry board (Bt479 variant)

Also looked up as: Bt479 RAMDAC, LG1 colour map, Indigo Entry colour map (the LSI LUT1 replaces it on board revision 2 and up).

How IRIX 5.3 loads and reads the colour map's four banks, what lives in each, and what a model has to keep. The access protocol
for a single palette entry is on the [colour map page](README.md); which bank a pixel is displayed through is decided by the VC1 and is
on [VC1: display IDs and the mode table](../vc1/did-xmap.md).

Grades and tags follow [AGENTS.md](../../AGENTS.md) and the note on the [display ID page](../vc1/did-xmap.md): **[binary]** is read in a
shipped object with function and address, **[hdr]** is a name or value from the shipped `sys/lg1hw.h`, **[inferred]** gives its basis.
Kernel addresses are byte offsets into the named member of the IRIX 5.3 `IP20boot/lg1.a`; X server addresses are virtual
addresses in the 5.3 `lg1mc.so`. The Bt479 data sheet is the part's entry (L479001 Rev. E) in the 1991 Brooktree
Product Databook, pages 4-481 to 4-499, held in the Library; what it says about the palette and control registers is established for the
part and inferred for this board. The public OpenBSD `grtwo.c` and `grtworeg.h` use the Bt479 only on the Express board through a different interface.

## Quick answers

| Question | Answer | Grade |
|---|---|---|
| What do the four banks mean for the video output, and how do the pixel and window ID choose one? | Four 256-entry palettes behind one 1024-entry store: bank 0 holds the third distinct 8-plane colour map, bank 1 the default map (a grey ramp after server start), bank 2 the second map, bank 3 the pop-up and overlay maps and the cursor colours. The bank is per window: the X server writes a 16-bit mode word per display ID, bits 3:2 being the bank and bits 7:4 an index offset (0x30 or 0x40 for two bank-3 maps); the VC1 reads the display-ID tables while scanning and hands the bank and offset to the colour map beside the pixel value. In steps: the scanline's line record gives the pixel's 5-bit display ID by x position; the mode word at 2 x ID gives the bank (bits 3:2) and the offset nibble (bits 7:4, 0x30 or 0x40 for two maps); the colour-map entry shown is `bank`, index `pixel + offset` (the X server writes entries at exactly that index). Whether the chip adds or ORs the offset is unknown, because the shipped table cannot tell the two apart. [Where each bank is used](#where-each-bank-is-used), [VC1 display IDs](../vc1/did-xmap.md#summary) | software writes established; the chip's use inferred |
| What do the low nibble bits of the selector-6 value mean (0xf on loads, 0x0 on clears)? | They are the overlay read mask of command register 0 (data sheet page 4-495): each bit is ANDed with one of the four overlay inputs before the inputs select an overlay colour, so 0xf leaves the overlay inputs enabled and 0x0 masks them off. Bits 7:4 of the same register select which 256-entry quarter of the 1024-entry palette the processor reaches, which is the access bank. The diagnostic that reads back with the same value is consistent (the mask does not affect palette reads). A model accepts palette writes whatever the nibble holds and uses bits 7:4 for the access bank; whether the board drives the overlay inputs is not known. | part established [data sheet]; board use inferred |

## The access bank

- **Established (the sequence programs use).** To address bank n the program writes selector 0 with 0x82, then selector 6 with `(n << 4) | 0x0f`, then selector
  0 with the first palette index and streams red, green, blue bytes through selector 1 (the index advances after every third byte).
  Banks 0 to 3 give selector-6 bytes 0x0f, 0x1f, 0x2f, 0x3f. Read from `rexSetColor` (0x5e31951c, bank 0 only), `rexStoreNormalColors`
  (0x5e306eb8, `(bank << 4) | 0x0f` with the bank taken from the hardware-map table), `rexStorePupColors` (0x5e306588, bank 3), the
  cursor colour routine at 0x5e308640 (bank 3), X `bt479Init` (0x5e31b308, all four banks in turn and a final 0x0f), and the kernel's
  `light_read_bt_colormaps` (`light.o` +0x16bc, reads bank n by `(n << 4) | 0x0f`, then selector 0 = 0x82 again, then selector 3 = 0,
  selects selector 1, makes one read of the GO alias whose value it discards (+0x68), and then reads 768 bytes through the GO alias, for
  n = 0 to 3; **established** for the sequence. The discarded read is the REX1 port's one-deep read pipeline, the same as for VC1 ([RWVC1](../rex1/registers.md)), **inferred**; the part itself returns the first entry on the first read after the address is loaded, so a model must latch the byte the discarded read fetches and return it on the next GO read; one that hands it to the discarded read
  gives the kernel's readback a byte stream shifted by one). The kernel's own `initBt479` (`light_init.o` +0x25c) uses 0x00, 0x10, 0x20, 0x30
  (no low nibble) and clears banks 1 to 3 to zero.
- **Established** (X `bt479Init`, whole store sequence traced): after the 128-address clear loop the X server writes address 0x82 with
  selector-6 byte 0x0f, address 0x84 with two selector-6 bytes 0x00, 0x00, the pixel mask 0xff through selector 2, then the four banks
  in turn, ending with 0x82 / 0x0f. Contents the server leaves: banks 0, 2 and 3 all zero, bank 1 a grey ramp (entry i is i, i, i; 256 entries;
  0x5e31b424 to 0x5e31b454), each written after its own 0x82 / `(bank << 4) | 0x0f` pair (0x5e31b39c to 0x5e31b4dc). The kernel's `initBt479` writes 0x82 followed by four consecutive selector-6 bytes (0x00,
  `(monitor argument << 3) | 2`, 0x00, 0x00). **Inferred**: addresses 0x82 to 0x85 are four control registers, each selector-6 write
  stores into the one the address register names and then advances the address, so the server's second write (0x84) leaves the
  monitor-dependent byte at 0x83 alone. The model must therefore treat a selector-6 write as "control register at address register",
  not as "set bank" unconditionally.
- **Established for the part** (data sheet page 4-495: command register 0 bits 7:4 pick the palette segment the MPU reaches, with 0000 to 0011 defined), so bits 5:4 of control register 0x82 pick the bank that selectors 0, 1 and 3 reach (the access bank); the board's use is **inferred**. The readback
  routine depends on it. `bt479Init` ends on bank 0; the normal-map install and store routines leave the bank they wrote selected, `rexSetColor` selects bank 0 itself, and the pop-up pair and the cursor colour routine write 0x0f back
  ([install page](../../platforms/lg1/colormap-install.md#the-palette-load-rexinstallnormalmap-and-rexstorenormalcolors-binary-established)). **Inferred** that it is not the bank
  being displayed: the server loads banks 1 to 3 while windows that use bank 0 are on screen, and no write order can keep both
  correct if one global field chose both. The low nibble: every user but one writes 0xf (PROM, X server, kernel `lg1_mapcolor` and readback, and the ide palette test, which writes and reads
  back the same `(bank << 4) | 0xf` value, **[source]** the ide colour-map test); only the kernel's `initBt479` writes 0x0 (and 0x10, 0x20, 0x30
  for its bank clears); it runs at boot from `gfxinit`'s initialize request ([gfxinit](../../platforms/lg1/gfxinit.md)), before the X server's own 0xf loads. The LUT1 test path uses
  `(bank << 6) | sync | 2`, where the diagnostic's own variable `sync` is "monitor type is not 6", so the nibble there is a sync flag
  and a constant 2; the LG1 path carries its monitor/sync byte at address 0x83 instead (`(argument << 3) | 2`). The nibble is therefore
  not a read-only mask or a write enable: it is the overlay read mask of command register 0 (data sheet page 4-495).
  A model should accept palette writes whatever the nibble holds and use only bits 5:4 for the bank.
- On the LSI LUT1 variant (board revision 2 and up) the same bank sits in selector 6 bits 7:6 with no 0x82 step: rexStoreNormalColors
  (0x5e3070a4) ORs `bank << 6` into the low nibble it read back, and the cursor colour routine ORs 0xc0.

Model rule: keep `bank[4][256][3]`; remember the access bank from selector-6 writes made while the address register is 0x82 (bits 5:4),
and select it for palette writes, reads and the read address until the next such write. The data sheet gives command register 0 (which holds the bank bits) no power-on value (README, Reset state), so any reset bank is a choice, not a fact; 0 is the value the init writes first (inferred).

## Where each bank is used

All **established** from the X server functions named, except where marked.

| Bank | Index range written | Written by | What it is |
|---|---|---|---|
| 0 | 0 to 255 (8-bit visual: the loop bound is the colour map's cell count, 256 for the 8-bit visual; see the count note below) | `rexInstallNormalMap`, `rexStoreNormalColors`, `rexSetColor`, `bt479Init` | hardware map 0 (the third distinct 8-plane colour map installed, [install order](../../platforms/lg1/colormap-install.md#which-hardware-map-a-colour-map-gets-nfbinstallhwcolormap-binary-established)) |
| 1 | 0 to 255 | `rexInstallNormalMap`, `rexStoreNormalColors` | hardware map 1 (the default colour map on a fresh server) |
| 2 | 0 to 255 | `rexInstallNormalMap`, `rexStoreNormalColors` | hardware map 2 (the second distinct colour map) |
| 3 | 0x10 up: 16 pop-up colours (pixel + 0x10) | `rexStorePupColors` (0x5e306588, address `pixel + 16`, bank 3) | the 2-plane pop-up visual's map, hardware map 3 |
| 3 | 0x21, 0x22, 0x23 | cursor colour routine (0x5e308640) | hardware cursor colours, see [cursor](../vc1/cursor.md) |
| 3 | pixel + 0x30 and pixel + 0x40 | `rexStoreNormalColors`, hardware maps 5 and 6 (table byte 0x33 and 0x43) | two further bank 3 maps; hardware map 4 (byte 0x03) is the same with offset 0, 4-plane visuals |

The hardware-map byte table is on the [display ID page](../vc1/did-xmap.md#initial-entries). **Count note.** The 6.5 `lg1mc.so` `rexInstallNormalMap` (`0x5f12de68`, whole 8-bit path read) loops over the colour map's cell count (a half-word of the visual record; 256 for the 8-bit visual), sets the address register to the cell index and writes one red, green, blue triple. For the dynamic classes (grey scale and pseudo-colour) it skips a cell whose in-use flag is clear; for the static classes it writes every cell. So the number of triples in banks 0 to 2 is 256 minus the cells not in use, and a count of 255 in an emulator trace is consistent with one unused cell (established as the loop structure; which cell the trace left out is unknown). Bank 3 gets 34 writes only from the pop-up and cursor writers, which address 0x10 to 0x1f, 0x21 to 0x23 and, for hardware maps 5 and 6, 0x30 or 0x40 plus the pixel; that count was not re-derived here.

Index: the store routines write `pixel + offset`, with `offset` the high nibble of the hardware-map byte (0 for hardware maps 0 to 4,
0x30 or 0x40 for maps 5 and 6), and the pop-up routine adds a fixed 0x10 (hardware map 3, which the tables give the display ID index 32, one past the 32-entry mode table, so
it has no mode word of its own; [install page](../../platforms/lg1/colormap-install.md#3-choosing-a-windows-display-id-and-mode-word)). So a model that indexes the palette by pixel alone is wrong for those windows. Applying the mode word's bits 7:4 (display
ID page) fixes maps 5 and 6. For the pop-up map it is **unknown** whether the pixel is 4 bits wide with the 0x10 supplied by the chip
or by a plane group (`AUX2` bits 31:29 = 2 is the overlay plane group [hdr]), or whether the hardware adds a fixed 0x10 for bit-0 mode
words.

## Why a bank-0-only model looks wrong

- The server gives 8-plane colour maps hardware maps 1, 2, 0 in turn, so the default X colour map (4Sight reserved colours) is in bank 1,
  the next private map in bank 2 and a third in bank 0 ([install page](../../platforms/lg1/colormap-install.md)); bank 0 is not the
  default map's. A model that shows bank 0 for every window shows the pixel values of bank 1 and 2 windows through whatever bank 0
  holds (the kernel's palette), so colours are wrong. **Inferred** (no run was read; this is the consequence of the tables above).
- Black root and blank icons are the same cause: pixels in a window whose map is in bank 1, 2 or 3 index entries that bank 0 either
  does not hold or holds as black (the kernel writes zeros to banks 1 to 3 before the server loads them). **Inferred.**
- Writing the banks correctly (the access-bank rule above) and displaying them through the per-window mode word are two fixes; the
  first alone makes `light_read_bt_colormaps` return the right bytes and changes nothing on screen.

## qtest hooks

- Write 0x82 to selector 0, 0x1f to selector 6, index 5 to selector 0 and bytes 1, 2, 3 to selector 1; then 0x82, 0x0f, and
  index 5 with three bytes 9, 9, 9. Read back bank 1 (0x82, 0x1f, selector 3 = 5, three reads) and bank 0: 1, 2, 3 and 9, 9, 9. The
  kernel's readback adds one discarded read before the data (see above), so a test of that exact sequence is a test of the model's choice, not of the part.
- A selector-6 write with the address register at 0x84 must not change the access bank.
- The access bank after reset is unspecified by the data sheet (see above); 0 is inferred. The pixel read mask (selector 2) is whatever the program writes; no shipped code reads it.

## Open

- Which pins carry the displayed bank. The part has one 1024-entry palette; in its normal mode overlay inputs 3 and 2 are the two high
  address bits and the pixel the low eight (data sheet Table 5, page 4-488), so the four banks are native and the per-window bank would
  be those two overlay inputs. That the board wires the VC1's bank bits there is inferred, not read; would be settled by the board schematic.
- How pop-up pixels reach bank 3 entries 0x10 and up (above). Which bank-3 entries the X server writes, and the plane group code, are on [overlay planes and bank 3](../../platforms/lg1/desktop-and-overlays.md#dids-6-to-8-and-bank-3).
