##Game File Format

The Game File Format to save and load our Game will start with loading the player into the game universe, and then loading all characters and lastly all items into the game.

The file format is comma-delimited.

####PLAYER
The first loaded object will be the Player. The Player has the following save format:

`playerX,playerY,playerHealth,playerStrength,playerDefense,playerOrientation,playerDead,playerLives,playerWorld,playerBook,playerKey,playerKey2,playerKey3`
* playerX - The player's X coordinate
* playerY - The player's Y coordinate
* playerHealth - The player's health amount
* playerStrength - The player's attack strength
* playerDefense - The player's resistance to attacks
* playerOrientation - The direction the player is facing
* playerDead - Whether or not the player is dead
* playerWorld - The world the player will be loaded in to
* playerBook - Whether or not the player has collected the spellbook
* playerKey - Whether or not the player has collected the first key
* playerKey2 - Whether or not the player has collected the second key
* playerKey3 - Whether or not the player has collected the third key

####CHARACTERS
The next loaded objects will be the world characters (Enemies and NPCs). Both classes share the same values, so the file format saves and loads them regardless of the character type.
`characterX,characterY,characterHealth,characterStrength,characterDefense,characterOrientation,characterDead`
* characterX - The character's X coordinate
* characterY - The character's Y coordinate
* characterHealth - The character's health amount
* characterStrength - The character's attack strength
* characterDefense - The character's resistance to attacks
* characterOrientation - The direction the character is facing
* characterDead - Whether or not the character is dead

####ITEMS
The final loaded items will be the world items. These items have only three values - their X and Y positions and whether they have been collected.
`itemX,itemY,itemCollected`
* itemX - The item's X coordinate
* itemY - The item's Y coordinate
* itemCollected - Whether the item has been collected

##Format
`playerX,playerY,playerHealth,playerStrength,playerDefense, playerOrientation,playerDead,playerLives,playerWorld,playerBook, playerKey,playerKey2,playerKey3,enemyX,enemyY,enemyHealth,enemyStrength, enemyDefense,enemyOrientation,enemyDead,npcX,npcY,npcHealth,npcStrength,npcDefense,npcOrientation,npcDead,itemX,itemY,itemEquipped`

##Example
`702,111,100,25,100,3,0,3,5,1,0,0,0,1020,180,10,1,0,0,0,495,347,-22,1,0,3,1,1020,230,0`