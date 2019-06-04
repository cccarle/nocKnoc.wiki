Börja med att skapa en ny app (https://api.slack.com/apps)

## Features som behöver aktiveras:
* Incoming webhooks
* Slash commands
* Interactive components
* Bots
* Permissions

## Slash-commands:
1. Skapa ny “/settings” (eller valfritt command)
* URL: [URL]/api/settings
* Description: “Administrera nocKnoc” (eller valfri beskrivning)

 2. Skapa ny “/fallback” (eller valfritt command)
* URL: [URL]/api/fallback
* Description: “Ange channel-id för fallback-kanal.” (eller valfri beskrivning)

## Bots:
Displayname: nocKnoc (valfritt namn) <br />
Default username: nocKnoc (valfritt namn)

## Interactive components:
request URL: [URL]/api/payload

## Permissions:
* Infoga User-token i .env som "User_OAuth_Access_Token"
* Infoga Bot-token i .env som "Bot_User_OAuth_Access_Token"

### Scopes:
**Conversations:** 
* Post to specific channels in Slack (incoming-webhook)


**Interactivity:**    
* Add a bot user with the username @nocKnoc (bot)
* Add slash-commands and add actions to messages (and view related content)(commands)


**Usergroups:** 
* Access basic information about the workspace’s User Groups (usergroups:read)

## Signing Secret: 
Infoga secret i .env som "slack_signing_secret"
