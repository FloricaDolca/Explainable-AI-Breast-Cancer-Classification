# Explainable AI for Breast Cancer Histopathology Classification

## Overview

This project presents an explainable deep learning framework for binary classification of breast cancer histopathological images. The model is trained using transfer learning with DenseNet121 and evaluated on the BreaKHis dataset.  

Beyond predictive performance, the project focuses on interpretability by applying Grad-CAM and Occlusion Sensitivity to visualize image regions that influence model decisions.

The objective is to demonstrate how explainable AI (XAI) methods can enhance transparency in computational pathology and bioinformatics applications.

---

## Dataset

The model was trained and evaluated on the **BreaKHis (Breast Cancer Histopathological Image Dataset)**.

- Total images: **7,909 RGB images**
- Number of patients: **82**
- Task: **Binary classification**
  - 0 → Benign
  - 1 → Malignant
- Magnification levels:
  - 40×
  - 100×
  - 200×
  - 400×

The dataset includes 4 benign and 4 malignant tumor subtypes, which were grouped into binary classes for this study.

A **patient-wise stratified split** was used to prevent data leakage and ensure realistic generalization.

---


---

## Methodology

### 1. Preprocessing

- Image resizing to 224 × 224
- DenseNet121-specific normalization
- Data augmentation:
  - Random horizontal and vertical flips
  - Random brightness adjustment
  - Random contrast adjustment

---

### 2. Model Architecture

Transfer learning was applied using **DenseNet121 pretrained on ImageNet**.

Architecture:

- DenseNet121 backbone (initially frozen)
- Global Average Pooling
- Dense layer (256 units, ReLU)
- Dropout (0.4)
- Output layer (1 unit, Sigmoid)

---

### 3. Training Strategy

Training was performed in two stages:

#### Stage 1 – Feature Extraction
- Backbone frozen
- Optimizer: Adam
- Learning rate: 1e-4
- Loss: Binary Cross-Entropy
- Metrics: Accuracy, ROC-AUC

#### Stage 2 – Fine-Tuning
- Last 40 convolutional layers unfrozen
- Learning rate reduced to 2e-6
- Same optimizer and loss function

Regularization techniques:
- Early Stopping (patience = 5)
- ReduceLROnPlateau (factor = 0.5)
- Model Checkpointing (best validation AUC)

---

## Results

### Test Set Performance

- **Accuracy:** 85.09%
- **ROC-AUC:** 0.938
- **Precision (Malignant):** 0.952
- **Recall (Malignant):** 0.835
- **F1-score (Malignant):** 0.890

---

### Confusion Matrix

The confusion matrix illustrates the distribution of true positives, true negatives, false positives, and false negatives.

![Confusion Matrix](Figures/confusion_matrix.png)

---

### ROC Curve

The ROC curve demonstrates strong separability between benign and malignant classes.

![ROC Curve](Figures/ROC_Curve.png)

---

## Explainability (XAI)

Two interpretability methods were applied:

### Grad-CAM

Highlights spatial regions in the image that most influenced the model’s prediction by using gradient-based localization.

### Occlusion Sensitivity

Measures prediction sensitivity by masking image patches and observing changes in confidence scores.

---

### Comparison of Explainability Methods

The figure below compares Grad-CAM and Occlusion Sensitivity visualizations across different prediction types (True Positive, True Negative, False Positive, False Negative).

![XAI Comparison TN](Figures/comparison_TN.png)
![XAI Comparison TP](Figures/comparison_TP.png)
![XAI Comparison FP_FN](Figures/comparison_FP_FN.png)

Grad-CAM provides smoother, feature-level localization, while Occlusion Sensitivity highlights discrete regions whose removal significantly reduces prediction confidence.

Both methods indicate that the model focuses on biologically meaningful tissue structures.

---

## Key Contributions

- Patient-wise data splitting to prevent data leakage
- Two-stage transfer learning strategy
- Comprehensive evaluation (Accuracy, ROC-AUC, PR-AUC, F1-score)
- Application and comparison of two XAI methods

---

## Technologies Used

- Python
- TensorFlow / Keras
- scikit-learn
- NumPy
- Pandas
- Matplotlib / Seaborn

---

## Conclusion

The proposed framework achieves strong classification performance while maintaining interpretability through explainable AI methods.  

The integration of Grad-CAM and Occlusion Sensitivity provides visual evidence that the model relies on meaningful histopathological patterns rather than irrelevant background features.

This work demonstrates the importance of combining performance and interpretability in medical AI systems.

---




