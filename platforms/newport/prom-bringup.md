# The stock Indy PROM's Newport bring-up, in order

What the Indy (IP24) PROM writes to the Newport board between a cold start and a usable text console. It covers the monitor-ID and timing choice, the VC2, Bt445, XMAP9 and CMAP set-up, the REX3 state and the clears. A firmware that must bring a cold Newport board to a visible display, such as a little-endian PROM, can follow it step by step.

Grades follow [AGENTS.md](../../AGENTS.md). Review 2026-12-12. "Established" below means what the PROM code does: the routines were read in full in the disassembly, and no board or emulator was run. Register meanings come from the published REX3 (rev. 1.0), XMAP9 (rev. 2.1), VC2 (rev. 2.0) and MC specifications, with the PDF page cited (hashes in [irix-files.md](../../references/irix-files.md)). Where no page is cited the meaning is inferred.

## Images and addresses

| Image | Part | SHA-256 |
|---|---|---|
| IP24 PROM 5.3 Rev B10, 512 KiB | 070-9101-011 | `333a0b2e39bb828a28a758b6f633ae7290030129dc747297a1be68dc317b86ae` |
| IP22 PROM 5.3 Rev E, 512 KiB | 070-1367-012 | `7b3eb33889bcc40c3dadc7093c06d3e221b6e2a5073acc556f62932b08b6cd8a` |

Both are flat big-endian MIPS images mapped at 0xbfc00000, so PROM address = 0xbfc00000 + file offset. Addresses below are the IP24 image unless a row says IP22. The same bytes also appear at 0x9fc00000 plus the file offset, which is how most operands spell them. PROM RAM variables sit at 0xa874xxxx. REX3 base addresses are 0xbf0f0000 and 0xbf4f0000; every REX3 offset below is from the base.

Newport routines in the IP24 image, by role:

| Role | IP24 | IP22 |
|---|---|---|
| Base-to-board-index lookup | 0xbfc17520 | 0xbfc1b8b0 |
| REX3 presence probe | 0xbfc1756c | 0xbfc1b8fc |
| Board-information probe | 0xbfc17820 | 0xbfc1bb80 |
| Bt445 clock set-up and timing choice | 0xbfc17ba4 | 0xbfc1beb4 |
| XMAP9 set-up | 0xbfc18590 | 0xbfc1c838 |
| CMAP set-up (calls the Bt445 palette load at 0xbfc187d0) | 0xbfc18850 | 0xbfc1caf8 |
| VC2 RAM writer | 0xbfc18aa0 | 0xbfc1cd44 |
| VC2 set-up | 0xbfc18b48 | 0xbfc1cdf0 |
| 12-bit depth probe | 0xbfc18ddc | 0xbfc1d078 |
| Per-board bring-up | 0xbfc18f10 | 0xbfc1d1ac |
| Clears | 0xbfc1918c | 0xbfc1d444 |
| Cursor set-up | 0xbfc195f4 | 0xbfc1d8c0 |
| Per-board entry | 0xbfc19808 | 0xbfc1dad4 |
| Probe all boards | 0xbfc198e4 | 0xbfc1dc14 |
| Board iterator and console-ops hand-out | 0xbfc199bc | 0xbfc1dd08 |
| Configuration-tree install | 0xbfc19a44 | 0xbfc1dd90 |

## DCBMODE words the PROM uses

Decoded with the field layout of the REX3 specification (DCBMODE, PDF p.29): width in bytes, CRS, slave address, and the chip-select clocks as width/hold/setup.

| DCBMODE | Slave, CRS, width | Chip select | Used for |
|---|---|---|---|
| 0x0084100b | VC2, CRS 0, 3 bytes, auto-increment, async ack | 0/1/1 | VC2 register write: index, high byte, low byte |
| 0x00841009 and 0x0084101a | VC2, CRS 0 then CRS 1, 1 and 2 bytes, auto-increment | 0/1/1 | VC2 register read: write the index byte, read a halfword |
| 0x00841032 | VC2, CRS 3, 2 bytes | 0/1/1 | VC2 RAM data, one halfword per store at DCBDATA0+2 |
| 0x00846381, 0x008463a1, 0x008463d1, 0x008463e1, 0x00846393 | Bt445 (address 7), CRS 0, 2, 5, 6 (1 byte) and CRS 1 (3 bytes) | 3/1/1 | Bt445 index, data and palette |
| 0x00844581 | address 11, CRS 0, 1 byte | 2/1/1 | serial clock-chip load (step 40) |
| 0x00848161, 0x008481e1, 0x00848141, 0x00848171, 0x008481f1 | CMAP0 or CMAP1, CRS 6, 4 and 7, 1 byte | 4/1/1 | revision, monitor ID, FIFO status, end-of-read |
| 0x008480b1, 0x1084808a, 0x008480a3 | both CMAPs, CRS 3 (1 byte), CRS 0 (2 bytes, swap-endian, auto-increment), CRS 2 (3 bytes) | 4/1/1 | command, address, RGB write |
| 0x01040281, 0x01040301, 0x01040231, 0x01040241 | XMAP9 chip 0, chip 1, both (CRS 3, CRS 4), 1 byte | 0/1/2 | XMAP9 configuration and MSB registers |
| 0x01046291, 0x010462a1 | XMAP9 chip 0, CRS 1 and CRS 2, 1 byte | 3/1/2 | XMAP9 revision, mode-FIFO count |
| 0x01040250, 0x02940250, 0x06300250 | both XMAPs, CRS 5, 4 bytes | 0/1/2, 0/5/5, 0/12/12 | mode-table write; the word is picked by pixel clock (step 60) |
| 0x00844501 | address 10, CRS 0, 1 byte | 2/1/1 | Indigo2 board register only |

Established (stores in the routines listed above). DCBADDR names are the REX3 specification's address table (PDF p.82) and the public headers; address 11 is the public Linux header's name, and the Bt445 as address 7 is this repository's reading.

Status polling: a wait on the display bus is a read of REX3 offset 0x133c (USER_STATUS) until bit 4 (back-end busy) is clear. A wait on the draw engine is the same read until bit 3 (graphics busy) is clear. The PROM reads STATUS at 0x1338 only in the presence probe, the board-information probe and the panel probe; the specification says STATUS clears its interrupt latches when read and USER_STATUS does not (REX3 specification PDF p.84). **Established** for the PROM; the reason is **inferred** from the specification text.

## The ordered sequence

PROM RAM variable "record" below is the 0x44-byte per-board record the PROM keeps at 0xa8741970 plus 0x44 times the board index. The record's fields are named by role.

### Phase A: cold start

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 1 | MC CPUCTRL0 (0xbfa00004) | written whole with bit 10 clear (graphics reset asserted) | early memory-controller set-up | 0xbfc0047c | established; MC specification PDF p.26: bit 10 clear asserts graphics reset |
| 2 | MC GIO64_ARB (0xbfa00084) | 0x00000401 (from the word at 0xbfc6dd18) | same | 0xbfc004b8 | established |
| 3 | MC CPUCTRL0 | read, clear bit 10, read back, delay 5, set bit 10, read back | every cold boot, after the memory set-up and before the monitor starts | routine 0xbfc041d4 called from 0xbfc006e0 (also from 0xbfc04238 on the graphics diagnostic path) | established |

The delay routine (0xbfc10ab8) is a calibrated spin loop whose argument is microseconds: the IRIX stand-alone Newport library makes the same calls with 100000 and calls it a 100 ms wait (software expectation). It is used with 5, 10000 and 100000.

### Phase B: probe each REX3 base

The base list is two words at 0xbfc77b10: 0xbf0f0000 and 0xbf4f0000, then zero. The probe-all routine (0xbfc198e4) walks it, probes each base, and for each board that answers runs the per-board entry (phase C onward) with the board's record.

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 4 | system register at 0xbfbd9858 | read; bit 0 set means Indigo2 | every call to the Indigo2 test | 0xbfc0afe4 | established; meaning of the bit is **inferred** (IOC specification not re-read) |
| 5 | skip board | return "absent" | board index 1, not Indigo2, and (value at 0xbfbd9858 & 0x1e) >> 1 < 4 | 0xbfc175c4 to 0xbfc175e4 | established |
| 6 | PROM RAM CONFIG shadow | 0x00020000 (bit 17: VRAM refresh count 1; every other field zero) | loaded from the word at 0xbfc77b48 by the install routine before any probe | 0xbfc19a4c (load), 0xbfc19a84 (store) | established; field names from the REX3 specification, CONFIG, PDF p.28 |
| 7 | CONFIG shadow, Indigo2 only | bit 2 set, bits 16:14 cleared, then bits 15:14 set | Indigo2 | 0xbfc175ec to 0xbfc17620 | established |
| 8 | MC GIO64_ARB shadow (RAM 0xa8740db0) | bit (1 + board index) set if CONFIG bit 1 is set, else cleared (bit 1 is the graphics width bit); for board index 1 off Indigo2 also bit 14 set | each probe | 0xbfc17628 to 0xbfc176b0 | established; bit names from MC specification PDF p.30 to 31 |
| 9 | MC GIO64_ARB (0xbfa00084) | shadow value | same | 0xbfc176c8 | established |
| 10 | bus-error-safe 4-byte read of the base | nonzero result means absent | same | call to 0xbfc30fc0 at 0xbfc176c4 | established |
| 11 | REX3 CONFIG (0x1330) | CONFIG shadow, so 0x00020000 on an Indy | same | 0xbfc17734 | established |
| 12 | REX3 STATUS (0x1338) | poll bit 3 clear, at most 100000 reads; on timeout restore the MC value and report absent | same | 0xbfc17738 to 0xbfc1775c | established |
| 13 | REX3 XSTARTI (0x148) | 0x12348765, then read XSTART (0x100); equal to 0x043b2800 means present, otherwise restore the MC value and report absent | same | 0xbfc1779c, 0xbfc177dc to 0xbfc177f0 | established |

### Phase C: per-board entry and board-information probe

The per-board entry (0xbfc19808) runs once per present board. It is entered from the configuration-tree install routine when the record's depth byte is still zero, and again from the probe-all routine on the first call of the board iterator (phase G). On an Indigo2 it first reads display-bus address 10 (DCBMODE 0x00844501), keeps bits 7:5, writes 4, delays 10000 and writes 7 (0xbfc19830 to 0xbfc19880). Then it runs the board-information probe (0xbfc17820, steps 14 to 28), the per-board bring-up (steps 29 to 71), the clears (72 to 80) and the cursor set-up (81 to 85).

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 14 | record | name "NG1", size word 0x44 | start | 0xbfc17840 to 0xbfc17864 | established |
| 15 | Bt445 (7) CRS 0 then CRS 2 | write 1, read one byte; record +0x40 = byte >> 4 (Bt445 revision) | always | 0xbfc17874 to 0xbfc17890 | established; the Bt445 revision register resets to 0xa0 (Bt445 data sheet, printed p. 5-6, **established** for the reset value) and the library's reading of the high nibble as the revision is a software expectation |
| 16 | REX3 USER_STATUS | wait bit 4 clear | before each CMAP read | 0xbfc17894 | established |
| 17 | CMAP0 (2) CRS 6 | read one byte; record +0x30 = bits 2:0 (CMAP revision); the full byte is kept | always | 0xbfc178bc to 0xbfc178cc | established; CMAP revision register from the CMAP page |
| 18 | record +0x28 (board revision) | Indy: (byte >> 4) & 7, plus 8 for board index 1. Indigo2: from the display-bus-10 byte, raw 7 becomes 1 and raw 0 becomes 2 | always | 0xbfc178f0 to 0xbfc17958 | established |
| 19 | record +0x2e (depth) | Indy with board revision >= 2: 8 if byte bit 7 is set, else 24. Otherwise left zero for the depth probe (step 57) | always | 0xbfc17958 to 0xbfc17988 | established |
| 20 | timing-list choice, RAM 0xa87419f8 + 4 x index | list A at 0xbfc77abc if board revision < 3; list C at 0xbfc77af4 if board revision >= 4 and Bt445 revision >= 11; otherwise list B at 0xbfc77ad8 | always | 0xbfc1798c to 0xbfc179f0 | established |
| 21 | panel probes (display-bus I2C-style transfers; REX3 DCBRESET 0x1340 is written 0 if the bus stays busy for five polls) | panel type 3 sets record +0x2b = 0x82, type 4 sets 0x83 | always on the IP24 image | calls at 0xbfc179f8, 0xbfc17a14, 0xbfc17a30 (routines 0xbfc34fc0, 0xbfc3504c, 0xbfc3554c) | established that they are called; the transfers are an I2C master on the display bus (see "Bt445 and the display-bus devices" below; **inferred**, the IP24 routines were not re-read against it) |
| 22 | CMAP1 (3) CRS 6 | read one byte; record +0x2b = (byte >> 4) & 0xf (monitor ID) unless a panel was found; record +0x30 = min(CMAP0 revision, byte & 7) | always | 0xbfc17a8c to 0xbfc17ac0 | established |
| 23 | PROM RAM Bt445 clock word, 0xa8741a08 + 4 x index | 5; OR 0x80 if Indy board revision is 0 or >= 6 (Indigo2: if the display-bus-10 byte is 7) | always | 0xbfc17ac4 to 0xbfc17af4 | established |
| 24 | delay | 100000 | | 0xbfc17b00 | established |
| 25 | Bt445 (7) reg 7 | the clock word of step 23 | | 0xbfc17b0c to 0xbfc17b3c | established |
| 26 | VC2 index 0x1f (configuration), read halfword | record +0x2a = (value >> 2) & 0xf | VC2 is still in soft reset here | 0xbfc17b40 to 0xbfc17b68 | established; the specification puts the revision code in bits 7:5 (VC2 specification PDF p.11), so what the PROM keeps is **unknown** |
| 27 | XMAP9 chip 0 CRS 1 | read; record +0x2f = byte & 7 (XMAP9 revision) | | 0xbfc17b6c to 0xbfc17b80 | established; XMAP9 specification PDF p.11 to 13 |
| 28 | REX3 STATUS (0x1338) | record +0x29 = value & 7 (REX3 revision); record +0x2d = 1 | | 0xbfc17b84 to 0xbfc17b90 | established; field from the REX3 STATUS table |

### Phase D: per-board bring-up (0xbfc18f10)

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 29 | VC2 index 0x1f (configuration) | 0x0001: soft reset released, fast clock (3-byte write 0x1f 0x00 0x01) | start | 0xbfc18f54 to 0xbfc18f58 | established; bit 0 is "normal operation" (VC2 specification PDF p.11) |
| 30 | VC2 index 0x10 (display control) | 0x0000: everything off | | 0xbfc18f5c to 0xbfc18f64 | established |
| 31 | monitor ID to timing record | see "The timing-selection rule" | | 0xbfc17bf8 to 0xbfc17e8c | established |
| 32 | record +0x20 and +0x22 | width and height of the chosen record | | 0xbfc17e8c, 0xbfc17ea0 | established |
| 33 | PROM RAM 0xa8741a00 + 4 x index | (record flags & 0xe0) >> 4, call it k (2, 8 or 0 for lists A, B, C; 2 for the 70 Hz list-B record) | | 0xbfc17e74 to 0xbfc17e80 | established |
| 34 | VC2 index 0x1f | 0x0000: soft reset asserted while the pixel clock changes | Bt445 clock set-up begins | 0xbfc17ed0 to 0xbfc17ed8 | established; "hold in reset while the pixel clock changes" (VC2 specification PDF p.15) |
| 35 | Bt445 (7) regs 6, 0x0d, 0x09, 0x0e, 0x0a | reg 6 = 0x40 (CRS 2); reg 0x0d = 0x20, reg 9 = 0x00, reg 0x0e = 0x18, reg 0x0a = 0x82 (CRS 6); USER_STATUS wait between groups | | 0xbfc17eec to 0xbfc17f6c | established; meanings in "Bt445 and the display-bus devices" below |
| 36 | Bt445 regs 0 to 3, 8 to 0x0b, 0x10 to 0x13, 0x18 to 0x1b, 0x20 to 0x23 (CRS 5, four registers per group, wait between groups) | reg 0 = 0x07, 1 = 0x08, 2 = 0xff, 3 = 0x00; 8 = 0x0f, 9 = 0x08, 0x0a = 0xff, 0x0b = 0x00; 0x10 = 0x17, 0x11 = 0x08, 0x12 = 0xff, 0x13 = 0x00; 0x18 = 0x1c, 0x19 = 0x04, 0x1a = 0x00, 0x1b = 0x00; 0x20 = 0x1f, 0x21 = 0x03, 0x22 = 0x00, 0x23 = 0x00 | | 0xbfc17f98 to 0xbfc181c0 | established; meanings below |
| 37 | Bt445 reg 5 (CRS 6) | first halfword of the record's three-halfword clock block, written, then delay 100000, then index and value written a second time | | 0xbfc181ec to 0xbfc1821c, 0xbfc18234 to 0xbfc18260 | established |
| 38 | Bt445 reg 6 (CRS 6) | second halfword OR (third halfword << 6), then delay 100000 | | 0xbfc18264 to 0xbfc18294 | established |
| 39 | Bt445 clock-range word, RAM 0xa8741a08 + 4 x index | v = pixel MHz of the record shifted left by the third halfword of its clock block: v < 90 gives 7, < 120 gives 6, < 140 gives 4, else 1; then OR 0x80 if Indy board revision is 0 or >= 6 (Indigo2: byte 7) | | 0xbfc182ac to 0xbfc183bc | established |
| 40 | clock chip at display-bus address 11 (CRS 0, one byte per store) | 56 stores: the record's seven clock bytes, byte 0 first, bit 0 first; each store is the bit value, except the last (bit 7 of byte 6), which is the bit value OR 2 | only if the clock word of step 39 has bit 7 clear (board revisions 1 to 5) | 0xbfc183c0 to 0xbfc1843c | established that the bits are sent; the chip is an ICS1562 serial-loaded clock generator (the public Linux header and the IRIX stand-alone library both name it; software expectation, no ICS1562 data sheet is held) |
| 41 | delay | 100000 | | 0xbfc18448 | established |
| 42 | Bt445 reg 7 (CRS 6) | the clock word of step 39; delay 100000 | | 0xbfc18460 to 0xbfc18484 | established |
| 43 | Bt445 reg 3, reg 0x0b (CRS 6) | 1 and 1, wait between, delay 100000 | | 0xbfc18498 to 0xbfc184e8 | established |
| 44 | Bt445 reg 1 (CRS 6) | 0x00, wait, then 0xc1 | | 0xbfc184f8 to 0xbfc18548 | established |
| 45 | Bt445 reg 8 (CRS 6) | 0x04 | | 0xbfc18550 to 0xbfc1855c | established |
| 46 | VC2 index 0x1f | 0x0001 | Bt445 and clock now programmed | 0xbfc18574 to 0xbfc1857c | established |

The VC2 set-up follows (0xbfc18b48):

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 47 | VC2 index 0x1f | 0x0003 if the record's pixel clock is below 70 MHz (slow clock), else 0x0001 | | 0xbfc18bd0 to 0xbfc18c0c | established; slow clock bit "monitor pixel rate < 70 MHz" (VC2 specification PDF p.11) |
| 48 | VC2 RAM 0x0000 | line table: halfword count at record +0x18, data at the pointer in record +0x14 | | 0xbfc18c18 to 0xbfc18c24 | established |
| 49 | VC2 RAM 0x0400 | frame table: halfword count at record +0x10, data at the pointer in record +0x0c | | 0xbfc18c34 to 0xbfc18c44 | established |
| 50 | VC2 index 0 (video entry pointer) | 0x0400 | | 0xbfc18c54 to 0xbfc18c5c | established |
| 51 | VC2 RAM 0x0600 onward | one halfword 0x1000 per scanline (height from record +6), then 0xffff | | 0xbfc18c94 to 0xbfc18d30 | established |
| 52 | VC2 RAM 0x1000 | two halfwords from 0xbfc77b4c (the data are 0x0000 and 0xffe0) | | 0xbfc18d34 to 0xbfc18d44 | established |
| 53 | VC2 index 5 (DID entry pointer) | 0x0600 | | 0xbfc18d74 to 0xbfc18d78 | established |
| 54 | VC2 index 6 (scanline length) | ((2 x k + width) << 5) & 0xffff, with k from step 33 | | 0xbfc18d80 to 0xbfc18db8 | established; field in bits 15:5 (VC2 specification PDF p.14) |
| 55 | VC2 index 0x10 (display control) | 0x0004: video timing enable only | | 0xbfc18dbc to 0xbfc18dc8 | established; bit names in VC2 specification PDF p.12 and the [VC2 page](../../devices/vc2/README.md) |

RAM writes use the writer at 0xbfc18aa0: wait for the back-end, write index 7 (RAM address) with the start, set DCBMODE 0x00841032, then one halfword store per word with a back-end wait every 16 words.

Then:

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 56 | panel set-up | call 0xbfc355a0 | record +0x2b bit 7 set | 0xbfc18f9c | established that it is called; **unknown** inside |
| 57 | depth probe (REX3 draw of two 12-bit pixels, read back) | record +0x2e = 24 if both survive, else 8 (WRMASK 0xfff, XYSTARTI 0, XYENDI 0x00010000, DRAWMODE1 0x34007291, DRAWMODE0 0x66, HOSTRW0 go word 0x0abc0def; read with DRAWMODE0 0x65; then CONFIG rewritten from the shadow) | here: board revision < 2 or Indigo2. The install routine runs it after every per-board entry it makes, because its test uses the address of the Indigo2 routine instead of calling it (0xbfc19b04 to 0xbfc19b0c) | 0xbfc18ddc, call at 0xbfc18fd4 | established |
| 58 | XMAP9 chips, CRS 0 | chip 0 / chip 1 = 0x01 / 0x03 for a 24-bit board, 0x05 / 0x07 for an 8-bit board, 0xd5 / 0xd7 when a panel was found | | 0xbfc18610 to 0xbfc186b0 | established; bit meanings in the [XMAP9 page](../../devices/xmap9/README.md) |
| 59 | XMAP9 both, CRS 3 and CRS 4 | cursor colour-map MSB 0xe7, pop-up MSB 0x00 | | 0xbfc186dc to 0xbfc1870c | established |
| 60 | XMAP9 mode table | for entry 0 to 31: poll chip 0 CRS 2 until (byte & 3) == 2, then write both chips CRS 5 the word (entry << 24) \| 0x000400, with the DCBMODE chosen by pixel clock (note below) | | 0xbfc18728 to 0xbfc187bc | established; every entry is 8-bit colour index, MSB 0 |
| 61 | CMAP revision test | if record +0x30 >= 2: read CMAP0 CRS 7 and CMAP1 CRS 7, discard | | 0xbfc188c0 to 0xbfc188f4 | established; purpose **inferred** (end-of-palette-read) |
| 62 | CMAP both, CRS 3 | 7 | | 0xbfc18904 | established; see the [CMAP page](../../devices/cmap/README.md) |
| 63 | CMAP both, address 0 then entry 0 | black (3-byte write 0) | | 0xbfc18910 to 0xbfc18920 | established |
| 64 | CMAP both, CRS 3 | 3 | | 0xbfc18928 | established |
| 65 | CMAP both, entries 0x1d00 to 0x1fff | three 256-entry ramps, entry n of each = (n, n, n); per entry: CRS 3 = 7, address, RGB word, CRS 3 = 3; wait for back-end idle every 16 entries; every 32 entries read CMAP0 CRS 4 and wait for bit 3 to be set | | 0xbfc18970 to 0xbfc18a74 | established; the three ramps are the RGB maps (CMAP page) |
| 66 | Bt445 (7) CRS 0 then CRS 1 | index 0, then 256 RGB words (n, n, n), wait for the back-end every 16 | | call at 0xbfc18a7c, routine 0xbfc187d0 | established; use of the Bt445 palette is **inferred** |
| 67 | VC2 index 0x10 (display control) | read, OR 0x9b, write: final value 0x009f (VINTR enable, display on, DID enable, cursor function, cursor enable, video timing) | after XMAP9 and CMAP | 0xbfc1901c to 0xbfc19058 | established; bits in the VC2 page |
| 68 | REX3 registers, first block | LSMODE 0x08, LSPATTERN 0x0c, LSPATSAVE 0x10, ZPATTERN 0x14 = 0; COLORBACK 0x18 = 0xdeadbeef; COLORVRAM 0x1c = 0x00ffffff; SMASK0X 0x28, SMASK0Y 0x2c = 0; XSAVE 0x110, XYMOVE 0x114 = 0 | | 0xbfc190ac to 0xbfc190e0 | established |
| 69 | REX3 registers, second block | wait draw idle; 0x118 to 0x134 = 0 except BRESRNDINC2 (0x124) = 0xff000000; COLORRED 0x200, COLORGRN 0x208, COLORBLUE 0x20c, COLORALPHA 0x204 = 0; WRMASK 0x220 = 0xff | | 0xbfc190e4 to 0xbfc1913c | established |
| 70 | REX3 XYWIN (0x1324) | 0x10001000 + (k << 16) | k from step 33 | 0xbfc19140 to 0xbfc19168 | established |
| 71 | REX3 CLIPMODE (0x1328), TOPSCAN (0x1320) | 0x00001e00, 0x000003ff | | 0xbfc1916c to 0xbfc19178 | established |

Note on step 60: the DCBMODE word follows the record's pixel clock: 0x01040250 at 120 MHz or more, 0x02940250 from 60 to 119 MHz, 0x06300250 below 60 MHz (0xbfc18784 to 0xbfc187b8). One mode FIFO poll and one write per entry.

### Phase E: clears (0xbfc1918c)

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 72 | VC2 index 0x10 | read, clear bit 1 (blank), write | only if the word at 0xbfc556d0 is non-zero (it is 1 in this image) | 0xbfc191d0 to 0xbfc19218 | established |
| 73 | REX3 XYWIN | save, write 0x10001000 | | 0xbfc19244 to 0xbfc19250 | established |
| 74 | REX3 DRAWMODE0 (offset 4) | 0x0326: draw, block address, set-up, stop on x and y | | 0xbfc19254 | established |
| 75 | clear CID planes | WRMASK 0x33, DRAWMODE1 0x3000710e, COLORI 0x224 = 0, XYSTARTI 0x150 = 0, XYENDI go 0x954 = 0x053f0000 \| height; wait draw idle | | 0xbfc19294 to 0xbfc192d8 | established; plane codes from the REX3 page |
| 76 | clear pop-up planes | WRMASK 0xcc, DRAWMODE1 0x3000710d, same rectangle | | 0xbfc19348 to 0xbfc19378 | established |
| 77 | clear overlay planes | WRMASK 0xffff00, DRAWMODE1 0x3000710c, same rectangle | 24-bit board (record +0x2e == 24) | 0xbfc193f8 to 0xbfc19428 | established |
| 78 | clear frame buffer | 24-bit: WRMASK 0xffffff, DRAWMODE1 0x30007319; 8-bit: WRMASK 0xff, DRAWMODE1 0x30007109; COLORI = 0, same rectangle | | 0xbfc1949c to 0xbfc19540 | established |
| 79 | REX3 DRAWMODE1, XYWIN | DRAWMODE1 0x30007109 (8-bit colour index, depth 8, host 8, logic op copy); XYWIN restored | | 0xbfc1956c to 0xbfc19578 | established |
| 80 | VC2 index 0x10 | read, OR 0x02, write: unblank | same condition as step 72 | 0xbfc195a4 to 0xbfc195e0 | established |

### Phase F: cursor (0xbfc195f4, colours red and white)

| # | Device and register | Value | Condition | PROM address | Rating |
|---|---|---|---|---|---|
| 81 | VC2 RAM 0x0500 | 128 halfwords: a 16 x 16 arrow in the 32 x 32 two-plane glyph, from two 32-byte tables at 0xbfc7c480 (plane 0) and 0xbfc7c4a0 (plane 1), each source halfword at an even word of the glyph, the rest zero | | 0xbfc19660 to 0xbfc196dc | established |
| 82 | VC2 index 1, 2, 3 | cursor entry pointer 0x0500, cursor X 0, cursor Y 0 | | 0xbfc196e8 to 0xbfc19728 | established |
| 83 | CMAP both, CRS 3 | 7 | | 0xbfc19754 | established |
| 84 | CMAP both, address 0x1ce0, entries 0x1ce0, 0x1ce1, 0x1ce2 | black, (0xff, 0, 0), (0xff, 0xff, 0xff); entry 0x1ce3 untouched | | 0xbfc19768 to 0xbfc197e8 | established |
| 85 | CMAP both, CRS 3 | 3 | | 0xbfc197f0 | established |

The cursor is switched on (step 67) before its glyph and colours are loaded, and sits at (0, 0), which the VC2 page says is off-screen.

### Phase G: configuration tree and console

| # | Action | PROM address | Rating |
|---|---|---|---|
| 86 | the monitor's driver table at 0xbfc55830 holds, per driver, an install routine and a "get ops" routine; Newport's pair is 0xbfc19a44 and 0xbfc199bc. Install loads the CONFIG shadow (step 6), probes each board, runs the per-board entry when the depth byte is zero, and runs the depth probe again | 0xbfc19a44 | established |
| 87 | console open: environment `console` of the form `g` plus a digit picks the board; the first call of the iterator (argument 0) probes every board and runs the full per-board entry on each again through 0xbfc198e4, then the Newport ops table at 0xbfc7c4f0 is stored in the text-port object and the board base saved | 0xbfc2c780 | established |
| 88 | text port: ops[8] returns the screen size, ops[0](base, 1) blanks (VC2 display control bit 1 cleared), then the colour map is loaded through ops[2]: indices 0 to 10, 0x0e, 0x14 to 0x20, 0x23 to 0x27, 0x30 to 0x3d and 0x60 to 0xff; entries 9 and 10 come from the environment variable `pagecolor` | 0xbfc2d130 to 0xbfc2d784 | established for the indices; the values are immediates in the code and are not repeated here |
| 89 | text port start: ops[0](base, 0) unblanks (VC2 display control bit 1 set); the logo and text window follow | 0xbfc2cdc0 to 0xbfc2ce20 | established |

Console ops table (0xbfc7c4f0, ten entries): 0 blank, 1 set colour index, 2 write one CMAP entry, 3 fill rectangle (DRAWMODE0 0x326), 4, 6 and 7 issue DRAWMODE0 0x0006, 0x9106 and 0x0327 (roles **inferred**: position write, glyph draw, scroll copy), 5 store text position, 8 screen size, 9 set the hardware cursor (VC2 cursor X and Y, with +26 and +30 added). **Established** that these are the entries; their draw-mode words are read, the text-drawing details are not decoded here.

## The timing-selection rule

**Established** (0xbfc17820 to 0xbfc17ac0, 0xbfc17ba4 to 0xbfc17e8c).

1. Read the monitor ID: CMAP1 CRS 6, bits 7:4 (step 22). If a flat panel answered, the "ID" is 0x82 (panel type 3) or 0x83 (type 4).
2. Pick the list by board revision: A (revision below 3), B (revision 3, or revision 4 and above with Bt445 revision below 11), C (revision 4 and above with Bt445 revision 11 or more). The board revision is CMAP0 CRS 6 bits 6:4, plus 8 for a second board.
3. Pick the entry by the ID. Each list holds seven pointers to timing records (a flat-panel pair at indices 5 and 6):

| Index | Mode | Chosen when |
|---|---|---|
| 0 | 1024 x 768, 70 Hz, 75 MHz | ID 6 |
| 1 | 1024 x 768, 60 Hz, 64 MHz | default on an Indy: IDs 0, 3, 4, 5, 7, 8, 14, 15, anything else above 15 except 0x82 and 0x83, or ID unrecognised with no `monitor` override |
| 2 | 1280 x 1024, 60 Hz, 107 or 108 MHz | IDs 10, 12, 13; default on an Indigo2; `monitor` value starting `h` or `H` |
| 3 | 1280 x 1024, 72 Hz, 130 MHz | ID 9 |
| 4 | 1280 x 1024, 76 Hz, 140 MHz | IDs 1, 2, 11; `monitor` value starting `S`. Replaced by index 3 if the board revision is below 4 |
| 5 | 1024 x 768, 60 Hz, 63 or 64 MHz | ID 0x82 |
| 6 | 1280 x 1024, 60 Hz, 107 MHz | ID 0x83 |

The `monitor` PROM environment variable is read only when the ID falls in the default group and the machine is not an Indigo2. What a user types in it beyond the three leading characters is **unknown**.

A cold Indy whose ID is in the default group and with no `monitor` variable therefore comes up at 1024 x 768, 60 Hz. **Established** for the rule; which monitor sets which ID is **unknown** (no source read maps IDs to monitors).

## Where the tables live

**Established** (record layout from the loader at 0xbfc18b48 and the clock-set-up routine). Offsets are file offsets; a record is 0x24 bytes, and the block that precedes it holds its data in this order: three clock halfwords (6 bytes, 8 with padding), seven clock-chip bytes (8 with padding), the frame table, the line table, then the record.

| Record field | Offset in record | Use |
|---|---|---|
| flags | +0x00 | bits 7:5 give k (steps 33, 54, 70) |
| width, height | +0x04, +0x06 | halfwords |
| refresh Hz, pixel clock MHz | +0x08, +0x0a | halfwords |
| frame table pointer, halfword count | +0x0c, +0x10 | loaded at VC2 RAM 0x400 |
| line table pointer, halfword count | +0x14, +0x18 | loaded at VC2 RAM 0x000 |
| clock halfword block pointer | +0x1c | three halfwords, Bt445 regs 5 and 6 |
| clock-chip byte pointer | +0x20 | seven bytes |

| Item | File offset | Length |
|---|---|---|
| Timing blocks, 19 of them, contiguous | 0x75e40 to 0x77abc | 0x1c7c |
| Lists A, B, C, seven 32-bit pointers each | 0x77abc, 0x77ad8, 0x77af4 | 28 bytes each |
| Base list | 0x77b10 | 3 words |
| CONFIG shadow initial value | 0x77b48 | 1 word (0x00020000) |
| VC2 RAM 0x1000 table | 0x77b4c | 2 halfwords |
| Cursor glyph, plane 0 and plane 1 | 0x7c480, 0x7c4a0 | 32 bytes each |
| Newport ops table | 0x7c4f0 | 10 words |
| Driver table | 0x55830 | 12 bytes per driver |

Record, frame table and line table for each of the 19 timing records (the order in the image):

| Record | Lists | Mode | Frame table | Line table |
|---|---|---|---|---|
| 0x75f94 | A1 | 1024x768 60 | 0x75e50, 44 B | 0x75e7c, 280 B |
| 0x760f4 | A2 | 1280x1024 60 | 0x75fc8, 36 B | 0x75fec, 264 B |
| 0x76298 | A3 | 1280x1024 72 | 0x76128, 44 B | 0x76154, 324 B |
| 0x76420 | A4 | 1280x1024 76 | 0x762cc, 44 B | 0x762f8, 296 B |
| 0x76590 | A0 | 1024x768 70 | 0x76454, 36 B | 0x76478, 278 B |
| 0x76700 | B1 | 1024x768 60 | 0x765c4, 44 B | 0x765f0, 270 B |
| 0x76858 | B2 | 1280x1024 60 | 0x76734, 36 B | 0x76758, 254 B |
| 0x769f0 | B3 | 1280x1024 72 | 0x7688c, 44 B | 0x768b8, 312 B |
| 0x76b6c | B4 | 1280x1024 76 | 0x76a24, 44 B | 0x76a50, 284 B |
| 0x76cd0 | B0 | 1024x768 70 | 0x76ba0, 36 B | 0x76bc4, 268 B |
| 0x76e5c | A5, B5 | 1024x768 60 panel | 0x76d04, 40 B | 0x76d2c, 304 B |
| 0x76fe0 | C5 | 1024x768 60 panel | 0x76e90, 40 B | 0x76eb8, 294 B |
| 0x771c0 | A6, B6 | 1280x1024 60 panel | 0x77014, 40 B | 0x7703c, 386 B |
| 0x77398 | C6 | 1280x1024 60 panel | 0x771f4, 40 B | 0x7721c, 378 B |
| 0x774f4 | C1 | 1024x768 60 | 0x773cc, 44 B | 0x773f8, 252 B |
| 0x77640 | C2 | 1280x1024 60 | 0x77528, 36 B | 0x7754c, 242 B |
| 0x777cc | C3 | 1280x1024 72 | 0x77674, 44 B | 0x776a0, 300 B |
| 0x7793c | C4 | 1280x1024 76 | 0x77800, 44 B | 0x7782c, 272 B |
| 0x77a98 | C0 | 1024x768 70 | 0x77970, 36 B | 0x77994, 260 B |

The sizes agree with the halfword counts in each record (counts x 2). A reimplementation reads the 19 records from the owner's own PROM image, follows the pointers (PROM address minus 0xbfc00000 or 0x9fc00000 gives the file offset), and copies the bytes into VC2 RAM unchanged: the tables are loaded as halfwords at the file's byte order, and no byte swap is applied in the PROM beyond the 16-bit store. How the byte lanes behave on a little-endian CPU is [unknown](../../devices/rex3/byte-lanes.md#the-little-endian-question).

Palette data: there is no palette table in the image. The CMAP ramps (step 65) and the Bt445 palette (step 66) are computed (identity), and the cursor colours (step 84) are arguments in code. The text-port palette (step 88) is a list of immediates in the code of 0xbfc2d130 to 0xbfc2d784, apart from the 160-entry run at 0x60 to 0xff, which is generated by three running sums in that routine.

## IP22 Rev E against IP24 Rev B10

The two images carry the same Newport routines, in the same order and 0x42a0 to 0x4390 bytes apart (table above). A script over the disassembly of both compared every REX3 store whose value the script could resolve: 101 such stores, identical in kind, register and value. The code differs in four places:

- **Presence probe.** IP22 skips board index 1 when a static ROM word for that index has bit 0 set (word at 0xbfc72fd8 is 1) and the machine is not an Indigo2, with no read of 0xbfbd9858; IP24 uses the board-revision bits of that register (step 5). The CONFIG shadow initial value (0x00020000) is the same.
- **Indigo2 slot reset.** IP22 first clears the bit for the slot (2 for 0xbf0f0000, 4 for 0xbf4f0000) in the byte at 0xbfbd901f, delays 5, sets it again, delays 20000, and only then reads address 10, writes 4, delays 10000 and writes 7 (0xbfc1db04 to 0xbfc1dba8). IP24 has only the last three steps.
- **Timing lists.** IP22's three lists have six entries, 0x18 bytes apart, at file offsets 0x72f80, 0x72f98 and 0x72fb0, and 17 records in the region 0x71370 to 0x72f80. The panel pair is one entry (index 5, panel type 3, 0x82); IP22 has no 0x83 entry and no 1280 x 1024 panel record. The records for the other entries match the IP24 ones in size and mode, and the list-selection and ID rules (jump table of 16 entries, `monitor` leading characters `h`, `H`, `S`) are identical.
- **Message strings** differ in the verbose messages: IP22's name the REX3 register addresses.

The GRAPHICS reset pulse in the IP22 cold start (0xbfc04634 to 0xbfc04670) is the same as step 3. The IP22 image was not read for anything else past what is listed.

## Reading the blank-screen symptom

All **inferred**; none was run.

- VC2 registers other than index and configuration answer only after configuration bit 0 is set (VC2 specification PDF p.11); the stock PROM writes it at step 29 before anything else touches the VC2 and again at 46, 47. A VC2 that reads all zero is consistent with the soft reset never being released.
- The CMAP FIFO drains only during blanking (CMAP page), and the PROM polls its half-full flag every 32 entries (step 65). The PROM enables video timing (step 55) before the palette load for that reason, so a palette load made before the VC2 is running does not complete.
- The VC2 needs, in this order: reset released, tables and entry pointers loaded, timing enabled (display control 0x0004), then DID pointers, then display control 0x009f. That is the specification's start-up order (VC2 specification PDF p.15).

## Bt445 and the display-bus devices

What the Bt445 writes of phase D mean. Sources: the Brooktree Bt445 data sheet (image-only scan in the Library; register map, printed pp. 5-6 and 5-7, and the register pages 5-23 to 5-43, read from the page images) for what each register is, and the IRIX stand-alone Newport library (IRIX source; which write is which) for the names the PROM's stores match one for one. The data sheet's statements are **established** for the part; that this board's PROM uses them so is a **software expectation**, since the PROM's values match the library's value for value (the library comments name the same roles). The display-bus CRS value is the Bt445's C(2:0) pin: CRS 2 selects the identification and command registers, CRS 5 the pixel-field registers and CRS 6 the set-up registers, with the register number in the address register (CRS 0).

| CRS, register | Data sheet name | PROM writes | Meaning |
|---|---|---|---|
| 2, 1 | Revision (resets to 0xa0) | read | high nibble is the revision the PROM keeps and compares against 10 (step 15) |
| 2, 6 | Command register 0 (resets to 0x43) | 0x40 | bit 6: overlay colour 0 is disabled, so it comes from the palette RAM; blink rate field 00; both overlay planes' display enables clear |
| 6, 1 | Command register 1 | 0, then 0xc1 | bit 7 sync on the green output, bit 6 7.5 IRE pedestal, bit 0 resets the pixel pipeline depth on a 0 to 1 transition (so the 0 then 0xc1) |
| 6, 3 | VIDCLK cycle control | 1 | video-clock cycle is the pixel clock divided by 2 |
| 6, 5 | Pixel PLL rate 0 | record halfword 0, written twice with 100 ms between | M, the 6-bit multiplier |
| 6, 6 | Pixel PLL rate 1 | halfword 1 or (halfword 2 shifted left by 6) | N in bits 3:0 (divide by 4 to 15) and L in bits 7:6 (divide by 1, 2, 4, 8); pixel clock = crystal x M / N / L |
| 6, 7 | PLL control | 5 or 0x85 at first, then the word of step 39 | bit 7 enables the on-chip pixel PLL (clear: the pixel clock comes in on the CLOCK pins from the external clock chip), bit 6 enables the MCLK PLL, bits 5:4 pick the CPU clock output, bits 3:0 the VCO gain range. The PROM keeps range 5 until the clock is known, then 7, 6, 4 or 1 for a VCO frequency below 90, 120, 140 MHz or above |
| 6, 8 | Pixel load control | 4 | bit 2 enables the VIDCLK* output; SCLK* stays disabled |
| 6, 9 | Pixel port start position | 0 | LSB unpacking starts at pixel-port bit 0 |
| 6, 0xa | Pixel format control | 0x82 | bit 7 LSB unpacking; bits 1:0 = 10, palette bypass taken from the pixel's bypass field; overlay and cursor fields not enabled |
| 6, 0xb | MPX rate | 1 | 2:1: two pixels per pixel-port load, the "2 pixels at a time" of the 64-bit port |
| 6, 0xd | Pixel depth | 0x20 | 32 bits per pixel (25 used) |
| 6, 0xe, 0xf | Palette bypass position and width | 24 (width left at its reset value 1) | the bypass field is pixel bit 24 |
| 5, 0 to 3 / 8 to 0xb / 0x10 to 0x13 | Red, green, blue MSB position, width, display enable, blink enable | 7, 8, 0xff, 0 / 15, 8, 0xff, 0 / 23, 8, 0xff, 0 | 8-bit fields at bits 7:0, 15:8 and 23:16, all planes displayed, no blink |
| 5, 0x18 to 0x1b | Overlay | 28, 4, 0, 0 | 4-bit overlay field with its MSB at bit 28, planes not enabled, no blink |
| 5, 0x20 to 0x23 | Cursor | 31, 3, 0, 0 | 3-bit cursor field with its MSB at bit 31 |

Still **unknown**: which polarity of the bypass field means bypass (the data sheet pages read do not say; the identity palette the PROM loads hides it), and what the palette-bypass bit does on the CMAP side.

**The address-11 clock chip.** The PROM loads it only when the PLL control word has bit 7 clear (Indy board revisions 1 to 5), which is the case where the Bt445's own PLL is off and the pixel clock is external. The stand-alone library names it the ICS1562 and sends each of the record's seven clock bytes least significant bit first, 56 serial stores in all, with bit 1 also set on the last store of the last byte (a latch strobe: **inferred**, the chip's data sheet is not held). What the 56 bits encode (the ICS1562's divider fields) is **unknown** and is not needed to replay the record from the PROM image.

**The panel transfers.** Steps 21 and 56 belong to a Philips PCD8584 I2C bus master on the display bus. The library's probe writes its data register and waits for the display bus to go idle, resetting the display bus with DCBRESET if it stays busy (the five polls and the DCBRESET write of step 21); its set-up writes the master's own address, its clock register (12 MHz clock, 90 kHz bus) and enables the bus; and the panel identity is the byte read from a PCD8574 eight-bit I/O expander on the bus, shifted and masked to the panel type. The library knows two panels (a Mitsubishi 1024 x 768 panel and a Mitsubishi 1280 x 1024 panel) and gives each its own timing record, the two panel entries of the timing lists below; on a found panel it also powers the panel up, sets an audio volume chip and the backlight over the same bus. Software expectation for the PROM's routines, inferred from the sequence; the expander's address and the shift and mask are not stated in the PROM page and the IP24 routines were not re-read.

## Unknowns

- The Bt445 palette-bypass polarity and the exact reading of the revision nibble (the register map and the other registers are in the section above).
- What the PROM stores at record +0x2a from the VC2 configuration word (bits 5:2).
- What the 56 bits sent to the address-11 clock chip encode (the ICS1562 data sheet is not held).
- The panel set-up's own transfers (step 56) and the expander's address, shift and mask for the panel type (step 21).
- The `monitor` variable's accepted values and what each monitor ID strap means.
- The flag bits of a timing record other than bits 7:5.
- Whether the configuration-tree install or the first console open runs first on a cold boot, and whether the second full bring-up (step 87) changes anything visible.
- Why the PROM reads CMAP CRS 7 (step 61).
- The first-power-on state of the MC GIO64_ARB bits other than the ones the probe changes.

Related pages: [Newport board](README.md), [REX3](../../devices/rex3/README.md), [VC2](../../devices/vc2/README.md), [XMAP9](../../devices/xmap9/README.md), [CMAP](../../devices/cmap/README.md).
