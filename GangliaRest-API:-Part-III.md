**GangliaRest Indexer**

Once we had Redis integrated things were running smoothly. API requests would arrive, if the location was found in Redis cache it was used, otherwise on a miss the filesystem was walked for the node and metric. Once those were located, the location was written to Redis for future requests. But, for how long should we cache a node location?  There are two cases where we may want to remove cached entries:
- When we take a node down and no longer need it.
- Dynamic nodes that may come and go. (for example elastic operations) 

