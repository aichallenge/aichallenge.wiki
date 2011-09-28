* [[Ants Scoring]]
* [[Ants Cutoff Rules]]
* [[Ants Ant Spawning]]
* [[Ants Food Spawning]]
* [[Ants Battle Resolution]]
* [[Ants Bot Input]]
* [[Ants Bot Output]]
* [[Ants Map Format]]
* [[Ants Replay Format]]
* [[Ants Focus Battle Resolution]]

****
    # [ false, 200, 200 ]
    rows 10
    cols 10
    players 2
    m ..........
    m .%%.......
    m .%a.......
    m ..........
    m .*..*..*..
    m ..*..*..*.
    m ..........
    m .......b%.
    m .......%%.
    m ..........

In order to ensure that people are able to see how well their bot performs relative to the other people who decide to participate in the contest, we encourage people not to share code that specifically implements anything related to the moves a bot would make until final submissions are closed. 

It is still alright, in fact highly encouraged, for people to share strategy ideas and general tools that people can use, both to improve their bot or enable easier development and debugging.

### Distance

Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations \(a\) and \(b\), this can be calculated as follows:
 
\[ dr = min(abs(a.row-b.row), \text{ rows}-abs(a.row-b.row)) \]
\[ dc = min(abs(a.col-b.col), \text{ cols}-abs(a.col-b.col)) \]
\[ distance(a, b) = \sqrt{{dr}^2 + {dc}^2} \]

Two locations \(a\) and \(b\) are considered to be within a distance of \(r\) if \(distance(a, b) \leq r\).

### Fog of War

Each bot is passed a parameter at the start of the game indicating the square of each ants visibility, which is how far each ant can see around them. At the moment this is set at 55, giving a view radius of approximately 7.4. 

Each turn you are only given current information for the squares that your live ants can currently see.

### Water Blocking
Only movement is blocked by water. Ants can see, battle and spawn over water. If a bot issues a move for an ant onto water, it is considered an invalid move and therefore ignored.

### Turns
Once each of the bots has indicated it has finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from the players.
3. Update the game state.
4. Check for endgame conditions.

There is a specified maximum turn limit. At the time of this writing, the maximum is undecided, but will be available when it is. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above steps. They are performed up to the maximum number of turns times and then the game stops. 

## Game State Update
After receiving complete orders from the players, the engine then updates the game state, advancing the game to the next turn. This happens in four phases: movement, collision resolution, battle resolution, and spawn resolution.

If a bot issues an invalid move, it is just ignored. Attempting to walk an ant onto water is considered to be an invalid move.

### Collision Resolution
If more than one ant is in a square once all moves have been made, each of these ants automatically dies.

## Endbot Conditions

Any of the following conditions will cause a player to finish participating in a game:

 * The player has no live ants left remaining on the map.
 * The bot crashed.
 * The bot exceeded the time limit without completing its orders.
 * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

If a bot stops participating due to a crash or timeout, their ants remain on the board, can still collide and battle with other ants, and spawn new ones with food squares. Their ants just do not make any future moves and opponents are not explicitly told those ants owner are no longer participating.

If a bot crashes or times out on a given turn then none of the moves received from that bot will be executed for that turn. 

### Ranking

At the end of the game, each player is ranked based off the final scores, with a tie resulting in each player having the same ranking. The difference in scores is not reflected in the general ranking of bots, only your relative position for each game.

## More Information

If you have a question about the game mechanics, you may ask in the [forums](http://ai-contest.com/forum/), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [source code](https://github.com/aichallenge/aichallenge).