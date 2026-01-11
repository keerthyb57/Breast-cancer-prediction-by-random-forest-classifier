This project uses Machine Learning (Random Forest Classifier) to predict the breast cancer of the person

Columns Explanation:

Independent(I\P):

 mean_radius	
 
 mean_texture	
 
 mean_perimeter
 
 mean_area	
 
 mean_smoothness

 Dependent(O\P):
 
 diagnosis
 
Imported Libraries:

import pandas as pd ->Use: Pandas is used to read the CSV file and work with data in table form (DataFrame)

from sklearn.model_selection import train_test_split ->Use: Splits the dataset into training data and testing data.

from sklearn.ensemble import RandomForestClassifier->Use: Imports the Random Forest algorithm to build the prediction model.

from sklearn.metrics import accuracy_score->Use: Calculates how accurate the model predictions are.

import pickle ->Use: to save the whole model

Conclusion:
 the model predicted whether it is "Benign Tumor" The tumor is non-cancerous else "Malignant Tumor" The tumor is cancerous.
