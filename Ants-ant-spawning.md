### Ant Spawning

As food is gathered, it is placed in the "hive".  Each food will spawn 1 ant.  Ants are only spawned at hills.

* The hill must not have been razed.
* The hill must not be occupied by an ant.

Only 1 ant can be spawned on a hill each turn.

For maps with multiple hills, 1 ant can be spawned at each hill if there is enough food in the hive.  If there is less food in the hive than there are hills, each hill is given a priority.  The last hill to have an ant on top is chosen last or the hill to have been touched the longest ago is chosen first.  In case of a tie, a hill is chosen at random.

This means that if you always move ants off of the hill right away, the spawned ants should be evenly spread between the hills.

You can control which hill to spawn at by keeping an ant nearby to block the hill when you don't want it to spawn ants.