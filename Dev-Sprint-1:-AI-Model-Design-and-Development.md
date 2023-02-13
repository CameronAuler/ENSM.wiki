[Dev Sprint 1 Project Board](https://github.com/users/CameronAuler/projects/5/views/1?filterQuery=milestone%3A%22Dev+Sprint+1%3A+AI+Model+Design+and+Development%22)

[ENSM Sprint 1 Demo Video Folder](https://drive.google.com/drive/folders/1nsr_DHS9hRlzODZQvG_JDEPCNSN6oWhK?usp=sharing)
***
## Overview
In the first development sprint for ENSM, our goal was to focus on the design and development of the AI analysis engine. The design aspect is the most critical part of this sprint because it lays out exactly what the AI model will be and provides a blueprint for development rather than starting with development and using a trial-and-error method. As we started to develop code we quickly came to realize that we needed to learn more about applying ML and AI using programming. While we were doing research we found a promising data set that we are able to use for the training phase of development. This was the objective of the next sprint. This data contains security event logs with data from simulated attacks. This will provide excellent training data for the ENSM AI.

## Objectives
- [x] Develop a list of decision nodes(*flags, identifiers, etc.*) to combine into neural layers. These decision nodes will filter data through the parameters that the AI has developed for analysis and threat identification.
- [ ] Map out the neural network and test the logic to make sure the model fully covers each of the areas of security that we have chosen.
- [ ] Design the coding structure to maintain project organization and best fit the needs of the AI model.
- [ ] Complete the code for the AI Model

- [x] Find a complete training and testing data set (*objective of sprint 1*).
- [x] Identify an activation function (*Leaky/modified ReLU function*)
- [x] Decide that Keras is a better option than PyTorch and TensorFlow.
- [x] Continue research into AI development for log analysis.

## Decision Nodes/Flags
To help us develop our neural network design we researched possible anomalies or metadata items to analyze. These will become the Neurons that make up the hidden layers of the ENSM neural network. The flags that these nodes will act as have a threshold with a ceiling and floor value. Any logs with values outside the threshold get flagged.

- Abnormal URLs, URL query strings and fragments, and HTTP requests.
- Unrecognised user agents
- HTTP failed authentication codes(401, 403), invalid request codes(400), internal server error(500).
- Successful and failed user logins, log-offs, and user account activity(change or delete account).
- Sudo actions
- service failures

## Data Sets
While researching data sets for any that align with the purposes of ENSM I came across some good databases filled with datasets. The following links are for those data bases or good cybersecurity datasets.

- [Awesome-Cybersecurity-Datasets](https://github.com/shramos/Awesome-Cybersecurity-Datasets#network-traffic)
- [EDGAR Log File Data Sets](https://www.sec.gov/about/data/edgar-log-file-data-sets)
- [Top 10 Datasets For Cybersecurity Projects](https://analyticsindiamag.com/top-10-datasets-for-cybersecurity-projects/)
- [Real-CyberSecurity-Datasets](https://github.com/gfek/Real-CyberSecurity-Datasets)
- [UCI Machine Learning Repo](https://archive.ics.uci.edu/ml/index.php)

## Most Promising Data Sets

The [Comprehensive, Multi-Source Cyber-Security Events](https://csr.lanl.gov/data/cyber1/) data set. 

![](https://github.com/CameronAuler/ENSM/blob/66a21862de9cc1f41618e7ed46f118046f20512b/Files/Comprehensive%20multi-source%20cybersecurity%20events.png)

The [Unified Host and Network Data Set](https://csr.lanl.gov/data/2017/).

![](https://github.com/CameronAuler/ENSM/blob/4f10d9eb35f1704f87485e28b04e421b02c00eed/Files/Unified%20Host%20and%20Network%20Data%20Set.png)

## What is Machine Learning?
Machine learning (ML) is the process of translating data into a numerical representation and then finding patterns within those numbers. Rather than taking an input and a set of rules to produce an output like regular programming, machine learning takes the input and the output to produce the rules as accurately as possible. Machine learning is a sub-field within the broader field of artificial intelligence.

![](https://github.com/CameronAuler/AI/blob/66f39d141f799a70033f357ecfbaf966c56e053c/images/AI%20fields%20chart.png)

## Why use Machine Learning?
If a simple rule-based system can be built for the problem you are trying to solve that doesn't require ML then that is what should be done; ML should only be used when it is applicable. Some applications of ML include problems with long lists of rules, continually changing environments, and discovering insights with large collections of data.

ML should not be used when the process or pattern needs to be explained, traditional programming would be more effective/efficient, errors are unacceptable, and when there is not much data available. ML models can be incredibly complex and require a lot of data to be trained properly. ML output is also unpredictable.

## Machine Learning vs. Deep Learning
Machine learning is typically used for structured data. If the data can be split into rows and columns then use ML. A common example algorithm would be a gradient-boosted machine ([eXtreme Gradient Boosting](https://github.com/dmlc/xgboost)). Deep learning (DL) is typically used for unstructured data such as images and natural language (text). Deep learning processes this data using algorithms called [[ neural networks ]]. Some common algorithms for ML and DL include . . .

| ML Algorithms (shallow algorithms) | DL Algorithms |
| ------------- | ------------- |
| Random Forest | Neural Networks |
| Gradient Boosted Models | Fully Connected Neural Networks |
| Naive Bayes | Convolutional Neural Network |
| Nearest Neighbor | Recurrent Neural Network |
| Support Vector Machine | Transformers |
> There are many more algorithms, these are just the most common.

## Deep Learning
Deep learning is a subfield of machine learning that is concerned with algorithms inspired by the structure and function of the brain, called artificial neural networks. Deep learning models consist of multiple layers of interconnected nodes, called artificial neurons, which process information in a way that is meant to resemble the workings of the human brain. These models are trained using large amounts of data and an optimization algorithm to make predictions or decisions based on input data.

## The Leaky ReLU Activation Function
The leaky ReLU (rectified linear unit) activation function is one of the most commonly used activation functions in deep learning. It is a non-linear function that is applied element-wise to the output of each neuron in a neural network layer. The purpose of the activation function is to introduce non-linearity into the output of each neuron, allowing the neural network to learn complex relationships between inputs and outputs.

The leaky ReLU activation function is similar to the standard ReLU activation function, which outputs 0 for negative input values and the input value for positive input values. The leaky ReLU function, on the other hand, allows a small, non-zero gradient for negative input values, which helps to mitigate the problem of the dying ReLU. The dying ReLU problem refers to a situation where some neurons in a neural network can become stuck in the "off" state, with a zero activation and gradient, leading to poor performance.

The leaky ReLU activation function is defined as:

```
f(x) = alpha * x for x < 0
       x for x >= 0
```

![](https://github.com/CameronAuler/ENSM/blob/fbb2806789c6f93369128add63522a4a97198314/Files/Leaky%20ReLU.png)

where "alpha" is a small, positive value, typically set to 0.01. This value determines the slope of the function for negative input values, allowing a small amount of information to flow through the neuron even when the input is negative.

The leaky ReLU activation function is a commonly used activation function in deep learning that helps to overcome the problem of the dying ReLU and improve the performance of neural networks. By introducing a small, non-zero gradient for negative input values, the leaky ReLU function allows for more information to flow through the network, allowing it to learn complex relationships between inputs and outputs.

- [LEAKYRELU - PyTorch](https://pytorch.org/docs/stable/generated/torch.nn.LeakyReLU.html)
- [Leaky ReLU Function](https://machinelearning.wtf/terms/leaky-relu/)
- [Activation Functions: Sigmoid, Tanh, ReLU, Leaky ReLU, Softmax](https://medium.com/@cmukesh8688/activation-functions-sigmoid-tanh-relu-leaky-relu-softmax-50d3778dcea5)
- [The Dying ReLU Problem, Clearly Explained](https://towardsdatascience.com/the-dying-relu-problem-clearly-explained-42d0c54e0d24)

## PyTorch

PyTorch is a machine learning framework that was based off of the existing Torch library. It was released in September of 2016 and is one of the leading machine learning frameworks in use. As you could guess, PyTorch uses Python, so the ability to seamlessly integrate packages such as matplotlib (data manipulation and visualization package), scikit (data manipulation package), and numpy (mathematics package) makes the development process incredibly streamlined. These packages even synergize with each other with functions that convert datatypes back and forth seamlessly (Tensor -> numpy array and vice versa) using functions with the syntax `tensorname.numpy()`.

### Fundamentals
In order for a machine to learn, data presented must be put into a form that a computer understands; to do so we must make the data into numbers. In PyTorch, the conversion of data into numbers leads us right to Tensors. To effectively use PyTorch, or any deep learning and machine learning framework, it is essential to understand the fundamental datatypes used in this field, and Tensors are the main datatype.

## Tensors

The main datatypes used are as follows:

* Scalars
* Vectors
* Matrices
* Tensors

While all of these are important to ML and DL, tensors will be the focal point of the rest of this fundamentals section.

A Tensor is an algebraic object that describes a multilinear relationship between sets of algebraic objects related to a vector space. This essentially means that they can describe almost anything, given that it is possible for the data source to be broken down into numbers. 

It is easier to describe this using an example:

![image](https://user-images.githubusercontent.com/65420134/218373150-8a8cb321-1513-420b-906f-c4ea97cfafe3.png)

As you can see, a Tensor is an array of arrays, these arrays vary in size and can be almost any size, so long as the dimensions described work mathematically.

To create a PyTorch tensor write as follows:

`Tensor = torch.tensor([[1,2,3], [3,6,9], [2,4,6]]])`

Very straightforward!

There are other methods to do so if you want to create something less manually:

* Random Tensors -> ` Tensor = torch.rand(3,4) ` (This would create a tensor with the dimensions 3 by 4)
* Zeros  Tensors -> ` Zeros = torch.zeros(size=(3,4)) ` (This would create a tensor of the described dimensions simply full of zeroes, useful for recreating the shapes of existing tensors)
* Ones Tensors -> ` Ones = torch.ones(size=(3,4)) `
* Tensors at a range -> ` tensor = torch.arange(1,12) ` can also use built in functionalities: ` tensor = torch.arange(start=1, end=1100, step=77) `
* Tensors like (creates a tensor mimicking the shape of an existing tensor) -> ` tensorcopy = torch.zeros_like(input= existingtensorname) ` 

These are the main ways of creating tensors, but there are combinations of them that you can use that gives you excellent control over your data. 

When using PyTorch, and tensors therein, the datatype of the tensors are incredibly important. 

The three most common errors when dealing with Tensors are as follows:
1. Tensors not the right datatype
2. Tensors not the right shape
3. Tensors not on the right device 

(More on shape and device later)

There are many datatypes that tensors can be, for the sake of space, I will provide a link to them instead of writing them all out:

* Datatypes: https://pytorch.org/docs/stable/tensors.html 

Certain datatypes have limitations on the operations you can conduct on them; the best way to understand which have these limitations is simply to experiment with them.

With that being said, it is important to know that PyTorch gives you control over the datatypes of your tensors.

To create a tensor of a defined data type, do as follows:

* ` float_32_tensor = torch.tensor([3,6,9], dtype = torch.float32) `

You can find the datatype of a tensor by doing as follows:

* ` tensor.dtype `

You can even change the datatype of an existing tensor like so:

* ` newtensor = oldtensor.type(torch.float16) `

This syntax can be used to find other attributes of tensors:

* ` tensor.dtype `
* ` tensor.shape `
* ` tensor.device `

As mentioned above, tensors have attributes of device and shape:

* Shape describes the dimensions of a tensor, such as the 3 by 4 we created above. 
* Device describes what device the tensor is operating on, such as cpu, gpu, or tpu. 

Now what exactly is the shape of a tensor?

The shape of a tensor is the description of its dimensions.

For a great explanation, I will provide you with this screenshot of a post I found on stack overflow that words it very nicely:

![image](https://user-images.githubusercontent.com/65420134/218377120-b0f83ad9-c425-414d-b8bf-0b4c33d6e9e9.png)

The device of a tensor describes the computational object that will be handling its operations. This can be CPU, GPU, or TPU (tensor processing unit, yes they have those specifically for math like this)

IT IS IMPORTANT TO NOTE THAT TENSORS MUST BE ON THE SAME DEVICE TO OPERATE WIH EACH OTHER

### Tensor Operations

Now that we know how to create tensors and find out their attributes, its time to examine how they interact with each other:

Tensor Operations:
* Addition
* Subtraction
* Multiplication (element-wise)
* Division
* Tensor Multiplication

The best way to show how these work is with examples:

Addition:

* ` tensor + 10 ` would yield the original tensor with ten added to every element

Subtraction;

* ` tensor - 10 ` would yield the original tensor with ten subtracted from every element

Multiplication (element-wise):

* ` tensor * 10 ` would yield the original tensor with every element multiplied by 10

Division:

* ` tensor / 10 ` would yield the original tensor with every element divided by 10

Pretty simple!

Matrix Multiplication (or dot product) is a bit more complicated.

I would advise you to go to this site and use the example to understand how this works:

* Example: https://www.mathsisfun.com/algebra/matrix-multiplying.html 

### functions are optimized and faster

Useful visualization tool: http://matrixmultiplication.xyz/ 

### Rules that need to be satisfied for matrix multiplication:

### 1. inner dimensions must match:
- (3,2) @ (3,2) wont work
- (2,3) @ (3,2) will work
- (3,2) @ (2,3) will work 

2. The resulting matrix has the shape of the outer dimensions:
- (2,3) @ (3,2) -> (2,2)
- (3,2) @ (2,3) -> (3,3)

### one of the most common errors are shape errors

#### To fix shape issues, we can manipulate the shape of our tensors using transpose

The transpose switches the axes or dimensions of a given tensor

This uses the ` tensor.T ` to transpose. It basically flips the dimensions, so a (2,3) would become a (3,2) and vice versa. 

There are other tensor manipulation abilities in PyTorch, and they are very important:

### Reshaping, stacking, squeezing and unsqueezing tensors

* reshaping - reshapes input tensor to a defined shape
* view - return a view of an input tensor of a certain shape but keep the same memory as the original tensor 
* Stacking - combine multiple tensors on top of each other (vstack) or side by side (hstack) https://pytorch.org/docs/stable/generated/torch.stack.html 
* Squeeze - removes all 1 dimensions from a tensor
* unsqueeze - add a 1 dimension to a tensor
* permute - Return a view of the input with dimensions permuted (swapped) in a certain way

This is only a basic rundown of my findings. For a full interactive jupiter notebook, click here:

* [Notebook](https://github.com/CameronAuler/ENSM/blob/main/Files/Research/00_Pytorch.ipynb)












## Development Troubleshooting
When attempting to install Pytorch and Tensorflow Python version 3.11 did not support those tools and I couldn't quite figure out how to switch between different python versions. I tried adding Python 3.9 and 3.10 to the environment variables path, but it did not work. The following resources were used while trying to solve this issue.

- [This video did not address my problem.](https://www.youtube.com/watch?v=wCuJncQsXxI)
- [Tools I needed to download for PyTorch](https://developer.nvidia.com/cuda-11-6-0-download-archive?target_os=Windows&target_arch=x86_64&target_version=11&target_type=exe_local)
- [PyTorch Download Site](https://pytorch.org/get-started/locally/)

## Development Resources
- [[ Development ]]
- [[ Neural Networks ]]
- [[ PyTorch ]]

## Resources
- [Log Analysis Basics](https://pestleanalysis.com/log-analysis/)
- [Log file analysis: What to look for](https://log-hero.com/docs/beginners-guide-to-log-file-analysis)
- [Log Analysis flags](https://www.sans.org/brochure/course/log-management-in-depth/6)
- [Machine Learning for Log Analysis](https://www.youtube.com/watch?v=5aovmNf3s2Q)
- [How to Analyze Logs Using Artificial Intelligence](https://www.logicmonitor.com/blog/how-to-analyze-logs-using-artificial-intelligence)
- [Log Analysis with Machine Learning: An Automated Approach to Analyzing Logs Using ML/AI](https://www.zebrium.com/blog/part-1-machine-learning-for-logs)