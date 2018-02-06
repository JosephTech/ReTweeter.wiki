# Introduction
I was looking for a practical project to help me learn MongoDB. I realised that the ideal data source already existed in my Python ReTweeter project (FurzedownTweets). The basic Tweet object exposed using JSON by the [Twitter API](https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/tweet-object) is a great example of the sort of hierarchical document which MongoDB is designed to handle. 

# Approach
## Creating a MongoDB Database
I looked at installing MongoDB locally. However, as my ReTweeter bot is now running in the cloud, it would make sense to keep the data there too. 

I discovered [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - database as a service - hosted and managed by MongoDB in the cloud, and with a free tier providing 512MB storage over a 3 node replica set - ideal for a low data volume educational project. It also has a neat desktop GUI - [MongoDB Compass ](https://www.mongodb.com/products/compass), which makes connecting and reviewing data super easy, as well as showing stats relating to performance etc. However, it's also possible to connect via the Mongo command line.

## Importing Tweet Data into MongoDB
I did not want the availability of the database to compromise the functionality of my TwitterBot, so opted for a batch solution. For each status that is retweeted, I write the Tweet JSON out to a text file. The files are imported and rolled each night. This decouples the TwitterBot functionality from the database availability.

### Python Script Modifications
* After each retweet, call new `saveTweetJsonToFile` function. This is wrapped in a try..catch block.
* Get latest daily file name (this is created if it does not exist)
* The Tweepy API I am using exposes a status object which represents all the data relating to a given Tweet. It is not [JSON serializable](https://stackoverflow.com/questions/27900451/convert-tweepy-status-object-into-json), but it does have a `_json` property which can be extracted using the Python `json.dumps` function.
* MongoDB assigns an arbitrary _id value based on [ObjectId](https://docs.mongodb.com/manual/core/document/) to each record entered if it does not already contain an `_id` field. I wanted to override this default behaviour and use the Twitter Status ID as the _id value for each document inserted. I solved this by creating an `addDatabaseId` method. This takes the json for one tweet, fetches the Twitter Status ID (stored in `id_str`) and assigns it to a new `_id` field.
* The end result is a daily file containing the full json for each tweet status that has been retweeted by my TwitterBot that day



