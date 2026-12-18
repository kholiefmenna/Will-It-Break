# Will It Break? — Industrial Machine Predictive Maintenance

An interactive AI-powered dashboard that helps monitor industrial machines, estimate the risk of failure within the next 24 hours, predict the likely failure type, and estimate each machine's Remaining Useful Life (RUL). Built with Python and Streamlit as part of the Samsung Innovation Campus (SIC - AI803) project.

## Project Overview

Unexpected machine failures can lead to production downtime, costly repairs, and safety risks. **Will It Break?** uses machine telemetry and machine-learning models to support condition monitoring and predictive maintenance.

The application accepts individual machine readings or a CSV containing multiple machine records. It then produces predictions and maintenance guidance through an interactive dashboard.

## Main Features

### 1. Individual Machine Diagnosis
- Enter machine details and sensor readings, including vibration, motor temperature, phase current, pressure, RPM, and time since maintenance.
- Use ready-made diagnostic scenarios to explore different machine conditions.
- View the predicted probability of failure within 24 hours.
- Estimate Remaining Useful Life (RUL) in hours.
- Identify the most likely failure category.
- Review a risk status and suggested maintenance actions.

### 2. Fleet Monitoring
- Upload a CSV file for batch diagnosis, or load the sample fleet records.
- Review fleet-level indicators, including critical alerts, warnings, and average predicted RUL.
- Filter machine results by risk status.
- Export the prediction results as a CSV report.

### 3. Model Performance and MLflow Snapshot
The project includes three trained machine-learning models:

| Model | Task | Algorithm |
|---|---|---|
| Failure Risk Model | Binary classification: failure within 24 hours | XGBoost |
| Failure Type Model | Multi-class classification | XGBoost |
| Remaining Useful Life Model | Regression: estimated remaining hours | Random Forest |

The dashboard also displays experiment and model-performance information from the included `mlflow.db` snapshot. The application loads the portable model artifacts from the `models/` directory for inference; it does not require a live MLflow server to make predictions.

## Technology Stack

- **Python** — application and model-service logic
- **Streamlit** — interactive web dashboard
- **Pandas & NumPy** — data handling and feature preparation
- **Scikit-learn & XGBoost** — machine-learning models
- **Joblib** — loading serialized model artifacts
- **Plotly** — interactive charts and visualizations
- **MLflow / SQLite** — experiment tracking snapshot and model-performance information

## Repository Structure

```text
Will-It-Break-main/
├── app.py                         # Streamlit dashboard
├── model_service.py               # Feature preparation and model inference
├── requirements.txt               # Python dependencies
├── predictive_maintenance_v3.csv  # Included predictive-maintenance dataset
├── mlflow.db                      # MLflow tracking database snapshot
├── models/
│   ├── binary_model.joblib        # 24-hour failure-risk classifier
│   ├── multiclass_model.joblib    # Failure-type classifier
│   ├── rul_model.joblib.part1     # Part 1 of the RUL model artifact
│   ├── rul_model.joblib.part2     # Part 2 of the RUL model artifact
│   └── rul_model.joblib.part3     # Part 3 of the RUL model artifact
└── README_GUI.md                  # Additional GUI notes
```

The RUL model is stored in numbered parts to make the artifact easier to host in a Git repository. **Keep all parts together and retain their filenames**: `model_service.py` reads and joins them in memory when loading the model.

## Getting Started

### Prerequisites
- Python installed
- Git (if you are cloning the repository)
- Internet access for installing the Python packages

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd Will-It-Break-main
```

Replace `<YOUR_REPOSITORY_URL>` with the HTTPS or SSH URL of your GitHub repository.

### 2. Create and Activate a Virtual Environment (Recommended)

**Windows PowerShell:**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Run the Dashboard

From the project root directory:

```bash
python -m streamlit run app.py
```

Streamlit will print a local URL, usually:

```text
http://localhost:8501
```

Open that address in your browser.

## Input Data

For batch predictions, upload a CSV containing machine records. The model service uses the following core input fields (column names are case-sensitive):

- `machine_id`
- `machine_type`
- `operating_mode`
- `vibration_rms`
- `temperature_motor`
- `current_phase_avg`
- `pressure_level`
- `rpm`
- `hours_since_maintenance`
- `ambient_temp`

The service supplies defaults for several missing core columns and derives change/rolling features when they are not provided. For meaningful predictions, use data with the same units, conventions, and general characteristics as the data used to train the models.

## Prediction Outputs

- **Failure probability:** estimated probability of failure within 24 hours.
- **RUL:** estimated remaining useful life, expressed in hours.
- **Predicted failure type:** one of the model's failure categories (bearing, electrical, hydraulic, motor overheat, or none).
- **Risk status:** dashboard category based on the predicted failure probability and RUL.
- **Maintenance recommendations:** suggested actions associated with the predicted risk and failure category.

> **Important:** This project is an educational predictive-maintenance prototype. Model outputs are estimates, not guarantees. They should not replace qualified engineering assessment, manufacturer guidance, or established industrial safety procedures.

## Team

**Team 13 — Samsung Innovation Campus (SIC - AI803)**

- Menna Kholief
- Omar Elbeltagy
- Marwa Mahmoud
- Mariam Ramy

## Acknowledgment

Developed as a team project during the Samsung Innovation Campus AI program.

---

If you find this project useful, consider giving the repository a ⭐.
