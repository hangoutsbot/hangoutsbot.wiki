it is hoped that any model would allow:
* chat bridge plugins do not have to be cognisant of each other to inter-operate
* "super-group" hangout won't be necessary e.g instead of [slack, telegram, ho2] <-> ho1, slack <-> ho1 <-> ho2 <-> telegram will work as well (abitrary chaining)
* bot commands - especially outputs - to traverse bridges
* a unified api that simplifies all future bridges

# broadcast-relay model

WIP: https://github.com/hangoutsbot/hangoutsbot/tree/framework/context

the model involves 3 patterns:
* sending handler, for general relay, mostly for non-plugin source messages
* messages handler , for general relay, mostly for user-raised messages
* external listener, for incoming messages

sections that require custom code are marked in ALL_CAPS or ### COMMENTED

**NOTE: THIS CODE IS OUTDATED, THE CONTROL CODE THAT FLAGS MESSAGES HAVE BEEN MOVED TO THE [WEBBRIDGE](https://github.com/hangoutsbot/hangoutsbot/blob/framework/context/hangupsbot/webbridge/__init__.py)**

```
def _initialise(bot):
    plugins.register_handler(_broadcast, type="sending")
    plugins.register_handler(_repeat, type="allmessages")


"""intercepting messages from other plugin sources and relaying them"""

@asyncio.coroutine
def _broadcast(bot, broadcast_list, context):
    target_conv_id = broadcast_list[0][0]
    message = broadcast_list[0][1]
    image_id = broadcast_list[0][2]

    ### CONFIG CHECK WHETHER PLUGIN IS ENABLED
    ### POPULATE A PLATFORM-SPECIFIC LIST OF TEAMS/GROUPS/CHANNELS ETC
    ### EXTERNAL_CHATS = [] 

    passthru = context["passthru"]

    if "norelay" not in passthru:
        passthru["norelay"] = []
    if __name__ in passthru["norelay"]:
        # prevent message broadcast duplication
        logger.info("NORELAY:_broadcast {}".format(passthru["norelay"]))
        return
    else:
        # halt messaging handler from re-relaying
        passthru["norelay"].append(__name__)

    myself = bot.user_self()
    chat_id = myself['chat_id']
    fullname = myself['full_name']

    if "original_request" in passthru:
        message = passthru["original_request"]["message"]
        image_id = passthru["original_request"]["image_id"]
        segments = passthru["original_request"]["segments"]
        if "user" in passthru["original_request"]:
            if(isinstance(passthru["original_request"]["user"], str)):
                pass
            else:
                chat_id = passthru["original_request"]["user"].id_.chat_id

                ### MESSAGE LINE FORMATTING

    # for messages from other plugins, relay them
    for CHAT in EXTERNAL_CHATS:
        logger.info("BROADCASTING: {} - {}".format(message, passthru))

        ### SEND MESSAGE TO CHAT


"""generic repeater for intercepting user raised messages and repeating
them across the external chat"""

@asyncio.coroutine
def _repeat(bot, event, command):

    ### CONFIG CHECK WHETHER PLUGIN IS ENABLED
    ### POPULATE A PLATFORM-SPECIFIC LIST OF TEAMS/GROUPS/CHANNELS ETC
    ### EXTERNAL_CHATS = [] 

    passthru = event.passthru

    if "norelay" not in passthru:
        passthru["norelay"] = []
    if __name__ in passthru["norelay"]:
        # prevent message relay duplication
        logger.info("NORELAY:_repeat {}".format(passthru["norelay"]))
        return
    else:
        # halt sending handler from re-relaying
        passthru["norelay"].append(__name__)

    user = event.user
    message = event.text
    image_id = None

    if "original_request" in passthru:
        message = passthru["original_request"]["message"]
        image_id = passthru["original_request"]["image_id"]
        segments = passthru["original_request"]["segments"]
        # user is only assigned once, upon the initial event
        if "user" in passthru["original_request"]:
            user = passthru["original_request"]["user"]
        else:
            passthru["original_request"]["user"] = user
    else:
        # user raised an event
        passthru["original_request"] = { "message": event.text,
                                         "image_id": None, # XXX: should be attachments
                                         "segments": event.conv_event.segments,
                                         "user": event.user }

    for CHAT in EXTERNAL_CHATS:
        logger.info("REPEATING: {} - {}".format(message, passthru))
        ### SEND MESSAGE TO CHAT


"""receiving messages from external source

this code block has greatest variance and depends heavily on how the
listener is coded, current example based on slack legacy plugin"""

class GENERIC_ASYNC_LISTENER(AsyncRequestHandler):
    def process_request(self, path, query_string, content):

        ### GET STRING USER
        ### GET STRING MESSAGE

        message = "{}: {}".format(USER, MESSAGE)
        passthru = {
            "original_request": {
                "message": message,
                "image_id": None,
                "segments": None,
                "user": "example-bridge" }, ### CAN BE HANGUPS USER
            "norelay": [ __name__ ]}

        yield from self.send_data(
            conversation_id,
            message,
            context = { "passthru": passthru })
```