The ENSM project is a network security analytics engine integrated with artificial intelligence that provides enhanced network monitoring and threat detection capabilities. As an important and adaptive component in network security data analysis pipelines, ENSM uses custom logging and security configurations allowing network admins or the SOC to customize their network analytics to their liking. With an AI-enhanced analysis engine built for recognizing potential security threat events, ENSM delivers insightful findings, and organized network data. ENSM will use Python 3 accompanied by the AI utilities PyTorch, Tensorflow, and Keras. Depending on our timeframe for the completion of this project, a UI may be developed to replace the UI stack component.

## How Does ENSM work?
Much like Elasticsearch, ENSM gets passed logs/network data from hosts on a network through Logstash which is a log-gathering engine that uses beats(*local log parsing utilities*) installed on all of the different systems on the network to access their logs. The data that ENSM receives is then processed through the ENSM AI-enhanced analysis engine which finds patterns in the logs and determines if there is a potential security threat event happening. The data is then passed to a UI interpreter which displays the data to the user interface.

## More About ENSM
| ENSM Website | ENSM Development Updates | Abstract, Problem, and Purpose | Capstone Deliverables |
| ------------ | ------------------------ | ------------------------------ | --------------------- |
| [cameronauler.github.io/ENSM](https://cameronauler.github.io/ENSM/)| [ENSM Dev Docs Drive](https://drive.google.com/drive/folders/1ptprQYXLXv0Hl2C37Sg_OUhTjtzg9hfi?usp=sharing) | [[ Abstract, Problem, and Purpose ]] | [[ Capstone Deliverables ]] |

### Project Phases
| Phase Documentation | Contents/summary |
| ------------------- | ---------------- |
| [[ Research and Design ]] | The research that was done in preparation for the development of ENSM and the planning/design that will give us a  blueprint of what ENSM should be. This includes research about AI and deep learning, research about the Python programming language and its AI modules/capabilities, the design of the software and how each aspect will function with one another, and the design of how the ENSM software will interact with dependencies such as Logstash, beats and the overall network. |
| [[ Testing Environment ]] | All of the configuration documentation for the testing environment that was used to test ENSM including networking, system configuration for each individual system, and the purpose of each system in relation to ENSM. |
| [[ Pipeline Configuration ]] | The steps that were taken to configure each aspect of the logging pipeline that we configured for ENSM including elements of the elastic stack that were used, and how the data is transferred and interpreted. |
| [[ Development ]] | The process of developing the ENSM software, how we did it, what tools we used, problems/bugs that we ran into along the way, and the code. |
| [[ Training and Testing ]] | Our findings from the training and testing of the ENSM software. This will include the analysis of functionality, efficiency, accuracy, etc. |
| [[ UI ]] |  |
| [[ Documentation ]] | All of the dependencies, commands, installation steps, and configuration steps needed to be able to use ENSM. Whether you are a new user or a returning one, this is the place you need to go if you have technical questions. |


