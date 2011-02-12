Detailed description of the mechanics for Ants.

# Overview
Ants is an n-player simultaneous game where each player controls a set of ants on a discrete grid with a fog of war. The objective is to have the highest score at the end of the game, which consists of killing the most ants and trying to be the last remaining colony.

Each turn the players are allowed to move any number of their ants either north, east, south or west.  Enemy ants that land too close are automatically engaged in battle, and a food square with ants close enough after battle will either spawn into an ant or disappear, depending on whether there is a conflict.

# Map
A map consists of a rectangular grid. Each square can be land, water, food, a live ant, a dead ant or unseeable. The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming no walls block your path.
  

# Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no further restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

# Bot Input
At the start of the game there is a "turn 0" where each bot is passed general parameters about the game, then given time for different languages to set up and bots to allocate memory. Each parameter will be passed on a separate line with the following format:

P type value

All values are integers and the possible parameter types are:

    "loadtime": in milliseconds
    "turntime": in milliseconds
    "width": of map
    "height": of map
    "turns": max turns in the game
    "viewradius2": interpreted as sqrt(value)
    "attackradius2": interpreted as sqrt(value)
    "birthradius2": interpreted as sqrt(value)

Once all parameters have been passed you will receive "ready" on a separate line, at which point you are free to set up.

Each following turn you will either receive a line indicating the game has ended or information about the map in the following format:

    M [.%*?abcABC]
    end players p1Score ... pnScore

Each line of type 'M' represents one row of the map, passed in order, with the squares being represented in the following format:

 * Land - '.'
 * Water - '%'
 * Food - '*'
 * Live Ant - 'a' or ... or 'z'
 * Dead Ant - 'A' or ... or 'Z'
 * Unknown - '?'

The end of input for a turn is indicated by receiving "go" on a separate line.

**Sample Input:**

    P loadtime 2000  
    P turntime 2000  
    P width 20  
    P height 20  
    P turns 1000  
    P viewradius2 96  
    P attackradius2 5  
    P birthradius2 1  
    ready  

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
    M ????????????????????
    go  

    end 2 0 0

# Bot Output
Each bot may move any number of their ants each turn, each move should be on a separate line with the following format:

    O x y direction

Grid indexes start from zero and directions are to be passed as either 'N', 'E', 'S' or 'W'. At the end of each turn, including "turn 0", bots are to output "go" to indicate to the engine that they have finished issuing moves. Below is sample output from player a in the above game.

    go  
    O 9 9 N  
    go  

# Battle Resolution
Option 1:

For each ant, count up the number of enemy ants within the fight radius. A given ant lives if it has less enemies in range than any of those enemies in range have.

Option 2:
Iteratively remove the closest enemy ants that are within the attack radius from each other until no enemy ants remain within range of each other.

# Scoring
A bot gets a point for every enemy ant they kill. 

Kill Option 1:
Each ant is assigned an equal number of points for its death, say 840. Each enemy ant, including dying ones, within the attack radius of a dying ant gets an equal share of 

Kill Option 2:
This involves having at least one of your ants within the attack radius of the dying ant, it doesn't matter if your ant is also dying that turn.

If the game ends before the maximum number of turns are reached, the last surviving bot gets a food bonus, which consists of all food squares currently on the map as well as all food squares that would have spawned in the remaining turns.

# File Format




# Turns

Once each of the bots has indicated they have finished setting up, the game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from the players.
3. Update the game state.
4. Check for endgame conditions.

There is an unspecified maximum turn limit. At the time of this writing, the maximum is 200 turns, but this may change. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above four steps. They are performed up to 200 times and then the game stops. This means that the players receive the game state up to 200 times and send sets of orders up to 200 times.





# Game State Update


# Endgame Conditions

The following conditions will cause the game to end:

  * The turn limit is reached.
  * No more than one of the players has any ants left.

  * A bot sends invalid data and forfeits the game.
  * A bot crashes and forfeits the game.
  * A bot exceeds the time limit without completing its orders (it never sends a line that says "`go`"). 
  * A bot attempts to do something that the tournament manager deems a security issue and is disqualified.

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
    "attackradius": interpreted as sqrt(value)
    "birthradius": interpreted as sqrt(value)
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

Sameple Input:   (vision radius is actually 4 and attack radius 2)  
    V 1  
    P players 2  
    P width 10  
    P height 10  
    P viewradius 16  
    P fightradius 4  
    P birthradius 1  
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