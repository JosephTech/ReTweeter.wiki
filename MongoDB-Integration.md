# Introduction
I was looking for a practical project to help me learn MongoDB. I realised that the ideal data source already existed in my Python ReTweeter project (FurzedownTweets). The basic Tweet object exposed using JSON by the [Twitter API](https://developer.twitter.com/en/docs/tweets/data-dictionary/overview/tweet-object) is a great example of the sort of hierarchical document which MongoDB is designed to handle. 

# Approach
## Creating a MongoDB Database
I looked at installing MongoDB locally. However, as my ReTweeter bot is now running in the cloud, it would make sense to keep the data there too. 

I discovered [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - database as a service - hosted and managed by MongoDB in the cloud, and with a free tier providing 512MB storage over a 3 node replica set - ideal for a low data volume educational project. It also has a neat desktop GUI - [MongoDB Compass ](https://www.mongodb.com/products/compass), which makes connecting and reviewing data super easy, as well as showing stats relating to performance etc. However, it's also possible to connect via the Mongo command line.

## Extracting Twitter Data to Json
I did not want the availability of the database to compromise the functionality of my TwitterBot, so opted for a batch solution. For each status that is retweeted, I write the Tweet JSON out to a text file. The files are imported and rolled each night. This decouples the TwitterBot functionality from the database availability.

### Python Script Modifications
* After each retweet, call new `saveTweetJsonToFile` function. This is wrapped in a try..catch block.
* Get latest daily file name (this is created if it does not exist)
* The Tweepy API I am using exposes a status object which represents all the data relating to a given Tweet. It is not [JSON serializable](https://stackoverflow.com/questions/27900451/convert-tweepy-status-object-into-json), but it does have a `_json` property which can be extracted using the Python `json.dumps` function.
* MongoDB assigns an arbitrary _id value based on [ObjectId](https://docs.mongodb.com/manual/core/document/) to each record entered if it does not already contain an `_id` field. I wanted to override this default behaviour and use the Twitter Status ID as the _id value for each document inserted. I solved this by creating an `addDatabaseId` method. This takes the json for one tweet, fetches the Twitter Status ID (stored in `id_str`) and assigns it to a new `_id` field.
* The end result is a daily file containing the full json for each tweet status that has been retweeted by my TwitterBot that day

## Importing Json into MongoDB
I now have a text file for each day, containing all the data relating to statuses retweeted by my TwitterBot. The next step is to import this data into my MongoDB. For this, I used the [pymongo](https://api.mongodb.com/python/current/) Python/MongoDB library.

* Re-runnable: all batch processes should be re-runnable. My `loadTweets.py` script calculates yesterday's start and end time, and deletes any data which may already exist between those times.
* I then open the json file, and extract the data into an array
* I iterate the array and use the pymongo `insert_one` method to insert the json into MongoDB
* Date/Time Format Problem - I was planning to do some analysis on my Twitter data by date and time. Unfortunately, the Date/Time fields in the json are converted to string when they are imported. I did not want to have to perform type conversions on these every time I ran a query in MongoDB. After inserting my tweet data, I run an update function which finds any `created_at` fields in the collection which have string value, and converts them to datetime.
```
#update string dates to datetime
    print('converting strings to dates...')
    for doc in tweet_database[collection].find({"created_at": {"$type": 2}}):
        tweet_database[collection].update_one(
            {'_id': doc['_id']},
            {'$set':{'created_at' : datetime.strptime(doc['created_at'], "%a %b %d %H:%M:%S +0000 %Y")}})
```

## Conclusion
I now have a daily batch process, (run via a cron job) which processes my daily json file and uploads it to my MongoDB database. This has given me, though obviously not big data, a reasonable base from which to experiment with MongoDB querying, aggregation and map/reduce.

It's also expanded my Python knowledge in having to overcome various issues as described above. Next step is to create some web pages which will show analyses of the data being recorded by FurzedownTweets - who knows, it may be useful to someone!

