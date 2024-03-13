## Creating a Discord Bot and Retrieving its Token
Creating a Discord bot can be a lengthy process, please click [here](https://daily-dev-tips.com/posts/creating-a-discord-slash-command-bot/#register-the-discord-bot) to learn how to make the bot and retrieve its token.
Follow up the tutorial until the "Adding the bot to your server" header, as the invite URL is slightly different for this application.  

To invite a bot to your server, simply visit the following URL: `https://discord.com/oauth2/authorize?client_id={APPLICATION_ID}&permissions=9882384591936&scope=bot+applications.commands` where `APPLICATION_ID` is the ID of your application. You should be able to retrieve it from the same dashboard in which you made your bot. Note that you will need to provide the bot with a role to see every channel you wish to enable it in. 

Should you wish to enable the bot in all channels and give it all possible permissions, instead visit the following URL: `https://discord.com/oauth2/authorize?client_id={APPLICATION_ID}&permissions=8&scope=bot+applications.commands`. **It is highly recommended you set the setting `conditional_response` to True if you do this, as otherwise the bot will reply to every single message in your server.**

## Retrieving Main Guild ID
To gather your (server) guild ID, you will need to first enable Discord Developer Mode (In Discord Settings, that is Settings -> App Settings -> Advanced -> Developer Mode). 
Then, you will need to right-click on the server to which you wish to invite your bot and click 'Copy Server ID' like such: 

![Placeholder](https://github.com/Project-Netherworld/.github/blob/main/images/image25.png?raw=true) 