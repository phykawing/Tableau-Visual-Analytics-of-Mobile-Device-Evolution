# Visual Analytics of Mobile Device Evolution (1989–2013)

**Course:** COMP5048 Visual Analytics — University of Sydney

## Overview

This project applies visual analytics techniques to characterise different types of mobile devices and identify trends in their technical specifications over a 24-year period (1989–2013). The analysis combines unsupervised machine learning with interactive visualisation to uncover how the mobile device market evolved, particularly the shift from keyboard-based devices to touchscreen smartphones.

## Key Findings

- Identified distinct clusters of mobile device types based on technical specifications
- Characterised the transition from keyboard devices to touchscreen devices using a derived *display-to-body ratio* feature
- Key discriminating features: RAM capacity, CPU clock speed, and display dimensions
- Showed that Moore's Law trends are observable in the dataset — processing power and display resolution increased substantially while physical device size remained constrained

## Methods

| Method | Purpose |
|---|---|
| Exploratory Data Analysis (EDA) | Understand attribute distributions and correlations |
| Principal Component Analysis (PCA) | Reduce dimensionality and identify key variance drivers |
| Self-Organising Map (SOM) | Cluster devices into types without labels |
| Tableau Interactive Dashboard | Communicate trends to non-technical audiences |

## Technologies

- **Python:** `pandas`, `scikit-learn`, `matplotlib`, `minisom`
- **Tableau Desktop**
- **Jupyter Notebook**

## Repository Contents

| File | Description |
|---|---|
| `pca_som_analysis.ipynb` | Jupyter Notebook — EDA, PCA, and SOM analysis |
| `group_report.pdf` | Group report |
| `individual_report.pdf` | Individual report |
| `mobile_device_data.xlsx` | Dataset of mobile devices (1989–2013) |
| `Trend.twb` | Tableau workbook (requires Tableau Desktop to open) |

## Dataset

The dataset contains technical specifications for mobile devices released between 1989 and 2013, including attributes such as:

- Display dimensions (width, length) and resolution
- CPU clock speed (MHz)
- RAM capacity (MB)
- Device physical dimensions and mass
- Release year and device category

## Notebook Highlights

The [`pca_som_analysis.ipynb`](pca_som_analysis.ipynb) notebook covers:

1. **Data loading and type inspection** — reading the Excel dataset and identifying nominal vs. numeric attributes
2. **Scatter matrix** — visualising pairwise correlations across all numeric features
3. **PCA** — scaling data with `StandardScaler`, fitting PCA, plotting the first two principal components, and inspecting loading vectors
4. **Explained variance plot** — determining the number of components needed to capture cumulative variance
5. **SOM** — training a 30×30 Self-Organising Map with release year as the colour label to reveal temporal clustering patterns
