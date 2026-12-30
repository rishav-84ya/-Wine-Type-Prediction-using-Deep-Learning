<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:000000,100:087F35&height=220&section=header&text=Wine%20Type%20Prediction&fontSize=38&fontColor=FFFFFF&animation=fadeIn" alt="Wine Type Prediction"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&pause=1000&color=39FF88&center=true&vCenter=true&width=650&lines=Neural%20networks;Classification;Evaluation" alt="Neural networks | Classification | Evaluation"/>

| **Neural networks** | **Classification** | **Evaluation** |
| :---: | :---: | :---: |
| ![Project](https://img.shields.io/badge/PROJECT-000000?style=for-the-badge&labelColor=087F35) | ![Code](https://img.shields.io/badge/SOURCE-000000?style=for-the-badge&logo=github) | ![Lab](https://img.shields.io/badge/RISHAV-LAB-087F35?style=for-the-badge) |

</div>

---

# 🍷 Wine Type Prediction using Deep Learning

A Deep Learning project that predicts whether a wine is **Red** or **White** based on its physicochemical properties using an Artificial Neural Network (ANN) built with TensorFlow/Keras.

---

## 📌 Project Overview

Wine classification is a binary classification problem where the objective is to predict the type of wine using its chemical characteristics.

This project demonstrates the complete Deep Learning workflow:

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Visualization
- Data Preprocessing
- Train-Test Split
- Artificial Neural Network (ANN)
- Model Training
- Prediction
- Model Evaluation

---

## 📂 Dataset

The dataset contains the physicochemical properties of red and white wines.

### Features

- Fixed Acidity
- Volatile Acidity
- Citric Acid
- Residual Sugar
- Chlorides
- Free Sulfur Dioxide
- Total Sulfur Dioxide
- Density
- pH
- Sulphates
- Alcohol
- Quality

### Target

| Value | Wine Type |
|--------|-----------|
| 0 | White Wine |
| 1 | Red Wine |

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

---

## 📊 Exploratory Data Analysis

The project includes:

- Dataset Information
- Missing Value Check
- Statistical Summary
- Histograms
- Wine Type Distribution
- Alcohol Content Comparison

---

## 🧠 Neural Network Architecture

```
Input Layer
      │
      ▼
Dense Layer (12 Neurons, ReLU)
      │
      ▼
Dense Layer (9 Neurons, ReLU)
      │
      ▼
Output Layer (1 Neuron, Sigmoid)
```

### Model Configuration

- Loss Function: Binary Crossentropy
- Optimizer: Adam
- Evaluation Metric: Accuracy

---

## 🚀 Model Training

The dataset is divided into:

- Training Data: 66%
- Testing Data: 34%

The model learns patterns from the training data and evaluates its performance on unseen testing data.

---

## 📈 Prediction

The model predicts the probability of a wine being Red or White.

```python
pred = model.predict(X_test)
pred = (pred > 0.5).astype(int)
```

Prediction Rule:

- Probability ≥ 0.5 → Red Wine
- Probability < 0.5 → White Wine

---

## 📁 Project Structure

```
Wine-Type-Prediction/
│
├── wine.ipynb
├── winequality-red.csv
├── winequality-white.csv

```

---

## ▶️ How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/Wine-Type-Prediction.git
```

2. Navigate to the project folder

```bash
cd Wine-Type-Prediction
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook

```bash
jupyter notebook
```

5. Run all notebook cells.

---

## 📊 Sample Output

```
Accuracy: 99%

Predicted White Wines: XXXX
Predicted Red Wines: XXXX
```

---

## 🎯 Learning Outcomes

- Data preprocessing
- Data visualization
- Artificial Neural Networks (ANN)
- Binary Classification
- TensorFlow/Keras
- Model Evaluation
- Deep Learning Fundamentals

---

## 👨‍💻 Author

**Rishav Chaurasiya**

B.Tech Computer Science Engineering

Interested in Data Science, Machine Learning, Artificial Intelligence, and Deep Learning.

---

## ⭐ Support

If you found this project helpful, consider giving it a ⭐ on GitHub.
