- [Logstash](https://www.elastic.co/webinars/getting-started-logstash)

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