* [[Ants Scoring]]
* [[Ants Cutoff Rules]]
* [[Ants Ant Spawning]]
* [[Ants Food Spawning]]
* [[Ants Battle Resolution]]
* [[Ants Bot Input Output]]
* [[Ants Replay Format]]

# Ants Game Specification
Ants is a multi-player strategy game set on a rectangular grid with the edges wrapped. The objective is to create a computer program in a language of your choice that plays the game of Ants as intelligently as possible, which consists of eliminating the enemy colonies while taking over all of the resources.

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

Your bot is a program that inputs information about squares it can currently see and outputs orders to move any number of their ants either north, east, south or west. Each order specifies an ant location and direction to move it. Once all the bots have issued their orders, ants move one square in the given direction. Enemy ants that land too close to each other are automatically engaged in battle. Similarly, if an ant lands close enough to a food square, it spawns into a new ant for that bot.

The game ends when only one player remains, or if the game goes past a certain number of turns.

In order to ensure that people are able to see how well their bot performs relative to the other people who decide to participate in the contest, we encourage people not to share code that specifically implements anything related to the moves a bot would make until final submissions are closed. 

It is still alright, in fact highly encouraged, for people to share strategy ideas and general tools that people can use, both to improve their bot or enable easier development and debugging.

# Maps
A map consists of a rectangular grid. Each square can contain land, water, food, a live ant or dead ants. The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming water doesn't block your path.

A map file is like an ordinary text file, except the extension is ".map" rather than ".txt", with the following format:

    rows noRows
    cols noCols
    players noPlayers
    m [.%*abc] 

**Sample Map:**

    rows 20 
    cols 20 
    players 2
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m .....*..............
    m ......%..b..........
    m ....................
    m ....................
    m ........aa..........
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................
    m ....................

## Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no further restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

## Bot Input
**Parameter Information:**  
At the start of a game, each bot is passed general parameters about the game, this begins with "turn 0" on its own line. Parameters will then be passed on separate lines with the following format:

    type value

All values are integers. The set of parameter types may be added to the spec in the future, but none will be removed once they have been added. Here is the current list of parameters that will be passed to the bots:

    "loadtime"       # in milliseconds
    "turntime"       # in milliseconds
    "rows"           # number of rows in the map
    "cols"           # number of columns in the map
    "turns"          # maximum number of turns in the game
    "viewradius2"    # view radius squared
    "attackradius2"  # battle radius squared
    "spawnradius2"   # spawn radius squared
    "player_seed"    # seed for random number generator, useful for reproducibility

Once all parameters have been passed you will receive "ready" on a separate line, at which point you are free to set up for as long as the loadtime specifies.

**Turn Information:**  
Each following turn begins with one of the following lines:

    turn turnNo
    end

"end" indicates that the game is over, the winner of the game will receive information for the final state of the game following this, should they wish to use it for local testing.

If the game is over, bots will then receive two lines giving the number of players and scores in the following format:

    players noPlayers
    score p1Score ... pnScore

You are then passed information about the squares you can currently see with the following format:

    w row col                            # water
    f row col                            # food
    a row col owner                      # live ant
    d row col owner                      # dead ant

The end of input for a turn is indicated by receiving "go" on its own line.

You are always passed information as though you are player zero, the first enemy you see always appears as player one, and so on. This helps to ensure that you do not know how many players started in the game.

Information about a water square will only be sent the first turn in which it is visible by one of your live ants (to reduce the amount of data transferred). You will be given information about removing food for a visible square that contained food the last time you saw it and that currently does not contain food.

You will be passed information for live ants and food squares every turn they are within sight of one of your live ants. 

Information is given for ants that died during the collision or battle resolution of the previous turn if it is in a square currently visible by one of your live ants. These squares are merely for your information if you wish to use them, they can otherwise be thought of as land and moved into that turn.

**Sample Input:**  
Below is sample input for player 'a' in the above game:

    turn 0
    loadtime 3000  
    turntime 1000  
    rows 20  
    cols 20  
    turns 500  
    viewradius2 55  
    attackradius2 5  
    spawnradius2 1  
    player_seed 42
    ready  

    turn 1
    f 6 5
    w 7 6
    a 7 9 1 
    a 10 8 0
    a 10 9 0
    go  

    end
    players 2
    score 1 0
    f 6 5
    d 7 8 1 
    a 9 8 0
    a 9 9 0
    go  

Below is sample input for player 'b' in the above game, starting from the first turn:

    turn 1
    f 6 5
    w 7 6
    a 7 9 0 
    a 10 8 1
    a 10 9 1
    go  

    end
    players 2
    score 1 0
    go

## Bot Output
Once the bot has been passed the parameters at the start of the game and it has finished setting up, it is to indicate this to the engine by outputting "go" on its own line.

Each bot may move any number of their ants each turn either north, east, south or west, provided the destination square is not water. Each move should be on a separate line with the following format:

    o row col direction

Grid indexes start from zero and directions are to be passed as either 'N', 'E', 'S' or 'W'. At the end of each turn, bots are to output "go" to indicate to the engine that it has finished issuing moves. 

**Sample Output:**  
Below is sample output from player 'a' in the above game:

    go  
    o 10 8 N 
    o 10 9 N
    go  

Below is sample output from player 'b' in the above game:

    go  
    o 7 9 W 
    go  

## Distance
Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations \(a\) and \(b\), this can be calculated as follows:
 
\[ dr = min(abs(a.row-b.row), \text{ rows}-abs(a.row-b.row)) \]
\[ dc = min(abs(a.col-b.col), \text{ cols}-abs(a.col-b.col)) \]
\[ distance(a, b) = \sqrt{{dr}^2 + {dc}^2} \]

Two locations \(a\) and \(b\) are considered to be within a distance of \(r\) if \(distance(a, b) \leq r\).

## Fog of War
Each bot is passed a parameter at the start of the game indicating the square of each ants visibility, which is how far each ant can see around them. At the moment this is set at 55, giving a view radius of approximately 7.4. 

Each turn you are only given current information for the squares that your live ants can currently see.

## Water Blocking
Only movement is blocked by water. Ants can see, battle and spawn over water. If a bot issues a move for an ant onto water, it is considered an invalid move and therefore ignored.

## Turns
Once each of the bots has indicated it has finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from the players.
3. Update the game state.
4. Check for endgame conditions.

There is a specified maximum turn limit. At the time of this writing, the maximum is undecided, but will be available when it is. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above steps. They are performed up to the maximum number of turns times and then the game stops. 

# Game State Update
After receiving complete orders from the players, the engine then updates the game state, advancing the game to the next turn. This happens in four phases: movement, collision resolution, battle resolution, and spawn resolution.

If a bot issues an invalid move, it is just ignored. Attempting to walk an ant onto water is considered to be an invalid move.

### Collision Resolution
If more than one ant is in a square once all moves have been made, each of these ants automatically dies.

### Battle Resolution
If there are opponent ants within the attack radius of an ant, the ants automatically engage in a battle, even over water. The bot is passed the attack radius squared, which is currently set at 5, giving an attack radius of approximately 2.2. The battles are resolved with the following steps:

1. The number of enemies in range of each ant is counted up. 
2. An ant with enemies in range lives if it has less enemies in range than each of those enemies have in range. 

### Spawn Resolution
If a food square has ants from more than one player within the spawn radius of it, it disappears. If a food square has ants from a single player within the spawn radius of it, the food square spawns into an ant for that player. The bots are passed the spawn radius squared which is currently set at 1.

## Endbot Conditions

Any of the following conditions will cause a player to finish participating in a game:

 * The player has no live ants left remaining on the map.
 * The bot crashed.
 * The bot exceeded the time limit without completing its orders.
 * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

If a bot stops participating due to a crash or timeout, their ants remain on the board, can still collide and battle with other ants, and spawn new ones with food squares. Their ants just do not make any future moves and opponents are not explicitly told those ants owner are no longer participating.

If a bot crashes or times out on a given turn then none of the moves received from that bot will be executed for that turn, nor will it receive any points for that turn. 

## Endgame Conditions

Any of the following conditions will cause the game to end:

 * The turn limit is reached.
 * No more than one of the players is still participating in the game.
 
## Scoring
You get one point for every ant spawned, including any ants you have on the first turn. Each dying ant is worth one point. At the end of each turn, each ant that died distributes an equal proportion of these points to each of the enemy ants within the attack radius, including other dying ants, which are then given to the ants owner.

If an ant belonging to a bot that is no longer participating in the game contributes to the death of an enemy ant, that ant is assigned its fair share of points, but those points are not passed to its owner, they disappear from the game. If two friend ants collide with no enemy ants in range, those points also disappear from the game.

If the game ends before the maximum number of turns are reached, the last surviving bot gets a food bonus, which consists of the number of food squares currently on the map, the number of food squares that would have spawned in the remaining turns and the number of enemy ants left on the map from a bot that is no longer participating.

At the end of the game, each player is ranked based off the final scores, with a tie resulting in each player having the same ranking. The difference in scores is not reflected in the general ranking of bots, only your relative position for each game.

## More Information

If you have a question about the game mechanics, you may ask in the [forums](http://ai-contest.com/forum/), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [source code](https://github.com/aichallenge/aichallenge).