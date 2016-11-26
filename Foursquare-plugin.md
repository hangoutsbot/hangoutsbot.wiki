Allows users to query Foursquare for venues

## Setup

1. Create a project at [https://foursquare.com/oauth](https://foursquare.com/oauth)
2. Give your bot your Foursquare Client ID and secret using `/bot foursquareid` and `/bot foursquaresecret`, respectively

## Commands
### Admin-only

* `foursquareid` - set the bot's Foursquare Client ID
* `foursquaresecret` - set the bot's Foursquare Client secret

### User commands

* `foursquare [type] <location>` - Display up to 10 places near the specified location of the type specified.
  * `type` can be one of: food, drinks, coffee, shops, arts, outdoors, sights, trending, specials