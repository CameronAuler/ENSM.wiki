R&D PROJECT 1 CODE:

In this phase of our project, we aimed to create the networking and communications scripts and layout how our machines will communicate at the very base level. 

To start this process, client and server connection scripts were created:

[CLIENT-SERVER SCRIPTS](https://github.com/CameronAuler/ENSM/tree/main/Code/Networking/sender-receiver)

* Sender: This script is for an end node that logs will be collected from. The goal of this script is to establish a connection with a server endpoint that will be acting as a collection hub for our log ingestion. This script uses Python's socket module, OS module, and Time module to build a ground up custom connection that we can use to streamline the log collection process and only send exactly what we need at the most efficient speed possible. 
* Receiver: This script is built for the log ingestion endpoint. This script uses Python's socket module, OS module, and Time module to handle incoming connections and what to do with data in a custom format to meet our needs in the most efficient way possible. 



