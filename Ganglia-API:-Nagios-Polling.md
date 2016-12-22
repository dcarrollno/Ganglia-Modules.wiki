**Ganglia API: Nagios Polling**

Ganglia is great for trending metrics over time but with a little creativity one can extend it to do many other things. One of these we use is to integrate Ganglia metrics into some select Nagios alerting. Now, there are other ways to allow Nagios to access and use Ganglia metric values, but for this particular method, I wanted a clean API that would expose metrics on demand to not only our remote Nagios system but also to any scripts or other means my team may come up with.

The idea was to create a web-based interface that was exceedingly simple to use, handled properly formatted requests and returned data with no frills. This would provide a multi-use scenario and allow for more customization over time. I basically wanted scripts on my Nagios machine to easily obtain metric data over a CURL request, adding to the more than 8,000 items we already monitor. I began by handing back json to a Python client I wrote on our Nagios server which then decoded the response for Nagios scripts calling it, but decided to cut that middleman out in favor of non-json to keep things very simple. In speaking with my lead systems engineer Don Jackson, we decided this was the best approach and would allow him to go wild with Nagios checks. 

I began by implementing a web server on my Gweb host using the Python module web.py. This is a very lightweight and straightforward way to serve up the metric data we'll be using in my example. Installing it is as simple as running easy_install web.py.  Once installed, it was time to write the web server.  


   
Download this module and init script [here](https://github.com/dcarrollno/Ganglia-Modules/tree/master/GangliaRest)

See [part 2 - improving performance](https://github.com/dcarrollno/Ganglia-Modules/wiki/Nagios-Polling-Part-2)
   