**GangliaRest Options**

Our web app fronting Ganglia Gweb was really beginning to take shape. We accept API requests, combine a cache system with a metric lookup and appear to be scaling well. We began retiring some Nagios checks as these were becoming redundant now that we could do both performance trending and alerting in one check. But, many settings were burned into code. For example:
- Our Redis cache expiration - how often should we expire entries? 
- Our Indexer frequency - how often should it run? 
- Our RRDtree location - we should allow folks to configure this to meet their needs.
- etc...

The config file, set to live as /etc/GangliaRest.cfg looks like:

    # Configuration file for the GangliaRest Service
    #
    # This config file is read only once at startup. You must run
    # service GangliaRest restart to re-read any changes.
    #
    # See the README for more info on options below
    # or: https://github.com/dcarrollno/Ganglia-Modules/tree/master/GangliaRest

    [Globals]
    # IP to listen on -typically 0.0.0.0, but can specify an internal IP
    restHost=0.0.0.0

    # Port to listen on
    # Note, this should be on an internal interface, not exposed to the web
    restPort=8653

    # Log file and location to send debugging info to
    logfile=/var/log/GangliaRest.log

    # Log Level: DEBUG, INFO, WARN, CRIT
    logLevel=DEBUG

    # State file - where we will print simple metrics around reqs, resps, errors
    statsFile=/tmp/gangliaRest.state

    # Your domain name here - we use this for fqdn metrics
    domain=example.com

    # Directory where RRDs are stored -typically /var/lib/ganglia/rrds
    rrdDir=/var/lib/ganglia/rrds

    [Redis]
    # Redis Host, typically localhost for this setup
    redisHost=localhost

    # Redis Port, typically 6379
    redisPort=6379

    # Redis DB - here you can set a DB instance if you have more than one running
    redisDb=1

    # RedisTtl - Set a cache expiration on indexed directories
    redisTtl=86400

    # Redis Password
     redisAuth=redispw

    [Indexer]
    # IndexFreq - how often in secs should the Ganglia RRD fs be indexed into Redis. Default 3600
    indexFreq=300

The options above can be found scattered around the code examples we've been viewing in the past parts of this article. But, by implementing the config, we could more easily make changes to our implementation as needed. We could also consider making our API public such that other users would not need to edit code to make changes. 

This article was a brief step through what my team has found to be a handy add-on to Ganglia and Nagios. I of course did not illustrate all of the code but that can be found either at python.org's [Pypi](https://pypi.python.org/pypi/gangliarest) or by reviewing it on [Github](https://github.com/dcarrollno/Ganglia-Modules/tree/master/GangliaRest/gangliarest).

Next: [Fun example using OSX Desktop Noticiations](https://github.com/dcarrollno/Ganglia-Modules/wiki/Ganglia-Rest-API:-Part-V---Notification-Fun)
