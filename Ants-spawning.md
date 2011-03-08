* Maps are a grid.
* There's land and water.
* Food can only spawn on land.
* Don't spawn on top of existing food or ants.
* Don't bias spawning away from or close to anything.
* Attempt to make it fair, especially at the beginning.

Asymmetric Spawning
-------------------

### Method 1 - Random

Pick 1 land spot at random each turn.

+ Pros: Fast, Already Done
+ Cons: Totally Unfair

### Method 2 - Offset

Pick a cow/row offset each turn.  Calculate this offset for each bots starting location and place food there.  If the spot is not land, find the closest land to that spot and place the food there.

+ Pros: Probably fair
+ Cons: ?

### Method 3 - Sections

Split the map into sections that each ant can access first at the start of the game.  Place 1 food in each space at random each turn.

+ Pros: Probably fair
+ Cons: ?

Symmetric Spawning
------------------

?