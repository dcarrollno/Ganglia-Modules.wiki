(See Part 1 if you arrived here without reading it)  

After completing the first pass of the project to expose Ganglia metrics via HTTP calls, I wondered whether it might scale to a level we required. The ease of use to integrate it into existing monitoring and new possibilities it offered meant it was becoming more popular to utilize. I am unsure how the web.py module will scale and I may need to consider fronting this with Apache. Time will tell.  While considering other bottlenecks I could improve I figured the easiest to address was to limit the directory and file scanning that happens while searching for the correct host and metric across the rrd tree. 

My idea was to use a similar approach that I used to cache information I use to build Dynamic graphs. Redis was already running locally to support that and other initiatives so I decided to create a new instance and within here I would hold metric location data, cached.

To start, I added a new class to my Redis module in my ganglia_tools package, specific to this process. 

    def GET(self,node='None',req='None'):
        ''' pass metric req list to get_metric_value '''

        self.metric_list = []
        self.node = node
        self.req = req+'.rrd'


        loglib(logfile,'REQUEST: request for metric %s on node %s' % (self.req,self.node))

	locateDir = Check_Redis_GangliaRest(self.node)
        self.hostLocation = locateDir.redis_lookup()
        self.metric = [i for i in os.listdir(self.hostLocation) if i == self.req]

        #loglib(logfile,'INFO: Found location as %s' % self.hostLocation)
        #loglib(logfile,'INFO: Checking metric %s' % self.metric)

        GetMetric.reqsCount +=1

        self.metric_list.append(self.req)

        #loglib(logfile,'Appending %s to metric_list' % self.metric)
        #loglib(logfile,'Sending %s and %s to gmv' % (self.hostLocation,self.metric_list))

        ans = gmv.GetMetricValue(self.hostLocation,self.metric_list)

        try:
            for k,v in ans.to_sort.items():
                print k,v
                loglib(logfile,"RESPONSE: returning value of %s for metric %s" % (k,v))
                GetMetric.respCount +=1
        except Exception as e:
            GetMetric.errorCount +=1
            print(e)
            loglib(logfile,"ERROR: Error thrown was %s" % e)

        with open(statefile,'w') as f:
            f.write("Reqs: %d\n" % GetMetric.reqsCount)
            f.write("Resp: %d\n" % GetMetric.respCount)
            f.write("Errs: %d\n" % GetMetric.errorCount)


        return(v)
