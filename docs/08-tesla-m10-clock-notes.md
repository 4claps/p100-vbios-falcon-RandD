# Related: Tesla M10 clocks

Notes from the same session on a Tesla M10 (4× GM107 Maxwell dies on one board), used as an
expert store beside the P100s. The M10 has no software clock control, and under load each die
sits below the top of its own clock list.

## Software controls tested

| Control | Result |
|---|---|
| `nvmlDeviceSetGpcClkVfOffset` | rc=6 (Not Found) |
| `nvidia-smi -ac 2600,1306` | "Setting applications clocks is not supported" |
| `nvidia-smi -lgc` / `-lmc` | "not supported" |
| `--auto-boost-default` | "not supported" |
| Power limit | Fixed at 53 W per die (default = max) |

## Clocks under load

30 s of FP32 FMA stress per die (the kernel from issue #3, built for sm_50):

| Load | Clock | Power | Temp | Throttle reason |
|---|---|---|---|---|
| One die | 1150 MHz | 35 W of 53 W | 40 °C | `0x2` applications clocks setting |
| Three dies at once | 1150–1163 MHz | 34–35 W each | 32–42 °C | `0x2` |

`clocks.max.graphics` reads 1202 MHz, while the supported-clock list goes up to 1306 MHz.

## What the vBIOS says

vBIOS `82.07.BC.00.01` to `.04`, one image per die, identical apart from about 170 bytes.

| Table (PERF_PTRS index) | Content |
|---|---|
| Performance table v0x40 [0] | P0 (id `0x0f`): graphics 1080 MHz, memory 2600 MHz |
| P-state clock range [12] | P0 graphics range 1080 to 2613 MHz, so no clock cap here |
| V/F table [13] | Frequency-to-voltage-index records from 1098 MHz (idx 19) to 2613 MHz (idx 77); **1150 MHz = idx 21, 1202 MHz = idx 23** |
| Voltage table v0x50 [3] | 0.6 V and 1.2 V limit fields |

No table holds 1150 or 1202 as a plain clock limit; both values appear only as V/F points. Our
reading, unverified: the cap comes from the voltage limit and the driver's boost policy, not
from a clock field. Raising it would most likely mean raising the voltage.

## PCIe

The M10 has a PLX PEX 8747 switch with each die on its own Gen3 x8 link.

| Slot upstream link | One die alone | All four dies at once (each) | Aggregate |
|---|---|---|---|
| Gen3 x8 | 5.9 / 6.6 GB/s | 1.45 / 1.63 GB/s | 5.8 / 6.5 GB/s |
| Gen3 x16 | 6.5 / 6.6 GB/s | 3.1–3.2 / 3.4–4.0 GB/s | **12.6 / 14.2 GB/s** |

(host→card / card→host, pinned 128 MiB copies.) An x16 slot doubles the aggregate when all dies
copy at once. A single die is still limited by its own x8 link.
