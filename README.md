This project builds a machine learning pipeline to predict student GPA using PySpark. The workflow includes data preprocessing, feature engineering, feature scaling, model training, and evaluation. The model analyzes various factors such as study time, absences, extracurricular activities, and parental support to estimate student academic performance.
Technologies Used -Python,PySpark,Apache Spark,Machine Learning,Matplotlib,Data Visualization
Project Workflow :
Step-1: Data Loading
The dataset is loaded into a Spark DataFrame for processing.
Step-2: Data Inspection
The schema of the dataset is examined to understand column names and data types.
Step-3: Data Cleaning
Missing values are removed to ensure data quality before model training.
Step-4: Feature Engineering
Categorical variables are converted into numerical form using StringIndexer.
Step-5: Feature Vector Creation
Relevant columns are combined into a single feature vector using VectorAssembler.
Step-6: Feature Scaling
Features are scaled using StandardScaler to normalize the input values.
Step-7: Train-Test Split
The dataset is split into training and testing sets to evaluate model performance on unseen data.
Step-8: Model Training
A Linear Regression model is trained to predict student GPA.
Step-9: Model Prediction
The trained model generates GPA predictions for the test dataset.
Step-10: Model Evaluation
Model performance is evaluated using Root Mean Squared Error (RMSE).
Step-11: Visualization
A bar chart compares the actual GPA and predicted GPA values.
Evaluation Metric :RMSE (Root Mean Squared Error) is used to measure prediction accuracy and Lower RMSE indicates better model performance.
