---
title: "Rheumatology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🦴 Rheumatology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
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
- [[Common Arthritis (Gout, Crystal & Approach)]]
- [[EKG — Systematic Interpretation]]
- [[Systemic Lupus Erythematosus (SLE)]]

<small>21 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Rheumatology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Rheumatology"
WHERE type = "Standing Order"
SORT file.name ASC
```
