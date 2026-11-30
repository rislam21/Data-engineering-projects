# Data Engineering – Course Projects and Exercises

Python notebooks from data engineering and AI coursework: an ETL pipeline, a small REST API built with Flask, work with CSV and JSON data, and a neural-network (MLP) exercise.

## Contents

| Project | Notebook | What it shows |
|---|---|---|
| Weather ETL pipeline | [`Data_Engineering_ETL_Pipeline_Project.ipynb`](Data_Engineering_ETL_Pipeline_Project.ipynb) · [HTML version](Data%20Engineering%20ETL%20Pipeline%20Project%201.html) | Extract, transform and load of hourly weather data with pandas |
| Flask book-inventory API | [`Flask interface for ingesting data 1st part.ipynb`](Flask%20interface%20for%20ingesting%20data%201st%20part.ipynb) · [`2nd part`](Flask%20interface%20for%20ingesting%20data%202nd%20part.ipynb) | REST API for ingesting data, plus a client that sends data to it |
| Working with data files and APIs | [`Assignment 2 Big data.ipynb`](Assignment%202%20Big%20data.ipynb) | Reading CSV and JSON files and exploring JSON from a web API |
| Multilayer perceptron (MLP) | [`MLP_ClassExercise_12092024__(1).ipynb`](MLP_ClassExercise_12092024__%281%29.ipynb) | Neurons and layers from scratch in NumPy, then an MNIST classifier in Keras |

---

## 1. Weather ETL pipeline

A complete **Extract → Transform → Load** pipeline on an hourly weather history dataset (`weatherHistory.csv`).

**Extract**
- Load the raw CSV and parse the `Formatted Date` column to UTC datetimes

**Transform**
- Daily averages of temperature and humidity
- Monthly mode of precipitation type
- Handle missing values and remove physically impossible readings (temperature below absolute zero)
- Detect and remove duplicate rows
- New feature: **Wind Strength**, which groups wind speed into categories from *Calm* to *Violent Storm* (Beaufort-style scale)
- Monthly averages and additional monthly statistics

**Load**
- Write the cleaned data and aggregated results to CSV files

**Visualisation:** line charts of daily temperature and humidity over time (Matplotlib and Seaborn).

## 2. Flask book-inventory API

A small in-memory **REST API** that simulates a bookshop's data ingestion.

| Method | Endpoint | Action |
|---|---|---|
| `POST` | `/sell/` | Add a book (`title`, `author`, `year_of_publication`) and return its ID |
| `GET` | `/list/` | List all books in the inventory |
| `GET` | `/purchase/<book_id>` | Buy a book, which removes it from the inventory |

- **Part 1** runs the Flask server.
- **Part 2** is a client that uses `requests` to send 100 randomly generated books to the API and prints each response.

Run part 1 first so the server is listening on `http://localhost:5000`, then run part 2.

## 3. Working with data files and APIs

- Navigate and list working directories with `os`
- Read a semicolon-separated **CSV** of grades and calculate averages
- Parse a **JSON** file of sensor measurements and count the readings for a given sensor
- Fetch **JSON from a web API** with `requests`, then explore its keys and count completed tasks

## 4. Multilayer perceptron (MLP)

Building a neural network step by step:

1. A **single neuron** with sigmoid activation in NumPy
2. A **layer** of neurons (weights matrix and bias vector)
3. A **two-layer MLP** made by stacking layers
4. An **MNIST digit classifier** in TensorFlow/Keras (dense hidden layer with ReLU, Adam optimiser), reaching about **97.7% test accuracy**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rislam21/Data-engineering/blob/main/MLP_ClassExercise_12092024__%281%29.ipynb)

---

## How to run

```bash
git clone https://github.com/rislam21/Data-engineering.git
cd Data-engineering
pip install -r requirements.txt
jupyter notebook
```

### Data files

The input datasets are not included in this repository. Put them in the same folder as the notebook that uses them:

| File | Used by |
|---|---|
| `weatherHistory.csv` | ETL pipeline (hourly weather history dataset, available on Kaggle) |
| `grades.csv`, `weather-data.json` | Assignment 2 |

MNIST downloads automatically through Keras.

**Note:** `Assignment 2 Big data.ipynb` changes into a local Windows folder in its second cell. Change that path to your own folder, or skip the cell.

## Tools

Python · pandas · NumPy · Matplotlib · Seaborn · Flask · requests · TensorFlow/Keras · Jupyter
