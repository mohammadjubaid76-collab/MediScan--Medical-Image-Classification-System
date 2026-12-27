# 🩺 MediScan — Medical Image Classification System

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.11%2B-blue?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.11%2B-blue?style=for-the-badge\&logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c?style=for-the-badge&logo=pytorch&logoColor=white](https://img.shields.io/badge/PyTorch-2.0%2B-ee4c2c?style=for-the-badge\&logo=pytorch\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white](https://img.shields.io/badge/Streamlit-App-FF4B4B?style=for-the-badge\&logo=streamlit\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/MLflow-Tracking-blue?style=for-the-badge&logo=mlflow&logoColor=white](https://img.shields.io/badge/MLflow-Tracking-blue?style=for-the-badge\&logo=mlflow\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/License-MIT-green?style=for-the-badge](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)" /> \</p>

MediScan is an end-to-end Machine Learning and Deep Learning system for medical image classification (Chest X-Ray / Skin Lesions). It features transfer learning using **ResNet50** and **EfficientNet-B0**, comprehensive model evaluation, **Grad-CAM explainability heatmaps**, **MLflow experiment tracking**, and an interactive Streamlit web application.

Designed as a **15-Day Machine Learning Internship Project**.

---

## 🌟 Key Features

1. **Dual Deep Learning Architectures:** Pre-trained ResNet50 and EfficientNet-B0 with custom classification heads.
2. **Grad-CAM Visual Explainability:** Heatmap overlays highlighting image regions influencing model predictions.
3. **Interactive Streamlit Web Application:**
   - **Dashboard:** Overview statistics, model accuracy, and workflow pipeline.
   - **Classification:** Single image upload (PNG, JPG, DICOM) with prediction and Grad-CAM visualization.
   - **Batch Prediction:** Upload multiple images and download prediction results as CSV.
   - **Model Performance:** Confusion matrix, ROC-AUC curves, precision, recall, and F1-score.
   - **Model Comparison:** ResNet50 vs EfficientNet-B0 comparison.
   - **Explainable AI:** Dedicated Grad-CAM visualization gallery.
   - **Experiment History:** MLflow hyperparameter and experiment tracking.
   - **Failure Analysis:** Analysis of misclassified cases.
   - **Model Card & Ethics:** Technical documentation and clinical disclaimer.
4. **Complete ML Pipeline:** Data loading, preprocessing, augmentation, PyTorch Dataset/DataLoader, learning-rate scheduling, early stopping, and model checkpoints.

---

## 🛠️ Tech Stack

| Category             | Technologies              |
| -------------------- | ------------------------- |
| Programming Language | Python 3.11+              |
| Deep Learning        | PyTorch                   |
| Pre-trained Models   | ResNet50, EfficientNet-B0 |
| Web Framework        | Streamlit                 |
| Explainable AI       | Grad-CAM                  |
| Experiment Tracking  | MLflow                    |
| Image Processing     | PIL, OpenCV, DICOM tools  |
| Data Handling        | NumPy, Pandas             |
| Evaluation           | Scikit-learn, Matplotlib  |
| Version Control      | Git, GitHub               |

---

## 📁 Folder Structure

```text
mediscan/
├── app/
│   ├── app.py
│   ├── pages/
│   └── components/
├── src/
│   ├── dataset.py
│   ├── preprocessing.py
│   ├── augmentation.py
│   ├── model.py
│   ├── train.py
│   ├── evaluate.py
│   ├── predict.py
│   ├── gradcam.py
│   └── utils.py
├── models/
│   ├── best_resnet50.pt
│   └── best_efficientnet.pt
├── outputs/
├── requirements.txt
├── README.md
├── model_card.md
└── LICENSE
```

---

## 🚀 Quick Start Guide

### 1. Clone the Repository

```bash
git clone https://github.com/soham10667/MediScan-Medical-Image-Classification-System.git
cd MediScan-Medical-Image-Classification-System
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate Demo Data & Model Weights

```bash
python src/utils.py
```

### 4. Run the Web Application

```bash
streamlit run app/app.py
```

Open the local URL displayed in your terminal to access MediScan.

---

## 🏋️ Model Training

Train the ResNet50 or EfficientNet-B0 models using your medical image dataset:

```bash
python src/train.py
```

The training pipeline supports:

- Model training and validation
- Hyperparameter configuration
- Epoch-wise loss and accuracy tracking
- Learning-rate scheduling
- Early stopping
- Model checkpoint saving
- MLflow experiment logging

Training experiments and model artifacts are logged in the `mlruns/` directory.

---

## 📊 Model Evaluation

MediScan supports multiple evaluation metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Curve

These metrics help compare model performance and understand classification results.

---

## 🔍 Explainable AI — Grad-CAM

Grad-CAM provides visual explanations by generating heatmaps that highlight image regions influencing the model's predictions.

This helps users better understand the model's decision-making process.

---

## ⚠️ Clinical Disclaimer

MediScan is an educational and research prototype. It is **NOT a medical device** and must not be used for clinical diagnosis, treatment decisions, or medical decision-making.

Predictions are experimental and should not replace professional medical evaluation.

---

## 📜 License

This project is licensed under the **MIT License**.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the conditions of the MIT License.

See the [LICENSE](LICENSE) file for complete license terms.

---

## 👨‍💻 Author

**MediScan — Medical Image Classification System**

Built as a Machine Learning Internship Project.

