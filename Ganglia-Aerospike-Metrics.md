**Ganglia Aerospike Python Module**

Aerospike is a flash-optimized in-memory open source NoSQL database we use to hold data that must be quickly accessed. It comes with built-in statistics, accessible either by command line or by a web utility. However, where I work we have significant investment into our Ganglia platform and trending Aerospike metrics provides us with valuable history. 

As there was no available community version of any Ganglia python DSO I decided to write one for us which I have made freely available [here.](https://github.com/dcarrollno/Ganglia-Modules/tree/master/AeroSpike) We use a slightly different version where I work because we maintain both the code and conf in our Puppet repo as .erb templates. We do this because we maintain two versions of Aerospike clusters - one the community version and two clusters based upon the commercial XDR version from [Aerospike.](http://www.aerospike.com) 

To use the metric drop the aerospike.pyconf into your /etc/ganglia/conf.d folder and copy the aerospike.py module into your Python Modules directory. The metric works off the asinfo utility and should work without issue. You will then, depending upon your configuration, begin reporting around 50 different metrics. 

![Aerospike Metrics ](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/as_metrics.jpg)





