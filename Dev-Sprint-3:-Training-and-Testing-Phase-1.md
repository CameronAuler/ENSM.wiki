[Dev Sprint 3 Kanban Board](https://github.com/users/CameronAuler/projects/5/views/1?filterQuery=milestone%3A%22Dev+Sprint+3%3A+Training+and+Testing+Phase+1%22)

## Overview
In this sprint, we will be working on getting our model working and making sure that it can run properly. Our main goal is to just get the model functioning and we will use sprint 4 to fine-tune the model to be more accurate. The research that we do during this sprint and our progress will be documented on this page. Instead of using a single AI model, we will be using gradient boosting, specifically XGBoost and Isolated Forest algorithms.

## Objectives
- [ ] Create a functioning anomaly detection model
- [ ] Create an interface for the user
- [ ] Make a first prototype for the ENSM tool

## What Was Accomplished
During this sprint, we tested multiple AI models and corresponding algorithms that we thought would work for anomaly detection within log data. However, we realized part of the way through the sprint that we were looking at anomaly detection inefficiently. Our original plan was to take the data from log fields that were common amongst most logs such as the time stamp, original host IP, destination IP, and MAC address, and identify patterns and outliers within that data.

[main.py data preprocessing script](https://github.com/CameronAuler/ENSM/blob/4ba19c091e2aab174d974b4c306dffd5b1471223/Code/ENSM/main.py)

## XGBoost Research

To use XGBoost for anomaly detection in computer log data, we follow these steps:

1. Preprocess the data: Clean and preprocess the computer log data by converting it into numerical features suitable for input into the XGBoost model.

2. Split the data: Split the preprocessed data into training, validation, and test sets. The training set will be used to train the XGBoost model, while the validation set will be used to evaluate its performance during training. The test set will be used to evaluate the final performance of the model.

3. Define the XGBoost model: In Python, you can use the XGBoost library to define the XGBoost model. The XGBoost algorithm consists of multiple decision trees, where each tree is built to predict the target variable. You can customize the hyperparameters of the XGBoost model to optimize its performance on the given dataset.

4. Train the XGBoost model: Train the XGBoost model using the training data. During training, the model tries to minimize the loss function, which measures the difference between the predicted and actual target values.

5. Evaluate the model: Evaluate the performance of the XGBoost model on the validation set. You can use various evaluation metrics such as precision, recall, and F1-score to measure the performance of the model.

6. Test the model: Once the model is trained and evaluated, test it on the test set to measure its performance on unseen data.

7. Identify anomalies: Use the trained XGBoost model to identify anomalies in the computer log data. Anomalies can be identified by detecting data with high prediction errors or data that deviates significantly from the expected patterns.

In summary, XGBoost is a powerful algorithm that can be used for anomaly detection in computer log data. You can preprocess the data, split it into training, validation, and test sets, define the XGBoost model, train and evaluate the model, and then use it to identify anomalies in the data.

## Isolated Forest Research
### ENSM Process
Identify Log type
Identify Patterns within logs
Identify Anomalies
Alert admin of anomalies and provide a menu that allows them to
Blacklist anomalies
List all instances of a specific anomaly or all anomalies
Output a statistical analysis of log data including patterns and anomalies
Some Other AI analysis
Display data visually


### Anomaly Detection Method
Unique sender and receiver IPs
Frequency of receiver/sender logs
DHCP logs
Lease time
Reciprocated [trans_id](https://www.quora.com/What-is-the-function-of-a-transaction-ID-in-a-DHCP-packet?share=1)
Changes in mac address for a specific host

### Standard Anomaly Detection

- [Anomaly Detection For Time Series Data in Python](https://www.youtube.com/watch?v=T5wB7pk3CUc)


### Anomaly Detection Using Isolation Forests

- [How To Use Isolation Forest Machine Learning Algorithm For Outlier Detection Using Python](https://www.youtube.com/watch?v=R_4bFnNHqNY)
- [Isolation Forest for Outlier Detection within Python](https://www.youtube.com/watch?v=O9VvmWj-JAk)
- [Anomaly Detection with Isolation Forest ❌Unsupervised Machine Learning with Python](https://www.youtube.com/watch?v=TP3wdwD8JVY)
- [Find Outliers with Python- 4 Simple Ways](https://www.youtube.com/watch?v=NEuU1gaUyww)
- [How To Use Isolation Forest Machine Learning Algorithm For Outlier Detection Using Python](https://www.youtube.com/watch?v=R_4bFnNHqNY)
- [Neural Prophet Anomaly Detection Predictive Maintenance | Python](https://www.youtube.com/watch?v=0Vyl4LdIzjw)


### Data Analysis
- [Exploratory Data Analysis with Pandas Python 2023](https://www.youtube.com/watch?v=xi0vhXFPegw)


### Data Visualization

- [7 Python Data Visualization Libraries in 15 minutes](https://www.youtube.com/watch?v=4O_o53ag3ag)
- [Intro to Data Analysis / Visualization with Python, Matplotlib and Pandas | Matplotlib Tutorial](https://www.youtube.com/watch?v=a9UrKTVEeZA)


### XGBoost

- [How to train XGBoost models in Python](https://www.youtube.com/watch?v=aLOQD66Sj0g)
- [XGBoost Model in Python | Tutorial | Machine Learning](https://www.youtube.com/watch?v=ap2SS0-XPcE)
- [XGBoost in Python from Start to Finish](https://www.youtube.com/watch?v=GrJP9FLV3FE)
- [Time Series Forecasting with XGBoost - Use python and machine learning to predict energy consumption](https://www.youtube.com/watch?v=vV12dGe_Fho)
- [Time Series Forecasting with XGBoost - Advanced Methods](https://www.youtube.com/watch?v=z3ZnOW-S550)
- [Gradient Descent From Scratch In Python](https://www.youtube.com/watch?v=-cs5D91eBLE)
- [Used Car Price Prediction | XGBoost | Python | Plotly | Machine Learning](https://www.youtube.com/watch?v=fS5omWj--jw)
