# ♻️ Waste / Garbage Detection — YOLOv8

Object detection model that classifies waste into 7 categories — **Paper, Plastic, Glass, Metal, Organic, Electronics, Miscellaneous** — trained with Ultralytics YOLOv8 (also tested with YOLOv12).

## Datasets used

This project merges **two** Kaggle datasets to fix a class-imbalance problem (the base dataset was short on `Electronics` samples):

1. Base dataset — [Better Garbage Data](https://www.kaggle.com/datasets/jatayu000/better-garbage-data) (7 classes, YOLO format)
2. Supplementary dataset — [E-Waste Dataset](https://www.kaggle.com/datasets/kaustubh2402/ewaste-dataset), remapped entirely to the `Electronics` class ID and merged into the base set

### 🚀 Skip the merge — start from the combined dataset

The merge step (downloading both sources, re-labeling the e-waste set to class ID 5, and combining images/labels) is already done and published here:

**[garbage-dataset-plusyaml on Kaggle](https://www.kaggle.com/datasets/engrbasit62/garbage-dataset-plusyaml)** — ready-to-train, `data.yaml` included.

If you want to build on this project, download that dataset directly and jump straight to training — no need to repeat the download/merge/relabel steps in the notebook.

## Model

- **Base:** YOLOv8n (Ultralytics), also compatible with [YOLOv12](https://github.com/sunsmarterjie/yolov12)
- **Classes:** Paper, Plastic, Glass, Metal, Organic, Electronics, Miscellaneous
- **Artifacts included:** trained weights (`best.pt` / `last.pt`), confusion matrix, PR/F1/P/R curves, training batch visualizations

## Notebook

`waste_detection_yolov8.ipynb` — dataset download & merge (Google Drive + KaggleHub), label remapping, dataset insight/EDA plots, YOLOv8 training and evaluation.

## Author

**Abdul Basit** · engr.abbasit62@gmail.com
