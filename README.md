# Water Quality Prediction and Analysis

A machine learning project that explores water quality data and predicts whether a water sample is potable (safe for drinking) based on its measured properties.

This project was completed as part of the **VOIS for Tech – AICTE Internship**.

## Project Overview

Access to safe drinking water is important for public health. This project uses machine learning classification techniques to study water-quality parameters and predict water potability.

The dataset contains **3,276 observations and 10 columns**, including nine water-quality features and one target variable.

## Dataset Features

The dataset includes:

- pH
- Hardness
- Solids
- Chloramines
- Sulfate
- Conductivity
- Organic Carbon
- Trihalomethanes
- Turbidity
- Potability (Target)

**Target variable:**
- `0` – Not Potable
- `1` – Potable

## Project Workflow

1. Load and explore the dataset.
2. Check missing values and class distribution.
3. Visualize the data.
4. Separate features and target variable.
5. Split the data into training and testing sets (80:20).
6. Handle missing values using median imputation.
7. Train and evaluate classification models.

## Machine Learning Models

Three classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

## Results

The models were evaluated using accuracy, precision, recall and F1-score.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| Random Forest | 67.2% | 73.6% | 25.0% | 37.3% |
| Decision Tree | 63.7% | 57.5% | 27.0% | 36.7% |
| Logistic Regression | 61.0% | 0.0% | 0.0% | 0.0% |

Random Forest achieved the highest F1-score among the three models in this experiment.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- GitHub

## How to Run

1. Clone this repository.
2. Open `water_potability.ipynb` in Google Colab or Jupyter Notebook.
3. Upload `water_potability.csv` to the notebook environment.
4. Run the notebook cells sequentially.

## Repository Structure

```text
water-quality-prediction-analysis/
│
├── README.md
├── water_potability.ipynb
└── water_potability.csv
```

## Conclusion

This project demonstrates how machine learning can be applied to water-quality classification. Among the tested models, Random Forest performed best based on the F1-score.

The results also show that predicting water potability remains challenging and that model performance can be improved through further experimentation and tuning.

*Note: This model is an educational project and should not be used as a substitute for laboratory water-quality testing.*

---

**Project:** VOIS for Tech – AICTE Internship  
**Author:** cosmic-code05
