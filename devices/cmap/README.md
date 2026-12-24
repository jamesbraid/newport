# CMAP: the Newport colour map

Also looked up as: Newport colour map, CMAP0 and CMAP1, NG1 colour map, the Mosel Vitelic MS622424 8K by 24 colour map, Newport palette and gamma ramps, Newport LUT.

The two CMAP chips (CMAP0 and CMAP1) turn the 24 bits that XMAP9 sends them into the 24-bit RGB value the RAMDAC takes, through an 8K by 24 palette.
Labels as in [AGENTS.md](../../AGENTS.md): **established**, **inferred** or **unknown**. The second rating on a fact is the manual-page one (established for what drivers do; the rest are the same words).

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

A legible photograph of a CMAP package or the board's parts list, or an SGI document that names the part, would confirm the identity; none is held. The IRIX diagnostic's chip labels are the board's reference designators U5 (CMAP0) and U8 (CMAP1), which a parts list would match. The labels are **established** from the chip-name strings in the IRIX 6.5.7 `ide` Newport diagnostic source; that they are the board's reference designators is **inferred** from their form.

## How the map is addressed (established for the part; inferred that it is the board's)

MS622424 data sheet, Rev. 1.0 January 1995, pp. 8-1 to 8-7:

- **Colour-index mode** (`PIX.RGB1:0` = 00): the low 13 bits of the 24-bit pixel input (`PIXIN12:0`) address the 8K map; the upper bits are
  ignored. The output is the 24-bit entry (red in bits 7:0, green 15:8, blue 23:16 of `POUT`).
- **RGB mode** (`PIX.RGB1:0` = 01, 10 or 11): the three bytes of the pixel input are three separate lookups. `PIXIN7:0` is the red channel,
  `PIXIN15:8` green and `PIXIN23:16` blue, and each 8-bit value gets a five-bit prefix to make the 13-bit address: 11101 for tag 01, 11110 for
  tag 10 and 11111 for tag 11. So the three RGB ramps (maps 0, 1 and 2 of XMAP9's `Pix_Mode`) are the 256-entry blocks at `0x1D00`, `0x1E00` and
  `0x1F00` (13-bit addresses), and each channel's lookup returns that channel's output byte: the part holds three 8K by 8 memories (data sheet p. 8-1), one per
  output byte, and the data sheet's text says the three input bytes "address a red, green, or blue color value, respectively". The data sheet
  describes this use as gamma correction through one of three tables. In colour-index mode the same three memories are read at one 13-bit
  address (p. 8-1), which is why a colour-index load and an RGB-ramp load use one address space.
- **Window-id and per-window modes** are not the CMAP's: XMAP9 turns each window's mode word (pixel size, `MSB_CMAP[4:0]`, `Pix_Mode`) into the 13-bit
  address or the RGB tag before the CMAP sees it (see [XMAP9](../xmap9/README.md)); the CMAP has no window-id input (data sheet pin configuration and descriptions, pp. 8-5 to 8-7). The only state of its own that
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
  disturb the picture, and the output holds the last valid pixel's value meanwhile. A palette read is bracketed by `CONFIGSEL` 7, and the data sheet says it should not start while the FIFO is not empty
  (status bit 2 low means empty; pp. 8-2 and 8-4).
- Status: bits 1:0 the colour counter, bit 2 FIFO empty (low), bit 3 half or almost full (programmable, active low), bit 4 full (low).
- Command: bits 1:0 gate the two pipeline inputs (reset to 1), bits 3:2 force the other two high (reset to 0), bit 4 chooses the half-full or
  almost-full flag. Reset clears the address, status and colour buffer and empties the FIFO.
- **Command values 7 and 3 (the values cursor and ramp loads store).** Value 3 sets bits 1:0 and clears the rest, which is the register's own
  reset state: both pipeline inputs pass, nothing is forced, and bit 4 clear selects the half-full flag. Value 7 adds bit 2, which forces
  `PIPE.OUT2` high whatever `PIPE.IN2` carries. So a load that stores 7 first and 3 afterwards masks one timing signal during the load and
  restores the reset state after. **Established** for the part's register. Which video timing signal Newport wires to `PIPE.IN2` is not stated
  (the data sheet names `CBLANKB` and `CSYNCB` as examples of the signals the pipe carries); a reading that 7 disables composite blanking fits it and is **inferred**. The VC2's channel list has no output for the other candidate: it names `CBLANK_CMAP_N` (channel 9) for the colour maps' blanking input and `CBLANK_DAC_N` and `CSYNC_DAC_N` (channels 20 and 19) for the RAMDAC, so the pipe inputs are either the RAMDAC pair or board logic. A Newport board schematic (not held) would settle it.
- Revision: bits 2:0 the mask-programmed chip revision, bit 3 reserved, bits 7:4 the four board strap pins as the data sheet names them. Software
  splits the strap pins by chip. On CMAP0 it reads "board revision" from bits 6:4 and, when that field is above 1, takes bit 7 as the 8-bit-board flag
  (set means 8 bits, clear 24; the PROM and the standalone library agree). On CMAP1 it takes all four of bits 7:4 as the monitor ID. So the strap pins
  are one four-bit field on the part and a board-wiring choice per chip; a model returns the four strapped bits as wired and software does the split
  (established: the data sheet's revision register maps RVB4 to RVB7 to BD.REV0 to BD.REV3, p. 8-4, so bit 7 is the fourth strap pin).

## What the stock Indy PROM does

**Established** (IP24 PROM 5.3 Rev B10; details and addresses in [the PROM bring-up](../../platforms/newport/prom-bringup.md)). It reads CMAP0 CRS 6 for the revisions and CMAP1 CRS 6 bits 7:4 as the monitor ID, then loads three identity ramps at `0x1D00` to `0x1FFF` with a command of 7 before and 3 after each entry. Every 32 entries it reads CMAP0 CRS 4 and waits for bit 3 to be set, which fits the FIFO half-full flag above (**inferred**), and it runs only after the VC2's video timing is enabled. The cursor entries `0x1CE0` to `0x1CE2` are loaded last, black, red and white.

## Reset state and revisions

- **Reset.** **Established** for the part (MS622424 data sheet, Rev. 1.0 January 1995, pin `RSB` and the register tables, pp. 8-3, 8-4 and 8-7): an asynchronous reset clears the address register, the status register and the colour buffer, empties the write FIFO, sets command bits 1:0 and clears bits 7:2 (command value 3), and tri-states the data pins while it is held. The palette RAM contents are not stated to change. Unknown: what the 8K by 24 RAM holds at power-on. Data sheet pp. 8-1 to 8-7 do not say; hardware-only, no document settles it. Software does not depend on it: the PROM writes entry 0 and `0x1D00` to `0x1FFF` itself ([PROM bring-up, steps 61 to 65](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)) and the colour-index entries are loaded by the X server.
- **Reset line on the board.** The graphics-slot reset (memory controller `CPUCTRL0` bit 10 on an Indy, `PORT_CONFIG` on an Indigo2) is described on the [chips repository's graphics reset page](https://github.com/jamesbraid/chips/blob/main/platforms/ip22/graphics-reset-and-retrace-latch.md). Whether it reaches `RSB` is **inferred** (the PROM pulses it before the first CMAP access).
- **Revision register.** Bits 2:0 are mask-programmed by the vendor, bits 7:4 are the four `BD.REV` pins (data sheet p. 8-4). Published `gfxinfo` transcripts print the CMAP revision as the letter C or D, that is codes 2 and 3 if the letter is the code plus 'A' (**inferred**; see the transcript summary in [VC2 quick answers](../vc2/README.md#quick-answers)).
- **What differs by revision.** `CONFIGSEL` 7 is used only when the CMAP revision is 2 or more (**established** from software). The data sheet (p. 8-3) defines a write of it as initialising a palette read and a read as terminating one. At initialisation the standalone library only reads it, one byte from CMAP0 and one from CMAP1, and never writes it; the PROM does the same ([step 61](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)), and so does the IRIX 6.5 IP22 kernel (`initCMAP`, `0x428` to `0x454`: display-bus mode words with address 2 and 3, select 7, and a byte read after each). That this terminates a read left open is **inferred**, as is that it is what the library's comment means by clearing a diagnostic mode of a late revision. The full bracket is used by the IRIX 6.5.7 `ide` palette test: on revision 2 and up it writes select 7 (any byte) before reading the palette and reads select 7 afterwards, and on revision 1 it reads the palette with neither (it skips revision 0 altogether). So revision 1 parts are **inferred** not to need the bracket, and nothing shows what revision 0 needs. The `ide` manufacturing palette tests read with no select 7 on any revision. With two chips of different revision, both the PROM (step 22) and the library keep the lower revision.
- **Board revision straps.** The four strap bits (7:4) are one field on the part. On the first chip software takes bits 6:4 as the board revision and, when that is above 1, bit 7 as the 8-bit-board flag; on the second chip it takes all four as the monitor ID ([Newport board](../../platforms/newport/README.md#how-software-finds-the-depth), [PROM timing choice](../../platforms/newport/prom-bringup.md#the-timing-selection-rule)).

## Byte order on the display bus

The part sees one byte per transfer, and REX3 splits a word into those bytes ([REX3 byte lanes](../rex3/byte-lanes.md)). **Established** as the drivers' expectation (Linux, NetBSD, the IRIX kernel and PROM agree): the 13-bit address goes as two bytes, low byte to `CONFIGSEL` 0 and high byte to 1, which a driver gets from one two-byte transfer with `DCBMODE` `SWAPENDIAN` set and the address in a halfword store; a colour is one three-byte transfer to `CONFIGSEL` 2 with red first, packed `red << 24 | green << 16 | blue << 8` ([VC2 colour-map access](../vc2/README.md#colour-map-access)); the command byte is a single byte. The part itself has no byte order: it takes bytes in the order the bus delivers them. On a little-endian CPU the lane rule is [unknown](../rex3/byte-lanes.md#the-little-endian-question).

## Errors, timing and ordering

All **established** for the part (data sheet pp. 8-2 to 8-4 and 8-6), except where marked.

- **Invalid selects.** Writes to `CONFIGSEL` 4, 5 and 6 and a blue read from the colour buffer register are marked "invalid operation" with no stated effect. Unknown: whether the part ignores them, returns the bus unchanged or stores something. Data sheet pp. 8-1 to 8-7 do not say; hardware-only, no document settles it. No shipped code writes select 4, 5 or 6: the PROM, kernel and standalone library write only selects 0 to 3, the `ide` palette test adds 7, and the `ide` manual register-write command refuses 4 to 6. Their reads are of 0, 1, 2, 4, 6 and 7, and none reads the colour buffer register by itself (the `ide` manual register-read command takes any select the user types).
- **Order.** An address write resets the red/green/blue counter. A colour needs red, green, blue in that order; only the blue write commits to the FIFO and advances the address. A half-written triple is recoverable through the colour buffer register until the address is rewritten. The address is a 13-bit value; the high register uses bits 4:0 only.
- **Palette reads.** Bracket with `CONFIGSEL` 7 (software does so only on some [revisions](#reset-state-and-revisions)) and wait for FIFO empty first. A red read may disturb the pixel stream; the output holds the last valid pixel's value meanwhile. Reads of `CONFIGSEL` 0 and 1 return the address; select 1 reads zero in its upper three bits.
- **Write FIFO.** 64 entries of a 13-bit address and a 24-bit colour; emptied only while `CBLANKB` says blanking. A write into a full FIFO moves four entries into the map at once whatever blanking says, which can disturb the picture. When the pixel clock is much below 70 MHz the host should slow its accesses accordingly (data sheet p. 8-2).
- **Pixel latency.** The pixel input passes four latches (input, address decoder, sense amplifier, output) on the rising edge of `CLOCK.IN`, so a pixel appears at `POUT` four pixel clocks after it was latched (data sheet p. 8-7 figure; the stage count is read from the figure, so **inferred** as a latency). The two timing inputs `PIPE.IN` go through the same stages.
- **Display-bus access.** The select, direction and data are latched on the falling edge of the chip enable. REX3's protocol words for the CMAP set no acknowledge and a four-clock chip-select width ([PROM DCBMODE table](../../platforms/newport/prom-bringup.md#dcbmode-words-the-prom-uses)).

## Driver workarounds

**Established** (the standalone Newport library in the IRIX source, read for the colour-map initialisation; the PROM does the same per entry):

- The library's own comment says the colour-map address is lost at random when the bus switches between write and read mode. It therefore sets the address again before every entry, and every 32 entries it runs its colour-map FIFO wait and writes the address twice. The wait is a macro in a header that is not held; the PROM and the 6.5 IP22 kernel's `initCMAP` (`ng1.a` member `newport_init.o` `0x3e4` to `0x694`) do the same at the same point by polling CMAP0 status (select 4) until bit 3 is set, so the library's wait is taken to be that flag, not "empty" (inferred; the PROM image runs the same standalone library, and the wait read there polls select 4 for bit 3, which is that library's wait compiled; the macro's own header is not held). The PROM sets the address for every entry too ([step 65](../../platforms/newport/prom-bringup.md#phase-d-per-board-bring-up-0xbfc18f10)). A model that never loses the address passes the same code; the symptom a real part shows is a ramp shifted or overwritten.
- Writing the palette is bracketed by command 7 and 3, and every 16 entries the code waits for the display-bus back end, every 32 for the FIFO half-full flag (above).
- At initialisation a revision-2-and-up part gets one select-7 read on each chip ([revisions](#reset-state-and-revisions)).
- The `ide` palette test does not trust the first palette read after a write: it sets the address to 8191, discards one colour and relies on the address wrapping to 0 (inferred from software; whether a real part returns a wrong first value is **unknown**, hardware-only).

## Wiring on the Newport board

- **Chips and select.** Two chips: CMAP0 (display-bus address 2), CMAP1 (3), both at address 1 for writes (REX3 specification Table 25, p. 82; [REX3 DCBADDR table](../rex3/registers.md#enum-dcbaddr)). Two parts run in parallel at half the pixel rate (the data sheet's 1280 by 1024 arrangement; XMAP9 splits even and odd pixels the same way). Which XMAP9 feeds which CMAP is **inferred** (chip 0 to chip 0); the specifications do not say, and software cannot tell: the PROM loads the two CMAPs through the write-both address with identical data, and the only per-chip difference it programs on the XMAP9 pair is the even-or-odd-pixel bit of the configuration register (step 58 of its bring-up). A board schematic (not held) would settle it.
- **Pixel path.** XMAP9 chips drive `PIXIN` and the two-bit tag `PIX.RGB`; `POUT` goes to the Bt445 RAMDAC at address 7 ([XMAP9](../xmap9/README.md#colour-map-addresses-the-chip-produces)).
- **Blanking.** The VC2's `CBLANK_CMAP_N` timing channel ("composite blanking, loads FIFO into the colour-map look-up tables", channel 9, state B) is the blanking the part needs for `CBLANKB` (VC2 specification p. 19). **Established** for the VC2 side; that it is wired to this pin is **inferred** from the name and the description. Which timing signal feeds `PIPE.IN2` is unknown (above).
- **Straps.** `BD.REV` pins: board revision on chip 0, monitor ID on chip 1 (see above and the Newport board page).
- **Flag pins.** **Established:** `AFB` and `FFB` are active-low outputs of the part (data sheet p. 8-7). Unknown: whether the board connects either; would be settled by a board schematic, which is not held. The status register carries the same two flags as bits 3 and 4 (data sheet p. 8-4).

## Not covered

The RAMDAC behind the CMAP (display bus address 7) is a Brooktree Bt445 (a scanned 78-page data sheet is in the Library; image-only, read from the page images). Its register map and what the PROM writes to it are on [the PROM bring-up page](../../platforms/newport/prom-bringup.md#bt445-and-the-display-bus-devices). What matters to a model of the CMAP path:

- **Gamma bypass** (data sheet p. 5-4, **established** for the part). The Bt445 has its own colour palette, and a field of each source pixel chooses, pixel by pixel, whether the palette (a gamma lookup) or the raw field value drives the DAC; which polarity of the bypass bit means bypass is not stated in any page of the scan (**unknown**; the circuit text, register pages and figures say only that the bit controls the selection, and a text search of every page found no polarity, so a shipped program that sets the bit with a non-identity palette, or a transcription from the part's own pixel-format figure, would settle it; none is held; the register and pixel-format pages of the Library scan (printed pp. 5-34 and 5-36) give the field values but not which pixel value means bypass, and the identity ramp makes it harmless to the PROM's colours; XMAP9 mode bit 2 "gamma bypass" is inferred to be the same signal, [mode table](../xmap9/README.md#mode-table)). On Newport the standalone library programs a 32-bit pixel with the bypass field at bit 24, red, green and blue as 8-bit fields at bits 7:0, 15:8 and 23:16, a 4-bit overlay field with its MSB at bit 28 and a 3-bit cursor field with its MSB at bit 31 (established). Both the PROM and the library then load the Bt445 palette with an identity ramp (entry n = n, n, n), so the RAMDAC's own palette does not change colours whichever way the bypass bit is read; the gamma tables of the system are the CMAP's three RGB ramps.
- **Clocking** (p. 5-4, **established** for the part). Two on-chip phase-locked loops make a pixel clock and a second clock from one crystal, each as (M/N)/L; the part also provides a video-RAM shift clock and a second output clock for the board's timing. The PROM and library write PLL control (a VCO gain of 5), the two PLL rate registers from the monitor timing record, a video-clock control of 1 and a multiplex rate of 1, wait for the PLL to lock, then write command register 1 twice (0, then 0xc1) and the pixel-load control (4). Established; the bit meanings of those registers are on the bring-up page, read from the data sheet's register pages.

## Behaviour checklist

| Section | Answer |
|---|---|
| register map | [Host access](#host-access) |
| reset values | [Reset state and revisions](#reset-state-and-revisions) |
| bring-up sequence | [What the stock Indy PROM does](#what-the-stock-indy-prom-does) |
| interrupts | Not applicable: the part has no interrupt output; its two FIFO flag pins and the status register are polled |
| DMA and descriptor formats | Not applicable: the host loads each palette entry by programmed I/O through the display control bus, and the part has no bus master ([Host access](#host-access)) |
| byte order | [Byte order on the display bus](#byte-order-on-the-display-bus) |
| error behaviour | [Errors, timing and ordering](#errors-timing-and-ordering) |
| timing and ordering | [Errors, timing and ordering](#errors-timing-and-ordering) |
| revision differences | [Reset state and revisions](#reset-state-and-revisions) |
| software expectations (IRIX, PROM, Linux) | [What the stock Indy PROM does](#what-the-stock-indy-prom-does) and [Driver workarounds](#driver-workarounds) |
| pixel formats and arithmetic | [How the map is addressed](#how-the-map-is-addressed-established-for-the-part-inferred-that-it-is-the-boards) |
| algorithms | [How the map is addressed](#how-the-map-is-addressed-established-for-the-part-inferred-that-it-is-the-boards): the 13-bit lookup address and the five-bit prefix that selects each RGB ramp |
| errata and driver workarounds | [Driver workarounds](#driver-workarounds) |
| board wiring | [Wiring on the Newport board](#wiring-on-the-newport-board) |

Checklist: complete

## Cold read

Last read at 2891a34535bb on 2026-12-24: 3 gaps fixed, 3 hardware-only, 0 model approximations listed below.
