# Early Risk Indicators for Hypertension & Diabetes Screening

## 1. Topic & Dataset
* **Topic:** Identifying demographic, lifestyle, and clinical risk patterns associated with high blood pressure and diabetes risk screening.
* **Dataset:** **Diabetes Health Indicators Dataset** on Kaggle (`alexteboul/diabetes-health-indicators-dataset`).
* **File to Use:** `diabetes_binary_health_indicators_BRFSS2015.csv` (253,680 rows, 21 feature columns, binary target `Diabetes_binary`) or `diabetes_binary_5050split_health_indicators_BRFSS2015.csv` (70,692 balanced rows).
* **Goal:** Explore how blood pressure, BMI, age, and lifestyle indicators relate to diabetes risk and train a clean baseline classification model to flag high-risk profiles.

## 2. Three Measurable Analytical Questions
1. **Age, BMI & Blood Pressure Trend:** How does the proportion of respondents with `Diabetes_binary = 1` change across `Age` brackets (1–13), `BMI` categories (`<18.5`, `18.5–24.9`, `25.0–29.9`, `30.0+`), and `HighBP` status (`0` vs. `1`)?
2. **Co-occurring Risk Factors:** What is the difference in mean `BMI` and prevalence of `HighChol`, `GenHlth`, and `PhysActivity` between respondents with `HighBP = 1` and `HighBP = 0` (and between `Diabetes_binary = 1` vs. `0`)?
3. **Top Predictive Features:** Which subset of 4–6 features from the dataset achieves the highest cross-validated ROC-AUC score when predicting `Diabetes_binary` on a held-out test split (comparing Logistic Regression vs. Random Forest / Gradient Boosting)?

## 3. Data Dictionary (5 Key Columns)

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `Diabetes_binary` | Integer / Float (`0` or `1`) | Target variable indicating diabetes status (`0` = no diabetes, `1` = prediabetes or diabetes). |
| `HighBP` | Integer / Float (`0` or `1`) | Indicates whether a doctor or health professional has told the respondent they have high blood pressure (`0` = no, `1` = yes). |
| `BMI` | Float (`float64`) | Body Mass Index calculated from weight and height ($\text{kg}/\text{m}^2$). |
| `Age` | Integer / Float (`1`–`13`) | 13-level age category code (ranging from `1` = 18–24 years up to `13` = 80+ years). |
| `GenHlth` | Integer / Float (`1`–`5`) | Self-reported general health rating (`1` = excellent, `2` = very good, `3` = good, `4` = fair, `5` = poor). |

## 4. Planned Next Steps
* Download `diabetes_binary_health_indicators_BRFSS2015.csv` from Kaggle and verify shapes, data types, duplicates, and class balance (~14% positive class in the full file).
* Run exploratory data analysis (group-by rates, correlation heatmap, and BMI/Age/HighBP visualizations) in Python (`pandas`, `matplotlib`, `seaborn`).
* Train and evaluate baseline models using stratified splits, class weighting (or the 50/50 split file), and ROC-AUC / recall metrics in `scikit-learn`.
