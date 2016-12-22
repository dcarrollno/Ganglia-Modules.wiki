**Ganglia API: Nagios Polling**

Ganglia is great for trending metrics over time but with a little creativity one can extend it to do many other things. One of these we use is to integrate Ganglia metrics into some select Nagios alerting. Now, there are other ways to allow Nagios to access and use Ganglia metric values, but for this particular method, I wanted a clean API that would expose metrics on demand to not only our remote Nagios system but also to any scripts or other means my team may come up with.

The idea was to create a web-based interface that was exceedingly simple to use, handled properly formatted requests and returned data with no frills. This would provide a multi-use scenario and allow for more customization over time. I basically wanted scripts on my Nagios machine to easily obtain metric data over a CURL request, adding to the more than 8,000 items we already monitor. I began by handing back json to a Python client I wrote on our Nagios server which then decoded the response for Nagios scripts calling it, but decided to cut that middleman out in favor of non-json to keep things very simple. In speaking with my lead systems engineer Don Jackson, we decided this was the best approach and would allow him to go wild with Nagios checks. 

Before beginning there were a few items to consider. First, the workflow: 

- API request arrives at our Gweb host, properly formatted and accepted by the lightweight web app. 
- The request needed to be parsed by node and metric requested, then passed off to a search class.
- The search class needed to search the RRDtree examining each node directory for a match.
- The search class needed to then find a matching metric to poll. 
- We needed to extract the metric value and return that to the requestor. 

To accomplish the above I needed a web app module as well as a metric search module. For the web app I selected web.py, a lightweight Python package to handle the connections. To search for and retrieve the requested metric, I had to come up with something new. 

Implementing the web app began with a new class.

    class GangliaRest(object):
    ''' Here we prime the web api to accept specific requests for
        metrics. Requests must match the urls section '''


        def __init__(self,host='0.0.0.0',port=8653):

            self.host = cfg.restHost
            self.port = cfg.restPort

            # Specific requets assigned to class.

            urls = ( '/node/(.*)/get_metric/(.*)', 'GetMetric',
                 '/test(.*)', 'Test' )

            app = web.application(urls,globals())
            web.httpserver.runsimple(app.wsgifunc(), (self.host,self.port))

            loglib(cfg.logfile,"INFO: Started GangliaRest on IP %s and port %s" % (self.host,self.port))




   
Download this module and init script [here](https://github.com/dcarrollno/Ganglia-Modules/tree/master/GangliaRest)

See [part 2 - improving performance](https://github.com/dcarrollno/Ganglia-Modules/wiki/Nagios-Polling-Part-2)
   