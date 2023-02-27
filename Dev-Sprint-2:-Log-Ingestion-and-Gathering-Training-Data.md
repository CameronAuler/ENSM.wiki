[Dev Sprint 2 Project Board](https://github.com/users/CameronAuler/projects/5/views/1)

## Overview
In sprint 1, we switched the main task for sprint 2 such as gathering training and testing data with the main task of sprint 1 which means that sprint 2 will be dedicated to AI development. The research we conducted on AI and ML will help us develop our model properly. Since we now have our training and testing data, we will be able to develop the AI model and be able to test if it works. We are also most likely going to switch from PyTorch to Keras because it seems easier to understand and use.

## Objectives
- [ ] Complete the development of the AI model.
- [ ] Work with the training and testing data and review formatting parameters.
- [ ] Update the documentation for testing and training as well as development.
- [ ] Complete all capstone deliverables.

Ubuntu ELK set up video:
- [video](https://www.youtube.com/watch?v=ww_AQ5AOR0I)

## AI Model Development
The goal of this AI log analysis engine is not to analyze specific log parameters for indications of a threat. It is to analyze patterns and identify anomalies within them.

## def build_model():

The build_model() function creates a neural network model using Keras library.

First, the function initializes the model as a Sequential model, which means the layers of the model will be added sequentially. Then, the function adds layers to the model using the add() method of the Sequential object.

The first layer added is a fully connected layer (Dense) with 128 neurons and an input dimension of 200. The activation function used for this layer is LeakyReLU, which is a variant of the Rectified Linear Unit (ReLU) activation function. The LeakyReLU function allows small negative input values to pass through, instead of setting them to zero as in the case of ReLU, which can help alleviate the dying ReLU problem.

The second and third layers added are also fully connected layers (Dense) with 64 and 32 neurons, respectively. These layers also use the LeakyReLU activation function.

The final layer is another fully connected layer with a single neuron and a sigmoid activation function. The sigmoid function is used to output a probability value between 0 and 1, which represents the likelihood of a log being an anomaly.

After all the layers have been added to the model, the function compiles the model using the compile() method. The loss function used is binary_crossentropy, which is commonly used for binary classification problems. The optimizer used is adam, which is an optimization algorithm that adapts the learning rate during training. The accuracy metric is also specified to evaluate the performance of the model during training.

Finally, the function returns the compiled model object.

## def load_data(filename):

The load_data function is used to load and preprocess log data from a CSV file. Here's what it does step by step:

* It takes a filename as input.
* It loads the log data from the CSV file into a pandas dataframe using the pd.read_csv() function.
* It drops any rows that contain missing data using the dropna() function.
* It drops the timestamp, host, and message columns from the dataframe since they are not relevant to the analysis using the drop() function.
* It encodes the level column, which contains categorical variables, as one-hot encodings using the pd.get_dummies() function.
* It splits the log data into features and labels. The features are all the columns in the dataframe except the anomaly column, which is the label column. The features and labels are stored in numpy arrays.
* It normalizes the feature values to have zero mean and unit variance using the np.mean() and np.std() functions.
Finally, the function returns the normalized features and labels as numpy arrays.

## def train_models(features, labels, epochs):

This function train_model(features, labels, epochs=10) trains the neural network on the preprocessed log data. The function first calls the build_model() function to create a new model, then fits the model to the training data using the fit() method. The features and labels arrays are passed as arguments to the fit() method, along with the epochs and batch_size parameters. The validation_split

Precise explanation:

The train_model(features, labels, epochs=10) function in this code is used to train the neural network model on the log data.

It first creates a new model by calling the build_model() function, which defines the architecture of the neural network.

Then, the fit() method of the model is called, passing the features and labels arrays as the training data, and the epochs and batch_size parameters are specified. The epochs parameter indicates the number of times the entire training dataset is passed through the model during training, and the batch_size parameter specifies the number of samples to be used in each batch of training data. In this case, the batch size is set to 32.

The validation_split parameter is set to 0.2, which means that 20% of the training data will be used for validation during training. The fit() method updates the weights of the neural network based on the training data and the specified loss function and optimizer.

Once the training is complete, the trained model is returned by the function. The trained model can then be used to make predictions on new data or to evaluate its performance using the evaluate() method.

## def evaluate_model:

The "evaluate_model" function takes a trained model, features, and labels as input and evaluates the accuracy of the model on the given data.

It first uses the "model.evaluate" method to compute the loss value and the accuracy value for the provided features and labels. The "verbose" parameter is set to 0 to prevent the method from printing additional information during the evaluation. The second element of the returned tuple contains the accuracy value.

The function then prints out the accuracy in percentage format using a formatted string.

In summary, the "evaluate_model" function measures the performance of a trained model on a given dataset and reports the accuracy of the model.

## def predict:

The "predict" function is used to generate predictions on a given set of features using a trained model. The function takes two inputs: the trained model and the set of features to make predictions on.

When making a prediction, the function first calls the "model.predict" method, passing in the features as an argument. This method computes the predicted probabilities for each input in the given features. In this case, the model is designed to predict a binary classification, so the output probabilities represent the likelihood that each input is classified as an anomaly.

The function then returns the predicted probabilities as an output.

After the model has generated predictions using the "predict" function, the code then uses these predictions to generate a report. The code loops through each predicted probability and checks if it is greater than a threshold of 0.5. If a predicted probability is greater than the threshold, it is considered an anomaly and its index is added to a list of anomalies. The code then prints out a report that lists the index of each anomaly and its associated predicted probability. If no anomalies are detected, the code simply prints out a message indicating that no anomalies were detected in the given dataset.

## Important notes:

In the context of this file, the features are the input data and the labels are the output data for a machine learning model. Specifically, the features are extracted from a log file and represent different attributes of each log message, such as the log level, thread, and logger. The labels indicate whether or not each log message is an anomaly.

In the load_data function, the log file is loaded into a pandas dataframe, preprocessed, and relevant features are extracted. The categorical variables in the data are encoded as one-hot encodings, and the features are normalized to have zero mean and unit variance. The resulting features and labels are returned as numpy arrays.

In the train_model function, a Keras neural network model is built using the build_model function, which specifies the architecture of the model. The model is then trained using the features and labels using the fit method, which takes the input data (features) and the output data (labels) as arguments, along with the number of epochs to train for, and other optional arguments like the batch size and validation split. During training, the model tries to learn a mapping between the features and the labels so that it can predict whether or not a given log message is an anomaly based on its attributes.

Finally, the predict function is used to make predictions on the input data using the trained model. The output of the model is a probability between 0 and 1, indicating the likelihood that each log message is an anomaly. The anomalies list is then populated with the indices of the log messages that the model predicts to be anomalous, based on a threshold of 0.5 probability. The resulting list is then used to generate a report of anomalous log messages, if any exist.

## More data sets
- [Data hub](https://github.com/logpai/loghub)
- [SEC Repo](https://www.secrepo.com/)