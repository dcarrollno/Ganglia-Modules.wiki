**Parse and Deliver**

I won't go into how I parse the access-log other than to briefly describe a few points. This should be easy for anyone to apply in their own manner to suit their needs. 

To recap, in the previous section we opened our local state file and read in the last recorded log position. We then opened the access-log, ran a seek to that position and we're ready to begin reading. Running a typical while loop I begin reading in lines and adding these to a hash where I can quickly sort from. I created a quick function for this purpose.

    def dictify_logline(line):
        ''' We are interested in this:
        /request_type.php?app_id=19124&type=visit&name=landing '''
        split_line = line.split()
        return { 'proto' : split_line[0],
                 'remote_ip' : split_line[1],
                 'app_id' : split_line[5],
               }

I call that function within my while loop:

    while True:
        line = f.readline()
        if not line: break
            line_dict = dictify_logline(line)       # parse the log line
            if ':80' in line_dict['proto']:
                http_count += 1

As I move through the lines in the access-log I increment counts for :443 (HTTPS) requests, and using nested conditionals look for specific types of traffic that interests me, incrementing counters for those and recording the id's I am looking for. Again, just providing some snippet examples here to make the point. 

Once I've reached the end of the access-log, I record the new end position and write that to the state file. 

    newpos = f.tell()
    logging.debug('INFO: Last position for %s was: %d' % (eachlog,pos))
    logging.debug('INFO: Current position for %s is: %d' % (eachlog,newpos))
    logpos[eachlog]=newpos      # update the new position
    # Write to statefile for next run
    for k,v in logpos.items():
        v = str(v)
        fo.write(k+','+v+'\n')
    fo.close()

While I would much prefer to have these metrics run as a DSO within Gmond this particular module instead runs from a cron entry every 60 seconds. Because of this I use the gemetic.py program to send these metrics along for processing.  I also add the --dmax=120 option to set a lifetime of 2 minutes. More on this later. Each metric being collected that is dynamic must be custom-named before being sent to Gmond as it is unique. So, when I call gemetric.py I insert the app_id as part of the metric name. This is why we can quickly overwhelm our Ganglia Web system with so many .rrd files as these arrive. 

My module collects approximately 2 dozen metrics based upon the above description. I collect some non-dynamic metrics that I want to trend and not have change such as total number of :80 requests and :443 requests every 60 seconds.  For my dynamic metrics, I append these based upon type to lists within the metric module and sort the top5 by volume (number of requests) before sending along to Gmond. 

[Part III: Dealing With Metric Overload](https://github.com/dcarrollno/Ganglia-Modules/wiki/Part-III-Dealing-With-Metric-Overload---Dynamic-Sweeper)