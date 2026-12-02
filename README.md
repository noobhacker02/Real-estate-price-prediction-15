# Real Estate Price Prediction

A machine-learning web app that estimates a house price in the Mumbai region from a few specifications of your future home. A Flask backend serves a trained scikit-learn model and a simple HTML/CSS/JavaScript page.

> **Abstract:** Our Project is a Machine Learning App Based on Certain Specifications of your Future Home It will Try to Get the most Accurate Price

## Why

Buying a house is stressful. Buyers are generally not aware of the factors that influence house prices, and real estate agents are trusted with the communication between buyers and sellers as well as laying down a legal contract for the transfer. That creates a middle man and increases the cost of houses. This app gives buyers a quick price estimate on their own.

## Features

- Pick a location from the list of locations the model was trained on.
- Enter the area (sq ft), BHK (1 to 5), whether the building has a lift (0/1) and parking (0/1).
- Click **ESTIMATE** to get a predicted price from the model.

## How it works

1. `model/Miniproject.ipynb` (made in Google Colab) loads the Mumbai housing data (the processed dataset has price per sq ft), label-encodes location, one-hot encodes locations with `get_dummies`, and splits the data 80/20. It trains a `LinearRegression` model, checks it with `ShuffleSplit` cross-validation, and compares linear regression, Lasso and a decision tree with `GridSearchCV`. The linear model is then saved as `Price_prediction_model.pickle` and the feature list as `columns.json`.
2. `util.py` loads those two files from `artifacts/`, builds the feature vector (area, bhk, lift, parking, then a one-hot location) and returns the predicted price.
3. `server.py` is a Flask app that serves the page and two endpoints: `GET /get_location_names` and `POST /predict_home_price` (form fields `Location`, `Area`, `bhk`, `Lift`, `Parking`).
4. `static/javascript/script.js` (jQuery) fills the location dropdown and posts the form to the local server at `http://127.0.0.1:5000`.

## Tech stack

Python, Flask, scikit-learn, NumPy, pandas, matplotlib (notebook), Google Colab, HTML, CSS, JavaScript (jQuery).

## Project structure

| Path | Purpose |
|---|---|
| `server.py` | Flask app and API endpoints |
| `util.py` | Loads the model and columns, computes the prediction |
| `templates/index.html` | Web page |
| `static/` | CSS, JavaScript and background image |
| `artifacts/` | Model (`Price_prediction_model.pickle`) and `columns.json` used by the app |
| `model/Miniproject.ipynb` | Data cleaning, training and model export notebook |
| `model/Mumbai1.csv`, `model/New_Dataset.csv` | Raw and processed datasets |
| `model/` (pickle, pkl, json) | Model files exported by the notebook |
| `RPP-PPT.pptx` | Project presentation |

## Run locally

```bash
git clone https://github.com/noobhacker02/Real-estate-price-prediction-15.git
cd Real-estate-price-prediction-15
pip install flask numpy scikit-learn
python server.py
```

Then open http://127.0.0.1:5000 in your browser. Run the command from the repo root, because `util.py` loads `./artifacts/...` by relative path.

To retrain, open `model/Miniproject.ipynb` in Jupyter or Google Colab, run all cells, and copy the generated `Price_prediction_model.pickle` and `columns.json` into `artifacts/`. Use a scikit-learn version compatible with the saved pickle if you load the provided model.

## Project members

1. SHAIKH MOHAMMAD TALHA MOHAMMAD SALIM [ Team Leader ]
2. NAGAWELLY ROHIT RATANKUMAR
3. MOMIN AVESH ANSARSAB
4. SAYYED ADNAN MOBIN

## Project guide

1. PROF. RESHMA LOHAR [ Primary Guide ]

## Subject details

- Class: TE (COMP) Div A - 2022-2023
- Subject: Mini Project : 2A (MP2A(P)(2019))
- Project type: Mini Project

## Dataset

1. [Kaggle Mumbai1](https://kaggle.com/dataset1)

## References

- [https://kaggle.com/Mumbai1](https://kaggle.com/dataset1)
