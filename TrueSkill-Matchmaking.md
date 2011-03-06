1. Pick a seed player.
    1. This should be the active player that was picked as a seed the longest time ago.  Based on submission id, but there will be a cool down period of 10 minutes based on user_id. (So long as we seed by player not submission the delay for resubmission should just be the time taken for the initial compilation/testing - janzert)
    2. If the latest submission has had an invalid game, don't pick the submission.  Mark the submission invalid.  It will be taken out of the rotation.  Also don't penalize the next submission with the cool down period. (not sure what an invalid game is, but I'd rather not go back to disabling submissions for crashing, this didn't work well at all during the tron contest - janzert)
2. Pick the number of players for the match.  This should be number that the seed player participated in the longest time ago.
3. Pick a map that the player has played the least often, starting with the lowest priority maps.  Attempt to rotate their position if the map has been played before.
4. Pick match players 1 at a time by finding a pool of players, then matching with TrueSkill.
    1. Don't pick a player that was in a match in the last X game with the seed player and other matched players.
    2. Don't pick a player that has played in a game with N players in the last Y games.
    3. Don't pick a player that has played in a game with the choosen map in the last Z games.
    4. Attempt to rotate their position if they have played the map before.
5. If the number of players for the match can't be fulfilled, choose a new map with the number of players that was chosen.  If no extra players where found, start over and pick from all players with no constraints.

The entire process should be able to be written with sql, except for pulling players and testing with TrueSkill.