# Setup
Note: You must be OP!
All commands below are /sqsetup _arenaname_ games redLightGreenLight <DataSet>

1. Grab the wand with the `/sq wand` command
2. Use Left Click to set the first point, and right click for the second point, use this to create a box region zone.
3. Stand in the location where you want the game spawn and use the command `/sqsetup _arenaname_ games redLightGreenLight spawn`
4. Select the `barrierZone` with the wand, this is where the barrier block will generate and disable once the game starts.
5. Select the `killZone` with the wand, this is where players will be eliminated if they are in the zone, make sure to cover spawn as well.
6. Select the `goalZone` with the wand, this is where players will be safe, and must arrive not to be eliminated once the time is up.
7. Set `timeLimit` this is the game timmer in seconds, `/sqsetup _arenaname_ games redLightGreenLight timeLimit <seconds>`
8. Setting `lightSwitchMin` and `lightSwitchMax`, pass in a number like a time-limit, this results in the random time (in seconds) between `lightSwitchMin` and `lightSwitchMax`, and dictates how long players will have green/redlight for.

Game Red Light Green Light Should be all done!
### Example Arena
![7285bbea9360434f6a5ca09ded10c50e033e3e33](https://github.com/user-attachments/assets/dae85134-13bd-41c4-9a33-13f5246a6db3)
