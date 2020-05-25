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