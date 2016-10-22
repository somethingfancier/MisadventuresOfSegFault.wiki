![Game Design](http://i.imgur.com/e9PCC7X.png)

##GameModel

###Universe
The Universe class is the foundational class for our game: It contains the vector of playable World areas for the game, contains the scoring information, and stores all of this information in a single Universe instance.

####Instance Variables:
* instance: *Universe -- contains the entire universe object for the game
* worlds: vector<worlds*> -- contains the playable world areas
* score: *Score -- contains the user’s score information for the current game
* highScore: *Score -- contains the user’s high score information for entire game history

####Methods:
* Save(): void – saves the game’s current state to a .txt file
* Load(): void – loads the game’s saved state from a .txt file
* Reset(): void – resets the game to the game’s starting state

###World
The World class contains the information about each playable world area that will be stored into the Universe world vector. Essentially, the all of the information for each element in a single world will be stored into an individual world object for each playable area.

####Instance Variables:
* Id: int – holds the id of the current world object
* player: *WorldPlayer – contains the current player instance
* npcs: vector<WorldNPC*> -- contains a list of all NPCs in the current world instance
* items: vector<WorldItem*> -- contains a list of all user-collectable items in the world instance
* enemies: vector<WorldEnemies*> -- contains a list of all enemies in the current world instance
* obstacles: vector<WorldObstacles> -- contains a list of all obstacles in the world instance

####Methods:	
* none

###Score
The score class contains the scoring information for the user. It computes a score based on the number of items collected and the number of enemies killed, which it keeps track of with int values.

####Instance Variables:
* items: int – contains the count of all items collected in current universe
* enemies: int – contains a count of all enemies killed in current universe

####Methods:
* Save(): void – saves the current state of the score
* Load(): void – loads the score value from a .txt file

###WorldObject
The fundamental class for elements of individual worlds. Contains the name of the object and its x- and y-coordinates. Several child classes of different types inherit from this class.

####Instance Variables:
* name: string – the name of the referenced world object
* x: int – the x-coordinate of the referenced world object
* y: int – the y-coordinate of the referenced world object

####Methods:
* none

###WorldObstacle
A child class inheriting from WorldObject, this class is for objects created in the world that function as obstacles for the player to circumvent. Some may be destroyable.

####Instance Variables:
* destroyable: bool – whether the obstacle is destroyable
* health: int ¬– if the object is destroyable, this contains the object’s health
* property: string –  represents what kind of object this is, such as being on fire, frozen, magical, unbreakable, etc.

####Methods:
* none


###WorldCharacter
A child class inheriting from WorldObject, this class contains all of the character object definitions for the game. Several type classes inherit from this class.

####Instance Variables:
* health: int – contains the health of the character object
* strength: int – contains the hit strength of the character object
* defense: int – contains the shield element (resilience) of the character object
* dead: bool – determines whether the character object is alive or dead
* orientation: double – represents the direction that a player is facing in radians

####Methods:
* attack(WorldObject*): bool – an attack and or action that a World character can do to any WorldObject  (virtual method)

####WorldItem
A child class inheriting from WorldObject, this class is for objects in the world that the player can collect.

####Instance Variables:
* equippable: bool – whether or not the item can be equipped by the player
* strength: int – the hit strength of the item
* defense: int – the shield element (resilience) of the item
* heal: int – the healing element (health regen factor) of the item
* property: string – represents what kind of object this is, such as being on fire, frozen, magical, unbreakable, etc.

####Methods:
* none


###WorldPlayer
A child class inheriting from the WorldCharacter class, this class represents an in game player that can hold a collection of items, equip an item from this collection, and attack in different ways. 

####Instance Variables:
* lives: int – contains the amount of lives the user has remaining before endgame
* item: *WorldItem – contains the current equipped player item
* items: vector<*WorldItems> -- contains all of the player’s collected items

####Methods:
* Move(): void – moves the player in a set direction based on key input
* LongAttack(int, int): void – allows the player to attack up to a distance (int, int)
* Speak(): string – Allows the player to interact with the environment through text


###WorldEnemy
A child class inheriting from the WorldCharacter class, this class contains enemy objects for the player to battle in the world.

####Instance Variables:
* property: string – a textual status of a enemy such as being on fire, frozen, poisoned etc

####Methods:
* Move(): void – moves the enemy in a set direction (towards player if within range)

###WorldNPC
A child class inheriting from the WorldCharacter class, this class represents an in game character that can hold a collection of items and speak with an in game player.

####Instance Variables:
* item: *WorldItem – an item the NPC may carry and award the player
* advice: string – a bit of advice for the player communicated through text using the Speak method

####Methods:
* Speak(): string – A method allowing the NPC to offer advice to a player