**Ganglia Dynamic Metrics?** 

Ganglia is great for long-term trending of metrics across your enterprise. I've used it at several companies, authoring hundreds of modules to accomplish a wide variety of metric gathering situations.  One scenario where Ganglia may not be ideal is in the area of short-term dynamic metrics and in fact it takes some work to achieve this. What do I mean by "short-term dynamic metrics?"  Here is an example:

I have farms of web servers that handle a billion hits a day from dozens of customers as an API endpoint and at any given time I'd like to trend which are sending the highest volume of any given type of connection, ranked by a customer id provided in the request. In fact, I'd like to know who the top 5 senders of traffic are by volume every 60 seconds. This sort of metric is highly dynamic. It can change every 60 seconds, shifting the ranking. Some might argue Ganglia is not the best platform to handle this but I like everything consolidated into as few monitoring platforms as possible.

One primary issue one might face in my example is not within the ability to gather the metrics, but in fact in displaying those metrics. I am not dealing with a set number of customers or endpoints so as I identify connecting sources and pump those along with the number of "connections" into my Ganglia instance, I quickly find that hundreds or maybe thousands of .rrd files and therefore metric graphs are being created. Not only does this get quickly messy, it can make my dynamically drawn node pages take an eternity to draw and load. No, this is not ideal at all. In addition, I have to scour thousands of metric graphs to find the top 5 by volume manually. There must be a better way.  Turns out, if you are "hacky" there is. As with anything, there are probably many ways to accomplish this but this article describes how I have it working. 

First to set the stage. I have high-volume web servers accepting connections from some of the biggest companies on the Internet. The requests include an id unique to each and this allows me to therefore track them. These requests may arrive over HTTP or HTTPS so I'd like to sort based upon that, as well. 

**Dealing With Giant Access-Logs**

First, I wrote a Python module that runs on each web server and parses the access-log in real time. But, the challenge there is that the access-log grows so quickly that one cannot keep opening it and parsing or you will run out memory and kill your web server performance. I just need to check the access-log file every 60 seconds and get the latest logged info to parse. To accomplish this I decided to maintain state on the file by opening the access-log, reading in the data up to the last line, then recording the file position using tell() and later seek() to locate that position. I write this out to a local state file which is then consulted on the next open and read. Early on in my module, I check for and create the state file if it does not exist. I also create a log file for debugging purposes and if that log file grows too large, it is purged and recreated.

    if os.path.exists(statefile):
        logging.debug('INFO: Found statefile...')
    else:
        logging.debug('WARN: State file not found. Creating now.')
        open(statefile,'w').close()
    statinfo = os.stat(logfile)
    if statinfo.st_size > 1000000:
        logging.debug('INFO: Trimming logfile as it exceeds 1MB')
        open(logfile,'w').close

Once I know the state file and log file are in place, I open my state file to find the last known position recorded in the access-log that I read. This is where we'll pick up and begin reading from so we don't scan the entire access-log which can amount to many GB's in size.

    def check_state():
        ''' Here we check the state on known logs and positions from last run '''
        global logpos
        with open(statefile,'r') as f:
            lines = f.readlines()
            for line in lines:
               (slog,spos) = line.split(',')
               logpos[slog]=spos   # build the hash of logs and positions

The state file is simple and clean. It contains the name of the access-log we're working on and the last known file position. 

api-access.log,3487468935

We also need to account for log rotation which happens once a day when the access-log is rotated and a new one is created. When this happens our access-log goes to zero bytes and our recorded file position that we have in the state file is no longer valid. That position will exceed the length of the newly created file so if we find that has happened, we need to assume log rotation happened and wipe the file position from state.  

    for eachlog,pos in logpos.items():
        pos = int(pos)
        logging.debug('INFO: Opening %s starting at position %s' % (eachlog,pos))
        with open(logdir+'/'+eachlog,'rb') as f:
            end = f.seek(0,2)
            length = f.tell()
            length = int(length)
            logging.debug('INFO: Length of %s is %d and pos is %s' % (eachlog,length,pos))
            if pos > length:
                logging.debug('WARN: logfile size changed for %s since last position recorded.' % eachlog)
                pos = 0 # reset to beginning of new file. Probably logrotated since last run.
            f.seek(pos)
            logging.debug('INFO: Continuing to read using position %s' % pos)

Now that I have my means in place to deal with huge access-logs and keep state on where I last read, I can parse the info I need on each run, every 60 seconds and send this to Gmond.

[Parse and Deliver](Parse and Deliver)