# Healthcare Appointment & No-Show Prediction

**DEPI Graduation Project · Track: Data Science**

A data science project that finds out **which hospital appointments are likely to be missed**, so clinics can send reminders to the right patients. It covers the full pipeline: a SQL database, exploratory analysis, a machine learning model, and an interactive dashboard packaged with Docker.

> About 1 in 5 booked appointments is missed (20.19%). Each missed slot wastes staff time and delays care for someone else.

## Highlights

- **Data:** 110,521 appointments, 62,298 patients and 81 neighbourhoods from Vitória, Brazil (April to June 2016). Source: Kaggle, *Medical Appointment No Shows*.
- **Main finding:** waiting time drives no-shows. Same-day bookings are missed 4.7% of the time; bookings made 31+ days ahead, 33.0%.
- **Model:** Gradient Boosting, test ROC-AUC **0.745**, finds **79%** of no-shows. It gives each appointment a risk level: Low, Medium or High.
- **Dashboard:** 5 tabs, 3 filters and a live prediction tool.
- **Deployment:** one command with Docker.
- **Testing:** 22 test cases pass, with 11 data checks and 19 browser checks automated.

## Features

| Part | What it does |
|---|---|
| **SQL database** | 3NF SQLite database (patients, appointments, locations, appointment types), a reporting view, 15 analysis queries, a table that keeps rejected rows with the reason |
| **EDA** | Cleaning and visual analysis: no-show rate by age, waiting time, neighbourhood, gender and health factors |
| **Machine learning** | 5 models compared, patient-level train/test split, leak-safe history features, calibrated probabilities, risk bands, permutation importance |
| **Dashboard** | Overview, Patients & appointments, Geography, EDA insights and Prediction tabs. Filters by date, neighbourhood and appointment type |
| **Prediction tool** | Enter age, waiting days and appointment history to get a probability and a risk level |
| **Docker** | `docker compose up --build` runs the whole dashboard, with the database and model inside the image |

## Results

| Lead time | Appointments | No-show rate |
|---|---|---|
| Same-day | 38,562 | 4.65% |
| 1 to 7 days | 32,185 | 24.15% |
| 8 to 30 days | 29,396 | 31.72% |
| 31+ days | 10,378 | 33.00% |

| Model | Test ROC-AUC |
|---|---|
| **Gradient Boosting (final)** | **0.745** |
| Random Forest | 0.739 |
| Logistic Regression | 0.732 |
| Decision Tree | 0.732 |
| KNN | 0.729 |

Final model at threshold 0.234: recall 79.2%, precision 32.5%, F1 0.461. Accuracy is 62.1% because the model is tuned to catch no-shows; always guessing "attended" would score 79.5% but catch none.

| Risk level | Test appointments | Actual no-show rate |
|---|---|---|
| Low (below 20%) | 10,934 | 8.3% |
| Medium (20 to 40%) | 9,336 | 30.2% |
| High (40% and above) | 1,810 | 43.5% |

## How it works

```
Raw CSV ─► Clean & load (SQL) ─► SQLite database ─┐
   │                                              ├─► Dash dashboard (in Docker)
   └─► EDA notebook ─► ML notebook ─► Model file ─┘
```

## Project structure

```
├── README.md                  this file
├── SETUP.md                   how to run every part
├── 01_sql_database/           schema, build script, 15 queries, ERD, data dictionary, the .db file
├── 02_eda/                    EDA notebook and the cleaned CSV
├── 03_machine_learning/       ML notebook, saved model, metrics, report
├── 04_dashboard/              Dash app, tests, Dockerfile, docker-compose.yml
└── docs/                      report, test plan, user manual, technical documentation, UML diagrams, presentation
```

## Quick start

```bash
cd 04_dashboard
docker compose up --build
```
Then open **http://localhost:8050**. Without Docker (Python 3.12 or newer): `pip install -r requirements.txt` then `python app.py`. See [SETUP.md](SETUP.md) for the notebooks, the database and the tests.

## Technologies

Python · SQLite · SQL · Pandas · NumPy · scikit-learn · Plotly · Dash · gunicorn · Docker · Jupyter

## Team

| Member | Role | Main work |
|---|---|---|
| [Name] | Data & SQL | Database design, build script, SQL queries, ERD and data flow diagrams, UML |
| [Name] | EDA | Data cleaning and visual analysis |
| [Name] | Machine learning | Feature engineering, model training and evaluation |
| [Name] | Dashboard | Dashboard, tests, Docker deployment |

## Limitations

- The model ranks risk well but is moderate for single cases (AUC 0.745, precision about 32%).
- The data covers about six weeks in one city, so results may not transfer elsewhere.
- Appointment types are derived from lead time; the source data has no such field.
- There is no cost data, so no savings are claimed. There are no coordinates, so there is no map.
- The risk score should be used to offer reminders and help, never to deny care.

## Future work

- Test reminder strategies on the High-risk group and measure the effect.
- Add clinic, doctor and specialty data if available.
- Serve the model through an API and retrain it on a schedule.

## Data source

Kaggle: [Medical Appointment No Shows](https://www.kaggle.com/datasets/joniarroba/noshowappointments). Please follow the dataset's terms on its Kaggle page.
