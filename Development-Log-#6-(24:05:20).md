# Time-Dash Development (24/05/20)
### Completed tasks:
* Decided to incorporate Background Music
  * Programmed a master volume slider (returns values in-between 0 and 1)
  * Sifted through a variety of mp4 files in order to find ones that I believed matched the scene
    * I.e., on the farm, it goes from tranquil (default background music that autoplays during the level), to then faster paced music when on a vehicle
* Created a cinematic (a for-loop that overrides the movement functions)
  * Play has to stay stationary
  * New NPC introduced and created named "Max"
    * Max is a friend to the user and progresses to each level with him
      * Max tells the user what the level's objectives are in order to continue
  * The cinematic is essentially a function that loops through nested if statements (once the user finishes the first part of the cinematic)
    * After a certain part of the cinematic is done, a boolean variable can be set to "True" to allow the beginning of the next "if" statement
      * The final "if" statement breaks the for-loop
* Finished the creation of the 1800s level
  * Had to create custom tiles to use that looked like wood
  * Aligns with the design of the second level (it is on the coast)
  * The player can interact with a sailboat (still standard at that time) and can ride around the ocean that is full of rocks for the player to avoid
  * The objective or "game" of this level is to save a woman on an island in the ocean

### Images of Progress:

**Implementing Background Music**

![](https://github.com/tstennett/CodingUnit3/blob/master/24.05.20%20Progress%20Photos/bgm.png?raw=true)

* As evident, there is two music types, BGM (Background Music) and BGS (Background Sound)
  * Background Sound is more environmental music (I.e., rain), and is not used in the game
* For the BGM if statement, it first checks to see if the user is on a vehicle
  * Vehicles have separate designated background music files
  * If the user is not in a vehicle, it autoplay the designated background music for the map

**Implementing a Volume Slider Programmatically:**

![](https://github.com/tstennett/CodingUnit3/blob/master/24.05.20%20Progress%20Photos/setvolume.png?raw=true)

* This is the Javascript behind the volume slider that evidently sets the value of the "masterVolume"

**Sailboat Vehicle**

![](https://github.com/tstennett/CodingUnit3/blob/master/24.05.20%20Progress%20Photos/boatvehicle.png?raw=true)

* A sailboat sprite located at the end of the docks, as depicted in the video game design

**Cinematic**

![](https://github.com/tstennett/CodingUnit3/blob/master/24.05.20%20Progress%20Photos/cinematic.png?raw=true)

* This is one photo of the interactions within the cinematic
* The NPC named Max walks in a straight line towards the player, talks to the player, then follows the same line backwards until out of view
  * The NPC is then turned invisible by changing the opacity setting from 255 (most clear) to 0 (invisible)

