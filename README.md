# Investigating Netflix Movies and Guest Stars in The Office

Clean rebuild of the original exploratory data analysis project.

## Goal

Analyze a Netflix titles dataset to answer a focused question such as:
- how many movies were released in the 1990s
- which short action movies stand out
- how guest-star patterns from The Office can be merged or explored in a follow-up dataset

## Project Structure

```text
Investigating-Netflix-Movies-and-Guest-Stars-in-The-Office-rebuild/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   └── 01_investigating_netflix_and_office.ipynb
└── outputs/
```

## Dataset

Place your source file in `data/raw/`.

Recommended filename:
- `netflix_data.csv`

If you later recover a second dataset for The Office guest stars, place it in `data/raw/` as well, for example:
- `the_office_guest_stars.csv`

## Setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Run

Open the notebook in `notebooks/01_investigating_netflix_and_office.ipynb` and update the input file path if needed.

## Current Results (with `netflix_data.csv`)

- Movies released in the 1990s: **241**
- Short action movies under 90 minutes: **10**

Generated artifacts:
- `outputs/summary_metrics.csv`
- `outputs/short_action_movies.csv`

## Notes

This rebuild is a clean starting point. It does not include the original lost notebook or dataset.
