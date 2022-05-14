How to set up the bot:

## Discord Developer App

(If you've set up a bot for Discord before, there's nothing new here. You can skip this section).

### Discord Intro
 
You’ll want to read up on their documentation first: https://discord.com/developers/docs/intro

It requires a Discord account to use, and after that is fairly easy to set up!

Once you’re in the developers dashboard (discord.com/developers/applications), you’ll be met with the Applications view (duh).

## New Discord Application

Click “New Application” in the upper right, next to your profile picture.

You will be met with a modal asking for an application name. This can be whatever you would like. It's easiest to name your application the same as your bot.

In the panel on the left, select “Bot,” then "Yes, do it" when prompted.

Under “Authorization Flow, select / deselect the following:

- Public Bot = off
- Requires OAuth2 Code Grant = off
- Presence Intent = off
- Server Members Intent = on
- Message Content Intent = on

Make sure you save your changes! The prompt is quite annoying to deal with…

Do not select any Bot Permissions. We don’t need any of those initially, since it’s easier to manage permissions per server than just immediate “always have ‘em” permissions.

### Bot Token and Secret

Next, click “Reset Token.”

Copy the provided token and save it somewhere temporarily. Don’t leave it lying around out in the open, but you’ll need this soon. You only get one chance to copy it, requiring a reset if you lose it (which is okay).

Next, click “OAuth2” and view the “General” tab.

Click “Reset Secret” and copy the provided secret just like you did the token.

### Invite the Bot to a Server

Next, click “URL Generator” under “General.”

For this, we’ll provide the general “bot” scope.

Don’t add any permissions, and copy the generated URL at the bottom.

Paste that URL in a new tab or browser window and select the server you’d like the bot to be in. You must have "Server Management" permissions (or Admin) in the Discord server to add your bot.

### Running the Bot

To actually run the bot, create an SSH connection (or use an existing connection) to your server.

Navigate to the folder ServerWatchcat content is installed (ex: `~/watchcat_beta_1.0.0`).

(hint: command = `cd ~/watchcat_beta_1.0.0`)

Next, navigate into the bot directory: `cd bot`

Create a new folder (if it doesn’t exist already) named “config”  —  `mkdir config`

Then create a new file named `config.json` in this folder — `nano config/config.json`

Copy the following and paste it to your terminal. If you’re using Windows Terminal, simply right-click in the terminal window to paste.

```json
{
    "settings": {
        "commands": {
            "prefix": "~"
        },
        "dev": {
            "enabled": false
        },
        "logging": {
            "enabled": false,
            "channels": []
        }
    },
    "auth": {
        "token": "<BOT TOKEN>",
        "secret": "<BOT SECRET>"
    }
}
```

Under auth.token, put your saved token. Do likewise with your secret.

Press `ctrl + x` to save changes, `y` to agree to the file name, then `enter` to exit.
(`ctrl + x` → `y` → `enter`)

Restart the bot — sudo systemctl restart watchcatbot

#### Bot Tweaks

You should be good to go! If you want to change the prefix for your commands, simply change the ~ to any character (or multiple characters).

HOWEVER

If it’s a special character in RegExp, you have to include an escape character. For example, $ is special, so I would use “//$” as my prefix.

You can find a list of special characters here:

- . (period)
- \+
- \*
- ?
- ^
- $
- Parentheses
- Square brackets
- Curly brackets
- | (pipe)
- \ (escape char)

This isn’t a comprehensive list, so if you’re interested in more info... you can Google it: JavaScript RegExp.

If you REALLY wanted to, you could set a prefix like “\\d{2}” which requires two numbers as a prefix. Any numbers… but it has to be 2.

Don’t know why you would… but you can.

## Modify the Bot

For more information, or if you want to modify the bot to include more commands and features, check out the NPM package I wrote to create bots: 

- https://github.com/ChrisOfNormandy/npm-mariwoah-bot
- https://www.npmjs.com/package/@chrisofnormandy/mariwoah-bot

... and an example bot here: https://github.com/ChrisOfNormandy/mariwoah-bot