# 🌳 Tree Segmentation with TextSAM (Zero-Shot GeoAI on UAV RGB)
<img width="1722" height="1130" alt="image" src="https://github.com/user-attachments/assets/4055b5b6-2e2e-416e-93b1-bc5e5ce114c4" />

This repository demonstrates **zero-shot** tree-crown segmentation on UAV RGB imagery using **TextSAM**—a **Vision-Language Model (VLM)** built on **SAM** (Segment Anything).  
Without any task-specific training, a **Foundation Model** is guided by a simple text prompt (`"tree"`) to delineate crowns directly in ArcGIS Pro.  
Keywords: **GeoAI**, **Foundation Model**, **Zero-Shot**, **Vision Language Model**, **SAM**, **TextSAM**.

---

## Introduction

Mapping individual trees from high-resolution UAV imagery is traditionally done with hand-crafted rules or supervised models that require labels.  
Here we showcase a **zero-shot GeoAI** approach: **TextSAM** leverages natural-language prompts to segment objects **without training on the target dataset**.  
On 10 cm UAV RGB, we prompt the model with `"tree"` and obtain accurate crown polygons across mixed urban canopy.

---

## Methods

**Data**
- UAV orthomosaic, **10 cm** spatial resolution (RGB).
- Area: urban greenspace with mixed tree sizes and canopy densities.

**Model & Tooling**
- ArcGIS Pro (Image Analyst, Deep Learning Libraries installed).
- **TextSAM** (`.dlpk`) — text-guided SAM (**Foundation Model**; **Vision-Language Model**).
- Geoprocessing tool: **Detect Objects Using Deep Learning**.

**Zero-Shot Parameters (final config)**
| Setting            | Value      |
|--------------------|------------|
| Text Prompt        | `tree`     |
| Padding            | **256**    |
| Batch Size         | **4**      |
| Box Threshold      | **0.25**   |
| Text Threshold     | **0.40**   |
| TTA Scales         | **1**      |
| NMS Overlap        | **0.30**   |
| Input Resolution   | **10 cm**  |
| Non-Max Suppression| **Enabled**|
| Tile Size (Env.)   | **1024**   |

**Procedure (ArcGIS Pro)**
1. Add UAV 10 cm RGB to map.  
2. Open **Detect Objects Using Deep Learning** → set **Model Definition** to *TextSAM.dlpk*.  
3. Enter the **Parameters** above (Text Prompt = `tree`).  
4. (Optional) Minimal cleanup: *Aggregate Polygons* (0.2–0.3 m) to close tiny gaps, *Delete Identical* to remove duplicates.  
5. Export polygons as the final crown layer.

---

## Results

- **Most trees detected** with clean, single-segment crowns.  
- Handles dense canopy rows and varied illumination well.  
- **Few large trees** (very broad crowns) are **partially detected or missed**; see Discussion.  
- False positives were limited with the chosen thresholds and NMS.
<img width="1990" height="1062" alt="image" src="https://github.com/user-attachments/assets/490df7d1-11b6-4dee-9140-dc51a8da1b39" />
<img width="1724" height="859" alt="image" src="https://github.com/user-attachments/assets/5054a0e8-b807-4098-8b02-39e881d3f13a" />
<img width="483" height="790" alt="image" src="https://github.com/user-attachments/assets/896f9dcc-8875-41b6-bfa1-0949b2ba6191" />

---

## Discussion

**What worked**
- **Zero-shot** prompting with a **Foundation Model (TextSAM)** enabled fast, training-free tree mapping.  
- With **Padding = 256** and **Box/Text thresholds (0.25/0.40)**, TextSAM produced stable crowns across mixed urban scenes.  
- The approach is reproducible and lightweight for exploratory **GeoAI** analyses.

**Limitations & next steps**
- **Large crowns**: a few big trees were **not fully captured**. Further **hyperparameter tuning** can help:
  - Increase **Tile Size** (e.g., 1536) while keeping Padding 256.
  - Slightly lower **Box Threshold** (0.20) if recall is desired, paired with higher **Text Threshold** (0.45–0.50) to control false positives.
  - (Advanced) Run a **two-scale pass** (e.g., a coarser pass for large crowns) and compare.
- If comprehensive accuracy is required, consider:
  - Light **fine-tuning** on local labels (arcgis.learn / SAM-assisted labeling).  
  - A dedicated detector (e.g., tree instance segmentation/detection model) as a complement to **TextSAM**.

**Takeaway**
- For **UAV 10 cm RGB**, **TextSAM** provides a strong **zero-shot** baseline for tree segmentation—fast to deploy, minimal setup, and accurate for most crowns—while acknowledging edge cases (very large trees) that benefit from further tuning or multi-scale strategies.

---
