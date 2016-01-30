**Ganglia Dynamic Metrics?** 

Ganglia is great for long-term trending of metrics across your enterprise. I've used it at several companies, authoring hundreds of modules to accomplish a wide variety of metric gathering situations.  One scenario where Ganglia may not be ideal is in the area of short-term dynamic metrics and in fact it takes some work to achieve this. What do I mean by "short-term dynamic metrics?"  Here is an example:

I have farms of web servers that handle a billion hits a day from dozens of customers and at any given time I'd like to trend which are sending the highest volume of any given type of connection, ranked by a customer id provided. In fact, I'd like to know who the top 5 senders of traffic are by volume every 60 seconds. This sort of metric is highly dynamic. It can change every 60 seconds, shifting the ranking. Some might argue Ganglia is not the best platform to handle this but I like everything consolidated into as few monitoring platforms as possible.

