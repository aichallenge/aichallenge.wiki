Detailed description of the mechanics for Ants.

# Overview
Ants is an n-player simultaneous game where each player controls a set of ants on a discrete grid with a fog of war. The objective is to have the highest score at the end of the game, which consists of killing the most ants and trying to be the last remaining colony.

Each turn the players are allowed to move any number of their ants either north, east, south or west.  Enemy ants that land too close are automatically engaged in battle, and a food square with ants close enough after battle will either spawn into an ant or disappear, depending on whether there is a conflict.

A players bot is a program written in a language of their choice that communicates with the game engine via standard input and output channels.

# Maps
A map consists of a rectangular grid. Each square can be land, water, food, a live ant, a dead ant or unseeable. The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming no walls block your path.

A map file is just an ordinary text file with the following format:

    width height players
    [.%*abc] 

**Sample Map:**
    20 20 2
    ....................
    ....................
    ....................
    ....................
    ....................
    ....................
    .....*..............
    ......%..b..........
    ....................
    ....................
    .........a..........
    ....................
    ....................
    ....................
    ....................
    ....................
    ....................
    ....................
    ....................
    ....................

# Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no further restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

# Bot Input
**Parameter Information:**  
At the start of a game each bot is passed general parameters about the game, bots are then given time for different languages to set up and to allocate memory. Each parameter will be passed on a separate line with the following format:

P type value

All values are integers and the possible parameter types are:

    "loadtime": in milliseconds
    "turntime": in milliseconds
    "width": of map
    "height": of map
    "turns": max turns in the game
    "viewradius2": view radius squared
    "battleradius2": battle radius squared
    "spawnradius2": spawn radius squared

Once all parameters have been passed you will receive "ready" on a separate line, at which point you are free to set up. Once you have finished setting up, you are to return "go" on its own line.

**Turn Information:**  
Each following turn you will either receive a line indicating the game has ended or multiple lines containing information about the map in the following format:

    M [.%*?abcABC]
    end players p1Score ... pnScore

Each line of type 'M' represents one row of the map, passed in order, with the squares being represented in the following format:

 * Land - '.'
 * Water - '%'
 * Food - '*'
 * Live Ant - 'a' or ... or 'z'
 * Dead Ant - 'A' or ... or 'Z'
 * Unknown - '?'

Information is given for ants that died during the battle resolution of the previous turn if it is in a square currently visible by one of your live ants. These squares are merely for your information if you wish to use them, they can otherwise be thought of as land and moved into that turn.

The end of input for a turn is indicated by receiving "go" on a separate line.

**Sample Input:**

    P loadtime 2000  
    P turntime 2000  
    P width 20  
    P height 20  
    P turns 1000  
    P viewradius2 96  
    P battleradius2 5  
    P spawnradius2 1  
    ready  

    M ????????????????????
    M ??????.......???????
    M ????...........?????
    M ???.............????
    M ??...............???
    M ?.................??
    M ?....*............??
    M ......%..b.........?
    M ...................?
    M ...................?
    M .........a.........?
    M ...................?
    M ...................?
    M ...................?
    M ?.................??
    M ?.................??
    M ??...............???
    M ???.............????
    M ????...........?????
    M ??????.......???????
    go  

    end 2 0 0

# Bot Output
Each bot may move any number of their ants each turn, each move should be on a separate line with the following format:

    O x y direction

Grid indexes start from zero and directions are to be passed as either 'N', 'E', 'S' or 'W'. At the end of each turn, including "turn 0", bots are to output "go" to indicate to the engine that they have finished issuing moves. Below is sample output from player a in the above game.

    go  
    O 9 10 N  
    go  

# Distance
Distances are calculated using the Euclidean metric, which gives the straight line distance between two points. For two locations \(a\) and \(b\), this can be calculated as follows:
 
\[ dx = min(abs(a.x-b.x), \text{ width}-abs(a.x-b.x)) \]
\[ dy = min(abs(a.y-b.y), \text{ height}-abs(a.y-b.y)) \]
\[ distance(a, b) = \sqrt{{dx}^2 + {dy}^2} \]

Two locations \(a\) and \(b\) are considered to be within a distance of \(r\) if \(distance(a, b) \leq r\).

# Turns
Once each of the bots has indicated they have finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from the players.
3. Update the game state.
7. Check for endgame conditions.

There is a specified maximum turn limit. At the time of this writing, the maximum is undecided, but will be available when it is. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above steps. They are performed up to the maximum number of turns times and then the game stops. 

# Game State Update
After receiving complete lists of commands from the players, the engine then updates the game state, advancing the game to the next turn. This happens in four phases: movement, collision resolution, battle resolution, and spawn resolution.

## Collision Resolution
If more than one ant is in a square once all moves have been made, each of these ants automatically dies. No points are assigned for these deaths and you wont see information about these dead ants.

## Battle Resolution
If there are opponent ants within the battle radius of an ant, the ants automatically engage in a battle, even over a water region. The process for resolving such battles is outlined below:

**Battle Option 1:**
For each ant, count up the number of enemy ants within the fight radius. A given ant lives if it has less enemies in range than any of those enemies in range have.

**Battle Option 2:**
Iteratively remove the closest enemy ants that are within the battle radius from each other until no enemy ants remain within range of each other.

## Spawn Resolution
If a food square has ants from more than one player within the spawn radius of it, it disappears. If a food square has ants from a single player within the spawn radius of it, the food square spawns into an ant for that player.

# Scoring
Each ant is worth an equal number of points. When an ant is dying from a battle, all enemy ants within the fighting radius of that ant get an equal proportion of these points, which are then given to the ants owner.

If the game ends before the maximum number of turns are reached, the last surviving bot gets a food bonus, which consists of all food squares currently on the map as well as all food squares that would have spawned in the remaining turns.

At the end of the game each players rank is based off the final scores, with a tie resulting in each player having the same ranking.

# Endbot Conditions

Any of the following conditions will cause a player to finish participating in a game:

* The player has no ants left remaining on the map.
* The bot crashed.
* The bot exceeded the time limit without completing its orders.

If a player stops participating due to a crash or timeout, their ants remain on the board, can still collide and battle with other ants, and spawn new ones with food squares. Their ants just don't make any future moves and opponents aren't explicitly told those ants are no longer moving.

# Endgame Conditions

Any of the following conditions will cause the game to end:

  * The turn limit is reached.
  * No more than one of the players still has ants on the map.
  * None of the players are still participating in the game.
  * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

If a bot issues an invalid command, it is just ignored. Attempting to walk an ant into a wall is considered to be an invalid command.

# Visualizer Input

The start of the game will consist of the version and parameter information as follows:

    V version  
    P type value    
    [.%*abc] #char map giving information about the map  
    go

All parameter values are integers and the possible parameter types are:

    "players": number of players
    "width": of map
    "height": of map
    "viewradius": interpreted as sqrt(value)
    "battleradius": interpreted as sqrt(value)
    "spawnradius": interpreted as sqrt(value)
    "antvalue": points for a dying ant

The rest of the turns have any of the following lines being passed

    W x y direction               #walk ant
    C x y direction[may be blank] #collide ant
    S x y player                  #turn food into ant
    K x y                         #turn ant into land
    D x y                         #turn food into land
    F x y                         #turn land into food

The end of a turn is indicated by one of the following two lines, the second indicates the game has ended.  

    go p1Score ... pnScore           #means process moves/end of turn
    end winner p1score ... pnScore    #winner == 0 for a draw?

*the engine should send the moves to the visualizer that lead to the game ending, otherwise it appears as though the game ended one turn earlier than it did.

Sameple Input:   (vision radius is actually 4 and battle radius 2)  
    V 1  
    P players 2  
    P width 10  
    P height 10  
    P viewradius 16  
    P battleradius 4  
    P spawnradius 1  
    ..........  
    a..b......  
    ..........  
    ..........  
    aaa.......  
    ..........  
    ...a.*....  
    ..........  
    ..........  
    ..........  
    go

    S 6 6 a  
    go 0 0

    W 0 1 E  
    W 3 1 W  
    K 1 1  
    K 2 1  
    C 0 4 E  
    C 2 4 W  
    C 1 4  
    end 1 5 3


# More Information

If you have a question about the game mechanics, you may ask in the [http://ai-contest.com/forum/](forums), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [https://github.com/amstan/aichallenge](source code).