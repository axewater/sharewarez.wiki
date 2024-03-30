# SHORT TERM

# File and Folder Handling Enhancements
* **DONE **- Adapt to Various File Types: Support for directories, single files (ISO, ZIP, RAR, EXE), and NFO files.
* **DONE **- Smart Scanning: Automatically categorize items in a scanned folder as single-file games if they are in the root or if a folder contains only one game-related file alongside an optional NFO file.
* **DONE **- NFO File Support: Ingest NFO files into the database for display on the website.
* Scanning Options
* **DONE **- Enable scanning for NFO files.
* Choose between using folder names or file names for lookup.
* Option to store images in a game's folder under 'swimages'.
* Toggle to overwrite existing images in 'swimages'.

# Database Model Expansions
* Fields for links to Steam page, purchase options, steam and other reviews.
* Associate scan jobs with usernames.
* User interaction features: voting (1-5 stars), reviews, invite system, theme preferences (including dark and light mode), game tags (played, owned, completed), game requests, top 3 favorite genres.
* Future links for games: cheats, walkthroughs, wikis.
* Signups for updates on games or reviews.
* Internal messaging system with admin toggles.
* Multiple libraries support for game categorization.
* App indexing for non-game software.
* Cleanup scanner to remove entries for deleted folders.

# User Interaction and Admin Features
* User voting and reviews.
* An invite system with admin-configurable invites.
* Custom themes with preference settings.
* Tagging games with specific statuses.
* A request interface for users to suggest games.
* Selection of favorite genres for personalized discovery.
* Notification subscriptions for updates.
* An internal messaging system for user and admin communication.
* Support for multiple libraries and categorization.

# System and Server Management
* A cleanup scanner for verifying the existence of game folders.
* A table for server admin settings to configure global options.

# MID TERM
Torrent server
serve downloads as torrents (optionally)

# LONG TERM (some through external plugin support)

* Achievements
* Run ROM files in browser
* Run DOSBOX games in browser
* App indexing for non-game software.
* Run Any game in browser (games in 'installed' state on the server)
* GOG integration
* Steam integration
* Discord bot
* Scene unpacker
* AI chatbot that knows the database and can answer questions and find games for you. What good app has no AI ?