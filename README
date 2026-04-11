# Semantic Segmentation on Pascal VOC 2007

This project explores semantic segmentation under low-data conditions using the Pascal VOC 2007 dataset. We implement and compare three representative approaches:

- **U-Net (baseline)** trained from scratch  
- **DeepLabV3 (ResNet-50 backbone)** with ImageNet pretraining  
- **SAM (Segment Anything Model)** for prompt-based zero-shot segmentation  

We further conduct ablation studies on loss functions and data augmentation to better understand model behavior.

---

## 📌 Key Results

| Model       | Pixel Accuracy | mIoU  | Dice  | HD95 |
|------------|---------------|-------|-------|------|
| U-Net      | 0.741         | 0.040 | 0.050 | 90.724 |
| DeepLabV3  | 0.906         | 0.574 | 0.709 | 39.315 |
| SAM        | 0.941         | 0.764 | 0.850 | 15.098 |

**Highlights:**
- U-Net collapses to background predictions due to limited data and lack of pretraining  
- DeepLabV3 significantly improves performance via pretrained feature representations  
- SAM achieves the best results without task-specific training, demonstrating strong zero-shot generalization  

---

## 🧠 Methods

### Dataset
- Pascal VOC 2007 segmentation subset  
- ~209 training images, ~213 validation images  
- 20 object classes + background  
- Images resized to **256×256**  
- ImageNet normalization applied  
- Label `255` treated as ignore index  

---

### Models

#### U-Net (Baseline)
- Encoder–decoder architecture with skip connections  
- Trained from scratch using cross-entropy loss  

#### DeepLabV3
- ResNet-50 backbone (ImageNet pretrained)  
- Atrous convolution for multi-scale context  
- Significantly improved convergence and segmentation quality  

#### SAM (Segment Anything Model)
- Prompt-based segmentation using bounding boxes  
- No task-specific training required  
- Strong generalization across object categories  

---

## 📊 Evaluation Metrics

We evaluate all models using:

- **Pixel Accuracy**
- **Mean Intersection-over-Union (mIoU)**
- **Dice Coefficient**
- **HD95 (95th percentile Hausdorff Distance)**
- **Per-class IoU and Accuracy**
- **Confusion Matrix (U-Net)**

---

## 🔍 Ablation Studies

### 1. Loss Function (U-Net)
- Cross-Entropy vs. Cross-Entropy + Dice  
- Result: No improvement due to insufficient feature representation  

### 2. Data Augmentation (DeepLabV3)
- With vs. without augmentation  
- Result: Slight improvement in mIoU and HD95, especially for variable classes  

---

## 📷 Qualitative Results

We provide:
- Mosaic visualizations of predictions  
- Best and worst case comparisons  
- Person-class segmentation analysis  

Results show:
- U-Net fails to capture foreground objects  
- DeepLabV3 handles large objects well but struggles with small details  
- SAM produces the most accurate and robust segmentations  

---

## 📁 Repository Structure
semantic-segmentation-voc2007/
├── notebooks/ # Training and evaluation notebooks
├── results/
│ ├── figures/ # Visualizations used in report
│ └── tables/ # Metrics and evaluation results
├── report/
│ └── 261_project_report_XiaomanX.pdf
├── requirements.txt
└── README.md

---
## 📦 Dataset Setup

The Pascal VOC 2007 dataset is downloaded using the Kaggle API within the notebook.

⚠️ Before running the notebook, you must manually configure your Kaggle API credentials:

```python
import os

PROJECT_DIR = "/content/drive/MyDrive/semantic_segmentation_project"
os.makedirs(PROJECT_DIR, exist_ok=True)

os.environ["KAGGLE_USERNAME"] = "YOUR_KAGGLE_USERNAME"
os.environ["KAGGLE_API_TOKEN"] = "YOUR_KAGGLE_API_TOKEN"

Replace YOUR_KAGGLE_USERNAME and YOUR_KAGGLE_API_TOKEN with your own Kaggle credentials.

The dataset will then be automatically downloaded and extracted during execution.

---
## 📄 Report
The full project report is available in this repository:
report/261_project_report_XiaomanX.pdf

---
## 🔗 GitHub Repository
https://github.com/xiaoman21/semantic-segmentation-voc2007

```bash
pip install -r requirements.txt
