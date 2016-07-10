
I threw this Python metric module together as we were quickly deploying a "CDN in a box" solution out in Asia to handle specific requirements for a customer base there. We elected to use Apache Traffic Server and thankfully that platform provides substantial metrics available in .json format. This metric module will take that info and allow Ganglia to trend specific metrics of interest.  

[Ganglia Apache Traffic Server - Get the module](https://github.com/dcarrollno/Ganglia-Modules/tree/master/Apache_Traffic_Server)

![Ganglia Apache Traffic Server Cache Misses Report](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/ats_misses.jpg)

![Ganglia Apache Traffic Server Responses Report](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/ats_responses.jpg)