AquaSense AI 💧

Household Water Leak Detection Using Machine Learning

- [About the Project](#-about-the-project)
- [Problem Statement](#-problem-statement)
- [Dataset](#-dataset)
- [Tools and Technologies](#️-tools-and-technologies)
- [Project Workflow](#️-project-workflow)
- [Models Explored](#-models-explored)
- [Evaluation Approach](#-evaluation-approach)
- [Key Findings](#-key-findings)
- [Limitations](#️-limitations)
- [Future Improvements](#-future-improvements)
- [What I Learned](#-what-i-learned)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Author](#-author)
- [Acknowledgements](#-acknowledgements)

---

## 📌 About the Project

Water leaks can go unnoticed for long periods, leading to wasted water and higher household bills. For this project, I analysed household water consumption data to see whether machine learning models can tell the difference between normal usage and different levels of leakage.

This project covers the full data science workflow: exploring data, cleaning it, engineering features, building and comparing models, handling class imbalance, and evaluating results.

## 🎯 Problem Statement

Can machine learning classify household water consumption patterns into four categories?

| Class | Label |
|-------|-------|
| 0 | No Leak |
| 1 | Small Leak |
| 2 | Medium Leak |
| 3 | Large Leak |

Because missing a real leak is costly, I paid particular attention to **recall** when comparing models.

## 📊 Dataset

I used the **Intra-Domestic Water Leaks Dataset**.

- 📁 [Dataset repository](https://github.com/rzese/Intra-Domestic-Water-Leaks-Dataset)
- 📄 [Research paper](https://doi.org/10.1109/ACCESS.2021.3111113)

**Dataset summary**

- **Records:** 40,428
- **Features:** 287 water consumption measurements
- **Target:** 1 column (leak class, 0–3)

> The dataset is not included in this repository. Please download it from the link above.

## 🛠️ Tools and Technologies

| Category | Tools |
|----------|-------|
| Language | Python |
| Environment | Google Colab |
| Data handling | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn |
| Modelling | Scikit-learn, XGBoost |
| Imbalance handling | Imbalanced-learn (SMOTE) |

## ⚙️ Project Workflow

1. **Data Exploration** – Looked at the dataset structure, class distribution, water consumption patterns and zero-flow measurements.
2. **Data Cleaning** – Checked for missing values and investigated duplicate records.
3. **Feature Engineering** – Created summary features: daily total, median flow, maximum flow, minimum flow, standard deviation and zero count.
4. **Data Splitting** – Used a **group-based train-test split** so identical measurement patterns could not appear in both the training and test sets (this avoids data leakage and overly optimistic results).
5. **Model Development** – Trained and compared multiple algorithms.
6. **Class Imbalance Handling** – Explored class weighting and SMOTE.
7. **Model Evaluation** – Used classification reports, confusion matrices, ROC-AUC and Precision-Recall analysis.

## 🤖 Models Explored

- Logistic Regression
- Balanced Logistic Regression
- Random Forest
- Balanced Random Forest
- Tuned Random Forest
- XGBoost
- SMOTE Random Forest
- Tuned SMOTE Random Forest

## 📈 Evaluation Approach

Models were compared using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC-AUC
- Precision-Recall Curves

Accuracy alone can be misleading when classes are imbalanced, so I focused on recall and F1-score for the leak classes.

## 🔍 Key Findings

- **Zero-flow measurements** were useful for distinguishing between leak categories.
- **Daily water consumption** varied across the different leak categories.
- **Class imbalance** reduced the models' ability to identify smaller leaks.
- **SMOTE** helped explore improved minority-class detection.
- There is a **trade-off** between detecting more leaks (higher recall) and generating more false positives (lower precision).

## ⚠️ Limitations

- The dataset has imbalanced classes.
- Some identical measurement patterns have conflicting labels.
- Models may generate false-positive predictions.
- The project uses an existing dataset, not real-time household data.
- Water consumption patterns may differ between households, so results may not generalise.

## 🔮 Future Improvements

- Test on real-time or multi-household data.
- Try time-series or deep learning approaches.
- Explore cost-sensitive learning to balance missed leaks against false alarms.
- Build a simple dashboard or alert system as a prototype.

## 🎓 What I Learned

- Handling imbalanced classification problems with class weights and SMOTE.
- Why group-based splitting matters for preventing data leakage.
- Choosing evaluation metrics that match the real-world goal (recall vs precision).
- Engineering summary features from raw time-based measurements.
- Comparing and tuning multiple models in a structured way.

## 📂 Repository Structure

```
AquaSense-AI/
│
├── AquaSense_AI.ipynb
├── README.md
│
└── images/
    ├── class_distribution.png
    ├── feature_importance.png
    ├── confusion_matrix.png
    └── model_comparison.png
```

## 🚀 How to Run

1. Clone or download this repository:
   ```bash
   git clone https://github.com/Shubh-Kaur39/AquaSense-AI.git
   ```
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `AquaSense_AI.ipynb`.
4. Download the dataset from the [dataset repository](https://github.com/rzese/Intra-Domestic-Water-Leaks-Dataset) and upload the file required by the notebook.
5. Run the notebook cells in order.


## 📸 Project Visualisations

### 1. Class Distribution
![Class Distribution](images/class_distribution.png)

### 2. Feature Importance
![Feature Importance](images/feature_importance.png)

### 3. Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### 4. Model Performance Comparison
![Model Comparison](images/model_comparison.png)


## 👩‍💻 Author

**Shubhpreet Kaur**
Master of Data Science | Machine Learning | Data Analytics

## 🙏 Acknowledgements

- The authors of the Intra-Domestic Water Leaks Dataset for making the data publicly available.

---
