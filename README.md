# NYC Yellow Taxi Trip Data Analysis & Fare Prediction

An end-to-end Data Science project focused on analyzing New York City Yellow Taxi trip records, discovering travel patterns, and developing machine-learning models to predict metered taxi fares.

## Project Overview

This project applies the PACE framework (Plan, Analyze, Construct, Execute) to explore taxi trip data and build a fare prediction model.

The analysis focuses on understanding trip characteristics, identifying demand patterns, examining relationships between trip distance and fares, and evaluating predictive machine-learning models.

## Dataset Information

- **Dataset:** 2017 NYC Yellow Taxi Trip Data
- **Original Records:** 22,699
- **Features:** 18 columns
- **Cleaned Records:** 22,363
- **Target Variable:** `fare_amount`

The dataset includes:
- Pickup and drop-off timestamps
- Trip distance and passenger count
- Pickup and drop-off location IDs
- Payment types
- Fare and additional charge components

## Technologies & Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

The project follows four major stages:

1. **Plan:** Define the business problem, objectives, analytical questions, and project scope.
2. **Analyze:** Load the dataset, inspect its structure, handle data quality issues, and perform Exploratory Data Analysis (EDA).
3. **Construct:** Engineer features, prepare training and testing datasets, and develop machine-learning regression models.
4. **Execute:** Evaluate model performance, interpret findings, and provide business recommendations.

## Exploratory Data Analysis

Key analytical activities include:

- Trip distribution by pickup hour and weekday.
- Trip distance and duration analysis.
- Fare distribution and statistical analysis.
- Payment method analysis.
- Correlation analysis between numerical variables.
- Data visualization and identification of travel patterns.

## Machine Learning Models

Three approaches were evaluated:

- Median Baseline
- Random Forest Regressor
- Extra Trees Regressor

**Target:** Predicting `fare_amount`.

**Evaluation Metrics:** Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and R-squared (R²).

### Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Median Baseline | 6.489 | 11.482 | -0.110 |
| Random Forest | 1.508 | 2.700 | 0.939 |
| Extra Trees | 1.498 | 2.459 | 0.949 |

**Best Performing Model:** Extra Trees Regressor

- MAE: $1.50
- RMSE: $2.46
- R²: 0.949

These results represent performance on the notebook's chronological test sample, not a guarantee of real-world fare accuracy.

## Key Findings

- The dataset contains 22,699 original taxi trip records.
- The cleaned analysis dataset retains 22,363 records.
- The most active pickup hour is 19:00.
- Credit card is the most common payment category.
- Average trip distance is approximately 2.94 miles.
- Average trip duration is approximately 14.5 minutes.
- Average metered fare is approximately $12.92.
- Trip distance is the strongest feature in the selected model's importance analysis.

## Project Structure

```text
nyc-yellow-taxi-data-science/
│
├── NYC_Yellow_Taxi_End_to_End_Data_Science_Project.ipynb
├── README.md
└── 2017_Yellow_Taxi_Trip_Data.csv
```

The dataset file is optional in the repository if you provide a separate download source. Avoid committing large datasets without checking their licensing and repository size limits.

## Installation & Usage

**1. Clone the repository**

```bash
git clone https://github.com/MuzammilAIX/nyc-yellow-taxi-data-science.git
```

**2. Navigate to the project directory**

```bash
cd nyc-yellow-taxi-data-science
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open the project notebook**

Run the notebook cells sequentially. Ensure the dataset CSV is available in your Downloads folder, or update the dataset loading path in the notebook.

## Limitations & Future Improvements

- Integrate official NYC taxi-zone lookup data.
- Explore traffic, weather, and event-related information.
- Apply time-series cross-validation.
- Perform hyperparameter optimization.
- Develop prediction intervals to communicate uncertainty.
- Build an interactive dashboard for business insights.

## Author

**Muhammad Muzammil Hussain**

Aspiring AI Engineer | Python | Data Science | Machine Learning | Generative AI

GitHub: [MuzammilAIX](https://github.com/MuzammilAIX)

---

**Project Category:** Data Science | Exploratory Data Analysis | Machine Learning | Regression
