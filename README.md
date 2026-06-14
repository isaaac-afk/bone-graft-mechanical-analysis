# Bone vs. Graft Materials — Mechanical Property Comparison

A structure–property analysis comparing **natural bone** with common **bone-graft and scaffold
materials** on the three properties that decide whether a graft behaves like bone: **stiffness**
(elastic modulus), **strength**, and **toughness**. Built in Python / pandas / matplotlib.

> **Author:** Isaac Glenu — Systems Design Engineering (Biomedical), University of Waterloo

---

## The question
A bone graft must sit in a narrow mechanical window. Too **stiff** (solid titanium) → it shields the
bone from load, which then weakens and resorbs (*stress shielding*). Too **weak/compliant** (a soft
polymer) → it can't carry physiological load. This project visualizes where each candidate material
sits relative to bone, and why **composite, 3D-printed biopolymer–ceramic scaffolds** are the strategy
for hitting the target.

## What's inside
- **Stiffness comparison** (log-scale bar chart) with the trabecular–cortical bone band marked.
- **Ashby-style strength–stiffness map** highlighting the bone target region.
- **Approximate toughness** comparison (energy absorbed before failure).
- **Stress-shielding indicator** — each material's modulus relative to cortical bone.
- Written interpretation tying it to bone-graft / scaffold research.

## Key findings
- No single conventional material matches bone: metals (Ti-6Al-4V, ~6.5× cortical stiffness) and dense
  hydroxyapatite (~5.6×) are far too stiff; polymers are compliant and weak.
- Ceramics match stiffness but are **brittle** (low toughness); bone's edge is its *balance* of all
  three properties.
- **Composites (PLA/HA, PCL/HA) are the tuning lever** that moves a material toward the bone region —
  the rationale behind 3D-printable biopolymer–ceramic bone grafts.

## Data provenance
Values are **real, representative figures compiled from the published literature** (`source` column in
`bone_graft_mechanical_properties.csv`). They are single representative points drawn from reported
ranges and mix tensile/compression/flexural test modes, so they support **order-of-magnitude
structure–property comparison**, not exact measurement. The toughness figure is an explicitly
**approximate** triangular proxy (½ × strength × strain-to-failure), since true toughness needs full
stress–strain curves.

### Sources
- Human bone mechanics review — *Bone Mechanical Properties in Healthy and Diseased States*, PMC6053074.
- Cortical/cancellous moduli — Pérez-Pevida et al. (2016), *BioMed Research International* (FEA of
  implant alloys; cortical ~15–17 GPa, Ti-6Al-4V 110 GPa).
- Cortical strength/strain — canine cortical bone study, PubMed 22595311.
- PCL properties — *Polycaprolactone as biomaterial for bone scaffolds*, PMC6854079.
- PLA/PCL scaffolds — *Tailoring mechanical/degradation properties of 3DP PLA/PCL scaffolds*
  (ResearchGate 389815718).
- PCL/HA scaffolds — PubMed 24425377; ScienceDirect S2214993721000737.
- PLA/HA nanocomposite — Springer *J. Mater. Sci.* s10853-023-08149-4.
- Ti-6Al-4V / HA stiffness mismatch & stress shielding — ScienceDirect S100503021830286X; multiple
  implant-materials studies.

## Run it
```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook bone_graft_mechanical_analysis.ipynb
```

## Files
- `bone_graft_mechanical_analysis.ipynb` — the analysis (runs top-to-bottom).
- `bone_graft_mechanical_properties.csv` — the compiled, cited dataset.
- `figures/` — exported plots.

## Possible next steps
- Digitize full stress–strain curves for true toughness (vs. the triangular proxy).
- Add porosity and apply Gibson–Ashby cellular-solids scaling for the scaffolds.
- Expand the composite series (varying HA wt %) to show tunability explicitly.

---
*Compiled from published literature; representative values for structure–property comparison.*
