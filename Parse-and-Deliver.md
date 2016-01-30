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

As I move through the lines in the access-log I increment counts for :443 (HTTPS) requests, and using nested conditionals look for specific types of traffic I am interested, incrementing counters for those and recorded the id's I am looking for. 

