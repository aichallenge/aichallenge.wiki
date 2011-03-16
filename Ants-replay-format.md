## Storage format

The replay files are made up of 4 components: a version identifier, parameters, the map and the actual replay data. Comments are allowed on new lines only and start with '#'. To parse a line the following steps must be perfomed:

1. Trim the line (remove leading and tailing white-space).
2. Ignore the line if it starts with a # and continue at 1. with the next line.
3. Tokenize the line with any number of whitespace as the delimiter.
4. Apply a lowercase conversion on the first token (token[0]) which will always be a keyword.
5. The meaning of the tokens[1..n] depends on the keyword used.

**Basic keywords in order of appearance:**

 * *v ants \<uint version identifier\>* The specification version the file was produced for. This is currently 'v ants 1'. If you write an engine that outputs a different format, document it here, possibly with a reference to the version it is based off. If you write a visualizer and encounter an unknown version you should just exit with a hint to the user. The *v* keyword is followed by number of
 * *players \<uint player count\>* This sets up the number of players in the replay. It can be anywhere from 1 to 26. This keyword is followed by the parameter list.
 * *\<parameter name\> \<value\>* Parameters can have arbitrary names and are meant for an easy extension of the format. There are two rules to it. A parameter keyword (in lowercase) must not match any of the other fixed keywords *v*, *m*, *f* and *a* or be redefined with different value types. They may not contain any space character. For currently defined parameters see below. The visualizer can skip any keyword it does not understand as they are all optional!
 * *m \<map row\>* This defines a map row in ASCII graphics. The length of the first map row a visualizer encounters defines the width of the map. Any subsequent rows must match. The total number of map rows defines the height of the map. The engine writes the map rows after all the parameters are defined. The used characters in maps are: . = land, % = water, * = food. If a player has a starting ant, instead of '.' the map will show a letter from 'a' to 'z' = player 1 to 26. These spawns and the food locations are not authorative for the visualizer, but can be used as a preview in a replay browser application. A visualizer should only use the wall information. The map is followed by the list of food.
 * *f \<row\> \<col\> \<start turn\> \<optional end turn\>* All the food that appears and disappears in the course of a match has a *f* line. As common praxis with string and array operations, \<start turn\> will be the first turn in which the food item is visible to the ants and <\end turn\> is the first turn in which the food has been turned into an ant or disappeared (due to two ants close to it). If the food 'survived' till the end of the match there will be no fourth argument to *f*. Turns start at 0, so the literal 'turn 1' will become 0.
 * *a \<owner\> \<start row\> \<start col\> \<start turn\> \<direction list\>* After the food is defined, the ants come into play. Like the food each ant has a single line telling its whole story. \<owner\> is an integer starting at 0 for player 1. \<start row\> and \<start col\> set the location and <\start turn\> in which turn it starts to exist. Note that you can find food converted to ants, by looking up the location and match the food's \<end turn\> with the ant's \<start turn\>. The \<direction list\> defines what the ant did and how long it lived. Each character is either '-' = do nothing or a move order ('n', 'e', 's', 'w') for a turn starting with \<start turn\>. The ants are followed by the player scores.
 * *s \<score in turn 0\> \<score in turn 1\> \<score in turn 2\> ... \<score after last turn\>* There will be exactly as many *s* lines as there are *players*. The first line is for player 1, the second for player 2 and so on. Each value on the line sets the player's score for the start of a turn. If a player crashed before completing its first turn there will be one score entry (usually 0). If a player survived a 200 turns game, there will be 201 values including the end game score. A reason why a certain player did not make it to the end may be given in the parameter list (see below). The scores are the only values that must be parsed as floating point numbers. An engine may output them in any precision, but should avoid a high number of digits to keep the file size small. For example the last score value for each player can be of higher precision than the others. It is an error if the number of *s* lines does not match *players*.

**Optional parameter keywords:**

As stated above the optional parameters are settled between the *players* and *m* keywords. Actually *players* is sort of a parameter, but it is important enough to be a requirement. The parameter list ends when the first *m* keyword is encountered. At this point you can check the length of the string argument to *m*, to set up the map width before moving on to parsing it.

 * *playerstatus \<N\> \<status\>* This explains what happened to a player at the end of its *s* line. Status could be any string with spaces. The following predefined strings don't have to be displayed literally. 'timeout' could be displayed as '... did not respond in time' or '... timed out': 'timeout' = the bot did not respond in time and was disqualified, 'crash' = the bot program crashed, 'eliminated' = no ants survived. 'survived' = the bot survived to the end of the game. Other status messages could also be used and must be displayed literally. E.g.: 'The bot tried to install a root kit'.
 * *playername \<N\> \<name\>* The player name can be any string, just like the status. '#' and spaces are explicitly allowed for the purpose of the replay file. When displaying names or status, keep in mind that you need to escape '\' characters to avoid unwanted special formatting. The default player name is 'player n'.
 * *playercolor \<N\> \<html color code\>* The replay file can set player colors in html notation. This is either #rrggbb or #rgb where r, g and b are upper- or lowercase hexadecimal digits. A visualizer must be prepared to select default colors for the players if the replay lacks them. An example can be found here [[http://martin.ankerl.com/2009/12/09/how-to-create-random-colors-programmatically/]]
 * *playersubmitid \<N\> \<id\>* Each ant bot code submitted to the contest is assigned a unique id. For reference this can be included in the replay. In case player's submissions are made available after the contest, the id from a downloaded replay can be used to find the code.
 * *gameid \<id\>* For games that are listed in a database this is the lookup id.
 * *gamelocation \<url\>* The original context and visualizer for this replay if it comes from the internets. An example would be 'http://ai-contest.com/ants/visualizer.php', but TCP server URLs are also encouraged.
 * *gameidparam \<parameter name\>* The name of the URL request parameter to use for the game id. In conjunction with *gameid* and *gamelocation*, the complete URL is restored to: *gamelocation*?*gameidparam*=*gameid*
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
    m *.c%*.
    f 0 4 0
    # this food item disappears in turn 4
    f 3 0 0 4
    f 3 4 0
    # this food item spaws in turn 2
    f 0 1 2
    # player 1 has an ant that moves around a little and lives for 5 turns
    a 0 1 2 0 sense
    # player 2 has an ant that does nothing
    a 1 1 5 0 -----
    a 2 3 2 0 wnee-
    # this is an ant that spawns from the disappearing food in turn 4
    a 2 3 0 4 w
    s 0 1 2 3 4 5 10.2 12.3
    s 0 1 2 3 4 5.5 6 8
    # player 3 is out of the game after five turns
    s 0 1 2 3 4 5

## Streaming format

The streaming format can be used to visualize games in progress. It produces a lot more data than the storage format, but has the benefit of being turn based. That means that each turn can be visualized as soon as the engine completed it.
Details of the format follow...