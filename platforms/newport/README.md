# Newport: the Indy and Indigo2 graphics board, 8-bit against 24-bit

The Newport board in the Indy (IP24) and the Indigo2 (IP22): a REX3 raster engine, a VC2 video controller, two XMAP9 mode mappers,
two CMAP colour maps, a Bt445 DAC and VRAM, in an 8-bit-plane build and a 24-bit-plane build. This page covers how software finds
the depth and what a 24-bit board changes for software against an 8-bit one. It is the board-level account; chip detail is on
[REX3](../../devices/rex3/README.md), [VC2](../../devices/vc2/README.md) (cursor only) and [XMAP9](../../devices/xmap9/README.md). The Indigo's Entry board is a different design: see
[LG1](../lg1/README.md).

Grades follow [AGENTS.md](../../AGENTS.md). Review 2026-11-27. Sources: the IRIX 6.5.7 source tree's PROM library
(the PROM library's Newport init routine) and ide diagnostics (the ide source directory), read for
the functions named; the IRIX 6.5 base media IP22 kernel archive `ng1.a` (all six members, `newport_init.o` read for the XMAP9 and depth code) and the X server
module `usr/lib/X11/dyDDX/ng1.so`, from the same disc as the hashes in [irix-files.md](../../references/irix-files.md); the REX3,
XMAP9 and RO1 specifications; the Linux v7.2-rc7 and NetBSD Newport drivers. Nothing was run on a board. The colour-map
specification is not held and the Bt445 specification is an image-only scan that was not read, so statements about those two rest on
software.

## Names

- **Established** (PROM source): the console component identifier is `SGI-Indy 24-bit` or `SGI-Indy 8-bit` on an Indy, chosen by
  the detected plane count, and `SGI-XL` on an Indigo2 whatever the plane count. The monitor id is read from the second colour map.
- The shipped `hinv` carries the format `Indy %d-bit`; how it names an Indigo2 board was not read. The names XL8 and XL24 appear in
  no string, manual page or release note searched under the IRIX 6.5 base media (a text search of `hinv`, the catman pages and the
  release notes); they are owner and dealer usage, not software names. Whether a board sold as XL24 is the PROM's 24-bit board on
  every machine is **unknown**.

## How software finds the depth

**Established** (PROM source `Ng1InitInfo`, `getfbdepth`, `ng1_install`, read in full; the kernel's `fbdepth` and the NetBSD and
Linux probes match):

| Machine | Rule |
|---|---|
| Indy (the PROM's non-Indigo2 branch) | Read colour map 0's revision register (display-bus address 2, register 6, one byte). Bits 2:0 are the colour-map revision, **bits 6:4 the board revision**, and **bit 7, when the board revision is above 1, means an 8-bit board**; otherwise 24. A board revision of 0 or 1 does not carry the bit, so the depth is found by the write-and-read test below. A second Newport board (index 1) adds 8 to the revision. |
| Indigo2 | The board revision is read from a display-bus device that the Indy's board does not have, and the depth is always found by the write-and-read test. The IRIX 6.5.22 IP22 driver (`newportInit` 0x1dc4 to 0x1df0 and `newportInitInfo` 0x1558 to 0x158c in `newport_init.o`, a member of `ng1.a` in the `IP22boot` set; sha256 of `ng1.a` `2cab6999585fced59f65bd2ea6e026afc1875cf948808370f18e8584a028962b`, of the extracted `newport_init.o` `9554571b4eaf5229c09d9e2aec10b75c0095cd86d919276ec837c5a8ece2455e`) writes the display-bus mode word `0x00844501` (slave address 0xA, register select 0, one-byte data; fields from the REX3 specification, DCBMODE), reads the data byte, and keeps bits 7:5 per board slot. A raw value of 7 becomes board revision 1, a raw 0 becomes 2, anything else is used as read. It then writes 4, waits 10 ms and writes 7 to the same register through the same mode word. **Established** for the driver; the device at address 0xA is not in the REX3 specification's address table (0xA to 0xE are "undefined" for the Newport board). The standalone graphics library of the IRIX sources reads the same byte as the board version in bits 7:5 and, in its writer, treats the other bits as three reset-release controls: clock PLL, VC2 and graphics. Its bring-up releases the PLL alone first (the 4), waits 10 ms for it to settle, then releases all three (the 7), which fits the driver's sequence and says what the 4 then 7 do: stage the release of the Indigo2 board's resets. The exact bit position of each control and what a raw 7 read back means ("no device" or all three released) are still **unknown**; the bit positions would be settled by the Newport hardware header, which is not in the source tree. Rating: software expectation for the sequence; the device's identity is **inferred** (a board-version and reset-control register). |
| Both, when the revision does not say | Write the 12-bit packed pixel pair `0xabc`, `0xdef` as one `HOSTRW0` word with a 12-bit draw depth, a packed 12-bit host format, a write mask of 0xfff, then read it back through the same port and mask with `0x0fff0fff`; if both 12-bit values survive the board is 24-bit, otherwise 8-bit. |

NetBSD and Linux read colour map 0 only, as the Indy rule (`(boardrev > 1) && (reg & 0x80)` is 8 bits); neither runs the probe.
The shipped kernel has a variable `forced_depth` that overrides the result with 8 or 24 before anything else (**established**, the
first lines of `fbdepth`). It starts at 0 and the only writer in the kernel archive is the private request 21099 of `newportPrivate`
(`newport.o` 0x1204: copy in one 4-byte word, store it, return 0; no range check, and `fbdepth` acts only on exactly 8 or 24). No caller
of request 21099 was found in `ng1.so`, `gfxinit` or `Xsgi` (a search of their disassembly for the constant, whose positive control
finds the neighbouring request 21002). **Established** for the kernel side; **unknown** whether any shipped program sends it.

**The kernel's probe, read in full** (`fbdepth`, `newport_init.o` 0x1adc to 0x1d88, `ng1.a` sha256 above; software expectation). It runs the
write-and-read test when the board revision byte of the board record (offset 0x28, stored by `newportInitInfo`) is below 2, or when
`is_fullhouse` says the machine is an Indigo2; otherwise it keeps the depth the revision gave. The pixels are screen pixels (0, 0) and (1, 0):
it waits for `STATUS` bit 3 (graphics busy) to clear, sets `WRMASK` to `0xfff`, `XYSTARTI` to 0 and `XYENDI` to `0x00010000`, `DRAWMODE1` to
`0x34007291` (planes 1, draw depth 12-bit, packed host access at 12-bit, compare 7, colour index, logic op copy, prefetch) and `DRAWMODE0` to
`0x46` (draw, block addressing, host colour), then writes `0x0abc0def` to `HOSTRW0` through its go address (`0xa30`). After the same
coordinates and `DRAWMODE0` `0x45` (read) it reads `HOSTRW0` through the go address, masks with `0x0fff0fff` and compares with `0x0abc0def`:
equal stores 24 in byte 0x2e of the board record, otherwise 8. No window offset is written first, so the pixels are relative to whatever
`XYWIN` holds at that point of start-up (inferred zero).

The same function then probes the fast-clear column-mask mode: it clears pixels (0, 0) to (10, 0) at 8-bit colour index with plain
writes, sets bit 20 (`FB_TYPE`, non-TI mode) in its default `CONFIG` word and writes it, fast-clears the same block with `COLORVRAM` `0xa5`
(`DRAWMODE1` `0x30027109`, `DRAWMODE0` `0x326`), and reads pixel (0, 0) back packed at 8-bit. If its first byte is not `0xa5` it clears the
bit again and rewrites `CONFIG`. So the kernel assumes non-TI VRAM and falls back to TI mode when a fast clear does not read back
(**established** for the code; which part the rule means is **inferred** from the specification's `FB_TYPE` names).

The XMAP9 configuration is then written with the 8-bit-system bit to match. The PROM's `Ng1XmapInit` calls a helper with 0x01
(24-bit) or 0x05 (8-bit); the helper's body is not in the source tree. The kernel's `initXMAP9` (read in full) stores the same
values as one byte at `DCBDATA0`+3 to each chip: chip 0 with bit 1 clear (the even-pixel chip) and chip 1 with bit 1 set, pop-up on
in both, so 0x01 and 0x03 on a 24-bit board and 0x05 and 0x07 on an 8-bit one, then cursor MSB 0xe7, pop-up MSB 0, a wait for an empty
mode FIFO and mode entry 0. With a flat panel attached the PROM source writes the 8-bit-system, pop-up, Express-video, video-option
bits and RGB map 1 whatever the depth (0xd5 by the specification's bit positions; the macro values are in a header not in the
tree); the kernel ORs 0xd0 into the byte (so 0xd1 or 0xd5 by depth) when a per-board flag is set. **Established** for what is written. **Inferred** (the code path was read in the
disassembly, the function was not read end to end) for the flag's origin: `newportInitInfo` sets the flag to 1 when a non-zero byte in the board's info record (the flat-panel probe's
result: 0 when the panel I2C bus does not answer, 130 or 131 for the two panel types it knows, 255 when it answers but gives no
panel id) coexists with a first word of the chosen video-timing record that has bit 9 set, and to 0 otherwise; `initXMAP9` tests
it. **Inferred** also: that the bit 9 timing flag marks a flat-panel timing, and so that this is the kernel's counterpart of the PROM's
panel case; the 0xd5 value for the PROM is **inferred** from the specification's bit positions.

The stock Indy PROM's whole bring-up, step by step with values, addresses and the timing choice, is on [its own page](prom-bringup.md).

## What changes between an 8-bit and a 24-bit board

| Item | 8-bit board | 24-bit board | Grade and source |
|---|---|---|---|
| Frame buffer planes | 8 pixel, 2 pop-up (shared with aux), 2 CID | 24 pixel, 8 aux (overlay, underlay, or 4 and 4), 2 pop-up, 2 CID | **established**, REX3 specification feature list and XMAP9 specification |
| Reorganiser chips | one (**inferred**) | three (one per 8 pixel planes) | RO1 specification: "every 8 bit planes require one RO1"; three is **established**, one for the 8-bit board is the same rule applied |
| Frame-buffer bits the XMAP9 reads | pixel bits 7:0 | pixel bits 23:0, aux and pop-up separate | **established**, XMAP9 specification table 2a |
| XMAP9 configuration, bit 2 | 1 | 0 | **established** |
| Pixel sizes in the mode table | 4-bit and 8-bit colour index and RGB, double-buffered 4+4 | adds 12-bit colour index and RGB (double-buffered), 24-bit RGB, RGBA forms, overlay and underlay planes | **established**, specification tables 3d and 3f; the ide diagnostics refuse the 24-bit-only visuals on an 8-bit board |
| Overlay and underlay | none while pop-up is on (the PROM and kernel leave it on) | 8-bit overlay, underlay, or 4+4, through mode-table aux fields | **established** |
| REX3 write mask | `WRMASK` 0xff; the specification says the low bits serve an 8-bit system | 0xffffff, or 0xffff00 for overlay, 0xfff or 0xfff000 for a 12-bit buffer | **established** |
| REX3 depths used | draw depth 8 and host depth 8; RGB mode there is 3-3-2 | draw depth 24 and host depth 32 for true colour (host pixel in bits 23:0, red least significant); 12-bit modes | **established** for the diagnostics' choices, **source** the ide visuals code; REX3 drawing in other depth pairs is not described here |
| PROM clear at start | pop-up planes, then the frame buffer at depth 8 | pop-up planes, then the **overlay planes** (mask 0xffff00), then the frame buffer at depth 24 | **established**, `Ng1RegisterInit`; the PROM console then runs at 8-bit colour index on both (it reprograms draw mode 1 to 8/8 afterwards) |
| XMAP9 mode table at start | all 32 entries are 8-bit colour index (0x400) on both | same | **established**, `Ng1XmapInit` |
| Colour map | 8K entries on both; colour index uses 256-entry maps selected by the mode entry's MSB field | same, plus RGB ramps used by 24-bit and 12-bit RGB modes | **established** from the XMAP9 specification; internals **unknown** (no specification held) |
| VC2 setup | no depth dependence | same | **established** for the IP24 PROM: the VC2 set-up routine (0xbfc18b48) never reads the depth byte; see [the PROM bring-up](prom-bringup.md) |
| Bt445 setup | no depth dependence | same: the PROM programs a 25-bit pixel (24 colour bits and a bypass bit) | **established** that the IP24 PROM's clock and register set-up (0xbfc17ba4) never reads the depth byte; the 25-bit reading is **inferred**; the RAMDAC specification was not read. The register writes are in [the PROM bring-up](prom-bringup.md) |
| Console / X server depths offered | `rex3Depths8`: depth 1 none, 2 one visual, 4 two, 8 three | `rex3Depths24`: 1 none, 2 one, 4 two, 8 four, 12 three, 24 two | **established** that the tables hold these counts (IRIX 6.5 base and 6.5.30 `ng1.so` are identical); reading each entry as a depth and a visual count is **inferred**; which visual each is was not decoded (the ID arrays are filled at run time) |
| X server pixmap formats | one table for both: depths 1, 2, 4, 8, 12, 24 at 1, 8, 8, 8, 16, 32 bits per pixel, 32-bit scanline pad | same | **established** that `rex3Formats` holds these six byte triples; reading them as X pixmap formats is **inferred** |

How the X server loads the 24-bit colour ramp: `rex3Install24Map` in `ng1.so` takes the X colormap, builds three 256-byte
channel tables and 256 packed words (red in bits 7:0, then green, then blue in 23:16) from a DirectColor colormap, and hands them to
the kernel in one request; for a TrueColor colormap it makes a different kernel request with no table. **Inferred**: the function
was read in full, but the colormap class codes and the kernel request meaning are reasoned. It shows the 24-bit path loads a ramp
that applies to each channel separately, in line with the XMAP9's three ramp regions.

## What a driver has to do differently on an XL24

All derived from the rows above; none tested.

- Detect the depth by the rule for the machine, or take it from the firmware's configuration data; do not assume 24.
- Set XMAP9 configuration bit 2 to match and leave pop-up on unless the 8-bit system's two aux bits are wanted.
- Program the mode-table entry a window's display ID selects: 24-bit RGB is size 3 with an RGB ramp, 8-bit colour index is size 1
  with an MSB field; 24-bit modes are only valid on a 24-bit board.
- For 24-bit RGB, load the chosen ramp (NetBSD loads an identity ramp at colour-map addresses 0x1f00 to 0x1fff for ramp 2) before
  displaying; draw with draw depth 24 and a write mask of 0xffffff, and move pixels as 32-bit host words with host depth 32.
- Clear the overlay planes (mask 0xffff00, overlay plane mode) as well as the frame buffer, as the PROM does.
- Byte-lane handling for the host depth-32 and display-bus writes on a little-endian CPU is
  [unknown](../../devices/rex3/byte-lanes.md#the-little-endian-question).

## Open

Entered in [questions](../../questions/README.md#rex3-and-newport-from-a-little-endian-cpu): the board-revision source on the
Indigo2, what bit 9 of the timing record means (it gates the kernel's 0xd0), the visual list the X server builds per depth, the colour map
and Bt445 contents (no specification), and whether any 24-bit board reports revision 2 or higher with bit 7 clear.
