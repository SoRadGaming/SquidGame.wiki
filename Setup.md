Make sure to check each game setup for more detail but first let's make the arena.

You must be OP, use `/sqsetup create arenaname`

1. `/sqsetup arenaname maxPlayers <value>` max players in the arena
2. `/sqsetup arenaname minPlayers <value>` min players in the arena (must be this value or larger for games to start)
3. `/sqsetup arenaname intermissionTime <value>` time in seconds between games
4. `/sqsetup arenaname endGameTime <value>` time in seconds for the games finally (NOT USED BUT MUST BE SET)
5. `/sqsetup arenaname startGamesTimer <value>` time in seconds for the games to start once min players have been met
6. `/sqsetup arenaname intermissionTime <value>` time in seconds between games
7. `/sqsetup arenaname lobbyLocation` location players will spawn when the games are starting, set to current player position (Usually same as Dorms Battle Location)

Now setup each game, make sure to check each page on the wiki for specifics about the settings per game, once all are set use the command
`/sqsetup save arenaname` (if there are any issues check console for what setting is not set)

Once that's done set the arena status to Joinable with `/sqsetup status arenaname Joinable`

The Games should be all good, and will autoload when the server restarts!