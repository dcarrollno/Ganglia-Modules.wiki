**Ganglia Dynamic Metrics** 

Ganglia is great for long-term trending of metrics across your enterprise. I've used it at several companies, authoring hundreds of modules to accomplish a wide variety of metric gathering situations.  One scenario where Ganglia may not be ideal is in the area of short-term dynamic metrics and in fact it takes some work to achieve this. What do I mean by "short-term dynamic metrics?"  Here are some examples:

What if I'd like to have a metric graph showing processes on a system that have swapped? This data may change as various processes are swapped out or cleared. I just want to see what has swapped over the past 60 seconds, not any sort of trending.

In another example I have farms of web servers that handle a billion hits a day globally from customers as an API endpoint and at any given time I'd like to trend which are sending the highest volume of any given type of connection, ranked by a customer id provided in the request. In fact, I'd like to know who the top 5 senders of traffic are by volume every 60 seconds. This sort of metric is highly dynamic. It can change every 60 seconds, shifting the ranking. Some might argue Ganglia is not the best platform to handle this but I like everything consolidated into as few monitoring platforms as possible. Let's use this scenario as our example for a dynamic metric in Ganglia.  

One primary issue one might face in my example is not within the ability to gather the metrics, but in fact in displaying those metrics. I am not dealing with a small set number of customers or endpoints so as I identify connecting sources and pump those along with the number of "connections" into my Ganglia instance, I quickly find that hundreds or maybe thousands of .rrd files and therefore metric graphs are being created. Not only does this get quickly messy, it can make my dynamically drawn node pages take an eternity to draw and load. No, this is not ideal at all. In addition, I have to scour thousands of metric graphs to find the top 5 by volume manually. There must be a better way.  Turns out, if you are "hacky" there is. As with anything, there are probably many ways to accomplish this but this article describes how I have it working. It requires some unconventional approaches to Ganglia and running jobs local to your Ganglia Web system to handle killing off .rrd files and producing dynamic .json files for graphs. 

First to set the stage. I have high-volume farms of web servers accepting connections from some of the biggest companies on the Internet. The requests include an id unique to each and this allows me to therefore track them. These requests may arrive over HTTP or HTTPS so I'd like to sort based upon that, as well. In fact, I actually have dozens of metrics that trend by protocol, top customer by volume, types of connections and much more but we'll keep this simple for our example here. 

The steps to tackle this challenge were:

* Collect real-time stats from a running access-log on each web server, parse that locally and send interesting metrics to gmond every 60 seconds.
* On my Ganglia Web system write something that scans for specific metrics and ages these out at a defined interval to keep my metrics dynamic vs. static.  
* On my Ganglia Web system produce dynamic .json files based upon my changing metrics every 60 seconds to build dynamic graphs.


[Part II: Dealing With High Volume Access-Logs](Part II Dealing With High Volume Access-Logs)