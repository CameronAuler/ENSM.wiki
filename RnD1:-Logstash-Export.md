This Page is meant to examine the capabilities of exporting data from Logstash for further manipulation:


This article is what we need to do in the future:

[Logstash Ruby Filter](http://vrepin.org/vr/Logstash-filter-external-script/)

* We will have our log manipulation scripts written in py, which will be fed info from logstash. 
* We will create a Ruby filter to send the desired logs to our Python file.
* File will then run and do whatever it is we need. 