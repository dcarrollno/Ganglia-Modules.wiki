**Dealing With Metric Overload**

So now our various web servers are sending along five metrics every 60 seconds. These metrics are accumulating in the form of many .rrd files since each one is a uniquely named metric based upon our id we discussed earlier. This isn't scalable due to the number of potential id's we process. We need to accomplish two things initially. First we need to get the sheer number of these metrics under control by purging any that are older than 60 seconds (because we only care about the metrics received within the last 60 seconds) and second we need to dynamically generate .json files based upon only these most recent and valid metrics, every 60 seconds. The .json created will build node level graphs showing the current top 5 metrics. These will be rebuilt dynamically every 60 seconds so we always only see the most current info. 

To manage my dynamic graphs I wrote a program called DynamicGraph.py. This contains several classes to handle the purging, building of graphs and some other neat features. 

DynamicGraph fires off every 60 seconds from cron and begins by scanning my /var/lib/ganglia/rrds directory for specific clusters (my web clusters) followed by the nodes within those clusters (web servers) and finally metric .rrd files pertaining to these dynamic metrics. It helps greatly if you use a naming system for any dynamic metrics, given you will be working with them. For example all metrics in this example are prefixed api_top5_ and classed by type (http, https etc..) followed by the id I assigned and finally the .rrd suffix. In this manner I dict up clusters, nodes within clusters and metrics within nodes so I can create class objects from these in my program. 

After pulling in each type of metric by node, I run them through my class in the following workflow: 

* Check each metric using rrdtool info and if the last update is older than 60 (secs) purge that metric by calling os.remove on the actual .rrd file as well as purging it from the working list. This handles ensures that at any given time I have no more than 5-10 metrics per 60 seconds. 
* Surviving metrics are then checked for last ds and that value is assigned to the metric as a key. 
* Surviving metrics are then sent for sorting from greatest to lowest value in the dict. These are returned to my create_json() which does an re.sub on a pre-built .json template. 
* Prior to being written to the .json files however, I extract the id and run that through a local sqlite3 db which maps id's to customer names. If the id is not in my local db, I look that up against our primary central database across the network then insert it for later use in my local sqlite3 db. This keeps my lookups fast. 
* Write out the .json graph to my Ganglia Web Doc Root. These .json graphs then appear at the top of each node page showing the top5 requestors to each web server over the past 60 seconds. 

In my purge method metrics older than 60 seconds are removed from /var/lib/ganglia/rrds using the Python os.path.abspath method. 

        def purge_metric(self,metric):
            ''' Here we take metrics that are considered
                expired and remove them from the Ganglia
                working metric directories. '''

            fullpath = os.path.abspath(metric)
            # Here we need to remove __Summary_File/file too - need path set for this
            loglib(logfile,'INFO: Purging metric %s under purge_metric method' % fullpath)
            try:
                os.remove(fullpath)
                loglib(logfile,'INFO: Metric %s successfully purged' % fullpath)
            except:
                loglib(logfile,'WARN: Purge of metric %s encountered an error.' % fullpath)
                retstatus = 'failed'



[Part V: The Final Product](Part V The Final Product)