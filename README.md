# Big Data Book Recommendation System

A book recommendation and exploratory data analysis project developed with Apache Spark (PySpark).

## Project Overview

This project works with the Book-Crossing dataset and demonstrates a complete big-data workflow:

- Data loading and preprocessing with PySpark
- Data cleaning and transformation
- RDD-based aggregation
- Exploratory visualization
- Collaborative filtering with the ALS algorithm
- Hyperparameter search using rank, iterations, and regularization
- RMSE/MSE-based evaluation
- Item similarity using cosine similarity
- User recommendations for a selected book

## Technologies

- Python
- Apache Spark / PySpark
- Spark MLlib
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Repository Structure

```text
.
├── big_data_book_recommendation.ipynb
├── Ratings.csv
├── Users.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset

The notebook uses the Book-Crossing dataset and expects the following files:

- `Books.csv`
- `Ratings.csv`
- `Users.csv`

`Ratings.csv` and `Users.csv` are included in this repository. Due to GitHub's file-size limit for web uploads, `Books.csv` is not included.

To run the notebook, download the original Book-Crossing dataset and place `Books.csv` in the repository root alongside `Ratings.csv` and `Users.csv`.

The notebook expects all three CSV files to be available in the repository root.

## Model

The recommendation component uses Spark MLlib's Alternating Least Squares (ALS) collaborative-filtering implementation.

The notebook evaluates combinations of:

- Rank: 10, 50, 200
- Iterations: 10, 12, 15
- Regularization parameter: 0.01, 0.1

Model performance is evaluated using RMSE and MSE.

## Similarity and Recommendation

After training, the project also:

1. Computes cosine similarity between selected item-factor vectors.
2. Generates user recommendations for a selected book.

## Running the Project

The notebook was developed for a Spark/Jupyter environment. A typical setup is:

```bash
pip install -r requirements.txt
```

Then open:

```text
big_data_book_recommendation.ipynb
```

Start a Spark session and execute the notebook cells in order.

> Note: Spark and Python version compatibility may depend on the local environment. Google Colab or another configured Spark environment may be used for execution.

## Coursework

This project was developed as part of university coursework in the field of Big Data / data processing.

