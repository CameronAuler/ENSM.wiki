The ENSM project is a network security analytics engine integrated with artificial intelligence that provides enhanced network monitoring and threat detection capabilities. As an important and adaptive component in network security data analysis pipelines, ENSM uses custom logging and security configurations allowing network admins or the SOC to customize their network analytics to their liking. With an AI-enhanced analysis engine built for recognizing potential security threat events, ENSM delivers insightful findings, and organized network data. ENSM will use Python 3 accompanied by the AI utilities PyTorch, Tensorflow, and Keras. Depending on our timeframe for the completion of this project, a UI may be developed to replace the UI stack component.

## How Does ENSM work?
Much like Elasticsearch, ENSM gets passed logs/network data from hosts on a network through Logstash which is a log-gathering engine that uses beats(*local log parsing utilities*) installed on all of the different systems on the network to access their logs. The data that ENSM receives is then processed through the ENSM AI-enhanced analysis engine which finds patterns in the logs and determines if there is a potential security threat event happening. The data is then passed to a UI interpreter which displays the data to the user interface.

## More About ENSM
| ENSM Website | ENSM Development Documents | Abstract, Problem, and Purpose |
| ------------ | -------------------------- | ------------------------------ |
| [cameronauler.github.io/ENSM](https://cameronauler.github.io/ENSM/)| [ENSM Dev Docs Drive](https://drive.google.com/drive/folders/1ptprQYXLXv0Hl2C37Sg_OUhTjtzg9hfi?usp=sharing) | [[ Abstract, Problem, and Purpose ]] |

### Project Phases
| Phase | Description |
| ----- | ----------- |
| [[ Research ]] | Machine learning, deep learning, python AI development, etc. all of the sources we learned from to complete the project. |
| Design |  |
| Logging Configuration |  |
| AI Development | Developing an AI model that analyzes the incoming data and assesses it to determine potential security threats. |
| UI Development | Developing a clean and user-friendly UI that allows users to parse through log/network data, understand the AI assessments, and react in a timely manner to any potential security threats. |
| Integration | Combining all of these project aspects into one piece of software. |
| Testing | Testing the software to make sure it satisfies security and functionality standards as well as our own. |

