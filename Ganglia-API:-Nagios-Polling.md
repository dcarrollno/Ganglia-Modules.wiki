**Ganglia API: Nagios Polling**

Ganglia is great for trending metrics over time but with a little creativity one can extend it to do many other things. One of these we use is to integrate Ganglia metrics into some select Nagios alerting. Now, there are other ways to allow Nagios to access and use Ganglia metric values, but for this particular method, I wanted a clean API that would expose metrics on demand to not only our remote Nagios system but also to any scripts or other means my team may come up with.

The idea was to create a web-based interface that was exceedingly simple to use, handled properly formatted requests and returned data with no frills. This would provide a multi-use scenario and allow for more customization over time. I basically wanted scripts on my Nagios machine to easily obtain metric data over a CURL request, adding to the more than 8,000 items we already monitor. 

I began by implementing a web server on my Gweb host using the Python module web.py. This is a very lightweight and straightforward way to serve up the metric data we'll be using in my example. Installing it is as simple as running easy_install web.py.  Once installed, it was time to write the web server.  

Writing the web server was made easier as my ganglia_tools package already contained classes for accessing the .rrd data, used by other programs. Like any program, I began simple and refined as I went to get a proof of concept up and running quickly.  Forgive the messy code.

The web server consists of a few functions and a few classes responsible for launching the web server, handling requests and locating actual metric data. 

>The Server

