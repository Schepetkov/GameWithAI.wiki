# Welcome to the HideAndSeekWithAI wiki!

## The game was made to the following requirements:

You can download the build of the game by following this link:
https://drive.google.com/drive/folders/1Lv2eC7pZonif_LkkaODPLO0kKeMMv939?usp=sharing

### Introduction: 
Create a new Basic Code project, with starter content, named "Hide and seek with AI" The best approach is to use C++ for building base gameplay systems and performance-critical code with Blueprints used to customize behavior or create composite behaviors from C++ building blocks. Your goal is to create a simple game prototype with AI Bots and a character controller. Consider this project as the early prototype for a Game Designer where all important parameters should be accessible and customizable on the fly;

### Environment: 
Location - the big rectangular room 120m x 30m. 
Start spot - position where the player spawned at the beginning of the game. Located at the end of the room;
Win spot - a small green area, located at the opposite end of the room 1m x 1m;
Small cubes - represent an abstract item player can pick up and throw forward. In the number of twenty-four pieces randomly spawned in the room 0.2m x 0.2m x 0.2m each;
Big static cube - represents an obstacle. AI bots can't see the player through the obstacles. In the number of twenty-four pieces randomly spawned in the room 3m x 3m x 3m each. 

### Player: 
Abstract 1m height cylinder: 
First-Person camera view; 
WASD movement; 
* LMB - pick up / throw the items; 
* Throwing power increases by holding the LMB down from min to max in 2 sec. The minimum throwing distance is 1m, and the maximum is 15m;
* No inventory system, the player can carry only one item at a time;
* The player's goal is to get from one end of the room to the other. Whenever the player triggers the win spot - game is completed.

### Bots: 
Abstract AI-driven 1 meter height cylinders in the number of six randomly spawned in the room. AI specifications below: 
* AI's goal is to chase and catch the player. If the bot gets the player game is over and should be restarted automatically;
* The AI's movement speed is twice faster than the player's speed, which makes the  player pretty easy to catch. 
* Bots chase after the player only when seeing him. The field of view angle is 70 degrees; raycast distance is 20 meters. The player should see the debug splines of FOV;
* Whenever bots can't see the player, they slowly move to their spawn spot with 20% of chasing speed;
* Standing on the spawn spot bot constantly looks around with random intervals each time set in the range from 3 to 12 sec;
* The player can distract bot by throwing items (small cubes) but only on the condition that bot can't see the player. The bot can hear how the item hits the floor, walls, or obstacles if the distance between him and the item's collision spot is less than 20 meters. Every time hearing item collision bot should go there with 50% of the chasing speed. On collision spot, the bot should look around, and if he can't see the player, he has to bring the item to its spawn spot and then go back to own spawn spot with 20% of chasing speed. Whenever bot sees the player, he should stop the current activity (holding the respawn spot, moving to collision spot or carrying item) and start chasing after the player;
* If bot lost sight of the player, he has to reach the point where he last saw player and look around there. If the player is disappeared, the bot should go back to his spawn position with 20% of chasing speed. 

### Expected gameplay: 
Player placed on start spot. Bots randomly spawned on the map in such a way that provides a safe start position for the player. If the start position isn't safe - restart the entire level automatically. 
The player beats the game if he passes through the level without getting caught by bots. Player should throw the items to distract bots and sneak behind the obstacles to get to the win spot. 
