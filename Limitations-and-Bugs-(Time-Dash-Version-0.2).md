# Time Dash Version 0.2 Error Logs:

## Missed Features:

* The game only currently goes up to Level 2 (1800s) of the 6 desired levels
  * Justification:
    * Sacrificed content for quality
      * I wanted each level to have a lot of content and look good, which meant that a lot of time was dedicated to each level
      * Did not have enough time to make each level while maintaining a fun game with good level design
* Mini-map
  * Justification:
    * I experimented with some script files for minimaps but they all were extremely laggy (would take a long time to refresh), looked bad, and were too big
    * I decided my project would be fine without a mini-map, given that the levels were not too big or confusing anyways

## Known Bugs:

* On the second level (1800s), the boat is able to go on to land
  * In the script file, the passability settings for the boat is different from that of the player
    * I tried fixing it but ended up making all tiles impassable (the boat would not move)
    * Continue trying to fix it for the future
