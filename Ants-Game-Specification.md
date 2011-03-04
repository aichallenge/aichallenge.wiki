Detailed description of the mechanics for Ants.

# Overview
Ants is an n-player simultaneous game where each player controls a set of ants on a rectangular grid with the edges wrapped and a fog of war. The objective is to have the highest score at the end of the game, which is achieved by killing the most enemy ants and trying to be the last remaining colony.

Each turn the players are allowed to move any number of their ants either north, east, south or west.  Enemy ants that land too close are automatically engaged in battle, and a food square with ants close enough after battle will either spawn into an ant or disappear, depending on whether there is a conflict.

A players bot is a program written in a language of their choice that communicates with the game engine via standard input and output channels.

In order to ensure that people are able to see how well their bot performs relative to the other people who decide to participate in the contest, we encourage people not to share code that specifically implements anything related to the moves a bot would make until final submissions are closed. 

It is still alright, in fact highly encouraged, for people to share strategy ideas and general tools that people can use, both to improve their bot or enable easier development and debugging.

# Maps
A map consists of a rectangular grid. Each square can be land, water, food, a live ant or a dead ant. The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming water doesn't block your path.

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

# Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no further restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

# Bot Input
**Parameter Information:**  
At the start of a game, each bot is passed general parameters about the game, this begins with "turn 0" on its own line. Parameter will then be passed on separate lines with the following format:
    type value

All values are integers and the possible parameter types are:
    "loadtime"       # in milliseconds
    "turntime"       # in milliseconds
    "rows"           # number of rows in the map
    "cols"           # number of columns in the map
    "turns"          # maximum number of turns in the game
    "viewradius2"    # view radius squared
    "attackradius2"  # battle radius squared
    "spawnradius2"   # spawn radius squared

Once all parameters have been passed you will receive "ready" on a separate line, at which point you are free to set up for as long as the loadtime specifies. Once you have finished setting up, you are to output "go" on its own line.

**Turn Information:**  
Each following turn begins with one of the following lines:
    turn turnNo
    end

"end" indicates that the game is over, the winner of the game will receive state information for the final state of the game.

If the game is over, bots will then receive two lines giving the number of players and scores in the following format:
    players noPlayers
    scores p1Score ... pnScore

You are then passed information about the squares you can currently see with the following format:
    f row col                            # food square
    w row col                            # water square
    a row col owner                      # live ant square
    d row col owner                      # dead ant

The end of input for a turn is indicated by receiving "go" on its own line.

Information about a water square will only be sent the first turn in which it is visible by one of your live ants. You will be passed information for live ants and food squares every turn they are within sight of one of your currently live ants. 

Information is given for ants that died during the battle resolution of the previous turn if it is in a square currently visible by one of your live ants. These squares are merely for your information if you wish to use them, they can otherwise be thought of as land and moved into that turn.

**Sample Input:**  
Below is sample input for player 'a' in the above game:
    turn 0
    loadtime 2000  
    turntime 2000  
    rows 20  
    cols 20  
    turns 500  
    viewradius2 93  
    attackradius2 6  
    spawnradius2 6  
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
    scores 1 0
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
    scores 1 0
    go

# Bot Output
Once the bot has been passed the parameters at the start of the game and it has finished setting up, it is to output "go" on its own line to the engine.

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

# Distance
Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations \(a\) and \(b\), this can be calculated as follows:
 
\[ dr = min(abs(a.row-b.row), \text{ rows}-abs(a.row-b.row)) \]
\[ dc = min(abs(a.col-b.col), \text{ cols}-abs(a.col-b.col)) \]
\[ distance(a, b) = \sqrt{{dr}^2 + {dc}^2} \]

Two locations \(a\) and \(b\) are considered to be within a distance of \(r\) if \(distance(a, b) \leq r\).

# Fog of War
Each bot is passed a parameter at the start of the game indicating the square of each ants visibility, which is how far each ant can see around them. At the moment this is set at 96, giving a view radius of approximately 9.8. 

Each turn you are only given current information for the squares that your live ants can currently see, every other square is marked as unseen with '?'.

# Water Blocking
Only movement is blocked by water. Ants can see, battle and spawn over water. If a bot issues a move for an ant onto water, it is considered an invalid move and therefore ignored.

# Turns
Once each of the bots has indicated it has finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from the players.
3. Update the game state.
4. Check for endgame conditions.

There is a specified maximum turn limit. At the time of this writing, the maximum is undecided, but will be available when it is. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above steps. They are performed up to the maximum number of turns times and then the game stops. 

# Game State Update
After receiving complete lists of commands from the players, the engine then updates the game state, advancing the game to the next turn. This happens in four phases: movement, collision resolution, battle resolution, and spawn resolution.

If a bot issues an invalid move, it is just ignored. Attempting to walk an ant onto water is considered to be an invalid move.

## Collision Resolution
If more than one ant is in a square once all moves have been made, each of these ants automatically dies. No points are assigned for these deaths and you wont see information about these dead ants.

## Battle Resolution
If there are opponent ants within the attack radius of an ant, the ants automatically engage in a battle, even over water. The attack radius is currently set at \(\small \sqrt{6}\). The process for checking which ants live or die is outlined below:

**Battle Option 1:**
First count up how many enemies each ant has around them within the battle radius. An ant dies if it has at least as many enemies in range as any of those enemies in range have.

If it helps to make that any clearer, let \(enemies(x)\) be the set of enemies within the battle radius for ant \(x\). An ant \(a\) dies from battle if \( \exists b \in enemies(a) \text{ } st \text{ } enemies(b).size \leq enemies(a).size \).

**Battle Option 2:**
Iteratively remove the closest enemy ants that are within the battle radius from each other until no enemy ants remain within range of each other.

## Spawn Resolution
If a food square has ants from more than one player within the spawn radius of it, it disappears. If a food square has ants from a single player within the spawn radius of it, the food square spawns into an ant for that player. The spawn radius is currently set at \(\small \sqrt{6}\).

# Endbot Conditions

Any of the following conditions will cause a player to finish participating in a game:

 * The player has no live ants left remaining on the map.
 * The bot crashed.
 * The bot exceeded the time limit without completing its orders.
 * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

If a player stops participating due to a crash or timeout, their ants remain on the board, can still collide and battle with other ants, and spawn new ones with food squares. Their ants just don't make any future moves and opponents aren't explicitly told those ants are no longer moving.

# Endgame Conditions

Any of the following conditions will cause the game to end:

 * The turn limit is reached.
 * No more than one of the players is still participating in the game.
 
# Scoring
Each ant is worth an equal number of points. When an ant is dying from a battle, all enemy ants within the attack radius of that ant get an equal proportion of these points, which are then given to the ants owner.

If an ant belonging to a bot that is no longer participating in the game contributes to the death of an enemy ant, that ant is assigned its fair share of points, but those points aren't passed to its owner, they disappear from the game.

If the game ends before the maximum number of turns are reached, the last surviving bots gets an equal proportion of a food bonus, which consists of all food squares currently on the map as well as all food squares that would have spawned in the remaining turns.

At the end of the game, each player is ranked based off the final scores, with a tie resulting in each player having the same ranking. The difference in scores is not reflected in the general ranking of bots, only your relative position for each game.

# Visualizer Input

The start of the game will consist of the version and parameter information as follows:

    V version  

    turn 0
    type value   
    ...
    m [.%*abc] #char map giving information about the map  
    go

All parameter values are integers and the possible parameter types are:
    "players"        # number of players
    "rows"           # number of rows in the map
    "cols"           # number of columns in the map
    "viewradius2"    # view radius squared
    "attackradius2"  # battle radius squared
    "spawnradius2"   # spawn radius squared
    "antvalue"       # points for a dying ant


Each following turn begins by indicating which turn it is, or just a single line "end" indicating the following lines contain information for the final state of the game:
    turn turnNo

Followed by lines of information about the current state with the following format:
    f row col                            # food square
    a row col owner                      # live ant square
    d row col owner                      # dead ant


**Sameple Input:**  
    V 1  

    turn 0
    players 2  
    rows 10  
    cols 10  
    viewradius 93  
    attackradius 6  
    spawnradius 6  
    m ..........  
    m a..b......  
    m ..........  
    m ..........  
    m aaa.......  
    m ..........  
    m ...a.*....  
    m ..........  
    m ..........  
    m ..........  
    
    turn 1
    #will do this later
    


# More Information

If you have a question about the game mechanics, you may ask in the [forums](http://ai-contest.com/forum/), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [source code](https://github.com/aichallenge/aichallenge).