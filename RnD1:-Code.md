For the first ENSM research and design project, the main goal of the ENSM team was to test out the validity and scope of our idea and refine a more detailed and accurate plan. We created the following scripts in order to test how we would develop the major aspects of a SIEM. 

## Main Concepts

To start this process, client and server connection scripts were created:

[CLIENT-SERVER SCRIPTS](https://github.com/CameronAuler/ENSM/tree/main/Code/Networking)

* ensm-client.py: This script is for an end node that logs will be collected from. The goal of this script is to establish a connection with a server endpoint that will be acting as a collection hub for our log ingestion. This script uses Python's socket module, OS module, and Time module to build a ground up custom connection that we can use to streamline the log collection process and only send exactly what we need at the most efficient speed possible. 
* ensm-server.py: This script is built for the log ingestion endpoint. This script uses Python's socket module, OS module, and Time module to handle incoming connections and what to do with data in a custom format to meet our needs in the most efficient way possible. 


After the initial connection scripts were created, we moved on to brainstorm how the next phase, actual data/log ingestion would work out. To start this process, we examined common log structures and created parsing scripts to handle the collection:

[LOG-PARSING SCRIPTS](https://github.com/CameronAuler/ENSM/tree/main/Code/Analysis)

* Analysis.py: This script is a general starting point that we used to begin log manipulation. This script focuses on examining a log file and manipulating it in a way that we could use to effectively store and manipulate log data for further use.
* Windowslogparse.py: This script takes a windows log and formats it into an exportable format that we can use for later manipulation. This script was built off of Analysis.py and is a proof of concept for our log manipulation efforts. We will use this as a point of reference for collecting and manipulating future collected logs. This script uses class objects and base python concepts to parse data into a readable and ingestible format for future analyzing. 


SUPPORTING CONCEPTS:

This section is all about supplemental code that we used to research and investigate the functionalities that we will be using to create our AI. This is all meant to deepen our understanding of the processes that go on behind the scenes in case we need to manipulate logs/data down the line in order to debug/enhance our AI's cognitive abilities. 

[PARSING (Continued)](https://github.com/CameronAuler/ENSM/tree/main/Code/Networking/system)

* These files dig a little more into collecting individual aspects fro logs. Goal was to dig into grabbing specific parts of logs/ specific logs. 

[CLIENT SERVER CHAT](https://github.com/CameronAuler/ENSM/tree/main/Code/Networking/chat)

* These programs made a socket chat to deepen our understanding of client server socket connections and data transfer in general



