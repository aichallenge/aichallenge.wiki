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

Each ant may have more than one ant that it can kill and it may also have more than one ant that it can be killed by.  An ant may both kill another ant, and be killed in the same turn.

**Math**

**Code**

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
