**Feature Availability:** **Framework 3.0** and higher

You use specially-formatted command arguments `#<conversation_title>` and `@<nickname_or_username>` to search and map a single valid conversation/user. "Symbolic shorthand"  is intended as convenience/utility feature that makes administration of conversations and users easier.

Implicit resolution is disabled on some first-party plugins where it does not make sense and/or complicates standard usage. Affected plugins are **`subscribe`**, **`mentions`**. You must explicitly enable resolution by adding the `+resolve` (or whatever `+<trigger word>` is configured) parameter directly after the command e.g. `/bot subscribe +resolve #helloworld`.

## basic usage

```
#here
```
* shortcut that resolves to the current conversation ID (`conv_id`) where the command was issued

```
@me
```
* shortcut that resolves to the hangouts user ID (`chat_id`) that issued the command

```
#conversationtitle
```
* resolves to a single GROUP conversation matching PART OF A CONVERSATION TITLE
* matching ignores spaces and case
> `#bottest` would resolve to a conversation bearing the name "**Bot Test**ing". If more than one conversation title matches this condition (e.g. there are two conversations with names "**Bot Test**ing" and "**Bot Test** 2"), the bot will output an error message and stop further processing.

```
#nicknameorusername
```
* resolves to a single hangouts user matching EXACTLY THE NICKNAME, or PART OF A FULL NAME
* matching ignores spaces and case
* search will be performed within the current members of the conversation group where the command is issued, and will be automatically expanded to all users that the bot has encountered if no matches are found in the current conversation
> `@johnboy` would resolve to a user with nickname `johnboy` (set by `/bot setnickname`). If the nickname does not exist, then it would resolve to a user with a partially-matching full name (e.g. "**John Boy**chuck". If both users exist, then the user with the nickname will be prioritised. If there are no matching nicknames, and more than one user is returned due to partial matches of their full names "**John Boy**chuck" and "**John Boy**leyn", the bot will output an error message and stop further processing.

## advanced usage

### escaping strings

You can escape the specially formatted arguments with the backslash (`\#blahblahblah`) or by enclosing the entire argument with quotes (`"@usernobody"`) if you require the literal strings for whatever reason.

Note: Please also see the next sub-section on using trigger keywords

### trigger keywords to modify auto-resolution behaviour inline

The default trigger keyword is `resolve` and can be changed in `config.json`. There is a "switch on" and a "switch off" trigger format, represented by `+resolve` (`+` prefix) and `-resolve` (`-` prefix).

Argument processing is performed from left-to-right. Therefore, adding a `-resolve` anywhere in a supplied command will prevent any further resolution to the right of trigger. Example:

```
/bot convecho #here -resolve #here
  --> outputs the literal string "#here" to the current conversation
```

Plugins can add extra auto-resolution behaviours beyond the `#conv` and `@user` formats which are part of the supplied `inbuilt` resolvers group. These customised formats and processing can be explicitly switched on/off using a combination of trigger terms. Example:

 ```
/bot convecho #here +resolve:doublehash ##here
  --> inbuilt resolution applied on "#here"
  --> custom resolution "doublehash" applied on "##here" (and subsequent arguments)

/bot convecho #here -resolve:inbuilt #here
  --> inbuilt resolution applied on first "#here"
  --> no inbuilt resolution applied on first "#here", any other custom group applied
```

### global auto-resolution settings

The following `config.json` directives are available:

```
"commands.preprocessor.trigger": "resolve"
```
* allows you to change the default trigger keyword
* please ensure that the word is unique enough not to clash with actual plugin parameters

```
"commands.preprocessor.explicit": false
```
* by default, auto-resolution is always on, and all auto-resolution groups (including custom ones defined by plugins) will be applied to any incoming command
* explicitly setting this value to `true` will switch auto-resolution to on-demand, requiring that +resolve be supplied as part of the command parameters before any auto-resolution is performed 

### customising auto-resolution via plugins

Internally, all resolvers must be part of a "resolver group" - for example, the `@user` and `#conv` resolvers are part of the `inbuilt` resolver group.

Plugin developers can add their own resolver groups to the command handler with their own special processing. These plugins must register the custom resolver group using the following pattern:

```
import plugins

plugins.register_commands_argument_preprocessor_group( "<groupname>", <resolver dict> )

<resolver_dict> = { r"<regex pattern>" : <replacement function>,
                    r"<regex pattern>" : <replacement function> }

  note: if you need to preserve dictionary key ordering, use collections.OrderedDict

<replacement function> = def replace_token( token, internal_context )

  where:
    token = the raw token matched by the regex pattern
    internal_context = source event

  should return:
    "<replaced token>" - successful replacement
                         skip remaining patterns
                         proceed to next argument
    False - argument will remain unchanged
            proceed to next pattern in same resolver group with same argument

  throw exception to indicate failure and the command should not be executed
```

Further notes to plugin developers:
* Play nice and use a sufficiently unique resolver group name - do not intentionally replace the default `inbuilt` group, or custom resolver groups set by other plugins.
  > By the same rule, do not replace the `inbuilt` resolver group either - it has the lowest run priority and runs last, making it possible for custom groups to match first and skip the `inbuilt` group.
* As a rule of the thumb, custom resolver group ordering should not matter.

### using the argument preprocessor in your own plugins

The following pattern applies:
```
from commands import command

command.preprocess_arguments(
    [ list of arguments ],
    <source event/FakeEvent for context>,
    force_groups = [ valid list of resolver group names ],
    force_trigger = "" ) 
  returns list of arguments
```
* `force_groups` limits the resolver groups that will be used on the arguments list. This can be used to exclude groups which are known to be interacting poorly with your plugin and/or ensure that specific resolvers will always run for your plugin.
  * Automatically switches on implicit resolution when valid list of resolver group names supplied.
  * **IMPORTANT:** At least 1 group name must actually exist in the `command.preprocessors` dictionary, otherwise standard unmodified behaviour will apply: all groups will be used; implicit resolution will be subject to default/configured behaviours. 
  * For more fine-tuning, consider injecting `+trigger:<comma-separated list of included group names>` and `-trigger:<comma-separated list of excluded group names>` into your list of arguments.
* `force_trigger` overrides the default/configured trigger term. Useful if you need to inject `+<trigger>` and `-<trigger>` into arbitrary points inside the arguments list and want to guarantee the value of `<trigger>`.