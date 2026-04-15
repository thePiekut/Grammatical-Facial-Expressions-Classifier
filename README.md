# Grammatical Facial Expressions Identification 🎭🤖

This project aims to automatically classify grammatical facial expressions used in sign languages. Using 3D facial landmark coordinates, we distinguish between different grammatical contexts such as questions (yes/no, wh-questions), negation, emphasis, and conditionals.

## 📋 Project Overview
In many sign languages, grammatical information is conveyed through facial expressions (non-manual signals). This project implements a machine learning pipeline to identify 9 distinct grammatical categories based on facial point data.

### Key Features:
* **Data Preprocessing:** Coordinate normalization (centering points on the nose tip).
* **Exploratory Data Analysis (EDA):** Class distribution visualization.
* **Machine Learning Models:** Comparative analysis of **SVM**, **Random Forest**, and **Multi-Layer Perceptron (MLP)**.
* **High Performance:** Achieving over **96% accuracy** with optimized models.

## 🛠 Tech Stack
* **Python** (Jupyter Notebook)
* **Pandas & NumPy** - Data manipulation
* **Scikit-learn** - Machine learning & preprocessing
* **Matplotlib** - Data visualization

## 📊 Dataset
The dataset consists of 3D coordinates (x, y, z) for 100 facial landmarks. 
* **Classes:** `affirmative`, `conditional`, `doubt_question`, `emphasis`, `negative`, `relative`, `topics`, `wh_question`, `yn_question`.
* **Preprocessing:** Features were centered by subtracting the coordinates of the nose tip (point 89) from all other landmarks to ensure translation invariance.

## 📈 Results
The models were evaluated using Accuracy and F1-Score. The Random Forest classifier proved to be the most robust.

| Model | Accuracy |
|-------|----------|
| **Random Forest** | **96.11%** |
| SVM (RBF Kernel) | 95.85% |
| MLP (Neural Network) | 94.25% |

