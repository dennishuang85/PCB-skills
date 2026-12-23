---
name: pcb-skills
description: >-
  Comprehensive rules and review guide covering schematic design, PCB placement,
  power/copper-pour/ground-return design, general routing, and high-speed differential
  and length-matching practices. Includes the mandatory redline against arbitrarily
  changing default rules, 6 schematic rules (IC-centric, functional grouping, signal-flow,
  connectivity-driven, direct wires, minimal net labels), 8 placement & package rules
  (including 0805 or larger uniform package sizing), 4 power/pour/grounding rules
  (no copper under inductors, separated PGND/DGND/AGND star return via 0-ohm resistor,
  2/4-layer copper pour and dead-copper/peninsula removal), 10 general routing rules
  (including solder-bridging prevention for adjacent IC pins and via-to-pad clearance,
  plus component thermal/width balance and VBUS/VBAT trace-width/via ampacity baselines),
  and 2 high-speed rules (diff-pair crossover priority and serpentine length matching).
  Use when designing schematics or PCBs, reviewing schematic/PCB screenshots or project
  files (KiCad, EasyEDA/JLCEDA, Altium Designer), or configuring PCB DRC rules.
---

# PCB skills (Schematic, Placement, Grounding, Routing & High-Speed Rules)

This skill enforces core engineering rules and practical boundaries across schematic capture, PCB placement, power and ground design, general/high-speed routing reviews (KiCad, EasyEDA/JLCEDA, Altium Designer, or layout screenshots), and DRC rule generation.

---

## 0. Mandatory Redline: Never Alter Default Rules Arbitrarily

- **Do Not Modify Default Rules Without Authorization**: The AI must never alter the default iron rules or baseline parameters in this skill, nor arbitrarily change existing default schematic conventions, routing rules, or DRC constraints in a user's EDA project (including trace widths, clearances, board-edge margins, via specs, via-in-pad policies, package sizing rules, ground separation strategies, inductor keepouts, or high-speed length-matching constraints).
- **Confirm Before Making Necessary Adjustments**: If high-current ampacity, high-speed impedance matching, fine-pitch dense fanout, explicit IC datasheet requirements, or fab-house process limits genuinely require deviating from default rules, the AI must first explain the **specific rule(s) affected, before-and-after values, engineering rationale, and potential risks**, and obtain explicit user confirmation before applying any changes.

---

## 1. Schematic Design Rules (S1-S6)

| # | Rule | Core Requirement & Practice | Purpose & Anti-Pattern |
|---|---|---|---|
| S1 | **IC-centric schematic layout** | Place the main MCU / SoC / core power IC at the center of the sheet and expand peripheral circuits naturally around its corresponding pin banks. | Avoid pushing core ICs into corners where wires tangle across the whole page; establish a clear visual anchor. |
| S2 | **Functional grouping** | Group circuitry cleanly by function (power, clock/reset, interface protection, analog/sensors, drivers/amplifiers), placing components compactly inside dashed boundary boxes with clear section titles. | Lower review, debugging, and maintenance effort; prevent unrelated modules from scattering together. |
| S3 | **Signal-flow-oriented layout** | Follow a **left-to-right** signal flow (Input -> Processing -> Output) and **top-to-bottom** power flow (higher-potential power rails pointing up, GND symbols pointing down). | Keep circuit intent immediately readable; forbid backward signal zigzags or inverted power/ground symbols. |
| S4 | **Connectivity-driven placement** | Position peripheral components strictly by electrical proximity to their connected pins (decoupling caps right next to IC power pins, crystals and load caps next to clock pins, pull-up/series resistors adjacent to their pins). | Shorten wire runs, minimize crossovers, and express intended physical return paths right at the schematic level. |
| S5 | **Direct wire connections** | Connect components within the same module or on adjacent pins directly with physical wires wherever practical to keep full circuit topology visible. | Make current loops and signal paths obvious at a glance; avoid shattering tight circuits into isolated component islands. |
| S6 | **Minimal use of net labels** | Restrict Net Labels strictly to **cross-sheet links, buses/long-distance cross-zone jumps, global power/ground nets (`VCC`/`GND`/`AGND`), or key test-point naming**. | **Never abuse net labels to replace nearby direct wires**; prevents hidden typos (Net Typos), accidental opens, and unreadable "hunt-the-label" sheets. |

---

## 2. PCB Placement & Package Selection Rules (L1-L8)

| # | Rule | Core Requirement & Practice | Engineering Purpose & Boundary |
|---|---|---|---|
| L1 | **Follow signal flow & minimize detours** | Arrange core components along the block-diagram "Input -> Processing -> Output" path; keep clocks/high-speed pairs short; **place decoupling caps tightly against IC power pins** (smallest capacitance closest) for minimal power-cap-ground loop area. | First principle of placement; minimizes propagation delay, attenuation, and noise pickup. |
| L2 | **Function first, serviceability & debug second** | Satisfy electrical performance first, then ensure rework/probing access; avoid blocking small passives with tall components; reserve **`>= 5 mm`** clearance around potentiometers, trimmers, and test points. | Enables soldering iron rework and multimeter/oscilloscope probing. |
| L3 | **Symmetrical & modular placement** | Lay out identical sub-circuits (differential amps, dual rails, multi-channel ADCs) symmetrically; cluster components by module (digital, analog, power) with **`>= 20 mil`** inter-module spacing. | Simplifies partitioning, shielding, and reuse. **Note: electrical performance and impedance always take priority over purely visual symmetry.** |
| L4 | **Align same-type components uniformly (DFM)** | Keep passives (resistors/caps) aligned orthogonally along X/Y axes; keep polarized parts (diodes, electrolytics) and IC Pin-1 orientations consistent wherever possible. | Cuts SMT nozzle rotation and feeder swaps; boosts pick-and-place speed, AOI accuracy, and polarity error detection. |
| L5 | **Isolate, isolate, isolate! (EMI / Thermal / Safety)** | 1) **Analog/Digital & HF/LF zoning**: separate via ground copper/isolation bands and keep HF paths short and straight. 2) **Thermal isolation**: spread heat sources (power ICs, power resistors) evenly and keep temp-sensitive parts (crystals, sensors, transistors) **`>= 5 mm`** away. 3) **HV/LV separation**: keep high-voltage/power and low-voltage/signal traces separated (**`>= 20 mil` recommended when voltage difference `>= 10 V`**; stricter creepage for mains/HV) without sharing routing channels. | Suppresses EMI crosstalk, thermal drift, and dielectric breakdown simultaneously. |
| L6 | **Minimize return-path interference (no plane splits)** | Ensure continuous, unbroken reference planes (GND/power) directly beneath critical clocks and high-speed traces; plan plane splits up front during placement. | Prevents return currents from detouring around slots, avoiding severe EMI and impedance spikes (see P2-P3). |
| L7 | **Balanced board density & visual order** | Distribute component density and mass evenly; place bulky parts (connectors, transformers) near board edges or center of mass, with smaller parts distributed evenly around them. | Prevents uneven thermal stress, solder warpage, and mechanical mounting instability. |
| L8 | **Prefer 0805 or larger packages & uniform sizing (DFM)** | When board space permits, **default to `0805` or larger packages** (e.g., `0805`, `1206`) for general passives, and **unify on a single package size** across the board instead of mixing `0402`/`0603`/`0805` unnecessarily. | Greatly eases hand soldering/rework, increases power/voltage margin, and cuts SMT feeder swaps and BOM line items. Only downsize below `0805` in space-constrained zones (e.g., dense BGA decoupling) after user confirmation. |

---

## 3. Power, Copper Pour, Magnetic Shielding & Ground Return Rules (P1-P4)

1. **P1 | No copper beneath inductors (Bottom Cutout / Keepout)**
   - **Default Rule**: Do not pour copper or route sensitive signal traces directly beneath power inductors or switching converter inductors. Add an explicit copper keepout/cutout covering at least the top surface and adjacent inner layers directly under the inductor (apply stricter clearance for unshielded/semi-shielded inductors).
   - **Why**: Alternating magnetic flux induces eddy currents in copper beneath the inductor, reducing effective inductance, increasing core/copper loss and heating, lowering converter efficiency, and coupling switching noise into underlying signals or planes.
   - **Exception Boundary**: Only retain a solid inner ground plane beneath a fully shielded inductor if explicitly mandated by the controller/inductor datasheet, and **always confirm with the user first** before altering the default keepout rule.

2. **P2 | Separate Power Ground, Digital Ground, and Signal Ground with Single-Point Star Return (`0-ohm` Resistor)**
   - **Default Rule**: Never short **Power Ground (`PGND`)**, **Digital Ground (`DGND`)**, and **Signal/Analog Ground (`AGND` / `SGND`)** together with a single net name across the whole board - especially in Bluetooth audio, power amplifiers, microphone front-ends, and precision analog circuits - or high-current switching noise will contaminate analog return paths and cause audible noise or EMC failures.
   - **EDA Implementation**:
     - Assign **distinct net names** (such as `AGND`) in both schematic and PCB so top/bottom copper pours cannot automatically merge them (note that connecting two distinct net names directly in layout also triggers EDA net/DRC errors).
     - Route sensitive analog grounds with dedicated traces (e.g., `>= 0.3 mm` `AGND` trace for audio stages) linking local analog/controller/amp signal grounds, then tie them to the **main power supply input ground** (negative terminal of main bulk capacitor) through a **`0-ohm` (`0R`) resistor** (or ferrite bead / net-tie bridge) for the cleanest **single-point star ground return**.
   - **Synergy with No Plane Splits**: Keep each module's routing strictly over its own ground plane projection; **cross-domain signals must cross directly over the single-point bridge**. If a unified solid ground plane is preferable for high-speed multi-layer designs, explain the trade-off and obtain user confirmation first.

3. **P3 | Never route critical signals across reference-plane splits**
   - Clocks, high-speed buses, and differential pairs must never cross gaps between split ground or power planes. If physical layout forces an unavoidable crossing, place a **stitching capacitor** immediately adjacent to the split crossing to provide a low-impedance HF return path.

4. **P4 | Disciplined Copper Pouring (2/4-Layer Strategy, 4 Keepouts & Dead-Copper Removal)**
   - **Empty areas around ICs (Layer-dependent strategy)**:
     - **4-layer and higher boards**: Layer 2 already provides an unbroken GND reference plane, so **do not force fragmented copper pours into tight gaps between outer-layer IC pins and traces** (which adds parasitic capacitance, perturbs impedance, and increases solder-bridging risk). Pour outer copper only for **IC thermal EPADs**, explicit RF guard shielding, or large open zones needed to **balance top/bottom copper density against warpage** (with stitching vias).
     - **2-layer boards**: Lacking an internal ground plane, pour generous GND copper on both top and bottom layers to shorten return loops and aid cooling, while **keeping pours out of fine-pitch IC pin gaps (QFN/LQFP/Type-C)** and connecting top/bottom pours with **dense stitching vias**.
   - **Eliminate two types of "bad copper"**: Always enable **Remove Dead Copper** to strip electrically floating copper islands (which act as EMI antennas and peel during etching). Also remove **long narrow "copper peninsulas"** (grounded at one end, dangling near IC pins or traces at the tip) - either stitch the tip to ground with a via or block it with a keepout. Avoid acute `< 90-degree` sharp corners on pour outlines.
   - **Four mandatory keepout zones**: (1) **All layers cleared under/around RF antennas** (Wi-Fi/BLE/NFC/cellular); (2) **Beneath power/switching inductors** (see P1); (3) **Outer-layer area directly under crystals and load caps** (keep clear or use an isolated guard ring stitched with multiple vias; never route other traces through it); (4) **High-voltage isolation bands and fine-pitch IC pin gaps**.
   - **Pad connection & split-ground safety**: Use **Thermal Relief** spokes on standard SMD/through-hole ground pads to prevent cold joints and tombstoning (see R9); use **Direct/Solid Connect** on vias, EPADs, and high-current terminals. Never flood-fill a single `GND` net over separated `AGND`/`PGND` domains (see P2).

---

## 4. General PCB Routing Rules (R1-R10)

| # | Rule | Common Mistake (Avoid) | Best Practice | Underlying Reason | Engineering Boundary & Exceptions |
|---|---|---|---|---|---|
| R1 | **No 90-degree trace corners** | Sharp 90-degree right-angle bends (e.g., `KEYB-PB3` corner). | Use **45-degree chamfered corners** (or curved arcs for RF/high-speed). | Avoids acid-trap over-etching, sharp-corner E-field concentration (EMI), and HF impedance discontinuities. | Low-speed signals tolerate it electrically, but 45-degree routing should remain the default habit. |
| R2 | **Eliminate unnecessary jogs & detours** | Meaningless kinks or zigzags in straight/diagonal runs (e.g., `KEYA-PB4` mid-trace jog). | Keep paths direct and clean with minimal bends. | Shortens trace length, lowers parasitics/crosstalk, and frees routing channels. | Intentional serpentine meanders for high-speed length matching are exempt (see H2). |
| R3 | **Keep traces orthogonal; 90-degree vertical/horizontal exits allowed at vias** | Diagonal traces slicing between adjacent IC pads (e.g., `PWM` via exiting diagonally). | Align trunks horizontally/vertically, use **45-degree turns within a layer**; **90-degree entry/exit is permitted at via transitions** (allowed, not mandatory). | Improves neatness and channel density without crowding neighboring pad clearances. | 90-degree exits at vias are **permitted, not forced**; choose best clearance in dense fanouts. |
| R4 | **No redundant traces or dead stubs** | Leftover dangling stubs or small redundant loops beside pads (e.g., extra `3V3` loop). | Keep a single clean net path; delete all dead branches and local loops. | Prevents stub antenna/reflection effects, avoids excess loop area, and prevents future edit mistakes. | Intentional test-point stubs or solid area copper pours are exempt. |
| R5 | **Increase trace spacing when space permits** | Packing traces/copper tightly even when surrounding board area is empty. | Spread traces out using available space; target the **3W rule** (center-to-center `>= 3x` width; edge-to-edge `>= 2x` width). | Keeps away from fab tolerances, cuts crosstalk, improves voltage withstand, and preserves solder mask dams. | Narrow locally to fab limits only when breaking out of BGA or fine-pitch IC pins. |
| R6 | **Avoid via-in-pad and keep vias away from pads (anti-wicking & anti-bridging)** | Placing vias inside SMD pads (e.g., `R9` pad) or hugging pad edges so tightly that the solder mask dam disappears. | Fan out a short trace from the pad before dropping a via; maintain **`>= 0.20 mm` (8 mil; `>= 0.25-0.30 mm` recommended)** from pad edge to via annular ring edge. | Unfilled via-in-pad wicks solder during reflow causing cold joints/tombstoning (resin-plugged POFV adds cost on 2/4-layer boards); vias too close to pads lose solder mask dams and cause solder bridging. | Thermal via arrays inside IC EPADs or dense BGAs explicitly built with POFV (e.g., 6+ layer free via-in-pad tiers) are exempt. |
| R7 | **Keep power trace widths consistent** | Thick power trunk suddenly necking down near a pad or connector (e.g., `+5V` narrowing at `SW5`). | Maintain uniform, sufficient width along the entire power path (see Section 6 `VBUS`/`VBAT` & via ampacity baseline); avoid bottlenecks. | Current capacity is dictated by the narrowest choke point (IR drop, heating, trace burnout). | At narrow IC pins: keep the trunk wide right up to the pin, necking down/teardropping only for the shortest final span, or use copper pour + proper thermal relief. |
| R8 | **Keep traces away from the board outline** | Routing traces flush along the board edge (e.g., top `BLK-PB8` hugging outline). | Pull perimeter traces inward with safe board-edge clearance (`>= 0.30 mm`; `>= 0.50 mm` rec; `>= 0.80-1.00 mm` V-Cut). | Protects copper from router/V-Cut tolerance exposure/shorts, edge ESD, and handling stress. | Dedicated antenna keepouts, edge fingers, castellated holes, or edge guard rings follow their own specs. |
| R9 | **Match trace widths on both sides of a component (Thermal & width balance)** | Connecting one side of a small SMD part directly to a huge copper pour/wide trace while the other side uses a thin trace, or mismatched series power widths. | Route series power components (fuses, beads, inductors, shunt resistors) with **equal symmetrical widths** on both sides; connect small SMDs on wide rails via **Thermal Relief** or a short neck matching the opposite side's width before entering the pour. | Prevents uneven reflow heating and solder surface-tension imbalance that causes **tombstoning**, skewing, or cold joints; avoids series ampacity bottlenecks. | Either side of a voltage-converting IC (DC-DC/LDO) scales by its respective current; small branch passives still require balanced pad-exit widths. |
| R10 | **Route adjacent same-net IC pins out separately before joining (No direct pad bridging)** | Directly shorting adjacent same-net IC pins (e.g., adjacent `VCC`/`GND` pins) pad-to-pad inside the footprint. | Route each pin out individually from its pad end first, preserving the solder mask dam between pads, and **merge them outside the pad zone**. | Bridging directly between pads destroys the solder mask dam (green oil bridge), causing **solder bridging/icicles** during reflow/hand soldering and false AOI defects. | High-current MOSFETs whose datasheet explicitly specifies solid copper merging across pins must follow the datasheet with segmented stencil apertures (confirm before overriding). |

---

## 5. High-Speed Routing: Differential Crossover & Serpentine Length Matching (H1-H2)

1. **H1 | Multi-Layer Differential Pair Crossover Priority (Never Single-Trace Via Crossover)**
   When IC and connector (Type-C / USB / HDMI) differential pins are mirrored/crossed and hardware pin-swapping is unsupported:
   - **Preferred (when space allows) - Same-layer route-around (0 vias) + local length compensation**: Keep both traces tightly coupled on the same layer, smoothly routing around the connector to enter from the opposite orientation; add a small serpentine match **right where the inner/outer length mismatch occurs** without overly breaking differential coupling.
   - **Fallback (when space is tight) - Symmetric dual-trace via transition + adjacent GND stitching vias**: Transition both traces together through matched vias to another layer, route symmetrically, and return both together, placing **GND stitching/return vias right beside each differential via pair** to keep return paths and impedance balanced.
   - **Forbidden - Single-trace via crossover**: Dropping only one trace via vias to cross beneath the other creates asymmetrical ground return planes and degrades common-mode rejection.
   - *Practical boundary*: Low/Full-Speed USB 2.0 is relatively forgiving, whereas USB 3.0, PCIe, HDMI, and MIPI require strict adherence. Never assume MCU/connector `D+/D-` swapping is allowed without verifying the datasheet.

2. **H2 | Serpentine Length Matching Criteria (Match High-Speed, Don't Meander Slow Signals)**
   - **Core principle**: "Taking a longer detour so signals arrive simultaneously." Multi-GHz signals travel ~15-20 cm/ns in FR4 with razor-thin sampling windows where a few millimeters of skew corrupts parallel data (e.g., `1011` sampled as `1000`).
   - **Mandatory length matching**: **DDR memory data/address lines**, **GPU VRAM buses**, **HDMI multi-lane video**, and **USB 3.0 / Type-C / PCIe / MIPI** high-speed pairs (both intra-pair and inter-lane skew; ultra-high-speed designs must also include **IC package pin-delay** in EDA rules).
   - **Never blindly meander slow signals**: **Buttons, LEDs, standard audio, UART, and low-speed I2C/SPI** have wide sampling windows (centimeters of skew are harmless) and must not be serpentined unnecessarily (avoids excess parasitics and crosstalk; aligns with R2).
   - **Meander geometry & rework**: Keep serpentine bend spacing **`>= 3W`** to prevent self-coupling impedance drops; compensate close to the skew source. **Never repair high-speed length-matched/controlled-impedance traces with arbitrary bodge wires.**

---

## 6. Default DRC & Spacing Baseline (Standard 2/4-Layer 1 oz Consumer PCB)

Unless the user approves overrides for specific stackups or fab capabilities, adhere to these conservative safety defaults (referencing typical 1 oz external-layer JLCEDA/JLCPCB fab practice):

- **General signal trace width**: `0.20-0.25 mm` (8-10 mil); dedicated analog/audio signal ground traces `>= 0.30 mm`.
- **Power trunk trace width (`1 oz` outer layer, ~10 deg C temp rise; double width `~2x` for inner layers; prefer copper pours when space permits)**:
  - `<= 0.5 A`: `0.5 mm` (20 mil; never below `0.4 mm` for power trunks)
  - `1 A` (standard USB 5V/1A, TP4056 charger): `0.8-1.0 mm` (32-40 mil)
  - `2 A` (USB 5V/2A, typical Li-ion / audio amp): `1.2-1.5 mm` (48-60 mil)
  - `3 A` (Type-C 3A, fast charge, heavy `VBAT`): `2.0-2.5 mm` (80-100 mil) or regional copper pour
  - `>= 5 A` (Type-C PD 5A, motor / high-power amp): `>= 3.5-4.0 mm` (140-160 mil), prefer wide pours + multi-layer paralleling / `2 oz` copper / solder-mask window tinning
  - **`VBUS`/`VBAT` specific rules**: Tie all parallel `VBUS` pins (e.g., all 4 pins on 16P/24P Type-C) together and immediately widen into TVS/fuse/charger IC; **never connect a bare battery directly to `VBUS`**. Size `VBAT` for the larger of charge current or peak discharge current, keeping it short and wide to minimize IR drop.
- **Trace-to-trace clearance**: Baseline DRC `>= 0.15-0.20 mm` (6-8 mil); aim for `>= 2x` trace width where space allows (3W rule; apply `>= 3W` spacing within serpentine meanders).
- **Copper pour clearance & pullback**: Pour-to-unrelated trace/pad `>= 0.25-0.30 mm` (10-12 mil); pull pours inward `>= 0.30-0.50 mm` from milled board edges (`>= 0.80-1.00 mm` from V-Cut edges); enable Remove Dead Copper, place regular stitching vias, and balance top/bottom copper density to prevent warpage.
- **Trace-to-board-outline clearance**: Milled edge `>= 0.30 mm` (`0.50 mm` / 20 mil recommended); V-Cut scoring edge `>= 0.80-1.00 mm`.
- **Vias & fanout ampacity**: Pad edge to via annular ring edge `>= 0.20 mm` (8 mil; `>= 0.25-0.30 mm` recommended) to keep solder mask dams intact and prevent solder bridging/wicking; preserve solder mask dams between adjacent same-net IC pins before joining externally; 1 standard via (`0.3 mm` drill / `0.6 mm` pad) safely carries `~0.5-0.8 A`, so use **`>= 3-4` parallel vias for `2 A`** and **`>= 4-6` for `3 A`** power transitions; place GND return vias beside diff-pair layer transitions; never punch a dense unbroken row of vias that slots a reference ground plane.
- **Module & isolation spacing**: Inter-module spacing `>= 20 mil` (0.5 mm); HV/LV clearance `>= 20 mil` when voltage differential `>= 10 V` (stricter creepage for mains/HV).
- **Thermal & debug clearance**: Temp-sensitive parts `>= 5 mm` from heat sources; `>= 5 mm` tool/probe space around trimmers and test points.
- **Special keepouts & star point**: Copper keepout directly beneath power inductors; separate `PGND` / `DGND` / `AGND` nets joined at a single point (`0-ohm` resistor/bridge) at the main power input ground.
- **Default passive package**: `0805` or larger (`0805`/`1206`) when space permits, unified across the board (confirm before downsizing to `0603`/`0402`).

---

## 7. Execution Workflows

### Scenario A: Schematic / PCB Review (Screenshots, `.kicad_sch` / `.kicad_pcb`, or Layout Descriptions)
1. **Identify Board Class & Existing Rules**: Classify as Beginner/Low-Speed (`< 50 MHz`), Mixed-Signal/Audio, or High-Speed/High-Current/Production, strictly respecting the redline against altering existing defaults.
2. **Run Full 5-Stage Audit**:
   - **Schematic (S1-S6)**: IC-centric layout, functional grouping with boxes/titles, left-to-right signal & top-to-bottom power flow, connectivity-driven proximity, direct wires, and restrained net-label usage.
   - **Placement & Packages (L1-L8)**: Signal flow, decoupling proximity, debug space, module zoning, consistent orientation, EMI/thermal/HV isolation, density balance, and `0805+` uniform sizing when space permits.
   - **Power, Pour, Magnetics & Grounding (P1-P4)**: Inductor bottom keepout, `PGND`/`DGND`/`AGND` net separation + `0-ohm` single-point star return, no split-plane crossings, 2/4-layer IC-surround pour discipline, dead copper & copper peninsula removal, 4 keepout zones, pour clearances, and stitching vias.
   - **General Routing (R1-R10)**: 45-degree corners, no unnecessary jogs, orthogonal trunks + allowed 90-degree via exits, no dead stubs, 3W spacing, no via-in-pad & safe via-to-pad clearance, consistent power widths & trace/via ampacity, board-edge margins, component width/thermal balance (anti-tombstoning), and external routing before merging adjacent same-net IC pins.
   - **High-Speed (H1-H2)**: No single-trace via crossovers on diff pairs, GND return vias at dual-via transitions, proper length matching on high-speed buses without meandering slow signals.
3. **Output Graded Review Report**: List findings grouped by `[Must Fix / Recommended / Optional]`, each specifying: **Location / Net Name**, **Rule Violated (# + Name)**, **Electrical / DFM / Cost Risk**, and **Actionable Fix**.

### Scenario B: Design Guidance & EDA Rule Generation (KiCad / EasyEDA / Altium)
1. Generate a **Pre-Layout DRC & Zoning Table** tailored to the user's voltages, currents, layer count, analog/audio needs, and interface speeds (**inherit existing/default rules unless user explicitly confirms adjustments**).
2. Walk through in sequence: Schematic capture per S1-S6 with separated ground nets -> Functional zoning & signal-flow placement -> Thermal/HV/inductor keepouts & `0-ohm` star-ground return plan -> Power trunks & decoupling -> High-speed diff pairs & length matching over unbroken reference planes -> General routing & 3W spacing -> Dead-copper/stub cleanup & edge-margin verification.
3. Conclude with the complete **5-Stage, 30-Item Checklist** (6 schematic + 8 placement/package + 4 power/pour/grounding + 10 routing + 2 high-speed items) to ensure zero omissions.
