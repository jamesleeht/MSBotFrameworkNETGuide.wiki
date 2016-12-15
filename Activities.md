## Activity Class
Activities essentially represent the units of communication between the user and the bot. Every time a user sends a text message to your bot, that's an ``Activity`` object with the ``Type`` property set to "message".

Hence, understanding the properties of the ``Activity`` class will allow you to understand the type of information you can retrieve from conversations with users.

The ``Activity`` class has many properties, the most important ones being:

Property | Type | Description | Example
--- | --- | --- | ---
Type | string | Type of activity being sent | "message", "typing", etc.
ChannelId | string | Messaging channel being used | "skype", "facebook", etc.
From | ChannelAccount | Who sent the activity | "James", "2c1c7fa3"
Recipient | ChannelAccount | Who receives the activity | "Bot1", "56800324"
Text | string | Content of the text | "hi", "what's up", etc.
TextFormat | string | Format used to render text | "markdown", "plain", etc.
TimeStamp | DateTime? | Time that activity was sent | 12:30, 11 November 2011
Attachments | List\<Attachment> | List of attachments | Images, cards, etc.

## Type Property
There are a variety of activity types, with the most common one being the "message" type. The other types are more for system actions.

As seen in the previous part of this guide, the MessagesController checks for the Activity type before proceeding.

ActivityType | Interface | Description
--- | --- | ---
message | IMessageActivity | A simple communication between a user <-> bot
conversationUpdate | IConversationUpdateActivity | Your bot was added to a conversation or other conversation metadata changed
contactRelationUpdate | IContactRelationUpdateActivity | The bot was added to or removed from a user's contact list
typing | ITypingActivity | The user or bot on the other end of the conversation is typing
ping | n/a | An activity sent to test the security of a bot.
deleteUserData | n/a | A user has requested for the bot to delete any profile / user data

Note that each messaging channel might not use all the activity types apart from the "message" type, so it is important to do proper testing if you want to execute logic for certain activity types and implement the proper fallbacks.

## ChannelId Property
``ChannelId`` will tell you the channel that the bot and the user are conversing on (E.g. Skype, Facebook). This is useful as it will allow us to change certain logic and formatting depending on the channel. Every channel is different and every UI will display attachments, prompts, etc. in different ways. Hence, knowing what channel the user is on allows us to implement the proper fallbacks and handle UI changes.

## ChannelAccount Properties
``ChannelAccount`` is a simple class that contains 2 variables: Name and Id of the account.

Activities have two directions of communication which will affect the ``ChannelAccount`` typed properties:

1. When the user sends a message to the bot
  * ``From``: User
  * ``Recipient``: Bot

2. When the bot sends a message to the user
  * ``From``: Bot
  * ``Recipient``: User

In the case of when the user sends a message to the bot, the ``From`` property of the activity object will contain the unique ID and name of the user on that channel.

This information allows us to do several useful things:
* Persist conversation data and history for a specific user (aka. state) into a cache or database
* Send personalized messages using the user's name (E.g. "Hi Thomas")

## Text Properties
The ``Text`` and ``TextFormat`` properties will determine the text content of the message, as well as how it is displayed.

At this point of time, there are three ``TextFormat`` types:

TextFormat | Description | Notes
--- | --- | ---
plain | The text should be treated as raw text and no formatting applied at all	|
markdown | The text should be treated as markdown formatting and rendered on the channel as appropriate | Default
xml | The text is simple XML markup (subset of HTML) | Skype Only

For more about formatting the text in Markdown/XML, visit this [page](https://docs.botframework.com/en-us/csharp/builder/sdkreference/activities.html#textformat).

## Attachments
Of course, messages aren't only related to text (that would be boring). We can also send richer content like images and cards.

This page is getting a little long, so I'll separate this information onto the [next page](https://github.com/jamesleeht/MSBotFrameworkNETGuide/wiki/Attachments).