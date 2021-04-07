# **Welcome to the CART_315_IterativePrototype wiki!**

# **Design Question**
1. Does the new terrain design and minimap manage to orient players towards the cubes?
2. Do the game hazards (enemies and wall) make the gameplay more dynamic?

# **Playtest Questions**
1. Were the in-game instructions helpful in understanding the general idea of the game before properly starting?
2. Were the enemies troublesome? Did you have a hard time avoiding them?
3. How difficult was it to find the 4 cubes? Was the overworld too vast/confusing?
4. Was the obstacle course with the red wall difficult to navigate?
5. Was the minimap helpful in finding cubes and avoiding enemies?
6. Were there any bugs during gameplay?

# **Thought Process**

Prototype 2 was chosen as the game to be expanded upon, mostly due to the idea of an open world being flexible enough to be a level-select or a scavenger hunt. It was also the most criticized prototype and I wanted to see if I could iron-out its flaws.

An “Instructions” scene was added; there, the player can decide whether they want to receive additional tips or simply start the game and figure out certain elements along the way. The original game’s terrain was deemed to be too wide and empty, as a result, the new prototype’s scale has been drastically reduced. Moving from one area to another should not take that long this time around. In addition, the overworld has been reworked to be more bumpy and organic. The smaller world entailed the removal of the “hub area warp system”, which was seen as confusing and unintuitive. There were also elements from Prototype 3 which were added into the game: enemies now roam around the world and the final obstacle course adds a moving “Death Wall” that chases the player. These hazards were implemented in order for the gameplay to be more exciting. This time around, the player only needs to collect 4 “Goal Cubes” in order to advance to the obstacle course, furthermore, there are 8 of them scattered throughout the overworld. This was made in order to lessen the frustration of searching every little spot of the terrain just to obtain one final cube. Originally, the player was going to have to complete obstacle courses (accessed in the overworld) in order to obtain the cubes; the score counter would carry over to each scene. This idea was scrapped, however, due to the implementation of that system being horribly buggy and very time-consuming to fix. The obstacle course seen near the end of the game is a remnant of that idea (as well as certain elements in the overworld). Finally, a minimap/radar was added in order to let players know whether an enemy or cube is nearby.

# **Review**

The iterative prototype was well received. Players managed to gather the 4 cubes with relative ease thanks to the terrain’s various landmarks and the enemies made some users plan their next moves carefully in order to avoid damage. In addition, during the live playtest, the playtester accidentally entered the overworld while reading the instructions of the game. Despite this, they still managed to understand how the prototype operates thanks to the colors of the cubes and enemies, as well as the layout of the terrain. However, some playtesters noted that due to them having the ability to sprint indefinitely, dodging enemies was trivial, as the player avatar would always outrun them. The inclusion of the giant red wall in the obstacle course was seen as a surprise to some players and gave them the cue to run away from it. While the minimap wasn’t used by most playtesters, the few that did use it found it useful while avoiding enemies. During the live playtest, I noticed that the UI was in a different position than how I normally positioned it. I also noticed a strange bug where the enemy escaped from its invisible walls in the tutorial area (although this might just be a low-probability bug, as none of the other playtesters experienced it and said bug disappeared when the live-playtester tried the game a second time).

Moving forward for the final build, I need to make it so that the UI displays correctly in different resolutions; this will be done either by scaling the canvas with the window height, or changing the canvas’ render mode. The minimap also needs a larger draw distance as the current one feels too cramped. Another change I’m going to make is the color of the gold cubes. One of the playtesters mentioned that the cubes look similar to enemies from afar, so I might change them to a cooler color (either blue or purple). Furthermore, I will make the invisible walls in the tutorial scene thicker in order to prevent the trapped enemy from escaping by chance. Finally, I might add a “stamina meter” in order to limit the amount of time players can sprint. The meter starts at 100 and slowly drops down as the user runs; once the meter hits 0, the player avatar stops sprinting and can only run once the sprint meter’s number increases. This system might be put in place in order to make enemy encounters more dangerous, as players will now have to choose whether or not it is wise to engage the enemy at the risk of dying. If this system cannot be implemented, then I will simply adjust the avatar’s default running speed to be slower than usual.  



