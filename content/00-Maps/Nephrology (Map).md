---
title: "Nephrology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🫘 Nephrology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Acute Kidney Injury (AKI)]]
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
- [[Chronic Kidney Disease (CKD)]]
- [[DDS (Dialysis Disequilibrium Syndrome)]]
- [[Dyskalemia (Hypo- & Hyperkalemia)]]
- [[EKG — Systematic Interpretation]]
- [[Hypercapnic Metabolic Alkalosis (Mixed Acid-Base Disorder)]]
- [[Hyperphosphatemia]]
- [[Hyponatremia]]
- [[Hypophosphatemia]]
- [[Metabolic Acidosis]]
- [[Paraproteinemia & the Kidney (Monoclonal Gammopathy Kidney Disease / MGRS)]]
- [[Rhabdomyolysis]]
- [[Urolithiasis (Renal Colic)]]

<small>31 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Nephrology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Nephrology"
WHERE type = "Standing Order"
SORT file.name ASC
```
