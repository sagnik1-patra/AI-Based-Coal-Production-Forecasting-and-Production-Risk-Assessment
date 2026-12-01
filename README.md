# AI-Based Coal Production Forecasting and Production Risk Assessment

## Project Overview

The AI-Based Coal Production Forecasting and Production Risk Assessment project is an intelligent machine learning framework designed to analyze historical coal production, forecast future production levels, and identify potential production risks.

The system integrates traditional Machine Learning (ML), Artificial Neural Networks (ANN), Artificial Immune Systems (AIS), and Particle Swarm Optimization (PSO) to investigate forecasting performance and support data-driven decision-making in the coal mining and energy sectors.

The project utilizes historical coal production records to identify production trends, analyze relationships between production variables, estimate future coal production, and classify potential production risks based on predicted annual growth rates.

---

## Project Visualization

![Coal Production Forecasting Model Performance](accuracy_graph.png)

*Figure 1: Performance comparison of machine learning and neural network models using the R² score.*

---

## Project Objectives

- Analyze historical coal production patterns.
- Study annual coal production trends.
- Forecast future coal production using machine learning.
- Develop an Artificial Neural Network for production forecasting.
- Optimize ANN hyperparameters using Artificial Immune Systems.
- Implement Particle Swarm Optimization for ANN optimization.
- Compare conventional and bio-inspired forecasting models.
- Identify potential coal production decline.
- Classify production risks using predicted growth rates.
- Support data-driven production and resource planning.
- Generate automated reports, visualizations, and prediction files.
- Develop a reproducible machine learning framework for energy-sector research.

---

## Dataset Description

The project uses the following historical coal production dataset:

**Dataset Name:** `PRODUCTION_OF_COAL_1.xls`

**Dataset Format:** Microsoft Excel (.xls)

**Domain:** Coal Mining, Energy Production and Resource Management

The dataset contains historical annual coal production information that can be used to study production trends and develop forecasting models.

### Dataset Attributes

| Attribute | Description |
|---|---|
| Year | Financial year of production |
| Coking Coal | Production of coking coal |
| Non-Coking Coal | Production of non-coking coal |
| Total Production | Combined coal production |
| Hard Coke | Hard coke production, where available |
| Washed Coke | Washed coke production, where available |
| Lag 1 | Previous year's total coal production |
| Production Growth | Annual percentage change in production |

The preprocessing pipeline automatically attempts to identify relevant production columns and financial-year records.

### Target Variable

The primary target variable is:

`total_production`

The forecasting model predicts total annual coal production using historical production information.

### Input Features

The primary forecasting features are:

- Financial year
- Previous year's total coal production

Additional available numerical attributes are used for exploratory data analysis and correlation visualization.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and evaluation |
| TensorFlow | Deep learning framework |
| Keras | Artificial Neural Network development |
| Joblib | Model serialization |
| PyYAML | Configuration management |
| JSON | Neural network architecture storage |
| HDF5 | Trained neural network storage |
| XLRD | Legacy Excel dataset processing |
| Jupyter Notebook | Model development and experimentation |
| AIS | Bio-inspired hyperparameter optimization |
| PSO | Swarm-based hyperparameter optimization |

---

## Machine Learning Models

The project implements and evaluates the following forecasting models.

### 1. Naive Forecasting

Naive forecasting predicts that the next year's production will equal the previous year's production.

It provides a simple reference baseline for evaluating more complex forecasting models.

### 2. Linear Regression

Linear Regression estimates the relationship between historical production features and total coal production.

Features:

- Simple and interpretable.
- Computationally efficient.
- Suitable for identifying linear production trends.
- Useful as a conventional forecasting baseline.

### 3. Random Forest Regressor

Random Forest combines multiple decision trees to generate production forecasts.

Features:

- Captures nonlinear relationships.
- Reduces individual decision-tree variance.
- Supports complex feature interactions.
- Provides ensemble-based predictions.

### 4. Gradient Boosting Regressor

Gradient Boosting sequentially trains weak learners to reduce prediction errors.

Features:

- Sequential error correction.
- Nonlinear regression capabilities.
- Ensemble learning.
- Controlled model complexity.

### 5. Artificial Neural Network

The Artificial Neural Network learns relationships between historical production features and future production levels.

The baseline architecture consists of:

- Input layer.
- First dense hidden layer.
- Second dense hidden layer.
- ReLU activation functions.
- Linear output layer.
- Adam optimizer.
- Mean Squared Error loss function.
- L2 regularization.

### 6. AIS-Optimized Artificial Neural Network

The Artificial Immune System optimizes neural network hyperparameters using a Clonal Selection Algorithm.

The optimization process includes antibody selection, cloning, hypermutation, population replacement, and memory-cell preservation.

### 7. PSO-Optimized Artificial Neural Network

Particle Swarm Optimization searches for suitable neural network hyperparameters using particle movement, personal-best solutions, and global-best solutions.

---

## System Architecture

```mermaid
flowchart TD
    A[Historical Coal Production Dataset] --> B[Data Collection]
    B --> C[Data Preprocessing]
    C --> D[Exploratory Data Analysis]
    D --> E[Feature Engineering]
    E --> F[Chronological Train-Test Split]

    F --> G[Conventional ML Models]
    F --> H[Baseline ANN]
    F --> I[AIS Optimization]
    F --> J[PSO Optimization]

    I --> K[AIS-Optimized ANN]
    J --> L[PSO-Optimized ANN]

    G --> M[Model Evaluation]
    H --> M
    K --> M
    L --> M

    M --> N[Performance Comparison]
    N --> O[Production Forecasting]
    O --> P[Growth Rate Calculation]
    P --> Q[Production Risk Assessment]
    Q --> R[Reports and Visualizations]
```

---

## Project Methodology

### Step 1: Data Collection

Historical coal production records are collected from the Excel dataset.

The dataset provides annual production information that serves as the foundation for forecasting and production analysis.

### Step 2: Data Preprocessing

The preprocessing pipeline performs:

- Excel workbook loading.
- Automatic table orientation detection.
- Column name identification.
- Financial-year extraction.
- Numerical value conversion.
- Missing target value removal.
- Duplicate year removal.
- Invalid value handling.
- Chronological sorting.
- Feature selection.

### Step 3: Exploratory Data Analysis

Exploratory Data Analysis is performed to understand:

- Historical production trends.
- Annual production changes.
- Relationships between production attributes.
- Production growth patterns.
- Correlations between numerical variables.

### Step 4: Feature Engineering

Historical production data is transformed into forecasting features.

The previous year's production is used as a lag feature.

```text
Lag_1(t) = Production(t-1)
```

Annual production growth is calculated using:

```text
Growth Rate (%) =
((Current Production - Previous Production)
 / Previous Production) × 100
```

Only consecutive annual observations are used when constructing the primary lag-based forecasting dataset.

### Step 5: Data Splitting

The dataset is divided chronologically into training and testing partitions.

| Partition | Approximate Percentage |
|---|---:|
| Training dataset | 80% |
| Testing dataset | 20% |

The implementation retains at least two testing observations.

Chronological splitting is used instead of random splitting to preserve the temporal ordering of historical production records.

### Step 6: Data Normalization

StandardScaler is used to normalize ANN input features and target values.

Scaling parameters are fitted using training data only during evaluation.

### Step 7: Model Training

Conventional regression models and the baseline ANN are trained using historical production data.

### Step 8: AIS Optimization

Artificial Immune Systems are used to search for improved ANN hyperparameters.

### Step 9: PSO Optimization

Particle Swarm Optimization is used to search for suitable ANN hyperparameters through collective particle movement.

### Step 10: Model Evaluation

The models are evaluated using chronological holdout data and regression performance metrics.

### Step 11: Production Forecasting

The final models are refitted using available historical observations.

Future production is estimated recursively for five years following the last available dataset year.

### Step 12: Risk Assessment

Predicted annual growth rates are used to assign production risk categories.

---

## Artificial Immune System Optimization

Artificial Immune Systems are computational intelligence algorithms inspired by biological immune mechanisms.

The project implements the Clonal Selection Algorithm (CLONALG) to optimize ANN hyperparameters.

### AIS Workflow

```mermaid
flowchart TD
    A[Initialize Antibody Population] --> B[Decode ANN Hyperparameters]
    B --> C[Train Candidate ANN]
    C --> D[Calculate Validation RMSE]
    D --> E[Rank Antibodies]
    E --> F[Select High-Affinity Antibodies]
    F --> G[Clonal Expansion]
    G --> H[Adaptive Hypermutation]
    H --> I[Evaluate Mutated Clones]
    I --> J[Population Replacement]
    J --> K[Preserve Memory Cell]
    K --> L{Maximum Generations Reached?}
    L -->|No| B
    L -->|Yes| M[Optimized Hyperparameters]
    M --> N[Train Final AIS ANN]
    N --> O[Production Forecasting]
```

### AIS Hyperparameter Representation

Each antibody represents a candidate ANN configuration.

```text
Antibody = [
    Hidden Layer 1 Neurons,
    Hidden Layer 2 Neurons,
    Log10 Learning Rate,
    Log10 L2 Regularization,
    Training Epochs
]
```

### AIS Fitness Function

The objective is to minimize the average validation Root Mean Squared Error.

```text
Fitness = Mean Validation RMSE
```

### AIS Affinity Function

```text
Affinity = 1 / (1 + Fitness)
```

Higher affinity indicates lower forecasting error.

### AIS Configuration

| Parameter | Value |
|---|---:|
| Population Size | 8 |
| Generations | 8 |
| Selected Antibodies | 3 |
| Clone Factor | 2 |
| Replacement Count | 2 |
| Mutation Rate Coefficient | 0.25 |
| Validation Folds | 2 |
| Random Seed | 42 |

### AIS Optimization Features

- Antibody population initialization.
- Affinity-based selection.
- Clonal expansion.
- Adaptive hypermutation.
- Population diversity preservation.
- Memory-cell preservation.
- Chronological validation.
- Automated hyperparameter selection.

---

## Particle Swarm Optimization

Particle Swarm Optimization is a population-based optimization technique inspired by collective movement in natural swarms.

PSO searches for suitable ANN hyperparameters by updating particle positions and velocities.

### PSO Workflow

```mermaid
flowchart TD
    A[Initialize Particle Swarm] --> B[Initialize Positions and Velocities]
    B --> C[Decode ANN Hyperparameters]
    C --> D[Train Candidate ANN]
    D --> E[Calculate Validation RMSE]
    E --> F[Update Personal Best]
    F --> G[Update Global Best]
    G --> H[Update Inertia Weight]
    H --> I[Update Particle Velocity]
    I --> J[Update Particle Position]
    J --> K{Maximum Iterations Reached?}
    K -->|No| C
    K -->|Yes| L[Optimal ANN Hyperparameters]
    L --> M[Train Final PSO ANN]
    M --> N[Production Forecasting]
```

### Particle Representation

```text
Particle = [
    Hidden Layer 1 Neurons,
    Hidden Layer 2 Neurons,
    Log10 Learning Rate,
    Log10 L2 Regularization,
    Training Epochs
]
```

### Velocity Update Equation

```text
V(t+1) = wV(t)
         + c1 × r1 × (Pbest - X(t))
         + c2 × r2 × (Gbest - X(t))
```

### Position Update Equation

```text
X(t+1) = X(t) + V(t+1)
```

Where:

- `V` represents particle velocity.
- `X` represents particle position.
- `w` represents inertia weight.
- `c1` represents the cognitive coefficient.
- `c2` represents the social coefficient.
- `r1` and `r2` represent random values.
- `Pbest` represents the personal best solution.
- `Gbest` represents the global best solution.

### PSO Configuration

| Parameter | Value |
|---|---:|
| Swarm Size | 10 |
| Maximum Iterations | 10 |
| Search Dimensions | 5 |
| Maximum Inertia Weight | 0.9 |
| Minimum Inertia Weight | 0.4 |
| Cognitive Coefficient | 1.5 |
| Social Coefficient | 1.5 |
| Velocity Limit | 20% of Search Range |
| Validation Folds | 2 |
| Random Seed | 42 |

### PSO Optimization Features

- Population-based hyperparameter search.
- Personal-best preservation.
- Global-best preservation.
- Adaptive inertia weight.
- Cognitive and social learning.
- Velocity restriction.
- Search boundary handling.
- Automated convergence tracking.

---

## ANN Hyperparameter Search Space

Both AIS and PSO optimize the following ANN hyperparameters.

| Hyperparameter | Minimum | Maximum |
|---|---:|---:|
| Hidden Layer 1 Neurons | 4 | 24 |
| Hidden Layer 2 Neurons | 2 | 12 |
| Learning Rate | 0.0001 | 0.01 |
| L2 Regularization | 0.0001 | 0.1 |
| Training Epochs | 30 | 120 |

The optimization objective is to minimize validation RMSE using chronological cross-validation.

The final testing partition is excluded from the hyperparameter optimization process.

---

## AIS vs PSO Comparison

| Feature | AIS | PSO |
|---|---|---|
| Inspiration | Biological immune system | Collective swarm behavior |
| Candidate Solution | Antibody | Particle |
| Search Mechanism | Cloning and hypermutation | Velocity and position updates |
| Memory Mechanism | Memory cells | Personal and global best |
| Exploration | Mutation and replacement | Particle movement |
| Exploitation | High-affinity antibody selection | Attraction toward best solutions |
| Optimization Objective | Minimum RMSE | Minimum RMSE |
| Optimized Model | ANN | ANN |
| Output Prefix | ais_ | pso_ |

The project evaluates AIS and PSO independently. It does not assume that either optimization algorithm will always outperform the baseline models.

---

## Production Risk Assessment

The system classifies predicted production risks using annual production growth rates.

### Risk Classification

| Growth Rate | Risk Category | Suggested Action |
|---|---|---|
| Above 5% | Low Risk | Maintain production planning |
| 0% to 5% | Moderate Risk | Monitor production performance |
| -5% to below 0% | High Risk | Investigate production decline |
| Below -5% | Critical Risk | Review production capacity and resources |
| Undefined Growth | Undefined | Review available production information |

### Risk Classification Algorithm

```python
import numpy as np

def classify_risk(growth_rate):

    if not np.isfinite(growth_rate):
        return "Undefined"

    elif growth_rate > 5:
        return "Low Risk"

    elif growth_rate >= 0:
        return "Moderate Risk"

    elif growth_rate >= -5:
        return "High Risk"

    else:
        return "Critical Risk"
```

These risk thresholds are experimental project-defined heuristics rather than official coal industry safety or operational risk standards.

---

## Evaluation Metrics

The project uses regression evaluation metrics to assess forecasting performance.

### Mean Absolute Error (MAE)

Measures the average absolute difference between actual and predicted production.

```text
MAE = (1/n) × Σ|Actual - Predicted|
```

Lower MAE indicates better predictive performance.

### Mean Squared Error (MSE)

Measures the average squared prediction error.

```text
MSE = (1/n) × Σ(Actual - Predicted)²
```

Lower MSE indicates better performance.

### Root Mean Squared Error (RMSE)

Measures prediction error in the original target units.

```text
RMSE = √MSE
```

RMSE is the primary optimization objective for AIS and PSO.

### Coefficient of Determination (R²)

Measures the performance of the regression model relative to a mean-based reference.

```text
R² = 1 - (Residual Sum of Squares / Total Sum of Squares)
```

An R² score closer to 1 indicates better predictive performance.

Negative R² values are possible and indicate performance worse than the mean-based reference.

### Mean Absolute Percentage Error (MAPE)

Measures the average absolute percentage prediction error for nonzero actual values.

```text
MAPE = (100/n) × Σ|(Actual - Predicted) / Actual|
```

Lower MAPE indicates better forecasting performance.

### Metric Interpretation

| Metric | Preferred Value |
|---|---|
| MAE | Lower |
| MSE | Lower |
| RMSE | Lower |
| R² | Closer to 1 |
| MAPE | Lower |

**Note:** This is a regression project. The file named `accuracy_graph.png` displays R²-based model performance rather than classification accuracy.

---

## Results and Visualization

### Baseline Model Performance

![Baseline Model Performance](accuracy_graph.png)

### Baseline Correlation Heatmap

![Correlation Heatmap](heatmap.png)

### Actual vs Predicted Production

![Model Comparison](comparison_graph.png)

### Regression Evaluation Results

![Evaluation Results](result_graph.png)

### Future Coal Production Forecast

![Production Forecast](prediction_graph.png)

### AIS Model Performance

![AIS Performance](ais_accuracy_graph.png)

### AIS Optimization Convergence

![AIS Convergence](ais_convergence_graph.png)

### AIS Production Forecast

![AIS Production Forecast](ais_prediction_graph.png)

### PSO Model Performance

![PSO Performance](pso_accuracy_graph.png)

### PSO Optimization Convergence

![PSO Convergence](pso_convergence_graph.png)

### PSO Production Forecast

![PSO Production Forecast](pso_prediction_graph.png)

### Baseline vs AIS vs PSO

![Optimization Comparison](pso_optimization_comparison.png)

### Production Risk Assessment

![Production Risk Assessment](risk_graph.png)

### Performance Results

The numerical performance results are automatically generated and stored in:

- `result.csv`
- `ais_result.csv`
- `pso_result.csv`

These files contain MAE, MSE, RMSE, R², MAPE, and model ranking information.

Actual performance values depend on the dataset, training configuration, and optimization results.

---

## Model Improvement Analysis

### AIS Improvement over Baseline ANN

```text
AIS Improvement (%) =
((Baseline RMSE - AIS RMSE) / Baseline RMSE) × 100
```

### PSO Improvement over Baseline ANN

```text
PSO Improvement (%) =
((Baseline RMSE - PSO RMSE) / Baseline RMSE) × 100
```

### PSO Improvement over AIS

```text
PSO Improvement over AIS (%) =
((AIS RMSE - PSO RMSE) / AIS RMSE) × 100
```

A positive improvement percentage indicates a reduction in forecasting error.

A negative improvement percentage indicates that the optimized model performed worse than the reference model.

---

## Project Folder Structure

```text
AI-Based Coal Production Forecasting and Production Risk Assessment/
│
├── README.md
├── PRODUCTION_OF_COAL_1.xls
│
├── model.h5
├── model.pkl
├── model.json
├── config.yaml
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── result.csv
├── result_graph.png
├── prediction.csv
├── prediction_graph.png
├── training_loss_graph.png
├── risk_graph.png
├── test_predictions.csv
│
├── ais_model.h5
├── ais_model.pkl
├── ais_model.json
├── ais_config.yaml
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_result.csv
├── ais_result_graph.png
├── ais_prediction.csv
├── ais_prediction_graph.png
├── ais_convergence.csv
├── ais_convergence_graph.png
├── ais_training_loss_graph.png
├── ais_risk_graph.png
├── ais_test_predictions.csv
│
├── pso_model.h5
├── pso_model.pkl
├── pso_model.json
├── pso_config.yaml
├── pso_accuracy_graph.png
├── pso_heatmap.png
├── pso_comparison_graph.png
├── pso_result.csv
├── pso_result_graph.png
├── pso_prediction.csv
├── pso_prediction_graph.png
├── pso_convergence.csv
├── pso_convergence_graph.png
├── pso_training_loss_graph.png
├── pso_risk_graph.png
├── pso_test_predictions.csv
└── pso_optimization_comparison.png
```

---

## Generated Model Files

| File | Description |
|---|---|
| model.h5 | Baseline trained ANN |
| model.pkl | Conventional ML model and preprocessing bundle |
| model.json | Baseline ANN architecture |
| config.yaml | Baseline configuration and metrics |
| ais_model.h5 | AIS-optimized ANN |
| ais_model.pkl | ML model, ANN scalers, and AIS optimization metadata |
| ais_model.json | AIS-optimized ANN architecture |
| ais_config.yaml | AIS configuration and evaluation results |
| pso_model.h5 | PSO-optimized ANN |
| pso_model.pkl | ML model, ANN scalers, and PSO optimization metadata |
| pso_model.json | PSO-optimized ANN architecture |
| pso_config.yaml | PSO configuration and evaluation results |

The H5 files contain trained neural networks, while the PKL bundles contain preprocessing objects, conventional ML models, and supporting metadata.

---

## Installation and Setup

### Prerequisites

- Python 3.10 or another TensorFlow-compatible Python version
- Jupyter Notebook or JupyterLab
- Pip package manager
- Historical coal production dataset

### Step 1: Create a Virtual Environment

```bash
python -m venv coal_env
```

### Step 2: Activate the Virtual Environment

For Windows:

```bash
coal_env\Scripts\activate
```

For Linux or macOS:

```bash
source coal_env/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow joblib pyyaml xlrd h5py notebook
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Configure Dataset Path

```python
from pathlib import Path

OUTPUT_DIR = Path(
    r"C:\Users\sagni\Downloads\AI-Based Coal Production Forecasting and Production Risk Assessment"
)

DATA_PATH = OUTPUT_DIR / "PRODUCTION_OF_COAL_1.xls"
```

Update the path according to the location of the project on your computer.

### Step 6: Execute the Project

Run the supplied Jupyter Notebook code in the following order:

```text
1. Baseline Model Training and Serialization
2. Baseline Results and Visualization
3. AIS Optimization and Visualization
4. PSO Optimization and Visualization
```

The AIS and PSO implementations require the baseline `model.pkl` file containing the preprocessed historical dataset.

The PSO implementation optionally imports AIS test predictions when they match the current testing partition.

---

## Loading Saved Models

### Load Baseline Machine Learning Model

```python
import joblib

bundle = joblib.load("model.pkl")

model = bundle["model"]

print("Model:", bundle["model_name"])
print("Features:", bundle["features"])
```

### Load Baseline ANN

```python
from tensorflow.keras.models import load_model

model = load_model(
    "model.h5",
    compile=False
)

model.summary()
```

### Load AIS-Optimized ANN

```python
from tensorflow.keras.models import load_model

ais_model = load_model(
    "ais_model.h5",
    compile=False
)

ais_model.summary()
```

### Load PSO-Optimized ANN

```python
from tensorflow.keras.models import load_model

pso_model = load_model(
    "pso_model.h5",
    compile=False
)

pso_model.summary()
```

Only load PKL files from trusted sources because deserialization can execute arbitrary code.

---

## Predicting Future Coal Production

The following example loads the trained PSO model and its corresponding preprocessing objects to forecast production for the next five financial years.

```python
import joblib
import pandas as pd
import numpy as np

from tensorflow.keras.models import load_model

bundle = joblib.load("pso_model.pkl")

model = load_model(
    "pso_model.h5",
    compile=False
)

x_scaler = bundle["ann_x_scaler"]
y_scaler = bundle["ann_y_scaler"]

features = bundle["features"]

last_year = bundle["last_year"]
previous_production = bundle["last_production"]

results = []

for year in range(last_year + 1, last_year + 6):

    input_data = pd.DataFrame({
        "year": [year],
        "lag_1": [previous_production]
    })

    input_data = input_data[features]

    scaled_input = x_scaler.transform(input_data)

    prediction = model.predict(
        scaled_input,
        verbose=0
    )

    predicted_production = float(
        y_scaler.inverse_transform(prediction)[0, 0]
    )

    predicted_production = max(
        0.0,
        predicted_production
    )

    if previous_production > 0:

        growth_rate = (
            (predicted_production - previous_production)
            / previous_production
        ) * 100

    else:

        growth_rate = np.nan

    if not np.isfinite(growth_rate):
        risk = "Undefined"

    elif growth_rate > 5:
        risk = "Low Risk"

    elif growth_rate >= 0:
        risk = "Moderate Risk"

    elif growth_rate >= -5:
        risk = "High Risk"

    else:
        risk = "Critical Risk"

    results.append({
        "Year": year,
        "Predicted_Production": predicted_production,
        "Growth_Rate_Percentage": growth_rate,
        "Risk_Level": risk
    })

    previous_production = predicted_production

prediction_df = pd.DataFrame(results)

print(prediction_df)
```

The same prediction approach can be used for AIS by loading `ais_model.h5` and `ais_model.pkl`.

---

## Prediction Output Format

The generated prediction CSV files contain information such as:

| Column | Description |
|---|---|
| Year | Starting year of the predicted financial year |
| Financial_Year | Formatted financial year |
| Previous_Production | Previous actual or predicted production |
| Predicted_Production | Forecasted coal production |
| Production_Change | Predicted absolute production change |
| Growth_Rate_Percentage | Predicted annual growth percentage |
| Risk_Level | Assigned production risk category |
| Recommendation | Suggested production planning action |
| Model | Forecasting model used |

---

## Key Features

- Automated Excel dataset preprocessing.
- Historical coal production analysis.
- Financial-year identification.
- Lag-based time series forecasting.
- Multiple machine learning algorithms.
- Artificial Neural Network implementation.
- Artificial Immune System optimization.
- Particle Swarm Optimization.
- Chronological cross-validation.
- Holdout model evaluation.
- Recursive five-year forecasting.
- Production growth analysis.
- Automated risk classification.
- Correlation heatmap generation.
- Model convergence visualization.
- Performance comparison graphs.
- Automated CSV report generation.
- Model serialization in H5, PKL, JSON, and YAML formats.
- Separate baseline, AIS, and PSO output files.
- Reproducible experimental configurations.

---

## Applications

### Coal Mining Industry

- Historical production monitoring.
- Production trend analysis.
- Preliminary production forecasting.
- Production decline identification.

### Energy Sector

- Energy resource planning.
- Coal supply trend analysis.
- Preliminary supply forecasting.
- Energy production research.

### Government and Policy Research

- Historical resource production analysis.
- Industrial growth monitoring.
- Data-driven policy research.
- Long-term resource planning studies.

### Industrial Resource Management

- Production capacity planning.
- Resource allocation research.
- Operational performance monitoring.
- Supply planning.

### Academic Research

- Bio-inspired optimization research.
- Comparative machine learning studies.
- Time series forecasting research.
- Neural network hyperparameter optimization.
- Intelligent energy management systems.

---

## Advantages

- Integrates conventional and bio-inspired machine learning approaches.
- Provides automated model performance comparison.
- Preserves chronological ordering during evaluation.
- Supports reproducible optimization experiments.
- Generates interpretable production growth categories.
- Provides reusable trained model files.
- Generates visual and numerical reports.
- Supports comparative analysis of AIS and PSO.
- Uses configurable optimization parameters.
- Can be extended to other mineral and energy production datasets.

---

## Limitations

- The historical dataset contains a limited number of annual observations.
- Small datasets can lead to unstable evaluation metrics and neural network overfitting.
- Forecasting performance depends on historical data quality.
- AIS and PSO do not guarantee improved holdout performance.
- Recursive forecasting can accumulate prediction errors.
- One-step holdout performance does not establish five-year forecasting reliability.
- External factors such as government policies, coal prices, industrial demand, weather, and mining disruptions are not explicitly modeled.
- Production risk categories are heuristic and are not independently validated.
- The system does not currently provide calibrated prediction intervals.
- The dataset may contain provisional production figures.
- Forecasts begin after the last available historical year and do not necessarily represent present-day production.
- AIS and PSO experiments use different search procedures and computational budgets.
- Additional datasets and repeated experiments are required before operational deployment.

---

## Future Enhancements

- Integration of updated coal production datasets.
- Development of LSTM-based forecasting models.
- Implementation of GRU neural networks.
- Transformer-based time series forecasting.
- Integration of ARIMA and SARIMA models.
- Integration of XGBoost and LightGBM.
- Development of a hybrid AIS-PSO optimization framework.
- Multi-objective optimization.
- Production uncertainty quantification.
- Prediction interval estimation.
- Explainable AI using SHAP.
- Integration of coal market price information.
- Integration of industrial demand indicators.
- State-wise and district-wise production forecasting.
- Mine-level production risk assessment.
- Real-time production monitoring.
- Streamlit-based interactive dashboard.
- REST API development using Flask or FastAPI.
- Docker-based deployment.
- Cloud-based model hosting.
- Automated model retraining.
- Integration with energy resource management platforms.

---

## Research Contribution

The project investigates the application of Artificial Immune Systems and Particle Swarm Optimization to neural network-based coal production forecasting.

The experimental framework provides:

- A comparison between conventional regression and neural network models.
- Independent AIS and PSO hyperparameter optimization pipelines.
- Chronological validation for historical production forecasting.
- A growth-based production risk assessment mechanism.
- Reproducible model serialization and evaluation.
- Comparative optimization convergence analysis.
- Automated generation of forecasting reports and visualizations.

The framework can serve as a foundation for further research into intelligent mineral production forecasting, bio-inspired optimization, and energy resource management.

Any claims of improved performance or research novelty should be supported by the generated experimental results and comparisons with existing literature.

---

## Proposed Research Paper Title

**An Intelligent Artificial Immune System and Particle Swarm Optimization-Based Machine Learning Framework for Coal Production Forecasting and Production Risk Assessment**

---

## Conclusion

The AI-Based Coal Production Forecasting and Production Risk Assessment project presents a machine learning framework for analyzing historical coal production and estimating future production trends.

By integrating conventional machine learning, Artificial Neural Networks, Artificial Immune Systems, and Particle Swarm Optimization, the project enables comparative investigation of different forecasting and hyperparameter optimization techniques.

The production risk assessment module provides an experimental mechanism for identifying potential production decline based on forecasted annual growth rates.

The generated models, evaluation reports, prediction files, and visualizations provide a foundation for further research in intelligent energy resource management and industrial production forecasting.

---

## References

1. Kennedy, J., and Eberhart, R. (1995). Particle Swarm Optimization. Proceedings of the IEEE International Conference on Neural Networks.

2. De Castro, L. N., and Von Zuben, F. J. (2002). Learning and Optimization Using the Clonal Selection Principle. IEEE Transactions on Evolutionary Computation.

3. Breiman, L. (2001). Random Forests. Machine Learning.

4. Friedman, J. H. (2001). Greedy Function Approximation: A Gradient Boosting Machine. The Annals of Statistics.

5. Kingma, D. P., and Ba, J. (2015). Adam: A Method for Stochastic Optimization. International Conference on Learning Representations.

6. Scikit-learn Documentation: https://scikit-learn.org/

7. TensorFlow Documentation: https://www.tensorflow.org/

8. Pandas Documentation: https://pandas.pydata.org/

9. NumPy Documentation: https://numpy.org/

10. Matplotlib Documentation: https://matplotlib.org/

---

## Author

**Sagnik Patra**

Assistant Professor  
Department of Computer Science and Engineering  
KIET Group of Institutions, Ghaziabad, India

### Research Interests

- Artificial Intelligence
- Machine Learning
- Deep Learning
- Artificial Immune Systems
- Particle Swarm Optimization
- Bio-Inspired Computing
- Time Series Forecasting
- Intelligent Resource Management
- Data Science
- Energy Production Analytics

---

## License

This project is intended for academic, educational, and research purposes.

Dataset usage and redistribution are subject to the original dataset provider's licensing terms.

---

## Disclaimer

This project is developed for educational and experimental research purposes.

The forecasting results and production risk classifications should not be considered guaranteed production estimates, official industrial risk assessments, or substitutes for professional mining and energy-sector analysis.

---

## Keywords

Artificial Intelligence, Machine Learning, Deep Learning, Coal Production, Coal Mining, Energy Forecasting, Production Risk Assessment, Artificial Neural Network, Artificial Immune System, AIS, Clonal Selection Algorithm, Particle Swarm Optimization, PSO, Bio-Inspired Optimization, Time Series Forecasting, Regression Analysis, Predictive Analytics, Energy Resource Management.

---

## Support

If you find this project useful for academic research, machine learning experimentation, or energy production analysis, consider giving the repository a star.

**Developed for intelligent forecasting, bio-inspired optimization, and sustainable resource management research.**
