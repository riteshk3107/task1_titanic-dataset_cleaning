Task 1: Data Cleaning and Preprocessing
📖 Objective

The objective of this task is to clean and preprocess raw data to make it suitable for machine learning analysis. The focus is on handling missing values, encoding categorical variables, feature scaling, and outlier detection using only basic Python data science tools.

🗂 Dataset

Name: Titanic Dataset

Description: Passenger information from the Titanic disaster, including demographic, travel, and survival details.

Target Column: Survived

Initial Size: 891 rows × 12 columns

🛠 Tools Used

As per task constraints, only the following tools were used:

Python

Pandas

NumPy

Matplotlib

Seaborn

No external ML libraries such as scikit-learn were used.

🔍 Preprocessing Steps
1. Data Exploration

Inspected dataset structure using info(), head(), and describe()

Identified missing values and data types using isnull().sum()

2. Handling Missing Values

Age: Filled missing values using the median to reduce the effect of outliers

Embarked: Filled missing values using the mode as it is a categorical feature

Cabin: Dropped due to excessive missing values

3. Categorical Encoding

Sex: Cleaned text values and encoded manually (male → 0, female → 1)

Embarked: Converted into numerical format using one-hot encoding via Pandas

4. Feature Scaling

Applied manual standardization to numerical features (Age, Fare) using the formula:

(X − mean) / standard deviation


This ensured all numerical features were on a comparable scale.

5. Outlier Detection and Removal

Used boxplots to visualize outliers in the Fare column

Applied the IQR method to remove extreme fare values that could distort analysis

6. Final Verification

Verified that no missing values remained

Confirmed all features were in numeric format

Checked final dataset shape

✅ Final Result

Final Dataset Size: 775 rows × 11 columns

The reduction in rows occurred due to outlier removal in the Fare feature.

The dataset is now clean, consistent, and ready for analysis or modeling.
