## Natural Language
Bots often do not just take binary inputs. Users rarely type in the exact way you want them to, which often makes direct string comparison difficult. The solution is to use Natural Language Processing, otherwise known as NLP.

There are many NLP platforms available, but the one that has already been integrated and baked into the Bot Framework is [LUIS.AI](https://luis.ai) from Microsoft. Essentially, LUIS is a platform-as-a-service (PaaS) that allows you to make simple REST calls to understand natural language. At a low level, it is a bunch of AI algorithms and machine learning.

### Intents and Entities
LUIS allows us to detect what the user wants based on the sentence they send, which is often known as an "intent". Sometimes we want to parse the actionable information within the sentence, which is often known as "entities". We can then execute logic or send back messages depending on the intent and entities in the sentence.

For example, let's say a user says "What's the weather in `Paris` on `Thursday`?". Using LUIS, we can tell that the intent is to "GetWeather" while the entities are location ["Paris"] and date ["Thursday"]. This allows the program to know that the user wants to find the weather at the location and date specified, before calling a REST API to retrieve the weather.

## LuisDialog
Normally, calling NLPs is through a REST API. That means you would need to write code to make requests and handle responses, as well as the serialization and deserialization of JSON. The benefit of using LUIS is that this has already been done for you and abstracted into a LuisDialog.

This pre-built dialog implements the same interface,  `IDialog`, as other custom dialogs you would make and hence can work as a building block for conversation just like any other dialog.

To make your own LuisDialog, you can simply extend the LuisDialog class.

## Minimizing calls
Most NLPs cost money to call past the free tier. As a result, sometimes you might not want to send every single message to LUIS. We can use regex to detect common sentences like greetings (E.g. "hello", "hi") instead of sending all of it to LUIS and incur calls on the API.

