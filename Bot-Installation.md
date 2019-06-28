## Setting Up
1. Install NodeJS and download this repository.
2. Create a `config.json` in the root directory containing:
    ```json
    {
        "bot_prefix": "?",
        "bot_token": "",
        "bot_adminRole": "Quizmaster",
        "google_token": ""
    }
    ```
3. Get your bot token in [Discord's Developer Portal](https://discordapp.com/developers/applications/).
4. Get your Google token in [Google's Developer Portal](https://console.developers.google.com/apis/dashboard).
    - Make sure you have permissions to use the YouTube Data API.
    - See [this guide](#Getting-a-YouTube-API-Token) on getting an API key.
5. Configure your bot.
    - `bot_prefix` defines the symbol for commands. Must not be empty.
    - `bot_token` is provided by Discord.
    - `bot_adminRole` is the role name used to lookup for game master commands.
    - `google_token` is provided by Google.
6. Grab and install FFMpeg Static binaries and drop them on the root folder of the bot.
    - You can also do `npm i -s ffmpeg-binaries` as an alternative.
7. Launch the bot using `npm run start`

### Getting a YouTube API Token.
1. Go to the [Google API Console](https://console.developers.google.com/apis/dashboard).
2. On the top bar, click "Select a Project". From there you can create a new project.
3. Once your new project has been created, go to the left sidebar then Library.
4. Search for "YouTube Data API v3" then click "ENABLE".
5. Once enabled, now go to the left sidebar then Credentials.
6. Select "Create Credentials" the "API key".
7. From there you will receive an API key that will be usable by the bot.

## Guild Setup
1. Invite your bot to the server. Anyone with the role name defined in the config will have the bot's admin commands.
2. Join a voice channel then run `setup`. Where you ran the command will be the voice and text channels for the games to take place.
3. Start a game using `start`.