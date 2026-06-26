<div align="center">

# DCENT_axe — The Open-Source Bitcoin Micro-Miner With a Voice

### D-Central's open-hardware Bitaxe-class miner line — one design language, six ASIC generations, and a LoRa mesh radio on *every* board.

[![Hardware License: CERN-OHL-S-2.0](https://img.shields.io/badge/Hardware-CERN--OHL--S--2.0-1f6feb)](LICENSE-HARDWARE)
[![Firmware License: GPL-3.0](https://img.shields.io/badge/Firmware-GPL--3.0-3fb950)](https://github.com/DCentralTech/DCENT_OS)
[![Status: Open-Hardware Design (Pre-Fabrication)](https://img.shields.io/badge/status-open--hardware%20design%20(pre--fab)-d29922)](#-honest-status--roadmap)
[![Manufacturing: JLCPCB-buildable](https://img.shields.io/badge/manufacturing-JLCPCB--buildable-8957e5)](#-manufacturing--the-salvage-moat)
[![By D-Central Technologies](https://img.shields.io/badge/by-D--Central%20Technologies-f7931a)](https://d-central.tech/)
[![Made in Laval, Québec](https://img.shields.io/badge/made%20in-Laval%2C%20Qu%C3%A9bec%20%F0%9F%87%A8%F0%9F%87%A6-da3633)](https://d-central.tech/)

**Open-source DIY Bitcoin miner · Bitaxe alternative · salvaged-ASIC home miner · solo/lottery mining space heater · off-grid LoRa mesh · BM1397 / BM1398 / BM1366 / BM1368 / BM1370 / BM1362 · ESP32-S3 · KiCad open hardware**

</div>

---

## What is DCENT_axe?

**DCENT_axe is D-Central Technologies' own open-source Bitcoin micro-miner — a complete open-hardware product line, not "just another Bitaxe firmware fork."** It is the home/solo counterpart to our industrial [DCENT_OS](https://github.com/DCentralTech/DCENT_OS) firmware: a family of D-Central-branded, **salvage-fed, JLCPCB-buildable, Bitaxe-class boards** that span six chip generations — **BM1397 / BM1398 / BM1366 / BM1368 / BM1370 / BM1362** — across three frozen form factors (**Single**, **Quad**, **Hex**).

The product is built around one idea the rest of the DIY-miner ecosystem doesn't have:

> **Every DCENT_axe board carries an onboard SX1262 LoRa mesh radio *and* a universal accessory connector.** It is a mining board with an off-grid voice baked in — telemetry, found-block beacons, and owner-authenticated control over kilometers, with no Wi-Fi, no internet, and no cloud.

This repository holds the **open-hardware design files** (KiCad projects, the binding mechanical/electrical/BOM contracts, and the JLCPCB fabrication toolchain). The **firmware** that runs on these boards is [DCENT_OS for ESP devices](https://github.com/DCentralTech/DCENT_OS) — the ESP32-S3 member of the DCENT_OS family — and is owned in its own workstream.

> ⚠️ **Read this first — honest status.** DCENT_axe is an **active open-hardware design at the pre-fabrication stage.** The mechanical contract, BOM, and common-platform schematic are locked; KiCad layout, first-article fabrication, and live bring-up are the work ahead. **No performance, certification, or hashrate claim is final until a fabricated board mines a real accepted share.** See [Honest Status & Roadmap](#-honest-status--roadmap) — we tell you exactly what is confirmed vs. pending, the same way our other open-source tools do.

---

## Table of Contents

- [Why DCENT_axe](#why-dcent_axe)
- [DCENT_axe vs. the field](#dcent_axe-vs-the-field)
- [The product line — three form factors × six chips](#-the-product-line--three-form-factors--six-chips)
- [The differentiator — LoRa mesh on every board](#-the-differentiator--lora-mesh-on-every-board)
- [The shared platform & the BAP accessory port](#-the-shared-platform--the-bap-accessory-port)
- [Firmware — DCENT_OS for ESP devices](#-firmware--dcent_os-for-esp-devices)
- [Technical reference (the deep dive)](#-technical-reference-the-deep-dive)
- [Manufacturing & the salvage moat](#-manufacturing--the-salvage-moat)
- [Honest status & roadmap](#-honest-status--roadmap)
- [Repository layout](#-repository-layout)
- [Build & verify (the toolchain)](#-build--verify-the-toolchain)
- [The D-Central open-source ecosystem](#-the-d-central-open-source-ecosystem)
- [Governance & contributing](#-governance--contributing)
- [Licensing, certification & legal](#-licensing-certification--legal)
- [About D-Central Technologies](#-about-d-central-technologies)

---

## Why DCENT_axe

The DIY Bitcoin-miner scene (Bitaxe, NerdAxe, NerdQAxe, the ESP-Miner/AxeOS firmware family) proved that a single hand-builder can run real SHA-256 silicon at home. DCENT_axe takes that proof and re-engineers it as a **manufacturable, sovereign, salvage-fed product line** — built by a company that has repaired thousands of these chips.

| The home-miner problem | The DCENT_axe answer |
|---|---|
| New ASICs cost $12–50/chip and feed e-waste | **Salvaged, graded ASICs** pulled from dead S17/T17 donors — ~$0–2/chip from a 2,500+ repaired-miner moat |
| One board = one chip generation, one heatsink, one case | **Universal mechanical contract** — one heatsink/case fits every chip per form factor; a new chip is a *re-skin*, not a respin |
| Wi-Fi-only telemetry dies the moment your network does | **Onboard SX1262 LoRa mesh** on *every* board — off-grid telemetry, block beacons, owner-gated control |
| Closed firmware, mandatory dev fees, cloud lock-in | **GPL-3.0 firmware, zero forced dev fee, 100% local** — runs [DCENT_OS for ESP](https://github.com/DCentralTech/DCENT_OS) with a built-in AI/MCP control server |
| "Open source" that you still can't actually build | **CERN-OHL-S-2.0 open hardware** with the *real* JLCPCB toolchain, LCSC part numbers, and an honest DFM cost model in-repo |
| A space heater that screams from boot | **Cut-hash-before-noise** safety posture inherited from the DCENT_OS line |

**The market differentiator in one sentence:** the cheapest fully-JLCPCB-assembled Bitaxe-class board you can build *except* the hand-soldered salvaged ASIC — with a LoRa mesh radio and a universal accessory bus that nothing else in the category ships.

---

## DCENT_axe vs. the field

| | **DCENT_axe** | Bitaxe (Ultra/Supra/Gamma) | NerdQAxe++ | NerdMiner |
|---|---|---|---|---|
| ASIC mining | ✅ BM1397→BM1362 (6 gens) | ✅ single gen per board | ✅ 4× | ❌ ESP32 CPU lottery (not an ASIC) |
| Open hardware | ✅ CERN-OHL-S-2.0 | ✅ | ✅ | ✅ |
| Open firmware | ✅ GPL-3.0 (DCENT_OS for ESP) | ✅ ESP-Miner/AxeOS | ✅ | ✅ |
| **Onboard LoRa mesh** | ✅ **mandatory SX1262 on every board** | ❌ | ❌ | ❌ |
| **Universal accessory bus (BAP)** | ✅ frozen 1×6 on every SKU | partial | partial | ❌ |
| **Built-in AI / MCP control** | ✅ (via DCENT_OS for ESP) | ❌ | ❌ | ❌ |
| **Salvaged-ASIC economics** | ✅ captive donor stream | new chip | new chip | n/a |
| One heatsink/case across generations | ✅ universal contract | ❌ | ❌ | n/a |
| Form factors | Single / Quad / Hex | Single / Hex | Quad | stick |

DCENT_axe is intentionally *compatible-by-convergence* with the ecosystem it admires — it shares the ESP32-S3 + BM13xx silicon language so the community's knowledge transfers — while adding the sovereignty layer (mesh + accessory bus + AI control) that turns a hobby board into a product.

---

## 🧩 The product line — three form factors × six chips

The line is a **family** because of one binding rule (the [Universal Mechanical Contract](UNIVERSAL_MECHANICAL_CONTRACT.md), locked 2026-06-26):

> For each form factor, the **board outline + mounting holes + heatsink interface + connector placement + ESP32-S3 / LoRa / BAP placement are FROZEN across every chip generation.** The *only* things that change per chip are the **ASIC swap-zone** (footprint + exposed pad + via-stitch), the **core-buck output voltage/inductor sizing**, and an **optional 0.8 V aux LDO** (BM1370/BM1362 only).

That single law is what lets one heatsink and one case fit every generation, and lets a SKU re-skin to a new chip without a mechanical respin.

| | **Single** | **Quad** | **Hex** |
|---|---|---|---|
| Bitaxe analog | Ultra / Supra / Gamma | NerdQAxe++ (PC-cooler) | Bitaxe-Hex / supraHex |
| Outline | 56.54 × 99.76 mm | 89.0 × 165.0 mm | 84.5 × 129.5 mm |
| Layers | 4 | 4 (→6 if routing forces) | 6 |
| Cluster | 1× ASIC | 4× ASIC, 2×2 | 6× ASIC, 2col × 3row |
| Heatsink | off-the-shelf ~40 mm Bitaxe block | **Intel LGA115x PC/gaming cooler** | D-Central custom Hex block |
| Power input | 5.5×2.1 mm barrel | XT30 / 12 V | XT30 / power lugs |
| Fan control | EMC2101 (single fan) | EMC2302 (dual) | EMC2302 (dual) + temp sensor |

**Lead board: `DCENT_axe BM1397` (Single).** BM1397 is the cheapest chip, has the deepest D-Central salvage pool (dead S17/S17 Pro/T17 donors), and the best-documented driver. A bad salvage pull scraps one ~$5 single-chip board, not a multi-chip assembly — so the single-chip board absorbs yield risk while the platform is proven. Grade every chip on [`asic-tester`](https://d-central.tech/) before assembly.

> **Why Quad rides a PC cooler:** the Quad envelope matches the NerdQAxe++ so a **standard Intel LGA115x CPU/gaming cooler bolts straight on** — the quiet, cool, high-overclock "Bitaxe Quad we never had," built by riding the mature PC-cooling ecosystem instead of a bespoke block.

---

## 📡 The differentiator — LoRa mesh on every board

Mesh is **core product DNA, not an accessory.** Every SKU carries a mandatory onboard **Ebyte E22-900M22S** (true Semtech SX1262 + TCXO + LC match + RF switch + shield, LCSC `C411293`, FCC ID `2ALPH-E22900M22S`) in a frozen, ground-moated board corner.

**The load-bearing rule that makes "BAP *and* LoRa on every board" possible:**

> **The SX1262 is on its own dedicated SPI bus — NEVER on the BAP.** The BAP is a UART-only accessory service; the radio gets a private SPI bus so a UART-mode accessory can never knock the radio offline. This is the direct, non-negotiable consequence of putting *both* a BAP and a LoRa radio on every board.

**What the mesh does (firmware `dcentaxe-lora` crate):**
- A lightweight **DCENT mesh** stack — `Telemetry`, `BlockFound`, `Identify`, owner-authenticated `Command`, and `Ack` — reusing the BAP's `$…,<TOK>,…*XX` NMEA-style grammar.
- Off-grid fleet visibility: hashrate, temperature, and "I found a block" beacons across kilometers with no Wi-Fi/internet.
- Owner-gated control posture (the same security stance as the rest of the DCENT line).

> ⚠️ **Firmware status:** `dcentaxe-lora` is currently a host-tested **scaffold behind a default-OFF Cargo feature, not yet wired into the `dcentaxe` binary.** A non-functional "LoRa enabled" indicator would be a lying dashboard, so wiring it in is a deliberate, gated follow-up. The radio *hardware* is in the locked BOM; the *firmware integration* is on the roadmap.

DCENT_axe's mesh is harmonized with its sibling [**DCENT_Raven**](https://github.com/DCentralTech) (a LoRa-mesh accessory for *existing* Bitaxes) — same silicon, opcodes, and mesh vocabulary; the only difference is wiring (Raven carries its own MCU as a BAP host; DCENT_axe puts the radio directly on the main ESP32-S3).

---

## 🔌 The shared platform & the BAP accessory port

Every SKU forks **one common platform** (see [`COMMON_PLATFORM_SCHEMATIC_SKELETON.md`](COMMON_PLATFORM_SCHEMATIC_SKELETON.md)):

- **ESP32-S3-WROOM-1 N8R8** (`C2913201`) — host MCU. *Non-octal PSRAM is deliberate:* it keeps GPIO33–37 free for the LoRa/accessory budget. **Do not swap to an octal-PSRAM variant.**
- **TI TPS546D24A** (`C507280`) — a single 40 A digital PMBus core buck that serves 1→6 chips. Its output voltage is a register write, so a per-chip re-skin needs **no power respin** — only a value change.
- **Data-only USB-C** (ESP32-S3 native USB-Serial-JTAG — no PD, no bridge IC), **EMC2101** fan controller, and an addressable status LED.

**The BAP (J4) — the universal accessory bus, frozen on every board:**

A **1×6, 2.54 mm through-hole header** with an identical pinout on every SKU: `+5V / GND / GPIO39 / GPIO40 / GPIO41 / GPIO42`. It is **firmware-muxed** (`AccessoryMode {None, BapTouch, W5500Lan}`, mutually exclusive):

| J4 pin | Net | BAP-UART role | W5500-LAN SPI role |
|---|---|---|---|
| 1 | +5V | power | power |
| 2 | GND | GND | GND |
| 3 | GPIO39 | **UART TX** | MISO |
| 4 | GPIO40 | **UART RX** | MOSI |
| 5 | GPIO41 | (spare) | SCLK |
| 6 | GPIO42 | (spare) | CS |

J4 is the mate for the sibling [`dcent-lan-bitaxe`](https://github.com/DCentralTech) W5500 Ethernet add-on and the BAP-Touch pogo jig — which is why **the pinout and width are frozen: never widen J4** (it breaks pogo and accessory compatibility).

---

## 🦀 Firmware — DCENT_OS for ESP devices

DCENT_axe boards run **DCENT_OS for ESP devices**, the ESP32-S3 member of the [DCENT_OS](https://github.com/DCentralTech/DCENT_OS) family — a clean-room Rust rewrite (ESP-IDF v5.3+, GPL-3.0), **not** a fork of ESP-Miner (protocol reference only).

- **World's-first built-in MCP (Model Context Protocol) server** → every board is an AI-controllable miner *and* a smart space heater.
- **9 Rust workspace crates**: `dcentaxe` (binary) + `-asic` / `-hal` / `-core` / `-bap` / `-lora` / `-mining` / `-stratum` / `-stratum-v2`.
- **Drives** BM1397 (Max) / BM1366 (Ultra) / BM1368 (Supra) / BM1370 (Gamma/GT), with Stratum V1/V2.
- Shares **one DCENT Design Language** with the industrial DCENT_OS firmware — convergence by design, never shared code.

The firmware is **owned separately** from these board designs: board changes don't touch the firmware crate, and firmware changes don't touch KiCad — unless a task explicitly crosses that boundary. For firmware work, see the DCENT_OS for ESP project.

---

## 🔬 Technical reference (the deep dive)

This is the part we promised would be a holy grail. Everything below is the *real* engineering contract the KiCad work obeys, with live LCSC part numbers and explicit confidence tags. Full source documents are linked.

### Locked common-platform BOM (LCSC part numbers)

<details>
<summary><b>Click to expand the full common-platform Bill of Materials</b></summary>

| # | Block | Part | LCSC | Confidence |
|---|---|---|---|---|
| B1 | Host MCU | ESP32-S3-WROOM-1 **N8R8** (non-octal PSRAM → frees GPIO33–37) | `C2913201` | **CONFIRMED** |
| B2 | Core VRM | **TI TPS546D24A** 40 A integrated PMBus buck (digital Vout, on-chip V/I/temp telemetry, I²C 0x24) | `C507280` | **CONFIRMED** |
| B2i | Core inductor | ~0.47 µH, ≥30 A Isat (Sunlord MWSA1004S-R47MT or Coilcraft SLC1175) | pending | LIKELY |
| B3 | 3.3 V logic rail | AMS1117-3.3 LDO **or** AP63203WU-7 buck (cleaner for Wi-Fi+LoRa) | `C6186` / `C780769` | **CONFIRMED** |
| B4 | ASIC↔ESP UART level shift | TXU0202DCUR 3.3 V↔1.8 V (one pair at the ESP↔first-chip boundary) | `C5186957` | **CONFIRMED** |
| B5 | ASIC clock | Active 25.000 MHz 3.3 V HCMOS oscillator (YXC, 1.8–3.3 V safe) | `C669088` | LIKELY |
| B6 | Fan controller | Microchip **EMC2101** (ext-diode junction temp + tach + autonomous fan LUT) | `C626968` | **CONFIRMED** |
| B7 | USB-C (data only) | TYPE-C-31-M-12 + USBLC6-2SC6 ESD + 2× 5.1 kΩ CC (native USB-Serial-JTAG) | `C165948` / `C7519` / `C23186` | **CONFIRMED** |
| B8 | **BAP connector** | J4 1×6, 2.54 mm THT header (UART service; W5500-LAN reuses pads) | PinHeader_1x06 | **CONFIRMED** |
| B9 | **SX1262 LoRa** | Ebyte **E22-900M22S** module (own dedicated SPI bus, never on the BAP) | `C411293` | **CONFIRMED** |
| B9a | LoRa RF isolation | TDK MPZ2012S601AT000 ferrite bead + 10 µF + 100 nF on the radio's 3.3 V feed | `C21519` | **CONFIRMED** |
| B9b | LoRa antenna | u.FL/IPEX jack `C88373` **or** helical T1-915M `C726086` (3 dBi, at the cert limit) | `C88373` / `C726086` | **CONFIRMED** |
| B10 | Status LED | 1× addressable RGB WS2812B-2020 (1 GPIO) | `C965555` | LIKELY |
| B11 | Config EEPROM | **NONE** — config in ESP32-S3 flash (NVS / LittleFS) | omit | **CONFIRMED** |
| B12 | Display | Pluggable 0.91″ 128×32 SSD1306 I²C OLED on an off-board header | header only | **CONFIRMED** |
| B13 | Tinker side-port | Qwiic / STEMMA-QT 4-pin I²C (optional) | `C160404` | LIKELY |

The four *truly irreducible* Extended-feeder parts are the **TPS546, the E22 LoRa, the TXU0202, and the 25 MHz XO**; everything else is Basic-tier or removable via documented cheapening levers. Full BOM, per-SKU deltas, and certification analysis: [`UNIVERSAL_BOM_LOCK.md`](UNIVERSAL_BOM_LOCK.md).

</details>

### ESP32-S3 GPIO map (proving ASIC-UART + BAP + LoRa coexist)

<details>
<summary><b>Click to expand the provisional GPIO assignment</b></summary>

| Function | GPIO(s) | Owner |
|---|---|---|
| ASIC UART TX → chain | 17 | ASIC |
| ASIC UART RX ← chain | 18 | ASIC |
| ASIC reset (broadcast) | 1 | ASIC |
| Core-buck enable | 10 (and/or 46) | VRM |
| Fan PWM / tach | 11 / 14 | fan (⚠️ keep LoRa MOSI off GPIO14) |
| I²C SDA / SCL | 47 / 48 | TPS546, EMC2101, OLED, Qwiic |
| Status LED (WS2812) | 4 | LED |
| **BAP header** | 39 / 40 / 41 / 42 | BAP-UART **or** W5500-LAN SPI (mutually exclusive) |
| **LoRa SPI** SCLK / MOSI / MISO / NSS | 5 / 6 / 7 / 15 | SX1262 (private bus) |
| **LoRa** BUSY / DIO1 / NRESET | 16 / 21 / 8 | SX1262 |

A non-octal WROOM-1 leaves ~14 clean free GPIO against the ~6–7 the LoRa block needs — a comfortable budget. *The LoRa pin numbers are provisional and locked against the real KiCad netlist before routing.* Full net list: [`COMMON_PLATFORM_SCHEMATIC_SKELETON.md`](COMMON_PLATFORM_SCHEMATIC_SKELETON.md).

</details>

### Chip support matrix (the ASIC swap-zone)

The swap-zone is sized to **8 × 8 mm** so the largest die in the family drops in; all generations share the exposed-pad centroid so one heatsink lands identically regardless of chip.

| Chip | Footprint pads | Pad-span (mm) | Package | Work-mode | Footprint status |
|---|---|---|---|---|---|
| **BM1397** (lead) | 34 (32 sig + split EP) | 7.87 × 7.20 | 32-SON/DFN ~8×8, 0.48 mm | SW-midstate AsicBoost | ✅ corrected & in-repo |
| BM1366 | 30 | 5.83 × 6.53 | small SON/QFN ~0.50 mm | HW version-roll | ✅ in `_geometry/` |
| BM1368 | 32 | 5.83 × 7.03 | SON/QFN 0.502 mm | HW version-roll | ✅ in `_geometry/` |
| BM1370 | 32 | 7.83 × 7.03 | LQFN ~8 mm, 0.502 mm | HW version-roll | ✅ in `_geometry/` |
| BM1398 | — | — | unpublished | SW-midstate (9-byte) | ❌ first-article-measured |
| BM1362 | — | — | unpublished | HW version-roll (11-byte) | ❌ first-article-measured |

**Per-chip swap-zone rules:** EP centroid fixed at the heatsink-pattern centre · windowed EP paste ~50–70% (never 100% flood) · tented/epoxy-filled via-in-pad stitch · hot-air keep-out ring protecting the ESP32-S3 + LoRa modules · ASIC marked **DNP / excluded from the JLCPCB CPL** on every SKU. Full contract: [`UNIVERSAL_MECHANICAL_CONTRACT.md`](UNIVERSAL_MECHANICAL_CONTRACT.md) §1.

### `DCENT_axe BM1397` design targets

| Metric | Design target | Confidence |
|---|---|---|
| Hashrate | ~400 GH/s @ ~15 W (~37 J/TH) | design target — not yet measured on a fabricated board |
| Core power | ~10–20 A class @ ~1.1–1.3 V → forces a 4-layer minimum | CONFIRMED rule |
| All-in cost | ~$20–23 @ qty 30 (~$18–21 @ qty 100) | ⚠️ needs a live JLCPCB quote |
| Geometry | 56.54 × 99.76 mm Single, 4-layer, ENIG | CONFIRMED outline |

---

## 🏭 Manufacturing & the salvage moat

DCENT_axe is **cheapest-fully-JLCPCB-assembled except the ASIC** — which D-Central hand-solders:

1. The ASIC is marked **DNP and excluded from the JLCPCB CPL**, so the pick-and-place program never touches it.
2. **Windowed exposed-pad paste (~50–70% grid coverage — never a 100% flood)** + a **tented/epoxy-filled via-in-pad stitch** under the EP into the GND/thermal plane.
3. A **hot-air keep-out ring** protects the ESP32-S3 and LoRa modules during hand-reflow.
4. **ENIG finish** is the family default (flat, coplanar lands for fine-pitch dies).

**The salvage moat is the cost advantage.** D-Central has repaired 2,500+ miners; its captive stream of dead S17/T17 hashboards yields graded BM1397 dies at ~$0–2 each versus $12–50 for new chips — turning industrial e-waste into home space heaters. **Chip-generation choice dominates chip count** (4× BM1370 beats 6× BM1366 on TH/s, J/TH, and assembly), so the line leads with the cheapest, deepest-salvage chip and scales up.

> ⚠️ Every cost figure in this repo is a worked estimate and **needs a live JLCPCB quote before the BOM and geometry are locked.** Full DFM strategy, panelization, feeder economics, and the cost framework: dossier doc 04 (linked below).

---

## ✅ Honest status & roadmap

We hold ourselves to the same standard as [DCENT_Toolbox](https://github.com/DCentralTech/DCENT_Toolbox): **state plainly what is proven and what is not.** DCENT_axe is a serious open-hardware design that has **not yet been fabricated or mined on.**

| Area | Status |
|---|---|
| Universal mechanical contract (outline / holes / heatsink / placement) | ✅ **LOCKED** 2026-06-26 |
| Common-platform schematic skeleton + GPIO map | ✅ **DRAFTED & locked** (becomes KiCad source-of-truth at ERC-0) |
| Common-platform BOM (core ICs) | ✅ **CONFIRMED** part numbers (TPS546, ESP32-S3, E22 LoRa, TXU0202, USB-C, EMC2101) |
| BM1397 / BM1366 / BM1368 / BM1370 ASIC footprints | ✅ **in-repo** (BM1398/BM1362 are first-article-measured) |
| JLCPCB fabrication toolchain (gate / autoroute / package) | ✅ **ported** into `dcent-axe-BM1397/scripts/` |
| Firmware ASIC drivers (BM1397/1366/1368/1370) | ✅ **exist** in DCENT_OS for ESP |
| KiCad layout (schematic → place → route → DRC-0) | 🔜 **NEXT** (Phase 1) |
| LoRa firmware wired into the binary | ⏳ scaffold only (default-OFF Cargo feature) — deliberate follow-up |
| Live JLCPCB cart / final BOM cost | ⏳ pending live quote |
| First-article fabrication + bring-up | ⏳ pending |
| Real accepted share on hardware | ⏳ **the bar for any performance claim** |
| FCC modular-grant cert lock / Canada (ISED) clearance | ⏳ see [Licensing, certification & legal](#-licensing-certification--legal) |

**Roadmap:**
- **Phase 0 — DONE & committed:** firmware LoRa/mesh crate, universal mechanical contract + BOM lock + geometry pack, ported KiCad/JLCPCB toolchain, BM1397 Single/Quad/Hex variants.
- **Phase 1 — NEXT:** build the universal common-platform schematic in KiCad, ERC → 0.
- **Phases 2–4 — per SKU:** place → layer-stack → RF-moat keepout → route (hand-route the SX1262 feedline) → copper pours → DRC-0 → JLCPCB gate → fabrication package.
- **Phase 5:** cross-verify + first-article bring-up runbooks.

---

## 📁 Repository layout

```
dcent-axe/
├── README.md                              ← you are here
├── UNIVERSAL_MECHANICAL_CONTRACT.md       ← binding mech law (frozen vs. per-chip)
├── COMMON_PLATFORM_SCHEMATIC_SKELETON.md  ← shared electrical platform (blocks, nets, GPIO map)
├── UNIVERSAL_BOM_LOCK.md                  ← locked LCSC parts + certification analysis
├── PHASE0_READINESS.md                    ← toolchain go/no-go checklist
├── _geometry/                             ← KiCad-read dims + corrected ASIC footprints + outlines
│   ├── GEOMETRY_PACK.md
│   └── footprints/                        ← BM1397 (corrected) + BM1366/68/70
├── dcent-axe-BM1397/                      ← LEAD board (Single/Quad/Hex) — scaffolded + scripts/
├── dcent-axe-BM1368/                      ← next SKU to build out
└── dcent-axe-{BM1398,BM1366,BM1370,BM1362}/  ← future SKU placeholders
```

The full **hardware-fork dossier** (the deep reference behind every decision — ecosystem analysis, chip/donor matrix, board specs, JLCPCB cost/DFM, sovereignty catalog, firmware plan, roadmap, LoRa-RF addendum, and the Ember One BM1362 reference) lives at `docs/dev/2026-06-25-dcent-axe-hardware-fork/`.

---

## 🛠 Build & verify (the toolchain)

Board work uses the proven KiCad → JLCPCB toolchain (PowerShell + the `kicad-superior` MCP):

```powershell
# Pre-fabrication gate: ERC / DRC / BOM / CPL
dcent-axe-BM1397/scripts/pre_jlcpcb_gate.ps1 -Strict

# Bulk autoroute (Freerouting 2.1.0)
dcent-axe-BM1397/scripts/run_freerouting.ps1 -MaxPasses 30
```

**KiCad discipline (load-bearing):** the schematic is the source of truth · snapshot the PCB before every MCP op · **hand-route the RF feedline and controlled-impedance nets — never autoroute the SX1262 feedline.**

Firmware (host-testable crates, on the [DCENT_OS for ESP](https://github.com/DCentralTech/DCENT_OS) workspace):

```bash
cargo test -p dcentaxe-lora --target x86_64-pc-windows-msvc   # mock SPI/GPIO host tests
# Full firmware image needs the xtensa-esp32s3-espidf toolchain (not host-buildable).
```

---

## 🌐 The D-Central open-source ecosystem

DCENT_axe is the home/micro-miner corner of a broader open-source mining stack:

- **[DCENT_OS](https://github.com/DCentralTech/DCENT_OS)** — open-source firmware for industrial Antminers (S9→S21) *and* the ESP32-S3 firmware that runs on DCENT_axe.
- **[DCENT_Toolbox](https://github.com/DCentralTech/DCENT_Toolbox)** — the local-first CLI to scan, unlock, audit, flash, and prove across mining hardware.
- **DCENT_Raven** — a LoRa-mesh accessory for *existing* Bitaxes (same silicon and mesh vocabulary as DCENT_axe).
- **DCENT_LAN_Bitaxe** — a solderless W5500 Ethernet add-on that mates with the frozen BAP (J4) header.
- **DCENT Expansion Pack** — open-hardware ESP32 Wi-Fi/OLED/temperature bridge.

All under one roof at **[github.com/DCentralTech](https://github.com/DCentralTech)**.

---

## 🤝 Governance & contributing

D-Central Technologies stewards the project's direction and decides which contributions merge upstream; contributors retain full fork rights under the open licenses. This preserves user freedom while keeping a clear, accountable design authority — the same model as DCENT_OS and DCENT_Toolbox.

Because this is **safety-relevant mining hardware** (high current, hot silicon, an intentional radio), contributions to the electrical, thermal, mechanical, or RF contracts are reviewed against the binding documents in this repo. Start with the [Universal Mechanical Contract](UNIVERSAL_MECHANICAL_CONTRACT.md) §5 conformance checklist before proposing a board change.

---

## ⚖️ Licensing, certification & legal

- **Hardware designs:** **CERN-OHL-S-2.0** (strongly-reciprocal open hardware) — see `LICENSE-HARDWARE`.
- **Firmware:** **GPL-3.0** (DCENT_OS for ESP devices).
- **No hardcoded credentials, no cloud tether, no forced dev fee** — community-facing, fully auditable.

**Radio certification (read before building or selling a unit with the radio installed):**
- **FCC:** the SX1262 module carries FCC ID `2ALPH-E22900M22S` (Single Modular Approval, Part 15.247). This grant is **inheritable only under conditions**: max antenna gain **≤ 3 dBi, same type**; the finished product must carry a **`Contains FCC ID: 2ALPH-E22900M22S`** label; the radio must not be co-located with another transmitter; 20 cm separation; and the assembled miner still needs Part 15 Subpart B unintentional-radiator compliance (the ASIC + buck switching noise is yours).
- **Canada (ISED):** **NOT cleared.** No IC certification number was found for this module — you **cannot** print "Contains IC:" on the product. A Canadian SKU needs a separate ISED certification (RSS-247) or an already-IC-certified module swap.
- **EU:** the 915 MHz part is the US/Canada-band variant; an EU SKU would use the 868 MHz E22 with its own CE-RED file and firmware TX duty-cycling.

> **No performance, efficiency, or certification claim in this repository is final until first-article bring-up plus a real accepted share.** This is research/prototype open hardware — build, mine, and operate only hardware you own, in compliance with your local radio and electrical regulations.

---

## 🏢 About D-Central Technologies

**[D-Central Technologies](https://d-central.tech/)** is Canada's leading Bitcoin mining technology company — founded **2016 in Laval, Québec**, self-described **"Mining Hackers."** With **2,500+ miners repaired** and **400+ products**, D-Central's core angle is turning institutional and industrial ASIC miners into Bitcoin space heaters for home use — and building the open-source tools, firmware, and now **open hardware** to do it.

DCENT_axe is that philosophy in silicon: **home miners deserve hardware they can build, audit, repair, mesh, and own** — fed by the e-waste the industry throws away.

> *Stack sats. Heat your home. Own your hardware. Send a raven.*

---

<div align="center">

**Topics / keywords:** `bitcoin` `bitcoin-mining` `open-source-miner` `open-hardware` `bitaxe` `bitaxe-alternative` `diy-bitcoin-miner` `asic-miner` `solo-mining` `lottery-mining` `space-heater` `bm1397` `bm1366` `bm1368` `bm1370` `bm1362` `esp32-s3` `lora` `sx1262` `lora-mesh` `off-grid` `kicad` `jlcpcb` `cern-ohl-s` `salvaged-asic` `nerdqaxe` `dcent` `d-central` `rust-firmware` `mcp`

Built with ⚡ by [D-Central Technologies](https://d-central.tech/) · Laval, Québec 🇨🇦

</div>
