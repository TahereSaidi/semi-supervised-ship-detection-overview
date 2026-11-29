# Semi-Supervised Ship Detection with Pseudo-Label Refinement and Mask-Based Consistency

This project presents a semi-supervised object detection framework for detecting ships in coastal-camera and onboard-vessel imagery. It builds on [Efficient Teacher](https://github.com/AlibabaResearch/efficientteacher) and adds pseudo-label refinement and mask-based consistency regularization to make use of unlabeled images when labeled data is limited.

> **Availability:** This repository is a public project overview. The full training implementation and dataset are not publicly available.

## Project Overview

Training an object detector typically requires images annotated with bounding boxes. In maritime settings, unlabeled images may be easier to collect than labeled ones. This project investigates whether training with both labeled and unlabeled images can improve single-class ship detection when labeled data is limited.

## Data

The private dataset contains images from coastal cameras and cameras mounted on vessels. It contains one object class: `ship`.

The experiments use four labeled-data settings:

| Labeled-data setting | Labeled training images | Unlabeled training images |
| --- | ---: | ---: |
| 1% | 1,000 | 117,000 |
| 2% | 2,000 | 116,000 |
| 5% | 5,000 | 113,000 |
| 10% | 10,000 | 108,000 |

## Method

The framework uses a teacher–student training setup with the following components:

- **Efficient Teacher (ET):** The baseline semi-supervised object detection framework.
- **Teacher Refinement (TR):** Teacher-generated pseudo-labels are scored based on their consistency across two augmented views. A pseudo-label is accepted if its consistency score exceeds `0.35`.
- **Mask-Based Consistency (MBC):** For unlabeled images, a consistency loss penalizes differences between the student's predictions on masked and unmasked versions of the same image.
- **Training augmentations:** The framework uses image augmentations during training, including mosaic augmentation.

The full training objective combines supervised detection loss, unsupervised detection loss, and mask-based consistency loss:

$$
L = L_S + L_U + L_{\text{cons-mask}}
$$

## Experimental Results

The table reports mAP@0.5 for the baselines, individual components, and full method across the four labeled-data settings.

| Model | 1% labeled | 2% labeled | 5% labeled | 10% labeled |
| --- | ---: | ---: | ---: | ---: |
| YOLOv5s | 0.703 | 0.747 | 0.789 | 0.815 |
| Efficient Teacher (ET) | 0.786 | 0.805 | 0.829 | 0.841 |
| ET + Teacher Refinement (TR) | 0.820 | 0.831 | 0.848 | 0.851 |
| ET + Mask-Based Consistency (MBC) | 0.794 | 0.810 | 0.834 | 0.846 |
| **ET + TR + MBC** | **0.826** | **0.834** | **0.850** | **0.852** |

The full method achieved the highest reported mAP@0.5 across all four labeled-data settings. In the 1% labeled-data setting, it achieved 0.826 mAP@0.5 versus 0.786 for the Efficient Teacher baseline, a gain of 4.0 percentage points.

## Research Status

**Paper:** *Semi-Supervised Ship Detection with Pseudo Label Refinement and Mask-Based Consistency*  
**Status:** Under review
