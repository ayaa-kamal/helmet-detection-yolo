# 🪖 Safety Helmet Detection using YOLO11

A Computer Vision object detection system for detecting workers with and without safety helmets in construction environments.

The project uses YOLO11 to perform helmet detection on images and videos.

---

## 🎯 Project Overview

The system detects and classifies workers into two classes:

- `person_with_helmet`
- `person_no_helmet`

It supports both image and video inference and produces bounding boxes, class labels, and confidence scores.

---

## 📊 Dataset

The project uses a Safety Helmet Wearing Dataset containing 5,000 images and 5,000 XML annotations.

After validation, 4,979 valid samples were used:

| Split | Images |
|---|---:|
| Training | 3,983 |
| Validation | 497 |
| Test | 499 |

The original Pascal VOC annotations were converted to YOLO format.

---

## 🤖 Model

Two YOLO11 models were evaluated:

- YOLO11n — Baseline
- YOLO11s — Final Model

YOLO11s was selected based on its performance on the unseen test set.

---

## 📈 Final Results

### YOLO11s — Test Set

| Metric | Score |
|---|---:|
| Precision | **89.7%** |
| Recall | **78.8%** |
| mAP@50 | **89.1%** |
| mAP@50-95 | **64.8%** |

### No Helmet Detection

| Metric | Score |
|---|---:|
| Precision | **89.4%** |
| Recall | **75.1%** |
| mAP@50 | **86.3%** |

---

## 🖼️ Inference

The final model was tested on:

- Test images
- Random images
- Video input

The model generates bounding boxes, predicted classes, and confidence scores.

---

## 🛠️ Technologies

- Python
- YOLO11
- Ultralytics
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Google Colab

---
