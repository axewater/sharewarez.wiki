# Library Management

## Libraries

## Scan Manager

# Server Management

## Settings

### Interface

#### Show System Logo

Toggles the display of the SharewareZ logo.

#### Show Help Button

Toggles the display of the Help link on the sidebar.

#### Show Weblinks on Details Page

Shows external weblinks (ex: official site, community forums) on the game details page as an icon.

#### Show Version

Shows the current version of SharewareZ on the sidebar.

### Discord Notifications

#### New Games

Sends Discord notifications when a new game is added.

#### Game Updates

Sends a Discord notification when a main game file(s) is updated (if Enable Main Game File Dynamic Scanning is also enabled). The main game update notifications work for a game added as a folder and a game added as a file. If the game is added as a folder and contains multiple files (it is uncompressed), the notification will be sent only once even if multiple files are updated. It will not send another notification for 60 minutes if those files are edited again (timer reset with application restart). Sends a Discord notification when new update files are added (If Enable Game Updates Dynamic Scanning is enabled).

#### Game Extras

Sends a Discord notification when a new extra file is added for a game (if Enable Extra Files Dynamic Scanning is enabled).

### Features

#### Enable User Invite System

Allow users to invite other users. Admin must provide them with invites first. They have a finite amount of invites as defined by the admin.

#### Enable Server Info Feature

Shows a page under the admin panel that details the server information.

#### Enable Newsletter Feature

Allows admin to send a newsletter.

#### Enable Delete Game on Disk

Allows admin to delete a game from the hard drive. This **DOES NOT** delete only from the database. It actually deletes the game. Use at your **OWN RISK**!

#### Enable Main Game File Dynamic Scanning

Allows SharewareZ to scan the the main game file(s) for updates. It uses Watchdog to monitor the OS logs to see when the main game file(s) have been changed. This setting is required for notifications of main game updates. This will work for games added as a folder and games added as a file. If a game is added as a folder.

This will monitor for file types defined in the config.py (ALLOWED_FILE_TYPES) and ignore file types defined in the config.py (MONITOR_IGNORE_EXT).

SharewareZ will only monitor paths defined in the config.py (MONITOR_PATHS). Separate paths with a comma.  (ex: ```['D:\\Test Games\\PC', 'D:\\Test Games\\NES']``` for Windows or ```['/storage']```). Do not set to the root of a drive. Only target game folders or it will monitor system files and throw errors. Non-existant paths will throw an error. Currently SharewareZ must be restarted to reflect changes made to this setting.

#### Enable Game Updates Dynamic Scanning

Allows SharewareZ to scan the defined subdirectory of your games for any update files. This will scan the folder only when the game's page is opened by a user. It is dynamic and will load whatever is in that folder at the time.

This will monitor for file types defined in the config.py (ALLOWED_FILE_TYPES) and ignore file types defined in the config.py (MONITOR_IGNORE_EXT).

SharewareZ will only monitor paths defined in the config.py (MONITOR_PATHS). Separate paths with a comma.  (ex: ```['D:\\Test Games\\PC', 'D:\\Test Games\\NES']``` for Windows or ```['/storage']```). Do not set to the root of a drive. Only target game folders or it will monitor system files and throw errors. Non-existant paths will throw an error.

##### Game Updates Folder Name

The name of the folder that you use to put update files for games. This is case sensitive on Linux and Docker based environments. This applies to all games that are added as a folder. This will not apply to games added as a file.

#### Enable Extra Files Dynamic Scanning

Allows SharewareZ to scan the defined subdirectory of your games for any extra files. This will scan the folder only when the game's page is opened by a user. It is dynamic and will load whatever is in that folder at the time.

This will monitor for file types defined in the config.py (ALLOWED_FILE_TYPES) and ignore file types defined in the config.py (MONITOR_IGNORE_EXT).

SharewareZ will only monitor paths defined in the config.py (MONITOR_PATHS). Separate paths with a comma.  (ex: ```['D:\\Test Games\\PC', 'D:\\Test Games\\NES']``` for Windows or ```['/storage']```). Do not set to the root of a drive. Only target game folders or it will monitor system files and throw errors. Non-existant paths will throw an error. Currently SharewareZ must be restarted to reflect changes made to this setting.

##### Extras Folder Name

The name of the folder that you use to put any extra files for games. This is case sensitive on Linux and Docker based environments. This applies to all games that are added as a folder. This will not apply to games added as a file.

## Server Info

# User Management

## Users

## Whitelist

## Invites

# Other Tools

## Downloads

## Discord

As an administrator you may setup SharewareZ to post announcements to a Discord channel. This can be configured via config.py, Docker environmental variables, or in the Admin Dashboard. You can enable Discord notifications for:

* New Game Added
* Main Game File(s) Updated
* New Update File
* New Extras File

### Requirements

You must setup a webhook URL through Discord. For instructions on how to setup webhooks please read Discord's [documentation](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks).

### Configuration Settings

| Environmental Variable    | Details| Default|
| :-------- | :------- | :----: |
| DISCORD_WEBHOOK_URL  | Channel URL to post notifications to.| None |
| DISCORD_BOT_NAME| Name for Discord bot posting notifications.     | SharewareZ |
| DISCORD_BOT_AVATAR_URL| URL for image to use as bot's avatar (optional).    | None |
| SITE_URL| Base URL for links in notification. Set external URL here if applicable.    | `http://127.0.0.1` |

## Themes

### Usage

SharewareZ ships with some available themes. Administrators can upload additional custom community themes (zip files) on the Admin Dashboard. Users can set their preferred theme under User Preferences.

### Creating Custom Themes

Community members are free to create and share custom themes. Themes can be created using CSS, JavaScript, and image customization. Each page has an assigned CSS file. The base.css file can also be used for global application. If a file is not available, the page will be loaded with the resource from the default theme.

#### Theme Structure

A theme consists of the following components:

- A ZIP file containing all theme files
- A ```theme.json``` file with theme metadata
- CSS files in a ```css`` folder
- Optional image files in an ```images``` folder


Theme files are zipped using the following structure:

```bash
├── css
│   ├── admin
│   │   ├── admin_dashboard.css
│   │   ├── admin_debug_api.css
│   │   ├── admin_discord_settings.css
│   │   ├── admin_game_identify.css
│   │   ├── admin_manage_downloads.css
│   │   ├── admin_manage_filters.css
│   │   ├── admin_manage_invites.css
│   │   ├── admin_manage_libraries.css
│   │   ├── admin_manage_library_create.css
│   │   ├── admin_manage_scanjobs.css
│   │   ├── admin_manage_themes.css
│   │   ├── admin_manage_users.css
│   │   ├── admin_manage_whitelist.css
│   │   ├── admin_newsletter.css
│   │   ├── admin_server_info.css
│   │   ├── admin_server_settings.css
│   │   ├── admin_user_create.css
│   │   ├── admin_user_create_completed.css
│   │   ├── readme_theme.css
│   ├── games
│   │   ├── discover.css
│   │   ├── game_details.css
│   │   ├── game_edit_images.css
│   │   ├── library_browser.css
│   │   ├── library_filters.css
│   │   ├── manage_downloads.css
│   │   ├── popup_menu.css
│   ├── login
│   │   ├── confirmation_expired.css
│   │   ├── confirmation_invalid.css
│   │   ├── confirmation_success.css
│   │   ├── login.css
│   │   ├── registration.css
│   │   ├── registration_already_confirmed.css
│   ├── settings
│   │   ├── settings_panel.css
│   │   ├── settings_password.css
│   │   ├── settings_profile_edit.css
│   │   ├── settings_profile_view.css
│   ├── site
│   │   ├── restricted_area.css
│   │   ├── sidebar.css
│   │   ├── site_help.css
│   ├── base.css
├── images
├── js
└── theme.json
```

The theme.json file contains the theme metadata. It should be formatted as such:

```
{
    "name": "Your Theme Name",
    "author": "Your Name",
    "description": "A brief description of your theme",
    "version": "1.0.0",
    "compatibility": "1.4.9.4",
    "release_date": "YYYY-MM-DD"
}
```

## Newsletter

