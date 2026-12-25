# SVRTK-QC
Model Training scripts for QC of raw-stack + reconstructed-volumes + 2D-slices for 0.55, 1.5 and 3T

## Reconstructed Volumes Quality Control

A multi-task 3D network for automated quality control of reconstructed foetal brain magnetic resonance imaging volumes. A shared Attention U-Net encoder feeds three tasks:

- **Quality score regression** (main task)
- **Gestational age regression**
- **Brain segmentation**

Volumes are cropped around the brain mask, padded to a cube, resized to 80 × 80 × 80 and intensity-scaled to 0–1. Training uses a weighted loss (quality 0.75, gestational age 0.125, segmentation 0.125), the AdamW optimiser, learning rate reduction on plateau and early stopping. The segmentation targets are automatically predicted masks.

**Inputs:** training and validation tables with `preprocessed_path`, `mask_pred_path`, `ga` and `qc` columns. Please ensure training data has been balanced if there are multiple QC categories. 

**Outputs:** the model weights with the lowest validation quality error, and TensorBoard logs. Model weights allow for segmentation of brain tissue and QC and GA scoring 
