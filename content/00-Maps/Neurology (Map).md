---
title: "Neurology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🧠 Neurology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Acute Ischemic Stroke (2026 AHA/ASA Update)]]
- [[Alcohol Withdrawal & Delirium Tremens]]
- [[Aneurysmal Subarachnoid Hemorrhage (SAH)]]
- [[Approach — Altered Mental Status & Coma]]
- [[Approach: Vertigo & Dizziness (Timing-and-Triggers — AVS · s-EVS · t-EVS)]]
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
- [[EKG — Systematic Interpretation]]
- [[Guillain-Barré Syndrome (GBS)]]
- [[Headache]]
- [[Myasthenic Crisis]]
- [[Seizure & Epilepsy]]
- [[Spinal Cord Compression & Cauda Equina Syndrome]]
- [[Spontaneous Intracerebral Hemorrhage (ICH)]]
- [[Status Epilepticus]]

<small>31 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Neurology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Neurology"
WHERE type = "Standing Order"
SORT file.name ASC
```
