# Wave Values

![Guide Image](hhttps://i.imgur.com/HZZjD1l.png)

|   |     | Description |
|---|---|-------------|
| 1 | WaveID | This must be set to a unique value           |
| 2 | Title | What will show up in the wave book as the name for the wave            |
| 3 | Category | Must start with any number from 0-9, and is used to specify where in the wave book it will be shown             |
| 4 | Description | The description shown on the side when the wave is selected in the wave book           |
| 5 | Loop | whether or not to make the wave loop (never end)            |
| 6 | Always Available | If it is checked then it will be available in any book, therefore making the WaveSelectors obsolete            |
| 7 | Max Alive | The maximum amount of enemies alive at one time            |
| 8 | Player Health Multiplier | Change the amount of health the player has when starting the wave            |
| 9 | Enemy Health Multiplier | Change the amount of health the enemy has when starting the wave            |
| 10 | Groups | Waves consists of groups which are basically just a type of enemy. A group can only consist of one type of enemy, but you can set how many of that type should spawn, and since loot tables are a thing, their loadout can be random for each enemy           |
| 11 | ReferenceID | You can choose between a table (A list of possible enemies) or just a single enemy type. This is the base creature, loadout and other features can be changed later on |
| 12 | Container | This is the enemy's loadout, you can use one found in your streaming assets, or create one with the "New Container" button. To use another container than what comes with the Creature Table, you have to tick the checkbox! |
| 13 | Brain | How the enemy behaves, currently you can only use the ones found in your streaming assets. Remember to tick the checkbox to override the default one! |
| 14 | Faction | Who the enemy will attack (-1: passive) 0 is normally used. Remember to tick the checkbox to override the default faction! |
| 15 | MaxMelee | No idea what this does tbh, just leave it be |
| 16 | MinMaxCount | The minimum and maximum amount of enemies that can spawn in that group. So it will choose a random number between the min and max |
| 17 | spawnPointIndex | Don't change this, unless you know what you are doing |
| 18 | conditionStepIndex | The order of the group, not really something you should change, the program does it for you |
| 19 | conditionStepThreshold | The number of enemies that can be on the level from the previous group before this group starts |
| 20 | Save Group | Remember to **press save group** before clicking on a new group or all your changes will be lost!!!!!! |
| 21 | Wave Selectors | What wave books can see your waves, again this is obsolete if you use the Always Available option. |
| 22 | New Container | Opens up a new window where you can create your own containers, works best if the save location is in a mod in your streaming assets |
| 23 | Load Wave Json | Here you can select an already made wave json from anywhere on your computer and load it into the program |
| 24 | Refresh Assets | Just re-looks through all your mods in the streaming assets and adding anything new that it found, like a new container you just made |
| 24 | Generate Json | When you are done with the wave, press generate, and it will create a json file at the save-location with your wave. Remember a wave can't just be in a folder by itself, you need a manifest json like any other mod!! |