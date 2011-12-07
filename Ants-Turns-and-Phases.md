## Turns and Phases

### Setup ####

Each bot is sent some starting information for the game, including map size, max turns and turn timings.  After the bot has processed this data, it should return a 'go'.  After all bots are ready, the game will start.

### Turns ####

Once each of the bots has indicated it has finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players
2. Receive orders from the players
3. Perform the phases and update the game state
4. Check for endgame conditions

There is a specified maximum turn limit for each map.  This will be adjusted continuously during the contest.

A *turn* is defined as the above steps. They are performed up to the maximum number of turns times and then the game stops. 

### Phases

After receiving complete orders from the players, the engine then updates the game state, advancing the game to the next turn. This happens in 6 phases:

* move (execute orders)
* attack
* raze hills
* spawn ants
* gather food
* spawn food

### Endbot Conditions

Any of the following conditions will cause a player to finish participating in a game:

 * The player has no live ants left remaining on the map.
 * The bot crashed.
 * The bot exceeded the time limit without completing its orders.
 * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

If a bot stops participating due to a crash or timeout, their ants remain on the board and can still collide and battle with other ants. Their ants just do not make any future moves and opponents are not explicitly told those ants' owners are no longer participating.

If a bot crashes or times out on a given turn then none of the moves received from that bot will be executed for that turn. 

### Ranking

At the end of the game, each player is ranked based off the final scores, with a tie resulting in each player having the same ranking. The difference in scores is not reflected in the general ranking of bots, only the relative positions for each game.
