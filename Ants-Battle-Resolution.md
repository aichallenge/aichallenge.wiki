## Battle Resolution

```
    // how to check if an ant dies
    for every ant:
        for each enemy in range of ant (using attackadius2):
            if (enemies(of ant) in range of ant) >= (enemies(of enemy) in range of enemy) then
                the ant is marked dead (actual removal is done after all battles are resolved)
                break out of enemy loop
```

* Ants within the attack radius of each other kill each other (sometimes).
* If you have more ants than another bot in the area, you won't die (usually).
* The battle resolution is locally deterministic, meaning
    * you only need to know an ants surroundings
    * and it is easy for the computer to solve.
* The battle resolution is:
    * fun!
    * means killing your foe without taking loses
    * enables defending your hill with a few ants and inflicting massive losses to the enemy (Sparta!)
    * allows for awesome formations yet to be discovered
    * gets really weird with 3 or more bots in the fight (wait for the other guys to kill each other?)
    * doesn't need to concern you if you use Ender's method of winning the game (the ant hill is down)
    * is the most fun part of this game!

You should read more about it on the <a href="specification_battle.php">Focus Battle Resolution Page</a>