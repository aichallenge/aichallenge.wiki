Detailed description of the mechanics for Ants.

# Overview



# The Map



# Ants


# File Format




# Turns

The game engine performs the following steps repeatedly:

1. Send the game state to the players.
2. Receive orders from both players.
3. Update the game state.
4. Check for endgame conditions.

There is an unspecified maximum turn limit. At the time of this writing, the maximum is 200 turns, but this may change. The intent is to have this number nailed down later in the contest period.

A *turn* is defined as the above four steps. They are performed up to 200 times and then the game stops. This means that the players receive the game state up to 200 times and send sets of orders up to 200 times.

# Bot Input


# Bot Output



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