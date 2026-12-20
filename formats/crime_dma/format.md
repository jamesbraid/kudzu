<!-- generated from formats/crime_dma/format.toml by defs-gen - do not edit, change the source -->
<!-- SPDX-License-Identifier: BSD-3-Clause -->
<!-- defs-gen 5 -->
<!-- input sha256 1c0d7ab4eb6184ac8f03b109f1584e4607422790445fe2ffa0805859a3106dbf -->

# Pixel-DMA request the IRIX kernel builds for the O2 renderer

Software table, not a register map: the size of the kernel's pixel-DMA request, how long it polls for idle and the ioctl request number that carries it. The CRIME registers it drives are described in the crime repository.

Unit `crime_dma`, macro prefix `CRIME`.
Default source: shipped IRIX O2 graphics objects, per software/video/crime.md.

Every item has a grade: established, observed, software expectation, inferred, approximation or unknown. A grade says how the item was derived from its source; it does not claim the item was measured on silicon.

## Constants

| Constant | Value | Grade | Source | Description |
|---|---|---|---|---|
| `DMA_IOCTL` | 0x55f2 | inferred | shipped IRIX O2 graphics objects, per software/video/crime.md | Request number of the kernel pixel-DMA ioctl |
| `DMA_POLL_LIMIT` | 0x7a120 | established | shipped IRIX O2 graphics objects, per software/video/crime.md | Polls the kernel makes for idle before the pixel DMA gives up |
| `DMA_REQ_BYTES` | 0x28 | established | shipped IRIX O2 graphics objects, per software/video/crime.md | Size of the kernel pixel-DMA request |
