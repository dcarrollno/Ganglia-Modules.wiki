**GangliaRest Options**

Our web app fronting Ganglia Gweb was really beginning to take shape. We accept API requests, combine a cache system with a metric lookup and appear to be scaling well. We began retiring some Nagios checks as these were becoming redundant now that we could do both performance trending and alerting in one check. But, many settings were burned into code. For example:
- Our Redis cache expiration - how often should we expire entries? 
- Our Indexer frequency - how often should it run? 
- Our RRDtree location - we should allow folks to configure this to meet their needs.
- etc...

