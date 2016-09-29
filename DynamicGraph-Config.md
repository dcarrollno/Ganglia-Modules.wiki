### DynamicGraph Configuration

I opted to add a configuration file to my DynamicGraph program to more easily allow team members to manage dynamic metrics, rather than hacking at the code. The configuration is simple, lives as /etc/DynamicGraph.cfg and contains various configurable options.

    # Ganglia DynamicGraph
    #     by: Dave Carroll
    #
    # This program dynamically sweeps Ganglia metrics as defined
    # in this config file.
    #

    [Globals]
    # Where we hold dynamically generated json
    GraphDir =/var/www/html/ganglia3/graph.d
    # Where we hold the RRD databases Ganglia uses
    RRDDIR =/var/lib/ganglia/rrds
    # Logfile for debugging
    logfile =/var/log/Dynamic_Graph.log
    # Frequency of DynamicGraph Sweeper - will run every 60 secs by default
    runTime=60
    # Expiration time of metrics - 60 seconds by default
    expireTime=60
    # How many metrics purged on each sweep - where we trend number purged
    purged_metric_count=/tmp/purged_metric_count
    # How many errors encountered on each sweep - where we trend number of errors
    purged_error_count=/tmp/purged_error_count
    # Number of top metrics  to display (default 5)
    argrets=5
    ;
    ;
    [Redis_Config]
    # CacheEngine to hold app_ids to name lookups
    cacheEngine=redis
    # Redis Port listening on localhost
    redisPort=6379
    # Redis password for this db
    redisAuth=xxxxx
    ;

    # Below we define our clusters and metrics to dymamically sweep. Each cluster is defined in a top
    # section. Below that, we define which metrics are to be dynamic and swept.
    # Each cluster is prefixed with Cluster_ and the name must match an
    # actual cluster name.
    ;
    [Cluster_API_CAN01]
    metrics=api_top5_http_events,api_top5_https_events,api_top5_mobile_http_events,api_top5_mobile_https_events
    ;
    [Cluster_API_BRI05]
    metrics=api_top5_http_events,api_top5_https_events,api_top5_mobile_http_events,api_top5_mobile_https_events
    ;
    [Cluster_API_SFO05-2]
    metrics=api_top5_http_events,api_top5_https_events,api_top5_mobile_http_events,api_top5_mobile_https_events
    ;
    [Cluster_API_NYC01]
    metrics=api_top5_http_events,api_top5_https_events,api_top5_mobile_http_events,api_top5_mobile_https_events
    ;
    [Cluster_API_JAP01]
    metrics=api_top5_http_events,api_top5_https_events,api_top5_mobile_http_events,api_top5_mobile_https_events
    ;
    [Cluster_API_CHI01]
    metrics=api_top5_http_events,api_top5_https_events,api_top5_mobile_http_events,api_top5_mobile_https_events
    ;

In the above config, we have globals that are self-explanatory. The metrics configuration section is key. Here, we prefix with a cluster name (The cluster containing the metrics we want to sweep and is an exact match with what we would find in /var/lib/ganglia/rrds/CLUSTER_API_CHI01, for example.  The actual metrics we want to define as being dynamic are then listed, comma-separated and targeted by DynamicGraph to work with.  

Because each cluster contains a number of nodes, which then contain a number of metrics, we create instance objects in DynamicGraph defined as node_metric under each cluster. So instance objects would exist for say webserver101_api_top5_http_events and so on.  

[Final Product] (https://github.com/dcarrollno/Ganglia-Modules/wiki/Part-V-The-Final-Product)