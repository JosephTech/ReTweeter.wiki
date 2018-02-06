# Introduction
I was looking for a practical project to help me learn MongoDB. I realised that the ideal data source already existed in my Python ReTweeter project (FurzedownTweets). The basic Tweet object exposed using JSON by the [Twitter API](https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/tweet-object) is a great example of the sort of hierarchical document which MongoDB is designed to handle. 

# Approach
## Creating a MongoDB Database
I looked at installing MongoDB locally. However, as my ReTweeter bot is now running in the cloud, it would make sense to keep the data there too. 

I discovered [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - database as a service - hosted and managed by MongoDB in the cloud, and with a free tier providing 512MB storage over a 3 node replica set - ideal for a low data volume educational project. It also has a neat desktop GUI - [MongoDB Compass ](https://www.mongodb.com/products/compass), which makes connecting and reviewing data super easy. However, it's also possible to connect via the Mongo command line.
