# 🔥 Fire & Smoke Detection — YOLO

Object detection model for identifying fire and smoke in images, with a VGG-based classifier trained alongside it for comparison.

## Dataset

[Fire/Smoke Detection YOLOv9 (Kaggle)](https://www.kaggle.com/datasets/roscoekerby/firesmoke-detection-yolo-v9)

## What's inside

- `fire_smoke_detect_yolo.ipynb` — YOLO training/inference notebook
- `VGG_.ipynb` — VGG-based classification approach on the same data
- `yolo11_smoke_fire_trained.pt` — trained YOLO weights
- `test_images/` — sample fire/smoke test images

## Notes

Labels in this dataset are already YOLO-normalized (0–1), so resizing images during augmentation does not require re-scaling the label files — normalized coordinates stay valid at any target resolution.

## Author

**Abdul Basit** · engr.abbasit62@gmail.com
