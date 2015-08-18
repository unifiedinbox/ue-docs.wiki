August 2015 by Emy Carlan

# How to automate posting to social media platforms

So you have an app and you need to publish posts on social media platforms, when something happens in your app (the user clicks an option, or some trigger is given)? Search no further, this is where all your questions are being answered.

There are 3 ways of achieving this, and all of them come with advantages and pitfalls. We're going to look at 3 common social media platforms and how to integrate them programatically into your app, as integrating other platforms is similar (or easier). The most popular channels are, obviously, Facebook, Twitter and LinkedIn.

Before we go into this, no matter which option you choose, you have to create apps on each of these platforms:
* Creating a Facebook app is explained in steps on their [developer pages](https://developers.facebook.com/docs/apps/register). The process is very clear, but it takes a while. So grab a cup of coffee and do this. I'll be waiting.
  * Note that if you want to post to Facebook pages (for example), you need the [manage_pages and publish_pages permissions](https://developers.facebook.com/docs/facebook-login/permissions/v2.4#reference-manage_pages), which require approval from Facebook. But you need to do this only after building your app, as they need to test it before approving, so your app has to be functional. You can do the testing with the accounts of your app administrator(s), as all permissions will work for them.
* For Twitter it's a bit simpler. Just go [here](https://apps.twitter.com/app/new), create your app, and make sure you have the "write" permission enabled, so you can post tweets.
* Creating LinkedIn apps starts [here](https://www.linkedin.com/developer/apps/new).


## Option 1: Use existing libraries

There are many libraries out there that offer nice methods for interacting with social media APIs.

`client.update("I'm tweeting with @gem!")`

* Facebook provides an extensive list of libraries, for the language of your choice. [Check them out!](https://developers.facebook.com/docs/apis-and-sdks)
* Twitter has also compiled a nice list of libraries [here](https://dev.twitter.com/overview/api/twitter-libraries).
* For LinkedIn, you can use:
  * [Javascript SDK](https://developer.linkedin.com/docs/js-sdk)
  * [Android SDK](https://developer.linkedin.com/docs/android-sdk)
  * [iOS SDK](https://developer.linkedin.com/docs/ios-sdk)
  * [Ruby gem](https://github.com/emorikawa/linkedin-oauth2)
  * [PHP library](https://github.com/Happyr/LinkedIn-API-client)
  * Google for other languages.

### Advantages
* Easy access to the APIs via simple methods;
* Less development time;

### Disadvantages
* Each library has a different syntax;
* Sometimes the libraries stop being maintained;


## Option 2: Do it your way

If you're one of those people that prefer doing things their way and not relying on any libraries, you can read through the REST API documentations of each social media platform and build your own library/setup to automate posts. This takes a lot longer to get done, but once you have it, it should be easier to maintain and build new features on top of it.
So, have fun reading and building!
* [Facebook Graph API](https://developers.facebook.com/docs/graph-api)
* [Twitter REST API](https://dev.twitter.com/rest/public)
* [LinkedIn REST API](https://developer.linkedin.com/docs/rest-api)

### Advantages
* Clean code structure;
* Easy to maintain;
* The code is tailored to your app (no unused code);

### Disadvantages
* High development costs;
* Maintenance has to be done by you, and you'll have to do it pretty often, as in our days the social media giants are changing their APIs faster than most companies can iterate.


## Option 3: Use the Unification Engine (recommended)

There's a company out there that wants to make developers lives easier. It's called Unified Inbox and they have just launched the [Unification Engine](http://unificationengine.com/), which offers a single unified set of APIs for posting to Facebook, Twitter, LinkedIn, Xing and Weibo.

The Unification Engine API is capable of posting to multiple social media channels with a single API call. You can also add links, images or hashtags to your posts, and never worry about maintaining the code. They do it all for you. It's even free for small projects!

Head on to their pages and check our [the documentation](http://developer.unificationengine.com/). You'll be up and running in no time.

### Advantages
* One API for multiple platforms;
* No maintenance required;
* Free for small projects;

### Disadvantages
* As your app scales up, you will need to upgrade to a paid plan.

**Note:** As an investor at Unified Inbox, I can give you an inside information: there are more integrations on their roadmap, including IMAP, Exchange, FullContact, WeChat, Instagram, Google+. You'll thank me later ;)