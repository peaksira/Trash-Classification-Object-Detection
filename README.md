# Trash Classification & Object Detection

## Project Overview

A computer vision project that applies deep learning
to classify waste materials and detect waste objects in images.

## Image Classification

- Applied transfer learning using ResNet50 and MobileNetV2.
- Classified waste into four categories: cardboard, glass,
  metal, and plastic.
- Evaluated model performance using classification metrics
  and confusion matrices.
- Applied Grad-CAM for model interpretation.

## Object Detection

- Trained YOLO11n to detect five categories of waste objects.
- Evaluated different confidence thresholds.
- Analyzed class-level performance, false positives,
  and false negatives.

## Dataset

- Classification: 1,200 images across four waste categories.
- Object Detection: TACO-based dataset with five waste categories.

## Technologies

- Python
- TensorFlow / Keras
- Ultralytics YOLO
- OpenCV
- NumPy
- Matplotlib
- Scikit-learn

## Project Report

Detailed experimental results, model comparisons,
and error analysis are available in the
[Project Report](report.pdf).

## Project Structure

- `trash_classification.ipynb` — Image classification.
- `trash_detection.ipynb` — Object detection.
- `report.pdf` — Model evaluation and analysis.
