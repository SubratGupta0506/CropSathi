# Disease Severity Assessment

## 1. Module Overview

This module is part of the project "AI-Powered Crop Intelligence Engine for Disease Severity Assessment, Yield Forecasting and Crop Recommendation."

The objective is to identify tomato leaf diseases and estimate disease severity using deep learning and image segmentation techniques.

## 2. Dataset Information

- Crop: Tomato
- Total images: 18,160
- Number of classes: 10
- Image dimensions: 256 x 256
- Dataset split:
  - Training: 70% (12,712 images)
  - Validation: 15% (2,724 images)
  - Testing: 15% (2,724 images)

The dataset contains the following classes:

1. Bacterial Spot
2. Early Blight
3. Healthy
4. Late Blight
5. Leaf Mold
6. Septoria Leaf Spot
7. Spider Mites
8. Target Spot
9. Tomato Mosaic Virus
10. Tomato Yellow Leaf Curl Virus

Original image datasets are not included in this repository because of their storage requirements.

## 3. Technologies Used

- Python
- PyTorch
- Torchvision
- timm
- NumPy and Pandas
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## 4. Project Structure

```text
disease severity/
├── dataset/
│   └── splits/
│       ├── train.csv
│       ├── validation.csv
│       └── test.csv
├── models/
│   ├── convnext_tiny_best.pth
│   └── convnext_tiny_confusion_matrix.png
├── notebooks/
│   ├── 01_dataset_analysis.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_classification.ipynb
│   └── 04_segmentation.ipynb
├── .gitignore
└── README.md
```

## 5. Disease Classification

A pretrained ConvNeXt-Tiny model was used for tomato disease classification.

- Architecture: ConvNeXt-Tiny
- Pretrained weights: ImageNet-1K
- Number of output classes: 10
- Training approach: Classifier head fine-tuning
- Optimizer: AdamW
- Learning rate: 0.001
- Training epochs: 5

### Classification Results

| Metric | Result |
|---|---:|
| Test Accuracy | 93.87% |
| Macro Precision | 91.77% |
| Macro Recall | 91.86% |
| Macro F1-score | 91.79% |
| Weighted F1-score | 93.87% |

The best model checkpoint is saved at:

`models/convnext_tiny_best.pth`

The confusion matrix is saved at:

`models/convnext_tiny_confusion_matrix.png`

## 6. Disease Severity Assessment - Current Progress

The segmentation workflow is under development.

Completed:
- Segmented leaf images with black backgrounds are available.
- Binary leaf masks have been generated.
- Leaf masks separate the leaf region from the background.

Pending:
- Annotate actual diseased regions using CVAT.
- Train or evaluate a disease-region segmentation model.
- Calculate the diseased leaf area percentage.
- Validate severity predictions on test images.

The planned severity calculation is:

Disease Severity (%) = (Diseased Leaf Area / Total Leaf Area) x 100

Note: Binary leaf masks identify the leaf area only. They are not disease-lesion masks and cannot independently calculate disease severity.

## 7. Dataset Setup

The original image dataset is excluded from Git.

To reproduce the experiments, place the dataset in the expected directory structure:

- `dataset/classification/` - Original tomato leaf images organized by class.
- `dataset/segmented/` - Segmented leaf images.
- `dataset/leaf_masks/` - Binary leaf masks.

The split CSV files currently contain relative paths to the original classification images. Update or regenerate these paths if your local directory structure differs.

## 8. Future Work

1. Complete disease-region annotation.
2. Implement disease-lesion segmentation.
3. Calculate disease severity percentages.
4. Define severity levels based on validated thresholds.
5. Integrate disease classification and severity estimation into the overall Crop Intelligence Engine.
6. Evaluate the complete module on unseen images.
