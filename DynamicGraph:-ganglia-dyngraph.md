**Ganglia DynamicGraph Open Source Package**

The version of DynamicGraph I use for my team and business contains some proprietary classes, modules and logic which I have removed from the freely available version I named [ganglia-dyngraph](https://pypi.python.org/pypi/ganglia-dyngraph).  The free version contains everything you need to get basic dynamic graphs working on your Gweb server. This article explains installing and configuring ganglia-dyngraph.  If you would like additional hints and information around dynamic graphs in Ganglia, see my [other article](https://github.com/dcarrollno/Ganglia-Modules/wiki/Overview:-Ganglia-Dynamic-Metrics%3F) on how we use it at work. 

The idea behind ganglia-dyngraph is simple. Daemonize a background process that checks defined metrics for freshness, removes expired ones from your system, obtains values from current metrics, ranks them, and creates dynamic .json report graphs based upon those results. Be sure to view the [updated README](https://github.com/dcarrollno/Ganglia-Modules/blob/master/Ganglia-DynGraph/ganglia-dyngraph/README.txt) included with the source.

Before beginning I should write that this package is directed primarily toward CentOS 6.x or Red Hat based platforms. The included init script and logic is specific to those platforms however one can adapt things for other LINUX platforms as needed. 

Requirements: CentOS 6.x (or comparable), Ganglia Gmetad Gweb platform

Installing: pip install ganglia-dyngraph

The installation will place:
- /etc/DynamicGraph.cfg: the configuration file 
- /etc/init.d/DynamicGraph:  The init file
- /usr/local/sbin/DynamicGraph
- /var/log/DynamicGraph.log: informational logging
- /var/run/DynamicGraph.pid: pidfile when daemon running

These instructions assume you are already familiar with writing your own metric modules. To begin, write a metric module that will send what you consider to be dynamic metrics to your Gmetad Gweb collector. An example might be collecting processes that have recently swapped on a specific system. I tend to prefix all of my dynamic metrics with something of a standard per metric type in order to more easily categorize them later. For example, my swapping processes metric would submit metrics named swapping_mysql-server, or swapping_sshd. 

We'll continue using swapping_ as our dynamic metric. First, edit /etc/DynamicGraph.cfg. Ensure the global options meet your needs. These are all set at what are typically defaults so this should work for most use cases.  Let's review the options here:

GraphDir: This is where Ganglia stores report graphs. It is commonly found in /var/www/html/ganglia/graph.d. In the event you have this set elsewhere, please change this option. 

RRDDIR: This is the location for your RRDtree that Ganglia is writing to. This is usually found at /var/lib/ganglia/rrds and your clusters and nodes are recorded under that tree.

logfile: This is the name and location of the DynamicGraph.log logfile. You will want to check this now and then, especially during setup, to ensure all is working well. Also, if you configure logrotate be sure to include this log file accordingly.  

runTime: This is the run interval for DynamicGraph sweeper. This is the process that wakes up and checks your metrics for metric values, and expiration and handles purging dynamic metrics as needed. The default is 60 seconds, which is fine for most use cases.

expireTime: This is the time in seconds that we deem dynamic metrics fresh. If dynamic metrics defined in the DynamicGraph.cfg file are found older than this number, they are marked for purging. This keeps the filesystem from filling up and your Gweb pages from having so many metrics that they may no longer load. 

purged_metric_count and error_count are places where we store metrics around DynamicGraph operations. Since we're in the business of trending things, we definitely want to trend our own DynamicGraph to see how many metrics are purged or how many errors we incur. 

numMetrics: This setting controls how many dynamic metrics per metric we want to rank and display. For example, if we find we have 20 processes that have swapped out on our previous example (I hope not!) we only want to see the top5 that have swapped out. We therefore set numMetrics=5

[Cluster] and metrics section:
The last section defines our dynamic metrics. The format is particular and you must follow that. The [Cluster] line defines the cluster you want to check for dynamic metrics. For example, let's say I wanted to include my web and db clusters for dynamic metrics around swapping processes.  If my DB cluster was named well, DB-Cluster, and my web cluster was named Web-Cluster, my configuration would start with:

[Cluster_DB-Cluster]
;
[Cluster_Web-Cluster]
;

Above, we define two clusters where we want to sweep for dynamic metrics.  The next step is to identify the metrics we want to use. DynamicGraph will look for matches starting from the left side of the metric name. So, in our previous example if I am dynamically sending metrics such as swapping_mysql-server and swapping_sshd (or swapping_whatever_the_process_is) then we can simply configure our first metric as swapping_. To add that to both clusters we would amend the config to look like:

[Cluster_DB-Cluster]
metrics=swapping_
;
[Cluster_Web-Cluster]
metrics=swapping_

Now, let's say we had a module we wrote for our web servers that counts page visits every 60 seconds and submits the metrics as pagecounts_index for our index.html file. We would add that metric to just our Web-Cluster so that it looks like:

[Cluster_DB-Cluster]
metrics=swapping_
;
[Cluster_Web-Cluster]
metrics=swapping_,pagecounts

Get the idea? The metrics are parsed in a comma-separated manner so just be sure to add commas. Your DynamicGraph configuration may look more like my own with dozens of clusters and dozens of metrics listed over time.

With our configuration completed, go ahead and start up DynamicGraph by running 'service DynamicGraph start'. DynamicGraph should background, drop a pidfile into /var/run and begin processing based upon your configuration. If you see any immediate errors, check your config file otherwise, you can tail -f /var/log/DynamicGraph.log for more info on what DynamicGraph is doing.  I've left plenty of log calls and print statements disabled in the code in case you need to add more for debugging.




