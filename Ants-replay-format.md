## Versions in use

The engine outputs two raw formats. The first format is a streaming format that outputs data turn by turn. It is about ten times larger, but can be used to view games in progress (see 'Streaming format' below). The other format is used to store replays on the disk (see 'Storage format' below). Replays you can download from servers are likely the storage format wrapped in a JSON object structure together with meta data, such as the player names, game name and replay format. If you are familiar with video editing, it is like a raw video or audio stream embedded in an AVI or MPEG file. Here is an example file (with the replay data truncated):

    {
        "challenge": "ants",
        "date": "11-11-1111",
        "players": ["amstan", "a1k0n", "mega1"],
        "playerstatus": ["timeout", "crash", "Some other message"],
        "submitids": [6, 3, 7],
        "user_ids": [94, 813, 39],
        "user_url": "http://ai-contest.com/profile.php?user_id=~",
        "game_id": "12345",
        "game_url": "http://ai-contest.com/ants/visualizer.php?game_id=~",
        "replayformat": "storage"
        "replaydata": "v ants 1\nplayers 3\nturns 200\n<...>"
    }

This format was designed to be future proof, so it contains additional information to distinguish it from other replays:

 * "challenge" is the name of the challenge or game that this replay is for. If it doesn't read "ants" you don't need to parse anything else.
 * "replayformat" for ants is usually "storage", but the "stream" format is allowed as well.
 * "replaydata" is the replay in the format set by "replayformat". Note that JSON special characters are escaped if you don't use a JSON library to parse the string.
 * "user_url" and "user_ids" can be used to get a link to each user's page on the respective server. The ~ is replaced by the id.
 * "game_url" and "game_id" can be used to find the original game.
 * "playerstatus" explains what happened to a player after its last turn. The status could be any string with spaces, but the following predefined strings should be used it appropriate: 'timeout' (could be displayed as '... did not respond in time' or '... timed out') = the bot did not respond in time and was disqualified, 'crash' = the bot program crashed, 'eliminated' = no ants survived. 'survived' = the bot survived to the end of the game. Other status messages could also be used and must be displayed literally. E.g.: 'The bot tried to install a root kit'.
 * "submitids" - Each ant bot code submitted to the contest is assigned a unique id. For reference this can be included in the metadata. In case player's submissions are made available after the contest, the id from a downloaded replay can be used to find the code.

A visualizer is required to understand and check the "challenge" key, then check the "replayformat" and finally parse the "replaydata". The other keys are optional information.

## Storage format

The replay files are made up of 4 components: a version identifier, parameters, the map and the actual replay data. Comments are allowed on new lines only and start with '#'. To parse a line the following steps must be performed:

1. Trim the line (remove leading and tailing white-space).
2. Ignore the line if it starts with a # and continue at 1. with the next line.
3. Tokenize the line with any number of whitespace as the delimiter.
4. Apply a lowercase conversion on the first token (token[0]) which will always be a keyword.
5. The meaning of the tokens[1..n] depends on the keyword used.

**Basic keywords in order of appearance:**

 * *v ants \<uint version identifier\>* The specification version the file was produced for. This is currently 'v ants 1'. If you write an engine that outputs a different format, document it here, possibly with a reference to the version it is based off. If you write a visualizer and encounter an unknown version you should just exit with a hint to the user. The *v* keyword is followed by number of
 * *players \<uint player count\>* This sets up the number of players in the replay. It can be anywhere from 1 to 26. This keyword is followed by the parameter list.
 * *\<parameter name\> \<value\>* Parameters can have arbitrary names and are meant for an easy extension of the format. There are two rules to it. A parameter keyword (in lowercase) must not match any of the other fixed keywords *v*, *m*, *f* and *a* or be redefined with different value types. They may not contain any space character. For currently defined parameters see below. The visualizer can skip any keyword it does not understand as they are all optional!
 * *m \<map row\>* This defines a map row in ASCII graphics. The length of the first map row a visualizer encounters defines the width of the map. Any subsequent rows must match. The total number of map rows defines the height of the map. The engine writes the map rows after all the parameters are defined. The used characters in maps are: . = land, % = water, * = food. If a player has a starting ant, instead of '.' the map will show a letter from 'a' to 'z' = player 1 to 26. These spawns and the food locations are not authorative for the visualizer, but can be used as a preview in a replay browser application. A visualizer should only use the water information. The map is followed by the list of ants.
 * *a \<row\> \<col\> \<start turn\> \<conversion turn\> \<end turn\> \<player\> \<moves\>* These lines combine food and ants, as all ants except for the start ants emerge from food at the same map location. Each object has an initial \<row\> and \<col\> on the map as well as the \<start turn\> in which they first appear on the map. For the \<conversion turn\> and the \<end turn\> there is a special rule that makes parsing easier: The turn number is the total number of turns +1 if the food or ant survives the game. The \<conversion turn\> tells the visualizer when the food is converted into an ant or disappears from the map. The parameter list may end here if the food is not converted to a player (i.e. it disappears or survives the whole game). If the food is converted, the following parameters exist. \<end turn\> is basically the same as \<conversion turn\>. It is either total turns +1 or the turn in which the ant is dead. \<player\> is the 0 based player number and \<moves\> is a string of commands issued by the bot for the ant. Each character is either '-' = do nothing or a move order ('n', 'e', 's', 'w') for a turn starting with \<conversion turn\>. Note: For ants that are there from the beginning of the game both \<start turn\> and <\conversion turn\> are 0! The ants are followed by the player scores.
 * *s \<score in turn 0\> \<score in turn 1\> \<score in turn 2\> ... \<score after last turn\>* There will be exactly as many *s* lines as there are *players*. The first line is for player 1, the second for player 2 and so on. Each value on the line sets the player's score for the start of a turn. If a player crashed before completing its first turn there will be one score entry (usually 0). If a player survived a 200 turns game, there will be 201 values including the end game score. A reason why a certain player did not make it to the end may be given in the parameter list (see below). The scores are the only values that must be parsed as floating point numbers. An engine may output them in any precision, but should avoid a high number of digits to keep the file size small. For example the last score value for each player can be of higher precision than the others. It is an error if the number of *s* lines does not match *players*.

**Optional parameter keywords:**

As stated above the optional parameters are settled between the *players* and *m* keywords. Actually *players* is sort of a parameter, but it is important enough to be a requirement. The parameter list ends when the first *m* keyword is encountered. At this point you can check the length of the string argument to *m*, to set up the map width before moving on to parsing it.

 * *playercolor \<N\> \<html color code\>* The replay file can set player colors in html notation. This is either #rrggbb or #rgb where r, g and b are upper- or lowercase hexadecimal digits. A visualizer must be prepared to select default colors for the players if the replay lacks them. An example can be found here [[http://martin.ankerl.com/2009/12/09/how-to-create-random-colors-programmatically/]]
 * *turns \<turn limit\>* The turn limit that the match was going for. It can - of course - have ended earlier.
 * *turntime \<turn time\>* The time (in ms) a bot can use each turn before it would be disqualified.
 * *loadtime \<load time\>* Suplimentary time (in ms) ahead of the game that was used for the bots to load up. This can be used for debugging possible turn 1 crashes.
 * *viewradius2 \<view radius^2 \>* The used view radius (squared) as described in the rules. (If this was 81 the effective view radius is 9.)
 * *attackradius2 \<attack radius^2 \>* The used attack radius (squared) as described in the rules.
 * *spawnradius2 \<birth radius^2 \>* The radius (squared) within which food is converted to ants of the same color.
 * *antvalue \<bounty\>* The score value for a dying ant.

**Example file:**

    # The version comes first, but we can have a comment here, maybe even a unix style '#!/usr/local/bin/visualizer'
    v ant 1
    # empty lines are ok anywhere
    
    players 3
      # indentation can be used and the order of parameters is not strict
      playername 1 phil
      playername 3 bill
      playername 2 gill
    gameid 12
    gamelocation http://ai-contest.com/ants/visualizer.php
    gameidparam game_id
    turns 200
    turntime 500
    loadtime 2000
    # set the radii to 10, 3 and 2
    viewradius2 100
    attackradius2 9
    spawnradius2 4
    antvalue 1
    # define the map, only '%' are important
    m ..%%*.
    m %a..b.
    m %...%%
    m *.c%..
    # food spawns after 1 turn and survives
    a 0 1 1 201
    # starting food disappears after 3 turns
    a 0 4 0 3
    # starting food is converted to ant of player 2 after 3
    # it lives for two more turns and walks to the east and then stops for a turn
    a 3 0 0 3 5 2 e-
    # ant starts (start and convert are 0)
    a 1 1 0 0 5 0 nsew-
    a 1 4 0 0 4 1 wsww
    a 3 2 0 0 3 2 nsw
    # ant dies
    a 0 0 1 5 7 1 we
    # ant survives (there is always one less char in the command string than
    # the result of 'end turn' - 'conversion turn' for survivors)
    a 2 2 111 190 201 0 wneswnesnw
    # scores
    s 0 1 2 3 4 5 10.2 12.3
    s 0 1 2 3 4 5.5 6 8
    # player 3 is out of the game after five turns
    s 0 1 2 3 4 5

## Streaming format

The streaming format can be used to visualize games in progress. It produces a lot more data than the storage format, but has the benefit of being turn based. That means that each turn can be visualized as soon as the engine completed it.
Details of the format follow...