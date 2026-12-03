# JLCPCB / LCSC Prototype-to-Pilot BOM Conversion Kit (50–500 Units)

A practical engineering template and conversion guide for hardware startups, open-source hardware maintainers, and embedded product teams graduating from **1–5 piece fast-prototype portal BOMs** (JLCPCB / LCSC C-code tables) into **repeatable 50–500 unit professional turnkey pilot production**.

Included in this repository:
- [`BOM_Pilot_Conversion_Template.csv`](./BOM_Pilot_Conversion_Template.csv) — Ready-to-use, 18-column standardized pilot production BOM template pre-filled with 12 realistic cross-category worked examples.

---

## Why Fast-Prototype BOMs Break at 50–500 Units

A 3-column prototype BOM (`Comment`, `Designator`, `LCSC Part #`) works well when ordering 5 bring-up boards from a fixed basic-parts library. The moment you scale to **50–500 units** for customer pilot trials, crowdfunding fulfillment, or industrial field validation, that same table introduces five major production risks:

1. **Distributor SKU lock-in**: Relying on `Cxxxxxx` order codes without true `Manufacturer` + `MPN` prevents multi-channel sourcing (DigiKey, Mouser, Arrow, authorized APAC distributors) when one warehouse runs short.
2. **Zero alternate-part governance**: Without explicit `Customer_Locked_MPN` and `Approved_Alternate_1 / 2` columns, an assembly buyer either halts the entire build waiting for engineering replies on a generic capacitor, or worse, substitutes a critical regulator/crystal with incompatible ESR or load capacitance.
3. **Hidden lifecycle landmines (`NRND` / `EOL`)**: A part with 40 units sitting in a prototype catalog can be Not Recommended for New Designs (`NRND`) or End-of-Life (`EOL`), stranding your 200-unit pilot run mid-procurement.
4. **Missing MSL & feeder packaging data**: At 50–500 units, Moisture Sensitivity Level (`MSL 3+`) baking rules and SMT feeder packaging (`Tape & Reel` vs `Cut Tape + Leader` vs `Tube` vs `Tray`) directly determine solder yield, setup waste, and real unit cost.
5. **Blurred DNP & post-SMT mechanical boundaries**: Mixing unpopulated debug headers (`DNP`), wave/hand-soldered through-hole connectors (`THT`), and post-reflow heatsinks/standoffs into a flat parts list causes erroneous quoting, misplaced parts, or damaged plastics in the reflow oven.

---

## 6-Step Prototype-to-Pilot BOM Conversion Workflow

### Step 1 — Decouple True Manufacturer & MPN from Distributor Codes
Keep your old `Legacy_LCSC_Code` only as a traceable reference column. Populate the official `Manufacturer` and complete orderable `MPN` (including package, temperature grade, and tape/reel suffix) for every active and passive line item.

### Step 2 — Classify Locking Rules & Pre-Approve Alternates
Assign every row a clear `Customer_Locked_MPN` policy:
- `LOCKED` — Exact MPN mandatory (MCUs, RF modules, precision references, safety/isolation parts, custom-keyed connectors). Zero substitution without written engineering sign-off.
- `APPROVED_ALT_ONLY` — Only the specific MPNs listed in `Approved_Alternate_1` or `Approved_Alternate_2` may be used (LDOs, buck converters, crystals, transceivers, diodes).
- `TIER1_EQUIV` — Equivalent Tier-1 manufacturers matching exact footprint, value, tolerance, voltage rating, and dielectric (`C0G/NP0`, `X7R`) are pre-approved (standard `0201`, `0603`, `0805`, `1206` resistors and capacitors).

### Step 3 — Audit Lifecycle Risk Before Freezing Pilot Rev
Verify every active IC and connector against manufacturer product change notices (PCNs) and distributor lifecycle flags (`Active`, `NRND`, `EOL`, `LTB`). If a prototype part is `NRND` or `EOL`, document the drop-in `Active` replacement in `Approved_Alternate_1` before issuing pilot RFQs.

### Step 4 — Capture MSL (Moisture Sensitivity Level)
Record `MSL 1` through `MSL 5a` for all molded plastic ICs, LEDs, switches, and RF modules. Parts rated `MSL 3` or higher require sealed dry-pack storage, floor-life tracking once opened, and controlled low-temperature baking if exposed before reflow.

### Step 5 — Specify Supply Packaging & Attrition Reality
At 50–500 units, SMT feeder setup requires extra tape leader/trailer length and attrition allowance:
- **Cheap passives (`0201` / `0603` / `0805`)**: Order generous overage (typically `+10%` to `+20%` or minimum `100–200` pcs on continuous cut tape) — feeder waste costs pennies while a feeder run-out costs hours of line downtime.
- **Fine-pitch QFNs, BGAs & MCUs**: Prefer continuous `Tape & Reel` (partial reel with intact leader) or `Tray` over loose bulk pieces; budget `+2%` to `+3%` (min `2–5` pcs) attrition.
- **Tall connectors & THT parts**: Note `Tube`, `Tray`, or `Bulk` so the factory routes them accurately to pick-and-place nozzle tooling or manual/selective THT insertion.

### Step 6 — Separate `Assembly_Status` and `Mount_Type`
Explicitly tag every row:
- `Assembly_Status`: `POPULATE` | `DNP` | `MECHANICAL_POST_SMT`
- `Mount_Type`: `SMT` | `THT` | `MECH`
- `Sourcing_Model`: `Turnkey` (assembly partner sources) | `Consigned` (customer supplies) | `Hybrid`

---

## Schema Reference (`BOM_Pilot_Conversion_Template.csv`)

| Column | Required | Description & Allowed Values |
|---|---|---|
| `Line_No` | Yes | Sequential line identifier (`1`, `2`, `3`...) |
| `Designators` | Yes | Comma-separated PCB reference designators matching Assembly PDF & CPL (`U1`, `C1,C2,C5`) |
| `Qty_Per_Board` | Yes | Exact integer quantity populated per single PCB (`0` allowed only if clearly paired with `DNP`, or list nominal schematic qty with `DNP` status—be consistent!) |
| `Assembly_Status` | Yes | `POPULATE`, `DNP`, or `MECHANICAL_POST_SMT` |
| `Mount_Type` | Yes | `SMT`, `THT`, or `MECH` |
| `Package_Footprint` | Yes | Exact footprint (`0201`, `0603`, `0805`, `LQFP-64`, `SOT-23-6`, `QFN-32`, `THT-3P-5.08mm`, etc.) |
| `Description_Specs` | Yes | Clear electrical spec including units, tolerance, voltage, dielectric, and temperature rating |
| `Manufacturer` | Yes | Official component manufacturer name (not distributor name) |
| `MPN` | Yes | Complete orderable Manufacturer Part Number |
| `Legacy_LCSC_Code` | Optional | Prior prototype catalog code (`Cxxxxxx` or `N/A`) for cross-reference continuity |
| `Customer_Locked_MPN` | Yes | `LOCKED`, `APPROVED_ALT_ONLY`, or `TIER1_EQUIV` |
| `Approved_Alternate_1` | Optional | First pre-approved secondary MPN (`Manufacturer: MPN` or `NONE`) |
| `Approved_Alternate_2` | Optional | Second pre-approved secondary MPN (`Manufacturer: MPN` or `NONE`) |
| `Lifecycle_Status` | Yes | `Active`, `NRND`, `EOL`, or `LTB` |
| `MSL_Level` | Yes | `MSL 1`, `MSL 2`, `MSL 3`, `MSL 4`, `MSL 5a`, or `N/A` |
| `Supply_Packaging` | Yes | `Tape & Reel`, `Cut Tape + Leader`, `Tube`, `Tray`, or `Bulk` |
| `Sourcing_Model` | Yes | `Turnkey`, `Consigned`, or `Hybrid` |
| `Engineering_Notes` | Optional | Polarity, baking, selective soldering, torque, firmware/DNP, or migration guidance |

---

## Pilot Attrition & Packaging Quick Reference (50–500 Units)

| Component Class | Preferred Delivery Format | Typical Attrition Allowance | Notes |
|---|---|---|---|
| `0201` / `0603` / `0805` Passives | Continuous Cut Tape or Partial/Full Reel | `+10%–20%` (min +50–100 pcs) | Avoid tiny cut strips <200 mm without splice leader |
| SOT / SOIC / Diodes / Transistors | Tape & Reel / Cut Tape + Leader | `+5%` (min +5–10 pcs) | Verify Pin-1 orientation inside carrier tape pocket |
| QFN / LQFP / BGA / High-Value ICs | Tape & Reel or JEDEC Tray | `+2%–3%` (min +2–5 pcs) | Observe MSL dry-pack; `BGA X-Ray inspection included in our quality flow` |
| Connectors / Relays / THT Blocks | Tape & Reel (with pick cap), Tube, or Tray | `+2%` (min +2 pcs) | Confirm reflow temperature tolerance (`>= 260 °C`) for SMT plastics |
| Mechanical / Heatsinks / Standoffs | Bulk / Bagged | `+2%` | Tag `MECHANICAL_POST_SMT` to avoid reflow heat damage |

---

## How to Use the Template

1. Download [`BOM_Pilot_Conversion_Template.csv`](./BOM_Pilot_Conversion_Template.csv).
2. Open it in Excel, LibreOffice Calc, or Google Sheets (ensure UTF-8 encoding and keep MPNs formatted as text so leading zeros are never stripped).
3. Review the 12 example rows—covering an `STM32` MCU, buck regulator, USB-C receptacle, crystal, `0201` decoupling cap, `0603` precision resistor, `0805` bulk cap, Schottky diode, an `NRND` transceiver migration example, a THT terminal block, a `DNP` debug header, and a post-SMT heatsink.
4. Replace the sample rows with your board's designators and freeze the file alongside your Gerber and Centroid exports.

---

## License

Released under the **MIT License** — free to copy, modify, and integrate into your KiCad, Altium, or PLM export scripts.

---

## Maintainer & Companion Tools

Maintained by **XTong Intelligent (Guangzhou)** (`Guangzhou Xiantong Intelligent Technology Co., Ltd`).  
Useful companion resources for pilot-run preparation (100% open, zero file uploads required):

- **Interactive PCBA DFM & Build Package Checker**: https://xtongpcba.com/tools/pcba-dfm-checker/
- **BOM Shortage & Approved Alternates Guide**: https://xtongpcba.com/guides/bom-shortage-and-approved-alternates/

*Transparency note: Our Guangzhou `1,000 m²` engineering and assembly facility supports `0201` fine-pitch SMT, mixed SMT/THT, turnkey/hybrid/consigned sourcing, and `10–1,000+` pilot & repeat runs (MOQ 1 pc), with `BGA X-Ray inspection included in our quality flow`. Bare PCB fabrication is outsourced to vetted, NDA-bound mainland China PCB fabrication partners (receiving Gerber/drill files only; schematics, BOMs, and firmware are never shared).*
