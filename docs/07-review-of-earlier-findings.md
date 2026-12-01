# Review of docs 01, 02 and 04

An independent check of the earlier analysis against the same `p100-gpu0.rom` dump (vBIOS
`86.00.4D.00.01`, SHA-256 in `data/SHA256SUMS`). The table work holds up. Several statements
about the ROM layout and the flash procedure do not.

## Confirmed

- **Table locations and values (doc 02).** An independent parser, JadeRover's
  [Nvidia-vBIOS-Clock-Power-Tweaker](https://github.com/JadeRover/Nvidia-vBIOS-Clock-Power-Tweaker),
  finds the same values at the same offsets: core clocks 1190 / 1190 / 1328 / 1328 MHz, power
  250,000 mW at `0xcdfc` and `0xce00`, PCI device `0x15F8`. All six proposed patch sites hold
  the bytes doc 02 lists.

## Corrections

| Earlier statement | What the ROM shows |
|---|---|
| `0xfe54`–`0x26000` is an encrypted PMU/ACR firmware partition, and `0xfee4` is a window into it (doc 01) | `0xfe00`–`0x20800` is the **UEFI GOP image**: `55 AA` at `0xfe00`, PCIR code type 3, EFI signature `0x0EF1`, machine x64, compression type 1. The high entropy at `0xfee4` is the compressed EFI driver. The truly opaque block is `0x20800` to about `0x26000` (entropy 7.8 to 7.95). |
| Zero falcon ucode exists anywhere in the ROM (doc 01) | `0x26800`–`0x33800` has entropy around 6.6 to 6.8, typical of unencrypted falcon code. Not proven, but "zero" is too strong. |
| The GP100 PMU is a RISC-V Falcon (doc 01) | GP100 uses the classic Falcon. RISC-V Falcons arrived in later generations. |
| The PCI image-length/checksum fields are already bogus, so do not fix them (docs 02 and 04) | Both PCI images checksum correctly: the 8-bit sums of `0xa00`–`0xfe00` and `0xfe00`–`0x20800` are both 0. A patch written with an SPI programmer must re-fix the image-0 checksum byte, because no tool will do it. |
| Flash with `nvflash -f`, read back with `nvflash -r 3 > file` (doc 04) | Stock nvflash refuses modified Pascal images with "BIOS Cert 2.0 Verification Error" (community reports). The doc 04 flow would abort at the flash step. The only route is an SPI programmer (see doc 05). The read-only dump command is `nvflash --save file.rom`. |

## Still unknown

- **Whether GP100 boots a modified image.** JadeRover reports edited VP-table clocks booting on
  consumer and Quadro Pascal cards written with a programmer. The only P100 report we found
  (Level1Techs, 2023) is a programmer cross-flash of a Quadro GP100 image, which did not work;
  a different BIOS is not the same test as an edited P100 image.
- **What decides the offset range** that the CMP 100-100 gets and the P100 does not (doc 06).
