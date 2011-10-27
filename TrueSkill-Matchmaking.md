## Existing

1.  reduce bots to set of active submissions
    * this includes all of the active, latest, successful submissions by everyone
    * during finals, this will include the top X submissions, where X will be a number that is reduced over time, including the inactive submissions
2.  pick the bot that hasn't played in the longest time as the seed, based on user_id, new submission don't change the order
3.  add bot to selected opponents list
4.  pick the number of players for the match that the seed has played in the least
5.  pick a random number (X) to be used as the difference in rank, from a pareto distribution, ( 5 / rand() * 0.65 )
    *   80% of the time it should be within 16 ranks
    *   this pulls in some unlikely matches every once in a while
6.  pick the closest bots in match quality, up to X bot from the random number picked
    * this excludes players currently in this matchup or any current matchup
    * this also excludes any bot with more games in the last 24 hours than the (average * 1.1 + 1) to help keep the game counts even
    * this includes all of the latest, successful submisions by everyone
7.  order by:
    1.  least times that played with selected oppoenents, in last 24 hours
        *   this ensure that all close opponent matchups occur before starting to pull in the unlikely matchups at the end of the pareto distribution
    2.  least times that played in any game, in last 24 hours
        *   this will keep the game count even
    3.  trueskill matchup quality
        *   this will provide the highest trueskill updates
8.  pick the first entry in this ordered list as the next opponent
9.  repeat at step 5 until enough opponents are found
10. pick the map that has been played the least by all opponents
11. randomly place each opponent in a position
    * (this used to be more complicated with asymmetric maps)
12. activate matchup

## Original Idea (outdated)

(This section documents [[commit bf5d|https://github.com/stephen-smith/aichallenge/commit/bf5decb67436f87dc9ad696af9d88250ee4bf24a]] which is referenced in [[Pull Request 18|https://github.com/aichallenge/aichallenge/pull/18]].)

1. Pick a seed user.
    1. If there is a submission that is "latest" and has not played a game, use one of them at "random".
    1. Otherwise, use one of the players that was in the first recorded game.  (??? If so, **BUG**!)
    1. If there is at least one user, this always chooses some seed.
1. Pick the number of players to match
    1. Take the LFU number of players based on all matches the seed user has been in.  In case of ties, take the LRU one out of the ties.  Given the granularity of the time stamp, there should be no ties, but if there are pick one of the ties at "random".
    1. Could possibly choose more players than we have active users/submissions.
    1. If there is at least one map, this always chooses some number of players.
1. Pick the map on which to play the match.
    1. Take the LFU map of the already chosen number of players based on all matches the seed user has participated in.  In case of ties, take the LRU one out of the ties.  Given the granularity of the time stamp, there should be no times, but if there are pick one of the ties at "random".
    1. Could possibly choose a map that will can't fill if there are not enough active users/submissions.
    1. If there is at least one map with that number of players, the always chooses some map.
1. Fill out the map by picking additional users 1 at a time:
    1. Exclude users that have played on a map with this number of players in their last Y (tunable; 1 in example) matches.
    1. Exclude users that have played on a this map in the last Z (tunable; 1 in example) matches.
    1. Exclude any user already added to the match and users that have played any user already added to the match in their last X (tunable; 1 in example) matches.
    1. Take the user that has the best TrueSkill™ match with the users already added to the match.
        1. TrueSkill™ gives a match quality between any two users as a number in the range [0, 1].  We take a product of qualities across all users already added to the match paired with users we are considering to also give a number in the range [0,1].  (MySQL lacks a PRODUCT aggregate, so we use an EXP(SUM(LOG(x))) construction instead.
        1. Have to work around a MySQL limitation about referring to a temporary table twice in the same query.
    1. Possible *bug* in all of the "last XYZ" queries.  Also, have to work around a MySQL limitation about LIMIT in subqueries.
    1. Many "hard" exclusions could possibly result in being unable to produce a suitable next player.  When this happens a severe error (Attempt to index NoneType) occurs.

## Possible Future Idea (outdated)

Motivations:  Mostly documented above.  This strategy also eschews hard exclusions in favor of negative weighting to allow the sorting done by the RDBMS to handle what were previously failure cases.

1. Pick a seed user.
    1. Eliminate users without a submission.
    1. If there is a user that has not played, take one of them based on longest time since account creation (user_id).
    1. Otherwise, take the user that played least recently (game_id).
    ### Proposed SQL
```mysql
SELECT u.user_id AS seed_user_id
FROM user AS u
     JOIN submission AS s
       ON u.user_id = s.user_id
     LEFT JOIN game_player AS gp
            ON s.submission_id = gp.submission_id
GROUP BY seed_user_id
ORDER BY CASE WHEN MAX(gp.game_id) IS NULL THEN 1 ELSE 2 END ASC,
         MAX(gp.game_id) ASC, u.user_id ASC
LIMIT 1
;
```

    When the case is 1, MAX(gp.game_id) is always NULL, so we get the lowest user_id.

    When the case is 2, MAX(gp.game_id) gives the most recent game the user was in, so we get the least recent game.  It is possible that two players from that game have both not played since (super-rare), we break ties with lowest user id.  (Seems mildly unfair, might need to consider last time a player was the seed.)

1. Pick the number of players for the match.
    1. Eliminate numbers of players greater than the number of users with an active submission.
    1. If there is a number of players that the seed player has not participated in, take one of those.  (We use the number of players for the first map where the user hasn't participated in that number of players.)
    1. If there is a number of players that the seed player has not yet seeded, take one of those based on the longest time since the seed player participated in them.
    1. Take should be number of players that the seed player participated in the longest time ago.
    1. As long as there are enough users to populate at least one map, this always chooses some number of players.
    ### Proposed SQL
```mysql
SELECT m.players as best_player_count
FROM map AS m
     LEFT JOIN (SELECT g.map_id AS map_id,
                       gp.user_id AS user_id,
                       g.seed_id AS seed_id,
                       g.game_id AS game_id
                FROM game AS g
                     JOIN game_player AS gp
                       ON g.game_id = gp.game_id
                WHERE gp.user_id = %(seed_user_id)s
                ) AS j1
            ON m.map_id = j1.map_id
WHERE m.players <= (SELECT COUNT(DISTINCT u.user_id)
                    FROM user AS u
                         JOIN submission AS s
                         ON u.user_id = s.user_id
                   )
GROUP BY best_player_count
ORDER BY CASE
          WHEN COUNT(j1.user_id) = 0 THEN 1
          WHEN COUNT(CASE
                      WHEN j1.seed_id = j1.user_id
                      THEN j1.user_id
                     END) = 0
               THEN 2
          ELSE 3
         END ASC,
         MAX(j1.game_id) ASC, MIN(m.map_id) ASC
LIMIT 1
;
```

    When the case is 1, MAX(j1.game_id) is NULL, so we use the number of players from the first map.

    When the case is 2 or 3, MAX(j1.game_id) gives the most recent time that number of players was used, so we get the one played the longest time ago.

1. Pick a map that the player has played as seed the least often (LFU), starting with the lowest priority maps.  Attempt to rotate their position if the map has been played before.
1. Fill out the map by picking additional users 1 at a time:
    1. *Never* include a user in a match twice.
    1. If any submissions in the match so far have no played games when possible choose a submission that has played previously.
    1. If there are any users that have played none of the existing players in the match, choose one of them based on TrueSkill™ matchmaking on their latest submission.  This attempts to make the competition graph connected.
    1. Otherwise if there are any users that have not player on a map with this many players, choose one of them based on TrueSkill™ matchmaking on their latest submission.  3+ player matches look to be a big part of this competition, so this exposes users to them quickly.
    1. Otherwise if there are any users that have not played on this map, choose one of them based on TrueSkill™ matchmaking on their latest submission.  This attempts to make sure each user plays every map.
    1. Otherwise if there are any users that have not played on this position in the chosen map, choose one of them based on TrueSkill™ matchmaking.  This attempts to make sure each user plays every position on every map.
    1. Otherwise, choose simply on TrueSkill™ matchmaking on latest submissions.  Once we have good coverage of the competition graph, TrueSkill™ matchmaking is one of the best methods to drive down any remaining uncertainty about the submission's ranking.
    1. This always finds a match unless there are fewer users/submissions than are needed to fill out the map.

The entire process should be able to be written with SQL.  TrueSkill™ matchmaking can easily be done in SQL based on the various competitors μ, σ, and a fixed β (tunable; 8.333 in example).