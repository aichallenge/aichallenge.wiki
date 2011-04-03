The strategies implemented in the starter packages are only meant to serve as a starting point for making your bot, this page will give you a few tips for making some improvements. For further ideas on improving your bots strategy, check out the [[Ants Strategy Guide]].

**Improvement 1:** avoiding (friendly) collisions

Currently the bot only checks that a potential square to move into is not water. Try working out where your starter package does this check and changing it to check that the potential square also does not contain one of your ants, or any ants at all.

**Improvement 2:** making smarter moves

The bot will currently move an ant into the first non-water square that is either north, east, south or west, in that order. Try changing it to move an ant to an available square that has the closest distance to one of the food or enemy locations.

**Improvement 3:** making even smarter moves

When picking moves for an ant, try performing a [breadth first search](http://en.wikipedia.org/wiki/Breadth-first_search) from its location until you find something interesting, like food, an enemy or an unseen square, and move in the direction that moves you closer to that objective square.
