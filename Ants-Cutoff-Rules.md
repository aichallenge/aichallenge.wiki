## Cutoff Rules

To ensure meaningful games are being played on the server, there are several rules in place to cut games short for various reasons.

* Food Not Being Gathered

If a game consists of bots that aren't capable of gathering food, then the game is cutoff.  It is assumed that these are starter bots or very unsophisticated bots.  If the total amount of food is 90% of the count of food and ants for 150 turns then the cutoff is invoked.

* Ants Not Razing Hills

If a game consists of a dominant bot that isn't razing enemy hills, then the game is cutoff.  It is assumed that the bot would probably not lose the lead and just isn't sophisticated enough to go in for the kill.  If the total amount of live ants for the dominant bot is 90% of the count of food and ants for 150 turns then the cutoff is invoked.  **Update**: Because a bot with a large hive count cannot be taken if they do not move off of the hill, we will stall this cutoff if there is any dead ant on top of a hill not owned by the dominant bot.  This gives the dominant bot time to drain the hive count to 0 and score for razing the hill.

* Lone Survivor

If there is only 1 bot left alive in the game, then the game is cutoff.  All other bots have been completely eliminated (no ants on the map) or have crashed or timed out.  Remaining enemy hills are awarded to the last bot and points subtracted from the hill owners.

* Rank Stabilized

If there is no bot with hills left that can gain enough points to gain in rank, then the game is cutoff.  Even though bots without hills left could still possibly gain in rank, the game is not extended them, only those with hills.  For each bot with a hill, it's maximum score (calculated assuming it could capture all remaining enemy hills) is compared to each opponents minimum score (calculated assuming it would lose all remaining hills).  If any score difference can overtake or break a tie then the game continues.  If no bot meets this criteria, the game is stopped.

(e.g. For a 4 player game, if bot A razes the hills of bot B and C, the scores are A=5, B=0, C=0 and D=1.  Even if bot D razes the hill of bot A the score would be A=4 and D=3, so D can't possible do better than 2nd place and the game ends.)

(e.g. For the same 4 player game, if bot A razes the hill of bot B and bot B still has ants, it is free to attempt to gain points.  But after bot A razes the hill of bot C it is no longer given the opportunity even though it could end with a score of A=4, B=2, C=0, D=0.)

* Turn Limit Reached

There is a maximum turn limit for each map.  Each bot is given the limit.  The game ends at this point.  The limit will be adjusted so about 90%-95% of the games will be ended by this cutoff.