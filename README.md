# Breast Cancer Prediction using SVM

This project implements a Support Vector Machine (SVM) model to predict breast cancer diagnosis based on various features extracted from breast mass measurements.

## Dataset

The project uses the built-in Breast Cancer Wisconsin dataset from scikit-learn, which includes:
- 569 samples
- 30 features (measurements)
- Binary classification (malignant/benign)

## Features

- Data preprocessing and exploration
- Visualization of feature relationships
- Correlation analysis
- SVM model implementation
- Model performance evaluation

## Requirements

```python
pandas
numpy
matplotlib
seaborn
scikit-learn
```

## Project Structure

- `cancerpredictionmodel.ipynb`: Main Jupyter notebook containing the analysis and model
- Data visualization including:
  - Pair plots of key features
  - Distribution of target classes
  - Correlation heatmap
  - Confusion matrix

## Model Performance

The Support Vector Machine (SVM) classifier is trained on 80% of the data and tested on 20%. Performance metrics include:
- Confusion matrix visualization
- Classification report with precision, recall, and F1-score

## Usage

1. Clone the repository
2. Install the required dependencies
3. Run the Jupyter notebook `cancerpredictionmodel.ipynb`
4. Follow the step-by-step analysis and model implementation
