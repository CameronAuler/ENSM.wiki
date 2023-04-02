[Dev Sprint 3 Kanban Board](https://github.com/users/CameronAuler/projects/5/views/1?filterQuery=milestone%3A%22Dev+Sprint+3%3A+Training+and+Testing+Phase+1%22)

## Overview
In this sprint, we will be working on getting our model working and making sure that it can run properly. Our main goal is to just get the model functioning and we will use sprint 4 to fine-tune the model to be more accurate. The research that we do during this sprint and our progress will be documented on this page. Instead of using a single AI model, we will be using gradient boosting, specifically XGBoost and Isolated Forest algorithms.

## Objectives
- [ ] Create a functioning anomaly detection model
- [ ] Create an interface for the user
- [ ] Make a first prototype for the ENSM tool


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
