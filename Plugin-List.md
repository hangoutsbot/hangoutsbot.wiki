(Note for Developers & Botmins: Plugin file/folder are matched to their actual names e.g. the **default**
  plugin can be found as `plugins/default.py`; and the **image_linker_reddit** plugin files can be found 
  in the `plugins/image_linker_reddit/` subfolder)

# Standard Plugins

These are user-centric plugins.

* [**api**](https://github.com/hangoutsbot/hangoutsbot/wiki/API-Plugin):
  API to allow external services to run commands on the bot.
* [**autoreply**](https://github.com/hangoutsbot/hangoutsbot/wiki/Autoreply-Plugin):
  bot will automatically reply to some keyword it sees in chats
* **botaliases**:
  allows custom aliases for bot (e.g. `/bot`, `!bot`, `!xyz`, etc)
* [**botaddnotify**](https://github.com/hangoutsbot/hangoutsbot/wiki/Botaddnotify-Plugin): 
  if the bot added to a HO conversation the bot sends a message to the bot admins in 1:1 message.
* [**botalive**](https://github.com/hangoutsbot/hangoutsbot/wiki/Botalive-Plugin): 
  advances the bot's last read status (watermark) every 15 minutes for global admins
  1-to-1s, and groups every 3 hours - so that you know the bot is working
* [**cam_mail_intercept**](https://github.com/hangoutsbot/hangoutsbot/wiki/Cam-Mail-Intercept-Plugin):
  used for integrating surveillance systems, webcams and home automation systems into hangoutsbot
* [**chance**](https://github.com/hangoutsbot/hangoutsbot/wiki/Chance-Plugin):
  users can roll a dice and flip coins
* [**chatlogger**](https://github.com/hangoutsbot/hangoutsbot/wiki/Chatlogger-Plugin):
  log all chats to individual files, a modernised version of the obsolete chatlogger hooks  
* [**cleverbot**](https://github.com/hangoutsbot/hangoutsbot/wiki/Cleverbot-Plugin):
  implements (unofficially) [Cleverbot](http://www.cleverbot.com/) replies to user messages
* [**convtools**](https://github.com/hangoutsbot/hangoutsbot/wiki/Conversation-Tools-Plugin): 
  add users and create conversations
  * [**convtools_invitations**](https://github.com/hangoutsbot/hangoutsbot/wiki/Conversation-Invitations-Plugin): 
    issue invites from one chat to another, and lets users claim them
* [**default**](https://github.com/hangoutsbot/hangoutsbot/wiki/Default-Commands-Plugin):
  standard set of commands that can be used for bot administration and testing
* [**dnd**](https://github.com/hangoutsbot/hangoutsbot/wiki/DND-Plugin): 
  sets *Do Not Disturb* status, used by plugins: **mentions**, **subscribe**
* [**easteregg**](https://github.com/hangoutsbot/hangoutsbot/wiki/Hangouts-Easter-Eggs-Plugin):
  delight (annoy) users with ponies and pitchforks!
* [**image_linker_reddit**](Reddit-Image-Linker-Plugin):
  detects keywords and displays meme-related images - based on
  [Reddit Image Linker Bot](http://www.reddit.com/r/image_linker_bot/comments/2znbrg/image_suggestion_thread_20/)
* [**forecast**](https://github.com/hangoutsbot/hangoutsbot/wiki/Forecast-Plugin):
  gets current weather for a given location 
* [**forwarding**](Forwarding-Plugin):
  forward messages from one conversation to another
* **humor_hangoutcalls**:
  detects video/voice calls and displays an amusing message after the call ends -
  also useful as working example for video/voice call handling
* [**image**](https://github.com/hangoutsbot/hangoutsbot/wiki/Image-Plugin):
  implements shared image validation and upload functions for other plugins -
  should be loaded when other plugins that rely on images are used, and/or you're developing image-based plugins
* **image_links**:
  detects user-posted image links and attaches the image 
  (works with [imgur](https://imgur.com) links too!)
* [**image_memegenerator**](Meme-Generator-Image-Plugin): 
  searches and returns related meme from http://memegenerator.net/
* [**image_screenshot**](https://github.com/hangoutsbot/hangoutsbot/wiki/Image-Screenshot-Plugin): 
  take screenshots of urls (with the [phantomjs](http://phantomjs.org/) headless web-browser)
* [**lookup**](https://github.com/hangoutsbot/hangoutsbot/wiki/Lookup-Plugin):
  search a linked google spreadsheet and return the row
* [**lottery**](https://github.com/hangoutsbot/hangoutsbot/wiki/Lottery-Plugin):
  administrators can create and run "lucky draws" for users
* [**mentions**](https://github.com/hangoutsbot/hangoutsbot/wiki/Mentions-Plugin):
  receive an alert when somebody @mentions your name or nickname
* **metar**:
  display aviation weather reports (e.g. `/bot {metar|taf} <icao-airport-code>`)
* [**monitoradds**](https://github.com/hangoutsbot/hangoutsbot/wiki/Monitoradds-Plugin):
  warn non-admin/*mod* users who add others into group hangouts 
* [**namelock**](https://github.com/hangoutsbot/hangoutsbot/wiki/Namelock-Plugin):
  lock the title of any group conversation and prevent users from changing it
* [**pluginmanager**](https://github.com/hangoutsbot/hangoutsbot/wiki/Pluginmanager-Plugin):
  view all available plugins, load and unload plugins, and rewrite your config
  **`[ver>=3.0.0]`** integrated as a system-level plugin and no longer needs to be loaded
* [**remind**](https://github.com/hangoutsbot/hangoutsbot/wiki/Remind-Plugin):
  set a reminder for yourself or a group X minutes from now
* [**restrictedadd**](https://github.com/hangoutsbot/hangoutsbot/wiki/Restricted-Add-Plugin): 
  only authorised users can add the bot into a conversation
* **showme**:
  retrieve images stored in hangoutsbot server (README in plugin)
* **simplewikipedia**:
  retrieve info from wikipedia with `/bot wiki <term>`
* [**simplytranslate**](https://github.com/hangoutsbot/hangoutsbot/wiki/Simply-Translate-Plugin): 
  translate any sentence with Google Translate integration -
  **currently broken, may be removed**
* [**slack**](https://github.com/hangoutsbot/hangoutsbot/wiki/Slack-Plugin):
  basic message synchronisation/relay for hangouts and slack chats - limited support
* [**slackrtm**](https://github.com/hangoutsbot/hangoutsbot/wiki/SlackRTM-Plugin):
  full-fledged message synchronisation/relay for hangouts and slack chats
* [**spawn**](https://github.com/hangoutsbot/hangoutsbot/wiki/Spawn-Plugin):
  run pre-configured unix command, redirect output back to conversation or DM to user
* [**spotify**](https://github.com/hangoutsbot/hangoutsbot/wiki/Spotify-Plugin):
  adds music links to a Spotify playlist
* **starter**:
  basic set of tools and functionality to get the bot running
* [**subscribe**](https://github.com/hangoutsbot/hangoutsbot/wiki/Subscribe-Plugin):
  receive alerts when specific keywords are said in a chat
* [**syncrooms**](https://github.com/hangoutsbot/hangoutsbot/wiki/Syncouts-Plugin):
  sync messages between separate hangouts group chats
  * [**syncrooms_config**](https://github.com/hangoutsbot/hangoutsbot/wiki/Syncouts-Plugin#managing-syncouts-via-bot-commands): 
    attach/detach conversation groups to syncroom groups using bot commands
  * [**syncrooms_autotranslate**](https://github.com/hangoutsbot/hangoutsbot/wiki/Syncouts-Plugin#automatic-translation-in-syncout-rooms): 
    automatic translation of chats between conversation groups -
    **currently broken, may be removed**
* [**telesync**](https://github.com/hangoutsbot/hangoutsbot/wiki/Telesync-Plugin):
  full-fledged message synchronisation/relay for hangouts and telegram chats
* [**twitter**](https://github.com/hangoutsbot/hangoutsbot/wiki/twitter-Plugin):
  *missing documentation*
* [**tldr**](https://github.com/hangoutsbot/hangoutsbot/wiki/TLDR-Plugin):
  store text (a *TLDR*) for later retrieval - similar to pinning content
* **urbandict**:
  get definitions from the creative users at http://www.urbandictionary.com with `/bot urbandict <term>`
* [**webbridge_hubot**](https://github.com/hangoutsbot/hangoutsbot/wiki/Hubot-Integration):
  integrate with [HUBOT](https://hubot.github.com/)
* **wolframalpha**: 
  query [WolframAlpha](http://www.wolframalpha.com/) using `/bot ask <term>`.
  requires an API key from the [website](http://products.wolframalpha.com/api/)
* **xkcd**:
  show comic from an XKCD link e.g. http://www.xkcd.com/<number>

# Example Plugins

These plugins are suitable references for beginning plugin developers.

Note: Plugin names that start with an underscore (`_`) are disabled on startup.

* **_example_memory**:
  demonstrates bot per-user and per-conversation memory
* **_example_printrenames**:
  outputs conversation rename events to console
* **_example_watchmembers**:
  outputs group membership changes i.e. users joining and leaving to console
* **_example_webbridge**:
  simple web-bridge that implements an incoming request listener with
    [BaseBotRequestHandler](BaseBotRequestHandler-Class)
    and an outgoing message handler (outputs to console)

# Unit-test Plugins

Unit-test plugins are used to test key framework features. They are also suitable for intermediate to
  advanced plugin developers.

Note: Plugin names that start with an underscore (`_`) are disabled on startup.

* **`[ver<2.7]`** [**unittest_convmem**](Permanent-Memory#permamem-diagnostics--repair)
  * helper plugin for [permanent conversation memory](Permanent-Memory)
* **`[ver<2.7]`** [**unittest_tags**](Users-and-Conversations-Tagging#basic-tag-manipulation) 
  * helper plugin for [users and conversations tagging](Users-and-Conversations-Tagging)
* **`[ver<2.7]`** **unittest_geticon**; **`[ver>=2.7]`** **_unittest_geticon**
  * uses hangouts `contact/getentitybyid` API query to retrieve photo url of user
* **`[ver<2.7]`** **unittest_reprocessor**; **`[ver>=2.7]`** **_unittest_reprocessor**
  * test hidden message context and processing
* **_unittest_memory**
  * low-level test function for `bot.memory`
  * **WARNING: enabling and using this plugin can result in memory corruption!**
* **_unittest_shutup**
  * test sending handler priority and suppression 
  * **WARNING: enabling this blocks all bot messages!**
* **`[ver<2.7]`** **unittest_statusevents**; **`[ver>=2.7]`** **unittest_statusevents**
  * demonstrates watermark and typing handlers, output latest read state (watermark) of users and their active typing status to console/`stdout`