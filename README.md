# Student Performance Prediction

Predicts student academic performance using machine learning regression based on study habits and student attributes.

## Project Structure
- `studentnew.xlsx` & `student.csv`: Raw datasets containing student attributes.
- `cleaned_data.csv`: Preprocessed dataset after deduplication and handling missing values.
- `predicting_student_performance.ipynb`: Jupyter notebook containing step-by-step data cleaning, exploratory analysis, modeling, and evaluation.

## Features
The model utilizes the following features:
- **Hours Studied**: Total hours spent studying.
- **Previous Scores**: Scores obtained in past examinations.
- **Sleep Hours**: Average daily sleep duration.
- **Sample Question Papers Practiced**: Practice frequency.
- **Extracurricular Activities**: Level of student engagement (encoded categorical).

## Methodology & Model
1. **Data Cleaning**: Rows with missing values filled via column means/modes; duplicate records dropped. Cleaned data saved as `cleaned_data.csv`.
2. **Feature Engineering**: Features are normalized and categorical attributes are label-encoded.
3. **Model Selection**: A `RandomForestRegressor` from scikit-learn is trained on 80% of the dataset to predict the continuous performance index.
4. **Evaluation**: Evaluated on the remaining 20% split, achieving:
   - **Mean Absolute Error (MAE)**: ~1.89
   - **R-squared (R² Score)**: ~0.98

## Setup & Running
1. Install dependencies:
   ```bash
   pip install pandas scikit-learn openpyxl notebook
   ```
2. Open the Jupyter interface:
   ```bash
   jupyter notebook
   ```
3. Run all cells in `predicting_student_performance.ipynb`.
