**Dealing With High Volume Access-Logs**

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

The state file is simple and clean. It contains the name of the access-log we're working on and the last known file position, which changes every 60 seconds. 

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

Using the method above, the load on my web servers is minimal and I am not forced to read access-logs into memory to deal with them as they keep growing in size. 

Now that I have my means in place to deal with huge access-logs and keep state on where I last read, I can parse the info I need on each run, every 60 seconds and send this to Gmond.

[Back: Overview](https://github.com/dcarrollno/Ganglia-Modules/wiki/Overview:-Ganglia-Dynamic-Metrics%3F)               [Next: Part III: Parse and Deliver](Part III Parse and Deliver)