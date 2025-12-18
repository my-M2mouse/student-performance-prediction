# Student Performance – Simple Dataset Analysis

## Project Purpose

This project presents basic modeling experiments conducted on a **student performance dataset published on Kaggle**. The main objective is to examine the relationship between the variables in the dataset and the **target variable (`test_score`)**, and to demonstrate why using **non-informative variables such as `student_id` can lead to misleading model performance**.

---

## Dataset Used

* **Dataset name:** Student Performance Dataset
* **Source:** Kaggle
* **Access method:**

```python
import kagglehub

# Download latest version
path = kagglehub.dataset_download("aliiihussain/student-performance-dataset")
print("Path to dataset files:", path)
```

---

## Dataset Exploration

As part of this study, the following exploratory analyses were performed:

* Examination of distributions of numerical variables
* Correlation analysis
* Visualization of pairwise relationships (pairplot)
* Inspection of relationships between predictors and the target variable (`test_score`)

These analyses revealed a **strong linear relationship between `student_id` and `test_score`**.

---

## Why Is `student_id` Not Meaningful?

`student_id` is an **identifier**, not a feature that explains academic performance. It does not contain any information about a student’s ability, effort, or behavior.

In this dataset, the observed relationship between `student_id` and `test_score`:

* Arises from the **ordering or construction of the dataset**
* Does **not represent a causal or meaningful relationship**

Therefore, models trained using `student_id` achieve **artificially high performance**, which is misleading.

---

## Modeling Experiments and Results

### 1️⃣ Linear Regression Using `student_id`

This model was **intentionally built** using only the `student_id` feature.

**Results:**

* MSE  ≈ 5.84
* RMSE ≈ 2.42
* MAE  ≈ 1.97
* R²   ≈ **0.94**

Although the numerical performance appears strong, this result does **not indicate a valid predictive relationship**.

---

### 2️⃣ Linear Regression and Random Forest Without `student_id`

After removing `student_id` from the dataset, the following results were obtained.

**Linear Regression Results:**

* MSE  ≈ 149.29
* RMSE ≈ 12.22
* MAE  ≈ 10.02
* R²   ≈ **-0.47**

**Random Forest (RF) Test Results:**

* MSE  ≈ **219.20**
* RMSE ≈ **14.81**
* MAE  ≈ **9.16**
* R²   ≈ **-1.1643**

These results indicate that the remaining features are **not sufficient to explain `test_score`** in this dataset.

---

## Conclusion

The experiments conducted in this project show that:

* High model performance obtained using `student_id` is **misleading**
* There is **no meaningful relationship** between a student identifier and exam performance
* Model performance reflects the structure of the dataset and the explanatory power of the selected features

This project serves as a **simple educational example** highlighting the importance of proper feature selection and dataset understanding.
