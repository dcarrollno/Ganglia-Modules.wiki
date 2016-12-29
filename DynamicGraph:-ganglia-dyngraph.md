**Ganglia DynamicGraph Open Source Package**

The version of DynamicGraph I use for my team and business contains some proprietary classes, modules and logic which I have removed from the freely available version I named ganglia-dyngraph.  The free version contains everything you need to get basic dynamic graphs working on your Gweb server. This article explains installing and configuring ganglia-dyngraph.  If you would like additional hints and information around dynamic graphs in Ganglia, see my [other article](https://github.com/dcarrollno/Ganglia-Modules/wiki/Overview:-Ganglia-Dynamic-Metrics%3F) on how we use it at work. 

The idea behind ganglia-dyngraph is simple. Daemonize a background process that checks defined metrics for freshness, removes expired ones from your system, obtains values from current metrics, ranks them, and creates dynamic .json report graphs based upon those results. Be sure to view the [updated README](https://github.com/dcarrollno/Ganglia-Modules/blob/master/Ganglia-DynGraph/ganglia-dyngraph/README.txt) included with the source.

