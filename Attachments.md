![Skype Attachments](https://raw.githubusercontent.com/jamesleeht/MSBotFrameworkNETGuide/master/Images/Activities/Attachments/SkypeAttachments.jpg)
## Rich Content
In conversations with users, conversation does not need to be limited to text. Bots are able to send and receive attachments, including images and multiple types of cards.

Attachments are not sent and received as a special objects. Instead, they are an enumerable ``List<Attachment>`` of ``Attachment`` objects accessible by the ``Attachments`` property of the ``Activity`` object. This means that the same ``Activity`` class we talked about previously can be used the same way, the only difference being that the ``Attachments`` property gets initialized. We can see an example of this later.

Note that not every type of attachment is supported on every channel (the common culprit being cards), so it is recommended to check channel compatibility and implement fallbacks.

## Attachment Class
``Attachment`` is a simple class that contains 3 properties:

Property | Description | Example
--- | --- | ---
ContentType | mimetype/contenttype of the URL | image/jpg
ContentUrl | a link to the actual file | http://foo.com/97.jpg
Name | the name of the file | foo.jpg

The ``ContentUrl`` property can contain any direct link to an image hosted online. Typically, the images can be hosted on your own server or Azure Storage account, or taken from the web through APIs like Bing Image Search.

## Card Classes
Cards are special types of attachments which can contain text, images and buttons in a contained box (hence the name "cards").

There are 4 card classes - ``HeroCard``, ``ThumbnailCard``, ``ReceiptCard`` and ``SigninCard``.
The main common ones are the first two, with the latter two being for more niche purposes. For more deails on how to create ``ReceiptCard`` and ``SigninCard`` types, visit this [page](https://docs.botframework.com/en-us/csharp/builder/sdkreference/attachments.html#richcards).

These card objects all have a different set of properties, but most of them utilize 2 common classes for images and buttons: ``CardImage`` and ``CardAction``.

### Card Actions
Cards can contain buttons which execute certain logic. We can change what the button does on click by setting the `Type` property of the `CardAction` object.

Action Type | Description
--- | ---
openUrl | URL to be opened in the built-in browser.
imBack | Text of message which client will sent back to bot as ordinary chat message. All other participants will see that was posted to the bot and who posted this.
postBack | Text of message which client will post to bot. Client applications will not display this message.
call | Destination for a call in following format: "tel:123123123123"
playAudio | playback audio container referenced by URL
playVideo | playback video container referenced by URL
showImage | show image referenced by URL
downloadFile | download file referenced by URL
signin | OAuth flow URL

Two of the common ones are ``openUrl`` and ``postBack``.

``postBack`` is useful as it is the action type you should use when you want to execute logic or code based on what the user has clicked.

## Creating and sending attachments
Let's go through the process of creating, adding and sending attachments. The links used here are for example purposes, you will need a proper image link for it to show correctly.

For the sake of explanation, my code will be as verbose as possible, but I will show the shorthand code at the end.

Firstly, let's initialize an empty ``List`` of ``Attachment`` objects.
```cs
activity.Attachments = new List<Attachment>();
```

### For images
Let's create a simple image attachment.
```cs
var imageAttachment = new Attachment()
{
    ContentUrl = "http://jamesleeht.com/polarbear.jpg",
    ContentType = "image/jpg",
    Name = "polarbear.jpg"      
};
```

We can then add that attachment to the ``List``.
```cs
activity.Attachments.Add(imageAttachment);
```

In summary, our code will end up like this in shorthand:
```cs
activity.Attachments = new List<Attachment>()
{
    new Attachment()
    {
        ContentUrl = "http://jamesleeht.com/polarbear.jpg",
        ContentType = "image/jpg",
        Name = "polarbear.jpg"      
    }
}
```

### For cards
Let's create a simple ``HeroCard`` attachment.

First, let's create a ``CardImage`` and add it to a ``List``. 
```cs
var imageList = new List<CardImage>();
var cardImage = new CardImage(url: "http://jamesleeht.com/polarbear.jpg");
imageList.Add(cardImage);
```

Secondly, let's create two `CardAction` and add it to a `List`.
```cs
var actionList = new List<CardAction>();
var cardAction1 = new CardAction()
{
    Value = "https://polarbear.com",
    Type = "openUrl",
    Title = "I wanna be as cool as a polar bear"
}
var cardAction2 = new CardAction()
{
    Value = "https://notapolarbear.com",
    Type = "openUrl",
    Title = "I wanna be hot"
}
actionList.Add(cardAction1);
actionList.Add(cardAction2);
```

Next, we can initialize a HeroCard object using these lists.
```cs
HeroCard heroCard = new HeroCard()
{
	Title = "Polar Bear Science",
	Subtitle = "What's up polar bears",
	Images = imageList,
	Buttons = actionList
};
```

We can then convert the card to an attachment and add it to the attachments list.
```cs
activity.Attachments.Add(heroCard.ToAttachment());
```

In summary, our code will end up like this in shorthand:
```cs
activity.Attachments = new List<Attachment>()
{
	new HeroCard()
	{
		Title = "Polar Bear Science",
		Subtitle = "What's up polar bears",
		Images = new List<CardImage>() {new CardImage("https://jamesleeht.com/polarbear.jpg")},
		Buttons = new List<CardAction>()
		{
			new CardAction()
			{
				Value = "https://polarbear.com",
				Type = "openUrl",
				Title = "I wanna be as cool as a polar bear"
			},
			new CardAction()
			{
				Value = "https://notapolarbear.com",
				Type = "openUrl",
				Title = "I wanna be hot"
			}
		}
	}.ToAttachment()
};
```
