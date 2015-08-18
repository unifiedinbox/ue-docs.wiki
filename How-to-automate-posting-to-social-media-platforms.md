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
* Twitter has also compiled a nice list of liraries [here](https://dev.twitter.com/overview/api/twitter-libraries).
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

If you're one of those people that prefer doing things their way and not relying on any libraries, 


until the APIs start to change. Then, maintenance becomes a big pain - especially that recently, the social media giants are changing their APIs faster than most companies iterate.


## The ideal solution: Unification Engine

Unified Inbox has just launched the Unification Engine, which offers just that: using a single set of APIs for posting to Facebook, Twitter, LinkedIn, Xing and Weibo. They do all the maintenance, so you can focus on your product.

Save time and write less code, by using the Unification Engine API. It is capable of posting to multiple social media channels with a single API call. You can also add links, images or hashtags to your posts, and never worry about maintaining the code. They do it all for you.

 