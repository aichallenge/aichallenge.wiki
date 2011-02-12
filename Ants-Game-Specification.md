Detailed description of the mechanics for Ants.

# Overview
Ants is an n-player simultaneous game where each player controls a set of ants on a discrete grid with a fog of war. The objective is to eliminate the other colonies from the game, which is achieved by increasing the size of your colony and killing off ants from the other colonies.

Each turn the players are allowed to move any number of their ants either north, east, south or west.  Enemy ants that land too close are automatically engaged in battle, and a food square with ants close enough after battle will either spawn into an ant or disappear, depending on whether their is a conflict.

# Map
A map consists of a rectangular grid. Each square can be one of the following things:

  * Unknown - '?'
  * Land - '.'
  * Water - '%'
  * Food - '*'
  * Live Ant - 'a' or ... or 'z'
  * Dead Ant - 'A' or ... or 'Z'

The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming no walls block your path.
  

# Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no further restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

# Bot Input
At the start of the game there is a "turn 0" where each bot is passed general parameters about the game, then given time for different languages to set up and bots to allocate memory. Each parameter will be passed on a separate line with the following format:

P type value

All values are integers and the possible parameter types are:
 * "version": of turn input
 * "width": of map
 * "height": of map
 * "turns"
 * "turntime": in milliseconds
 * "loadtime": in milliseconds
 * "viewradius": interpreted as sqrt(value)
 * "attackradius": interpreted as sqrt(value)
 * "birthradius": interpreted as sqrt(value)

version 1:



version 2:

# Bot Output
Each bot may move any number of their ants each turn, each move should be on a separate line with the following format:

M x y direction

Directions are to be passed as either 'N', 'E', 'S' or 'W'. At the end of each turn, including "turn 0", bots are to output "go" to indicate to the engine that they have finished issuing moves.

# Battle Resolution
Option 1:

For each ant, count up the number of enemy ants within the fight radius. A given ant lives if it has less enemies in range than any of those enemies in range have.

Option 2:
Iteratively remove the closest enemy ants that are within the attack radius from each other until no enemy ants remain within range of each other.

# Scoring
A bot gets a point for every enemy ant they kill. This involves having at least one of your ants within the attack radius of the dying ant, it doesn't matter if your ant is also dying that turn.

If the game ends before the maximum number of turns are reached, the last surviving bot gets a food bonus, which consists of all food squares currently on the map as well as all food squares that would have spawned in the remaining turns.

# File Format




# Turns

The game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from both players.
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

# More Information

If you have a question about the game mechanics, you may ask in the [http://ai-contest.com/forum/](forums), in the #aichallenge IRC channel on Freenode, or go straight to the contest's [https://github.com/amstan/aichallenge](source code).