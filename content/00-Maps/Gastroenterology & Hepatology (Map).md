---
title: "Gastroenterology & Hepatology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🥼 Gastroenterology & Hepatology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[Acute Cholangitis]]
- [[Acute Cholecystitis]]
- [[Acute Diverticulitis]]
- [[Acute Gastroenteritis & Infectious Diarrhea]]
- [[Acute Liver Failure (ALF)]]
- [[Acute Mesenteric Ischemia (AMI)]]
- [[Acute Pancreatitis]]
- [[Approach — Acute Abdomen]]
- [[Approach: RUQ Pain in Adults]]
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
- [[Cirrhosis]]
- [[EKG — Systematic Interpretation]]
- [[H. pylori Infection & Eradication]]
- [[Hepatic Encephalopathy (HE)]]
- [[Peptic Ulcer Disease & Perforation]]
- [[Portal Hypertension]]
- [[Spontaneous Bacterial Peritonitis (SBP)]]
- [[UGIB (Upper Gastrointestinal Bleeding)]]
- [[Viral Hepatitis]]

<small>36 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Gastroenterology-&-Hepatology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Gastroenterology-&-Hepatology"
WHERE type = "Standing Order"
SORT file.name ASC
```
