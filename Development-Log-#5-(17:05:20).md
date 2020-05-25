# Time-Dash Development (17/05/20)
### Completed tasks:
* Asked family members to test entertainment factor of the video game first level
  * After spectating I came to some conclusions. I found that the game was too boring. There was nothing to do at each level after just looking around. This caused me to think of some ways to make the game more enjoyable and engage the audience more.
* Created objectives to do around the map
  * Fictional objectives (I.e., rainbow cow milk)
    * Had to graphically design them (Photoshop)
    * Redesigned the in-game menu to add an "Item" tab
      * Shows the user's Quest Items and a description about them
  * I also created an "if" and "else" statement on the bed progression system 
    * I made a global variable called "howmanyitems", which increased by 1 when the user found an objective. The "if" statement would check if the "howmanyitems" variable was >= 2, which was the number of objectives scattered on the first stage.
       * If the variable was >= 2, instead of having the bed state to "Come back later", the user would be prompted to go to the next level
         * The progression to the next level is simply fading to black then fading out of black while having the location (x and y values) of the player moving to the other level.
* Created a vehicle to better move around the levels and to engage the audience more
  * There is an event which is textured as a horse
    * When the player presses "Enter" (keycode = 13), they walk into the horse and essentially become the horse
      * They move way faster
      * Press "Enter" again to dismount, leaving the horse static where the player let it
  * NPC is also set next to the vehicle that the user can interact with by pressing "Enter", who just had a dialogue box saying the user can ride the horse.

### Images of Progress:

**New Special Objectives**

![](https://github.com/tstennett/CodingUnit3/blob/master/17.05.20%20Progress%20Photos/findingobjective.png?raw=true)

* Contains new model "Rainbow Cow" which gives a Quest Item called "Rainbow Cow Milk"

**Vehicle and NPC**

![](https://github.com/tstennett/CodingUnit3/blob/master/17.05.20%20Progress%20Photos/vehicle.png?raw=true)

* Contains the vehicle (horse)
  * The differentiation between the random horses and the rideable horse is a pouch on the saddle
* The old grandfather NPC stands next to the vehicle
* Both are static
  * Vehicle horse will only move when the user interacts with it