# Flexible, Self-Powered Photodetector (ZnO/TIPS-Pentacene Heterojunction)

Fabrication and electrical characterization of ten flexible, self-powered UV photodetectors built on PET and Polyimide (PI) substrates, using solution-processed ZnO nanoparticle/quantum-dot layers combined with an organic (TIPS-Pentacene) hole-transport layer.

The devices operate without an external bias, generating measurable photocurrent under UV illumination purely from the built-in potential at the ZnO/organic heterojunction — making them suitable for low-power, wearable, and self-sustained sensing applications.

📄 **[Full Project Report (PDF)](report/Project_Report.pdf)**

![Device Cross-Section](images/09_device_stack_diagram.jpeg)
*Cross-section of the device stack: Ag Top Electrode / TIPS-PQT12 Active Layer / ZnO Nanoparticles / Ag Electrode / PI Substrate*

---

## Table of Contents
- [Motivation](#motivation)
- [Material System Selection](#material-system-selection)
- [Materials Used](#materials-used)
- [ZnO Nanoparticle Synthesis](#zno-nanoparticle-synthesis)
- [Device Fabrication Process](#device-fabrication-process)
- [Device Architectures Studied](#device-architectures-studied)
- [Results](#results)
- [Repository Structure](#repository-structure)
- [Future Work](#future-work)

---

## Motivation

Flexible, self-powered photodetectors are a key building block for wearable electronics, optical sensing skins, and low-power IoT nodes, where an external bias supply is impractical. This project explores how substrate choice (PET vs. PI), electrode material (ITO vs. Ag), and ZnO active-layer processing (solvent system, nanoparticle vs. quantum-dot morphology) jointly affect photoresponse, junction quality, and mechanical robustness under bending.

## Material System Selection

Before fabrication, a comparative survey of photodetector material systems for flexible/wearable applications was carried out to justify the chosen stack:

| Material System | Spectral Range | Suitability for Wearables |
|---|---|---|
| **ZnO Nanoparticles** | UV | **Excellent** — low cost, solution-processed, stable, self-powered |
| Silicon Nanowires | UV–Visible–NIR | Moderate — complex/costly fabrication |
| InGaAs | NIR | Low — expensive, rigid processing |
| Perovskites / CsPbBr₃ QDs | Visible–NIR | Moderate — moisture/thermal instability |
| TIPS-Pentacene (Organic) | Visible | Good (with encapsulation) |
| PQT-12 (Polymer) | Visible | Very Good — high film uniformity, mechanically durable |
| ITO Electrodes | Visible | Moderate — brittle under bending |
| Ag / AgNW Electrodes | Visible | **Excellent** — highly flexible, ductile, conductive |

**ZnO nanoparticles paired with a TIPS-Pentacene organic layer** were selected as the primary active system for their combination of low cost, solution-processability, and self-powered UV response, with **Ag electrodes** used specifically on PI substrates to solve the ITO adhesion/cracking problem observed under bending.

## Materials Used

**Substrates**
- **PET (Polyethylene Terephthalate)** — transparent, flexible, chemically resistant; used with sputter-coated ITO electrodes.
- **Polyimide (PI)** — high thermal stability and mechanical robustness; used where superior bendability and heat resistance were required.

![PI and PET substrates after ultrasonic cleaning](images/01_substrate_cleaning.jpeg)

**Electrodes**
- **ITO** — sputter-deposited transparent bottom electrode on PET (~150 nm, >85% optical transparency, ~15 Ω/sq sheet resistance).
- **Ag** — thermally evaporated top electrode on all devices (~100 nm), and bottom electrode on PI (replacing ITO, which showed poor adhesion/cracking on PI under bending).

![Devices masked for Ag deposition](images/06_masked_for_ag_deposition.jpeg)

**Active / Semiconducting Layers**
- **ZnO Nanoparticles** — n-type, UV-sensitive, synthesized via a modified solvothermal route from zinc acetate dihydrate and KOH, using two solvent systems (pure chloroform, and 1:1 chloroform/2-methoxyethanol) to tune dispersion and film morphology.
- **ZnO Quantum Dots** — used in select devices to probe quantum-confinement effects on spectral response.
- **TIPS-Pentacene** — organic hole-transport layer, spin-coated; chosen for high carrier mobility and strong visible-light absorption.
- **PQT-12** — alternative polymer organic layer tested for improved film uniformity and mechanical durability.

![TIPS-Pentacene (left, blue) and PQT-12 (right, orange) being heated for dissolution](images/04_pqt_tips_heating.jpeg)

## ZnO Nanoparticle Synthesis

A modified solvothermal synthesis was used to produce the ZnO nanoparticles:

1. **Zinc acetate solution** — 0.01 mol Zn(CH₃COO)₂·2H₂O in 125 mL methanol, stirred at room temperature.
2. **Precipitant solution** — 0.03 mol KOH/NaOH in 65 mL methanol (1:3 Zn:OH molar ratio), stirred at 400 rpm.
3. **Mixing & reaction initiation.**
4. **Solvothermal reaction** — sealed Teflon-lined autoclave, 60 °C for 24 hours.
5. **Cooling & collection** — natural cooling to room temperature; white ZnO precipitate forms.
6. **Washing & purification** — centrifugation at 10,000 rpm (10–15 min), washed repeatedly with methanol and deionized water.
7. **Re-dispersion** — redispersed in chloroform or 1:1 chloroform/2-methoxyethanol, sonicated for ~30 min to yield a homogeneous, spin-coatable suspension.

![Solvothermal reaction setup for ZnO nanoparticle synthesis](images/03_zno_solvothermal_reaction_setup.jpeg)

## Device Fabrication Process

All ten devices (6 on PI, 4 on PET) followed a common low-temperature, solution + vacuum-evaporation process flow:

| Step | Process | Key Parameters |
|---|---|---|
| 1 | Substrate cleaning | Ultrasonic wash (detergent, DI water, acetone, IPA — 5 min each) + UV-ozone treatment (5 min / 80 °C) |
| 2 | Bottom electrode deposition | ITO sputtering on PET (~150 nm) *or* Ag thermal evaporation on PI (~100 nm) |
| 3 | ZnO active layer | Spin-coated, 3 coats at 3000 rpm / 30 s each, soft-baked at 140 °C for 15 min after each coat |
| 4 | Post-annealing | 140 °C / 45 min (nanoparticles) or 250 °C / 45 min (quantum dots, for densification) |
| 5 | Organic layer (TIPS-Pentacene / PQT-12) | Spin-coated at 1200 rpm / 50 s, mild bake at 80 °C / 15 min, annealed 1 hour |
| 6 | Top electrode deposition | Thermally evaporated Ag (~100 nm), high vacuum (~10⁻⁶ Torr), shadow mask, ~1 Å/s deposition rate |
| 7 | Electrical contacting & packaging | Mounted on flexible test fixtures/PCBs; wire bonding + conductive Ag paste; stored in inert atmosphere |

<details>
<summary><b>Step-by-step process photos (click to expand)</b></summary>

| Step | Photo |
|---|---|
| 1. Substrate ultrasonic cleaning (PI & PET) | ![Cleaning](images/01_substrate_cleaning.jpeg) |
| PI substrates taped down for processing | ![Taping](images/02_pi_taped_for_processing.jpeg) |
| ZnO nanoparticle solvothermal synthesis setup | ![ZnO synthesis](images/03_zno_solvothermal_reaction_setup.jpeg) |
| TIPS-Pentacene (blue) / PQT-12 (orange) heated for dissolution | ![TIPS/PQT heating](images/04_pqt_tips_heating.jpeg) |
| TIPS-Pentacene / PQT-12 spin-coating onto devices | ![Spin coating](images/05_tips_pqt_spin_coating.jpeg) |
| Devices masked and prepared for Ag top-electrode evaporation | ![Ag masking](images/06_masked_for_ag_deposition.jpeg) |
| Post-Ag-deposition annealing (~139 °C hotplate) | ![Post-Ag annealing](images/07_post_ag_annealing.jpeg) |
| Finished devices packaged onto test fixtures | ![Packaging](images/08_device_packaging.jpeg) |

</details>

## Device Architectures Studied

Five distinct device stacks were fabricated to isolate the effects of substrate, electrode, and active-layer solvent system:

| Device | Stack | Notes |
|---|---|---|
| **1** | PET / ITO / ZnO NPs (chloroform) / TIPS-Pentacene / Ag | Baseline; illumination through transparent PET/ITO |
| **2** | PET / ITO / ZnO NPs (chloroform + 2-methoxyethanol) / TIPS-Pentacene / Ag | Mixed-solvent ZnO for improved film uniformity |
| **3–4** | PI-based ITO/Ag variants | Explored ITO-on-PI and alternative contact strategies; showed poor adhesion, high leakage current, and unstable photoresponse — excluded from the main results as they did not meet the reproducibility/performance bar of the other stacks. Informed the decision to standardize on Ag electrodes for all subsequent PI devices. |
| **5** | PI / Ag / ZnO NPs (chloroform) / TIPS-Pentacene / Ag | Flexible operation on high-temp-resilient PI substrate |
| **6** | PI / Ag / ZnO NPs (chloroform + 2-methoxyethanol) / TIPS-Pentacene / Ag | Combines flexible substrate + optimized ZnO solvent system |
| **7** | PI / Ag / ZnO Quantum Dots / TIPS-Pentacene / Ag | QD active layer for quantum-confinement effects |

![Device stack cross-section](images/09_device_stack_diagram.jpeg)

## Characterization Setup

Electrical characterization (I–V and C–V, dark and UV-illuminated) was performed using a semi-automated **probe station** (FormFactor MPS150 chuck with micromanipulated probe arms and a Motic stereo microscope for precise probe-to-contact alignment), interfaced with an Arduino-based control unit for switching between UV illumination and dark conditions.

![Probe station characterization setup](images/10_characterization_probe_station.jpeg)

## Results

All ten devices were characterized via **I–V and C–V measurements under dark and UV-illuminated conditions**. The three best-performing devices, representing the most reproducible and stable behavior, are highlighted below.

> **Note on excluded devices:** Devices 3–4 (PI/ITO and alternative contact variants) showed high leakage current, poor electrode adhesion, and unstable photoresponse, and are excluded from the results below. This outcome was itself informative — it's what motivated switching to thermally evaporated Ag as the standard PI-substrate electrode in Devices 5–7, which subsequently performed well.

**Device 1 — PET/ITO/ZnO NPs (chloroform)/TIPS-Pentacene/Ag**
Clear current enhancement under UV illumination relative to dark conditions, with stable junction behavior and increasing conductance under forward bias — confirming reliable charge transport.

![I-V Device 1](images/graph5.1_device1_iv.png)

**Device 2 — PET/ITO/ZnO NPs (chloroform + 2-methoxyethanol)/TIPS-Pentacene/Ag**
Strong, symmetric photoresponse with clean separation between dark and UV currents, and a sharp conductance transition near zero bias — indicating good junction quality.

![I-V Device 2](images/graph5.2_device2_iv.png)

**Device 5 — PI/Ag/ZnO NPs (chloroform)/TIPS-Pentacene/Ag**
Consistent photocurrent enhancement under UV across the full bias range on the flexible PI substrate, with low dark current and clear photo/dark separation — confirming stable self-powered operation under mechanically flexible conditions.

![I-V Device 5](images/graph5.3_device5_iv.png)

### Summary of Findings
- ZnO/TIPS-Pentacene heterojunctions show clear, repeatable photoresponse (2–4 orders of magnitude current enhancement under UV vs. dark) without external bias.
- The mixed-solvent (chloroform + 2-methoxyethanol) ZnO synthesis route produced more uniform films and a cleaner, more symmetric I–V response than the pure-chloroform route.
- Replacing ITO with thermally evaporated Ag on PI substrates resolved adhesion/cracking issues while preserving photodetection performance, confirming Ag as a viable flexible electrode for bendable UV photodetectors.

## Repository Structure
```
.
├── README.md
├── report/
│   └── Project_Report.pdf
└── images/
    ├── 01_substrate_cleaning.jpeg
    ├── 02_pi_taped_for_processing.jpeg
    ├── 03_zno_solvothermal_reaction_setup.jpeg
    ├── 04_pqt_tips_heating.jpeg
    ├── 05_tips_pqt_spin_coating.jpeg
    ├── 06_masked_for_ag_deposition.jpeg
    ├── 07_post_ag_annealing.jpeg
    ├── 08_device_packaging.jpeg
    ├── 09_device_stack_diagram.jpeg
    ├── 10_characterization_probe_station.jpeg
    ├── graph5.1_device1_iv.png     # I-V plot, Device 1 (dark vs. UV)
    ├── graph5.2_device2_iv.png     # I-V plot, Device 2 (dark vs. UV)
    └── graph5.3_device5_iv.png     # I-V plot, Device 5 (dark vs. UV)
```

## Future Work
- Extend spectral response characterization beyond UV (visible/NIR) using perovskite or QD sensitization.
- Quantitative responsivity, detectivity, and response-time measurements across all ten devices.
- Bending-cycle endurance testing to quantify mechanical degradation of Ag vs. ITO electrodes.
- Encapsulation studies to improve ambient stability of the organic (TIPS-Pentacene) layer.

---
*Fabricated and characterized as part of an undergraduate research project on flexible, self-powered optoelectronic devices.*
