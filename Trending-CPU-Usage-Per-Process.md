### Trending CPU Usage By Process
Just like trending memory in use over time, it is also valuable to trend CPU usage by app or process. Similar to my metric module that trends memory per process (and sums when there are more than one process per app) I have a metric module that does something similar to snapshotting a Top instance, every 30 seconds. I am interested in primary apps and processes running on different systems so we use Puppet to template out and define config files to expose just what we are interested in trending. This almost gives us a "top-like" view of our systems, though I am only interested in targeted apps or processes I define in my pyconf file. I suppose one could collect the usage for every running process, sort out just the top 10 by usage and report on those but you'd need something like my DynamicGraph sweeper to clean up since processes may change often, leaving too many metrics laying around. I do scan for processes that have used swap, report those and as they change or swap is cleared, the metric data is purged in a sweep, giving my teams a view of what processes are currently or recently swapping. 

Below is a screenshot from our Gmetad/Gweb collector showing CPU usage over time.

(more on this metric later)  

![CPU in use by process](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/proccpu.jpg)