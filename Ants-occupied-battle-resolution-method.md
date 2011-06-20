**Summary**

The battle resolution can be stated in 2 ways:

An ant will be killed by an enemy ant if

* an enemy ant is in range
* the enemy is surrounded by less (or the same) of its own enemies than the ant

-or-

An ant will kill an enemy ant if

* an enemy is in range
* the ant is surrounded by less (or the same) enemies than its target

**Description**

Each ant may have some enemy ants in range.  It is considered to be "occupied" with the task fighting those ants.  Each ant may have a different number of enemies it is "occupied" by.  Ants that are occupied by less enemies are considered to be more focused on their task of killing those enemies than an ants that is occupied by more enemies.  Ants that are equally occupied are able to kill each other.

    ......C
    C.A.B.C
    ......C

* ant A is in range of ant B
* ant A is occupied (or fighting) 2 enemies
* ant B is occupied (or fighting) 4 enemies
* ant B has more on his mind, is more distracted and less effective than ant A
* ant A can therefore kill ant B
* other stuff happens with the C ants, but we are just focusing on A and B
    * C would kill both A and B even if A and B were not next to each other
    * the points for killing A and B are split between all three bots
        * A and the 3 C ants on the right all kill the B ant and split the points
        * B and the C ant on the left both kill the A ant and split the points


Each ant may have more than one ant that it can kill and it may also have more than one ant that it can be killed by.  An ant may both kill another ant, and be killed in the same turn.

To try and calculate it by hand, just write the number of enemy ants surrounding each ant:

    ......1
    1 2 4 1
    ......1

Then, if there is any ant is next to an enemy with an equal or lesser number, it will die:

    ......C
    C.x.x.C
    ......C

**Scenarios**

These all assume attackradius2 = 5, which is the following shape (with some radii calculated for you):

    .......    ...9...
    ..xxx..    .85458.
    .xxxxx.    .52125.
    .xxAxx.    9410149
    .xxxxx.    .52125.
    ..xxx..    .85458.
    .......    ...9...

*One-on-One*:

* Both ants die
* A gets 1 point for killing B
* B gets 1 point for killing A
* 

        .....    .....    .....
        .A.B. -> .1.1. -> .x.x.
        .....    .....    .....

*Two-on-One*:

* A dies
* each B ant gets 0.5 points for sharing in the kill of ant A
* 

        ...B.    ...1.    ...B.
        .A... -> .2... -> .x...
        ...B.    ...1.    ...B.

*One-on-One-on-One*:

* All die
* each ant gets 0.5 points for sharing in the kill of the other 2 ants
* 

        ...B.    ...2.    ...x.
        .A... -> .2... -> .x...
        ...C.    ...2.    ...x.

*One-on-Two-on-One*:

* B and C die
* B and C both get 0.33 points for helping kill each other
* A's ants each get 0.66 points for helping kill B and C
* 

        ...B.    ...3.    ...x.
        .A.A. -> .2.2. -> .A.A.
        ...C.    ...3.    ...x.

*Wall Punch*:

* Many die
* A gets 5 points total for killing 5 B ants
* B gets 5 points total for killing 5 A ants
* 

        AAAAAAAAA    013565310    AAxxxxxAA
        ...BBB... -> ...555... -> ...xxx...
        ...BBB...    ...333...    ...xBx...

* The B ant lives because it is only attacked by the 3 center A ants, and each of those ants are more occupied.  In turn, it participates in the death of the 3 center A ants.

        ???AAA???    ???565???    AAxxxxxAA
        ...???... -> ...???... -> ...xxx...
        ...?B?...    ...?3?...    ...xBx...

* The A ants on the end live because they are only attacked by 1 B ant which is much more occupied.

        ?A???????    ?1???????    AAxxxxxAA
        ...B??... -> ...5??... -> ...xxx...
        ...???...    ...???...    ...xBx...

*Bob & Bill vs. Roy & Ralph*:

* The top and bottom ants are not within range of each other
* 1 of each dies
* Both bots get 1 point
* 

        .B...    .1...    .B...
        .B.R. -> .2.2. -> .x.x.
        ...R.    ...1.    ...R.

**Math**

**Psuedo Code**

    // how to check if an ant dies
    for each ant in all_ants:
        for each enemy in range of ant:
            if (enemies in range of ant) >= (enemies in range of enemy) then
                the ant dies
                break out of enemy loop

**Actual Code in Python**

        # we pre-calculate the number of enemies around each ant to make it faster

        # maps ants to nearby enemies
        nearby_enemies = {}
        for ant in self.current_ants.values():
            nearby_enemies[ant] = self.nearby_ants(ant.loc, self.attackradius, ant.owner)

        # determine which ants to kill
        ants_to_kill = []
        for ant in self.current_ants.values():
            # determine this ants weakness (1/power)
            weakness = len(nearby_enemies[ant])
            # an ant with no enemies nearby can't be attacked
            if weakness == 0:
                continue
            # determine the most powerful nearby enemy
            min_enemy_weakness = min(len(nearby_enemies[enemy]) for enemy in nearby_enemies[ant])
            # ant dies if it is weak as or weaker than an enemy weakness
            if min_enemy_weakness <= weakness:
                ants_to_kill.append(ant)
