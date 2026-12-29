# EMAIL SPAM DETECTION

## Project Overview
Email Spam Detection is a Machine Learning project that classifies SMS messages into two categories: Spam and Ham (Not Spam). It uses TF-IDF Vectorization to convert text messages into numerical features and the Naive Bayes algorithm for classification.

## Aim
To develop a machine learning model that identifies spam and legitimate messages accurately.

## Dataset
**SMS Spam Collection Dataset**

Source: [Kaggle – SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Machine Learning Algorithm
**Multinomial Naive Bayes**

## Project Workflow
1. Load the SMS dataset.
2. Explore message and label columns.
3. Convert labels into numerical values.
4. Apply TF-IDF Vectorization.
5. Split the dataset into training and testing sets.
6. Train the Naive Bayes model.
7. Predict Spam or Ham messages.
8. Evaluate model performance.

## Evaluation Metrics
- Accuracy Score
- Precision Score
- Recall Score
- Confusion Matrix

## Output
The trained model predicts whether a given SMS message is Spam or Ham.

## Conclusion
The Email Spam Detection project demonstrates how Machine Learning and Natural Language Processing can be used to identify unwanted messages. The Naive Bayes algorithm classifies messages based on TF-IDF features and evaluates the results using standard performance metrics.