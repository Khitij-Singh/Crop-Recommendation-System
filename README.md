# 🌱 Crop Recommendation System Using Random Forest

## 📌 Project Overview
The Crop Recommendation System is a Machine Learning project that recommends the most suitable crop to grow based on soil nutrients and environmental conditions.

The system uses the **Random Forest Classification Algorithm** to predict the appropriate crop.

## 🎯 Objectives
- Analyze soil and environmental data.
- Understand the relationship between soil nutrients and crop selection.
- Build a machine learning model using Random Forest.
- Predict suitable crops based on input parameters.

## 📊 Dataset
The project uses the Crop Recommendation Dataset.

It contains the following features:

- Nitrogen (N)
- Phosphorus (P)
- Potassium (K)
- Temperature
- Humidity
- pH
- Rainfall

**Target variable:** Crop label

## 🛠️ Technologies Used
- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## 🤖 Machine Learning Algorithm
**Random Forest Classifier**

The dataset is divided into training and testing sets using an 80:20 split.

## 📈 Model Performance
- Algorithm: Random Forest Classifier
- Number of estimators: 100
- Accuracy: **99.55%**

*Accuracy is based on the test dataset.*

## 📁 Project Files
- `Crop_Recommendation.ipynb` – Jupyter Notebook containing the complete project.
- `Crop_recommendation.csv` – Dataset.
- `crop_recommendation_model.pkl` – Trained machine learning model.
- `crop_features.pkl` – Saved feature names.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter
   ```

3. Open Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

4. Open `Crop_Recommendation.ipynb`.
5. Run all cells.

## 🔮 Sample Prediction
The trained model can recommend a suitable crop based on nitrogen, phosphorus, potassium, temperature, humidity, pH, and rainfall values.

## 👩‍💻 Project Type
Machine Learning | Classification | Agriculture

---

**Note:** This project is developed for educational purposes. Predictions should not be treated as a substitute for professional agricultural advice.
