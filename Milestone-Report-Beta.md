#Milestone Report: Project Beta

##Game Instructions

Use arrow keys to move the player around the world. Use spacebar (when stationary) to swing sword for melee attacks. Use alt to fire long-range attacks. Press Esc to bring up the save/load/help/exit options.


##Known Bugs:
####Enemies: 
Enemies do not always obey boundaries.
Enemy deaths do not remove their obstacle boundaries.

####Player:
The player currently rebounds 6 pixels when encountering a boundary to prevent locking the player down when he connects with a boundary. This rebound can push the player object through boundaries and allow him to clip around the entire map.

####World:
Occasionally, the initial game state causes the arrow keys to "wiggle" the entire world scene and not move the player when the game is started. We have yet to determine this cause and have not been able to find a continually-working repro for this. 
