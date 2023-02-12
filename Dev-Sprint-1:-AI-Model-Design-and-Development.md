[Dev Sprint 1 Project Board](https://github.com/users/CameronAuler/projects/5/views/1?filterQuery=milestone%3A%22Dev+Sprint+1%3A+AI+Model+Design+and+Development%22)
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

The [Comprehensive, Multi-Source Cyber-Security Events](https://csr.lanl.gov/data/cyber1/) data set contains 

![](https://github.com/CameronAuler/ENSM/blob/66a21862de9cc1f41618e7ed46f118046f20512b/Files/Comprehensive%20multi-source%20cybersecurity%20events.png)

The [Unified Host and Network Data Set](https://csr.lanl.gov/data/2017/) is a huge collection of logs from a specific institution. These events have been anonymized, but they remain usable for machine learning.

![](https://github.com/CameronAuler/ENSM/blob/4f10d9eb35f1704f87485e28b04e421b02c00eed/Files/Unified%20Host%20and%20Network%20Data%20Set.png)

## AI and Machine Learning
This is a link to my notes on [Machine Learning and Deep Learning](https://github.com/CameronAuler/AI/wiki/Machine-Learning-and-Deep-Learning).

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