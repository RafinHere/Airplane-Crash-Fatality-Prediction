# Airplane Crash Fatality Prediction

A Python data analysis and machine learning project based on historical airplane crash records. The project explores crash patterns over time and compares regression models for estimating the number of fatalities.

## Project work

- Explored historical crash records and examined missing values and data types.
- Cleaned records and extracted date and time features such as year, month, day and hour.
- Explored crash patterns by year, month, time, operator, aircraft type, route, location and reported reason.
- Created a survivor count from the number aboard and fatalities.
- Trained and compared three regression models:
  - Random Forest Regressor
  - XGBoost Regressor
  - Gradient Boosting Regressor
- Evaluated model predictions using MAE, MSE, RMSE and R² score.
- Visualized actual versus predicted fatalities and compared model metrics.

## Dataset

The dataset is not included in this repository. Download it from the shared Google Drive link:

[Download Airplane Crashes and Fatalities Since 1908 dataset](https://drive.google.com/file/d/1FwpwGzslEsVvhwdHczGiRS1rAm96dDWi/view?usp=sharing)

After downloading, place the CSV file in the `data` folder and keep this exact filename:

`Airplane_Crashes_and_Fatalities_Since_1908.csv`

Expected location:

```text
data/Airplane_Crashes_and_Fatalities_Since_1908.csv
```

The notebook expects this local relative path. Do not put the CSV in the `notebooks` folder.

## Requirements

- Python 3.9 or newer
- Jupyter Notebook
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost

## Run the project

1. Download or clone this repository.
2. Download the dataset using the link above.
3. Put the CSV file inside the `data/` folder using the filename shown above.
4. Install the required packages:

   ```bash
   pip install -r requirements.txt
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open `notebooks/Airplane_Crash_Fatality_Prediction.ipynb`.
7. Run the notebook cells from top to bottom.

## Repository structure

```text
Airplane-Crash-Fatality-Prediction/
├── data/
│   └── README.md
├── notebooks/
│   └── Airplane_Crash_Fatality_Prediction.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```

## Notes

- The notebook was originally created in Google Colab. Its Google Drive mount and absolute Colab dataset paths have been replaced with a local relative dataset path so it can be used from this repository.
- The dataset is kept outside GitHub to avoid committing a potentially large data file. The README provides the download link.
- Model results depend on the dataset version, preprocessing and installed package versions. Run the notebook to reproduce the evaluation in your environment.
