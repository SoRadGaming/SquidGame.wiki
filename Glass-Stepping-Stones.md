# Setup
Note: You must be OP!
All commands below are /sqsetup _arenaname_ games glassSteppingStones <DataSet>

1. Grab the wand with the `/sq wand` command
2. Use Left Click to set the first point, and right click for the second point, use this to create a box region zone.
3. Stand in the location where you want the game spawn and use the command `/sqsetup _arenaname_ games glassSteppingStones spawn`
4. Select the `barrierZone` with the wand, this is where the barrier block will generate and disable once the game starts.
5. Select the `goalZone` with the wand, this is where players will be safe, and must arrive not to be eliminated once the time is up.
6. Set `timeLimit` this is the game timmer in seconds, `/sqsetup _arenaname_ games glassSteppingStones timeLimit <seconds>`
7. Set `glassBlock` to the item the plugin should generate the platforms with, below in the example, grey stained glass blocks are used.
8. Select the `glassZone` with the wand, YOU MUST USE 2x2 PLATFORM SIZES WITH 2X2 SPACING, SELECT BOTTOM LEFT BLOCK FROM FIRST PLATFORM ON THE LEFT (Left Click) then point two with the wand is the last right platform top right block (RIGHT CLICK), below is an image to help. NOTE: MUST BE ATLEAST 3 Platforms.

### Example Platforms (Green is Point 1, Blue is Point 2)
![Platofrm Guide](https://github.com/user-attachments/assets/d1085f8e-00fe-4116-87e1-c73039b5bb43)

Note 2: Don't worry about too many platforms, only the amount of players left will be the number of fake platforms, so if your arena has 16 but only 3 players are left, only the first 3 have a 50/50 chance, the rest are all safe.

Game Red Light Green Light Should be all done!
### Example Arena
![97ad6eb0341d520b214a0dedb465ca69e3fb6aff](https://github.com/user-attachments/assets/dad138d7-e653-416d-bec9-1e860f4dd507)
