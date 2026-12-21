# Duct Harmonic Mitigation Suite

[![Release](https://img.shields.io/badge/release-v1.0.0--poc-blue.svg)](https://github.com/Abhishek1033ubuntu/duct-harmonic-mitigation-suite/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--6913--096X-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0004-6913-096X)
[![AI Assisted](https://img.shields.io/badge/AI%20Collaboration-Google%20Gemini-4285F4?logo=google&logoColor=white)](#ai-collaboration--human-in-the-loop-methodology)
[![Status](https://img.shields.io/badge/Status-Simulation%20PoC%20%7C%20Pre--Commissioning-orange.svg)](#scope--author-note)  
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25490136-blue?style=for-the-badge&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.25490136)  


**Deterministic, modular multi-gate framework for mitigating Blade Passing Frequency (BPF) harmonics (`1×`, `2×`, `3×`), low-frequency panel bending, and high-cycle fatigue (HCF) risks in industrial ducted air/gas handling systems.**

---

## 1. Problem Identification

Industrial blowers, induced-draft (ID) fans, and high-speed ducted air/gas lines generate strong tonal excitation at the Blade Passing Frequency (`1× BPF`) and its higher harmonics (`2×`, `3× BPF`). In thin-wall rectangular or round steel ducting, these pressure pulsations couple with structural modes and trigger:

* **Tonal Whine & Broadband Noise:** Severe acoustic radiation at `1×`, `2×`, and `3× BPF` plus low-frequency flat-panel bending hum.
* **High-Cycle Fatigue (HCF) & Seam Cracking:** Localized bending stress jumps if sheet metal falls below nominal gauge (e.g., `1.5 mm` vs. `2.5 mm` wall thickness drives a `2.78×` bending-stress increase) and preload loss in bolted flanges under thermal cycling.
* **Full-Duct Upgrade Overkill:** Upgrading every meter of ducting, flange, and fastener to specialty alloys is cost-prohibitive and unnecessary.
* **Spatial & Thermal Conflicts:** Inline damper spools frequently collide with bolted flange circles, and fixed-temperature sound-speed assumptions (`c`) detune quarter-wave stubs when gas temperature shifts between cold startup and hot operation.

---

## 2. Analysis & Sequential Mitigation Steps

Rather than applying blanket treatments, the framework executes a sequential, **four-gate deterministic analysis**:

1. **Dynamic Gas Acoustics (`c(T)`):** Replaced hardcoded sound-speed constants with temperature- and gas-dependent acoustics: `c(T) = √(γ · R · T / M)` (in `m/s`, where `T` is in Kelvin).
2. **Four-Gate Validation Logic:**
   * **Modal Gate:** Identifies `1×`, `2×`, and `3× BPF` plus low-frequency panel-bending hum and checks standing-wave antinode proximity (`Z3`).
   * **Gauge Gate:** Enforces minimum incoming sheet-metal wall thickness (e.g., `2.2 mm` minimum gate on `2.5 mm` nominal stock) prior to welding.
   * **Thermal / ΔP Gate:** Monitors `Z4` (`12.0 m`) and `Z5` (`18.0 m`) against the `300 °C` and `ΔP_ratio ≤ 1.0` ceiling with a `WATCH_TRANSIENT` alert when margin drops below `15 °C`.
   * **Spatial Placement & Collision Audit:** Computes periodic inline damper spacing using `max_spacing_m = max(λ₁ₓ / 4, (6.0 / 0.35) × (1 - |Mach|))` and automatically offsets dampers past bolted flange circles (e.g., `+0.6 m` offset on `FD_STATION_1` from `12.0 m` to `12.6 m`).
3. **2× / 3× Harmonic & Grazing-Flow Liner Check:** Evaluates quarter-wave stub detuning at higher orders (`50.0%` at `2×`, `66.7%` at `3×`) and pairs the stub with a micro-perforated panel (MPP) broadband liner.
4. **Automated Fallback Interlock:** Uses `Option B` (Detune/Trim) as the cost-effective nominal baseline and automatically triggers `Option A` (`NI_SPACER_HT` superalloy spacer + high-temp fastener kit) if transient spikes exceed `300 °C` or `ΔP_ratio > 1.0`.
5. **Three-Tier Industrial Compatibility Matrix:** Outputs equivalent specifications for `standard_baseline` (COTS), `modular_sku` (stackable supplier catalog SKUs with shared flange interfaces), and `consultant_custom_alloy` (bespoke scaled-melt compositions).

---

## 3. Mitigation Achieved (Reference `24 m / 420 Hz` Case)

Evaluated at `295 °C` nominal (`340 °C` transient spike), `2800 RPM`, `9` blades, `c = 477.8 m/s`, `24.0 m` run (`1.0 m × 0.8 m` cross-section, `2.5 mm` nominal wall):

| Metric | Unmitigated Steel Duct | Mitigated (`Option B` Nominal) | Fallback (`Option A`, `> 300 °C`) |
| :--- | :---: | :---: | :---: |
| **1× BPF (`420 Hz`) Peak** | `90.2 dB` proxy | **`66.8 dB` (`-23.4 dB`)** | ~Similar attenuation |
| **2× BPF (`840 Hz`) Peak** | `81.2 dB` proxy | **`63.4 dB` (`-17.8 dB`)** | Carried by MPP liner + rib/joint damping |
| **3× BPF (`1260 Hz`) Peak** | `73.1 dB` proxy | **`59.8 dB` (`-13.3 dB`)** | Broadband liner suppresses high-order tones |
| **Low-Freq Panel Bending (`~240 Hz`)** | Pronounced hump | **Suppressed** (`Z1` Fe-SMA/CLD ribs) | Maintained |
| **Bolt-Circle Interference** | Uncontrolled | **Clear** (`FD_STATION_1` at `12.6 m`) | **Clear** |
| **Thermal Operating Ceiling** | Bare steel limits | **`300 °C`** (`+5 °C` watch margin) | **`650 °C`** (`NI_SPACER_HT` + HT kit) |
| **Normalized CAPEX vs. Bare Duct** | `1.00×` (`250.0`) | **`1.16×` (`+15.7%`)** | **`~1.18×` (`+18.4%`)** |

*Only 6 targeted stations (`0.0 m`, `6.0 m`, `9.0 m`, `12.0 m`, `12.6 m`, `18.0 m`) are upgraded—all straight duct spans and non-corner flange bolts remain standard steel.*

---

### System Architecture Comparison (Unmitigated vs. Mitigated) ![Unmitigated vs. Mitigated Industrial Duct System](figures/system_comparison_diagram.png)

---

## 4. Seeded Industrial Validation Case #2: ID Kiln/Furnace Exhaust Fan Duct

To test portability, the framework was seeded with representative industrial Induced-Draft (ID) fan parameters *(approximations clearly marked pending plant logs)*:

* **Fan & Gas Envelope:** `1480 RPM`, `12` backward-curved blades (`1× = 296.0 Hz`, `2× = 592.0 Hz`, `3× = 888.0 Hz`), flue-gas proxy (`γ = 1.37`, `M = 0.0292 kg/mol`, `Mach = 0.09`), `220 °C` nominal / `325 °C` transient spike, `c = 438.6 m/s`, `32.0 m` run (`1.2 m × 1.0 m`, `3.0 mm` nominal wall, `2.6 mm` min gate).
* **Automated Placement Output (6 Targeted Stations):**
  * **`0.00 m` (`Z0_SOURCE_FLANGE`):** `ISO_SMA_HYBRID` isolator (`~10 dB` target cut on `296 Hz`).
  * **`8.00 m` (`Z1_PANEL_MID`):** `SMA_RIB_CLD` stiffener ribs across `1.20 m` panel span.
  * **`10.00 m` (`Z3_BRANCH_TEE`):** `STUB_MPP_LINER` (`370.4 mm` fixed/trim stub + MPP liner; shifted to lowest antinode index `0.009`).
  * **`10.67 m` (`FD_STATION_1`):** `FD_MPP_SPOOL` inline perforated spool (`max_spacing = 15.60 m` → `3` stations over `32 m`, clearing `Z4` by `5.33 m`).
  * **`16.00 m` (`Z4_FLANGE_BOLTS`):** `SMA_WASHER_SET` (corner bolts only; `WATCH_TRANSIENT` triggers HT fastener kit at `325 °C`).
  * **`26.00 m` (`Z5_ELBOW_SEAM`):** `Z5_DETUNE_TRIM` (fallback: `NI_SPACER_HT` at `325 °C`).
* **Normalized Cost Multiple:** **`1.14×` nominal** (`43.0` on `310.0` anchor) or **`1.16×` fallback** (`50.0` on `310.0` anchor).

---

## 5. Utility of the Software & How It Can Be Used

This framework turns ad-hoc acoustic troubleshooting into a repeatable, procurement-ready engineering pipeline:

* **For Plant / Commissioning Engineers:** Replace synthetic defaults with actual duct dimensions, RPM sweeps, thermocouple logs, and gas composition to verify `Z3` stub cut lengths, incoming gauge pass/fail, and axial clearance offsets before welding.
* **For OEMs & Modular Suppliers:** Standardize 5–8 catalog SKUs with shared flange PCD/pitch codes so customers can stack multiples to cover bespoke `1×/2×/3×` BPF requirements without one-off tooling.
* **For Industrial Consultants:** Use the `consultant_custom_alloy` tier outputs (yield/creep floors, `T_max`, `ΔP` budget, target damping) to specify scaled-melt alloys directly against the site envelope.

### Quick Workflow
1. **Configure Operating Envelope:** Enter RPM, blade count, gas `γ` / `M`, nominal & spike temperatures, duct cross-section, and length.
2. **Run Four-Gate Solver & Clearance Audit:** Generate collision-free station distances from `x = 0.0 m`, check `Z3` antinode index, and flag `WATCH_TRANSIENT` zones.
3. **Export Procurement Artifacts:** Consume `data/mitigation_bom_schema.json` (API/CAD integration) or `data/mitigation_procurement_fitting_sheet.csv` (shop-floor fitting sheet) with incoming gauge gates and fallback triggers pre-populated.

---

## 6. Repository Structure

```text
duct-harmonic-mitigation-suite/
├── README.md
├── CITATION.cff
├── LICENSE
├── References.md
├── data/
│   ├── mitigation_bom_schema.json
│   └── mitigation_procurement_fitting_sheet.csv
├── figures/
│   ├── harmonics_and_fr_comparison.png
│   └── seeded_id_fan_fr_comparison.png
└── docs/
    └── industrial_duct_mitigation_report.pdf

```

---

## 7. International Standards & Related Work

* **Sheet-Metal & Plate Tolerances:** [ISO 9445-2 (Continuously Cold-Rolled Stainless Steel Tolerances)](https://www.iso.org/standard/62948.html) | [ASTM A480/A480M](https://www.astm.org/a0480_a0480m-23b.html) | [EN 10088-1 (Stainless Steels)](https://standards.cencenelec.eu/)
* **Duct Acoustics & Fan Harmonics:** [ASHRAE Handbook — HVAC Applications (Sound and Vibration Control)](https://www.ashrae.org/technical-resources/ashrae-handbook) | [AMCA 300 / 301 (Fan Sound Testing & Ratings)](https://www.amca.org/) | [NASA Technical Reports Server (NTRS) — Duct Acoustics & Liners](https://ntrs.nasa.gov/)
* **Grazing-Flow Micro-Perforated Panels (MPPs):** Zhang & Cheng (JASA) micro-perforated panel acoustic impedance under grazing flow (referenced via [JASA / AIP Publishing](https://pubs.aip.org/asa/jasa)).
* **High-Temperature Alloys & Datasheets:** [Special Metals Technical Bulletins (Ni-Cr-Mo / Ni-Fe-Cr Alloys)](https://www.specialmetals.com/documents/technical-bulletins/)

---

## 8. AI Collaboration & Human-in-the-Loop Methodology

This repository was developed through an iterative **Human-in-the-Loop** workflow pairing independent engineering judgment and architectural direction by **Abhishek Singh** with **Google Gemini** for Python simulation prototyping, parametric sweeps, visual diagnostics, and documentation drafting. All equations, seeded approximations, gate thresholds, and proxy attenuation curves are explicitly documented so independent engineers can audit, re-seed, and replicate results directly.

---

## 9. Scope & Author Note

* **Lead Author / Principal Investigator:** Abhishek Singh | UIDAI: 9414 9122 9013 (Madhya Pradesh, India)  
* **Academic Background:** B.E./B.Tech in Electronics & Telecommunication Engineering; PGDM/MBA in Marketing; D.Pharma.
* **Domain Disclaimer:** This work does **not** represent a formal specialization or licensed practice in Mechanical Engineering. All SPL, grazing-flow impedance, alloy, and cost parameters are simulation proxies requiring independent mechanical-engineering review, site thermocouple/gauge logs, and commissioning verification prior to fabrication.
* **Copyright:** Copyright (c) 2026 Abhishek Singh | UIDAI: 9414 9122 9013  
* **License:** MIT License (see `LICENSE`)
* **ORCID:** [https://orcid.org/0009-0004-6913-096X](https://orcid.org/0009-0004-6913-096X)
* **GitHub:** [https://github.com/Abhishek1033ubuntu](https://github.com/Abhishek1033ubuntu)
* **Licensing / Research Contact:** `abhishek.s@live.in` | `abhishek1033@gmail.com`
* **Voluntary Sponsorship:** [https://www.paypal.me/Abhishek1033ubuntu](https://www.paypal.me/Abhishek1033ubuntu)
