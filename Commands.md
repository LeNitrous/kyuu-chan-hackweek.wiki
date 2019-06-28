All commands must be preceded by the prefix set in the configuration.

### help
Shows a link to this page.
### host
Gets the current host of an active game.
### reset
Reset all quiz settings and channels to default.
### set
Usage: `set <property> <value>`

Example: 
   - "set season spring 2019"
   - "set rounds 10"
   - "set dupes false"

Set a quiz setting
   - `season` is when an anime aired. Example: "Spring 2019"
   - `rounds` a number of rounds to be played.
   - `timer` a number how long a round should last.
   - `dupes` a boolean whether to allow repetition.
### settings
Shows the current quiz settings
### setup
Sets the current text channel where it was sent and the current voice channel where the caller has joined as the quiz channels.
### start
Starts a game.
### stop
Forcefully ends a game. Only the host can stop a game.