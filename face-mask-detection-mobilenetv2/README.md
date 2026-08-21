# 😷 Face Mask Detection — MobileNetV2 (RGB)

Detects whether a person is wearing a face mask using transfer learning with **MobileNetV2**. Works on RGB images (224×224×3) with preprocessing scaled to `[-1, +1]` for compatibility with the pretrained model.

## Overview

- **Base model:** MobileNetV2 (pretrained on ImageNet)
- **Input shape:** (224, 224, 3)
- **Preprocessing:** `mobilenet_v2.preprocess_input()`
- **Head:** GlobalAveragePooling2D → Dense(128, ReLU) → Dropout(0.5) → Dense(1, Sigmoid)
- **Loss / Optimizer:** Binary Crossentropy / Adam
- **Training:** two-phase — frozen-backbone head training, then fine-tuning the last layers; EarlyStopping, ModelCheckpoint, ReduceLROnPlateau callbacks

## Dataset

See `datasetlink.txt` in this folder for the source dataset link.

## What's inside

- `FaceMaskDetection.ipynb` — full training + evaluation notebook
- `CNN.keras` — saved trained model
- Sample images (`Capture.PNG`, `masked.jpg`, `masked2.jpg`, etc.) used for inference demos

## Inference

1. Load an RGB image → resize to 224×224
2. `mobilenet_v2.preprocess_input(img)` → expand dims to `(1, 224, 224, 3)`
3. Predict: `> 0.5 → Mask 😷`, `< 0.5 → No Mask 🚫`

## Author

**Abdul Basit** · engr.abbasit62@gmail.com
