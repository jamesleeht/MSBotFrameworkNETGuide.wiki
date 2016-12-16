## Natural Language
Bots often do not just take binary inputs. Users rarely type in the exact way you want them to, which often makes direct string comparison difficult. The solution is to use Natural Language Processing, otherwise known as NLP.

There are many NLP platforms available, but the one that has already been integrated and baked into the Bot Framework is [LUIS.AI](https://luis.ai) from Microsoft. Essentially, LUIS is a platform-as-a-service (PaaS) that allows you to make simple REST calls to understand natural language. At a low level, it is a bunch of AI algorithms and machine learning.

LUIS is simple to use and train. You can learn how to train LUIS using this official [site](https://www.luis.ai/Help).

### Intents and Entities
LUIS allows us to detect what the user wants based on the sentence they send, which is often known as an "intent". Sometimes we want to parse the actionable information within the sentence, which is often known as "entities". We can then execute logic or send back messages depending on the intent and entities in the sentence.

For example, let's say a user says "What's the weather in `Paris` on `Thursday`?". Using LUIS, we can tell that the intent is to "GetWeather" while the entities are location ("Paris") and date ("Thursday"). This allows the program to know that the user wants to find the weather at the location and date specified, before calling a REST API to retrieve the weather.

## LuisDialog
Normally, calling NLPs is through a REST API. That means you would need to write code to make requests and handle responses, as well as the serialization and deserialization of JSON. The benefit of using LUIS is that this has already been done for you and abstracted into a `LuisDialog`.

This pre-built dialog implements the same interface,  `IDialog`, as other custom dialogs you would make and hence can work as a building block for conversation just like any other dialog.

To make your own `LuisDialog`, you can simply extend the `LuisDialog` class.

Let's look at an example of a `LuisDialog`.
```cs
[LuisModel("Enter LUIS ID here", "Enter LUIS key here")]
[Serializable]
public class MainLuisDialog : LuisDialog<Object>
{
	[LuisIntent("")]
	public async Task None(IDialogContext context, LuisResult result)
	{
		await context.PostAsync("I can't understand your message at the moment, sorry!");
		context.Wait(MessageReceived);
	}

	[LuisIntent("Greeting")]
	public async Task Greeting(IDialogContext context, LuisResult result)
	{
		//Make message activity to send back
		var msg = context.MakeMessage();

		//Add image
		msg.Attachments = new List<Attachment>()
		{
			new Attachment()
			{
				ContentUrl = "http://jamesleeht.com/botsmiley.jpg",
				ContentType = "image/jpg",
				Name = "botsmiley.jpg"
			}
		};

		//Send message
		await context.PostAsync(msg);
		await context.PostAsync("Hi! I'm Weather Bot. I can tell you the weather.");

		context.Wait(MessageReceived);
	}

	[LuisIntent("GetWeather")]
	public async Task GetWeather(IDialogContext context, LuisResult result)
	{
		//Find location entity
		EntityRecommendation locationEntity;
		bool locationEntityFound = result.TryFindEntity("location", out locationEntity);

		//Validate
		if (!locationEntityFound)
		{
			await context.PostAsync("No location found.");
		}
		else
		{
			await context.PostAsync($"Getting the weather in {locationEntity.Entity}.");

			//Call weather API to get the weather
			WeatherResult result = await WeatherApi.GetWeatherAsync(locationEntity.Entity);

			//Send weather
			await context.PostAsync($"Condition: {result.Condition} Temperature: {result.Temperature}");
		}

		context.Wait(MessageReceived);
	}
}
```

This dialog has a `LuisModel` attribute which allows you to enter your LUIS ID and subscription key.
```cs
[LuisModel("Enter LUIS ID here", "Enter LUIS key here")]
```

We then define a few `LuisIntent` with methods assigned to each intent. The first one is the default intent that gets triggered when no other intents can be detected.
```cs
[LuisIntent("")]
public async Task None(IDialogContext context, LuisResult result)
{
	await context.PostAsync("Sorry, I can't understand what you're saying");
	context.Wait(MessageReceived);
}
```

The second part is a simple method which triggers on a "Greeting" intent. We can also add an image to the message and send it.
```cs
[LuisIntent("Greeting")]
public async Task Greeting(IDialogContext context, LuisResult result)
{
	//Make message activity to send back
	var msg = context.MakeMessage();

	//Add image
	msg.Attachments = new List<Attachment>()
	{
		new Attachment()
		{
			ContentUrl = "http://jamesleeht.com/botsmiley.jpg",
			ContentType = "image/jpg",
			Name = "botsmiley.jpg"
		}
	};

	//Send message
	await context.PostAsync(msg);
	await context.PostAsync("Hi! I'm Weather Bot. I can tell you the weather.");

	context.Wait(MessageReceived);
}
```

The third part is a method which triggers on a "GetWeather" intent. In this method, I show how you can extract the entities from the message. After getting the location entity, we can then retrieve the weather from an API and give it back to the user.
```cs
[LuisIntent("GetWeather")]
public async Task GetWeather(IDialogContext context, LuisResult result)
{
	//Find location entity
	EntityRecommendation locationEntity;
	bool locationEntityFound = result.TryFindEntity("location", out locationEntity);

	//Validate
	if (!locationEntityFound)
	{
		await context.PostAsync("No location found.");
	}
	else
	{
		await context.PostAsync($"Getting the weather in {locationEntity.Entity}.");

		//Call weather API to get the weather
		WeatherResult result = await WeatherApi.GetWeatherAsync(locationEntity.Entity);

		//Send weather
		await context.PostAsync($"Condition: {result.Condition} Temperature: {result.Temperature}");
	}

	context.Wait(MessageReceived);
}
```


## Minimizing calls
Most NLPs cost money to call past the free tier. As a result, sometimes you might not want to send every single message to LUIS. We can use regex to detect common sentences like greetings (E.g. "hello", "hi") instead of sending all of it to LUIS and incur calls on the API.

