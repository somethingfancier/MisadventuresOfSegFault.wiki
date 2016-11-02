#Milestone Report: Project Alpha

##Summary:
Our game is primarily a showcase in this Alpha release stage, but the basic gameplay elements exist at this point. We have two worlds created for the player to explore and a couple enemies for the player to battle.

##Time Spent:
Andrew: 16 hours

Nathan: 25 hours

Stephen: 21 hours

##Game Instructions

Use arrow keys to move the player around the world. There are boundaries that prevent the player from moving into certain areas.

Use the spacebar (when stationary) to deploy a sword and attack objects.

##Known Bugs:
####Enemies: 
If you leave a world area with enemies and then return to that world area, the enemies will move 2x faster than they were before. The enemy speed increases every time you return to that world until eventually the enemies move off the screen due to their speed.

Enemies do not obey the restrictions imposed by boundaries. They can move right through them.

####Player:
The player currently rebounds 6 pixels when encountering a boundary to prevent locking the player down when he connects with a boundary. This rebound can push the player object through boundaries and allow him to clip around the entire map.

####World:
Occasionally, the initial game state causes the arrow keys to "wiggle" the entire world scene and not move the player when the game is started. We have yet to determine this cause and have not been able to find a continually-working repro for this. 
