---
title: "Endocrinology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🦋 Endocrinology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Adrenal Crisis (Acute Adrenal Insufficiency)]]
- [[Adrenal Disorders]]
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
- [[Diabetes Complications]]
- [[DKA (Diabetic Ketoacidosis)]]
- [[EKG — Systematic Interpretation]]
- [[HHS (Hyperosmolar Hyperglycemic State)]]
- [[Hypercalcemia & Hypocalcemia]]
- [[Myxedema Coma (Decompensated Hypothyroidism)]]
- [[Thyroid Disorders (Thyrotoxicosis & Hypothyroidism)]]
- [[Thyroid Storm]]
- [[Type 2 Diabetes Mellitus (T2DM)]]

<small>29 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Endocrinology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Endocrinology"
WHERE type = "Standing Order"
SORT file.name ASC
```
