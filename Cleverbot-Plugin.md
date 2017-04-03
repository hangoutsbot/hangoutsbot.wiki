Requires: **cleverbot**

Unofficial plugin that implements context-aware [Cleverbot](http://www.cleverbot.com/) replies into chats.

Cleverbot can randomly reply to user messages based on a preset "chance-to-reply" setting in `config.json`
  that can be set on a per-conversation or global basis.

Note: This plugin requires an official API key from https://www.cleverbot.com/api/

# Configuration

Note: All keys should be set in `config.json`

`"cleverbot_api_key": "<api key>"`

* Register on https://www.cleverbot.com/api/ to get an API key

`"cleverbot_percentage_replies": "0"` (default)

* Can be set per-conversation or globally
* Determines the chance that Cleverbot might reply to a message in a chat, range: 0 - 100% chance.

`"cleverbot_segregate": true` (default)

* Can be set per-conversation or globally
* Determines whether cleverbot shares memory between all conversations or maintains separate memory instances for
  different conversations. 

  > Any conversation set explicitly to `"cleverbot_segregate": false` will share the same memory instance. 
    Privileged information shared with cleverbot in one conversation might be accidentally shared in another.

# User Commands

`/bot chat <something>`

* Directly say `<something>` to Cleverbot (and get a reply)

# Admin Commands

`/bot chatreset [<optional conv id>]`

* Removes an API instance for a supplied `<conv id>` or the current conversation, if it exists
* Effectively restarts a cleverbot conversation from a blank slate
