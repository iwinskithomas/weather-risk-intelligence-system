# Weather Risk Intelligence System (Michigan Utility Portfolio Project)

A portfolio-ready meteorological analytics project designed to simulate how a utility company can translate weather data into outage-risk guidance for operations teams.

## Why this project matters
Utilities such as Consumers Energy care about:
- high wind risk
- extreme cold
- heavy precipitation
- lightning potential
- compound storm impacts
- operational decision support

This project turns meteorological inputs into:
- regional outage risk scores
- operational alerting
- summary tables
- visual charts
- a simple dashboard

## Project Features
- Michigan-focused regional weather intelligence
- Rule-based outage risk model
- Automated alert generation
- Chart and CSV output
- Streamlit dashboard for decision support
- Modular Python architecture

## Folder Structure
```bash
weather-risk-intelligence-system/
│
├── data/
│   ├── raw/
│   └── processed/
├── outputs/
│   ├── charts/
│   ├── tables/
│   └── alerts/
├── src/
│   ├── config.py
│   ├── ingest.py
│   ├── process.py
│   ├── features.py
│   ├── outage_model.py
│   ├── alerts.py
│   └── visualize.py
├── dashboards/
│   └── streamlit_app.py
├── run_pipeline.py
├── requirements.txt
└── README.md
