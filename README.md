# 🧠 Parkinson Disease Detection Using Voice Signals

## 📌 Project Overview

This project focuses on the **early detection of Parkinson’s Disease (PD)** using **voice signal analysis and Machine Learning**.

Parkinson’s Disease affects motor and speech functions, and early detection can significantly improve patient care. This system analyzes **voice-based acoustic features** to automatically predict whether a person is affected by Parkinson’s Disease.

The model uses **ensemble machine learning techniques** to classify voice recordings into:

* **Healthy**
* **Parkinson’s Disease**

---

## 🎯 Objectives

* Detect Parkinson’s Disease using speech signals
* Extract important acoustic voice features
* Train and compare multiple machine learning models
* Improve prediction accuracy using preprocessing techniques
* Build an automated disease prediction pipeline

---

## 🧠 Machine Learning Models Used

Multiple models were tested:

* Logistic Regression
* Support Vector Machine (SVM)
* K-Nearest Neighbors (KNN)
* **Random Forest (Final Selected Model)**

The **Random Forest model** was selected due to its strong performance and ability to handle high-dimensional voice data.

---

## 📊 Model Performance

| Metric    | Value      |
| --------- | ---------- |
| Accuracy  | **82.78%** |
| Precision | **83.21%** |
| Recall    | **96.46%** |
| F1 Score  | **89.34%** |
| AUC Score | **0.9357** |

---

## 📁 Dataset Information

* Dataset Source: **Kaggle Parkinson’s Disease Dataset**
* Total Samples: ~756 records
* Features: **754 voice-based attributes**

Key features include:

* Jitter
* Shimmer
* Harmonics-to-Noise Ratio (HNR)
* RPDE
* DFA
* MFCC Features

These features represent variations in voice patterns associated with Parkinson’s Disease.

---

## ⚙️ Technologies Used

### Programming Language

* Python

### Libraries

* NumPy
* Pandas
* Scikit-learn
* Librosa
* Parselmouth
* Matplotlib
* Joblib

### Tools

* Google Colab
* Kaggle Dataset
* FFmpeg

---

## 🔄 System Workflow

1. Load dataset
2. Clean missing values
3. Apply feature scaling
4. Perform feature selection
5. Balance dataset using **SMOTE**
6. Train Machine Learning models
7. Evaluate model performance
8. Save best-performing model
9. Perform prediction on voice samples

---

## 📂 Project Structure

```bash
parkinson-disease-detection/
│
├── Pd_classification.ipynb
├── pd_speech_features.csv
├── README.md
│
└── (additional nested folders if available)
```

---

## 🔍 Key Features

✔ Voice-based Parkinson detection
✔ Multiple ML model comparison
✔ Feature engineering and selection
✔ SMOTE-based data balancing
✔ Random Forest classification
✔ High recall for disease detection
✔ Real-time inference capability

---

## 📈 Why Random Forest?

Random Forest was selected because:

* Handles high-dimensional data
* Reduces overfitting
* Provides feature importance insights
* Improves classification accuracy

---

## 🧪 Preprocessing Techniques Used

* Missing Value Handling
* StandardScaler (Feature Scaling)
* SelectKBest (Feature Selection)
* SMOTE (Class Balancing)

These preprocessing steps improved model stability and accuracy.

---

## 📌 Applications

* Early Parkinson’s Disease Screening
* Healthcare AI Systems
* Voice-based Health Monitoring
* Medical Decision Support Systems

---

## 👨‍💻 Developers

* **Sai Snehith P V**
* **Sharanmithra S M**


---

## 🚀 Future Improvements

* Deploy model as web application
* Integrate real-time voice recording
* Add deep learning models
* Improve dataset size
* Develop mobile-based prediction app

---

## 📌 Conclusion

This project demonstrates how **Machine Learning and voice signal analysis** can be used for **non-invasive early detection of Parkinson’s Disease**. The Random Forest model achieved strong predictive performance, showing the potential of AI-driven healthcare diagnostics.
