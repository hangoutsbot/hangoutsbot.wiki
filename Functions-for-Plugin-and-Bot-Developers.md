A reference to the `bot` object is provided to plugins, commands and handlers. The pages linked
  provide documentation for all functionality associated with the object:

* [basic message sending](Message-Sending)
* [conversation and user metadata storage and retrieval with permanent memory](Permanent-Memory)
* [bot memory retrieval and manipulation in `memory.json`](Accessing-and-Writing-memory.json)
* [bot configuration retrieval and manipulation in `config.json`](Accessing-and-Writing-config.json)
* [tagging users and conversations](Users-and-Conversations-Tagging)
* **`[ver>=2.8.0]`** [image uploads and related shared functionality via the `image` plugin](Image-Plugin)
* **`[ver>=3.0.0]`** [chatbridge framework for cross-chat message relays](Chatbridge-Framework)
* **`[ver>=3.0.0]`** [extending the commands argument preprocessor](Auto-Resolution-of-Conversation-and-User-ID#customising-auto-resolution-via-plugins)
* **`[ver>=3.0.0]`** [using the commands argument preprocessor in your own plugins](Auto-Resolution-of-Conversation-and-User-ID#using-the-argument-preprocessor-in-your-own-plugins)

And this... (which doesn't fit anywhere else)

**getting the bot's own account**

`bot.user_self()` 

* returns a dictionary containing: `chat_id`, `full_name`, `email` of the bot's account



