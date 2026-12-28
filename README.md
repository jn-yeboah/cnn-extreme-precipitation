# CNN Extreme Precipitation Modeling

## 1. Overview

This repository contains a convolutional neural network (CNN) framework for identifying extreme precipitation days and evaluating model performance for tropical-cyclone-associated rainfall. The analysis uses atmospheric reanalysis fields to examine how well a CNN predicts extreme precipitation events and captures extremes occurring during tropical cyclone activity.

## 2. Objectives

- Identify extreme precipitation days using percentile-based thresholds.
- Train a CNN to classify extreme and non-extreme precipitation days using atmospheric circulation fields.
- Evaluate model performance using blocked cross-validation.
- Assess the detection rates of tropical-cyclone-associated and non-tropical-cyclone extreme precipitation events.
- Examine the tropical-cyclone extreme days captured and missed by the baseline model.

## 3. Data

The analysis uses the following inputs:

- **Daily precipitation table:** Contains precipitation values and tropical cyclone association information.
- **ERA5 atmospheric fields:** Daily sea-level pressure (SLP) and 500-hPa geopotential height (Z500) anomaly fields.

## 4. Methods

- Extreme precipitation days are identified using the 95th–99th percentile thresholds.
- Tropical cyclone association is defined using a 500 km distance threshold.
- Cross-validation is performed using nine temporal blocks, each spanning five years.
- CNN inputs consist of SLP and Z500 anomaly fields, standardized using training-fold statistics.
- A CNN is trained to classify extreme and non-extreme precipitation days.
- Model predictions are evaluated using classification metrics and extreme-event catch rates.
- Bootstrap resampling is used to estimate uncertainty in catch rates.

## 5. Repository Contents

- `CNN_Extreme_Precipitation_Modeling.ipynb` — Notebook containing data preparation, extreme-day labeling, cross-validation, CNN training, model evaluation, and output generation.
- `README.md` — Project description and instructions.

## 6. Requirements

The analysis uses Python and scientific computing and machine-learning packages, including:

- NumPy
- Pandas
- Xarray
- Matplotlib
- SciPy
- scikit-learn
- TensorFlow

## 7. Notes

This repository contains the CNN modeling and evaluation stage of the broader extreme precipitation analysis. 
