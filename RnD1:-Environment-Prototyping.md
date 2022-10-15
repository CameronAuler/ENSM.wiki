## Initial Prototyping
Initially, ENSM was going to be an entire log collection and analysis system integrated with AI and an extremely user-friendly UI, however, the scope of this project instance was much too difficult given that large corporations were achieving little innovative progress on similar projects. The initial prototyping was to develop a system of gathering networking security logs and delivering them to our AI-enhanced analysis engine. The code for the network prototyping is below . . .

[Prototype Code from before shifting of scope.](https://github.com/CameronAuler/ENSM/wiki/RnD1%3A-Code)

## Shift In Scope
While researching the elastic stack, four separate attempts were made to meet the proper configuration standards for an ENSM testing environment. The first prototype failed because of system image issues where we were unable to get the server started and functioning. The second prototype failed because there were configuration issues with some of the methods that were used. The third prototype failed because the elastic stack was installed on the ubuntu server shell and needed access to a browser to configure Kibana, but no other system that was able to communicate with the server could navigate to it so we had to use windows server 2019 since it was the only GUI system available at the time. We got elasticsearch and Kibana installed and we were able to access the Kibana configuration page which is where we currently are in terms of progress.

![](https://github.com/CameronAuler/ENSM/blob/712cdc8f48c12f4a374fd60d06e4076d46262b24/Images/elastic-stack-prototyping.png)

All of the configurations were performed using the elastic stack [DOCUMENTATION](https://www.elastic.co/guide/en/elastic-stack/current/installing-elastic-stack.html).