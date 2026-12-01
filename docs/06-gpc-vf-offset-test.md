# Software clock offset: not available on Tesla P100

Issue #3 reported that `nvmlDeviceSetGpcClkVfOffset` raises a **CMP 100-100** (also GP100)
from 1328 to 1518 MHz with no ROM change. We ran the proposed check on Tesla P100 PCIe. The
driver reports a zero offset range and rejects any non-zero request, so this route does not
apply to the P100.

## Setup

- 2× Tesla P100 PCIe 16 GB, `10de:15f8`, subsystem `10de:118f`
  - vBIOS `86.00.4D.00.01` and `86.00.41.00.06`
- Driver 580.196.07, Linux, stock ROMs, 150 W limit (250 W maximum)

## Result

| Check | CMP 100-100 (issue #3) | Tesla P100 PCIe (both cards) |
|---|---|---|
| `nvmlDeviceSetGpcClkVfOffset` exported | yes | yes |
| `nvmlDeviceGetClockOffsets` range, P0 and P2 | [-1800, +1200] | **[0, 0]** |
| `nvmlDeviceSetGpcClkVfOffset(+13)` | accepted | **rc=999 (Unknown Error)**, readback +0 |
| `clocks.max.graphics` afterwards | 1518 MHz at +200 | **1328 MHz** (unchanged) |
| `nvmlDeviceSetGpcClkVfOffset(0)` | rc=0 | rc=0 |

No Xid or AER errors were logged, and the offset was restored to 0 straight away.

## What it means

- **The vBIOS route is the only one left on P100.** Both card types carry the same 1328.58 MHz
  record and the same all-zero Overclocking Table, yet only the CMP gets an offset range. So
  something else grants the range: another vBIOS field, or a driver policy keyed to the SKU. We
  have not found which. Diffing a CMP 100-100 image against the P100 images may show it.
- **The issue's measurement is still good news for the vBIOS edit.** It shows GP100 silicon
  running at 1518 MHz at about 60 W in an FP32 load, so the V/F curve does not stop at 1328.
  If a patched image boots, a 1450 to 1480 MHz ceiling looks reachable.

## Why the clock ceiling matters on P100

In an LLM inference workload with a 150 W limit, a P100 sat at **1328 MHz on 99% of busy
samples**, with no throttle reasons set and about 53 W average draw (130 W peak). The clock
ceiling is the only limiter; raising the power limit alone does not raise the clock.
