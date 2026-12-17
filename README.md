# Movie Rating Supervised Learning Analysis

This repository contains the code and data for my INST414 supervised learning assignment.

## Project Question

Can basic movie metadata help predict whether a movie will receive a high IMDb rating?

## Dataset

The dataset was constructed from raw IMDb movie records covering movies released between 2000 and 2022.

The supervised target is:

- `1` if IMDb rating is 7.0 or higher
- `0` if IMDb rating is below 7.0

## Features

The model uses:

- release year
- runtime
- IMDb vote count
- genre indicator variables

## Model

A Decision Tree Classifier was used with:

- `max_depth=6`
- `random_state=42`
- 80/20 train-test split

## Evaluation

The model was evaluated using:

- accuracy
- precision
- recall
- F1-score
- confusion matrix

The analysis also examines five movies the model classified incorrectly.

## Files

- `movie_rating_supervised_learning.ipynb` - full analysis
- `constructed_movie_supervision_dataset.csv` - constructed dataset
- `five_misclassified_movies.csv` - five incorrect predictions
- `feature_importance.csv` - model feature importance values
- `movie_rating_confusion_matrix.png` - confusion matrix
- `movie_rating_feature_importance.png` - feature importance visualization

  ## Final Project Extension

This repository was extended for the INST414 final project.

The original Module 5 analysis used supervised learning to predict whether a movie would receive an IMDb rating of at least 7.0 using metadata such as year, runtime, vote count, and genre.

For the final project, I added a second course method: dimensionality reduction using Truncated SVD on a movie-by-actor matrix.

The final analysis compares:

- Majority-class baseline
- Metadata-only decision tree
- Cast-SVD-only decision tree
- Metadata + cast-SVD decision tree

The main result was that adding 50 SVD cast components improved high-rated movie recall from 43.2% to 45.7% and F1 score from 52.9% to 54.7%. Cast information alone performed poorly, suggesting that cast structure is useful as a supplemental signal rather than a replacement for standard movie metadata.

### Final Project Files

- `INST414_Final_Project_Movie_Rating_Cast_SVD.ipynb`
- `final_model_comparison.csv`
- `final_svd_sensitivity.csv`
- Final project figures
