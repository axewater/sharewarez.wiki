# Branding

Work in progress. Not yet currently available.

# Localization

SharewareZ is available in English. Localization implementation is a work in progress. Some pages have been converted to localization. Files are located at `/modules/static/localization/en/`.

# Themes

## Usage

SharewareZ ships with some available themes. Administrators can upload additional custom community themes (zip files) on the Admin Dashboard. Users can set their preferred theme under User Preferences.

## Creating Custom Themes

Community members are free to create and share custom themes. Themes can be created using CSS, JavaScript, and image customization. Each page has an assigned CSS file. The base.css file can also be used for global application. If a file is not available, the page will be loaded with the resource from the default theme.

### Theme Structure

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
