# 0.5 mm Fine-Pitch Board-to-Board Connectors (3.0–5.0 mm Stack Heights, 10–80P): Long-Term Supply & Migration Checklist

Industrial test instruments, uncooled thermal imaging cores, spectroscopy readout boards, and embedded System-on-Module (SOM) carrier boards often stay in production for 7 to 12 years. Yet many designs built around legacy **0.5 mm pitch, 10–80 pin mezzanine board-to-board (BTB) connectors** at **3.0, 3.5, 4.0, 4.5, or 5.0 mm mated heights** now face product-change notices (PCNs), legacy series phase-outs, or unpredictable 16–24 week allocation lead times.

When qualifying a long-term matched pair or second-source 0.5 mm BTB interconnect, matching pitch and nominal pin count on paper is never enough. This engineering guide walks through the stack-height architecture, public third-party reliability benchmarks, and pad-to-mating qualification checklist using the **WCJM `10BBC050` 0.5 mm fine-pitch BTB family** as a concrete, test-verified reference.

---

## 1. Full Stack-Height Matrix: 0.5 mm Pitch (3.0 mm to 5.0 mm, 10–80 Pins)

A clean multi-height mezzanine family lets hardware teams keep a single standardized plug footprint on the sensor/module board while adjusting the mated board-to-board clearance solely through the carrier-board receptacle height.

In the **WCJM `10BBC050`** series (manufactured in-house in Kunshan under Intertek IATF 16949:2016, ISO 9001:2015, and ISO 14001:2015, ~15-day standard production lead time), one plug series pairs cleanly across **five discrete mated stack heights**:

| WCJM Series | Role | Pitch | Pin Counts | Mated Stack Height | Interactive Browser 3D Preview |
|---|---|---|---|---|---|
| **`10BBC050-H30-BPXXXXX`** | Plug (Male) | 0.5 mm | 10, 20, 30, 40, 50, 60, 70, 80P | 3.0 / 3.5 / 4.0 / 4.5 / 5.0 mm (by mated receptacle) | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/10bbc050-h30-bpxxxxx#model-3d) |
| **`10BBC050-H30-BSXXXXX`** | Receptacle (Female) | 0.5 mm | 10–80P | **3.0 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/10bbc050-h30-bsxxxxx#model-3d) |
| **`10BBC050-H35-BSXXXXX`** | Receptacle (Female) | 0.5 mm | 10–80P | **3.5 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/10bbc050-h35-bsxxxxx#model-3d) |
| **`10BBC050-H40-BSXXXXX`** | Receptacle (Female) | 0.5 mm | 10–80P | **4.0 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/10bbc050-h40-bsxxxxx#model-3d) |
| **`10BBC050-H45-BSXXXXX`** | Receptacle (Female) | 0.5 mm | 10–80P | **4.5 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/10bbc050-h45-bsxxxxx#model-3d) |
| **`10BBC050-H50-BSXXXXX`** | Receptacle (Female) | 0.5 mm | 10–80P | **5.0 mm** | [View 3D Model](https://www.wcjmconnect.com/products/board-to-board/10bbc050-h50-bsxxxxx#model-3d) |

> **Direct ECAD / 3D STEP Access:** Verified 3D STEP models for exact ordering part numbers such as **`10BBC050-H30-BP02000`** and **`10BBC050-H30-BS02000`** are also published under the official *Created by WCJM* catalog on SnapMagic for instant import into Altium Designer, KiCad, OrCAD, and Autodesk Fusion:
> - [10BBC050-H30-BP02000 on SnapMagic](https://www.snapeda.com/parts/10BBC050-H30-BP02000/WCJM/view-part/)
> - [10BBC050-H30-BS02000 on SnapMagic](https://www.snapeda.com/parts/10BBC050-H30-BS02000/WCJM/view-part/)

---

## 2. Public Third-Party & In-House Reliability Verification (`10BBC050`)

For optical spectrometers, digital detector readout modules, industrial HMI panels, and thermal camera assemblies, catalog datasheets should always be backed by verifiable test evidence—not marketing adjectives.

WCJM publishes a **public redacted English Reliability Test Summary PDF** for `10BBC050` covering **20 test suites (4 EMTEK third-party accredited lab reports + 16 WCJM Kunshan 55-instrument lab groups, all PASS)**:

- **Direct Download (no login required):** [WCJM `10BBC050` Public Reliability Test Summary PDF](https://www.wcjmconnect.com/reports/wcjm-10bbc050-reliability-test-summary.pdf)

Key recorded benchmarks inside the public summary include:
1. **Mechanical Vibration & 50 g Shock (EMTEK 3rd-Party, GMW3172-2018):** Verified continuous electrical integrity with zero unacceptable micro-discontinuity under high-G vibration and 50 g mechanical shock.
2. **High-Temperature Endurance (130 °C / 1,000 Hours):** Sustained contact resistance stability and insulator dimensional integrity well above typical 85 °C / 105 °C industrial board enclosures.
3. **14-Day Salt Spray Corrosion Resistance:** Protects gold-over-nickel contact interfaces deployed in outdoor, marine, or humid industrial sensor enclosures.
4. **Insulator Flammability & CTI Verification (EMTEK 3rd-Party):** Verified high-temperature LCP housing safety and reflow durability.

---

## 3. Matched-Pair Migration vs. Single-Sided Replacement: 6-Point Engineering Checklist

Whenever an engineering team responds to a legacy 0.5 mm BTB phase-out, the first architectural decision is **Matched-Pair Qualification** (replacing both plug and receptacle together) versus **Single-Sided Mating** (keeping a frozen third-party module side while changing only the carrier board).

**Best Practice:** Always qualify a **complete matched pair (`10BBC050-H30-BP` + `10BBC050-Hxx-BS`)** whenever both PCBs are under your design control. If a legacy module is locked and single-sided evaluation is explored, never rely on pitch and nominal height alone—verify all six items below with controlled 2D drawings and physical samples:

1. **PCB Land Pattern & Courtyard Overlay:** Compare pad width, pitch cumulative tolerance across 50–80 pins, inner-row keep-out zone, and solder mask dam clearances.
2. **Pin-1 Orientation & Keying Symmetry:** Confirm whether Pin 1 numbering runs clockwise or zig-zag across odd/even rows and verify mechanical polarization bosses.
3. **Mated Stack-Height Tolerance Stack-Up:** Account for PCB bow/twist, solder paste thickness (~0.10–0.15 mm), and board-to-board standoff tolerances—especially on **5.0 mm** tall stacks (`H50-BS`) where lateral leverage increases during unmating.
4. **Retention Tabs / Peel-Off Reinforcement:** Check whether the existing carrier board relies on metal hold-down solder nails (`bosses` / metal brackets) to resist PCB peel forces during field servicing.
5. **Coplanarity & AOI Inspection:** On 60P–80P fine-pitch headers, insist on **100% automated optical inspection (AOI)** at the connector factory (coplanarity strictly controlled to prevent head-in-pillow or open solder joints after lead-free reflow).
6. **Physical Mating & Contact Resistance Bench Test:** Measure insertion/withdrawal force curves, initial vs. post-thermal-cycle low-level contact resistance (LLCR), and signal continuity across high-speed differential or low-noise analog detector channels.

---

## 4. Requesting Controlled Drawings, 3D STEP Files & Free Samples

For teams currently migrating long-lifecycle 50P, 60P, or 80P 0.5 mm BTB designs (including 3.0, 3.5, 4.0, 4.5, and 5.0 mm mated heights):

- **Full 0.5 mm BTB Family Overview:** [wcjmconnect.com/products/board-to-board/05mm](https://www.wcjmconnect.com/products/board-to-board/05mm)
- **Public 104-Series Machine-Readable Spec Index (GitHub):** [github.com/wcjm-connectors/wcjm-precision-connectors](https://github.com/wcjm-connectors/wcjm-precision-connectors)
- **Engineering & Sample Requests:** Submit your pin count and target stack height via [wcjmconnect.com/rfq](https://www.wcjmconnect.com/rfq) or email `leon@wcjmconnect.com` to receive controlled 2D PDF approval drawings, sanitized 3D STEP files, full unredacted test logs (under NDA), and evaluation samples directly from our Kunshan factory.
