## Building conversation
Dialogs in the .NET SDK act like building blocks for your conversation. They allow you to abstract your code and model your conversations. You can route into these dialogs directly from the `MessagesController`. There are pre-built dialogs like the `LuisDialog` which allow you to understand natural language, but you can also build your own custom dialogs by simply implementing the interface.

## EchoDialog
To understand dialogs, let's look at a simple dialog example named `EchoDialog`. This dialog simply takes the user's message and sends it back to them. 

Make a EchoDialog.cs file in your bot project and paste this class in:

```cs
[Serializable]
public class EchoDialog : IDialog<object>
{
    public async Task StartAsync(IDialogContext context)
    {
        context.Wait(MessageReceivedAsync);
    }
    public async Task MessageReceivedAsync(IDialogContext context, IAwaitable<IMessageActivity> argument)
    {
        var message = await argument;
        await context.PostAsync("EchoDialog returns: " + message.Text);
        context.Wait(MessageReceivedAsync);
    }
}
```

Let's break this EchoDialog down.

You can see that this `EchoDialog` class implements the `IDialog` interface.

```cs
public class EchoDialog : IDialog<object>
```

This interface only defines one method which has to be implemented - `StartAsync()`. This is the first method that will be called whenever a dialog is used.

In the implementation of `StartAsync()` for this `EchoDialog`, it then simply calls `context.Wait(MessageReceivedAsync)` which tells the dialog to go to the `MessageReceivedAsync()` method that we defined.

```cs
public async Task StartAsync(IDialogContext context)
{
	context.Wait(MessageReceivedAsync);
}
```

In `MessageReceivedAsync()`, we receive 2 parameters - the dialog context and the user's message as an awaitable. The context object allows us to call methods and access certain variables related to the dialog stack. 

After sending the user's message back, we then call `context.Wait()` again to get the dialog to wait for another message.

```cs
public async Task MessageReceivedAsync(IDialogContext context, IAwaitable<IMessageActivity> argument)
{
	var message = await argument; //Get the user's message
	await context.PostAsync("EchoDialog returns: " + message.Text); //Concatenate and send the user's message back
	context.Wait(MessageReceivedAsync); //Tell the dialog to use this method again
}
```

## Handing off conversation to a dialog
After creating our `EchoDialog`, we can hand off the conversation to it from the `MessagesController`.

Remember that code back in the `MessagesController` that echoed back the message? We can clean that up and just hand off this logic to the `EchoDialog`.

From this code block:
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

We can then replace the code with this:
```cs
if (activity.Type == ActivityTypes.Message)
{
	await Conversation.SendAsync(activity, () => new EchoDialog());
}
```

This code will send the activity over to the dialog.

You might see some red lines under `Conversation` and `EchoDialog`. Don't panic! You just need to use the namespaces, which Visual Studio should suggest on hover.

```cs
using Microsoft.Bot.Builder.Dialogs; //For the Conversation class
using MyBot.CustomDialogs; //For the EchoDialog (Your EchoDialog's namespace could be different)
```

Now you can try launching the project and testing it on the emulator and it should display "EchoDialog returns: my message". 