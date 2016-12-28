**GangliaRest - Notifications**
With GangliaRest running and exposing our Ganglia metrics via HTTP, we can demonstrate a practical use if you are working with OSX on your laptop. Let's say your team is responsible for monitoring the performance of systems and you want to customize some notifications outside of your normal Nagios platform. In this case perhaps what we would like to do is have OSX notifications pop up when servers meet a specific threshold for a specific metric. This would work much like the "breaking news" alerts that are popular and throw a badge or banner on your screen. 

![osx_notifier](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/notify.jpg)

To start, we need a program that runs on your laptop and can query your GangliaRest API. This program will use either CURL or WGET, depending upon which you prefer and will work off a a defined configuration of node, metric to query and threshold we set to alert upon.  Let's take a look at an example. Create the following file in your home directory and name this osx_notify.py. 

    #!/usr/bin/env python

    ''' Example program to check load via GangliaRest
        and if meets threashold, throw an osx notification alert.
        Tested and working under Sierra 10.12

        see: https://pypi.python.org/pypi/gangliarest
        https://github.com/dcarrollno/Ganglia-Modules/wiki/GangliaRest-API:-Part-V

        Dave Carroll - davecarrollno@gmail.com  '''



    from Foundation import NSUserNotification
    from Foundation import NSUserNotificationCenter
    from Foundation import NSUserNotificationDefaultSoundName
    from optparse import OptionParser
    from subprocess import Popen,PIPE,STDOUT


    def poller(nodeToCheck,metric,threshold):
        ''' We can use the included curl for osx or go get wget and use that.
            Both examples are included here. Uncomment the one you wish to use.
            Change the alert wording as needed '''

        #cmd='/usr/local/bin/wget -qO- http://netwatch.nanigans.com:8653/node/'+nodeToCheck+'/get_metric/'+metric
        cmd='/usr/bin/curl -S -s http://gweb.example.com:8653/node/'+nodeToCheck+'/get_metric/'+metric
        alert_txt = 'Load Alert'

        try:
            p1 = Popen(cmd, shell=True, stdin=PIPE, stdout=PIPE, stderr=STDOUT, close_fds=True)
            output1 = p1.stdout.read()
        except:
            print("Error: Unable to gather metric for node %s" % nodeToCheck)

        if output1 > threshold:
            msg_prefix=('The current load for %s is ' % nodeToCheck)
            msg = msg_prefix+output1
            alert(alert_txt,msg)


    def alert(title,message):
        ''' Send the desktop notification. '''

        notification = NSUserNotification.alloc().init()
        notification.setTitle_(title)
        notification.setInformativeText_(message)
        notification.setSoundName_(NSUserNotificationDefaultSoundName)

        center = NSUserNotificationCenter.defaultUserNotificationCenter()
        center.deliverNotification_(notification)

    if __name__ == '__main__':

        ''' Here we set nodes we want to check.  As a simple example
            we can loop through defined nodes and metrics to check.
            One could create a config file to hold this in a more
            friendly format.
        '''

        toMonitor = {
               'web1' : [ { 'load_one'  : '1.5' },
                          { 'load_five' : '2.0' }
                         ],
               'app1' : [ { 'load_one'  : '8.0' },
                          { 'load_five' : '5.0' }
                         ]
               }

        for node,metric_list in toMonitor.items():
            for each in metric_list:
                for metric,threshold in each.items():
	            poller(node,metric,threshold)

The above should be obvious for the most part.  The toMonitor dict contains our nodes, metrics and thresholds we want to use for our desktop notification monitor. Adjust these as needed.   Our URL call is in the proper format for GangliaRest using the node and get_metric parameters. 

Save this program in your home directory, and chmod 751 on it. 

Next, we'll create a launchd job to run this program under OSX every 60 seconds.  To do this, we create a launchd plist file named com.gangliarest.plist containing the following, and save it to /Users/<your_homedir>/Library/LaunchAgents.

    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
    <dict>
      <key>Label</key>
      <string>com.gangliarest</string>

      <key>ProgramArguments</key>
      <array>
        <string>/Users/dcarroll/osx_notify.py</string>
      </array>

      <key>Nice</key>
      <integer>1</integer>

      <key>StartInterval</key>
      <integer>60</integer>

      <key>RunAtLoad</key>
      <true/>

      <key>StandardErrorPath</key>
      <string>/tmp/osx_notify.err</string>

      <key>StandardOutPath</key>
      <string>/tmp/osx_notify.out</string>
    </dict>
    </plist>

In the above, you will want to change your home directory name from mine to yours.  Notice we are calling our osx_notify program in this path. 

To activate this you will need to load it by running the command launchctl load com.gangliarest.plist. Within the next few seconds it will begin polling and then every 60 seconds thereafter.  To silence, we can unload with the command launchctl unload com.gangliarest.plist.  

Of course, you can maintain the program in Puppet and different admins can monitor different metrics or nodes as needed.  

This has been a simple example of a fun but possibly practical little project around GangliaRest. To view the raw files, please visit [here](https://github.com/dcarrollno/Ganglia-Modules/tree/master/GangliaRest/gangliarest_notifier).  I have also included these in the EXTRAS folder within the [gangliarest package](https://pypi.python.org/pypi/gangliarest).