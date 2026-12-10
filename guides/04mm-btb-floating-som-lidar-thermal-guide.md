# 0.4 mm Fine-Pitch & Floating Board-to-Board Interconnects (1.5–4.0 mm Stack, 10–120P) for SOM Carrier Boards, Industrial LiDAR & Thermal Modules

Modern embedded System-on-Modules (SOMs), uncooled infrared/SWIR thermal camera cores, and compact solid-state LiDAR modules routinely pack **60, 80, 100, or 120 pins** onto ultra-dense **0.4 mm pitch board-to-board (BTB)** interfaces—often placing two to four connectors in parallel on a single carrier board.

As module density climbs and multi-board assemblies face tighter optical alignment tolerances and continuous mechanical vibration, hardware engineers must make two critical decisions early in PCB layout:
1. **Rigid vs. Floating 0.4 mm BTB:** When is a rigid fine-pitch stack (`1.5–4.0 mm`, `10–120P`) optimal, and when should you switch to a **floating 0.4 mm BTB** (`±0.4 mm X/Y`, `±0.3 mm Z`)?
2. **How to qualify a resilient second source** without risking solder-joint fatigue, coplanarity defects, or unverified thermal drift?

Below is a practical engineering selection guide backed by WCJM's live 3D catalog and public reliability lab test summaries.

---

## 1. Rigid 0.4 mm Fine-Pitch BTB Matrix (`CBB063–CBB068` + `CBB069`, 1.5–4.0 mm, 10–120P)

For SOM-to-carrier interfaces (such as 100-pin 1.5 mm / 3.0 mm mezzanine stacks) and high-density infrared sensor readout boards (such as 70-pin / 80-pin 3.0 mm or 4.0 mm stacks), a modular single-plug architecture allows designers to select exact inter-board clearance in **0.5 mm increments** without changing the module plug footprint:

| WCJM Series | Role | Pitch | Pin Counts | Mated Stack Height | Interactive Browser 3D Preview |
|---|---|---|---|---|---|
| **`CBB069-XXPXX-XX`** | Plug (Male) | 0.4 mm | 10–120P (steps of 10) | Pairs with CBB063–CBB068 | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb069-xxpxx-xx#model-3d) |
| **`CBB063-XXSXX-XX`** | Receptacle (Female) | 0.4 mm | 10–120P | **1.5 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb063-xxsxx-xx#model-3d) |
| **`CBB064-XXSXX-XX`** | Receptacle (Female) | 0.4 mm | 10–120P | **2.0 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb064-xxsxx-xx#model-3d) |
| **`CBB065-XXSXX-XX`** | Receptacle (Female) | 0.4 mm | 10–120P | **2.5 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb065-xxsxx-xx#model-3d) |
| **`CBB066-XXSXX-XX`** | Receptacle (Female) | 0.4 mm | 10–120P | **3.0 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb066-xxsxx-xx#model-3d) |
| **`CBB067-XXSXX-XX`** | Receptacle (Female) | 0.4 mm | 10–120P | **3.5 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb067-xxsxx-xx#model-3d) |
| **`CBB068-XXSXX-XX`** | Receptacle (Female) | 0.4 mm | 10–120P | **4.0 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/cbb068-xxsxx-xx#model-3d) |

### Public 20-Item Reliability Lab Benchmarks (`CBB063 / CBB066 + CBB069`)
Download the full public redacted English test summary directly (no login required):
- [WCJM `CBB063 / CBB066 / CBB069` 20-Item Reliability Test Summary PDF](https://www.wcjmconnect.com/reports/wcjm-cbb063-cbb066-cbb069-reliability-test-summary.pdf)

Recorded highlights (all **PASS**):
- **LV 214 PG19 Environmental Sequence** (thermal, humidity, and corrosive stress conditioning)
- **-40 °C and +125 °C / 1,000-Hour Thermal Aging**
- **40-Cycle Temperature-Humidity Cycling** with `< 1 µs` electrical discontinuity limit
- **6-Day Cyclic Salt Spray Endurance**

---

## 2. When to Switch to Floating 0.4 mm / 0.5 mm BTB (`CBB169/170` & `CBB023/024/025`)

Rigid 0.4 mm connectors excel when two PCBs are aligned by precision mechanical standoffs and mated in controlled factory fixtures. However, **four real-world failure modes** signal that a **floating board-to-board connector** is the safer engineering choice:

1. **Multi-Connector Over-Constraint:** Placing 2 to 4 rigid fine-pitch connectors on the same pair of PCBs transfers positional tolerance mismatch directly into solder-joint shear stress during reflow and thermal cycling.
2. **Optical Active Alignment (Cameras, SWIR & Solid-State LiDAR):** When an image sensor board is actively aligned to a lens barrel or optical housing prior to adhesive curing, a floating mechanism absorbs **±0.4 mm X/Y** and **±0.3 mm Z** offset without stressing the backend processing board.
3. **Blind Mating Inside Sealed Enclosures:** Mobile robots, AGVs, and UAV payloads frequently require blind vertical insertion inside milled aluminum housings.
4. **High-G Continuous Vibration & Shock:** Floating contact springs decouple micro-motion between stacked boards, preventing fretting corrosion and momentary contact opens.

### WCJM Floating BTB Reference Options
| WCJM Series | Pitch | Pin Count | Mated Height | Float Range | Verified 3D & Public Lab Evidence |
|---|---|---|---|---|---|
| **`CBB169-60P1C-01` + `CBB170-60S1C-01`** | **0.4 mm** | 20–60P | **3.0 mm** | X/Y ±0.4 mm, Z ±0.3 mm | [Interactive 3D](https://www.wcjmconnect.com/products/floating-board-to-board/cbb169-xxxxx-xx#model-3d) · [SnapMagic CBB169-60P1C-01](https://www.snapeda.com/parts/CBB169-60P1C-01/WCJM/view-part/) · [SnapMagic CBB170-60S1C-01](https://www.snapeda.com/parts/CBB170-60S1C-01/WCJM/view-part/) |
| **`CBB023` + `CBB024` / `CBB025`** | **0.5 mm** | 20P | **8.0 mm** / **15.0 mm** | X/Y floating | [Interactive 3D](https://www.wcjmconnect.com/products/floating-board-to-board/cbb023-20s1x-xx#model-3d) · [23-Test Summary PDF (EMTEK USCAR-2 12.1 Grms Vibration, 35 g Shock, 1000BASE-T1 VNA, LV 214 PG19 — All PASS)](https://www.wcjmconnect.com/reports/wcjm-cbb023-cbb024-cbb025-reliability-test-summary.pdf) |

---

## 3. Five Engineering Checks Before Locking a 0.4 mm Second Source

1. **Confirm Full Mated Stack & Drawing First:** Especially on taller 0.4 mm stacks such as **3.5 mm (`CBB067`)** and **4.0 mm (`CBB068`)**, always verify the latest controlled 2D drawing for effective contact wipe length, mating guide chamfer, and PCB land pattern before freezing gerbers.
2. **Verify Multi-Connector Placement Tolerance:** When using two or more 100P 0.4 mm connectors side by side on a SOM carrier board, check pick-and-place fiducial placement right next to each connector pair and verify post-reflow coplanarity.
3. **Require 100% AOI at the Connector Factory:** At 0.4 mm pitch, even a single bent gull-wing lead causes open circuits on high-speed MIPI CSI-2, PCIe, or Gigabit Ethernet lanes. WCJM runs ±0.005 mm in-house tooling, ~90% automated assembly, and **100% AOI CCD inspection** on every production reel.
4. **Match High-Temperature & Vibration Profiles to the Real Enclosure:** Request full thermal aging (`125 °C / 1,000 h`), salt spray, and vibration test records aligned to your industrial or mobility operating envelope.
5. **Validate Matched Pairs Physically:** Order sample reels early and run cross-section solder inspection, insertion/withdrawal force checks, and high-speed eye/VNA continuity checks on prototype carrier boards.

---

## 4. Open Engineering Resources & Sample Support

- **All 0.4 mm Board-to-Board Connectors:** [wcjmconnect.com/products/board-to-board/04mm](https://www.wcjmconnect.com/products/board-to-board/04mm)
- **All Floating Board-to-Board Connectors:** [wcjmconnect.com/products/floating-board-to-board](https://www.wcjmconnect.com/products/floating-board-to-board)
- **Open 104-Series Specification Repository (GitHub):** [github.com/wcjm-connectors/wcjm-precision-connectors](https://github.com/wcjm-connectors/wcjm-precision-connectors)
- **Factory Certifications:** Intertek IATF 16949:2016 (USI YELPK5), Intertek ISO 9001:2015, and ISO 14001:2015 — details at [wcjmconnect.com/factory/manufacturing-quality](https://www.wcjmconnect.com/factory/manufacturing-quality)
- **Controlled 2D Drawings, STEP Models & Free Samples:** Submit your pin count and mated height at [wcjmconnect.com/rfq](https://www.wcjmconnect.com/rfq) or email `leon@wcjmconnect.com`.
