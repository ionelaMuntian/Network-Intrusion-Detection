# 🚨 Malicious Network Traffic Detection
*A Machine Learning System for Network Intrusion Detection (NIDS)*

## 📌 Overview
This project implements a complete **Machine Learning–based Network Intrusion Detection System (NIDS)** capable of identifying malicious network traffic using both:

- **Supervised learning models** (Random Forest, XGBoost, LightGBM, Deep Neural Network)
- **Unsupervised anomaly detection** (Isolation Forest, Autoencoder)

The system is built to detect both **known attack patterns** and **zero-day anomalies**, making it suitable for modern cybersecurity defense workflows.

The project is implemented in a Jupyter Notebook:  
`Network_Intrusion_Detection.ipynb`

---

## 🧠 Features
- End-to-end machine learning pipeline  
- Binary & multiclass attack classification  
- Exploratory Data Analysis (EDA)  
- Class imbalance handling (SMOTE / class weights)  
- Feature preprocessing via ColumnTransformer  
- Model comparison & full metrics reports  
- Anomaly detection using Isolation Forest & Autoencoder  
- Hybrid fusion strategies for improved detection  
- Visualizations and evaluation plots  

---

## 🏗️ Methodology Pipeline

1. **Data Loading**
2. **Cleaning & Preprocessing**
3. **Feature Engineering**
4. **Binary + Multiclass Labeling**
5. **Train/Validation/Test Splits**
6. **Supervised ML Models**
7. **Unsupervised Anomaly Detection**
8. **Fusion of Predictions**
9. **Evaluation & Visualization**

---

## 📊 Dataset
The dataset used in this project is based on the **CIC-IDS2017** dataset, which contains realistic network traffic records and multiple attack types.

It includes:
- Flow-level features  
- Continuous + categorical variables  
- Multiple attack categories  
- Class imbalance between benign and malicious flows  

---

## 🧹 Preprocessing Steps
- Remove duplicate entries  
- Clean invalid or infinite values  
- Normalize numerical features  
- Encode categorical features  
- Handle imbalanced data  
- Apply transformation pipelines  

---

## 🤖 Machine Learning Models

### **Supervised Models**
- Random Forest  
- XGBoost  
- LightGBM  
- Deep Neural Network (Keras)  

### **Unsupervised Anomaly Detection**
- Isolation Forest  
- Autoencoder (Deep Learning)

---

## 🔗 Fusion Approaches
To increase detection accuracy, predictions from supervised and unsupervised models are fused using:

- **OR Fusion:** Detect if ANY model flags malicious  
- **AND Fusion:** Higher precision, lower recall  
- **Meta-classifier Fusion:** Secondary classifier trained on model outputs  

---

## 📑 Results & Evaluation
The notebook computes:

- Accuracy, Precision, Recall, F1-score  
- Confusion matrices  
- ROC-AUC curves  
- Comparison between all models  
- Separate performance on benign vs malicious classes  

---

## 📦 Installation

Install required packages:

```bash
pip install -r requirements.txt
