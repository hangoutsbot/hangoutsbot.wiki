Framework 2.7+ introduces the concept of **system plugins**. These are "core" plugins that are always loaded when the bot is initialised. This provides a richer starting command set. This section lists these in-built commands with relevant links:

# Basic Commands

Registered in system plugin: `commands.basic`

## getting help

`help [<command name>]`

* This command is usually available to all users
* Without `<command name>`, the bot will list all available commands in a private message with the user
  * **[ ver >= 2.7 ]** The available commands list may differ from conversation-to-conversation depending on configured [access controls](https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags)
* When a `<command name>` is supplied, the bot will try and retrieve any available command-specific help
* **[ ver >= 2.7 ]** An `impersonate` sub-command is available for [configured bot administrators](https://github.com/hangoutsbot/hangoutsbot/wiki/Configuration#admins) to impersonate another user in other conversations to see what commands are available to them - this subcommand is useful for diagnostics and **cannot be used** to run other commands under a different identity. Usage: `/bot help impersonate <user id> [<conv id>]`

## switching language

`locale <language code>`

* This command is usually available only to admins
* Temporarily switches the bot language to a supported language from the [translation project](https://github.com/hangoutsbot/hangoutsbot-locales)
* Resets to English (untranslated) on bot restart

## stop using bot features

`optout`

* This command is usually available to all users
* Toggles opt-in/opt-out of advanced bot features
* Works by making existing 1-on-1 chat with the specific user invisible to the bot
  * Bot will continue responding to the user in a group chat, but any feature/plugin which requires a 1-on-1 chat is effectively disabled when toggled ON
* Sending a private message to the bot when you are opted-out will automatically toggle opt-out OFF

## checking the bot is running

`ping`

* This command is usually available to all users
* Bot replies with a `pong`

## display plugin info

Moved to [Plugin Control Commands](Plugin-Control-Commands#display-plugin-info)

## getting bot version

**`[ver>=3.0.0]`** `version [<modulename1> <modulename2> ...]`

`version`

* This command is usually available to all users
* Bot replies with the version number of the framework
* **`[ver>=3.0.0]`** Extra version information for known problematic modules will be output - this list will change over time, depending on [current issues](https://github.com/hangoutsbot/hangoutsbot/issues)
  * Admins can optionally specify a space-separated list of modules e.g. `/bot version telepot appdirs` to retrieve the `__version__` attribute of the specified module(s), if it exists. 

# CONVID Commands

Registered in system plugin: `commands.convid`

Please see: [CONVID Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/CONVID-Commands)

# Logger to Chat Message Commands

Registered in system plugin: `commands.loggertochat`

Please see: [commands list](https://github.com/hangoutsbot/hangoutsbot/wiki/Logger-to-Chat-Message#commands)

# Permamem Commands

Registered in system plugin: `commands.permamem`

Please see: [Permamem Diagnostics & Repair Commands](Permanent-Memory#permamem-diagnostics--repair)

# Plugin Control Commands

Registered in system plugin: `commands.plugincontrol`

Please see: [Plugin Control Commands](https://github.com/hangoutsbot/hangoutsbot/wiki/Plugin-Control-Commands)

# Tagging Commands

Registered in system plugin: `commands.tagging`

Please see: [Basic Tag Manipulation](Users-and-Conversations-Tagging#basic-tag-manipulation)
