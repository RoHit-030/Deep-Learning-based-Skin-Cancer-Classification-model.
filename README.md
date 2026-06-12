🩺 Deep Learning Based Skin Cancer Image Classification
📌 Overview
This project presents an AI-powered skin cancer classification system that leverages deep learning and transfer learning techniques to classify dermoscopic skin lesion images as Benign or Malignant. Using the HAM10000 dataset, the system aims to support early skin cancer detection by providing accurate, reliable, and interpretable predictions.
🚀 Features
Binary classification of skin lesions (Benign vs Malignant)
Transfer Learning using state-of-the-art CNN architectures
Image preprocessing and data augmentation
Class imbalance handling with weighted loss functions
Explainable AI (XAI) using Grad-CAM, LIME, and SHAP
Performance evaluation using multiple metrics
Lightweight and scalable deployment architecture
🛠️ Technologies Used
Python
PyTorch
NumPy
Pandas
OpenCV
Matplotlib
Seaborn
Scikit-learn
Grad-CAM
LIME
SHAP
📂 Dataset
The project uses the HAM10000 (Human Against Machine with 10,000 Training Images) dataset containing dermoscopic images of various skin lesions.
Dataset Features:
10,015 dermoscopic images
Binary classification labels
Clinical metadata including age, gender, and lesion location
🔄 Workflow
Dataset Collection (HAM10000)
Data Preprocessing
Image Resizing
Normalization
Label Encoding
Data Augmentation
Rotation
Horizontal & Vertical Flips
Dataset Splitting
Training Set
Validation Set
Testing Set
Model Training
Model Evaluation
Explainability Analysis
Prediction & Deployment
🤖 Models Implemented
Deep Learning Models
EfficientNet-B0
ResNet50
DenseNet121
MobileNetV2
Hybrid Models
CNN Feature Fusion + Transformer
CNN Feature Fusion + Random Forest
CNN Feature Fusion + SVM
CNN Feature Fusion + Logistic Regression
CNN Feature Fusion + KNN
📊 Evaluation Metrics
The models were evaluated using:
Accuracy
Precision
Recall (Sensitivity)
F1-Score
ROC-AUC
PR-AUC
Specificity
Balanced Accuracy
Matthews Correlation Coefficient (MCC)
🔍 Explainable AI (XAI)
To improve model transparency and trustworthiness, the following explainability techniques were integrated:
Grad-CAM – Visualizes important image regions influencing predictions.
LIME – Explains individual predictions locally.
SHAP – Quantifies feature contributions to model outputs.
💡 Key Contributions
Built an automated skin cancer classification pipeline.
Compared multiple transfer learning architectures under identical conditions.
Addressed class imbalance using weighted loss functions.
Enhanced model interpretability through Explainable AI techniques.
Developed a scalable framework suitable for real-world healthcare applications.
📈 Future Enhancements
Multi-class skin lesion classification.
Vision Transformer (ViT) integration.
Mobile application deployment.
Clinical validation with larger datasets.
Real-time lesion analysis using cloud deployment.
👥 Team Members
Abhilipsa Mohanty – Data Preprocessing & Augmentation
Rohit Raj – Deep Learning Model Training & Evaluation
Aditya Ranjan Raul – Explainable AI Implementation
Satyam Raj – Classical Machine Learning Models
📜 License
This project is developed for academic and research purposes. Please cite the repository if you use this work in your research.
