## Formats in use

There are two formats the engine can write. The first format is a streaming format that outputs data turn by turn. It is about ten times larger, but can be used to view games in progress (see 'Streaming format' below). The other format is used to store replays on the disk (see 'Storage format' below).

### Storage format

Replays you can download from servers are likely the storage format which is replay data and meta data in JavaScript object notation (JSON). Here is an example file (with the replay data truncated):

    {
        "challenge": "ants",
        "date": "11-11-1111",
        "playernames": ["amstan", "a1k0n", "mega1"],
        "playerstatus": ["timeout", "crash", "Some other message"],
        "submitids": [6, 3, 7],
        "user_ids": [94, 813, 39],
        "user_url": "http://ai-contest.com/profile.php?user_id=~",
        "game_id": "12345",
        "game_url": "http://ai-contest.com/ants/visualizer.php?game_id=~",
        "replayformat": "json",
        "replaydata": {
            "revision": 2,
            "players": 3,
            "turns": 200,
            <...>
        }
    }

### Meta data

This format was designed to be future proof, so it contains additional information to distinguish it from other replays as well as meta data

 * *challenge* is the name of the challenge or game that this replay is for. If it doesn't read "ants" you don't need to parse anything else.
 * *replayformat* for ants should be "json"
 * *replaydata* is the replay in the format set by "replayformat". As only "json" is in use, the replay data will automatically be parsed by your JSON library of choice.
 * *user_url* and *user_ids* can be used to get a link to each user's page on the respective server. The ~ is replaced by the id.
 * *game_url* and *game_id* can be used to find the original game.
 * *playerstatus* explains what happened to a player after its last turn. The status could be any string with spaces, but the following predefined strings should be used it appropriate: 'timeout' (could be displayed as '... did not respond in time' or '... timed out') = the bot did not respond in time and was disqualified, 'crash' = the bot program crashed, 'eliminated' = no ants survived. 'survived' = the bot survived to the end of the game. Other status messages could also be used and must be displayed literally. E.g.: 'The bot tried to install a root kit'.
 * *submitids* Each ant bot code submitted to the contest is assigned a unique id. For reference this can be included in the metadata. In case player's submissions are made available after the contest, the id from a downloaded replay can be used to find the code.
 * *playercolors \<array of html color codes\>* The replay file can set player colors in html notation. This is either #rrggbb or #rgb where r, g and b are upper- or lowercase hexadecimal digits. A visualizer must be prepared to select default colors for the players if the replay lacks them. An example can be found here [[http://martin.ankerl.com/2009/12/09/how-to-create-random-colors-programmatically/]]
same color.
 * *antvalue \<bounty\>* The score value for a dying ant.

A visualizer is required to understand and check the "challenge" key, then check the "replayformat" and finally read the "replaydata". The other keys are optional information.

### Replay data

The "replaydata" field is an object made up of a list of all ants in the game, the map, the scores for each player and turn and some game settings.

 * *revision 2* The revision of this specification that was used to generate the replay.
 * *players \<number\>* This sets up the number of players in the replay. It can be anywhere from 1 to 26.
 * *loadtime \<time in ms\>* This time was given to the bot executables to load up before the match started.
 * *turntime \<time in ms\>* This time was given to the bot for each turn.
 * *turns \<number\>* The turn limit that was set for the match, which may have ended earlier.
 * *viewradius2 \<number\>* The squared ant view radius.
 * *attackradius2 \<number\>* The squared attack radius.
 * *spawnradius2 \<number\>* The squared spawn radius.
 * *\<parameter name\> \<value\>* Other parameters can have arbitrary names and are meant for an easy extension of the format.
 * *map \<object\>* This object contains the map.
  * *rows \<number\>* The number of rows in the map.
  * *cols \<number\>* The number of columns in the map.
  * *data \<array\>* An array of strings, one for each row. Every string in the array must contain as many characters as there are columns. The used characters in maps are: . = land, % = water, * = food. If a player has a starting ant, instead of '.' the map will show a letter from 'a' to 'z' = player 1 to 26. These spawns and the food locations are not authorative for the visualizer, but can be used as a preview in a replay browser application. That said a visualizer should assume all squares to be land if their character is not '%'.
 * *ants \<array\>* An array of all ants in the game. Food and the ant it is eventually converted into is also a single element of this array. Food can be considered an ant which doesn't have an owner yet. There are some cases to be considered: Some food is never converted, some ants are there from the beginning of the game, some ants survive, some food could be removed from the game if the rules allow two enemy ants to come close enough to the food item. Each element of the ants array is itself an array with either 4 elements (food, which is not converted) or 7 elements: *\<row\> \<col\> \<start turn\> \<conversion turn\> \<end turn\> \<player\> \<moves\>* Each object has an initial \<row\> and \<col\> on the map as well as the \<start turn\> in which they first appear on the map. For the \<conversion turn\> and the \<end turn\> there is a special rule that makes parsing easier: The turn number is the total number of turns +1 if the food or ant survives the game. The \<conversion turn\> tells the visualizer when the food is converted into an ant or disappears from the map. The parameter list may end here if the food is not converted to a player (i.e. it disappears or survives the whole game). If the food is converted, the following parameters exist. \<end turn\> is basically the same as \<conversion turn\>. It is either total turns +1 or the turn in which the ant is dead. \<player\> is the 0 based player number and \<moves\> is a string of commands issued by the bot for the ant. Each character is either '-' = do nothing or a move order ('n', 'e', 's', 'w') for a turn starting with \<conversion turn\>. Note: For ants that are there from the beginning of the game both \<start turn\> and <\conversion turn\> are 0!
 * *scores \<array\>* There will be exactly as elements in this array as there are *players*. The first element is for player 1, the second for player 2 and so on. Each element is an array of floating point score values, where each value represents the player's score for the start of a turn. If a player crashed before completing its first turn there will be one score entry (usually 0). If a player survived a 200 turns game, there will be 201 values including the end game score. A reason why a certain player did not make it to the end may be given in the meta data.
 * *bonus \<array\>* An optional field that holds the "food bonus" value for each player. Any number which is not 0 is added to the score after the last turn in the game.

### Streaming format

The streaming format can be used to visualize games in progress. It produces a lot more data than the storage format, but has the benefit of being turn based. That means that each turn can be visualized as soon as the engine completed it.
Details of the format follow...