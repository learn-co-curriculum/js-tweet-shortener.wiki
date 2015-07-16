# JS Tweet Shortener

1. Create a hash-table in your `var TweetShortener`
	
	```javascript
	dictionary: {
     "hello": "hi",
     "to": "2",
     "two": "2",
     "too": "2",
     "for": "4",
     "four": "4",
     "be": "b",
     "you": "u",
     "at": "@",
     "and": "&"
  },
	```
	## wordSubstituter
	
2. Pass in the individual `tweet` into `wordSubstituter` function 
3. The `README.md` tells us to return an Array to do so we need to initialize a new Array. 
4. lets call it `shortenedTweet`

	```javascript 
	var shortenedTweet = [];
	```
	
5. Now we need to `split` that tweet we passed in, which is a String to check if we need to substitute the word. 
**Ask the students** Is there a method in Ruby, that you remember? Google to see if there is something similar to the `split`method in Javascript. 
**Talk about** How to call the `dictionary` hash. It is not enough to just call `dictionary[word]` you have to write `tweetShortener.dictionary[word]`.
	
	```javascript
    tweet.split(" ").forEach(function(word){
      if (tweetShortener.dictionary[word.toLowerCase()]){
        shortenedTweet.push(tweetShortener.dictionary[word.toLowerCase()]);
      } else {
        shortenedTweet.push(word);
      }
    });
    return shortenedTweet.join(" ");
```

	This if-clause will check if the word you are at, is a key in your `dictionary` hash. If it is not a key, it will push that word into your new `shortenedTweet` array and if it is a key it will push the substitute for that word which the functions is getting from the `dictionary` hash.
	
	## bulkShortener
6. Pass in the `tweets` to `bulkShortener` function
7. again the `README.md` tells us we need to return an Array
8. lets call it `shortTweets`

	```javascript 
	var shortTweets = [];
	```
	
9. Because we already have a function that does the one tweet shortening for us lets just call it.

	```javascript
	var shortTweet = [];

   tweets.forEach(function(tweet){
     shortTweets.push(tweetShortener.wordSubstituter(tweet));
   });
   return shortTweets;
   
	```
	
	## selectiveShortener
	
10. pass in one `tweet` to `selectiveShortener` function
11. now we have to write an `if-clause` for when the tweet is longer than 140 characters we will shorten it, if it is not longer we will just return the original tweet

	```javascript
	if (tweet.length > 140){
     return wordSubstituter(tweet);
   } else {
     return tweet;
   }
	```
** NOTE ** Although your code is passing and the light is turning green, you will get `length undefined` error. This is regarding the test for the `shortenedTruncator` but it is a good opportunity to show the students how to debug. 
	
	## shortenedTruncator
	
12. pass in your `tweet` to the `shortenedTruncator` function
	
	```javascript
	 if (tweet.length > 140){
      return tweetShortener.wordSubstituter(tweet).slice(0,137)+"...";
    } else {
      return tweet;
    }
    ```