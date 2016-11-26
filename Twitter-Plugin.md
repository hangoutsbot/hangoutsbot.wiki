# Twitter plugin

This plugin listens for  messages containing _only_ a link to a Tweet and pulls the text and any attached images from it, and then posts it to the Hangout.

## Setup

1. Create a Twitter project at [https://apps.twitter.com/](https://apps.twitter.com/). Call it anything you want.
2. Give your bot your **Twitter API Key** and **Twitter API Secret** using `/bot twitterkey` and `/bot twittersecret` respectively.

## Commands

Admin only:

* `/bot twitterkey` - set the Twitter API Key for your bot
* `/bot twittersecret` - set the Twitter API Secret for your bot.
* `/bot twitterconfig` - output your Twitter API config for debugging purposes