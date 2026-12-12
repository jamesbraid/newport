# CMAP: the Newport colour map

The two CMAP chips (CMAP0 and CMAP1) turn the 24 bits that XMAP9 sends them into the 24-bit RGB value the RAMDAC takes, through an 8K by 24 palette.
Labels as in [AGENTS.md](../../AGENTS.md): **established**, **inferred**, **unknown**. The second rating on a fact is the manual-page one (software
expectation for what drivers do; the rest are the same words).

## Which part

**Inferred.** The Library holds the Mosel Vitelic MS622424 data sheet, "High Performance 8K x 24 Bit CMOS Color Map", revision 1.0, January 1995, among
the Indy graphics documents (Mosel Vitelic MS622424 data sheet, Rev. 1.0, sha256
`fdce1e7522b4719206bf9c857285524cf7eb2a134c690b0629b7695e0f3d36d6`). The XMAP9 specification used is revision 2.1, 29 October 1993
(sha256 `01f286964acbf1a843483eaad0f4448221e686bc1ef5f7c76ef12bfc02fa64a1`) and the REX3 specification revision 1.0, 13 August 1993 (sha256
`9abe890d1a806ed67c26647e9b7ab309072d4d2a8faf2c75af52cc1530b33917`). No SGI document names the part number. It is taken as the Newport CMAP because it matches on four points that
are independent of each other:

- XMAP9 specification rev. 2.1 (29 October 1993), section 3.1: Newport "supports an 8K color map" with a 13-bit address, the upper 11 bits of the
  24-bit output ignored in colour-index mode; the data sheet's colour-index mode uses `PIXIN0` to `PIXIN12` and ignores the rest.
- The XMAP9 output carries a two-bit tag (`Pix_Tag_Out[1:0]`, "refer to CMAP spec") with 00 for colour index and 01, 10, 11 for three RGB maps;
  the data sheet's `PIX.RGB1:0` pins select colour index or one of three RGB maps in exactly that coding.
- The data sheet's revision register (selected by `CONFIGSEL` = 6) puts three revision bits in bits 2:0 and the four board-revision strap pins in
  bits 7:4; the PROM and kernel read "display bus address 2, register 6" for the revision and board revision (see the
  [Newport board page](../../platforms/newport/README.md)).
- The data sheet says two of the parts side by side serve a 1280 by 1024 display, and Newport has two (CMAP0 and CMAP1 in the REX3 DCBADDR table).

## How the map is addressed (established for the part; inferred that it is the board's)

MS622424 data sheet, Rev. 1.0 January 1995, pp. 8-1 to 8-7:

- **Colour-index mode** (`PIX.RGB1:0` = 00): the low 13 bits of the 24-bit pixel input (`PIXIN12:0`) address the 8K map; the upper bits are
  ignored. The output is the 24-bit entry (red in bits 7:0, green 15:8, blue 23:16 of `POUT`).
- **RGB mode** (`PIX.RGB1:0` = 01, 10 or 11): the three bytes of the pixel input are three separate lookups. `PIXIN7:0` is the red channel,
  `PIXIN15:8` green and `PIXIN23:16` blue, and each 8-bit value gets a five-bit prefix to make the 13-bit address: 11101 for tag 01, 11110 for
  tag 10 and 11111 for tag 11. So the three RGB ramps (maps 0, 1 and 2 of XMAP9's `Pix_Mode`) are the 256-entry blocks at `0x1D00`, `0x1E00` and
  `0x1F00` (13-bit addresses), and each channel's lookup returns that channel's output byte: the part holds three 8K by 8 memories, one per
  output byte, and the data sheet's text says the three input bytes "address a red, green, or blue color value, respectively". The data sheet
  describes this use as gamma correction through one of three tables. A colour-index entry is the same three memories read at the same 13-bit
  address, which is why a colour-index load and an RGB-ramp load use one address space.
- **Window-id and per-window modes** are not the CMAP's: XMAP9 turns each window's mode word (pixel size, `MSB_CMAP[4:0]`, `Pix_Mode`) into the 13-bit
  address or the RGB tag before the CMAP sees it (see [XMAP9](../xmap9/README.md)); the CMAP has no window-id input. The only state of its own that
  affects a pixel is the map contents and the tag.
- **The tag latches with the pixel** on the rising edge of the clock; so does the video timing path (`PIPE.IN` to `PIPE.OUT` through the same pipeline).

## Host access

Through the display control bus: REX3 `DCBADDR` 1 writes both parts at once (write only), 2 reaches CMAP0 and 3 CMAP1 (REX3 specification, DCB
section 3.13, Table 25). The register select on the bus is the data sheet's `CONFIGSEL`:

| `CONFIGSEL` | Write | Read |
|---|---|---|
| 0 | address register low | address register low |
| 1 | address register high (bits 4:0 used) | address register high (bits 4:0, upper bits read zero) |
| 2 | colour palette buffer: red, green, then blue (the blue write moves the triple into the write FIFO and advances the address) | the same three reads in order |
| 3 | command register | command register |
| 4 | invalid | status register |
| 5 | invalid | colour buffer register (red, then green: recovers a half-written triple) |
| 6 | invalid | revision register |
| 7 | start a palette read | end a palette read |

- The address and an internal red/green/blue counter reset on any write to the address register; the address increments after each blue.
- Palette writes go through a 64-entry FIFO that drains only during blanking (`CBLANKB`); writing a full FIFO forces four entries out and may
  disturb the picture, and the output holds the last valid pixel's value meanwhile. A palette read must be bracketed by `CONFIGSEL` 7 and
  needs the FIFO empty (status bit 2 low means empty).
- Status: bits 1:0 the colour counter, bit 2 FIFO empty (low), bit 3 half or almost full (programmable, active low), bit 4 full (low).
- Command: bits 1:0 gate the two pipeline inputs (reset to 1), bits 3:2 force the other two high (reset to 0), bit 4 chooses the half-full or
  almost-full flag. Reset clears the address, status and colour buffer and empties the FIFO.
- **Command values 7 and 3 (the values cursor and ramp loads store).** Value 3 sets bits 1:0 and clears the rest, which is the register's own
  reset state: both pipeline inputs pass, nothing is forced, and bit 4 clear selects the half-full flag. Value 7 adds bit 2, which forces
  `PIPE.OUT2` high whatever `PIPE.IN2` carries. So a load that stores 7 first and 3 afterwards masks one timing signal during the load and
  restores the reset state after. **Established** for the part's register. Which video timing signal Newport wires to `PIPE.IN2` is not stated
  (the data sheet names `CBLANKB` and `CSYNCB` as examples of the signals the pipe carries); the earlier note that 7 disables composite blanking
  fits that reading and is **inferred**.
- Revision: bits 2:0 the mask-programmed chip revision, bit 3 reserved, bits 7:4 the board-revision pins. The PROM reads "board revision" in
  bits 6:4 and treats bit 7 as an 8-bit-board flag when the board revision field is above 1: bit 7 is then the fourth strap pin, wired by the board
  (inferred; the data sheet calls the four pins board revision).

## What the stock Indy PROM does

**Established** (IP24 PROM 5.3 Rev B10; details and addresses in [the PROM bring-up](../../platforms/newport/prom-bringup.md)). It reads CMAP0 CRS 6 for the revisions and CMAP1 CRS 6 bits 7:4 as the monitor ID, then loads three identity ramps at `0x1D00` to `0x1FFF` with a command of 7 before and 3 after each entry. Every 32 entries it reads CMAP0 CRS 4 and waits for bit 3 to be set, which fits the FIFO half-full flag above (**inferred**), and it runs only after the VC2's video timing is enabled. The cursor entries `0x1CE0` to `0x1CE2` are loaded last, black, red and white.

## Not covered

The RAMDAC behind the CMAP (display bus address 7) is a Brooktree Bt445 (a scanned 78-page data sheet is in the Library; it was only skimmed for
this page and is not transcribed). Its gamma-bypass and clocking modes are not described here.
