# Experimental Tracking Lab - Alternative Version

This folder contains an alternative implementation of the **Experimental Tracking Lab** prepared as part of the MLOps coursework. The objective of this version is to demonstrate a complete machine learning experiment workflow using a different dataset and model from the original submission, while still following the same experimental tracking idea.

In this version, the experiment is carried out using the **Wine dataset** from `scikit-learn` and a **Gradient Boosting Classifier**. The notebook covers the full pipeline starting from dataset loading and preprocessing, followed by model training, evaluation, and recording of experiment-related information such as parameters, metrics, and output summaries.

## Purpose of this Lab

The purpose of this lab is to show how machine learning experiments can be structured in a reproducible and organized way. Instead of only training a model, the lab also focuses on documenting:

- which dataset was used
- which model and parameter settings were selected
- what results were obtained
- how outputs can be stored and reviewed later

This is an important part of MLOps, since experiment tracking helps compare runs, reproduce results, and maintain better organization in ML projects.

## Files Included

- `notebooks/Combined_Experimental_Tracking_Lab_Alternative.ipynb`  
  Main combined notebook containing the full workflow with outputs displayed below the cells.

- `tracking/params.json`  
  Stores the key experiment configuration such as dataset, model, split ratio, and seed value.

- `tracking/metrics.json`  
  Stores the evaluation metrics obtained from the trained model.

- `tracking/run_summary.json`  
  Provides a short summary of the experiment run, status, and observations.

- `outputs/results.txt`  
  A human-readable text summary of the experiment and final outcome.

- `outputs/sample_predictions.csv`  
  A small sample file showing actual and predicted labels.

- `requirements.txt`  
  Lists the main Python dependencies needed to run the notebook.

## Dataset and Model

**Dataset:** Wine dataset from `scikit-learn`  
**Model:** Gradient Boosting Classifier

The Wine dataset is a multi-class classification dataset commonly used for machine learning practice. It contains chemical properties of wines and their corresponding class labels. Gradient Boosting was chosen here to make this version different from a basic classification notebook and to demonstrate a stronger ensemble-based model.

## Notebook Workflow

The notebook includes the following steps:

1. Importing necessary libraries  
2. Loading the dataset  
3. Splitting data into training and testing sets  
4. Training the model  
5. Generating predictions  
6. Evaluating performance using classification metrics  
7. Recording the experiment outputs

The notebook has already been executed, so the outputs are visible directly below the corresponding cells.

## Summary

This alternative version serves as another valid implementation of the Experimental Tracking Lab while using a different dataset and model setup. It demonstrates reproducibility, result recording, and structured organization of experiment-related files in a simple MLOps-style format.
