# Where the vBIOS chip is on a Tesla P100 PCIe (PH400) board

The vBIOS flash is **U12**, a **Winbond W25Q40EW** (4 Mbit, 1.8 V, SOIC-8). It sits on the
**front (heatsink) side**, just below the GPU package, beside crystal **Y1**. It can only be
reached with the heatsink removed. We could not find this location documented anywhere else.

![Front side of the P100 PH400 board with U12 marked](../images/p100-ph400-front-board-map.svg)

*Front side, power connector on the left, bracket end on the right. Traced from a stitched
video of a real board, so positions are close but not to scale.*

## The chip

| Item | Value |
|---|---|
| Designator | U12 |
| Top marking | `winbond` / `25Q40EWNIG` / `1738` |
| Part | Winbond W25Q40EW: 4 Mbit (512 KiB) SPI NOR flash |
| Supply | **1.8 V** (1.65 to 1.95 V). Do not connect it to a 3.3 V programmer without a 1.8 V adapter. |
| Package | SOIC-8, 150 mil (`N`), industrial temperature (`I`), lead-free (`G`) |
| Date code | 1738 (2017, week 38) |
| Pin 1 | The corner with the moulded dot, nearest crystal Y1 |
| Neighbour | Y1, a crystal marked `T270` |

The size matches NVIDIA's P100 PCIe product brief, which lists a 4 Mbit vBIOS EEPROM. An
nvflash `--save` dump is about 270 KB (the image only). A programmer read returns the full
512 KiB chip, so compare only the matching part against an nvflash dump.

## Reading it with a programmer

Hardware: CH341A programmer, **1.8 V adapter**, SOIC-8 clip. The card is out of the PC and
unpowered; the programmer powers the chip.

```sh
flashrom -p ch341a_spi -c W25Q40EW -r p100-read1.rom
flashrom -p ch341a_spi -c W25Q40EW -r p100-read2.rom
sha256sum p100-read*.rom      # both reads must match before anything is written
```

Powering the chip in-circuit also feeds part of the board's 1.8 V rail, so the first detect
can fail. Reseat the clip and try again.

## Board identification

| Item | Value |
|---|---|
| Board | PH400 |
| PCB silkscreen | `180-1H400-0AAB-C02` |
| Card label | `699-2H400-0201-520` |
| PCIe | x16 contacts on the top edge in the front view; key notch toward the bracket |
| Opposite edge | Two runs of gold contacts. These match the NVLink bridge connectors of the Quadro GP100, which uses the same board design. Tesla P100 does not use them. *(Inferred from the layout, not confirmed.)* |
| Bracket end | Unpopulated display connector footprints (J1 to J4) and a pad grid. The Tesla has no outputs. |
| Power | One 8-pin EPS 12 V connector, plus unpopulated alternate connector footprints |

## Other parts identified

| Ref | Part | Function | Side |
|---|---|---|---|
| G1 | GP100 + 4× HBM2 | GPU and memory on one package | Front |
| Y1 | Crystal, marked `T270` | Reference clock | Front, beside U12 |
| U10 | NKS CS7105 | Power part, SOIC-8 (not the flash) | Front, by the 7-phase bank |
| U507 | ST STM32F051C8T6 | Board microcontroller | Back |
| — | ON Semi NCP4206 | Multi-phase PWM controller with I2C, likely the GPU core rail | Back |
| U51x | ON Semi NCP81174 | 4-phase PWM controller for a second rail | Back, near U516 |

The front carries a 9-phase bank (left of the GPU) and a 7-phase bank (right of the GPU). We
have not confirmed which rail each one powers.
