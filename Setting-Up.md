# Setting Up
This page will help you completely set up the bot from start to finish on any server that you are an admin of.

## Getting the Discord API Token
Before you can get the Bot running, you will need to get an API token from Discord to allow for Bot Authentication.
To get a Token, you will need to go to the [Discord Dev Portal](https://discordapp.com/developers/applications/) where you will need to login with your Discord Account.

After logging in, you will need to create a new `Discord Application`. Take note of the `Client ID` you will need it later in the process.

Go to the Bot Section and create a new Bot. 

Now, you have an API OAuth 2 Token. This will allow for a connection to the Discord API.

## Adding the Bot to your server
After you have the **Client ID** and the **API Token**, you are ready to add a bot to your server.

To add the bot to the server, you need to use this link:

`https://discordapp.com/api/oauth2/authorize?client_id=<Your Client ID>&scope=bot&permissions=268435456`

The permissions integer in this case allows the Bot to **Manage Roles**.
