# Data Engineering Projects

Hands-on data engineering and AI coursework in Python: an **ETL pipeline** on 10 years of hourly weather data, a **REST API for data ingestion** built with Flask, **CSV, JSON and web API** processing, and a **neural network** built from scratch.

![Daily average temperature and humidity, 2006–2016](images/etl_daily_averages.png)
*Output of the ETL pipeline: daily average temperature and humidity over about 96,000 hourly records (2006–2016).*

## Skills demonstrated

| Area | What was done |
|---|---|
| **ETL / data pipelines** | Extract, transform and load raw weather data into clean, aggregated CSV outputs |
| **Data cleaning** | Missing values, physically impossible readings and duplicate rows |
| **Feature engineering** | Wind-strength categories (Beaufort-style) built from raw wind speed |
| **Aggregation** | Daily and monthly averages, monthly statistics, monthly mode of precipitation type |
| **APIs** | A REST API built in Flask, and a client that sends data to it with `requests` |
| **Data formats** | CSV, JSON, and JSON from a web API |
| **Machine learning** | A neuron, a layer and a two-layer MLP in NumPy, then a Keras MNIST classifier (about 97.7% test accuracy) |
| **Visualisation** | Time-series charts with Matplotlib and Seaborn |

## Projects

| # | Project | Folder |
|---|---|---|
| 1 | Weather ETL pipeline | [`01-weather-etl-pipeline`](01-weather-etl-pipeline) |
| 2 | Flask data-ingestion API | [`02-flask-data-ingestion-api`](02-flask-data-ingestion-api) |
| 3 | CSV, JSON and API processing | [`03-csv-json-api-processing`](03-csv-json-api-processing) |
| 4 | MLP neural network | [`04-mlp-neural-network`](04-mlp-neural-network) |

---

### 1. Weather ETL pipeline

**Notebook:** [`weather_etl_pipeline.ipynb`](01-weather-etl-pipeline/weather_etl_pipeline.ipynb) · [HTML export](01-weather-etl-pipeline/weather_etl_pipeline.html)

A full **Extract → Transform → Load** pipeline on an hourly weather history dataset covering about 96,000 records from 2006 to 2016.

| Stage | Steps |
|---|---|
| **Extract** | Load the raw CSV and parse timestamps to UTC datetimes |
| **Transform** | Find missing values (517 missing precipitation types) and drop them · remove temperatures below absolute zero · remove duplicate rows · add a **Wind Strength** category from *Calm* to *Violent Storm* · calculate daily averages, monthly averages (133 months), monthly statistics and the monthly mode of precipitation type |
| **Load** | Save the cleaned dataset and the monthly averages to CSV |

### 2. Flask data-ingestion API

**Notebooks:** [`flask_api_server.ipynb`](02-flask-data-ingestion-api/flask_api_server.ipynb) · [`flask_api_client.ipynb`](02-flask-data-ingestion-api/flask_api_client.ipynb)

An in-memory **REST API** that simulates a bookshop's inventory.

| Method | Endpoint | Action |
|---|---|---|
| `POST` | `/sell/` | Add a book (`title`, `author`, `year_of_publication`) and return its ID |
| `GET` | `/list/` | List all books in the inventory |
| `GET` | `/purchase/<book_id>` | Buy a book, which removes it from the inventory |

The client sends **100 randomly generated books** to the API and prints each response. Start the server first so it is listening on `http://localhost:5000`, then run the client.

### 3. CSV, JSON and API processing

**Notebook:** [`csv_json_api_processing.ipynb`](03-csv-json-api-processing/csv_json_api_processing.ipynb)

- Navigate and list directories with `os`
- Read a semicolon-separated **CSV** of grades and calculate averages
- Parse a **JSON** file of sensor measurements and count the readings for a given sensor
- Fetch **JSON from a web API** with `requests`, then explore its structure and count completed tasks

### 4. MLP neural network

**Notebook:** [`mlp_from_scratch_and_mnist.ipynb`](04-mlp-neural-network/mlp_from_scratch_and_mnist.ipynb)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rislam21/data-engineering-projects/blob/main/04-mlp-neural-network/mlp_from_scratch_and_mnist.ipynb)

<img src="images/mnist_prediction.png" width="220" align="right" alt="MNIST digit correctly predicted as 0">

1. A **single neuron** with sigmoid activation in NumPy
2. A **layer** of neurons (weights matrix and bias vector)
3. A **two-layer MLP** made by stacking layers
4. An **MNIST digit classifier** in TensorFlow/Keras (dense hidden layer with ReLU, Adam optimiser), reaching about **97.7% test accuracy**

<br clear="right"/>

---

## How to run

```bash
git clone https://github.com/rislam21/data-engineering-projects.git
cd data-engineering-projects
pip install -r requirements.txt
jupyter notebook
```

### Data files

The input datasets are not included in this repository. Put each file in the same folder as the notebook that uses it:

| File | Folder |
|---|---|
| `weatherHistory.csv` (hourly weather history dataset, available on Kaggle) | `01-weather-etl-pipeline` |
| `grades.csv`, `weather-data.json` | `03-csv-json-api-processing` |

MNIST downloads automatically through Keras.

**Note:** the CSV/JSON notebook changes into a local Windows folder in its second cell. Change that path to your own folder, or skip the cell.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Flask · requests · TensorFlow/Keras · Jupyter
