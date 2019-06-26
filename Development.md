To avoid excessive usage of the APIs, you can run `npm run start-dev` to start the bot in developer mode. This will refrain the bot from making requests to MyAnimeList and YouTube to not be rate-limited or blocked.

#### Notes
- You will need a file called `season.json` in a folder called `test` that is on the root directory of the bot. It will be `./test/season.json`. Inside it you need to get an anime season response json. You can get one in [Jikan](jikan.moe).
- The bot will always use the same audio when testing.