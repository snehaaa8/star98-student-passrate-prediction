# Star98 Student Pass-Rate Prediction

**Value Statement:** Built a predictive model to forecast student pass rates with **88% variance explained (R²)**, enabling targeted resource allocation for school districts.

This project demonstrates an **end‑to‑end data‑science pipeline** using the **Star98 educational dataset** from Statsmodels. The dataset contains results from 303 California school districts, including demographic, socio‑economic, and educational variables.  
**Objective:** Predict the **pass rate**, the proportion of students scoring above the national median in mathematics based on district characteristics.

---

## 📈 Key Findings
- **Linear Regression** delivered the best results:
  - **MAE**: ~0.058  
  - **RMSE**: ~0.069  
  - **R²**: ~0.88  
  → Strong linear relationship between district factors and pass rates.

- **XGBoost** and **Random Forest** underperformed relative to Linear Regression, suggesting minimal nonlinearity or overfitting risk.

- **Top drivers of higher pass rates:**
  - Higher per-pupil spending & categorical aid funds 
  - More experienced teachers & lower pupil–teacher ratios  
  - Lower proportion of low-income or underrepresented minority students  

**Interpretation:** Districts investing more in teacher quality and with fewer socio-economic barriers tend to achieve better math outcomes.

---

## 📂 Contents

star98-student-passrate-prediction/

│── README.md # Project overview (this file)\
│── star98_project.ipynb # Full notebook with code & analysis\
│── requirements.txt # Python dependencies\
│── LICENSE # MIT License
 
---

## 📊 Dataset
The **Star98** dataset (Statsmodels) includes:
- **303 observations** (school districts)  
- **Response variable:** NABOVE & NBELOW (number of students above/below national median)  
- **Features:** Socio-economic percentages, teacher experience/salaries, spending, ratios, program participation, and interaction terms

Access via:
```python
from statsmodels.datasets import star98
data = star98.load_pandas().data
```
More details: [Statsmodels documentation](https://www.statsmodels.org/dev/datasets/generated/star98.html)

---

## ⚙️ Installation
```sh
pip install pandas numpy matplotlib seaborn scikit-learn xgboost statsmodels notebook
```

---

## ▶️ Running the Notebook
1. Clone or download the project files  
2. Launch:
```sh
jupyter notebook
```
3. Open `advanced_star98_project.ipynb` and run cells sequentially

The notebook will:
- Load & preprocess Star98 data  
- Compute pass rate and perform EDA  
- Train & compare models (Linear Regression, Random Forest, XGBoost)  
- Tune XGBoost using cross-validation  
- Evaluate performance (MAE, RMSE, R²)  
- Visualize feature importance and predictions  

---

## 🔍 Project Outcome & Insights
- **Built a complete ML pipeline**: raw data → modeling → interpretation  
- **Identified impactful variables** for policy: teacher experience, funding, socio-economic composition  
- **Delivered insights** for decision-makers to target interventions where needed most

---

## 📊 Business Relevance
Policymakers and administrators can use these insights to:
- Forecast outcomes under **budget or staffing adjustments**  
- Identify **districts most in need of intervention**  
- Evaluate the **equity impacts** of resource allocation   

---

## 🤝 Contributing
This project is a learning tool. Fork, experiment with alternative models, or extend with new datasets. Pull requests welcome.

---

## 📜 License
Dataset © Statsmodels (documentation license)  
Code © MIT License

---

## 👩‍💻 Author
**Sneha Dutt**  
B.S. in Computer Science & Accounting  

[GitHub](https://github.com/snehaaa8) | [LinkedIn](https://www.linkedin.com/in/sneha-dutt)
