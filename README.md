# Industrial Component Quality Classification

> *Automated quality control using image preprocessing, component detection, and multi-modal feature extraction (Gabor filters + Wavelet transforms) on 20 industrial images.*

[![MATLAB](https://img.shields.io/badge/MATLAB-R2024a-orange)](https://mathworks.com)
[![Course](https://img.shields.io/badge/UNT-CSCE%205222%20Feature%20Engineering%20Fall%202024-00853E)]()

**Group 3:** Tarun Sadarla (Member 1) · Ramyasri Murugesan (Member 2) · Jeevan Umesha (Member 3) · Rena Bipinkumar Patel (Member 4)

---

## Overview

In manufacturing and industrial quality control, visually distinguishing "good" from "bad" components is critical — yet manual inspection is slow and error-prone. This project develops an automated pipeline to classify components in 1000×1000 pixel industrial images using:

1. **Image preprocessing** — normalise lighting variation
2. **Component detection and isolation** — locate individual components
3. **Multi-modal feature extraction** — Gabor filters and Wavelet transforms
4. **Threshold-based classification** — good (textured) vs. bad (non-textured)

The dataset consists of 20 images photographed under varying external lighting conditions, causing significant over/under-exposure that makes texture patterns (the key discriminating feature) difficult to detect.

---

## My Contributions (Project Lead — Image Preprocessing & Component Detection)

### 1. Image Preprocessing (`src/matlab/Preprocessing.mlx`)
- Converted RGB images to **grayscale**
- Applied **Gaussian smoothing** to reduce noise (kernel tuned per image set)
- Applied **Histogram Equalization** to normalise intensity variations from different lighting conditions
- Saved preprocessed images to `data/preprocessed_images/`

**Key finding from Update 2:** Component detection actually performed **better on the original images** than on the preprocessed versions. Over-normalisation by histogram equalization removed some of the intensity contrast that helped edge detection locate component boundaries. Subsequent runs used original images directly.

### 2. Component Detection (`src/matlab/Component_Detection.mlx`)
- Applied **Sobel edge detection** on the original images
- Used **adaptive thresholding** to handle varying illumination levels
- Applied **morphological operations** (dilation, erosion, closing) to fill gaps and clean boundaries
- Applied **connected component labeling** to identify individual components
- Generated bounding boxes around detected components; saved to `data/detected_components/`

### 3. Component Isolation (`src/matlab/Component_Isolation.mlx`)
- Cropped individual components from the original image using bounding boxes
- Saved isolated component patches for downstream feature extraction
- Output used directly by Jeevan and Rena for Gabor/Wavelet feature extraction

### 4. Ground Truth Annotation (`data/ground_truth/`)
- Used **MATLAB Image Labeler** to manually annotate all 20 images
- Marked "good" components with **green boxes** and "bad" components with **red boxes**
- Generated 20 `.mat` annotation files (NakedTop01.mat – NakedTop20.mat)
- Annotations used as ground truth for mIoU evaluation

---

## Full Pipeline

```
Input Images (NakedTop01–20.jpg, 1000×1000px)
    ↓
Preprocessing.mlx         ← Tarun: grayscale + Gaussian + histogram equalisation
    ↓
Component_Detection.mlx   ← Tarun: Sobel edges + adaptive threshold + morphological ops
    ↓
Component_Isolation.mlx   ← Tarun: crop individual components from bounding boxes
    ↓
    ├─ Gabor_Features_1.mlx / Gabor_Features_2.mlx     ← Jeevan + Rena
    └─ WaveletTransform.mlx                             ← Jeevan + Rena
    ↓
Label_Extraction.mlx + Feature vector merging (gabor1/2_merged_data.mat, wavelet_merged_data.mat)
    ↓
    ├─ Gabor1_Classification.mlx / Gabor2_Classification.mlx
    ├─ Wavelet_Classification.mlx + Wavelet_Type_Classification.mlx
    └─ Mixed classifiers (*_Mixed_Classification.mlx)   ← Threshold-based (Ramyasri)
    ↓
Evaluation: mIoU (localization) + Accuracy/Precision/Recall/F1
```

---

## Feature Extraction Methods

### Gabor Filters (Members 3, 4)
Gabor filters were applied with **multiple orientations and spatial frequencies** to capture texture patterns characteristic of "good" components. Two Gabor filter configurations were evaluated:
- **Gabor 1** (`Gabor_Features_1.mlx`): Configuration 1 — orientation and frequency set 1
- **Gabor 2** (`Gabor_Features_2.mlx`): Configuration 2 — different orientation/frequency parameters

For each component, statistical features (mean, standard deviation) were computed over the filter responses and stored as per-component feature vectors.

### Wavelet Transforms (Members 3, 4)
Multi-level wavelet decomposition was performed using **Haar**, **Daubechies (db2)**, **Symlet (sym4)**, and **Coiflet (coif1)** wavelet families to capture multi-scale texture features at different frequency bands:
- `WaveletTransform.mlx` — raw decomposition
- `Wavelet_Classification.mlx` — single-level classification
- `Wavelet_Type_Classification.mlx` — wavelet-type comparative classification

### Classification (Member 2 — Ramyasri)
Combined Gabor and Wavelet feature vectors are merged and classified using a **threshold-based approach**:
- Compute mean frequency response from the combined feature vector
- If frequency response > threshold → **Textured → Good component**
- If frequency response ≤ threshold → **Non-textured → Bad component**

Mixed classifiers combine Gabor and Wavelet responses for improved robustness.

---

## Evaluation Metrics

**Component Localization:** mIoU (Mean Intersection over Union)

```
MIoU = (1/N) Σ |P_i ∩ G_i| / |P_i ∪ G_i|
```

**Classification:** Accuracy, Precision, Recall, F1-Score

---

## Repository Structure

```
industrial-component-classification/
│
├── README.md
├── .gitignore
│
├── src/matlab/                           ← All MATLAB Live Scripts (.mlx)
│   ├── Preprocessing.mlx                 ← Tarun: grayscale + Gaussian + hist. eq.
│   ├── Component_Detection.mlx           ← Tarun: Sobel + morphological ops + bbox
│   ├── Component_Isolation.mlx           ← Tarun: crop individual components
│   ├── Component_Evaluation.mlx          ← mIoU evaluation
│   ├── Label_Extraction.mlx              ← Extract labels from ground truth
│   ├── Gabor_Features_1.mlx              ← Gabor feature extraction (config 1)
│   ├── Gabor_Features_2.mlx              ← Gabor feature extraction (config 2)
│   ├── Gabor1_Classification.mlx         ← Gabor 1 threshold classifier
│   ├── Gabor2_Classification.mlx         ← Gabor 2 threshold classifier
│   ├── Gabor1_Mixed_Classification.mlx   ← Gabor 1 + wavelet mixed classifier
│   ├── Gabor2_Mixed_Classification.mlx   ← Gabor 2 + wavelet mixed classifier
│   ├── Gabor1_Label_Merge.mlx            ← Merge Gabor 1 labels
│   ├── Gabor2_Label_Merge.mlx            ← Merge Gabor 2 labels
│   ├── WaveletTransform.mlx              ← Raw wavelet decomposition
│   ├── Wavelet_Classification.mlx        ← Wavelet threshold classifier
│   ├── Wavelet_Type_Classification.mlx   ← Classifier by wavelet type
│   ├── Wavelet_Mixed_Classification.mlx  ← Wavelet + Gabor mixed
│   ├── Wavelet_Type_Mixed_Classification.mlx
│   ├── Wavelet_Threshold_Classification* ← Threshold variation study
│   ├── Wavelet_Label_Merge.mlx
│   └── Test_*.mlx                        ← Test scripts for each classifier
│
├── data/
│   ├── images/                           ← 20 original 1000×1000 input images
│   │   └── NakedTop01–20.jpg
│   ├── ground_truth/                     ← Manual MATLAB Image Labeler annotations
│   │   └── NakedTop01–20.mat             ← Good (green) / Bad (red) component boxes
│   ├── detected_components/              ← Bounding box detection outputs
│   ├── preprocessed_images/              ← Preprocessed image outputs
│   └── feature_outputs/
│       ├── gabor1_features.zip           ← Per-component Gabor 1 feature vectors
│       ├── gabor2_features.zip           ← Per-component Gabor 2 feature vectors
│       ├── wavelet_features.zip          ← Per-component wavelet feature vectors
│       └── all_feature_vectors.mat       ← Combined merged feature matrix
│
├── results/
│   ├── fig_pipeline.png                  ← Full pipeline diagram
│   ├── fig_detection_comparison.png      ← Original vs preprocessed detection
│   └── fig_timeline.png                  ← Project timeline across 6 phases
│
└── docs/
    ├── final_presentation.pptx           ← Dec 3 final class presentation
    ├── project_plan_nov6.pdf             ← Initial project plan
    ├── update1_nov9.pdf                  ← Progress update 1 (Nov 9)
    ├── update2_nov14.pdf                 ← Progress update 2 (Nov 14)
    ├── update3_nov21.pdf                 ← Progress update 3 (Nov 21)
    └── pipeline_diagram.drawio           ← Pipeline architecture (draw.io)
```

---

## Requirements

All code is implemented in **MATLAB** using Live Scripts (.mlx):
- Image Processing Toolbox (edge detection, morphological operations)
- Wavelet Toolbox (wavelet decomposition)
- Statistics and Machine Learning Toolbox (classification, feature analysis)

---

## Dataset

20 grayscale-equivalent photographs of industrial components on a circular platter, each 1000×1000 pixels. Due to variations in lighting:
- Some images are **over-exposed** (bright regions lose texture detail)
- Some images are **under-exposed** (dark regions obscure patterns)
- "Good" components show clear **cross/strip texture patterns** on their surface
- "Bad" components appear **plain/blank** without visible texture

Ground truth annotations created using **MATLAB Image Labeler** (manual annotation).

---

*CSCE 5222 — Feature Engineering, University of North Texas, Fall 2024*
*Instructor: Prof. Dr. Xiaohui Yuan*
