# Aim: Data Normalization and Data Type Conversion

# Theory: 
1. Data Normalization
   
    Data normalization is used to scale numerical features to a common range so that no single feature dominates others during analysis.
    In datasets where variables have different units (e.g., price vs units sold), direct comparison can be misleading.
   
    Normalization ensures Balanced contribution of features, Improved comparability and Better suitability for analytical models

 2. Normalization Techniques Used

    Min-Max Normalization - Scales values between 0 and 1

    Z-Score Normalization - Standardizes data around mean = 0

     Decimal Scaling - Scales values by dividing by powers of 10
    
4. Categorical Data Conversion

    Categorical data cannot be directly used in numerical analysis. Therefore, it must be converted into numerical form while preserving its meaning.
   
5. Encoding Techniques Used

     Label Encoding - Assigns a unique integer to each category

     One-Hot Encoding - Creates separate binary columns for each category

     Dummy Encoding - Similar to one-hot encoding but drops one column, Prevents redundancy and multicollinearity

# Commands Used:
(X - min) / (max - min) → Min-Max normalization

(X - mean) / std → Z-score normalization

X / 10^j → Decimal scaling

LabelEncoder() → Converts categorical values into numerical labels

pd.get_dummies() → Performs one-hot encoding

drop_first=True → Implements dummy encoding

# Conclusion:
The experiment demonstrates that proper preprocessing is essential before analysis. 
Normalization ensures that numerical features are comparable, while encoding enables categorical data to be used effectively.
The choice of technique directly affects how the data is interpreted, making it important to select methods based on the nature of the dataset and the objective of analysis.
