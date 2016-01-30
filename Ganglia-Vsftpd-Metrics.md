**Ganglia Vsftpd Metrics**

Another simple Ganglia metric that I can share. We use this metric to monitor logins, uploads, downloads and login failures during the day.  We trend this usage to understand our customer traffic patterns. Each day when logrotate hits our vsftpd.log, our metrics naturally reset. 

You can find the metric [here.](https://github.com/dcarrollno/Ganglia-Modules/tree/master/Vsftp) 

![vsftpd ganglia metric ](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/vsftp.jpg)