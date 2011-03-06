1. Pick a seed player.  This should be the active player that was picked as a seed the longest time ago.
2. Pick the number of players for the match.  This should be number that the seed player participated in the longest time ago.
3. Pick a map that the player has played the least often, starting with the lowest priority maps.  Attempt to rotate their position if the map has been played before.
4. Pick match players 1 at a time by finding a pool of players, then matching with TrueSkill.
    1. Don't pick a player that was in a match in the last X game with the seed player and other matched players.
    2. Don't pick a player that has played in a game with N players in the last Y games.
    3. Don't pick a player that has played in a game with the choosen map in the last Z games.
    4. Attempt to rotate their position if they have played the map before.
5. ...
6. Profit