## Template
The Bot Framework Template is a customized .NET Web API template which is designed for building web services. At it's core, it is a web service with routing which utilizes the Bot Framework SDKs.

## MessagesController
The MessagesController class (``MessagesController.cs``) is the entry point for your bot which handles all the HTTP POST requests between the connector and your web service.

By default, the class is routed to /api/messages. Let's break the class down.

Firstly, the controller takes in the POST requests and casts them into an Activity class.
```cs
public async Task<HttpResponseMessage> Post([FromBody]Activity activity)
```
Then we check the type of the activity to decide what to do.
```cs
if (activity.Type == ActivityTypes.Message)
{

}
else
{
    HandleSystemMessage(activity);
}
```

```cs
private Activity HandleSystemMessage(Activity message)
{
	if (message.Type == ActivityTypes.DeleteUserData)
	{
		// Implement user deletion here
		// If we handle user deletion, return a real message
	}
	else if (message.Type == ActivityTypes.ConversationUpdate)
	{
		// Handle conversation state changes, like members being added and removed
		// Use Activity.MembersAdded and Activity.MembersRemoved and Activity.Action for info
		// Not available in all channels
	}
	else if (message.Type == ActivityTypes.ContactRelationUpdate)
	{
		// Handle add/remove from contact lists
		// Activity.From + Activity.Action represent what happened
	}
	else if (message.Type == ActivityTypes.Typing)
	{
		// Handle knowing that the user is typing
	}
	else if (message.Type == ActivityTypes.Ping)
	{
	}

	return null;
}
```
The most important type of activity is the Message type, as it will be the type used whenever a user sends a message to the bot. In the template, there is some code that echoes back what the user says along with the length of the message.
```cs
if (activity.Type == ActivityTypes.Message)
{
	ConnectorClient connector = new ConnectorClient(new Uri(activity.ServiceUrl));
	// calculate something for us to return
	int length = (activity.Text ?? string.Empty).Length;

	// return our reply to the user
	Activity reply = activity.CreateReply($"You sent {activity.Text} which was {length} characters");
	await connector.Conversations.ReplyToActivityAsync(reply);
}
```
Note that this code is mostly for example purposes, typically the code for conversation will be abstracted into Dialogs rather than placed directly inside the MessagesController, which will be explained at a later part of this guide.

Next, we will go into understanding what Activities are.