# OS4P Green Sentinel: Smart Surveillance Security Sentinel

OS4P is an autonomous outpost platform that replaces manned maritime patrol vessels with smart, sustainable sentinel systems. This dashboard helps visualize CO₂ savings, financial metrics, and innovation fund scoring for OS4P deployments.

## Features

- **CO₂ Emissions Calculator** – Compare manned vs. autonomous outpost emissions and compute annual/lifetime GHG avoidance.
- **Financial Modelling** – Calculate CAPEX, OPEX, debt service, monthly fees per outpost, and grant coverage (Innovation Fund).
- **Innovation Fund Scoring** – Automatically scores projects based on the INNOVFUND-2024-NZT-PILOTS cost-efficiency criteria.
- **Interactive Dashboard** – Built with Streamlit; includes charts, sensitivity analysis, and PDF report generation.

## Getting Started

### Prerequisites

- Python 3.9+
- pip

### Installation

```bash
pip install -r requirements.txt
```

### Running the Dashboard

```bash
streamlit run OS4P_dashboard.py
```

The app will open at `http://localhost:8501`.

## Project Structure

```
OS4P/
├── OS4P_dashboard.py       # Main Streamlit dashboard application
├── templates/
│   └── index.html          # Web calculator UI (Flask)
├── requirements.txt        # Python dependencies
├── Financial_Model.xlsx    # Reference financial model spreadsheet
├── OS4P-The Island.png     # Project imagery
├── OS4P.mp4                # Intro video
└── .devcontainer/          # GitHub Codespaces configuration
```

## License

All rights reserved. © OS4P
