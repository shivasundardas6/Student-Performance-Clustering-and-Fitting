# Student Performance Clustering and Fitting

## Student Details

- Name: Shivasundar Das Noone
- Student ID: 25083858
- Assignment: Clustering and Fitting
- University: University of Hertfordshire

## Project Overview

This project analyses students' academic performance using
descriptive statistics, K-means clustering and linear regression.
The main objective is to identify examination performance groups
and predict writing scores based on reading scores.

## Dataset

The Students Performance in Exams dataset contains 1,000
observations and eight variables, including mathematics,
reading and writing scores.

Dataset source:
https://www.kaggle.com/datasets/spscientist/students-performance-in-exams

## Methodology

- Data cleaning and validation
- Descriptive statistical analysis
- Exploratory data visualisation
- Pearson correlation analysis
- Data standardisation using StandardScaler
- Elbow method and silhouette analysis
- K-means clustering and cluster predictions
- Ordinary least squares linear regression
- Confidence intervals and prediction intervals
- Residual diagnostics and model evaluation

## Python Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Statsmodels

## Key Results

- Total observations: 1,000
- Optimal number of clusters: 2
- Silhouette score: 0.4741
- Cluster 1: 440 students
- Cluster 2: 560 students
- Reading and writing correlation: 0.955
- Training R-squared: 0.914
- Testing R-squared: 0.901
- Test RMSE: 4.89
- Test MAE: 3.84

## Generated Visualisations

1. Mean examination scores by test preparation
2. Reading and writing score scatter plot
3. Pearson correlation heatmap
4. Elbow method and silhouette analysis
5. K-means clusters and new student predictions
6. Regression fitting and prediction uncertainty
7. Residual diagnostics and normal Q-Q plot

## How to Run

1. Download the Python notebook from this repository.
2. Open the notebook in Google Colab.
3. Select Runtime and Run all.
4. Upload the StudentsPerformance.csv dataset when prompted.
5. Execute all remaining code cells.
6. Download the generated output ZIP file.

## Limitations

The clustering results represent descriptive performance
groups rather than permanent student abilities. The regression
model demonstrates unequal residual variance, meaning that
conventional prediction intervals should be interpreted
cautiously. The observed relationships do not establish
causation.

## Conclusion

The analysis identified two broad academic performance
groups and a strong positive relationship between reading
and writing scores. The results demonstrate the usefulness
of clustering and regression techniques for exploratory
educational data analysis.
