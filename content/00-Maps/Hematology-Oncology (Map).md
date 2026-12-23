---
title: "Hematology-Oncology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🩸 Hematology-Oncology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Adverse Reactions of Common Antineoplastics]]
- [[Approach: Anemia in Adults (Hb Threshold → Reticulocyte → Iron Study Interpretation)]]
- [[Burkitt Lymphoma]]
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
- [[CLL / SLL (Chronic Lymphocytic Leukemia / Small Lymphocytic Lymphoma)]]
- [[Diffuse Large B-cell Lymphoma (DLBCL)]]
- [[EKG — Systematic Interpretation]]
- [[Febrile Neutropenia]]
- [[Follicular Lymphoma]]
- [[Hairy Cell Leukemia (HCL)]]
- [[Hodgkin Lymphoma (Classical HL & NLPHL)]]
- [[LPL / Waldenström Macroglobulinemia (WM)]]
- [[Lymphoma — Approach, Staging & Classification Overview]]
- [[Mantle Cell Lymphoma (MCL)]]
- [[Marginal Zone Lymphoma (MZL) — MALT / Nodal / Splenic]]
- [[MGUS, Smoldering MM & MGRS]]
- [[Multiple Myeloma (MM)]]
- [[Oncologic Emergencies]]
- [[Other Aggressive B-cell Lymphomas (PEL, Plasmablastic, PMBL, PCNSL, IVL)]]
- [[POEMS Syndrome & AL Amyloidosis]]
- [[Thalassemia]]
- [[Thrombocytopenia & Bleeding Disorders]]
- [[TTP & HUS (Thrombotic Microangiopathy)]]

<small>40 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Hematology-Oncology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Hematology-Oncology"
WHERE type = "Standing Order"
SORT file.name ASC
```
