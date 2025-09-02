

---

# 🐎 Horse Colic Dataset Analysis (Orange Tool)

## 📌 Overview

This project applies **data mining and machine learning techniques** to the **Horse Colic dataset**, which contains medical records of horses suffering from colic. Using the **Orange Data Mining Tool**, we preprocess the dataset, perform classification, and predict outcomes such as whether the horse **lived, died, or was euthanized**.

The aim is to support **veterinary decision-making** by identifying key medical indicators influencing outcomes.

---

## 🚀 Features

* 📊 **Data Preprocessing**: Handling missing values, normalization, feature selection
* 🔎 **Feature Engineering**: Ranking features with Information Gain, Chi-Square, ReliefF
* 🤖 **Classification Models**: Neural Networks, Gradient Boosting, Random Forest, SVM, KNN, Logistic Regression
* 📈 **Evaluation Metrics**: Accuracy, Precision, Recall, F1-score, Confusion Matrix, ROC
* 🎯 **Prediction Model**: Trained and tested on split dataset (70:30)
* 📊 **Visualization**: Bar plots, Confusion matrices, Workflow diagrams

---

## 🏗️ Tech Stack

* **Tool**: Orange Data Mining (v3.x)
* **ML Algorithms**: Neural Network, Gradient Boosting, Random Forest, SVM, KNN
* **Data Format**: CSV (Horse Colic dataset, 370 records, 28 attributes)
* **Visualization**: Orange widgets (Test & Score, Confusion Matrix, Bar Plot, ROC)

---

## 📂 Project Structure

```
Horse-Colic-Analysis/
│-- dataset/                  # horse_colic.csv (raw dataset)
│-- orange-workflows/         # Orange canvas workflows (.ows files)
│-- results/                  # Screenshots of confusion matrices, bar plots
│-- report/                   # Documentation of analysis
│-- README.md                 # Project documentation
```

---

## ⚙️ Methodology

1. **Data Collection** – Horse Colic dataset (370 samples, 28 attributes)
2. **Preprocessing** – Handle missing values, normalize features, impute target values
3. **Feature Engineering** – Use Orange’s Rank widget (Information Gain, Chi-Square, ReliefF)
4. **Classification** – Train multiple models (NN, Gradient Boosting, RF, SVM, KNN)
5. **Evaluation** – Compare models using Accuracy, F1, Precision, Recall, AUC
6. **Prediction** – Build best-performing model (Gradient Boosting / Random Forest)
7. **Visualization** – Use bar plots and confusion matrices to interpret results

---

## 📊 Results

* **Gradient Boosting** achieved the highest accuracy (\~99.4%)
* Neural Networks also performed well (\~97%+) before preprocessing
* Random Forest balanced accuracy with interpretability (\~97%)
* **Confusion Matrix** showed perfect classification for most outcomes, with minor misclassification in "Died" class
* Key predictors: **pulse, temperature, mucous membrane color, abdominal condition**

---

## 📈 Sample Visualizations

* **Bar Plot** – Frequency of outcomes (Lived, Died, Euthanized)
* **Confusion Matrix** – Model performance breakdown
* **Workflow** – Orange Canvas pipeline (File → Preprocess → Classifier → Test & Score → Evaluation)

---

## 🔮 Future Scope

* Implement **multi-target classification** (survival + surgery + recovery time)
* Explore **time-series modeling** for vital signs over time
* Deploy as a **Veterinary Decision Support System** with real-time predictions
* Integrate with **IoT-based health monitoring systems** for continuous tracking

---

## 🤝 Contributing

Contributions are welcome! Fork this repo, open an issue, or submit a pull request.

---

