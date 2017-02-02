Requires plugin: **telesync**

```
telesync
Synchronizes messages between Hangouts and Telegram 
```

This plugin can sync 1 Telegram group with 1 Hangouts group.

# Configuration

## 1. Basics

* Required data in Config:
```json
"telesync" : {"api_key": "PUT_YOUR_TELEGRAM_API_KEY_HERE",
              "enabled": true,
              "admins": [],
              "do_not_keep_photos": true,
              "enable_sticker_sync": false,
              "sync_chat_titles": true,
              "sync_join_messages": true,
              "sync_reply_to": true
}
```
* Rest of the instructions will explain what should you do to setup your telesync plugin.

   * Set `"api_key"` to Telegram Bot API key (see [Telegram Bot Guide](https://core.telegram.org/bots) to learn how to get your Telegram Bot API key).

   * You need to add at least 1 Telegram bot admin in order to use syncs properly (non-admin users can't create syncs). To do that, add a Telegrom user id to `"admins"`. (eg. `"admins":["99999999"]`)

   * You can add or remove more than one admins by editing ```config.json``` manually or using `/addadmin` and `/removeadmin` commands. you need to issue bot commands on a private chat with bot otherwise it will give error

  * You need to disable privacy mode for Telegram Bot, otherwise bot can't read messages from Telegram groups hence making syncs useless (again, see [Telegram Bot Guide](https://core.telegram.org/bots))

## 2. Advanced
* Set `"do_not_keep_photos"` to `false` in config.json if you want to keep synced photos on server (where bot runs) after sync completed. you can find saved photos on `plugins/telesync/telesync_photos` folder

* Set `"enable_sticker_sync"` to `true` in config, default is `false` if not set. Sticker will be synced as Photo. On Android default background in Hangouts seems to be black, so transparent parts will be black. ([PR #652](https://github.com/hangoutsbot/hangoutsbot/pull/652))

### 2.a. Sync for G+ profile name
Users can connect their G+ and Telegram profile, so in Hangouts G+ profile name can be used
* User should give `/syncprofile` command in a private chat with the Telegram bot to initialise the sync. The bot will answer with a command like `/bot syncprofile <random number>`
* User should give the command provided by Telegram bot to related Hangouts bot in a private chat
* To disable the sync User should give `/unsyncprofile` command in private chat with the Telegram bot

### 2.b. Sync of reply_to_message 
Syncs the first 30 characters of the initial message a user replied to in Telegram
* Set `"sync_reply_to"` to `true` to enable it.
* Aditionally set `"bot_name"` to the Telegrams pre name, so the bot name is stripped from the initial message if it was synced from Hangouts.

# Commands

## 1. Admin Commands

#### 1.a. Hangouts Bot Commands

* ```/bot telesync <Telegram group ID>``` Sets sync between Telegram Group with given Telegram Group ID and current Hangouts group (The Hangouts group where command issued). You can use ```/whereami``` command on Telegram group to learn groups Telegram chat id.

* ```/bot telesync``` Stops syncing groups. To restart sync, you need to use ```/bot telesync <Telegram group ID>``` command again

#### 1.b. Telegram Bot Commands

* ```/whereami``` Shows current chat's telegram id, just like hangoutsbot's ```/bot whereami``` command

* ```/setsyncho <Hangouts group ID>``` Sets sync between Hangouts Group with given Hangouts Group ID and current Telegram group (The Telegram group where command issued). You can use ```/bot whereami``` command on Hangouts group to learn groups Hangouts group id.

* ```/clearsyncho```  Stops syncing groups. To restart sync, you need to use ````/setsyncho <Hangouts group ID>``` command again

* ```/addadmin <Telegram User ID>``` Adds given Telegram user into Telegram Bot admins list

* ```/removeadmin <Telegram User ID>``` Removes given Telegram user from Telegram Bot admins list

* ```/getme``` Shows Telegram bot's user id, name and username.

## 2. User Commands

#### 1.a. Telegram Bot Commands

* ```/tldr``` Uses HangoutsBot's TLDR plugin, so TLDR plugin must me loaded to use this command. Also keeps synced groups tldr's synced. For more detailed info about how to use this command please see [TLDR Plugin](https://github.com/hangoutsbot/hangoutsbot/wiki/TLDR-Plugin)

* ```/whoami``` Gives user's telegram id. Only usable in a private chat with Telegram Bot.

* ```/syncprofile``` Initializes sync for G+ and Telegram profile ([PR #653](https://github.com/hangoutsbot/hangoutsbot/pull/653))