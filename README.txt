# Facial Expression Recognition Evaluation Benchmark (`test_data`)

This directory contains a balanced external evaluation dataset of **70 labeled facial expression images** ($10$ images per class across $7$ categories: `Angry`, `Disgust`, `Fear`, `Happy`, `Neutral`, `Sad`, and `Surprise`).

## Purpose
This benchmark was curated exclusively for **zero-shot inference and comparative model evaluation** (selecting between pre-trained ResMaskingNet, ResNet-18, and DeepFace) without any local training or fine-tuning.

## Data Sources & Composition
Due to strict ethical approvals, privacy regulations, and the scarcity of publicly accessible labeled facial datasets for children with ASD, this external validation set combines:
1. **FER-2013 Standard Samples:** Standardized grayscale samples (`angry_01.png`, `angry_02.png`, `neutral_02.png`).
2. **Open Child Facial Expression Samples (Kaggle):** Curated child facial expression images (`Angry_Kid_1.png` to `Angry_Kid_10.png`).
3. **Curated Web Facial Images:** Manually verified expression images collected from public web sources across the remaining categories (`Disgust`, `Fear`, `Happy`, `Neutral`, `Sad`, `Surprise`).

## Disclaimer
Because external web images were included for practical validation, we explicitly acknowledge that we cannot guarantee the complete absence of watermarks or potential data overlap with the upstream pre-training corpora of the evaluated models..
