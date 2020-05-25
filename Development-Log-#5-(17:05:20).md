# Time-Dash Development (17/05/20)
### Completed tasks:
* Asked family members to test entertainment factor of the video game first level
  * After spectating I came to some conclusions. I found that the game was too boring. There was nothing to do at each level after just looking around. This caused me to think of some ways to make the game more enjoyable and engage the audience more.
* Created objectives to do around the map
  * Fictional objectives (I.e., rainbow cow milk)
    * Had to graphically design them (Photoshop)
  * I also created an "if" and "else" statement on the bed progression system 
    * I made a global variable called "howmanyitems", which increased by 1 when the user found an objective. The "if" statement would check if the "howmanyitems" variable was >= 2, which was the number of objectives scattered on the first stage.
* Created a vehicle to better move around the levels and to engage the audience more
  * There is an event which is textured as a horse
    * When the player presses "Enter" (keycode = 13), they walk into the horse and essentially become the horse
      * They move way faster
      * Press "Enter" again to dismount, leaving the horse static where the player let it
  * NPC is also set next to the vehicle that the user can interact with by pressing "Enter", who just had a dialogue box saying the user can ride the horse.