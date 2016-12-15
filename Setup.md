## Tools
Before starting to build a .NET bot, there are a few essential tools that you need.
These include but are not limited to:

Tool | Purpose | Download
--- | --- | ---
Visual Studio 2015 | IDE for development | https://www.visualstudio.com/
Bot Framework Template | .NET Project Template for VS | http://aka.ms/bf-bc-vstemplate
Bot Framework Emulator | Emulator to test the bot | https://emulator.botframework.com/

## Creating a new bot project
1. Download and install Visual Studio 2015
2. Download the Bot Framework VS Template
3. Save the ZIP file to your template directory which by default is:
   ```
   %USERPROFILE%\Documents\Visual Studio 2015\Templates\ProjectTemplates\Visual C#\
   ```
   
4. Create a new Visual Studio project using the newly installed template

![New Project](https://docs.botframework.com/en-us/images/connector/connector-getstarted-create-project.png)


## Testing the bot
Running the project in Visual Studio will open a localhost instance of the bot which you can communicate with using the emulator.

During the development of the bot, you can test and debug the bot using the Bot Channel emulator. By emptying the app ID and password at the top of the emulator and setting the right port, you can then send messages to the bot running on localhost.

### **Ensure that you can run the freshly made project as well as use the emulator before continuing with the guide.**

![Bot Emulator localhost setup](https://github.com/jamesleeht/MSBotFrameworkNETGuide/raw/master/Images/Setup/emulatorsetup.png)

