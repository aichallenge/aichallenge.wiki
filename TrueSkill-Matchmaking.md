## Existing

## Future

1. Pick a seed player.
    1. This should be the active player that was picked as a seed the longest time ago.  Based on submission id, but there will be a cool down period of 10 minutes based on user_id. (So long as we seed by player not submission the delay for resubmission should just be the time taken for the initial compilation/testing - janzert)
    2. If the latest submission has had an invalid game, don't pick the submission.  Mark the submission invalid.  It will be taken out of the rotation.  Also don't penalize the next submission with the cool down period. (not sure what an invalid game is, but I'd rather not go back to disabling submissions for crashing, this didn't work well at all during the tron contest - janzert)
1. Pick the number of players for the match.  This should be number that the seed player participated in the longest time ago.  It should also be less than then number of 
1. Pick a map that the player has played as seed the least often, starting with the lowest priority maps.  Attempt to rotate their position if the map has been played before.
    * If we go with straight LFU: When/if new maps are added later in the contest, they will be played exclusively until they've had just as many games as the original maps.  Priority takes over after the counts equalize.
    * If we go with straight LRU: New maps will be played approximately once when they are added and maps will be played is a roughly round-robin fashion.  Priority will mean very little.
    * In both cases, map priority doesn't mean a whole lot.
1. Fill out the map by picking additional users 1 at a time:
    1. *Never* include a user in a match twice.
    1. If there are any users that have played none of the existing players in the match, choose one of them based on TrueSkill™ matchmaking.  This attempts to make the competition graph connected.
    1. Otherwise if there are any users that have not player on a map with this many players, choose one of them based on TrueSkill™ matchmaking.  3+ player matches look to be a big part of this competition, so this exposes users to them quickly.
    1. Otherwise if there are any users that have not played on this map, choose one of them based on TrueSkill™ matchmaking.  This attempts to make sure each user plays every map.
    1. Otherwise if there are any users that have not played on this position in the chosen map, choose one of them based on TrueSkill™ matchmaking.  This attempts to make sure each user plays every position on every map.
    1. Otherwise, choose simply on TrueSkill™ matchmaking.  Once we have good coverage of the competition graph, TrueSkill™ matchmaking is one of the best methods to drive down any remaining uncertainty about the submission's ranking.
    1. This always finds a match unless there are fewer users/submissions than are needed to fill out the map.

The entire process should be able to be written with SQL.  TrueSkill™ matchmaking can easily be done in SQL based on the various competitors μ, σ, and a fixed β.