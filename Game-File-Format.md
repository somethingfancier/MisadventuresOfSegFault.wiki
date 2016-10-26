##Game File Format

The Game File format for saving/loading games will have a "trickle-down" saving/loading pattern – meaning that the biggest Object (in our case, the Universe) will be loaded first, then the loaded objects will decrease in size/increase in inheritance.

The format will be both comma-delimited and line-delimited. Each line will be for a specific class, and the following properties of that class will be comma-delimited. Double-lines mean the next information is for the next world.

####The first loaded object will be the Universe instance.
* A universe object
* The World item in the world vector that the player was last in (if starting a new instance, the world item will be the initial world area)
* The current user score (0 for new game) and user's all-time high scores

####The next loaded objects will be the World class elements. 
* The World items in the World vector will be loaded first
* The WorldPlayer, the World ID he is loaded into, his position in that World, his Item collection, his Health, his remaining Lives, and his equipped Item

Everything else in the game will then be loaded into its respective World.

* The NPCs in the game and their positions (World IDs and positions in those Worlds), whether they have been talked to, and whether the player has already collected their items
* The list of items in the game and their state (collected or not)
* The list of enemies in the game, their positions, and their states (dead or alive, and health if alive)
* The list of obstacles in the game, their positions, their properties, and their health.

##Format
    universe_name
    world_id
    current_score, high_score1, high_score2
    world1, world2, world3
    player_world_id, playerx, playery
    item1, item2, item3
    player_health_amount
    player_lives_amount
    player_equipped_item

    world1_NPC1, talked_to, item_collected, NPC2, talked_to, item_collected
    world1_item1, item_collected, item2, item_collected, item3, item_collected
    world1_enemy1, enemyx, enemyy, dead_or_alive, health
    world1_obstacle1, obstaclex, obstacley, obstacle_property, obstacle_health, world1_obstacle2, obstaclex, obstacley, obstacle_property, obstacle_health

    world2_NPC1, talked_to, item_collected, NPC2, talked_to, item_collected
    world2_item1, item_collected, item2, item_collected, item3, item_collected
    world2_enemy1, enemyx, enemyy, dead_or_alive, health
    world2_obstacle1, obstaclex, obstacley, obstacle_property, obstacle_health, world2_obstacle2, obstaclex, obstacley, obstacle_property, obstacle_health

    world3_NPC1, talked_to, item_collected, NPC2, talked_to, item_collected
    world3_item1, item_collected, item2, item_collected, item3, item_collected
    world3_enemy1, enemyx, enemyy, dead_or_alive, health
    world3_obstacle1, obstaclex, obstacley, obstacle_property, obstacle_health, world3_obstacle2, obstaclex, obstacley, obstacle_property, obstacle_health

##Example
    starwarsrealm
    3
    502, 129383, 541969
    1, 2, 3
    2, 53, 78
    sword, bow, axe
    75
    3
    begginners_guide_to_c++

    john, false, false, joe, true, false
    spear, false, gloves, true, fragment, true
    bug, 43, 52, true, 1
    wall, 48, 49, burning, 105, puddle, 92, 91, dry, 0

    spock, false, true, joey, true, false
    potion, false, lovenote, true, chapele_exemption, true
    boje, 43, 52, true, 1
    grass, 48, 49, poison, 105, puddle, 92, 91, icy, 0

    jordan, false, false, stephen, true, false
    hair, false, beard, true, glasses, true
    program, 43, 52, true, 1
    sleeplessness, 48, 49, health_draining, 105, puddle, 92, 91, wet, 0
