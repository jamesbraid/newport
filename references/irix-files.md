# IRIX files read for the LG1 pages

None of these is committed. Each is named by the path it has on the install media and identified by SHA-256. Disassembly and notes derived from them are committed.

## IRIX 5.3 (network install image, `dist/` subsystems)

The `eoe1.sw` and `x_eoe.sw` archives are a 13-byte header (`im001V530P00` and a zero byte) followed by one record per file, in any order: a 16-bit big-endian path length, the path, then the file's data. The size of the data is the `cmpsize` of the matching `.idb` entry, or the file's own size when `cmpsize` is 0; data is `compress` format when the two differ. The member names are those of the `.idb` entries (`f` lines, path in the fifth field).

| Item | SHA-256 |
|---|---|
| `dist/eoe1.sw` | `070ab3b3447879f5c7e44fbe27430d9d2bc6db7d2983b096e2010e1ea7b45780` |
| `dist/eoe1.idb` | `b2db306f94fb366a70fa6e07e55baa02e3924a312ddfaf05daf749271e5d344c` |
| `dist/x_eoe.sw` | `c9659edda9484abbb0a3a6985b7553dc7a7e41cbd1fcabf59aa211c9c6ab716a` |
| `dist/x_eoe.idb` | `0c88537f9c3aed255b7a28202464992ace09be2ad88d3b0f41b1377f2f2b09fc` |
| `usr/cpu/sysgen/IP20boot/lg1.a` (members `light.o`, `light_init.o`, `light_retrace.o`, `light_tp.o`, `light_dma.o`) | `d015824b9cae227f20f1bc336f2059c6cfe124ec11e382a54c3f48dc5f98b124` |
| `usr/cpu/sysgen/IP20boot/kernel.o` | `499ce905329b5a9888db2db6d23c3f1679144f9ecb35c63ef7d03820b883c2d2` |
| `usr/lib/X11/dyDDX/lg1mc.so` (stripped, exported symbols only) | `9c440b4c8c5960934af0dec01ec655631c78903ee6c10ba91589ee6fb15de14d` |
| `usr/lib/X11/dyDDX/lg1.so` (the R3000 board's module; not read in detail) | `bc23e654bc723d4567f0f1ef74a301b1bd98401ec7e6ea0bddb499dd89fe0a32` |
| `usr/gfx/arch/GENERIC/Xsgi` (server executable) | `5096bf18a00ba9b2c344821bf74bfee14144d46c96a6c10d8d22d1e3c236daaa` |

The IP20 boot objects are in the 5.3 `eoe1.sw.unix` subsystem with the mach tag `CPUBOARD=IP20 GFXBOARD=LIGHT`. The R3000 Indigo's copy is `IP12boot/lg1.a` (`49cdfc811977a1fca2696654b9413f0d9d58711fe386f1ace0363a06549294d2`, label "LG1"); the Crimson's is `IP17boot/lg1.a` (label "LG1MP"). Neither was read beyond its label.

## IRIX 6.5 base media

| Item | SHA-256 |
|---|---|
| `usr/cpu/sysgen/IP20boot/lg1.a` | `4b5728a5ffb26b7d71926ba0e8839005cb9a4cde9d6253913abf1a27a15a107f` |
| `usr/cpu/sysgen/IP20boot/kernel.o` | `d67a044d547c3275be37ec62551bdf340a2c89e2dd39312127945b9f68e40dfe` |
| `usr/lib/X11/dyDDX/lg1mc.so` | `961f73ed6a4a8a56e21dae5fed8d76997f6bf7ad0aa70af8b3c203eec9158207` |
| `usr/gfx/arch/GENERIC/Xsgi` | `c28eaabc80ab83dc7ea5d949ae3b1d5303abe6c0a867b91419c4e7cd0f786453` |

The 6.5 objects are compiled for the n32 ABI. They were disassembled with a standard MIPS disassembler and read by hand; no decompiler was run on either release, so no reading here is graded above what a hand read of the whole routine supports.

Review (2026-11-23): the four IRIX 5.3 archives and the four 5.3 objects above were re-extracted from the IRIX 5.3 install disc image (SGI disk label, EFS partition, sha256 `a194caea63d280109c37d50be929c34a0f80a23c3e951c3cfa2af1315a0d8cad`) and every hash reproduced. For 6.5, `lg1.a` and `kernel.o` were seen in other held copies with the hashes listed; the 6.5 `lg1mc.so` and `Xsgi` hashes were not reproduced on that date. Reproduced 2026-11-29 from the extracted 6.5 base media: `lg1mc.so` `961f73ed...`, `Xsgi` `c28eaabc...`, `lg1.a` `4b5728a5...`, `kernel.o` `d67a044d...`, and the 6.5 `libgl.so` `1ccdbf47...` and `libGLcore.so` `7e0dcde0...` of the Entry arch, all equal to the values listed here. The disc image the extraction came from is still not named in this repository. The 6.5 base tree of the archive.org IRIX 6.4 for Origin, Onyx2 and OCTANE image holds different copies (its `lg1.a` is `2267869bb682b891c7b2544bebde41af392da18b9df12f53333ef8e392df9eb6`), so the 6.5 rows should name their disc before they are cited as 6.5.

## Additional files read for gfxinit, the tile fill and the icons (2026-11-24)

IRIX 5.3, from the same install disc image (`dist/eoe1.sw`, `dist/x_eoe.sw`, `dist/desktop_eoe.sw`, `dist/4Dwm.sw`), extracted by the record rule above (the repeated install paths were told apart by the next record's name).

| Item | SHA-256 |
|---|---|
| `usr/gfx/gfxinit` | `524c75008943e9fb7d6db74ae65414573661561f78acc222ef2f78375de91e54` |
| `usr/cpu/sysgen/IP20boot/gfx.o` (generic graphics ioctl layer) | `b2ac8c4dc9c7518241df067d34ddddb9b8ac937b62400fd96aa946feeca25467` |
| `usr/cpu/sysgen/IP20boot/rrm.o` (rendering resource manager: node switching, display-mode requests) | `00767fd570450ad22845d1f456decd4fe9efe1f1846ab6ed5442bd419b720a32` |
| `usr/bin/X11/X` (shell script that runs `gfxinit` and then `Xsgi`) | `26360a4ce1703fd6149f3007bf720dcce9d0e4e59be7390c86cd5da7c105225f` |
| `var/X11/xdm/Xservers` | `8864f49a1b252a67c5e7e35ec528d50197bf9ed0370d86adcbacf83b45909034` |
| `usr/lib/libdesktopFileicon.so` | `4cbc7519fc4db5b478445aadb6aab4c9845850b8872b74cefb6539a000d30c90` |
| `usr/lib/filetype/system/iconlib/Xlogo.fti` | `8b20f6e90de86248c2d238c42f92ae7c32693ad6467d293b867acf1895ff0fb2` |
| `usr/lib/X11/app-defaults/4DWm` | `d7f6ff3e37bca714f0a692e9bb9f9a286f19a6d923b7c83f03fc3096d5c6412b` |

IRIX 6.5 base media (the held 6.5 `lg1.a`, `kernel.o`, `lg1mc.so` and `Xsgi` above, plus):

| Item | SHA-256 |
|---|---|
| `usr/gfx/gfxinit` | `844c396b357a8207f3483f2a3cf7f4068b5701e8b931e703dfa20b6a2856a13b` |
| `usr/cpu/sysgen/IP20boot/gfx.o` | `4295be87a76062f37fd32b04348e1b9667c2629da48308ccb0ad80bab72ee3e2` |

Public header `usr/include/sys/lg1hw.h` and `lg1.h` from the public IRIX 4.0.5F root archive (`405Froot.tar.gz`, SHA-256
`040ca0a91b02c5bfc3d1a9df8b5cd7eee6ac689792770264c4356eaf1895a901`; `lg1hw.h` `5bede59fb3a17c7acf8ff12837ee959f49adba3b2e9fa2dd6260fceca1b5dc9c`): names and values only, as the other pages use it.

The IRIX source tree files cited by path are the IRIX kernel's IP20 machine code, the IRIX kernel's IP20 header, the PROM library's LG1 init routine, the PROM library's LG1 test-pattern routine,
the PROM library's colour setup code, the PROM's background code, the PROM's style header, the ide source directory (the ide CID test, the ide colour-map table, the ide GL test, the ide REX test, the ide VRAM test, the ide DMA stride test and the other `vdma` tests that issue the read command)
and the ide INT2 mask test, from the 6.5.7 tree, plus `6.5.5/f/root/usr/include/sys/gfx.h` from the 6.5.5 tree.

## IRIX 6.2 install media (shaded-drawing pages, 2026-11-25)

Two SGI-labelled CD images, each a volume header and an EFS filesystem holding a `dist/` tree of inst products (the install media of IRIX 6.2, IP20 Version 03131015 per the installed system's banner): part 1 of 2 (`525e068e82781b2c12ee6b58de11420f824741c3161db8a7c94808029bbe1928`) holds `eoe` and `x_eoe`, part 2 of 2 (`a6aaf159be8b976b50a64338ebc3881958feae1ca49b009ae2f2d41b92eb4d8c`) holds `sysadmdesktop`. The product archives use the record format described for 5.3 above: a record is found by its length-prefixed path, unique in each archive, and a non-zero `cmpsize` is `compress` format.

| Item | SHA-256 |
|---|---|
| `usr/gfx/arch/IP20LG1MC/libGLcore.so` (`eoe.sw.gfx`; the OpenGL renderer for the Entry board, read) | `d5e47aaed871a2dfe3b3da3d8f8a6e13719c102d368b858195026305351ca5c2` |
| `usr/gfx/arch/IP20LG1MC/libgl.so` (IRIS GL, constants only) | `d14e7192c8ec6272109a8f79b2560b39de45d0a714106d7325c3518d1742b189` |
| `usr/gfx/arch/IP20LG1MC/libGL.so` (the GLX client; not read) | `e635682e3e76f12b59cf11a0c99d954e2c4e358436c38a3b6b48b5ba0d71eda8` |
| `usr/cpu/sysgen/IP20boot/lg1.a` (6.2; context-default code) | `f6d177e2eb2a05df387c6d31a75b8a77e6473148dec08001764dca275e3a2c00` |
| `usr/cpu/sysgen/IP20boot/kernel.o` (6.2; searched for constants only) | `a86e87fd3d08a42d7c2bfd2df2d6a7b493d64cc921936bddfd88b2a60e45cdb3` |
| `usr/include/sys/lg1hw.h` (revision 1.28, names only) | `150090a9091397f445c47d01e6fc6d9c2aaea28efc25ea6930bbe348c6564ac8` |
| `usr/include/sys/lg1.h` | `545597703529772b2a28735a71bec2097513812349c51f649b7bae1c6c255cd8` |
| `usr/lib/X11/dyDDX/lg1mc.so` (`x_eoe.sw.Server`; command words and immediates) | `fbe0ff5bce91be67f788e136b421634e8e97395d15dec153081c3ec978d9ce2d` |
| `usr/gfx/arch/GENERIC/Xsgi` (strings only) | `cd2d1757c46b3dbd2f2dc811f5af0d910c36580a396b8016e1d79a176809a22f` |
| `usr/Cadmin/bin/clogin` (`sysadmdesktop.sw.clients`, part 2; symbols and strings) | `8d63080744252754cba0eb662e8dcdda1c6f8c2fead258705e809e92182d4888` |
| `usr/lib/X11/app-defaults/Clogin` | `d9042ebd8b3ede503be017a6f19d8fb26af5e7b440b35b0c9d3a5ff72791345e` |

The 6.2 objects are 32-bit big-endian MIPS ELF (the shared objects are stripped but export their routine names). The IRIX source files cited by the shaded-drawing pages are the ide GL test, the ide REX test, the ide VRAM test and the ide REX pattern test, from the 6.5.7 tree.

## IP20 PROM read for the power-on test (2026-11-26)

| Item | SHA-256 |
|---|---|
| IP20 PROM 070-8116-005 (4.0.5G), `ip20prom-070-8116-005-BE.bin`, the image whose addresses the Entry power-on test pages cite | `ae35c0971b594c9f028f79e2fd97bf45fbf170697b334d2ca8a4f46349d939bd` |

The ide source files cited with it are the ide colour-map test and the ide REX test, from the 6.5.7 tree.

## REX3 specification read for the stipple registers (2026-11-26)

Used only for the layout and names of the sibling REX3 chip, never as a REX1 fact; each statement taken from it is marked as a sibling expectation where it is used.

| Item | SHA-256 |
|---|---|
| REX3 Specification, revision 1.0 (Silicon Graphics, August 1993; the pages carry a proprietary and confidential banner) | `9abe890d1a806ed67c26647e9b7ab309072d4d2a8faf2c75af52cc1530b33917` |

## Files read for the video-option page (2026-11-26)

Already listed above and read again: the 5.3, 6.2 and 6.5 `lg1.a` and `lg1mc.so`, the 5.3 and 6.5 `kernel.o`, the 6.5 `gfxinit` and `Xsgi`, the 5.3 `Xsgi` (`ddxGetBoardInfo` only), the 6.2 and 6.5 `libgl.so` of the Entry arch (the board-info compatibility check) and the 4.0.5G PROM. New here:

| Item | SHA-256 |
|---|---|
| IP20 PROM 070-8116-004 (4.0.5D), `ip20prom.070-8116-004.BE.bin` | `e6e1f1ed90d5979ef5829f823c2a4ff65ea24c3273a2b065a8b71abeba97f82f` |
| `ide.IP20` from the 6.5 base media (an ECOFF executable; the Entry board-info routine at 0xa85694ac is read from it) | `5ede622efa1b55d199218ff2cf10fb4556289288125b0c0e627bbbd424a4fea0` |
| `usr/gfx/arch/IP20LG1MC/libgl.so` (6.5; the IRIS GL context set-up and the board-info compatibility check) | `1ccdbf47ae829449ecfaa4128db441a0c36f2dbc78c3229dc37a0292cda8ba32` |

The IRIX source files cited with it are the PROM library's LG1 init routine and the video board's own diagnostics under the ide source directory, from the 6.5.7 tree, and the published `lg1.h` of the 6.2 media.

## Files read for the dither pages (2026-11-26)

| Item | SHA-256 |
|---|---|
| `usr/gfx/arch/IP20LG1MC/libGLcore.so` (6.5; constants, the dither routines and the span set-up) | `7e0dcde0106d404be00342d3d6a9f0022ce61a24e397eee7354cf9670eb0fcb9` |

The 6.5 `libgl.so` above was read for the same context set-up. The 5.3, 6.2 and 6.5 `lg1mc.so`, `Xsgi`, `gfxinit`, both kernels, both PROMs and the `ide` image were also scanned for the 4 by 4 ordered-dither matrix (only the two `libGLcore.so` copies hold it). The REX3 specification (listed above) was read again for its dither, rounding and colour-register sections; its use stays the same: a sibling expectation, never a REX1 fact.

## Newport (REX3) pages, 2026-11-27

IRIX 6.5 base media, from the disc `irix6.5_foundation1.iso` (subsystems `eoe.sw.gfx`, `eoe.sw.base` and `x_eoe`); the 6.5.30 overlay
image is `Instalation_Tools_and_Overlays1.image`. The members of `ng1.a` were extracted with `ar x` and read as MIPS disassembly
from the toolchain image (`mips64-linux-gnuabi64-objdump`); no decompiler was run.

| Item | SHA-256 |
|---|---|
| `usr/cpu/sysgen/IP22boot/ng1.a` (6.5 base; members `newport_init.o`, `newport.o`, `newport_dma.o`, `newport_retrace.o`, `newport_tp.o`, `corona_i2c.o`; `initXMAP9` and `fbdepth` read in full; every `DCBDATA0` and `HOSTRW` access in all six members paired with its `DCBMODE` value by script) | `2cab6999585fced59f65bd2ea6e026afc1875cf948808370f18e8584a028962b` |
| `usr/lib/X11/dyDDX/ng1.so` (6.5 base; data tables `rex3Depths8`, `rex3Depths24`, `rex3Formats`, function `rex3Install24Map`; every `DCBDATA0` access paired with its `DCBMODE` value by script) | `4ff30c46ae2470691065ea5426824552d47bf4da49539e1ba056884700c66c71` |
| `usr/lib/X11/dyDDX/ng1.so` (6.5.30; the same three tables compared) | `c1c5c4d188d8861bbdbe06d5d78d6563d7ed512356d8a513d6d74ffd9073acce` |
| `sbin/hinv` (6.5 base; strings only) | `179e6fcef50d000480c73a644b47732fd5b933b41d422887ea5b4d0c51222c14` |

IRIX 6.5.7 source tree files cited by path: the PROM library's Newport init routine (`d52fe300...`),
the ide source directory (the ide visuals code, the ide visuals header, the ide REX3 GL test, the ide Newport init code, the ide REX3 test, the ide REX3 VRAM test,
the ide REX3 CID test) and the IP22 PROM start-up code, the IP22 PROM's EEROM code, the IP22 PROM's main module. The Newport hardware header (`sys/ng1hw.h`) is not in the tree.

Published specifications:

| Document | SHA-256 |
|---|---|
| REX3 Specification, revision 1.0, 13 August 1993 | `9abe890d1a806ed67c26647e9b7ab309072d4d2a8faf2c75af52cc1530b33917` |
| XMAP9 Specification, revision 2.1, 29 October 1993 | `01f286964acbf1a843483eaad0f4448221e686bc1ef5f7c76ef12bfc02fa64a1` |
| RO1 Specification | `d34e27959a9f30a152a86dd0536c58573aa06881ac05d3c3ff33efe369696937` |
| VC2 Specification, revision 2.0, 17 May 1993; text read in full, cursor-table figure read as an image | `fe4a6a0ec593254e97443ad9e4ab5811330576c603cc72d188260010c8542fbd` |
| GIO Bus specification, version 1.1 draft, 1992 | `5b8599ac622fe1b59de3357d664df5ccb943141813e6245849d5be02bd7b69f2` |
| MC Chip Specification | `03e7062abcb842ea067a81b785756ad5f0d2dd28944fcc313f79c6b2738a3472` |
| MUX Chip Specification | `232fabd4033011941045e82309eb649c8359cc897fef0aa6ae70c274fcb82ed3` |
| Brooktree Bt445 data sheet (image-only scan; not read) | `53df11f2aa802bb55632baf4526807dea1662ace6dfdc4d8b51c3ef4e222fe5c` |
| Mosel Vitelic MS622424 8K x 24 CMOS Color Map data sheet, Rev. 1.0, January 1995 | `fdce1e7522b4719206bf9c857285524cf7eb2a134c690b0629b7695e0f3d36d6` |
| Brooktree Product Databook 1991, Bt479 entry (L479001 Rev. E, preliminary), pages 4-481 to 4-499 | hash not recorded; read through the Library |

Public drivers: Linux v7.2-rc7 (`db2ddb87143519e20a95aa36c60b36107b736a58`) `include/video/newport.h` and
`drivers/video/console/newport_con.c`; NetBSD tree `07004b2a9dac23a1cdd33b76dc45b65be56c6f1f` `sys/arch/sgimips/gio/newport.c`,
`newportreg.h`.

## IP24 PROM read for the Newport bring-up (2026-12-12)

| Item | SHA-256 |
|---|---|
| `ip24prom-5.3revB10.bin`, IP24 PROM 5.3 Rev B10, part 070-9101-011 (512 KiB, flat, read as big-endian MIPS at 0xbfc00000) | `333a0b2e39bb828a28a758b6f633ae7290030129dc747297a1be68dc317b86ae` |
| `ip22prom-5.3revE.bin`, read again for the differences (see above) | `7b3eb33889bcc40c3dadc7093c06d3e221b6e2a5073acc556f62932b08b6cd8a` |

The MC specification (listed below) was read for the graphics-reset and GIO64 arbitration bits.

## VC2 cursor pages, 2026-11-27

| Item | SHA-256 |
|---|---|
| `ip22prom-5.3revE.bin`, an IP22 PROM image (512 KiB, flat, read as big-endian MIPS at 0xbfc00000): cursor routine at 0xbfc1d8c0, glyph loader 0xbfc1cd44, display enable at 0xbfc1d2bc | `7b3eb33889bcc40c3dadc7093c06d3e221b6e2a5073acc556f62932b08b6cd8a` |

The 6.5 base media `ng1.a` and `ng1.so` above were read again for the cursor routines (`newportPositionCursor`, `newportPrivate`
request 21001, `initVC2`, `initNg1Cursor`, `vc2LoadSRAM`, `newportInit`; `rex3DisplayCursor`, `rex3InstallCursor`, `rex3CursorOn`,
`rex3BlankScreen`) and for the six `rex3DrawImage`/`rex3ReadImage` routines. IRIX 6.5.7 source files cited by path:
the PROM library's timing tables (the table sets by board revision), the PROM library's VC1 cursor code,
the PROM's cursor header, the ide VC2 test and the MCO diagnostic header
(constants only: it says it copies the kernel's VC2 header, which is not in the tree). Public drivers, same revisions as above: Linux
`include/video/newport.h` and `drivers/video/console/newport_con.c`; NetBSD `newportreg.h` and `newport.c`.

## Files read for the window origin and clip page (2026-11-29)

IRIX 6.5 base media: the held `lg1.a` (member `light.o`), `lg1mc.so` and the `usr/gfx/arch/IP20LG1MC` `libgl.so` and `libGLcore.so` listed above
(`light.o` re-read for `lightValidateClip`, `lightComputeSmask1` and `lightComputeSmask2to4`; `lg1mc.so` for `rexValidateClip` and every `XYWIN` store;
`libgl.so` for `gl_getxywin` and `__subtri_rgb`). New here:

| Item | SHA-256 |
|---|---|
| `usr/sbin/bongo` (6.5 base; IRIS GL screen saver "Octahedra"; import table and `.rodata` names only) | `0b195eb8ce20c80b3421d033a36527d152724d452fa195e44c6773c5b3fafed8` |

The REX3 specification listed above was read again for the `LENGTH32` and `ZPATTERN` passages (sections 3.5.4.2 and 3.8.1); used only for the sibling chip.

## Files read for the clear and pattern section (2026-12-04)

IRIX 6.5 base media: the held `usr/gfx/arch/IP20LG1MC/libgl.so` (`1ccdbf47...`, read for `clear`, `setpattern`, `defpattern` and `__sboxf`), `usr/sbin/bongo` (`0b195eb8...`,
read in full: `init_objects`, `run`, the data words `patter` and `poff`), and the two IP20 PROMs listed above (command-word immediates only). New here, from `usr/share/catman/g_man/cat3/standard/` of the same media:

| Item | SHA-256 |
|---|---|
| `clear` (manual page `clear(3G)`) | `8245a5c5c33ba36cd61f9c2c425d399402bebb12ba410d0b9de7e0d6542ff470` |
| `setpattern` (manual page `setpattern(3G)`) | `71504df1635837996b89e9708e1448d04b9a129321bc105b7a856a06fc609d7d` |
| `defpattern` (manual page `defpattern(3G)`) | `d879a94742901b48045e25383ed2304336b0dbbdea5b0405c3204d376d1619d9` |

The ide diagnostic source for the LG1 board and the standalone graphics library were read from the IRIX source tree for command words only; the page cites them as "the ide source".
