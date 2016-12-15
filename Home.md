![Splash](https://raw.githubusercontent.com/jamesleeht/MSBotFrameworkNETGuide/master/Images/Home/mainsplash.png)

This Github wiki is a structured and easy to read guide for people wanting to build .NET bots using the [Microsoft Bot Framework](https://www.botframework.com/).

This guide assumes that you already know basic C# and .NET programming.

## What is Microsoft Bot Framework?
Microsoft Bot Framework allows you to code once in either ASP.NET or Node.js and have it work across multiple messaging channels. It also provides many convenient classes and methods that essentially abstract RESTful HTTP calls, making it easy to build a bot that works across everything. 

## What components are in the framework?
The main components are:

1. Bot Connector
  * Backend service that connects to the different REST APIs for all the messaging channels
  * Accessible/configurable through the [Bot Framework Portal](https://dev.botframework.com/bots) online
2. Bot SDK
  * SDK to help you build a web service that makes REST calls to and from the bot connector
  * Available in both .NET and NodeJS
  * Other languages supported via REST API

Most of the time, a Natural Language Processing (NLP) layer will also be introduced. Although you can plug in any NLP that you wish into the bot using REST calls, it is easy to use [LUIS.AI](https://luis.ai) as your NLP since it has already been abstracted and provided as a LuisDialog class in the SDK.

## How do I get started?
Head over to the "Navigation" sidebar and click setup, the reading order of the pages is numbered.