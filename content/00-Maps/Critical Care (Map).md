---
title: "Critical Care (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🧪 Critical Care

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Accidental Hypothermia]]
- [[Anaphylaxis]]
- [[Approach — The Poisoned Patient]]
- [[Approach — Undifferentiated Shock]]
- [[Beta-Blocker & Calcium-Channel-Blocker Overdose]]
- [[Carbon Monoxide Poisoning]]
- [[Case #]]
- [[Case # 14]]
- [[Case #1]]
- [[Case #10]]
- [[Case #11]]
- [[Case #12]]
- [[Case #13]]
- [[Case #2]]
- [[Case #3]]
- [[Case #4]]
- [[Case #5]]
- [[Case #6]]
- [[Case #7]]
- [[Case #8]]
- [[Case #9]]
- [[Caustic (Corrosive) Ingestion]]
- [[Clinical Epidemiology & Study Design]]
- [[Common Toxidromes]]
- [[Diuretic Therapy in Critically Ill]]
- [[Drowning]]
- [[EKG — Systematic Interpretation]]
- [[Electrical Injury]]
- [[Fluid Responsiveness (Preload Responsiveness Assessment)]]
- [[Heat Stroke]]
- [[MV Waveform & PVA (Waveform Interpretation, Patient-Ventilator Asynchrony & Troubleshooting)]]
- [[Opioid Overdose]]
- [[Organophosphate & Carbamate Poisoning]]
- [[PADIS (Pain, Agitation/Sedation, Delirium, Immobility & Sleep in ICU)]]
- [[Paracetamol (Acetaminophen) Overdose]]
- [[Paraquat Poisoning]]
- [[Post-op Oliguria (Explore Laparotomy)]]
- [[Salicylate (Aspirin) Overdose]]
- [[Sepsis (Sepsis-3)]]
- [[Serotonin Syndrome & Neuroleptic Malignant Syndrome]]
- [[Toxic Alcohol Poisoning (Methanol & Ethylene Glycol)]]
- [[Tricyclic Antidepressant (TCA) Overdose]]
- [[VV-ECMO (Veno-Venous Extracorporeal Membrane Oxygenation)]]

<small>46 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Critical-Care"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Critical-Care"
WHERE type = "Standing Order"
SORT file.name ASC
```
