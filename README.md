# Facial Expression Recognition Evaluation Benchmark (`images/`)

This directory contains a balanced external evaluation dataset of **70 labeled facial expression images** (10 images per class across 7 categories: `angry`, `disgust`, `fear`, `happy`, `neutral`, `sad`, and `surprise`).

## Purpose
This benchmark was curated exclusively for **zero-shot inference and comparative model evaluation** (selecting between pre-trained ResMaskingNet, ResNet-18, and DeepFace) without any local training or fine-tuning.

## Data Sources & Composition
Due to strict ethical approvals, privacy regulations, and the scarcity of publicly accessible labeled facial datasets for children with ASD, this external validation set combines:
1. **FER-2013 Standard Samples:** Standardized grayscale samples (`angry_01.png`, `angry_02.png`, `neutral_02.png`).
2. **Curated Web Facial Images:** Manually verified expression images collected from public web sources across the remaining categories (`disgust`, `fear`, `happy`, `neutral`, `sad`, and `surprise`).

## Disclaimer
Because external web images were included for practical validation, we explicitly acknowledge that we cannot guarantee the complete absence of watermarks or potential data overlap with the upstream pre-training corpora of the evaluated models.
