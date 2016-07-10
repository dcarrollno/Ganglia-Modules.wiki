### Dynamic Metrics Example: Top API Connections By Volume

First to set the stage. I have high-volume farms of web servers accepting connections from some of the biggest companies on the Internet. The requests include an id unique to each and this allows me to therefore track them. These requests may arrive over HTTP or HTTPS so I'd like to sort based upon that, as well. In fact, I actually have dozens of metrics that trend by protocol, top customer by volume, types of connections and much more but we'll keep this simple for our example here. 

The steps to tackle this challenge were:

* Collect real-time stats from a running access-log on each web server, parse that locally and send interesting metrics to gmond every 60 seconds.
* On my Ganglia Web system write something that scans for specific metrics and ages these out at a defined interval to keep my metrics dynamic vs. static.  
* On my Ganglia Web system produce dynamic .json files based upon my changing metrics every 60 seconds to build dynamic graphs.
