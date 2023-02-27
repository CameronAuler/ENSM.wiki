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

This function build_model() is used to define the architecture of the neural network. The function creates a new instance of a Sequential model and adds four dense layers to it. The input layer has 128 neurons and expects an input with 200 features. The activation function used in this layer is the LeakyReLU function, with an alpha value of 0.3. The subsequent three layers have 64, 32, and 1 neuron respectively, with the activation function set to LeakyReLU for the first two and the sigmoid function for the final layer.

The function then compiles the model using binary cross-entropy as the loss function, the Adam optimizer, and accuracy as the evaluation metric. Finally, the function returns the compiled model.

## def load_data(filename):

This function load_data(filename) is used to load and preprocess the log data. The function first reads the CSV file specified by the filename argument into a Pandas DataFrame. It then drops any rows with missing values, and removes unnecessary columns (timestamp, host, and message) from the DataFrame.

Next, the function uses the get_dummies() method from Pandas to convert categorical variables (level) into one-hot encoded features. The anomaly column is then separated from the DataFrame and stored as the labels.

Finally, the function standardizes the feature values by subtracting the mean and dividing by the standard deviation of each column, and returns the features and labels as NumPy arrays.

## def train_models(features, labels, epochs):

This function train_model(features, labels, epochs=10) trains the neural network on the preprocessed log data. The function first calls the build_model() function to create a new model, then fits the model to the training data using the fit() method. The features and labels arrays are passed as arguments to the fit() method, along with the epochs and batch_size parameters. The validation_split

Precise explanation:

The train_model(features, labels, epochs=10) function in this code is used to train the neural network model on the log data.

It first creates a new model by calling the build_model() function, which defines the architecture of the neural network.

Then, the fit() method of the model is called, passing the features and labels arrays as the training data, and the epochs and batch_size parameters are specified. The epochs parameter indicates the number of times the entire training dataset is passed through the model during training, and the batch_size parameter specifies the number of samples to be used in each batch of training data. In this case, the batch size is set to 32.

The validation_split parameter is set to 0.2, which means that 20% of the training data will be used for validation during training. The fit() method updates the weights of the neural network based on the training data and the specified loss function and optimizer.

Once the training is complete, the trained model is returned by the function. The trained model can then be used to make predictions on new data or to evaluate its performance using the evaluate() method.

## More data sets
- [Data hub](https://github.com/logpai/loghub)
- [SEC Repo](https://www.secrepo.com/)