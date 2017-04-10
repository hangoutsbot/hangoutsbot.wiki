Requires Plugin: **spawn**

This plugin allows users to execute UNIX programs on the bot machine.  The output of the programs
will be redirected either back to the conversation (stdout), or directly to the user (stderr).

To activate spawn commands you must configure it in a global area of `config.json`.  You may optionally optionally change the command settings with a **[per-conversation](https://github.com/hangoutsbot/hangoutsbot/wiki/Configuration#conversations)**
  setting, but all the commands *must* appear in the global section first.
```
    "spawn": {
        "home": "/nonstandard/home/directory",
        "commands": {
            "fortune": {
                "command": ["/usr/games/fortune"]
            },
            "stock-info": {
                "command": ["/home/portfolio/stock-info", "--"]
                "home": "/home/portfolio",
                "allow_args": true
            }
        }
    }
```

## Environment

In addition to calling the program, the following environment variables are
set, which allows the calling program more visibility into the context by
which it is called:

- `HANGOUT_USER_CHATID` - the Google Hangouts chat ID for the user (and any 1:1 conversation with the user)
- `HANGOUT_USER_FULLNAME` - the full name of the user who called the command
- `HANGOUT_CONV_ID` - the Google Hangouts chat ID for the conversation the user was in where the command was issued.
- `HANGOUT_CONV_TAGS` - a comma-separated list of tags associated with this command [good for access control](https://github.com/hangoutsbot/hangoutsbot/wiki/Access-Control-with-Tags).

## Tags and Invoking Commands

All commands created with spawn are, by default, administrator-only commands.  Tags are supported,
so you can allow some users, in some hangouts to execute commands, or you can, using the [`commands_user`](https://github.com/hangoutsbot/hangoutsbot/wiki/Customising-Access-Control#commands_user)
dictionary in `config.json` change the privilege of the command.

Each command, when registered is tagged with `spawn-`_commandname_.  If one wanted all users of a conversation
to be able to run the `fortune` command, one could simply go to that conversation and type: `/bot 
issue the command `/bot tagset convuser here:spawn-fortune` which would enable anyone to issue `/bot fortune` in that hangout.

## Security notes:

While some attempt at security has been made, it's neither guaranteed or
complete.  If you're running the bot as a privlieged user, you get what
you deserve when you get hacked, and we will all laugh at you when you
share your sad story.

If `allow_args` has been set to true, any arguments passed in by the user
are also passed to the program.  *Use this with caution*, and also consider
ending your commands with '--' to avoid allowing users to masquerade
arguments as options, should that be an issue for a particular command.

The shell is bypassed, so neither file redirection nor command chaining
is allowed (e.g. `/bot motd ; rm -rf /` will not work).

However, whenever you use the `allow_args` setting, you are passing un-sanitised
arguments off to a UNIX command.  The `motd` example above is deliberately broken
to demonstrate this danger.  The author cleverly added '--' to the example, so the
user couldn't pass options like `--help` into `/bin/cat`, but cat(1) will print the
contents of any file on the command line.  If the user were to type
`/bot motd /etc/passwd`, the command array that would be executed would be:

    ['/bin/cat', '/etc/motd', '--',  '/etc/passwd']

which will, of course, send the contents of both `/etc/motd` and `/etc/passwd` back to
the user.  **You probably don't want that.**