- [Logstash](https://www.elastic.co/webinars/getting-started-logstash)

In this section, we will go over log parsing using Log Stash.

Log Stash has a lot of tools for gathering logs, hence the name. 
The main way it gathers logs is using instances called shippers. Shippers are configured to gather specific logs and then send them to an output location. 

They mainly send the output to the Elasticsearch for storage. Logstash takes input from the following sources −
- STDIN
- Syslog
- Files
- TCP/UDP
- Microsoft windows Eventlogs
- Websocket
- Zeromq
- Customized extensions