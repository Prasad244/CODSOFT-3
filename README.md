Here is a **beautifully formatted, professional GitHub README.md** for your project, with badges, sections, visuals placeholders, installation steps, and clean formatting.

---

# 🎬 Movie Rating Prediction & Recommendation System

![Python](https://img.shields.io/badge/Python-3.10-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3.0-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-yellow.svg)
![Machine Learning](https://img.shields.io/badge/ML-Regression-green.svg)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

A machine learning project that predicts **movie ratings** based on metadata such as **Genre, Director, Actors, Duration, Year, and Votes**, and also includes a **Movie Recommendation Engine** built on top of the predictive model.

---

## 📌 **Project Overview**

This project aims to:
✔ Build a regression model that estimates movie ratings
✔ Analyze key features influencing movie popularity
✔ Explore data cleaning, NLP-style preprocessing, and feature engineering
✔ Deliver a fully functional movie **Rating Predictor + Recommender System**

Based on historical IMDb dataset of Indian movies.

---

## 🧠 **Key Features**

### ⭐ **1. Movie Rating Prediction**

The model uses a **Random Forest Regressor** to predict ratings.
Categorical features (Genre, Director, Actors) are handled using **One Hot Encoding**, while numerical features (Votes, Duration, Year) are passed through directly.

### 🎯 **2. Movie Recommendation System**

A content-based recommender that:

* Filters by **Genre**
* Filters by **Actor**
* Filters by **Director**
* Predicts ratings for all matching movies
* Returns **Top-N Recommended Movies**

### 🧼 **3. Automated Data Cleaning**

Includes:

* Extracting numeric **Year**, **Duration**, and **Votes**
* Cleaning entries like `"1.2K"`, `"2.5M"`, `"3,000"`
* Merging actor columns into a unified **Actors** field

### 📊 **4. Model Performance**

Evaluated using:

* **RMSE (Root Mean Squared Error)**
* **R² Score**

---

## 🗂️ **Tech Stack**

| Component             | Technology               |
| --------------------- | ------------------------ |
| Programming Language  | Python                   |
| Data Handling         | Pandas, NumPy            |
| Machine Learning      | Scikit-Learn             |
| Model                 | Random Forest Regressor  |
| Visualization         | Pandas Styled DataFrames |
| Deployment (Optional) | Streamlit                |

---

## 📁 **Project Structure**

```
├── data/
│   └── IMDb Movies India.csv
├── notebook/
│   └── movie_rating_predictor.ipynb
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   └── recommender.py
├── README.md
└── requirements.txt
```

---

## 🧪 **How the Model Works**

### ✔ 1. **Preprocessing Pipeline**

```python
preprocessor = ColumnTransformer(
    transformers=[
        ("cat", OneHotEncoder(handle_unknown="ignore", sparse_output=False), categorical_features),
        ("num", "passthrough", numeric_features)
    ]
)
```

### ✔ 2. **Model Pipeline**

```python
pipeline = Pipeline([
    ("preprocessor", preprocessor),
    ("model", RandomForestRegressor(...))
])
```

### ✔ 3. **Recommendation Logic**

```python
filtered_df["Predicted_Rating"] = pipeline.predict(X_filtered)
recommended = filtered_df.sort_values("Predicted_Rating", ascending=False).head(top_n)
```

---

## 🚀 **Running the Project**

### **1. Clone the Repository**

```bash
git clone https://github.com/YOUR_USERNAME/movie-rating-predictor.git
cd movie-rating-predictor
```

### **2. Install Dependencies**

```bash
pip install -r requirements.txt
```

### **3. Run the Notebook**

Open in Jupyter/Colab:

```
movie_rating_predictor.ipynb
```

### **4. (Optional) Run Streamlit App**

```bash
streamlit run app.py
```

---



### 📈 **Model Evaluation**

* **RMSE:** *1.288*
* **R² Score:** *0.108*

---

## 🤖 **Future Improvements**

* Add NLP-based plot summary embeddings
* Hybrid collaborative filtering
* Model tuning & interpretability (SHAP values)
* Web deployment with Streamlit or FastAPI


