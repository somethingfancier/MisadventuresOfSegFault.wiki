# Nathan's Journal (Misadventures of SegFault)


###Date | Tasks Accomplished | Time Spent (25 hours)  
***       
October 13, 2016

Met as a group, finished the program specs, and settled on a top down 2D action adventure game called the Misadventures of SegFault. 

1 hour
***
October 20, 2016

Designed the program model and then used draw.io to show the model. 

3 hours

*** 
October 22, 2016

Implemented part of the model by adding instance variables to header files for the data model and added method headers.

1 hour

***
October 24, 2016

Revised some of the program plans. Worked on data model implementation. 

1 hour

***
October 25, 2016

Implemented the rest of the data model by adding accessors, mutators, and constructors to all of the classes (except for the score class) in the data model, implemented a Singleton for the Universe Class, began the creation of the first world by initializing object values, started a unit test method, debugged, and ran some tests.

4 hours

***
October 27, 2016

Added unit tests

1 Hour

***
October 29, 2016

Explained the data model to teammates, linked the data model to the GUI classes such as player and enemy by adding pointers to the data model classes in these GUI classes and having the GUI class update the WorldPlayer's position based on his movements, added distance computing methods to the world object class, and added incrementer and decrementer methods to the worldObject class as well. 

5 hours

***
October 30, 2016

Worked on attacking. Added hit and strike methods to corresponding the  WorldCharacter class and its children. Added move, follow, and wander methods to the WorldEnemy class to allow for motion and player tracking. Set up the enemy gui and implemented the enemy gui class motion in the world. Added attacking to the player. Added Additional methods to the worldObject class such as isFacing() and tweaked the distance methods. 

6 hours

***
October 31, 2016

Added initialize to the game class. Fixed the Scoring class and set it to update when an enemies dies. Prevented enemy motion on death using isDead inside of the enemy move events.

3 hours
***