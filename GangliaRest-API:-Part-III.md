**GangliaRest Indexer**

Once we had Redis integrated things were running smoothly. API requests would arrive, if the location was found in Redis cache it was used, otherwise on a miss the filesystem was walked for the node and metric. Once those were located, the location was written to Redis for future requests. But, for how long should we cache a node location?  There are two cases where we may want to remove cached entries:
- When we take a node down and no longer need it.
- Dynamic nodes that may come and go. (for example elastic operations) 
We should ideally then figure out a TTL for our cached items. More on this later. 

Given how efficient Redis really is, and how easy the API was to employ, I figured maybe it was time to write an indexer that scanned the RRDtree at defined intervals and wrote locations for all nodes to Redis. Then, all API requests would be handled from cache, assuming new nodes were not added since the last indexing. The Indexer should ideally be multithreaded and not impact web app serving. It should also know whether the cache is empty (in the case where we removed all Redis entries etc..) and prime the cache on restart. 

Let's take a look at the BackgroundIndexer class.

    class BackgroundIndexer(object):
        """ Threading class
            The run() method will be started and it will run in the background
            until the application exits. """

        primed = False

        def __init__(self, interval=60):
            """ Constructor """

            # Time in secs to check if time to index
            self.interval = interval

            thread = threading.Thread(target=self.run, args=())
            thread.daemon = True                            # Daemonize thread
            thread.start()                                  # Start the execution

        def run(self):
            """ Method that runs background sleeper """

            while True:
                #print('Checking if time to run indexer')   #debug
                self.now = time.time()

                if not self.primed:
                    loglib(cfg.logfile,"INFO: INDEXER: Running Indexer for first time")
                    try:
                        firstrun_indexer = indexer.GangliaIndexer()
                        firstrun_indexer.indexTimer()
                        self.last_check = time.time()
                        self.primed = True
                    except:
                        loglib(cfg.logfile,"ERROR: INDEXER failed to prime on first run.")
                        self.primed = False

                try:
                    if self.last_check:
                        self.diff = self.now - self.last_check
                        if self.diff > cfg.indexFreq:
                            loglib(cfg.logfile,"INFO: Timer indicates indexer needs to run. Starting indexing")
                            run_indexer = indexer.GangliaIndexer()
                            run_indexer.indexTimer()
                            self.last_check = time.time()  # reset last_check timer
                        else:
                            #print("Not time to run indexer")  # debug
                            loglib(cfg.logfile,"INFO: Timer indicates no need to run indexing. Sleeping for now")
                            #pass
                except:
                    # Setting first marker
                    self.last_check = self.now

                time.sleep(self.interval)

The BackgroundIndexer class is responsible for launching and sitting around waiting to index but checks in every 60 seconds to see if it should index. It's like having your kid in the backseat asking every 60 seconds "Are we there yet?" There are two instances when the BackgroundIndexer determines it is time to index - when the cache is not primed and when the timer tells it to. In both cases, the GangliaIndexer class is called to index. 


    class GangliaIndexer(object):
        ''' Indexer class. This class contains two methods
            which are responsible for indexing operations. Indexing
            the locations of Ganglia node directories into Redis speeds
            up access and response time for API clients requesting metric
            info.  '''

        # Set in /etc/GangliaRest.cfg and defines how often we index
        indexer_frequency = cfg.indexFreq
        index_adds = 0


        def __init__(self):
            ''' Constructor '''


        def indexer(self):
            ''' The indexer method is responsible for establishing
                a connection to the local Redis DB, walking the Ganglia
                RRD tree and indexing directory locations into Redis. We
                do this so we do not need to walk the entire filesystem
                looking for metric locations. '''

            r = redis.Redis(
                host = cfg.redisHost,
                port = cfg.redisPort,
                db = cfg.redisDb,
                password = cfg.redisAuth)

            try:
                for dirName, subdirList, fileList in os.walk(rootDir):
                    for host in subdirList:
                        location = os.path.abspath(dirName+'/'+host)
                        if host.startswith('__SummaryInfo__'):
                            continue
                        else:
                            try:
                                #print("Adding host %s to Redis" % host)
                                r.setex(host,location,cfg.redisTtl)
                                self.index_adds +=1
                                stat = True
                            except:
                                print("ERROR: Error inserting host into Redis")
                                loglib(cfg.logfile,"ERROR: Indexer failed to index host %s" % host)
                                stat = False
            except Exception as e:
                #print("Failed to scan filesystem")
                loglib(cfg.logfile,"ERROR: INDEXER failed. Error reported was %s" % e)
                stat = False

        return(stat)  # in case we want a return status

The Indexer is simple. In a new thread, go off and scan the RRDtree looking for node directories and inject their locations into Redis. In this manner we can either have a lower TTL set on our cache or just be assured most if not all nodes will be cached. 

[Part IV: Options](https://github.com/dcarrollno/Ganglia-Modules/wiki/GangliaRest-API:-Part-IV---Options)