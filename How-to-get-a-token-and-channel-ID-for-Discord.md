This short guide describes how to get a token and channel ID for Discord in a few steps.

## Create an application in Discord's system
Go to their [Developer site](https://discordapp.com/developers/applications/me) and create an application.  
If you aren't logged in, it will send you to the login page.  
Simply press on the "New Application" button.  
![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-1.png)

Give the application a name, this should be the name you want your bot on Discord to have.  
![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-2.png)

Create the actual Discord bot user by clicking on "Create a Bot User".  
![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-3.png)

You can now click on the link beside Token under Bot User to see your bot token.  
![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-4.png)

## Add your new Discord bot user to your Discord server/guild
On the application page, you can see a "Client/Application ID".  
Replace CLIENT_ID in the following URL and go to the page.  
`https://discordapp.com/oauth2/authorize?client_id=CLIENT_ID&scope=bot&permissions=3072`

![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-5.png)

## Get the channel ID of the Discord text channel
On Discord, open your User Settings -> Appearance -> Enable Developer Mode.  
![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-6.png)

Rightclick on the Discord text channel you want the bot to interact with and press "Copy ID".  
![Screenshot](https://chikachi.net/ChikachiDiscord/wiki/discord-token-7.png)

## Insert the token into the ChikachiDiscord config on the Minecraft server
If you don't have the config file, start the server with the mod installed, and it will generate a default config file.  
Insert the bot token and channel ID in to the config.

### Snippet example of config file
There are 3 areas that need editing

First off at the top is where you add your Bot Token (Line 2 if using Notepad++)
```json
    "token": "MTg0NTgwMDM3MTA4OTU3MTg0.CiWfDg.BjBlg3mIUb26HPkEu7aJG5uB6CY",
```
Then on the Channels section (this is the one on line 19 if using Notepad++) and looks like this around it
```json
          },
      "channels": {}
    }
```
the channel ID needs to be added as follows (This requires adding extra "{}" and a ":" to the file.
```json
 },
      "channels": {
	  "1233456789": {
	   }
	  }
```
Then finally down in the minecraft section there is also another line noted as discordChannel (Line 40 using Notepad++)
```json
        "discordChannel": [1233456789],
```