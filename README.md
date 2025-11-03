# 🩺 Linear Regression – Medical Insurance Cost Prediction Model

## 📘 Overview
This project implements a **Linear Regression model** to predict an individual's **medical insurance cost** based on their personal and lifestyle attributes.  
The dataset contains demographic and health-related factors such as **age**, **BMI**, **smoking habits**, and **region**, which are used to estimate the total insurance charges.

---

## 🎯 Objective
To build and evaluate a **regression model** that accurately predicts **insurance charges** using multiple independent variables.

---

## 🧠 Problem Statement
Insurance companies often need to estimate how much they should charge customers based on their health profile and lifestyle.  
This project aims to help such companies predict the **expected insurance cost** for new customers using a **Linear Regression model** trained on historical data.

---

## 📊 Dataset Information
**Dataset Name:** `insurance.csv`  
**Source:** [Kaggle - Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance)

**Columns:**
| Feature | Description |
|----------|-------------|
| `age` | Age of the individual |
| `sex` | Gender (male/female) |
| `bmi` | Body Mass Index |
| `children` | Number of dependents covered by insurance |
| `smoker` | Smoking status (yes/no) |
| `region` | Residential region in the U.S. |
| `charges` | Medical insurance cost (target variable) |

---

## 🧩 Model Used
- **Algorithm:** Linear Regression  
- **Library:** `scikit-learn`  
- **Type:** Supervised Learning (Regression)

**Model Name:** `InsuranceCostLinearRegressionModel`  
**Prediction Target:** `charges`

---

## ⚙️ Project Workflow
1. **Data Loading** – Read and explore the dataset using `pandas`.
2. **Data Preprocessing** – Encode categorical variables and handle missing values.
3. **Exploratory Data Analysis (EDA)** – Visualize correlations and relationships using `matplotlib` and `seaborn`.
4. **Model Training** – Train the Linear Regression model using training data.
5. **Model Evaluation** – Evaluate performance using:
   - R² Score
   - Mean Squared Error (MSE)
   - Mean Absolute Error (MAE)
6. **Prediction** – Predict insurance cost for new inputs.

---

## 🧾 Example Prediction
```python
# Example input
Age = 35
BMI = 28.6
Children = 2
Smoker = 'yes'
Region = 'southeast'

# Predicted output
Predicted Insurance Cost ≈ $32,000
```

---

## 🛠️ Technologies Used
- Python 🐍
- NumPy
- Pandas
- Matplotlib / Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📈 Model Performance
| Metric | Value (Example) |
|---------|----------------|
| R² Score | 0.79 |
| MSE | 35,000,000 |
| MAE | 4,500 |

*(Values may vary depending on the data split and preprocessing.)*

---

## 🚀 Future Improvements
- Use **Polynomial Regression** or **Random Forest Regressor** for non-linear relationships.
- Deploy the model using **Streamlit** or **Flask** for real-time predictions.
- Add **hyperparameter tuning** and **cross-validation** for better accuracy.

---

## 🤝 Contributors
- **Your Name**  
  *B.Tech (AI & ML) – Final Year Student*  
  *Email: your.email@example.com*

---

## 🧾 License
This project is licensed under the **MIT License** – feel free to use and modify for educational or research purposes.

---

## 🌟 Acknowledgements
- [Kaggle Dataset by Mirichoi0218](https://www.kaggle.com/datasets/mirichoi0218/insurance)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Matplotlib Documentation](https://matplotlib.org/)
