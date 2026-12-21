# Industrial Steel Surface Defect Classification

## 1. Project Overview

This project focuses on developing a deep learning-based computer vision system to automatically classify surface defects in hot-rolled steel strips.

The system takes a grayscale steel surface image as input and predicts its defect category among six predefined classes.

**Objective:** Build an accurate and reliable multi-class image classification model for automated industrial surface quality inspection.

## 2. Dataset Description

The dataset consists of 1,800 grayscale images distributed equally across six surface defect categories.

| Class ID | Defect Category | Abbreviation | Images |
|---|---|---|---:|
| 0 | Crazing | Cr | 300 |
| 1 | Inclusion | In | 300 |
| 2 | Patches | Pa | 300 |
| 3 | Pitted Surface | PS | 300 |
| 4 | Rolled-in Scale | RS | 300 |
| 5 | Scratches | Sc | 300 |
| | **Total** | | **1,800** |

### Dataset Structure

```text
dataset/
├── train/
│   ├── Cr/
│   ├── In/
│   ├── Pa/
│   ├── PS/
│   ├── RS/
│   └── Sc/
│
├── val/
│   ├── Cr/
│   ├── In/
│   ├── Pa/
│   ├── PS/
│   ├── RS/
│   └── Sc/
│
└── test/
    ├── Cr/
    ├── In/
    ├── Pa/
    ├── PS/
    ├── RS/
    └── Sc/
```

*Note: The training and validation splits are provided. The test set must be created independently if one is not supplied.*

## 3. Technology Stack

- **Programming Language:** Python
- **Deep Learning Framework:** PyTorch
- **Computer Vision:** OpenCV
- **Model Architecture:** ResNet / EfficientNet
- **Data Processing:** NumPy, PIL
- **Visualization:** Matplotlib, Seaborn
- **Evaluation:** Scikit-learn
- **Explainability:** Grad-CAM

## 4. Methodology

### 4.1 Data Preprocessing

- Load grayscale steel surface images.
- Resize images to a consistent input resolution.
- Convert images into tensors.
- Normalize pixel values.
- Apply data augmentation to improve generalization.

### 4.2 Data Augmentation

The following augmentations may be applied to the training images:

- Random horizontal flipping.
- Random vertical flipping.
- Small-angle rotation.
- Random contrast adjustment.
- Random brightness adjustment.

These transformations help the model learn variations in defect orientation and image appearance.

Validation and test images will only undergo resizing and normalization, without random augmentation.

### 4.3 Model Architecture

A CNN-based transfer learning approach will be used.

Candidate architectures:
- ResNet18
- ResNet50
- EfficientNet-B0

The pretrained model will be adapted for grayscale image inputs and a six-class classification task.

The final classification layer will contain six output neurons, corresponding to the six defect categories.

### 4.4 Model Training

The model will be trained using:

- Loss Function: Cross-Entropy Loss.
- Optimizer: Adam or AdamW.
- Learning Rate: To be selected through experimentation.
- Batch Size: To be selected based on available hardware.
- Epochs: Based on validation performance.
- Model Selection: Best validation performance.

Early stopping and learning-rate scheduling may be used to reduce overfitting.

## 5. Model Evaluation

The trained model will be evaluated on an independent test dataset.

The following metrics will be reported:

| Metric | Description |
|---|---|
| Accuracy | Overall classification accuracy |
| Precision | Correct positive predictions per class |
| Recall | Correctly identified samples per class |
| F1-score | Harmonic mean of precision and recall |
| Confusion Matrix | Classification errors between defect categories |

### Evaluation Results

*To be updated after model training and testing.*

| Metric | Result |
|---|---|
| Test Accuracy | Pending |
| Macro Precision | Pending |
| Macro Recall | Pending |
| Macro F1-score | Pending |

### Confusion Matrix

The confusion matrix will be generated to analyze misclassifications and identify defect categories that the model finds difficult to distinguish.

## 6. Grad-CAM Visualization (Bonus)

Grad-CAM (Gradient-weighted Class Activation Mapping) will be implemented to visualize the image regions contributing to the model's prediction.

The visualization will include:

- Original steel surface image.
- Generated activation heatmap.
- Heatmap overlay on the original image.
- Predicted defect category.

This provides additional insight into the model's decision-making process.

**Note:** Grad-CAM highlights influential image regions; it does not provide ground-truth defect segmentation.

## 7. Project Structure

```text
steel-defect-classification/
│
├── dataset/
│   ├── train/
│   ├── val/
│   └── test/
│
├── src/
│   ├── dataset.py
│   ├── preprocessing.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   └── gradcam.py
│
├── outputs/
│   ├── checkpoints/
│   ├── confusion_matrix.png
│   └── gradcam/
│
├── requirements.txt
├── README.md
└── .gitignore
```

## 8. Installation

Clone the repository:

```bash
git clone <repository-url>
cd steel-defect-classification
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 9. Execution

### Train the model

```bash
python src/train.py
```

### Evaluate the model

```bash
python src/evaluate.py
```

### Generate Grad-CAM visualizations

```bash
python src/gradcam.py
```

*The commands and arguments should be updated to match the final implementation.*

## 10. Challenges and Future Improvements

Potential challenges:

- Limited dataset size.
- Similar visual patterns between certain defect categories.
- Overfitting due to limited training samples.
- Variations in illumination and surface texture.
- Generalization to real-world manufacturing conditions.

Future improvements:

- Experiment with additional CNN architectures.
- Apply hyperparameter optimization.
- Explore Vision Transformers.
- Improve model generalization using additional industrial images.
- Optimize inference speed for real-time deployment.
- Extend the system towards defect localization and segmentation.

## 11. Expected Outcome

The final system will accept a grayscale steel surface image and return:

1. Predicted defect category.
2. Classification confidence.
3. Evaluation metrics across all six classes.
4. Confusion matrix.
5. Grad-CAM visualization (optional).

The project demonstrates the application of deep learning and computer vision techniques to automated industrial surface defect inspection.

---

**Project:** Industrial Steel Surface Defect Classification  
**Task:** Six-Class Image Classification  
**Framework:** PyTorch  
**Application:** Automated Industrial Quality Inspection
