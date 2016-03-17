**Connecting to your Twitter account.**  

1. Create a Twitter account.  

2. Go to dev.twitter.com and create an application. By creating an application, you will get four necessary pieces of information: consumer key, consumer secret, access token, and access token secret. I've replaced my application's strings with 'abc.' 

	     consumer_key = 'abc'
         consumer_secret = 'abc'
         access_token = 'abc-def'
         access_token_secret = 'abc'

3. There is now a connection established between your code and your Twitter account. The next step is to create an API object that acts as the object performing all the actions from your account.   

        import tweepy
        auth = tweepy.OAuthHandler(consumer_key, consumer_secret)
        auth.set_access_token(access_token, access_token_secret)
        api = tweepy.API(auth)

These three steps allow you to control your Twitter account using Python. You can retweet a tweet, post a tweet, or even search all of the tweets from the past 30 seconds. Many uses of Tweepy involve streaming incoming tweets, but for my project I needed to get my own tweets and who retweeted them.

Tweepy returns tweets and users as JSON objects called statuses and users. So if I want to get the past 10 tweets of mine, I would call a method from the API:

	api.user_timeline()

This method returns a list of status objects (the JSON objects that are actually tweets). The issue with this is that I don't care about all of the random pieces of information included in the JSON object-- I just want the tweet's Status ID (which can let me call other methods that act on the tweet). This was one of my first hurdles. Tweepy does not have that much documentation, so figuring out how to extract the information I wanted was a lot of CABTAB-ing and frustration. This was made even more difficult because of Twitter's rate limit which only allows you to make 36 calls every 15 minutes (it's the worst). Eventually, I realized that I could iterate through the list of statuses and use JSON properties to extract the status ID.

	for tweet in api.user_timeline():                       
		results = api.retweets(tweet.id)

tweet.id gives me the tweet's ID and calling api.retweets() on the ID gives me a list of user objects. These user objects are all users who have retweeted that specific tweet. Again, I encountered the same problem-- I only wanted the username of the user, not any of the other information provided (they were giving me location, bio, profile picture, profile color, and a lot more... It was really just a surprisingly superfluous amount of data). 


	retweeters = []
	for tweet in api.user_timeline():                       
		results = api.retweets(tweet.id)
		for person in results:
			user = person.user
			retweeters.append(user.screen_name)

Now that I know how to access just the screen names of the users retweeting my tweets, I can accumulate the data I need and try to begin to implement the page-rank algorithm.