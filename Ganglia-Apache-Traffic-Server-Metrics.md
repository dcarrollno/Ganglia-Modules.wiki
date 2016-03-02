## Ganglia Apache Traffic Server Metrics

I threw this python metric module together as we were quickly deploying a "CDN in a box" solution out in Asia to handle specific requirements for a customer base there. We elected to use Apache Traffic Server and thankfully that platform provides substantial metrics available in .json format. This metric module will take that info and allow Ganglia to trend specific metrics of interest.  

