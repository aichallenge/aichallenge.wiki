#Ants Problem Description

The objective is to create a computer program that plays the game of Ants as intelligently as possible. It is recommended that you use one of the starter packages as a starting point. If you are looking to get up and running as quickly as possible, check out the Five Minute Quickstart Guide. For more details about Ants beyond this introductory document, see the Ants Specification.

Ants is a multi-player strategy game set on a plot of dirt with water. The objective is to destroy the most enemy ant hills, by gathering food to spawn more ants and seek out your opponents.

    # [ false, false, 600, 100, {}, "example_games/1.replay" ]

The game is turn-based. The map is a grid that wraps around at the edges (a torus). Your bot is a program that inputs information about squares it can currently see and outputs orders to move its ants around the board. 

Each ant can see only the squares around it, so you will not start with a full view of the map.  Each turn you will be given the following information for all squares that are visible to your ants:

* a list of water squares, that have not been seen before
* a list of land squares, that have not been seen before
* a list of ants, including the owner
* a list of food
* a list of hills, including the owner
* a list of dead ants, including the owner

Your player id is always 0.  The enemies id's start at 1 and count up in the order that you discover them.

Your bot can issue up to one order for each ant during a turn. Each order specifies an ant's location and the direction to move it: North, South, East or West. Once the order is executed, ants move one square in the given direction.

The game ends when only one active player has ants, or only one player's ant hills remain, or if the game goes past a certain number of turns.  (The game can also be cut short if no progress is being made by any bot, or if the rank of bots will not change.  See our cutoff rules.)