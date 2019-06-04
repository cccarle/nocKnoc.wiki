
### Features som behöver aktiveras:



*   Incoming webhooks
*   Slash commands
*   Interactive components
*   Bots
*   Permissions


### Slash-commands:

Skapa ny “/settings”

URL: [ngrok]/api/settings

Desc: “Administrera nocKnoc”


### Bots:

Displayname: nocKnoc

Default username: nocKnoc


### Interactive components:

request URL: [ngrok]/api/payload


### Permissions:

Plocka bot och usertoken (.env)

<span style="text-decoration:underline;">Scopes</span>:

<span style="text-decoration:underline;">Conversations: </span>Post to specific channels in Slack (incoming-webhook)

<span style="text-decoration:underline;">Interactivity: </span>    Add a bot user with the username @nocKnoc (bot)

	 Add slash-commands and add actions to messages (and view related content)(commands)

<span style="text-decoration:underline;">Usergroups</span>: Acces basic information about the workspace’s User Groups (usergroups:read)


### Signing Secret:
Plocka och lägg i .env