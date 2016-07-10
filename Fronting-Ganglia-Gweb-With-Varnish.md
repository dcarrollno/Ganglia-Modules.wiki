### Fronting Gweb With Varnish
Over time as I have added hundreds and thousands of metrics to my Ganglia platform, added systems to be monitored and curious engineers and administrators viewing those metrics, I have remained one step ahead with regard to performance of the Gweb platform. This hasn't been easy.  I've employed some well-known methods such as using a RAM-disk, mod Pagespeed and more but Varnish is one item that has helped significantly. 

As one can see below, my Gweb platform was running pretty hot during business hours as people were utilizing the platform quite a bit. I implemented Varnish around the middle of that week graphed and there was an immediate reduction in CPU usage. 

![Varnish CPU](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/varnish_cpu.jpg)

Varnish hit rates also appear healthy and once I dropped cookies in the replies back to clients, my hit rate soared. 
![Varnish CPU](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/varnish_hit_rate.jpg)

(more on this topic later) 