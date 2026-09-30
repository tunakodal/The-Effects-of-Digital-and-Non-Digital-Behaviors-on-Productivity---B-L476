# The Effects of Digital and Non-Digital Behaviors on Productivity

BIL476 Data Mining course project. The project studies how digital habits (social media time, notifications, screen time before sleep, focus apps) and non-digital behaviors (sleep, breaks, coffee, stress, burnout) relate to work productivity, and compares self-reported productivity with measured productivity.

## Repository Structure

```
.
├── datasets/    five stages of the dataset
├── notebooks/   analysis notebooks, numbered in the order they were written
├── docs/        final project report and presentation (PDF)
└── README.md
```

## Dataset

A tabular dataset of about 30,000 records with demographic fields (age, gender, job type), digital usage fields, lifestyle fields, and two targets: `perceived_productivity_score` and `actual_productivity_score`. It is provided in five stages, each produced from the previous one:

| File | Description |
| --- | --- |
| `social_media_vs_productivity.csv` | Original raw data |
| `social_media_vs_productivity_2.csv` | After initial cleaning |
| `social_media_vs_productivity_3.csv` | After removing problematic records (about 27,600 rows) |
| `social_media_vs_productivity_4.csv` | With engineered features added |
| `social_media_vs_productivity_5.csv` | Scaled and encoded, ready for modeling |

## Notebooks

| Notebook | Content |
| --- | --- |
| `01_Exploratory_Data_Analysis.ipynb` | Dataset overview, descriptive statistics, feature assessment and visualization, data quality evaluation |
| `02_Behavioral_Pattern_Analysis.ipynb` | Perception gaps between perceived and actual productivity, effect of digital habits, combined effect of psychological balance factors, job satisfaction versus real productivity, differences across demographic groups |
| `03_Predictive_Models.ipynb` | Baseline and optimized models for predicting the actual productivity score, with SHAP and Gini importance analysis for XGBoost |

## Usage

The notebooks use Python with pandas, numpy, scikit-learn, xgboost, shap, matplotlib and seaborn.

- Notebook 01 reads data from the datasets folder using relative paths and runs as is from the `notebooks/` folder.
- Notebooks 02 and 03 were written for Google Colab and read their CSV file from `/content`. Upload the matching file (stage 4 for notebook 02, stage 5 for notebook 03) or adjust the path before running locally.

## Documentation

- [Project report](docs/BIL476_Data_Mining_Project_Report.pdf)
- [Project presentation](docs/BIL476_Project_Presentation.pdf)
