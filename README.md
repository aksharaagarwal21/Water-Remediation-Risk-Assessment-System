# Water Remediation Risk Assessment System

A tool for assessing health risks at contaminated water sites, from contaminant spread to human exposure and risk levels.

## Features

- Manage contaminated sites, contaminants and water samples
- Contaminant transport modelling with the 1D advection-dispersion equation (Ogata-Banks solution) and a 2D plume simulation
- Exposure analysis: average daily dose by pathway and receptor, using EPA-style exposure parameters
- Risk assessment: hazard quotient, hazard index and cancer risk, with a risk level for each assessment
- Dashboard and reports

## Tech stack

Python · Flask · SQLAlchemy · SQLite · NumPy · HTML, CSS and JavaScript

## Run locally

```bash
pip install -r requirements.txt
python app.py
```

Open http://localhost:5000. The SQLite database is created and filled with sample data on first run.
