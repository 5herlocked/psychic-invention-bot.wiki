# Creating the Correct Config File

I've included the template for the XML Tree used to configure the bot.

You will need the following things to complete the Config file:
* API Token
* Server IDs
* Message IDs to watch
* Channel IDs
* Emote IDs to watch
* Role IDs to manage
***

## Getting the requirements

To get any of the IDs you will need the Discord Developer Mode enabled.

You can do this by,
navigating to `User Settings > Appearance > Advance > Developer Mode` and enabling **Developer Mode**.

### API Token
To get the API Token for your bot, you will have to go to the [Discord Dev Portal](https://discordapp.com/developers/applications/) and go to the bot you created in [Setting Up](Setting-Up) then press the copy button under the **Token**.

### Server ID
Right click on any server to see the `Copy ID` option at the bottom of the right-click menu.

### Message ID
Right click on the message you want to watch and click on Copy ID.

### Channel ID
In Discord Chat, type in `\#<channel_name>` to get the Channel ID. This will be similar to `<#some_18_digit_number>` you only need the number nothing else.

### Emote ID
In Discord Chat, type in `\:<emote_name>:` to get the emote ID. This will be similar to `<:emote_name:some_18_digit_number>` you only need the number.

### Role ID
On the server, make sure that the role you want to watch is mentionable by **anyone** and then type into Chat, `\@<Role_Name>`. This will retrun something similar to `<@&some_18_digit_number>` you only need the number.

***

## Filling in the Config File
The included template will allow the bot to work on multiple servers while observing one message per server. The roles that can be managed per server is not limited.

The Config needs to be filled out in the following manner:
```
<?xml version="1.0" encoding="utf-8"?>
<Config>
    <!-- Discord API Token -->
    <Token> API Token </Token>
    <!-- Guilds to Watch -->
    <Guilds> Server IDs separated by commas </Guilds>
    <!-- Channel to Watch -->
    <Channels> Channel IDs separated by commas </Channels>
    <!-- Message to Watch -->
    <Messages> Message IDs separated by commas </Messages>
    <!-- Roles to manage put roles for different guilds in different sub-channels -->
    <!-- Roles -->
    <Roles>
        <Channel> Role IDs separated by commas </Channel>
    </Roles>
    <!-- Emotes to watch put emotes for different guilds in different sub-channels -->
    <!-- emotes -->
    <Emotes>
        <Channel> Emote IDs separated by commas </Channel>
    </Emotes>
    <!-- Roles and emotes need to be at the same index position -->
</Config>
```
When filling in the config file, you need to make sure that the Roles and their corresponding emotes are the the same position with reference to each other.

For example, 
if you want Role A to be managed by Emote Z, Role B by Emote Y and Role C by Emote X, the Config file will be like so:
```
<Roles>
    <Channels>A,B,C</Channels>
</Roles>
<Emotes>
    <Channels>Z,Y,X</Channels>
</Emotes>
```
For Multiple Servers,
On Server 1 Watching Message 123 in Channel 456:

Role A -> Emote X, Role B -> Emote Y, Role C -> Emote Z

On Server 2 Watching Message 741 in Channel 852:

Role D -> Emote W, Role E -> Emote V, Role F -> Emote U

The Config will look like so:
```
<Guilds>1,2</Guilds>
<Channels>456,852</Channels>
<Messages>123,741</Messages>
<Roles>
    <Channels>A,B,C</Channels>
    <Channels>D,E,F</Channels>
</Roles>
<Emotes>
    <Channels>X,Y,Z</Channels>
    <Channels>W,V,U</Channels>
</Emotes>
```
Upon correct configuration, the bot will work as expected on any platform that supports the `.NET Core`.