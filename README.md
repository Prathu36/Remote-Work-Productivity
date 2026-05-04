# Remote Work Productivity ML Analysis

## 🚀 Project Overview
This repository contains an experimental machine learning analysis for a remote work productivity dataset. The main workflow is implemented in `rwp-dataset.ipynb`, which:

- loads and cleans the dataset
- encodes categorical features
- compares baseline and advanced regression models
- evaluates preprocessing and model robustness
- identifies feature importance and final model trade-offs

## 📊 Notebook Summary
The notebook runs a series of research questions (RQ) with results saved to CSV and visualizations exported as PDF.

### RQ Breakdown
- **RQ1**: Baseline regression models (`Linear Regression`, `Decision Tree`, `KNN`) and performance comparison
- **RQ2**: Advanced regressors (`Random Forest`, `SVM`) and model ranking
- **RQ3**: Preprocessing impact testing with raw vs scaled features
- **RQ4**: Feature importance ranking using `RandomForestRegressor`
- **RQ5**: Multi-metric ranking of candidate models
- **RQ6**: Cross-validation robustness of the chosen model
- **RQ7**: Final decision trade-off between `Linear Regression` and `Random Forest`

## 📁 Generated Artifacts
The notebook saves the following result files:

- `RQ1_table.csv`, `RQ1_Table_Baseline_Performance.csv`
- `RQ2_table.csv`, `RQ2_Table_Model_Comparison.csv`
- `RQ3_table.csv`
- `RQ4_table.csv`, `RQ4_Feature_Importance_Table.csv`
- `RQ5_Model_Ranking_Table.csv`
- `RQ6_table.csv`, `RQ6_Robustness_Table.csv`
- `RQ7_table.csv`, `RQ7_Final_Decision_Table.csv`

And PDF visual summaries:

- `RQ1_figure.pdf`
- `RQ2_figure.pdf`
- `RQ3_figure.pdf`
- `RQ4_figure.pdf`
- `RQ5_Metric_Sensitivity_Figure.pdf`
- `RQ6_figure.pdf`
- `RQ7_figure.pdf`

## 🧠 Dataset Details
The notebook references the Kaggle dataset path:

```
/kaggle/input/datasets/saitejabandaruin/remote-work-productivity-dataset-2025/remote_work_productivity_dataset.csv
```

> If you run this locally, download the dataset and update the path in `rwp-dataset.ipynb` accordingly.

## 🔧 Environment and Dependencies
Suggested Python dependencies:

- pandas
- numpy
- matplotlib
- scikit-learn
- jupyter

Example install command:

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

## ▶️ Running the Notebook
1. Open `rwp-dataset.ipynb` in Jupyter Lab or Jupyter Notebook.
2. Update the dataset file path if needed.
3. Run cells sequentially from top to bottom.

## 📌 Key Analysis Steps

### 1. Data loading and cleaning
- Reads the CSV dataset
- Normalizes column names
- Drops missing values
- Encodes categorical variables using `LabelEncoder`

### 2. Model training and evaluation
- Splits data into training and test sets
- Trains baseline and advanced regressors
- Computes:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R² Score

### 3. Preprocessing comparison
- Compares raw data vs scaled features
- Checks whether standard scaling improves model performance

### 4. Feature importance
- Uses `RandomForestRegressor` feature importances
- Creates a ranked feature table for the top predictors

### 5. Model ranking and robustness
- Ranks models by MAE, RMSE, and R2
- Performs 5-fold cross-validation on `RandomForestRegressor`
- Computes mean, std, min, and max R² values

### 6. Final decision trade-off
- Compares performance, interpretability, robustness, and cost
- Helps choose between `Linear Regression` and `Random Forest`

## ✨ Dynamic Animation Section
The following Mermaid diagram illustrates the full workflow. GitHub renders Mermaid diagrams dynamically in the Markdown preview.

```mermaid
flowchart TD
  A[Load CSV dataset] --> B[Clean & encode data]
  B --> C[Split train/test]
  C --> D[Baseline models]
  C --> E[Advanced models]
  C --> F[Preprocessing impact]
  D --> G[RQ1 results]
  E --> H[RQ2 results]
  F --> I[RQ3 results]
  E --> J[Feature importance]
  J --> K[RQ4 results]
  E --> L[Ranking metrics]
  L --> M[RQ5 results]
  E --> N[Cross-validation]
  N --> O[RQ6 results]
  M --> P[Final decision analysis]
  K --> P
  O --> P
  P --> Q[Publish recommendations]
```

### Animated process overview
- The flowchart above is a **dynamic Mermaid animation** in supported Markdown renderers.
- It visually maps the data pipeline from ingestion to final model selection.

## ✅ What to expect
- `Linear Regression` and `Random Forest` are benchmarked carefully.
- `Random Forest` is used for feature importance and robustness analysis.
- Preprocessing and ranking steps create reproducible result tables.
- Final decision logic is captured in a trade-off table.

## 💡 Notes and Improvements
- Add dataset download instructions and a local copy path for portability.
- Convert the notebook outputs to PNG or HTML for richer web display.
- Add a `requirements.txt` or `environment.yml` for exact dependency management.
- Consider replacing static PDF plots with interactive Plotly figures for live dashboards.

## 📚 Recommended Next Steps
1. Add `requirements.txt` and include exact package versions.
2. Create a `data/` folder and store a cleaned copy of the dataset.
3. Export key figures as PNG and embed them in this README.
4. Add a short `results/` section summarizing the final model recommendation.
