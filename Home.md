- [Logstash](https://www.elastic.co/webinars/getting-started-logstash)

## Overview
The ENSM project is a network security analytics engine integrated with artificial intelligence that provides enhanced network monitoring and threat detection capabilities. As an important and adaptive component in network security data analysis pipelines, ENSM uses custom logging and security configurations allowing network admins or the SOC to customize their network analytics to their liking. With an AI-enhanced analysis engine built for recognizing potential threats or issues, ENSM delivers insightful findings, and organized network data.

## How Does ENSM work
Much like Elasticsearch, ENSM gets passed logs from all hosts on a network by Logstash which is a log-gathering engine that uses beats(*local log parsing utilities*) installed on all of the different systems on the network to access their logs. The data that ENSM receives is then processed through 

ENSM will be using Python 3 complemented by React and FastAPI for the user interface and Tensorflow configured with Kera for the artificial intelligence aspect of the project. When selecting the tools we will be using for the UI, we chose React because it provides maximum customizability for interface design and it is compatible with many different platforms providing future opportunities to expand platforms. For the sake of simplicity, we chose Tensorflow because while it is a less complex and customizable utility it is user-friendly which will be helpful for our first AI project.

### Project Phases
| Phase | Description |
| ----- | ----------- |
| Research & Design | Researching AI Deep Learning, Advanced Python, React, and FastAPI, the development of a SIEM, and the development of an AI model. Designing the project, in what steps the project will be done, how the user will interact with ENSM, and how the ENSM will operate. |
| SIEM Development | Developing the client-to-server connection needed to send logs and other data, the actual transfer of data between machines, the collection of data from a client, and the processing of that data. |
| AI Development | Developing an AI model that analyzes the incoming data and assesses it to determine potential security threats. |
| UI Development | Developing a clean and user-friendly UI that allows users to parse through log/network data, understand the AI assessments, and react in a timely manner to any potential security threats. |
| Integration | Combining all of these project aspects into one piece of software. |
| Testing | Testing the software to make sure it satisfies security and functionality standards as well as our own. |
