---
title: "Infectious Disease (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🦠 Infectious Disease

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Acute Bacterial Meningitis]]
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
- [[Cellulitis & Skin-Soft-Tissue Infection (SSTI)]]
- [[Dengue & Dengue Hemorrhagic Fever]]
- [[Drug Allergy & Hypersensitivity]]
- [[EKG — Systematic Interpretation]]
- [[Herpes Zoster & Zoster Vaccination]]
- [[HIV — Diagnosis, ART & Opportunistic Infections]]
- [[HSV Encephalitis (Viral Encephalitis)]]
- [[Malaria & Severe Malaria]]
- [[Neurotoxic Snakebite (Elapid Envenoming)]]
- [[Statin for CVD Prevention in PLWH (Beyond Viral Suppression)]]
- [[Tetanus]]
- [[Tropical Infectious Diseases (Malaria, Rickettsia & Vector-borne)]]
- [[Urinary Tract Infection & Pyelonephritis]]

<small>32 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Infectious-Disease"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Infectious-Disease"
WHERE type = "Standing Order"
SORT file.name ASC
```
