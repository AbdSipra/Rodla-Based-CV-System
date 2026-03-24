# Rodla-Based CV System

This repository contains a computer vision research workflow focused on robust object detection and perturbation benchmarking.

The notebook trains a Detectron2-based Faster R-CNN model, evaluates performance on clean data, and then measures robustness under a wide range of visual distortions and perturbations.

## Main Areas Covered

- Environment and dependency setup
- Dataset fixing and preparation
- Detectron2 Faster R-CNN training
- COCO-style dataset registration
- Robustness benchmarking under perturbations
- Visualization of predictions and results
- Front-end / demo section inside the notebook

## Perturbations Explored

- Rotation
- Warping
- Keystoning
- Illumination changes
- Defocus blur
- Motion blur
- Vibration blur
- Speckle noise
- Salt-and-pepper noise
- JPEG compression
- Downsampling
- Texture-related distortions

## Files

- `rodla_based_cv_system.ipynb` - main notebook
- `rodla_cv_report.pdf` - report/documentation

## Tech Stack

- Python
- Detectron2
- PyTorch
- OpenCV
- imgaug
- Gradio

## How to Run

1. Prepare the dataset expected by the notebook
2. Install Detectron2 and the listed dependencies
3. Update any dataset paths if needed
4. Run the notebook sections in order

## Notes

This project is best positioned as a robustness-focused CV research notebook. The main value is in the experimentation pipeline and perturbation analysis rather than in shipping a packaged app.
