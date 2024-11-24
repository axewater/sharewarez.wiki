# Discord Notifications

As an administrator you may setup SharewareZ to post announcements to a Discord channel. This can be configured via config.py, Docker environmental variables, or in the Admin Dashboard. You can enable Discord notifications for:

* New Game Added
* New Update File
* New Extras File

## Requirements

You must setup a webhook URL through Discord. For instructions on how to setup webhooks please read Discord's [documentation](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).

## Configuration Settings

| Environmental Variable    | Details| Default|
| :-------- | :------- | :----: |
| DISCORD_WEBHOOK_URL  | Channel URL to post notifications to.| None |
| DISCORD_BOT_NAME| Name for Discord bot posting notifications.     | SharewareZ |
| DISCORD_BOT_AVATAR_URL| URL for image to use as bot's avatar (optional).    | None |
| SITE_URL| Base URL for links in notification. Set external URL here if applicable.    | `http://127.0.0.1` |

