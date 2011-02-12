Detailed description of the mechanics for Ants.

# Overview
Ants is an n-player simultaneous game where each player controls a set of ants on a discrete grid with a fog of war. Each turn the players are allowed to move any number of their ants either north, east, south or west. Enemy ants that land too close are automatically engaged in battle, and a food square with an ant near it after battles are resolved is spawned into an ant for that player.

The objective is to eliminate the other colonies from the game, which is achieved by increasing the size of your colony and killing off ants from the other colonies.

# Map
A map consists of a rectangular grid. Each square can be one of the following things:

  * Unknown - '?'
  * Land - '.'
  * Water - '%'
  * Food - '*'
  * An Ant - 'a' or ... or 'z'

The edges of the map are wrapped, meaning if you walk off the top of the map, you will appear at the bottom, or if you walk off the right, you will appear on the left, assuming no walls block your path.
  

# Map Generator
Maps are generated randomly using a program which is designed to try and result in interesting games while not allowing for people to hard code strategies.

There are currently no restrictions on what form the map generator for the final contest will take, more information will be made available as it is known.

# Bot Input


# Bot Output

# Battle Resolution

# Scoring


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