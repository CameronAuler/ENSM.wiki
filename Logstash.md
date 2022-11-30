Logstash is an open-source and highly versatile tool used to collect and process data. 

## Input
Logstash supports over 50 [input plugins](https://www.elastic.co/guide/en/logstash/current/input-plugins.html) including sources such as beats, protocols, and services. These plugins allow data to be gathered from all over a network and sent to a central location where they are ingested by Logstash, processed, and either saved or passed to another utility for further processing. After Logstash receives data it uses filters that parse data into an organized and easily managed format.

Log Stash has a lot of tools for gathering logs, hence the name. 
The main way it gathers logs is using instances called shippers. Shippers are configured to gather specific logs and then send them to an output location. 

They mainly send the output to Elasticsearch for storage. Logstash takes input from the following sources −
- STDIN
- Syslog
- Files
- TCP/UDP
- Microsoft windows Eventlogs
- Websocket
- Zeromq
- Customized extensions

## Resources
- [Logstash 101: Using Logstash in a Data Processing Pipeline](https://www.bmc.com/blogs/logstash-using-data-pipeline/)
- [Logstash Output](https://www.elastic.co/guide/en/logstash/current/output-plugins.html)