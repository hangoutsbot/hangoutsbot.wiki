**Feature Availability:** **Framework 3.0** and higher

---

This feature of the hangoutsbot is a **Work-In-Progress**. Although its inclusion and use implies stability, it is still under development, and may break in (hopefully) small ways from time-to-time. Please use the [Issue Tracker](https://github.com/hangoutsbot/hangoutsbot/issues) to report any issues with the framework or related chatbridge-aware plugins. We also welcome tested and documented extensions to the framework via pull requests.

---

The **Chatbridge Framework** is an upgrade of the existing webbridge framework, and implements a consistent message relay model across all "chatbridge-aware" plugins i.e. cross-platform chat relay (bridge) plugins that are based on the framework. The introduction of this framework is intended to address several interaction issues arising from having multiple relay plugins. General features of chatbridge-aware plugins:

* individual plugins do not have to be cognisant of each other to inter-operate
* "super-group" hangouts conversations will no longer be necessary e.g instead of `slack <> ho1`, `telegram <> ho1`, `ho2 <> ho1`; it is now possibly to implement with arbitrary pairings: `slack <> ho1`, `ho1 <> ho2`, `ho2 <> telegram`
* transparent command bridging - ability to send and process standard hangoutsbot `/bot` commands from an external chat platform, and receive (and correctly) relay output across all relays 

## Technical Overview

Terminology:
* "internal", "internally" - refers to any messages within Hangouts
* "external", "externally" - refers to any messages on the third-party chat platform

The current implementation of the framework uses a **broadcast-repeat** model:
* **broadcast** uses the "sending" handler, and intercepts any message that is intended to be sent to a Hangouts conversation
* **repeat** uses the "messages" handler, and intercepts all messages sent by the user/bot in a Hangouts conversation that did not go through the broadcast subroutine

> **Note:** Any message (internal or external) will only be handled by EITHER the broadcast OR the repeat portion of the framework, NEVER BOTH - an additional flag will be added to the message's context to prevent further relay processing.

Each chatbridge-aware plugin will also require AT LEAST the following code:
* **external message handler**, to listen to messages on the third-party chat platform
* **external message sender**, to be used by the framework to relay internal messages to the third-party chat platform

## Implementation Pattern

A chatbridge-aware plugin must import and extend the [`WebFramework`](https://github.com/hangoutsbot/hangoutsbot/blob/v3.0/hangupsbot/webbridge/__init__.py) class - for the purpose of standardisation we recommend that you use the term `BridgeInstance` when doing so. The rest of the documentation will also refer to whatever class derived from the framework as `BridgeInstance`, `chatbridge` or "bridge instance".

### Base Implementation

The following pattern is the bare minimum for a functional chatbridge that relays messages between Hangouts and a third-party chat platform.

```python
from webbridge import WebFramework

class BridgeInstance(WebFramework):
    def setup_plugin(self):
        """
        [MANDATORY] used as part of the relay identification""" 
        self.plugin_name = "<unique_name_for_bridge_plugin>"

    def load_configuration(self, configkey):
        """
        used by broadcast-repeat handlers

        [OPTIONAL] loads ENTIRE configuration of the 
          bridge plugin into self.configuration

        note: if not overridden, simply loads contents 
          of config.json["<configkey>"]
        """
 
    def applicable_configuration(self, conv_id):
        """
        used by broadcast-repeat handlers

        [MANDATORY] on an internal message event with conv_id
          that needs to be relayed, return:

            { "trigger": conv_id,
              "config.json": <external relay configuration dict> }

        where:

            <external relay configuration dict> = {
                "<self.configkey>": [
                    <external chat id 1>, # single chat is usually enough
                    <external chat id 2>, ... ],
                ...any additional config parameters... }
        
        this function basically determines:
        * whether an internal message event should be relayed
        * where to relay the message externally
        * how to relay the message externally (via additional config parameters)
 
        called before self._send_to_external_chat(config, event)
        """

    def _send_to_external_chat(self, config, event):
        """
        part of external message sender

        [MANDATORY] sends message to external chat

        by this point, self.applicable_configuration would have
          filtered only internal events that require relay 
        """

        conv_id = config["trigger"]
          # source hangouts conversation id

        external_ids = config["config.json"][self.configkey]
          # external chat(s) to relay to

        user = event.passthru["original_request"]["user"]
          # original hangups user or representative string

        message = event.passthru["original_request"]["message"]
          # original message content

        """
        additional platform-specific code to actually
          send message to third-party chat
        """
          
chatbridge = BridgeInstance(hangupsbot, "<key name in config.json>")

<external message handler> receives a message, should call:

    yield from chatbridge._send_to_internal_chat(
        <target hangouts conv_id>,

        # raw message - no special formatting
        original_message,

        # external event context dictionary
        #  provides extra context for message formatting
        {  
            "config": config, # any special processing parameters
            "source_user": "<external_user_name>"
            "source_uid": "<external_user_id>"
            "source_title": "<external chat title>"
        },

        # [OPTIONAL] image id acquired from 
        #   successful image upload via image plugin
        image_id = None )
```

### Advanced Implementation

#### profile linking and command-bridging

Some plugin developers may want to implement hangouts profile linking, which effectively links a hangouts user with an external account on a different chat platform. Third-party chat users with linked accounts can run bot commands with the same user privileges as their linked hangouts account across the relay.

```python
def map_external_uid_with_hangups_user(self, source_uid, external_context):
    """
    given an external UID (source_uid) for a third-party chat
      user, link it with a valid hangups user

    * the plugin must implement profile-syncing or identity-linking
    * activates command-bridging, be aware of security issues if the bot
      starts executing commands as an administrative-level hangups user
    
    external_context contains the external event context
      dictionary via self._send_to_internal_chat

    function should return:
    * False, if no valid hangups user could be linked
    * <hangups User>, if valid link found
    """ 
```

#### handling image uploads and sharing

Links to images that have been uploaded in a hangouts may be available during the broadcast portion of the message relay, even when the actual `image_id` is available, there isn't a clear API to retrieve its public link. To resolve this issue, you can register an asynchronous task that waits for the `image_id` to resolve to its public link in hangouts, and then post the image (or process it further) when it occurs.

Note: This additional code should be part of your bridge instance:

```python
def _send_deferred_media(self, media_link, extra_param_1, extra_param_2, ... ):
    """
    media_link will contain the public hangouts URL of the uploaded image file

    this function should contain additional platform-specific code to actually
      send images to third-party chat
    """

def _send_to_external_chat(self, config, event):

    """rest of your code"""

    loop = asyncio.get_event_loop()
    task = loop.create_task(
        self.bot._handlers.image_uri_from(
            image_id,
            self._send_deferred_media,
            extra_param_1, extra_param_2, ... ))

    """rest of your code"""
```

## Additional Technical References

Please refer to the source code for chatbridge-aware plugins such as **`slackrtm`**, **`telesync`** and **`syncrooms`**
