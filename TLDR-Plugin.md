Requires plugin: **tldr**

```
TLDR
Too Long, Didn't Read. 
Term used to explain something (Usually a post) that's too long, and they were too lazy to read. (Urban Dictionary)
```

# Basic Commands
`/bot tldr <message text>`
Add a new entry into the tldr

`/bot tldr <message_number>`
List all tldr messages that the bot has stored for that hangout, unless <message_number> is specified, in which case only that message will be displayed

`/bot tldr clear <message_number | "all">`
Clears only the specified message number, unless "all" is given as message number, which clears ALL entrys - use with care, there is no way back.

`/bot tldr edit <message_number> New text`
Edits the tldr <message_number> and replaces the text with "New text"

# Shared Plugin Functionality

* tldr's functionality could be used from other plugins since commit [dc7ec1d](https://github.com/hangoutsbot/hangoutsbot/commit/dc7ec1d08f8f23c7d7d51f4f3435d40859fb3682)

* [tldr_shared](https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/tldr.py#L15) function from tldr plugin is shared with all other plugins. 
* to use it from your plugin, you can use 
```python
tldr_response = bot.call_shared("plugin_tldr_shared", bot, tldr_args)
```

* tldr_args must be a dict object which contains `params` and `conv_id` keys. 
   - `params` parameters to tldr command
   - `conv_id` hangouts conversation id
   - sample : 
```python 
tldr_args = {'params': ['edit', '1', 'edited', 'tldr'], 'conv_id': event.conv_id }
```

* `tldr_response` will be a string which contains response of tldr plugin.

* see [Sharing Plugin Functionality](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Authoring-(2.4-and-above)#sharing-plugin-functionality) for more details

* see [tg_command_tldr](https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/telesync/__init__.py#L451) function in [plugins/telesync](https://github.com/hangoutsbot/hangoutsbot/blob/master/hangupsbot/plugins/telesync) for sample use