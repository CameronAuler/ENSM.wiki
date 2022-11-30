Logstash is an open-source and highly versatile tool used to collect and process data. 

## Input
Logstash supports over 50 [input plugins](https://www.elastic.co/guide/en/logstash/current/input-plugins.html) including sources such as beats, protocols, and services. These plugins allow data to be gathered from all over a network and sent to a central location where they are ingested by Logstash, processed, and either saved or passed to another utility for further processing. After Logstash receives data it uses filters that parse data into an organized and easily managed format. While mainly known for its uses in the [Elastic Stack](https://www.elastic.co/elastic-stack/)(*SIEM*), the data that Logstash is able to ingest is not limited to logging services. Logsstash can process data from all types of sources such as network traffic, database queries/responses, media streaming data, etc.

## Filters
Unlike many other data ingestion utilities, Logstash is able to process data using filters that utilize custom filtering functionality in addition to plugin filtering utilities such as [Grok](https://www.elastic.co/guide/en/logstash/current/plugins-filters-grok.html). With this capability, Logstash provides adaptative support for numerous projects and uses. The filtering capability paired with a large number of input formats makes Logstash one of the best tools for data ingestion.

## Output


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