# Time-Dash Development (10/05/20)
### Completed tasks:
* Located the following tilesets for the 1800s staged and began development
  * Much of the tiles from the 1700s stage can be reused to allow for more storage efficiency (requires fewer files and space on a computer to download the game)
    * I.e., all flora aspects can be reused from the farm tilesets
  * [Maker Mole Tileset](https://makermoles.jimdofree.com/en/mv-ressources/)
    * I am incorporating the Swamp Area and Wild West textures for the wood style that I desired in my game design draft
* Finished NPC dialogue and options
  * User can press "Enter" to begin a dialogue sequence with the NPC
* Began experimenting with the option of vehicles
  * Would require a new sprite sheet with photos of the player model on whatever vehicle
  * Would have varying tile speeds (I.e., the vehicle will cover more pixels per second then the normal walking speed)
* [Javascript Progress Update](https://github.com/tstennett/CodingUnit3/tree/master/30.4.20%20Progress/js)

### Images of Progress:
**1700s Inside Finished**

![](https://github.com/tstennett/CodingUnit3/blob/master/10.05.20%20Progress/Inside%201700s.png)
* Grandma has random movement
* User starts right beside the bed, as evident in the screenshot

**1700s Outside**

![](https://github.com/tstennett/CodingUnit3/blob/master/10.05.20%20Progress/1700s%20Outisde.png)
* This photo has a very limited view
* When the user is transported through the door of the Inside map, they spawn at the starting spot located in the photo
* Going through the door will transport the player back to the 1700s Inside map
* Flora is placed in a certain pattern (maximize efficiency)
* When the user is transported to a level, the level name is broadcasted on the top left

**Horse Model**

![](https://github.com/tstennett/CodingUnit3/blob/master/10.05.20%20Progress/Moving%20Horse.png)
* Moving horse with a walking animation (the animations for RPG Maker MV go through a 1-2-3-2-1 series for the sprite sheets, meaning that the animation may look less fluid as there are only 3 possible sprites)
* Horse currently does not have any features when interacted with
* Stops moving if obstructed by the player
* Turns around if it reaches the edge of the map
