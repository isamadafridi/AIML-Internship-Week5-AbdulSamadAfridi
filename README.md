# Titanic Survival Prediction Project

## 🚢 Project Overview
This project aims to predict passenger survival on the RMS Titanic using historical data. The project involves rigorous exploratory data analysis, feature engineering, and the training of multiple machine learning classifiers to determine which passengers were most likely to survive the disaster.

## 📊 Dataset
- **Source:** Titanic: Machine Learning from Disaster (Kaggle)
- **Rows:** 891
- **Features:** 27 (including engineered features like `family_size`, `is_alone`, and `fare_per_person`)

## 🤖 Models Trained
I evaluated four distinct classification models to establish a baseline and optimize performance:
1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Tree Classifier**
4. **Random Forest Classifier**

## 🏆 Best Performing Model
After exhaustive hyperparameter tuning and cross-validation, the **Logistic Regression** pipeline was selected as the best model.

* **Test F1-Score:** 0.7879
* **Test ROC-AUC:** 0.8578

## 🛠️ Tools Used
- **Python:** Core programming language.
- **NumPy & Pandas:** For data manipulation and numerical computing.
- **Scikit-Learn:** For model training, hyperparameter tuning (`GridSearchCV`), and pipeline creation.
- **Matplotlib & Seaborn:** For exploratory data analysis and visualization.
- **Joblib:** For model persistence and deployment.

## 📈 Performance Dashboard
The image below summarizes the performance metrics, learning curves, and feature importance of the final models:

![Master Dashboard](week5_dashboard.png)

## 🚀 How to Run
1. Clone the repository.
2. Install the required dependencies: `pip install -r requirements.txt`
3. Run the prediction app: `python app.py`

*This project was completed as part of my AI/ML Internship.*
