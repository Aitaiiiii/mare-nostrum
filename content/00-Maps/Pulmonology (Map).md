---
title: "Pulmonology (Map)"
type: Map
tags: [map]
cssclasses:
  - map
---

# 🫁 Pulmonology

## Contents

- [[[TEST] IMG_0117]]
- [[[TEST] IMG_0245]]
- [[[TEST] IMG_9560]]
- [[ARDS (Acute Respiratory Distress Syndrome)]]
- [[Asthma Exacerbation (Acute Severe Asthma)]]
- [[Capnography & ETCO₂ Monitoring (Waveform Phases, P(a-ET)CO₂ Gradient & Clinical Applications)]]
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
- [[Community-Acquired Pneumonia (CAP)]]
- [[COPD Exacerbation (AECOPD — Acute Exacerbation of Chronic Obstructive Pulmonary Disease)]]
- [[CTD-ILD (Connective Tissue Disease–Associated Interstitial Lung Disease)]]
- [[CXR & Pulmonary Function Test Interpretation]]
- [[EKG — Systematic Interpretation]]
- [[ETT Weaning (Liberation from Mechanical Ventilation)]]
- [[HP/BIP (Hypersensitivity Pneumonitis / Bronchiolocentric Interstitial Pneumonia)]]
- [[ILD (Interstitial Lung Disease)]]
- [[IPF (Idiopathic Pulmonary Fibrosis)]]
- [[Mechanical Ventilation (Fundamentals, Modes & Monitoring)]]
- [[Oxygenation Monitoring — Indices (P/F · S/F · OI · ROX), Pulse Oximetry & Dyshemoglobinemia]]
- [[PFT (Pulmonary Function Tests) — Spirometry, Lung Volume & DLCO]]
- [[Pneumothorax (Spontaneous & Tension)]]
- [[PPF (Progressive Pulmonary Fibrosis)]]

<small>35 notes · live filterable table available in Obsidian (Dataview).</small>


## Monographs by subspecialty

```dataview
LIST rows.file.link
FROM "02-Clerkship/Internal-Medicine/Pulmonology"
WHERE type != "EKG" AND type != "Map"
GROUP BY default(subspecialty, "General")
SORT subspecialty ASC
```

## Order sets

```dataview
LIST file.link
FROM "Standing-Orders/Pulmonology"
WHERE type = "Standing Order"
SORT file.name ASC
```
