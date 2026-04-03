Here’s a **short, clean README** you can directly use for your GitHub repo based on your paper :

---

# 🩺 Bone Suppression for Pneumothorax Segmentation

This repository contains the implementation for our IEEE ISBI 2026 paper:
**“Obscuration to Clarity: Bone Suppression for Enhanced Localization in Pneumothorax Segmentation of Chest Radiographs.”**

## 📌 Overview

Chest X-rays (CXRs) often suffer from rib and clavicle overlap, making pneumothorax localization difficult.
This project introduces **bone suppression as a preprocessing step** to improve segmentation performance across deep learning models.

## 🚀 Key Contributions

* 🧠 Novel use of **bone suppression for pixel-wise segmentation**
* 🔁 Evaluated across **4 architectures** (CNNs + Transformers)
* 📊 Tested on **2 public datasets** (SIIM-ACR, PTX-498)
* 📈 Improvements validated using **3 metrics**:

  * Dice Score (DSC)
  * Mean Average Surface Distance (MASD)
  * Normalized Surface Dice (NSD)
* ✅ **Statistically significant gains (p < 0.05)** across all models

## 🏗️ Pipeline

1. Bone suppression using a ResNet-based model
2. Preprocessing & augmentation
3. Segmentation using:

   * UNet++
   * MANet
   * SegFormer
   * TransUNet

## 📊 Results

* ↑ Dice Score: up to **+4.9%**
* ↓ MASD: up to **17% improvement**
* ↑ NSD: up to **+5.9%**
* ↑ MCC: up to **+9.5%**

Bone suppression consistently improves **boundary localization and segmentation quality**, independent of architecture.

## 📂 Datasets

* SIIM-ACR Pneumothorax Dataset
* PTX-498 Dataset

*(Datasets are publicly available; refer to their official sources for access.)*

## ⚙️ Training Details

* Optimizer: Adam
* Learning Rate: 1e-4
* Loss: Dice + BCE
* Image Size: 512×512

## 📎 Citation

If you use this work, please cite:

```
@article {Shukla2026.02.17.706467,
	author = {Shukla, Ananya and Rao, Amog and Siddharth, S. and Bao, Rina},
	title = {Obscuration to Clarity: Bone Suppression for Enhanced Localization in Pneumothorax Segmentation of Chest Radiographs},
	elocation-id = {2026.02.17.706467},
	year = {2026},
	doi = {10.64898/2026.02.17.706467},
	publisher = {Cold Spring Harbor Laboratory},
	abstract = {Chest radiography (CXR) is a primary modality for assessing cardiopulmonary conditions, but its effectiveness is limited by anatomical obstructions (e.g., ribs, clavicles) that hinder accurate pneumothorax segmentation, boundary delineation, and severity estimation. While deep learning{\textendash}based bone suppression improves soft-tissue visibility, its utility for precise pixel-wise localization remains underexplored. This study investigates the downstream application of bone suppression for pneumothorax segmentation, integrating it as a preprocessing step to mitigate bony obscuration. We evaluate its impact across CNN and Vision Transformer models on two public datasets, where models trained on bone-suppressed CXRs significantly outperform (p \&lt; 0.05) non-suppressed counterparts, achieving up to 17\% improvement in Mean Average Surface Distance (MASD), 4.9\% in Dice Similarity Coefficient (DSC), and 5.9\% in Normalized Surface Dice (NSD), alongside a 9.5\% gain in Matthew{\textquoteright}s Correlation Coefficient (MCC). These results demonstrate bone suppression as an architecture-independent enhancement for pneumothorax localization, improving the reliability of automated CXR interpretation.Competing Interest StatementThe authors have declared no competing interest.Plaksha University, https://ror.org/01752qx54, OOR/PU- SRG/2023-24/06},
	URL = {https://www.biorxiv.org/content/early/2026/02/18/2026.02.17.706467},
	eprint = {https://www.biorxiv.org/content/early/2026/02/18/2026.02.17.706467.full.pdf},
	journal = {bioRxiv}
}
```

## 🤝 Acknowledgements

Plaksha University & Boston Children’s Hospital for support and collaboration.
