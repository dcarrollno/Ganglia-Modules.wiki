**Ganglia API: Nagios Polling**

Ganglia is great for trending metrics over time but with a little creativity one can extend it to do many other things. One of these we use is to integrate Ganglia metrics into some select Nagios alerting. Now, there are other ways to allow Nagios to access and use Ganglia metric values, but for this particular method, I wanted a clean API that would expose metrics on demand to not only our remote Nagios system but also to any scripts or other means my team may come up with.

The idea was to create a web-based interface that was exceedingly simple to use, handled properly formatted requests and returned data with no frills. This would provide a multi-use scenario and allow for more customization over time. I basically wanted scripts on my Nagios machine to easily obtain metric data over a CURL request, adding to the more than 8,000 items we already monitor. I began by handing back json to a Python client I wrote on our Nagios server which then decoded the response for Nagios scripts calling it, but decided to cut that middleman out in favor of non-json to keep things very simple. 

I began by implementing a web server on my Gweb host using the Python module web.py. This is a very lightweight and straightforward way to serve up the metric data we'll be using in my example. Installing it is as simple as running easy_install web.py.  Once installed, it was time to write the web server.  

Writing the web server was made easier as my ganglia_tools package already contained classes for accessing the .rrd data, used by other programs. Like any program, I began simple and refined as I went to get a proof of concept up and running quickly.  Forgive the messy code.

The web server consists of a few functions and a few classes responsible for launching the web server, handling requests and locating actual metric data. 

>The Server

To begin I started with a simple class to instantiate the web server. (complete with debug code) 

    class GangliaRest(object):
        ''' Here we prime the web api to accept specific requests for
            metrics. Requests must match the urls section '''

    def __init__(self,host='0.0.0.0',port=8659):

        self.host = host
        self.port = port

        # Specific requets assigned to class

        urls = ( '/node/(.*)/get_metric/(.*)', 'GetMetric',
                 '/test(.*)', 'Test' )

        app = web.application(urls,globals())
        web.httpserver.runsimple(app.wsgifunc(), (host,port))

        loglib(logfile,"INFO: Started GangliaRest on IP %s and port %s" % (self.host,self.port))

    def printit(self):

        print("Listening on %s with port %s" % (self.host,self.port))


In the above, we create a web server listening on port 8659 by default. We then define our URL parameters, which are very specific. We want to keep things as simple as can be. I figured in this test case we would have client scripts request metrics by passing a URL request that looked like: http://<name of my Ganglia Gweb/node/<name of node>/get_metric/<name of metric requested>  So a properly formatted request for the one minute load metric on a system named web1 against my Gweb system named Gweb, would simply appear as: http://gweb/node/web1/get_metric/load_one

The request is quite simple. The node and get_metric tags are required. Behind each of these would be the obvious. The node parameter would be the name of a node on our network that I wanted a metric from, and the get_metric parameter would include a defined Ganglia metric, that is easily obtained from looking at the Ganglia web interface. The return result should simply be the metric value, nothing more.

We next need a class to handle the incoming requests and dispatch those to retrieve the metric values. This class is as follows:

    class GetMetric(object):
        ''' Responsible for getting the requested Ganglia
            metric last val '''

        def locate_file(self,node,file):
            ''' Here we need to find where the metric lives in the Ganglia
                tree. '''

            rootDir = '/var/lib/ganglia/rrds/'

            for dirName, subdirList, fileList in os.walk(rootDir):

                if node in subdirList or node+'.nanigans.com' in subdirList:
                    metric = [i for i in os.listdir(dirName+'/'+node) if i == file]
                    #loglib(logfile,"Metric match %s" % metric)
                    location = os.path.abspath(dirName+'/'+node+'/')
                    #loglib(logfile,'Path is %s' % location)

            return(location)


        def GET(self,node='None',req='None'):
            ''' pass metric req list to get_metric_value '''

            self.metric_list = []

            self.node = node
            self.req = req+'.rrd'

            self.fullPath = self.locate_file(self.node,self.req)
            loglib(logfile,'REQUEST: request for metric %s on node %s' % (self.req,self.node))

            self.metric_list.append(self.req)

            #loglib(logfile,'Appending %s to metric_list' % self.req)
            #loglib(logfile,'Sending %s and %s to gmv' % (self.fullPath,self.metric_list))

            ans = gmv.GetMetricValue(self.fullPath,self.metric_list)

            try:
                for k,v in ans.to_sort.items():
                    #print k,v
                    loglib(logfile,"RESPONSE: returning value of %s for metric %s" % (k,v))
            except Exception as e:
                print(e)
                loglib(logfile,"ERROR: Error thrown was %s" % e)
                return("No Data Returned")

            return(v)
    
Before explaining the above, I should mention again that I am calling other classes or functions I have written in this package and outside the scope of this module. One is loglib which handles all of my logging needs. Another is GetMetricValue - a class that pulls metric data from RRDs.   

This class contains two methods. The locate_file method will search the rrd tree looking for the metric file in question. The GET method is used by web.py and handles the incoming request. We start with the latter. 

Under the GET method, we accept two attributes - node and req, which map to node and get_metric that were passed in.  We append the .rrd suffix to the request so our load_one metric passed in will now be assigned as load_one.rrd.  With this information, we call the locate_file method passing in these attributes to search.

Under the locate_file method we take in the node name and metric.rrd and walk the OS under the defined rootDir for the metric in question. As you probably are aware, the Ganglia metric tree is organized by cluster then node, then metric file.  So we need to match on our node as we search directories, and once located, match on a metric file. I left some debugging in place during testing to watch the search progress. 

Once the metric has been located, it is returned to the GET method but now is a full path to that file. The next step may appear a bit odd as I append that information to a list. The reason for this is my class that pulls metric values (last_ds) from metric files using rrdtool, accepts lists of metrics from other programs I use so in keeping with that standard I just pass in a list here.  

I get an instance (ans) of my GetMetricValue class, which then locates the metric, pulls the value and returns it in a dict. Again, my other programs that use this class require dicts as results, so we'll keep that standard here. Once the dict is returned, I search that and if there are no results or if there was an error, I expose that error. (note this could be handled better, but will save for later)  The final return statement returns the value back to the web server.  

That's basically it. The above works great. We expose any metric within our many thousands of Ganglia metrics across hundreds of systems, on demand. The SysAdmins can create scripts as needed to work with this, create Nagios plug-ins that fire simple CURL requests and alert or not, or many other possibilities.  

I finished off the above with a proper chkconfig-formatted init script and we have a working API to our Ganglia metric store. 

It should be fairly easy for you to create a class or function to grep for the last_ds value for any metric file passed in.
   
Download this module and init script [here](https://github.com/dcarrollno/Ganglia-Modules/tree/master/GangliaRest)

See [part 2 - improving performance](https://github.com/dcarrollno/Ganglia-Modules/wiki/Nagios-Polling-Part-2)
   