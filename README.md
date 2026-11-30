# hw_ep_riser — PCIe CEM 90° Riser ↔ SlimSAS x8 (Jetson AGX Orin as PCIe Endpoint)

<p align="center">
  <a href="docs/img/top.png"><img src="docs/img/top.png" width="49%" alt="m2ep riser — TOP view (3D render)"></a>
  <a href="docs/img/bottom.png"><img src="docs/img/bottom.png" width="49%" alt="m2ep riser — BOTTOM view (3D render)"></a>
</p>

<p align="center"><em>Current hardware revision — 6-layer, 95.00 × 35.00 × 1.6 mm PCB (TOP / BOTTOM)</em></p>

Open-source hardware — KiCad design files for the **m2ep riser card**: a small
90° adapter that lets a **Jetson AGX Orin devkit act as a PCIe endpoint (EP)
device driven by a remote host over one standard SlimSAS cable**.

## What this card is for

The AGX Orin devkit exposes its second PCIe controller (C5) on a PCIe CEM
slot. Flashed to endpoint mode, the devkit becomes a PCIe *device* — but a
server has no CEM receptacle to plug it into, and the devkit's slot is
vertical. This card is the missing adapter in the middle:

```
Remote HOST (EPYC socket / PCIe switch downlink)
   │   SlimSAS SFF-8654 8i cable, ≤40 cm, straight-through
   ▼
┌─ m2ep riser card ──────────────────────────┐
│  CEM x16 edge fingers (x8 electrical)      │
│  on-card TX↔RX crossover                   │
│  SlimSAS 8i receptacle, cable exits top    │
└────────────────────────────────────────────┘
   ▼
Jetson AGX Orin devkit — side PCIe slot (C5, EP mode)
```

- The card stands in the Orin's CEM slot: x16 full-length edge fingers,
  x8 electrical lanes (PCIe Gen4-ready).
- A standard SlimSAS 8i cable runs from the card's top edge to the remote
  host — cable exits horizontally, parallel to the board.
- **On-card TX↔RX crossover** means a straight (non-flipped) cable just works.
- Result: the remote host enumerates the Orin as a PCIe endpoint — driver
  development, DMA benchmarks, SoC-to-SoC PCIe links — without opening the
  server chassis.

The card is **fully passive**: no redriver/retimer, no clock fanout, no power
switching. Slot power only; both sides run their own reference clock (SRNS).

## Status

| Item | Value |
|---|---|
| PCB | 6 layers, 95.00 × 35.00 × 1.6 mm |
| Routing | 0 unrouted nets, DRC 0 errors / 0 unconnected / 0 silkscreen (12 hole-class warnings disclosed, prototype-acceptable) |
| Signal integrity | 16 differential pairs @ 85 Ω, intra-pair skew ≤ 0.127 mm (measured max 0.100 mm) |
| Vias | 979 total, incl. 69 blind/buried (check fabricator capability before ordering) |
| Surface finish | ENIG |
| Fabrication data | Gerber (13 layers), Excellon drill, CPL, BOM — `fab/` |
| Design files | KiCad 10 project |

## Key Features

- **CEM x16 edge fingers** (x8 electrical), full-length per CEM spec, PRSNT1#/
  PRSNT2# strapped locally
- **SlimSAS SFF-8654 8i receptacle** (TE 2356320-1), right-angle edge-mount,
  cable exits the top edge outward — see [docs/img/cable_outward.png](docs/img/cable_outward.png)
- **On-card TX↔RX crossover** — straight cable, no flip cable needed
- **PERST# breakout header** (3-pin): `1 PERST_BUF → Orin J30 pin32` ·
  `2 GND → J30 pin20` · `3 NC`
- **Independent reference clocks (SRNS)** — REFCLK pins NC on both ends
- Gold-finger corners with R0.8 fillets; ENIG; model row pitch verified
  against TE STEP model (74/74 solder terminals on pads, max offset 0.055 mm)

<p align="center">
  <a href="docs/img/pad_align.png"><img src="docs/img/pad_align.png" width="60%" alt="SlimSAS model-to-pad registration check"></a>
</p>

## Repository Contents

| Path | Description |
|---|---|
| `pcb/m2ep_routed_ecn033_final.kicad_pcb` | PCB layout (current revision) |
| `pcb/*.kicad_pro` / `*.kicad_prl` | KiCad 10 project files |
| `fab/` | Fabrication package: Gerber, drill, CPL, BOM, `README.md` (order notes), `SHA256SUMS.txt`, `PROVENANCE.json` |
| `docs/img/` | 3D renders used above |

## Getting Started

1. Flash the Orin C5 controller to endpoint mode (BPMP config + kernel DTS).
2. Wire the PERST# header: pin 1 → Orin 40-pin header **pin 32 (GPIO09)**,
   pin 2 → pin 20 (GND).
3. Connect the SlimSAS cable (≤40 cm) to the remote host port.
4. Power the devkit first, then the host; check `lspci` on the host side.

## Fabrication

Blind/buried vias are used (sequential lamination) — confirm your fabricator
supports them before ordering, and do not convert them to through-vias.
Gold-finger edge requires bevel; ENIG finish. The fab package `README.md`
lists order parameters and all manufacturing notes.

## License

AGPL-3.0 (see `LICENSE`)

---

*Sibling open-source hardware: [hw_ic_key](https://github.com/dataxcash/hw_ic_key) (secure key vault) ·
[hw_ic_k1](https://github.com/dataxcash/hw_ic_k1) (master gate card) · [hw_ic_k2](https://github.com/dataxcash/hw_ic_k2) (worker data-plane card)*
