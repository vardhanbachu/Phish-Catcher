# 🛡️ Phish Catcher

## Client-Side Phishing URL Detection Using Machine Learning

Phish Catcher is a Machine Learning-based cybersecurity application designed to detect phishing websites by analyzing URL characteristics and classifying them as either **Legitimate** or **Phishing**. The project provides a user-friendly GUI built with Python's Tkinter framework and compares the performance of multiple machine learning algorithms including **SVM**, **Random Forest**, and **XGBoost**.

---

## 📌 Project Overview

Phishing attacks are one of the most common cybersecurity threats, where attackers create fake websites to steal sensitive information such as usernames, passwords, banking credentials, and personal data.

Phish Catcher addresses this problem by extracting numerical features from URLs and applying Machine Learning models to accurately identify malicious websites before users interact with them.

---

## 🚀 Features

* Phishing URL Detection
* URL Feature Extraction
* Data Preprocessing & Normalization
* Support Vector Machine (SVM) Classification
* Random Forest Classification
* XGBoost Classification
* Performance Comparison Graphs
* Confusion Matrix Visualization
* Interactive Tkinter GUI
* Real-Time URL Prediction

---

## 🏗️ System Architecture

1. Upload Dataset
2. Extract URL Features
3. Preprocess Data
4. Train Machine Learning Models
5. Evaluate Performance
6. Predict New URLs
7. Display Results

---

## 📊 Machine Learning Algorithms

### Support Vector Machine (SVM)

Used as the baseline classification model.

### Random Forest

Ensemble learning algorithm that improves accuracy through multiple decision trees.

### XGBoost

Gradient boosting algorithm used for high-performance classification and comparison.

---

## 📂 Dataset

The dataset contains:

* Legitimate URLs
* Phishing URLs

Each URL is processed to extract features such as:

* URL Length
* Number of Dots
* Number of Hyphens
* Number of Slashes
* Number of Special Characters
* Query Length
* Domain Length
* Path Length
* Fragment Length

---

## 🛠️ Technologies Used

* Python
* Tkinter
* Pandas
* NumPy
* Scikit-Learn
* XGBoost
* Matplotlib
* Seaborn

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/vardhanbachu/Phish-Catcher.git
cd Phish-Catcher
```

Install dependencies:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn xgboost
```

For macOS users:

```bash
brew install libomp
```

---

## ▶️ Running the Project

Navigate to the project directory:

```bash
cd phish_catcher
```

Run the application:

```bash
python Main.py
```

---

## 📈 Evaluation Metrics

The system evaluates model performance using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
---

## 🎯 Future Enhancements

* Chrome Extension Integration
* Real-Time Website Scanning
* Deep Learning-Based Detection
* URL Reputation Analysis
* Live Threat Intelligence Feeds
* Cloud-Based Model Deployment

---

## 👨‍💻 Author

Vardhan Bachu
