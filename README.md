# Customer Segmentation & Service Tier Optimization Dashboard


A Streamlit decision-support dashboard for exploring customer segmentation and choosing an appropriate number of service tiers. The app uses precomputed hierarchical-clustering results for 440 wholesale customers and demonstrates the tradeoff between tailoring value and the cost of operating more tiers.

## Features

- Compare 2–8 customer tiers interactively.
- View cluster fit, silhouette score, tier size, borderline client count, and annual spend profiles.
- Explore median annual spend and HoReCa mix for each tier.
- Adjust the cost per tier and expected tailoring uplift.
- Estimate the value and net value of different numbers of tiers.
- Classify a new customer based on six spending categories and flag borderline assignments.

## Data

`model.json` contains precomputed results for 440 clients, including:

- Hierarchical-clustering centers for 2–8 tiers
- Tier names and sizes
- Median annual spending across six product categories
- HoReCa shares
- Fit, silhouette, and borderline-client metrics
- Dataset totals and log-normalization parameters

The customer categories are:

- Fresh
- Milk
- Grocery
- Frozen
- Detergents and paper
- Delicatessen

## Requirements

- Python 3.9 or later
- pip

The Python dependencies are:

- Streamlit
- NumPy
- pandas

## Installation

```bash
git clone https://github.com/GadeshanaKoushik/FTBA.git
cd FTBA
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

On Windows, activate the virtual environment with:

```powershell
.venv\Scripts\activate
```

## Run the app

From the project directory:

```bash
streamlit run app.py
```

Streamlit normally opens the dashboard automatically at `http://localhost:8501`.

## How to use it

1. Use the sidebar to select the number of service tiers, the annual cost of one tier, and the expected uplift from perfect service tailoring.
2. Review the model metrics and median spending profile for the selected tier count.
3. Compare the value, cost, and net value of 2–8 tiers in the business-outcome chart.
4. Enter annual spending for a new client across the six categories.
5. Review the nearest tier and any warning if the client is close to another tier.

## Methodology

The app applies log transformation and standardization before comparing a new client's spending vector with precomputed cluster centers.

The value calculation is:

```text
Value from tailoring = uplift × total customer spend × fit
Net value = value from tailoring − (number of tiers × cost per tier)
```

The displayed value and net-value results are planning assumptions, not measured outcomes. The uplift and cost inputs should be replaced or calibrated with organization-specific estimates before using the dashboard for a real investment decision.

## Project structure

```text
.
├── app.py           # Streamlit dashboard and classification logic
├── model.json       # Precomputed segmentation and metric data
├── requirements.txt # Python dependencies
└── README.md
```

## Notes

- `model.json` must remain in the same directory as `app.py`.
- The app is designed for local use and interactive exploration.
- New-client classification assigns the nearest precomputed cluster; it does not retrain the segmentation model.
