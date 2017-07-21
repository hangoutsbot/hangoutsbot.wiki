Requires plugins: 
* **telesync**
* **`[ver>=3.0.0]`** **image**

This plugin implements the synchronisation/relay of messages between hangouts and telegram. A single telegram 
chat can be synced with another hangouts chat. You can have as many syncs as you like. 

**`[ver>=3.0.0]`** This plugin is **chatbridge-aware**, and plays well with other chatbridge-aware plugins in multi-platform chat relay setups.

# Configuration

## Basic

**`[ver=2.x.x]`** `config.json`:

  ```json
  "telesync" : {
    "api_key": "PUT_YOUR_TELEGRAM_API_KEY_HERE",
    "enabled": true,
    "admins": [],
    "do_not_keep_photos": true,
    "enable_sticker_sync": false,
    "sync_chat_titles": true,
    "sync_join_messages": true,
    "sync_reply_to": true
  }
  ```

**`[ver>=3.0.0]`** `config.json`:

  ```json
  "telesync" : {
    "api_key": "PUT_YOUR_TELEGRAM_API_KEY_HERE",
    "enabled": true,
    "admins": [],
    "enable_sticker_sync": false,
    "sync_chat_titles": true,
    "sync_join_messages": true,
    "sync_reply_to": true,
    "prefer_fullname": false,
    "convert-with-gifscom": true,
    "be_quiet": false
  }
  ```
* Set `"api_key"` to Telegram Bot API key- please see the [Telegram Bot Guide](https://core.telegram.org/bots) to 
  learn how to get your Telegram Bot API key.
* Add at least 1 telesync admin in order to use syncs properly (non-admin users can't create syncs).
  To do this, ensure at least one telegram user id to is added to the `admins` key. Example:
  ```
  admins: [ "123456789", "987654321" ]
  ```
  Add or remove more than one admins by editing `config.json` manually or using the `/addadmin` and `/removeadmin`
  commands in a private message with the bot on the telegram side (preferably in a private chat). 
* **Disable privacy mode for Telegram Bot**, otherwise messages cannot be read from telegram groups, making syncs 
  useless - for more information, please see the [Telegram Bot Guide](https://core.telegram.org/bots)
* Set "be_quiet" to "true" if you don't want the bot respond to unknown commands when a user gives a unknown "/" command in TG.

## Syncing Photos and Stickers

* Set `"do_not_keep_photos"` to `false` in config.json if you want to keep synced photos on server (where the bot runs)
  after a sync has completed. Saved photos are stored in the `plugins/telesync/telesync_photos` folder
  * **`[ver>=3.0.0]`** Synced photos are no longer stored locally, making this config key obsolete.
* Set `"enable_sticker_sync"` to `true` in config, default is `false` if not set. Sticker are synced similarly to photos.
  On Android clients, the default background in Hangouts seems to be black, so transparent parts will be black.
  * **`[ver>=3.0.0]`** All telegram stickers have associated emojis and will always be synced, regardless of whether 
    `enable_sticker_sync` is configured or not. `enable_sticker_sync` only determines whether the actual sticker 
    image will be relayed (`"enable_sticker_sync": true`) or just the emoji (`"enable_sticker_sync": false`)
  * **`[ver>=3.0.0]`** The black sticker background issue can be resolved by installing the `webp` and `imagemagick`
    packages on your operating system. The `image` plugin will automatically handle the conversion from webp to png
    provided that these packages are installed properly. 
* **`[ver>=3.0.0]`** GIF support has been enabled:
  * Static GIF files will be relayed correctly
  * For animated GIF files ([which are converted by Telegram into mp4](https://telegram.org/blog/gif-revolution)):
    * By default, the non-animated thumbnail of the file will be synced, **OR**
    * The mp4 files that telegram uses can be converted back into an animated GIF using the online service provided
      by https://gifs.com - to use this service, set the following configuration key:
      ```
      "convert-with-gifscom": true
      ```
      You can also register an account with https://gifs.com and substitute `true` with your API key if want to store
      and track converted GIFs on the service.

## Profile Sync

Users can connect their G+ user (**`[ver>=3.0.0]`**: Google Hangouts user) and telegram profile. 

1. A user should issue a `/syncprofile` command in a private chat with the Telegram Bot to initialise the sync. 
   The bot will answer with a command in the following format `/bot syncprofile <random number>`
2. The user should then issue the command provided to its hangoutsbot counterpart in a private one-on-one chat
3. The user may unlink profiles by giving the `/unsyncprofile` in a private chat with the Telegram Bot

**`[ver>=3.0.0]`** This feature allows consistent identification of a telegram user across telegram, hangouts and 
any other chatbridge-based relay plugins. It will also enable "command-bridging", linked users will be able to execute
hangoutsbot commands from a telegram chat with their own linked hangouts user identity and privileges.

### Nicknames and full names

**`[ver>=3.0.0]`** Nicknames that have been set by hangoutsbot users with `/setnickname` in the 
[mentions plugin](https://github.com/hangoutsbot/hangoutsbot/wiki/Mentions-Plugin) will be prioritised over full
names when messages are relayed. This default behaviour can be overridden by settings the following key:
```
"prefer_fullname": true
```

## Syncing Reply-To messages

Telegram chats support replying-to messages independent of the chat chronology.

If you use the default configuration, the syncing of first 30 characters of the initial message a user replied to in
a telegram chat is already enabled. The key and value which enables this is:
```
"sync_reply_to": true
``` 
When disabled, replies to any messages on telegram will be treated as normal messages, with no indication of the 
initial message.

# Admin Commands

## hangoutsbot

`/bot telesync <telegram group id>`

Initialise syncing for the supplied `<telegram group id>` and the current hangouts chat where the command was issued. 
Use the Telegram Bot command `/whereami` to determine the `<telegram group id>`. The ID might be a negative number.

`/bot telesync`

Calling the command without any parameters will stop any syncs in the current hangouts chat.

To reinitialise the sync, issue the `/bot telesync <telegram group id>` command again.

## Telegram Bot

`/whereami`

shows current telegram group id for current telegram chat

`/setsyncho <hangouts chat id>`

Initialise syncing for the group identified by the supplied `<hangouts chat id>` and the current telegram chat where 
the command was issued. Use `/bot whereami` in a hangouts chat to determine `<hangouts chat id>`.

`/clearsyncho`

Calling this command will halt any syncs in the current telegram chats.

To reinitialise the sync, issue the `/bot setsyncho <hangouts group id>` command again.

`/addadmin <telegram user id>`

Adds supplied <telegram user id> into the Telegram Bot `admins` list

`/removeadmin <telegram user id>`

Removes supplied <telegram user id> from Telegram Bot `admins` list

`/getme`

Outputs the Telegram Bot user id, full name and username.

# Telegram Bot User Commands

`/tldr`

Uses HangoutsBot's TLDR plugin, so TLDR plugin must me loaded to use this command. Also keeps synced groups tldr's synced. For more detailed info about how to use this command please see [TLDR Plugin](https://github.com/hangoutsbot/hangoutsbot/wiki/TLDR-Plugin)

**`[ver>=3.0.0]`** This feature is deprecated, as users with linked profiles can execute the standard hangoutsbot
command `/bot tldr` directly from a telegram chat.

`/whoami`

Displays the telegram user id. Only usable in a private chat with Telegram Bot.

`/syncprofile`

Initialise profile linking for the current telegram user ([PR #653](https://github.com/hangoutsbot/hangoutsbot/pull/653))

`/unsyncprofile`

Remove any link between the current telegram user and G+/hangouts user