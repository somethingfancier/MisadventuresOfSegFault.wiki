Before starting any of the test scripts, be sure to save the MSFGame executable file into a file folder. This will allow you to access the Save files and alter the state of them for the later test scripts.

##Test Script 1
1. Start game and click "Misadventures of SegFault" on the main menu. 
    * The intro narrative should appear
2. Exit the Intro Narrative and click "High Scores"
    * A highscore of 0 should appear
3. Click "Help"
    * A window should appear with directions to play the game
4. Click "Start"
    * The game should open
5. Using the arrow keys, navigate the player to an enemy and press the spacebar once you are touching and facing the enemy
    * If the player does not move, click on him and then try using the arrow keys again
    * The enemy should die and the score should increase 50 points
6. Using the arrow keys, navigate the player over to the NPC in the top left corner of the world and touch him
    * A Window should pop up with a dialog box from the NPC
    * You may need to wiggle the player around to get him away from the NPC afterwards
7. Touch the heart just beneath the NPC
    * The heart should disappear and the player's lives should increase by 1
8. Using the arrow keys, navigate the player up into the 2nd world following the dirt path
    * The 2nd world should appear
9. Press the Alt key
    * Nothing should happen
10. Press the Escape key and click "Save" 
    * The game state and player's score, lives, and health should all save
11. Press the Escape key and click "Exit Game"

##Test Script 2
1. Start game and click "High Scores" on the main menu
    * A dialog box should appear showing a high score of 50
2. Click "Load" on the main menu
    * The game should open into World 2 with the player having a score of 50 and a life count of 4 (assuming player did not lose a life in first test script)
3. Navigate to two more enemies and kill them using the spacebar
    * The player score should increase by 100 making a total of 150
4. Navigate up into the 3rd World and navigate to the Spellbook at the top of the screen and touch it
    * The spellbook should disappear
5. Press the alt key
    * The player should shoot a fireball in the direction he is facing
6. Press the escape key and save the game and exit the game 
    * The player data and game data should save
7. Open the game and click on "High Scores"
    * The High Score box should open and show a highscore of 150
8. Click "Load" to load the game and resume
    * The player should load into the third world and be able to shoot fireballs
9. Continue exploring the map and playing the game. Enjoy!