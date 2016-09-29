### Managing Metric Graphs

Often, as systems change, apps may move, or conditions change whereby existing Ganglia metrics are no longer active, we are left with stale and outdated .rrd files in metrics db. This might be ok for most people but I like a clean system.  When I migrated, as an example, Apache processes off of an app server, I was left with Apache metrics no longer used.  Clutter.  

As I began working with dynamic metrics that were maintained by my DynamicGraph sweeper, I figured I needed a housekeeping program to search for and sweep old metric files as well. In one case we maintain a farm of servers running AI programs that generate metrics. Over time we began moving those AI jobs around which left metrics orphaned and cluttered. I then decided to write clean_metrics - a Python program to search out and destroy metric files older than a defined age. 

The clean_metrics program takes a command line argument when run manually or from cron. The arguments currently accept passing a specific cluster to scan for expired metrics, scanning all metrics for all clusters or running in test mode. It logs metrics that it did clean to a log, nicely formatted which then is parsed by a Ganglia metric each night that to tally the number of metrics cleaned daily. 

After accepting command line arguments to clean our cluster holding the AI apps, we:

    pidnum = str(os.getpid())
    pidmgt('create','clean_metrics_mp',pidnum)

    if results.all == 'a':
        print("Cleaning all clusters")
        expire = '86400'
        RRDDIR = '/var/lib/ganglia/rrds'
        Prefix = 'Null'
        clean_all(expire,RRDDIR,Prefix)
        pidmgt('kill','clean_metrics_mp',pidnum)
        sys.exit()

Notice I set an expire time of one day, so any metric older than one day will be purged. We pass this to a function clean_all, which will handle the options and set up multiprocessing to handle the I/O operations involved with checking the metric age and removing as needed. 

    def clean_all(expire,RRDDIR,Prefix):

        global curdir
        #RRDDIR = '/var/lib/ganglia/rrds'
        #expire = '86400'    # seconds to hold metric. For all we hold one day

        clusters = [x for x in os.listdir(RRDDIR) if not x.startswith('__Summary') ]
        for i in clusters:
            Nodes = os.listdir(RRDDIR+'/'+i)
            for n in Nodes:
                os.chdir(RRDDIR+'/'+i+'/'+n)
                curdir = RRDDIR+'/'+i+'/'+n
                metrics = [x for x in os.listdir(RRDDIR+'/'+i+'/'+n)]

            ''' The following is non-multiprocessor code and now outdated
            for m in metrics:
                if (' ' in m):
                    m = shellquote(m)       # whitespace found in filename
                check_time(m,curdir,expire)
            '''
        try:
            pool = Pool(processes=4)
            result = pool.map(shellquote, (x for x in metrics))
            pool.close()
            pool.terminate()
            pool.join()
        except Exception as e:
            print("Error: %s" % e)

    return()

The shellquote function filters out and corrects any odd-named metrics.  


    def shellquote(s):
        ''' Here we handle metric filenames that contain spaces and escape them as needed. '''

        print 'This job running as child process id: ', os.getpid()
        #loglib(logfile,'INFO: This job running as child process id: %s' % os.getpid())

        if (' ' in s):
            s =  "'" + s.replace("'", "'\\''") + "'"

        check_time(s,curdir,expire)

        return()

We then call the check_time function 


    def check_time(metric,curdir,expire='86400'):
        ''' Here we check the rrd last update for expiration '''

        expire = int(expire)

        print("Checking metric %s in %s with an expiration of %s" % (metric,curdir,expire))
        lastupdate = ' | grep "last_update"'
        checklast = '/usr/bin/rrdtool info '+ metric + lastupdate

        try:
            p0 = Popen(checklast, shell=True, stdin=PIPE, stdout=PIPE, stderr=STDOUT, close_fds=True)
            output0 = p0.stdout.read()
        except:
            print("Error: Unable to run rrdtool to check last update under check_time.")
            loglib(logfile,"WARN: Metric %s in %s failed to be read for timestamp." % (metric,curdir))

        if output0:
            (lastvaldef,lastval) = output0.split('=')
            lastval = float(lastval)
            diffit = now - lastval
            diffit = int(diffit)
            print( "%s and %s" % (diffit,expire))

            if diffit > expire:     # We hold metrics for 1 day unless updated
                print("Metric %s in %s is older than one day" % (metric,curdir))
                loglib(logfile,"INFO: Metric %s in %s expired per diffit" % (metric,curdir))
                fullpath_metric = curdir+'/'+metric
                purge_metric(fullpath_metric)
            else:
                next
        else:
            print("Error: No result returned from rrdtool info check for metric %s" % metric)

    return()

and of course we purge the metric in the purge_metric function:

   def purge_metric(metric):
        ''' Here we purge the given metric '''

        try:
            os.remove(metric)
            print("INFO: Removing metric %s" % metric)
            loglib(logfile,"INFO: Removing metric %s" % metric)
            retval = 0
        except:
            print("ERROR: Unable to remove %s." % metric)
            loglib(logfile,'ERROR: Unable to remove metric %s.' % metric)

        return(retval)

Given I have metrics that are short-lived, though ones I do not consider "dynamic" this solution works very well.  DynamicGraph handles specifically targeted dynamic metrics every 60 seconds (or as defined by config) and clean_metrics handles metrics once per day. (Processes that move from machine to machine but that we like to trend at least during that day)   

![clean_metrics](https://github.com/dcarrollno/Ganglia-Modules/blob/master/images/clean_metrics.jpg)

The above graph shows the system self-managing metrics I no longer care about. In this manner I can track the number of metrics being purged and watch for abnormalities. 

How could this be improved further?  I would likely consider maturing this to become part of my DynamicGraph module or perhaps at the least add a capability to define conditions in a config file and keep it as a separate job. 