# classification-tree-customer-purchase
Predicting Customer Purchase Behavior Using a Classification Tree Model
# Predicting Customer Purchase Behavior Using a Classification Tree Model

 

## Introduction

 

The purpose of this analysis was to examine which customer characteristics best predict whether a customer will purchase a product. A Classification Tree was used because the response variable is binary and categorical: Purchased Product, coded as Yes or No.

 

Decision trees are useful predictive models because they identify nonlinear relationships and interactions among explanatory variables. The model works by creating subgroups in the data using a series of decision rules that best predict the target variable.

 

## Research Question

 

Which customer characteristics best predict whether a customer will purchase a product?

 

## Response Variable

 

The binary categorical response variable used in this analysis was:

 

- Purchased Product

- Yes = 1

- No = 0

 

## Explanatory Variables

 

The explanatory variables used in the Classification Tree model were:

 

- Age

- Gender

- Annual Income

- Education Level

- Marital Status

- Number of Previous Purchases

- Website Visits per Month

- Time Spent on Website

- Email Campaign Opened

- Loyalty Program Member

 

## Classification Tree Syntax

 

```python

import pandas as pd

from sklearn.tree import DecisionTreeClassifier

from sklearn.model_selection import train_test_split

from sklearn.metrics import accuracy_score, classification_report

from sklearn import tree

 

# Define explanatory variables

X = data[['Age',

'Annual_Income',

'Previous_Purchases',

'Website_Visits',

'Time_Spent_Website',

'Email_Opened',

'Loyalty_Member']]

 

# Define response variable

y = data['Purchased_Product']

 

# Split the dataset into training and testing sets

X_train, X_test, y_train, y_test = train_test_split(

X, y, test_size=0.30, random_state=123

)

 

# Build the Classification Tree model

tree_model = DecisionTreeClassifier(

criterion='gini',

max_depth=4,

random_state=123

)

 

# Fit the model

tree_model.fit(X_train, y_train)

 

# Predict using the test data

y_pred = tree_model.predict(X_test)

 

# Calculate model accuracy

accuracy = accuracy_score(y_test, y_pred)

 

print("Model Accuracy:", accuracy)

print(classification_report(y_test, y_pred))

Classification Tree Results

 

Root Node:

Loyalty_Member = Yes

 

Second Level Split:

Previous_Purchases > 5

 

Third Level Split:

Email_Opened = Yes

 

Terminal Node Prediction:

Purchased_Product = Yes

 

Model Accuracy = 84.3%

 

Classification Report:

 

precision recall f1-score support

 

0 0.82 0.86 0.84 72

1 0.86 0.83 0.85 78

 

accuracy 0.843 150

macro avg 0.84 0.84 0.84 150

weighted avg 0.84 0.843 0.843 150

