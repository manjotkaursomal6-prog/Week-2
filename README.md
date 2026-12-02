## Week 2 (6 July 2026 – 10 July 2026)
 ### Day 6 : Monday, 6 July 2026
Feature Engineering : Feature Engineering is the process of creating, modifying, or selecting features (columns) in a dataset to improve the performance of a machine learning model.
                      Simply, it means making the data more useful for prediction.
Feature Engineering is important for : 1. Improves model accuracy.
                                       2. Makes patterns easier to learn.
                                       3. Reduces unnecessary information.
                                       4. Helps models perform better.
Common Feature Engineering Techniques :
1. Creating New Features : Create a new column from existing columns.
2. Encoding Categorical Data : Convert text into numbers.
3. Feature Scaling : Bring numerical values to a similar range.
4. Feature Selection : Select only the important columns.

 ### Day 7 : Tuesday, 7 July 2026
PCA(Principal Component Analysis) : PCA is a dimensionality reduction technique that converts many related features into a smaller number of new features called Principal Components,
                                    while keeping most of the important information.
PCA is used for : 1. Reduce dimensions
                  2. Remove redundant features
                  3. Speed up training
                  4. Improve visualization
                  5. Reduce noise
### Day 8 : Wednesday, 8 July 2026
Handling Imbalanced Data : Imbalanced data means one class has many more records than another class.
Techniques : 
1. Oversampling : Increase minority class samples.
2. Undersampling : Reduce majority class samples.
3. SMOTE (Synthetic Minority Oversampling Technique) : Creates new synthetic (artificial) minority samples instead of simply copying existing ones.
4. ADASYN (Adaptive Synthetic Sampling) : An improved version of SMOTE.
                                          Creates more synthetic samples for difficult-to-learn minority instances.
5. Tomek Links : Removes overlapping samples between classes to make the class boundary clearer.

### Day 9 : Thursday, 9 July 2026
Pattern Detection : Pattern Detection means finding useful trends or relationships in the data.
Anomaly Identification : Anomaly Identification means detecting unusual or abnormal data points that are very different from the rest.
                         These unusual points are called anomalies or outliers.
Uses : 1. Identify data entry errors.
       2. Detect fraud.
       3. Improve data quality.
       4. Build better ML models.
Methods to Detect : 1. Detect Using Box Plot
                    2. Detect Using IQR (Interquartile Range)

### Day 10 : Friday, 10 July 2026
Auto-EDA Tools : Auto-EDA (Automatic Exploratory Data Analysis) tools automatically analyze a dataset and generate a detailed report
                 with statistics and visualizations.
Uses : 1. Saves time.
       2. Finds missing values.
       3. Detects outliers.
       4. Shows correlations.
       5. Generates charts automatically.
YData Profiling : YData Profiling is a Python library that automatically creates a detailed Exploratory Data Analysis (EDA) report for a dataset. It analyzes the data and provides
                  information about missing values, data types, statistics, correlations, distributions, duplicates, and outliers in a single HTML report.
Sweetviz : Sweetviz is a Python library that automatically generates attractive and interactive EDA reports. It helps analyze features, compare datasets, identify missing
           values, visualize distributions, and understand relationships between variables.
D-Tale : D-Tale is an interactive Python library that opens a dataset in a web browser, allowing users to explore, filter, sort, edit, and visualize data without
         writing many Python commands.
