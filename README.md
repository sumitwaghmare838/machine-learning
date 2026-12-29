# machine learning

# Machine Learning Projects

This repository contains my hands-on machine learning projects using Python and Google Colab. I explored supervised learning, unsupervised learning, dimensionality reduction, and time-series forecasting.

The goal of these projects was to understand how each algorithm works, prepare data for modeling, and evaluate the results.

## Technologies Used

- Python
- Google Colab
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## General Project Workflow

1. Import the required Python libraries.
2. Load the dataset and inspect its rows, columns, and data types.
3. Check for missing values, duplicate records, and outliers.
4. Explore the data using graphs and summary statistics.
5. Prepare the input features, including encoding categorical values and scaling numerical features when needed.
6. Split the data into training and testing sets for supervised learning.
7. Train the model or apply the unsupervised algorithm.
8. Evaluate the results and visualize the findings.
9. Use the trained model to make predictions on new data where applicable.

## 1. Linear Regression

**Type:** Supervised learning  
**Purpose:** Predict a continuous numerical value, such as insurance charges.

### Steps

1. Load and explore the insurance dataset.
2. Check for missing values, duplicates, and outliers.
3. Use the interquartile range (IQR) method to identify outliers.
4. Convert categorical columns into numerical values using label encoding.
5. Separate the input features from the target column, `charges`.
6. Split the data into 80% training data and 20% testing data.
7. Train the Linear Regression model.
8. Predict insurance charges for the test data.
9. Evaluate the model using the R² score and compare actual and predicted charges in a plot.
10. Enter a new customer record to predict insurance charges.

## 2. Logistic Regression

**Type:** Supervised learning  
**Purpose:** Predict the probability that a record belongs to a class.

### Steps

1. Load the dataset and identify the target column.
2. Explore the input features and check the distribution of target classes.
3. Handle missing values and encode categorical features.
4. Separate the input features from the target.
5. Split the data into training and testing sets.
6. Train the Logistic Regression model.
7. Predict the class labels and, when needed, the probability of each class.
8. Evaluate the predictions using a confusion matrix, accuracy, precision, recall, and F1-score.
9. Test the model with a new record.

## 3. Decision Tree

**Type:** Supervised learning  
**Purpose:** Make predictions by splitting data into branches based on feature values.

### Steps

1. Load and explore the dataset.
2. Clean the data and prepare the input features.
3. Separate the features from the target column.
4. Split the data into training and testing sets.
5. Train the Decision Tree model.
6. Predict the target values or class labels for the test data.
7. Evaluate the predictions using metrics appropriate to the task.
8. Inspect the tree or feature importance to understand which inputs influenced the predictions.

## 4. Random Forest

**Type:** Supervised learning  
**Purpose:** Combine predictions from multiple decision trees.

### Steps

1. Load and preprocess the dataset.
2. Identify the input features and target column.
3. Split the data into training and testing sets.
4. Train the Random Forest model.
5. Generate predictions for the test data.
6. Evaluate the model using classification or regression metrics, depending on the target.
7. Examine feature importance to identify which inputs contributed most to the model.
8. Compare the results with a single Decision Tree when both models use the same dataset and test split.

## 5. K-Means Clustering

**Type:** Unsupervised learning  
**Purpose:** Group similar records into clusters without using a target label.

### Steps

1. Load and explore the dataset.
2. Select the numerical features used for clustering.
3. Handle missing values and scale the features.
4. Test different numbers of clusters using the elbow method.
5. Choose a value for `k`, the number of clusters.
6. Fit the K-Means model and assign each record to a cluster.
7. Visualize the clusters and their centers.
8. Examine the characteristics of each cluster.

## 6. Principal Component Analysis (PCA)

**Type:** Unsupervised dimensionality reduction  
**Purpose:** Reduce the number of input features while retaining as much variation in the data as possible.

### Steps

1. Load the dataset and select the input features.
2. Handle missing values and scale the numerical features.
3. Fit PCA to the prepared data.
4. Examine the explained variance of each principal component.
5. Choose how many components to retain.
6. Transform the original features into the selected components.
7. Visualize the reduced data and review how much variance the components retain.

## 7. Linear Discriminant Analysis (LDA)

**Type:** Supervised learning and dimensionality reduction  
**Purpose:** Use known class labels to find features that better separate the classes.

### Steps

1. Load the dataset and identify the target classes.
2. Clean the data and prepare the input features.
3. Split the data into training and testing sets.
4. Fit LDA using the training features and class labels.
5. Transform the data into a smaller number of dimensions.
6. Visualize how the classes separate in the transformed space.
7. If using LDA as a classifier, predict the test labels and evaluate the results.

## 8. Support Vector Machine (SVM)

**Type:** Supervised learning  
**Purpose:** Find a boundary that separates classes. SVM can also be used for regression.

### Steps

1. Load and explore the dataset.
2. Handle missing values and encode categorical features.
3. Separate the input features from the target.
4. Split the data into training and testing sets.
5. Scale the numerical features using the training data.
6. Train the SVM model.
7. Predict the results for the test data.
8. Evaluate the predictions and review how well the model performs.

## 9. Singular Value Decomposition (SVD)

**Type:** Unsupervised dimensionality reduction  
**Purpose:** Represent a large matrix using fewer components.

### Steps

1. Load and prepare the dataset.
2. Arrange the input data in a matrix.
3. Choose the number of components to retain.
4. Apply SVD to the matrix.
5. Transform the data into a lower-dimensional representation.
6. Examine the reduced data and the information retained.
7. Visualize or use the reduced features in a later analysis.

## 10. Time-Series Forecasting

**Type:** Time-dependent prediction  
**Purpose:** Use historical observations to forecast future values.

### Steps

1. Load the dataset and identify the date and value columns.
2. Convert the date column to a datetime format.
3. Sort the observations in chronological order.
4. Check for missing dates, missing values, and unusual observations.
5. Plot the series to look for trends and seasonal patterns.
6. Split the data by time, keeping later observations for testing.
7. Train the forecasting model on the earlier observations.
8. Forecast values for the test period.
9. Compare the forecasts with the actual values using a metric such as MAE or RMSE.
10. Plot the historical values and forecasts to review the results.

## What I Learned

- How to clean, explore, and prepare data for machine learning.
- How to choose between regression, classification, clustering, and dimensionality reduction.
- Why feature scaling matters for algorithms such as K-Means, PCA, and SVM.
- How to evaluate predictions using metrics suited to the task.
- Why time-series data must be split in chronological order.
- How to use trained models to make predictions on new data.
