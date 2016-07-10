### Trending CPU Usage By Process
Just like trending memory in use over time, it is also valuable to trend CPU usage by app or process. Similar to my metric module that trends memory per process (and sums when there are more than one process per app) I have a metric module that does something similar to snapshotting a Top instance, every 30 seconds. I am interested in primary apps and processes running on different systems so we use Puppet to template out and define config files to expose just what we are interested in trending.

Below is a screenshot from our Gmetad/Gweb collector showing CPU usage over time.

(more on this metric later)  

![CPU in use by process](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/proccpu.jpg)
