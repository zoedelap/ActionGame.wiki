## Asset List and External Libraries
### External Assets
<a href="https://www.vecteezy.com/free-png/key">Key PNGs by Vecteezy</a>

[Free Chibi Cat](https://assetstore.unity.com/packages/3d/characters/animals/mammals/free-chibi-cat-165490) by Ladymito is licensed under the [Standard Unity Asset Store EULA](https://unity.com/legal/as-terms)

[Cute Mouse](https://skfb.ly/orQHW) by 🎀 ★彡[ꜰᴇʟɪx ʏᴀᴅᴏᴍɪ]彡★ 🎀 is licensed under [Creative Commons Attribution](http://creativecommons.org/licenses/by/4.0/).

[Red Wood Background Image](https://www.freepik.com/free-photo/red-wood-texture-background_22415415.htm#query=red%20wood%20texture&position=25&from_view=keyword&track=ais&uuid=4b11229c-20e7-4006-aee6-2e57a7df587d) by BiZkettE1 on Freepik

## Class Descriptions
### Enemy Scripts
**Enemy Navigation** - Zoe Delap
- moves enemies towards a target transform
- detects obstacles and makes enemies jump over them

**Enemy Spawner** - Zoe Delap
- spawns enemies 
- increases how frequently enemies are spawned as gameplay continues


### Melee Scripts
**Melee Attack Manager** - borrowed from Zoe's Production class with modifications
- handles logic for starting an attack and implementing a cooldown between attacks

**Melee Hitbox** - borrowed from Zoe's Production class with modifications
- handles rotating the melee attack hitbox and killing the enemies it collides with


### Power Up Scripts
**Power Up** - Zoe Delap and Logan Grisby
- handles behavior of power ups


### UI Scripts
**Button Manager** - Sean McLaughlin
- handles pause, menu, restart, instructions, and credits button functionality in all scenes

**Dynamic Inset** - Sean McLaughlin
- calculates positioning for the pause menu

**Health** - Sean McLaughlin
- handles player health logic
- loads game over panel on death
- decrements on collisions with enemies

**Health Bar** - Sean McLaughlin
- update health bar on screen


### Misc Scripts
**Key Manager** - Zoe Delap
- maintains a count of the number of keys the player has collected
- locks doors when the player collides with them while a key is in their possesion
- updates the UI with the number of keys
- completes the level when the player has locked all doors
- counts the number of doors in the level at the start

## Coding Guidelines
- Follow standard C# conventions
- Include comments for confusing code
- Name variables and methods descriptively

# Branching Policy
- Each team member works on their own branch
- Merge changes to main when complete
- Team members should merge main into their branch before merging their branch into main. This is to ensure there are no merge conflicts when the changes go to main.