****

### Food spawning

Food spawning is done symmetrically.  Every map is symmetric, meaning each bot's starting position looks like every other bots starting position.

* Each game will start with a few food items placed within the bots starting vision, about 2-5.
* Starting food will be placed randomly on the map as well, symmetrically.
* Each game has a hidden food rate that will increase the amount of food in the game.  Then the amount to be spawned is divisible by the number of players, then that amount of food will spawn symmetrically.
* The entire map is divided into sets of squares that are symmetric.  The sets are shuffled into a random order. When food is spawned, the next set is chosen.  When all the sets have been chosen, they are shuffled again.
* Every set will spawn at least once before a set spawns a second time.  This means if you see food spawn, it may be awhile before it spawns again, unless it was the last set of the random order and was then shuffled to be the first set of the next random order.
* Sometimes squares are equidistant to 2 bots.  This makes for a set that is smaller than normal.  The food rate takes this into account when spawning food.
* Some maps have mirror symmetry so that a set of symmetric squares are touching.  It would be unfair to spawn so much food in one place, so these sets are not used.  If you can find a mirror symmetry after exploring the map, then you can avoid those spots when looking for food.

The best way to gather the most food is to explore the map and cover the most area.